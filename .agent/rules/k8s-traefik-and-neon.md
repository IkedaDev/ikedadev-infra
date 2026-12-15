# Reglas: Convenciones YAML, Traefik, Probes y Neon PostgreSQL

## 1. Convenciones YAML de Kubernetes
- **Valores entre comillas obligatorias:** Todo valor numérico o booleano dentro de `ConfigMap.data` o `env[].value` **debe ir entre comillas** (`"8080"`, `"3"`, `"true"`, `"false"`). En YAML sin comillas, `8080` o `true` se parsean como int/bool y Kubernetes rechaza el manifiesto.
- **Límites de recursos:** Definir `resources.requests` y `resources.limits` acordes a un nodo Raspberry Pi 5 (referencia actual: `ikeda-monolith` `128Mi-384Mi` / `100m-500m`, `portal-bff` `128Mi-256Mi` / `100m-300m`).

## 2. Traefik, TLS y Middlewares
- **Configuración estándar de Ingress:**
  - `spec.ingressClassName: traefik` y anotación `kubernetes.io/ingress.class: traefik`.
  - Certificados automáticos: `cert-manager.io/cluster-issuer: "letsencrypt-prod"` (definido en `infrastructure/cert-manager/letsencrypt-prod.yaml`, solver HTTP-01) + bloque `spec.tls` con `secretName` único por host.
  - Redirección HTTP→HTTPS: `traefik.ingress.kubernetes.io/router.middlewares: kube-system-redirect-https@kubernetescrd` (definido en `infrastructure/traefik/redirect-middleware.yaml`, namespace `kube-system`).
- **Prohibido middleware CORS en Traefik para `portal-bff`:**
  - `portal-bff` gestiona sus propias cabeceras CORS y credenciales (`CORS_ORIGIN` en `portal-bff-config`). Agregar un `Middleware` CORS en Traefik duplica o corrompe headers `Access-Control-Allow-*` y rompe cookies/sesiones.
  - *(Referencia del repo: el único servicio con middleware CORS en Traefik hoy es `kropy-api-email` vía `tenants/kropy/prod/kropy-api-email/backend/cors.yml`).*

## 3. Probes y Scale-to-Zero de Neon PostgreSQL (`ikeda-monolith`)
- **Probes del Deployment (`tenants/ikedadev/qa/ikeda-monolith/deployment.yaml`):**
  - `livenessProbe`: `HTTP GET /health` (puerto `http` / `8080`) — chequeo liviano sin golpear BD.
  - `readinessProbe`: `HTTP GET /ready` (puerto `http` / `8080`) — verifica conectividad real.
- **Regla para monitores / uptime checks externos:**
  - Cualquier monitor externo (UptimeRobot, Cloudflare, BetterStack, etc.) debe apuntar **exclusivamente a `/health`**.
  - **Nunca** apuntar checks externos periódicos a `/ready`, ya que despierta continuamente los computes de **Neon PostgreSQL** e impide el **scale-to-zero** (consumiendo cuota de compute hours).
- **Pool de conexiones:** Mantener `MONOLITH_DB_MAX_CONNECTIONS: "3"` (u otro valor bajo acotado) para no saturar conexiones de Neon ni RAM del nodo.

## 4. Réplicas de `portal-bff`
- **Mantener `replicas: 1` (con `strategy.type: Recreate`)** en `portal-bff` mientras utilice `MemorySessionStore` en memoria.
- Escalar a `replicas > 1` sin un store compartido provocaría pérdida intermitente de sesiones entre pods; esto solo se habilita tras migrar sesiones a Redis (P1).

## 5. Sin CronJob Duplicado de Billing
- El cron diario oficial de billing (`process-due` + `notify-expiring`) corre en **GitHub Actions** (`.github/workflows/platform-billing-cron.yml` en `ikedadev-platform`).
- **Regla:** No crear ni duplicar un `CronJob` de Kubernetes para billing en `prod` (ni duplicar el trigger si GitHub Actions ya está activo para el mismo ambiente).
- *(Estado real del repo: hoy existe `tenants/ikedadev/qa/platform-billing-cronjob.yaml` (`CronJob/platform-billing-daily`, `0 6 * * *`) en `ikedadev-qa`; verificar que no corra en paralelo con el workflow de GitHub Actions apuntando al mismo stage).*
