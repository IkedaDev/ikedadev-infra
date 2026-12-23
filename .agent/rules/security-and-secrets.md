# Reglas: Seguridad, Sealed Secrets y Checklist de Producción

## 1. P0 — Cero Secretos en Texto Plano
- **Regla innegociable:** Jamás commitear `kind: Secret` con valores en texto plano (`data:` o `stringData:`), archivos `.env`, llaves privadas (`.pem`, `.key`), tokens de API ni contraseñas en este repositorio.
- **Cifrado obligatorio con `kubeseal`:** Todo secreto debe cifrarse localmente usando el certificado público del clúster (`pub-cert.pem` en la raíz del repo) generando un manifiesto `kind: SealedSecret` (`apiVersion: bitnami.com/v1alpha1`):

```bash
kubectl create secret generic <nombre-secreto> \
  --namespace=<namespace-exacto> \
  --from-literal=KEY="VALOR" \
  --dry-run=client -o yaml | \
  kubeseal --cert pub-cert.pem --format yaml > tenants/<cliente>/<stage>/<servicio>/sealed-secret.yaml
```

- **Scope estricto por namespace y nombre:** Por defecto `kubeseal` cifra con scope `strict` (ligado a `metadata.name` + `metadata.namespace`).
  - Si cambias el nombre o el namespace de un `SealedSecret`, **debes volver a cifrarlo**; nunca copies un `SealedSecret` de `qa` a `prod` cambiando solo `metadata.namespace`.
  - Verifica que `metadata.namespace` y `spec.template.metadata.namespace` coincidan con el namespace del stage.

## 2. Aislamiento Total de Credenciales por Ambiente
`qa` y `prod` **jamás** comparten credenciales ni recursos de datos:
- **PostgreSQL 16 in-cluster (`ikeda-monolith`):** StatefulSet (`postgres`), PVC Longhorn, `postgres-secrets` (credenciales de superusuario/migración usadas **exclusivamente** por `postgres`, `initContainer` `migrate-db` y `postgres-backup-r2`) e `ikeda-monolith-secrets` (10 cadenas `*_DATABASE_URL`: `IDENTITY`, `CRM`, `EVENTS`, `CATALOG`, `BOOKINGS`, `CONTENT`, `MEDIA`, `BILLING`, `NOTIFICATIONS`, `OFFERS` con rol de aplicación `ikeda_app` `NOBYPASSRLS`) completamente independientes entre `ikedadev-qa` y `ikedadev-prod`. **El contenedor principal `ikeda-monolith` jamás debe montar `postgres-secrets`.**
- **PostgreSQL in-cluster (`anami`):** `postgres-db-secrets` y `anami-backend-secrets` distintos entre `anami-masoterapia-qa` y `anami-masoterapia-prod`.
- **Firmas y autenticación:** `JWT_PRIVATE_KEY_PEM` (par RSA independiente), `JWT_KEY_ID` distinto por ambiente (ej. `ikeda-qa-key-1` vs `ikeda-prod-key-1`), `PLATFORM_ADMIN_API_KEY` único por stage.
- **Storage y mensajería:** Buckets y llaves de **Cloudflare R2** (`R2_BUCKET_NAME`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`), tokens/signing keys de **Upstash QStash**, `NOTIFICATIONS_ENCRYPTION_KEY`, `PREVIEW_TOKEN_SECRET` y `BILLING_OUTBOUND_WEBHOOK_SECRET` aislados por ambiente.

## 3. Checklist Obligatorio de Producción (`ikeda-monolith` y `portal-bff`)
Al crear o auditar el stage `prod` (`tenants/ikedadev/prod/`) para `ikeda-monolith` y `portal-bff`, verificar que existan explícitamente estas variables críticas (todas con valores string entre comillas en `ConfigMap`):

### `ikeda-monolith` (`prod`)
- `APP_ENV: "production"`
- `JWT_DEV_EPHEMERAL_KEY: "false"` *(obliga a usar `JWT_PRIVATE_KEY_PEM` del `SealedSecret`; nunca llave efímera)*
- `AUTH_TRUST_FORWARDED_FOR: "true"` *(detrás de Traefik Ingress para rate-limiting y auditoría de IP real)*
- `ALLOW_INSECURE_HTTP_URLS: "false"`
- `ALLOW_INSECURE_SMTP: "false"`
- `ALLOW_LOCAL_MEDIA_STORAGE: "false"` *(obliga a usar Cloudflare R2)*
- `PORTAL_PUBLIC_URL`: URL HTTPS pública de producción (sin `http://` ni `localhost`)
- `CORS_ALLOWED_ORIGINS`, `PUBLIC_BASE_URL`, `BILLING_PUBLIC_WEBHOOK_BASE_URL`, `BILLING_OUTBOUND_WEBHOOK_URL` y `R2_PUBLIC_BASE_URL` apuntando **exclusivamente** a dominios `prod` HTTPS.

### `portal-bff` (`prod`)
- `NODE_ENV: "production"`
- `PORTAL_PUBLIC_URL` / `WEB_APP_URL` / `BFF_PUBLIC_URL` / `CORS_ORIGIN`: dominios HTTPS de producción (sin `qa` ni `localhost`).
- URLs internas `*_API_URL` apuntando al servicio en `ikedadev-prod` (`http://ikeda-monolith-svc.ikedadev-prod.svc.cluster.local/<modulo>`), **nunca** a `ikedadev-qa`.
