# Mini Shop Security Lab

<div align="center">

![Shield](https://img.shields.io/badge/Kubernetes-Security_Lab-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Status](https://img.shields.io/badge/Status-Production_Ready-22C55E?style=for-the-badge)
![License](https://img.shields.io/badge/Purpose-Learning_%26_Training-8B5CF6?style=for-the-badge)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.gif">
  <img alt="Mini Shop security architecture animation" src="assets/hero-light.gif" width="900">
</picture>

<h3>Secure a mini e-commerce platform in Kubernetes.</h3>

</div>

---

## Why this project?

Mini Shop Security Lab demonstrates how to move Kubernetes workloads from an insecure baseline to a hardened configuration. It is designed for workshops, security training, interviews, and hands-on platform engineering practice.

<table>
  <tr>
    <td align="center"><b>🛡️ Workload Security</b><br>Non-root containers<br>Seccomp & capabilities<br>Read-only filesystems</td>
    <td align="center"><b>🔐 Identity & Access</b><br>Minimal service accounts<br>Least-privilege RBAC<br>Token automount disabled</td>
    <td align="center"><b>🌐 Network Isolation</b><br>Default deny policies<br>Restricted pod traffic<br>Explicit DNS access</td>
  </tr>
</table>

## Animated architecture

```mermaid
flowchart LR
  U(["🌍 User"]) --> F["🖥️ Frontend"]
  F --> P["💳 Payments"]
  F --> D[("🗄️ Database")]
  P --> D

  NP["🛡️ NetworkPolicy"] -. protects .-> F
  NP -. protects .-> P
  NP -. protects .-> D

  RB["🔑 RBAC / Intern"] -. watches .-> F

  style U fill:#0EA5E9,stroke:#38BDF8,color:#fff
  style F fill:#8B5CF6,stroke:#A78BFA,color:#fff
  style P fill:#EC4899,stroke:#F472B6,color:#fff
  style D fill:#F59E0B,stroke:#FBBF24,color:#fff
  style NP fill:#10B981,stroke:#34D399,color:#fff
  style RB fill:#6366F1,stroke:#818CF8,color:#fff
```

## Repository structure

| Folder | Purpose |
|---|---|
| [`baselines/`](baselines/) | Original manifests used as the insecure starting point |
| [`secure/`](secure/) | Hardened Deployments and Services |
| [`rbac/`](rbac/) | ServiceAccount, Role, and RoleBinding example |
| [`policies/`](policies/) | Default-deny and service-specific NetworkPolicies |
| [`docs/`](docs/) | Team playbook and workshop resources |
| [`assets/`](assets/) | README animations and visual assets |

## Security comparison

| Control | Baseline | Secured |
|---|:---:|:---:|
| Non-root execution | ❌ | ✅ |
| Read-only root filesystem | ❌ | ✅ |
| Dropped Linux capabilities | ❌ | ✅ |
| `allowPrivilegeEscalation: false` | ❌ | ✅ |
| Seccomp `RuntimeDefault` | ❌ | ✅ |
| CPU and memory limits | ❌ | ✅ |
| Service-account token disabled | ❌ | ✅ |

## Quick start

### 1. Create a cluster

```bash
kind create cluster --name mini-shop
```

### 2. Apply the baseline

```bash
kubectl apply -f baselines/
kubectl apply -f rbac/rbac-intern.yaml
kubectl apply -f policies/policy.yaml
```

### 3. Apply the hardened manifests

```bash
kubectl apply -f secure/
```

### 4. Verify the deployment

```bash
kubectl get pods,svc
kubectl get psp,networkpolicy 2>/dev/null || true
kubectl get networkpolicy
```

> ⚠️ Use this lab only in a local or dedicated training cluster.

## Included workshop resource

Open the [Mini Shop Team Playbook](docs/Mini_Shop_Team_Playbook_v4_Designed.pdf) for the full exercise, team roles, tasks, and delivery checklist.

## Recommended validation

```bash
kubectl apply --dry-run=client --validate=true -f baselines/
kubectl apply --dry-run=client --validate=true -f secure/
kubectl apply --dry-run=client --validate=true -f rbac/
kubectl apply --dry-run=client --validate=true -f policies/
```

## Learning outcomes

- Understand Pod security contexts and container hardening
- Enforce least privilege with Kubernetes RBAC
- Design default-deny network segmentation
- Compare baseline and production-oriented workloads
- Communicate security improvements clearly during a workshop or incident review

---

<div align="center">

**Built for learning • Designed for clarity • Hardened for the workshop**

</div>
