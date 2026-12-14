# `si-frontend` — SPA Angular con CI/CD, Docker y Despliegue Automático

Aplicación web SPA desarrollada en **Angular 22**, desplegada automáticamente en producción mediante **GitHub Actions**, **Docker multi-stage**, **GitHub Container Registry (GHCR)** y **Caddy** con HTTPS automático en:

**Producción:** [`https://slaflow.appsistem.wiki`](https://slaflow.appsistem.wiki)

---

## Tabla de Contenido

1. [Stack Tecnológico](#1-stack-tecnológico)
2. [Arquitectura General del Pipeline CI/CD](#2-arquitectura-general-del-pipeline-cicd)
3. [Estrategia de Ramas](#3-estrategia-de-ramas)
4. [Integración Continua (CI)](#4-integración-continua-ci)
5. [Generación y Almacenamiento de Imágenes Docker](#5-generación-y-almacenamiento-de-imágenes-docker)
6. [Generación de `VPS_SSH_KEY` y Secretos en GitHub Actions](#6-generación-de-vps_ssh_key-y-secretos-en-github-actions)
7. [Despliegue Continuo (CD) e Infraestructura en el VPS](#7-despliegue-continuo-cd-e-infraestructura-en-el-vps)
8. [Ejecución en Entorno Local](#8-ejecución-en-entorno-local)
9. [Buenas Prácticas de Seguridad Aplicadas](#9-buenas-prácticas-de-seguridad-aplicadas)

---

## 1. Stack Tecnológico

- **Frontend:** Angular 22 (`@angular/build:application`), TypeScript, CoreUI Angular.
- **Pruebas:** Vitest (unitarias e integración) y Playwright (End-to-End).
- **Contenerización:** Docker (multi-stage build: `node:22-alpine` → `nginx:1.27-alpine`).
- **Registro de Imágenes:** GitHub Container Registry (`ghcr.io`).
- **CI/CD:** GitHub Actions (`.github/workflows/ci.yml` y `.github/workflows/cd.yml`).
- **Infraestructura VPS:** Docker Compose + Caddy 2 (proxy reverso y TLS 1.3 / Let's Encrypt automático).

---

## 2. Arquitectura General del Pipeline CI/CD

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

---

## 3. Estrategia de Ramas

| Evento | Rama destino | Workflow | Propósito |
| :--- | :--- | :--- | :--- |
| `pull_request` | `development`, `master` | [`.github/workflows/ci.yml`](.github/workflows/ci.yml) | Validar compilación de producción, pruebas unitarias y pruebas E2E antes de integrar cambios. |
| `push` (Merge) | `master` | [`.github/workflows/cd.yml`](.github/workflows/cd.yml) | Construir la imagen Docker, publicarla en GHCR y desplegar automáticamente en el VPS. |

---

## 4. Integración Continua (CI)

Configurada en [`.github/workflows/ci.yml`](.github/workflows/ci.yml):

- **Control de concurrencia (`concurrency`):** `group: ci-${{ github.ref }}` con `cancel-in-progress: true`, cancelando ejecuciones anteriores automáticamente cuando se suben nuevos commits al mismo Pull Request.
- **Tiempo límite:** `timeout-minutes: 15` en cada job para evitar bloqueos.
- **Jobs ejecutados:**
  1. **`build-check` (en paralelo):** instala dependencias con `npm ci` en Node 22 y verifica el compilado de producción mediante `npx ng build --configuration=production` (sin instalar Playwright).
  2. **`unit-and-integration` (en paralelo):** instala Chromium y ejecuta las pruebas unitarias y de integración con Vitest (`npm test -- --watch=false`).
  3. **`e2e-tests` (depende de `unit-and-integration`):** instala los navegadores de Playwright, ejecuta `npm run test:e2e` y guarda el reporte `playwright-report/` como artefacto descargable durante 14 días.

> **Nota técnica:** Se utiliza `npx ng build --configuration=production` en `build-check` y en el `Dockerfile` para omitir el script `prebuild` de `package.json` (`ng test --watch=false`), evitando requerir Chromium durante la fase de compilación/empaquetado.

---

## 5. Generación y Almacenamiento de Imágenes Docker

### ¿Cómo se genera la imagen? ([`Dockerfile`](Dockerfile))

Se utiliza un **build multi-stage** para obtener una imagen final mínima, rápida y segura:

1. **Etapa 1 — `builder` (`node:22-alpine`):**
   - Define `WORKDIR /app`.
   - Copia primero `package*.json` y ejecuta `npm ci` para maximizar el aprovechamiento de la caché de capas de Docker.
   - Copia el resto del proyecto (filtrando archivos innecesarios mediante [`.dockerignore`](.dockerignore)).
   - Ejecuta `npx ng build --configuration=production`.
   - Como `angular.json` usa el builder `@angular/build:application` con `outputPath: "dist/coreui-free-angular-admin-template"`, Angular genera el bundle final con `index.html` en:
     ```text
     dist/coreui-free-angular-admin-template/browser
     ```
2. **Etapa 2 — Producción (`nginx:1.27-alpine`):**
   - Elimina la configuración y contenido por defecto de Nginx.
   - Copia [`nginx.conf`](nginx.conf) en `/etc/nginx/conf.d/default.conf`.
   - Copia únicamente los estáticos compilados desde la etapa `builder` a `/usr/share/nginx/html` (sin Node.js, sin `node_modules` ni código fuente).
   - Expone el puerto `80` y define un `HEALTHCHECK` ligero:
     ```dockerfile
     HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
       CMD wget -qO- http://127.0.0.1/health || exit 1
     ```

### Configuración de Nginx ([`nginx.conf`](nginx.conf))
- **Seguridad:** `server_tokens off;` y cabeceras `X-Content-Type-Options "nosniff"`, `X-Frame-Options "SAMEORIGIN"` y `Referrer-Policy "strict-origin-when-cross-origin"` preservadas en todos los bloques `location`.
- **Compresión:** `gzip` habilitado para `text/plain`, `text/css`, `application/javascript`, `application/json` e `image/svg+xml`.
- **Soporte SPA:** `try_files $uri $uri/ /index.html;` para que las rutas de Angular funcionen al recargar directamente.
- **Estrategia de caché:**
  - `location = /index.html`: `Cache-Control "no-cache, no-store, must-revalidate"` para que los clientes reciban siempre la versión recién desplegada.
  - Assets estáticos con hash (`js`, `css`, `png`, `jpg`, `jpeg`, `gif`, `ico`, `svg`, `woff2`): `expires 1y` y `Cache-Control "public, immutable"`.
- **Endpoint de salud:** `location = /health` devuelve `200 "ok\n"` con `access_log off;`.

### Exclusiones del contexto ([`.dockerignore`](.dockerignore))
Excluye `node_modules`, `dist`, `.angular`, `.git`, `.github`, `.vscode`, `playwright-report`, `test-results`, `coverage`, `*.log` y `.env*`.

### ¿Dónde se guardan las imágenes Docker?

Las imágenes construidas en cada merge a `master` se almacenan en **GitHub Container Registry (GHCR)** asociadas al repositorio:

- **Registro:** `ghcr.io`
- **Ruta de la imagen:** `ghcr.io/miguelocampoc/si-frontend`
- **Etiquetas (tags) generadas automáticamente** por `docker/metadata-action@v5`:
  - `ghcr.io/miguelocampoc/si-frontend:latest` — apunta siempre a la última versión estable de `master`.
  - `ghcr.io/miguelocampoc/si-frontend:sha-<commit>` — etiqueta inmutable vinculada al commit exacto para trazabilidad y rollback rápido.
- **Autenticación en el push:** GitHub Actions inicia sesión contra `ghcr.io` utilizando `github.actor` y `secrets.GITHUB_TOKEN` (con permisos mínimos `contents: read` y `packages: write`).
- **Caché de capas:** `docker/build-push-action@v6` utiliza caché nativa de GitHub Actions (`cache-from: type=gha` y `cache-to: type=gha,mode=max`) para acelerar compilaciones sucesivas.

---

## 6. Generación de `VPS_SSH_KEY` y Secretos en GitHub Actions

Para que GitHub Actions se conecte al VPS de forma automatizada y sin contraseñas, se configuró autenticación SSH asimétrica con una llave dedicada.

### Paso 1: Generar el par de llaves SSH en el servidor VPS

En la terminal del servidor VPS (Linux):

```bash
# 1. Generar el par de llaves Ed25519 dedicado a GitHub Actions (sin passphrase)
ssh-keygen -t ed25519 -C "github-actions-deploy" -f ~/.ssh/github_actions_key -N ""

# 2. Autorizar la llave PÚBLICA (.pub) en el servidor
mkdir -p ~/.ssh && chmod 700 ~/.ssh
cat ~/.ssh/github_actions_key.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys

# 3. Mostrar la llave PRIVADA para copiarla a GitHub Secrets
cat ~/.ssh/github_actions_key

# 4. Eliminar los archivos de la llave privada del VPS tras guardarla en GitHub
rm -f ~/.ssh/github_actions_key ~/.ssh/github_actions_key.pub
```

> **Principio de seguridad:** En el VPS únicamente permanece la **llave pública** dentro de `~/.ssh/authorized_keys`. La **llave privada** se almacena exclusivamente cifrada en GitHub Secrets y nunca se incluye en el código fuente ni permanece en el disco del servidor.

### Paso 2: Guardar los secretos en GitHub

En el repositorio de GitHub, ir a **Settings → Secrets and variables → Actions → New repository secret** y registrar:

| Secreto | Descripción | Obligatorio |
| :--- | :--- | :--- |
| `VPS_HOST` | Dirección IP pública o hostname del servidor VPS. | Sí |
| `VPS_USER` | Usuario SSH con permisos de Docker en el VPS. | Sí |
| `VPS_SSH_KEY` | Contenido íntegro de la llave privada (`-----BEGIN OPENSSH PRIVATE KEY----- ... -----END OPENSSH PRIVATE KEY-----`). | Sí |
| `GHCR_PAT` | Personal Access Token con permiso `read:packages` para autenticar `docker pull` en el VPS si el paquete en GHCR es privado. | Opcional (solo paquetes privados) |

---

## 7. Despliegue Continuo (CD) e Infraestructura en el VPS

### Workflow de Despliegue ([`.github/workflows/cd.yml`](.github/workflows/cd.yml))

- **Disparador:** únicamente `push` en la rama `master`.
- **Concurrencia:** `group: deploy-production` con `cancel-in-progress: false` (garantiza que nunca se aborte un despliegue a medias).
- **Job 1 — `build-and-push`:** compila la imagen multi-stage con Buildx y la sube a `ghcr.io/miguelocampoc/si-frontend` con los tags `latest` y `sha-<commit>`.
- **Job 2 — `deploy-vps` (`needs: build-and-push`):**
  - Se conecta al servidor usando `appleboy/ssh-action@v1` con `VPS_HOST`, `VPS_USER` y `VPS_SSH_KEY`.
  - Ejecuta el script remoto con `set -euo pipefail`:
    1. Verifica la existencia de `/opt/si-app` y accede al directorio.
    2. Si `GHCR_PAT` está configurado, realiza `docker login ghcr.io` usando `--password-stdin`.
    3. Descarga la última imagen: `docker compose pull frontend`.
    4. Recrea únicamente el servicio `frontend`: `docker compose up -d --remove-orphans frontend`.
    5. Limpia imágenes huérfanas para ahorrar espacio en disco: `docker image prune -f`.

### Configuración en el VPS (`/opt/si-app`)

1. **DNS:** Registro tipo `A` para `slaflow.appsistem.wiki` apuntando a la IP pública del VPS.
2. **Proxy Reverso con SSL automático (`/opt/si-app/Caddyfile`):**
   ```caddy
   slaflow.appsistem.wiki {
       reverse_proxy frontend:80
   }
   ```
3. **Orquestación (`/opt/si-app/docker-compose.yml`):**
   ```yaml
   services:
     caddy:
       image: caddy:2-alpine
       container_name: si-caddy
       restart: unless-stopped
       ports:
         - "80:80"
         - "443:443"
       volumes:
         - ./Caddyfile:/etc/caddy/Caddyfile:ro
         - caddy_data:/data
         - caddy_config:/config

     frontend:
       image: ghcr.io/miguelocampoc/si-frontend:latest
       container_name: si-frontend
       restart: unless-stopped
       expose:
         - "80"
       healthcheck:
         test: ["CMD-SHELL", "wget -qO- http://127.0.0.1/health || exit 1"]
         interval: 30s
         timeout: 3s
         retries: 3
         start_period: 5s

   volumes:
     caddy_data:
     caddy_config:
   ```

Caddy obtiene y renueva automáticamente el certificado **Let's Encrypt (TLS 1.3)** para `https://slaflow.appsistem.wiki` y enruta todo el tráfico hacia el contenedor `frontend` por la red interna de Docker.

---

## 8. Ejecución en Entorno Local

### Requisitos
- Node.js `^22.22.3` (o superior LTS compatible)
- npm `>= 10`

### Comandos principales

```bash
# Instalar dependencias
npm ci

# Servidor de desarrollo (http://localhost:4200)
npm start

# Pruebas unitarias y de integración (Vitest)
npm test -- --watch=false

# Pruebas End-to-End (Playwright)
npm run test:e2e

# Compilación de producción
npx ng build --configuration=production
```

---

## 9. Buenas Prácticas de Seguridad Aplicadas

- **Sin secretos en el repositorio:** IPs, usuarios, contraseñas y llaves SSH viven exclusivamente en `${{ secrets.* }}`.
- **Logs limpios:** el script SSH nunca utiliza `set -x` ni imprime variables sensibles.
- **Mínimo privilegio:** el `GITHUB_TOKEN` en `cd.yml` solo solicita `contents: read` y `packages: write`.
- **Superficie mínima en producción:** imagen final basada en `nginx:1.27-alpine`, sin herramientas de compilación ni código fuente.
- **Aislamiento de red:** el contenedor `frontend` no expone puertos públicos directamente; todo el tráfico entra cifrado por Caddy en el puerto `443` (HTTPS).
