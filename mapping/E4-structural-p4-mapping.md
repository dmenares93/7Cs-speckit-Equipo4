# E4 · Structural Canvas → Spec Kit

## Fragmento para `/speckit.plan` (contexto dado, no elegido)

### Arquitectura en capas

**Presentación.** Bundle declarado: **"Pagina web admin locales"**. Atiende a un perfil de usuario no declarado en este canvas. Entrada declarada: **"Formulario carga de servicio"**, **"Formulario carga de agenda"** y **"Formulario carga de profesional"**. Salida declarada: **"Notificación web local"**.
← Structural / Frontend bundles "Pagina web admin locales"; Data input interfaces to frontend bundles "Formulario carga de servicio", "Formulario carga de agenda", "Formulario carga de profesional"; Data output interfaces from frontend bundles "Notificación web local"

**Servicios.** Bundles declarados: **"Backend / Agente conversacional y de reservas"**, **"Backend agendamiento (multi-tenant)"** y **"Backend / Pagina web admin locales (multi-tenant)"**. Contratos de entrada declarados: **"command request (whatsapp business)- Conversacion"**, **"command request Ubicación"** y **"command request (servicio llm)- Conversación"**. Contratos de salida declarados: **"Crear Reserva Command Gmail - Outlook"**, **"Actualizar Reserva Command Gmail - Outlook"**, **"Cancelar Reserva Command Gmail - Outlook"**, **"Respuesta WhatsApp"** y **"Notificación WhatsApp"**.
← Structural / Backend bundles "Backend / Agente conversacional y de reservas", "Backend agendamiento (multi-tenant)", "Backend / Pagina web admin locales (multi-tenant)"; Data input interfaces to backend bundles "command request (whatsapp business)- Conversacion", "command request Ubicación", "command request (servicio llm)- Conversación"; Data output interfaces from backend bundles "Crear Reserva Command Gmail - Outlook", "Actualizar Reserva Command Gmail - Outlook", "Cancelar Reserva Command Gmail - Outlook", "Respuesta WhatsApp", "Notificación WhatsApp"

**Persistencia.** Bundles declarados: **"PostgreSQL"**, **"Storage"** y **"MongoDB"**. No se declararon interfaces de entrada ni de salida hacia repositorios; esta ausencia es una decisión explícita registrada en el canvas, no un contrato implícito.
← Structural / Repository bundles "PostgreSQL", "Storage", "MongoDB"; Data input interfaces to repository bundles (sección vacía); Data output interfaces from repository bundles (sección vacía)

**Plataforma e infraestructura.** Piezas declaradas: **"Docker"**, **"Servicio LLM"** y **"whatsapp business"**. Entrada declarada: **"Imágenes / contenedores Docker"**. Salida declarada: **"Entorno de ejecución"**.
← Structural / Platform & Infrastructure bundles "Docker", "Servicio LLM", "whatsapp business"; Data input interfaces to platform & infrastructure bundles "Imágenes / contenedores Docker"; Data output interfaces from platform & infrastructure bundles "Entorno de ejecución"

**Dispositivo.** Sin software desplegado en dispositivo; las interfaces de entrada y salida de esta capa tampoco se declaran. Es una decisión explícita del equipo registrada por las secciones vacías.
← Structural / Device bundles (sección vacía); Data input interfaces to device bundles (sección vacía); Data output interfaces from device bundles (sección vacía)

### Restricciones de arquitectura

- Despliegue: **"deploy nube"**.
- Agendamiento: **"Agendamiento exclusivo por outlook y gmail"**.
- Datos: **"Persistencia exclusiva de datos propios de ConfIA"**.
- Operación: **"Operación exclusiva mediante WhatsApp"**.
- Integración: **"Integración desacoplada mediante APIs"**.
- Modelo: **"Arquitectura SaaS Multitenant"**.

← Structural / Constraints "deploy nube", "Agendamiento exclusivo por outlook y gmail", "Persistencia exclusiva de datos propios de ConfIA", "Operación exclusiva mediante WhatsApp", "Integración desacoplada mediante APIs", "Arquitectura SaaS Multitenant"

### Censo de bundles (10)

1. **"Pagina web admin locales"** (presentación)
2. **"Backend / Agente conversacional y de reservas"** (servicios)
3. **"Backend agendamiento (multi-tenant)"** (servicios)
4. **"Backend / Pagina web admin locales (multi-tenant)"** (servicios)
5. **"PostgreSQL"** (persistencia)
6. **"Storage"** (persistencia)
7. **"MongoDB"** (persistencia)
8. **"Docker"** (plataforma e infraestructura)
9. **"Servicio LLM"** (plataforma e infraestructura)
10. **"whatsapp business"** (plataforma e infraestructura)

← Structural / Frontend bundles "Pagina web admin locales"; Backend bundles "Backend / Agente conversacional y de reservas", "Backend agendamiento (multi-tenant)", "Backend / Pagina web admin locales (multi-tenant)"; Repository bundles "PostgreSQL", "Storage", "MongoDB"; Platform & Infrastructure bundles "Docker", "Servicio LLM", "whatsapp business"

## Chequeo cruzado

Los tres Functional Canvas disponibles declaran **"Agente conversacional"**, **"Backend Agendamiento"** y **"Backend/Frontend Web"**. Solo los dos primeros se corresponden de forma cercana con bundles estructurales; el tercero no conserva una identidad exacta y puede abarcar el frontend y el backend de administración. No hay Functional Canvas declarados para los tres repositorios ni para las tres piezas de plataforma.

Las restricciones **"Operación exclusiva mediante WhatsApp"**, **"Integración desacoplada mediante APIs"** y **"Arquitectura SaaS Multitenant"** son coherentes con el Architectural Context. **"Agendamiento exclusivo por outlook y gmail"** debe aclararse frente a la exigencia arquitectónica de integrarse al sistema de gestión existente y no reemplazarlo; el canvas no permite establecer si dicho sistema corresponde a esos calendarios.

## Aclaraciones necesarias

- [NEEDS CLARIFICATION: falta detalle funcional de los bundles "Pagina web admin locales", "Backend / Pagina web admin locales (multi-tenant)", "PostgreSQL", "Storage", "MongoDB", "Docker", "Servicio LLM" y "whatsapp business"; el Functional Canvas "Backend/Frontend Web" no permite asociarlos de manera inequívoca.]
- [NEEDS CLARIFICATION: la relación entre "Agendamiento exclusivo por outlook y gmail" y la integración obligatoria con el sistema de gestión existente no está declarada.]
- [NEEDS CLARIFICATION: no se declararon modos de acceso ni contratos de entrada/salida para "PostgreSQL", "Storage" y "MongoDB".]
- [NEEDS CLARIFICATION: el perfil atendido por "Pagina web admin locales" no está declarado en este canvas.]
- [NEEDS CLARIFICATION: Organization, Canvas, Version y Date están vacíos en la cabecera del artefacto.]

## Trazas

| Post-it | Destino trazado |
|---|---|
| E4-DIF-01 | plan §Presentación, entrada |
| E4-DIF-02 | plan §Presentación, entrada |
| E4-DIF-03 | plan §Presentación, entrada |
| E4-FB-01 | plan §Presentación; §Censo de bundles |
| E4-DOF-01 | plan §Presentación, salida |
| E4-DIB-01 | plan §Servicios, contrato de entrada |
| E4-DIB-02 | plan §Servicios, contrato de entrada |
| E4-DIB-03 | plan §Servicios, contrato de entrada |
| E4-BB-01 | plan §Servicios; §Censo de bundles |
| E4-BB-02 | plan §Servicios; §Censo de bundles |
| E4-BB-03 | plan §Servicios; §Censo de bundles |
| E4-DOB-01 | plan §Servicios, contrato de salida |
| E4-DOB-02 | plan §Servicios, contrato de salida |
| E4-DOB-03 | plan §Servicios, contrato de salida |
| E4-DOB-04 | plan §Servicios, contrato de salida |
| E4-DOB-05 | plan §Servicios, contrato de salida |
| E4-RB-01 | plan §Persistencia; §Censo de bundles |
| E4-RB-02 | plan §Persistencia; §Censo de bundles |
| E4-RB-03 | plan §Persistencia; §Censo de bundles |
| E4-DIPI-01 | plan §Plataforma e infraestructura, entrada |
| E4-PIB-01 | plan §Plataforma e infraestructura; §Censo de bundles |
| E4-PIB-02 | plan §Plataforma e infraestructura; §Censo de bundles |
| E4-PIB-03 | plan §Plataforma e infraestructura; §Censo de bundles |
| E4-DOPI-01 | plan §Plataforma e infraestructura, salida |
| E4-C-01 | plan §Restricciones de arquitectura |
| E4-C-02 | plan §Restricciones de arquitectura; §Chequeo cruzado |
| E4-C-03 | plan §Restricciones de arquitectura |
| E4-C-04 | plan §Restricciones de arquitectura; §Chequeo cruzado |
| E4-C-05 | plan §Restricciones de arquitectura; §Chequeo cruzado |
| E4-C-06 | plan §Restricciones de arquitectura; §Chequeo cruzado |

Balance: 30 post-it trazados de 30; 10 bundles censados; 5 secciones vacías registradas; 5 aclaraciones emitidas. Este canvas no aporta contenido a `spec.md`.
