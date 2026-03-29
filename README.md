# ☸️ Kubernetes Cluster on AWS — From Zero to Production

> **A complete, production-ready guide to deploying and managing Kubernetes on Amazon EKS.**  
> Covers IAM setup, VPC networking, cluster creation, deployments, auto scaling, monitoring, and cost control.

<div align="center">

![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.29-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![AWS EKS](https://img.shields.io/badge/AWS-EKS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![eksctl](https://img.shields.io/badge/eksctl-v0.186.0-00A896?style=for-the-badge)
![Helm](https://img.shields.io/badge/Helm-v3.x-0F1689?style=for-the-badge&logo=helm&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</div>

---

## 📋 Table of Contents

| # | Section |
|---|---------|
| [01](#01--what-is-kubernetes--why-aws-eks) | What is Kubernetes & Why AWS EKS? |
| [02](#02--architecture-overview) | Architecture Overview |
| [03](#03--prerequisites-checklist) | Prerequisites Checklist |
| [04](#04--aws-iam-setup) | AWS IAM Setup |
| [05](#05--install-all-cli-tools) | Install All CLI Tools |
| [06](#06--vpc--networking-setup) | VPC & Networking Setup |
| [07](#07--create-the-eks-cluster) | Create the EKS Cluster |
| [08](#08--node-groups-deep-dive) | Node Groups Deep Dive |
| [09](#09--connect-kubectl-to-cluster) | Connect kubectl to Cluster |
| [10](#10--deploy-a-production-application) | Deploy a Production Application |
| [11](#11--expose-via-load-balancer) | Expose via Load Balancer |
| [12](#12--auto-scaling-setup) | Auto Scaling Setup |
| [13](#13--monitoring--logging) | Monitoring & Logging |
| [14](#14--cleanup--cost-control) | Cleanup & Cost Control |

---

## 01 — What is Kubernetes & Why AWS EKS?

**Kubernetes (K8s)** is an open-source container orchestration platform that automates deployment, scaling, and management of containerized applications. Originally built by Google in 2014, it is now used by almost every major tech company in production environments.

**Amazon EKS (Elastic Kubernetes Service)** is AWS's fully managed Kubernetes service. This means you do not need to manage the Control Plane yourself — AWS handles it for you. You simply focus on your worker nodes and applications.

### Why Choose EKS?

| Feature | Benefit |
|---------|---------|
| 🔧 **Managed Control Plane** | AWS handles API server, etcd, scheduler — 99.95% SLA guarantee |
| ⚡ **AWS Native Integration** | IAM, VPC, ALB, CloudWatch, ECR — all seamlessly integrated |
| 📈 **Auto Scaling** | Cluster Autoscaler + Karpenter — nodes scale automatically with demand |
| 🔒 **Enterprise Security** | RBAC, IRSA, Secrets Manager — production-grade security built-in |

> **EKS vs Self-Managed Kubernetes:** With self-managed Kubernetes, you must set up the Control Plane yourself, manage etcd, and handle upgrades manually. EKS delegates all of this to AWS. For production workloads, EKS is always the better choice.

### 💰 EKS Pricing Breakdown

| Resource | Cost |
|----------|------|
| Cluster (Control Plane) | $0.10/hour per cluster (~$73/month) |
| Worker Nodes | EC2 instance pricing (e.g. `t3.medium` ≈ $0.0416/hour) |
| Fargate (serverless nodes) | Pay-per-use based on vCPU and memory |
| Data Transfer | Intra-AZ free · Cross-AZ $0.01/GB |

---

## 02 — Architecture Overview

Before diving into commands, understand the complete picture.

```
┌─────────────────────────── AWS CLOUD ───────────────────────────────┐
│  ┌────────────────────── VPC (10.0.0.0/16) ──────────────────────┐  │
│  │                                                                 │  │
│  │  [kubectl / eksctl] ───►   CONTROL PLANE  (Managed by AWS)     │  │
│  │   DevOps Engineer          kube-apiserver | etcd               │  │
│  │                            scheduler | controller-manager      │  │
│  │                                    │                           │  │
│  │       ┌────────────────────────────┼────────────────┐          │  │
│  │       ▼                            ▼                ▼          │  │
│  │  ┌── AZ-1a ──┐             ┌── AZ-1b ──┐    ┌── AZ-1c ──┐    │  │
│  │  │ Worker 1  │             │ Worker 3  │    │    ALB    │    │  │
│  │  │ Pod A | B │             │ Pod E | F │    │    ECR    │    │  │
│  │  │ Worker 2  │             │           │    │CloudWatch │    │  │
│  │  │ Pod C | D │             │           │    │           │    │  │
│  │  └───────────┘             └───────────┘    └───────────┘    │  │
│  └─────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### Control Plane Components

| Component | Role |
|-----------|------|
| `kube-apiserver` | REST API gateway — every `kubectl` command goes through here |
| `etcd` | Distributed key-value store — the brain and memory of the cluster |
| `kube-scheduler` | Decides which node a pod should run on |
| `kube-controller-manager` | Runs reconciliation loops (desired vs actual state) |
| `cloud-controller-manager` | Handles AWS-specific integrations (ELB, EBS, etc.) |

### Worker Node Components

| Component | Role |
|-----------|------|
| `kubelet` | Node agent that communicates with the control plane |
| `kube-proxy` | Manages network rules (iptables/IPVS) on each node |
| `containerd` | Container runtime responsible for pulling/running images |
| `VPC CNI` | AWS-native pod networking plugin |
| `CoreDNS` | Handles all DNS resolution within the cluster |

---

## 03 — Prerequisites Checklist

> ⚠️ Make sure everything below is ready before you start. Skipping any item leads to issues later.

| Requirement | Version | Check Command |
|-------------|---------|---------------|
| AWS Account | Active, billing enabled | `aws sts get-caller-identity` |
| AWS CLI | v2.x (latest) | `aws --version` |
| eksctl | v0.180.0+ | `eksctl version` |
| kubectl | v1.28+ (match cluster version) | `kubectl version --client` |
| Docker | v24+ | `docker --version` |
| Helm | v3.x | `helm version` |
| IAM Permissions | Admin or EKS-specific policies | AWS Console |
| Region Decision | e.g. `us-east-1`, `ap-south-1` | `aws configure get region` |

> ⚠️ **Match your kubectl version!** The `kubectl` version must be within ±1 minor version of your cluster's Kubernetes version. If your cluster runs `1.28` but kubectl is `1.25` — commands will fail.

---

## 04 — AWS IAM Setup

IAM is a straightforward step, but it causes the most mistakes. Both approaches are covered below.

### Option A: Quick Dev Setup (Admin User)

```bash
aws iam create-group --group-name EKS-Admins
aws iam attach-group-policy \
  --group-name EKS-Admins \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

aws iam add-user-to-group \
  --user-name your-username \
  --group-name EKS-Admins
```

### Option B: Production (Least Privilege Policy)

Save the following as `eks-admin-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "EKSClusterManagement",
    "Effect": "Allow",
    "Action": [
      "eks:*",
      "ec2:*",
      "iam:CreateRole",
      "iam:AttachRolePolicy",
      "iam:DetachRolePolicy",
      "iam:CreateInstanceProfile",
      "iam:AddRoleToInstanceProfile",
      "iam:PassRole",
      "iam:GetRole",
      "iam:CreateOpenIDConnectProvider",
      "iam:TagOpenIDConnectProvider",
      "cloudformation:*",
      "autoscaling:*",
      "elasticloadbalancing:*",
      "ssm:GetParameter"
    ],
    "Resource": "*"
  }]
}
```

```bash
aws iam create-policy \
  --policy-name EKSAdminPolicy \
  --policy-document file://eks-admin-policy.json
# Save the policy ARN from the output
# "Arn": "arn:aws:iam::123456789012:policy/EKSAdminPolicy"
```

### Configure AWS CLI

```bash
$ aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG...
Default region name [None]: ap-south-1
Default output format [None]: json

# Verify the configuration
$ aws sts get-caller-identity
{
  "UserId": "AIDAIOSFODNN7EXAMPLE",
  "Account": "123456789012",
  "Arn": "arn:aws:iam::123456789012:user/eks-admin"
}
```

> 💡 **Pro Tip:** Instead of long-term access keys, use **AWS IAM Identity Center (SSO)**. Run `aws sso login --profile eks-profile` to receive temporary credentials — far more secure for team environments.

---

## 05 — Install All CLI Tools

### 1. AWS CLI v2

<details>
<summary><b>Linux / Ubuntu</b></summary>

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
# aws-cli/2.17.0 Python/3.11.6 Linux/5.15.0
```
</details>

<details>
<summary><b>macOS</b></summary>

```bash
brew install awscli
```
</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
```
</details>

---

### 2. eksctl

> `eksctl` is the official CLI tool by Weaveworks for creating and managing EKS clusters. It sets up a complete cluster with a single command.

<details>
<summary><b>Linux</b></summary>

```bash
ARCH=amd64
PLATFORM=$(uname -s)_$ARCH
curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_${PLATFORM}.tar.gz"
tar -xzf eksctl_${PLATFORM}.tar.gz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
eksctl version
# 0.186.0
```
</details>

<details>
<summary><b>macOS</b></summary>

```bash
brew tap weaveworks/tap
brew install weaveworks/tap/eksctl
```
</details>

---

### 3. kubectl

> `kubectl` is the command-line tool to communicate with your cluster — deploy pods, view services, and fetch logs.

<details>
<summary><b>Linux</b></summary>

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client --output=yaml
# gitVersion: v1.29.3
```
</details>

<details>
<summary><b>macOS</b></summary>

```bash
brew install kubectl
```
</details>

---

### 4. Helm

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
# version.BuildInfo{Version:"v3.14.0"}
```

---

## 06 — VPC & Networking Setup

Proper VPC configuration is critical for EKS. Worker nodes should be in **private subnets**. Load balancers and NAT Gateways live in **public subnets**.

### VPC CloudFormation Template

Save as `eks-vpc.yaml` — this creates 6 subnets across 3 Availability Zones:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'EKS Production VPC — 3 AZ, Public + Private Subnets'
Parameters:
  ClusterName:
    Type: String
    Default: my-eks-cluster

Resources:
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsHostnames: true
      EnableDnsSupport: true
      Tags:
        - Key: Name
          Value: !Sub '${ClusterName}-vpc'
        - Key: !Sub 'kubernetes.io/cluster/${ClusterName}'
          Value: shared

  PublicSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: 10.0.1.0/24
      AvailabilityZone: !Select [0, !GetAZs '']
      MapPublicIpOnLaunch: true
      Tags:
        - Key: kubernetes.io/role/elb
          Value: '1'

  PrivateSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: 10.0.10.0/24
      AvailabilityZone: !Select [0, !GetAZs '']
      Tags:
        - Key: kubernetes.io/role/internal-elb
          Value: '1'

  InternetGateway:
    Type: AWS::EC2::InternetGateway

  NATGateway1:
    Type: AWS::EC2::NatGateway
    Properties:
      AllocationId: !GetAtt EIP1.AllocationId
      SubnetId: !Ref PublicSubnet1
```

```bash
aws cloudformation create-stack \
  --stack-name eks-vpc \
  --template-body file://eks-vpc.yaml \
  --capabilities CAPABILITY_IAM

aws cloudformation wait stack-create-complete --stack-name eks-vpc
# ✓ Stack created successfully
```

### Required Subnet Tags

| Tag Key | Tag Value | Subnet Type | Purpose |
|---------|-----------|-------------|---------|
| `kubernetes.io/role/elb` | `1` | Public | Internet-facing ALB/NLB |
| `kubernetes.io/role/internal-elb` | `1` | Private | Internal load balancers |
| `kubernetes.io/cluster/<CLUSTER_NAME>` | `shared` or `owned` | Both | EKS cluster identification |

> ⚠️ **These tags are mandatory.** Without them, the AWS Load Balancer Controller will not be able to discover your subnets and create load balancers automatically.

---

## 07 — Create the EKS Cluster

Now the real work begins. We will use the `eksctl` config file approach for full control and repeatability.

### Complete `cluster-config.yaml`

```yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: my-production-cluster
  region: ap-south-1             # Mumbai region
  version: "1.29"                # Kubernetes version
  tags:
    Environment: production
    Team: platform-engineering
    CostCenter: k8s-infra

vpc:
  id: "vpc-0a1b2c3d4e5f67890"    # Your VPC ID from Step 6
  subnets:
    private:
      ap-south-1a:
        id: "subnet-0private1"
      ap-south-1b:
        id: "subnet-0private2"
      ap-south-1c:
        id: "subnet-0private3"
    public:
      ap-south-1a:
        id: "subnet-0public1"
      ap-south-1b:
        id: "subnet-0public2"

iam:
  withOIDC: true                  # Required for IRSA
  serviceAccounts:
  - metadata:
      name: aws-load-balancer-controller
      namespace: kube-system
    wellKnownPolicies:
      awsLoadBalancerController: true

addons:
- name: vpc-cni
  version: latest
  attachPolicyARNs:
    - arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy
- name: coredns
  version: latest
- name: kube-proxy
  version: latest
- name: aws-ebs-csi-driver
  version: latest
  wellKnownPolicies:
    ebsCSIController: true

managedNodeGroups:
- name: general-purpose
  instanceType: t3.medium
  minSize: 2
  maxSize: 6
  desiredCapacity: 3
  privateNetworking: true
  subnets:
    - ap-south-1a
    - ap-south-1b
    - ap-south-1c
  labels:
    role: general
    lifecycle: on-demand
  tags:
    k8s.io/cluster-autoscaler/enabled: "true"
    k8s.io/cluster-autoscaler/my-production-cluster: "owned"
  iam:
    attachPolicyARNs:
      - arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy
      - arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly
      - arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy
      - arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy

cloudWatch:
  clusterLogging:
    enableTypes:
      - api
      - audit
      - authenticator
      - controllerManager
      - scheduler
```

### Run the Cluster Creation Command

```bash
eksctl create cluster -f cluster-config.yaml

# Expected output:
# [ℹ] eksctl version 0.186.0
# [ℹ] using region ap-south-1
# [ℹ] creating EKS cluster "my-production-cluster"
# [✔] EKS cluster "my-production-cluster" in "ap-south-1" region is ready
```

> ⚠️ **This takes time!** Cluster creation typically takes **15–20 minutes**. Do not close your terminal.

---

## 08 — Node Groups Deep Dive

Use multiple node groups for different workload types to optimize cost and reliability.

| Node Group Type | Use Case | Cost | Interruption Risk |
|-----------------|----------|------|-------------------|
| **On-Demand** | Critical workloads, databases | High | None |
| **Spot Instances** | Batch jobs, stateless apps | 60–90% cheaper | Medium (2-min warning) |
| **Fargate Profile** | Serverless pods, isolated workloads | Per-use | None |

### Add a Spot Node Group

Save as `spot-nodegroup.yaml`:

```yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: my-production-cluster
  region: ap-south-1

managedNodeGroups:
- name: spot-workers
  instanceTypes:              # Multiple types improve availability
    - m5.large
    - m5a.large
    - m4.large
    - t3.large
  spot: true
  minSize: 0
  maxSize: 20
  desiredCapacity: 3
  privateNetworking: true
  labels:
    role: spot-worker
    lifecycle: spot
  taints:
    - key: spot
      value: "true"
      effect: NoSchedule
```

```bash
eksctl create nodegroup -f spot-nodegroup.yaml

kubectl get nodes --show-labels
# NAME                          STATUS   ROLES    AGE   VERSION
# ip-10-0-10-45.ap-south-1...   Ready    <none>   12m   v1.29.3-eks-adc7111
# ip-10-0-11-23.ap-south-1...   Ready    <none>   11m   v1.29.3-eks-adc7111
```

---

## 09 — Connect kubectl to Cluster

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name my-production-cluster
# Added new context arn:aws:eks:ap-south-1:123456789012:cluster/my-production-cluster

# Verify the connection
kubectl cluster-info
# Kubernetes control plane is running at https://ABC123.gr7.ap-south-1.eks.amazonaws.com

kubectl get nodes
# NAME                          STATUS   ROLES    AGE   VERSION
# ip-10-0-10-45.compute...      Ready    <none>   18m   v1.29.3-eks-adc7111
```

### Managing Multiple Cluster Contexts

```bash
# List all contexts
kubectl config get-contexts

# Switch context
kubectl config use-context arn:aws:eks:ap-south-1:123456789:cluster/staging

# Using kubectx (recommended tool)
brew install kubectx
kubectx prod       # Switch to production cluster
kubens production  # Switch namespace
```

### Essential kubectl Commands

```bash
# ── CLUSTER INFO ──────────────────────────────────────
kubectl cluster-info
kubectl get nodes -o wide
kubectl get all --all-namespaces
kubectl top nodes
kubectl top pods -A

# ── PODS ───────────────────────────────────────────────
kubectl get pods -A
kubectl get pods -n kube-system
kubectl describe pod <POD_NAME>
kubectl logs <POD_NAME> -f              # Follow logs
kubectl logs <POD_NAME> -c <CONTAINER>  # Specific container
kubectl exec -it <POD_NAME> -- /bin/bash

# ── DEPLOYMENTS ────────────────────────────────────────
kubectl get deployments
kubectl rollout status deployment/<NAME>
kubectl rollout history deployment/<NAME>
kubectl rollout undo deployment/<NAME>   # Rollback
kubectl scale deployment/<NAME> --replicas=5

# ── DEBUGGING ──────────────────────────────────────────
kubectl get events --sort-by=.lastTimestamp
kubectl describe node <NODE_NAME>
kubectl get componentstatuses
```

---

## 10 — Deploy a Production Application

A complete example including Deployment, Service, ConfigMap, Secret, and HPA.

### Step 1: Create a Namespace

```bash
kubectl create namespace production
kubectl label namespace production env=production
```

### Step 2: Create Secrets

```bash
kubectl create secret generic db-credentials \
  --from-literal=DB_HOST=rds.ap-south-1.rds.amazonaws.com \
  --from-literal=DB_PASSWORD=supersecret \
  --namespace production
```

### Step 3: Full Application Manifest

Save as `app-deployment.yaml`:

```yaml
---
# ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: production
data:
  APP_ENV: production
  LOG_LEVEL: info
  MAX_CONNECTIONS: "100"

---
# Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  namespace: production
  labels:
    app: web-app
    version: v1.0.0
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0        # Zero downtime deployments
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
      - name: web-app
        image: nginx:1.25-alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
        envFrom:
        - configMapRef:
            name: app-config
        - secretRef:
            name: db-credentials
        readinessProbe:
          httpGet:
            path: /health
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /health
            port: 80
          initialDelaySeconds: 15
          periodSeconds: 10
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values: [web-app]
              topologyKey: kubernetes.io/hostname  # Spread pods across nodes
```

```bash
kubectl apply -f app-deployment.yaml

kubectl get pods -n production
# NAME                        READY   STATUS    RESTARTS   AGE
# web-app-6d8f9b7c8d-4xkp2   1/1     Running   0          2m
# web-app-6d8f9b7c8d-7mnq9   1/1     Running   0          2m
# web-app-6d8f9b7c8d-rv2x1   1/1     Running   0          2m
```

---

## 11 — Expose via Load Balancer

### Network Load Balancer (Service)

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-app-service
  namespace: production
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-scheme: "internet-facing"
spec:
  type: LoadBalancer
  selector:
    app: web-app
  ports:
  - port: 80
    targetPort: 80
    protocol: TCP
```

```bash
kubectl apply -f service.yaml

kubectl get svc -n production
# NAME              TYPE           CLUSTER-IP    EXTERNAL-IP
# web-app-service   LoadBalancer   172.20.1.45   abc123.elb.amazonaws.com

# Test the endpoint
curl http://abc123.elb.amazonaws.com
```

### Ingress with AWS Load Balancer Controller

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-app-ingress
  namespace: production
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:ap-south-1:ACCOUNT:certificate/xxx
spec:
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-app-service
            port:
              number: 80
```

---

## 12 — Auto Scaling Setup

### Horizontal Pod Autoscaler (HPA)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-app-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-app
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
      - type: Percent
        value: 100
        periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300   # 5-minute cool-down
      policies:
      - type: Percent
        value: 25
        periodSeconds: 60
```

> 💡 **Tip:** Always set both CPU and memory metrics for HPA. Relying only on CPU can lead to OOMKilled pods during memory spikes.

### Cluster Autoscaler

```bash
# Install via Helm
helm repo add autoscaler https://kubernetes.github.io/autoscaler
helm install cluster-autoscaler autoscaler/cluster-autoscaler \
  --namespace kube-system \
  --set autoDiscovery.clusterName=my-production-cluster \
  --set awsRegion=ap-south-1 \
  --set rbac.serviceAccount.annotations."eks\.amazonaws\.com/role-arn"=arn:aws:iam::ACCOUNT:role/ClusterAutoscalerRole
```

---

## 13 — Monitoring & Logging

### Enable CloudWatch Container Insights

```bash
helm repo add aws https://aws.github.io/eks-charts
helm install aws-cloudwatch-metrics \
  aws/aws-cloudwatch-metrics \
  -n amazon-cloudwatch \
  --create-namespace \
  --set clusterName=my-production-cluster
```

### Prometheus & Grafana Stack

```bash
# Add Helm repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install kube-prometheus-stack
helm install prometheus \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set grafana.enabled=true \
  --set prometheus.prometheusSpec.retention=15d

# Access Grafana dashboard
kubectl port-forward svc/prometheus-grafana 3000:80 -n monitoring
# Open http://localhost:3000  (admin / prom-operator)
```

### Key Metrics to Monitor

| Metric | Why It Matters |
|--------|---------------|
| Node CPU & Memory utilization | Trigger for Cluster Autoscaler |
| Pod restart count | Indicates crashlooping containers |
| API server request latency | Cluster health indicator |
| etcd disk I/O | Critical for control plane stability |
| Network bytes in/out per pod | Detect abnormal traffic |
| PersistentVolume utilization | Prevent disk-full incidents |

---

## 14 — Cleanup & Cost Control

### Delete Node Groups First

```bash
# List node groups
eksctl get nodegroup --cluster my-production-cluster

# Delete a specific node group
eksctl delete nodegroup \
  --cluster my-production-cluster \
  --name spot-workers
```

### Delete the Cluster

```bash
eksctl delete cluster --name my-production-cluster --region ap-south-1

# Expected:
# [ℹ] deleting EKS cluster "my-production-cluster"
# [✔] all cluster resources were deleted
```

### 💡 Cost Control Best Practices

- Use **Spot instances** for non-critical workloads — save 60–90%
- Enable **Cluster Autoscaler** to scale nodes to zero when idle
- Use **Karpenter** for more efficient node provisioning than CA
- Set **resource requests and limits** on ALL pods
- Use namespace-level **Resource Quotas** to prevent runaway costs
- Review and right-size EC2 instances using **AWS Compute Optimizer**
- Enable **S3 Intelligent Tiering** for log archives
- Use **Reserved Instances or Savings Plans** for baseline capacity

> 🚨 **Always clean up test clusters!** An idle EKS cluster (control plane only) costs **~$73/month**. Leaving 3 `t3.medium` nodes running 24/7 adds another **~$90/month**.

---

## 📁 Repository Structure

```
.
├── cluster-config.yaml          # Main EKS cluster definition
├── spot-nodegroup.yaml          # Spot instance node group
├── eks-vpc.yaml                 # CloudFormation VPC template
├── eks-admin-policy.json        # IAM least-privilege policy
├── manifests/
│   ├── app-deployment.yaml      # Application deployment + ConfigMap
│   ├── service.yaml             # LoadBalancer service
│   ├── ingress.yaml             # ALB Ingress
│   └── hpa.yaml                 # Horizontal Pod Autoscaler
└── README.md
```

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

## 📄 License

This project is licensed under the MIT License.

---

<div align="center">

**Made with ❤️ for the DevOps community**

![AWS](https://img.shields.io/badge/AWS-Powered-FF9900?logo=amazonaws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Ready-326CE5?logo=kubernetes&logoColor=white)

</div>
