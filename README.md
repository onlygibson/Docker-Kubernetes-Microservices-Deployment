# Microservices on Kubernetes

This project demonstrates a simple microservices application deployed on Kubernetes.

## Project Overview

The application consists of two services:

- **Frontend** – a simple user interface built with Node.js
- **Backend** – an API service built with Node.js and Express

The frontend communicates with the backend through a Kubernetes service.

## Tools and Technologies

- Docker
- Kubernetes
- Node.js
- Express
- kubectl
- Docker Desktop Kubernetes

## Project Structure

```bash
microservices-k8s/
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js / index.html
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
└── k8s/
    ├── backend-deployment.yaml
    ├── backend-service.yaml
    ├── frontend-deployment.yaml
    └── frontend-service.yaml

