# E4 · Architectural Context → Spec Kit

## Fragmento para `/speckit.constitution`

### Objetivos de la organización

- O1: "Automatizar la atención conversacional".
- O2: "Incrementar la ocupación efectiva de las agendas".
- O3: "Reducir la carga administrativa del centro".
- O4: "Escalar el servicio para múltiples centros de belleza".
- O5: "Brindar atención permanente mediante canales digitales 24/7".
- O6: "Mejorar la experiencia del cliente".

← ACC / Business strategy "Automatizar la atención conversacional"; "Incrementar la ocupación efectiva de las agendas"; "Reducir la carga administrativa del centro"; "Escalar el servicio para múltiples centros de belleza"; "Brindar atención permanente mediante canales digitales 24/7"; "Mejorar la experiencia del cliente"

### Principios de plataforma

P1: Adoptar una "Plataforma SaaS". [ACC / IT strategy]

P2: Diseñar con enfoque "Cloud Native". [ACC / IT strategy]

P3: Mantener una integración desacoplada, en la que los sistemas de los clientes se conecten a las API expuestas por nuestro sistema. [ACC / IT strategy; corrección de definición posterior al canvas]

P4: Mantener "Configuración centralizada para múltiples centros". [ACC / IT strategy]

### Principios de negocio

P5: "La experiencia del cliente tiene prioridad". [ACC / Business principles]

P6: "Automatizar sin modificar la operación del centro". [ACC / Business principles]

P7: "Mantener una única fuente de información para las reservas". [ACC / Business principles]

P8: "Facilitar la autogestión del cliente". [ACC / Business principles]

P9: "Minimizar el impacto sobre los procesos actuales". [ACC / Business principles]

### Principios técnicos

P10: Aplicar "Bajo acoplamiento". [ACC / Technical principles]

P11: Aplicar "Alta cohesión". [ACC / Technical principles]

P12: Priorizar "Configuración antes que personalización". [ACC / Technical principles]

P13: Construir "Componentes reutilizables". [ACC / Technical principles]

P14: Aplicar "Escalabilidad horizontal". [ACC / Technical principles]

P15: Implementar "Integración mediante adapters". [ACC / Technical principles]

P16: Mantener "Observabilidad mediante logging y monitoreo". [ACC / Technical principles]

## Fragmento para `/speckit.specify`

### Partes interesadas que validan la aceptación

Las partes interesadas declaradas incluyen clientes, personal del centro, administración, el sistema de gestión existente, el proveedor del canal de mensajería y el equipo de operación. La asignación de cada una a requisitos concretos queda por declarar.

← ACC / Stakeholders "Cliente"; "Profesional del Centro"; "Administrador del centro"; "Sistema de Agenda / ERP del centro"; "WhatsApp Business"; "Equipo de Operación ConfIA"

### Criterios de éxito

CE-001: Reducir el tiempo de respuesta al cliente.
  ← ACC / Business goals & drivers "Reducir tiempo de respuesta al cliente"
  [NEEDS CLARIFICATION: ¿medido cómo? ¿métrica y línea base?]

CE-002: Incrementar la conversión de consultas en reservas.
  ← ACC / Business goals & drivers "Incrementar conversión de consultas en reservas"
  [NEEDS CLARIFICATION: ¿medido cómo? ¿métrica y línea base?]

CE-003: Recuperar automáticamente horas canceladas.
  ← ACC / Business goals & drivers "Recuperar automáticamente horas canceladas"
  [NEEDS CLARIFICATION: ¿medido cómo? ¿métrica y línea base?]

CE-004: Reducir inasistencias mediante recordatorios automáticos.
  ← ACC / Business goals & drivers "Reducir inasistencias mediante recordatorios automáticos"
  [NEEDS CLARIFICATION: ¿medido cómo? ¿métrica y línea base?]

CE-005: Mantener sincronizada la agenda del centro.
  ← ACC / Business goals & drivers "Mantener sincronizada la agenda del centro"
  [NEEDS CLARIFICATION: ¿medido cómo? ¿métrica y línea base?]

CE-006: Reducir los no-shows.
  ← ACC / Business goals & drivers "Reducir los no-shows"
  [NEEDS CLARIFICATION: ¿medido cómo? ¿métrica y línea base?]

CE-007: Centralizar la gestión de reservas.
  ← ACC / Business goals & drivers "Centralizar la gestión de reservas"
  [NEEDS CLARIFICATION: ¿medido cómo? ¿métrica y línea base?]

### Requisitos no funcionales

NFR-001 El sistema DEBE alcanzar alta disponibilidad.
  ← ACC / Technology goals & drivers "Alta disponibilidad"
  [NEEDS CLARIFICATION: métrica, período de medición y objetivo no declarados]

NFR-002 El sistema DEBE escalar ante la demanda.
  ← ACC / Technology goals & drivers "Escalabilidad"
  [NEEDS CLARIFICATION: carga, métrica y objetivo no declarados]

NFR-003 El sistema DEBE proteger la seguridad del sistema.
  ← ACC / Technology goals & drivers "Seguridad"
  [NEEDS CLARIFICATION: controles y criterio verificable no declarados]

NFR-004 El sistema DEBE exponer interfaces de integración desacopladas para que los sistemas de los clientes se conecten a él.
  ← ACC / Technology goals & drivers "Integrabilidad"
  [NEEDS CLARIFICATION: sistemas de clientes, contratos y criterio verificable no declarados]

NFR-005 El sistema DEBE responder con baja latencia conversacional.
  ← ACC / Technology goals & drivers "Baja latencia conversacional"
  [NEEDS CLARIFICATION: umbral de latencia y percentil de medición no declarados]

NFR-006 El sistema DEBE mantener su mantenibilidad.
  ← ACC / Technology goals & drivers "Mantenibilidad"
  [NEEDS CLARIFICATION: indicador y objetivo de mantenibilidad no declarados]

NFR-007 El sistema DEBE proteger los datos personales.
  ← ACC / Technology standards & policies "Protección de datos personales"
  [NEEDS CLARIFICATION: controles, datos cubiertos y criterio verificable no declarados]

### Restricciones

R-001: Aplicar la "Política de confirmación de reservas".
  ← ACC / Business standards & policies "Política de confirmación de reservas"
  [NEEDS CLARIFICATION: contenido de la política no declarado]

R-002: Aplicar la "Política de cancelación y reprogramación".
  ← ACC / Business standards & policies "Política de cancelación y reprogramación"
  [NEEDS CLARIFICATION: contenido de la política no declarado]

R-003: Aplicar la "Política de atención mediante WhatsApp".
  ← ACC / Business standards & policies "Política de atención mediante WhatsApp"
  [NEEDS CLARIFICATION: contenido de la política no declarado]

R-004: Aplicar la "Política de protección de datos del cliente".
  ← ACC / Business standards & policies "Política de protección de datos del cliente"
  [NEEDS CLARIFICATION: contenido de la política no declarado]

R-005: Aplicar la "Política de penalización por inasistencia".
  ← ACC / Business standards & policies "Política de penalización por inasistencia"
  [NEEDS CLARIFICATION: contenido de la política no declarado]

R-006: Operar exclusivamente mediante el canal de mensajería declarado.
  ← ACC / Situational constraints "Operar exclusivamente mediante WhatsApp"

R-007: El sistema de gestión existente de cada cliente DEBE conectarse a las API expuestas por nuestro sistema.
  ← ACC / Situational constraints "Integrarse al sistema de gestión existente" [corrección de definición posterior al canvas: la conexión es iniciada por el sistema del cliente]

R-008: No reemplazar el sistema de gestión del centro.
  ← ACC / Situational constraints "No reemplazar el sistema de gestión del centro"

R-009: Recibir, mediante las API expuestas, actualizaciones de disponibilidad y reservas desde el sistema de gestión de cada cliente en tiempo real.
  ← ACC / Situational constraints "Sincronizar disponibilidad y reservas en tiempo real"
  [NEEDS CLARIFICATION: definir el máximo desfase admisible para "tiempo real"]

FR-ACC-001 El sistema DEBE procesar las actualizaciones de disponibilidad y reservas que el sistema de gestión de cada cliente envíe mediante las API expuestas.
  ← ACC / Situational constraints "Sincronizar disponibilidad y reservas en tiempo real"
  Escenario: Dada una modificación de disponibilidad o reserva en el sistema de gestión de un cliente, cuando dicho sistema invoca la API de nuestro sistema, entonces este procesa y sincroniza el cambio.
  [NEEDS CLARIFICATION: el Functional Canvas del bundle responsable debe incorporar este requisito compensatorio; causa: ACC/R-009.]

R-010: Operar continuamente 24×7.
  ← ACC / Situational constraints "Operar continuamente 24×7"
  [NEEDS CLARIFICATION: nivel de disponibilidad y régimen de mantenimiento no declarados]

R-011: Exponer APIs para la integración de los sistemas de los clientes.
  ← ACC / Situational constraints "Integración con APIs de terceros" [corrección de definición posterior al canvas: no se integran servicios de los clientes desde nuestro sistema]
  [NEEDS CLARIFICATION: sistemas de clientes, contratos y responsabilidades no declarados]

R-012: La disponibilidad de internet es una dependencia externa para operar.
  ← ACC / Situational constraints "Disponibilidad de internet"
  [NEEDS CLARIFICATION: comportamiento ante pérdida de conectividad no declarado]

## Contexto para `/speckit.plan` (dado por la organización)

- "Arquitectura desacoplada mediante adapters".
- "Arquitectura SaaS Multi-tenant".
- "APIs expuestas para la integración iniciada por los sistemas de los clientes".
- "Diseño modular".
- "Protección de datos personales".
- "API REST para integración interna".

← ACC / Technology standards & policies "Arquitectura desacoplada mediante adapters"; "Arquitectura SaaS Multi-tenant"; "Integración mediante APIs"; "Diseño modular"; "Protección de datos personales"; "API REST para integración interna"

## Aclaraciones necesarias

- [NEEDS CLARIFICATION: asignación de cada stakeholder a los requisitos que debe validar no declarada.]
- [NEEDS CLARIFICATION: las metas de negocio CE-001 a CE-007 no declaran métricas ni líneas base.]
- [NEEDS CLARIFICATION: los objetivos tecnológicos NFR-001 a NFR-006 no declaran métricas o criterios verificables.]
- [NEEDS CLARIFICATION: las cinco políticas de negocio se declaran solo por nombre; falta su contenido operativo.]
- [NEEDS CLARIFICATION: Organization, Canvas, Version y Date están vacíos en la cabecera del artefacto.]

## Trazas

| Post-it | Destino trazado |
|---|---|
| E4-AC-SH-01 | §Partes interesadas: Cliente |
| E4-AC-SH-02 | §Partes interesadas: Profesional del Centro |
| E4-AC-SH-03 | §Partes interesadas: Administrador del centro |
| E4-AC-SH-04 | §Partes interesadas: Sistema de Agenda / ERP del centro |
| E4-AC-SH-05 | §Partes interesadas: WhatsApp Business |
| E4-AC-SH-06 | §Partes interesadas: Equipo de Operación ConfIA |
| E4-AC-BS-01 | constitution O1 |
| E4-AC-BS-02 | constitution O2 |
| E4-AC-BS-03 | constitution O3 |
| E4-AC-BS-04 | constitution O4 |
| E4-AC-BS-05 | constitution O5 |
| E4-AC-BS-06 | constitution O6 |
| E4-AC-ITS-01 | constitution P1 |
| E4-AC-ITS-02 | constitution P2 |
| E4-AC-ITS-03 | constitution P3 |
| E4-AC-ITS-04 | constitution P4 |
| E4-AC-BGD-01 | CE-001 |
| E4-AC-BGD-02 | CE-002 |
| E4-AC-BGD-03 | CE-003 |
| E4-AC-BGD-04 | CE-004 |
| E4-AC-BGD-05 | CE-005 |
| E4-AC-BGD-06 | CE-006 |
| E4-AC-BGD-07 | CE-007 |
| E4-AC-TGD-01 | NFR-001 |
| E4-AC-TGD-02 | NFR-002 |
| E4-AC-TGD-03 | NFR-003 |
| E4-AC-TGD-04 | NFR-004 |
| E4-AC-TGD-05 | NFR-005 |
| E4-AC-TGD-06 | NFR-006 |
| E4-AC-BSP-01 | R-001 |
| E4-AC-BSP-02 | R-002 |
| E4-AC-BSP-03 | R-003 |
| E4-AC-BSP-04 | R-004 |
| E4-AC-BSP-05 | R-005 |
| E4-AC-TSP-01 | plan §Contexto técnico dado |
| E4-AC-TSP-02 | plan §Contexto técnico dado |
| E4-AC-TSP-03 | plan §Contexto técnico dado |
| E4-AC-TSP-04 | plan §Contexto técnico dado |
| E4-AC-TSP-05 | NFR-007; plan §Contexto técnico dado |
| E4-AC-TSP-06 | plan §Contexto técnico dado |
| E4-AC-SC-01 | R-006 |
| E4-AC-SC-02 | R-007 |
| E4-AC-SC-03 | R-008 |
| E4-AC-SC-04 | R-009; FR-ACC-001 (causa) |
| E4-AC-SC-05 | R-010 |
| E4-AC-SC-06 | R-011 |
| E4-AC-SC-07 | R-012 |
| E4-AC-BP-01 | constitution P5 |
| E4-AC-BP-02 | constitution P6 |
| E4-AC-BP-03 | constitution P7 |
| E4-AC-BP-04 | constitution P8 |
| E4-AC-BP-05 | constitution P9 |
| E4-AC-TP-01 | constitution P10 |
| E4-AC-TP-02 | constitution P11 |
| E4-AC-TP-03 | constitution P12 |
| E4-AC-TP-04 | constitution P13 |
| E4-AC-TP-05 | constitution P14 |
| E4-AC-TP-06 | constitution P15 |
| E4-AC-TP-07 | constitution P16 |

Balance: **16 principios**, **7 criterios de éxito**, **7 NFR**, **12 restricciones**, **5 aclaraciones generales** (más las asociadas a cada destino), **59 post-it** en **10 secciones** y **59 trazas**.
