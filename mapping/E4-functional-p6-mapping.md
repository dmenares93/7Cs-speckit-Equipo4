# E4 · Functional p. 6 → Spec Kit

### Bundle: Backend Agendamiento (Functional, p. 6)

El post-it del bundle, **"Backend Agendamiento"**, se asocia al bundle del censo
estructural **"Backend agendamiento (multi-tenant)"**. Se usa el prefijo
`AGENDAMIENTO`; la diferencia de denominación debe confirmarse.

Entidades: **Ficha clientes**, **Disponibilidad Agenda**, **Catálogo de servicios**,
**Profesionales y especialidades**, **Historial Conversación**, **Reglas de negocio** y
**Configuración conversacional** ← Data objects (7 post-it; atributos por confirmar).

## Requisitos funcionales

FR-AGENDAMIENTO-001 El sistema DEBE recibir consultas de disponibilidad mediante el contrato API declarado.
  ← Functional / API inputs "Disponibilidad Query API"
  Escenario: Dada una solicitud de consulta de disponibilidad, cuando llega al contrato API, entonces el sistema la recibe para su consulta.

FR-AGENDAMIENTO-002 El sistema DEBE recibir consultas de servicios mediante el contrato API declarado.
  ← Functional / API inputs "Servicios Query API"
  Escenario: Dada una solicitud de consulta de servicios, cuando llega al contrato API, entonces el sistema la recibe para su consulta.

FR-AGENDAMIENTO-003 El sistema DEBE recibir consultas de profesionales mediante el contrato API declarado.
  ← Functional / API inputs "Profesionales Query API"
  Escenario: Dada una solicitud de consulta de profesionales, cuando llega al contrato API, entonces el sistema la recibe para su consulta.

FR-AGENDAMIENTO-004 El sistema DEBE recibir consultas de historial de conversación mediante el contrato API declarado.
  ← Functional / API inputs "Historial de conversacion Query"
  Escenario: Dada una solicitud de historial de conversación, cuando llega al contrato API, entonces el sistema la recibe para su consulta.

FR-AGENDAMIENTO-005 El sistema DEBE recibir comandos para crear una reserva mediante el contrato API declarado.
  ← Functional / API inputs "Crear Reserva Command API"
  Escenario: Dado un comando de creación de reserva, cuando llega al contrato API, entonces el sistema lo recibe para procesarlo.

FR-AGENDAMIENTO-006 El sistema DEBE recibir comandos para actualizar una reserva mediante el contrato API declarado.
  ← Functional / API inputs "Actualizar Reserva Command API"
  Escenario: Dado un comando de actualización de reserva, cuando llega al contrato API, entonces el sistema lo recibe para procesarlo.

FR-AGENDAMIENTO-007 El sistema DEBE recibir comandos para cancelar una reserva mediante el contrato API declarado.
  ← Functional / API inputs "Cancelar Reserva Command API"
  Escenario: Dado un comando de cancelación de reserva, cuando llega al contrato API, entonces el sistema lo recibe para procesarlo.

FR-AGENDAMIENTO-008 El sistema DEBE recibir la conversación LLM mediante el contrato API declarado.
  ← Functional / API inputs "LLM Conversacion"
  Escenario: Dada una conversación LLM, cuando llega al contrato API, entonces el sistema la recibe para procesarla.

FR-AGENDAMIENTO-009 El sistema DEBE exponer el contrato de consulta de disponibilidad declarado.
  ← Functional / API outputs "Disponibilidad Query API"
  Escenario: Dada una solicitud al contrato de disponibilidad, cuando un consumidor autorizado la realiza, entonces el sistema expone la respuesta del contrato.

FR-AGENDAMIENTO-010 El sistema DEBE exponer el contrato de consulta de servicios declarado.
  ← Functional / API outputs "Servicios Query API"
  Escenario: Dada una solicitud al contrato de servicios, cuando un consumidor autorizado la realiza, entonces el sistema expone la respuesta del contrato.

FR-AGENDAMIENTO-011 El sistema DEBE exponer el contrato de consulta de profesionales declarado.
  ← Functional / API outputs "Profesionales Query API"
  Escenario: Dada una solicitud al contrato de profesionales, cuando un consumidor autorizado la realiza, entonces el sistema expone la respuesta del contrato.

FR-AGENDAMIENTO-012 El sistema DEBE exponer el contrato de comando para crear una reserva declarado.
  ← Functional / API outputs "Crear Reserva Command API"
  Escenario: Dado un consumidor autorizado, cuando invoca el comando de crear reserva, entonces el sistema expone el contrato declarado.

FR-AGENDAMIENTO-013 El sistema DEBE exponer el contrato de comando para actualizar una reserva declarado.
  ← Functional / API outputs "Actualizar Reserva Command API"
  Escenario: Dado un consumidor autorizado, cuando invoca el comando de actualizar reserva, entonces el sistema expone el contrato declarado.

FR-AGENDAMIENTO-014 El sistema DEBE exponer el contrato de comando para cancelar una reserva declarado.
  ← Functional / API outputs "Cancelar Reserva Command API"
  Escenario: Dado un consumidor autorizado, cuando invoca el comando de cancelar reserva, entonces el sistema expone el contrato declarado.

FR-AGENDAMIENTO-015 El sistema DEBE leer el historial de conversación declarado.
  ← Functional / Data imports "Historial de Conversación"
  Escenario: Dado historial de conversación disponible, cuando el sistema lo requiere, entonces lo lee.

FR-AGENDAMIENTO-016 El sistema DEBE leer la respuesta LLM declarada.
  ← Functional / Data imports "Respuesta LLM"
  Escenario: Dada una respuesta LLM disponible, cuando el sistema la requiere, entonces la lee.

FR-AGENDAMIENTO-017 El sistema DEBE persistir la disponibilidad de agenda declarada.
  ← Functional / Data exports "Disponibilidad Agenda"
  Escenario: Dada disponibilidad de agenda a persistir, cuando se completa la operación correspondiente, entonces el sistema la persiste.

FR-AGENDAMIENTO-018 El sistema DEBE persistir la ficha de clientes declarada.
  ← Functional / Data exports "Ficha clientes"
  Escenario: Dada una ficha de clientes a persistir, cuando se completa la operación correspondiente, entonces el sistema la persiste.

FR-AGENDAMIENTO-019 El sistema DEBE persistir los profesionales y especialidades declarados.
  ← Functional / Data exports "Profesionales y especialidades"
  Escenario: Dado un conjunto de profesionales y especialidades a persistir, cuando se completa la operación correspondiente, entonces el sistema lo persiste.

FR-AGENDAMIENTO-020 El sistema DEBE persistir el catálogo de servicios declarado.
  ← Functional / Data exports "Catálogo de servicios"
  Escenario: Dado un catálogo de servicios a persistir, cuando se completa la operación correspondiente, entonces el sistema lo persiste.

FR-AGENDAMIENTO-021 El sistema DEBE persistir el historial de conversación declarado.
  ← Functional / Data exports "Historial Conversación"
  Escenario: Dado historial de conversación a persistir, cuando se completa la operación correspondiente, entonces el sistema lo persiste.

FR-AGENDAMIENTO-022 El sistema DEBE persistir las reglas de negocio declaradas.
  ← Functional / Data exports "Reglas de negocio"
  Escenario: Dadas reglas de negocio a persistir, cuando se completa la operación correspondiente, entonces el sistema las persiste.

FR-AGENDAMIENTO-023 El sistema DEBE persistir la configuración conversacional declarada.
  ← Functional / Data exports "Configuración conversacional"
  Escenario: Dada una configuración conversacional a persistir, cuando se completa la operación correspondiente, entonces el sistema la persiste.

FR-AGENDAMIENTO-024 El sistema DEBE procesar el evento de mensaje recibido.
  ← Functional / Event handlers "Mensaje recibido"
  Escenario: Dado un mensaje recibido, cuando se produce el evento, entonces el sistema lo procesa.

FR-AGENDAMIENTO-025 El sistema DEBE derivar el caso ante un error de interpretación.
  ← Functional / Event handlers "Error de interpretacion (derivar)"
  Escenario: Dado un error de interpretación, cuando se produce el evento, entonces el sistema deriva el caso.
  [NEEDS CLARIFICATION: destino de la derivación no declarado en este canvas]

FR-AGENDAMIENTO-026 El sistema DEBE notificar el escalamiento a humano por error de interpretación.
  ← Functional / Event triggers "Escalamiento a humano por error de interpretacion"
  Escenario: Dado un escalamiento a humano por error de interpretación, cuando se activa el evento, entonces el sistema emite la notificación declarada.

FR-AGENDAMIENTO-027 El sistema DEBE notificar la conversación finalizada.
  ← Functional / Event triggers "Conversación finalizada"
  Escenario: Dada una conversación finalizada, cuando se activa el evento, entonces el sistema emite la notificación declarada.

FR-AGENDAMIENTO-028 El sistema DEBE notificar la cita creada.
  ← Functional / Event triggers "Cita creada"
  Escenario: Dada una cita creada, cuando se activa el evento, entonces el sistema emite la notificación declarada.

FR-AGENDAMIENTO-029 El sistema DEBE notificar la cita cancelada.
  ← Functional / Event triggers "Cita cancelada"
  Escenario: Dada una cita cancelada, cuando se activa el evento, entonces el sistema emite la notificación declarada.

FR-AGENDAMIENTO-030 El sistema DEBE notificar la cita actualizada.
  ← Functional / Event triggers "Cita actualizada"
  Escenario: Dada una cita actualizada, cuando se activa el evento, entonces el sistema emite la notificación declarada.

FR-AGENDAMIENTO-031 El sistema DEBE aplicar la recomendación de servicios declarada.
  ← Functional / Helpers "Recomendación de servicios"
  Escenario: Dados datos para recomendar servicios, cuando el sistema aplica la recomendación, entonces produce el resultado de recomendación.
  [NEEDS CLARIFICATION: criterios de recomendación no declarados]

FR-AGENDAMIENTO-032 El sistema DEBE seleccionar horarios.
  ← Functional / Helpers "Selección de horarios"
  Escenario: Dada disponibilidad de agenda, cuando el sistema selecciona horarios, entonces produce la selección.
  [NEEDS CLARIFICATION: criterios de selección no declarados]

FR-AGENDAMIENTO-033 El sistema DEBE validar las reservas antes de procesarlas.
  ← Functional / Helpers "Validación de reservas"
  Escenario: Dada una reserva a procesar, cuando el sistema la valida, entonces determina si cumple las reglas de validación declaradas.
  [NEEDS CLARIFICATION: reglas de validación no declaradas]

FR-AGENDAMIENTO-034 El sistema DEBE ejecutar la limpieza de sesiones expiradas LLM mediante un disparador temporal.
  ← Functional / Jobs "Limpieza de sesiones expiradas LLM"
  Escenario: Dadas sesiones LLM expiradas, cuando se activa el disparador temporal, entonces el sistema ejecuta su limpieza.
  [NEEDS CLARIFICATION: periodicidad no declarada en el canvas]
  [NEEDS CLARIFICATION: ventana de ejecución y comportamiento ante fallo no declarados]

FR-AGENDAMIENTO-035 El sistema DEBE ejecutar la detección de alucinaciones mediante un disparador temporal.
  ← Functional / Jobs "Detección de Alucinaciones"
  Escenario: Dado contenido a evaluar, cuando se activa el disparador temporal, entonces el sistema ejecuta la detección de alucinaciones.
  [NEEDS CLARIFICATION: periodicidad no declarada en el canvas]
  [NEEDS CLARIFICATION: ventana de ejecución y comportamiento ante fallo no declarados]

FR-AGENDAMIENTO-036 El sistema DEBE ejecutar el evaluador score mediante un disparador temporal.
  ← Functional / Jobs "Evaluador Score"
  Escenario: Dado contenido sujeto a evaluación, cuando se activa el disparador temporal, entonces el sistema ejecuta el evaluador score.
  [NEEDS CLARIFICATION: periodicidad no declarada en el canvas]
  [NEEDS CLARIFICATION: ventana de ejecución y comportamiento ante fallo no declarados]

FR-AGENDAMIENTO-037 El sistema DEBE liberar reservas sin confirmar mediante un disparador temporal.
  ← Functional / Jobs "Liberador reservas sin confirmar"
  Escenario: Dadas reservas sin confirmar, cuando se activa el disparador temporal, entonces el sistema las libera.
  [NEEDS CLARIFICATION: periodicidad no declarada en el canvas]
  [NEEDS CLARIFICATION: ventana de ejecución y comportamiento ante fallo no declarados]

## Contexto para `/speckit.plan` (bundle Backend Agendamiento)

Stack declarado: **Python**, **Docker** y **PostgreSQL**.

Restricciones locales:

- No generar reservas duplicadas.
- No ofrecer horarios no disponibles.
- Confirmar antes de modificar una cita.
- Mantener trazabilidad de las operaciones.

Las restricciones se mantienen fuera de `spec.md` hasta definir sus criterios verificables.

## Aclaraciones necesarias

- [NEEDS CLARIFICATION: confirmar que "Backend Agendamiento" corresponde al bundle estructural "Backend agendamiento (multi-tenant)" y, por tanto, el prefijo `AGENDAMIENTO`]
- [NEEDS CLARIFICATION: atributos de las 7 entidades no declarados]
- [NEEDS CLARIFICATION: no se declaran personas, roles ni interfaz humana; las secciones vacías User inputs y UI-processing inputs son coherentes con un backend]
- [NEEDS CLARIFICATION: User visualizations, reports & notifications está vacío; confirmar si este backend no tiene visualizaciones ni notificaciones dirigidas a usuarios]
- [NEEDS CLARIFICATION: contratos, respuestas, consumidores y tratamiento de errores de las APIs no declarados]
- [NEEDS CLARIFICATION: los destinos de las notificaciones de eventos no están declarados]
- [NEEDS CLARIFICATION: criterios verificables para las cuatro restricciones locales no declarados]
- [NEEDS CLARIFICATION: System, Organization, Canvas, Version y Date están vacíos en la cabecera]

## Trazas

| Post-it | Destino trazado |
|---|---|
| E4-F6-BC-01 | §Bundle y prefijo |
| E4-F6-DO-01 | §Entidades |
| E4-F6-DO-02 | §Entidades |
| E4-F6-DO-03 | §Entidades |
| E4-F6-DO-04 | §Entidades |
| E4-F6-DO-05 | §Entidades |
| E4-F6-DO-06 | §Entidades |
| E4-F6-DO-07 | §Entidades |
| E4-F6-AI-01 | FR-AGENDAMIENTO-001 |
| E4-F6-AI-02 | FR-AGENDAMIENTO-002 |
| E4-F6-AI-03 | FR-AGENDAMIENTO-003 |
| E4-F6-AI-04 | FR-AGENDAMIENTO-004 |
| E4-F6-AI-05 | FR-AGENDAMIENTO-005 |
| E4-F6-AI-06 | FR-AGENDAMIENTO-006 |
| E4-F6-AI-07 | FR-AGENDAMIENTO-007 |
| E4-F6-AI-08 | FR-AGENDAMIENTO-008 |
| E4-F6-AO-01 | FR-AGENDAMIENTO-009 |
| E4-F6-AO-02 | FR-AGENDAMIENTO-010 |
| E4-F6-AO-03 | FR-AGENDAMIENTO-011 |
| E4-F6-AO-04 | FR-AGENDAMIENTO-012 |
| E4-F6-AO-05 | FR-AGENDAMIENTO-013 |
| E4-F6-AO-06 | FR-AGENDAMIENTO-014 |
| E4-F6-C-01 | §Contexto para plan, restricción local |
| E4-F6-C-02 | §Contexto para plan, restricción local |
| E4-F6-C-03 | §Contexto para plan, restricción local |
| E4-F6-C-04 | §Contexto para plan, restricción local |
| E4-F6-DI-01 | FR-AGENDAMIENTO-015 |
| E4-F6-DI-02 | FR-AGENDAMIENTO-016 |
| E4-F6-DE-01 | FR-AGENDAMIENTO-017 |
| E4-F6-DE-02 | FR-AGENDAMIENTO-018 |
| E4-F6-DE-03 | FR-AGENDAMIENTO-019 |
| E4-F6-DE-04 | FR-AGENDAMIENTO-020 |
| E4-F6-DE-05 | FR-AGENDAMIENTO-021 |
| E4-F6-DE-06 | FR-AGENDAMIENTO-022 |
| E4-F6-DE-07 | FR-AGENDAMIENTO-023 |
| E4-F6-EH-01 | FR-AGENDAMIENTO-024 |
| E4-F6-EH-02 | FR-AGENDAMIENTO-025 |
| E4-F6-ET-01 | FR-AGENDAMIENTO-026 |
| E4-F6-ET-02 | FR-AGENDAMIENTO-027 |
| E4-F6-ET-03 | FR-AGENDAMIENTO-028 |
| E4-F6-ET-04 | FR-AGENDAMIENTO-029 |
| E4-F6-ET-05 | FR-AGENDAMIENTO-030 |
| E4-F6-H-01 | FR-AGENDAMIENTO-031 |
| E4-F6-H-02 | FR-AGENDAMIENTO-032 |
| E4-F6-H-03 | FR-AGENDAMIENTO-033 |
| E4-F6-J-01 | FR-AGENDAMIENTO-034 |
| E4-F6-J-02 | FR-AGENDAMIENTO-035 |
| E4-F6-J-03 | FR-AGENDAMIENTO-036 |
| E4-F6-J-04 | FR-AGENDAMIENTO-037 |
| E4-F6-TS-01 | §Contexto para plan, stack declarado |
| E4-F6-TS-02 | §Contexto para plan, stack declarado |
| E4-F6-TS-03 | §Contexto para plan, stack declarado |

Balance: 52 post-it, 37 FR con prefijo `AGENDAMIENTO`, 7 entidades, 8 aclaraciones y 4 secciones vacías reportadas.
