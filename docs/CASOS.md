# Casos de correlatividades — Plan 2025

8 casos reales de `docs/PLAN-2025.md` para verificar el cálculo de correlatividades del dominio.

## Cómo leer la tabla

- **Materia**: la materia sobre la que se pregunta, con su número del plan y su nombre.
- **Estados**: estado de las materias que importan para el caso, como `NN: estado` (NN = número de materia del plan). Las materias que no aparecen no cambian el resultado.
- **Pregunta**: qué se quiere saber. Hay dos preguntas posibles:
  - "¿Está habilitada para cursar?" → se evalúa `canCursar`.
  - "¿Puede rendir el final?" → se evalúa `canFinal`.
- **Resultado esperado**: lo que la regla tiene que devolver, con el flag entre paréntesis y el motivo.

Estados posibles de una materia: `no_cursada`, `cursando`, `regular`, `aprobada`.

## Reglas que se están probando

- `canCursar = true` si todas las correlativas de `reqRegular` están `regular` o `aprobada`.
- `canFinal = canCursar` y todas las correlativas de `reqAprobada` están `aprobada`.
- En el Plan 2025 la correlatividades del PDF oficial son una sola lista: se usa igual para `reqRegular` y para `reqAprobada` (ver `docs/fuentes/README.md`).

### De dónde sale cada parte

- **Lista de correlativas**: PDF oficial *Correlatividades del Plan 2025* (`docs/fuentes/plan-2025-correlatividades.pdf`), transcripto en `docs/PLAN-2025.md`.
- **"Regular o aprobada para cursar" y "aprobada para rendir final"**: regla del prototipo (`docs/PROTOTYPE-NOTES.md`, *Reglas de correlativas*). El Reglamento del Alumno IUA §7.1 solo exige "cumplir el régimen de correlatividad vigente" (no precisa el estado de la correlativa para cursar); la Facultad precisa "aprobadas" para rendir el final (instructivo *Inscripción en Exámenes Finales*). Es decir: es una decisión de modelado, no una cita literal del reglamento.

## Tabla

| # | Materia | Estados | Pregunta | Resultado esperado |
| --- | --- | --- | --- | --- |
| 1 | 04 Paradigmas de Programación I | 04: no_cursada | ¿Está habilitada para cursar? | Sí: `canCursar = true` (no tiene correlativas). |
| 2 | 11 Análisis Matemático II | 01: regular · 11: no_cursada | ¿Está habilitada para cursar? | Sí: `canCursar = true` (la correlativa regular alcanza para cursar). |
| 3 | 11 Análisis Matemático II | 01: cursando · 11: no_cursada | ¿Está habilitada para cursar? | No: `canCursar = false` (cursando no alcanza; falta regularizar la correlativa). |
| 4 | 20 Taller de Integración I | 19: regular · 07: aprobada · 14: regular · 20: no_cursada | ¿Está habilitada para cursar? | Sí: `canCursar = true` (las tres correlativas están regular o aprobada). |
| 5 | 18 Física III | 11: aprobada · 12: cursando · 18: no_cursada | ¿Está habilitada para cursar? | No: `canCursar = false` (12 está cursando; aunque 11 esté aprobada, falta una correlativa). |
| 6 | 11 Análisis Matemático II | 01: regular · 11: regular | ¿Puede rendir el final de 11? | No: `canCursar = true` pero `canFinal = false` (01 no está aprobada). |
| 7 | 11 Análisis Matemático II | 01: aprobada · 11: regular | ¿Puede rendir el final de 11? | Sí: `canCursar = true` y `canFinal = true` (01 está aprobada). |
| 8 | 36 Ingeniería Web | 27: aprobada · 29: regular · 36: no_cursada | ¿Está habilitada para cursar? | Sí: `canCursar = true` (27 aprobada cuenta como regular para cursar y 29 está regular). |

## Explicación caso por caso

1. **Sin correlativas**: 04 no tiene requisitos, entonces está habilitada aunque nunca se haya cursado.
2. **Correlativa regular alcanza para cursar**: 11 depende solo de 01. Con 01 regular, `canCursar = true`.
3. **Correlativa cursando no alcanza**: con 01 cursando (no regularizada), 11 queda bloqueada.
4. **Varias correlativas, todas cumplidas**: 20 depende de 19, 07 y 14. Las tres están regular o aprobada → habilitada.
5. **Varias correlativas, una sin cumplir**: 18 depende de 11 y 12. 12 cursando no sirve → bloqueada.
6. **Rendir final exige correlativa aprobada**: 11 está regular, pero 01 solo está regular. `canCursar` es true, `canFinal` es false.
7. **Rendir final con correlativa aprobada**: 01 aprobada y 11 regular → `canFinal = true`.
8. **Aprobada cuenta como regular**: 27 aprobada satisface `reqRegular` de 36, y 29 regular completa la otra correlativa → habilitada.
