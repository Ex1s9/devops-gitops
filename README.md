# GitOps для demo-web

Практическая работа №15. В одноузловом кластере k3d-devops15 две реплики Nginx отвечают через Service demo-web в пространстве имён devops-demo.

Argo CD отслеживает каталог `k8s/` в ветке `main`. Манифест приложения находится в `argocd/application.yml`. Автоматическая синхронизация и self-heal включены, автоматическое удаление отключено.

## Проверка на подготовленном кластере

```bash
kubectl config current-context
kubectl -n argocd get application demo-web
kubectl -n devops-demo get deploy,rs,pods,svc
kubectl -n devops-demo port-forward --address 127.0.0.1 svc/demo-web 8080:80
```

В другом терминале выполните `curl --fail http://127.0.0.1:8080/`. Для завершения проброса нажмите Ctrl+C.
