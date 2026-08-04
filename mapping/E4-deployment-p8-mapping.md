# E4 · Deployment p. 8 → Spec Kit

## Fragmento para `/speckit.specify`

NFR-OP-001 El sistema DEBE contar con un entorno de producción.
  ← Deployment / Environments "Production"
  [NEEDS CLARIFICATION: no se declaran entornos de desarrollo, prueba ni la promoción entre entornos]

NFR-OP-002 La instalación DEBE ser ejecutada manualmente y coordinada por el Área de Sistemas.
  ← Deployment / Installation "Deploy manual coordinado por Área de Sistemas"
  [NEEDS CLARIFICATION: pasos, responsable de aprobación, verificación posterior y reversión no declarados]

NFR-OP-003 El servicio DEBE cumplir la condición declarada de alta disponibilidad.
  ← Deployment / Constraints "Alta disponibilidad de servicio"
  [NEEDS CLARIFICATION: objetivo de disponibilidad, ventana de medición y mecanismo de verificación no declarados]

## Fragmento para `/speckit.plan`

### Infraestructura, empaquetado y topología

- Entorno declarado: **Production**.
- Unidades desplegables declaradas: **Portal web pymes**, **Backend/ Sitio web**,
  **Backend/ Agendamiento**, **Base de Datos (PostgreSQL)** y **Storage**.
- Middleware declarado: **PostgreSQL**.
- Runtimes declarados: **Node.js** y **cPython**; el canvas no los asocia a una unidad
  desplegable concreta.
- Empaquetado: **Docker**.
- Sistema operativo: **Linux**.
- Infraestructura virtual declarada: **GCP**.
- Abstracciones cloud declaradas: **Cloud run**, **Cloud Sql**, **Bucket** y
  **Cloud Function**.
- Localización declarada: **Chile**.
- Redes declaradas: **Red GCP**, **Internet / WAN** y **Red docker**.
- Instalación declarada: **Deploy manual coordinado por Área de Sistemas**.

### Chequeo cruzado con el censo Structural

Coincidencias o correspondencias a confirmar:

- **Portal web pymes** ↔ **Pagina web admin locales** (frontend): denominaciones distintas.
- **Backend/ Sitio web** ↔ **Backend / Pagina web admin locales (multi-tenant)**:
  denominaciones distintas.
- **Backend/ Agendamiento** ↔ **Backend agendamiento (multi-tenant)**:
  denominaciones distintas.
- **Base de Datos (PostgreSQL)** ↔ **PostgreSQL** (repositorio): correspondencia parcial;
  el deployment trata la base de datos como unidad desplegable.
- **Storage** ↔ **Storage** (repositorio): coincidencia literal.

Inconsistencias o ausencias a resolver:

- El bundle estructural **Backend / Agente conversacional y de reservas** no aparece en el
  Deployment Canvas.
- El repositorio estructural **MongoDB** no aparece en el Deployment Canvas.
- El Deployment Canvas introduce **Cloud Function** sin una asociación declarada a un
  bundle estructural.

### Ausencias esperables reportadas

- No se declaran respaldo, monitoreo, alertamiento, recuperación ante fallos ni
  procedimiento de operación; no se infieren.
- La sección **Orchestration & scheduling** está vacía.
- La sección **Hardware** está vacía.
- La sección **Operation** está vacía; el responsable solo está indicado en Installation.

## Aclaraciones necesarias

- [NEEDS CLARIFICATION: confirmar las correspondencias de nombres y resolver los bundles ausentes del chequeo cruzado con Structural]
- [NEEDS CLARIFICATION: asociar Node.js y cPython a sus bundles desplegables]
- [NEEDS CLARIFICATION: asociar Cloud Run, Cloud SQL, Bucket y Cloud Function a las unidades desplegables]
- [NEEDS CLARIFICATION: definir topología, flujos y controles de acceso para Red GCP, Internet / WAN y Red docker]
- [NEEDS CLARIFICATION: precisar ubicación o región de Chile]
- [NEEDS CLARIFICATION: declarar respaldo, monitoreo, alertamiento, recuperación y operación]
- [NEEDS CLARIFICATION: Organization, Canvas, Version y Date están vacíos en la cabecera]

## Trazas

| Post-it | Destino trazado |
|---|---|
| E4-ENV-01 | NFR-OP-001; plan §Entorno |
| E4-BUN-01 | plan §Unidades desplegables; chequeo Structural |
| E4-BUN-02 | plan §Unidades desplegables; chequeo Structural |
| E4-BUN-03 | plan §Unidades desplegables; chequeo Structural |
| E4-BUN-04 | plan §Unidades desplegables; chequeo Structural |
| E4-BUN-05 | plan §Unidades desplegables; chequeo Structural |
| E4-MW-01 | plan §Middleware |
| E4-RT-01 | plan §Runtimes |
| E4-RT-02 | plan §Runtimes |
| E4-CR-01 | plan §Empaquetado |
| E4-OS-01 | plan §Sistema operativo |
| E4-VE-01 | plan §Infraestructura virtual |
| E4-CA-01 | plan §Abstracciones cloud |
| E4-CA-02 | plan §Abstracciones cloud |
| E4-CA-03 | plan §Abstracciones cloud |
| E4-CA-04 | plan §Abstracciones cloud; aclaración de asociación |
| E4-LOC-01 | plan §Localización |
| E4-NET-01 | plan §Redes |
| E4-NET-02 | plan §Redes |
| E4-NET-03 | plan §Redes |
| E4-INS-01 | NFR-OP-002; plan §Instalación |
| E4-CON-01 | NFR-OP-003 |

Balance: 22 post-it, 19 destinados solo a `plan.md`, 3 NFR de operación en `spec.md`, 7 aclaraciones y 3 secciones vacías reportadas.
