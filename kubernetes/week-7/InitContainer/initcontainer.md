# Init Container

Init container, Pod'un ana container'larından **önce** çalışan ve **bitmesi gereken** container'dır. Hazırlık işleri için kullanılır: bağımlı servisi beklemek, veritabanı migration'ı çalıştırmak, config dosyası üretmek, dosya indirmek.

| | Init container | Ana container |
|---|---|---|
| Ne zaman çalışır | Pod başlarken, ana container'lardan önce | Tüm init container'lar bittikten sonra |
| Çalışma şekli | Sırayla, teker teker | Hepsi paralel |
| Beklenen sonuç | Bitmeli (exit code 0) | Sürekli çalışmalı |
| Probe | Desteklemez (sidecar hariç) | liveness, readiness, startup |
| Hata olursa | Pod başlamaz, init container yeniden denenir | Container yeniden başlatılır |

Neden ana container'ın içinde yapılmıyor?

- Ana image'da olmayan araçlar (`nc`, `curl`, `git`, `dotnet ef`) ayrı image'dan gelir, uygulama image'ı küçük ve güvenli kalır.
- Hazırlık adımı ana container'ın görmediği Secret'lara erişebilir (örneğin migration için yetkili DB kullanıcısı).
- Uygulama koduna "servis hazır mı" bekleme mantığı yazmak gerekmez.

Komutlar `kubernetes/week-7` klasöründen çalıştırılır.

| Dosya | Görevi |
|---|---|
| [../Namespace/namespace.yaml](../Namespace/namespace.yaml) | `week7-lab` namespace'i |
| [1-pod-wait-for-db.yaml](1-pod-wait-for-db.yaml) | `db:6379` açılana kadar bekleyen init container |
| [2-db.yaml](2-db.yaml) | Beklenen `db` Pod'u ve Service'i (Redis) |
| [3-pod-init-order.yaml](3-pod-init-order.yaml) | Sırayla çalışan 2 init container, `emptyDir` ile dosya paylaşımı |
| [4-pod-init-failing.yaml](4-pod-init-failing.yaml) | Hata veren init container (`Init:CrashLoopBackOff`) |
| [5-pod-sidecar.yaml](5-pod-sidecar.yaml) | `restartPolicy: Always` ile sidecar container |

## Adım 1: Bağımlı servisi bekle

```bash
kubectl apply -f Namespace/namespace.yaml
kubectl apply -f InitContainer/1-pod-wait-for-db.yaml
kubectl get pod api-wait-db -n week7-lab
```

```
NAME          READY   STATUS     RESTARTS   AGE
api-wait-db   0/1     Init:0/1   0          12s
```

`Init:0/1`: 1 init container'dan 0'ı bitti. Ana container henüz oluşturulmadı:

```bash
kubectl logs api-wait-db -n week7-lab
```

```
Error from server (BadRequest): container "api" in pod "api-wait-db" is waiting to start: PodInitializing
```

Init container'ın logu `-c` ile okunur:

```bash
kubectl logs api-wait-db -n week7-lab -c wait-for-db
```

```
nc: bad address 'db'
db:6379 hazir degil, bekleniyor...
```

## Adım 2: Servis gelince Pod başlar

```bash
kubectl apply -f InitContainer/2-db.yaml
kubectl get pod api-wait-db -n week7-lab -w
```

`db` Pod'u portu açınca init container biter, ana container başlar:

```
NAME          READY   STATUS    RESTARTS   AGE
api-wait-db   1/1     Running   0          20s
```

```bash
kubectl logs api-wait-db -n week7-lab -c wait-for-db
```

```
db:6379 hazir degil, bekleniyor...
db hazir
```

## Adım 3: Sıra ve paylaşılan volume

```bash
kubectl apply -f InitContainer/3-pod-init-order.yaml
kubectl get pod web-init-order -n week7-lab -w
```

```
web-init-order   0/1   Init:0/2   0     3s
web-init-order   0/1   Init:1/2   0     10s
web-init-order   1/1   Running    0     18s
```

İlk init container bitmeden ikincisi başlamaz. İkisi de `emptyDir` volume'una yazdı, nginx aynı volume'u yayınlıyor:

```bash
kubectl exec web-init-order -n week7-lab -- wget -qO- http://localhost
```

```
<h1>Init 1: sayfa olusturuldu</h1>
<p>Init 2: icerik eklendi</p>
```

Init container'lar ile ana container'ın dosya sistemi ayrıdır. Dosya aktarmanın yolu ortak volume'dur.

## Adım 4: Init container hata verirse

```bash
kubectl apply -f InitContainer/4-pod-init-failing.yaml
kubectl get pod web-init-failing -n week7-lab -w
```

```
NAME               READY   STATUS                  RESTARTS      AGE
web-init-failing   0/1     Init:Error              2 (24s ago)   25s
web-init-failing   0/1     Init:CrashLoopBackOff   2 (30s ago)   40s
```

Ana container hiç başlamaz. Sebep init container logundadır:

```bash
kubectl logs web-init-failing -n week7-lab -c migrate
kubectl describe pod web-init-failing -n week7-lab
```

```
migration hatasi: veritabanina baglanilamadi

Warning  BackOff  kubelet  spec.initContainers{migrate}: Back-off restarting failed container migrate in pod web-init-failing_week7-lab(...)
```

Pod'un `restartPolicy` değeri `Always` veya `OnFailure` ise init container artan bekleme süreleriyle yeniden denenir. `Never` ise Pod `Failed` olur.

## Adım 5: Sidecar container

Normal init container biter. `restartPolicy: Always` yazılan init container ise **sidecar** olur: sırası gelince başlar, bitmesi beklenmez, Pod yaşadığı sürece çalışır.

```bash
kubectl apply -f InitContainer/5-pod-sidecar.yaml
kubectl get pod app-with-sidecar -n week7-lab
```

```
NAME               READY   STATUS    RESTARTS   AGE
app-with-sidecar   2/2     Running   0          8s
```

`2/2`: ana container ve sidecar. Sidecar, uygulamanın yazdığı log dosyasını kendi çıktısına aktarır:

```bash
kubectl logs app-with-sidecar -n week7-lab -c log-shipper
```

```
09:48:09 siparis islendi
09:48:12 siparis islendi
09:48:15 siparis islendi
```

Sidecar'ı `containers` listesine yazmaktan farkı:

- Ana container'dan **önce** başlar, ana container'dan **sonra** kapanır (log veya proxy kaybı olmaz).
- Job içinde ana container bitince sidecar otomatik kapatılır, Job tamamlanır.
- Probe destekler.

## Dikkat edilecekler

- Init container her Pod yeniden başladığında tekrar çalışır. Yaptığı iş **tekrarlanabilir** (idempotent) olmalıdır.
- 3 replikalı Deployment'ta init container 3 kez, çoğu zaman aynı anda çalışır. EF Core migration'ı init container'da çalıştırmak bu yüzden risklidir. Migration için tek seferlik [Job](../../week-3/Job/job.md) daha güvenlidir, init container sadece "migration bitti mi" diye bekleyebilir.
- Pod'un `requests` değeri: `max(en büyük init container, ana container'ların toplamı)`. Çok kaynak isteyen bir init container Pod'un yerleşmesini zorlaştırır.
- Init container bitmeden Pod `Ready` olmaz, Service trafiği gelmez. Sonsuz bekleyen init container, takılı kalan rollout demektir.
- Servis bekleme tek başına yeterli değildir. Uygulama çalışırken de bağlantı kopabilir, uygulamada retry (Polly) yine gerekir.
- `kubectl get pod` durumları: `Init:N/M` (çalışıyor), `Init:Error`, `Init:CrashLoopBackOff`, `PodInitializing` (init bitti, ana container başlıyor).

## Temizlik

```bash
kubectl delete -f InitContainer/ --ignore-not-found
```
