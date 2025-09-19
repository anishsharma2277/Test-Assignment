Test-Assignment

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Introduction

When I started working on this assignment, my goal was clear: I wanted to treat it as a real DevOps workflow instead of just a coding exercise. That meant designing everything step by step — from building a backend, to containerizing it, to setting up automation with CI, and finally preparing it for Kubernetes deployment using Helm.

My thought process throughout was to keep the setup simple, reproducible, and close to real-world best practices, so that anyone reviewing it can immediately understand my approach.

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Backend Service

The first step I focused on was creating a simple backend service. For this, I chose Python with FastAPI because it is lightweight, fast, and automatically provides Swagger documentation, which makes testing APIs straightforward.

To persist data, I went with MySQL. The schema I created was minimal but effective: a single users table with three fields — id, name, and email.

The APIs were designed to cover all CRUD operations:

Add a new user (POST /users)

Retrieve all users or by ID (GET /users and GET /users/{id})

Update a user (PUT /users/{id})

Delete a user (DELETE /users/{id})

This gave me a working backend that could act as the foundation for the DevOps workflows.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Containerization

Once the service was ready, my next step was to containerize it. I wrote a Dockerfile to define the application container.

To make local development simple, I also created a docker-compose.yml file that brings up both the FastAPI app and the MySQL database with a single command. This allows the stack to run without complex setup.

Some of the key commands I used during this step were:

docker build -t my-fastapi-app .
docker-compose up --build


By doing this, the backend and database could run seamlessly together in isolated containers.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
CI Pipeline

After containerization, I wanted to make sure that every code change would automatically trigger a build and publish a Docker image. For this, I implemented a GitHub Actions pipeline.

The pipeline is configured to run whenever I push to the main branch. Its main responsibilities are:

Check out the code.

Build the Docker image.

Push the image to Docker Hub.

Example of what happens inside the pipeline:

docker build -t my-dockerhub-username/fastapi-app:latest .
docker push my-dockerhub-username/fastapi-app:latest


This guarantees that the latest version of the application is always available as a container image.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Kubernetes Deployment with Helm

Once CI was in place, I worked on preparing the deployment for Kubernetes. Instead of writing raw manifests, I decided to create a Helm chart, because it makes management and upgrades easier.

The chart contains:

A Deployment manifest for pods.

A Service manifest for networking.

A ConfigMap for environment variables.

If I had access to a running cluster, I would use commands like:

helm install myapp ./helm-chart
kubectl get pods
kubectl get svc


This structure ensures the app is portable and can be deployed in any Kubernetes cluster with minimal changes.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
CD and Observability

While I could not fully implement these due to environment limitations, I thought about how I would extend the setup in a real-world scenario:

ArgoCD for Continuous Deployment with a GitOps approach.

Prometheus + Grafana for monitoring metrics and building dashboards.

EFK/ELK stack for centralized log management.

Alerts to notify about pod crashes, failed requests, or high error rates.

These additions would complete the DevOps lifecycle for production use.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Repository Structure

To keep everything organized, I maintained the following structure:

app/ → FastAPI backend code

Dockerfile → Container definition

docker-compose.yml → Local setup with MySQL

.github/workflows/ci.yml → GitHub Actions workflow for CI

helm-chart/ → Helm chart for Kubernetes deployment

README.md → Documentation of my approach

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

How to Run

For local setup using Docker Compose:

docker-compose up --build


The API documentation will be available at:
http://localhost:8000/
For Kubernetes deployment using Helm:

helm install myapp ./helm-chart
kubectl get pods

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Conclusion

In conclusion, this assignment reflects my ability to handle end-to-end DevOps tasks. I was able to:

Design and implement a backend service.

Containerize the application and database.

Automate builds and image publishing with CI.

Prepare Kubernetes deployment with Helm.

Think about scaling the workflow further with CD and observability.

My focus was on making the solution modular, simple, and extendable, while demonstrating how I approach real-world DevOps problems step by step.
