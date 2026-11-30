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
