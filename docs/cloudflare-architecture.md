# Arquitectura Cloudflare — Ecosistema IkedaDev / Kropy

> **Fuente de verdad operativa** para las 3 cuentas de Cloudflare, zonas DNS, proyectos Workers/Pages, contratos de build (`static-only` vs. `hybrid-worker` vs. `demos`), matriz de variables (solo nombres y tipos, **cero secretos**), Watch Paths, WAF y ciclo de vida del orquestador (`provision` / `sync` / `delete`).

---

## 1. Inventario de Cuentas, Zonas y Proyectos

### 1.1 Cuenta `ikedadev-platform` (`123011b5d4c75f7816dfabe1b5d10902`)
- **Zona DNS:** `ikedadev.com` (`c989c1cbb4a88b59807e8352cd1522a1`)
- **Repositorio Git conectado:** `IkedaDev/kropy-tenants` (`repo_connection_uuid`: `8ca05b54-8033-4c69-99f9-24762a1ed865`, `build_token_uuid`: `babef3ad-6070-43c6-9ae3-2a263f5dbe18`).
- **Cloudflare Pages (Portal administrativo `portal/web`):**
  | Proyecto | Branch Prod | `root_dir` | Build Command | `VITE_BFF_URL` | Custom Domain |
  | :--- | :---: | :--- | :--- | :--- | :--- |
  | `ikedadev-platform-qa` | `develop` | `portal/web` | `npm run build` | `https://platform-bff-qa.ikedadev.com` | `portal-qa.ikedadev.com` |
  | `ikedadev-platform` | `main` | `portal/web` | `npm run build` | `https://kropy-bff.ikedadev.com` | `kropy-portal.ikedadev.com` |
- **Workers aprovisionados por el orquestador (`portal/bff`):**
  - QA usa `CLOUDFLARE_DOMAIN_SUFFIX="-qa"` (ej. `anami-masoterapia-qa` → `anami-masoterapia-qa.ikedadev.com`, apuntando a `https://api-qa.ikedadev.com`).
  - Prod usa `CLOUDFLARE_DOMAIN_SUFFIX=""` (ej. `<slug>` → `<slug>.ikedadev.com`, apuntando a `https://kropy-platform.ikedadev.com`).
  - Todos los Workers con dominio propio operan con `workers_dev: false`, `preview_urls: false` y observability `head_sampling_rate: 0.1`, `traces.enabled: false`.
- **Buckets R2 (sin `*.r2.dev`, `enabled: false`):**
  - `ikedadev-platform` → Custom Domain `kropy-media.ikedadev.com`
  - `ikedadev-platform-qa` → Custom Domain `media-qa.ikedadev.com`
  - `kropy-platform-backup-prod` → respaldos diarios `pg_dumpall` (privado)

### 1.2 Cuenta `kropy-templates` (`52417ca1be057195c1839b04a2376178`)
- **Rol:** Catálogo público de demos interactivas de plantillas (`kropy-tenants`).
- **Worker:** `kropy-templates` (expuesto vía `*.workers.dev`, `preview_urls: false`, `head_sampling_rate: 0.1`, `traces: false`).
- **Build Command:** `pnpm install --frozen-lockfile && pnpm build:demos`
- **Deploy Command:** `npx wrangler deploy --config wrangler.demos.jsonc`
- **Variables de Build:** únicamente `GITHUB_TOKEN` (`secret_text`). **Cero** `IKEDA_API_KEY` y **cero** variables/secretos de Runtime.

### 1.3 Cuenta `Temuco Masajes` (`42ff7f78ac6bf90d38383255c500ae69`)
- **Zona DNS:** `temucomasajes.cl` (`d49401616e9b8134834d345f2723c2f5`, SSL `full`)
- **Proyectos Workers (cero proyectos Pages legados):**
  | Worker | Tipo / Runtime | Dominio(s) | `workers_dev` / `preview_urls` | Observability |
  | :--- | :--- | :--- | :---: | :--- |
  | `anami-web` | `hybrid-worker` (`Astro 7` + `cf@1.4.0`) | `temucomasajes.cl` (+ Redirect 301 desde `www.temucomasajes.cl/*` preservando path y query) | `false` / `false` | `0.1` / `traces: false` |
  | `anami-backend` | Worker BFF Prod | `api.temucomasajes.cl` | `false` / `false` | `0.1` / `traces: false` |
  | `anami-backend-qa` | Worker BFF QA | `api-qa.temucomasajes.cl` | `false` / `false` | `0.1` / `traces: false` |
- **WAF & Rate Limiting (`temucomasajes.cl`):**
  - **Managed Rules:** Cloudflare Managed Free Ruleset activo.
  - **Custom Firewall Rule:** `Protect POST /api/offers/quote (Origin and JSON)` (`action: block`, exige `Origin: https://temucomasajes.cl` y `Content-Type: application/json`; **cero** reglas `skip` abiertas).
  - **Rate Limiting:** `100 req / 10s` por IP en `temucomasajes.cl`, `api.temucomasajes.cl` y `api-qa.temucomasajes.cl`.
  - **Dynamic Redirect Rule (301):** `http.host eq "www.temucomasajes.cl"` → `concat("https://temucomasajes.cl", http.request.uri.path)` con `preserve_query_string: true`.
- **R2:** `pruebas-payload` (`r2.dev` desactivado, `enabled: false`).

---

## 2. Comandos Canónicos por Tipo de Sitio (`kropy-tenants`)

| Modo | Configuración en Repo | Build Command | Deploy Command |
| :--- | :--- | :--- | :--- |
| **`static-only`** (`templates/base`, `templates/portfolios/*`) | `<pkg>/wrangler.jsonc` | `pnpm --dir <pkg> build` | `npx wrangler deploy --config <pkg>/wrangler.jsonc --name <worker-name>` |
| **`hybrid-worker`** (`templates/services/meadow`, `apps/anami-masoterapia`) | `<pkg>/cloudflare.config.ts` *(sin `wrangler.jsonc`, `session: false`)* | `pnpm --dir <pkg> build` *(en `anami-web` prod: `pnpm install --frozen-lockfile && pnpm --filter @kropy/anami-masoterapia build && pnpm audit:bundle`)* | `pnpm --dir <pkg> exec cf deploy --prebuilt --no-provision --force` |
| **`demos`** (`kropy-templates`) | `wrangler.demos.jsonc` | `pnpm install --frozen-lockfile && pnpm build:demos` | `npx wrangler deploy --config wrangler.demos.jsonc` |

---

## 3. Matriz de Variables: Build vs. Runtime (Solo Nombres y Tipos)

> **Regla P0:** Jamás almacenar credenciales (`IKEDA_API_KEY`, `IKEDA_PUBLIC_API_KEY`, `GITHUB_TOKEN`, `CLOUDFLARE_API_TOKEN`) en `plain_text` ni con prefijo `PUBLIC_`.

| Perfil | Build Variables (`Workers Builds`) | Runtime Bindings (`Worker Settings`) |
| :--- | :--- | :--- |
| **`static-only`** | `GITHUB_TOKEN` (`secret_text`), `IKEDA_API_KEY` (`secret_text`), `IKEDA_API_URL` (`plain_text`), `SITE_THEME` (`plain_text`), `TENANT_SLUG` (`plain_text`) | **Cero** secretos ni variables de API (solo `ASSETS`) |
| **`hybrid-worker` (orquestador)** | Todo lo de `static-only` + `CLOUDFLARE_WORKER_NAME` (`plain_text`, obligatorio *fail-closed*) | `IKEDA_API_KEY` (`secret_text`), `IKEDA_API_URL` (`secret_text`), `ASSETS` |
| **`anami-web` (Prod)** | `GITHUB_TOKEN` (`secret_text`), `IKEDA_API_KEY` (`secret_text`), `CLOUDFLARE_WORKER_NAME` (`plain_text`), `IKEDA_API_URL` (`plain_text`), `IKEDA_TENANT_SLUG` (`plain_text`), `IKEDA_HOTEL_CATEGORY_ID` (`plain_text`), `PUBLIC_API_URL` (`plain_text`), `PUBLIC_GA_ID` (`plain_text`), `SITE_URL` (`plain_text`) | `IKEDA_API_KEY` (`secret_text`), `IKEDA_API_URL` (`secret_text`), `IKEDA_TENANT_SLUG` (`plain_text`), `ASSETS` |
| **`anami-backend` / `-qa`** | — | `IKEDA_PUBLIC_API_KEY` (`secret_text`), `IKEDA_API_URL`, `IKEDA_TENANT_SLUG`, `IKEDA_DEFAULT_CALENDAR_ID`, `IKEDA_HOTEL_SERVICE_IDS`, `CORS_ALLOWED_ORIGINS`, `NODE_ENV` (`plain_text`) |
| **`kropy-templates`** | `GITHUB_TOKEN` (`secret_text`) | **Ninguno** (solo `ASSETS`) |

---

## 4. Watch Paths (Aislamiento Multi-Tenant)

- **Sitios aprovisionados (`templates/*` y `apps/*`):**
  - `path_includes`: `["<package_path>/**", "packages/**", "pnpm-workspace.yaml"]`
  - `path_excludes`: `["pnpm-lock.yaml"]` *(en `anami-web` prod también excluye `templates/**`, `docs/**`)*
- **`kropy-templates` (demos):**
  - `path_includes`: `["templates/**", "packages/**", "demos.config.mjs", "scripts/build-demos.mjs", "wrangler.demos.jsonc", "pnpm-workspace.yaml"]`
  - `path_excludes`: `["apps/**", "docs/**", "pnpm-lock.yaml"]`
- **Invariante:** Jamás usar `path_includes: ["*"]` ni incluir `pnpm-lock.yaml`. La versión de `@ikedadev/sdk` y del toolchain se controla vía `catalog:` en `pnpm-workspace.yaml`.

---

## 5. Flujo Determinista del Orquestador (`provision` / `sync` / `delete`)

Implementado en `ikedadev-platform` (`portal/bff/src/provisioning/siteOrchestrator.ts` y `cloudflareClient.ts`):

1. **`provision()`:**
   - Emite API Key M2M estrictamente *read-only* según módulos activos del tenant (`deriveReadOnlySiteScopes`).
   - Crea/asegura el Worker, el Build Trigger con Watch Paths aislados, Build Vars/Secrets y Runtime Secrets (solo si `hybrid-worker`).
   - Adjunta el dominio por defecto (`<worker>.ikedadev.com` sin `override_existing_origin`).
   - Crea el Deploy Hook en Cloudflare y registra webhooks `DEBOUNCED` en `identity-api` (`90s`), `catalog-api` (`60s`) y `offers-api` (`60s`).
   - **Cero doble despliegue:** importa el blueprint (`POST /v1/sections/import` con `skip_webhooks: true`) **antes** de registrar el webhook de `content-api`, y verifica `hasActiveBuild(scriptTag)` antes de invocar `triggerBuild()`.
2. **`sync()`:**
   - Recalcula `runtime_mode` y scopes (rota la API Key si hay drift o cambio a `hybrid-worker`, y limpia Runtime Secrets si baja a `static-only`).
   - Actualiza Build Trigger, Build Vars, Runtime Secrets y webhooks. Si `reimport_blueprint: true`, envía `skip_webhooks: true` a `content-api`.
   - **Deduplicación de builds:** consulta `hasActiveBuild(scriptTag)`:
     - Si existe un build en estado **`queued`** (aún no iniciado, tomará las nuevas variables/secretos), reutiliza su `build_uuid` y **no** encola duplicado.
     - Si el build activo ya está **`running`** (o no hay ninguno), encola exactamente **1** nuevo build vía `triggerBuild()`.
3. **`delete()`:**
   - Bloquea nombres protegidos (`403 PROTECTED_WORKER`), elimina Custom Domain, Build Trigger, Deploy Hooks y Worker en Cloudflare, borra únicamente webhooks gestionados por el orquestador, revoca `provisioned_api_key_id` y hace soft-delete en `tenant_deployments` sin tocar datos de negocio ni R2.
