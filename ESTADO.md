# ESTADO — FACU AI HUB

## Continuidad (bloque de traspaso — se reescribe en cada sesión, ver `docs/PROTOCOLO-IA.md`)
- Actualizado: 2026-11-30 · por: Claude Code (auditoría multi-IA)
- Carpeta oficial: `C:\Users\fcapello\work\proyectos\facu-ai-hub`
- Rama de trabajo: `main` · Commit base: `afbdbe8` (= `origin/main`) · Sin commitear: nada
- Publicado: https://facundocapello-blip.github.io/facu-ai-hub/ · commit desplegado `afbdbe8` · HTTP 200 verificado 2026-11-30
- Estable / rollback: tag `estable-20261130` (`afbdbe8`)
- En curso: nadie
- Próxima tarea recomendada: Revisar los PRs en borrador #2, #3, #4 y la rama `audit/version-index-2026-10-24` (ba3f309, 23/11).
- Ramas remotas abiertas: `audit/version-index-2026-10-24`, `facu-dev/initial-smoke-test`, `staging-v51-dist`, `staging/v5.1-issue-1`, `staging/v5.2-master-registry`
- Ramas archivadas el 2026-11-30 (tag `archivo/<rama>`): ninguna.
- Decisiones cerradas (no revertir): Solo entra el Hub; un producto con vida propia va a su propio repo. Es el único gestor de proyectos.

Actualizado: 2026-11-04

## Publicado
- `https://facundocapello-blip.github.io/facu-ai-hub/` — rama `main`, 200 y consola sin errores (verificado 02/11). Versión visible en la app: **5.0**.
- Publicado: `origin/main` `361fd76` (seeds de Mambapalabra y Black Mamba con estado verificado + ESTADO actualizado). Local y remoto sincronizados.

## Abierto
- 3 PRs en borrador (#2, #3, #4). No mergear sin revisar.

## Trampas
- Solo entra el Hub: un producto con vida propia va a su propio repo.
- Los datos viven en IndexedDB: el seed nuevo no toca un workspace ya usado; no migrar sin exportar y revisar el respaldo.
- Abrir `index.html` con `file://` muestra la app vacía. Probar la PWA con `npm run preview`.
- `docs/PROJECT_MASTER_CURRENT.md` no existe en este checkout.
