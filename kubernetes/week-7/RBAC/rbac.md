# RBAC (Role-Based Access Control)

API server'a gelen her istek iki sorudan geçer: **kimsin** (authentication) ve **bunu yapmaya yetkin var mı** (authorization). RBAC ikinci soruyu yanıtlar: yetkiler rollere yazılır, roller kimliklere bağlanır.

Varsayılan kural: **yazılmayan her şey yasaktır.** RBAC'te "yasakla" kuralı yoktur, sadece izin eklenir.

| Nesne | Kapsam | Görevi |
|---|---|---|
| `Role` | Namespace | Bir namespace içindeki kaynaklar için izin listesi |
| `ClusterRole` | Cluster | Tüm namespace'ler veya namespace'siz kaynaklar (Node, PV, Namespace) için izin listesi |
| `RoleBinding` | Namespace | Role veya ClusterRole'ü bir kimliğe **o namespace içinde** bağlar |
| `ClusterRoleBinding` | Cluster | ClusterRole'ü bir kimliğe **tüm cluster'da** bağlar |

Bir kural üç parçadan oluşur:

| Alan | Anlamı | Örnek |
|---|---|---|
| `apiGroups` | Kaynağın API grubu | `""` (core), `apps`, `batch`, `networking.k8s.io` |
| `resources` | Kaynak türü | `pods`, `deployments`, `secrets`, `pods/log` |
| `verbs` | İzin verilen işlem | `get`, `list`, `watch`, `create`, `update`, `patch`, `delete` |

Kimlik (subject) üç türdür:

| Tür | Kim için | Nasıl oluşur |
|---|---|---|
| `ServiceAccount` | Pod içindeki uygulamalar | Kubernetes nesnesidir, `kubectl create sa` |
| `User` | İnsanlar | Nesne değildir. Ad, sertifikadaki `CN` alanından veya OIDC token'dan gelir |
| `Group` | Kullanıcı grupları | Nesne değildir. Sertifikadaki `O` alanından veya OIDC `groups` claim'inden gelir |

Komutlar `kubernetes/week-7` klasöründen çalıştırılır.

| Dosya | Görevi |
|---|---|
| [../Namespace/namespace.yaml](../Namespace/namespace.yaml) | `week7-lab` namespace'i |
| [1-serviceaccount.yaml](1-serviceaccount.yaml) | `order-api` ServiceAccount'u |
| [2-pod-api-client.yaml](2-pod-api-client.yaml) | Bu ServiceAccount ile çalışan, API server'a istek atan Pod |
| [3-role-pod-reader.yaml](3-role-pod-reader.yaml) | Pod ve Pod loglarını okuma izni (Role) |
| [4-rolebinding-pod-reader.yaml](4-rolebinding-pod-reader.yaml) | Role'ü `order-api` ServiceAccount'una bağlar |
| [5-clusterrole-node-reader.yaml](5-clusterrole-node-reader.yaml) | Node okuma izni (ClusterRole + ClusterRoleBinding) |
| [6-rolebinding-developer-view.yaml](6-rolebinding-developer-view.yaml) | Hazır `view` rolünü `ayse` kullanıcısına ve `developers` grubuna bağlar |
| [7-pod-no-token.yaml](7-pod-no-token.yaml) | Token mount edilmeyen Pod |
| [8-github-deployer.yaml](8-github-deployer.yaml) | GitHub Actions için `github-deployer` ServiceAccount'u, Role, RoleBinding ve token Secret'ı |
| [9-deployment-api-client.yaml](9-deployment-api-client.yaml) | `2-pod-api-client.yaml` ile aynı Pod'un Deployment hali (2 replika) |
| [10-github-actions-deploy.yml](10-github-actions-deploy.yml) | Örnek GitHub Actions workflow'u, kubeconfig'i elle oluşturur. Manifest değildir, `kubectl apply` ile uygulanmaz |
| [11-github-actions-deploy-action.yml](11-github-actions-deploy-action.yml) | Aynı workflow, hazır `azure/k8s-set-context` action'ı ile. Manifest değildir |

## Adım 1: ServiceAccount ve yetkisiz Pod

```bash
kubectl apply -f Namespace/namespace.yaml
kubectl apply -f RBAC/1-serviceaccount.yaml -f RBAC/2-pod-api-client.yaml
kubectl wait --for=condition=Ready pod/api-client -n week7-lab
kubectl get sa -n week7-lab
```

```
NAME        AGE
default     8s
order-api   8s
```

Her namespace'te bir `default` ServiceAccount vardır. `serviceAccountName` yazılmayan Pod'lar onu kullanır.

Kubernetes, ServiceAccount'un token'ını Pod'a otomatik mount eder:

```bash
kubectl exec -n week7-lab api-client -- ls /var/run/secrets/kubernetes.io/serviceaccount
```

```
ca.crt
namespace
token
```

Pod içinden bu token ile API server'a istek at:

```bash
kubectl exec -n week7-lab api-client -- sh -c 'curl -s --cacert /var/run/secrets/kubernetes.io/serviceaccount/ca.crt -H "Authorization: Bearer $(cat /var/run/secrets/kubernetes.io/serviceaccount/token)" https://kubernetes.default.svc/api/v1/namespaces/week7-lab/pods'
```

```json
{
  "kind": "Status",
  "status": "Failure",
  "message": "pods is forbidden: User \"system:serviceaccount:week7-lab:order-api\" cannot list resource \"pods\" in API group \"\" in the namespace \"week7-lab\"",
  "reason": "Forbidden",
  "code": 403
}
```

Kimlik doğrulandı (`system:serviceaccount:week7-lab:order-api`) ama yetki yok: **403 Forbidden**. Kimlik hiç doğrulanamasaydı 401 dönerdi.

## Adım 2: Role ve RoleBinding

```bash
kubectl apply -f RBAC/3-role-pod-reader.yaml -f RBAC/4-rolebinding-pod-reader.yaml
```

Aynı `curl` komutunu tekrar çalıştır. Artık `"kind": "PodList"` döner.

Pod'a girmeden yetki sorgulamak için `kubectl auth can-i` ve `--as` (kimliğe bürünme) kullanılır:

```bash
SA=system:serviceaccount:week7-lab:order-api

kubectl auth can-i list pods -n week7-lab --as=$SA                      # yes
kubectl auth can-i get pods --subresource=log -n week7-lab --as=$SA     # yes
kubectl auth can-i delete pods -n week7-lab --as=$SA                    # no
kubectl auth can-i list secrets -n week7-lab --as=$SA                   # no
kubectl auth can-i list pods -n default --as=$SA                        # no
```

| Soru | Yanıt | Neden |
|---|---|---|
| `list pods` (week7-lab) | yes | Role'de var |
| `get pods/log` | yes | Alt kaynak ayrıca yazıldı |
| `delete pods` | no | `delete` verb'ü yok |
| `list secrets` | no | `secrets` kaynağı yok |
| `list pods` (default) | no | Role sadece `week7-lab` için geçerli |

Tüm yetkileri listele:

```bash
kubectl auth can-i --list -n week7-lab --as=$SA
kubectl describe role pod-reader -n week7-lab
```

```
PolicyRule:
  Resources  Non-Resource URLs  Resource Names  Verbs
  ---------  -----------------  --------------  -----
  pods/log   []                 []              [get list watch]
  pods       []                 []              [get list watch]
```

## Adım 3: ClusterRole ve ClusterRoleBinding

Node namespace'siz bir kaynaktır. Role ile yetki verilemez:

```bash
kubectl auth can-i list nodes --as=$SA
```

```
Warning: resource 'nodes' is not namespace scoped
no
```

```bash
kubectl apply -f RBAC/5-clusterrole-node-reader.yaml
kubectl auth can-i list nodes --as=$SA       # yes
```

ClusterRole şu durumlarda gerekir:

- Namespace'siz kaynaklar: `nodes`, `persistentvolumes`, `namespaces`, `storageclasses`.
- Tüm namespace'lerde geçerli yetki: `kubectl get pods -A`.
- Birçok namespace'te tekrar kullanılacak ortak rol (Adım 4).

## Adım 4: Kullanıcılar ve hazır roller

Kubernetes dört hazır ClusterRole ile gelir:

| ClusterRole | Yetki |
|---|---|
| `view` | Çoğu kaynağı okur. Secret'ları **okuyamaz** |
| `edit` | Okur ve yazar (Secret dahil). Role/RoleBinding değiştiremez |
| `admin` | `edit` + namespace içinde Role/RoleBinding yönetimi |
| `cluster-admin` | Her şey, tüm cluster'da |

`view` bir ClusterRole'dür ama **RoleBinding** ile bağlanırsa yetki sadece o namespace'te geçerli olur. Böylece tek rol tanımı her namespace'te yeniden kullanılır:

```bash
kubectl auth can-i list pods -n week7-lab --as=ayse        # no
kubectl apply -f RBAC/6-rolebinding-developer-view.yaml

kubectl auth can-i list pods -n week7-lab --as=ayse        # yes
kubectl auth can-i list deployments -n week7-lab --as=ayse # yes
kubectl auth can-i delete pods -n week7-lab --as=ayse      # no
kubectl auth can-i get secrets -n week7-lab --as=ayse      # no
kubectl auth can-i list pods -n default --as=ayse          # no
```

Grup üyeliği `--as-group` ile denenir:

```bash
kubectl auth can-i list pods -n week7-lab --as=mehmet                         # no
kubectl auth can-i list pods -n week7-lab --as=mehmet --as-group=developers   # yes
```

`--as` gerçek komutlarda da çalışır:

```bash
kubectl get pods -n week7-lab --as=ayse
kubectl delete pod api-client -n week7-lab --as=ayse
```

```
NAME         READY   STATUS    RESTARTS   AGE
api-client   1/1     Running   0          9s

Error from server (Forbidden): pods "api-client" is forbidden: User "ayse" cannot delete resource "pods" in API group "" in the namespace "week7-lab"
```

`ayse` adında bir Kubernetes nesnesi yoktur. Bu ad, kullanıcının kubeconfig'indeki sertifikadan veya OIDC token'dan (Keycloak, Entra ID) gelir. Kişilere tek tek değil **gruplara** yetki vermek yönetimi kolaylaştırır.

## Adım 5: Token'a ihtiyacı olmayan Pod

Çoğu .NET uygulaması API server ile hiç konuşmaz. Token mount etmemek, ele geçirilen bir Pod'un API server'a erişmesini engeller:

```bash
kubectl apply -f RBAC/7-pod-no-token.yaml
kubectl wait --for=condition=Ready pod/no-token -n week7-lab
kubectl exec -n week7-lab no-token -- ls /var/run/secrets/kubernetes.io/serviceaccount
```

```
ls: /var/run/secrets/kubernetes.io/serviceaccount: No such file or directory
```

Aynı ayar ServiceAccount üzerinde de yazılabilir, o zaman onu kullanan tüm Pod'lara uygulanır.

## Adım 6: GitHub Actions için ServiceAccount token'ı

ServiceAccount sadece Pod'lar için değildir. Cluster dışındaki bir araç da (GitHub Actions) ServiceAccount token'ı ile API server'a bağlanabilir.

[Private registry](../../week-6/PrivateRegistry/private-registry.md) dersindeki workflow `KUBE_CONFIG` secret'ında **admin** kubeconfig'ini kullanır. Bu secret sızarsa tüm cluster gider. Bu adımda workflow, sadece `week7-lab` namespace'indeki Deployment'ları güncelleyebilen bir ServiceAccount token'ı ile bağlanır.

```bash
kubectl apply -f RBAC/8-github-deployer.yaml

DEPLOYER=system:serviceaccount:week7-lab:github-deployer

kubectl auth can-i patch deployments -n week7-lab --as=$DEPLOYER    # yes
kubectl auth can-i delete deployments -n week7-lab --as=$DEPLOYER   # no
kubectl auth can-i get secrets -n week7-lab --as=$DEPLOYER          # no
kubectl auth can-i patch deployments -n default --as=$DEPLOYER      # no
kubectl auth can-i list nodes --as=$DEPLOYER                        # no
```

### Token nasıl alınır

| Yöntem | Süre | Ne zaman |
|---|---|---|
| `kubectl create token` | Geçici (varsayılan 1 saat) | Elle deneme, kısa süreli erişim |
| `kubernetes.io/service-account-token` türünde Secret | Süresiz | Cluster dışındaki CI/CD |

Geçici token. Süresi dolunca kendiliğinden geçersiz olur, bu yüzden GitHub secret'ı olarak saklanmaz:

```bash
kubectl create token github-deployer -n week7-lab --duration=1h
```

Süresiz token. `8-github-deployer.yaml` içindeki Secret'ı Kubernetes doldurur:

```bash
kubectl describe secret github-deployer-token -n week7-lab
```

```
Type:  kubernetes.io/service-account-token

Data
====
ca.crt:     566 bytes
namespace:  9 bytes
token:      eyJhbGciOiJSUzI1NiIsImtpZCI6...
```

### Token'dan kubeconfig üret

Kubeconfig üç bilgiden oluşur: API server adresi, cluster'ın CA sertifikası ve token.

```bash
SERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
TOKEN=$(kubectl get secret github-deployer-token -n week7-lab -o jsonpath='{.data.token}' | base64 -d)
kubectl get secret github-deployer-token -n week7-lab -o jsonpath='{.data.ca\.crt}' | base64 -d > ca.crt

KC=github-deployer.kubeconfig

kubectl config set-cluster k3s --server=$SERVER --certificate-authority=ca.crt --embed-certs=true --kubeconfig=$KC
kubectl config set-credentials github-deployer --token=$TOKEN --kubeconfig=$KC
kubectl config set-context github-deployer --cluster=k3s --user=github-deployer --namespace=week7-lab --kubeconfig=$KC
kubectl config use-context github-deployer --kubeconfig=$KC
```

Token'ı GitHub'a göndermeden önce bu kubeconfig ile dene:

```bash
kubectl get deployments --kubeconfig=$KC
kubectl get secrets --kubeconfig=$KC
```

```
No resources found in week7-lab namespace.

Error from server (Forbidden): secrets is forbidden: User "system:serviceaccount:week7-lab:github-deployer" cannot list resource "secrets" in API group "" in the namespace "week7-lab"
```

Yerel kopyaları sil:

```bash
rm $KC ca.crt
```

### GitHub secret'ları

İki örnek workflow vardır. İkisi de aynı işi yapar, cluster'a bağlanma adımı ve istedikleri secret'lar farklıdır. GitHub'da **Settings > Secrets and variables > Actions > New repository secret** ile kaydedilir:

| GitHub secret | Değer | Komut | Kullanan |
|---|---|---|---|
| `K8S_SERVER` | API server adresi | `kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}'` | İkisi de |
| `K8S_CA_CRT` | Cluster CA sertifikası, base64 haliyle | `kubectl get secret github-deployer-token -n week7-lab -o jsonpath='{.data.ca\.crt}'` | Elle (10) |
| `K8S_TOKEN` | ServiceAccount token'ı, decode edilmiş | `kubectl get secret github-deployer-token -n week7-lab -o jsonpath='{.data.token}' \| base64 -d` | Elle (10) |
| `K8S_SECRET` | `github-deployer-token` Secret'ının tüm YAML çıktısı | `kubectl get secret github-deployer-token -n week7-lab -o yaml` | Action (11) |

`K8S_SERVER` adresine GitHub runner'ı internetten erişebilmelidir. `https://127.0.0.1:6443` gibi yerel bir adresle workflow cluster'a bağlanamaz.

### Workflow'da kullanım

Workflow'lar çalışması için `.github/workflows/` klasörüne kopyalanır. `main`'e her push'ta `api-client` Deployment'ının (`9-deployment-api-client.yaml`) image'ını günceller.

**Elle:** [10-github-actions-deploy.yml](10-github-actions-deploy.yml). Yukarıda elle yapılan kubeconfig üretiminin aynısını runner üzerinde yapar. Namespace context'e yazıldığı için sonraki komutlarda `-n` gerekmez:

```yaml
      - name: Cluster'a bağlan
        env:
          K8S_SERVER: ${{ secrets.K8S_SERVER }}
          K8S_CA_CRT: ${{ secrets.K8S_CA_CRT }}
          K8S_TOKEN: ${{ secrets.K8S_TOKEN }}
        run: |
          echo "$K8S_CA_CRT" | base64 -d > ca.crt
          kubectl config set-cluster k3s --server="$K8S_SERVER" --certificate-authority=ca.crt --embed-certs=true
          kubectl config set-credentials github-deployer --token="$K8S_TOKEN"
          kubectl config set-context ci --cluster=k3s --user=github-deployer --namespace=week7-lab
          kubectl config use-context ci

      - name: Deploy
        run: |
          kubectl set image deployment/api-client client=$IMAGE:$TAG
          kubectl rollout status deployment/api-client --timeout=120s
```

**Hazır action:** [11-github-actions-deploy-action.yml](11-github-actions-deploy-action.yml). [azure/k8s-set-context](https://github.com/Azure/k8s-set-context) aynı kubeconfig'i kendisi üretir: Secret'ın içinden `token` ve `ca.crt` alanlarını okur. Adında "azure" geçer ama Azure'a özel değildir. Context'e namespace yazmaz, bu yüzden komutlarda `-n week7-lab` verilir:

```yaml
      - name: Cluster'a bağlan
        uses: azure/k8s-set-context@v5
        with:
          method: service-account
          k8s-url: ${{ secrets.K8S_SERVER }}
          k8s-secret: ${{ secrets.K8S_SECRET }}

      - name: Deploy
        run: |
          kubectl set image deployment/api-client client=$IMAGE:$TAG -n week7-lab
          kubectl rollout status deployment/api-client -n week7-lab --timeout=120s
```

Role, workflow'un çalıştırdığı komutlara göre yazılır. Yetki eksikse adım 403 Forbidden ile durur:

| Workflow komutu | Gereken yetki |
|---|---|
| `kubectl set image deployment/...` | `deployments`: `get`, `patch` |
| `kubectl rollout status deployment/...` | `deployments`: `get`, `list`, `watch` |
| `kubectl apply -f deployment.yaml` | `deployments`: `get`, `create`, `patch` |
| `kubectl apply -f service.yaml` | `services`: `get`, `create`, `patch` |
| `kubectl create secret ... \| kubectl apply -f -` | `secrets`: `get`, `create`, `patch` |
| `kubectl get nodes` | Role ile verilemez, ClusterRole gerekir. Workflow'dan çıkarılır |

Token sızarsa Secret silinir, token anında geçersiz olur. Secret yeniden oluşturulunca yeni token üretilir:

```bash
kubectl delete secret github-deployer-token -n week7-lab
```

## Hangi bağlama, hangi kapsam

| Rol | Bağlama | Yetkinin geçerli olduğu yer |
|---|---|---|
| Role | RoleBinding | Sadece o namespace |
| ClusterRole | RoleBinding | Sadece RoleBinding'in namespace'i |
| ClusterRole | ClusterRoleBinding | Tüm cluster |
| Role | ClusterRoleBinding | Geçersiz |

## Dikkat edilecekler

- En az yetki: uygulamaya sadece ihtiyacı olan kaynak ve verb verilir. `resources: ["*"]` ve `verbs: ["*"]` kullanılmaz.
- `cluster-admin` uygulamaya veya CI/CD hattına verilmez. Token sızarsa tüm cluster gider.
- Kubeconfig ve token dosyaları repoya commit edilmez. Sadece GitHub secret'ı olarak saklanır.
- Her uygulamaya ayrı ServiceAccount. `default` ServiceAccount'a yetki verilirse namespace'teki tüm Pod'lar o yetkiyi alır.
- `secrets` için `get`/`list` yetkisi tüm Secret içeriklerini okutur. `resourceNames` ile tek bir Secret'a daraltılabilir.
- `pods/exec`, `pods/log`, `pods/portforward` ayrı alt kaynaklardır. `pods` yetkisi bunları kapsamaz.
- `roleRef` oluşturulduktan sonra değiştirilemez. Değiştirmek için binding silinip yeniden oluşturulur.
- Binding, var olmayan bir Role'e veya ServiceAccount'a yapılabilir, hata vermez. Yetki çalışmıyorsa adları kontrol et.
- .NET uygulamasında `KubernetesClient` kütüphanesi `KubernetesClientConfiguration.InClusterConfig()` ile aynı token dosyasını okur. Yetki yoksa `HttpOperationException` (403 Forbidden) fırlatır.
- [Private registry](../../week-6/PrivateRegistry/private-registry.md) dersindeki `imagePullSecrets` ServiceAccount'a da eklenebilir, o zaman her Pod'a ayrı yazmak gerekmez.

## Temizlik

```bash
kubectl delete -f 'RBAC/*.yaml' --ignore-not-found
```

`RBAC/` yerine `'RBAC/*.yaml'` yazılır, çünkü klasördeki `10-github-actions-deploy.yml` ve `11-github-actions-deploy-action.yml` manifest değildir ve kubectl onları okumaya çalışınca hata verir.
