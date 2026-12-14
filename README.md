# Fondos Mutuos Perú

Plataforma de seguimiento y comparación de valor cuota y rendimiento neto de comisiones para fondos mutuos peruanos (**BBVA**, **ERNI / Inteligo** y **Tyba / Credicorp Capital**).

El proyecto opera al 100% bajo una **arquitectura Serverless en AWS (`FondosStack`) + GitHub Pages (`fondos.harima.top`) + GitHub Actions (`scrape-bbva.yml`)**, gobernada por **Spec-Driven Development (SDD)** a costo **\$0.00 (Always Free)**.

Rendimiento de la tabla: variación del periodo neta de comisión, `(último / primero - 1) * (100 - fee)`.

---

## 1. Arquitectura Vigente (AWS Always Free + GitHub)

```mermaid
flowchart TD
    subgraph INGESTA["1. Flujo de Ingesta Desacoplada"]
        CronErni["Amazon EventBridge Scheduler\n(23:00 UTC / 18:00 PET)"]
        GhaBbva["GitHub Actions: scrape-bbva.yml\n(23:15 UTC / 18:15 PET · IF-002)"]
        ManualTyba["Invocación Manual CLI\n(aws lambda invoke)"]

        S_ERNI["ErniScraperFunction\n(AWS Lambda TS)"]
        S_BBVA["Scraper BBVA CLI\n(npm run scrape:bbva)"]
        S_TYBA["TybaScraperFunction\n(AWS Lambda TS · sin Function URL)"]

        SSM["AWS SSM Parameter Store (Standard)\n(/fondos/prod/* a $0)"]

        CronErni -->|Disparo diario| S_ERNI
        GhaBbva -->|Ejecución diaria| S_BBVA
        ManualTyba -->|Payload JSON con JWT| S_TYBA

        SSM -.->|Credenciales| S_ERNI
        SSM -.->|Credenciales| S_TYBA
    end

    subgraph STORAGE["2. Almacenamiento Persistente"]
        Mongo[("MongoDB Atlas (Tier M0 Sandbox)\n512 MB Gratis de por vida\nColecciones: funds, quotas")]
        S_ERNI -->|Upsert cuotas| Mongo
        S_BBVA -->|Upsert cuotas| Mongo
        S_TYBA -->|Upsert cuotas| Mongo
    end

    subgraph CONSULTA["3. Flujo de Consulta y Presentación"]
        User(("Usuario"))
        GHP["GitHub Pages (fondos.harima.top)\nSPA React + Vite + Tailwind + Chart.js"]
        LambdaURL["ApiFunctionUrl (ApiFunction)\nHTTPS nativo + CORS sin API Gateway"]

        User -->|1. Carga Dashboard| GHP
        GHP -->|2. GET /api/tea y /health| LambdaURL
        LambdaURL -->|Query indexada| Mongo
    end

    classDef aws fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:#232F3E;
    classDef storage fill:#13AA52,stroke:#232F3E,stroke-width:2px,color:#fff;
    classDef client fill:#107C41,stroke:#232F3E,stroke-width:2px,color:#fff;
    classDef gha fill:#2088FF,stroke:#232F3E,stroke-width:2px,color:#fff;

    class CronErni,ManualTyba,S_ERNI,S_TYBA,SSM,LambdaURL aws;
    class Mongo storage;
    class User,GHP client;
    class GhaBbva,S_BBVA gha;
```

### Componentes en Producción (`FondosStack` + GitHub)
1. **Frontend (`https://fondos.harima.top`):** SPA estática en `frontend/` (React 19, Vite, Tailwind CSS, Chart.js) desplegada en GitHub Pages por `.github/workflows/deploy-gh-pages.yml` usando `VITE_API_BASE_URL` (apuntando a `ApiFunctionUrl`).
2. **API Analítica (`ApiFunction` + `ApiFunctionUrl`):** Lambda TypeScript (`src/api/handler.ts`) expuesta con Function URL pública (`AuthType.NONE`, CORS habilitado) que sirve `GET /api/tea` (y `GET /`) y `GET /health` con validación TypeBox y caché HTTP asimétrico.
3. **Scraper ERNI (`ErniScraperFunction`):** Disparado diariamente por EventBridge Scheduler a las `23:00 UTC` (`18:00 PET`).
4. **Scraper BBVA (`scrape-bbva.yml`):** Ejecutado diariamente por GitHub Actions a las `23:15 UTC` (`18:15 PET`) con `npm run scrape:bbva` y secret `MONGO_DB_URI`. La regla de EventBridge en `FondosStack` (`BbvaScraperScheduleRule`) permanece deshabilitada (`enabled: false`) por el bloqueo WAF de Akamai a IPs de AWS (ver [`IF-002`](specs/intentos-fallidos.md)).
5. **Scraper Tyba (`TybaScraperFunction`):** Invocación manual directa a la función Lambda mediante `aws lambda invoke` (sin regla de EventBridge ni Function URL), enviando el token de sesión en el payload JSON.
6. **Base de datos y secretos:** MongoDB Atlas M0 (512 MB gratuitos) y AWS SSM Parameter Store Standard (`/fondos/prod/*`, costo \$0).

---

## 2. Metodología Spec-Driven Development (SDD)

El proyecto se gestiona mediante **Spec-Driven Development** en [`specs/`](specs/README.md):
- [`specs/mission.md`](specs/mission.md) — Misión del producto, usuarios objetivo y alcance.
- [`specs/constitution.md`](specs/constitution.md) — Reglas y restricciones no negociables (presupuesto \$0, TypeScript estricto, TDD, retiro del legado).
- [`specs/tech-stack.md`](specs/tech-stack.md) — Decisiones tecnológicas, arquitectura y estructura de módulos.
- [`specs/roadmap.md`](specs/roadmap.md) — Fases de evolución del proyecto.
- [`specs/intentos-fallidos.md`](specs/intentos-fallidos.md) — Registro de enfoques descartados (`IF-001` DynamoDB, `IF-002` BBVA en Lambda bloqueado por Akamai).

---

## 3. Invocación Manual de `TybaScraperFunction` (AWS Lambda)

`TybaScraperFunction` no tiene Function URL ni regla programada; se invoca bajo demanda con `aws lambda invoke` pasando al menos `authorization` (JWT de Tyba) en el payload JSON (`TybaLambdaEventSchema` en `src/scrapers/tyba/types.ts`):

Campos aceptados del payload:
- `authorization` *(obligatorio)*: JWT de sesión de Tyba (con o sin prefijo `Bearer `).
- `days` *(opcional, default `30`)*: Días de histórico a recortar (`1` a `3650`).
- `all` *(opcional, boolean)*: `true` para persistir todo el histórico disponible.
- `refreshToken` / `xAppProof` / `syncCatalog` *(opcionales)*.

### Tip para Windows PowerShell 5.1 (UTF-8 sin BOM)
En **Windows PowerShell 5.1**, `Out-File -Encoding utf8` y `Set-Content` escriben un BOM UTF-8 (`0xEF 0xBB 0xBF`) que hace fallar el parseo JSON en `aws lambda invoke`. Genera el archivo explícitamente en **UTF-8 sin BOM** y pasa `--cli-binary-format raw-in-base64-out`:

```powershell
$payload = @{
  authorization = "Bearer <tu_jwt_de_tyba>"
  days          = 30
} | ConvertTo-Json -Compress

[System.IO.File]::WriteAllText(
  "$PWD\tyba-payload.json",
  $payload,
  [System.Text.UTF8Encoding]::new($false)
)

aws lambda invoke `
  --function-name <NOMBRE_DE_TybaScraperFunction> `
  --cli-binary-format raw-in-base64-out `
  --payload file://tyba-payload.json `
  tyba-response.json

Get-Content tyba-response.json
Remove-Item tyba-payload.json, tyba-response.json
```

En **Git Bash / Linux / macOS**:

```bash
aws lambda invoke \
  --function-name <NOMBRE_DE_TybaScraperFunction> \
  --cli-binary-format raw-in-base64-out \
  --payload '{"authorization":"Bearer <tu_jwt_de_tyba>","days":30}' \
  tyba-response.json && cat tyba-response.json
```

---

## 4. Desarrollo Local

### Requisitos
- Node.js 24+
- npm 12+
- MongoDB (local o Atlas) para consultas y persistencia

### Configuración
```bash
cp .env.example .env
```

| Variable | Uso |
| --- | --- |
| `PORT` | Puerto HTTP de `api:local`. Default `3000` |
| `NODE_ENV` | Si existe, carga también `.env.{NODE_ENV}` y pisa valores |
| `MONGO_DB_URI` | URI de MongoDB (obligatoria en API local y persistencia de scrapers; sin ella los scrapers corren en modo dry-run) |
| `ERNI_APIKEY` | Subscription key de Inteligo / ERNI |
| `TYBA_APIKEY` / `TYBA_AUTHORIZATION` | Token Bearer JWT (`authorization`) de Tyba |
| `TYBA_REFRESH_TOKEN` | Token opcional para auto-renovación de sesión (HTTP 401) |
| `TYBA_APP_PROOF` | Cabecera `x-app-proof` de Tyba (opcional; se autogenera vía RSA-4096) |
| `BBVA_APIKEY` | Header `Tsec` opcional de BBVA (por defecto se autogenera vía API ASO) |

### API Local (Paridad con `ApiFunctionUrl`)
```bash
# Levantar la API serverless localmente en http://localhost:3000 (/api/tea y /health)
npm run api:local

# Alternativa con watch / entrada estándar
npm run dev
```

### Dashboard SPA (`frontend/`)
```bash
# Servidor de desarrollo Vite en http://localhost:5173
# (proxia /api y /health hacia http://localhost:3000 por defecto)
npm run frontend

# Compilar bundle estático en frontend/dist/
npm run frontend:build

# Previsualizar el build estático
npm run frontend:preview
```

> Si deseas probar `npm run frontend` apuntando directamente a `ApiFunctionUrl` sin levantar `npm run api:local`, configura `VITE_DIRECT_API=true` y `VITE_API_BASE_URL=<tu-ApiFunctionUrl>` en `frontend/.env`.

### Scrapers Locales (CLI)
```bash
# Ingesta de ERNI (Inteligo)
npm run scrape:erni

# Ingesta de BBVA Asset Management
npm run scrape:bbva

# Ingesta bajo demanda de Tyba (Credicorp Capital)
npm run scrape:tyba -- --authorization "<token_jwt>" [--refresh-token "<token>"] [--days 30] [--dry-run]
```

### Calidad e Infraestructura (CDK)
```bash
npm run lint
npm run typecheck
npm test
npm --prefix infra test
npm run infra:synth
```

---

## 5. Estructura del Repositorio

| Directorio / Archivo | Rol |
| --- | --- |
| `.github/workflows/` | Pipelines CI/CD: `deploy-gh-pages.yml` (SPA), `scrape-bbva.yml` (cron diario BBVA) y `sdd-validation.yml` |
| `specs/` | Documentos fundacionales y especificaciones SDD por funcionalidad |
| `infra/` | Infraestructura como Código con AWS CDK v2 en TypeScript (`FondosStack`, Lambdas, EventBridge, Function URL) |
| `frontend/` | Single Page Application (SPA) en React 19 + Vite + Tailwind CSS para GitHub Pages (`fondos.harima.top`) |
| `src/scrapers/` | Handlers Lambda, clientes bancarios con `fetch` nativo y runners locales (`run-local.ts`) para ERNI, BBVA y Tyba |
| `src/domain/` | Motor matemático puro de variación relativa neta de comisiones (`tea.ts`) |
| `src/api/` | Handler de `ApiFunction` / `ApiFunctionUrl` (`handler.ts`), esquemas TypeBox (`types.ts`) y servidor local (`run-local.ts`) |
| `src/shared/` | Conexión singleton a MongoDB Atlas, lectura de parámetros SSM/env y utilidades de concurrencia |
| `test/` | Suite de pruebas unitarias con Vitest |
| `scripts/` | Validadores SDD (`validate_sdd.py`, `check_constitution.py`) |
