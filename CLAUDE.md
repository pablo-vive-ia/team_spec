# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**Gestion Team netTime** — internal operations dashboard for netTime and SPECManager teams. Tracks projects, installations, tickets (from Zammad), and orders (from Zoho Projects).

Full spec: [`dashboard-vive-os-spec.md`](dashboard-vive-os-spec.md) — **no editar este archivo salvo pedido explícito del usuario** (preferencia confirmada 2026-10-15: "No pases más a PRD automáticamente sin que yo te lo solicite"). Documentar features/fixes en este `CLAUDE.md` sigue siendo lo esperado.

## Architecture

```
Zammad API ──┐
             ├─► n8n (sync cron, every 4h) ──► Supabase (tables)
Zoho API ────┘                                          │
                                                        ▼
                                        index.html (Supabase JS Realtime, no polling)
```

**No build step.** The frontend is a single `index.html` with Tailwind via CDN and `@supabase/supabase-js` via CDN. Deploy target: Netlify static site (no `netlify.toml` needed, just publish directory).

## Supabase

- **Project ref:** `osnttxgmsfudghinxfat`
- **MCP access:** available via `.mcp.json` — apply schema via MCP or SQL Editor
- **Schema:** `schema.sql` (idempotente, seguro para re-ejecutar con IF NOT EXISTS)
- **Security model:** anon key is hardcoded in client JS — this is intentional y por sí sola no da acceso a nada. Toda la autorización vive en RLS. **Modelo por roles (desde 2026-09-03):** Supabase Auth con email+password; tabla `profiles` (`id` FK a `auth.users`, `role` en `admin`|`viewer`) y helper `public.is_admin()` (SECURITY DEFINER, bypassea el RLS de `profiles` para no recursar). `admin` escribe; `viewer` solo lee. Los syncs de n8n usan `service_role`, que bypassea RLS — no se ven afectados por ningún cambio de policy.
  - ✅ **RLS restrictiva aplicada 2026-09-03**: las policies de las 8 tablas del dashboard son `TO authenticated`, ninguna `TO public`/`TO anon` (15 policies: 5 tablas solo-SELECT + `installations`/`tasks` con 4 c/u [SELECT + 3 de escritura solo-admin] + `profiles` con 1 + `status_log` con 2 [SELECT + INSERT solo-admin, agregado el mismo día para el historial de tareas]). Verificado con anon puro: `SELECT` devuelve `[]`, `INSERT` falla `42501`. `viewer` es de solo lectura real, no cosmético. Los syncs de n8n (`service_role`) verificados escribiendo sin problema post-cambio. **2026-11-30:** con la baja de Planificación se eliminan la tabla `tasks` (y sus 4 policies) y la policy `admin insert status_log` — ver "Planificación — eliminada".
- **Realtime:** subscriptions on 6 tables (`projects`, `installations`, `tickets`, `orders`, `status_log`, `team_activities`) — no polling needed in the frontend.
- **Aplicar schema:** ir a [SQL Editor](https://supabase.com/dashboard/project/osnttxgmsfudghinxfat/sql/new) y ejecutar `schema.sql` completo.

## Frontend Constraints

- Single `index.html`, no framework, no build
- Tailwind CSS via CDN `<script src="https://cdn.tailwindcss.com">`
- Supabase JS via CDN (importmap or `<script type="module">`)
- Dark theme default + light mode toggle — glassmorphism aesthetic
- State in plain JS variables. `localStorage` solo para 2 claves: `spec-theme` (dark/light) y `spec-sb-auth` (sesión de Supabase Auth). Las viejas `spec-task-view`/`spec-task-group` quedaron huérfanas en los navegadores con la baja de Planificación (inocuas, nadie las lee) — no para datos de negocio.
- Responsive but desktop-priority (used for screen sharing)

**Team/grupo:** no hay selector global de equipo — `loadAll()` trae todas las tablas completas una sola vez (sin `.eq('team', …)` en las queries) y cada sección filtra client-side sobre `D` con sus propios pills (ej. `PROJ_GROUPS` en Proyectos, `ticketFacets` en Tickets). Esta nota reemplaza una versión previa que describía tabs top-level "netTime"/"SPECManager" con filtro server-side — eso nunca se implementó así; el mecanismo real siempre fue por sección.

**Sections (nav order):** Resumen, Proyectos, Instalaciones, Tickets, Pedidos, **Actividades Equipo**, Historial.

**Auth:** la app entra por una pantalla de login (`#auth-gate`) contra Supabase Auth. Sin sesión no se renderiza nada (regla CSS `body:not(.authed)`, no depende de JS). `canEdit()` es la única fuente de verdad de permisos en la UI; cada handler de mutación además guardea con `requireAdmin()`. El enforcement real es RLS. El gate viejo (Netlify Identity + password `grupospec2025` hardcodeada) fue eliminado.

- Resumen: tablero del mes en curso — tickets + actividades del equipo, con fila secundaria de operaciones (ver "Resumen — tablero del mes")
- Proyectos: kanban + progress bar. **Scope toggle** (`activeProjectScope`, default `'activos'`, reset en `switchSection`): pills "Activos" / "Todos" sobre la tabla. "Activos" = solo `en_progreso`; "Todos" = `pendiente`/`en_progreso`/`en_revision`/`frenado`. **`completado` y `cancelado` nunca se muestran en esta tabla, en ninguna de las dos pestañas** — decisión explícita del usuario (2026-08-31): un proyecto completado no debe figurar más en la vista de Proyectos, ni siquiera en "Todos" (pese al nombre, no es literalmente "todos los estados"). `PROJECT_SCOPE_STATUSES` mapea cada scope a su lista de estados permitidos; `projectMatchesScope(p, scope)` es el único punto que decide inclusión. El filtro de grupo (netTime/SPECManager/SPEC Argentina) se aplica después, sobre el resultado ya filtrado por scope.
- Instalaciones: table, CRUD completo desde el frontend (crear, editar, eliminar — anon key con políticas RLS de escritura en `installations`; botón "Eliminar" en el modal de edición, solo visible en modo edit)
- Tickets: table + iframe to `https://n8n.vive-ia.com/webhook/zammad-dashboard`
- Pedidos: table
- **Actividades Equipo**: resumen de registros de tiempo del equipo técnico sincronizados desde Zoho (solo lectura, sync-only)
- Historial: status_log timeline — solo instalaciones

**`D` object:** `{ projects, installations, tickets, orders, log, activities }`

**⚠️ Paginación en `loadAll()` — bug real, corregido 2026-10-15.** Supabase/PostgREST limita cualquier `select()` sin paginar explícitamente a 1000 filas por request (no hay "sin límite" en el cliente JS). `tickets` ya supera las 3.400 filas y `team_activities` las 1.300 — sin paginar, `loadAll()` traía solo las 1000 más recientes por `updated_at`/`log_date` y **descartaba el resto en silencio, sin error** (PostgREST no avisa, simplemente trunca). Detectado porque el usuario reportó tickets de 2025 faltantes del cliente Unicon: 20 de sus 25 tickets tenían `updated_at` viejo y quedaban fuera de esas 1000 filas, invisibles en toda la sección (ni el filtro de período los salvaba — nunca llegaban a `D.tickets`). Fix: `fetchAllPaged(buildQuery, pageSize=1000)` pagina con `.range()` en loop hasta que una página vuelve con menos filas que `pageSize`; se usa para las 5 tablas que se cargan completas (`projects`, `installations`, `tickets`, `orders`, `team_activities`). `status_log` queda **deliberadamente sin paginar** (`.limit(200)`) — es a propósito, es el feed de "últimos movimientos" de Resumen/Historial, no todo el histórico. `buildQuery` se pasa como función (no como query ya armada) porque un builder de supabase-js resuelto no se puede reutilizar para pedir otra página.

### Theming (dark/light mode)

CSS variables in `:root` (dark defaults) overridden in `body.light`. Key variables:

```css
--card-b:  rgba(255,255,255,0.06)  /* dark */ / rgba(0,0,0,0.08)  /* light */
--row-b:   rgba(255,255,255,0.04)  /* dark */ / rgba(0,0,0,0.05)  /* light */
--pill-br: rgba(255,255,255,0.07)  /* dark */ / rgba(0,0,0,0.10)  /* light */
--t2:      #94AABF  /* dark */ / #4E6680  /* light */  — texto secundario
--t3:      #5B7A96  /* dark */ / #7B95AA  /* light */  — labels, headers de tabla, sec-label
```

All JS-generated HTML uses these variables in inline styles — never hardcode `rgba(255,255,255,...)` directly in template literals.

**Dates:** always absolute format `DD/MM/YYYY HH:mm` via `fmtDate(ts)` — never relative ("hace 2h").

**Tickets:** includes `zammad_id` and `zammad_number` columns. Stale ticket alert (red highlight + icon) when `last_contact_at` > 5 days ago.

- **Filtro de período** (`activeTicketPeriod`, default `'mes'`, no se resetea en `switchSection`): Hoy / Esta semana / Este mes / Mes anterior / Este año / **Desde · hasta** (2026-10-15, reemplazó a "3 meses"/"6 meses" — pedido explícito del usuario tras preguntar por tickets históricos de 2024, que existen en la base desde el 27/01/2022 pero no eran alcanzables desde ningún filtro de la UI). El rango custom usa `ticketDateFrom`/`ticketDateTo` (strings `YYYY-MM-DD`, sin reset en `switchSection`); solo se muestran con el período `'rango'` activo. `periodStart`/`periodEnd` parsean esas fechas con `T00:00:00`/`T23:59:59` explícitos (criterio anti-UTC: `new Date('YYYY-MM-DD')` parsea como medianoche UTC, que en AR retrocede un día) para no perder el primer/último día por timezone.
  - **Campo "híbrido" (2026-10-15, pedido explícito: "que sea seleccionable o escrita")**: `ticketRangeField()` renderiza, por cada fecha, un `<input type="text">` (formato `dd/mm/aaaa`, se puede tipear directo) con un `<input type="date">` nativo superpuesto e invisible (`opacity:0`) sobre el ícono de calendario a la derecha — clickear el ícono abre el date-picker del navegador, que al elegir una fecha dispara `setTicketDateFrom`/`setTicketDateTo` (reciben `YYYY-MM-DD` directo). Tipear en el campo de texto dispara `setTicketDateFromText`/`setTicketDateToText`, que parsean con `toDateInput()` + validan con `isValidISODate()` (rechaza fechas con formato válido pero inexistentes, ej. `31/02`) — si no es válida, `alert()` y no se aplica (se deja lo tipeado para corregir, sin re-render que lo borre). Elegir cualquiera de las dos vías cambia `activeTicketPeriod` a `'rango'` automáticamente (no hace falta clickear el pill aparte). El `<input type="text">` quedó en `width:106px` (antes `78px`, fix mismo día) — con `78px` el padding del ícono (`24px` a la derecha) + `box-sizing:border-box` global dejaban solo ~46px de texto, insuficiente para `dd/mm/aaaa` en Geist Mono 11px: se veía cortado (`01/01/2` en vez de `01/01/2025`).
- **Scope toggle** (`activeTicketScope`, default `'abiertos'`, reset en `switchSection`): pills "Abierto · Nuevo" / "Cerrados" / "Todos" sobre la tabla principal — reemplazan el badge estático que había antes. `ticketMatchesScope(t, scope)` es el único punto que decide inclusión por estado; `isTicketAbierto(t)` (basado en `STATUS_ABIERTOS = ['abierto','nuevo','open','new','pendiente']`) es la fuente de verdad de qué es "abierto" en toda la sección (KPIs, reconciliación, filtro). `'pendiente'` se agregó el 2026-09-17 para que coincida con la lista que ya usaba la reconciliación de huérfanos del workflow n8n (`Comparar y Preparar`) — antes el frontend no la tenía, así que un ticket en un estado "Pendiente..." de Zammad hubiera desaparecido de Abiertos en el dashboard aunque siguiera abierto en Zammad (no llegó a pasar en la práctica: ningún ticket tuvo ese estado literal hasta ahora, pero era una inconsistencia latente).
- **Filtros desplegables multi-selección (2026-11-30, pedido explícito)**: PRODUCTO / ESTADO / NIVEL / PROPIETARIO, en una segunda fila del sticky bar. Reemplazaron al `<select>` GRUPO (solo KPIs), a las pastillas de producto de la tabla y a los `<select>` de nivel/estado de cada tabla de análisis — todo eso quedaba desincronizado entre sí. Estado en `ticketFacets = { product, status, nivel, owner }` (arrays; vacío = "Todos"; **no** se resetea en `switchSection`, igual que el período) + `openMsel` (desplegable abierto; sí se resetea). `applyTicketFacets(list, except)` es el **único punto** que aplica los filtros y alimenta KPIs, tablas de análisis y tabla principal; `except` deja afuera una faceta para calcular los conteos de sus propias opciones (conteo facetado, sobre el período). Componente genérico `multiSelect(key, label, options, selected, dotColor)`: los handlers reciben **índice** (`mselToggle(key, i)`), no el valor, para que un nombre con comillas no rompa el atributo; listas de más de 8 opciones traen buscador que filtra en el DOM sin re-render (no pierde foco); se cierra con click afuera o Escape; `renderKeepingMselScroll()` conserva el scroll de la lista al tildar. La tabla principal sigue sin filtro de período (estado actual) + scope + buscador, como antes.
- **Productos de hardware separados (2026-11-30, pedido explícito)**: `ticketProductLabel()` devuelve `SPECManager Hardware` para todo producto SPECManager que contenga "hardware"/"reparacion" — incluye `SPECManager::Reparacion Hardware Laboratorio` (decisión explícita del usuario: Laboratorio va dentro, no aparte) — y `xTime Hardware` para `x-Time::Hardware`. Orden fijo en `TICKET_PRODUCTS`. **`Postmaster`** también pasó a tener etiqueta propia (antes caía en "Otro"; son ~2.240 tickets, casi todos históricos — verificado por SQL el 2026-11-30 junto con los valores reales de `group_name`: `x-Time::Hardware`, `SPECManager::Hardware`, `SPECManager::Reparacion Hardware Laboratorio`, `x-Time::Reparacion Hardware Laboratorio`, todos cubiertos). **Consecuencia:** "SPECManager" y "xTime" solos ya no incluyen sus tickets de hardware; para la familia completa se eligen ambas opciones en el desplegable. `productBadge()` usa la misma función (badge y filtro no pueden discrepar) y marca el hardware con un chip "HW"; el texto del badge va en `--t1` (antes hex claros fijos que no se leían en light mode). Fix de paso: el sort por columna Producto usaba `team || group_name` (el enum `team` primero) — ahora `group_name || team`.
- **Sin tickets de Pedidos**: el query de carga (`loadAll`) filtra `tickets` con `.not('group_name','ilike','%pedido%')` — excluye `Interno::Pedido` y cualquier variante futura con "pedido" en el producto Zammad. Los ~199 registros históricos (`Interno::Pedido`) y sus 35 `status_log` asociados se borraron de Supabase el 2026-08-04 (decisión explícita del usuario, no solo ocultamiento).

**Exportaciones (2026-10-20):** los 5 botones "CSV" (Proyectos, Tickets, Pedidos, Planificación [eliminada el 2026-11-30], Actividades Equipo) pasaron a **Excel real (.xlsx)** — pedido explícito del usuario. Usan SheetJS (`xlsx@0.18.5` desde cdnjs, script clásico en el `<head>`, expone `window.XLSX`) a través del helper único `downloadXlsx(filename, sheetName, headers, rows)` (ancho de columna automático, tope 60). Funciones renombradas `export*CSV` → `export*Excel`; el PDF no cambió. En Actividades la columna Horas ahora sale como número decimal (antes `h:mm` en texto) para que Excel pueda sumar. **Número de ticket:** Excel y PDF de Tickets usan `ticketNum(t)` = `zammad_number` (el mismo que muestra la tabla y Zammad) con fallback a `zammad_id`; antes exportaban `zammad_id` (id interno de Zammad, no coincide con el número que ve el usuario). Va como **string** a propósito: son 15 dígitos y Excel los redondearía si los tomara como número.

**Zammad iframe:** the dark KPI band at the top of Tickets section is an external iframe from n8n — its styling cannot be controlled from `index.html`.

**Select dropdowns:** all `<select>` and `<option>` have global CSS rules for dark/light contrast — never style options inline without matching both modes.

### Planificación — eliminada (2026-11-30)

✅ **Aplicado en Supabase el 2026-11-30** (corrido por el usuario en el SQL Editor, después del deploy de `221d5b3`). Verificado por SQL: `tasks` no existe, 0 `status_log` de tareas, sin la policy `admin insert status_log`, `tasks` fuera de la publicación realtime; el resto de `status_log` (1.219) y `tickets` (3.717) intactos.

Pedido explícito del usuario: "eliminar todo sobre Planificación (tablas, código, etc.)", **sin backup** (confirmado al preguntarle). Se sacó del frontend todo el módulo (tab, render, modal, handlers, exports, estado, `D.tasks`, carga y canal realtime). De `schema.sql` se sacaron la tabla `tasks`, sus índices y policies, y el bloque "HISTORIAL DE TAREAS"; en su lugar quedó el bloque **"ELIMINACIÓN DEL MÓDULO PLANIFICACIÓN"** (idempotente) que borra los `status_log` con `entity_type='task'`, la policy `admin insert status_log` (solo existía para el historial de tareas; n8n escribe con `service_role`), saca `tasks` de la publicación realtime y hace `DROP TABLE public.tasks`. El valor `'task'` del enum `entity_type` queda (Postgres no quita valores de un enum sin recrear el tipo; sin filas que lo usen es inocuo).

- **⚠️ Orden de aplicación:** primero el deploy del frontend nuevo, **después** el SQL. Al revés, el `index.html` viejo falla en `loadAll()` al pedir `tasks` y muestra "Error de conexión" a todos.
- Helpers que vivían en el módulo y se conservaron porque los usa otra sección: `dmy()` (campo Desde/Hasta de Tickets) y `jsArg()`.

### Actividades Equipo

- Tab "ACTIVIDADES EQUIPO" posicionado entre Pedidos e Historial.
- **Sin filtro de equipo** — el campo `team` no se filtra en la UI (siempre default `netTime`); Zoho clasifica el proyecto origen bajo el grupo "SPEC ARGENTINA", que no mapea limpio a netTime/SPECManager, así que la sección es transversal a todo el equipo técnico.
- Origen: proyecto Zoho Projects **"PR-17 .ACTIVIDAD EQUIPO TECNICO"** (id `1972504000000057737`, portal `grupospeclatam`). Las "categorías" que se ven (COMERCIAL_SOPORTE, REUNIONES_INTERNAS, PROYECTOS, SOPORTE_TICKETS, SOPORTE_INTERNO, PEDIDOS_REUNIONES, PEDIDOS_PREPARACION, PEDIDO_REMITOS, N/A, CAPACITACION, etc.) son **nombres de Tareas Zoho** dentro de ese proyecto — cada persona carga horas contra una de ellas.
- Tabla `team_activities`: solo lectura desde el frontend (usuario autenticado, desde el hardening RLS del 2026-09-03), escritura exclusiva vía service_role desde n8n — mismo modelo que `tickets`/`orders`. Sin CRUD manual, sin `status_log` (no hay máquina de estados en un registro de tiempo).
- Filtros: período (hoy/semana/mes/mes anterior/3m/6m/año/todo, sobre `log_date`), técnico (`user_name`, data-driven, sin lista canónica), categoría (`activity`, data-driven).
- KPIs: horas totales, registros, técnicos activos, categoría top del período/filtro activo.
- **Gráfico "HORAS POR CATEGORÍA": donut SVG interactivo agrupado**, no las ~17 categorías finas de Zoho. `activityGroup(cat)` colapsa esas categorías en 6 familias legibles (Comercial, Pedidos, Soporte, Proyectos, Reuniones, Otros) por prefijo/substring del nombre de Tarea Zoho — sin lista canónica de Zoho, todo lo que no matchea cae en "Otros". Con solo 6 slices un donut es legible (a diferencia de las ~17 categorías finas, que sí hubiesen sido ilegibles como pie — de ahí que la primera versión usara barras horizontales per skill `dataviz`).
  - Construcción: SVG hand-rolled con la técnica clásica de `stroke-dasharray`/`stroke-dashoffset` sobre `<circle>` dentro de `<g transform="rotate(-90 cx cy)">` (sin librería de charts, consistente con el resto de la app). Gap de 3 unidades de arco entre segmentos (`DONUT_GAP`), label central con horas totales que cambia a horas/%/registros del segmento en hover.
  - Interactivo: hover en un segmento del donut u en la leyenda resalta ese segmento (stroke-width +8, resto atenuado a 30% opacidad) y actualiza el label central; la leyenda dispara el hover del segmento vía `dispatchEvent(new Event('mouseenter'))` sobre el `<circle>` por `id` (`act-arc-{idx}`), así ambos disparadores comparten una sola implementación.
  - Color/orden **fijo por volumen global de cada grupo** (`buildGroupColorMap`, igual criterio que `buildActivityColorMap` para las categorías finas) — calculado sobre `D.activities` completo, no sobre `filtered`, así un grupo nunca cambia de posición/color al aplicar filtros, solo desaparece del donut si su total filtrado da 0.
  - El filtro de categoría (`activeActCategory`) sigue operando sobre las categorías **finas** de Zoho (sin cambios) — el agrupado es solo para el gráfico, no reemplaza el filtro.
- Tabla secundaria "por técnico" (horas totales, registros, categoría más frecuente) + tabla de registros individuales (fecha, técnico, categoría con badge de color, horas). **Sin columna de notas** en la tabla (se sacó por pedido explícito — quedaba mayormente vacía/truncada; el dato sigue existiendo en `team_activities.notes` y en el export CSV/PDF).
- **Tabla de registros individuales ordenable por columna**: headers FECHA/TÉCNICO/CATEGORÍA/HORAS son clickeables (`setActSort(field)`), togglean asc/desc con indicador ▲/▼ (`actSortField`/`actSortDir`, reseteados a `log_date`/`desc` en `switchSection`). `sortActivities()` es el único punto de ordenamiento — no usar `.sort()` inline en el render de esta tabla.
- Export CSV/PDF con el mismo template que Proyectos/Pedidos (`window._actividadesExportData`) — conserva la columna Notas aunque la tabla en pantalla ya no la muestre.

### Resumen — tablero del mes (rediseño 2026-11-30)

Pedido explícito: "más profesional, indicando las métricas principalmente de los tickets del mes y actividades de equipo". Decisión del usuario: proyectos/pedidos/instalaciones se mantienen como **fila secundaria**, no se eliminan.

- **Mes en curso** (`monthWindow()`). Toda comparación contra el mes anterior usa el **mismo tramo de días** (1→hoy vs 1→mismo día del mes anterior): un mes parcial contra uno completo daría siempre una "caída" engañosa. El delta (`deltaHtml`) es neutro a propósito (sin rojo/verde: más tickets no es bueno ni malo per se).
- **Gráficos de torta (2026-11-30, 2ª iteración — pedido explícito: "diferenciar con colores", "creados por día tipo torta", "gráficos más sencillos")**: reemplazaron a las columnas por día y a las barras horizontales. Componente único `donut(id, rows, opts)`: SVG con `stroke-dasharray`, hover (`dnHover`/`dnLeave`) que resalta el segmento y cambia el centro, leyenda con valor + % (la identidad nunca depende solo del color), máx. 8 segmentos vía `foldOthers()` (el resto → "Otros", gris). Filas con `link` → click llama `goTicketsWith(key, idx)`.
- **Tickets**: KPIs creados en el mes (+delta), resueltos de los creados (tasa), abiertos ahora (backlog, sin período), sin actividad +5 días y alta prioridad (estos dos en `--danger` con ⚠ si > 0). Cuatro tortas en grilla 2×2 (`.rs-grid2`): **estado** de los tickets del mes (`ticketStateGroup()` → Nuevos / Abiertos / Pendientes / Resueltos / Cerrados sin continuidad), **por producto** (mes), **abiertos por responsable** (estado actual) y **clientes** (mes, top 7 + Otros). Click en producto/responsable → `goTicketsWith`: resetea los desplegables, deja esa opción (para responsable, **todas** sus variantes crudas de login), período "Este mes" y navega a Tickets.
- **Actividades**: KPIs horas (+delta), registros, técnicos activos (+promedio c/u), horas de Soporte (% del total). Dos tortas: **horas por técnico** y **horas por tipo de actividad** (`activityGroup()` / `buildGroupColorMap()`, mismos colores que el donut de Actividades Equipo).
- **Paleta categórica `--c1`…`--c8` + `--c-none`** (en `:root` y `body.light`): la de la skill `dataviz`, validada con su `validate_palette.js` en dark y light. **El orden c1→c8 es el mecanismo anti-daltonismo** (los pares adyacentes en ese orden se distinguen; otro orden falló la validación — ej. naranja↔verde ΔE 3.2 en deutan). Por eso cada entidad tiene un **slot fijo** y la torta dibuja en orden de slot, no de volumen:
  - Productos (`TICKET_PROD_COLOR` + `TICKET_PROD_SLOT_ORDER`): xTime c1, Postmaster c2, xTime Hardware c3, Interno c4, SPECManager Hardware c5, netSync c6, SPECManager c7, Hardware c8, Otro gris. Mismos colores en badges y en el desplegable de Tickets (`color-mix()` para los fondos, porque son variables CSS y concatenar alfa hex no funciona).
  - Personas (`PERSON_COLOR` + `PERSON_ORDER`): Pablo c1, Gustavo c2, Humberto c3, Nazareno c4, Guido c5, otros c7, Sin asignar gris — **el mismo color en tickets y en actividades**. `personName()` unifica logins de Zammad (`hnavarro`, `nsanchez@grupospec.com`…, vía `PERSON_ALIAS`) y mayúsculas de Zoho (`Gustavo ERNESTO`); se usa también en la columna Propietario y en el desplegable de Tickets (el valor filtrado sigue siendo el login crudo). Un login desconocido (ej. `llucyk`) se muestra tal cual.
  - `ACT_COLORS` (familias de actividad) también pasó a `--c1…--c6`; de paso se arregló `categoryBadge()`, que concatenaba `22` a una variable CSS (fondo inválido, no se veía).
- **Operaciones**: 5 tiles clickeables (proyectos activos, avance promedio **solo de activos** — antes promediaba también completados/cancelados —, pedidos activos, instalaciones pendientes, ítems frenados) + "ÚLTIMOS MOVIMIENTOS — INSTALACIONES" (últimos 4).
- Tooltip único `#viz-tip` delegado en `document` para todo elemento con `data-tip` (sobrevive a los re-render sin re-enganchar listeners). Estilos en clases `.rs-*` / `.hbar-*` del `<style>` (dark + light), no inline.
- Probado con un harness local (mismo `index.html` con el cliente de Supabase reemplazado por datos simulados vía importmap) en Chrome headless, dark y light. No probado contra datos reales en esta sesión.

### Historial — solo instalaciones

- **Historial**: hardcodeado a `entity_type === 'installation'`. Sin filtros de tipo (HIST_TYPES eliminado). Solo tiene buscador de texto en notas.
- `filterEntity` y `setHistFilter` no existen en el código — fueron eliminados.
- `status_log` en la DB contiene solo registros de instalaciones (limpieza realizada vía MCP Supabase).

## n8n Workflows (on n8n.vive-ia.com)

| Workflow | ID | Trigger | Target tables |
|---|---|---|---|
| `zammad-sync-supabase` | `votsdMSzgAHnTSA0` | Cron 4h (nodo "Cron 4hs") | `tickets`, `status_log` |
| `zoho-projects-sync-supabase` | `bbnieKNegHRGrfvF` | Cron 4h (nodo "Cron 4hs") | `projects`, `orders`, `status_log`, `team_activities` |
| `telegram-status-update` | `SjD5aAOWywPS92eM` | Telegram voice/text | `installations` + `status_log` |

URLs:
- https://n8n.vive-ia.com/workflow/votsdMSzgAHnTSA0
- https://n8n.vive-ia.com/workflow/bbnieKNegHRGrfvF
- https://n8n.vive-ia.com/workflow/SjD5aAOWywPS92eM

> **Nota:** El workflow de Telegram sigue activo en n8n y escribe en Supabase. El frontend ya no muestra datos específicos de Telegram (se eliminó la lógica de `telegram_voice` del frontend). **⚠️ A verificar (2026-10-19):** al auditar por MCP, `SjD5aAOWywPS92eM` respondió "no encontrado / sin permiso" y no aparece buscando por nombre ni por descripción — puede haberse borrado/renombrado o no estar expuesto a MCP. Si se confirma que ya no existe, sacar la fila de la tabla y la sección "Telegram Workflow — Detalles".

### Alerta de fallos de los syncs (2026-10-19)

Workflow `Alerta fallos - Syncs Dashboard` (`asci4D2EIDb1Zms0`, carpeta SPEC, tag PRD): **Error Trigger → "Armar aviso" (Code) → Telegram**. Manda un mensaje a Pablo con el nombre del workflow, el nodo que falló, el mensaje de error y el link a la ejecución. Es el `errorWorkflow` de `zoho-projects-sync-supabase` y `zammad-sync-supabase`.

- **Canal:** bot `Pablo_Asistente` (credencial `b3s9LWVs7UIG0UlY`) → chat privado de Pablo `7014749610` — el mismo par que ya usa el workflow "VIVE-IA - Formulario de Contacto v2" para avisarle fallos.
- **Por qué se creó:** el corte del 22/09–19/10 (ver "Incidente 2026-10-19") duró ~4 semanas sin que nadie se enterara. Esos workflows apuntaban a `registros_errores` (`sk9H8ZrIDu0qAtwK`, genérico, tag TEST, **no expuesto a MCP** así que no se pudo auditar qué hace), que en la práctica no avisaba. **El setting `errorWorkflow` admite UN solo workflow**: al apuntar los syncs a la alerta nueva, dejaron de reportar a `registros_errores`. Para revertir: `setWorkflowSettings { errorWorkflow: "sk9H8ZrIDu0qAtwK" }` en cada uno.
- **Comportamiento:** avisa en cada corrida fallida — con el cron cada 4 h, una falla persistente genera ≈6 avisos por día hasta que se arregle (a propósito: que no se pierda). Los timeouts transitorios de Supabase (ej. el 12/09) también van a avisar.
- **Cómo se probó (receta):** un workflow con Error Trigger **no se puede ejecutar a mano por MCP** ("no trigger that can be executed in manual mode"), y `test_workflow` pinnea los nodos con credencial (no manda nada real). Prueba real: workflow descartable con Schedule Trigger + Code que hace `throw`, `errorWorkflow` apuntando a la alerta, publicado y corrido con `executionMode: "production"` (los manuales **no** disparan el error workflow) → la alerta corrió 0,6 s después y Telegram confirmó la entrega (`ok: true`). El descartable se archivó.
- **No cubre:** un sync que **no corre** (workflow desactivado, n8n caído, cron roto) — el Error Trigger solo salta cuando una ejecución arranca y falla. Para eso haría falta un "watchdog" aparte que compare el `max(updated_at)` de las tablas contra la hora actual.
- Gotcha de edición: `errorWorkflow` es un setting del workflow, no de la versión — `publish_workflow` devuelve el mismo `activeVersionId` y aun así queda efectivo (verificado con `get_workflow_details`).

## Current Status

- `index.html` — ✅ completo. Sin servicios, sin Telegram en frontend. Anon key hardcoded. Branding Grupo SPEC (Plus Jakarta Sans, paleta corporativa, logo via `logo.png`). Light/dark toggle, fechas absolutas, columna zammad_id + zammad_number, stale ticket alerts, CSS variable theming completo. Resumen e Historial filtrados a instalaciones. Login con Supabase Auth. Sección ACTIVIDADES EQUIPO (solo lectura) con KPIs, barras horizontales por categoría, filtros período/técnico/categoría, tabla por técnico y export CSV/PDF — ✅ sincronizando datos reales desde Zoho (755 registros del año en curso al 2026-07-22).
- `schema.sql` — ✅ idempotente (IF NOT EXISTS + DO $$ EXCEPTION en enums/policies). Sin tabla services. Migraciones idempotentes: `nivel_soporte`, `time_unit`, `zammad_number` en tickets. **RLS reescrita 2026-09-03**: las 8 tablas del dashboard pasaron de lectura/escritura `public`/`anon` a `authenticated`, con escritura de `tasks`/`installations` gateada por `public.is_admin()`. Tabla `profiles` (roles admin/viewer) + trigger `on_auth_user_created` + `is_admin()` (SECURITY DEFINER) ✅ aplicados y verificados en Supabase. `team_activities`, `projects`, `tickets`, `orders`, `status_log`: solo lectura autenticada, escritura vía `service_role`/n8n (sin cambios de comportamiento, solo de rol requerido).
- `logo.png` — ✅ en raíz del proyecto.
- Supabase MCP — ✅ configurado en `.mcp.json` (`osnttxgmsfudghinxfat`).
- n8n MCP — ✅ configurado en `.mcp.json` via HTTP transport (`https://n8n.vive-ia.com/mcp-server/http`).
- `zoho-projects-sync-supabase` — ✅ funcionando (recuperado el 2026-10-19 tras ~4 semanas caído, ver "Incidente 2026-10-19"). Proyectos, pedidos y actividades sincronizando (conteos varían con el tiempo, ver Supabase para el número actual). Cron 4h activo (a los :30 de cada 4ta hora, desde que se editó el 21/09). Comparación case-insensitive. Paginación milestones cubre índices 1–601. Mayoría de proyectos activos con `next_step`.
- `telegram-status-update` — ✅ activo y testeado. Crea Y actualiza instalaciones. Credencial: `Team_Spec` (Telegram API).
- `zammad-sync-supabase` — ✅ activo y sincronizando (contradice la nota vieja de "credencial no creada" — la credencial `Zammad API` ya existía y el workflow lleva corriendo un buen tiempo; 3.201 tickets en Supabase al 2026-09-03, desde el 27/01/2022 — no desde 2018 como decía una nota vieja, verificado por SQL directo). Ampliado el 2026-08-04: además de abiertos/nuevos/pendientes, trae tickets cerrados en los últimos 7 días con su estado real de Zammad (ver "Zammad Sync — Estado Detallado"), y excluye tickets `Interno::Pedido` (y similares) de raíz. **El filtro de período del frontend solo llega hasta "Este año"** — el histórico 2022-2025 existe en la DB pero no es accesible desde la UI del dashboard, solo consultando Supabase directo. **Fix 2026-09-17**: el campo "Producto" de Zammad ahora se toma tomando el último valor cuando llega multi-valor (ver "Fixes aplicados al workflow" abajo) — corrigió un desfasaje de conteo de tickets Abiertos entre Zammad y el dashboard (SPECManager y xTime, 1 ticket cruzado entre ambos) reportado por el usuario y verificado con SQL antes/después.
- Netlify deploy — ✅ auto-deploy conectado al repo de GitHub (push a `master` publica solo, sin `netlify.toml`).

## Zoho Sync — Estado Detallado

### Lo que funciona
- `Fetch Proyectos Zoho` → 21 proyectos activos (API **legacy** `restapi`, un solo item `{ projects: [...] }` — migrado el 2026-10-19, ver "Incidente 2026-10-19" abajo)
- `Normalizar Proyectos Zoho` → 20 items con team detection por grupo
- Flujo completo de proyectos: fetch → normalizar → buscar en Supabase → comparar → crear/actualizar → log
- `Fetch Pedidos Zoho` → endpoint `/milestones/` con scope `ZohoProjects.milestones.READ` ✅
- `Normalizar Pedidos Zoho` → filtra hitos activos con prefijo `H-`, lee `resp.milestones` y `status_det.name`
- Flujo completo de pedidos: fetch → normalizar → buscar en Supabase → comparar → crear/actualizar → log

### `next_step` — fixes aplicados
- Campo correcto: `created_time_long` (no `time_long` — ese campo no existe en la respuesta Zoho)
- **`Extraer next_step`**: agrupa comentarios por `pairedItem.item` (no por `c.project.id` — ese campo no siempre está embebido en el comentario). `pairedItem` es el índice del item en `Preparar URL Comentarios` que originó ese fetch de comentarios.
- **`Preparar URL Comentarios`**: selecciona la tarea "Seguimiento" más reciente que esté abierta usando `segTasks.slice().reverse().find(openTask)` — no la primera (`tasks.find()`). Crítico para proyectos con múltiples tareas "Seguimiento" históricas (ej. RECKITT BENKISER).
- Fallback cuando no hay "Seguimiento" abierto: última "Seguimiento" encontrada → `tasks[0]` → null
- Proyectos sin `next_step` (esperado): ADIUM-ACCESOS no tiene tarea "Seguimiento" en Zoho; HONDA y KIMBERLY CLARCK tienen "Seguimiento" pero sin comentarios.

### Incidente 2026-10-19 — Zoho dio de baja la API v3 de proyectos (sync caído ~4 semanas)

**Síntoma:** la sección Actividades Equipo mostraba 0 registros en "Este mes" (reportado por el usuario). **Causa:** desde el 22/09 el workflow fallaba en cada corrida, a los ~0,3 segundos, en el primer nodo `Fetch Proyectos Zoho` (`400 URL_RULE_NOT_CONFIGURED`): Zoho dejó de servir `/api/v3/portal/.../projects`. Nadie lo vio porque el workflow no se había editado — fue un cambio del lado de Zoho.

**Por qué cayó TODO y no solo proyectos:** el Cron dispara tres ramas en paralelo (proyectos, pedidos, actividades) y en n8n un error sin `onError` en cualquier nodo **aborta la ejecución completa**: el nodo de proyectos fallaba primero y las otras dos ramas quedaban en cola sin ejecutarse nunca, aunque sus propias llamadas (milestones, time logs) funcionaban perfecto. Por eso `orders`, `team_activities` y `projects` dejaron de escribir a la vez. **Lección:** un nodo fetch crítico sin `onError: continueRegularOutput` puede tumbar ramas independientes — si se agregan ramas nuevas a este workflow, evaluar ese setting o separarlas en workflows distintos.

**Cómo se diagnosticó** (sirve de receta): se creó un workflow temporal con 6 nodos HTTP (solo lecturas, `neverError`) usando la credencial `Zoho_project` y se probó cada URL por separado — `test_workflow` **no sirve para esto** (pinnea los nodos HTTP, no hace pedidos reales). Resultado: v3 ❌, `restapi` projects ✅, milestones ✅, time logs ✅. El workflow temporal se archivó después.

**Fix:** `Fetch Proyectos Zoho` → `restapi` (ver "Zoho API — Notas") y `Normalizar Proyectos Zoho` adaptado al formato legacy. Paridad verificada campo por campo contra lo ya guardado en Supabase (grupo, responsable, cliente, estado, %) antes de publicar. Tras publicar + correr a mano (ejecución 13829): `team_activities` 1.340 → 1.566 (123 registros de octubre), `orders` 59 → 67, `projects` 35 → 38.

**Efectos colaterales esperados de la recuperación:** (1) la reconciliación de huérfanos cerró como `completado` los proyectos que se completaron/archivaron en Zoho durante el apagón (HONDA - Molinete Comedor, MEGATLON - Migración). (2) `HOLCIM MEXICO - Centro de distribución y Depósitos` quedó duplicado: Zoho le agregó tildes al nombre en el medio, y como `Comparar Proyectos` empareja **por nombre** (case-insensitive, no por `_zoho_id`), creó una fila nueva y cerró la vieja sin tildes (queda oculta, `completado`). Inofensivo para la UI, pero es una limitación conocida del match por nombre.

### Estado de proyectos — bug crítico resuelto (2026-08-31)
Detectado porque proyectos ya completados en Zoho (ej. HONDA - Contratas Capacitacion, SECCO - QA) seguían mostrándose "En progreso · 100%" indefinidamente en el dashboard.

Dos bugs combinados en `Normalizar Proyectos Zoho` / `Comparar Proyectos`:
1. **Mapeo de estado leía el campo equivocado**: `statusKey = p.project_type`, pero `project_type` en la respuesta de Zoho **siempre vale `"active"`** (no es el estado, es un campo de categoría). El estado real vive en `p.status.name`. Resultado: todo proyecto se creaba/actualizaba como `en_progreso` sin importar su estado real.
2. **Sin reconciliación de huérfanos**: el fetch usa `?status=active`, que deja de devolver un proyecto una vez completado en Zoho. A diferencia de `Comparar Pedidos` (que sí cierra milestones huérfanos), `Comparar Proyectos` no tenía esa lógica — el registro quedaba congelado para siempre en Supabase.

**Fix aplicado:**
- `Normalizar Proyectos Zoho` ahora lee `p.status.name` (lowercased) contra un mapa de los 7 estados reales configurados en este portal de Zoho (documentados en la descripción HTML del proyecto FERRING - DEPOSITOS): `activo`/`en curso` → `en_progreso`, `en prueba` → `en_revision`, `retrasados`/`en espera` → `frenado`, `completado`/`completada` → `completado`, `cancelado`/`cancelada` → `cancelado`. Fallback: `p.is_completed ? 'completado' : 'pendiente'`.
- `Comparar Proyectos` agrega reconciliación de huérfanos (mismo patrón que `Comparar Pedidos`): cualquier proyecto en Supabase con estado no-cerrado que Zoho ya no devuelve en el fetch se marca `completado` con `progress_pct: 100`.
- Corrida manual post-fix (ejecución 12810) corrigió 8 proyectos de una vez: SECCO - QA, FERRING - DEPOSITOS, ADIUM - ACCESOS, SEABOARD (remapeo directo) + SV-BAGO, GC GESTION - ACCESOS, HONDA - Contratas Capacitacion, SV-STINE SEED (huérfanos → completado).
- **Pendiente, no crítico**: el flujo normal de update de proyectos no setea `updated_at` (solo los huérfanos lo hacen) — la columna queda con la fecha del último campo que sí se actualizó, no sirve como "última sincronización" real.

### Team detection (proyectos)
El grupo del proyecto en Zoho determina el equipo. Grupos conocidos:
- **netTime**: "netTime 6", "netTime Lite", "netTime One", "SPEC ARGENTINA"
- **SPECManager**: grupos que contengan "specmanager" (confirmar nombres exactos)

El normalizer lee `p.group_name || p.group || p.groups[0]?.name` y deja `_group_name` en el output para debugging.

### Pedidos — Milestones de Zoho
Los "pedidos" son **milestones** (hitos con prefijo "H-") en el proyecto GESTION_PEDIDOS, no tasks regulares.
- Endpoint activo: `GET https://projectsapi.zoho.com/restapi/portal/grupospeclatam/projects/1972504000000679075/milestones/`
- Credencial `Zoho_project` tiene scope `ZohoProjects.projects.READ,ZohoProjects.tasks.READ,ZohoProjects.milestones.READ`
- El normalizer lee `resp.milestones`, filtra `status_det.name !== 'completed'` y nombre con `/^H-/i`
- Status de Zoho milestones viene en `status_det.name` (ej. "Completed", "Open") — no en `status.type`
- **Paginación crítica**: Zoho devuelve milestones en orden cronológico (más antiguos primero). Los milestones completados ocupan los índices 1–400; los activos empiezan cerca del índice 401. `Preparar URLs Pedidos` genera 8 URLs cubriendo índices 1–601 más un intento con `?flag=open`. `Fetch Pedidos Zoho` tiene `continueRegularOutput` por si `?flag=open` retorna 400.
- `Comparar Pedidos` usa `.toLowerCase()` en ambos lados para evitar duplicados por variaciones de capitalización.

### Zoho API — Notas importantes
- **⚠️ API v3 de proyectos (`/api/v3/portal/.../projects`) está DADA DE BAJA** (verificado 2026-10-19: responde `400 URL_RULE_NOT_CONFIGURED · "Given URL is wrong"` con y sin `?status=active`). No volver a usarla. Todo el workflow usa el formato `restapi` (legacy), que sigue andando.
- **Fetch Proyectos**: `GET https://projectsapi.zoho.com/restapi/portal/grupospeclatam/projects/?status=active&index=1&range=100` — devuelve **un solo item** `{ projects: [...] }` (no un item por proyecto como hacía v3). Mapeo de campos legacy en `Normalizar Proyectos Zoho`: `group_name` (string), `custom_status_name` (estado real: "Activo"/"En curso"/…; `status` a secas vale siempre `"active"`), `project_percent` (string), `owner_name`, `id_string` (usar este, `id` pierde precisión por ser float), y el **cliente va dentro de `custom_fields`**: `[{ "CLIENTE": "..." }, ...]`. El normalizador acepta también el formato v3 por si Zoho vuelve a cambiar.
- **Fetch Pedidos**: `GET https://projectsapi.zoho.com/restapi/portal/grupospeclatam/projects/1972504000000679075/milestones/`
- **Portal**: `grupospeclatam` | **Proyecto GESTION_PEDIDOS ID**: `1972504000000679075`
- Parámetros `?status=active` / `?status=open`: la nota vieja decía que daban 400 en ambos endpoints — **ya no es cierto para `restapi/.../projects/`**: `?status=active` funciona (verificado 2026-10-19, y sin el parámetro devuelve el mismo set de 21 activos; `?status=archived` lista los archivados aparte, 100+). Sigue sin servir en milestones.

### Actividades Equipo — Time Logs de Zoho

Rama nueva (agregada 2026-07-22) dentro del mismo workflow `zoho-projects-sync-supabase`, colgando del mismo Cron. **✅ Activa y sincronizando datos reales** (verificado 2026-07-22: 755 registros, 5 técnicos, 14 categorías, desde 02/01/2026 hasta la fecha).

- **Endpoint:** `GET /restapi/portal/grupospeclatam/projects/1972504000000057737/logs/` — Time Tracking API de Zoho Projects, no la de tasks/milestones. Parámetros usados (todos necesarios, la API tira `400 — "Input Parameter Missing"` (código 6831) si falta cualquiera):
  - `view_type=custom_date`
  - `date=MM-DD-YYYY` (hoy) — **requerido incluso usando `custom_date`**, la doc no lo deja claro pero la API lo exige igual.
  - `custom_date={"start_date":"MM-DD-YYYY","end_date":"MM-DD-YYYY"}` (URL-encoded con `encodeURIComponent(JSON.stringify(...))` — con las keys quotadas; la variante sin comillas tipo objeto JS rompe el request con un 400 de gateway, no llega a la capa de API)
  - `users_list=all`
  - `bill_status=all` — **en minúscula**. `All` (con mayúscula, como lo documenta la ayuda de Zoho) también tira 6831. Esto costó varias vueltas de debugging.
  - `component_type=task` — las categorías (COMERCIAL_SOPORTE, etc.) son nombres de Tareas Zoho, así que `task` alcanza.
  - `index=N&range=200` para paginación.
- **Scope OAuth:** requiere `ZohoProjects.timesheets.READ`, agregado a la credencial `Zoho_project` el 2026-07-22 (re-autorización manual, ya hecha — ✅ resuelto).
- **Nodos:** `Fetch Estado Actividades` (Supabase, `max(log_date)` de `team_activities`) → `Preparar Ventanas Actividades` (Code: decide backfill vs. ventana incremental) → `Fetch Time Logs Zoho` (HTTP, per-item sobre las URLs generadas, `onError: continueRegularOutput`) → `Normalizar Actividades Zoho` (Code: aplana `timelogs.date[].tasklogs[]`, `hours = total_minutes/60`) → `Buscar Actividades Supabase` (getAll, `executeOnce`) → `Agrupar Actividades Supabase` (Aggregate) → `Comparar Actividades` (Code: dedupe por `zoho_log_id`, decide create/update) → `Actividad nueva o existente?` (IF) → `Actualizar Actividad` / `Crear Actividad` (Supabase).
- **⚠️ Gotcha de n8n MCP importante:** al crear nodos con `addNode` via el MCP de n8n, propiedades de nodo como `onError`, `alwaysOutputData` y `executeOnce` **no se guardan** si se las pasa dentro del objeto `node` — el schema de `addNode` no las acepta ahí (se silencian sin error). Hay que setearlas aparte con una operación `setNodeSettings` después de crear el nodo. Nos mordió dos veces acá: `Fetch Estado Actividades`/`Buscar Actividades Supabase`/`Agrupar Actividades Supabase` quedaron sin `alwaysOutputData`, y como Supabase `getAll` sobre una tabla vacía devuelve 0 filas, **n8n no ejecuta los nodos siguientes cuando un nodo entrega 0 items** — toda la rama corría "success" pero no escribía nada, sin ningún error visible. Si se agregan más nodos a este workflow (u otros) vía MCP, verificar siempre estas 3 propiedades con una llamada separada de `setNodeSettings`, no asumir que `addNode` las tomó.
- **Backfill vs. incremental:** si `team_activities` está vacía, genera ventanas de 6 meses (tope de la API) cubriendo **solo el año en curso** (decisión 2026-07-22, para que la primera corrida tarde ~30s en vez de +20 min escaneando 6 años de historial) × hasta 3 páginas de `range=200` cada una. Si ya hay datos, una sola ventana desde el último `log_date` sincronizado (con 3 días de margen) hasta hoy. **Pendiente si se quiere:** ampliar el backfill inicial a todo el histórico de Zoho (antes de 2026) — hoy la lógica de "backfill completo" solo cubre el año actual, no el histórico completo del proyecto.
- Sin nodo de `status_log` — los registros de tiempo no tienen máquina de estados.

## Zammad Sync — Estado Detallado

Workflow `zammad-sync-supabase` (`votsdMSzgAHnTSA0`). ✅ Activo, corriendo cada 4h (nodo "Cron 4hs"). La nota histórica de "pendiente de credencial" era incorrecta/desactualizada — la credencial `Zammad API` ya está creada y el workflow lleva tiempo sincronizando (3.201 tickets en Supabase al 2026-09-03, desde el 27/01/2022 — de un backfill histórico anterior a esta documentación; la nota vieja decía "desde 2018", corregido tras verificar por SQL directo).

### Conexión Zammad
- **Host:** `190.210.223.60` (IP directa, SSL con SNI `soporte.grupospec.com.ar`)
- **Token:** en n8n Credentials Store como `Zammad API` (Header Auth: `Authorization: Token token=...`)
- **rejectUnauthorized:** `false` (certificado self-signed o mismatch de hostname)

### Buscar Tickets Zammad — lógica actual (ampliada 2026-08-04)
El nodo `Buscar Tickets Zammad` es un Code node con HTTPS nativo (no HTTP Request node). Hace **dos** fetches y los combina (dedupe por `id` via `Map`):

1. **Abiertos/nuevos/pendientes** (igual que antes):
   - `GET /api/v1/ticket_states` → obtiene todos los estados con `state_type_id`
   - Filtra estados con `state_type_id` en `{1, 2, 3, 4}` (1=new, 2=open, 3=pending reminder, 4=pending action)
   - Query ES: `state_id:X OR state_id:Y OR ...`
   - Fallback si `/api/v1/ticket_states` falla: usa IDs `[1, 2, 3, 4]` directamente
2. **Cerrados recientes** (nuevo): estados con `state_type_id === 5` (closed), query `(state_id:X OR ...) AND close_at:>=<hoy-7d>`. Objetivo: que el ticket llegue a Supabase con su **estado real de Zammad** (ej. "Cerrado con exito", "Cerrado sin continuidad") en vez de depender solo del fallback genérico `'cerrado'` de "Comparar y Preparar". `CLOSED_WINDOW_DAYS = 7` da margen sobre el cron de 4h por si una corrida falla.
   - **El filtro `close_at:>=` de Zammad/ES no es 100% preciso** — probado en vivo (`test_workflow` + `get_execution`, ejecuciones 12381–12385): sobre ~24 tickets cerrados en la ventana, colaron 2 tickets cerrados en 2024 y reabiertos/vueltos a cerrar meses atrás. Por eso el código **re-filtra en JS** después del fetch (`t.close_at || t.last_close_at || t.updated_at` contra el cutoff) en vez de confiar ciegamente en el query engine.
   - Nota aparte: por la misma imprecisión del motor de búsqueda, la query de **abiertos** a veces también devuelve algún ticket ya cerrado — no es un problema real porque el código siempre usa el `state` que trae la respuesta de la API, nunca asume el estado a partir de qué query lo devolvió.
- Paginación: hasta 10 páginas de 100 tickets por cada fetch (`/api/v1/tickets/search?query=...&expand=true&per_page=100&page=N`)
- Maneja ambos formatos de respuesta: array directo Y `{assets: {Ticket: {...}}}`

**Motivo del Code node:** el nodo HTTP Request de n8n no permite `rejectUnauthorized: false` ni SNI custom — necesario porque Zammad está en IP directa con certificado para otro dominio.

### Fixes aplicados al workflow

**Normalizar Tickets Zammad:**
- `product` en Zammad llega como array JSON (`["x-Time"]`) — se extrae tomando el **último** elemento del array (`Array.isArray(rawProducto) ? rawProducto[rawProducto.length-1] : rawProducto`).
  - **Fix 2026-09-17** (antes se tomaba `rawProducto[0]`, el primero): el campo "Producto" de Zammad es en el fondo multi-selección, y un ticket puntual (`#202609013500053`) tenía **dos valores cargados a la vez** (`x-Time::Reparacion Hardware Laboratorio` y `SPECManager::Reparacion Hardware Laboratorio`). Tomar el primero lo dejaba pegado en `x-Time` para siempre — como el array llega idéntico en cada corrida, el diff de `Comparar y Preparar` nunca detectaba cambio, así que **ni resincronizar a mano lo corregía**. El último elemento coincide con lo que Zammad muestra como valor vigente en la UI. Motivo de que apareciera: causaba que el conteo de "Abiertos" de SPECManager diera 1 de menos y el de xTime 1 de más — detectado porque el usuario comparó a mano contra los badges del sidebar de Zammad. Verificado sobre los 113 tickets abiertos al momento del fix: era el único caso con producto multi-valor.
- `mapTeam()` convierte el producto Zammad al enum `team_name` de Supabase:
  - `specmanager` → `SPECManager`
  - `spec argentin` → `SPEC Argentina`
  - resto (x-Time, xTime, netSync, Postmaster) → `netTime`
- Se preservan dos campos: `team` (enum, para Supabase) y `group_name` (valor original de Zammad, para display en frontend)
- `stateName`, `groupName`, `priorityName` se extraen con fallback string si Zammad devuelve objeto en lugar de string
- **Excluye tickets de Pedidos (2026-08-04)**: `if (/pedido/i.test(teamRaw)) continue;` antes de mapear — descarta `Interno::Pedido` y cualquier producto Zammad que contenga "pedido" (case-insensitive), tanto abiertos como cerrados. Motivo: no son tickets de soporte, son notificaciones operativas de pedidos que ensuciaban las métricas. Se aplica en el punto de entrada (antes de comparar/crear/actualizar), así nunca llegan a Supabase — no depende de un filtro downstream.

**Comparar y Preparar (reconciliación de tickets cerrados):**
- Fallback de seguridad para cierres que la ventana de 7 días de "Buscar Tickets Zammad" no capturó: compara tickets abiertos en Supabase contra los IDs fetcheados en esta corrida
- Si un ticket estaba abierto en Supabase pero no aparece en el fetch → se marca `status: 'cerrado'` (genérico, sin el estado real de Zammad — para eso está el fetch de cerrados recientes de arriba)

**Insertar Status Log:**
- Credencial: `CEO_vive_Supabase` (ID: `5wD9YEVcOOK8Xchb`)
- Campo `id` NO se setea — es UUID auto-generado por Postgres
- `entity_id` = `$("Comparar y Preparar").item.json._supabase_id`
- Campos: `entity_type` → "ticket", `team`, `previous_status`, `new_status`, `source` → "zammad_sync"

### team vs group_name en tickets
- `team` → enum válido para Supabase (`netTime` / `SPECManager` / `SPEC Argentina`)
- `group_name` → nombre original del producto Zammad (`x-Time`, `SPECManager`, `netSync`, etc.)
- El frontend siempre lee `group_name` para tabs y badges: `ticketProductLabel(t.group_name || t.team)`
- **Dato de calidad conocido, no resuelto:** 5 tickets (`group_name`/`team` = `Interno`) tienen el valor literal `'["Interno"]'` (string con corchetes y comillas) en vez de `'Interno'` — bug histórico de una corrida donde el array JSON de `product` no se desempaquetó antes de guardar. No afecta la lógica actual (`Array.isArray` ya lo maneja bien desde hace tiempo), son solo residuos viejos.

### Versión activa vs. draft en n8n — gotcha importante
`update_workflow` (MCP) guarda el **draft** (`versionId`), pero el cron corre sobre la **versión activa** (`activeVersionId`) — son campos distintos en `get_workflow_details` y pueden divergir. Al editar este workflow (o cualquiera activo) vía MCP: after `update_workflow`, hay que llamar `publish_workflow` explícitamente para que los cambios lleguen a producción — si no, el draft queda testeable con `test_workflow`/`execute_workflow` pero el cron sigue corriendo el código viejo indefinidamente, sin ningún error visible. Nos pasó el 2026-08-04 al ampliar este mismo workflow.

## Telegram Workflow — Detalles

El workflow `telegram-status-update` (`SjD5aAOWywPS92eM`) soporta voz y texto. Flujo:

1. Transcribe audio (Whisper) o toma texto directo
2. Fetch de todas las entidades de Supabase → contexto para el LLM
3. GPT-4.1-mini parsea la transcripción y devuelve JSON con `action: "create" | "update"`, `entity_type`, `confidence`, campos de instalación, etc.
4. Si `confidence >= 0.5`: crea o actualiza
5. Si `confidence < 0.5`: pide aclaración por Telegram

### Creación de instalaciones por voz
Solo las instalaciones se pueden **crear** por voz/texto. Proyectos, tickets y pedidos solo se actualizan.

Campos que extrae el LLM para instalaciones nuevas:
- `client` — nombre del cliente
- `description` — qué se instala
- `technician` — quién lo hace (default: "Sin asignar")
- `scheduled_week` — cuándo está agendado
- `team` — default: "netTime"

### Bug resuelto: `entity_id` null en creaciones
Al crear una instalación nueva, el LLM devuelve `entity_id: null` (el registro no existía aún). El nodo `Insertar Status Log` usaba ese null → error de constraint.

**Fix aplicado:** `entity_id` en `Insertar Status Log` ahora usa:
```
={{ $json.id || $("Parsear Respuesta LLM").item.json.entity_id }}
```
`$json.id` proviene del nodo de Supabase anterior (Crear/Actualizar Instalacion o Actualizar en Supabase), que siempre devuelve el UUID del registro afectado.

## Credenciales n8n (resumen)

| Credencial | ID | Tipo | Workflow |
|---|---|---|---|
| `Zoho_project` | `NOU6b5QLMtHeOXgm` | OAuth2 genérico | `zoho-projects-sync-supabase` — ✅ scope `ZohoProjects.timesheets.READ` agregado 2026-07-22 (re-autorizado manualmente) |
| `Team_Spec` | — | Telegram API | `telegram-status-update` |
| `CEO_vive_Supabase` | `5wD9YEVcOOK8Xchb` | supabaseApi | `zammad-sync-supabase` |
| `Zammad API` | — | Header Auth (`Authorization: Token token=...`) | `zammad-sync-supabase` — ✅ activa (la nota vieja de "pendiente" estaba desactualizada) |

## Pendientes para activar todo

1. **Aplicar schema.sql** en Supabase SQL Editor — ✅ ya aplicado (incluye `team_activities`)
2. ~~Zammad credential~~ — ✅ ya estaba activa, la nota vieja era desactualizada. Workflow `votsdMSzgAHnTSA0` corriendo y ampliado el 2026-08-04 (cerrados recientes + exclusión de Pedidos)
3. ~~Netlify deploy~~ — ✅ auto-deploy conectado al repo de GitHub (push a `master` publica solo)
3b. ~~Activar accesos por rol~~ — ✅ hecho 2026-09-03. 5 usuarios creados (`gernesto@grupospec.com`, `pfrisardi@grupospec.com` = admin; `grienzo@grupospec.com`, `hnavarro@grupospec.com`, `nsanchez@grupospec.com` = viewer), signups públicos OFF, RLS Parte 2 aplicada y verificada (anon `[]`/`42501`, viewer confirmado sin botones de escritura, n8n sigue escribiendo con `service_role`). Sin contraseña de recuperación por mail: el SMTP default de Supabase solo envía a miembros del proyecto — el admin resetea passwords desde el Dashboard, el login lo indica.
4. ~~Re-autorizar `Zoho_project`~~ — ✅ hecho 2026-07-22, rama de Actividades Equipo sincronizando datos reales (755 registros del año en curso)
5. **Opcional:** ampliar el backfill de Actividades Equipo a todo el histórico de Zoho (hoy solo trae el año en curso, ver "Actividades Equipo — Time Logs de Zoho" arriba) — requiere correr el workflow manualmente con la ventana temporal ampliada, dado que el sync incremental normal ya no volvería a hacer backfill una vez que la tabla tiene datos

## n8n MCP

- **Endpoint:** `https://n8n.vive-ia.com/mcp-server/http` (n8n built-in MCP server)
- **Config:** `.mcp.json` → server `"n8n"`, type `http`

## n8n-mcp Subdirectory

`n8n-mcp/` is a separate OSS project (MCP server for n8n documentation). It has its own `CLAUDE.md` and should be treated as an independent repo. Do not mix its changes with the dashboard.
