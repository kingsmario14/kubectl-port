# kubectl-port
cd ~/k8s
cat > README.md <<'EOF'
# Kubernetes Frontend and Backend Assignment

Two services connected inside a kind cluster. A frontend of 3 nginx pods forwards requests to a backend of 2 httpd pods, and a busybox pod is used to test the connection.

## Architecture

    You (browser) -> frontend-service -> 3 nginx pods -> backend-service -> 2 httpd pods

| Component | Kind | Replicas | Image |
|---|---|---|---|
| frontend | Deployment | 3 | nginx:1.27 |
| frontend-service | Service (ClusterIP) | - | port 80 |
| backend | Deployment | 2 | httpd:2.4 |
| backend-service | Service (ClusterIP) | - | port 80 |
| busybox | Pod | 1 | busybox:1.36 |

## How the connection works

- The backend page is stored in a ConfigMap (`backend-html`) and mounted into httpd's `htdocs` folder at `/usr/local/apache2/htdocs`.
- The frontend nginx config is stored in a ConfigMap (`frontend-conf`) and mounted at `/etc/nginx/conf.d/default.conf`.
- That config contains `proxy_pass http://backend-service:80;`, which sends every request to the backend Service by its DNS name.
- Services find their pods through matching labels (`app: frontend`, `app: backend`).

## Files

| File | Purpose |
|---|---|
| backend.yml | Backend ConfigMap, Deployment and Service |
| frontend.yml | Frontend ConfigMap, Deployment and Service |
| busybox.yml | Test pod |
| default.conf | nginx proxy settings |

## Run it

    kind create cluster --name dev
    kubectl apply -f backend.yml
    kubectl apply -f frontend.yml
    kubectl apply -f busybox.yml
    kubectl get pods

All pods should show `Running`: 3 frontend, 2 backend, 1 busybox.

## Test the connection

From inside the cluster with busybox:

    kubectl exec -it busybox -- sh
    wget -qO- http://backend-service
    wget -qO- http://frontend-service
    exit

Both calls should return the backend page.

From the browser, using port-forward:

    kubectl port-forward svc/frontend-service 8080:80

Open http://localhost:8080 to see the page from the httpd backend, served through nginx.

## Useful commands

| Task | Command |
|---|---|
| List pods | kubectl get pods |
| List services | kubectl get svc |
| Check a service found its pods | kubectl get endpoints |
| Pod details and events | kubectl describe pod POD-NAME |
| Logs | kubectl logs POD-NAME |
| Dry run a file | kubectl apply --dry-run=client -f FILE.yml |
| Delete everything | kubectl delete -f backend.yml -f frontend.yml -f busybox.yml |

## Lessons learned

- `Deployment`, `Service` and `ConfigMap` need capital letters. `apiVersion` has a capital V.
-
