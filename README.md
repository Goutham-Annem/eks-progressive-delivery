# eks-progressive-delivery

> Production-safe deployment strategies on EKS: Blue/Green, Canary, and A/B testing with Argo Rollouts + AWS ALB.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Strategies covered

| Strategy | Use case | Rollback time |
|----------|----------|---------------|
| **Blue/Green** | Zero-downtime major releases | < 30 seconds |
| **Canary** | Risk-controlled gradual rollout | Automatic on error rate breach |
| **A/B Testing** | Feature flags by header/cookie | Manual promotion |

## Architecture

```
Internet
   │
   ▼
┌──────────────────────────────────────────────────────┐
│                    AWS ALB                            │
│  Listener Rules:                                      │
│    weight: 90% → Target Group (stable / blue)        │
│    weight: 10% → Target Group (canary / green)       │
└──────────────────────────────────────────────────────┘
          │                          │
          ▼                          ▼
   ┌─────────────┐           ┌─────────────┐
   │   Stable    │           │   Canary    │
   │  (v1.2.0)  │           │  (v1.3.0)  │
   └─────────────┘           └─────────────┘
          │
          ▼
   Argo Rollouts Controller
   ├── Watches error rate from Prometheus
   ├── Pauses if error rate > 1%
   └── Auto-promotes if p99 latency OK
```

## Quick Start

### 1. Install Argo Rollouts + ALB integration

```bash
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml

# Install kubectl plugin
curl -LO https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-darwin-arm64
chmod +x kubectl-argo-rollouts-darwin-arm64
mv kubectl-argo-rollouts-darwin-arm64 /usr/local/bin/kubectl-argo-rollouts
```

### 2. Deploy a canary rollout

```bash
kubectl apply -f argo-rollouts/canary-rollout.yaml
kubectl apply -f argo-rollouts/alb-ingress.yaml
kubectl apply -f argo-rollouts/analysis-template.yaml
```

### 3. Trigger a canary release

```bash
# Update the image — Argo Rollouts takes over from here
kubectl argo rollouts set image my-app my-app=myrepo/my-app:v2.0.0

# Watch progress
kubectl argo rollouts get rollout my-app --watch
```

### 4. Promote or abort

```bash
# Manually promote to next step
kubectl argo rollouts promote my-app

# Abort and auto-rollback
kubectl argo rollouts abort my-app
```

## Automated Analysis

The included `AnalysisTemplate` checks:
- **Error rate** — HTTP 5xx / total requests < 1% (from Prometheus)
- **P99 latency** — < 500ms (from Prometheus)
- **Success rate** — > 99% (from CloudWatch)

If any metric fails during canary, Argo Rollouts automatically aborts and rolls back.

## Files

```
eks-progressive-delivery/
├── argo-rollouts/
│   ├── canary-rollout.yaml       # Rollout with ALB weight steps
│   ├── bluegreen-rollout.yaml    # Blue/Green with preview service
│   ├── analysis-template.yaml   # Prometheus + CloudWatch analysis
│   └── alb-ingress.yaml         # ALB IngressGroup config
└── terraform/
    └── main.tf                  # Argo Rollouts + ALB controller IaC
```

## License

MIT — by [Goutham Annem](https://linkedin.com/in/goutham-annem)
