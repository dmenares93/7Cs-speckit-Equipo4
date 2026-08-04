# E4 · Functional p7 → Spec Kit

### Bundle: Backend/Frontend Web (Functional, p. 7)

Prefijo operativo: `WEB`. El nombre **"Backend/Frontend Web"** no coincide literalmente con un único bundle del censo Structural (que declara **"Pagina web admin locales"** y **"Backend / Pagina web admin locales (multi-tenant)"**); la correspondencia y el prefijo definitivo requieren confirmación.

Entidades: **Multimedia Web** ← Data objects (1 post-it; atributos por confirmar)

## Requisitos funcionales

FR-WEB-001 El sistema DEBE permitir a `{rol}` ingresar datos de servicios.
  ← Functional p. 7 / User inputs "Datos de servicios"
  Escenario: Dado un `{rol}` autorizado, cuando ingresa datos de servicios, entonces el sistema recibe los datos para su procesamiento.
  [NEEDS CLARIFICATION: rol autorizado y campos de los datos no declarados]

FR-WEB-002 El sistema DEBE permitir a `{rol}` ingresar disponibilidad de agenda.
  ← Functional p. 7 / User inputs "Disponibilidad de agenda"
  Escenario: Dado un `{rol}` autorizado, cuando ingresa disponibilidad de agenda, entonces el sistema recibe la disponibilidad para su procesamiento.
  [NEEDS CLARIFICATION: rol autorizado y datos de disponibilidad no declarados]

FR-WEB-003 El sistema DEBE permitir a `{rol}` ingresar datos de profesionales.
  ← Functional p. 7 / User inputs "Datos de profesionales"
  Escenario: Dado un `{rol}` autorizado, cuando ingresa datos de profesionales, entonces el sistema recibe los datos para su procesamiento.
  [NEEDS CLARIFICATION: rol autorizado y campos no declarados]

FR-WEB-004 El sistema DEBE permitir a `{rol}` ingresar datos de clientes.
  ← Functional p. 7 / User inputs "Datos de clientes"
  Escenario: Dado un `{rol}` autorizado, cuando ingresa datos de clientes, entonces el sistema recibe los datos para su procesamiento.
  [NEEDS CLARIFICATION: rol autorizado y campos no declarados]

FR-WEB-005 El sistema DEBE presentar un dashboard de resumen.
  ← Functional p. 7 / User visualizations, reports & notifications "Dashboard resumen"
  Escenario: Dado que existen datos disponibles, cuando un usuario consulta el dashboard, entonces el sistema presenta el resumen.

FR-WEB-006 El sistema DEBE presentar una agenda horaria.
  ← Functional p. 7 / User visualizations, reports & notifications "Agenda horaria"
  Escenario: Dado que existe disponibilidad de agenda, cuando un usuario consulta la agenda, entonces el sistema presenta los horarios.

FR-WEB-007 El sistema DEBE presentar una ficha de clientes.
  ← Functional p. 7 / User visualizations, reports & notifications "Ficha clientes"
  Escenario: Dado que existe una ficha de cliente, cuando un usuario la consulta, entonces el sistema la presenta.

FR-WEB-008 El sistema DEBE presentar una ficha de profesionales.
  ← Functional p. 7 / User visualizations, reports & notifications "Ficha Profesionales"
  Escenario: Dado que existe una ficha de profesional, cuando un usuario la consulta, entonces el sistema la presenta.

FR-WEB-009 El sistema DEBE permitir a `{rol}` crear o modificar un profesional.
  ← Functional p. 7 / UI-processing inputs "Crear/Modificar profesional"
  Escenario: Dado un `{rol}` autorizado, cuando solicita crear o modificar un profesional, entonces el sistema procesa la solicitud.
  [NEEDS CLARIFICATION: rol autorizado, datos requeridos y criterio para distinguir creación de modificación no declarados]

FR-WEB-010 El sistema DEBE permitir a `{rol}` crear o modificar servicios.
  ← Functional p. 7 / UI-processing inputs "Crear/Modificar Servicios"
  Escenario: Dado un `{rol}` autorizado, cuando solicita crear o modificar un servicio, entonces el sistema procesa la solicitud.
  [NEEDS CLARIFICATION: rol autorizado, datos requeridos y criterio para distinguir creación de modificación no declarados]

FR-WEB-011 El sistema DEBE permitir a `{rol}` modificar la agenda.
  ← Functional p. 7 / UI-processing inputs "Modificar Agenda"
  Escenario: Dado un `{rol}` autorizado, cuando solicita modificar la agenda, entonces el sistema procesa la solicitud.
  [NEEDS CLARIFICATION: rol autorizado y reglas de modificación no declarados]

FR-WEB-012 El sistema DEBE permitir a `{rol}` modificar datos de clientes.
  ← Functional p. 7 / UI-processing inputs "Modificar datos Clientes"
  Escenario: Dado un `{rol}` autorizado, cuando solicita modificar datos de un cliente, entonces el sistema procesa la solicitud.
  [NEEDS CLARIFICATION: rol autorizado y campos modificables no declarados]

FR-WEB-013 El sistema DEBE emitir una confirmación de modificación tras procesar una modificación.
  ← Functional p. 7 / UI-processing outputs "Respuesta Confirmacion de modificación"
  Escenario: Dado una solicitud de modificación procesada, cuando termina el procesamiento, entonces el sistema emite la confirmación de modificación.

FR-WEB-014 El sistema DEBE emitir una confirmación de creación tras procesar una creación.
  ← Functional p. 7 / UI-processing outputs "Respuesta Confirmacion de Creacion"
  Escenario: Dado una solicitud de creación procesada, cuando termina el procesamiento, entonces el sistema emite la confirmación de creación.

FR-WEB-015 El sistema DEBE emitir una confirmación de eliminación tras procesar una eliminación.
  ← Functional p. 7 / UI-processing outputs "Respuesta Confirmacion de Eliminacion"
  Escenario: Dado una solicitud de eliminación procesada, cuando termina el procesamiento, entonces el sistema emite la confirmación de eliminación.
  [NEEDS CLARIFICATION: no se declara una entrada de eliminación asociada]

FR-WEB-016 El sistema DEBE exponer una API de consulta de disponibilidad.
  ← Functional p. 7 / API outputs "Disponibilidad Query API"
  Escenario: Dado una solicitud de consulta de disponibilidad, cuando se invoca la API, entonces el sistema entrega la respuesta de disponibilidad.
  [NEEDS CLARIFICATION: contrato, consumidor, datos de respuesta y errores no declarados]

FR-WEB-017 El sistema DEBE exponer una API de consulta de servicios.
  ← Functional p. 7 / API outputs "Servicios Query API"
  Escenario: Dado una solicitud de consulta de servicios, cuando se invoca la API, entonces el sistema entrega la respuesta de servicios.
  [NEEDS CLARIFICATION: contrato, consumidor, datos de respuesta y errores no declarados]

FR-WEB-018 El sistema DEBE exponer una API de consulta de profesionales.
  ← Functional p. 7 / API outputs "Profesionales Query API"
  Escenario: Dado una solicitud de consulta de profesionales, cuando se invoca la API, entonces el sistema entrega la respuesta de profesionales.
  [NEEDS CLARIFICATION: contrato, consumidor, datos de respuesta y errores no declarados]

FR-WEB-019 El sistema DEBE exponer una API de comando para crear una reserva.
  ← Functional p. 7 / API outputs "Crear Reserva Command API"
  Escenario: Dado un comando para crear una reserva, cuando se invoca la API, entonces el sistema procesa el comando.
  [NEEDS CLARIFICATION: contrato, consumidor, datos de respuesta y errores no declarados]

FR-WEB-020 El sistema DEBE exponer una API de comando para actualizar una reserva.
  ← Functional p. 7 / API outputs "Actualizar Reserva Command API"
  Escenario: Dado un comando para actualizar una reserva, cuando se invoca la API, entonces el sistema procesa el comando.
  [NEEDS CLARIFICATION: contrato, consumidor, datos de respuesta y errores no declarados]

FR-WEB-021 El sistema DEBE exponer una API de comando para cancelar una reserva.
  ← Functional p. 7 / API outputs "Cancelar Reserva Command API"
  Escenario: Dado un comando para cancelar una reserva, cuando se invoca la API, entonces el sistema procesa el comando.
  [NEEDS CLARIFICATION: contrato, consumidor, datos de respuesta y errores no declarados]

FR-WEB-022 El sistema DEBE leer disponibilidad de agenda como entrada para sus operaciones.
  ← Functional p. 7 / Data imports "Disponibilidad Agenda"
  Escenario: Dado que existe disponibilidad de agenda, cuando una operación la requiere, entonces el sistema la lee.

FR-WEB-023 El sistema DEBE leer la ficha de clientes como entrada para sus operaciones.
  ← Functional p. 7 / Data imports "Ficha clientes"
  Escenario: Dado que existe una ficha de cliente, cuando una operación la requiere, entonces el sistema la lee.

FR-WEB-024 El sistema DEBE leer profesionales y especialidades como entrada para sus operaciones.
  ← Functional p. 7 / Data imports "Profesionales y especialidades"
  Escenario: Dado que existen profesionales y especialidades, cuando una operación los requiere, entonces el sistema los lee.

FR-WEB-025 El sistema DEBE leer el catálogo de servicios como entrada para sus operaciones.
  ← Functional p. 7 / Data imports "Catálogo de servicios"
  Escenario: Dado que existe un catálogo de servicios, cuando una operación lo requiere, entonces el sistema lo lee.

FR-WEB-026 El sistema DEBE leer el historial de conversación como entrada para sus operaciones.
  ← Functional p. 7 / Data imports "Historial Conversación"
  Escenario: Dado que existe un historial de conversación, cuando una operación lo requiere, entonces el sistema lo lee.

FR-WEB-027 El sistema DEBE leer reglas de negocio como entrada para sus operaciones.
  ← Functional p. 7 / Data imports "Reglas de negocio"
  Escenario: Dado que existen reglas de negocio, cuando una operación las requiere, entonces el sistema las lee.

FR-WEB-028 El sistema DEBE leer la configuración conversacional como entrada para sus operaciones.
  ← Functional p. 7 / Data imports "Configuración conversacional"
  Escenario: Dado que existe configuración conversacional, cuando una operación la requiere, entonces el sistema la lee.

FR-WEB-029 El sistema DEBE procesar un mensaje recibido.
  ← Functional p. 7 / Event handlers "Mensaje recibido"
  Escenario: Dado un mensaje recibido, cuando ocurre el evento, entonces el sistema lo procesa.

FR-WEB-030 El sistema DEBE procesar un cambio de estado de mensaje recibido.
  ← Functional p. 7 / Event handlers "Estado de mensaje recibido"
  Escenario: Dado un cambio de estado de mensaje recibido, cuando ocurre el evento, entonces el sistema lo procesa.

FR-WEB-031 El sistema DEBE derivar el caso ante un error de interpretación.
  ← Functional p. 7 / Event handlers "Error de interpretacion (derivar)"
  Escenario: Dado un error de interpretación, cuando ocurre el evento, entonces el sistema deriva el caso.
  [NEEDS CLARIFICATION: destinatario y mecanismo de derivación no declarados]

FR-WEB-032 El sistema DEBE notificar la cancelación de una cita.
  ← Functional p. 7 / Event triggers "Cita cancelada"
  Escenario: Dado una cita cancelada, cuando ocurre el evento, entonces el sistema emite la notificación.
  [NEEDS CLARIFICATION: destinatario y canal no declarados]

FR-WEB-033 El sistema DEBE notificar la modificación de una cita.
  ← Functional p. 7 / Event triggers "Cita Modificada"
  Escenario: Dado una cita modificada, cuando ocurre el evento, entonces el sistema emite la notificación.
  [NEEDS CLARIFICATION: destinatario y canal no declarados]

FR-WEB-034 El sistema DEBE notificar la creación de una cita.
  ← Functional p. 7 / Event triggers "Cita Creada"
  Escenario: Dado una cita creada, cuando ocurre el evento, entonces el sistema emite la notificación.
  [NEEDS CLARIFICATION: destinatario y canal no declarados]

FR-WEB-035 El sistema DEBE notificar una derivación a atención humana.
  ← Functional p. 7 / Event triggers "Derivación a atención humana"
  Escenario: Dado una derivación a atención humana, cuando ocurre el evento, entonces el sistema emite la notificación.
  [NEEDS CLARIFICATION: destinatario y canal no declarados]

FR-WEB-036 El sistema DEBE aplicar la gestión de conversación al procesar conversaciones.
  ← Functional p. 7 / Helpers "Gestión de conversación"
  Escenario: Dado una conversación en proceso, cuando el sistema la procesa, entonces aplica la gestión de conversación.
  [NEEDS CLARIFICATION: reglas observables de gestión no declaradas]

FR-WEB-037 El sistema DEBE seleccionar horarios para las operaciones que lo requieran.
  ← Functional p. 7 / Helpers "Selección de horarios"
  Escenario: Dado horarios disponibles, cuando una operación requiere una selección, entonces el sistema selecciona horarios.
  [NEEDS CLARIFICATION: criterios de selección no declarados]

FR-WEB-038 El sistema DEBE validar reservas antes de completar las operaciones que las involucren.
  ← Functional p. 7 / Helpers "Validación de reservas"
  Escenario: Dado una reserva a procesar, cuando el sistema la valida, entonces obtiene un resultado de validación antes de completar la operación.
  [NEEDS CLARIFICATION: reglas de validación y resultado ante rechazo no declarados]

FR-WEB-039 El sistema DEBE actualizar la agenda con información proveniente del Backend Agendamiento mediante un disparador temporal.
  ← Functional p. 7 / Jobs "Actualizacion de agenda proveniente de Backend Agendamiento"
  Escenario: Dado información de agenda disponible desde el Backend Agendamiento, cuando se activa el job, entonces el sistema actualiza la agenda.
  [NEEDS CLARIFICATION: periodicidad no declarada en el canvas]
  [NEEDS CLARIFICATION: ventana de ejecución y comportamiento ante fallo no declarados]

## Contexto para /speckit.plan (bundle Backend/Frontend Web)

Stack declarado: **"Javascript"**, **"Python"**, **"Docker"**, **"Object Storage"**, **"Nginx"**.

Constraints locales:

- **"GUI amigable"**. [NEEDS CLARIFICATION: criterio observable o métrica de usabilidad no declarados]
- **"Recibir derivacion de LLM para atencion humana"**. [NEEDS CLARIFICATION: contrato de la derivación, destinatario y tratamiento no declarados]

## Aclaraciones necesarias

- [NEEDS CLARIFICATION: `API inputs` está vacío; confirmar si este bundle no recibe APIs o si falta declarar sus contratos de entrada]
- [NEEDS CLARIFICATION: la entidad "Multimedia Web" no declara atributos]
- [NEEDS CLARIFICATION: Organization, Canvas, Version y Date están vacíos en la cabecera]
- [NEEDS CLARIFICATION: confirmar la correspondencia entre este bundle y el censo Structural, y el prefijo definitivo]

## Trazas

| Post-it | Destino trazado |
|---|---|
| E4-F7-BC-01 | Agrupador del bundle; aclaración de correspondencia Structural |
| E4-F7-UI-01 | FR-WEB-001 |
| E4-F7-UI-02 | FR-WEB-002 |
| E4-F7-UI-03 | FR-WEB-003 |
| E4-F7-UI-04 | FR-WEB-004 |
| E4-F7-DO-01 | §Entidades |
| E4-F7-UV-01 | FR-WEB-005 |
| E4-F7-UV-02 | FR-WEB-006 |
| E4-F7-UV-03 | FR-WEB-007 |
| E4-F7-UV-04 | FR-WEB-008 |
| E4-F7-UPI-01 | FR-WEB-009 |
| E4-F7-UPI-02 | FR-WEB-010 |
| E4-F7-UPI-03 | FR-WEB-011 |
| E4-F7-UPI-04 | FR-WEB-012 |
| E4-F7-UPO-01 | FR-WEB-013 |
| E4-F7-UPO-02 | FR-WEB-014 |
| E4-F7-UPO-03 | FR-WEB-015 |
| E4-F7-AO-01 | FR-WEB-016 |
| E4-F7-AO-02 | FR-WEB-017 |
| E4-F7-AO-03 | FR-WEB-018 |
| E4-F7-AO-04 | FR-WEB-019 |
| E4-F7-AO-05 | FR-WEB-020 |
| E4-F7-AO-06 | FR-WEB-021 |
| E4-F7-C-01 | Contexto para /speckit.plan; aclaración de métrica |
| E4-F7-C-02 | Contexto para /speckit.plan; aclaración de contrato |
| E4-F7-DI-01 | FR-WEB-022 |
| E4-F7-DI-02 | FR-WEB-023 |
| E4-F7-DI-03 | FR-WEB-024 |
| E4-F7-DI-04 | FR-WEB-025 |
| E4-F7-DI-05 | FR-WEB-026 |
| E4-F7-DI-06 | FR-WEB-027 |
| E4-F7-DI-07 | FR-WEB-028 |
| E4-F7-EH-01 | FR-WEB-029 |
| E4-F7-EH-02 | FR-WEB-030 |
| E4-F7-EH-03 | FR-WEB-031 |
| E4-F7-ET-01 | FR-WEB-032 |
| E4-F7-ET-02 | FR-WEB-033 |
| E4-F7-ET-03 | FR-WEB-034 |
| E4-F7-ET-04 | FR-WEB-035 |
| E4-F7-H-01 | FR-WEB-036 |
| E4-F7-H-02 | FR-WEB-037 |
| E4-F7-H-03 | FR-WEB-038 |
| E4-F7-J-01 | FR-WEB-039 |
| E4-F7-TS-01 | Contexto para /speckit.plan |
| E4-F7-TS-02 | Contexto para /speckit.plan |
| E4-F7-TS-03 | Contexto para /speckit.plan |
| E4-F7-TS-04 | Contexto para /speckit.plan |
| E4-F7-TS-05 | Contexto para /speckit.plan |

Balance: 48 post-it, 39 FR con prefijo `WEB`, 1 entidad, 20 aclaraciones explícitas y 1 sección vacía reportada (`API inputs`).
