# Datadog Kubernetes Observability Stack
> Built by [Stellaksh Digital](https://stellaksh.com)

## What This Implements

Full-stack observability for GKE workloads using Datadog:

| Layer | Coverage |
|---|---|
| Infrastructure | Node CPU, memory, disk, network |
| Kubernetes | Pod health, restarts, HPA, PVC |
| APM | Distributed tracing, service maps |
| Logs | Centralized log collection, parsing |
| Network | Service-to-service traffic monitoring |
| Alerts | Error rate, crash loops, latency SLOs |

## Quick Deploy

```bash
# Add Datadog Helm repo
helm repo add datadog https://helm.datadoghq.com
helm repo update

# Create API key secret
kubectl create secret generic datadog-api-key \
--from-literal=api-key=YOUR_API_KEY

# Deploy Datadog agent
helm install datadog datadog/datadog \
-f helm/datadog-values.yaml \
--namespace monitoring \
--create-namespace

Alerts Included

• High HTTP error rate (>5% triggers PagerDuty)
• Pod CrashLoopBackOff detection
• Node memory pressure
• Deployment rollout failures

Real-World Results

Implementing this stack reduced MTTR
from 4 hours to under 25 minutes by
surfacing user-impact signals before
infrastructure metrics degrade.

Stellaksh Digital | stellaksh.com
