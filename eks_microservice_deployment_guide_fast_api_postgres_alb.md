# 🚀 EKS Microservice Deployment Guide (Production-Ready)

This guide covers end-to-end deployment of a FastAPI microservice with PostgreSQL on Amazon EKS using:
- EKS Cluster (eksctl)
- EBS CSI (Persistent Storage)
- Kubernetes (Deployments, StatefulSets, Services)
- AWS Load Balancer Controller (ALB Ingress)

---

# 📌 1. Create EKS Cluster

```bash
eksctl create cluster \
  --name microservices-cluster \
  --region ap-south-1 \
  --version 1.35 \
  --nodegroup-name microservices-nodegroup \
  --node-type t3.medium \
  --nodes 2 \
  --managed
```

```bash
aws eks update-kubeconfig --name <cluster-name> --region <aws-region>
```

---

# 📌 2. Enable OIDC (Required for IAM Roles)

```bash
eksctl utils associate-iam-oidc-provider \
  --region ap-south-1 \
  --cluster microservices-cluster \
  --approve
```

---

# 📌 3. Install EBS CSI Driver

```bash
eksctl create addon \
  --name aws-ebs-csi-driver \
  --cluster microservices-cluster \
  --region ap-south-1
```

---

# 📌 4. Create StorageClass (gp3)

## gp3-storageclass.yaml
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: gp3
allowVolumeExpansion: true
```

```bash
kubectl apply -f gp3-storageclass.yaml
```

---

# 📌 5. Create Namespace

## namespace.yaml
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: microservices-dev
```

```bash
kubectl apply -f namespace.yaml
```

---

# 📌 6. Create Secret

## secret.yaml
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
  namespace: microservices-dev
type: Opaque
stringData:
  POSTGRES_PASSWORD: postgres
```

```bash
kubectl apply -f secret.yaml
```

---

# 📌 7. PostgreSQL Deployment (StatefulSet)

## postgres-service.yaml
```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-service
  namespace: microservices-dev
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - port: 5432
```

---

## postgres-statefulset.yaml
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: microservices-dev
spec:
  serviceName: postgres-service
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:16-alpine
        ports:
        - containerPort: 5432

        env:
        - name: POSTGRES_DB
          value: appdb
        - name: POSTGRES_USER
          value: postgres
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: POSTGRES_PASSWORD
        - name: PGDATA
          value: /var/lib/postgresql/data/pgdata

        volumeMounts:
        - name: pgdata
          mountPath: /var/lib/postgresql/data

        readinessProbe:
          exec:
            command: ["pg_isready", "-U", "postgres"]
          initialDelaySeconds: 10
          periodSeconds: 5

        livenessProbe:
          exec:
            command: ["pg_isready", "-U", "postgres"]
          initialDelaySeconds: 30
          periodSeconds: 10

  volumeClaimTemplates:
  - metadata:
      name: pgdata
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: gp3
      resources:
        requests:
          storage: 2Gi
```

---

# 📌 8. FastAPI Deployment

## fastapi-deployment.yaml
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fastapi-app
  namespace: microservices-dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: fastapi
  template:
    metadata:
      labels:
        app: fastapi
    spec:
      containers:
      - name: fastapi
        image: 288761736206.dkr.ecr.ap-south-1.amazonaws.com/fastapi-app:latest
        ports:
        - containerPort: 8000

        env:
        - name: DB_HOST
          value: postgres-service
        - name: DB_PORT
          value: "5432"
        - name: DB_NAME
          value: appdb
        - name: DB_USER
          value: postgres
        - name: DB_PASSWORD
          value: postgres

        livenessProbe:
          httpGet:
            path: /health/live
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10

        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 5
```

---

## fastapi-service.yaml
```yaml
apiVersion: v1
kind: Service
metadata:
  name: fastapi-service
  namespace: microservices-dev
spec:
  type: ClusterIP
  selector:
    app: fastapi
  ports:
    - port: 8000
      targetPort: 8000
```

---

# 📌 9. Install Helm

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

---

# 📌 10. IAM Setup for AWS Load Balancer Controller

## Download IAM Policy
```bash
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/install/iam_policy.json
```

## Create IAM Policy
```bash
aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json
```

## Create IAM Service Account (IRSA)
```bash
eksctl create iamserviceaccount \
  --cluster microservices-cluster \
  --namespace kube-system \
  --name aws-load-balancer-controller \
  --attach-policy-arn arn:aws:iam::<YOUR_ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
  --region ap-south-1 \
  --approve
```

---

# 📌 11. Install AWS Load Balancer Controller

## Add repo
```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update
```

## Install
```bash
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=microservices-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=ap-south-1 \
  --set vpcId=<YOUR_VPC_ID>
```

---

# 📌 12. Ingress (ALB)

## ingress.yaml
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: fastapi-ingress
  namespace: microservices-dev
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/healthcheck-path: /health/ready
spec:
  ingressClassName: alb
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: fastapi-service
            port:
              number: 8000
```

```bash
kubectl apply -f ingress.yaml
```

---

# 📌 12. Verify Deployment

```bash
kubectl get pods -n microservices-dev
kubectl get svc -n microservices-dev
kubectl get ingress -n microservices-dev
```

---

# 🌐 Access Application

```text
http://<ALB-DNS>
```

---

# 🎯 Final Architecture

```
User → ALB → Ingress → FastAPI → Postgres → EBS
```

---

# 🧠 Production Improvements

- Add HTTPS (ACM)
- Use RDS instead of in-cluster DB
- Add HPA (autoscaling)
- Add CI/CD pipeline
- Add monitoring (Prometheus + Grafana)

---

# ✅ Done

You now have a production-ready microservice on AWS EKS 🚀

