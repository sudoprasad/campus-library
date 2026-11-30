# Campus Library Deployment

## Part 1 - Repository
- Initialized Git repository.
- Created main and deploy branches.
- Pushed both branches to GitHub.


## Part 2 - Dockerfiles

Commands:
docker build -t library-backend:v1 ./backend
docker build -t library-frontend:v1 ./frontend

Images created successfully.


## Part 3 - Deploy.md Output
NAME               IMAGE                     COMMAND                  SERVICE    CREATED         STATUS                   PORTS
library-backend    campus-library-backend    "docker-entrypoint.s…"   backend    3 minutes ago   Up 2 minutes             5001/tcp
library-db         postgres:17-alpine        "docker-entrypoint.s…"   db         3 minutes ago   Up 3 minutes (healthy)   5432/tcp
library-frontend   campus-library-frontend   "/docker-entrypoint.…"   frontend   3 minutes ago   Up 2 minutes             0.0.0.0:8080->80/tcp, [::]:8080->80/tcp


## Part 4 - Docker Hub
Backend image:
sudoprasad/library-backend:v1

Frontend image:
sudoprasad/library-frontend:v1

Both images pushed successfully and repositories are public.

## Part 5 - K8s
kubectl create secret generic db-secret \
  --from-literal=DB_USER=librarian \
  --from-literal=DB_PASSWORD='<password>'
  
kubectl describe secret db-secret
Name:         db-secret
Namespace:    default
Labels:       <none>
Annotations:  <none>

Type:  Opaque

Data
====
DB_PASSWORD:  14 bytes
DB_USER:      9 bytes


> kubectl get pods -o wide
NAME                        READY   STATUS    RESTARTS   AGE     IP           NODE              NOMINATED NODE   READINESS GATES
backend-66f476996c-hbbtk    1/1     Running   0          4m20s   10.244.2.2   desktop-worker2   <none>           <none>
backend-66f476996c-x4gvk    1/1     Running   0          4m20s   10.244.1.4   desktop-worker    <none>           <none>
db-656d85d7b6-p9szq         1/1     Running   0          6m34s   10.244.1.3   desktop-worker    <none>           <none>
frontend-69d79954c5-7kvff   1/1     Running   0          3m      10.244.2.3   desktop-worker2   <none>           <none>
frontend-69d79954c5-q2mcr   1/1     Running   0          3m      10.244.1.5   desktop-worker    <none>           <none>


## Part 6 - Persistence

Command:
kubectl delete pod -l app=db

Wait for replacement:
kubectl rollout status deployment/db

Verification:
curl http://localhost:8080/api/books

curl http://localhost:8080/api/books
[{"id":1,"title":"Wings of Fire","author":"A. P. J. Abdul Kalam","borrowed_by":"Ananya R"},{"id":2,"title":"The Guide","author":"R. K. Narayan","borrowed_by":null},{"id":3,"title":"Malgudi Days","author":"R. K. Narayan","borrowed_by":"Kiran S"},{"id":4,"title":"Operating System Concepts","author":"Silberschatz, Galvin, Gagne","borrowed_by":null},{"id":5,"title":"Computer Networks","author":"Andrew S. Tanenbaum","borrowed_by":"Meera P"},{"id":6,"title":"anotherbook","author":"new_author","borrowed_by":null}]

The previously added book was still present after
the database pod was recreated.


## Part 7 - Release v2 and Rollback

Changed backend/src/version.js to v2.

Built image:

docker build -t sudoprasad/library-backend:v2 ./backend

Pushed image:

docker push sudoprasad/library-backend:v2

Updated deployment:

kubectl apply -f k8s/backend-deployment.yaml

Verified Backend v2.

Rollout history before rollback:

> kubectl rollout history deployment/backend
deployment.apps/backend 
REVISION  CHANGE-CAUSE
1         <none>
2         <none>

Rollback:

kubectl rollout undo deployment/backend

Verified Backend v1.

Rollout history after rollback:

> kubectl rollout history deployment/backend
deployment.apps/backend 
REVISION  CHANGE-CAUSE
2         <none>
3         <none>

