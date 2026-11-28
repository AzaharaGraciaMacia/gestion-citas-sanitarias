# Registro de pruebas

Estados: **Pendiente**, **Superada**, **Fallida**. No se sobrescriben resultados: cada ejecución añade una línea en «Ejecuciones». Si un caso falla, abre una incidencia que lo cite y repítelo tras la corrección junto con los casos relacionados (regresión).

## Casos previstos

| ID | Requisito | Acción o procedimiento | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-01 | RF01, RF16 | Registrar un paciente válido y otro con el mismo correo | El segundo se rechaza con «correo ya registrado» sin borrar los demás campos | — | Pendiente |
| CP-02 | RF06 | Consultar huecos de un profesional hoy y en un día con ausencia | No aparecen horas pasadas ni dentro de la ausencia | — | Pendiente |
| CP-03 | RF07, RF10 | Como paciente, elegir profesional, fecha y hueco y confirmar | Cita «Solicitada» asociada al paciente y visible en «Mis citas» | — | Pendiente |
| CP-04 | RF08, RNF09 | Dos pacientes solicitan el mismo profesional, fecha y hora (dos navegadores + PHPUnit concurrente) | Solo se acepta la primera; la segunda informa de que ya no está disponible; una sola cita en BD | — | Pendiente |
| CP-05 | RF11 | Modificar una cita futura a otro hueco y consultar el horario original | El hueco anterior vuelve a estar disponible | — | Pendiente |
| CP-06 | RF17, RNF06 | Con el paciente A, abrir la URL de una cita de B y enviar su cancelación | 403 o redirección sin datos; la cita de B no cambia | — | Pendiente |
| CP-07 | RF14 | Personal sanitario marca una cita «No asistida» y cancela otra | Estados guardados; la cancelada se conserva y libera el horario | — | Pendiente |
| CP-08 | RNF02, RNF03 | Completar una reserva a 360 px solo con teclado | Sin scroll horizontal; foco visible; reserva completada | — | Pendiente |

## Ejecuciones

| Fecha | Caso | Commit | Resultado obtenido | Estado | Evidencia / incidencia |
|---|---|---|---|---|---|
| | | | | | |
