# Reglas: GitOps, ArgoCD y Gestión de Despliegues

## 1. GitOps Estricto
- **Única fuente de verdad:** Todo cambio de infraestructura, configuración o despliegue ocurre **exclusivamente** mediante commits/PRs en `ikedadev-infra` (`main`).
- **Prohibido operar imperativamente:** Nunca aplicar cambios persistentes con `kubectl apply`, `kubectl edit` o `kubectl patch` directamente contra el clúster. Cualquier drift será sobrescrito por ArgoCD o romperá la trazabilidad.
- **No tocar `pub-cert.pem`:** El certificado público de Sealed Secrets en la raíz solo cambia si el controlador se rota explícitamente.

## 2. Estructura de Carpetas y Aislamiento
- **Convención de rutas:** `tenants/<cliente>/<stage>/<servicio>/` (actualmente: `anami/{qa,prod}`, `ikedadev/{qa,prod}`, `kropy/prod`).
- **Namespace dedicado por ambiente:** Cada `<stage>` tiene su propio archivo de `Namespace` en la raíz del stage (existentes: `ikedadev-qa-ns.yaml`, `ikedadev-ns.yaml`, `anami-ns.yaml`, `kropy-ns.yaml`; en nuevos ambientes usar `namespace.yaml` o `<cliente>-<stage>-ns.yaml`).
- **Aislamiento estricto:**
  - **Nunca** mezclar recursos de `qa` y `prod` en el mismo namespace.
  - Todo manifiesto namespaced **debe** declarar explícitamente `metadata.namespace` acorde a su carpeta (`ikedadev-qa`, `ikedadev-prod`, `anami-masoterapia-qa`, `anami-masoterapia-prod`, `kropy-prod`).
  - **Prohibido** modificar manifiestos de otros tenants o stages ajenos a la tarea sin autorización explícita.

## 3. Aplicaciones ArgoCD y Precauciones de Sync
- **Estado real en el repositorio:** Los manifiestos `kind: Application` de ArgoCD (`infrastructure` y `tenants`) **no están versionados actualmente dentro de este repo**; residen en el namespace `argocd` del clúster (este repo solo versiona `infrastructure/argocd/argocd-local-ingress.yaml` para `argo.local`).
- **Reconciliación recursiva (`directory.recurse: true`):** Las Applications del clúster recorren recursivamente `infrastructure/` y `tenants/`.
  - **Consecuencia crítica:** Cualquier archivo `.yaml` o `.yml` commiteado bajo `infrastructure/` o `tenants/` será detectado por ArgoCD (auto-sync en ambientes automatizados o drift/OutOfSync en sync manual).
  - **Nunca** commitear borradores, plantillas incompletas o archivos de prueba `.yaml`/`.yml` dentro de `infrastructure/` o `tenants/`.
- **Al agregar un nuevo tenant o ambiente (`stage`):**
  1. Crear primero (o en el mismo commit) el manifiesto `kind: Namespace` dedicado.
  2. Verificar que todos los manifiestos de la carpeta apunten exactamente a ese `metadata.namespace`.
  3. Confirmar en ArgoCD si la Application de destino tiene sync automático o requiere sync manual (y si aplica `CreateNamespace=true` / `Prune`).

## 4. Política de Imágenes y Arquitectura (`linux/arm64`)
- **Arquitectura obligatoria:** El clúster corre en **Raspberry Pi 5 (`linux/arm64`)**. Toda imagen referenciada en `Deployment`, `initContainers` o `CronJob` debe tener manifiesto `linux/arm64`.
- **Prohibido `:latest` suelto:** No usar `:latest` en despliegues nuevos ni al actualizar manifiestos. *(Excepciones legacy existentes hoy en el repo: `ikedaharket/ikeda-portfolio:latest` y `ikedaharket/anami-backend:latest` en prod — no replicar este patrón).*
- **Convención de tags:**
  - Usar `<stage>-<short-sha>` (ej. `ikedaharket/ikeda-monolith:qa-dc5e992`, `ikedaharket/portal-bff:qa-dc5e992`).
  - Usar `<stage>-latest` **únicamente** si el pipeline de ese stage está configurado explícitamente para ello.
- **Estrategia de rollout en single-node:** Los workloads con recursos ajustados o estado en memoria usan `revisionHistoryLimit: 1` y `strategy.type: Recreate` para evitar picos de RAM/CPU en la Raspberry Pi 5.
