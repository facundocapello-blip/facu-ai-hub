# FACU AI HUB — reglas para trabajar acá

> **Continuidad entre IA (obligatorio):** seguir `docs/PROTOCOLO-IA.md`. Carpeta oficial: `C:\Users\fcapello\work\proyectos\facu-ai-hub`. Rama de trabajo: `main`. Estado de traspaso: bloque «Continuidad» de `ESTADO.md` (leerlo al empezar, reescribirlo al terminar).

Leer `README.md` primero. Es el registro central de la cartera, no un lugar para productos.

## Qué entra
- **Solo el Hub**: React/TypeScript, tests, reglas de Firebase y su documentación.
- Un producto con vida propia va a su **propio repo**. Una rama que contenga otro producto
  se separa y se borra.
- No crear otro gestor de proyectos: este es el único.

## Desarrollo
Node 22 (`.nvmrc`), npm. En esta máquina se probó también con Node 24.

```sh
npm ci
npm run dev
npm test          # lógica de tracking, intención y migración
npm run build     # TypeScript + bundle + Service Worker
npm run test:e2e  # Chromium: flujo móvil, persistencia, offline
```

- No instalar paquetes desde CDN en el navegador.
- HTTPS es obligatorio fuera de localhost.
- Probar la PWA con `npm run preview`, no con el servidor de desarrollo.

## Publicación
`.github/workflows/pages.yml` publica en cada push a **`main`**: corre `npm test`, `npm run build`
con `VITE_BASE_PATH` y sube el artefacto. Si los tests fallan, no publica.
`.github/workflows/checks.yml` valida los PRs.

Después de pushear a `main`, esperar el workflow y verificar la URL en vivo.

## Estado conocido
- 3 PRs en borrador: **#2, #3, #4**. No mergear sin revisar.
- El inventario inicial se define en `src/lib/seeds.ts`; se copia al espacio local del
  navegador al iniciar. No existe `docs/PROJECT_MASTER_CURRENT.md` en este checkout.
- Al cambiar los datos iniciales, distinguí estado confirmado de reportado y preservá Henris
  Gallery (lo trabaja otra ventana). Los usuarios existentes no reciben automáticamente
  cambios en seeds: la migración conserva sus datos de IndexedDB.
- Los datos viven en IndexedDB del navegador. Cambiar de origen o de almacenamiento rompe la
  migración: no abrir el `index.html` con `file://` esperando ver los datos.

---

## Skills y plugins recomendados en DeepSeek Harness

Mapa curado para este proyecto. Las skills se cargan con la herramienta `skill`;
los plugins ya están instalados en el perfil de DSH.

**Skills**

- `impeccable` — El hub es una interfaz: tarjetas, navegación, estados.
- `genui` — Componentes interactivos cuando el hub muestra datos.

**Plugins**

- **plugin-dock (Hub)** — El hub local de DSH convive con este proyecto.
- **better-sidebar** — Editar y revisar el sitio en paralelo.

**Comandos**

`/arrancar` · `/estado` · `/revisar` · `/cerrar`
