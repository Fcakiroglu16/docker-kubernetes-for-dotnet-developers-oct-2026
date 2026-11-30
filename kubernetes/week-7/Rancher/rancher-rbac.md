# Rancher'da kullanıcı ve yetki

[RBAC](../RBAC/rbac.md) dersinde Role ve RoleBinding elle yazıldı. Rancher aynı işi arayüzden yapar: kullanıcıyı ve rolü Rancher'da tanımlarsın, Rancher bunları bağlı cluster'da Kubernetes RBAC nesnelerine çevirir.

Bu derste `test-user` adında bir kullanıcı oluşturulur. Bu kullanıcı `deneme` cluster'ında **sadece Pod'ları ve Pod loglarını** görebilir.

Ön koşul: [rancher.md](rancher.md) dersindeki kurulum yapılmış ve kind cluster'ı Rancher'a `deneme` adıyla bağlanmış olmalı.

## Rancher'da yetki üç katmandır

| Katman | Nerede geçerli | Örnek roller |
|---|---|---|
| Global Permissions | Rancher'ın kendisi | `Administrator`, `Standard User`, `User-Base` |
| Cluster rolleri | Tek bir cluster'ın tamamı | `Cluster Owner`, `Cluster Member`, özel roller |
| Project/Namespace rolleri | Cluster içindeki bir proje | `Project Owner`, `Read-only` |

Bir kullanıcının Pod görebilmesi için iki şey gerekir: Rancher'a **giriş yapabilmek** (global) ve cluster'da **yetkisi olmak** (cluster rolü).

| Rancher nesnesi | Kubernetes karşılığı |
|---|---|
| Role Template | ClusterRole |
| Cluster Membership (kullanıcı + Role Template) | ClusterRoleBinding |
| Kullanıcı (`u-h7xjv`) | `User` subject. Kubernetes'te nesne değildir |

## Adım 1: Kullanıcı oluştur

1. **☰ > Users & Authentication > Users** sayfasını aç.
2. **Create** düğmesine bas.
3. Alanları doldur:

| Alan | Değer |
|---|---|
| Username | `test-user` |
| Display Name | `Test User` |
| New Password / Confirm Password | En az 12 karakter |
| Ask user to change their password on next login | İşaretsiz |

4. **Global Permissions** bölümünde **User-Base** seç.
5. **Create** ile kaydet.

| Global rol | Yetki |
|---|---|
| Administrator | Rancher'da ve tüm cluster'larda her şey |
| Standard User | Yeni cluster oluşturabilir, kendisine verilen cluster'ları yönetir |
| User-Base | Sadece giriş yapar. Başka hiçbir yetkisi yoktur |

Varsayılan seçim `Standard User`'dır. Sadece okuma yapacak bir kullanıcıya fazladır, çünkü yeni cluster oluşturabilir.

Bu aşamada `test-user` giriş yapabilir ama hiçbir cluster göremez.

## Adım 2: Role Template oluştur

Hazır roller bu ihtiyacı karşılamaz: `Cluster Member` yazma yetkisi verir, `View Workloads` gibi roller Deployment'ları da gösterir. Bu yüzden özel bir rol yazılır.

1. **☰ > Users & Authentication > Role Templates** sayfasını aç.
2. **Cluster** sekmesine geç.
3. **Create Cluster Role** düğmesine bas.
4. **Name** alanına `Pod Log Reader` yaz.
5. **Grant Resources** bölümünde iki satır ekle (ikinci satır için **Add Resource**):

| Verbs | Resource | API Groups |
|---|---|---|
| `get`, `list`, `watch` | `pods` | boş (core) |
| `get` | `pods/log` | boş (core) |

6. **Create** ile kaydet.

`pods/log` ayrı bir alt kaynaktır, `pods` yetkisi logları kapsamaz. `pods/exec` yazılmadığı için kullanıcı Pod'a shell açamaz.

Sekme seçimi rolün nerede bağlanabileceğini belirler:

| Sekme | Bağlandığı yer | Kapsam |
|---|---|---|
| Global | Kullanıcı | Rancher'ın kendisi |
| Cluster | Cluster Membership | Cluster'daki tüm namespace'ler |
| Project/Namespaces | Project Membership | Sadece o projedeki namespace'ler |

## Adım 3: Kullanıcıyı cluster'a ekle

1. Sol üstteki cluster listesinden `deneme` cluster'ını aç.
2. **Cluster > Cluster and Project Members** sayfasını aç.
3. **Cluster Membership** sekmesinde **Add** düğmesine bas.
4. **Select Member** alanında `test-user` ara ve seç.
5. **Cluster Permissions** bölümünde **Custom** seç.
6. Listeden sadece **Pod Log Reader** kutusunu işaretle.
7. **Create** ile kaydet.

Liste şöyle görünür:

```
Name                     Role              Age
Default Admin (admin)    Cluster Owner     47 mins
Test User (test-user)    Pod Log Reader    2.6 mins
```

## Adım 4: Kullanıcı olarak dene

Admin oturumunu kapatmamak için gizli pencere aç ve `https://localhost:8443` adresine `test-user` ile gir.

| Ekran | Beklenen |
|---|---|
| Home | Sadece `deneme` cluster'ı görünür. `local` görünmez |
| Sol menü | Sadece **Workloads > Pods** vardır. Deployments, Storage, Nodes yoktur |
| Pods | Tüm namespace'lerdeki Pod'lar listelenir |
| Pod satırında **⋮ > View Logs** | Loglar açılır |
| Pod satırında **⋮** | **Execute Shell** ve **Delete** yoktur |

## Adım 5: Yetkiyi kubectl ile doğrula

Rancher her kullanıcıya cluster'a kendi üzerinden erişen bir kubeconfig verir. `test-user` oturumunda cluster sayfasının sağ üstündeki **Download KubeConfig** düğmesi ile indirilir.

```bash
KC=~/Downloads/deneme.yaml

kubectl get pods -A --kubeconfig=$KC
kubectl logs -n week7-lab api-client --tail=2 --kubeconfig=$KC
kubectl get deployments -A --kubeconfig=$KC
kubectl get secrets -A --kubeconfig=$KC
kubectl delete pod api-client -n week7-lab --kubeconfig=$KC
kubectl exec -n week7-lab api-client --kubeconfig=$KC -- ls
```

```
Error from server (Forbidden): deployments.apps is forbidden: User "u-h7xjv" cannot list resource "deployments" in API group "apps" at the cluster scope
Error from server (Forbidden): secrets is forbidden: User "u-h7xjv" cannot list resource "secrets" in API group "" at the cluster scope
Error from server (Forbidden): pods "api-client" is forbidden: User "u-h7xjv" cannot delete resource "pods" in API group "" in the namespace "week7-lab"
error: unable to upgrade connection: pods "api-client" is forbidden: User "u-h7xjv" cannot create resource "pods/exec" in API group "" in the namespace "week7-lab"
```

| İstek | Sonuç |
|---|---|
| Pod listesi (tüm namespace'ler) | 200 |
| Pod logu | 200 |
| Namespace listesi | 403 Forbidden |
| Deployment, Service, ConfigMap listesi | 403 Forbidden |
| Secret listesi | 403 Forbidden |
| Node listesi | 403 Forbidden |
| Pod silme | 403 Forbidden |
| Pod'a exec | 403 Forbidden |

Log, Pod adı ile istenir. `kubectl logs deploy/<ad>` 403 verir, çünkü önce Deployment'ı okumaya çalışır.

Bu kubeconfig API server'a doğrudan değil Rancher üzerinden bağlanır:

```
server: https://rancher/k8s/clusters/c-tcw7k
```

`rancher` adı host'tan çözülemez ([rancher.md](rancher.md), Adres planı). Dosyadaki adres `https://localhost:8443/k8s/clusters/c-tcw7k` olarak değiştirilir.

## Rancher cluster'da ne oluşturdu

Admin bağlamı ile kind cluster'ına bak:

```bash
kubectl get clusterrole | grep '^rt-'
kubectl describe clusterrole rt-rsddm
kubectl get clusterrolebinding -o wide | grep u-h7xjv
```

```
PolicyRule:
  Resources  Non-Resource URLs  Resource Names  Verbs
  ---------  -----------------  --------------  -----
  pods       []                 []              [get list watch]
  pods/log   []                 []              [get]

NAME             ROLE                   USERS
crb-yatqhqegbc   ClusterRole/rt-rsddm   u-h7xjv
```

`rt-rsddm` Role Template'in, `u-h7xjv` kullanıcının Rancher'daki kimliğidir. Sende farklı olur. Kimlikler **Users** ve **Role Templates** sayfalarındaki **ID** / **Name** sütunlarında görünür.

Rancher, kullanıcının isteğini cluster'a kendi agent'ı üzerinden ve kullanıcının kimliğine bürünerek (impersonation) iletir. Yetki kontrolünü yine Kubernetes RBAC yapar.

## Dikkat edilecekler

- Bu nesneler Rancher'a aittir. Cluster'da `kubectl` ile değiştirilirse Rancher eski haline döndürür. Değişiklik Rancher'dan yapılır.
- Role Template güncellenirse o rolü kullanan tüm cluster'lara yansır.
- Yetki sadece belirli namespace'lerde geçerli olacaksa rol **Project/Namespaces** sekmesinde oluşturulur ve **Project Membership** ile bağlanır.
- Rol namespace listeleme yetkisi içermez. Kullanıcı Pod'ları görür ama **Projects/Namespaces** sayfasını göremez.
- Kullanıcı sayısı arttığında kişilere değil **gruplara** yetki verilir. Bunun için bir kimlik sağlayıcı (Keycloak, Entra ID, GitHub) **Auth Provider** sayfasından bağlanır.

## Temizlik

1. `deneme` > **Cluster and Project Members** > `test-user` > **⋮ > Delete**.
2. **Users & Authentication > Role Templates > Cluster** > `Pod Log Reader` > **⋮ > Delete**.
3. **Users & Authentication > Users** > `test-user` > **⋮ > Delete**.

Rancher, cluster'daki ClusterRole ve ClusterRoleBinding'i kendisi siler.
