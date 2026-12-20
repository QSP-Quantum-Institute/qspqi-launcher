# QSPQI — diseño por olas

Fecha: 2026-12-20  
Estado: aprobado en brainstorming; pendiente de revisión del archivo  
Repos: launcher `qspqi-launcher`, portal `qspqi-web-main`, calculadora `qspqi-web-hioxx`

## Objetivo

Ordenar el monorepo para Grok Build y Superpowers, definir PRODUCT y DESIGN, y dejar HIOXX listo para implementar el cálculo pitagórico S1–S2 sobre el flujo de captura ya existente. Los otros tres tipos de cálculo quedan registrados y visibles como Próximamente.

## Decisiones cerradas

| Tema | Decisión |
|------|----------|
| Método | Olas con índice. Approach A: índice y agentes en el launcher; PRODUCT/DESIGN/implementación en el submodule dueño. |
| Alcance total | Launcher + landing + HIOXX. No un solo spec de implementación. |
| Ola de HIOXX | Solo S1–S2 (vibración atómica del nombre). Núcleo, destinos, ciclos y calendario del Excel = olas posteriores. |
| Fuente numérica | Excel `POWER_TOOL_COACHING` para fórmulas. Notas Formas de Calculo para UX de los 4 tipos. |
| Reducción (futuro) | Como Excel: conservar 10, 11 y 22; 12 → 3. No aplica a S1–S2 (sumas sin reducir). |
| Audiencia | Visitante público ahora. Modo coach/lista nombrado en PRODUCT, no implementado. |
| Coordenadas | Lat/lon + DMS obligatorias. Si Nominatim falla, el usuario ajusta el pin. |
| Diseño HIOXX | Rediseño anti-slop sobre el flujo actual; no copiar la hoja Excel. |
| Landing | PRODUCT + DESIGN nuevos y UI rehecha. |
| Docs | Reemplazar ruido por set mínimo. No acumular otra capa. |
| Dígitos en el nombre | Identidad: `7` vale 7. |

## Olas

### Ola 0 — Launcher lean

- Un `AGENTS.md` de raíz: submodules, no cross-imports, iframe `/hioxx`, dónde viven PRODUCT/DESIGN.
- Una Cursor rule de monorepo.
- Skill de raíz solo si cambia el flujo de trabajo (olas, specs, submodules). Si no cambia nada, no hay skill.
- Borrar o no recrear docs/agents que no alteran comportamiento.
- Completar `.env.template` con `QSPQI_WEB_MAIN_VITE_HIOXX_URL` y puertos por defecto.

### Ola 1 — PRODUCT y DESIGN

Dos superficies, dos dueños:

| Superficie | Repo | Entregables |
|------------|------|-------------|
| Instituto / landing | `qspqi-web-main` | `docs/PRODUCT.md`, `docs/DESIGN.md` |
| Calculadora HIOXX | `qspqi-web-hioxx` | `docs/PRODUCT.md`, `docs/DESIGN.md` |

PRODUCT HIOXX cubre: captura, resumen, selector de 4 tipos, pitagórico público, coach como fase posterior, campos reservados (fecha, lugar, hora, RH) para motores futuros.

DESIGN cubre: paleta QSP, tipografía, anti-slop, stepper, mapa, resultados S1–S2. Misma paleta en ambos repos, duplicada a propósito.

### Ola 2 — HIOXX captura + Pitagórico S1–S2

Implementación en `qspqi-web-hioxx`. Reutilizar: stepper, `country-state-city`, Leaflet, Nominatim, registry de módulos, engine pitagórico, caso JULIO.

Cambios respecto al código actual:

- Coordenadas obligatorias para avanzar el paso de lugar.
- UI rediseñada (anti-slop), mismo flujo.
- Homólogo de dígitos = identidad (quitar PENDIENTE).
- Specs/rules/skills actuales se reemplazan por el set de la sección Docs.

Fuera de esta ola: modo coach, impresión, calendario, núcleo/protones, destinos, Estudio Cuántico / Hebreo / Caldeo.

### Ola 3 — Landing

Implementación en `qspqi-web-main`: landing según su PRODUCT/DESIGN, embed iframe en `/hioxx` vía `VITE_HIOXX_URL`.

## Producto HIOXX (ola 2)

### Captura (stepper)

Orden UX (lugar antes de hora; el orden no es regla de negocio):

1. Nombre completo: alfanumérico, siempre mayúsculas, mínimo 2 palabras. Sin acentos.
2. Fecha de nacimiento: día, mes, año (campos separados; persistir `YYYY-MM-DD`).
3. Lugar: país, departamento/estado, ciudad (`country-state-city`). Mapa con la ciudad. Latitud y longitud en decimal y DMS (N/S, E/W). Sin coords no se avanza.
4. Hora militar: `HH:mm` (00–23 / 00–59).
5. RH: A±, B±, AB±, O±, OTRA (texto libre si OTRA).

Al completar: perfil de sesión → resumen → selector de tipo.

### Selector

| Tipo | Estado ola 2 |
|------|----------------|
| Cálculo Pitagórico | Activo |
| Estudio Cuántico | Próximamente |
| Cálculo Hebreo | Próximamente |
| Cálculo Caldeo | Próximamente |

Cada tipo puede tener homólogos distintos. Solo Pitagórico tiene tabla en el Excel.

### Pitagórico S1–S2

Homólogo (`Letras10` del Excel), ciclo 1–9:

A1 B2 C3 D4 E5 F6 G7 H8 I9 J1 K2 L3 M4 N5 O6 P7 Q8 R9 S1 T2 U3 V4 W5 X6 Y7 Z8. Espacio no suma. Dígitos 0–9 = identidad.

Pipeline:

1. Nombre en mayúsculas → palabras por espacio.
2. Cada carácter → número.
3. S1: grilla letra / número.
4. S2: letras por palabra, suma por palabra, suma total (suma de valores, no reducida).

Caso canónico `JULIO ERNESTO ARIAS BECERRA`:

| Palabra | Letras | Suma |
|---------|--------|------|
| JULIO | 5 | 22 |
| ERNESTO | 7 | 33 |
| ARIAS | 5 | 21 |
| BECERRA | 7 | 34 |
| Total | | **110** |

Fecha, hora, lugar y RH se capturan y se muestran en resumen. El engine S1–S2 usa solo el nombre.

## Arquitectura

- Sin paquetes compartidos. Sin imports entre `qspqi-web-main` y `qspqi-web-hioxx`.
- HIOXX: un módulo por tipo (`id`, `status`, homólogo, `engine`, vista de resultados). Registry único.
- Utilidades compartidas de homólogo (partir, mapear, sumar). Cada módulo aporta su tabla.
- Intake, store de perfil y selector no conocen fórmulas.
- Guards: resumen y selector exigen perfil; resultados exigen módulo `active`.
- Persistencia: sesión (`hioxx-session-storage`). No backend en estas olas.
- Main embebe HIOXX en iframe a `VITE_HIOXX_URL`.

### Errores

- Nombre o fecha inválidos: el paso no avanza.
- Geocode sin coords: el paso de lugar no avanza hasta pin válido.
- Tipo `coming-soon`: no navegable a resultados.
- Fallo de iframe: el portal muestra el URL configurado.

### Tests mínimos ola 2

- JULIO… → 5/7/5/7, 22/33/21/34, 110.
- Dígito en el nombre conserva su valor.
- Módulo no activo no pasa `ResultsGuard`.
- Paso de lugar bloqueado sin lat/lon.

## Docs destino (reemplazan el ruido)

### Launcher

- `AGENTS.md`
- `.cursor/rules/monorepo-conventions.mdc`
- `docs/MONOREPO.md` (operación docker/iframe; recortar duplicados)
- este archivo en `docs/superpowers/specs/`

### `qspqi-web-hioxx`

- `docs/PRODUCT.md`
- `docs/DESIGN.md`
- `docs/specs/TECHNICAL-ARCHITECTURE.md` (reescribir, no duplicar)
- `docs/specs/calculations/pitagorico.md` (S1–S2 + nota de olas futuras)
- stubs de una página: `estudio-cuantico.md`, `hebreo.md`, `caldeo.md`
- `AGENTS.md` corto
- una skill de módulo nuevo, si sigue siendo el checklist real
- rules: una de arquitectura de módulos; el resto se elimina si no cambia código

Eliminar BUSINESS.md si PRODUCT lo cubre. No dejar dos fuentes para el mismo flujo.

### `qspqi-web-main`

- `docs/PRODUCT.md`, `docs/DESIGN.md`, `AGENTS.md` corto

## Fuera de alcance (explícito)

- Estudio Cuántico, Hebreo, Caldeo (solo stub UI + spec vacío).
- Reducción modular 9/10/12 en la UI S1–S2.
- Núcleo, protones, neutrón, espectros, destinos, ciclos, calendario, impresión.
- Modo lista/coach del Excel.
- Auth, backend, persistencia de perfiles entre dispositivos.
- `docs/client-source` no está en git; el Excel vive como upload de proyecto, no se commitea el `.xlsm`.

## Fuente Excel (contexto, no implementar en ola 2)

Workbook: Power Tool Coaching / HIOX. Hojas `Coaching Cuántico` (UI) y `AJ4` (motor oculto). Un solo sistema de letras. No hay tablas Caldeo/Hebreo/Cuántico. No hay lugar, hora ni RH. No hay VBA en esta copia (botones ActiveX).
