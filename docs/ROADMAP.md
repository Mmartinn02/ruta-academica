# Roadmap

Próximos pasos, en orden. Cada paso se construye sobre el anterior.

1. **Formulario de carga y edición**
   - Crear/editar/eliminar materias y sus campos (plan, parciales, promocionable/promedio, bibliografía, período).
   - Editar correlativas (`reqRegular` / `reqAprobada`) con selección de materias.
   - Pantalla de configuración de carrera: título intermedio (nombre y condición/cantidad) y tesis (materia y modalidad).

2. **Migrar a proyecto real con módulos + tests del motor**
   - Separar el motor de correlativas (evaluación, inconsistencias, ruta crítica, recomendación) de la interfaz.
   - Estructura de proyecto con módulos; mantener el prototipo como referencia.
   - Tests unitarios del motor (casos de `canCursar`/`canFinal`, ciclos/refs faltantes, inconsistencias, ruta crítica).
   - Decisión de stack previa (ver `DECISIONS.md`).

3. **Fechas reales de cursada, parciales y finales**
   - Modelo de fechas por materia (cursada, parciales, mesas de final).
   - Visualización de calendario y próximos hitos.

4. **Planificador real**
   - Conectado a fechas reales y a disponibilidad semanal del usuario.
   - Reglas de promoción (si promociona, listo; si va a final, plan para el final).

5. **Recursadas e historial**
   - Historial de intentos (no solo contador).
   - Vigencia de regularidad y turnos de final disponibles/consumidos.
   - Reformulación del plan/camino ante recursada.

6. **Tercer tipo de correlativa: "aprobada para cursar"**
   - Extender el motor y la UI (hoy existen regular-para-cursar y aprobada-para-final).

7. **Varias carreras / perfiles**
   - Más de un plan cargado y cambio de perfil activo.

8. **Respaldo y sincronización de datos**
   - Exportación/importación robusta y, más adelante, sincronización (backend/cuentas) según decisión de producto.
