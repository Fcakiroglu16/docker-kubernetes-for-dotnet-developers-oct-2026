# Rancher

Rancher, birden çok Kubernetes cluster'ını tek bir arayüzden yöneten açık kaynak bir platformdur. Cluster'ı kendisi kurabilir (RKE2, K3s) veya **var olan bir cluster'ı içeri alabilir (import)**. Bu derste ikinci yol kullanılır: Docker Desktop'ın kind cluster'ı Rancher'a bağlanır.

| Bileşen | Nerede çalışır | Görevi |
|---|---|---|
| Rancher server | Docker container (`rancher`) | Arayüz, API, kullanıcı ve yetki yönetimi |
| `cattle-cluster-agent` | Bağlanan cluster içinde (`cattle-system`) | Rancher'a **dışarı doğru** bağlantı açar, komutları cluster'a iletir |
| `fleet-agent` | Bağlanan cluster içinde (`cattle-fleet-system`) | GitOps (Fleet) dağıtımlarını uygular |

Bağlantıyı Rancher değil **agent** başlatır. Bu yüzden cluster'ın API server'ını dışarı açmak gerekmez, cluster'ın Rancher adresine erişebilmesi yeterlidir.

Bu kurulum sadece yerel deneme içindir. Tek container'lı Rancher production'da kullanılmaz, orada Rancher bir Kubernetes cluster'ına Helm ile kurulur.

## Gereksinimler

- Docker Desktop ve kind ile kurulmuş cluster (bu derste 3 node, v1.36.1).
- Docker Desktop'a en az 8 GB bellek. Rancher container'ı tek başına yaklaşık 2,5 GB kullanır.
- `kubectl` bağlamı kind cluster'ını göstermeli:

```bash
kubectl config current-context
kubectl get nodes
```

```
docker-desktop
NAME                    STATUS   ROLES           AGE   VERSION
desktop-control-plane   Ready    control-plane   5m    v1.36.1
desktop-worker          Ready    <none>          5m    v1.36.1
desktop-worker2         Ready    <none>          5m    v1.36.1
```

## Adres planı

Rancher'a iki farklı yerden erişilir ve ikisi aynı adresi kullanamaz:

| Kim | Adres | Neden |
|---|---|---|
| Tarayıcı (Mac/Windows) | `https://localhost:8443` | Container'ın 443 portu host'ta 8443'e yayınlanır |
| Cluster içindeki agent | `https://rancher` | Rancher container'ı kind node'ları ile aynı Docker ağındadır, Docker DNS container adını çözer |

`localhost` agent için Pod'un kendisidir, `rancher` adı ise host'tan çözülemez. Bu ayrım Adım 3 ve Adım 5'te önemlidir.

## Adım 1: Rancher'ı kind ağında başlat

kind node'ları `kind` adlı Docker ağında çalışır:

```bash
docker network ls --filter name=kind
```

```
NETWORK ID     NAME      DRIVER    SCOPE
7f8691ce727b   kind      bridge    local
```

Rancher'ı aynı ağa bağla:

```bash
docker run -d --name rancher \
  --restart=unless-stopped \
  --privileged \
  --network kind \
  -p 8443:443 \
  -e CATTLE_BOOTSTRAP_PASSWORD=admin12345678 \
  rancher/rancher:v2.16.0
```

| Parametre | Görevi |
|---|---|
| `--privileged` | Rancher container içinde kendi K3s cluster'ını çalıştırır, bunun için gerekir |
| `--network kind` | Agent'ın `https://rancher` adresine ulaşabilmesi için |
| `-p 8443:443` | Tarayıcı erişimi. 443 başka uygulamada kullanılıyor olabilir, bu yüzden 8443 |
| `CATTLE_BOOTSTRAP_PASSWORD` | İlk giriş şifresi. Verilmezse rastgele üretilir ve `docker logs` içinden okunur |

Hazır olmasını bekle (yaklaşık 30-60 saniye):

```bash
curl -sk https://localhost:8443/ping
```

```
pong
```

## Adım 2: Cluster'dan Rancher'a erişimi doğrula

Agent kurulmadan önce Pod'ların Rancher'a ulaşabildiğini dene:

```bash
kubectl run dnstest --rm -i --restart=Never --image=busybox:1.37 -- \
  wget -qO- --no-check-certificate https://rancher/ping
```

```
pong
pod "dnstest" deleted from default namespace
```

`pong` dönmüyorsa Rancher container'ı `kind` ağında değildir. `docker network connect kind rancher` ile bağla.

## Adım 3: İlk giriş ve Server URL

1. Tarayıcıda `https://localhost:8443` adresini aç. Sertifika self-signed olduğu için uyarıyı geç.
2. Bootstrap şifresini gir: `admin12345678`.
3. Yeni bir şifre belirle (en az 12 karakter).
4. **Server URL** alanına `https://rancher` yaz. Varsayılan `https://localhost:8443` değerini bırakma.
5. Lisans koşullarını kabul et ve **Continue** ile devam et.

Server URL, agent'ların Rancher'a bağlanırken kullandığı adrestir. `localhost` kalırsa agent kendi Pod'una bağlanmaya çalışır ve cluster `Pending` durumunda kalır.

Sonradan değiştirmek için: **☰ > Global Settings > Settings > server-url**.

## Adım 4: Import edilecek cluster'ı oluştur

1. **☰ > Cluster Management** sayfasını aç.
2. **Import Existing** düğmesine bas.
3. **Generic** seçeneğini seç.
4. **Cluster Name** alanına `kind-desktop` yaz.
5. **Create** ile oluştur.

Rancher bir kayıt (registration) sayfası açar ve üç komut gösterir. Self-signed sertifika kullanıldığı için ikincisi gerekir:

```bash
curl --insecure -sfL https://rancher/v3/import/<token>_<cluster-id>.yaml | kubectl apply -f -
```

## Adım 5: Agent'ı kind cluster'ına kur

Komuttaki `https://rancher` adresi host'tan çözülemez. Adresi `https://localhost:8443` ile değiştirip çalıştır:

```bash
curl --insecure -sfL https://localhost:8443/v3/import/<token>_<cluster-id>.yaml | kubectl apply -f -
```

Sadece indirme adresi değişir. Manifest'in içindeki `CATTLE_SERVER` değeri `https://rancher` olarak kalır, agent o adresi kullanır.

```
clusterrole.rbac.authorization.k8s.io/proxy-clusterrole-kubeapiserver created
clusterrolebinding.rbac.authorization.k8s.io/proxy-role-binding-kubernetes-master created
namespace/cattle-system created
serviceaccount/cattle created
clusterrolebinding.rbac.authorization.k8s.io/cattle-admin-binding created
secret/cattle-credentials-568c8cf9c1 created
clusterrole.rbac.authorization.k8s.io/cattle-admin created
deployment.apps/cattle-cluster-agent created
service/cattle-cluster-agent created
```

`cattle-admin-binding`, agent'ın ServiceAccount'una `cluster-admin` düzeyinde yetki verir ([RBAC](../RBAC/rbac.md) dersi). Rancher'a bağlanan bir cluster'ın tüm yönetimi Rancher'a devredilmiş olur.

## Adım 6: Bağlantıyı doğrula

```bash
kubectl -n cattle-system rollout status deploy/cattle-cluster-agent
kubectl get pods -n cattle-system
kubectl get pods -n cattle-fleet-system
```

```
deployment "cattle-cluster-agent" successfully rolled out

NAME                                    READY   STATUS    RESTARTS   AGE
cattle-cluster-agent-6fc7fbccb9-hsx7k   1/1     Running   0          3m

NAME                           READY   STATUS    RESTARTS   AGE
fleet-agent-7459bc7b78-s6d6p   1/1     Running   0          50s
```

Rancher arayüzünde **Cluster Management** sayfasında `kind-desktop` durumu sırayla değişir:

| Durum | Anlamı |
|---|---|
| `Pending` | Agent henüz bağlanmadı |
| `Waiting` (Waiting for API to be available) | Agent bağlandı, Rancher cluster'ı tanıyor |
| `Active` | Cluster yönetilebilir |

`Active` olması 2-3 dakika sürer. Bu sırada Rancher agent Deployment'ını günceller: Pod yeniden oluşturulur ve replika sayısı 2'ye çıkar. Yeni Pod'lar image indirirken bir süre `Init:0/1` durumunda görünür, bu normaldir.

**Explore** düğmesi ile cluster'a gir. 3 node, namespace'ler ve workload'lar görünür.

Rancher'ın cluster'da oluşturduğu namespace'ler:

```bash
kubectl get ns | grep cattle
```

```
cattle-fleet-system           Active   55s
cattle-impersonation-system   Active   3m
cattle-system                 Active   6m
```

## Sorun giderme

| Belirti | Neden | Çözüm |
|---|---|---|
| Cluster `Pending` kalıyor | Server URL `localhost` kaldı | `server-url` ayarını `https://rancher` yap, cluster'ı silip yeniden import et |
| Agent logunda `no such host` | Rancher `kind` ağında değil | `docker network connect kind rancher` |
| `curl: (6) Could not resolve host: rancher` | Komut host'ta `https://rancher` ile çalıştırıldı | Adresi `https://localhost:8443` ile değiştir |
| Agent `CrashLoopBackOff` | Sertifika veya adres uyumsuz | `kubectl logs -n cattle-system deploy/cattle-cluster-agent` |
| Rancher container yeniden başlıyor | Docker Desktop belleği yetersiz | Belleği 8 GB veya üstüne çıkar |

## Dikkat edilecekler

- Rancher container'ındaki veri volume'a yazılmadı. `docker rm` ile container silinirse tüm Rancher ayarları kaybolur. Kalıcı olması için `-v rancher-data:/var/lib/rancher` eklenir.
- kind cluster'ı silinip yeniden kurulursa Rancher'daki kayıt geçersiz kalır. Cluster Rancher'dan silinip yeniden import edilir.
- Rancher sürümü ile Kubernetes sürümü uyumlu olmalıdır. Destek tablosu: <https://www.suse.com/suse-rancher/support-matrix/>.
- Rancher'daki kullanıcı ve roller, cluster'da Kubernetes RBAC nesnelerine (ClusterRole, RoleBinding) çevrilir.

## Temizlik

Önce arayüzden cluster'ı sil: **Cluster Management > kind-desktop > ⋮ > Delete**. Rancher agent'ı ve kendi namespace'lerini cluster'dan kaldırır.

Sonra kalanları ve Rancher container'ını sil:

```bash
kubectl delete ns cattle-system cattle-fleet-system cattle-impersonation-system --ignore-not-found
kubectl delete clusterrolebinding cattle-admin-binding proxy-role-binding-kubernetes-master --ignore-not-found
kubectl delete clusterrole cattle-admin proxy-clusterrole-kubeapiserver --ignore-not-found

docker rm -f rancher
```
