# Kubernetes Class 3 (PathNex) — EKS Cluster with Terraform, StatefulSet & Affinity

> **Source:** Screenshots from the PathNex live class (Neeraj Dhankhar), ~8:14 AM to 9:31 AM on the instructor's screen clock.
> **Note:** Code below is reconstructed from what was visible in the screenshots. Anything marked **(example)** or **(not shown in screenshots)** is added to make the steps complete. Check versions and names against your own setup before running.

---

## Table of Contents

1. [What the class covers](#1-what-the-class-covers)
2. [Prerequisites](#2-prerequisites)
3. [Project structure](#3-project-structure)
4. [Writing the Terraform files](#4-writing-the-terraform-files)
5. [Creating the EKS cluster (step by step)](#5-creating-the-eks-cluster-step-by-step)
6. [Connecting kubectl and verifying the cluster](#6-connecting-kubectl-and-verifying-the-cluster)
7. [Troubleshooting seen in class](#7-troubleshooting-seen-in-class)
8. [StatefulSet with MySQL on EKS](#8-statefulset-with-mysql-on-eks)
9. [Affinity (theory)](#9-affinity-theory)
10. [Cleanup](#10-cleanup)
11. [Quick command cheat sheet](#11-quick-command-cheat-sheet)
12. [Revision checklist](#12-revision-checklist)

---

## 1. What the class covers

| # | Topic | Type |
|---|-------|------|
| 1 | Writing Terraform files for an EKS cluster | Hands-on |
| 2 | `terraform init` → `plan` → `apply` | Hands-on |
| 3 | EKS add-ons, IAM roles, Pod Identity, Cluster Autoscaler | Hands-on |
| 4 | Connecting `kubectl` and checking nodes/pods | Hands-on |
| 5 | Pending pods and node autoscaling | Troubleshooting |
| 6 | DaemonSets and scaling a deployment | Hands-on |
| 7 | StorageClass (gp3), Headless Service, StatefulSet (MySQL) | Hands-on |
| 8 | EKS pricing model | Reference |
| 9 | Affinity (Node Affinity) | Theory |

---

## 2. Prerequisites

- AWS account with permissions for EKS, IAM and EC2
- AWS CLI configured (`aws configure`)
- Terraform **>= 1.5.0**
- `kubectl`
- `helm` (the Terraform Helm provider installs charts for you)
- An EC2 key pair (the class used `Pathnex.pem`) and a security group ID for SSH
- Region used in class: **`ap-south-1`** (Mumbai)

---

## 3. Project structure

The class repository `pathnex-eks-tf` contains:

```
pathnex-eks-tf/
├── provider.tf            # Terraform + provider config (aws, helm)
├── variables.tf           # Variable definitions
├── terraform.tfvars       # Variable values
├── iam.tf                 # IAM roles and policy attachments
├── eks.tf                 # EKS cluster
├── node_group.tf          # Managed node group
├── addons.tf              # EKS add-ons
├── cluster_autoscaler.tf  # Cluster Autoscaler via Helm
├── imports.tf             # Imports of existing resources
├── .terraform.lock.hcl    # Provider version lock (auto-generated)
├── terraform.tfstate      # State file (auto-generated)
└── README.md
```

**Tip:** Do not commit `terraform.tfstate` or `.terraform/` to Git. Add them to `.gitignore`.

---

## 4. Writing the Terraform files

### 4.1 `provider.tf`: tell Terraform which providers to use

What it does:

- Sets the minimum Terraform version.
- Declares the providers (`aws`, and `google` as seen in class).
- Configures the **AWS** provider with a region variable.
- Configures the **Helm** provider so Terraform can install charts into the new cluster. It gets a short-lived token with `aws eks get-token`.

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
    google = {
      source  = "hashicorp/google"
      version = "> 5.4.3"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

provider "helm" {
  kubernetes = {
    host                   = aws_eks_cluster.pathnex.endpoint
    cluster_ca_certificate = base64decode(
      aws_eks_cluster.pathnex.certificate_authority[0].data
    )

    exec = {
      api_version = "client.authentication.k8s.io/v1beta1"
      command     = "aws"
      args = [
        "eks", "get-token",
        "--cluster-name", aws_eks_cluster.pathnex.name,
        "--region", "ap-south-1"
      ]
    }
  }
}
```

> The `google` provider is not needed for an AWS-only EKS cluster. It appeared in the class `provider.tf` and in the init output, so you can remove it. The `kubernetes = { ... }` attribute syntax is used by newer Helm provider versions (v3.x was installed in class). Older versions use a `kubernetes { ... }` block.

### 4.2 `variables.tf` and `terraform.tfvars`: keep values out of code

`variables.tf` **(example)**:

```hcl
variable "aws_region" {
  type    = string
  default = "ap-south-1"
}

variable "cluster_name" {
  type = string
}
```

`terraform.tfvars` (values, as seen in class):

```hcl
aws_region   = "ap-south-1"
cluster_name = "Pathnex-Nov"
```

> In class, some files (like `addons.tf`) had the cluster name hard-coded as `Pathnex-Nov-2026`. He used VS Code **Find & Replace** (`Nov` → `Dec`) to rename it to `Pathnex-Dec-2026`. A better habit is to use `aws_eks_cluster.pathnex.name` everywhere so there is one place to change.

### 4.3 `iam.tf`: roles and permissions

EKS needs three kinds of IAM roles:

| Role | Who assumes it | Purpose |
|------|----------------|---------|
| `AmazonEKSClusterRole` | EKS control plane (`eks.amazonaws.com`) | Lets EKS manage the cluster |
| `AmazonEKSNodeRole` | EC2 worker nodes (`ec2.amazonaws.com`) | Lets nodes join the cluster, use the CNI and pull images |
| Pod Identity roles (`pathnex-ClusterAutoscalerRole`, EBS CSI role) | Pods (`pods.eks.amazonaws.com`) | Gives specific pods AWS access without node-wide permissions |

Managed policies attached in class:

| Attachment name | Policy |
|-----------------|--------|
| `eks_cluster_policy` | `AmazonEKSClusterPolicy` |
| `eks_worker_node` | `AmazonEKSWorkerNodePolicy` |
| `eks_cni` | `AmazonEKS_CNI_Policy` |
| `eks_ecr` | `AmazonEC2ContainerRegistryPullOnly` |
| `ebs_csi` | `service-role/AmazonEBSCSIDriverPolicy` |
| `cluster_autoscaler` | Autoscaler policy for the autoscaler role |

Example pattern **(example, based on the plan output)**:

```hcl
# Cluster role
resource "aws_iam_role" "eks_cluster_role" {
  name = "AmazonEKSClusterRole"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "eks.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "eks_cluster_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
  role       = aws_iam_role.eks_cluster_role.name
}

# Node role
resource "aws_iam_role" "eks_node_role" {
  name = "AmazonEKSNodeRole"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "ec2.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "eks_worker_node" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
  role       = aws_iam_role.eks_node_role.name
}

resource "aws_iam_role_policy_attachment" "eks_cni" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
  role       = aws_iam_role.eks_node_role.name
}

resource "aws_iam_role_policy_attachment" "eks_ecr" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryPullOnly"
  role       = aws_iam_role.eks_node_role.name
}

# Pod Identity role for Cluster Autoscaler
resource "aws_iam_role" "cluster_autoscaler" {
  name = "pathnex-ClusterAutoscalerRole"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = ["sts:AssumeRole", "sts:TagSession"]
      Principal = { Service = "pods.eks.amazonaws.com" }
    }]
  })
}
```

The Pod Identity role needs `sts:TagSession` as well as `sts:AssumeRole`, as shown in the class output. A `aws_eks_pod_identity_association` resource then links the role to the `cluster-autoscaler` service account in `kube-system`.

### 4.4 `eks.tf`: the cluster itself

From the plan output:

| Setting | Value |
|---------|-------|
| Resource | `aws_eks_cluster.pathnex` |
| Name | `Pathnex-Nov-2026`, later changed to `Pathnex-Dec-2026` |
| Region | `ap-south-1` |
| Kubernetes version | `1.36` |
| `bootstrap_self_managed_addons` | `true` |

Example **(example)**:

```hcl
resource "aws_eks_cluster" "pathnex" {
  name     = "Pathnex-Dec-2026"
  version  = "1.36"
  role_arn = aws_iam_role.eks_cluster_role.arn

  vpc_config {
    subnet_ids = var.subnet_ids   # (example) the class used the default VPC subnets
  }

  depends_on = [aws_iam_role_policy_attachment.eks_cluster_policy]
}
```

### 4.5 `node_group.tf`: the worker nodes

Visible in the class file:

- Node group name: `pathnex-NG`
- `update_config`: `max_unavailable = 1`, `update_strategy = "DEFAULT"`. During a node update, only one node is unavailable at a time.
- `remote_access`: SSH key `Pathnex.pem` plus the allowed source security group.
- `depends_on`: worker node, CNI and ECR policy attachments, so the IAM permissions exist before nodes start.

```hcl
resource "aws_eks_node_group" "pathnex-NG" {
  cluster_name    = aws_eks_cluster.pathnex.name
  node_group_name = "pathnex-NG"
  node_role_arn   = aws_iam_role.eks_node_role.arn
  subnet_ids      = var.subnet_ids

  scaling_config {                      # (example values)
    desired_size = 1
    min_size     = 1
    max_size     = 3
  }

  update_config {
    max_unavailable = 1
    update_strategy = "DEFAULT"
  }

  remote_access {
    ec2_ssh_key = "Pathnex.pem"
    source_security_group_ids = ["sg-xxxxxxxxxxxxxxxxx"]   # your SG ID
  }

  depends_on = [
    aws_iam_role_policy_attachment.eks_worker_node,
    aws_iam_role_policy_attachment.eks_cni,
    aws_iam_role_policy_attachment.eks_ecr
  ]
}
```

Note: the class started with **one node**. The Cluster Autoscaler later added a second one. A `max_size` above `desired_size` is needed for that.

### 4.6 `addons.tf`: managed add-ons

Add-ons seen in class, with versions from the screenshots:

| Terraform name | `addon_name` | Version seen | What it does |
|----------------|--------------|--------------|--------------|
| `ebs_csi` | `aws-ebs-csi-driver` | `v1.63.1-eksbuild.1` | Creates EBS volumes for PersistentVolumes |
| `coredns` | `coredns` | `v1.14.3-eksbuild.3` | Cluster DNS |
| `node_monitoring` | `eks-node-monitoring-agent` | `v1.7.0-eksbuild.1` | Node health monitoring |
| `pod_identity` | `eks-pod-identity-agent` | `v1.3.10-eksbuild.3` | Lets pods assume IAM roles |
| `external_dns` | `external-dns` | `v0.21.0-eksbuild.6` | Creates DNS records from Services/Ingresses |
| `kube_proxy` | `kube-proxy` | `v1.35.3-eksbuild.13` | Service networking on each node |
| `vpc_cni` | `vpc-cni` | `v1.22.4-eksbuild.3` | Gives pods VPC IP addresses |

Pattern:

```hcl
resource "aws_eks_addon" "coredns" {
  cluster_name  = aws_eks_cluster.pathnex.name
  addon_name    = "coredns"
  addon_version = "v1.14.3-eksbuild.3"

  depends_on = [
    aws_eks_cluster.pathnex,
    aws_eks_node_group.pathnex-NG    # coredns needs nodes to run on
  ]
}

resource "aws_eks_addon" "ebs_csi" {
  cluster_name  = aws_eks_cluster.pathnex.name
  addon_name    = "aws-ebs-csi-driver"
  addon_version = "v1.63.1-eksbuild.1"

  depends_on = [
    aws_iam_role_policy_attachment.ebs_csi,
    aws_eks_cluster.pathnex,
    aws_eks_addon.pod_identity,
    aws_eks_node_group.pathnex-NG
  ]
}
```

Why `depends_on`? Add-ons need the cluster and nodes to exist first. EBS CSI also needs the Pod Identity agent and its IAM policy.

### 4.7 `cluster_autoscaler.tf`: install the autoscaler with Helm

```hcl
resource "helm_release" "cluster_autoscaler" {
  name      = "cluster-autoscaler"
  namespace = "kube-system"

  repository = "https://kubernetes.github.io/autoscaler"
  chart      = "cluster-autoscaler"
  version    = "9.61.0"

  values = [
    yamlencode({
      autoDiscovery = {
        clusterName = aws_eks_cluster.pathnex.name
      }

      awsRegion     = "ap-south-1"
      cloudProvider = "aws"

      rbac = {
        serviceAccount = {
          create = true
          name   = "cluster-autoscaler"
        }
      }
    })
  ]

  depends_on = [
    aws_eks_pod_identity_association.cluster_autoscaler
  ]
}
```

What each part does:

- `repository` / `chart` / `version`: which Helm chart to install.
- `autoDiscovery.clusterName`: the autoscaler finds node groups for this cluster.
- `rbac.serviceAccount`: creates the `cluster-autoscaler` service account that Pod Identity attaches the IAM role to.
- `depends_on`: install only after the Pod Identity association exists.

---

## 5. Creating the EKS cluster (step by step)

Run these inside the project folder.

### Step 1: Initialize

```bash
cd pathnex-eks-tf
terraform init
```

What happens:

- The backend is initialized.
- Provider plugins are downloaded or reused (`hashicorp/aws`, `hashicorp/google`, `hashicorp/helm`).
- `.terraform.lock.hcl` is updated. Commit this file.
- You should see: **"Terraform has been successfully initialized!"**

### Step 2: Plan

```bash
terraform plan
```

Read the output:

- `+` means a resource **will be created**.
- Values shown as `(known after apply)` are assigned by AWS.
- In class, the summary was **`Plan: 24 to add, 0 to change, 0 to destroy.`**
- Resources in the plan included the cluster, node group, IAM roles and attachments, add-ons and the Helm release.
- Terraform also warns that without `-out` it can't guarantee the same actions on `apply`.

Optional: save the plan.

```bash
terraform plan -out=tfplan
terraform apply tfplan
```

### Step 3: Check names and variables before applying

In class, the cluster name was changed from `Pathnex-Nov-2026` to `Pathnex-Dec-2026`:

1. In VS Code, open **Find & Replace** (Cmd+F, then expand Replace).
2. Search `Nov`, replace with `Dec` (the class used a per-file replace).
3. Check `terraform.tfvars`, `addons.tf` and `eks.tf`.
4. Run `terraform plan` again to confirm **24 to add**.

### Step 4: Apply

```bash
terraform apply
```

- Terraform prints the plan and asks: **`Enter a value:`**
- Type `yes` to approve (only `yes` is accepted).
- Wait. You will see lines such as `aws_eks_addon.ebs_csi: Still creating... [03m00s elapsed]` and `helm_release.cluster_autoscaler: Still creating...`
- EKS creation takes several minutes. In class, the add-ons and Helm release were still creating after 5 minutes.

Note: an error `cannot re-use a name that is still in use` appeared in the class terminal. This is a Helm message meaning a release with that name already exists (for example from an earlier attempt). Remove the old release or use a different name.

---

## 6. Connecting kubectl and verifying the cluster

### Step 1: Update kubeconfig

```bash
aws eks update-kubeconfig --region ap-south-1 --name Pathnex-Dec-2026
```

Expected: `Added new context arn:aws:eks:ap-south-1:<account-id>:cluster/Pathnex-Dec-2026 to ~/.kube/config`

**Cluster names are case-sensitive.** In class, `Pathnex-dec-2026` (lowercase `d`) failed with `ResourceNotFoundException: No cluster found for name`. Use the exact name.

List clusters to double-check the name:

```bash
aws eks list-clusters --region ap-south-1
```

### Step 2: Check nodes

```bash
kubectl get nodes -w        # the instructor used an alias: kgn -w
```

- A new node shows `NotReady` at first, then `Ready`.
- Node version in class: `v1.36.7-eks-...`

### Step 3: Check all pods

```bash
kubectl get pods -A         # alias: kgp -A
```

Healthy system pods seen in class:

| Pod | Namespace | Role |
|-----|-----------|------|
| `coredns-*` | kube-system | Cluster DNS |
| `kube-proxy-*` | kube-system | Service networking |
| `aws-node-*` | kube-system | VPC CNI |
| `ebs-csi-controller-*`, `ebs-csi-node-*` | kube-system | EBS storage driver |
| `eks-pod-identity-agent-*` | kube-system | Pod IAM identity |
| `eks-node-monitoring-agent-*` | kube-system | Node monitoring |
| `metrics-server-*` | kube-system | Resource metrics |
| `cluster-autoscaler-aws-cluster-autoscaler-*` | kube-system | Node autoscaling |
| `external-dns-*` | external-dns | DNS records |

### Step 4: Scale a deployment

```bash
kubectl scale deployment metrics-server --replicas=2 -n kube-system
```

The extra replica needs space on a node. This can trigger autoscaling (see next section).

### Step 5: DaemonSets

```bash
kubectl get daemonset -A
```

A **DaemonSet** runs one pod on every node (for example `aws-node`, `kube-proxy`, `ebs-csi-node`, `eks-node-monitoring-agent`, `eks-pod-identity-agent`). When a node is added, these pods start on it automatically. The `DESIRED` column equals the number of nodes (2 in class after scale-out).

---

## 7. Troubleshooting seen in class

### Pod stuck in `Pending`

Seen:

```
Warning  FailedScheduling  default-scheduler
0/1 nodes are available: 1 Too many pods ...
```

Meaning: the single node reached its **maximum pod limit** (on EKS this depends on the instance type's network interfaces and IPs). Affected pods: `cluster-autoscaler` and one `ebs-csi-controller`.

How it was resolved:

1. Check why it's pending: `kubectl describe pod <name> -n kube-system`
2. The Cluster Autoscaler (after it started running) saw unschedulable pods and **added a second node**.
3. Watch it: `kubectl get nodes -w`. The new node goes `NotReady` → `Ready`.
4. Pending pods are then scheduled, and DaemonSet pods start on the new node.

Fixes in general: use a larger instance type, increase `max_size`, or reduce pods per node.

### Other errors

| Error | Cause | Fix |
|-------|-------|-----|
| `No cluster found for name` | Wrong case or name | Use the exact name from `aws eks list-clusters` |
| `cannot re-use a name that is still in use` | Helm release name already exists | Uninstall the old release or rename |
| `error: ... "metrics-server" not found` | Wrong namespace or deployment name | Add `-n kube-system`, check with `kubectl get deploy -A` |

---

## 8. StatefulSet with MySQL on EKS

**StatefulSet** is for stateful apps (databases). Compared to a Deployment:

| Feature | Deployment | StatefulSet |
|---------|------------|-------------|
| Pod names | Random (`app-7d9f...`) | Stable and ordered (`mysql-0`, `mysql-1`) |
| Storage | Usually shared or none | Each pod gets its **own PVC** |
| Network identity | Not stable | Stable DNS through a **Headless Service** |
| Start/stop order | Parallel | Ordered |

**Architecture used in class:**

```
AWS EKS Cluster
 └── MySQL StatefulSet
      ├── mysql-0 (Pod) ── PVC-0 ── EBS volume
      └── mysql-1 (Pod) ── PVC-1 ── EBS volume
```

### Step 1: Confirm the EBS CSI driver is installed

```bash
kubectl get pods -n kube-system | grep ebs
```

You should see `ebs-csi-controller-*` (6/6 Running) and `ebs-csi-node-*` (3/3 Running).

### Step 2: Check existing StorageClasses

```bash
kubectl get storageclass
```

Only **`gp2`** (`kubernetes.io/aws-ebs`) existed, with `ALLOWVOLUMEEXPANSION: false`.

### Step 3: Create a `gp3` StorageClass

`gp3-storageclass.yaml`:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
reclaimPolicy: Delete
parameters:
  type: gp3
  fsType: ext4
```

Field meaning:

- `provisioner: ebs.csi.aws.com`: uses the EBS CSI driver.
- `volumeBindingMode: WaitForFirstConsumer`: the volume is created only when a pod is scheduled, so it lands in the **same availability zone** as the pod.
- `allowVolumeExpansion: true`: you can grow volumes later.
- `reclaimPolicy: Delete`: the EBS volume is deleted when the PVC is deleted. Use `Retain` to keep data.

Apply and verify:

```bash
kubectl apply -f gp3-storageclass.yaml
kubectl get storageclass
kubectl get csidriver
```

Expected: `storageclass.storage.k8s.io/gp3 created`, and `ebs.csi.aws.com` and `efs.csi.aws.com` listed as CSI drivers.

### Step 4: Create the Headless Service

`mysql-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  clusterIP: None        # headless: no virtual IP
  selector:
    app: mysql
  ports:
    - name: mysql
      port: 3306
      targetPort: 3306
```

```bash
kubectl apply -f mysql-service.yaml
```

`clusterIP: None` makes DNS return each pod's own address, for example `mysql-0.mysql`, `mysql-1.mysql`.

### Step 5: Create the StatefulSet

`mysql-statefulset.yaml`:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: pathnex-mysql
spec:
  serviceName: mysql          # must match the headless Service name
  replicas: 2
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:8.0
          ports:
            - containerPort: 3306
          env:
            - name: MYSQL_ROOT_PASSWORD
              value: "MyPassword123"      # demo only
          volumeMounts:
            - name: mysql-data
              mountPath: /var/lib/mysql
  volumeClaimTemplates:
    - metadata:
        name: mysql-data
      spec:
        accessModes:
          - ReadWriteOnce
        storageClassName: gp3
        resources:
          requests:
            storage: 5Gi
```

Key points:

- `serviceName` links the StatefulSet to the headless Service.
- `volumeClaimTemplates` creates one PVC per pod (`mysql-data-pathnex-mysql-0`, `-1`).
- `storageClassName: gp3` uses the StorageClass from step 3.
- **Security:** don't put real passwords in YAML. Use a Kubernetes **Secret** in real projects.

### Step 6: Deploy and verify (not shown in screenshots)

```bash
kubectl apply -f mysql-statefulset.yaml
kubectl get statefulset
kubectl get pods -l app=mysql -w
kubectl get pvc
kubectl get pv
```

Expected: pods `pathnex-mysql-0` and `pathnex-mysql-1` start one after another, and two PVCs show `Bound`.

---

## 9. Affinity (theory)

Affinity tells Kubernetes **where to schedule pods** (run near something, or avoid something). It controls scheduling based on rules. There are two main kinds.

### 9.1 Node Affinity (started in class)

- Tells a pod: **"Only run on certain nodes."**
- Used when you want pods on specific hardware or environments.

Examples from the class notes:

- Run on nodes with SSD disks
- Run only in a specific zone (the notes used `us-east-1`)
- Run on GPU-enabled nodes

Example **(example, not shown in screenshots)**:

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values:
                  - ap-south-1a
```

### 9.2 Pod Affinity / Anti-Affinity (second kind, not seen in screenshots)

Pods run near, or away from, other pods. For example, keep the replicas of one app on different nodes for high availability.

### 9.3 Related topics on the same PDF page

- **Network Policies:** control communication between pods using labels and namespaces, to improve security.
- **EKS Pricing Model:** see https://aws.amazon.com/eks/pricing/ (cluster hourly fee plus the cost of nodes, storage, etc.).

---

## 10. Cleanup

EKS, EC2 nodes and EBS volumes cost money. Clean up after practice:

```bash
# 1. Delete Kubernetes resources that created AWS resources
kubectl delete -f mysql-statefulset.yaml
kubectl delete pvc --all            # PVCs are not removed with the StatefulSet
kubectl delete -f mysql-service.yaml
kubectl delete -f gp3-storageclass.yaml

# 2. Destroy the Terraform-managed infrastructure
terraform destroy                   # type yes
```

---

## 11. Quick command cheat sheet

| Task | Command |
|------|---------|
| Initialize Terraform | `terraform init` |
| Preview changes | `terraform plan` |
| Create infrastructure | `terraform apply` |
| Destroy infrastructure | `terraform destroy` |
| Connect kubectl | `aws eks update-kubeconfig --region ap-south-1 --name <cluster>` |
| List clusters | `aws eks list-clusters --region ap-south-1` |
| Watch nodes | `kubectl get nodes -w` |
| All pods | `kubectl get pods -A` |
| DaemonSets | `kubectl get daemonset -A` |
| Scale a deployment | `kubectl scale deployment <name> --replicas=2 -n <ns>` |
| Pod details/events | `kubectl describe pod <name> -n <ns>` |
| StorageClasses | `kubectl get storageclass` |
| CSI drivers | `kubectl get csidriver` |
| StatefulSets / PVCs | `kubectl get sts` / `kubectl get pvc` |

The instructor used shell aliases: `k` = `kubectl`, `kgp` = `kubectl get pods`, `kgn` = `kubectl get nodes`.

---

## 12. Revision checklist

- [ ] I can explain what each Terraform file does
- [ ] I know why EKS needs separate cluster, node and pod IAM roles
- [ ] I can run `init` → `plan` → `apply` and read the plan summary
- [ ] I can connect `kubectl` with `update-kubeconfig`
- [ ] I can explain why a pod goes `Pending` and how the Cluster Autoscaler helps
- [ ] I know what a DaemonSet is and which add-ons run as DaemonSets
- [ ] I can write a StorageClass, Headless Service and StatefulSet
- [ ] I understand `volumeClaimTemplates` and `WaitForFirstConsumer`
- [ ] I can explain Node Affinity in one sentence
- [ ] I know how to clean up to avoid AWS charges

---

### What was not visible in the screenshots

- The full contents of `eks.tf`, `iam.tf` and `variables.tf`. Those sections are reconstructed from the plan output.
- Applying the StatefulSet and checking its pods and PVCs.
- Pod Affinity / Anti-Affinity and the remaining affinity examples.
- The Kubernetes theory listed in the video description (architecture, Pods, Deployments, Services).
