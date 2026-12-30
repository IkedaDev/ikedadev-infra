# ikedadev-infra — Memoria Persistente GitOps

Monorepo **GitOps declarativo** (única fuente de verdad) para el clúster **K3s en Raspberry Pi 5 (`linux/arm64`)**.

## 1. Topología del Clúster

| Componente | Rol | Recurso real en este repo |
| :--- | :--- | :--- |
| **K3s (`linux/arm64`)** | Clúster single-node en Raspberry Pi 5 | — (todas las imágenes deben soportar `linux/arm64`) |
| **ArgoCD** | Reconciliación GitOps desde `main` | `infrastructure/argocd/argocd-local-ingress.yaml` (`argo.local`, ns `argocd`) *(Applications configuradas en el clúster)* |
| **Traefik** | Ingress Controller + TLS termination | `infrastructure/traefik/redirect-middleware.yaml` (`redirect-https`, ns `kube-system`) |
| **Cert-Manager** | Emisión automática de certificados TLS | `infrastructure/cert-manager/letsencrypt-prod.yaml` (`ClusterIssuer/letsencrypt-prod`, HTTP-01) |
| **Sealed Secrets** | Cifrado asimétrico de secretos en Git | `pub-cert.pem` (raíz del repo) + `kind: SealedSecret` (`bitnami.com/v1alpha1`) |
| **MetalLB** | LoadBalancer L2 en red local | `infrastructure/metallb/config.yml` (`IPAddressPool/first-pool` `192.168.1.100`, ns `metallb-system`) |
| **Longhorn** | StorageClass SSD (`longhorn`) | PVCs de PostgreSQL in-cluster (`tenants/anami/*/databases/postgres-pvc.yaml`) |

---

## 2. Mapa Real del Repositorio

```text
ikedadev-infra/
├── pub-cert.pem                                # Llave pública kubeseal (NO modificar ni rotar sin coordinación)
├── infrastructure/
│   ├── argocd/argocd-local-ingress.yaml        # Ingress local argo.local -> argocd-server:80 (ns: argocd)
│   ├── cert-manager/letsencrypt-prod.yaml      # ClusterIssuer letsencrypt-prod (ACME HTTP-01 via traefik)
│   ├── metallb/config.yml                      # IPAddressPool (192.168.1.100) + L2Advertisement (ns: metallb-system)
│   └── traefik/redirect-middleware.yaml        # Middleware redirect-https (ns: kube-system)
└── tenants/
    ├── ikedadev/
    │   ├── qa/                                 # ns: ikedadev-qa (ikedadev-qa-ns.yaml)
    │   │   ├── ikeda-monolith/                 # Deployment, Service, ConfigMap, SealedSecret, Ingress
    │   │   ├── portal-bff/                     # Deployment, Service, ConfigMap, SealedSecret, Ingress
    │   │   └── platform-billing-cronjob.yaml   # ConfigMap + CronJob platform-billing-daily (ver nota abajo)
    │   └── prod/                               # ns: ikedadev-prod (ikedadev-ns.yaml)
    │       ├── ikeda-monolith/                 # Deployment, Service, ConfigMap, SealedSecret, Ingress
    │       ├── portal-bff/                     # Deployment, Service, ConfigMap, SealedSecret, Ingress
    │       ├── ikeda-dc/discord/               # Deployment + SealedSecret (bot sin Ingress)
    │       └── portfolio/                      # Deployment, Service, Ingress
    ├── anami/
    │   ├── qa/                                 # ns: anami-masoterapia-qa (anami-ns.yaml)
    │   │   ├── backend/                        # Deployment (+ initContainer prisma-migrate), SealedSecret, Ingress
    │   │   ├── frontend/                       # Deployment, Service, Ingress
    │   │   └── databases/                      # postgres:15 Deployment/Service, PVC 5Gi (longhorn), SealedSecret
    │   └── prod/                               # ns: anami-masoterapia-prod (anami-ns.yaml)
    │       ├── backend/                        # Deployment (+ initContainer prisma-migrate), SealedSecret, Ingress
    │       ├── frontend/                       # Deployment, Service, Ingress
    │       └── databases/                      # postgres:15 Deployment/Service, PVC 5Gi (longhorn), SealedSecret
    └── kropy/
        └── prod/                               # ns: kropy-prod (kropy-ns.yaml)
            ├── kropy-api-email/backend/        # Deployment, Service, Middleware CORS (cors.yml), Ingress
            └── kropy-web-page/frontend/        # Deployment, Service, Ingress
```

### Inventario de Tenants, Namespaces y Subdominios Expuestos

| Tenant | Stage | Namespace | Workload / Service | Imagen actual | Host(s) expuesto(s) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ikedadev` | `qa` | `ikedadev-qa` | `ikeda-monolith` / `ikeda-monolith-svc` | `ikedaharket/ikeda-monolith:qa-dc5e992` | `api-qa.ikedadev.com` |
| `ikedadev` | `qa` | `ikedadev-qa` | `portal-bff` / `portal-bff-svc` | `ikedaharket/portal-bff:qa-dc5e992` | `platform-bff-qa.ikedadev.com` |
| `ikedadev` | `qa` | `ikedadev-qa` | `platform-billing-daily` (CronJob) | `curlimages/curl:8.11.1` | Interno (`0 6 * * *`) |
| `ikedadev` | `prod` | `ikedadev-prod` | `ikeda-monolith` / `ikeda-monolith-svc` | `ikedaharket/ikeda-monolith:prod-latest` | `kropy-platform.ikedadev.com` |
| `ikedadev` | `prod` | `ikedadev-prod` | `portal-bff` / `portal-bff-svc` | `ikedaharket/portal-bff:prod-latest` | `kropy-bff.ikedadev.com` |
| `ikedadev` | `prod` | `ikedadev-prod` | `ikeda-dc` (sin Service) | `ikedaharket/ikeda-dc:8e72cd0` | — (Discord bot) |
| `ikedadev` | `prod` | `ikedadev-prod` | `ikeda-portfolio` / `portfolio-svc` | `ikedaharket/ikeda-portfolio:latest` *(legacy)* | `me.ikedadev.com` |
| `anami` | `qa` | `anami-masoterapia-qa` | `anami-backend` / `anami-backend-svc` | `ikedaharket/anami-backend:63e8987` | `api-qa.temucomasajes.cl` |
| `anami` | `qa` | `anami-masoterapia-qa` | `anami-frontend` / `anami-frontend-svc` | `ikedaharket/anami-frontend:c01b8d5` | `qa.temucomasajes.cl` |
| `anami` | `qa` | `anami-masoterapia-qa` | `postgres-db` / `postgres-svc:5432` | `postgres:15` (PVC `5Gi` Longhorn) | Interno |
| `anami` | `prod` | `anami-masoterapia-prod` | `anami-backend` / `anami-backend-svc` | `ikedaharket/anami-backend:latest` *(legacy)* | `api.temucomasajes.cl` |
| `anami` | `prod` | `anami-masoterapia-prod` | `anami-frontend` / `anami-frontend-svc` | `ikedaharket/anami-frontend:d6f1fdd` | `temucomasajes.cl`, `www.temucomasajes.cl` |
| `anami` | `prod` | `anami-masoterapia-prod` | `postgres-db` / `postgres-svc:5432` | `postgres:15` (PVC `5Gi` Longhorn) | Interno |
| `kropy` | `prod` | `kropy-prod` | `kropy-api-email` / `kropy-api-email-svc` | `ikedaharket/kropy-api-email:7a46ed1` | `kropy-api-email.ikedadev.com` |
| `kropy` | `prod` | `kropy-prod` | `kropy-web-page` / `kropy-web-page-svc` | `ikedaharket/kropy-web-page:fc40b51` | `kropy.ikedadev.com` |

---

## 3. Ecosistema Conectado

- **`ikedadev-platform`** (repo externo): construye y publica `ikedaharket/ikeda-monolith` y `ikedaharket/portal-bff` (`linux/arm64`), hace bump de tags `<stage>-<short-sha>` en este repo vía CI, y aloja el cron oficial de billing en GitHub Actions (`.github/workflows/platform-billing-cron.yml`).
- **`anami-backend` / `anami-frontend`** (repos externos): publican `ikedaharket/anami-backend` y `ikedaharket/anami-frontend`; su backend ejecuta `npx prisma migrate deploy` en `initContainers`.
- **Cloudflare Pages & R2**: los portales/webs estáticos (ej. `portal-qa.ikedadev.com`) viven en Cloudflare Pages; el almacenamiento de media de `ikeda-monolith` usa Cloudflare R2 (`ikedadev-platform-qa` → `media-qa.ikedadev.com` en QA; `ikedadev-platform` → `kropy-media.ikedadev.com` en prod).
- **PostgreSQL 16 in-cluster (`ikedadev`) y `postgres:15` (`anami`)**: `ikeda-monolith` usa **PostgreSQL 16 in-cluster** (`postgres:16-alpine` `StatefulSet` + PVC Longhorn, 10 bases con RLS, migraciones automáticas vía `initContainer` `migrate-db` con `--migrate-only` usando `postgres-secrets`, y backups diarios a Cloudflare R2 en `prod` vía `postgres-backup-r2`). `anami` usa PostgreSQL in-cluster (`postgres:15` + Longhorn).
- **Upstash QStash**: mensajería/webhooks asíncronos consumidos por `ikeda-monolith` y `portal-bff`.

---

## 4. Reglas Operativas y Validación

Antes de modificar o crear cualquier manifiesto, lee las reglas modulares obligatorias:

1. **GitOps, ArgoCD, estructura y tags:** [`.agent/rules/gitops-and-argocd.md`](.agent/rules/gitops-and-argocd.md)
2. **Seguridad, Sealed Secrets y checklist `prod`:** [`.agent/rules/security-and-secrets.md`](.agent/rules/security-and-secrets.md)
3. **Convenciones YAML, Traefik, probes, PostgreSQL 16 y réplicas:** [`.agent/rules/k8s-traefik-and-postgres.md`](.agent/rules/k8s-traefik-and-postgres.md)
4. **Workflow de validación pre-commit (`/validate`):** [`.agent/workflows/validate.md`](.agent/workflows/validate.md)
5. **Arquitectura Cloudflare (3 cuentas, Workers/Pages, Watch Paths, WAF, orquestador):** [`docs/cloudflare-architecture.md`](docs/cloudflare-architecture.md)
