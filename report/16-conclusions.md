# Conclusiones

## Conclusiones

El desarrollo e implementación de la plataforma Refrio ha permitido contrastar que la dependencia de procesos semimanuales, como hojas de cálculo aisladas y registros físicos en papel, constituye la principal causa operativa de mermas por caducidad y rupturas en la cadena de frío. De acuerdo con las fuentes sectoriales analizadas (Gestión, 2023) y la línea base recogida en las entrevistas iniciales con supervisores logísticos, estas deficiencias generan pérdidas que oscilan entre el 12% y el 20% de la facturación anual en distribuidoras medianas, equivalentes a montos reportados de entre S/ 6,000 y S/ 9,000 mensuales. Frente a soluciones corporativas de alto costo o sistemas ERP genéricos sin control ambiental, el mercado pyme demanda una herramienta unificada que articule el monitoreo térmico con la rotación estricta bajo el criterio FEFO (Primero en Vencer, Primero en Salir).

Desde la perspectiva de ingeniería de software, la versión de cierre consolidada en el Sprint 4 (Release Review) materializa una arquitectura escalable basada en Domain-Driven Design, estructurada en un monolito modular de ocho contextos delimitados en Spring Boot con persistencia en PostgreSQL, documentación OpenAPI 3.1 y una aplicación cliente en Angular integrada con el portal público. La validación mediante flujos automatizados de integración continua y pruebas funcionales acreditó la cobertura sustantiva o parcial de 40 de las 50 historias del Product Backlog, asegurando la trazabilidad desde la captura de prospectos y autenticación por roles hasta la gestión de lotes, registro de mermas, despachos prioritarios y emisión de certificados térmicos.

Asimismo, las sesiones de validación con usuarios de ambos segmentos y la evaluación heurística demostraron que la adopción tecnológica depende directamente de la simplicidad operativa y la prevención de errores. La incorporación de semáforos visuales de frescura, diálogos modales de confirmación antes de ejecutar bajas de inventario y vistas responsivas adaptadas a dispositivos móviles facilita la toma de decisiones rápidas en planta y mostrador. Cabe precisar que la reducción porcentual de mermas proyectada en la fase de diseño constituye una meta esperada tras el despliegue comercial continuo, cuya medición empírica requerirá la operación prolongada con sensores físicos en campo.

## Recomendaciones

Para asegurar la evolución técnica, escalabilidad operativa y viabilidad comercial de la plataforma en etapas posteriores al producto mínimo viable, se plantean las siguientes recomendaciones alineadas con los hallazgos heurísticos y el alcance evolutivo identificado al cierre del proyecto:

- **Implementación de alertas multicanal e integración IoT:** Incorporar pasarelas de mensajería externa (WhatsApp Cloud API, notificaciones push y SMS) junto con rutinas programadas de auditoría nocturna en el servidor. Esto permitirá que los supervisores y comerciantes reciban avisos inmediatos fuera de la aplicación ante cortes eléctricos o desviaciones térmicas detectadas por nodos sensores de bajo costo, cerrando la brecha observada en la evaluación heurística.
- **Cuantificación del retorno de inversión y exportación analítica:** Desarrollar los indicadores ejecutivos de ahorro económico en soles dentro del panel principal y habilitar la descarga asíncrona de historiales térmicos y movimientos en formatos CSV y Excel, brindando a las jefaturas logísticas respaldo cuantitativo para justificar la inversión ante gerencia.
- **Certificación documental en PDF y verificación pública QR:** Extender el módulo de trazabilidad para generar certificados de cadena de frío descargables en formato PDF con firma digital, acompañados de un acceso público sin autenticación mediante código QR que facilite la auditoría sanitaria y la conformidad en recepción por parte de clientes mayoristas.
- **Evolución de la experiencia móvil y servicios transaccionales:** Completar la integración con un servidor de correo transaccional (SMTP) para el envío efectivo de enlaces de recuperación de contraseña, añadir flujos de liquidación o remate rápido para lotes en ventana crítica de caducidad y mantener el diseño basado en tarjetas colapsables para optimizar la operación desde teléfonos inteligentes.
- **Alianzas estratégicas e inducción guiada:** Establecer convenios con proveedores locales de hardware electrónico abierto para ofrecer kits de sensores a precios accesibles, complementados con tutoriales breves en video y un proceso de inducción paso a paso que reduzca la resistencia al cambio digital en el segmento de bodegas y mercados minoristas.

## Video About-the-Team

**Nomenclatura del archivo:** `upc-pre-202620-1asi0729-7747-refrio-about-the-team-sprint-4`

El video About-the-Team resume el proceso de trabajo realizado por el equipo MadaGroup durante el ciclo de vida del proyecto Refrio. El video se estructura en dos bloques: una narración en off que contextualiza la evolución técnica y colaborativa del equipo con escenas de las sesiones de trabajo reales (Discord, GitHub, tableros ágiles), y los testimonios individuales de cada integrante ante cámara describiendo sus actividades, logros y competencias desarrolladas.

El equipo adoptó Domain-Driven Design (DDD) como eje organizativo de la arquitectura, estructurando la solución en ocho *Bounded Contexts* (`IAM`, `Inventory`, `Operations`, `Alerting`, `Traceability`, `Analytics`, `Public Portal` y `Events`), lo que permitió distribuir de forma equilibrada y modular el desarrollo tanto en el frontend (Angular 17 con TypeScript) como en el backend (Java 21 / Spring Boot 3 con persistencia en PostgreSQL 16). La coordinación se ejecutó a lo largo de cuatro sprints con objetivos definidos, matrices de liderazgo y colaboración, flujo GitFlow y comunicación continua mediante Discord.

**Pauta de secuencias del video:**

| Sección | Timing | Descripción |
| :--- | :---: | :--- |
| Introducción y contexto del proyecto | `colocar aca el timing` | Origen del proyecto Refrio, problemática de la cadena de frío, adopción de DDD y organización del equipo MadaGroup (Alca, César) |
| Proceso de investigación y modelado | `colocar aca el timing` | Entrevistas con distribuidoras y bodegas, Lean UX Canvas, Ubiquitous Language, EventStorming y diseño UX/UI en Figma (Centeno, Adriano) |
| Desarrollo Landing Page y Frontend | `colocar aca el timing` | Implementación de la Landing Page y de la aplicación web en Angular 17 organizada por Bounded Contexts (Tello, Jose) |
| Desarrollo Backend y Despliegue Cloud | `colocar aca el timing` | Implementación del monolito modular en Spring Boot 3, PostgreSQL 16, Swagger UI y despliegue continuo en Render y GitHub Pages (Rivas, Bernie) |
| Calidad, CI/CD y reflexión del equipo | `colocar aca el timing` | Pruebas automatizadas, *quality gates* en GitHub Actions, logros alcanzados y retrospectiva del trabajo colaborativo (Saavedra, Rodrigo) |
| Testimonio — César Alca | `colocar aca el timing` | Liderazgo en EventStorming, diagramas C4, Impact Mapping y Product Backlog. Frontend: IAM y flujos de acceso. Backend: reglas de Alerting, consulta FEFO en Inventory, elegibilidad térmica en Traceability y cuentas receptoras en Operations (`RecipientAccountsController`). |
| Testimonio — Adriano Centeno | `colocar aca el timing` | Liderazgo en Lean UX, análisis cuantitativo de entrevistas, Style Guidelines y diseño UX/UI en Figma. Frontend: IAM, Analytics, Alerting, recuperación de contraseña y release final. Backend: `FefoPolicy`, comandos de incidentes, migración Flyway V3 y consulta de certificados por envío. |
| Testimonio — Bernie Rivas | `colocar aca el timing` | Liderazgo en Capítulo I (Startup Profile, Lean UX), historias Gherkin y entrevistas de validación. Backend: controladores de Alerting, pruebas de Operations, evidencia térmica en Traceability, actualización de perfil (`ProfileController`) y despliegue productivo en Render con PostgreSQL. |
| Testimonio — Rodrigo Saavedra | `colocar aca el timing` | Liderazgo en Software Configuration Management (GitFlow y Conventional Commits), diagramas de clases y entrevistas. Backend: configuración compartida de Spring Boot, OpenAPI, manejo global de excepciones, orquestación de despachos en Operations y pruebas de validación en Public Portal. |
| Testimonio — Jose Tello | `colocar aca el timing` | Liderazgo en registro de entrevistas, contenido y desarrollo de Landing Page, planificación de Sprint 2 e integración de servicios. Backend: comandos y validaciones de stock en Inventory, agregado y políticas de despacho en Operations, certificados QR en Traceability y controladores de *leads* en Public Portal. |

![Screenshot About-the-Team](colocar aca la ruta de la captura del video About-the-Team)

**URL Microsoft Stream:** [Ver video](colocar aca el enlace de Microsoft Stream)

**URL YouTube:** [Ver video](colocar aca el enlace de YouTube)
