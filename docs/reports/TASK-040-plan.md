# TASK-040 — Plan (architect)

| Campo | Valor |
|---|---|
| Fecha | 2026-11-23 (redacción y aprobación); 2026-11-27 (registro de las decisiones) |
| Tarea | TASK-040 · ADR de herramientas: TypeScript 6/7 y pnpm con mantenimiento (`docs/TASKS.md:565-578`) |
| HEAD | `ec38bfb` |
| Estado del plan | **APROBADO (2026-11-23, humano).** Respuestas literales (AskUserQuestion): OD-094 y OD-095 «5 tareas + mover (Recommended)» → OD-094 (b), OD-095 (a); OD-096 «pnpm 11 + TS 6.0.3 (Recommended)» → (a); OD-097 «Lo decide el spike (Recommended)» → (c); plan «Aprobar todo (Recommended)». Registrado en SPEC §13 |
| Validación | Ninguna en el repo. Solo lectura de metadatos del registro npm, de Docker Hub y de documentación, y de los tarballs de `@langchain/langgraph-checkpoint-postgres` 1.1.0 y 1.1.4 y de `next` 16.4.2, descargados al scratchpad. Ningún fichero descargado se ejecutó. Nada de Node, pnpm ni npx en el host |

## 1. Contexto

- TASK-040 junta dos cosas. Por un lado, una decisión de arquitectura: qué TypeScript y qué pnpm, con qué garantías de cadena de suministro y con qué plan de migración. Por otro, el trabajo de implementación de unas 25 deudas de imágenes, build y CI.
- Ese trabajo cae en ficheros de devops (Dockerfiles, Makefile, `package.json`, lockfile, CI), de web-dev (`apps/web/next.config.ts`), de providers-dev y de docs-keeper (`README.md`). El architect no puede editar ninguno de ellos (role-guard, §6).
- Decisión del humano (OD-094 b): partir en cinco tareas (§4). El DoD de TASK-040 se limita al spike, a ADR-015 y al cierre.

## 2. Estado real de las versiones (consultado el 2026-11-23; BuildKit, el 2026-11-27)

Las fuentes son primarias. Las fechas de npm salen del campo `time` del registro (`registry.npmjs.org/<paquete>`). La regla de las dos semanas (ARCHITECTURE §9) se vuelve a comprobar en el `/next-task` de cada tarea.

| Herramienta | Hoy en el repo | Estado actual | Fuente |
|---|---|---|---|
| TypeScript | 5.9.3 | 6.0.3 (2026-04-16) es la última de la línea JS. 7.0.2 (2026-07-08) es el compilador nativo en Go y **no trae API programática**. 7.1.0-beta salió el 2026-10-20 | npm `typescript`; «Announcing TypeScript 7.0», devblogs.microsoft.com, 2026-07-08 («it does not ship with an API»); «Announcing TypeScript 6.0», 2026-03-23 |
| typescript-eslint | 8.72.0 | Todas las 8.x, hasta la 8.74.0 (2026-11-23), piden `typescript >=4.8.4 <6.1.0`: aceptan 6.0.3 y **rechazan 7.x**. Para TS 7.1 solo hay un backend experimental (PR #12803, fusionado hacia el 2026-11-10). La issue #10940 sigue abierta, y la #12518 se cerró como «not planned» el 2026-07-08 («there is no TS 7 API») | npm `typescript-eslint` (peerDependencies); GitHub, typescript-eslint #10940, #12518 y #12803 |
| pnpm | 9.15.9 (2025-03-10) | **9.x ya no tiene soporte.** 10.x y 11.x lo tienen «till 2027 April 30»; 12.x, sin fecha de fin. Últimas: 10.34.9 (2026-10-25), 11.29.0 (2026-11-22) y 12.23.0 (2026-11-22). 11.0.0 salió el 2026-04-28 y 12.0.0 (reescritura en Rust) el 2026-08-26. Con ≥ 14 días: 11.28.11 (2026-11-05) y 11.28.12 (2026-11-13, desde el 2026-11-27) | `github.com/pnpm/pnpm/blob/main/SECURITY.md`; npm `pnpm` |
| pnpm, parches de seguridad | — | 10.34.x corrige GHSA-3qhv-2rgh-x77r, GHSA-qrv3-253h-g69c, GHSA-fr4h-3cph-29xv y GHSA-xcpc-8h2w-3j85. Ninguno tiene backport a 9.x. Security comprueba si 9.15.9 está afectada. *Corrección (2026-11-28, ciclo 1, con datos de security):* según `advisories/bulk` del 2026-11-28, pnpm 9.15.9 está en 25 avisos (12 HIGH) y 11.28.12 en ninguno. Los aplicables al repo son GHSA-hwx4-2j3j-g496, GHSA-vq4v-j7r6-jq4m, GHSA-7vhp-vf5g-r2fw, GHSA-q6j5-fjx5-2mc3/GHSA-54hh-g5mx-jqcp y GHSA-c59q-g84q-2gj5. Tres de los citados no se alcanzan aquí: qrv3 (sin `configDependencies`), fr4h (solo `hoisted`) y xcpc (es `adm-zip`, que solo usa `pnpm env`). Detalle en ADR-015, «Consecuencias» | GitHub Releases de pnpm (v10.34.x); `advisories/bulk` (security, 2026-11-28) |
| drizzle-kit | 0.31.11 | 0.31.11 (2026-09-21) sigue siendo la última estable y **sigue dependiendo de `@esbuild-kit/esm-loader`**. Las 1.0.0-rc.5 y rc.6 piden `drizzle-orm >=1.0.0-rc.5`, que no es estable | npm `drizzle-kit`, `drizzle-orm` |
| `@langchain/langgraph-checkpoint-postgres` (TD-051) | 1.1.0 | La 1.1.4 (2026-11-17) mantiene el `SELECT … checkpoint_migrations` previo (`dist/index.js:132`; `:97` en la 1.1.0) | tarballs 1.1.0 y 1.1.4 |
| Turbopack (TD-035) | webpack | vercel/next.js#82945 sigue **abierta**: se cerró y se reabrió el 2025-11-22 | github.com/vercel/next.js/issues/82945 |
| Trazado de `next@16.4.2` (TD-036) | — | `outputFileTracingExcludes` acepta claves que casen con `next-server` (`dist/build/collect-build-traces.js:185-190`: `picomatch(glob)('next-server')` añade los patrones a `additionalIgnores` del trazado del servidor) | tarball `next@16.4.2` |
| Tipos de `next@16.4.2` (R6) | — | `types/global.d.ts:45` declara `declare module '*.css' {}`, pero solo llega a `tsc` a través de `next-env.d.ts`. Ese fichero está en `.gitignore` (`.gitignore:4`) y queda fuera del `include: ["src"]` de `apps/web/tsconfig.json` | tarball `next@16.4.2`; repo |
| Frontend de BuildKit (TD-043) | `docker/dockerfile:1` sin digest | `1` = `1.29` = `1.29.0`, publicada el 2026-11-11, con digest de índice `sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183`. Lleva ≥ 14 días desde el 2026-11-25 | API de etiquetas de Docker Hub (2026-11-27). La release de `moby/buildkit` la confirma security |
| `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` (TD-037) | — | «The key is embedded in the build output and used automatically at runtime» (`… next build`) | nextjs.org/docs/app/guides/self-hosting |
| Endpoint de `audit` (TD-046) | pnpm 9, endpoint antiguo | pnpm 11 usa `/-/npm/v1/security/advisories/bulk` («The legacy audit endpoints were retired», nota de la 11.0). Sondeo propio del 2026-11-23: `/audits/quick` y `/audits` siguen dando HTTP 200 con avisos | pnpm.io/blog/releases/11.0; pnpm.io/cli/audit |
| `openai` (TD-183, TD-146) | 7.45.1 | 7.63.0 (2026-11-23); 7.54.0 (2026-11-09) cumple las dos semanas | npm `openai` |
| Dependabot `cooldown` (TD-048, TD-151) | — | `cooldown.default-days` sirve para `github-actions` y `docker`; sin él, el valor por defecto es 3 días | docs.github.com, «Dependabot options reference» |

Cambios de pnpm 11 que afectan al repo (pnpm.io/blog/releases/11.0):

- Ya no lee el campo `pnpm` de `package.json`: los `overrides` pasan a `pnpm-workspace.yaml`.
- Ya no lee las variables `npm_config_*`, que pasan a `pnpm_config_*`. El repo las usa hoy en `docker/worker.Dockerfile:7`, `docker/web.Dockerfile:9`, `Makefile:18` y `compose.yaml:108`.
- `.npmrc` queda solo para autenticación y registro, así que `engine-strict=true` pasa a `engineStrict`.
- `strictDepBuilds: true` es el valor por defecto, y los permisos van en `allowBuilds`.
- `minimumReleaseAge` cuenta en minutos y se aplica a «all dependencies, including transitive ones»; `minimumReleaseAgeStrict` se activa al fijar el valor.
- El store pasa a la v11, con índice SQLite.
- Pide Node ≥ 22.13.
- `deploy` exige `injectWorkspacePackages` o `--legacy`. Desde pnpm 12.2.0 la inyección ya no es obligatoria.

Hash de referencia de la candidata de hoy (el `dist.integrity` en hexadecimal; coincide con el `shasum -a 512` del tarball). Devops lo recalcula en TASK-052 sobre la versión que fije ADR-015, y security lo verifica:

```
pnpm@11.28.11+sha512.740184d10f81f5d5b165be88560ee7ba62406c4134896abc27a580109eec2f47c1e41d91251c944c2cababcb1c22461799ebb72de2ec625af2030b0e36c735a3
```

## 3. Decisiones de diseño (fijadas)

- **D1. TypeScript 6.0.3 (OD-096 a).** Es la versión más alta que admite typescript-eslint, y en 6.0 ya salen como errores las opciones que la 7.0 elimina.
  - El repo ya cumple `strict`, `types: ["node"]` y `moduleResolution: bundler`, y no usa `baseUrl`.
  - Como `noUncheckedSideEffectImports` pasa a `true` por defecto y `next-env.d.ts` queda fuera del `include`, web-dev crea `apps/web/src/css.d.ts` con `declare module "*.css";` en TASK-052. Así no se desactiva la opción y no se depende de un fichero generado.
  - TS 7 entra cuando typescript-eslint publique soporte no experimental de TS 7.1 y la 7.1 sea estable con ≥ 14 días. Lo revisa TASK-054.
  - *Descartado:* TS 7.0.2 con un alias de `@typescript/typescript6` para el lint. Serían dos compiladores, y eso es sobrearquitectura.
  - *Descartado:* quedarse en 5.9.3. No paga TD-006.
- **D2. pnpm 11.x (OD-096 a).** Se usa la última 11.x publicada hace ≥ 14 días en la fecha del `/next-task` de TASK-052, fijada con `+sha512.<hex>` en `packageManager`, en `corepack prepare` de los dos Dockerfiles y en `FETCH` del `Makefile`.
  - Tiene soporte hasta el 2027-04-30.
  - Su configuración es la misma que mantiene pnpm 12, así que el salto 11 → 12 será de rutina.
  - Paga TD-046 (usa el endpoint bulk).
  - *Descartado:* pnpm 10.34.9. Obligaría a migrar otra vez la configuración antes de abril de 2027.
  - *Descartado:* pnpm 12.x. Tiene 3 meses, y su binario nativo se descarga en el primer arranque, fuera del hash y sin red en el servicio `test` (`compose.yaml:109`).
- **D3. Antigüedad automática.** `minimumReleaseAge: 20160` en `pnpm-workspace.yaml`, con `minimumReleaseAgeStrict`. Las excepciones de seguridad van en `minimumReleaseAgeExclude`, cada una con su GHSA/CVE en ADR-015.
  - Así se automatiza OD-067 y se retiran los 14 `overrides` (TD-140).
  - *Descartado:* `resolution-mode=time-based`, porque no impone una edad mínima.
- **D4. Modo de `pnpm deploy` (OD-097 c).** Lo fija el spike S6 con un criterio cerrado:
  - `injectWorkspacePackages: true` solo si `vitest`, `tsc` y `next dev` ven la edición de un fichero de `packages/core/src` sin reinstalar;
  - si no, `--legacy`.

  ADR-015 recoge la evidencia y el modo que sale. ADR-015 precisa ADR-011 sin editarlo, y la condición 1 de ADR-011 se mantiene. El cierre de TASK-040 asigna TD-026 a TASK-052 (inyección) o a TASK-054 (`--legacy`).
  - *Descartado:* inyectar solo en el stage de Docker. El ajuste queda grabado en el lockfile y chocaría con la condición 1.
- **D5. TD-025.** Se añaden a `.dockerignore` `**/*.test.ts`, `**/*.test.tsx`, `**/src/testing` y `**/vitest.config.*`.
  - Ningún build de imagen los necesita.
  - `make test` no usa el contexto de build: recibe el repo por `stdin` (`HOST_TAR`, `Makefile:16`).
  - *Descartado:* el campo `files`, porque depende de la versión de pnpm y dejaría `exports["./testing"]` apuntando a un fichero que no existe.
- **D6. TD-031.** `rm -f /out/tsconfig.json /out/tsconfig.config.json` en `worker-deploy` y `migrate-deploy`. tsx solo busca el tsconfig del directorio de trabajo.
  - *Descartado:* copiar `tsconfig.base.json` a `/`.
- **D7. TD-036.** web-dev añade `outputFileTracingExcludes` en `apps/web/next.config.ts`, con la clave `next-server` (el trazado del servidor, que `next@16.4.2` admite: `collect-build-traces.js:185-190`) y la clave `/*` (las rutas). Los patrones cubren `sharp` y `@img/*` del store de pnpm. La lista exacta de globs la fija web-dev y la prueba con la evidencia de la viñeta 4 de TASK-051.
  - *Descartado:* `--no-optional`, porque quitaría también `@next/swc-*`.
- **D8. TD-048 y TD-151.** Dependabot solo para `github-actions` y `docker`, con `cooldown.default-days: 14` y sin ecosistema npm (de la antigüedad ya se encarga pnpm). El `NODE_IMAGE` del `Makefile` y la línea `# syntax=` se revisan a mano, con el check de CI como red.
  - *Descartado:* un workflow programado propio.
- **D9. TD-159.** Se corrige al regenerar el lockfile en TASK-052. El spike S8 elige el mecanismo y ADR-015 lo fija:
  - `overrides` con `-`, acotado al padre (`"langsmith@0.11.0>openai": "-"` y equivalentes), o
  - el tratamiento de peers opcionales de pnpm 11.

  La evidencia exigida es única: los peers no están en las imágenes (viñeta 6 de TASK-052).
  - *Descartado:* `.pnpmfile.cjs`, que contradice TD-033.
- **D10. Sin capas nuevas.** La comprobación del pin de pnpm va en `scripts/ci/` junto a la de Node y corre en el job `lint`. TD-037 no se implementa en esta serie: pasa a TASK-034 (OD-095 a).

## 4. Partición decidida (OD-094 b) y bloques para `docs/TASKS.md`

Orden de ejecución: TASK-040 → TASK-051 → TASK-052 → TASK-053. TASK-054 queda en TODO.

Ubicación en `docs/TASKS.md` (sección «Transversal»):
- el bloque de TASK-040 sustituye al actual (`docs/TASKS.md:565-578`);
- TASK-051 va justo después de TASK-040, TASK-052 después de TASK-051, TASK-053 después de TASK-052 y TASK-054 después de TASK-053, todas antes de `### TASK-041`.

Los números se comprobaron con grep el 2026-11-27: no hay ninguna coincidencia de `TASK-05[1-4]` en `docs/TASKS.md`, `docs/TECHNICAL_DEBT.md` ni `docs/ROADMAP.md`. Los bloques los aplica el Orchestrator o docs-keeper.

```markdown
### TASK-040 · ADR de herramientas: TypeScript 6/7 y pnpm con mantenimiento
- **Estado**: READY (plan aprobado el 2026-11-23: `docs/reports/TASK-040-plan.md`; OD-094 (b), OD-095 (a), OD-096 (a), OD-097 (c)) · **Owner**: architect (cierre: docs-keeper) · **Depende de**: TASK-009 · **security REQUIRED** (decisiones de cadena de suministro: pin de pnpm por hash, antigüedad mínima automática y sus excepciones, modo de `pnpm deploy` frente a la condición 1 de ADR-011, peers opcionales en las imágenes) · **Paga**: ninguna; re-apunta la deuda según el plan §7 (la pagan TASK-034 y TASK-051 a TASK-054)
- **Scope**: architect → `docs/adr/ADR-015-cadena-de-herramientas-ts6-pnpm11.md`, `docs/adr/ADR-000-indice-y-plantilla.md`, `docs/ARCHITECTURE.md` (§9, solo la referencia a ADR-015), `docs/TECHNICAL_SPEC.md` (§13), `docs/reports/TASK-040-plan.md`; validación fuera del repo, en contenedor en el scratchpad (DEVELOPMENT_WORKFLOW regla 11); docs-keeper en el cierre → `docs/TASKS.md`, `docs/TECHNICAL_DEBT.md` · **deps_allowed**: ninguna
- **Plan**: `docs/reports/TASK-040-plan.md`.
- **DoD**:
  1. Spike S1-S12 del plan §5 en contenedor `node:22.23.4-bookworm-slim` fijado por digest, sobre una copia filtrada del repo como `HOST_TAR` (sin `.env`), fuera del repo; resultados en ADR-015 («Verificación previa») con fecha, versiones exactas y ≤ 30 líneas de salida por caso en el informe.
  2. ADR-015 `Proposed` (plantilla de ADR-000) con: TypeScript 6.0.3 y el disparador de TS 7; pnpm 11.x con versión exacta y `+sha512.<hex>`; lista de cambios de configuración de pnpm 11; modo de `deploy` resultante del criterio de OD-097 con su evidencia (precisa ADR-011 sin editarlo; condición 1 intacta); `minimumReleaseAge: 20160` y excepciones; retirada de `overrides` (TD-140); `audit` (TD-046); mecanismo de TD-159 y resultado de TD-160; estado de `drizzle-kit` (TD-019); lista de ficheros de código que TS 6 obliga a tocar, con su rol; plan de migración de TASK-052 paso a paso, vuelta atrás y lista de Verificación.
  3. ADR-000: fila de ADR-015 `Proposed`.
  4. ARCHITECTURE §9: filas de pnpm y TypeScript con «ADR-015 (Proposed); migración en TASK-052», sin cambiar versiones.
  5. Cierre (docs-keeper): TASK-051 a TASK-054 creadas con los bloques del plan §4; deuda re-apuntada según el plan §7; TD-026 asignada a TASK-052 si ADR-015 fija la inyección o a TASK-054 si fija `--legacy` (y la línea «Paga» de TASK-052 se ajusta); los ficheros de código de la viñeta 2 se añaden al scope de TASK-052 con su rol.
  6. `Accepted` solo tras aprobación humana.

### TASK-051 · Higiene de imágenes, build y CI (deuda de TASK-006, TASK-007, TASK-008 y TASK-042)
- **Estado**: BLOCKED · **Owner**: devops (paso de `apps/web/next.config.ts`: web-dev; cierre: architect) · **Depende de**: TASK-040 · **security REQUIRED** (contexto de build e imágenes, frontend de BuildKit, CI, Dependabot) · **Paga**: TD-025, TD-031, TD-033, TD-036, TD-043, TD-048, TD-149, TD-150, TD-151, TD-152
- **Scope**: devops → `.dockerignore`, `docker/worker.Dockerfile`, `docker/web.Dockerfile`, `Makefile`, `.github/workflows/ci.yml`, `.github/dependabot.yml`, `scripts/ci/check-node-version.sh`; web-dev → `apps/web/next.config.ts`; architect en el cierre → `docs/ARCHITECTURE.md` §9; docs-keeper → `docs/TASKS.md`, `docs/TECHNICAL_DEBT.md` · **deps_allowed**: ninguna (el frontend de BuildKit y las acciones no son dependencias npm; la regla de las dos semanas se aplica igual)
- **Plan**: `docs/reports/TASK-040-plan.md` §3 (D5-D8) y §4.
- **DoD**:
  1. TD-025. `.dockerignore` excluye `**/*.test.ts`, `**/*.test.tsx`, `**/src/testing` y `**/vitest.config.*`. `find /app \( -name '*.test.ts' -o -path '*/src/testing/*' \)` vacío en `runtime`, `migrate` y `web` (incluido `packages/persistence/src/testing/reset.ts`).
  2. TD-031. `/app/tsconfig.json` y `/app/tsconfig.config.json` no existen en `runtime` ni en `migrate` (`rm -f` en `worker-deploy` y `migrate-deploy`); con `docker compose up --build`, `migrate` sale con 0 y `worker` arranca.
  3. TD-033. `--ignore-pnpmfile` en cada `pnpm fetch`, `pnpm install` y `pnpm deploy` de los dos Dockerfiles (incluido `docker/web.Dockerfile:22`), de `FETCH` e `IN_TEST` del `Makefile` y de los `pnpm install` de `ci.yml`. `.dockerignore` excluye `apps/**/.npmrc`, `packages/**/.npmrc` y `**/.pnpmfile.*` y conserva el `.npmrc` raíz. Canario en una copia: un `packages/core/.npmrc` y un `.pnpmfile.cjs` que escribe un fichero marcador no llegan a ninguna imagen y el marcador no aparece.
  4. TD-036. `outputFileTracingExcludes` en `apps/web/next.config.ts` con las claves `next-server` y `/*` y patrones para `sharp` y `@img/*` (web-dev). `find /app \( -path '*sharp*' -o -path '*@img*' \)` vacío en `web`; `/api/health` da 200; `GET /_next/image?url=%2Fx&w=64&q=75` no da 5xx y el proceso sigue vivo.
  5. TD-043. `# syntax=docker/dockerfile:1.29.0@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183` en los dos Dockerfiles, o una versión posterior si en el `/next-task` ya hay otra publicada hace ≥ 14 días; security cita la release `dockerfile/<v>` de `moby/buildkit` con fecha y comprueba el digest del índice.
  6. TD-149, TD-150, TD-152. `scripts/ci/check-node-version.sh` acepta el prefijo de registro (`docker.io/library/node:…`), revisa `COPY --from`, `RUN --mount=from` y `FROM ${ARG}` (falla si no puede resolver la referencia a tag y digest), no da falso positivo con imágenes cuyo nombre acaba en «node», valida todas las referencias de cada línea y acepta `NODE_IMAGE?=` y `NODE_IMAGE+=` sin espacio; además falla si la línea `# syntax=` no lleva digest. Casos positivos y negativos probados en una copia, con la salida en el informe.
  7. TD-048, TD-151. `.github/dependabot.yml` con `github-actions` (`/`) y `docker` (`/docker`), `schedule.interval: weekly`, `cooldown.default-days: 14` y `open-pull-requests-limit: 3`; sin ecosistema npm. ARCHITECTURE §9 documenta la revisión manual de `NODE_IMAGE` y de la línea `# syntax=`. La activación de Dependabot en GitHub la hace el humano y security la verifica leyendo la API, con cita.
  8. Makefile y CI. El reviewer cita las llamadas de `.github/workflows/ci.yml` (file:line) a los targets tocados. `make test`, `make validate` y la CI en verde.
  9. Cierre. Architect: ARCHITECTURE §9 (frontend de BuildKit, Dependabot). TD-025, TD-031, TD-033, TD-036, TD-043, TD-048, TD-149, TD-150, TD-151 y TD-152 PAID.

### TASK-052 · Migración a pnpm 11 y TypeScript 6.0 (ADR-015)
- **Estado**: BLOCKED · **Owner**: devops (web-dev: `apps/web/src/css.d.ts`; roles de paquete: los ficheros de código que añada el cierre de TASK-040; cierre: architect; README: docs-keeper) · **Depende de**: TASK-051, ADR-015 (Accepted) · **security REQUIRED** (gestor de paquetes, lockfile, imágenes, CI, antigüedad mínima) · **Paga**: TD-006, TD-017 (pin sin hash), TD-046, TD-140, TD-159, TD-160, TD-051 (nota en el README); TD-026 según la asignación del cierre de TASK-040 (OD-097)
- **Scope**: devops → `package.json`, `pnpm-workspace.yaml`, `pnpm-lock.yaml`, `.npmrc`, `.dockerignore`, `compose.yaml` (solo el entorno y el volumen del servicio `test`), `Makefile`, `docker/worker.Dockerfile`, `docker/web.Dockerfile`, `.github/workflows/ci.yml`, `scripts/ci/**`, `tsconfig.base.json`, `apps/*/tsconfig*.json`, `packages/*/tsconfig*.json`, `eslint.config.js`; web-dev → `apps/web/src/css.d.ts` (nuevo); roles de paquete → los ficheros de ADR-015 «Verificación previa» que añada el cierre de TASK-040; architect en el cierre → `docs/ARCHITECTURE.md` §9; docs-keeper → `README.md`, `docs/TASKS.md`, `docs/TECHNICAL_DEBT.md` · **deps_allowed**: `typescript@6.0.3`; `pnpm@<versión de ADR-015>` (solo `packageManager`, `engines.pnpm` y `corepack prepare`); cambios de transitivas al retirar `overrides`, solo a versiones con ≥ 14 días (los impone `minimumReleaseAge`)
- **Diseño**: ADR-015 y `docs/reports/TASK-040-plan.md` §3.
- **DoD**:
  1. Pin (TD-017). `packageManager` = `pnpm@<v>+sha512.<hex>` de ADR-015, y la misma cadena en `corepack prepare` de los dos Dockerfiles y en `FETCH` del `Makefile`; `engines.pnpm` = `<v>`. Un check de `scripts/ci/`, ejecutado en el job `lint`, falla si no coinciden o falta el hash. Con un hash alterado, corepack falla (prueba en una copia).
  2. Configuración. En `pnpm-workspace.yaml`: `overrides`, `engineStrict: true`, `minimumReleaseAge: 20160` con `minimumReleaseAgeStrict: true`, y `allowBuilds`/`strictDepBuilds` como fije ADR-015. Sin campo `pnpm` en `package.json`. `.npmrc` sin ajustes que no sean de registro o autenticación (si queda vacío se retira, con sus referencias en los Dockerfiles, `.dockerignore` y `LOCK_TAR`). `git grep -n npm_config_ -- ':!docs'` vacío; el store usa `pnpm_config_store_dir`.
  3. TD-140. Los 14 `overrides` actuales retirados; si ADR-015 conserva alguno, lo enumera acotado como `padre@versión>hijo` con su motivo. Lista de transitivas que cambian, todas con ≥ 14 días según el registro (security). `pnpm install --frozen-lockfile --ignore-scripts --ignore-pnpmfile` en verde.
  4. TD-006. `typescript` 6.0.3 en la raíz, con `typescript-eslint` 8.72.0 (`peerDependencies.typescript` `<6.1.0`). `apps/web/src/css.d.ts` con `declare module "*.css";` (web-dev). `pnpm -r typecheck`, `pnpm -r lint`, lint de la raíz, `format:check` y `next build --webpack` en verde en contenedor.
  5. Deploy. Modo de ADR-015 (OD-097). Se mantiene la condición 1 de ADR-011: con un especificador alterado en un manifiesto o en el lockfile, el build falla (prueba en una copia). Si el modo es la inyección: sin `npm pkg delete devDependencies` y `ls /app/node_modules/.bin` de `migrate` = `drizzle-kit tsx`. Si el modo es `--legacy`: el stage `migrate-deploy` no cambia.
  6. TD-159 y TD-160. Con el mecanismo de ADR-015, `find /app/node_modules/.pnpm -maxdepth 1 \( -name 'openai@*' -o -name 'ws@*' -o -name 'google-auth-library@*' -o -name 'gaxios@*' \)` vacío en `migrate` y `runtime`. Traza de carga de `tsx src/cli/migrate.ts` en contenedor sin `ws` ni `google-auth-library`. Se comprueba si TD-147 queda pagada también.
  7. TD-046. Job `audit` con el pnpm nuevo (endpoint bulk) en verde y fail-closed (OD-050).
  8. Store. Volumen de `make test` y clave de caché de CI con nombre nuevo, distintos de los de pnpm 9. La fase 2 sigue sin red y sin escritura persistente en el store compartido, con el mecanismo de ADR-015 verificado en S4.
  9. Integración. `make test`, `make validate`, `docker compose up --build` (`migrate` 0, `worker` arranca, `/api/health` 200) y la CI en verde; las evidencias de las viñetas 1 a 4 de TASK-051 se repiten con el pnpm nuevo.
  10. Cierre. Architect: ARCHITECTURE §9 (pnpm, TypeScript, regla de antigüedad automatizada, `overrides`). Docs-keeper: README (requisitos de pnpm y `engineStrict`; nota de TD-051 sobre el ERROR `relation "langgraph.checkpoint_migrations" does not exist` del primer arranque, que es ruido de `setup()`) y deuda.

### TASK-053 · Subida de SDKs de proveedores y revisión de su deuda (openai, @google/genai, msw)
- **Estado**: BLOCKED · **Owner**: providers-dev (paso 0 de manifiesto y lockfile: devops; cierre: architect) · **Depende de**: TASK-052 · **security REQUIRED** (dependencias de red y de secretos) · **Paga**: TD-146, TD-162, TD-163, TD-166, TD-183
- **Scope**: devops → `packages/providers/package.json`, `pnpm-lock.yaml`; providers-dev → `packages/providers/**`; architect en el cierre → `docs/ARCHITECTURE.md` §9; docs-keeper → `docs/TASKS.md`, `docs/TECHNICAL_DEBT.md` · **deps_allowed**: `openai` (7.x), `@google/genai` (2.x) y `msw` (3.x), cada uno en la última versión de esa línea mayor publicada hace ≥ 14 días a fecha de `/next-task` (versiones exactas en el packet)
- **DoD**:
  1. Versiones exactas y fechas verificadas por security, incluidas las transitivas nuevas (OD-067, con `minimumReleaseAge`).
  2. TD-183. Revisado el constructor de `OpenAI` de la versión nueva: el catch de `packages/providers/src/openai-compatible/provider.ts:82` distingue los fallos que no son de clave o cabeceras, o la deuda se re-registra con la cita del SDK.
  3. TD-146 y TD-163. Aserciones de timers (`timer-cleanup.test.ts:55`, `gemini/provider.test.ts`) revisadas con los SDK y msw nuevos; si siguen acopladas, el informe cita por qué.
  4. TD-166. Mutantes M04, M16 y A5 re-ejecutados; los equivalentes, documentados.
  5. TD-162. `node-domexception` fuera del lockfile, o aceptado con cita (sin aviso de seguridad).
  6. Tests sin red ni timers reales; cobertura de `providers` ≥ 90 % (OD-066); `make test` y `make validate` en verde.

### TASK-054 · Revisión de herramientas: pnpm 12, TypeScript 7, drizzle-kit 1.0 y Turbopack
- **Estado**: TODO (no después del 2027-03-31: pnpm 10 y 11 pierden el soporte el 2027-04-30) · **Owner**: architect (devops en las subidas que abra) · **Depende de**: TASK-052 · **security**: no en la revisión; cada subida que abra lleva la suya · **Paga**: TD-019, TD-035; TD-026 si el cierre de TASK-040 se la asigna (modo `--legacy`); deuda nueva de fin de soporte de pnpm 11 y de TypeScript 7 (plan §7)
- **Scope**: `docs/adr/**`, `docs/ARCHITECTURE.md` §9, `docs/reports/TASK-054-plan.md`
- **DoD**: para cada disparador, el estado con fuente y fecha: pnpm 12 (binario nativo cubierto por el pin; `deploy` sin `injectWorkspacePackages` desde 12.2.0); TypeScript 7.1 estable y soporte no experimental en typescript-eslint; `drizzle-kit` 1.0 estable sin `@esbuild-kit/*`; vercel/next.js#82945 cerrada. Cada disparador cumplido abre su tarea de subida; los no cumplidos fijan fecha nueva. La subida a pnpm 12 (o a otra línea con soporte) está ejecutada o planificada antes del 2027-04-30.
```

## 5. Pasos de TASK-040 (owner: architect, salvo el cierre)

1. **Spike en contenedor, fuera del repo.** Se trabaja sobre una copia filtrada como `HOST_TAR` (sin `.env`) en un directorio nuevo del scratchpad, con `node:22.23.4-bookworm-slim@sha256:5ec23b7c…`, `--cap-drop ALL`, red solo para el registro y sin credenciales. No toca ningún fichero del repo. Casos:
   - S1. `corepack prepare pnpm@<11.x>+sha512.<hex> --activate`, después `pnpm --version` con `COREPACK_ENABLE_NETWORK=0`, y un hash alterado que debe fallar.
   - S2. Migración de la configuración (`overrides`, `engineStrict`, `pnpm_config_store_dir`, `minimumReleaseAge: 20160`, `overrides` retirados): diff del lockfile y transitivas que cambian, con sus fechas.
   - S3. `strictDepBuilds` y `allowBuilds` con `--ignore-scripts`.
   - S4. Fase 2 de `make test`: `pnpm install --offline --frozen-lockfile` con el store montado en solo lectura (índice SQLite). Si no funciona, se prueba el store copiado a un `tmpfs` del contenedor, y ADR-015 fija el mecanismo que cumpla la viñeta 8 de TASK-052.
   - S5. `deploy` en los dos modos: `.bin` de `worker` (`--prod`) y de `persistence` (sin `--prod`), devDependencies de la raíz (TD-026) y casos de deriva de la condición 1 de ADR-011.
   - S6. Criterio de OD-097: editar `packages/core/src` y comprobar si `vitest` (`apps/worker`), `tsc` y `next dev` ven el cambio sin reinstalar.
   - S7. TypeScript 6.0.3: `pnpm -r typecheck`, `pnpm -r lint` y `next build --webpack` sin red, con `apps/web/src/css.d.ts`. Lista exacta de ficheros de código que haga falta tocar, con su rol.
   - S8. TD-159: snapshots de persistence tras regenerar el lockfile, con los dos mecanismos de D9, y contenido de las imágenes.
   - S9. TD-160: traza de carga de `tsx src/cli/migrate.ts` con un hook de módulos, sin base de datos.
   - S10. `pnpm audit --audit-level=high` con pnpm 11.
   - S11. `--ignore-pnpmfile` en `fetch`, `install` y `deploy` con pnpm 11.
   - S12. Ensayo de `docker build` de `runtime`, `migrate` y `web` con S2 a S11 aplicados.
   - *Anotación (2026-11-28, architect, spike ejecutado): desviaciones respecto a este plan. Las decisiones D1-D10 no cambian; el detalle está en ADR-015, «Verificación previa».*
     - §2, «`deploy` exige `injectWorkspacePackages` o `--legacy`»: era cierto solo hasta pnpm 11.25.x. Desde la 11.26.0 el `deploy` por defecto funciona sin inyección (CHANGELOG de 11.28.12). El criterio de OD-097 (c) se aplicó tal cual: S6 se cumple, así que el modo es la inyección. La alternativa sin inyección queda anotada en ADR-015 para el humano.
     - R6/D1: `tsc` 6.0.3 no marca `import "./globals.css"`, así que `apps/web/src/css.d.ts` no es obligatorio. Se mantiene por D1.
     - S4: no hizo falta el plan B del `tmpfs`. pnpm 11.7.0 trae `frozenStore` y cumple la viñeta 8 de TASK-052 sin copiar el store.
     - Versión: la 11.28.12 (2026-11-13) sustituye a la candidata del §2 (11.28.11), porque cumple ≥ 14 días el 2026-11-28. Su hash está en ADR-015 §2.
     - Caso añadido (S12b): `deploy --offline` con `RUN --network=none` falla, así que el `deploy` sigue necesitando el registro.
     - El spike no copió `.env.example`: bash-guard bloqueó la orden y el spike no lo necesitaba.
2. **ADR-015 `Proposed`** → `docs/adr/ADR-015-cadena-de-herramientas-ts6-pnpm11.md`. Contenido: D1 a D4 y D9 con los resultados del spike, el plan de migración de TASK-052, la vuelta atrás (revertir el commit de TASK-052; el volumen del store y la caché tienen nombre nuevo, así que no se mezclan) y la Verificación.
3. **Índice** → `docs/adr/ADR-000-indice-y-plantilla.md`.
4. **ARCHITECTURE §9** → `docs/ARCHITECTURE.md`: solo la referencia a ADR-015 en las filas de pnpm y TypeScript.
5. **Cierre** (docs-keeper; Orchestrator para TASKS) → `docs/TASKS.md` (bloques del §4 y ajustes de la viñeta 5) y `docs/TECHNICAL_DEBT.md` (tabla del §7).

Contratos públicos nuevos o cambiados: ninguno en código. El formato de `packageManager` que fija ADR-015 es `pnpm@<x.y.z>+sha512.<128 hex>`.

## 6. Contraste con role-guard (regla 12; `.claude/hooks/role-guard.sh`, leído el 2026-11-23)

| Fichero | Tarea | Rol | ¿Lo permite role-guard? |
|---|---|---|---|
| `docs/adr/**`, `docs/ARCHITECTURE.md`, `docs/TECHNICAL_SPEC.md` (§13), `docs/reports/TASK-*-plan.md` | 040, 054 y cierres | architect | Sí |
| `.dockerignore`, `docker/**`, `Makefile`, `.github/**` (incluido `dependabot.yml`), `scripts/**` | 051, 052 | devops | Sí |
| `package.json`, `pnpm-workspace.yaml`, `pnpm-lock.yaml`, `.npmrc`, `compose*.yaml`, `tsconfig*.json`, `apps/*/tsconfig*.json`, `packages/*/tsconfig*.json`, `eslint.config.*`, `packages/*/package.json` | 052, 053 | devops | Sí |
| `apps/web/next.config.ts`, `apps/web/src/css.d.ts` | 051, 052 | web-dev | Sí (devops **no**) |
| `packages/providers/**` | 053 | providers-dev | Sí |
| Código de `packages/<x>/src` o `apps/<x>/src` que liste ADR-015 | 052 | core-dev, persistence-dev, providers-dev, engine-dev o web-dev, según la ruta | Sí, cada uno en lo suyo |
| `README.md` | 052 (cierre) | docs-keeper | Sí (devops **no**) |
| `docs/TASKS.md`, `docs/TECHNICAL_DEBT.md` | cierres | docs-keeper / Orchestrator | Sí |

Observación fuera de scope: el scope de TASK-043 (`docs/TASKS.md:603`) incluye `README.md` con owner devops, y role-guard no se lo permite a devops. Conviene corregirlo en su `/next-task`.

## 7. Deuda: dónde se paga cada TD (lo aplica docs-keeper en el cierre)

| TD | Sev. | Destino | Evidencia |
|---|---|---|---|
| TD-006 | LOW | TASK-052 | Viñeta 4 |
| TD-017 | LOW | TASK-052 | Viñeta 1 (la parte de integridad ya está PAID desde TASK-008) |
| TD-019 | LOW | TASK-054 (OD-095 a) | Disparador: `drizzle-kit` 1.0 estable sin `@esbuild-kit/*` |
| TD-025 | LOW | TASK-051 | Viñeta 1 |
| TD-026 | LOW | TASK-052 si ADR-015 fija la inyección; TASK-054 si fija `--legacy` (OD-097 c; la asigna el cierre de TASK-040) | Viñeta 5 de TASK-052 |
| TD-031 | LOW | TASK-051 | Viñeta 2 |
| TD-033 | LOW | TASK-051 | Viñeta 3 |
| TD-035 | LOW | TASK-054 (OD-095 a) | Disparador: cierre de #82945 |
| TD-036 | LOW | TASK-051 | Viñeta 4 |
| TD-037 | LOW | TASK-034 (OD-095 a) | Texto corregido: la clave se fija en `next build` y queda dentro de la salida. Se revisa con la primera Server Action o antes de publicar la imagen |
| TD-043 | LOW | TASK-051 | Viñeta 5 |
| TD-046 | LOW | TASK-052 | Viñeta 7 |
| TD-048 | LOW | TASK-051 | Viñeta 7 |
| TD-051 | LOW | TASK-052 (cierre, docs-keeper) | Nota en el README; la 1.1.4 mantiene el comportamiento |
| TD-140 | LOW | TASK-052 | Viñeta 3 |
| TD-146 | LOW | TASK-053 | Viñeta 3 |
| TD-149, TD-150, TD-152 | LOW | TASK-051 | Viñeta 6 |
| TD-151 | LOW | TASK-051 | Viñeta 7 |
| TD-159 | MEDIUM | TASK-052 | Viñeta 6 |
| TD-160 | MEDIUM | TASK-052 | Viñeta 6 |
| TD-162 | LOW | TASK-053 | Viñeta 5 |
| TD-163 | LOW | TASK-053 | Viñeta 3 |
| TD-166 | LOW | TASK-053 | Viñeta 4 |
| TD-183 | LOW | TASK-053 | Viñeta 2 |

Deuda nueva que hay que registrar en el cierre:

- **pnpm 11 sin soporte desde el 2027-04-30.** LOW. Pago en TASK-054, antes del 2027-03-31.
- **TypeScript 7 pendiente de typescript-eslint.** LOW. Pago en TASK-054.

## 8. DoD, security y dependencias de TASK-040

- DoD: el bloque de TASK-040 del §4, viñetas 1 a 6. Cada viñeta se verifica leyendo los ficheros y la salida del spike recogida en el informe.
- **security REQUIRED**: comprueba las fuentes y fechas del §2, las garantías de ADR-015 y si pnpm 9.15.9 está afectada por los GHSA del §2.
- **deps_allowed**: ninguna. Las de TASK-051 a TASK-053 están en sus bloques.
- Tests: TASK-040 no tiene código. Las pruebas de TASK-051 a TASK-053 están en sus DoD.

## 9. OPEN DECISIONS

Ninguna abierta. OD-094 (b), OD-095 (a), OD-096 (a) y OD-097 (c) quedaron resueltas por el humano el 2026-11-23 (SPEC §13). Los resultados que dependen del spike (modo de `deploy`, mecanismo de TD-159 y del store, ficheros que obliga a tocar TS 6) los fija ADR-015 con reglas ya decididas, y los acepta el humano junto con el ADR.

## 10. Riesgos

- **R1 (alto). Store en solo lectura con el índice SQLite de pnpm 11.** S4 lo mide, y la viñeta 8 de TASK-052 fija la propiedad exigida: sin red y sin escritura persistente en el store compartido.
- **R2 (alto). Copias inyectadas obsoletas.** Lo cubre el criterio de S6 (OD-097 c).
- **R3. Firmas de pnpm 11 frente al corepack de Node 22.23.4.** S1 lo comprueba. Si falla, ADR-015 vuelve al humano antes de pasar a `Accepted`.
- **R4. Ajustes que pnpm 11 ignora en silencio** (`npm_config_*`, campo `pnpm`). Los cubren el `git grep` y la sección `overrides:` del lockfile (viñetas 2 y 3 de TASK-052).
- **R5. Cambios de transitivas al retirar los `overrides`.** `minimumReleaseAgeStrict` y la revisión de security.
- **R6. TypeScript 6.** La declaración de `*.css` queda fijada (D1). S7 da la lista exacta de lo demás.
- **R7. `strictDepBuilds`.** S3, con `allowBuilds` explícito.
- **R8. Fin de soporte de pnpm 11.** TASK-054 tiene fecha límite.
- **R9. Dependabot de `docker`.** Sus PR harán fallar el check de Node hasta que se actualicen `.nvmrc` y `NODE_IMAGE`, y tocan `.github/` (revisión manual de TASK-041).
- **R11. Tamaño de TASK-052.** El spike reduce la incertidumbre antes de ejecutarla.
- **R12. Retirada del endpoint antiguo de `audit` antes de TASK-052.** El job falla de forma cerrada (OD-050) y TASK-052 pasa a ser urgente.

## 11. Fuentes (consultadas el 2026-11-23; Docker Hub y `next@16.4.2`, el 2026-11-27)

- Registro npm: `typescript`, `typescript-eslint`, `pnpm` (manifiestos 9.15.9, 10.34.9, 11.28.11 y 12.18.0), `drizzle-kit`, `drizzle-orm`, `@esbuild-kit/esm-loader`, `next` (tarball 16.4.2), `openai`, `msw`, `@google/genai`, `langsmith`, `@langchain/langgraph-checkpoint-postgres` (tarballs 1.1.0 y 1.1.4) y `@typescript/typescript6`.
- devblogs.microsoft.com/typescript: «Announcing TypeScript 7.0» (2026-07-08) y «Announcing TypeScript 6.0» (2026-03-23).
- GitHub, typescript-eslint: issues #10940 y #12518 y PR #12803.
- GitHub, pnpm: `SECURITY.md` y Releases v10.34.x.
- pnpm.io: `blog/releases/11.0`, `blog/whats-different-in-pnpm-12`, `10.x/cli/deploy`, `11.x/cli/deploy`, `cli/deploy`, `cli/audit`, `settings/dependency-resolution` y `10.x/settings`.
- github.com/vercel/next.js/issues/82945.
- nextjs.org/docs: `app/guides/self-hosting`, `app/guides/data-security` y `app/api-reference/config/next-config-js/output`.
- hub.docker.com: API de etiquetas de `docker/dockerfile`.
- docs.github.com: «Dependabot options reference».
- Sondeo propio de los endpoints `audits/quick`, `audits` y `advisories/bulk` de `registry.npmjs.org`, con un manifiesto ficticio.
