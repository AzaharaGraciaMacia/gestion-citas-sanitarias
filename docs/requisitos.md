# Matriz de requisitos y criterios de aceptación

Estados: **Pendiente**, **Cumple**, **Cumple parcialmente** (indica qué falta) y **No cumple** (enlaza la incidencia). Se revisa en cada hito; el indicador IC01 se calcula a partir de esta tabla.

| Req. | Criterio de aceptación | Comprobación prevista | Evidencia | Estado | Última revisión |
|---|---|---|---|---|---|
| RF01 | No se pueden crear dos cuentas con el mismo correo o identificador fiscal. | CP-01 | Registro de pruebas, captura | Pendiente | 28/11/2026 |
| RF02 | Un usuario inicia y cierra sesión; tras cerrarla no accede a páginas protegidas. | Prueba manual de login/logout | Registro de pruebas | Pendiente | 28/11/2026 |
| RF03 | Cada rol ve solo las opciones de su perfil y el servidor rechaza las demás. | Matriz de permisos por rol (T06) y PHPUnit | Pruebas PHPUnit, registro | Pendiente | 28/11/2026 |
| RF04 | El administrador crea, modifica y desactiva personal; la cuenta desactivada no puede entrar. | Prueba manual CRUD de personal | Registro de pruebas | Pendiente | 28/11/2026 |
| RF05 | Los horarios, la duración y las ausencias se guardan y se reflejan en la disponibilidad. | Prueba manual + CP-02 | Registro de pruebas | Pendiente | 28/11/2026 |
| RF06 | No se ofrecen horas pasadas ni dentro de una ausencia. | CP-02 y PHPUnit del cálculo de huecos | Registro, PHPUnit | Pendiente | 28/11/2026 |
| RF07 | La cita queda asociada al paciente que la solicita. | CP-03 | Registro, captura BD | Pendiente | 28/11/2026 |
| RF08 | Ante dos solicitudes del mismo horario, solo una se confirma. | CP-04 y PHPUnit concurrente | Registro, PHPUnit | Pendiente | 28/11/2026 |
| RF09 | El personal de atención confirma una solicitud y su estado cambia. | Prueba manual (TU5) | Registro de pruebas | Pendiente | 28/11/2026 |
| RF10 | «Mis citas» muestra fecha, hora, profesional, especialidad y estado. | CP-03 | Captura | Pendiente | 28/11/2026 |
| RF11 | Al modificar o cancelar, el horario anterior vuelve a estar disponible. | CP-05 | Registro, PHPUnit | Pendiente | 28/11/2026 |
| RF12 | La agenda se filtra por fecha, profesional y estado con resultados correctos. | Prueba manual con datos seed | Registro, captura | Pendiente | 28/11/2026 |
| RF13 | El personal crea o modifica citas con las mismas comprobaciones de disponibilidad. | CP-04 repetido desde el perfil de personal | Registro de pruebas | Pendiente | 28/11/2026 |
| RF14 | Se puede marcar «Realizada» o «No asistida»; las canceladas se conservan y no ocupan horario. | CP-07 | Registro de pruebas | Pendiente | 28/11/2026 |
| RF15 | El nombre, el logotipo y los colores se guardan y se aplican en todas las páginas. | Prueba manual (TU6) | Capturas antes/después | Pendiente | 28/11/2026 |
| RF16 | Los datos no válidos se rechazan en el servidor con un mensaje junto al campo. | IC05 en cada formulario | Registro de pruebas | Pendiente | 28/11/2026 |
| RF17 | Un paciente no puede ver ni modificar citas ajenas, ni por URL ni por petición directa. | CP-06 | Registro, PHPUnit | Pendiente | 28/11/2026 |
| RNF01 | Todas las páginas comparten la misma navegación; los errores indican qué campo corregir sin borrar los datos válidos. | IC05 y evaluación con usuarios (IC11) | Registro de pruebas, fichas de evaluación | Pendiente | 28/11/2026 |
| RNF02 | Sin desplazamiento horizontal ni controles ocultos a 360, 768 y 1366 px. | IC09, CP-08 | Capturas por ancho | Pendiente | 28/11/2026 |
| RNF03 | Los flujos principales se completan con teclado y el foco es visible. | IC10, CP-08 | Lista de comprobación T33 | Pendiente | 28/11/2026 |
| RNF04 | Todos los temas de color tienen un contraste mínimo de 4,5:1. | Comprobador de contraste WCAG | Tabla de contrastes | Pendiente | 28/11/2026 |
| RNF05 | Las contraseñas se guardan con hash y nunca se muestran. | IC07 | Captura de la tabla de usuarios | Pendiente | 28/11/2026 |
| RNF06 | Toda ruta protegida comprueba la sesión y el rol en el servidor. | CP-06 y PHPUnit de permisos | Registro, PHPUnit | Pendiente | 28/11/2026 |
| RNF07 | La aplicación desplegada solo funciona por HTTPS. | Verificación T42 | Captura del certificado | Pendiente | 28/11/2026 |
| RNF08 | Las funciones esenciales funcionan en Chrome, Firefox y Edge. | Regresión en los tres navegadores | Registro de pruebas | Pendiente | 28/11/2026 |
| RNF09 | Un error durante la reserva no deja cambios parciales. | IC08 | PHPUnit | Pendiente | 28/11/2026 |
| RNF10 | Tras cerrar la sesión y reiniciar Apache y MariaDB se conservan las citas, los horarios y la configuración visual. | Prueba manual de reinicio | Registro de pruebas | Pendiente | 28/11/2026 |
| RNF11 | El código separa controladores, lógica y acceso a datos; no hay SQL en las vistas. | Revisión de la estructura en cada pull request | Estructura de src/ y PR revisados | Pendiente | 28/11/2026 |
