# NetworkPolicy

Kubernetes'te varsayılan olarak **her Pod her Pod'a erişebilir**, namespace farkı da engel değildir. NetworkPolicy, Pod'lar için güvenlik duvarı kuralıdır: hangi Pod'a kimden trafik gelebileceğini (`Ingress`) ve Pod'un nereye trafik gönderebileceğini (`Egress`) belirler.

| Alan | Anlamı |
|---|---|
| `podSelector` | Kuralın **uygulandığı** Pod'lar. `{}` namespace'teki tüm Pod'lar demektir |
| `policyTypes` | `Ingress` (gelen), `Egress` (giden) veya ikisi |
| `ingress.from` / `egress.to` | İzin verilen karşı taraf: `podSelector`, `namespaceSelector` veya `ipBlock` |
| `ports` | İzin verilen port ve protokol |

Temel kurallar:

- Bir Pod'u seçen hiç NetworkPolicy yoksa o Pod'a her şey serbesttir.
- Bir Pod'u seçen **en az bir** policy varsa, o yönde (`Ingress`/`Egress`) sadece izin verilen trafik geçer.
- Policy'ler sadece **izin verir**, "yasakla" kuralı yoktur. Birden fazla policy varsa izinler toplanır (OR).
- Kurallar bağlantı bazlıdır (stateful). İzinli bir isteğin yanıtı için ayrı kural gerekmez.

> NetworkPolicy'yi API server değil **CNI eklentisi** uygular. CNI desteklemiyorsa policy oluşur ama hiçbir etkisi olmaz. kind (kindnet), k3s, Calico ve Cilium destekler. Tek başına Flannel desteklemez (k3s kendi denetleyicisini ekler).

Komutlar `kubernetes/week-7` klasöründen çalıştırılır.

| Dosya | Görevi |
|---|---|
| [../Namespace/namespace.yaml](../Namespace/namespace.yaml) | `week7-lab` namespace'i |
| [1-backend.yaml](1-backend.yaml) | Korunacak uygulama: `app=backend` Deployment (2 replika) ve Service |
| [2-clients.yaml](2-clients.yaml) | İstemci Pod'lar: `frontend` (izinli olacak) ve `other` (izinsiz) |
| [3-default-deny-ingress.yaml](3-default-deny-ingress.yaml) | Namespace'e gelen tüm trafiği kapatır |
| [4-allow-frontend-to-backend.yaml](4-allow-frontend-to-backend.yaml) | Sadece `app=frontend` Pod'larına `backend:80` izni |
| [5-monitoring-client.yaml](5-monitoring-client.yaml) | `week7-monitoring` namespace'i ve `prober` Pod'u |
| [6-allow-from-monitoring.yaml](6-allow-from-monitoring.yaml) | Başka namespace'teki `prober` Pod'una izin (`namespaceSelector`) |
| [7-default-deny-egress.yaml](7-default-deny-egress.yaml) | Namespace'ten çıkan tüm trafiği kapatır |
| [8-allow-frontend-egress.yaml](8-allow-frontend-egress.yaml) | `frontend` için DNS ve `backend:80` çıkış izni |

## Adım 1: Policy yokken her şey açık

```bash
kubectl apply -f Namespace/namespace.yaml
kubectl apply -f NetworkPolicy/1-backend.yaml -f NetworkPolicy/2-clients.yaml
kubectl rollout status deploy/backend -n week7-lab
kubectl wait --for=condition=Ready pod/frontend pod/other -n week7-lab

kubectl exec -n week7-lab frontend -- wget -qO- -T 3 http://backend
kubectl exec -n week7-lab other -- wget -qO- -T 3 http://backend
```

İki Pod da nginx'in `Welcome to nginx!` sayfasını alır.

## Adım 2: Varsayılan yasak (default deny)

```bash
kubectl apply -f NetworkPolicy/3-default-deny-ingress.yaml
kubectl exec -n week7-lab frontend -- wget -qO- -T 3 http://backend
kubectl exec -n week7-lab other -- wget -qO- -T 3 http://backend
```

İkisi de zaman aşımına uğrar:

```
wget: download timed out
command terminated with exit code 1
```

`podSelector: {}` tüm Pod'ları seçti, `ingress` kuralı yazılmadığı için hiçbir gelen trafiğe izin yok. Paket reddedilmez, sessizce düşürülür. Bu yüzden hata "connection refused" değil "timed out" olur.

## Adım 3: Sadece frontend'e izin ver

```bash
kubectl apply -f NetworkPolicy/4-allow-frontend-to-backend.yaml
kubectl exec -n week7-lab frontend -- wget -qO- -T 3 http://backend
kubectl exec -n week7-lab other -- wget -qO- -T 3 http://backend
```

`frontend` sayfayı alır, `other` zaman aşımına uğrar. İzin Pod adına değil **etikete** verilir: `app=frontend` etiketi taşıyan her Pod erişir.

```bash
kubectl describe networkpolicy allow-frontend-to-backend -n week7-lab
```

```
Spec:
  PodSelector:     app=backend
  Allowing ingress traffic:
    To Port: 80/TCP
    From:
      PodSelector: app=frontend
  Not affecting egress traffic
  Policy Types: Ingress
```

## Adım 4: Başka namespace'ten erişim

```bash
kubectl apply -f NetworkPolicy/5-monitoring-client.yaml
kubectl wait --for=condition=Ready pod/prober -n week7-monitoring
kubectl exec -n week7-monitoring prober -- wget -qO- -T 3 http://backend.week7-lab
```

Zaman aşımı. Tek başına `podSelector`, sadece policy'nin **kendi namespace'indeki** Pod'ları eşleştirir. Başka namespace için `namespaceSelector` gerekir:

```bash
kubectl apply -f NetworkPolicy/6-allow-from-monitoring.yaml
kubectl exec -n week7-monitoring prober -- wget -qO- -T 3 http://backend.week7-lab
```

Artık sayfa gelir. `kubernetes.io/metadata.name` etiketini Kubernetes her namespace'e otomatik ekler.

`namespaceSelector` ve `podSelector` yazımında tek bir `-` anlamı değiştirir:

```yaml
# AND: week7-monitoring namespace'indeki app=prober Pod'ları
- from:
    - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: week7-monitoring}}
      podSelector: {matchLabels: {app: prober}}

# OR: week7-monitoring'deki TÜM Pod'lar VEYA bu namespace'teki app=prober Pod'ları
- from:
    - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: week7-monitoring}}
    - podSelector: {matchLabels: {app: prober}}
```

## Adım 5: Çıkış trafiğini kapat

```bash
kubectl apply -f NetworkPolicy/7-default-deny-egress.yaml
kubectl exec -n week7-lab frontend -- wget -qO- -T 3 http://backend
```

```
wget: bad address 'backend'
```

Hata değişti: artık zaman aşımı değil, **ad çözülemiyor**. Egress kapatılınca Pod CoreDNS'e de ulaşamaz:

```bash
kubectl exec -n week7-lab frontend -- nslookup backend.week7-lab.svc.cluster.local
```

```
;; connection timed out; no servers could be reached
```

Egress yasağı koyan herkesin ilk unuttuğu şey DNS iznidir.

## Adım 6: DNS ve backend'e çıkış izni

```bash
kubectl apply -f NetworkPolicy/8-allow-frontend-egress.yaml
kubectl exec -n week7-lab frontend -- wget -qO- -T 3 http://backend
kubectl exec -n week7-lab frontend -- wget -qO- -T 3 http://1.1.1.1
kubectl exec -n week7-lab other -- wget -qO- -T 3 http://backend
```

| İstek | Sonuç | Neden |
|---|---|---|
| `frontend` → `backend` | Sayfa gelir | DNS ve `backend:80` çıkışı izinli |
| `frontend` → `1.1.1.1` | `download timed out` | İnternete çıkış izni yok |
| `other` → `backend` | `bad address 'backend'` | `other` için hiçbir çıkış izni yok |

`backend` Pod'ları için egress izni yazılmadı ama yanıt verebiliyorlar: yanıt paketleri izinli bağlantının parçasıdır.

```bash
kubectl get networkpolicy -n week7-lab
```

```
NAME                        POD-SELECTOR   AGE
allow-from-monitoring       app=backend    15s
allow-frontend-egress       app=frontend   6s
allow-frontend-to-backend   app=backend    19s
default-deny-egress         <none>         12s
default-deny-ingress        <none>         22s
```

## Dikkat edilecekler

- Önce `default-deny`, sonra tek tek izin. Tersi (her şeyi açık bırakıp yasaklamaya çalışmak) mümkün değildir.
- Policy namespace kapsamlıdır. Her namespace için ayrı `default-deny` gerekir.
- Egress yasağında DNS'i (UDP ve TCP 53) açmayı unutma.
- Dış veritabanı veya API için `ipBlock` kullanılır: `ipBlock: {cidr: 10.0.0.0/16}`.
- NetworkPolicy L3/L4 seviyesindedir (IP, port). URL yolu veya HTTP metoduna göre kural yazılamaz. Bunun için service mesh veya Cilium L7 policy gerekir.
- `kubelet` probe'ları (liveness/readiness) node'dan gelir ve policy'den etkilenmez.
- .NET uygulamasında belirti: `HttpClient` için `TaskCanceledException` (zaman aşımı), DNS kapalıysa `SocketException: Name or service not known`.

## Temizlik

```bash
kubectl delete -f NetworkPolicy/ --ignore-not-found
```
