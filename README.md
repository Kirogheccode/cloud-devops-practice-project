# Cloud DevOps Practice Project

I use this repository to work through Waleed Darwesh's Cloud DevOps Guided Capstone. The exercises use the iVolve DevOps Roadmap app as a sample workload for practicing how to package and run a multi-service application. [Guided capstone](https://github.com/Waleeddarwesh/CloudDevOpsProject-Guided) · [Reference implementation](https://github.com/Waleeddarwesh/CloudDevOpsProject) · [Sample application](https://github.com/Ibrahim-Adel15/iVolveFinalProject)

## Docker exercises

The Express frontend calls a Flask API for sign-up and login and a Spring Boot API for roadmap topics. The Flask service stores user accounts in MySQL.

I worked on the frontend and authentication Dockerfiles, using multi-stage builds, non-root users, and health checks. The authentication image installs Python dependencies from wheels and runs Flask through Gunicorn. [Frontend Dockerfile](workspace/src/frontend/Dockerfile) · [Authentication Dockerfile](workspace/src/auth-service/Dockerfile)

## Course materials

The original course introduction and module map are in [GUIDE.md](GUIDE.md). Individual walkthroughs are in [guides/](guides/).
