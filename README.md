# Kubernetes и GitOps — практическая работа №15

Отдельный локальный кластер k3d devops15 (K3s v1.35.9-k3s1), готовый образ
nginx:1.31.10-alpine и Argo CD 3.6.1. Сборка образа, GitHub Actions и VM не нужны.
Argo CD читает публичную ветку main по HTTPS без PAT, repository Secret и webhook.

## Структура

- k8s/deployment.yml: demo-web, две реплики, readinessProbe и лимиты CPU/RAM.
- k8s/service.yml: ClusterIP с selector app=demo-web.
- argocd/application.yml: источник main/k8s, namespace devops-demo,
  auto-sync, selfHeal=true, prune=false.

## Первоначальное развёртывание

Нужны работающий Docker с Linux-контейнерами, k3d 5.x и kubectl 1.35.x.
Проверьте свободный порт API 6550. Не подключайте к учебному Argo CD другие кластеры.

```bash
k3d cluster create devops15 --servers 1 --agents 0 \
  --image rancher/k3s:v1.35.9-k3s1 --api-port 127.0.0.1:6550 \
  --k3s-arg '--disable=traefik@server:0' \
  --k3s-arg '--disable=servicelb@server:0' --wait --timeout 180s
kubectl config use-context k3d-devops15
kubectl config current-context
kubectl --context k3d-devops15 get nodes
docker pull nginx:1.31.10-alpine
k3d image import nginx:1.31.10-alpine -c devops15
kubectl --context k3d-devops15 create namespace devops-demo
kubectl --context k3d-devops15 -n devops-demo apply --dry-run=server -f k8s/
kubectl --context k3d-devops15 -n devops-demo apply -f k8s/
```

Для изоляции kubeconfig можно использовать отдельный файл вне репозитория,
полученный командой k3d kubeconfig get devops15, и указать KUBECONFIG.
Исходный kubeconfig существующих кластеров не требуется изменять.

```bash
curl --fail --location \
  https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.1/manifests/install.yaml \
  -o /tmp/devops15-argocd.yaml
kubectl --context k3d-devops15 create namespace argocd
kubectl --context k3d-devops15 apply -n argocd --server-side --force-conflicts \
  -f /tmp/devops15-argocd.yaml
kubectl --context k3d-devops15 -n argocd rollout status deployment/argocd-server --timeout=300s
kubectl --context k3d-devops15 apply -f argocd/application.yml
```

Перед применением Application убедитесь, что repoURL содержит ваш публичный
репозиторий. --force-conflicts используется только в этом выделенном кластере.
После подключения Argo CD изменения приложения вносятся через Git; ручной apply
для обновления приложения не используется.

## Проверка и доступ

```bash
kubectl --context k3d-devops15 -n devops-demo get deploy,rs,pods,svc
kubectl --context k3d-devops15 -n devops-demo get endpointslice \
  -l kubernetes.io/service-name=demo-web
kubectl --context k3d-devops15 -n devops-demo port-forward \
  --address 127.0.0.1 svc/demo-web 8080:80
# В другом терминале:
curl --fail http://127.0.0.1:8080/
kubectl --context k3d-devops15 -n devops-demo exec deployment/demo-web \
  -- wget -qO- http://demo-web/
```

Для Argo CD запустите в отдельном терминале port-forward на loopback:

```bash
kubectl --context k3d-devops15 -n argocd port-forward \
  --address 127.0.0.1 svc/argocd-server 8081:443
```

Адрес https://127.0.0.1:8081, логин admin. Начальный пароль читается локально
из argocd-initial-admin-secret и не включается в Git. Сертификат локальный,
самоподписанный; глобально отключать TLS-проверку не требуется.

## Учебные эксперименты

1. Измените только APP_VERSION в Git с 1.0.0 на 1.1.0, commit/push.
   Дождитесь автоматической синхронизации нового SHA без Sync и kubectl apply.
2. Намеренно выполните scale deployment/demo-web --replicas=1 и наблюдайте,
   как self-heal восстановит replicas=2 из Git без нового коммита.
3. В отдельном коммите замените образ на nginx:devops-nonexistent-15.
   После получения этого SHA проверьте Events с ErrImagePull/ImagePullBackOff.
   Отмените именно этот коммит через git revert и отправьте новый SHA.
   Не исправляйте образ через kubectl set image.

После каждого rollout перезапускайте port-forward, если выбранный Pod заменён.
Synced означает соответствие Git, Healthy — состояние ресурсов; дополнительно
нужен HTTP-ответ. Service сохраняется при смене Pod и ReplicaSet.

## Завершение и возобновление

Остановите оба port-forward и выполните k3d cluster stop devops15.
Для продолжения: k3d cluster start devops15, выберите контекст k3d-devops15,
проверьте Ready и Pod, затем откройте пробросы портов заново.
Кластер не удаляйте до окончания КР №4. Kubeconfig, пароли и Secrets не публикуются.
Prometheus на VM из ПР №14 не собирает метрики этого кластера автоматически.
