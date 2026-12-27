# Decisiones técnicas

## Estado

**Stack sin decidir.** No se instala nada en esta etapa.

## Contexto (del prototipo)

- El prototipo es un único `index.html` con **JavaScript vanilla**, sin bundler ni dependencias.
- La lógica de dominio (correlativas, inconsistencias, ruta crítica, recomendación) vive como funciones puras dentro del mismo archivo, mezclada con el render del DOM.
- El roadmap exige separar el **motor de correlativas** de la interfaz y agregar tests del motor (paso 2).

## Opciones consideradas

### Opción A — Mantener vanilla JS + módulos ES + Vitest (recomendada)

- **Qué es**: extraer el motor a módulos ES (`.mjs`/`.js`) sin framework de UI; testear con Vitest (o Node test runner) solo el motor. La UI sigue en DOM plano o se migra gradualmente.
- **Ventajas**: salto mínimo desde el prototipo; el motor queda puro y testeable sin build complejo; cero runtime de framework; fácil de entender leyendo el código.
- **Desventajas**: la UI escala peor (estado/render manual); formularios y vistas nuevas (pasos 1,3,4) van a pedir más disciplina o una capa de UI después.
- **Riesgo**: si la UI crece mucho, se paga refactor más tarde.

### Opción B — Vite + TypeScript + Vitest (sin framework de UI, o con uno liviano después)

- **Qué es**: proyecto Vite con TS; motor en TS con tipos (el modelo de materia/config se vuelve contrato); tests con Vitest.
- **Ventajas**: tipos fuerzan el modelo de datos (útil para correlativas y persistencia); toolchain estándar; facilita separar `engine/` de `ui/`; se puede sumar React/Preact/Svelte después sin reescribir el motor.
- **Desventajas**: agrega build y configuración; un poco más de fricción inicial que A.
- **Riesgo**: sobredimensionar si la app quedara muy chica (poco probable dado el roadmap).

### Opción C — Vite + React + TypeScript + Vitest

- **Qué es**: app SPA con React desde el paso 2.
- **Ventajas**: formularios y estado de UI complejos (CRUD de materias, planificador por fechas) se vuelven más manejables; ecosistema grande.
- **Desventajas**: mayor costo inicial y más archivos para un estado actual que todavía es prototipo; riesgo de reescribir UI antes de validar el modelo.
- **Riesgo**: acoplar lógica al framework si no se disciplina la separación del motor.

## Recomendación (abierta)

**Tendencia: Opción B** (Vite + TypeScript + Vitest), manteniendo el motor como módulo puro sin dependencias de UI. Razones, alineadas al roadmap y a los principios del proyecto:

- El **motor de correlativas debe poder probarse por separado** (paso 2): TS + módulos puros lo fuerzan de forma natural.
- El modelo de datos ya está definido en el prototipo; tiparlo reduce errores al agregar el tercer tipo de correlativa y los historiales.
- No obliga a elegir framework de UI ahora: se puede arrancar con DOM/TS simple y decidir UI cuando exista el formulario (paso 1).

La decisión final queda abierta hasta iniciar el paso 2. Criterio de desempate: si se prioriza velocidad mínima, A; si se prioriza robustez del modelo, B; si se prioriza formularios complejos desde ya, C.
