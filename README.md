# Cert-Manager for Ingress - EKS

# **High-Level Overview — What cert-manager Actually Does**

Cert-manager’s job:

1. Watch for Certificate resources
2. Contact ACME (e.g., Let’s Encrypt)
3. Solve domain validation (HTTP-01 / DNS-01)
4. Get the certificate
5. Store the certificate in a Kubernetes Secret
6. Auto-renew certificates

To do this, cert-manager uses several internal controllers and CRDs.

---

# Diagram

```
                          ┌─────────────────────────┐
                          │    Let’s Encrypt (ACME) │
                          └──────────────▲──────────┘
                                         │
                                Certificate Request
                                         │
                           ┌─────────────┴─────────────┐
                           │       cert-manager         │
                           │  (ACME + DNS01 Solver)     │
                           └─────────────▲─────────────┘
                                         │
                                DNS TXT Challenge
                                         │
                     ┌───────────────────┴───────────────────┐
                     │               Route53                 │
                     │   _acme-challenge.example.com (TXT)   │
                     └───────────────────▲───────────────────┘
                                         │
                               Ingress Annotation
                                         │
                 ┌───────────────────────┴────────────────────────┐
                 │                 HAProxy Ingress                 │
                 │  myapp.example.com → Apache / Nginx Services   │
                 └───────────────────────▲────────────────────────┘
                                         │
                                       Client
```

---

# **PRE-REQUISITES**

- AWS EKS cluster (working)
- kubectl installed & configured
- Helm installed
- awscli installed
- Domain hosted on Route53

# **Core Components**

## **Custom Resource Definitions (CRDs)**

Cert-manager installs extra Kubernetes resource types:

### **a) Certificate**

What you WANT — tells cert-manager:

- domain name (DNS name)
- issuer to use
- secret name to store final cert

Example:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
```

---

### **b) Issuer**

Issuer = a way to obtain certificates (namespace level).

### **c) ClusterIssuer**

Same as Issuer but works cluster-wide.

These specify:

- ACME configuration
- DNS01 solver (Route53, Cloudflare, etc.)
- Email, server URL

---

### **d) CertificateRequest**

This is like an internal **CSR (Certificate Signing Request)** created by cert-manager.

- Created by Certificate controller
- Passed to ACME or CA issuer

---

### **e) Order**

ACME-specific object.

One CertificateRequest → multiple Orders (one per DNS name).

Order tracks:

- ACME challenge creation
- ACME authorization lifecycle

---

### **f) Challenge**

ACME DNS-01 / HTTP-01 challenge object.

Example for DNS01:

- cert-manager must create a TXT record like
    
    `_acme-challenge.example.com`
    

Challenge tells cert-manager:

- which solver to use
- challenge token

---

### **📝 Summary of cert-manager CRDs**

| CRD | Purpose |
| --- | --- |
| **Certificate** | You request a certificate |
| **Issuer/ClusterIssuer** | Tells how to get certificates |
| **CertificateRequest** | Internal CSR job |
| **Order** | ACME order lifecycle |
| **Challenge** | DNS/HTTP validation steps |

---

# **Controllers inside cert-manager**

Controllers are loops that watch the CRDs and update them.

---

## **Certificate Controller**

- Watches **Certificate** resources
- Ensures secret exists
- Creates **CertificateRequest**
- Triggers issuance & renewals

---

## **CertificateRequest Controller**

- Takes CertificateRequest
- Figures out which issuer to use
- Calls ACME issuer, CA issuer, or SelfSigned issuer

---

## **ACME Controller**

Handles ACME protocols:

- Creates Orders
- Creates Challenges
- Communicates with Let’s Encrypt

---

## **Order Controller**

Manages lifecycle of ACME orders:

- Check if all domains validated
- Request certificate
- Mark complete

---

## **Challenge Controller**

Very important.

For DNS-01 (Route53):

- Reads challenge token
- Connects to AWS Route53
- Creates TXT record
- Waits for propagation
- Tells ACME that challenge is ready
- Deletes TXT record after success

---

## **Ingress-Shim Controller**

Automates cert generation for Ingress.

If you add this annotation to your Ingress:

```
cert-manager.io/cluster-issuer: "letsencrypt-prod"
```

This controller automatically creates the Certificate resource.

---

## **Key Manager Controller**

Handles:

- creating private keys
- storing them in Secrets
- reusing during renewals

---

## **Readiness & Health Controllers**

Maintain:

- status conditions
- readiness of issuers and certificates

---

# **How All Components Work Together (Flow Explanation)**

Here’s the full lifecycle when cert-manager requests a certificate:

---

### **STEP 1 — You create a Certificate resource**

```yaml
kind: Certificate
metadata:
  name: example
```

---

### **STEP 2 — Certificate Controller reacts**

- Sees a missing Secret
- Generates a private key
- Creates a CertificateRequest

---

### **STEP 3 — CertificateRequest Controller finds Issuer**

- Checks ACME issuer
- Creates an Order with Let’s Encrypt

---

### **STEP 4 — Order Controller creates Challenges**

For each DNS name:

- challenge created
- saved as Challenge CRD

---

### **STEP 5 — Challenge Controller solves challenge**

For DNS01 with Route53:

- Calls AWS API
- Adds TXT record:
    
    `_acme-challenge.example.com`
    
- Tells ACME to check DNS
- Waits
- ACME validates
- cert-manager deletes TXT record

---

### **STEP 6 — Order completes**

Let’s Encrypt issues certificate.

---

### **STEP 7 — CertificateRequest is marked Ready**

---

### **STEP 8 — Certificate Controller writes the Secret**

Secret contains:

- TLS private key
- Full chain
- Certificate

Stored as:

```
kind: Secret
type: kubernetes.io/tls
```

---

### **STEP 9 — Auto Renewal**

cert-manager will renew:

- 30 days before expiry
- re-run the entire ACME flow

When you install cert-manager trrough helm,It installs only **3 pods**, but they internally run **many controllers**.

This is how Kubernetes controllers work: **1 pod can run many controllers inside a single binary**.

Cert-manager deploys these three components:

```
cert-manager
cert-manager-webhook
cert-manager-cainjector
```

But inside the **cert-manager** pod, the process runs **15–20 controllers internally**, all compiled into a single Go binary.

This is normal.

---

# **Breakdown of the 3 Pods and Their Responsibilities**

## **1. cert-manager (main controller manager)**

This is the BIG one.

Inside this single pod, cert-manager runs **all the controllers I listed earlier**:

| Controller | Runs Inside cert-manager Pod? |
| --- | --- |
| Certificate Controller | ✅ |
| CertificateRequest Controller | ✅ |
| ACME Controller | ✅ |
| Order Controller | ✅ |
| Challenge Controller | ✅ |
| Ingress-Shim Controller | ✅ |
| Key Manager Controller | ✅ |
| Certificates Trigger | ✅ |
| Certificates Issuing | ✅ |
| Certificates Readiness | ✅ |
| Certificates Revision Manager | ✅ |
| Approver Controller | ✅ |
| ClusterIssuer Controller | ✅ |
| Issuer Controller | ✅ |

When you saw logs like this:

```
starting controller certificates-readiness
starting controller challenges
starting controller certificaterequests-issuer-acme
```

Those are **internal controllers inside the cert-manager pod**.

🔹 **cert-manager pod = the brain running all controllers**

---

## **2. cert-manager-webhook**

This pod is responsible for:

✔ Validating resources

✔ Mutating resources (adding defaults)

✔ Ensuring certificates follow schema

Whenever you create a Certificate or Issuer, Kubernetes talks to this webhook.

---

## **3. cert-manager-cainjector**

This pod is responsible for:

✔ Injecting CA bundles into CRDs

✔ Managing TLS for webhooks

✔ Keeping certificates up to date inside Kubernetes API objects

Required because cert-manager uses dynamic webhooks.

---

# **So where are the controllers?**

They are inside the **cert-manager** pod.

Not separate pods.

This is the same way Kubernetes itself works:

- kube-controller-manager pod runs **10+ controllers**
- but it's only 1 pod

So cert-manager copies that architecture.

---

# How to verify the internal controllers running inside cert-manager pod

Run:

```
kubectl logs -n cert-manager deploy/cert-manager | grep "starting controller"
```

You will see output like this:

```
starting controller challenges
starting controller orders
starting controller certificaterequests-issuer-acme
starting controller certificates-readiness
starting controller certificates-trigger
starting controller clusterissuers
starting controller issuers
...
```

This shows **all internal controllers**, even though only **one pod** runs them.

# LAB:

## **PART 1 — Install HAProxy Ingress Controller**

Add repo & install:

```bash
helm repo add haproxytech https://haproxytech.github.io/helm-charts
helm install kubernetes-ingress haproxytech/kubernetes-ingress --version 1.46.1
```

Fetch default values:

```bash
helm show values haproxytech/kubernetes-ingress > haproxy-values.yaml3. Edit **haproxy-values.yaml**
```

Change service to LoadBalancer:

```yaml
controller:
  service:
    type: LoadBalancer
    enablePorts:
      quic: false   # required for EKS if ELB fails to create

```

Upgrade with new config:

```bash
helm upgrade kubernetes-ingress haproxytech/kubernetes-ingress -f haproxy-values.yaml
```

Check LoadBalancer:

```bash
kubectl get svc -n default
```

## **PART 2 — Deploy Sample Apps (Apache & Nginx)**

Create namespaces

```bash
kubectl create ns apache
kubectl create ns nginx
```

Install Apache

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install my-apache bitnami/apache --version 11.4.29 -n apache
```

Install Nginx

```bash
helm install my-nginx bitnami/nginx --version 22.3.3 -n nginx
```

## Edit both values files to enable Ingress

Add annotations:

```yaml
annotations:
  cert-manager.io/cluster-issuer: "letsencrypt-prod"
  kubernetes.io/ingress.class: haproxy
```

Add TLS:

```yaml
tls: true
```

Upgrade both charts:

```bash
helm upgrade my-apache bitnami/apache -n apache -f apache-values.yaml
helm upgrade my-nginx bitnami/nginx -n nginx -f nginx-values.yaml
```

## PART 3 — Install cert-manager

Install CRDs and controller:

```bash
# Add the Jetstack Helm repository
helm repo add jetstack https://charts.jetstack.io --force-update

# Install the cert-manager helm chart
helm install \
  cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --version v1.19.1 \
  --set crds.enabled=true
```

Check pods:

```bash
kubectl get po -n cert-manager
```

Expected:

```
cert-manager
cert-manager-webhook
cert-manager-cainjector
```

## **Understanding cert-manager Internals** (Simple Diagram)

```
Certificate → CertificateRequest → Order → Challenge → Route53 TXT Record → Ready
```

## **PART 4 — Configure IRSA for Route53 DNS-01**

cert-manager needs to create **TXT records in Route53** in order to perform **ACME DNS-01 validation**.

To enable this, we must first create an **Issuer or ClusterIssuer** that cert-manager will use for issuing certificates.

Before applying the Issuer, we must grant cert-manager **permissions to access Route53**. We’ll do this by configuring **IRSA (IAM Roles for Service Accounts)** so that the cert-manager pod can assume an IAM role with the required Route53 permissions.

(You may also use AWS Pod Identity instead, but here we’ll proceed with IRSA.)

### Step 1 — IAM Policy

`cert-manager-route53-policy.json`

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "route53:GetChange",
            "Resource": "arn:aws:route53:::change/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "route53:ChangeResourceRecordSets",
                "route53:ListResourceRecordSets"
            ],
            "Resource": "arn:aws:route53:::hostedzone/*",
            "Condition": {
                "ForAllValues:StringEquals": {
                    "route53:ChangeResourceRecordSetsRecordTypes": [
                        "TXT"
                    ]
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": "route53:ListHostedZonesByName",
            "Resource": "*"
        }
    ]
}
```

Create policy:

```bash
aws iam create-policy \
  --policy-name cert-manager-route53-policy \
  --policy-document file://cert-manager-route53-policy.json
```

### Step 2 — Create Trust Relationship (IRSA)

Get EKS OIDC provider:

```bash
aws eks describe-cluster --name eks-test \
  --query "cluster.identity.oidc.issuer" --output text
```

Output example:

```
https://oidc.eks.us-east-1.amazonaws.com/id/B668B8E1216F0F22E19C62271808936D
```

Use it in trust:

`trust.json`

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Federated": "arn:aws:iam::104249692103:oidc-provider/oidc.eks.us-east-1.amazonaws.com/id/B668B8E1216F0F22E19C62271808936D"
            },
            "Action": "sts:AssumeRoleWithWebIdentity",
            "Condition": {
                "StringEquals": {
                    "oidc.eks.us-east-1.amazonaws.com/id/B668B8E1216F0F22E19C62271808936D:sub": "system:serviceaccount:cert-manager:cert-manager"
                }
            }
        }
    ]
}
```

Create the role:

```bash
aws iam create-role \
  --role-name cert-manager-route53-role \
  --assume-role-policy-document file://trust.json
```

Attach policy:

```bash
aws iam attach-role-policy \
  --role-name cert-manager-route53-role \
  --policy-arn arn:aws:iam::<ACCOUNT-ID>:policy/cert-manager-route53-policy
```

Make sure you change account ID and OIDC provider .

### Step 3 — Annotate cert-manager ServiceAccount with IAM Role

Get cert-manager values:

```bash
helm show values jetstack/cert-manager > cert-values.yaml

```

Edit:

```yaml
serviceAccount:
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::<ACCOUNT-ID>:role/cert-manager-route53-role
```

Upgrade:

```bash
helm upgrade cert-manager jetstack/cert-manager \
  -n cert-manager -f cert-values.yaml
```

Verify annotation:

```bash
kubectl get sa cert-manager -n cert-manager -o yaml
```

```json
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::104249692103:role/cert-manager-route53-role
```

## **PART 5 — Create ClusterIssuer (Let’s Encrypt Production)**

`cluster-issuer.yaml`

```json
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    email: laxmikantag903@gmail.com
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-prod-secret
    solvers:
    - dns01:
        route53:
          region: us-east-1
          role: arn:aws:iam::104249692103:role/cert-manager-route53-role
          auth:
            kubernetes:
              serviceAccountRef:
                name: cert-manager
```

Apply it:

```bash
kubectl apply -f cluster-issuer.yaml
```

Check status:

```bash
kubectl get clusterissuer
```

Must show:

```
READY   True
```

<aside>
💡

You might be Thinking

# **Why cert-manager works without explicitly specifying the hosted zone ID**

When cert-manager performs a **DNS-01 challenge**, it must create a TXT record like:

```
_acme-challenge.example.com  →  TXT  "random-challenge-value"
```

To know *where* to put this record, cert-manager must find **which Route53 hosted zone corresponds to the domain**.

But you did NOT give it the hosted zone ID.

So **how does it find it?**

---

# 1. Cert-manager calls `ListHostedZonesByName`

Your IAM policy allows:

```json
{
  "Effect": "Allow",
  "Action": "route53:ListHostedZonesByName",
  "Resource": "*"
}
```

This exact API is the key.

cert-manager uses this API to ask AWS:

> “Give me all Route53 hosted zones matching this domain name.”
> 

For example, if your certificate is for:

```
myapp.example.com
```

cert-manager sends:

```
ListHostedZonesByName(DNSName = "example.com")
```

AWS returns a list like:

| Hosted Zone Name | Hosted Zone ID |
| --- | --- |
| example.com. | Z123ABC456XYZ |

Boom — now cert-manager knows YOUR hosted zone ID, without you writing it anywhere.

---

# 2. Cert-manager automatically selects the correct hosted zone

cert-manager internally has logic:

1. Find all hosted zones returned by AWS.
2. Match the zone suffix with your domain.
3. Choose the **closest match**.

Example:

If you have hosted zones:

- `example.com`
- `dev.example.com`

And your certificate is for:

```
service.dev.example.com
```

Cert-manager automatically picks:

```
Hosted Zone = dev.example.com
```

It chooses **longest suffix match**.

---

# 🧠 3. Then it creates the TXT record using:

```
route53:ChangeResourceRecordSets
route53:ListResourceRecordSets
```

These permissions are allowed in your IAM policy:

```json
"Resource": "arn:aws:route53:::hostedzone/*"
```

This means cert-manager can change DNS records in **any** hosted zone (for TXT only, because of the condition):

```json
"route53:ChangeResourceRecordSetsRecordTypes": ["TXT"]
```

This is **exactly what cert-manager needs**.

</aside>

## **PART 6 — Enable HTTPS on Applications**

Edit both Ingress configs (Apache + Nginx):

```
annotations:
  cert-manager.io/cluster-issuer: letsencrypt-prod
tls: true
```

Upgrade apps:

```bash
helm upgrade my-apache bitnami/apache -n apache -f apache-values.yaml
helm upgrade my-nginx bitnami/nginx -n nginx -f nginx-values.yaml
```

## **PART 7 — Test Certificates**

Check certs:

```bash
kubectl get certificate -n apache
kubectl get certificate -n nginx
```

Example output:

```
apache.training.infypedia.org-tls   True
nginx.training.infypedia.org-tls    True
```

Inspect orders:

```bash
kubectl get orders -A
```

# **FINAL RESULT**

✔ Apache → HTTPS working

✔ Nginx → HTTPS working

✔ cert-manager → Automatically creating certificates

✔ Route53 → Solving DNS-01

✔ HAProxy → Load-balancing traffic

✔ Everything → Auto-renewing

---
