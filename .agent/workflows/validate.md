---
description: Validar manifiestos GitOps de ikedadev-infra antes de commit/push (secretos, sintaxis YAML, namespaces y alcance)
---

# Workflow `/validate` — Validación Pre-Commit de `ikedadev-infra`

Ejecuta estos pasos en orden antes de hacer `git commit` o `git push`. **No** ejecutes comandos imperativos contra el clúster (solo validación local/client-side).

---

## Paso 1: Revisar alcance del cambio (`git status` y `git diff`)
Verifica que **únicamente** se hayan tocado los archivos del tenant y stage correspondientes a la tarea:
- Confirmar que `pub-cert.pem` **no** aparece modificado.
- Confirmar cero cambios accidentales en otros tenants (`anami`, `ikedadev`, `kropy`) o en el stage opuesto (`qa` vs `prod`).
- Confirmar que no existan archivos temporales, `.env` ni borradores `.yaml`/`.yml` sueltos bajo `infrastructure/` o `tenants/` (ArgoCD escanea con `recurse: true`).

```powershell
git status --short
git diff --stat
```

---

## Paso 2: Auditoría P0 — Cero Secretos en Texto Plano
Verifica que no exista ningún `kind: Secret` (solo se permite `kind: SealedSecret`), ni llaves privadas, ni tokens expuestos en archivos modificados o staged:

```powershell
# 1. Buscar kind: Secret en texto plano en infrastructure/ y tenants/
Select-String -Path (Get-ChildItem -Path infrastructure,tenants -Recurse -Include *.yaml,*.yml) -Pattern '^\s*kind:\s*Secret\b'

# 2. Buscar cabeceras de llaves privadas o credenciales comunes en el diff actual
git diff | Select-String -Pattern 'PRIVATE KEY|BEGIN RSA|RGAPI-|sk_live_|ghp_|postgres://.*:.*@|postgresql://.*:.*@'
```

**Criterio de aprobación:** Ambos comandos deben devolver **0 coincidencias**. Todo secreto nuevo o editado debe ser `kind: SealedSecret` (`bitnami.com/v1alpha1`) cifrado con `kubeseal --cert pub-cert.pem --format yaml`.

---

## Paso 3: Validar Sintaxis YAML y Esquema Kubernetes (Local)
Valida todos los archivos YAML modificados o nuevos (sin contactar al clúster):

1. **Sintaxis YAML** (si `python` + `PyYAML` o `yq` está disponible):
   ```powershell
   $files = git status --porcelain | ForEach-Object { $_.Substring(3).Trim() } | Where-Object { $_ -match '\.(ya?ml)$' -and (Test-Path $_) }
   foreach ($f in $files) {
     if (Get-Command yq -ErrorAction SilentlyContinue) {
       yq eval '.' $f > $null; if ($LASTEXITCODE -ne 0) { Write-Error "YAML inválido: $f" }
     } elseif (Get-Command python -ErrorAction SilentlyContinue) {
       python -c "import yaml,sys; list(yaml.safe_load_all(open(sys.argv[1], encoding='utf-8')))" $f
     }
   }
   ```
2. **Validación de esquema K8s (si `kubeconform` o `kubectl` está disponible):**
   ```powershell
   # Con kubeconform (ignora CRDs como SealedSecret / Middleware si no se pasan esquemas CRD)
   if (Get-Command kubeconform -ErrorAction SilentlyContinue) {
     kubeconform -summary -ignore-missing-schemas $files
   }
   # Con kubectl (exclusivamente client-side, nunca contra el clúster)
   if (Get-Command kubectl -ErrorAction SilentlyContinue) {
     foreach ($f in $files) {
       kubectl apply --dry-run=client --validate=false -f $f
     }
   }
   ```

---

## Paso 4: Validar Namespaces, Comillas en `env`/`ConfigMap` y Reglas de Producción
Revisa cada manifiesto modificado dentro de `tenants/<cliente>/<stage>/`:

1. **Namespace exacto:** Cada recurso namespaced (excepto `kind: Namespace`) debe declarar `metadata.namespace` acorde a su carpeta:
   - `tenants/ikedadev/qa/` → `ikedadev-qa`
   - `tenants/ikedadev/prod/` → `ikedadev-prod`
   - `tenants/anami/qa/` → `anami-masoterapia-qa`
   - `tenants/anami/prod/` → `anami-masoterapia-prod`
   - `tenants/kropy/prod/` → `kropy-prod`
   - En `SealedSecret`, verificar también `spec.template.metadata.namespace`.
2. **Valores entre comillas en `ConfigMap.data` y `env[].value`:** Ningún número (`8080`, `3`) ni booleano (`true`, `false`) sin comillas.
   ```powershell
   # Revisión rápida de valores numéricos/booleanos sin comillas en ConfigMap/env modificados
   git diff -U0 | Select-String -Pattern '^\+\s*([A-Z0-9_]+|value):\s*(true|false|[0-9]+)\s*$'
   ```
3. **Imágenes y tags:** Sin `:latest` suelto en despliegues nuevos/modificados; usar `<stage>-<short-sha>` compatible con `linux/arm64`.
4. **Reglas específicas de `ikedadev`:**
   - `portal-bff`: `replicas: 1` y **sin** middleware CORS en Traefik.
   - `ikeda-monolith`: `livenessProbe` en `/health`, `readinessProbe` en `/ready`.
   - Si es `prod`: confirmar checklist de `.agent/rules/security-and-secrets.md` (`APP_ENV="production"`, `JWT_DEV_EPHEMERAL_KEY="false"`, `AUTH_TRUST_FORWARDED_FOR="true"`, `ALLOW_INSECURE_HTTP_URLS="false"`, `ALLOW_INSECURE_SMTP="false"`, `ALLOW_LOCAL_MEDIA_STORAGE="false"`, `PORTAL_PUBLIC_URL` HTTPS) y **no** duplicar `CronJob` de billing.

---

## Paso 5: Resultado
Reporta el resumen de validación (archivos revisados, herramientas ejecutadas y resultado PASS/FAIL) antes de proceder al commit/push.
