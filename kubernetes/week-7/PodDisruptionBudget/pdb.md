# PodDisruptionBudget (PDB)

PodDisruptionBudget, **gönüllü kesintiler** sırasında bir uygulamanın aynı anda kaç Pod'unun eksilebileceğini sınırlar. Node bakımı sırasında uygulamanın tüm replikalarının birden kapanmasını önler.

| Kesinti türü | Örnek | PDB korur mu |
|---|---|---|
| Gönüllü (voluntary) | `kubectl drain`, node güncellemesi, cluster autoscaler'ın node silmesi | Evet |
| Gönülsüz (involuntary) | Node çökmesi, donanım arızası, OOM kill, kernel panic | Hayır |

PDB, **Eviction API** üzerinden çalışır. `kubectl drain` Pod'ları silmez, tahliye (evict) ister. API server her istekte PDB'ye bakar, bütçe yetmiyorsa isteği reddeder.

| Alan | Anlamı | Örnek |
|---|---|---|
| `minAvailable` | En az şu kadar Pod Ready kalmalı | `3` veya `75%` |
| `maxUnavailable` | En fazla şu kadar Pod eksik olabilir | `1` veya `25%` |
| `selector` | Hangi Pod'ları kapsadığı | `app: web` |

`minAvailable` ve `maxUnavailable` aynı PDB'de birlikte kullanılamaz.

Komutlar `kubernetes/week-7` klasöründen çalıştırılır. En az 2 worker node gerekir.

| Dosya | Görevi |
|---|---|
| [../Namespace/namespace.yaml](../Namespace/namespace.yaml) | `week7-lab` namespace'i |
| [1-deployment.yaml](1-deployment.yaml) | `app=web`, 4 replika, 10 saniyede Ready olur |
| [2-pdb-min-available.yaml](2-pdb-min-available.yaml) | `minAvailable: 3` |
| [3-pdb-max-unavailable.yaml](3-pdb-max-unavailable.yaml) | `maxUnavailable: 1` |
| [4-pdb-blocking.yaml](4-pdb-blocking.yaml) | `minAvailable: 100%` (drain'i kilitleyen hatalı kullanım) |

## Adım 1: Deployment

```bash
kubectl apply -f Namespace/namespace.yaml
kubectl apply -f PodDisruptionBudget/1-deployment.yaml
kubectl rollout status deploy/web -n week7-lab
kubectl get pods -n week7-lab -l app=web -o wide
```

4 replika iki worker'a 2+2 dağılır:

```
web-7844bdc6cd-h7qnx   1/1   Running   week7-test-worker2
web-7844bdc6cd-hwv69   1/1   Running   week7-test-worker2
web-7844bdc6cd-lq9z5   1/1   Running   week7-test-worker
web-7844bdc6cd-qpjfl   1/1   Running   week7-test-worker
```

Worker adlarını al, sonraki adımlarda kullanılacak:

```bash
kubectl get nodes
NODE=week7-test-worker        # kendi worker adını yaz
```

## Adım 2: PDB yokken drain

İkinci terminalde Deployment'ı izle:

```bash
kubectl get deploy web -n week7-lab -w
```

```bash
kubectl drain $NODE --ignore-daemonsets --delete-emptydir-data
```

```
node/week7-test-worker cordoned
evicting pod week7-lab/web-7844bdc6cd-qpjfl
evicting pod week7-lab/web-7844bdc6cd-lq9z5
pod/web-7844bdc6cd-qpjfl evicted
pod/web-7844bdc6cd-lq9z5 evicted
node/week7-test-worker drained
```

Node'daki 2 Pod **aynı anda** tahliye edildi. Yeni Pod'lar 10 saniye sonra Ready olduğu için bu sürede `READY 2/4` görünür: kapasitenin yarısı gitti. 4 replikanın hepsi aynı node'da olsaydı uygulama tamamen kapanırdı.

Node'u geri aç ve Pod'ları yeniden dağıt (`uncordon` Pod'ları geri taşımaz):

```bash
kubectl uncordon $NODE
kubectl rollout restart deploy/web -n week7-lab
kubectl rollout status deploy/web -n week7-lab
kubectl get pods -n week7-lab -l app=web -o wide
```

## Adım 3: minAvailable ile drain

```bash
kubectl apply -f PodDisruptionBudget/2-pdb-min-available.yaml
kubectl get pdb -n week7-lab
```

```
NAME      MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
web-pdb   3               N/A               1                     2s
```

`ALLOWED DISRUPTIONS = Ready Pod sayısı - minAvailable = 4 - 3 = 1`. Şu an 1 Pod tahliye edilebilir.

```bash
kubectl drain $NODE --ignore-daemonsets --delete-emptydir-data
```

```
node/week7-test-worker cordoned
evicting pod week7-lab/web-678d6c9955-np8tr
evicting pod week7-lab/web-678d6c9955-4rpdt
error when evicting pods/"web-678d6c9955-np8tr" -n "week7-lab" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
pod/web-678d6c9955-4rpdt evicted
evicting pod week7-lab/web-678d6c9955-np8tr
error when evicting pods/"web-678d6c9955-np8tr" -n "week7-lab" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
evicting pod week7-lab/web-678d6c9955-np8tr
pod/web-678d6c9955-np8tr evicted
node/week7-test-worker drained
```

Bu kez Pod'lar **teker teker** çıktı. İlk Pod tahliye edilince bütçe 0'a düştü, ikinci istek reddedildi. `drain` 5 saniyede bir yeniden denedi, yeni Pod diğer node'da Ready olunca bütçe tekrar 1 oldu ve sıradaki Pod çıktı. İkinci terminalde `READY` hiç 3'ün altına inmez.

`error` satırları hata değil, PDB'nin çalıştığının kanıtıdır.

```bash
kubectl uncordon $NODE
```

## Adım 4: maxUnavailable

```bash
kubectl apply -f PodDisruptionBudget/3-pdb-max-unavailable.yaml
kubectl get pdb -n week7-lab
```

```
NAME      MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
web-pdb   N/A             1                 1                     37s
```

4 replika için sonuç aynıdır. Fark ölçeklemede çıkar:

| Replika | `minAvailable: 3` | `maxUnavailable: 1` |
|---|---|---|
| 4 | 1 Pod çıkabilir | 1 Pod çıkabilir |
| 10 | 7 Pod çıkabilir | 1 Pod çıkabilir |
| 3 | 0 Pod çıkabilir (drain kilitlenir) | 1 Pod çıkabilir |

HPA ile replika sayısı değişen uygulamalarda `maxUnavailable` veya yüzde değeri daha güvenlidir.

## Adım 5: Drain'i kilitleyen PDB

```bash
kubectl apply -f PodDisruptionBudget/4-pdb-blocking.yaml
kubectl get pdb -n week7-lab
```

```
NAME      MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
web-pdb   100%            N/A               0                     39s
```

```bash
kubectl drain $NODE --ignore-daemonsets --delete-emptydir-data --timeout=15s
```

```
error when evicting pods/"web-678d6c9955-6ql2r" -n "week7-lab" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
error when evicting pods/"web-678d6c9955-mgr69" -n "week7-lab" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
```

Hiçbir Pod çıkamaz. `--timeout` verilmezse `drain` sonsuza kadar dener. Node güncellemesi ve cluster autoscaler'ın node küçültmesi de aynı şekilde takılır. Aynı sorun `minAvailable` değeri replika sayısına eşitken ve tek replikalı uygulamada `minAvailable: 1` yazılınca da çıkar.

```bash
kubectl uncordon $NODE
```

## Adım 6: PDB neyi korumaz

```bash
kubectl delete pod -n week7-lab $(kubectl get pods -n week7-lab -l app=web -o name | head -1 | cut -d/ -f2)
kubectl describe pdb web-pdb -n week7-lab
```

`ALLOWED DISRUPTIONS` 0 olduğu halde Pod silindi:

```
Status:
    Allowed disruptions:  0
    Current:              3
    Desired:              4
    Total:                4
```

`kubectl delete pod` Eviction API'yi kullanmaz, PDB'ye takılmaz. Aynı şekilde `kubectl rollout restart` ve image güncellemesi de PDB'ye bakmaz. Onları Deployment'ın `maxUnavailable`/`maxSurge` ayarı yönetir (bkz. [deployment-strategy.md](../../week-4/DeploymentStrategy/deployment-strategy.md)).

## Dikkat edilecekler

- PDB sadece **Ready** Pod'ları sayar. `readinessProbe` olmayan uygulamada Pod başlar başlamaz Ready sayılır ve PDB gerçek hazır olma durumunu bilemez.
- Tek replikalı uygulamaya PDB yazmak ya işe yaramaz (`maxUnavailable: 1`) ya da drain'i kilitler (`minAvailable: 1`). Önce replikayı artır.
- Bir Pod'u birden fazla PDB seçmemelidir. Eviction API bu durumda hata döner.
- PDB tek başına yetmez. Replikalar aynı node'daysa node çökünce hepsi gider. [Pod Anti-Affinity](../../week-5/PodAffinity/podaffinity.md) ile birlikte kullanılmalıdır.
- `CrashLoopBackOff` durumundaki Pod'lar Ready olmadığı için bütçeyi tüketir ve drain'i kilitleyebilir. `unhealthyPodEvictionPolicy: AlwaysAllow` sağlıksız Pod'ların her zaman tahliye edilmesine izin verir.
- StatefulSet'lerde (PostgreSQL, RabbitMQ, Kafka) quorum için önemlidir: 3 node'lu cluster'da `maxUnavailable: 1`.
- Tahliye edilen Pod `SIGTERM` alır. .NET uygulamasının isteği yarıda kesmemesi için graceful shutdown gerekir (bkz. [private-registry.md](../../week-6/PrivateRegistry/private-registry.md)).

## Temizlik

```bash
kubectl delete -f PodDisruptionBudget/ --ignore-not-found
kubectl delete namespace week7-lab week7-monitoring --ignore-not-found
```
