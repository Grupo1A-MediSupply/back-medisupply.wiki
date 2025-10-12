# MediSupply – Guía de GitFlow y Operación de Ramas

> **Objetivo**: Estandarizar cómo trabajamos con Git en MediSupply para acelerar releases confiables, minimizar conflictos entre equipos y alinear CI/CD con nuestros **ASRs** (99.95% disponibilidad, trazabilidad, seguridad, p95 de latencias, etc.).

---

## 1) Resumen de la estrategia

MediSupply adopta **GitFlow** con ligeros ajustes para microservicios y BFFs:

- **Ramas permanentes**:  
  - `main` → siempre **deployable a producción** (taggeada).  
  - `develop` → integración continua de features; **ambiente `staging`**.
- **Ramas de soporte**:
  - `feature/<id>-<slug>` → trabajo de producto/tech (issue, HU, bug, POC controlada).
  - `release/<versión>` → estabilización previa a producción (hardening).
  - `hotfix/<versión|id>` → parches urgentes desde `main`.
  - `chore/<tarea>` / `docs/<tarea>` / `refactor/<tarea>` (opcionales según repos).
- **Versionado**: **SemVer** `MAJOR.MINOR.PATCH` (ej. `1.7.3`).  
- **Entornos**: `dev` (preview por branch), `staging` (desde `develop`/`release`), `prod` (tags en `main`).

> Nota: En **multi-repo** (microservicios separados) se usa el mismo patrón; en **monorepo** se agregan carpetas `/services/<svc>/` y flujos por matriz en CI.

---

## 2) Flujo alto nivel (Mermaid)

```mermaid
flowchart LR
  A[feature/*] -- PR --> D[develop]
  D -- crea --> R[release/x.y.z]
  R -- PR --> M[main]
  R -- PR --> D
  M -- tag vX.Y.Z --> P((Prod))
  M -- hotfix/x.y.z+1 --> H[hotfix/*]
  H -- PR --> M
  H -- PR --> D
```
**Leyenda**:  
- Todo **PR** a `develop`, `release/*` o `main` corre **quality gates** y despliegues automatizados en sandboxes.
- Los **hotfix** se integran a `main` *y* de vuelta a `develop` para no perder el parche.

---

## 3) Ciclo estándar de desarrollo

1. **Crear rama de feature** desde `develop`:
   ```bash
   git checkout develop
   git pull
   git checkout -b feature/MS-123-ajuste-costo-envio
   ```
2. Commits pequeños y con convención (Conventional Commits):
   - `feat(inventory): agrega endpoint de stock por lote`
   - `fix(pricing): corrige redondeo en tarifas`
   - `chore(ci): cachea dependencias`
3. **Push** y **PR a `develop`** con checklist (ver §9).  
4. **CI en PR**: build, lint, SAST, pruebas unitarias, **contract tests** (Pact), e2e smoke, cobertura ≥ 80%.  
5. **Merge** con **Squash** (limpia historial) o Merge commit (según repo).

---

## 4) Preparación de release

- Cuando el backlog de `develop` tiene suficiente valor o hay hitos, se crea:
  ```bash
  git checkout develop && git pull
  git checkout -b release/1.8.0
  ```
- En `release/*` solo entran **fixes**, **i18n**, **doc**, **perf** menores; no nuevas features grandes.
- CI despliega a **staging** con datos sintéticos y **seed** limitado de datos reales **anonimizados**.
- Se ejecutan **pruebas de aceptación** (UAT), **pruebas de rendimiento** (p95/p99), y **gates de seguridad** (DAST).
- Si todo está ok: **PR de `release/*` → `main`** y **PR de `release/*` → `develop`** para sincronizar.

---

## 5) Cut a producción y tagging

1. Merge de `release/*` a `main` → **CI taggea** automáticamente `v1.8.0`:
   ```bash
   git checkout main
   git merge --no-ff release/1.8.0
   git tag -a v1.8.0 -m "MediSupply 1.8.0"
   git push --follow-tags
   ```
2. CD promueve la imagen/artefacto a **prod** con:
   - **Blue/Green** o **Canary** (1% → 5% → 25% → 100%) con rollback automático por SLOs.
   - Migraciones DB **backward‑compatible** + **feature flags**.
3. Observabilidad: confirmación de **KPIs** (errores 5xx, latencias p95, tasas de éxito, costos).

---

## 6) Hotfix urgente

- Incidente en prod: crear rama desde `main`.
  ```bash
  git checkout main && git pull
  git checkout -b hotfix/1.8.1-fix-calc-precio
  # aplicar fix + tests
  git commit -m "fix(pricing): corrige cálculo con impuestos"
  git push
  # PR -> main (despliegue urgente)
  ```
- Tras fusionar a `main`, **tag `v1.8.1`** y **merge back** a `develop`:
  ```bash
  git checkout develop && git pull
  git merge --no-ff hotfix/1.8.1-fix-calc-precio
  ```

---

## 7) Naming & convenciones

- **Branches**:
  - `feature/MS-<id>-<slug>` (HU/issue Jira: `MS-321`).
  - `release/<x.y.z>`
  - `hotfix/<x.y.z[-slug]>`
  - `chore/*`, `docs/*`, `refactor/*`
- **Commits**: Conventional Commits (`feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert(scope): msg`).
- **Tags**: `vX.Y.Z` (estrictamente SemVer).

---

## 8) Políticas de PR y protección de ramas

- `main` y `develop` **protegidas**: no permiten push directo.
- **Revisiones mínimas**: 2 revisores para core; 1 para servicios satélite.
- **Checks obligatorios**: build, unit, coverage ≥ 80%, **SAST**, **license scan**, **Pact**, **DAST** (según repo/servicio).
- **Tamaños de PR**: ≤ 400 loc; si supera, dividir por HU.
- **Auto‑merge** habilitado solo si **todos** los checks y revisiones están aprobados.
- **Firma de commits** (GPG) en repos sensibles (PCI/PII).

---

## 9) Checklist de PR (plantilla)

- [ ] Issue/HU referenciada (`MS-###`).
- [ ] Alcance claro y **sin breaking changes** por defecto.
- [ ] Unit tests + contract tests + mocks actualizados.
- [ ] Migraciones DB **compatibles** y script de rollback.
- [ ] Feature flags/toggles incluidos (si aplica).
- [ ] Telemetría: logs estructurados, métricas y spans.
- [ ] Documentación (README/ADR/CHANGELOG).
- [ ] Validación local con `docker-compose up` o `make test`.

**Plantilla sugerida** (`.github/pull_request_template.md`):
```md
## ¿Qué cambia?
-

## ¿Cómo se probó?
-

## Riesgos / Rollback
-

## Métricas/Observabilidad
-

Closes MS-###
```

---

## 10) CI/CD (GitHub Actions – ejemplo base)

```yaml
name: ci

on:
  push:
    branches: [ "develop", "main" ]
  pull_request:
    branches: [ "develop", "main", "release/**" ]

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm ci
      - run: npm run lint
      - run: npm test -- --coverage
      - name: SAST
        uses: github/codeql-action/analyze@v3
      - name: Build image
        run: |
          docker build -t ghcr.io/org/svc:${{ github.sha }} .
      - name: Push (if main/release)
        if: startsWith(github.ref, 'refs/heads/main') || startsWith(github.ref, 'refs/heads/release/')
        run: |
          echo "$CR_PAT" | docker login ghcr.io -u $GITHUB_ACTOR --password-stdin
          docker push ghcr.io/org/svc:${{ github.sha }}

  tag-and-release:
    needs: build-test
    if: startsWith(github.ref, 'refs/heads/main')
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Bump version & tag (SemVer)
        run: |
          ./scripts/bump_version.sh patch   # o minor/major según CHANGELOG
          VERSION=$(cat VERSION)
          git tag -a "v${VERSION}" -m "Release v${VERSION}"
          git push --follow-tags
      - name: Deploy prod (canary)
        run: ./scripts/deploy_canary.sh "v${VERSION}"
```

> Para microservicios, usar **matrices** por carpeta de servicio y **contract tests** (Pact Broker) entre productor y consumidor.

---

## 11) Base de datos y compatibilidad

- **Regla de oro**: cambios de esquema **compatibles hacia atrás** (additive) durante al menos 1 ciclo de release.
- Estrategia **expand → migrate → contract**:
  1) Expand: agregar columnas/índices/tablas nuevas.  
  2) Migrar: poblar datos y cambiar aplicación para usarlas.  
  3) Contract: eliminar columnas/paths antiguos cuando todas las versiones estén actualizadas.  
- Migraciones con **timestamp** y **idempotentes**; usar **feature flags** para activar nuevas rutas.

---

## 12) Monorepo vs Multi-repo

- **Monorepo** (ej. `medisupply/platf`): coordinación fácil, refactors globales; CI más complejo (cambiar a **nx/lerna/turborepo**, cacheo).  
- **Multi-repo** (ej. `medisupply-svc-inventory`, `medisupply-svc-pricing`): aislamiento claro, releases independientes; sincronizar contratos con **Pact** y **versionado de API**.

> En ambos: **misma convención de ramas, commits, PRs y tags**.

---

## 13) Manejo de dependencias y contratos

- API públicas con **versionado** (`/v1`, `/v2`).  
- **OpenAPI** generado y validado en CI.  
- **Pact tests** para contratos producer/consumer.  
- Librerías internas: publicar en **GHCR/npm** con **tags** sincronizados a release.

---

## 14) Observabilidad y SLOs como gates

- **Gates de release** conectados a métricas: error rate, p95, saturación, costos por transacción.  
- Release se **frena** si SLOs no se cumplen en canary.
- **Post‑release checks** (30–60 min) antes de promover 100%.

---

## 15) Roles y responsabilidades

- **Dev**: código + pruebas + PR + telemetría.  
- **Reviewer**: calidad, seguridad, arquitectura (ADR).  
- **Release Manager**: coordina `release/*`, versionado, ventanas de cambio.  
- **SRE/DevOps**: pipelines, infraestructura, seguridad, observabilidad.  
- **PO/QA**: criterios de aceptación y UAT en `staging`.

---

## 16) Playbooks rápidos

**Crear feature**  
```bash
git checkout develop
git pull
git checkout -b feature/MS-456-mejoras-busqueda
# commits...
git push -u origin feature/MS-456-mejoras-busqueda
```

**Preparar release**  
```bash
git checkout develop && git pull
git checkout -b release/1.9.0
```

**Cortar a producción**  
```bash
# desde PR mergeado a main
git fetch --tags
# CD promueve tag v1.9.0
```

**Hotfix**  
```bash
git checkout main && git pull
git checkout -b hotfix/1.9.1-fix-stock
# commits + PR a main y a develop
```

---

## 17) ADRs y cambios arquitectónicos

- Cada decisión relevante queda en `docs/adr/NNN-titulo.md` (plantilla Michael Nygard).  
- PRs que afecten arquitectura deben enlazar **ADR** y evidencias de pruebas.

---

## 18) Seguridad

- **Branches protegidas**, **secret scanning**, **Dependabot**, **SAST/DAST**, **firma de artefactos** (Sigstore/Cosign).  
- Políticas de **least privilege** para tokens/roles en CI/CD.  
- Escaneo de licencias (GPL/AGPL) antes de release.

---

## 19) Tablas rápidas

### Estados por rama
| Rama         | Deploy | Entorno    | Tipo de cambios permitidos                         |
|--------------|--------|------------|----------------------------------------------------|
| `main`       | Sí     | Producción | Solo merges desde `release/*` o `hotfix/*`         |
| `develop`    | Sí     | Staging    | Features, fixes, refactors                         |
| `release/*`  | Sí     | Staging    | Fixes menores, i18n, doc, tuning                   |
| `feature/*`  | Preview| Dev/PR     | Cambios de alcance de la HU                        |
| `hotfix/*`   | Sí     | Prod       | Parche urgente                                     |

### Tipo de cambio → bump de versión
| Cambio                         | SemVer |
|--------------------------------|--------|
| Breaking API/contrato          | MAJOR  |
| Nueva funcionalidad compatible | MINOR  |
| Bugfix/patch                   | PATCH  |

---

## 20) FAQ

- **¿Podemos desplegar una feature directamente?** Solo a **preview**; a `staging` pasa por `develop` o `release` y a `prod` por `main` taggeada.  
- **¿Y si varios servicios deben coordinarse?** Usar `release/*` sincronizadas y **banderas** para activación escalonada.  
- **¿Se permiten merges directos a `main`?** No, excepto emergencias controladas (hotfix con PR + revisiones mínimas).

---

**Fin.**  
Mantener este documento en `docs/gitflow.md` y actualizar junto con cada cambio en pipelines/roles.

