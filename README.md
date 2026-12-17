# Enterprise Self-Service DevOps Platform on AWS

A cloud-native DevOps project demonstrating infrastructure provisioning, containerization, Kubernetes deployment, GitOps-based application delivery, monitoring, and alerting using AWS and open-source DevOps tools.

## Project Overview

The Enterprise Self-Service DevOps Platform is a Flask-based application deployed on Amazon EKS. The infrastructure is provisioned using Terraform, application images are stored in Amazon ECR, and Argo CD manages Kubernetes deployments using GitOps.

Prometheus collects application and infrastructure metrics, while Grafana provides monitoring dashboards.

## Architecture

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Application Repository]
    B --> C[Docker Image Build]
    C --> D[Amazon ECR]
    A --> E[GitOps Repository]
    F[Terraform] --> G[AWS VPC and Networking]
    G --> H[Amazon EKS Cluster]
    D --> H
    E --> I[Argo CD]
    I --> H
    H --> J[Flask Application Pods]
    J --> K[Prometheus]
    K --> L[Grafana Dashboards]
    K --> M[Prometheus Alert Rules]
```

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud | AWS |
| Infrastructure as Code | Terraform |
| Containerization | Docker |
| Container Orchestration | Kubernetes, Amazon EKS |
| Container Registry | Amazon ECR |
| GitOps | Argo CD |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Application | Python, Flask, Gunicorn |
| Testing | Pytest |
| Version Control | Git, GitHub |


## AWS Infrastructure

- Custom AWS VPC
- Public and private subnets
- NAT Gateway
- Amazon EKS cluster
- EKS managed node group
- Amazon ECR repository

## Application Features

The Flask application provides the following endpoints:

| Endpoint | Purpose |
|---|---|
| `/` | Application information |
| `/health` | Application health check |
| `/version` | Application version |
| `/metrics` | Prometheus metrics endpoint |

- Built using Python and Flask.
- Runs using Gunicorn.
- Includes automated tests using Pytest.
- Exposes application metrics for Prometheus monitoring.

## GitOps Deployment

- Kubernetes manifests maintained in a dedicated GitOps repository.
- Argo CD continuously monitors the Git repository.
- Automated synchronization of Kubernetes resources.
- Self-healing enabled through Argo CD.
- Application health and synchronization status monitored through Argo CD.
- Application deployed in the `platform-demo` namespace.

## Monitoring and Observability

Prometheus collects application and Kubernetes metrics, while Grafana provides monitoring dashboards.

### Application Monitoring

- Application Request Rate (RPS)
- HTTP Status Code Breakdown
- P95 Application Request Latency
- Application Pod Scrape Health

### Infrastructure Monitoring

- EKS Node CPU Usage
- EKS Node Memory Usage
- Kubernetes Pod Health
- EKS Node Health

- Prometheus scrapes application metrics from the `/metrics` endpoint.
- Grafana uses Prometheus as its data source.

## Alerting

Configured Prometheus alert rules:

| Alert Name | Condition |
|---|---|
| ApplicationDown | All application monitoring targets are down |
| HighErrorRate | HTTP 5xx error rate exceeds 5% |
| HighLatency | P95 request latency exceeds 1 second |

- Alert rules are configured through Prometheus Helm values.
- Prometheus evaluates alert conditions.
- Alertmanager notification delivery is not configured.


## Deployment Status

- Amazon EKS cluster is active.
- Three application replicas configured.
- Argo CD application status: Synced.
- Argo CD application health: Healthy.
- Prometheus application targets verified as UP.
- Grafana monitoring dashboards configured.
- Prometheus alert rules loaded successfully.

## GitHub Repository

**GitOps Repository:**  
https://github.com/nishant-gupta7456/enterprise-devops-gitops

## Learning Outcomes

- AWS infrastructure provisioning using Terraform.
- Containerization using Docker.
- Kubernetes application deployment on Amazon EKS.
- GitOps implementation using Argo CD.
- Application and infrastructure monitoring using Prometheus.
- Grafana dashboard configuration.
- Prometheus alert rule configuration.
- Troubleshooting cloud-native applications.

## Disclaimer

This project is developed for hands-on DevOps learning and portfolio demonstration. Running AWS resources may incur charges.
