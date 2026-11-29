# ADR-015 — Cadena de herramientas: TypeScript 6.0.3 y pnpm 11 (pin por hash, antigüedad mínima automática, `deploy` con inyección)

| Campo | Valor |
|---|---|
| Estado | Proposed |
| Fecha | 2026-11-28 |
| Decisores | Responsable humano · architect |
| Relacionado | SPEC §13 OD-067, OD-050, OD-094 (b), OD-095 (a), OD-096 (a), OD-097 (c); ARCHITECTURE §9; ADR-001, ADR-009, ADR-010, ADR-011 (lo precisa sin editarlo), ADR-012; TECHNICAL_DEBT TD-006, TD-017, TD-019, TD-026, TD-046, TD-140, TD-147, TD-159, TD-160; TASK-040 (`docs/reports/TASK-040-plan.md`), TASK-051, TASK-052 (ejecuta), TASK-054 |

## Contexto

- El repo usa pnpm 9.15.9 (2025-03-10), que ya no tiene soporte: las líneas 10.x y 11.x lo tienen hasta el 2027-04-30 (`github.com/pnpm/pnpm/blob/main/SECURITY.md`, plan §2). El pin de `packageManager` no lleva hash (TD-017), el endpoint de `audit` de pnpm 9 está en retirada (TD-046) y la regla de las dos semanas para transitivas se aplica a mano con 14 `overrides` (OD-067, TD-140).
- TypeScript está en 5.9.3 (TD-006). `typescript-eslint` 8.x pide `typescript >=4.8.4 <6.1.0` (8.72.0, del 2026-10-19, y 8.74.0, del 2026-11-23, consultado en el registro el 2026-11-28). TypeScript 7.0.2 (2026-07-08) es el compilador nativo y no trae API programática.
- El humano decidió el 2026-11-23: pnpm 11.x y TypeScript 6.0.3 (OD-096 a); el modo de `pnpm deploy` lo decide el spike S6 con un criterio cerrado (OD-097 c); la ejecución va en TASK-052 (OD-094 b) y TD-019 y TD-035 pasan a TASK-054 (OD-095 a).
- Este ADR fija lo que dependía del spike: modo de `deploy`, mecanismo de TD-159, mecanismo del store sin escritura y ficheros de código que TypeScript 6 obliga a tocar.

## Decisión

### 1. TypeScript 6.0.3 y disparador de TypeScript 7

- `typescript` `6.0.3` (publicada el 2026-04-16) en el `package.json` raíz, con `typescript-eslint` `8.72.0` sin cambios.
- No hace falta tocar ningún `tsconfig*.json` ni usar `ignoreDeprecations`: con 6.0.3, `pnpm -r typecheck`, `pnpm -r lint`, el lint de la raíz, `format:check` y `next build --webpack` pasan sin cambios en el código (S7).
- `apps/web/src/css.d.ts` con `declare module "*.css";` (web-dev), por la decisión D1 del plan. S7 mostró que `tsc` 6.0.3 no marca `import "./globals.css"` aunque `noUncheckedSideEffectImports` esté en `true` (sí marca un módulo sin extensión, TS2882). La referencia de tsconfig documenta el caso CSS como error, así que la declaración explícita se mantiene: no depende de ese comportamiento ni de `next-env.d.ts`.
- **Disparador de TypeScript 7** (sin cambios respecto a OD-096): entra cuando `typescript-eslint` publique soporte no experimental de TS 7.1 y la 7.1 sea estable con ≥ 14 días. Estado a 2026-11-28: `latest` = 7.0.2, `beta` = 7.1.0-beta; `typescript-eslint` 8.74.0 sigue en `<6.1.0`. Lo revisa TASK-054.

### 2. pnpm 11.28.12 fijado por hash

- Versión: **11.28.12**, publicada el 2026-11-13T21:01:02Z (≥ 14 días desde el 2026-11-27T21:01Z; el 2026-11-28 lleva 14 días y unas 15 h; la 11.28.13 es del 2026-11-17 y la 11.29.0 del 2026-11-22, las dos con menos de 14 días). Pide Node ≥ 22.13; el repo fija 22.23.4.
- Cadena exacta, la misma en `packageManager`, en `corepack prepare` de `docker/worker.Dockerfile` y `docker/web.Dockerfile` y en `FETCH` del `Makefile`:

  ```
  pnpm@11.28.12+sha512.94833387e35d503e8ad1010417cdeb82c120e7e69bafdf0a9db0690515beae7159274571e692b96abc2a085d3566fec54381afd978f65f64a85362dfd7e108f7
  ```

  El hex es el `dist.integrity` del registro (`sha512-lIMzh+NdUD6K0QEEF83rgsEg5+abr98KnbBpBRW+rnFZJ0Vx5pK5arwqCF01Zv7FQ4Gv2Xj2X2SoU2Lf1+EI9w==`) y coincide con `shasum -a 512` del tarball descargado.
- Firma y procedencia (security, 2026-11-28): la firma de registro de npm es válida (`keyid` `SHA256:DhQ8wR5APBvFHLF/+Tc+AYvPOdTpcIDqOhxsBHRwC7U`). La attestation SLSA v1 dice que el paquete se construyó en `pnpm/pnpm`, workflow `release.yml`, `refs/tags/v11.28.12`. La cadena de sigstore no se verificó. El paso 0 del plan de migración repite estas comprobaciones.
- `engines.pnpm` = `11.28.12`.
- Por OD-096, si en el `/next-task` de TASK-052 hay una 11.x posterior publicada hace ≥ 14 días, se usa esa: devops recalcula el hash con el mismo método, security lo verifica y se repite S1 antes de aplicar nada.

### 3. Configuración de pnpm 11

`pnpm-workspace.yaml` (pnpm 11 ya no lee el campo `pnpm` de `package.json` ni los ajustes de pnpm en `.npmrc`):

```yaml
packages:
  - "apps/*"
  - "packages/*"

engineStrict: true
minimumReleaseAge: 20160
minimumReleaseAgeStrict: true
strictDepBuilds: true
allowBuilds:
  "@google/genai": false
  esbuild: false
  protobufjs: false
injectWorkspacePackages: true
dedupeInjectedDeps: true
verifyDepsBeforeRun: error
ignorePnpmfile: true

overrides:
  "langsmith@0.11.0>openai": "-"
  "langsmith@0.11.0>ws": "-"
```

Cambios fuera de ese fichero:

| Cambio | Dónde (hoy) | Motivo y evidencia |
|---|---|---|
| Campo `pnpm` (14 `overrides`) fuera de `package.json` | `package.json:21-38` | pnpm 11 no lo lee. Retirarlos no cambia ninguna versión (S2b) |
| `.npmrc` retirado (solo tenía `engine-strict=true`) | `.npmrc`; `docker/worker.Dockerfile:13`, `docker/web.Dockerfile:15`, `.dockerignore:6`, `LOCK_TAR` en `Makefile:23` (y su comentario en `:20`) | pnpm 11 ya no lo lee: `pnpm config get engineStrict` da `undefined` con el `.npmrc` actual y `true` con `engineStrict` en el workspace (R4) |
| `npm_config_store_dir` → `pnpm_config_store_dir` | `docker/worker.Dockerfile:7`, `docker/web.Dockerfile:9`, `DOCKER_NODE` en `Makefile:18`, `compose.yaml:108` | pnpm 11 ignora `npm_config_*`: con `npm_config_store_dir=/x`, `pnpm store path` da `/root/.local/share/pnpm/store/v11` (R4) |
| Caché de metadatos dentro del volumen del store: `pnpm_config_cache_dir=/pnpm-store/cache` | `DOCKER_NODE` (`Makefile:18`) y entorno del servicio `test` (`compose.yaml:104-110`) | La verificación de antigüedad sin red necesita los metadatos o el registro de verificación que escribe la fase 1 (S4) |
| `pnpm_config_frozen_store: "true"` en el servicio `test`; el volumen sigue montado `:ro` | `compose.yaml:104-112` | Mecanismo del store (§5). Como variable de entorno lo aplica cualquier orden de pnpm del servicio, no solo el `install` |
| Volumen de `make test` y clave de caché de CI con nombre nuevo | `PNPM_STORE_VOLUME` (`Makefile:10`), `compose.yaml:132-134`; `ci.yml:47-48`, `:72-73`, `:114-115` | El store pasa a v11 con índice SQLite; los nombres nuevos evitan mezclar stores y permiten volver atrás (viñeta 8 de TASK-052) |

Notas:
- `strictDepBuilds: true` es el valor por defecto de pnpm 11. Sin `--ignore-scripts`, el install falla con `ERR_PNPM_IGNORED_BUILDS` para `@google/genai@2.32.0`, `esbuild@0.18.20`, `esbuild@0.25.12`, `esbuild@0.28.2` y `protobufjs@7.6.6`, y no ejecuta ninguno. Con `allowBuilds` en `false` para los cinco, el install pasa y sigue sin ejecutar scripts. `--ignore-scripts` se mantiene en todos los comandos (S3).
- `dedupeInjectedDeps: true` ya es el valor por defecto («dependencies that are injected will be symlinked from the workspace whenever possible», pnpm.io/workspaces). Se escribe porque la evidencia de S6 depende de él (§4).
- `verifyDepsBeforeRun: error` (el valor por defecto es `install`). Con `install`, antes de cada `pnpm run`/`exec` pnpm lanza un install implícito sin `--ignore-scripts` ni `--ignore-pnpmfile`. Eso ejecutaría el pnpmfile y los scripts de ciclo de vida de los proyectos del workspace, sobre todo en el host. Ese install se dispara de verdad: tras un install con `--ignore-pnpmfile`, pnpm considera que «The list of pnpmfiles changed» (`scratchpad/task040-fix/out/vd-probe.txt`; el aviso de S7a, «The install that runs before scripts failed», es el mismo install implícito). **Lo que `error` garantiza es que no hay install implícito:** pnpm nunca instala antes de un `run`/`exec`. La detección de deriva es parcial y no es un control de seguridad (los installs `--frozen-lockfile` ya paran la deriva). Sondas: ciclo 1, `task040-fix/out/vd-probe*.txt`; security, `task040-sec1/out/vd.txt` y `vd2.txt`; las dos del 2026-11-28.
  - `error` solo, sin `ignorePnpmfile`: rompe todo `pnpm run` posterior a un install con `--ignore-pnpmfile`, incluidos el build de `web` y la fase 2.
  - `error` con `ignorePnpmfile: true`:
    - build de `web` tras el install filtrado de `docker/web.Dockerfile:22`: exit 0;
    - fase 2 con install completo y `pnpm -r typecheck`: 0;
    - manifiesto de un paquete del workspace cambiado tras el install: `ERR_PNPM_VERIFY_DEPS_BEFORE_RUN] The lockfile in /work does not satisfy project of id packages/core`.
  - Límites de la detección:
    - Deriva en el `package.json` raíz: falla un `pnpm run` del proyecto raíz (`ERR_PNPM_VERIFY_DEPS_BEFORE_RUN`), pero no `pnpm -r` ni `--filter`, que ejecutan sin aviso (`sec1/vd2.txt`: «C -r run exit=0»).
    - Sin install previo: pnpm sale por un error interno («Cannot read properties of undefined (reading 'length')», exit 1, `vd-probe-A.txt`), no por `ERR_PNPM_VERIFY_DEPS_BEFORE_RUN`. No crea `node_modules` ni ejecuta el pnpmfile ni scripts (`sec1/vd.txt`: «node_modules: no», «marks: none»). Se acepta como fail-closed.
  - La precedencia también importa: una variable de entorno `pnpm_config_*`/`PNPM_CONFIG_*` o un `--config.<clave>` pisan `pnpm-workspace.yaml` (`sec1/cfg.txt`: con `pnpm_config_*`, `verifyDeps=install`). Por eso existe el check de `scripts/ci/` de la nota de ajustes prohibidos.
- `ignorePnpmfile: true` hace falta para que `verifyDepsBeforeRun: error` sea coherente con los installs que llevan `--ignore-pnpmfile`. Además, hace que ninguna orden cargue un `.pnpmfile.*`, lleve o no el flag: con el canario `.pnpmfile.cjs` y sin el flag, `fetch`, `install`, `pnpm -r` y `deploy` dan `no-mark` (`task040-fix/out/c11-probe.txt`). El flag `--ignore-pnpmfile` de TD-033 (TASK-051) se mantiene como segunda barrera.
- `auditConfig.ignoreCves` pasa a `ignoreGhsas` en pnpm 11. El repo no usa ninguno de los dos.
- `--ignore-pnpmfile` (TD-033, TASK-051) también cubre `.pnpmfile.mjs`, que pnpm 11 prefiere a `.pnpmfile.cjs` (S11).
- **Ajustes prohibidos en el repo.** Lista única: la implementa el check de `scripts/ci/` del paso 9 del plan de migración, y la Verificación 2 prueba un caso negativo por regla.
  1. **Variables de entorno:** cualquier `pnpm_config_*`, comparado sin distinguir mayúsculas (pnpm también lee `PNPM_CONFIG_*`, `sec1/cfg.txt`), salvo `store_dir`, `cache_dir` y `frozen_store`.
  2. **Ajustes en `pnpm-workspace.yaml`:** `trustLockfile`, `forceLegacyDeploy` y `dangerouslyAllowAllBuilds`. El campo `pnpm` de `package.json` no debe existir (Verificación 2).
  3. **Opciones en órdenes:** `--config.` (cualquier clave), `--trust-lockfile`, `--no-ignore-pnpmfile`, `--minimum-release-age`, `--verify-deps-before-run`, `--legacy` en `deploy` y `--dangerously-allow-all-builds`.
  4. **`minimumReleaseAgeExclude`:** solo entradas `nombre@x.y.z` exactas (o `@scope/nombre@x.y.z`), sin `*`, sin rangos y sin el nombre solo. pnpm acepta patrones (`sec1/cfg.txt`), y un patrón quitaría la política a todas las versiones de un paquete.
  5. **`allowBuilds`:** solo valores `false`, salvo una excepción registrada en este ADR (o en uno que lo sustituya) con su motivo.
  6. **Obligatorios en `pnpm-workspace.yaml`:** `minimumReleaseAge: 20160`, `minimumReleaseAgeStrict: true`, `verifyDepsBeforeRun: error` e `ignorePnpmfile: true`.

  Ficheros revisados: `pnpm-workspace.yaml`, `package.json` raíz, `apps/*/package.json` y `packages/*/package.json` (campo `scripts`), `docker/**`, `Makefile`, `compose*.yaml`, `.github/workflows/**` y `scripts/**`. Las claves en kebab-case dentro de `pnpm-workspace.yaml` y las claves de pnpm en `.npmrc` no tienen efecto en pnpm 11 (`sec1/cfg.txt`), así que no hace falta escanearlas.

  El check es una red contra descuidos, no una frontera de seguridad: quien controla el repo puede saltárselo. Los saltos reales de la política los detecta la Verificación 8 (fase 2 con «Lockfile passes supply-chain policies» y la prueba negativa sin `cache/`). Cuando falla el deploy con lockfile compartido, pnpm sugiere `forceLegacyDeploy: true` (S5). Esa sugerencia no se sigue: el modo lo fija §4.

### 4. Modo de `pnpm deploy`: inyección (criterio de OD-097 c)

- **Resultado del criterio:** `injectWorkspacePackages: true`. En S6, con la inyección activada y sin reinstalar, `tsc`, `vitest` (`apps/worker`) y `next dev --webpack` ven la edición de `packages/core/src/s6-probe.ts`, tanto con una escritura en el sitio (mismo inode) como con un reemplazo atómico (inode nuevo). El motivo es `dedupeInjectedDeps`: el install del workspace sigue enlazando cada `@agentlab/*` por symlink al código fuente (8 de 8 enlaces y ninguna copia `@agentlab+*` en `node_modules/.pnpm`), igual que sin inyección.
- `deploy` sale del lockfile compartido. pnpm genera un lockfile propio del deploy y lo verifica contra la política de antigüedad («Lockfile at ../out/pnpm-lock.yaml passes supply-chain policies (70 entries)», S12). Sigue necesitando el registro: con `--offline` y `RUN --network=none` falla con `ERR_PNPM_NO_OFFLINE_META` (S12b).
- **Precisión de ADR-011 (sin editarlo):**
  - **Condición 1, intacta.** El `RUN pnpm install --frozen-lockfile --lockfile-only --ignore-scripts --offline` previo sigue siendo el primer `RUN` de cada stage de deploy, y sigue haciendo falta: sin él, el `deploy` sale con 0 con un especificador alterado en el lockfile y con uno alterado en un manifiesto (S5). Con él, los dos casos fallan con `ERR_PNPM_OUTDATED_LOCKFILE` en S5. En `docker build` (S12) solo se probó la deriva del manifiesto; la del lockfile queda para la viñeta 5 de Verificación. Con el lockfile alterado y sin un `pnpm fetch` previo de ese mismo lockfile, la comprobación también falla, pero con `ERR_PNPM_NO_OFFLINE_META`: el registro de verificación no coincide con el hash nuevo (S5). En pnpm 11 esa comprobación `--offline` usa el registro de verificación y los metadatos que deja `pnpm fetch` en el stage `deps`.
  - **Condición 2 (TD-026), pagable.** `pnpm --filter @agentlab/persistence deploy --ignore-scripts /out`, sin `--prod` y sin `npm pkg delete devDependencies`, deja en `.bin` solo `drizzle-kit` y `tsx`, y ninguna devDependency de la raíz (S5, S12). TASK-052 quita `npm pkg delete devDependencies` (`docker/worker.Dockerfile:29`). TD-026 se asigna a TASK-052.
  - Decisión 1 de ADR-011:
    - El stage `deps` copia `pnpm-lock.yaml` y `pnpm-workspace.yaml`, sin `.npmrc`, porque el fichero desaparece (§3).
    - «Ningún `deploy` usa `--offline`» se mantiene (S12b).
    - Ningún stage usa `--legacy` ni `forceLegacyDeploy` (§3, ajustes prohibidos).
  - Decisión 4 de ADR-011: la lista de inclusión de `.dockerignore` pierde `!.npmrc` (`.dockerignore:6`). El resto no cambia.
- Observación para el humano: desde pnpm 11.26.0, `deploy` ya no exige `injectWorkspacePackages` («`pnpm deploy` no longer requires `injectWorkspacePackages`», CHANGELOG de 11.28.12, sección 11.26.0). En S5, el modo por defecto sin inyección también funciona con red y da el mismo contenido de imagen que la inyección. La premisa de OD-097 (en pnpm 11, inyección o `--legacy`) estaba desfasada. El criterio decidido se aplica tal cual; ver «Alternativas consideradas».

### 5. Store de `make test` sin red y sin escritura persistente

- Fase 1 (`DOCKER_NODE`, con red): `pnpm fetch --ignore-scripts` con el store y la caché de metadatos en el volumen nuevo. `fetch` ya verifica el lockfile contra `minimumReleaseAge` (473 entradas) y deja un registro de verificación (`cache/lockfile-verified.jsonl`) asociado al hash del lockfile y a la política.
- Fase 2 (servicio `test`, red interna, volumen `:ro`): `pnpm install --offline --frozen-lockfile --ignore-scripts` con `pnpm_config_frozen_store=true` y `pnpm_config_cache_dir=/pnpm-store/cache`. `frozenStore` (añadido en pnpm 11.7.0) abre `index.db` con la URI `immutable=1` de SQLite y desactiva todas las escrituras en el store. Necesita Node ≥ 22.15; el repo usa 22.23.4.
- Condición de uso: **sin ejecuciones concurrentes** de `make test`/`make validate` sobre el mismo volumen. `immutable=1` supone que nadie escribe en `index.db` mientras está abierto, y la fase 1 de otra ejecución sí escribe. TASK-052 lo documenta en el `Makefile` y el README, o lo impone con `flock` sobre un fichero de bloqueo del host. El registro `lockfile-verified.jsonl` no añade un sujeto de confianza nuevo: lo escribe la misma fase 1 que escribe el store.
- Sin `--trust-lockfile`: la fase 2 aplica la política de antigüedad con el registro o con los metadatos de la fase 1 (S4).

### 6. `minimumReleaseAge: 20160` y excepciones (OD-067 automatizada)

- 20160 minutos = 14 días, aplicado a «all dependencies, including transitive ones» (pnpm.io/settings/dependency-resolution). `minimumReleaseAgeStrict: true` hace que la resolución falle en lugar de bajar de versión: `ERR_PNPM_NO_MATURE_MATCHING_VERSION … pnpm@11.29.0 was published at 2026-11-22T13:58:03.882Z, within the minimumReleaseAge cutoff` (S2c).
- Además, pnpm 11 vuelve a verificar contra la política las entradas que ya están en el lockfile (en `fetch`, en `install` y en el lockfile del `deploy`).
- Excepciones: van en `minimumReleaseAgeExclude` como `nombre@versión` exacta (S2d), cada una con su GHSA/CVE, URL y fecha, verificada por security y anotada en un ADR o en el plan de la tarea (ARCHITECTURE §9). **Lista vigente: ninguna.** El lockfile actual pasa la política entero, y `next` 16.4.2 (excepción de OD-042) ya tiene 44 días.

### 7. Retirada de `overrides` (TD-140)

- Se retiran los 14 `overrides` del campo `pnpm`. Con el lockfile existente, `pnpm install --lockfile-only` no cambia ninguna versión. El diff es el bloque `overrides:`, campos `libc:` en los binarios nativos y, después, `typescript` 6.0.3 y los cambios de §3 y §8 (S2b, S7, S8).
- Quedan dos `overrides`, nuevos y acotados a la versión del padre, que existen solo para TD-159: `"langsmith@0.11.0>openai": "-"` y `"langsmith@0.11.0>ws": "-"`. Su motivo es quitar los peers opcionales `openai` y `ws` que pnpm enlaza a `langsmith` porque esas versiones ya están en el grafo por `@agentlab/providers`.

### 8. TD-159 (mecanismo) y TD-160 (resultado)

- **TD-159, mecanismo: `overrides` con `-` acotados al padre (§7).** Con la inyección y sin override, `worker` y `migrate` llevan `openai@7.45.1`, `ws@8.22.1`, `google-auth-library@10.9.1` y `gaxios@7.3.1` (70 y 73 entradas en `.pnpm`). Con el override no lleva ninguno (46 y 49 entradas). El diff del lockfile es de 27 líneas y se limita a `langsmith`, `@langchain/core` y `@langchain/langgraph-checkpoint(-postgres)`. La imagen `web` construida con esta configuración tampoco los lleva (S12).
- **TD-160, resultado:** traza de carga con un hook `module.registerHooks` de `tsx src/cli/migrate.ts` sobre el árbol desplegado, sin red y sin base de datos. Se cargan 648 módulos, entre ellos los de `langsmith@0.11.0` (105 módulos, por `@langchain/core`). No se carga ningún módulo de `ws`, `google-auth-library`, `gaxios` ni `openai`, ni siquiera cuando están en el árbol (S9). Límite de la prueba: la ejecución se corta en `ECONNREFUSED`, así que no cubre imports dinámicos posteriores a la conexión. La traza con base de datos es la viñeta 6 de TASK-052.
- Con el override, `openai` deja de entrar en `persistence` y en las imágenes `runtime` y `migrate`. Esto apunta a que TD-147 queda pagada; TASK-052 lo comprueba (viñeta 6).

### 9. `audit` (TD-046)

- pnpm 11.28.12 consulta `${registry}-/npm/v1/security/advisories/bulk` (lo dice el código del paquete). `pnpm audit --audit-level=high` sale con 0 y «9 vulnerabilities found · Severity: 9 moderate», el mismo resultado que da pnpm 9.15.9 sobre el lockfile actual (S10). El `pnpm audit` del job `audit` no cambia y sigue siendo fail-closed (OD-050).
- Hueco: ni `pnpm audit` ni `minimumReleaseAge` cubren el propio pnpm de `packageManager`, que no está en el lockfile. TASK-052 añade al job `audit` una consulta a `advisories/bulk` para `pnpm@<versión de packageManager>`, que falla con cualquier aviso HIGH o CRITICAL y también si el registro no responde (OD-050). Referencia del 2026-11-28 (security, `scratchpad/task040-sec/out/`): `pnpm@11.28.12` → `[]`; `pnpm@9.15.9` → 25 avisos (12 HIGH, 13 moderate).

### 10. `drizzle-kit` (TD-019)

- Sin cambios. `latest` sigue siendo 0.31.11 (2026-09-21), que todavía depende de `@esbuild-kit/esm-loader`; la 1.0 está en `rc` (1.0.0-rc.6). Consultado en el registro npm el 2026-11-28. TD-019 sigue en TASK-054 (OD-095 a), con el disparador «`drizzle-kit` 1.0 estable sin `@esbuild-kit/*`».

### 11. Ficheros de código que TypeScript 6 obliga a tocar

- **Ninguno.** Con 6.0.3 no hay ningún error nuevo en `packages/*/src`, `apps/*/src` ni en los ficheros de configuración TypeScript (S7).
- El único fichero de código que entra es `apps/web/src/css.d.ts` (nuevo; rol: **web-dev**), y entra por D1, no porque `tsc` 6.0.3 lo exija. Ya está en el scope de TASK-052.

## Verificación previa (spike de TASK-040, 2026-11-28)

Entorno: `node:22.23.4-bookworm-slim@sha256:5ec23b7c622b00547753bc6ffd78085dd868a68aeb41c8e0a1418f033e13d96d` (Node v22.23.4, corepack 0.36.0), `--cap-drop ALL --security-opt no-new-privileges --rm`; Docker Engine 29.8.2. Copia filtrada del repo (`git ls-files -co --exclude-standard`, sin `.env*`) en el scratchpad, enviada por `stdin` como `HOST_TAR`. Store de pnpm 11 nuevo en el scratchpad. Red solo para el registro; S4, S6, S7 y S9 sin red. Ningún fichero del repo se tocó. Versiones: pnpm 11.28.12, TypeScript 6.0.3, `typescript-eslint` 8.72.0, `next` 16.4.2.

| Caso | Resultado |
|---|---|
| S1 | `corepack prepare` con el hash correcto: OK. `pnpm --version` sin red (`COREPACK_ENABLE_NETWORK=0`, `--network none`) → `11.28.12`. Hash alterado (último byte) con `COREPACK_HOME` vacío: `Mismatch hashes. Expected …08f8, got …08f7`, exit 1, y tampoco se instala nada. **Con `COREPACK_HOME` ya poblado, un hash alterado no se vuelve a comprobar** (exit 0) |
| S2 | Configuración migrada con los `overrides` en el workspace: lockfile idéntico al de pnpm 9 (0 líneas de diff) y «Lockfile passes supply-chain policies (473 entries)». Sin `overrides`: solo desaparece el bloque `overrides:` y aparecen campos `libc:`; ninguna versión cambia. `minimumReleaseAgeStrict` rechaza `pnpm@11.29.0` (6 días) con `ERR_PNPM_NO_MATURE_MATCHING_VERSION`; con `minimumReleaseAgeExclude: [pnpm@11.29.0]`, pasa. Esa exclusión es solo una prueba de sintaxis en un fixture del spike, no una excepción del repo |
| S3 | Sin `--ignore-scripts` y sin `allowBuilds`: `ERR_PNPM_IGNORED_BUILDS` (5 paquetes) y ningún script ejecutado. Con `allowBuilds` en `false`: exit 0. Con `--ignore-scripts`: exit 0 |
| S4 | Store `:ro` sin `frozenStore`: `unable to open database file` (SQLite). `--frozen-store` sin caché de metadatos: `ERR_PNPM_NO_OFFLINE_META` en la verificación de la política. Con `--trust-lockfile`: pasa, pero se salta la política (descartado). `frozenStore` con la caché en el volumen: «Lockfile passes supply-chain policies (verified …)», 319 paquetes y 0 ficheros modificados en el store, como root y como uid 1000 |
| S5 | Ver la tabla «Modos de `deploy`». Condición 1: lockfile alterado (tras un `fetch` de ese lockfile) y manifiesto alterado → `ERR_PNPM_OUTDATED_LOCKFILE`. Sin la comprobación, el `deploy` sale con 0 en los dos casos. Salida en `scratchpad/task040-spike/out/s5-deriva.txt` |
| S6 | Inyección: `tsc` (exit 2 → 0), `vitest` (1 → 0) y `next dev` (`{"v":1}` → `{"v":2}` → `{"v":3}`) ven la edición en el sitio y el reemplazo atómico, sin reinstalar. El control sin inyección da lo mismo |
| S7 | Sin red: `pnpm -r typecheck` 0 (0 `error TS`), `pnpm -r lint` 0, lint de la raíz 0, `format:check` 0, `pnpm --filter web build` (`next build --webpack`) 0. Sonda: un import de efecto de un módulo inexistente da TS2882; `./x.css` (exista o no) no da error |
| S8 | Override `-` acotado: sin peers en `worker`/`migrate` (46/49 entradas) y 27 líneas de diff. `autoInstallPeers: false` + `dedupePeerDependents: false`: también sin peers, pero cambia 17 snapshots ajenos (`eslint`, `vite`, `vitest`, `msw`, `typescript-eslint`, `openai`…); descartado |
| S9 | `migrate.ts` sin BD: 648 módulos; 105 de `langsmith@0.11.0`; 0 de `ws`, `google-auth-library`, `gaxios` y `openai` |
| S10 | `pnpm audit --audit-level=high`: exit 0, 9 moderate (pnpm 9.15.9: igual). Endpoint `advisories/bulk` |
| S11 | `.pnpmfile.cjs` y `.pnpmfile.mjs` canario: sin el flag, el marcador aparece en `fetch`, `install` y `deploy`; con `--ignore-pnpmfile`, no aparece en ninguno |
| S12 | `docker build` de `runtime`, `migrate` y `web` con la configuración de este ADR: exit 0. `runtime`: `.bin` = `pino tsx`; `migrate`: `drizzle-kit tsx`; ninguna de las dos tiene peers de TD-159, devDependencies de la raíz ni `pnpm`, `corepack`, `npm`, `npx` o `yarn`; uid 1000. `migrate` sin BD llega a `ECONNREFUSED`, y `runtime` sin entorno llega a `ENV_INVALID`. Un manifiesto alterado hace fallar el build con `ERR_PNPM_OUTDATED_LOCKFILE`. S12b: `deploy --offline` con `--network=none` → `ERR_PNPM_NO_OFFLINE_META` |

Modos de `deploy` (S5, S8; red solo para el registro):

| Modo | `.bin` de `worker` | `.bin` de `persistence` (sin `--prod`, sin `npm pkg delete`) | Entradas `.pnpm` w/p | Peers de TD-159 |
|---|---|---|---|---|
| `--legacy`, sin inyección | `pino tsx` | `drizzle-kit tsx` | 46/49 | ninguno |
| Por defecto, sin inyección (≥ 11.26.0) | `pino tsx` | `drizzle-kit tsx` | 70/73 | 4 |
| Inyección (*) | `pino tsx` | `drizzle-kit tsx` | 70/73 | 4 |
| **Inyección + override `-` (este ADR)** (*) | `pino tsx` | `drizzle-kit tsx` | 46/49 | ninguno |

(*) En S5, el deploy de `worker` con inyección falló con `ERR_PNPM_EXDEV` (`out/s5n-inject.txt`): el store estaba en un bind mount y el destino en otro sistema de ficheros, un artefacto del entorno del spike. El `persistence` del mismo caso salió bien. Los datos de `worker` de estas dos filas salen de S8, con `package-import-method=copy` (`out/s8-migA-*.txt`, `out/s8-m8o-*.txt`), y de S12, donde `docker build` deja el store y `/out` en el mismo sistema de ficheros. La viñeta 5 de Verificación lo repite.

En `--legacy` y en la variante elegida, las versiones de `.pnpm` coinciden una a una. Cambian el nombre de las entradas `file:` del workspace y el sufijo de peers de `drizzle-orm` en `worker` (`drizzle-orm@0.45.4_pg@8.23.1` en `--legacy`, `drizzle-orm@0.45.4_@types+pg@8.23.1_pg@8.23.1` en la variante elegida).

## Plan de migración (TASK-052)

Cada paso lo hace el rol indicado y se valida en contenedor. Las referencias son líneas de HEAD `ec38bfb` y pueden moverse tras TASK-051.

0. `/next-task`: el Orchestrator comprueba la última 11.x con ≥ 14 días. Si no es la 11.28.12, devops recalcula el hash (`dist.integrity` → hex y `shasum -a 512` del tarball) y se repite S1. En cualquier caso, security verifica el hash, la firma de registro, la attestation SLSA (repositorio `pnpm/pnpm`, `release.yml`, tag `v<versión>`) y la consulta `advisories/bulk` de esa versión (sin avisos).
1. devops, `package.json`: `packageManager` con la cadena de §2, `engines.pnpm` `11.28.12`, sin el campo `pnpm` y `typescript` `6.0.3`.
2. devops, `pnpm-workspace.yaml`: el bloque de §3.
3. devops, `.npmrc`: se borra, y se quitan sus referencias en `docker/worker.Dockerfile:13`, `docker/web.Dockerfile:15`, `.dockerignore:6` y `LOCK_TAR` (`Makefile:23`, comentario en `:20`).
4. devops, lockfile: `pnpm install --lockfile-only --ignore-scripts --ignore-pnpmfile` en contenedor con red. Diff esperado: §7 y §8 más `typescript` 6.0.3 y `injectWorkspacePackages: true` en `settings`. Security revisa la lista de transitivas que cambian; la esperada solo tiene `typescript` 5.9.3 → 6.0.3.
5. devops: `pnpm_config_store_dir` en `docker/worker.Dockerfile:7`, `docker/web.Dockerfile:9`, `Makefile:18` y `compose.yaml:108`. Cadena de corepack con hash en `docker/worker.Dockerfile:8`, `docker/web.Dockerfile:10` y `FETCH` (`Makefile:24`).
6. devops, store de `make test`: volumen nuevo (`PNPM_STORE_VOLUME`, `Makefile:10`; `compose.yaml:132-134`), `-e pnpm_config_cache_dir=/pnpm-store/cache` en `DOCKER_NODE`, y `pnpm_config_cache_dir` y `pnpm_config_frozen_store: "true"` en el entorno del servicio `test`, con el montaje `:ro` sin cambios.
7. devops, `migrate-deploy`: se quita `npm pkg delete devDependencies \ &&` (`docker/worker.Dockerfile:29`) y se corrige el comentario de `:23-25`. El `RUN` de la condición 1 se queda donde está. Los `deploy` no llevan `--legacy` ni `--offline`.
8. web-dev: `apps/web/src/css.d.ts` con `declare module "*.css";`.
9. devops, CI:
   - Prefijo nuevo en la clave de caché (`ci.yml:47-48`, `:72-73`, `:114-115`).
   - Un check en `scripts/ci/`, ejecutado en el job `lint`, que falla si:
     - la cadena de pnpm no coincide en `packageManager`, en los dos Dockerfiles y en el `Makefile`, si le falta el hash, o si `engines.pnpm` no es la misma versión;
     - se incumple cualquiera de las reglas 1 a 6 de «Ajustes prohibidos en el repo» (§3), en los ficheros que allí se enumeran. Las variables `pnpm_config_*` se comparan sin distinguir mayúsculas contra la lista de permitidas.
   - El check es una red contra descuidos, no una frontera (§3); la Verificación 8 es la que detecta saltos reales de la política.
   - En el job `audit`, el `pnpm audit --audit-level=high` sigue igual y se añade la consulta a `advisories/bulk` para `pnpm@<versión de packageManager>` (§9), que falla con HIGH o CRITICAL y es fail-closed (OD-050).
10. Verificación (abajo), y cierre: architect actualiza ARCHITECTURE §9. Docs-keeper actualiza el README y la deuda. El README debe decir:
    - en el host, pnpm solo se usa por el shim de corepack (`corepack enable`), nunca con un pnpm global; `make setup` lo comprueba;
    - al cambiar entre pnpm 9 y 11 hay que reinstalar `node_modules`;
    - `make test` y `make validate` no se ejecutan en paralelo (§5).

## Vuelta atrás

- Se revierte el commit de TASK-052. El lockfile vuelve al de pnpm 9 (el formato `lockfileVersion: '9.0'` no cambia), y `packageManager` vuelve a `pnpm@9.15.9`.
- El volumen del store y la caché de CI tienen nombres nuevos, así que los de pnpm 9 (`agentlab-pnpm-store`, `pnpm-store-<os>-…`) siguen intactos y sirven en cuanto se revierte. Borrar el volumen viejo lo decide el humano después de aceptar TASK-052.
- Las imágenes se reconstruyen desde el commit revertido. No hay estado persistente de la aplicación que dependa de pnpm ni de TypeScript.

## Alternativas consideradas

| Alternativa | Por qué se descarta |
|---|---|
| `deploy --legacy` | El criterio cerrado de OD-097 (c) elige la inyección porque S6 se cumple. Además, `--legacy` vuelve a resolver contra el registro. Según pnpm.io/cli/deploy, la preferencia por las versiones del lockfile llega en 12.4.1. En S5 las versiones coincidieron, pero 11.x no lo garantiza |
| `deploy` por defecto sin `injectWorkspacePackages` (posible desde 11.26.0) | El criterio de OD-097 no lo contempla, y su contenido de imagen en S5 es el mismo que con la inyección. Si el humano lo prefiere, el cambio es quitar `injectWorkspacePackages` y `dedupeInjectedDeps` de §3, sin más efectos en S5, S8 ni S12; habría que decidirlo como OD aparte |
| TD-159 con `autoInstallPeers: false` + `dedupePeerDependents: false` | Es global: cambia 17 snapshots ajenos y deja de instalar peers obligatorios que no estén declarados (S8) |
| TD-159 con `packageExtensions` o `.pnpmfile.cjs` | Según pnpm.io/settings/dependency-resolution, `packageExtensions` extiende `dependencies`, `optionalDependencies`, `peerDependencies` y `peerDependenciesMeta`, pero no quita entradas (no se probó en el spike). `.pnpmfile.cjs` contradice TD-033 (D9 del plan) |
| `verifyDepsBeforeRun: install` (por defecto) o `false` | `install` lanza un install implícito sin `--ignore-scripts` ni `--ignore-pnpmfile` antes de cada `pnpm run` (§3). `false` deja correr scripts sobre un `node_modules` desfasado sin avisar. `error` falla en cerrado y no instala nada (sonda del ciclo 1) |
| Store de la fase 2 con `--trust-lockfile` | La fase 2 se saltaría la política de antigüedad (S4) |
| Store de la fase 2 copiado a un `tmpfs` | No hace falta: `frozenStore` cumple la viñeta 8 sin copiar unos 675 MB por ejecución |
| `deploy --offline` con `RUN --network=none` | Falla con `ERR_PNPM_NO_OFFLINE_META` (S12b). Haría falta `--trust-lockfile`, que se salta la política |
| pnpm 10.34.9 o 12.x; TypeScript 7.0.2 o 5.9.3 | Descartados en OD-096 (plan §3, D1 y D2) |

## Consecuencias

- Positivas:
  - pnpm vuelve a tener soporte (hasta el 2027-04-30) y queda fijado por hash.
  - Avisos de pnpm (security, consulta `advisories/bulk` del 2026-11-28, `scratchpad/task040-sec/out/ghsa-pnpm9.json`): **pnpm 9.15.9 está en 25 avisos (12 HIGH, 13 moderate); 11.28.12, en ninguno.**
    - Aplicables al uso del repo con 9.15.9:
      - GHSA-hwx4-2j3j-g496 (HIGH; alias de una transitiva con path traversal, symlink fuera de `node_modules`; `<10.34.0`).
      - GHSA-vq4v-j7r6-jq4m (HIGH; el `name` del manifiesto de un tarball escapa de `node_modules`; `<10.34.5`). Este y el anterior escriben fuera de `node_modules` incluso con `--ignore-scripts`; destinos como `.githooks/` o `.claude/hooks/`.
      - GHSA-7vhp-vf5g-r2fw (HIGH; salto de la integridad del lockfile con dependencias dinámicas remotas; `<10.26.0`).
      - GHSA-q6j5-fjx5-2mc3 y GHSA-54hh-g5mx-jqcp (moderate; salto de la comprobación de integridad; `<10.34.1` y `<10.34.0`).
      - GHSA-c59q-g84q-2gj5 (HIGH; path traversal en el linker del virtual store con un lockfile manipulado; `<10.34.5`).
    - No alcanzables aquí:
      - GHSA-qrv3-253h-g69c: hace falta `configDependencies`, y el repo no lo usa.
      - GHSA-fr4h-3cph-29xv: solo afecta a `node-linker=hoisted`, y el repo usa el valor por defecto, `isolated`.
      - GHSA-xcpc-8h2w-3j85 (`adm-zip <0.6.0`): el `pnpm.cjs` de la 9.15.9 lleva `adm-zip@0.5.16`, pero solo lo usa `pnpm env`, que el repo no usa; el paquete 11.28.12 no lleva `adm-zip`.
    - Exposición actual: MEDIUM y condicionada a un paquete malicioso o a un lockfile manipulado; en el host, solo si alguien hace `pnpm install` allí. Recomendación de security hasta TASK-052: ninguna tarea cambia `pnpm-lock.yaml`, y el humano no hace `pnpm install` en el host sobre ramas que toquen el lockfile, los manifiestos, `.npmrc` o parches.
  - La antigüedad mínima la aplica pnpm a todas las transitivas y vuelve a comprobar el lockfile en cada install, fetch y deploy (OD-067 automatizada). Desaparecen 14 `overrides`.
  - `migrate` sin `npm pkg delete` (TD-026). `worker` y `migrate` sin `openai`, `ws`, `google-auth-library` ni `gaxios` (TD-159; probablemente también TD-147).
  - La fase 2 de `make test` aplica la política sin red y sin escribir en el store.
- Negativas y riesgos:
  - Corepack no vuelve a comprobar el hash de un pnpm que ya está en `COREPACK_HOME` (S1). Hoy no afecta: las imágenes, la fase 1 y la CI parten de un `COREPACK_HOME` vacío. Ningún cambio futuro debe persistir `COREPACK_HOME` entre ejecuciones sin volver a verificarlo. En el host, el `COREPACK_HOME` del usuario sí persiste, y un pnpm global ignoraría el pin. Por eso, en el host pnpm solo se usa por el shim de corepack (README y `make setup`, TASK-052).
  - `dedupeInjectedDeps` enlaza los paquetes del workspace «whenever possible». Si un paquete del workspace declara peers que se resuelven distinto según el consumidor, pnpm vuelve a crear copias inyectadas, y `tsc`, `vitest` o `next dev` verían código viejo (R2 del plan). La comprobación «8/8 enlaces por symlink y 0 copias `@agentlab+*` en `node_modules/.pnpm`» de S6 se repite cada vez que entre un paquete del workspace con `peerDependencies` (deuda propuesta en el informe de TASK-040).
  - Los `overrides` de TD-159 están acotados a `langsmith@0.11.0`. Cuando `@langchain/core` traiga otra versión de `langsmith`, dejarán de aplicarse sin avisar. La red de seguridad es la comprobación de la viñeta 6 de TASK-052, que hay que repetir en esa subida (deuda propuesta en el informe de TASK-040).
  - El `deploy` sigue necesitando el registro con el contexto copiado (igual que en ADR-011).
  - `minimumReleaseAgeStrict` hace fallar cualquier subida a una versión con menos de 14 días mientras no tenga excepción. Es lo que se busca.
  - pnpm 11 pierde el soporte el 2027-04-30 (TASK-054, antes del 2027-03-31).
  - `verifyDepsBeforeRun: error` y la precedencia de la configuración dependen del comportamiento de esta versión de pnpm. En cada subida de pnpm (TASK-054 y siguientes) se repiten las sondas de §3 y la de precedencia (variable de entorno o `--config.` por encima de `pnpm-workspace.yaml`, `sec1/cfg.txt`). Esto incluye los casos sin install previo y con deriva en un paquete del workspace.

## Verificación

1. Pin (TASK-052 v1):
   - `packageManager`, los dos `corepack prepare` y `FETCH` llevan la misma cadena con `+sha512.<128 hex>`, y `engines.pnpm` es la misma versión.
   - El check de `scripts/ci/` falla si no coinciden o falta el hash.
   - Con un hash alterado y `COREPACK_HOME` vacío, corepack falla con `Mismatch hashes` (prueba en una copia).
2. Configuración (TASK-052 v2):
   - `pnpm config get engineStrict` → `true`, `pnpm config get verifyDepsBeforeRun` → `error`, `pnpm config get ignorePnpmfile` → `true`.
   - `git grep -n npm_config_ -- ':!docs'` vacío; sin campo `pnpm` en `package.json`; sin `.npmrc` ni sus referencias.
   - El check de `scripts/ci/` falla en una copia, con un caso negativo por regla de §3:
     - regla 1: `PNPM_CONFIG_TRUST_LOCKFILE` (mayúsculas) y `pnpm_config_minimum_release_age` en `compose.yaml` o en un Dockerfile;
     - regla 2: `trustLockfile`, `forceLegacyDeploy` y `dangerouslyAllowAllBuilds` en `pnpm-workspace.yaml`;
     - regla 3: `--config.trust-lockfile=true`, `--trust-lockfile`, `--no-ignore-pnpmfile`, `--minimum-release-age=0`, `--verify-deps-before-run=install`, `deploy --legacy` y `--dangerously-allow-all-builds`, cada uno en un fichero de los revisados (incluidos `scripts/**` y el campo `scripts` de un `packages/*/package.json`);
     - regla 4: `minimumReleaseAgeExclude` con `next`, con `@types/*` y con `next@^16`;
     - regla 5: `allowBuilds` con `esbuild: true` sin excepción registrada;
     - regla 6: falta cada uno de los cuatro obligatorios.
   - `verifyDepsBeforeRun: error`:
     - sin install previo, `pnpm -r typecheck` sale con exit ≠ 0 y no se crea `node_modules`;
     - con el manifiesto de un paquete del workspace cambiado tras el install, falla con `ERR_PNPM_VERIFY_DEPS_BEFORE_RUN`.
3. Lockfile (TASK-052 v3):
   - `pnpm install --frozen-lockfile --ignore-scripts --ignore-pnpmfile` en verde con «Lockfile passes supply-chain policies».
   - Una dependencia con menos de 14 días falla con `ERR_PNPM_NO_MATURE_MATCHING_VERSION` (prueba en una copia).
   - Security revisa y cita la lista de transitivas que cambian, todas con ≥ 14 días según el registro.
4. `pnpm -r typecheck`, `pnpm -r lint`, lint de la raíz, `format:check` y `next build --webpack` en verde en contenedor, con `typescript` 6.0.3 (TASK-052 v4).
5. Deploy y condición 1 (TASK-052 v5):
   - Con un especificador alterado en un manifiesto y con otro en el lockfile, el build de `runtime` y el de `migrate` fallan con `ERR_PNPM_OUTDATED_LOCKFILE`. En `docker build` la deriva del lockfile no se probó en el spike; aquí es obligatoria.
   - `ls /app/node_modules/.bin` de `migrate` = `drizzle-kit tsx` sin `npm pkg delete`; el de `runtime` = `pino tsx`, con una salida limpia del deploy de `worker` con inyección (en S5 falló por `ERR_PNPM_EXDEV`, un artefacto del entorno).
6. S6 repetido en el repo migrado: `tsc`, `vitest` y `next dev` ven una edición de `packages/core/src` sin reinstalar; 8/8 enlaces `@agentlab/*` por symlink y 0 copias `@agentlab+*` en `node_modules/.pnpm`.
7. TD-159, TD-160 y TD-147 (TASK-052 v6):
   - `find /app/node_modules/.pnpm -maxdepth 1 \( -name 'openai@*' -o -name 'ws@*' -o -name 'google-auth-library@*' -o -name 'gaxios@*' \)` vacío en `migrate` y `runtime`.
   - La traza de `tsx src/cli/migrate.ts` con BD no carga módulos de `ws` ni de `google-auth-library`.
   - TD-147: `openai` no aparece en los snapshots de `persistence` del lockfile ni en `runtime`/`migrate`. Si se cumple, queda pagada.
8. Fase 2 de `make test` (TASK-052 v8):
   - Volumen `:ro`, sin red, con `pnpm_config_frozen_store`, `pnpm_config_cache_dir` y sin `--trust-lockfile`.
   - La salida muestra «Lockfile passes supply-chain policies» y ningún fichero del volumen cambia de fecha.
   - Prueba negativa en una copia: con el volumen sin `cache/`, la fase 2 falla con `ERR_PNPM_NO_OFFLINE_META` (S4).
9. `audit` (TASK-052 v7): el job, con pnpm 11.28.12, está en verde y es fail-closed. Incluye la consulta `advisories/bulk` de `pnpm@<versión de packageManager>`, que falla con HIGH o CRITICAL.
10. Integración (TASK-052 v9):
    - `make test`, `make validate`, `docker compose up --build` (`migrate` sale con 0, `worker` arranca, `/api/health` da 200) y la CI en verde.
    - Las evidencias de las viñetas 1 a 4 de TASK-051 se repiten con pnpm 11: tests y `src/testing` fuera de las imágenes, sin `tsconfig` en `runtime`/`migrate`, el canario de `.npmrc`/`.pnpmfile.*`, y `sharp`/`@img` fuera de `web`.
