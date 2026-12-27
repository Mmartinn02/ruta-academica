# Notas del prototipo

Documento basado en la lectura del código de `docs/prototype/index.html` (prototipo de una sola página, sin librerías externas). No describe funciones que no estén en el código.

## Vistas

- **Mi Avance** (`#view-dashboard`): progreso general (porcentaje de aprobadas, barra segmentada aprobadas/regularizadas/cursando, promedio general), tarjeta de título intermedio, tarjeta de tesis/proyecto final (renderizada desde datos), tarjeta "Próximo paso recomendado" y dos bloques: "Avance por año académico" y "Alertas y próximos vencimientos".
- **Mapa de Correlativas** (`#view-mapa`): grafo por columnas de año con tarjetas de materia, líneas SVG de correlativas, filtros ("Todas", "Habilitadas hoy", "Cursando", "Final pendiente") y ficha lateral/bottom sheet de la materia seleccionada.
- **Planificador Semanal** (`#view-planificador`): plan estimado en grilla de 5 columnas (Lunes a Viernes/Sábado) generado a partir del estado actual; permite editar horas disponibles por semana.
- **Simulación "¿Qué pasa si?"**: banner superior; trabaja sobre una copia (`simState`) del estado real. Permite aplicar los cambios al historial real, reiniciar la simulación o salir sin guardar.
- **Tema**: alterna claro/oscuro con `data-theme="dark"` en `<html>`.
- **Menú Datos**: desplegable accesible por teclado con Exportar JSON, Importar JSON y Restablecer ejemplo.

## Modelo de datos

### Materia (`initialSubjects` / estado normalizado)

Cada materia se normaliza en `normalizeSubject(raw)`:

| Campo | Tipo / valores | Nota |
|---|---|---|
| `id` | string | Identificador único. |
| `code` | string | Código (ej. `MAT-101`). |
| `name` | string | Nombre. |
| `year` | number | Año académico. |
| `term` | string | Período (ej. `1.º Cuatrimestre`, `Anual`). |
| `status` | `"no_cursada" \| "cursando" \| "regular" \| "aprobada" \| "recursando"` | Estado actual. |
| `grade` | number \| null | Nota final; solo se conserva si `status === "aprobada"`. |
| `attempts` | number (entero >= 0) | Intentos registrados. Default: 0 si no cursada, 2 si recursando, 1 en otros casos activos. |
| `promo` | boolean | Si es promocionable. |
| `promoMin` | number \| null | Nota mínima de promoción (si aplica). |
| `partials` | number | Cantidad de evaluaciones/parciales. |
| `reqRegular` | string[] | IDs de materias prerequisito (ver reglas). |
| `reqAprobada` | string[] | IDs de materias prerequisito (ver reglas). |
| `critical` | boolean | Marcador en los datos; la "ruta crítica" que se muestra se calcula dinámicamente (ver abajo). |
| `regularidadVence` | string \| null | Fecha `YYYY-MM-DD` o `null`. |
| `biblio` | string | Bibliografía/recursos. |

### Configuración de carrera (`DEFAULT_CONFIG` / `careerConfig`)

- `careerName`: nombre del plan.
- `intermediateTitleName`: nombre del título intermedio.
- `intermediateThreshold`: cantidad de materias aprobadas requeridas.
- `thesisSubjectId`: `id` de la materia de tesis/proyecto final.
- `thesisMode`: modalidad de tesis.

## Reglas de correlativas

Implementadas en `evaluateSubject(sub, state)`:

- `reqRegular`: materias que deben estar **regulares o aprobadas** para poder **cursar**.
- `reqAprobada`: materias que deben estar **aprobadas** para poder **rendir el final / promocionar**.
- `canCursar = true` si no falta ninguna de `reqRegular` (falta si la correlativa no está `regular` ni `aprobada`).
- `canFinal = canCursar &&` no falta ninguna de `reqAprobada` (falta si la correlativa no está `aprobada`).

`getDisplayStatus` etiqueta una materia no cursada como "Bloqueada" si `!canCursar`, o "Habilitada" si `canCursar`.

### Inconsistencias

`findSubjectInconsistencies` **avisa, no bloquea**:

- Upstream: si la materia está en estado activo (`cursando`, `recursando`, `regular`, `aprobada`) pero no cumple `canCursar`; o si está `aprobada` pero no cumple `canFinal`.
- Downstream: materias dependientes cuyo estado queda inconsistente con el estado actual de la materia (ej. una dependiente cursando cuando esta ya no está regular/aprobada; o una dependiente aprobada cuando esta no está aprobada).

La UI muestra estos avisos en la ficha, pero `changeStatus` permite guardar el cambio igual (previa confirmación solo al quitar una nota cargada).

## Persistencia

- Clave de `localStorage`: `rutaAcademica_realState_v1`.
- Se guarda el objeto `{ subjects, config }` (estado real + configuración). Si `localStorage` falla, hay fallback en memoria (`memoryFallback`).
- **Exportar JSON**: descarga `ruta-academica-plan.json` con `{ config, subjects }`.
- **Importar JSON**: acepta un array de materias o un objeto `{ config?, subjects }`; valida que exista lista no vacía y que cada materia tenga al menos `id` y `name`; normaliza materias y (si viene) fusiona config con defaults.
- **Restablecer ejemplo**: vuelve a `initialSubjects` y `DEFAULT_CONFIG` y guarda.

Notas: las horas disponibles del planificador (`plannerWeeklyHours`) se mantienen en memoria de sesión; no se persisten ni se exportan en el JSON.

## Ruta crítica y "próximo paso recomendado"

- **Ruta crítica (dinámica)**: `computeDownstreamIds` recorre en anchura el grafo de dependencias (por `reqRegular`/`reqAprobada`) y cuenta cuántas materias "destraba" cada una. `getCriticalInfo` marca como críticas las que alcanzan un umbral (`>= 60%` del máximo, con mínimo 2). El grafo muestra la etiqueta "Ruta crítica (N)" con N = materias que destraba.
- **Próximo paso recomendado** (`computeRecommendedNextStep`): puntúa candidatos entre materias no aprobadas y elige el mayor puntaje.
  - Regular con `canFinal`: base 100 + impacto por pendientes aguas abajo + desbloqueos directos + bonus por urgencia de vencimiento (<= 90 días o vencida).
  - Cursando/recursando: base 60 + impacto.
  - No cursada pero habilitada (`canCursar`): base 40 + impacto.
  - Si no hay candidatos, indica carrera completada.

## Limitaciones conocidas (observadas en el código)

- El planificador usa horas fijas por tipo (`cursando` 4 h/sem, `recursando` 5 h/sem, final pendiente 3 h/sem o 4 h/sem si vence en <= 90 días) y no tiene horarios ni fechas reales; solo distribuye bloques por día en round-robin.
- Las horas disponibles del planificador no se guardan en `localStorage` ni viajan en el JSON.
- No hay formulario para agregar/editar materias, correlativas ni configuración (solo edición por importación JSON y cambios de estado/nota/intentos/fecha de regularidad en la ficha).
- El título intermedio y la tesis se configuran por objeto (`careerConfig`), no por una pantalla de configuración.
- El modelo de correlativas solo distingue "regular/aprobada para cursar" (`reqRegular`) y "aprobada para final" (`reqAprobada`); no contempla un tipo separado "aprobada para cursar".
- No hay historial real de intentos (solo un contador `attempts`).
- El "balance por semestre" mencionado como idea no está implementado como vista propia; hay avance por año.
- Datos de ejemplo hardcodeados en el HTML (`initialSubjects`, `DEFAULT_CONFIG`).
- Sin backend, sin cuentas, sin sincronización: todo es local al navegador.
