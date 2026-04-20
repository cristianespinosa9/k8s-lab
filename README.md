# k8s-lab

Laboratorio personal de Kubernetes con GitOps (ArgoCD).

## Estructura

- `apps/` — Aplicaciones desplegadas por ArgoCD
- `infrastructure/` — Componentes de plataforma
- `argocd/` — Manifests `Application` de ArgoCD

## Stack

- k3s (Ubuntu VM en Hyper-V)
- Traefik (ingress, incluido en k3s)
- kube-prometheus-stack (monitoreo)
- ArgoCD (GitOps)
