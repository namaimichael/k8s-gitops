# k8s-metal-lab — GitOps Repository

ArgoCD App-of-Apps structure for `cloudnative-lab.duckdns.org`.

## Structure

```
.
├── apps/                          # ArgoCD Application manifests (watched by App-of-Apps)
│   ├── longhorn.yaml              # Longhorn CSI — persistent storage on /dev/sdb
│   ├── cert-manager.yaml          # Cert-Manager + DuckDNS webhook
│   ├── ingress-nginx.yaml         # Ingress controller
│   └── palette.yaml               # Spectro Cloud Palette agent
└── infrastructure/
    ├── cert-manager/
    │   └── cluster-issuer.yaml    # Let's Encrypt prod + staging issuers
    ├── metallb/
    │   └── ip-pool.yaml           # MetalLB IP pool 192.168.65.201-220
    ├── longhorn/                  # Longhorn additional config if needed
    └── palette/                   # Palette cluster profile overrides
```

## Bootstrap Flow

```
make all
  └── make configure
        ├── common role     → system prep + /dev/sdb partition for Longhorn
        ├── containerd      → container runtime
        ├── kubernetes      → kubeadm/kubelet/kubectl v1.30
        ├── control-plane   → kubeadm init + Calico CNI
        ├── worker          → kubeadm join
        └── addons role
              ├── MetalLB install + IP pool (needed before ArgoCD LB)
              ├── ArgoCD install
              ├── Secrets seeded (DuckDNS token, Palette API key)
              └── App-of-Apps applied → ArgoCD takes over everything else
```

## Secrets

Secrets are pre-seeded by Ansible from `.env` variables before ArgoCD syncs:
- `cert-manager/duckdns-token` — DuckDNS API token
- `palette-system/palette-agent-secret` — Spectro Cloud API key + project UID

These are **never stored in Git**. Add to your `.env`:
```
DUCKDNS_TOKEN=your-token-here
PALETTE_API_KEY=your-key-here
PALETTE_PROJECT_UID=your-uid-here
GITOPS_REPO_URL=https://github.com/youruser/k8s-gitops
GITOPS_REPO_BRANCH=main
```

## ArgoCD Access

After `make configure` completes, credentials are printed to the terminal.
URL is the MetalLB-assigned IP on port 443.
