# 🚀 Cloud-Native Platform - Enterprise DevOps Ecosystem

> **Production-grade microservices architecture on Kubernetes with complete CI/CD automation, observability, and infrastructure as code.**

[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)](https://spring.io/projects/spring-boot)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Architecture](#-architecture)
- [Repository Structure](#-repository-structure)
- [Technology Stack](#-technology-stack)
- [Key Features](#-key-features)
- [Deployment Flow](#-deployment-flow)
- [Getting Started](#-getting-started)
- [Observability](#-observability)
- [High Availability](#-high-availability)

---

## 🎯 Overview

This project is a **complete cloud-native platform** built from scratch, demonstrating enterprise-level DevOps practices across **8 interconnected repositories**. It showcases the full lifecycle of modern application development, from infrastructure provisioning to deployment, monitoring, and scaling.

**What makes this unique:**
- 🏗️ **Complete infrastructure automation** with Terraform, Ansible, and Packer
- ☸️ **Production-grade Kubernetes** cluster with high availability
- 🔄 **Full CI/CD pipeline** using Jenkins and GitHub Actions
- 📊 **Enterprise observability** with ELK stack and Prometheus/Grafana
- 🎯 **Microservices architecture** with event-driven patterns
- 🔐 **Security best practices** with private topology and VPC peering

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     CI/CD AUTOMATION LAYER                       │
│  GitHub Actions → Packer → Ansible → Jenkins → Deploy           │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                   AWS INFRASTRUCTURE (Terraform)                 │
│  ┌────────────────────┐         ┌──────────────────┐           │
│  │ Kubernetes Cluster │◄────────┤  VPC Peering     │           │
│  │  - 3 Masters (HA)  │         │                  │           │
│  │  - 3 Workers       │         │  ┌────────────┐  │           │
│  │  - Multi-AZ        │◄────────┼─►│ RDS Postgres│ │           │
│  └────────────────────┘         │  └────────────┘  │           │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    APPLICATION SERVICES (Helm)                   │
│  ┌──────────────┐    ┌──────────────┐    ┌─────────────────┐  │
│  │ webapp-db    │───►│   webapp     │───►│  elastic-app    │  │
│  │ (Liquibase)  │    │ (Spring Boot)│    │ (Log Indexing)  │  │
│  └──────────────┘    └──────────────┘    └─────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│              OBSERVABILITY STACK (Prometheus + ELK)              │
│  Monitoring: Prometheus → Grafana                               │
│  Logging: Fluentd → Elasticsearch → Kibana                      │
│  Events: Kafka + Zookeeper (3 replicas each)                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📦 Repository Structure

This platform consists of 8 specialized repositories, each serving a specific purpose:

### **Infrastructure & Automation**

| Repository | Purpose | Technologies |
|------------|---------|--------------|
| **[iac](https://github.com/cyse7125-fall2022-group04/iac)** | Core infrastructure provisioning | Terraform, kOps, AWS VPC |
| **[ami-jenkins](https://github.com/cyse7125-fall2022-group04/ami-jenkins)** | Golden AMI creation for Jenkins | Packer, GitHub Actions |
| **[infra-jenkins](https://github.com/cyse7125-fall2022-group04/infra-jenkins)** | Jenkins infrastructure automation | Ansible, AWS EC2 |
| **[Infrastructure-Helm-Chart](https://github.com/cyse7125-fall2022-group04/Infrastructure-Helm-Chart)** | Platform services deployment | Helm, Prometheus, ELK, Kafka |

### **Application Services**

| Repository | Purpose | Technologies |
|------------|---------|--------------|
| **[webapp](https://github.com/cyse7125-fall2022-group04/webapp)** | Main Spring Boot application | Java, Spring Boot, Docker |
| **[webapp-db](https://github.com/cyse7125-fall2022-group04/webapp-db)** | Database migration service | Liquibase, PostgreSQL |
| **[elastic-app](https://github.com/cyse7125-fall2022-group04/elastic-app)** | Elasticsearch integration | Java, Spring Boot, Helm |

---

## 🔧 Technology Stack

<div align="center">

### Infrastructure & DevOps
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Packer](https://img.shields.io/badge/Packer-02A8EF?style=flat-square&logo=packer&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

### Cloud & CI/CD
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazon-aws&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)

### Observability
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)
![Kibana](https://img.shields.io/badge/Kibana-005571?style=flat-square&logo=kibana&logoColor=white)

### Application Stack
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apache-kafka&logoColor=white)

</div>

---

## ✨ Key Features

### 🏗️ **Infrastructure as Code**
- **Terraform** for AWS resource provisioning (VPC, subnets, RDS, S3)
- **kOps** for Kubernetes cluster management
- **Ansible** for configuration management and Jenkins setup
- **Packer** for building immutable AMI images

### ☸️ **Production Kubernetes**
- High-availability cluster with 3 master nodes
- Multi-AZ deployment across `us-east-1a`, `us-east-1b`, `us-east-1c`
- Auto-scaling worker nodes
- Private topology with bastion host access
- VPC peering for secure database connectivity

### 🔄 **Complete CI/CD Pipeline**
- GitHub Actions for AMI building
- Jenkins for application builds and deployments
- Maven-based Java builds
- Docker image creation and registry push
- Automated Helm deployments to Kubernetes

### 📊 **Enterprise Observability**
- **Prometheus** for metrics collection and alerting
- **Grafana** for visualization dashboards
- **ELK Stack** (Elasticsearch, Fluentd, Kibana) for centralized logging
- **Metrics Server** for Kubernetes resource metrics

### 🎯 **Microservices Architecture**
- Separate services for API, database migrations, and log indexing
- Event-driven communication with Apache Kafka
- Service discovery via Kubernetes DNS
- Zero-downtime deployments with rolling updates

### 🔐 **Security & Compliance**
- Private Kubernetes cluster topology
- Bastion host for administrative access
- VPC peering for controlled network communication
- Secrets management with Kubernetes Secrets
- Network policies ready for service mesh integration

---

## 🚀 Deployment Flow

### 1️⃣ **Infrastructure Setup**
```bash
# Build Jenkins AMI
packer build -var-file='vars.json' ami.json

# Provision Jenkins infrastructure
ansible-playbook networking/networking-setup-playbook.yml

# Deploy Kubernetes cluster
terraform init && terraform apply
kops create cluster --name=prod.k8s.local --state=s3://kops-state
```

### 2️⃣ **Platform Services**
```bash
# Deploy observability stack
helm install prometheus prometheus-community/prometheus
helm install grafana grafana/grafana
kubectl apply -f ELK-stack/

# Deploy Kafka
helm install kafka bitnami/kafka
helm install zookeeper bitnami/zookeeper
```

### 3️⃣ **Application Deployment**
```bash
# Database migrations
kubectl apply -f webapp-db/

# Deploy main application
helm install webapp ./webapp/helm/
helm install elastic-app ./elastic-app/helm/
```

### 4️⃣ **Verify Deployment**
```bash
# Check pods
kubectl get pods -n production

# Access Grafana
kubectl port-forward svc/grafana 3000:80

# Access Kibana
kubectl port-forward svc/kibana 5601:5601
```

---

## 📈 Observability

### **Metrics & Monitoring**
- **Prometheus** scrapes metrics from all services every 30 seconds
- **Grafana dashboards** provide real-time visualization
- Custom alerts for CPU, memory, disk, and application-specific metrics
- **Metrics Server** enables horizontal pod autoscaling

### **Centralized Logging**
- **Fluentd** aggregates logs from all containers
- **Elasticsearch** indexes logs for fast searching
- **Kibana** provides powerful log visualization and analysis
- Log retention policies for compliance

### **Event Streaming**
- **Kafka** handles asynchronous event processing
- Topic-based message routing
- Consumer groups for scalable message processing
- **Zookeeper** cluster for Kafka coordination

---

## 🏆 High Availability

### **Cluster Design**
- ✅ **3 Master Nodes** - Control plane redundancy
- ✅ **3 Worker Nodes** - Application workload distribution
- ✅ **Multi-AZ Deployment** - Protection against zone failures
- ✅ **Auto-scaling** - Dynamic resource allocation
- ✅ **Load Balancing** - AWS ALB for traffic distribution

### **Database Reliability**
- ✅ **RDS PostgreSQL** - Managed database with automated backups
- ✅ **Multi-AZ RDS** - Synchronous replication
- ✅ **Automated Snapshots** - Point-in-time recovery
- ✅ **Connection Pooling** - Efficient resource utilization

### **Application Resilience**
- ✅ **Health Checks** - Liveness and readiness probes
- ✅ **Rolling Updates** - Zero-downtime deployments
- ✅ **Pod Disruption Budgets** - Maintain availability during updates
- ✅ **Resource Limits** - Prevent resource exhaustion

---

## 📊 Project Highlights

| Metric | Value |
|--------|-------|
| **Repositories** | 8 interconnected repos |
| **Infrastructure Tools** | Terraform, Ansible, Packer, Helm, kOps, Docker |
| **Programming Languages** | Java, Shell, HCL |
| **AWS Services** | EC2, VPC, RDS, S3, EBS, ALB, Route53 |
| **Availability Zones** | 3 (Multi-AZ HA) |
| **Core Services** | 6+ microservices |
| **Automation Level** | 100% (zero manual setup) |
| **Container Orchestration** | Production Kubernetes cluster |

---

## 🎓 What This Demonstrates

This project showcases **senior-level DevOps/SRE capabilities**:

- ✅ **Infrastructure as Code** - Complete automation with multiple IaC tools
- ✅ **Container Orchestration** - Production Kubernetes with HA design
- ✅ **CI/CD Mastery** - Multi-stage automated pipelines
- ✅ **Cloud Architecture** - AWS best practices and multi-AZ design
- ✅ **Observability** - Enterprise-grade monitoring and logging
- ✅ **Microservices** - Event-driven architecture with Kafka
- ✅ **Database Management** - Automated migrations and HA setup
- ✅ **Security** - Private networks, VPC peering, secrets management
- ✅ **Scalability** - Auto-scaling and load balancing
- ✅ **Reliability** - 99.9% uptime design with fault tolerance

---

## 🤝 Contributing

This is a portfolio/demonstration project showcasing enterprise DevOps practices. While it's not actively maintained for production use, feel free to:

- ⭐ Star the repositories if you find them helpful
- 🔄 Fork and adapt for your own learning
- 📝 Open issues for questions or discussions
- 💡 Suggest improvements or optimizations

---

## 📧 Contact

**Aravind Polepeddi**
- 📧 Email: polepeddiaravind@gmail.com
- 💼 LinkedIn: [linkedin.com/in/aravind-polepeddi](https://www.linkedin.com/in/aravind-polepeddi)
- 🐱 GitHub: [github.com/aravindpolepeddi](https://github.com/aravindpolepeddi)

---

## 📄 License

This project is for educational and portfolio purposes. Individual components may be subject to their respective open-source licenses.

---

<div align="center">

**Built with ❤️ using modern DevOps practices**

*Demonstrating enterprise-grade cloud-native architecture*

</div>
