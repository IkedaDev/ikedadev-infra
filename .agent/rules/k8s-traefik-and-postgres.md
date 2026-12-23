# Reglas: Convenciones YAML, Traefik, Probes y PostgreSQL 16 In-Cluster

## 1. Convenciones YAML de Kubernetes
- **Valores entre comillas obligatorias:** Todo valor numérico o booleano dentro de `ConfigMap.data` o `env[].value` **debe ir entre comillas** (`"8080"`, `"3"`, `"true"`, `"false"`). En YAML sin comillas, `8080` o `true` se parsean como int/bool y Kubernetes rechaza el manifiesto.
- **Límites de recursos:** Definir `resources.requests` y `resources.limits` acordes a un nodo Raspberry Pi 5 (referencia actual: `ikeda-monolith` `128Mi-384Mi` / `100m-500m`, `migrate-db` `64Mi-192Mi` / `50m-300m`, `portal-bff` `128Mi-256Mi` / `100m-300m`).

## 2. Traefik, TLS y Middlewares
- **Configuración estándar de Ingress:**
  - `spec.ingressClassName: traefik` y anotación `kubernetes.io/ingress.class: traefik`.
  - Certificados automáticos: `cert-manager.io/cluster-issuer: "letsencrypt-prod"` (definido en `infrastructure/cert-manager/letsencrypt-prod.yaml`, solver HTTP-01) + bloque `spec.tls` con `secretName` único por host.
  - Redirección HTTP→HTTPS: `traefik.ingress.kubernetes.io/router.middlewares: kube-system-redirect-https@kubernetescrd` (definido en `infrastructure/traefik/redirect-middleware.yaml`, namespace `kube-system`).
- **Prohibido middleware CORS en Traefik para `portal-bff`:**
  - `portal-bff` gestiona sus propias cabeceras CORS y credenciales (`CORS_ORIGIN` en `portal-bff-config`). Agregar un `Middleware` CORS en Traefik duplica o corrompe headers `Access-Control-Allow-*` y rompe cookies/sesiones.
  - *(Referencia del repo: el único servicio con middleware CORS en Traefik hoy es `kropy-api-email` vía `tenants/kropy/prod/kropy-api-email/backend/cors.yml`).*

## 3. PostgreSQL 16 In-Cluster, Migraciones (`--migrate-only`), Backups R2 y Probes (`ikeda-monolith`)
- **Motor y persistencia:** `ikeda-monolith` utiliza **PostgreSQL 16 in-cluster** (`postgres:16-alpine` como `StatefulSet` en `tenants/ikedadev/<stage>/postgres/statefulset.yaml`) con PVC persistente en **Longhorn** (`5Gi` en QA, `15Gi` en Prod) y servicio `postgres-svc.<namespace>.svc.cluster.local:5432` con 10 bases aisladas por módulo y RLS.
- **Migraciones automáticas (`initContainer` `migrate-db`):**
  - El `Deployment` de `ikeda-monolith` ejecuta un `initContainer` `migrate-db` con la misma `image`/`imagePullPolicy` y `args: ["--migrate-only"]` antes de arrancar la API.
  - **Aislamiento de credenciales:** `migrate-db` monta **únicamente** las variables de migración (`MIGRATE_PG_HOST`, `MIGRATE_PG_PORT`, `MIGRATE_PG_SSLMODE`, `RUST_LOG` y `MIGRATE_PG_USER`/`MIGRATE_PG_PASSWORD` vía `secretKeyRef` desde `postgres-secrets`). El contenedor principal `ikeda-monolith` **jamás** monta `postgres-secrets` y usa exclusivamente `ikeda-monolith-secrets` (`ikeda_app` `NOBYPASSRLS`).
- **Backups diarios a Cloudflare R2 (Prod):**
  - `tenants/ikedadev/prod/postgres/backup-cronjob.yaml` (`CronJob/postgres-backup-r2`, `0 4 * * *`) ejecuta `pg_dumpall --clean --if-exists | gzip -9` con `postgres-secrets` y sube el respaldo a Cloudflare R2 (`rclone`) con retención automática de 30 días.
- **Probes del Deployment (`ikeda-monolith`):**
  - `livenessProbe`: `HTTP GET /health` (puerto `http` / `8080`) — chequeo liviano sin golpear BD.
  - `readinessProbe`: `HTTP GET /ready` (puerto `http` / `8080`) — verifica conectividad real con PostgreSQL.
  - **Monitores externos:** Apuntar checks de uptime externos (UptimeRobot, Cloudflare, BetterStack, etc.) a `/health` para evitar carga innecesaria de conexiones en PostgreSQL.
- **Pool de conexiones:** Mantener `MONOLITH_DB_MAX_CONNECTIONS` acotado (ej. `"3"` por módulo) para no saturar `max_connections=150` de PostgreSQL ni la RAM de la Raspberry Pi 5.

## 4. Réplicas de `portal-bff`
- **Mantener `replicas: 1` (con `strategy.type: Recreate`)** en `portal-bff` mientras utilice `MemorySessionStore` en memoria.
- Escalar a `replicas > 1` sin un store compartido provocaría pérdida intermitente de sesiones entre pods; esto solo se habilita tras migrar sesiones a Redis (P1).

## 5. Sin CronJob Duplicado de Billing
- El cron diario oficial de billing (`process-due` + `notify-expiring`) corre en **GitHub Actions** (`.github/workflows/platform-billing-cron.yml` en `ikedadev-platform`).
- **Regla:** No crear ni duplicar un `CronJob` de Kubernetes para billing en `prod` (ni duplicar el trigger si GitHub Actions ya está activo para el mismo ambiente).
- *(Estado real del repo: hoy existe `tenants/ikedadev/qa/platform-billing-cronjob.yaml` (`CronJob/platform-billing-daily`, `0 6 * * *`) en `ikedadev-qa`; verificar que no corra en paralelo con el workflow de GitHub Actions apuntando al mismo stage).*
