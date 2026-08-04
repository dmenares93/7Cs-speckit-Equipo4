# E4 · System Context → Spec Kit

## Alcance

Los escenarios de frontera pueden ser iniciados y recibidos por **"Profesionales del Centro"**,
**"Administrador del Centro"**, **"Cliente"** y **"Recepcionista del Centro"**. Se declaran
canales de entrada y salida de mensajería, SMS y correo; el post-it **"falta interfaz web"**
expone una ausencia, no una interfaz declarada.
← SCC / Source users, User data input interfaces, User data output interfaces, Target users (13 post-it)

## Integraciones (frontera del sistema)

- INT-001: canal externo de mensajería — intercambio de mensajes/comandos en ambas direcciones.
- INT-002: servicio externo de modelo lingüístico — intercambio de comandos en ambas direcciones.
- INT-003: proveedor externo de mapas — integración de entrada mediante contrato de comandos;
  la salida y contraparte de ese contrato no están declaradas.

← SCC / Source systems, System data input interfaces, System data output interfaces, Target systems (8 post-it)

## Requisitos funcionales (de frontera)

FR-001 El sistema DEBE aceptar entradas humanas a través del canal de mensajería.
  ← SCC / User data input interfaces "WhatsApp"
  Escenario: Dado un usuario de origen, cuando envía una entrada por el canal, entonces el sistema la recibe.
  [NEEDS CLARIFICATION: tipos de entrada y tratamiento de errores no declarados]

FR-002 El sistema DEBE emitir salidas visibles por el canal de mensajería.
  ← SCC / User data output interfaces "WhatsApp"

FR-003 El sistema DEBE emitir salidas visibles mediante SMS.
  ← SCC / User data output interfaces "SMS"

FR-004 El sistema DEBE emitir salidas visibles mediante correo electrónico.
  ← SCC / User data output interfaces "Email"

FR-005 El sistema DEBE aceptar solicitudes de comando desde sistemas externos mediante el contrato declarado.
  ← SCC / System data input interfaces "Command Request"

FR-006 El sistema DEBE exponer los endpoints de comando declarados para la integración externa.
  ← SCC / System data input interfaces "Command Endpoints"

FR-007 El sistema DEBE emitir solicitudes de comando a los sistemas de destino declarados.
  ← SCC / System data output interfaces "Command Request"

FR-008 El sistema DEBE admitir acceso desde PCs, notebooks y dispositivos móviles.
  ← SCC / Source devices "PCs"; "Notebooks"; "Dispositivos Móviles"

FR-009 El sistema DEBE aceptar datos desde sistema de archivos y cámara del dispositivo.
  ← SCC / Device data input interfaces "File System"; "Cámara del Dispositivo"
  [NEEDS CLARIFICATION: formatos admitidos y tratamiento de errores no declarados]

FR-010 El sistema DEBE presentar salidas mediante pantalla del dispositivo y monitor de PC.
  ← SCC / Device data output interfaces "Pantalla del dispositivo"; "Monitor PC"

FR-011 El sistema DEBE admitir los dispositivos de destino declarados: PCs, notebooks y dispositivos móviles.
  ← SCC / Target devices "PCs"; "Notebooks"; "Dispositivos Móviles"

## Fuera de alcance (por complemento)

- Persistencia e intercambio con repositorios: las cuatro celdas de repositorios están vacías.
- Interfaz web: no está declarada; el canvas solo registra **"falta interfaz web"**.
- Cualquier canal, dispositivo, contrato, contraparte o intercambio no listado explícitamente arriba.
- Escritura hacia el proveedor de mapas: no está declarada.

## Aclaraciones necesarias

- [NEEDS CLARIFICATION: integración declarada sin contrato completo para el proveedor de mapas]
- [NEEDS CLARIFICATION: los sistemas de origen/destino y sus interfaces no permiten asociar un contrato inequívoco a cada contraparte]
- [NEEDS CLARIFICATION: Organization, Canvas, Version y Date están vacíos en la cabecera]
- [NEEDS CLARIFICATION: 4 celdas de repositorios están vacías]

## Trazas

| Post-it | Destino trazado |
|---|---|
| E4-SU-01 | §Alcance, actor de origen |
| E4-SU-02 | §Alcance, actor de origen |
| E4-SU-03 | §Alcance, actor de origen |
| E4-SU-04 | §Alcance, actor de origen |
| E4-UDI-01 | FR-001 |
| E4-UDO-01 | FR-002 |
| E4-UDO-02 | FR-003 |
| E4-UDO-03 | FR-004 |
| E4-UDO-04 | §Fuera de alcance; aclaración interfaz web |
| E4-TU-01 | §Alcance, actor de destino |
| E4-TU-02 | §Alcance, actor de destino |
| E4-TU-03 | §Alcance, actor de destino |
| E4-TU-04 | §Alcance, actor de destino |
| E4-SS-01 | INT-001 |
| E4-SS-02 | INT-002 |
| E4-SS-03 | INT-003 |
| E4-SDI-01 | FR-005 |
| E4-SDI-02 | FR-006 |
| E4-SDO-01 | FR-007 |
| E4-TS-01 | INT-001, consumidor declarado |
| E4-TS-02 | INT-002, consumidor declarado |
| E4-SD-01 | FR-008 |
| E4-SD-02 | FR-008 |
| E4-SD-03 | FR-008 |
| E4-DDI-01 | FR-009 |
| E4-DDI-02 | FR-009 |
| E4-DDO-01 | FR-010 |
| E4-DDO-02 | FR-010 |
| E4-TD-01 | FR-011 |
| E4-TD-02 | FR-011 |
| E4-TD-03 | FR-011 |

Balance: 31 post-it, 3 integraciones, 11 FR de frontera, 4 aclaraciones y 4 celdas vacías reportadas.
