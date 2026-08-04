# E4 · Functional p. 5 → Spec Kit

### Bundle: Agente conversacional (Functional, p. 5)

Se vincula provisionalmente al bundle estructural **"Backend / Agente conversacional y de reservas"**. Se usa el prefijo `AGC`; el canvas funcional no declara de forma inequívoca si representa todo ese bundle o solo su parte conversacional.

Entidades: **Conversación**, **Mensaje**, **Contexto**, **Intención**, **Prompt** y **Estado Conversacional** ← Data objects (6 post-it; atributos por confirmar).

## Requisitos funcionales

FR-AGC-001 El sistema DEBE aceptar un mensaje de WhatsApp como entrada conversacional.
  ← Functional / User inputs "Mensaje WhatsApp"
  Escenario: Dado un mensaje de WhatsApp, cuando llega al sistema, entonces queda disponible para su procesamiento conversacional.

FR-AGC-002 El sistema DEBE aceptar un audio de WhatsApp como entrada conversacional.
  ← Functional / User inputs "Audio WhatsApp"
  Escenario: Dado un audio de WhatsApp, cuando llega al sistema, entonces queda disponible para su procesamiento conversacional.

FR-AGC-003 El sistema DEBE aceptar una imagen de WhatsApp como entrada conversacional.
  ← Functional / User inputs "Imagen WhatsApp"
  Escenario: Dada una imagen de WhatsApp, cuando llega al sistema, entonces queda disponible para su procesamiento conversacional.

FR-AGC-004 El sistema DEBE aceptar una ubicación de WhatsApp como entrada conversacional.
  ← Functional / User inputs "Ubicación WhatsApp"
  Escenario: Dada una ubicación de WhatsApp, cuando llega al sistema, entonces queda disponible para su procesamiento conversacional.

FR-AGC-005 El sistema DEBE aceptar un documento de WhatsApp como entrada conversacional.
  ← Functional / User inputs "Documento WhatsApp"
  Escenario: Dado un documento de WhatsApp, cuando llega al sistema, entonces queda disponible para su procesamiento conversacional.

FR-AGC-006 El sistema DEBE permitir confirmar una cita mediante la acción "Confirmar Cita".
  ← Functional / UI-processing inputs "Confirmar Cita"
  Escenario: Dada una cita pendiente de confirmación, cuando se solicita confirmarla, entonces el sistema procesa la confirmación.

FR-AGC-007 El sistema DEBE permitir cancelar una cita mediante la acción "Cancelar Cita".
  ← Functional / UI-processing inputs "Cancelar Cita"
  Escenario: Dada una cita existente, cuando se solicita cancelarla, entonces el sistema procesa la cancelación.

FR-AGC-008 El sistema DEBE entregar disponibilidad horaria mediante la acción "Entregar disponibilidad horaria".
  ← Functional / UI-processing inputs "Entregar disponibilidad horaria"
  Escenario: Dada una solicitud de disponibilidad, cuando se ejecuta la acción, entonces el sistema entrega disponibilidad horaria.

FR-AGC-009 El sistema DEBE emitir una respuesta conversacional.
  ← Functional / User visualizations, reports & notifications "Respuesta conversacional"
  Escenario: Dada una interacción procesada, cuando se genera una respuesta, entonces el sistema la presenta por el canal conversacional.

FR-AGC-010 El sistema DEBE emitir una confirmación de reserva.
  ← Functional / User visualizations, reports & notifications "Confirmación de reserva"
  Escenario: Dada una reserva confirmada, cuando finaliza la confirmación, entonces el sistema comunica la confirmación de reserva.

FR-AGC-011 El sistema DEBE presentar una propuesta de horarios.
  ← Functional / User visualizations, reports & notifications "Propuesta de horarios"
  Escenario: Dada una consulta de disponibilidad, cuando existen horarios candidatos, entonces el sistema presenta una propuesta de horarios.

FR-AGC-012 El sistema DEBE emitir un recordatorio.
  ← Functional / User visualizations, reports & notifications "Recordatorio"
  Escenario: Dado un recordatorio que debe comunicarse, cuando se activa, entonces el sistema lo emite.

FR-AGC-013 El sistema DEBE emitir una respuesta de confirmación de cita.
  ← Functional / UI-processing outputs "Respuesta Confirmación de cita"
  Escenario: Dada una solicitud de confirmación procesada, cuando concluye, entonces el sistema emite su respuesta.

FR-AGC-014 El sistema DEBE emitir una respuesta de cancelación de cita.
  ← Functional / UI-processing outputs "Respuesta Cancelación de cita"
  Escenario: Dada una solicitud de cancelación procesada, cuando concluye, entonces el sistema emite su respuesta.

FR-AGC-015 El sistema DEBE emitir la disponibilidad horaria entregada.
  ← Functional / UI-processing outputs "Disponibilidad horaria entregada"
  Escenario: Dada una consulta de disponibilidad procesada, cuando concluye, entonces el sistema emite la disponibilidad horaria entregada.

FR-AGC-016 El sistema DEBE recibir mensajes de WhatsApp mediante el webhook declarado.
  ← Functional / API inputs "Webhook: mensaje de WhatsApp"
  Escenario: Dado un mensaje enviado por WhatsApp, cuando el webhook lo recibe, entonces el sistema inicia su procesamiento.

FR-AGC-017 El sistema DEBE recibir estados de mensaje mediante el webhook declarado.
  ← Functional / API inputs "Webhook: estado de mensaje"
  Escenario: Dado un cambio de estado de un mensaje, cuando el webhook lo recibe, entonces el sistema registra el estado recibido.

FR-AGC-018 El sistema DEBE consultar disponibilidad mediante la API declarada.
  ← Functional / API outputs "Disponibilidad Query API"
  Escenario: Dada una necesidad de disponibilidad, cuando el sistema realiza la consulta, entonces recibe la respuesta de la API.

FR-AGC-019 El sistema DEBE consultar servicios mediante la API declarada.
  ← Functional / API outputs "Servicios Query API"
  Escenario: Dada una necesidad de servicios, cuando el sistema realiza la consulta, entonces recibe la respuesta de la API.

FR-AGC-020 El sistema DEBE consultar profesionales mediante la API declarada.
  ← Functional / API outputs "Profesionales Query API"
  Escenario: Dada una necesidad de profesionales, cuando el sistema realiza la consulta, entonces recibe la respuesta de la API.

FR-AGC-021 El sistema DEBE consultar el historial de conversación mediante la API declarada.
  ← Functional / API outputs "Historial de conversacion Query"
  Escenario: Dada una conversación, cuando el sistema consulta su historial, entonces recibe la respuesta de la API.

FR-AGC-022 El sistema DEBE solicitar la creación de una reserva mediante la API de comandos declarada.
  ← Functional / API outputs "Crear Reserva Command API"
  Escenario: Dada una reserva a crear, cuando el sistema emite el comando, entonces solicita su creación a la API.

FR-AGC-023 El sistema DEBE solicitar la actualización de una reserva mediante la API de comandos declarada.
  ← Functional / API outputs "Actualizar Reserva Command API"
  Escenario: Dada una reserva a actualizar, cuando el sistema emite el comando, entonces solicita su actualización a la API.

FR-AGC-024 El sistema DEBE solicitar la cancelación de una reserva mediante la API de comandos declarada.
  ← Functional / API outputs "Cancelar Reserva Command API"
  Escenario: Dada una reserva a cancelar, cuando el sistema emite el comando, entonces solicita su cancelación a la API.

FR-AGC-025 El sistema DEBE intercambiar una conversación con la API LLM declarada.
  ← Functional / API outputs "LLM Conversacion"
  Escenario: Dada una interacción que requiere procesamiento lingüístico, cuando el sistema invoca la API LLM, entonces intercambia la conversación declarada.

FR-AGC-026 El sistema DEBE leer la ficha del cliente.
  ← Functional / Data imports "Ficha del cliente"
  Escenario: Dada una interacción de un cliente, cuando se requiere su ficha, entonces el sistema la lee.

FR-AGC-027 El sistema DEBE leer la configuración conversacional.
  ← Functional / Data imports "Configuración conversacional"
  Escenario: Dada una interacción conversacional, cuando se inicia su procesamiento, entonces el sistema lee la configuración conversacional.

FR-AGC-028 El sistema DEBE leer el historial de conversación.
  ← Functional / Data imports "Historial de Conversación"
  Escenario: Dada una conversación, cuando se requiere su continuidad, entonces el sistema lee su historial.

FR-AGC-029 El sistema DEBE leer el catálogo de servicios.
  ← Functional / Data imports "Catalogo de servicios"
  Escenario: Dada una consulta sobre servicios, cuando se procesa, entonces el sistema lee el catálogo de servicios.

FR-AGC-030 El sistema DEBE leer la disponibilidad de agenda.
  ← Functional / Data imports "Disponibilidad de Agenda"
  Escenario: Dada una consulta de horarios, cuando se procesa, entonces el sistema lee la disponibilidad de agenda.

FR-AGC-031 El sistema DEBE leer las reglas de negocio antes de ejecutar acciones.
  ← Functional / Data imports "Reglas de negocio"
  Escenario: Dada una acción solicitada, cuando el sistema la evalúa, entonces lee las reglas de negocio aplicables.

FR-AGC-032 El sistema DEBE persistir el historial de conversación.
  ← Functional / Data exports "Historial de Conversación"
  Escenario: Dada una conversación procesada, cuando corresponde conservar su historial, entonces el sistema lo persiste.

FR-AGC-033 El sistema DEBE procesar el evento "Mensaje recibido".
  ← Functional / Event handlers "Mensaje recibido"
  Escenario: Dado un mensaje recibido, cuando se produce el evento, entonces el sistema inicia su tratamiento.

FR-AGC-034 El sistema DEBE procesar el evento "Multimedia recibida".
  ← Functional / Event handlers "Multimedia recibida"
  Escenario: Dado contenido multimedia recibido, cuando se produce el evento, entonces el sistema inicia su tratamiento.

FR-AGC-035 El sistema DEBE procesar el evento "Recordatorio de cita".
  ← Functional / Event handlers "Recordatorio de cita"
  Escenario: Dado un recordatorio de cita, cuando se produce el evento, entonces el sistema lo procesa.

FR-AGC-036 El sistema DEBE derivar a atención humana ante el evento "Error de interpretacion (derivar)".
  ← Functional / Event handlers "Error de interpretacion (derivar)"
  Escenario: Dado un error de interpretación, cuando se produce el evento, entonces el sistema deriva la atención a una persona.

FR-AGC-037 El sistema DEBE procesar el evento "Hora liberada".
  ← Functional / Event handlers "Hora liberada"
  Escenario: Dada una hora liberada, cuando se produce el evento, entonces el sistema la procesa.

FR-AGC-038 El sistema DEBE procesar el evento "Conversación reanudada".
  ← Functional / Event handlers "Conversación reanudada"
  Escenario: Dada una conversación reanudada, cuando se produce el evento, entonces el sistema reanuda su procesamiento.

FR-AGC-039 El sistema DEBE emitir el evento "Mensaje IN or OUT" para el mensaje entrante o saliente.
  ← Functional / Event triggers "Mensaje IN or OUT"
  Escenario: Dado un mensaje entrante o saliente, cuando se procesa, entonces el sistema emite el evento declarado.

FR-AGC-040 El sistema DEBE construir un prompt para la conversación.
  ← Functional / Helpers "Constructor de Prompt"
  Escenario: Dado el contexto disponible, cuando se requiere una interacción con el LLM, entonces el sistema construye un prompt.

FR-AGC-041 El sistema DEBE conservar y recuperar el contexto conversacional.
  ← Functional / Helpers "Gestor de Contexto"
  Escenario: Dada una conversación en curso, cuando se procesa una interacción, entonces el sistema conserva y recupera su contexto.

FR-AGC-042 El sistema DEBE depurar el historial conversacional.
  ← Functional / Helpers "Depurar historial conversacional"
  Escenario: Dado un historial conversacional, cuando se ejecuta su depuración, entonces el sistema aplica la depuración declarada.

FR-AGC-043 El sistema DEBE recomendar servicios.
  ← Functional / Helpers "Recomendación de servicios"
  Escenario: Dada una interacción conversacional, cuando corresponde recomendar servicios, entonces el sistema emite la recomendación.

FR-AGC-044 El sistema DEBE moderar contenido.
  ← Functional / Helpers "Moderación de Contenido"
  Escenario: Dado contenido recibido o generado, cuando se procesa, entonces el sistema aplica moderación de contenido.

FR-AGC-045 El sistema DEBE clasificar la intención.
  ← Functional / Helpers "Clasificador de intención"
  Escenario: Dada una entrada conversacional, cuando se procesa, entonces el sistema clasifica su intención.

FR-AGC-046 El sistema DEBE detectar la intención.
  ← Functional / Helpers "Detección de intención"
  Escenario: Dada una entrada conversacional, cuando se procesa, entonces el sistema detecta una intención.

FR-AGC-047 El sistema DEBE registrar la conversación mediante un job.
  ← Functional / Jobs "Registrar conversación"
  Escenario: Dada una conversación a registrar, cuando se ejecuta el job, entonces el sistema registra la conversación.
  [NEEDS CLARIFICATION: periodicidad, ventana de ejecución y comportamiento ante fallo no declarados en el canvas]

FR-AGC-048 El sistema DEBE actualizar el contexto conversacional mediante un job.
  ← Functional / Jobs "Actualizar contexto conversacional"
  Escenario: Dado un contexto conversacional, cuando se ejecuta el job, entonces el sistema lo actualiza.
  [NEEDS CLARIFICATION: periodicidad, ventana de ejecución y comportamiento ante fallo no declarados en el canvas]

FR-AGC-049 El sistema DEBE limpiar el contexto expirado mediante un job.
  ← Functional / Jobs "Limpiar contexto expirado"
  Escenario: Dado un contexto expirado, cuando se ejecuta el job, entonces el sistema lo limpia.
  [NEEDS CLARIFICATION: periodicidad, ventana de ejecución y comportamiento ante fallo no declarados en el canvas]

FR-AGC-050 El sistema DEBE resumir la conversación mediante un job.
  ← Functional / Jobs "Resumir conversación"
  Escenario: Dada una conversación, cuando se ejecuta el job, entonces el sistema genera su resumen.
  [NEEDS CLARIFICATION: periodicidad, ventana de ejecución y comportamiento ante fallo no declarados en el canvas]

## Contexto para `/speckit.plan` (bundle Agente conversacional)

Stack declarado: **"WhatsApp Business API"**, **"Meta Business Suite"**, **"LLM API"**.

Restricciones locales declaradas:

- "Mantener contexto conversacional".
- "Ejecutar acciones únicamente autorizadas por las reglas de negocio".
- "Trazabilidad de las conversaciones".
- "Baja latencia en las respuestas".
- "Permitir derivación a atención humana".

## Aclaraciones necesarias

- [NEEDS CLARIFICATION: confirmar si "Agente conversacional" corresponde al bundle estructural "Backend / Agente conversacional y de reservas" y si el prefijo `AGC` es el aprobado en el censo.]
- [NEEDS CLARIFICATION: atributos, identificadores y relaciones de Conversación, Mensaje, Contexto, Intención, Prompt y Estado Conversacional no están declarados.]
- [NEEDS CLARIFICATION: contratos, parámetros, respuestas y errores de los webhooks y APIs declarados no están especificados.]
- [NEEDS CLARIFICATION: la sección separa "Clasificador de intención" y "Detección de intención" sin precisar su diferencia funcional.]
- [NEEDS CLARIFICATION: la restricción "Baja latencia en las respuestas" no declara una métrica verificable.]

## Trazas

| Post-it | Destino trazado |
|---|---|
| E4-F5-BC-01 | Agrupador: Bundle Agente conversacional; aclaración de censo |
| E4-F5-UI-01 | FR-AGC-001 |
| E4-F5-UI-02 | FR-AGC-002 |
| E4-F5-UI-03 | FR-AGC-003 |
| E4-F5-UI-04 | FR-AGC-004 |
| E4-F5-UI-05 | FR-AGC-005 |
| E4-F5-DO-01 | §Entidades: Conversación |
| E4-F5-DO-02 | §Entidades: Mensaje |
| E4-F5-DO-03 | §Entidades: Contexto |
| E4-F5-DO-04 | §Entidades: Intención |
| E4-F5-DO-05 | §Entidades: Prompt |
| E4-F5-DO-06 | §Entidades: Estado Conversacional |
| E4-F5-UV-01 | FR-AGC-009 |
| E4-F5-UV-02 | FR-AGC-010 |
| E4-F5-UV-03 | FR-AGC-011 |
| E4-F5-UV-04 | FR-AGC-012 |
| E4-F5-UPI-01 | FR-AGC-006 |
| E4-F5-UPI-02 | FR-AGC-007 |
| E4-F5-UPI-03 | FR-AGC-008 |
| E4-F5-UPO-01 | FR-AGC-013 |
| E4-F5-UPO-02 | FR-AGC-014 |
| E4-F5-UPO-03 | FR-AGC-015 |
| E4-F5-AI-01 | FR-AGC-016 |
| E4-F5-AI-02 | FR-AGC-017 |
| E4-F5-AO-01 | FR-AGC-018 |
| E4-F5-AO-02 | FR-AGC-019 |
| E4-F5-AO-03 | FR-AGC-020 |
| E4-F5-AO-04 | FR-AGC-021 |
| E4-F5-AO-05 | FR-AGC-022 |
| E4-F5-AO-06 | FR-AGC-023 |
| E4-F5-AO-07 | FR-AGC-024 |
| E4-F5-AO-08 | FR-AGC-025 |
| E4-F5-C-01 | Contexto para `/speckit.plan`: restricción local |
| E4-F5-C-02 | Contexto para `/speckit.plan`: restricción local |
| E4-F5-C-03 | Contexto para `/speckit.plan`: restricción local |
| E4-F5-C-04 | Contexto para `/speckit.plan`: restricción local |
| E4-F5-C-05 | Contexto para `/speckit.plan`: restricción local |
| E4-F5-DI-01 | FR-AGC-026 |
| E4-F5-DI-02 | FR-AGC-027 |
| E4-F5-DI-03 | FR-AGC-028 |
| E4-F5-DI-04 | FR-AGC-029 |
| E4-F5-DI-05 | FR-AGC-030 |
| E4-F5-DI-06 | FR-AGC-031 |
| E4-F5-DE-01 | FR-AGC-032 |
| E4-F5-EH-01 | FR-AGC-033 |
| E4-F5-EH-02 | FR-AGC-034 |
| E4-F5-EH-03 | FR-AGC-035 |
| E4-F5-EH-04 | FR-AGC-036 |
| E4-F5-EH-05 | FR-AGC-037 |
| E4-F5-EH-06 | FR-AGC-038 |
| E4-F5-ET-01 | FR-AGC-039 |
| E4-F5-H-01 | FR-AGC-040 |
| E4-F5-H-02 | FR-AGC-041 |
| E4-F5-H-03 | FR-AGC-042 |
| E4-F5-H-04 | FR-AGC-043 |
| E4-F5-H-05 | FR-AGC-044 |
| E4-F5-H-06 | FR-AGC-045 |
| E4-F5-H-07 | FR-AGC-046 |
| E4-F5-J-01 | FR-AGC-047 |
| E4-F5-J-02 | FR-AGC-048 |
| E4-F5-J-03 | FR-AGC-049 |
| E4-F5-J-04 | FR-AGC-050 |
| E4-F5-TS-01 | Contexto para `/speckit.plan`: stack declarado |
| E4-F5-TS-02 | Contexto para `/speckit.plan`: stack declarado |
| E4-F5-TS-03 | Contexto para `/speckit.plan`: stack declarado |

Balance Functional p. 5: **65 post-it**, **50 FR con prefijo AGC**, **6 entidades**, **5 aclaraciones generales** y **4 aclaraciones de jobs**. El censo estructural declara además los bundles "Backend agendamiento (multi-tenant)", "Backend / Pagina web admin locales (multi-tenant)", "Pagina web admin locales", "PostgreSQL", "Storage", "MongoDB", "Docker", "Servicio LLM" y "whatsapp business" sin que este canvas los cubra; se requieren sus Functional Canvas o una confirmación de alcance.
