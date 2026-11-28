# Plan de seguimiento y control (Fase 4A)

Resumen operativo del plan. El documento completo está en [fases/](fases/).

## Revisiones

| Nivel | Cuándo | Qué se revisa | Registro |
|---|---|---|---|
| Sesión | Al empezar y terminar cada sesión | Mover la tarjeta, commit y push, notas en la issue | Tablero e issue |
| Semanal | Domingo (~15 min) | Tareas frente al Gantt, horas reales, incidencias, próxima semana | [seguimiento.md](seguimiento.md) |
| Hito (H4-H9) | En cada hito | Indicadores, matriz de requisitos, riesgos, cambios, cronograma, etiqueta de versión | [indicadores.md](indicadores.md), [requisitos.md](requisitos.md), [riesgos.md](riesgos.md) |

## Estados del tablero

| Estado | Condición | Señal en GitHub |
|---|---|---|
| Pendiente | No iniciada | Issue abierta sin rama |
| En curso | En desarrollo (máx. 2) | Rama `feature/Txx-…` con commits |
| En revisión | Falta comprobar | PR abierto con `Closes #nº` |
| Realizado | Cumple el criterio de terminado | PR fusionado e issue cerrada |

## Criterio de terminado

- [ ] Resultado esperado obtenido y comprobado manualmente.
- [ ] Casos de prueba relacionados «Superada» en [pruebas.md](pruebas.md).
- [ ] Pruebas PHPUnit de las reglas afectadas en verde.
- [ ] Permisos y validaciones comprobados en el servidor.
- [ ] Sin incidencias críticas o altas abiertas relacionadas.
- [ ] Pantallas nuevas revisadas a 360, 768 y 1366 px y con teclado.
- [ ] Fusionado en main sin credenciales, datos reales ni código de depuración.
- [ ] Documentación actualizada y horas reales anotadas en la issue.

## Semáforo de desviación

- 🟢 Retraso < 3 días o desviación de horas < 20 %: seguir.
- 🟡 Hasta 1 semana en tarea no crítica o > 20 % de horas: reordenar la semana siguiente y anotar la causa.
- 🔴 Tarea crítica retrasada > 1 semana o hito en riesgo: usar la reserva, aplazar lo no esencial y abrir un cambio (CHG) si se mueve un hito.

## Gravedad de las incidencias

| Gravedad | Cuándo | Plazo |
|---|---|---|
| `gravedad:crítica` | Bloquea un flujo esencial, acceso a datos ajenos, pérdida de datos o solapamientos | Antes de cualquier otra tarea |
| `gravedad:alta` | Falla una funcionalidad esencial con alternativa o en un caso concreto | En la semana y antes del hito |
| `gravedad:menor` | Defecto visual, de texto o de comodidad | Cuando haya hueco, antes de H9 |

## Registros

| Registro | Dónde |
|---|---|
| Tareas | Tablero de GitHub Projects y [seguimiento.md](seguimiento.md) |
| Indicadores | [indicadores.md](indicadores.md) |
| Pruebas | [pruebas.md](pruebas.md) y [evidencias/](evidencias/) |
| Incidencias | Issues con etiqueta `bug` (plantilla «Incidencia») |
| Cambios | Issues con etiqueta `cambio` y [cambios.md](cambios.md) |
| Usuarios | [evaluacion-usuarios.md](evaluacion-usuarios.md) |
| Requisitos | [requisitos.md](requisitos.md) |

Las evidencias se nombran con el identificador y la fecha: `CP-04_2027-03-18.png`.
