# taller-ppr-recursos

HTML de apoyo para los participantes del **Taller en Presupuesto por Resultados**
(EGPP – PUCP). Repo público, publica en
`https://cain971.github.io/taller-ppr-recursos/`.

Estructura plana (sin subcarpetas por tema). El `.md` de diseño de cada
recurso vive en `../clases/tema-N/` (repo privado) y enlaza a la URL publicada
aquí. Este repo **no** contiene rúbricas ni criterios de calificación.

Requiere `push` (no solo commit); Pages reconstruye en ~1–2 min.

## Recursos

- **`dia1.html`** — deck de diapositivas del Día 1 (Claude Artifact, fuente
  de edición fuera de este repo), publicado aquí solo para poder proyectarlo
  desde cualquier computadora sin depender de la sesión de Claude:
  https://cain971.github.io/taller-ppr-recursos/dia1.html. Enlazado desde
  `index.html` (tarjeta «Presentación del Día 1», desde 2026-11-21).
- **`dia2.html`** — deck del Día 2 (sáb. 26-set-2026, Temas III–IV). **Fuente
  única:** este mismo archivo (el Claude Artifact
  https://claude.ai/artifact/Q1x4cDeBHahoiTosVWkhCq se publica desde aquí, no
  hay copia aparte). Proyectar desde
  https://cain971.github.io/taller-ppr-recursos/dia2.html. Botón de tema
  claro/oscuro. Enlazado desde `index.html` (tarjeta «Presentación del
  Día 2», desde 2026-11-21).
- **`plantilla-entrega-2.pptx`** — plantilla opcional de presentación para la
  Entrega 2 (7 láminas). Enlazada desde `index.html`.
- **`index.html`** — página de entrada, enlaza a los cuatro recursos de abajo.
- **`instructivo-entrega-1.pdf`** — guía paso a paso para la Entrega 1
  (condición de interés, cadena de resultados, supuesto más frágil, pregunta
  de evidencia, checklist final). Fuente en `.qmd`: `../eval/instructivo-entrega-1.qmd`
  (repo privado); este PDF es el renderizado que se publica aquí.
- **`triangulo-estrategico.html`**, **`condicion-de-interes.html`** y **`cadena-desde-la-solucion.html`** — desde el
  26-dic-2026 llevan a la guía equivalente de GEP201, para que haya una sola versión que corregir. No se les cambia
  el nombre: hay enlaces repartidos a los participantes.
- **`evaluacion-de-impacto.html`** — qué es una evaluación de impacto, desde
  cero: magnitud frente a causa, contrafactual, grupo de comparación y métodos,
  con casos de India y Pakistán, ejercicios y lista de control para la sección 6.
  Adaptado del recurso de GEP201. Se genera desde
  `../clases/evaluacion-de-impacto.plantilla.html` (repo privado): no se edita aquí.
