# TASK-040 — Informe de cierre

| Campo | Valor |
|---|---|
| Tarea | TASK-040 · ADR de herramientas: TypeScript 6/7 y pnpm con mantenimiento (`docs/TASKS.md`, bloque TASK-040) |
| Hito | Transversal |
| Owner | architect (cierre: docs-keeper) |
| Fecha | 2026-11-28 (campo `Fecha:` del encargo del Orchestrator) |
| Estado final | DONE. ADR-015 `Proposed` (`docs/adr/ADR-015-cadena-de-herramientas-ts6-pnpm11.md`), pendiente de aceptación humana |
| Ciclos | Verificación 0, 1 y 2. Ciclos de corrección usados: 2 de 3 |
| Veredictos | TEST PASS ×3 · REVIEW APPROVED ×3 · SECURITY APPROVED ×3 |
| Plan | `docs/reports/TASK-040-plan.md` (aprobado el 2026-11-23) |

Contenido: 1 decisiones humanas · 2 PLAN (por referencia) · 3 IMPLEMENTATION (ciclos 0, 1 y 2) · 4 TEST (ciclos 0, 1 y 2) · 5 REVIEW (ciclos 0, 1 y 2) · 6 SECURITY (ciclos 0, 1 y 2) · 7 deuda · 8 notas del cierre · Anexo A (evidencia del spike archivada).

---

## 1. Decisiones humanas

- **2026-11-23, plan aprobado** (SPEC §13): OD-094 (b) partición en cinco tareas y mover el bloque; OD-095 (a) TD-037 pasa a TASK-034 (la pagan TASK-034 y TASK-051 a TASK-054, según el plan); OD-096 (a) pnpm 11 y TypeScript 6.0.3; OD-097 (c) el modo de `pnpm deploy` lo decide el spike.
- **2026-11-28, restricción temporal** (hasta TASK-052 DONE): ninguna tarea cambia `pnpm-lock.yaml`, y el humano no ejecuta `pnpm install` en el host sobre ramas que toquen el lockfile, manifiestos, `.npmrc` o parches. Motivo: SECURITY de TASK-040 (pnpm 9.15.9 en 25 avisos, 12 HIGH).
- **2026-11-28, corrección del ciclo 0**: ciclo de corrección 1/3 sobre los 4 MEDIUM de SECURITY y los 5 MINOR del REVIEW, solo en ADR-015 y el plan.
- **2026-11-28, TD nuevas**: las nueve deudas LOW de la sección 7.2 se aprueban por el humano el 2026-11-28.
- **Pendiente**: aceptar ADR-015 (`Proposed` → `Accepted`). No se ha cambiado. TASK-052 exige ADR-015 `Accepted`.
- **Sin entrada humana registrada para el ciclo 2**: el registro de `TASKS.md` solo recoge la decisión del ciclo 1. El ciclo 2 corrige los LOW de SECURITY del ciclo 1 y las observaciones del REVIEW del ciclo 1. Se deja constancia por si el humano quiere revisarlo.

## 2. PLAN (por referencia)

Referencia completa: `docs/reports/TASK-040-plan.md` (aprobado el 2026-11-23, registrado en SPEC §13). Resumen de decisiones fijadas:

- **D1** TypeScript 6.0.3 (TS 7 entra cuando typescript-eslint publique soporte no experimental de TS 7.1). Declaración `*.css` en `apps/web/src/css.d.ts`.
- **D2** pnpm 11.x por hash, en `packageManager`, `corepack prepare` y `FETCH`. Descartados 10.34.9 y 12.x.
- **D3** Antigüedad automática con `minimumReleaseAge: 20160` y `minimumReleaseAgeStrict`. Se retiran los 14 `overrides` (TD-140).
- **D4** Modo de `deploy` por OD-097 (c). El spike dio inyección (`injectWorkspacePackages`), así que TD-026 va a TASK-052.
- **D5-D8** TD-025, TD-031, TD-036 y TD-048/TD-151 con sus pagos en TASK-051.
- **D9** TD-159 con `overrides` `-` acotados a `langsmith@0.11.0>openai` y equivalentes.
- **D10** Sin capas nuevas; el pin de pnpm se comprueba en `scripts/ci/`.

Desviaciones documentadas por el architect (plan §5, anotación del 2026-11-28): `deploy` funciona sin inyección desde pnpm 11.26.0 (posible OD aparte); se usa 11.28.12 en lugar de 11.28.11; no hizo falta el plan B del `tmpfs` en S4; `apps/web/src/css.d.ts` se mantiene por D1 aunque TS 6.0.3 no lo exige.

## 3. IMPLEMENTATION

### 3.1 Ciclo 0 (íntegro)

Fuente: `task040-impl-c0-verbatim.md` (scratchpad).

## IMPLEMENTATION — TASK-040 (architect, ciclo 0) — texto íntegro del informe
Fecha: 2026-11-28

**Resultado:** el spike S1-S12 terminó y ADR-015 está escrito en estado `Proposed`. El criterio de OD-097 (c) se cumple, así que el modo de `deploy` es la inyección y TD-026 va a TASK-052. TypeScript 6.0.3 no obliga a tocar ningún fichero de código. No quedan contenedores ni imágenes del spike y no he tocado nada fuera del scope.

### Hecho
- Spike S1-S12 en `node:22.23.4-bookworm-slim@sha256:5ec23b7c…` (Node v22.23.4, corepack 0.36.0, Docker 29.8.2) con `--cap-drop ALL --security-opt no-new-privileges --rm`. Copia filtrada del repo (`git ls-files -co --exclude-standard`, sin `.env*`) por stdin como HOST_TAR. Store de pnpm 11 nuevo en el scratchpad; ningún volumen `agentlab_*`. Red solo para el registro; S4, S6, S7, S9 e inspección de imágenes con `--network none`.
- ADR-015 `Proposed` con todo lo de la viñeta 2.
- pnpm 11.28.12 (publicada 2026-11-13T21:01:02Z). 11.28.13 y 11.29.0 con < 14 días. Hash: `pnpm@11.28.12+sha512.94833387e35d503e8ad1010417cdeb82c120e7e69bafdf0a9db0690515beae7159274571e692b96abc2a085d3566fec54381afd978f65f64a85362dfd7e108f7` (dist.integrity en hex = shasum -a 512 del tarball, no ejecutado en el host).

### Ficheros
- Creado: `docs/adr/ADR-015-cadena-de-herramientas-ts6-pnpm11.md`.
- Modificados: `docs/adr/ADR-000-indice-y-plantilla.md:27`; `docs/ARCHITECTURE.md:280-281`; `docs/reports/TASK-040-plan.md:182-188` (desviaciones). SPEC sin tocar.

### Comandos y salida por caso
Envoltorio: `tar -C <copia> -cf - . | docker run -i <flags> <imagen> bash -c 'corepack enable; tar -xf - -C /work; cd /work; <orden>'`. Scripts en `scratchpad/task040-tools/`.
- S1 `corepack prepare pnpm@11.28.12+sha512.<hex> --activate`, `pnpm --version` sin red:
  ```
  11.28.12 / exit=0
  hash alterado (COREPACK_HOME vacío): Error: Mismatch hashes. Expected …08f8, got …08f7 / exit=1
  hash alterado con COREPACK_HOME ya poblado, sin red: 11.28.12 / exit=0   ← corepack no vuelve a verificar lo cacheado
  ```
- S2 `pnpm install --lockfile-only --ignore-scripts --ignore-pnpmfile`:
  ```
  overrides movidos al workspace: ✓ Lockfile passes supply-chain policies (473 entries); diff = 0 líneas
  overrides retirados: diff = bloque overrides: + campos libc:; ninguna versión cambia
  [ERR_PNPM_NO_MATURE_MATCHING_VERSION] pnpm@11.29.0 was published at 2026-11-22T13:58:03.882Z, within the minimumReleaseAge cutoff (2026-11-14T09:50:26.068Z)
  con minimumReleaseAgeExclude: [pnpm@11.29.0] → Done, exit=0
  ```
- S3 install sin `--ignore-scripts`:
  ```
  [ERR_PNPM_IGNORED_BUILDS] Ignored build scripts: @google/genai@2.32.0, esbuild@0.18.20, esbuild@0.25.12, esbuild@0.28.2, protobufjs@7.6.6
  ```
  Con `allowBuilds` en `false` para los cinco, o con `--ignore-scripts`: exit 0. Ningún script ejecutado.
- S4 `pnpm install --offline --frozen-lockfile --ignore-scripts` con store `:ro`:
  ```
  sin frozenStore: pnpm: unable to open database file
  --frozen-store, sin caché: ✗ Lockfile failed supply-chain policy check / ERR_PNPM_NO_OFFLINE_META
  --trust-lockfile: exit 0 (se salta la política → descartado)
  pnpm_config_frozen_store=true + pnpm_config_cache_dir en el volumen: ✓ Lockfile passes supply-chain policies (verified …); resolved 319, reused 319; ficheros modificados en el store: 0 (root y uid 1000)
  ```
- S5 `pnpm --filter worker deploy --prod` y `pnpm --filter @agentlab/persistence deploy`:
  ```
  legacy:        .bin pino tsx | drizzle-kit tsx | 46/49 entradas | sin peers
  por defecto:   .bin pino tsx | drizzle-kit tsx | 70/73 | gaxios google-auth-library openai ws
  inyección:     igual que por defecto; + override "-": 46/49, sin peers
  deriva (manifiesto y lockfile): cond1_check=1 ERR_PNPM_OUTDATED_LOCKFILE; deploy sin la comprobación: exit=0 (no la detecta)
  ```
  (Corrección del ciclo 1: el deploy de `worker` con inyección falló con ERR_PNPM_EXDEV en S5; el dato de worker sale de S8 y S12.)
- S6 con inyección, sin reinstalar:
  ```
  worker -> core: ../../../../packages/core (symlink; 8/8 enlaces, 0 copias @agentlab+ en .pnpm)
  antes:          tsc=2 TS2322 · vitest=1 · next dev {"v":1}
  edición in situ: tsc=0 · vitest=0 · next dev {"v":2}
  reemplazo atómico (inode nuevo): next dev {"v":3}
  ```
  Control sin inyección: igual.
- S7 sin red, TS 6.0.3:
  ```
  typecheck=0 (0 error TS) · lint=0 · lint_root=0 · format_check=0 · next_build=0 (✓ Compiled successfully)
  sonda: TS2882 en './does-not-exist-module'; ningún error en './does-not-exist.css' ni en './app/globals.css'
  ```
- S8: override `"langsmith@0.11.0>openai|ws": "-"` → 27 líneas de diff, sin peers en worker/migrate. Variante `autoInstallPeers: false` + `dedupePeerDependents: false`: 115 líneas, 17 snapshots ajenos cambiados; descartada.
- S9 `node --import trace-hook.mjs --import tsx src/cli/migrate.ts`, sin BD ni red:
  ```
  connect ECONNREFUSED · modules loaded: 648 · ws/google-auth-library/gaxios/openai: 0 · langsmith: 105
  ```
- S10 `pnpm audit --audit-level=high`: `9 vulnerabilities found · Severity: 9 moderate`, exit 0 (igual con 9.15.9). Endpoint `…/-/npm/v1/security/advisories/bulk` (`pnpm.mjs:314575`).
- S11: canario `.pnpmfile.cjs`/`.mjs`: sin el flag `MARK` en fetch, install y deploy; con `--ignore-pnpmfile`, `no-mark` en los tres.
- S12 `docker build` de runtime, migrate y web: exit 0 en los tres.
  ```
  runtime .bin pino tsx · migrate .bin drizzle-kit tsx · peers [] · root devDeps [] · package managers [] · uid 1000
  migrate sin BD: ECONNREFUSED · runtime: ENV_INVALID
  deriva de manifiesto: ERR_PNPM_OUTDATED_LOCKFILE, build exit=1
  S12b deploy --offline + --network=none: ERR_PNPM_NO_OFFLINE_META
  ```

### Criterios cerrados
- Modo de deploy: inyección (`injectWorkspacePackages: true`, `dedupeInjectedDeps: true`); evidencia S6. ADR-011 precisado sin editarlo; condición 1 intacta y necesaria (S5, S12); condición 2 pagada.
- TD-026 → TASK-052. TD-159: overrides `-` acotados a `langsmith@0.11.0`. TD-160: migrate.ts no carga ws/google-auth-library/gaxios/openai (falta traza con BD: TASK-052 v6). Store: frozenStore + caché de metadatos en el volumen `:ro`, sin `--trust-lockfile`. Ficheros de código que TS 6 obliga a tocar: ninguno (solo `apps/web/src/css.d.ts` por D1).

### Desviaciones
- Desde pnpm 11.26.0 `deploy` funciona sin inyección; el criterio se aplicó igual (posible OD aparte si el humano lo prefiere).
- TS 6.0.3 no exige `css.d.ts`; se mantiene por D1. S4 sin plan B. 11.28.12 en vez de 11.28.11. S12b añadido.

### Bloqueos literales
1. Copiar `.env.example`: «BLOCKED by bash-guard: no se leen ficheros .env desde Claude Code (si .env es un patrón de búsqueda, escápalo: '\.env')». Spike sin `.env.example`.
2. `printf … > package.json` en el contenedor: «BLOCKED by bash-guard: escritura por shell en 'package.json' fuera del scope de la tarea. Usa Edit/Write dentro del scope o repórtalo.» Reformulado con Write en ruta absoluta del scratchpad.
3. `gh api /advisories/GHSA-…`: el mismo mensaje que el 1 (falso positivo). No repetido; datos de github.com/advisories con WebFetch; security los confirmó por fuente propia.

### Fuera de scope
- 7 avisos moderate de next 16.4.2 (≤16.4.4).
- TD-147 probablemente pagada en TASK-052.

### 3.2 Ciclos 1 y 2 (informe de implementación)

Fuente: `task040-impl-report.md` (scratchpad). El resumen del ciclo 0 que contiene ese fichero se omite porque duplica la sección 3.1.

## IMPLEMENTATION — TASK-040 ciclo 1 (architect) — 2026-11-28
- Corregidos en ADR-015 (y plan:26) M1-M4 de security, LOW (shim corepack :243/:199, concurrencia :111, firma/procedencia :36/:181), MINOR m1-m5 del reviewer y 3 NIT.
- M1 :227-237 (25 avisos, 12 HIGH; aplicables hwx4, vq4v, 7vhp, q6j5/54hh, c59q; no alcanzables qrv3, fr4h, xcpc). M2 :59-60 verifyDepsBeforeRun: error + ignorePnpmfile: true; :81, :88; Verificación 2 :257. M3 :91 ajustes prohibidos; paso 9 :194; Verificación 8 :274-276 (prueba negativa sin cache/). M4 :134, paso 9 :197, Verificación 9.
- m1 :173 (EXDEV, datos de S8/S12); m2 :98; m3 :244 + Verificación 6; m4 :101-104; m5 :252, :263, :272, :278. NIT :28, :175, :152. Nueva fila de Alternativas :217.
- Desviación: ignorePnpmfile: true añadido (sin él, verifyDepsBeforeRun: error rompe build de web y fase 2: «The list of pnpmfiles changed»). Sonda en task040-fix/out/ (vd-probe*.txt, c11-probe.txt: canario .pnpmfile.cjs → no-mark en fetch/install/run/deploy).
- Salidas archivadas en task040-spike/out/: s1, s3, s4, s5-deriva, s6, s7, s10, s11 (transcripción, no re-ejecutadas).
- Deuda nueva propuesta: copias inyectadas con peers distintos (LOW, primera tarea de M1 con peerDependencies o check CI); concurrencia make test/validate (LOW, TASK-052).
- Bloqueos: ninguno. Limpieza OK.

## IMPLEMENTATION — TASK-040 ciclo 2 (architect) — 2026-11-28
- Solo ADR-015. Sin sondas nuevas (evidencia: task040-fix/out/vd-probe*.txt, task040-sec1/out/cfg.txt, vd.txt, vd2.txt).
- LOW-1: lista única de prohibidos §3 :94-99 (reglas 1 env pnpm_config_* sin distinguir mayúsculas salvo store_dir/cache_dir/frozen_store; 2 workspace; 3 opciones --config., --trust-lockfile, --no-ignore-pnpmfile, --minimum-release-age, --verify-deps-before-run, --legacy en deploy, --dangerously-allow-all-builds; 4 minimumReleaseAgeExclude solo nombre@x.y.z; 5 allowBuilds solo false salvo excepción registrada; 6 obligatorios); ficheros :102 (incluye apps/*/package.json, packages/*/package.json, scripts/**; kebab y .npmrc sin efecto); alcance :104 (red contra descuidos; Verificación 8 detecta saltos reales); paso 9 :207-208; Verificación 2 :272-278 negativa por regla.
- LOW-2: :81 (garantía: sin install implícito; detección parcial), :87-90 límites (raíz con -r/--filter; error interno sin install previo; precedencia env/--config); Verificación 2 :280-281; Consecuencias :261 (re-probar en cada subida de pnpm, TASK-054).
- NIT fuente «The list of pnpmfiles changed» :81.
- Desviaciones: regla 2 sin mención del campo pnpm (pnpm 11 no lo lee; :96 remite a Verificación 2); NIT del canario sin ignorePnpmfile no aplicado (fuera del packet).
- Bloqueos, deuda, OD: ninguno.

---

## 4. TEST

### 4.1 Ciclo 0
## TEST — TASK-040 (tester) — 2026-11-28 — Veredicto: PASS
(Resumen guardado por el Orchestrator.)

- Reproducción propia (task040-test/, copia sin .env*, tar -tf | grep -c '\.env' → 0):
  - S1 hash de ADR-015 → exit 0; hex alterado (…08f6) con COREPACK_HOME vacío → «Mismatch hashes», exit 1; sin red pnpm --version 11.28.12.
  - S7: config de ADR-015 aplicada en la copia; lockfile-only OK (476, typescript@6.0.3); fetch 319; offline frozen OK; tsc 6.0.3; pnpm -r typecheck exit 0, 0 error TS.
  - S6 mínimo: enlaces @agentlab por symlink, 0 copias en .pnpm. engineStrict true sin .npmrc.
  - git diff --stat: ARCHITECTURE 4 líneas, ADR-000 +1; ADR-011 sin tocar.
- DoD: 1 ✅ (ADR-015:130-145, cifras cotejadas con out/), 2 ✅ (:19-24, :26-37 hash :32, :39-80, :82-90, :98-102, :104-107, :109-113, :115-117, :119-121, :123-126, :158-172, :174-178, :207-218), 3 ✅ (ADR-000:27), 4 ✅ (ARCH:280-281, versiones intactas), 5 N/A, 6 ✅ (ADR-015:5 Proposed).
- Discrepancias LOW:
  1. ADR-015:152-153 S5 fila «Inyección»: worker .bin = pino tsx no respaldado por out/s5n-inject.txt (deploy_worker=1, ERR_PNPM_EXDEV, artefacto de entorno). Respaldado por S12 y por filas legacy/por defecto. Anotar o repetir en TASK-052 viñeta 5.
  2. s5-*.txt (offline) fallan con NO_OFFLINE_META; las válidas son s5n-*.
- Deuda LOW propuesta: S5 inyección+worker sin salida limpia → repetir en TASK-052 (viñeta 5 de Verificación).
- Bloqueo literal: «BLOCKED by bash-guard: no se leen ficheros .env desde Claude Code (si .env es un patrón de búsqueda, escápalo: '\.env')» con grep -v '^\.env' y find -name '.env*'; repetido con el patrón escapado que sugiere el hook.
- Limpieza: sin contenedores propios; 6 ajenos sin tocar; sin volúmenes agentlab_*, sin socket.

### 4.2 Ciclo 1
## TEST — TASK-040 ciclo 1 (tester) — 2026-11-28 — Veredicto: PASS
- Reproducción (task040-test1/, 304 ficheros, 0 .env): corepack con hash :32 → 11.28.12; §3 completo aplicado (verifyDepsBeforeRun: error, ignorePnpmfile: true, overrides, packageManager con hash, engines.pnpm, TS 6.0.3, sin campo pnpm ni .npmrc); lockfile-only 476; frozen install exit 0; config get → error/true/true.
- Sin red: typecheck exit 0, 0 error TS; next build --webpack exit 0.
- Negativa: zod de packages/core cambiado → ERR_PNPM_VERIFY_DEPS_BEFORE_RUN «does not satisfy project of id packages/core», exit 1 (falla cerrado). Nota: cambiar typescript en el package.json raíz NO falló con pnpm -r (no valida el proyecto raíz).
- DoD 1 ✅ (:145-162; out/ nuevos 15-29 líneas y respaldan la tabla), 2 ✅ (:5, :19-24, :26-38, :40-91 con :59-60, :93-105, :107-112, :114-118, :120-123, :125-129, :131-134, :136-138, :140-143, plan :177-201, vuelta atrás :203-207, Verificación :250-280), 3 ✅, 4 ✅, 5 N/A, 6 ✅.
- Discrepancia S5 resuelta (:173). Queda sin anotar que s5-*.txt offline fallan (no bloquea).
- Sin deuda nueva; bloqueos ninguno; limpieza OK.

### 4.3 Ciclo 2
## TEST — TASK-040 ciclo 2 (tester) — 2026-11-28 — Veredicto: PASS
- Relectura íntegra de ADR-015 (303 líneas), sin contenedor. DoD 1 ✅ (:158-175), 2a :19-24, 2b :26-38, 2c :40-104 (yaml :44-65, tabla :69-76), 2d :106-118 (cond. 1 :111), 2e :127-131, 2f :133-136, 2g :144-147, 2h :138-142, 2i :149-151, 2j :153-156, 2k plan :190-213, vuelta atrás :215-219, Verificación :263-302 (2 con negativas :272-281); 3 ✅; 4 ✅; 5 N/A; 6 ✅ (:5).
- Afirmaciones nuevas :81-104 respaldadas: vd-probe.txt:8,12,15; vd-probe-ignorepnpmfile.txt (B/C exit 0; :14 ERR_PNPM_VERIFY_DEPS_BEFORE_RUN); sec1/vd2.txt (raíz run exit 1; -r exit 0); vd-probe-A.txt:2,4 (error interno exit 1); sec1/vd.txt (node_modules no, marks none); sec1/cfg.txt (precedencia env; kebab/.npmrc sin efecto; matcher de minimumReleaseAgeExclude); c11-probe.txt:2-5.
- Reglas :95-100 coinciden con paso 9 :207 y Verificación :273-278.
- Discrepancias menores: sec1/vd.txt:3 exit=0 es de la tubería (el ADR cita bien vd-probe-A.txt); la evidencia citada vive en el scratchpad (efímero): archivarla con el informe de TASK-040.
- Deuda/bloqueos: ninguno.

---

## 5. REVIEW

### 5.1 Ciclo 0
## REVIEW — TASK-040 (reviewer) — 2026-11-28 — Veredicto: APPROVED
(Resumen guardado por el Orchestrator.)

Sin BLOCKER ni MAJOR. Comprobado en disco: hash 11.28.12 = ADR-015:32; fechas; TS 6.0.3 y peers de typescript-eslint <6.1.0; drizzle-kit 0.31.11 con @esbuild-kit; S8 27 líneas; S9 648/105/0; S12 sin npm pkg delete; referencias de línea de §3 correctas; ADR-011 sin tocar.

MINOR (recomienda corregir 1 y 2 antes de Accepted)
1. ADR-015:153 fila «Inyección» worker .bin pino tsx: s5n-inject.txt da deploy_worker=1 ERR_PNPM_EXDEV; anotar que el dato sale de S12/S8.
2. ADR-015:87 «los dos casos fallan… también en docker build (S12)»: en S12 solo el manifiesto (s12-drift.log:47); lockfile alterado solo en S5 sin salida guardada.
3. ADR-015:84, :193-205: dedupeInjectedDeps enlaza «whenever possible»; con peers distintos vuelven copias (R2). Añadir a Consecuencias.
4. ADR-015:86-89 «Precisión de ADR-011»: faltan Decisión 1 (deps sin .npmrc) y Decisión 4 (.dockerignore sin !.npmrc); prohibir forceLegacyDeploy (pnpm lo sugiere en su aviso).
5. ADR-015:207-218 Verificación: faltan TASK-052 v9 (repetir evidencias 1-4 de TASK-051), v6 TD-147, v3 transitivas revisadas por security, v1 engines.pnpm; Verificación 8 debería exigir fase 2 sin --trust-lockfile con «Lockfile passes supply-chain policies».

NIT: :28 (14 d 15 h, no 15); :156 también cambia sufijo de peers de drizzle-orm en worker; :135 marcar pnpm@11.29.0 como prueba de sintaxis; :73/:168 vs TASKS.md:628 compose.yaml:132-134 (aclarar en /next-task de TASK-052); :174-178 reinstalar node_modules en host al cambiar 9↔11 (README v10).

Puntos del Orchestrator: OD-097 c aplicado como D4; observación 11.26.0 sin reabrir; ADR-011 intacto; condición 2 pagada (correcto); minimumReleaseAgeExclude coherente; store coherente con TASK-052 v8; plan cubre v1-8 y 10, v9 en parte.

DoD: 1 ✅ (pero salidas de S1,S3,S4,S5-deriva,S6,S7,S10,S11 no están en out/: archivar el IMPLEMENTATION íntegro), 2 ✅, 3 ✅, 4 ✅, 5 N/A, 6 ✅.

Deuda LOW propuesta: overrides langsmith@0.11.0 se desactivan en silencio; copias inyectadas reaparecen con peers distintos (check de enlaces en CI o al primer paquete de M1 con peers); S5 inyección+worker sin salida limpia (TASK-052 v5).

Para security: corepack sin re-verificar en COREPACK_HOME del host; GHSA y pnpm 9.15.9; lockfile-verified.jsonl en volumen compartido; SQLite immutable=1 con fase 1 escribiendo a la vez; verifyDepsBeforeRun: install en host (:78); overrides «-»; allowBuilds false; minimumReleaseAge no cubre packageManager; deploy con registro; forceLegacyDeploy.
Bloqueos: ninguno.

### 5.2 Ciclo 1
## REVIEW — TASK-040 ciclo 1 (reviewer) — 2026-11-28 — Veredicto: APPROVED
Hallazgos verificados: m1 :173, m2 :98, m3 :244/:268, m4 :100-104, m5 :253/:263/:272/:275/:280; NIT :28, :175, :152, :200 (README reinstalar node_modules). NIT compose.yaml:132-134 queda para /next-task de TASK-052. Salidas out/ ≤30 líneas y respaldan la tabla.
Nuevos:
- MINOR :81, :86-87 — verifyDepsBeforeRun: error dice más que las sondas: (a) deriva del package.json raíz no falla con pnpm -r; (b) «sin install previo» falla por error interno («Cannot read properties of undefined (reading 'length')», vd-probe-A.txt), no por ERR_PNPM_VERIFY_DEPS_BEFORE_RUN. Acotar al objetivo (sin install implícito), anotar límites y añadir negativas en Verificación 2 (:257-259).
- MINOR :91, :192-196 — check de scripts/ci/ rodeable: kebab-case/--config./PNPM_CONFIG_* mayúsculas; minimumReleaseAgeExclude con comodines; allowBuilds true; lista de ficheros sin scripts/** ni package.json de apps/* y packages/*. Especificar comparación normalizada, entradas exactas, false en allowBuilds salvo excepción registrada, ampliar ficheros (TASK-052 paso 9; Verificación 2).
- NIT :81 citar fuente correcta del mensaje «The list of pnpmfiles changed» (vd-probe.txt, no S7).
- NIT :91 vs :194-196 unificar lista de prohibidos (--trust-lockfile, --legacy) y negativas en Verificación 2.
- NIT :88, :280 con ignorePnpmfile: true el canario no prueba el flag como segunda barrera; repetirlo sin ignorePnpmfile si se quiere.
- Obs: c11/ contiene zz-s6.test.ts (exit 2 en c11-probe; conclusión no-mark se mantiene).
Coherencia: TASK-052 ✅, ADR-011 condición 1 intacta, TASK-051 v3 sin contradicción, ignorePnpmfile no es sobrearquitectura.
Deuda LOW propuesta: normalización/cobertura del check (TASK-052) si no se corrige en ADR; límites de verifyDepsBeforeRun revisados en cada subida de pnpm (TASK-054).
Para security: cierre de M1-M4/LOW; vectores de rodeo; fallo interno como fail-closed; ignorePnpmfile en install del host.

### 5.3 Ciclo 2
## REVIEW — TASK-040 ciclo 2 (reviewer) — 2026-11-28 — Veredicto: APPROVED
Verificados con cita: MINOR verifyDepsBeforeRun (:81, :88, :89, :280, :281, :261); MINOR check (:95, :97, :98, :99, :102, :207, :272-278); NIT fuente (:81); NIT lista única (:94; --legacy y obligatorios con negativa en :275, :278).
Desviaciones aceptadas: campo pnpm fuera de la regla 2 (:96; TASK-052 v2 cubierta en :271); canario sin ignorePnpmfile retirado (S11 prueba el flag con 11.28.12; reglas 3 y 6).
NIT nuevos: :98-99 dónde lee el check las excepciones registradas (lista en el check o fichero de datos versionado, TASK-052); :98 admitir semver exacta con prerelease (p. ej. drizzle-kit@1.0.0-rc.6), sin rangos ni patrones.
Contradicciones: ninguna. Sobrearquitectura: ninguna. Deuda: ninguna nueva.
Para security: .npmrc con registry=/auth (pnpm 11 lo lee; cambiaría origen y fechas de minimumReleaseAge) ¿añadir regla?; confirmar lectura de cfg.txt (mayúsculas verifyDeps sigue error; minúsculas install); exit=0 de vd.txt es la tubería; archivar evidencia del scratchpad.

---

## 6. SECURITY

### 6.1 Ciclo 0
## SECURITY — TASK-040 — 2026-11-28 — Veredicto: APPROVED
(Resumen guardado por el Orchestrator.)

Evidencia propia (task040-sec/): fechas 11.28.12 2026-11-13T21:01:02.241Z, 11.28.13 2026-11-17, 11.29.0 2026-11-22, 9.15.9 2025-03-10; tarball sha512 == integrity; firma de registro válida; attestation SLSA v1 (pnpm/pnpm release.yml, refs/tags/v11.28.12; cadena sigstore no verificada). bulk pnpm@11.28.12 → []; pnpm@9.15.9 → 25 avisos (12 high, 13 moderate). next 16.4.2: 7 GHSA ≤16.4.4, fix 16.4.5; 16.4.6 latest (2026-11-09). TS/typescript-eslint/drizzle-kit/SECURITY.md/dockerfile 1.29.0 coinciden.

MEDIUM (corregir en ADR-015 antes de Accepted; no bloquean)
1. ADR-015:196 y plan:26: inventario de GHSA incompleto/errado. 9.15.9 en 25 avisos (12 HIGH). qrv3 no explotable (sin configDependencies), fr4h solo hoisted, xcpc solo pnpm env. Aplicables no citados: GHSA-hwx4, GHSA-vq4v (escritura/symlinks fuera de node_modules con --ignore-scripts; destinos .githooks/, .claude/hooks/), GHSA-7vhp, GHSA-q6j5/GHSA-54hh (salto de integridad del lockfile), GHSA-c59q (lockfile manipulado).
2. ADR-015:78 verifyDepsBeforeRun: install en el host → install implícito sin --ignore-scripts/--ignore-pnpmfile (pnpmfile y scripts del workspace). Corrección: verifyDepsBeforeRun: error en §3 y Verificación 2 lo comprueba; o riesgo residual escrito.
3. ADR-015:216 Verificación 8 no demuestra la política: exigir «Lockfile passes supply-chain policies» en fase 2; prueba negativa sin cache/ → ERR_PNPM_NO_OFFLINE_META; check de scripts/ci/ (paso 9, :171) que rechace trustLockfile, forceLegacyDeploy, dangerouslyAllowAllBuilds y pnpm_config_* salvo store_dir/cache_dir/frozen_store.
4. ADR-015:117, :171: audit y minimumReleaseAge no cubren packageManager. Job audit consulta advisories/bulk para pnpm@<versión> y falla en HIGH (OD-050). Pago TASK-052; anotar ahora.

LOW
- :201 corepack: suficiente en imágenes/fases/CI; en host exigir shim de corepack (README y make setup, TASK-052).
- :95 immutable=1: sin ejecuciones concurrentes de make test (documentar o flock, TASK-052). lockfile-verified.jsonl sin confianza nueva.
- :89 prohibir forceLegacyDeploy (en el check del MEDIUM-3).
- :35 añadir evidencia de firma y procedencia; el paso 0 (:162) la repite.

Respuestas: fuentes verificadas. Exposición actual con 9.15.9: MEDIUM, condicionada (paquete malicioso o lockfile manipulado; impacto en host solo si el humano hace pnpm install en host). Recomendación hasta TASK-052: ninguna tarea cambia pnpm-lock.yaml (TASK-050 lo tiene en scope); el humano no hace pnpm install en host sobre ramas que toquen lockfile/manifiestos/.npmrc/parches. Adelantar TASK-052: decide el humano. next 16.4.2: LOW real (sin use cache/Edge/reenvío de fetch; images.unoptimized true en next.config.ts:17; 127.0.0.1). allowBuilds/strictDepBuilds/overrides «-»: correctos. Condición 1 de ADR-011 intacta.
Deuda propuesta LOW: check permanente de peers ausentes en runtime/migrate (TASK-052 o subida de @langchain/core); valorar trustPolicy no-downgrade y blockExoticSubdeps explícito (OD + spike en TASK-052); subir next a 16.4.6 (fix nueva o deps_allowed, antes de Cache Components/Edge/fetch o de publicar imagen); make test/validate sin concurrencia (TASK-052).
Bloqueos: ninguno.

### 6.2 Ciclo 1
## SECURITY — TASK-040 ciclo 1 — 2026-11-28 — Veredicto: APPROVED
Verificados con cita: M1 (plan:26, ADR-015:227, :230-238), M2 (:59, :60, :217, :257), M3 (:91, :275, :276), M4 (:134, :197, :277), LOW corepack (:243, :199), concurrencia (:111), firma (:36, :181), forceLegacyDeploy (:103).
Sondas (task040-sec1/out/ cfg.txt, vd.txt, vd2.txt): PNPM_CONFIG_* mayúsculas y pnpm_config_* y --config.<clave> pisan el workspace (trustLockfile=true, ignorePnpmfile=false, mra=0); kebab en yaml y .npmrc sin efecto; minimumReleaseAgeExclude acepta patrones; sin install previo exit 1 sin node_modules ni canarios; deriva raíz: pnpm run raíz falla, pnpm -r no.
verifyDepsBeforeRun: error + ignorePnpmfile: true: aceptado (cierra install implícito en host). (a) deriva raíz no es problema de seguridad (frozen installs la paran); (b) error interno aceptado como fail-closed, debe ser negativa en Verificación; (c) ignorePnpmfile alcanza install del host, pero lo anulan env/--config (LOW-1).
LOW-1 :91, :194-196 check de scripts/ci/ rodeable (env mayúsculas/minúsculas, --config., --trust-lockfile, --no-ignore-pnpmfile, --minimum-release-age, --verify-deps-before-run; minimumReleaseAgeExclude con *; allowBuilds true; ficheros scripts/**, apps/*/package.json, packages/*/package.json); negativa de cada uno en Verificación 2 (:259). Mejor en ADR-015 ahora; si no, packet de TASK-052. LOW porque es contra descuido y Verificación 8 detecta saltos reales.
LOW-2 :81, :87 acotar texto de verifyDepsBeforeRun; Verificación 2 «sin install previo: exit ≠ 0 y sin node_modules». ADR-015 ahora o TASK-052.
Deuda: LOW-1 (TASK-052) si no se corrige; re-probar verifyDepsBeforeRun y precedencia env>workspace en cada subida de pnpm (TASK-054); siguen las del ciclo 0.
Bloqueos: ninguno.

### 6.3 Ciclo 2
## SECURITY — TASK-040 ciclo 2 — 2026-11-28 — Veredicto: APPROVED
Verificados con cita: LOW-1 (:95, :97, :98, :99, :102, :207, :272-278); LOW-2 (:81, :88, :89, :280, :261).
Sonda task040-sec2/out/cfg2.txt: PNPM_CONFIG_VERIFY_DEPS_BEFORE_RUN=install en mayúsculas → install (pnpm lee mayúsculas y minúsculas; mezclas no); .npmrc raíz con registry= cambia el registro; .npmrc de subpaquete no.
Respuestas: (1) .npmrc con registry/auth/proxy → LOW nuevo (audit/bulk contra otro registro = verde falso fail-open frente a OD-050; minimumReleaseAge falseable en resoluciones nuevas; lockfile protegido por integrity; imágenes no afectadas tras TASK-052). (2) regla 1 cubre los casos que pnpm lee; :90 correcto. (3) NIT excepciones sin impacto si semver exacta con prerelease, sin rangos/x/*/||/etiquetas, y en fichero versionado o en el check con GHSA/motivo, URL, fecha y ADR (TASK-052).
LOW nuevo :102/:94-100: regla 7 (falla si hay .npmrc a cualquier profundidad, con negativa en Verificación 2) y --registry=https://registry.npmjs.org/ explícito (o pnpm config get registry) en audit/bulk; ~/.npmrc del host: nota en README de TASK-052. En ADR-015 ahora o en TASK-052.
Deuda: ese LOW en TASK-052 si no entra en ADR-015; archivar evidencia task040-sec, -sec1, -sec2.
Bloqueos: ninguno.

---

## 7. Deuda

### 7.1 Re-apuntes (plan §7, aplicados en el cierre)

Los 27 TD cambian su columna «Se paga en». Ninguno ya apuntaba bien.

| TD | Sev. | Antes | Ahora | Pago según |
|---|---|---|---|---|
| TD-006 | LOW | TASK-040 | TASK-052 | plan §7 |
| TD-017 | LOW | TASK-040 (pin sin hash) | TASK-052 (pin sin hash) | plan §7 (integridad ya PAID, TASK-008) |
| TD-019 | LOW | TASK-040 | TASK-054 | plan §7 (OD-095 a) |
| TD-025 | LOW | TASK-040 | TASK-051 | plan §7 |
| TD-026 | LOW | TASK-040 | TASK-052 | plan §7 (ADR-015 fija la inyección; OD-097 c) |
| TD-031 | LOW | TASK-040 | TASK-051 | plan §7 |
| TD-033 | LOW | TASK-040 | TASK-051 | plan §7 |
| TD-035 | LOW | TASK-040 | TASK-054 | plan §7 (OD-095 a) |
| TD-036 | LOW | TASK-040 | TASK-051 | plan §7 |
| TD-037 | LOW | TASK-040 | TASK-034 | plan §7 (OD-095 a) |
| TD-043 | LOW | TASK-040 (M0) | TASK-051 | plan §7 |
| TD-046 | LOW | TASK-040 (M0) | TASK-052 | plan §7 |
| TD-048 | LOW | TASK-040 (M0) | TASK-051 | plan §7 |
| TD-051 | LOW | TASK-040 (decidir nota o incidencia) | TASK-052 (nota en el README) | plan §7 |
| TD-140 | LOW | TASK-040 | TASK-052 | plan §7 |
| TD-146 | LOW | TASK-040 | TASK-053 | plan §7 (decisión humana 2026-11-11) |
| TD-147 | LOW | TASK-017 | TASK-052 | packet del Orchestrator; cierre de TASK-040 |
| TD-149 | LOW | TASK-040 | TASK-051 | plan §7 |
| TD-150 | LOW | TASK-040 | TASK-051 | plan §7 |
| TD-151 | LOW | TASK-040 | TASK-051 | plan §7 |
| TD-152 | LOW | TASK-040 | TASK-051 | plan §7 |
| TD-159 | MEDIUM | TASK-040 (deploy / ADR-011) | TASK-052 | plan §7 |
| TD-160 | MEDIUM | TASK-040 | TASK-052 | plan §7 |
| TD-162 | LOW | TASK-040 | TASK-053 | plan §7 |
| TD-163 | LOW | TASK-040 | TASK-053 | plan §7 |
| TD-166 | LOW | TASK-040 | TASK-053 | plan §7 |
| TD-183 | LOW | TASK-040 (al subir openai) | TASK-053 | plan §7 |

Nota: TD-147 no figura en la tabla del plan §7; se re-apunta a TASK-052 según el encargo del cierre.

### 7.2 Deuda nueva (LOW, origen TASK-040, aprobada por el humano el 2026-11-28)

| TD | Descripción (resumen) | Pago |
|---|---|---|
| TD-187 | pnpm 11 sin soporte desde el 2027-04-30 (`SECURITY.md`: «till 2027 April 30») | TASK-054, antes del 2027-03-31 |
| TD-188 | TypeScript 7 sin soporte no experimental en typescript-eslint (#10940 abierta) | TASK-054 |
| TD-189 | Re-probar en cada subida de pnpm `verifyDepsBeforeRun: error` y la precedencia env > `pnpm-workspace.yaml` | TASK-054 |
| TD-190 | Check permanente: `openai@`, `ws@`, `google-auth-library@` y `gaxios@` fuera de `runtime` y `migrate`; los overrides `-` atados a `langsmith@0.11.0` se desactivan en silencio | TASK-052 |
| TD-191 | Copias inyectadas que reaparecen si un paquete declara peers (`dedupeInjectedDeps`, «whenever possible»); check de enlaces 8/8 y 0 copias `@agentlab+*` | TASK-052 |
| TD-192 | Ejecuciones concurrentes de `make test`/`make validate` sobre el mismo store (SQLite `immutable=1`): documentar o `flock` | TASK-052 |
| TD-193 | Valorar `trustPolicy: no-downgrade` y `blockExoticSubdeps: true` explícito | TASK-052 |
| TD-194 | `.npmrc` con `registry=`/auth/proxy (fail-open frente a OD-050): regla 7 del check, `--registry` explícito en `audit`/`bulk`, nota del `~/.npmrc` del host; NIT del reviewer sobre excepciones y semver exacta | TASK-052 |
| TD-195 | `next` 16.4.2 con 7 avisos moderate (severidad real LOW) | TASK-055 |

Las TD-190 a TD-194 aparecen en el DoD 11 de TASK-052. TD-195 es el pago de TASK-055.

### 7.3 Fuera del registro de deuda

- **S5 «inyección + worker» sin salida limpia** (`ERR_PNPM_EXDEV` en `deploy` de `worker` con inyección). No es TD: está en la Verificación 5 de ADR-015 y en la viñeta 5 de TASK-052.
- Ninguna deuda ha quedado PAID con esta tarea: TASK-040 no paga nada (plan «Paga: ninguna»).

---

## 8. Notas del cierre y discrepancias

1. **Viñeta 5 del DoD de TASK-040**: se ajustaron las sub-viñetas de cierre a lo hecho (TD-026 → TASK-052; ficheros de código que TS 6 obliga a tocar: ninguno). Las demás viñetas quedan como estaban.
2. **TASK-052**: ajustados «Owner» (roles de paquete: ninguno), «Scope» (roles de paquete: ninguno), «Paga» (añade TD-026 y TD-147) y el DoD con la viñeta 11 (TD-190 a TD-194, con la regla 7 de `.npmrc`). No se cambió nada más.
3. **TASK-055** creada en BLOCKED, entre TASK-054 y `### TASK-041`, con el contenido del encargo. Owner web-dev (manifiesto y lockfile: devops). Depende de TASK-052.
4. **TD-037** apuntaba a TASK-040; el plan (OD-095 a) lo pasa a TASK-034, que existe en `docs/TASKS.md` (M1). Se aplicó.
5. **TD-147** no está en la tabla del plan §7; se re-apunta a TASK-052 porque así lo pide el encargo y porque ADR-015 lo cubre (IMPLEMENTATION ciclo 0: «TD-147 probablemente pagada en TASK-052»).
6. **Verificación del cierre sin Bash**: el docs-keeper no tiene herramienta de shell, así que la fecha sale del `Fecha:` del encargo, como indican las reglas. No se ha ejecutado `date`.
7. **Evidencia del spike**: `task040-spike/out/s5-*.txt` (offline) fallan con `ERR_PNPM_NO_OFFLINE_META` y no son válidos; el anexo usa `s5n-*`, como indica el TEST del ciclo 0. El fichero `trace-m8o.txt` tiene 686 líneas; el anexo lo resume. El conteo de 648 módulos del spike no se ha recontado.
8. **Registro de cambios**: una sola fila añadida a `docs/TASKS.md`.
9. **Sin ADR ni ARCHITECTURE ni SPEC tocados** por el cierre. ADR-015 queda `Proposed`.
10. **Ficheros de scratchpad**: la evidencia ya está archivada en el Anexo A; la de `task040-sec*/` y `task040-test*/` (sin salida anexada) queda en el scratchpad y es efímera.

---

## Anexo A. Evidencia del spike archivada

Fuente: `scratchpad/task040-spike/out/`, `scratchpad/task040-fix/out/`, `scratchpad/task040-sec1/out/` y `scratchpad/task040-sec2/out/`. Transcripciones del spike, no re-ejecutadas en el cierre. Ningún fichero anexado contiene credenciales; no hubo que omitir nada por ese motivo.

### A.1 S1 (`task040-spike/out/s1.txt`): corepack y pin por hash

```
# S1 — transcripción literal de la salida del spike (2026-11-28). Envoltorio: task040-tools/run.sh (tar por stdin -> docker run node:22.23.4-bookworm-slim@sha256:5ec23b7c…).
# a) docker run … -e COREPACK_HOME=/corepack … 'node --version; corepack --version; id; corepack enable && corepack prepare pnpm@11.28.12+sha512.<hex> --activate'
v22.23.4
0.36.0
uid=0(root) gid=0(root) groups=0(root)
Preparing pnpm@11.28.12+sha512.94833387e35d503e8ad1010417cdeb82c120e7e69bafdf0a9db0690515beae7159274571e692b96abc2a085d3566fec54381afd978f65f64a85362dfd7e108f7 for immediate activation...
PREPARE_OK
# b) run.sh none fx/s1ok corepack - 'pnpm --version'   (COREPACK_ENABLE_NETWORK=0, --network none)
== S1a offline, hash correcto, COREPACK_HOME poblado
11.28.12
exit=0
# c) run.sh bridge fx/s1bad corepack-empty - 'pnpm --version'   (hash alterado …08f8, COREPACK_HOME vacío)
/usr/local/lib/node_modules/corepack/dist/lib/corepack.cjs:13497
    throw new Error(`Mismatch hashes. Expected ${build[1]}, got ${actualHash}`);
Error: Mismatch hashes. Expected 94833387…e108f8, got 94833387…e108f7
exit=1
ls corepack-empty/v1/pnpm: No such file or directory
# d) run.sh bridge fx/s1ok corepack-empty2 - 'corepack prepare pnpm@11.28.12+sha512.<hex alterado …08f8> --activate'
Internal Error: Mismatch hashes. Expected …e108f8, got …e108f7
exit=1
# e) run.sh none fx/s1bad corepack - 'pnpm --version'   (hash alterado, COREPACK_HOME ya poblado, sin red)
== S1c hash alterado, COREPACK_HOME poblado, offline
11.28.12
exit=0
```

### A.2 S3 (`task040-spike/out/s3.txt`): `strictDepBuilds` y `allowBuilds`

```
# S3 — transcripción literal (2026-11-28). run.sh none mig corepack - '<orden>' -v store:/pnpm-store:ro -e pnpm_config_store_dir=/pnpm-store -e pnpm_config_cache_dir=/pnpm-store/cache
# a) pnpm install --offline --frozen-lockfile --ignore-pnpmfile --frozen-store   (sin --ignore-scripts; strictDepBuilds: true; sin allowBuilds)
== S3a sin --ignore-scripts, strictDepBuilds: true, sin allowBuilds
Scope: all 7 workspace projects
✓ Lockfile passes supply-chain policies (verified 1m ago)
Lockfile is up to date, resolution step is skipped
Packages: +319
devDependencies:
[ERR_PNPM_IGNORED_BUILDS] Ignored build scripts: @google/genai@2.32.0, esbuild@0.18.20, esbuild@0.25.12, esbuild@0.28.2, protobufjs@7.6.6
Run "pnpm approve-builds" to pick which dependencies should be allowed to run scripts.
# b) con allowBuilds: {"@google/genai": false, esbuild: false, protobufjs: false}, sin --ignore-scripts
== S3b sin --ignore-scripts, allowBuilds con los 5 en false
Progress: resolved 319, reused 319, downloaded 0, added 319, done
Done in 3.6s using pnpm v11.28.12
install_exit=0
# c) con --ignore-scripts
== S3c con --ignore-scripts
Progress: resolved 319, reused 319, downloaded 0, added 319, done
Done in 3.1s using pnpm v11.28.12
install_exit=0
```

### A.3 S4 (`task040-spike/out/s4.txt`): fase 2 offline con store de solo lectura

```
# S4 — transcripción literal (2026-11-28). run.sh none mig corepack - '<orden>' -v store:/pnpm-store:ro -e pnpm_config_store_dir=/pnpm-store [...]
# a) pnpm install --offline --frozen-lockfile --ignore-scripts --ignore-pnpmfile   (store :ro, sin frozenStore)
pnpm: unable to open database file
    at StoreIndex.configureDatabase (file:///corepack/v1/pnpm/11.28.12/dist/pnpm.mjs:147708:9)
exit=1
# b) … --frozen-store   (store :ro, sin caché de metadatos)
Lockfile is up to date, resolution step is skipped
✗ Lockfile failed supply-chain policy check (473 entries in 311ms)
[ERR_PNPM_NO_OFFLINE_META] Failed to resolve @babel/helper-string-parser in package mirror /root/.cache/pnpm/v12/metadata-full/https%3A+registry.npmjs.org/@babel/helper-string-parser.jsonl
exit=2
# c) … --frozen-store --trust-lockfile
Done in 2.7s using pnpm v11.28.12
321
eslint eslint-config-prettier prettier tsc tsserver turbo vite vitest exit=0
store files newer than snapshot:        0
# d) fase 1 con -e pnpm_config_cache_dir=/pnpm-store/cache: pnpm fetch --ignore-scripts --ignore-pnpmfile -> exit=0, 230M /pnpm-store/cache
#    fase 2: … --frozen-store con -e pnpm_config_cache_dir=/pnpm-store/cache (sin --trust-lockfile)
✓ Lockfile passes supply-chain policies (verified 13s ago)
Progress: resolved 319, reused 319, downloaded 0, added 319, done
Done in 2.6s using pnpm v11.28.12
exit=0
store/cache files modified after fetch:        0
# e) igual que d) con --user node (uid 1000) y corepack pnpm
1000
✓ Lockfile passes supply-chain policies (verified 52s ago)
Progress: resolved 319, reused 319, downloaded 0, added 319, done
Done in 2.5s using pnpm v11.28.12
exit=0
modified:        0
```

### A.4 S5 deriva de la condición 1 (`task040-spike/out/s5-deriva.txt`)

```
# S5 deriva (condición 1 de ADR-011) — transcripción literal (2026-11-28). run.sh bridge <copia> corepack store 'source /tools/s5drift.sh' -e pnpm_config_cache_dir=/pnpm-store/cache -e pnpm_config_package_import_method=copy
# m8o = configuración de ADR-015; m5lock = importer apps/worker tsx specifier 4.23.15 -> 4.23.14 en el lockfile; m5man = packages/core zod 4.6.7 -> ^4.6.0
######## S5 deriva: m8o
cond1_check=0
deploy_worker_without_check=0
worker zod/tsx in deploy: tsx@4.23.15 zod@4.6.7
######## S5 deriva: m5lock
cond1_check=1
ERR_PNPM_NO_OFFLINE_META] Failed to resolve @babel/parser in package mirror /pnpm-store/cache/v12/metadata-full/https%3A+registry.npmjs.org/@babel/parser.jsonl
deploy_worker_without_check=0
worker zod/tsx in deploy: tsx@4.23.15 zod@4.6.7
######## S5 deriva: m5man
cond1_check=1
ERR_PNPM_OUTDATED_LOCKFILE] Cannot install with "frozen-lockfile" because pnpm-lock.yaml is not up to date with <ROOT>/packages/core/package.json
deploy_worker_without_check=0
worker zod/tsx in deploy: tsx@4.23.15 zod@4.6.7
# m5lock tras un pnpm fetch del lockfile alterado (como el stage deps): 'pnpm fetch …; pnpm install --frozen-lockfile --lockfile-only --ignore-scripts --ignore-pnpmfile --offline'
fetch=0
cond1_check=1
ERR_PNPM_OUTDATED_LOCKFILE] Cannot install with "frozen-lockfile" because pnpm-lock.yaml is not up to date with <ROOT>/apps/worker/package.json
```

Nota: en `m5lock` la línea «ERR_PNPM_NO_OFFLINE_META» aparece en el fichero sin el corchete inicial; se copia tal cual.

### A.5 S5 inyección con worker (`task040-spike/out/s5n-inject.txt`): extracto

```
cond1_check=1
deploy_worker=1
[WARN] Deployment with a shared lockfile has failed. If this is a bug, please report it at <https://github.com/pnpm/pnpm/issues>.
[ERR_PNPM_EXDEV] [importPackage /tmp/w/node_modules/.pnpm/esbuild@0.28.2/node_modules/esbuild] EXDEV: cross-device link not permitted, copyfile '/pnpm-store/v11/files/73/38239652b86f7635c182ea1cf26f76758204633cec0634c4d2dc35788ce000447f1c395ba24ab59114f069750eb78da3dd95595d43bc29b671d79b91d315cd-exec' -> '/tmp/w/node_modules/.pnpm/esbuild@0.28.2/node_modules/esbuild_tmp_33_3/bin/esbuild'
worker .bin: 
worker .pnpm entries: 70
worker @agentlab: 
worker lockfile in out: /tmp/w/pnpm-lock.yaml
deploy_persistence=0
persistence .bin: drizzle-kit tsx 
persistence .pnpm entries: 73
/tmp/w peers: gaxios@7.3.1 google-auth-library@10.9.1 openai@7.45.1_google-auth-library@10.9.1_ws@8.22.1_zod@4.6.7 ws@8.22.1 
/tmp/p peers: gaxios@7.3.1 google-auth-library@10.9.1 openai@7.45.1_google-auth-library@10.9.1_ws@8.22.1_zod@4.6.7 ws@8.22.1 
langchain-core instances (w,p): 1,1
```

Nota: el deploy de `worker` con inyección falla por EXDEV en el entorno del spike; el `.bin` de worker no se verifica con esta salida. Su dato válido sale de S12 (anexo A.10) y de los casos legacy y por defecto. La viñeta 5 de TASK-052 lo repite.

### A.6 S6 criterio de OD-097 (`task040-spike/out/s6.txt`)

```
# S6 (criterio de OD-097 c) — transcripción literal (2026-11-28). run.sh none <copia> corepack - 'source /tools/s6.sh' -v store:/pnpm-store:ro -e pnpm_config_frozen_store=true -e pnpm_config_cache_dir=/pnpm-store/cache
######## S6 con injectWorkspacePackages: true (migA)
install=0
worker -> core: ../../../../packages/core
inode src=83108943 dep=83108943 nlink=1
== before edit (core S6_PROBE = 1)
  tsc(before)=2 error TS2322
  vitest(before)=1
  next dev(before): {"v":1}
== after in-place edit (same inode) to 2; injected copy now: export const S6_PROBE = 2 as const;
  tsc(after-inplace)=0
  vitest(after-inplace)=0
  next dev(after-inplace): {"v":2}
== after atomic replace (new inode) to 3; injected copy now: export const S6_PROBE = 3 as const;
  next dev(after-rename): {"v":3}
# enlaces del workspace en migA tras el install:
apps/web/node_modules/@agentlab/core -> ../../../../packages/core
apps/web/node_modules/@agentlab/persistence -> ../../../../packages/persistence
apps/web/node_modules/@agentlab/providers -> ../../../../packages/providers
apps/worker/node_modules/@agentlab/core -> ../../../../packages/core
apps/worker/node_modules/@agentlab/persistence -> ../../../../packages/persistence
packages/agents/node_modules/@agentlab/core -> ../../../core
packages/persistence/node_modules/@agentlab/core -> ../../../core
packages/providers/node_modules/@agentlab/core -> ../../../core
0      <- entradas @agentlab en node_modules/.pnpm
injectWorkspacePackages=true
######## S6 control sin inyección (migC): mismos valores (tsc 2->0, vitest 1->0, next dev 1->2->3)
```

### A.7 S7 TypeScript 6.0.3 (`task040-spike/out/s7.txt`)

```
# S7 (TypeScript 6.0.3) — transcripción literal (2026-11-28). run.sh none mig corepack - '<orden>' -v store:/pnpm-store:ro -e pnpm_config_frozen_store=true -e pnpm_config_cache_dir=/pnpm-store/cache
# a) sin css.d.ts y sin pnpm_config_frozen_store (aviso de verifyDepsBeforeRun con el store :ro)
[WARN] The install that runs before scripts failed, so your node_modules may be out of sync with your lockfile. Set "verifyDepsBeforeRun: false" to skip this install.
Version 6.0.3
apps/web typecheck: Done
typecheck_exit=0
# b) apps/web: tsc --noEmit --noUncheckedSideEffectImports true -> tsc_exit=0 ; false -> tsc_exit=0
# c) sonda src/zz-probe.ts: import "./does-not-exist.css"; import "./app/globals.css"; import "./does-not-exist-module";
src/zz-probe.ts(3,8): error TS2882: Cannot find module or type declarations for side-effect import of './does-not-exist-module'.
tsc_exit=2
# d) con apps/web/src/css.d.ts, todo sin red, con pnpm_config_frozen_store=true
Done in 3.4s using pnpm v11.28.12
typecheck=0
0            <- líneas "error TS"
lint=0
lint_root=0
format_check=0
All matched files use Prettier code style!
next_build=0
▲ Next.js 16.4.2 (webpack)
✓ Compiled successfully in 5.6s
✓ Generating static pages using 8 workers (3/3) in 695ms
```

### A.8 S10 audit (`task040-spike/out/s10.txt`)

```
# S10 (audit) — transcripción literal (2026-11-28). run.sh bridge <copia> corepack - '<orden>'
== S10a pnpm 11.28.12, lockfile migrado (mig): pnpm audit --audit-level=high
9 vulnerabilities found
Severity: 9 moderate
exit=0
== S10b pnpm 11.28.12, configuración de ADR-015 (m8o): pnpm audit --audit-level=high ; pnpm audit --json
audit_high_exit=0
9 vulnerabilities found
Severity: 9 moderate
moderate esbuild <=0.24.2 GHSA-67mh-4wv8-2f99
moderate minimatch >=7.0.0 <11.0.1 GHSA-g3hv-75wg-m249
moderate next >=16.3.0 <=16.4.4 GHSA-mfr8-8qww-v76h
moderate next >=16.2.0 <=16.4.4 GHSA-vc7v-qv4w-wrv8
moderate next >=16.0.0 <=16.4.4 GHSA-7qx7-33qx-rqx2
moderate next >=16.0.0 <=16.4.4 GHSA-f3mh-rxg3-f5g2
moderate next >=16.0.0 <=16.4.4 GHSA-pc58-hwjq-p385
moderate next >=16.0.0 <=16.4.4 GHSA-rhh4-g77r-r9qj
moderate next >=16.4.0 <=16.4.4 GHSA-vvgp-ww4w-46vf
# endpoint en el paquete: pnpm.mjs:314575:  const auditUrl = `${registry}-/npm/v1/security/advisories/bulk`;
== S10c control: pnpm 9.15.9 sobre la copia sin migrar (base)
9.15.9
audit_high_exit=0
9 vulnerabilities found
Severity: 9 moderate
```

Nota: el `audit` del spike devuelve exit 0 con avisos moderate porque el umbral era `high`. Con 9.15.9 el resultado es el mismo en el conteo (9 moderate). Los 25 avisos de pnpm 9.15.9 vienen de `advisories/bulk` (ver SECURITY ciclo 0 y ADR-015).

### A.9 S11 `--ignore-pnpmfile` (`task040-spike/out/s11.txt`)

```
# S11 (--ignore-pnpmfile) — transcripción literal (2026-11-28). run.sh bridge <copia> corepack store 'source /tools/s11.sh' -e pnpm_config_cache_dir=/pnpm-store/cache -e pnpm_config_package_import_method=copy
######## S11 m11c (.pnpmfile.cjs que escribe /tmp/PNPMFILE_MARK)
fetch (sin flag): exit=0 MARK(cjs,)
install (sin flag): exit=1 MARK(cjs,)
deploy (sin flag): exit=0 MARK(cjs,)
fetch --ignore-pnpmfile: exit=0 no-mark
install --ignore-pnpmfile: exit=0 no-mark
deploy --ignore-pnpmfile: exit=0 no-mark
######## S11 m11m (.pnpmfile.mjs)
fetch (sin flag): exit=0 MARK(mjs,)
install (sin flag): exit=1 MARK(mjs,)
deploy (sin flag): exit=0 MARK(mjs,)
fetch --ignore-pnpmfile: exit=0 no-mark
install --ignore-pnpmfile: exit=0 no-mark
deploy --ignore-pnpmfile: exit=0 no-mark
```

### A.10 S12 deriva de manifiesto en `docker build` (`task040-spike/out/s12-drift.log`): extracto

```
#13 [worker-deploy 2/3] RUN pnpm install --frozen-lockfile --lockfile-only --ignore-scripts --ignore-pnpmfile --offline
#13 0.505 Scope: all 7 workspace projects
#13 0.582 ✓ Lockfile passes supply-chain policies (verified 1m ago)
#13 0.606 [ERR_PNPM_OUTDATED_LOCKFILE] Cannot install with "frozen-lockfile" because pnpm-lock.yaml is not up to date with <ROOT>/packages/core/package.json
#13 0.606   specifiers in the lockfile don't match specifiers in package.json:
#13 0.606 * 1 dependencies are mismatched:
#13 0.606   - zod (lockfile: 4.6.7, manifest: ^4.6.0)
#13 ERROR: process "/bin/sh -c pnpm install --frozen-lockfile --lockfile-only --ignore-scripts --ignore-pnpmfile --offline" did not complete successfully: exit code: 1
------
worker.Dockerfile:17
--------------------
  15 |     FROM deps AS worker-deploy
  16 |     COPY . .
  17 | >>> RUN pnpm install --frozen-lockfile --lockfile-only --ignore-scripts --ignore-pnpmfile --offline
  18 |     RUN pnpm --filter worker deploy --prod --ignore-scripts --ignore-pnpmfile /out
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c pnpm install --frozen-lockfile --lockfile-only --ignore-scripts --ignore-pnpmfile --offline" did not complete successfully: exit code: 1
```

Nota: el extracto omite las líneas de build cacheadas y el paso `[base]`; el build de `runtime`, `migrate` y `web` sin deriva (exit 0) está en el IMPLEMENTATION ciclo 0 (S12).

### A.11 Módulos cargados por `migrate.ts` (`task040-spike/out/trace-m8o.txt`): extracto y conteo

```
file:///work/node_modules/.pnpm/tsx@4.23.15/node_modules/tsx/dist/loader.mjs
file:///work/node_modules/.pnpm/tsx@4.23.15/node_modules/tsx/dist/cjs/index.cjs
file:///work/node_modules/.pnpm/tsx@4.23.15/node_modules/tsx/dist/esm/index.mjs
…
file:///work/src/cli/migrate.ts
…
file:///work/node_modules/.pnpm/langsmith@0.11.0/node_modules/langsmith/run_trees.mjs
…
file:///work/node_modules/.pnpm/langsmith@0.11.0/node_modules/langsmith/lib/utils/is-network-error/index.mjs
node:net
```

Conteo sobre el fichero completo (686 líneas): entradas en `.pnpm/` cuyo paquete es `langsmith@`: 105. Entradas que casan `ws`, `google-auth-library`, `gaxios` u `openai` en `.pnpm/`: 0 (el patrón combinado da 105 aciertos, los mismos que `langsmith` por sí solo). El spike reporta 648 módulos cargados, que no se ha recontado.

### A.12 Probe de `verifyDepsBeforeRun` (`task040-fix/out/vd-probe.txt`)

```
verifyDepsBeforeRun=error
== A sin install previo: pnpm -r typecheck
A exit=1
[ERR_PNPM_VERIFY_DEPS_BEFORE_RUN] Cannot check whether dependencies are outdated
== B install filtrado (web.Dockerfile:22) y pnpm --filter web build (:23)
B install exit=0
B build exit=1
[ERR_PNPM_VERIFY_DEPS_BEFORE_RUN] The list of pnpmfiles changed.
== C install completo (fase 2) y pnpm -r typecheck
C install exit=0
C typecheck exit=1
[ERR_PNPM_VERIFY_DEPS_BEFORE_RUN] The list of pnpmfiles changed.
== D manifiesto cambiado tras el install: pnpm -r typecheck
D exit=1
[ERR_PNPM_VERIFY_DEPS_BEFORE_RUN] The list of pnpmfiles changed.
exit=0
```

### A.13 Probe con `ignorePnpmfile: true` (`task040-fix/out/vd-probe-ignorepnpmfile.txt`)

```
ignorePnpmfile=true
verifyDepsBeforeRun=error
== A sin install previo: pnpm -r typecheck
A exit=1
== B install filtrado (web.Dockerfile:22) y pnpm --filter web build (:23)
B install exit=0
B build exit=0
✓ Compiled successfully in 6.4s
== C install completo (fase 2) y pnpm -r typecheck
C install exit=0
C typecheck exit=0
== D manifiesto cambiado tras el install: pnpm -r typecheck
D exit=1
[ERR_PNPM_VERIFY_DEPS_BEFORE_RUN] The lockfile in /work does not satisfy project of id packages/core
exit=0
```

### A.14 Sin install previo (`task040-fix/out/vd-probe-A.txt`)

```
Scope: 6 of 7 workspace projects
[ERROR] Cannot read properties of undefined (reading 'length')

exit=1
```

Nota: el fallo sin install previo es un error interno de pnpm, no `ERR_PNPM_VERIFY_DEPS_BEFORE_RUN`. Es fail-closed (ADR-015 §3, límites en el ciclo 2).

### A.15 Canario de `.pnpmfile` (`task040-fix/out/c11-probe.txt`)

```
ignorePnpmfile=true
fetch: exit=0 no-mark
install: exit=0 no-mark
run (verifyDepsBeforeRun): exit=2 no-mark
deploy: exit=0 no-mark
exit=0
apps/worker typecheck: src/zz-s6.test.ts(4,7): error TS2322: Type '1' is not assignable to type '2'.
[ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL] worker@0.0.0 typecheck: `tsc --noEmit && tsc --noEmit -p tsconfig.config.json`
exit=2
```

Nota: `exit=2` de `run` es el TS2322 del fichero de prueba de worker (`zz-s6.test.ts`), no un fallo del canario. La conclusión `no-mark` se mantiene.

### A.16 Configuración y precedencia (`task040-sec1/out/cfg.txt`)

```
baseline                                             trustLockfile=undefined ignorePnpmfile=true verifyDeps=error mra=20160
yaml kebab trust-lockfile/ignore-pnpmfile:false      trustLockfile=undefined ignorePnpmfile=true verifyDeps=error mra=20160
.npmrc kebab                                         trustLockfile=undefined ignorePnpmfile=true verifyDeps=error mra=20160
env PNPM_CONFIG_* uppercase                          trustLockfile=true ignorePnpmfile=false verifyDeps=error mra=0
env pnpm_config_* lowercase                          trustLockfile=true ignorePnpmfile=false verifyDeps=install mra=0
env npm_config_*                                     trustLockfile=undefined ignorePnpmfile=true verifyDeps=error mra=20160
--config.trust-lockfile=true --config.ignore-pnpmfile=false (CLI):
false
== minimumReleaseAgeExclude matcher
    minimumReleaseAgeExclude: sortUniquePatterns(opts3.minimumReleaseAgeExclude),
  globalInfo(`Added ${entries.length} ${entries.length === 1 ? "entry" : "entries"} to minimumReleaseAgeExclude in pnpm-workspace.yaml ${reason}:
```

### A.17 Sin install previo y deriva de la raíz (`task040-sec1/out/vd.txt`)

```
== A sin install previo
    at async runPnpm (file:///x/package/dist/pnpm.mjs:376235:5)
exit=0
    at async runPnpm (file:///x/package/dist/pnpm.mjs:376235:5)
node_modules: no
marks: none
== install --offline --ignore-scripts
Done in 363ms using pnpm v11.28.12
marks: none
== B sin deriva
ran-root
ran-a
== C deriva en package.json raíz
Run "pnpm install"
ran-a
ran-a
marks: none
```

Nota: el `exit=0` de la línea 3 es el de la tubería del script, no el de pnpm. La evidencia correcta del exit de `pnpm` sin install previo está en `vd-probe-A.txt` (A.14) y en `vd2.txt` (A.18).

### A.18 Deriva de la raíz con `run` y `-r` (`task040-sec1/out/vd2.txt`)

```
A root run exit=1: 
A -r run exit=1: 
C root run exit=1: ERR_PNPM_VERIFY_DEPS_BEFORE_RUN
C -r run exit=0: ran-a
```

### A.19 Registro y precedencia de `.npmrc` (`task040-sec2/out/cfg2.txt`)

```
upper  verifyDeps=install
mixed  verifyDeps=error
base   registry=https://registry.npmjs.org/
.npmrc registry=https://mirror.invalid/ strictSsl=undefined
p/a/.npmrc registry=https://mirror.invalid/
```

Nota: la sonda con `registry=https://mirror.invalid/` es de prueba, no un registro real. Es la base de la regla 7 de `.npmrc` (TD-194).
