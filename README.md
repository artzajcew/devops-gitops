# demo-web · Kubernetes и GitOps

ПР № 15. Argo CD читает ветку main, каталог k8s. Service выбирает готовые Pod по метке app=demo-web. Образ Nginx создаёт index.html из APP_VERSION при запуске.

## Первый запуск в пустом окружении

Нужны Docker с Linux-контейнерами, k3d 5.x и kubectl 1.35.x. Выполняйте из корня репозитория в Bash. Установку Argo CD выполняйте только в выделенном кластере.

```bash
export PATH="$HOME/.local/bin:$PATH"
k3d cluster create devops15 --servers 1 --agents 0 --image rancher/k3s:v1.35.9-k3s1 --api-port 127.0.0.1:6550 --k3s-arg '--disable=traefik@server:0' --k3s-arg '--disable=servicelb@server:0' --wait --timeout 180s
kubectl config use-context k3d-devops15
test "$(kubectl config current-context)" = k3d-devops15 || exit 1
docker pull nginx:1.31.10-alpine
k3d image import nginx:1.31.10-alpine -c devops15
kubectl create namespace devops-demo
kubectl -n devops-demo apply --dry-run=server -f k8s/
kubectl -n devops-demo apply -f k8s/
kubectl -n devops-demo rollout status deployment/demo-web --timeout=180s
curl -fL https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.1/manifests/install.yaml -o /tmp/devops15-argocd.yaml
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f /tmp/devops15-argocd.yaml
kubectl wait --for=condition=Established crd/applications.argoproj.io --timeout=120s
kubectl -n argocd rollout status deployment/argocd-server --timeout=300s
kubectl -n argocd rollout status deployment/argocd-repo-server --timeout=300s
kubectl -n argocd rollout status statefulset/argocd-application-controller --timeout=300s
kubectl apply -f argocd/application.yml
```

Далее редактируйте k8s через Git. После push дождитесь автоматической синхронизации. Для отмены последнего ошибочного коммита выполните git revert --no-edit HEAD и git push.

## Возобновление и защита

```bash
export PATH="$HOME/.local/bin:$PATH"
cd ~/devops-gitops
k3d cluster start devops15
kubectl config use-context k3d-devops15
test "$(kubectl config current-context)" = k3d-devops15 || exit 1
kubectl wait --for=condition=Ready nodes --all --timeout=180s
kubectl get nodes
kubectl -n devops-demo rollout status deployment/demo-web --timeout=180s
kubectl -n devops-demo get deploy,rs,pods,svc,endpointslice
kubectl -n argocd get pods
kubectl -n argocd get application demo-web -o custom-columns=SYNC:.status.sync.status,HEALTH:.status.health.status,REVISION:.status.sync.revision
git rev-parse HEAD
kubectl -n devops-demo exec deployment/demo-web -- wget -qO- http://demo-web/
```

В двух отдельных терминалах после проверки контекста запустите по одной команде.

```bash
kubectl -n devops-demo port-forward --address 127.0.0.1 svc/demo-web 8080:80
kubectl -n argocd port-forward --address 127.0.0.1 svc/argocd-server 8081:443
```

Проверьте приложение командой `curl --fail http://127.0.0.1:8080/`. Интерфейс Argo CD доступен по https://127.0.0.1:8081 с локальным самоподписанным сертификатом. Остановите оба проброса через Ctrl+C и выполните `k3d cluster stop devops15`. Кластер сохранится.
