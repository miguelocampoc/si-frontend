# Arquitectura y Proceso de CI/CD (`si-frontend`)

Este documento describe de extremo a extremo la implementación de **Integración Continua (CI)**, **Contenerización para Producción (Docker + Nginx)** y **Despliegue Continuo (CD)** hacia un servidor VPS con **HTTPS automático** para el dominio `https://slaflow.appsistem.wiki`.

---

## 1. Arquitectura General del Pipeline

```mermaid
flowchart LR
    A["Rama development"] -->|"Pull Request hacia master"| B["CI: ci.yml"]
    B --> B1["build-check (Angular Prod)"]
    B --> B2["unit-and-integration (Vitest)"]
    B2 --> B3["e2e-tests (Playwright)"]
    B1 & B3 -->|"Checks en verde + Merge"| C["Rama master (push)"]
    C --> D["CD: cd.yml"]
    D --> D1["Build Docker Multi-stage"]
    D1 --> D2["Push a GHCR (ghcr.io)"]
    D2 --> D3["Deploy SSH al VPS (/opt/si-app)"]
    D3 --> E["Docker Compose: frontend + Caddy"]
    E --> F["https://slaflow.appsistem.wiki (TLS 1.3)"]
```

### Estrategia de Ramas

| Evento | Rama destino | Workflow | Propósito |
| :--- | :--- | :--- | :--- |
| `pull_request` | `development`, `master` | [`.github/workflows/ci.yml`](../.github/workflows/ci.yml) | Validar compilación, pruebas unitarias y pruebas E2E antes de integrar. |
| `push` (Merge) | `master` | [`.github/workflows/cd.yml`](../.github/workflows/cd.yml) | Construir imagen Docker, publicarla en GHCR y desplegar automáticamente en producción. |

---

## 2. Integración Continua (CI)

Se consolidó la validación de calidad en [`.github/workflows/ci.yml`](../.github/workflows/ci.yml) (eliminando workflows redundantes):

- **Control de concurrencia (`concurrency`):** `group: ci-${{ github.ref }}` con `cancel-in-progress: true`, cancelando ejecuciones obsoletas cuando llegan nuevos commits al mismo Pull Request.
- **Límite de tiempo:** `timeout-minutes: 15` en cada job para evitar ejecuciones bloqueadas.
- **Jobs configurados:**
  1. **`build-check` (en paralelo):** compila el bundle de producción con `npx ng build --configuration=production` en Node 22 (sin instalar navegadores de Playwright).
  2. **`unit-and-integration` (en paralelo):** instala Chromium y ejecuta la suite de Vitest (`npm test -- --watch=false`).
  3. **`e2e-tests` (depende de `unit-and-integration`):** ejecuta Playwright (`npm run test:e2e`) y sube el reporte `playwright-report/` como artefacto durante 14 días.

> **Nota técnica:** Se utiliza `npx ng build --configuration=production` en `build-check` y `Dockerfile` para omitir el hook `prebuild` de `package.json` (`ng test --watch=false`), evitando dependencias de Chromium durante el empaquetado.

---

## 3. Contenerización Production-Ready (Docker + Nginx)

### Build Multi-Stage ([`Dockerfile`](../Dockerfile))
1. **Etapa `builder` (`node:22-alpine`):**
   - Copia `package*.json` y ejecuta `npm ci` para aprovechar la caché de capas de Docker.
   - Copia el código fuente y compila Angular en modo producción (`@angular/build:application`).
   - Los archivos finales con `index.html` se generan en `dist/coreui-free-angular-admin-template/browser`.
2. **Etapa final (`nginx:1.27-alpine`):**
   - Imagen ligera de producción sin Node.js ni código fuente.
   - Copia [`nginx.conf`](../nginx.conf) a `/etc/nginx/conf.d/default.conf` y los estáticos compilados a `/usr/share/nginx/html`.
   - Define `HEALTHCHECK` contra `http://127.0.0.1/health`.

### Configuración de Nginx ([`nginx.conf`](../nginx.conf))
- **Seguridad:** `server_tokens off;` y cabeceras `X-Content-Type-Options`, `X-Frame-Options` y `Referrer-Policy` replicadas en los bloques `location` (respetando la regla de herencia de `add_header` en Nginx).
- **Rendimiento:** compresión `gzip` activa para `text/plain`, `text/css`, `application/javascript`, `application/json` e `image/svg+xml`.
- **Enrutamiento SPA:** `try_files $uri $uri/ /index.html;` para que las rutas de Angular funcionen correctamente al recargar.
- **Estrategia de caché:**
  - `/index.html`: `Cache-Control: no-cache, no-store, must-revalidate` (asegura que los usuarios reciban la nueva versión inmediatamente tras cada despliegue).
  - Assets con hash (`js`, `css`, `png`, `jpg`, `jpeg`, `gif`, `ico`, `svg`, `woff2`): `expires 1y` y `Cache-Control: public, immutable`.
- **Healthcheck:** endpoint ligero `GET /health` que retorna `200 ok` con `access_log off;`.

### Exclusión de archivos ([`.dockerignore`](../.dockerignore))
Excluye `node_modules`, `dist`, `.angular`, `.git`, `.github`, `.vscode`, `playwright-report`, `test-results`, `coverage`, `*.log` y `.env*` para acelerar el build y evitar filtrar archivos sensibles en el contexto Docker.

---

## 4. Generación de `VPS_SSH_KEY` y Configuración de Secretos en GitHub

Para permitir que GitHub Actions despliegue en el VPS de forma segura y sin contraseñas, se emplea autenticación por llave SSH asimétrica.

### Paso A: Generación del par de llaves en el servidor VPS
En el servidor destino (Linux):

```bash
# 1. Generar un par de llaves Ed25519 dedicado a GitHub Actions (sin passphrase)
ssh-keygen -t ed25519 -C "github-actions-deploy" -f ~/.ssh/github_actions_key -N ""

# 2. Autorizar la llave PÚBLICA (.pub) en el servidor
mkdir -p ~/.ssh && chmod 700 ~/.ssh
cat ~/.ssh/github_actions_key.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys

# 3. Mostrar la llave PRIVADA para copiarla a GitHub Secrets
cat ~/.ssh/github_actions_key

# 4. Eliminar la llave privada del VPS una vez guardada en GitHub
rm -f ~/.ssh/github_actions_key ~/.ssh/github_actions_key.pub
```

> **Importante:** En el servidor solo debe quedar la **llave pública** dentro de `~/.ssh/authorized_keys`. La **llave privada** permanece únicamente cifrada en GitHub Secrets y nunca se sube al repositorio.

### Paso B: Registro en GitHub Secrets and Variables
En GitHub, ir a **Settings → Secrets and variables → Actions → New repository secret** y configurar:

| Secreto | Descripción | Obligatorio |
| :--- | :--- | :--- |
| `VPS_HOST` | Dirección IP pública o dominio del servidor VPS. | Sí |
| `VPS_USER` | Usuario SSH del servidor (ej. `root` o usuario de despliegue). | Sí |
| `VPS_SSH_KEY` | Contenido completo de la llave privada (`-----BEGIN OPENSSH PRIVATE KEY----- ... -----END OPENSSH PRIVATE KEY-----`). | Sí |
| `GHCR_PAT` | Personal Access Token con permiso `read:packages` para hacer `docker pull` si el paquete en GHCR es privado. | Opcional (solo paquetes privados) |

---

## 5. Despliegue Continuo (CD) e Infraestructura en el VPS

### Workflow de Despliegue ([`.github/workflows/cd.yml`](../.github/workflows/cd.yml))
- **Concurrencia:** `group: deploy-production` con `cancel-in-progress: false` (nunca aborta un despliegue en curso).
- **Job 1 — `build-and-push`:**
  - Inicia sesión en `ghcr.io` usando `secrets.GITHUB_TOKEN` (con permisos mínimos `contents: read` y `packages: write`).
  - Etiqueta la imagen con `latest` y `sha-<commit>` usando `docker/metadata-action@v5`.
  - Construye y publica la imagen aprovechando caché de capas en GitHub Actions (`type=gha`).
- **Job 2 — `deploy-vps`:**
  - Se conecta por SSH con `appleboy/ssh-action@v1`.
  - Ejecuta `set -euo pipefail`, valida `/opt/si-app`, realiza `docker login` condicional si existe `GHCR_PAT`, descarga la nueva imagen (`docker compose pull frontend`), recrea el servicio (`docker compose up -d --remove-orphans frontend`) y limpia imágenes huérfanas (`docker image prune -f`).

### Infraestructura en el VPS (`/opt/si-app`)
El servidor ejecuta **Docker Compose** junto con **Caddy** como proxy reverso para gestionar el dominio y certificados SSL automáticamente (Let's Encrypt / TLS 1.3):

- **DNS:** registro `A` para `slaflow.appsistem.wiki` apuntando a la IP pública del VPS.
- **`/opt/si-app/Caddyfile`:**
  ```caddy
  slaflow.appsistem.wiki {
      reverse_proxy frontend:80
  }
  ```
- **`/opt/si-app/docker-compose.yml`:** orquesta `caddy` (puertos `80`/`443` + volúmenes persistentes para certificados) y `frontend` (`ghcr.io/miguelocampoc/si-frontend:latest`, expuesto solo en la red interna de Docker).

---

## 6. Buenas Prácticas de Seguridad Aplicadas
- Cero credenciales, IPs o llaves hardcodeadas en el repositorio.
- Principio de mínimo privilegio en los permisos de `GITHUB_TOKEN`.
- Imagen final sin herramientas de compilación (`nginx:1.27-alpine`).
- Aislamiento del contenedor `frontend` detrás de Caddy (sin exponer su puerto `80` directamente a Internet).
- HTTPS obligatorio con emisión y renovación automática de certificados TLS.
