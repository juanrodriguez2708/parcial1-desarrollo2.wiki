Welcome to the parcial1-desarrollo2 wiki!

1. **Requerimientos funcionales**

RF1 — Registro de usuarios: El sistema permitirá a ciudadanos crear una cuenta mediante correo electrónico, número de identificación y contraseña; incluirá verificación por correo.

RF2 — Radicación de solicitudes: El usuario autenticado podrá crear una solicitud seleccionando tipo de trámite, adjuntar documentos (PDF/JPEG) y enviar la solicitud al flujo de radicación.

RF3 — Consulta de estado: El usuario podrá consultar el estado de sus solicitudes (radicada, en revisión, aprobada, rechazada) y ver historial de acciones y comentarios.

RF4 — Notificaciones: El sistema enviará notificaciones por correo y/o SMS (si el usuario lo configura) ante cambios de estado relevantes y recepción de documentos.

RF5 — Gestión administrativa básica: Usuarios con rol administrativo podrán ver y asignar solicitudes, comentar, y cambiar estado; además podrán descargar documentos adjuntos.

2. **Requerimientos no funcionales**

RNF1 — Disponibilidad: Disponibilidad objetivo del 99.9% en horario normal y 99.5% durante eventos de alto tráfico.

RNF2 — Rendimiento/latencia: Búsqueda y apertura de una solicitud debe responder en ≤ 2s en condiciones normales (pico aceptable ≤ 5s).

RNF3 — Seguridad: Autenticación con contraseñas seguras + envío de correo para verificación; cifrado TLS en tránsito y cifrado en reposo para documentos sensibles.

RNF4 — Escalabilidad: Debe soportar aumento de carga de hasta 3x de solicitudes concurrentes planeadas sin degradación crítica; diseño horizontal para web/API.

RNF5 — Usabilidad: Interfaz accesible (WCAG AA básico), flujo de radicación en máximo 5 pasos, soporte para móvil (responsive).

3. **Atributos de calidad asociados**

Disponibilidad → RNF1 (atributo: Disponibilidad / Operabilidad)

Rendimiento → RNF2 (atributo: Rendimiento / Latencia)

Seguridad → RNF3 (atributo: Seguridad / Confidencialidad e Integridad)

Escalabilidad / Mantenibilidad → RNF4 (atributo: Escalabilidad, Mantenibilidad)

Usabilidad / Accesibilidad → RNF5 (atributo: Usabilidad / Accesibilidad)

Interoperabilidad → (atributo derivado por integración con sistemas existentes) — asociado a RF futuro de integración.

Testabilidad → (relacionada con facilidad de pruebas si se habilitan endpoints y entornos de test).

4. **ASR's**

ASR-01 (Disponibilidad y despliegue): El sistema debe desplegarse en infraestructura que permita failover y balanceo de carga (por ejemplo: múltiples instancias detrás de un LB y réplica de base de datos).

ASR-02 (Escalabilidad): La arquitectura deberá permitir escalado horizontal de la capa web/API y almacenamiento de objetos (documentos) en servicio compatible con S3.

ASR-03 (Seguridad y cumplimiento): Se debe implementar autenticación segura, TLS obligatorio y cifrado en reposo para documentos; diseño que permita auditoría y roles.

ASR-04 (Integración): Debe proveer APIs RESTful y un conector para integrar con sistemas existentes (por ejemplo: sistema de identificación nacional) con capacidad de autenticación por token.

ASR-05 (Rendimiento en picos): Capacidad de manejar picos de tráfico planificados (ej. días de pago) mediante autoscaling y cola de procesamiento asíncrono (para procesamiento de documentos y generación de notificaciones).

5. **Tres (3) escenarios de calidad**

**Escenario 1 — Disponibilidad en día de pico**

Fuente: Ciudadano (usuario)

Estímulo: Día de vencimiento de impuestos con 10,000 usuarios intentando radicar solicitudes en 2 horas.

Artefacto: Portal web y API de radicación.

Ambiente: Producción con infraestructura estándar y autoscaling habilitado.

Respuesta: La mayoría de solicitudes deben poder enviarse y confirmarse sin fallos; el sistema no debe caer.

Medida: ≥ 99.5% de peticiones completadas con éxito; tiempo medio de respuesta ≤ 5s; sin interrupciones mayores.

**Escenario 2 — Latencia de búsqueda**

Fuente: Ciudadano autenticado

Estímulo: Usuario consulta su historial de solicitudes (lista con 200 registros).

Artefacto: API de consulta y UI.

Ambiente: Condiciones normales (carga de usuarios promedio).

Respuesta: El listado aparece y es navegable en la UI sin bloqueo.

Medida: Tiempo para mostrar la lista inicial ≤ 2s; paginación continua ≤ 1s por página.

**Escenario 3 — Seguridad de documentos**

Fuente: Administrador del sistema / auditor

Estímulo: Intento de acceso a documentos de otro usuario sin permisos.

Artefacto: Servicio de almacenamiento de documentos y API de descarga.

Ambiente: Producción, tráfico normal.

Respuesta: Acceso denegado y evento registrado en audit log; el archivo no es descargado.

Medida: 0 descargas no autorizadas; registro en logs con timestamp y usuario por cada intento.

6. **Árbol de priorización de atributos de calidad**

1.Disponibilidad (Alto)

├─ Disponibilidad durante picos (Alta prioridad)

└─ Recovery / RTO bajo

2.Seguridad (Alto)

├─ Cifrado en tránsito y reposo

└─ Control de acceso y auditoría

3.Rendimiento / Latencia (Medio-Alto)

├─ Búsqueda ≤ 2s

└─ Respuesta API ≤ 200ms promedio

4.Escalabilidad (Medio)

└─ Escalado horizontal, almacenamiento S3

5.Usabilidad / Accesibilidad (Medio)

└─ WCAG AA, flujo de radicación ≤ 5 pasos

6.Mantenibilidad / Testabilidad (Medio-Bajo)

└─ APIs bien documentadas, entornos de test

7.Interoperabilidad (Bajo)

└─ Conectores y APIs para sistemas externos