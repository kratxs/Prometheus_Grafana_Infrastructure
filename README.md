#  Monitoring Stack Deployment with Terraform on AWS

##  Project Overview

This Terraform project automates the deployment of a complete monitoring infrastructure stack on AWS, consisting of **Prometheus** for metrics collection, **Grafana** for visualization, and **Node Exporter** for system metrics. The entire infrastructure is provisioned as code using Terraform.

##  Project Objectives

- **Automated Infrastructure**: Deploy a complete monitoring stack with a single command
- **Centralized Monitoring**: Collect and visualize system metrics from multiple sources
- **Cost-Effective**: Use t2.micro instances suitable for development/testing
- **Secure**: Implement proper network segmentation and security groups
- **Reproducible**: Infrastructure as Code ensures consistent deployments

##  Architecture Components

### **Networking Layer**
- **VPC**: Isolated network environment (10.0.0.0/16)
- **Public Subnet**: Hosts all EC2 instances with automatic public IP assignment
- **Internet Gateway**: Enables internet access for instances
- **Route Tables**: Configures routing for public internet access

### **Security Layer**
- **Security Group**: Controls inbound/outbound traffic with specific rules for:
  - SSH (22)
  - HTTP (80)
  - Prometheus (9090)
  - Node Exporter (9100)
  - Grafana (3000)

### **Compute Layer**
Three EC2 instances running Amazon Linux 2:

1. **Prometheus Server** (`prometheus`)
   - Metrics collection and storage
   - Accessible on port 9090
   - Scrapes metrics from Node Exporters

2. **Grafana Server** (`grafana`)
   - Data visualization and dashboards
   - Accessible on port 3000
   - Connects to Prometheus as data source

3. **Client Machine** (`client`)
   - Runs Node Exporter on port 9100
   - Provides system metrics to Prometheus
   - Can be scaled to multiple clients

## 🛠️ Technical Implementation

### **Terraform Configuration Files**

| File | Purpose |
|------|---------|
| `generate-key.tf` | Creates SSH key pair for instance access |
| `launch_infrastructure.tf` | Defines core infrastructure components |
| `provider.tf` | Configures AWS provider and backend |
| `var.tf` | Contains configurable variables |
| `output.tf` | Displays access URLs and SSH commands |

### **Automation Scripts**

| Script | Function |
|--------|----------|
| `prometheus_script.sh` | Installs and configures Prometheus server |
| `grafana_script.sh` | Installs and configures Grafana dashboard |
| `client_script.sh` | Installs Node Exporter for system metrics |
| `test.sh` | Alternative Prometheus installation script |
