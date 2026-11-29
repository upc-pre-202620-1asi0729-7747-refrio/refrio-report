# Capítulo IV: Product Design

## 4.1. Style Guidelines

### 4.1.1. General Style Guidelines
El objetivo es garantizar la consistencia en todos los puntos de contacto con el usuario, facilitando la construcción de una identidad sólida, clara y accesible. Al establecer criterios claros en cuanto al empleo de colores, tipografías, iconos, espaciados y estilo comunicativo, garantizamos una experiencia de usuario práctica y uniforme, que se pueda desplegar de manera efectiva.

**a) Branding**<br>
Nuestro logo representa simbólicamente a Refrio. La letra "R" estilizada con un copo de nieve hace alusión a la refrigeración y conservación; mientras que su estructura sólida representa la gestión y la tecnología.

<div align="center">
<img src="../assets/Logo_Refrio.png" width="700"/>
</div>

**b) Typography**<br>
Se utilizarán fuentes sans-serif (como Arial, Roboto y Montserrat) por su alta legibilidad y modernidad.
* Arial: Empleada como fuente complementaria y de respaldo universal por su claridad, neutralidad y óptima lectura en cualquier sistema operativo o navegador.

* Roboto: Utilizada como la tipografía base para los textos principales, listados de inventario, tablas de productos y descripciones, garantizando nitidez en tamaños reducidos y pantallas de diversa densidad.

* Montserrat: Aplicada en títulos, encabezados principales y cifras destacadas, aportando un estilo geométrico, moderno y un alto impacto visual que refuerza la identidad corporativa de la plataforma.

| Arial | Roboto | Montserrat |
|---|---|---|
| <img src="../assets/Font_Arial.jpg" width="300"/> | <img src="../assets/Font_Roboto.png" width="300"/> | <img src="../assets/Font_Montserrat.png" width="300"/> |

Componentes de interfaz:
- Dashboards con gráficos: Integración de gráficos de líneas, barras e indicadores circulares para representar información operativa sobre el inventario y proyección de mermas de alimentos.
- Tarjetas (cards): Diseñadas para mostrar métricas clave y datos individuales de los insumos (nombre del alimento, fecha de caducidad, días restantes y ubicación en refrigeración) de forma compacta y visual.
- Botones: Cada una con acciones claras y visibles.

Diseño responsive:
- El sistema será adaptable a diferentes dispositivos (escritorio, tablets y smartphones) mediante una arquitectura web responsiva.

Accesibilidad:
- Uso adecuado de contraste de colores: Cumplimiento de estándares de contraste entre fondos y textos para asegurar la legibilidad por parte de todo tipo de usuarios, incluidos adultos mayores.

**c) Colors**<br>
Inspirada en el logotipo, la paleta refleja limpieza, tecnología y conservación térmica.
- Paleta de colores:
  - Deep Navy (#163358): Se utiliza para los títulos y resaltar algún elemento importante.
  - Cerulean Blue (#2379B6): Para botones, enlaces y elementos interactivos.
  - Off-White (#FEFFFB): Forma parte del fondo de la página en a lo largo de las secciones y para resaltar el título principal.
  - Glacier Blue (#57C4D7): Se uso para resltar los iconos.
  - Steel Blue (#2E6199): Complementa como fondo de la pagina en algunas secciones.

<div align="center">
<img src="../assets/Paleta_Colores_Refrio.jpeg" width="700"/>
</div>

**d) Spacing**<br>
El sistema de espaciado de Refrio se basa en una cuadrícula de 4 píxeles, permitiendo mantener consistencia entre los diferentes componentes de la interfaz. A partir de esta unidad base se utilizan principalmente valores de 4, 8, 12, 16, 24 y 32 píxeles, dependiendo de la relación existente entre los elementos y del nivel de separación requerido.

Los espacios de 4 px se emplean entre elementos estrechamente relacionados, como un icono y su etiqueta. Los 8 px permiten separar controles o elementos pertenecientes al mismo grupo, mientras que los 12 px se utilizan en componentes pequeños o separaciones internas frecuentes.

Los 16 px se emplean principalmente como espaciado interno de tarjetas, formularios y grupos de información. Los 24 px permiten establecer una separación visual más clara entre componentes o subsecciones.

La escala de espaciado utilizada en Refrio es:

- 4 px: separación mínima.
- 8 px: elementos relacionados.
- 12 px: componentes pequeños.
- 16 px: separación interna de componentes.
- 24 px: tarjetas y secciones.

Este sistema facilita la organización visual de información relacionada con operaciones logísticas, como tarjetas de envíos, formularios de registro, información del vehículo, conductor, incidencias y estados de transporte.

Asimismo, permite evitar la saturación visual y mantener una experiencia predecible entre las distintas vistas de la plataforma, especialmente cuando el usuario necesita revisar una cantidad considerable de información operativa.

**e) Iconography**<br>
La iconografía de Refrio sigue un estilo simple, lineal, reconocible y consistente, orientado a facilitar la identificación rápida de las principales funciones de la plataforma. Los iconos funcionan como apoyo visual para elementos de navegación, acciones, formularios, estados y diferentes procesos relacionados con la logística y control de inventario.

Se priorizan iconos de apariencia limpia, evitando ilustraciones excesivamente complejas que puedan aumentar la carga visual de la interfaz. Los iconos mantienen proporciones y estilos similares dentro de cada contexto de uso, contribuyendo a generar una experiencia visual uniforme.

Entre los principales elementos representados mediante iconografía se encuentran:

- Dashboard
- Inventario
- Orden de pedidos
- Proveedores / Clientes
- Notificaciones
- Buscar
- Análisis
- Alertas
- Configuración
- Regresar
- Salir
- Perfil

Los iconos asociados a acciones principales pueden utilizar los tonos azules de Refrio, mientras que los elementos secundarios emplean colores neutros. Los estados críticos pueden utilizar el Error Red (#D32F2F) y las advertencias el Accent Orange (#F39C12).

Los iconos no reemplazan por completo al contenido textual en las operaciones importantes. Cuando una acción puede resultar ambigua, se acompaña de una etiqueta descriptiva, por ejemplo “Registrar envío”, “Notificaciones”, “Configuración” o “Ver detalles”.

Este enfoque reduce la carga cognitiva del usuario y permite reconocer más rápidamente las acciones disponibles, especialmente en vistas que contienen múltiples operaciones, vehículos, conductores o notificaciones.

![Icons](../assets/Iconos.png)

**f) Tone of Communication and Applied Language**<br>
El tono de comunicación de Refrio es claro, profesional, respetuoso, sereno y orientado a la acción, priorizando la precisión sobre la certeza absoluta. Dado que la plataforma es dirigida para un público no tan familiarizado con la tecnología, se evitan tecnicismos innecesarios y expresiones absolutas.

De acuerdo con las dimensiones de **Refrio**, este se comunica de la siguiente manera:
- Formal pero accesible: Evitando tecnicismos informáticos complejos, utilizando un lenguaje amigable para la gestión del hogar.
- Serio y Entusiasta: Se toma muy en serio la reducción del desperdicio de alimentos y el ahorro económico, pero motiva al usuario celebrando sus logros de consumo responsable.
- Respetuoso: Siempre enfocado en asistir al usuario sin juzgar sus hábitos previos de compra.

### 4.1.2. Web Style Guidelines

En el diseño visual de Refrio se adopta una línea gráfica moderna, profesional y funcional, enfocada en la eficiencia operativa, el control de la cadena de frío y la claridad en la gestión de inventarios perecibles. La jerarquía visual se construye mediante el uso de tipografías legibles como Roboto, Inter y Montserrat, tamaños diferenciados y colores de alto contraste inspirados en su identidad corporativa (azul marino profundo #163358, azul cerúleo #2379B6 y celeste glaciar #57C4D7), complementados con alertas semánticas que permiten identificar al instante estados críticos de caducidad y variaciones térmicas.

El uso de tarjetas (cards) con bordes suaves y elevaciones sutiles organiza la información de lotes, vitrinas y despachos de forma limpia, evitando sobrecargas cognitivas durante el seguimiento de productos y la rotación FEFO. Asimismo, los componentes mantienen una estricta consistencia en toda la plataforma, agilizando la navegación y reduciendo la curva de aprendizaje tanto para empresas distribuidoras como para comerciantes locales y bodegueros. Cada elemento de la interfaz responde a un propósito operativo directo, asegurando una experiencia rápida y confiable donde la frescura y la preservación de los alimentos son esenciales.

Por último, el diseño integra principios de arquitectura web responsiva, garantizando accesibilidad, legibilidad y un rendimiento óptimo en monitores de escritorio, tabletas y teléfonos móviles, tanto en la aplicación web como en el Landing Page.

## 4.2. Information Architecture

La arquitectura de la información de Refrio ha sido estructurada para optimizar el acceso, la organización y la visibilidad de los datos telemétricos e inventarios perecibles, delimitando los límites funcionales de los Bounded Contexts y adaptándose a la escala operativa de los planes de suscripción de la plataforma. Las capacidades descritas en las propuestas de diseño constituyen objetivos de producto; su correspondencia con la versión TB2 se precisa en 4.4.5 y 4.6.6.

### 4.2.1. Organization Systems
El sistema organiza la información mediante enfoques complementarios que responden a los límites del dominio:
- Organización jerárquica:
  - Un Dashboard central como punto de entrada y monitoreo operativo.
  - Módulos funcionales de primer nivel: Inventory, Shipments, Suppliers, Analytics y Alerts.
- Organización por planes de suscripción (Subscription Plans):
  - Plan Básico (S/ 59/mes - Para pequeñas operaciones / Bodegas): Orientado a operaciones pequeñas, monitoreo básico, control de temperatura y alertas preventivas de vencimiento.
  - Plan Profesional (S/ 129/mes - Para operaciones en crecimiento / Distribuidoras medianas): Propuesta de mayor capacidad de unidades, analítica y soporte prioritario.
  - Plan Empresarial (S/ 249/mes - Para grandes flotas y corporativos): Propuesta de módulos personalizados, SLA y API de integración.
  - Las prestaciones comerciales anunciadas no constituyen por sí mismas evidencia de cuotas, cobros o servicios de IA implementados.
- **Organización por procesos (Flujo del Perecible):**
  - Recepción y registro de lote → Almacenamiento y lecturas térmicas → Detección y notificación interna → Despacho prioritario → Auditoría.
- **Organización por datos (Bounded Contexts Core):**
  - IAM: cuentas, credenciales, roles, plan y sede.
  - Inventory: productos, lotes, caducidad, lecturas y mermas.
  - Operations: despachos, receptores, clientes y proveedores.
  - Alerting: alertas e incidentes.
  - Traceability: certificados de cadena de frío.
  - Analytics: indicadores operativos derivados de registros.
  - Public Portal: prospectos comerciales.
  - Events: eventos y auditoría operativa.

### 4.2.2. Labeling Systems
El sistema implementa etiquetas estandarizadas y alineadas al menú de navegación de la plataforma y al lenguaje ubicuo:
- **Dashboard:** Centro de control general y estado operativo del sistema.
- **Inventory:** Catálogo de productos, registro de lotes y fechas de caducidad.
- **Shipments:** Gestión de despachos, rutas y órdenes de salida.
- **Suppliers:** Registro de proveedores y trazabilidad de procedencia comercial.
- **Analytics:** Indicadores operativos y de inventario.
- **Alerts:** Centro de notificaciones internas y registro de incidentes.
- **Events:** Historial de eventos para el Supervisor.
- **Settings:** Configuración del perfil y sede.
- **Planes:** Selector de tarifas (Básico, Profesional y Empresarial) en el portal público.

### 4.2.3. SEO Tags and Meta Tags
El diseño del portal público considera el título de página, la descripción del servicio y encabezados semánticos como recursos para comunicar la propuesta de valor y favorecer la navegación. Las etiquetas planteadas durante el diseño son:

- `<title>`: Refrio - Plataforma IoT de monitoreo de temperatura e inventario FEFO
- `<meta name="description">`: Solución integral para resguardar la cadena de frío y gestionar inventarios perecibles.
- `<meta name="keywords">`: refrio, monitoreo de frio iot, telemetria temperatura, gestion inventario fefo, cadena de frio peru, control mermas perecibles, camaras frigorificas

**Adicionalmente:**

- **Uso de encabezados semánticos:**
  - `<h1>`: Título principal de módulo o vista (ej. "Dashboard", "Planes de Suscripción").
  - `<h2>`: Subsecciones funcionales (ej. "Unidades de Frío Activas", "Lotes Críticos").
  - `<h3>`: Tarjetas de telemetría, métricas y detalles de lotes.

**Estructura de URLs de Angular (rutas relativas a la aplicación):**

| Acceso | Rutas |
|---|---|
| Público | `/sign-in`, `/sign-up`, `/forgot-password` |
| Operativo autenticado | `/dashboard`, `/inventory`, `/inventory/:id`, `/inventory/:id/batch/:batchId`, `/shipments`, `/shipments/:id`, `/suppliers`, `/analytics`, `/alerts`, `/alerts/:id`, `/settings` |
| Supervisor | `/events` (guard de rol adicional) |
| Minorista | `/bodeguero-dashboard`, `/order-history` |

Fuente: [app.routes.ts](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-frontend/blob/7fae0efb35b8d050ff9102534a5656bc0bb2050d/src/app/app.routes.ts). La pantalla de recuperación existe en el código; su ejecución integral depende de la configuración del servicio de correo y las rutas del backend.

### 4.2.4. Searching Systems
El diseño contempla mecanismos de búsqueda de activos, lotes y estados térmicos:

- **Criterios de búsqueda directa:** identificador de lote, código de barras o token QR, unidad de frío, nodo sensor y razón social del proveedor.
- **Filtros avanzados y segmentación:** proximidad de caducidad, estado térmico, categoría de alimento y sede.
- **Resultados operativos:** actualización de los datos desde el backend mediante servicios HTTP.

En TB2 se distingue el registro y consulta de productos, lotes, códigos de despacho y certificados de las funciones proyectadas de escaneo óptico, conectividad de sensores y filtrado multisede. No se presenta la búsqueda por cámara o RUC como criterio automáticamente verificado.

### 4.2.5. Navigation Systems
La navegación de Refrio asegura transiciones entre la supervisión estratégica y la ejecución operativa en planta o mostrador:

- **Menú de navegación principal (Sidebar):** Dashboard, Inventory, Shipments, Suppliers, Analytics y Alerts, según el perfil.
- **Navegación contextual:** ficha de lote, detalle de incidente y detalle de despacho.
- **Elementos de apoyo a la navegación:** indicadores de jerarquía y botones de acción rápida según las decisiones de los wireframes.
- **Acceso por rol:** la sesión autenticada dirige al Supervisor al dashboard operativo y al Minorista a su panel diferenciado; el acceso a Events incorpora una comprobación específica de rol.

## 4.3. Landing Page UI Design

### 4.3.1. Landing Page Wireframe

El wireframe establece la estructura de la página de aterrizaje en escala de grises. Se prioriza la propuesta de valor en la sección Hero, seguida de los beneficios, planes de suscripción y un formulario de contacto. Elaborado utilizando Figma.

### Wireframes Desktop de la Landing Page

**Landing Wireframe Desktop 1**

![Landing Wireframe Desktop 1](../assets/LandingDW1.png)

**Landing Wireframe Desktop 2**

![Landing Wireframe Desktop 2](../assets/LandingDW2.png)

**Landing Wireframe Desktop 3**

![Landing Wireframe Desktop 3](../assets/LandingDW3.png)

**Landing Wireframe Desktop 4**

![Landing Wireframe Desktop 4](../assets/LandingDW4.png)

**Landing Wireframe Desktop 5**

![Landing Wireframe Desktop 5](../assets/LandingDW5.png)

**Landing Wireframe Desktop 6**

![Landing Wireframe Desktop 6](../assets/LandingDW6.png)

**Landing Wireframe Desktop 7**

![Landing Wireframe Desktop 7](../assets/LandingDW7.png)

**Landing Wireframe Desktop 8**

![Landing Wireframe Desktop 8](../assets/LandingDW8.png)

**Landing Wireframe Desktop 9**

![Landing Wireframe Desktop 9](../assets/LandingDW9.png)

### Wireframes Mobile de la Landing Page

**Landing Wireframe Mobile 1**

![Landing Wireframe Mobile 1](../assets/LandingMW1.png)

**Landing Wireframe Mobile 2**

![Landing Wireframe Mobile 2](../assets/LandingMW2.png)

**Landing Wireframe Mobile 3**

![Landing Wireframe Mobile 3](../assets/LandingMW3.png)

**Landing Wireframe Mobile 4**

![Landing Wireframe Mobile 4](../assets/LandingMW4.png)

**Landing Wireframe Mobile 5**

![Landing Wireframe Mobile 5](../assets/LandingMW5.png)

**Landing Wireframe Mobile 6**

![Landing Wireframe Mobile 6](../assets/LandingMW6.png)

**Landing Wireframe Mobile 7**

![Landing Wireframe Mobile 7](../assets/LandingMW7.png)

**Landing Wireframe Mobile 8**

![Landing Wireframe Mobile 8](../assets/LandingMW8.png)

**Landing Wireframe Mobile 9**

![Landing Wireframe Mobile 9](../assets/LandingMW9.png)

**Link de figma:** [Ver en Figma](https://www.figma.com/design/Lwm01etaYmdrIBXZvc4gdc/Landing-Page---Refrio?node-id=0-1&t=2zBsZuwWfCntnQbN-1)

### 4.3.2. Landing Page Mock-up

El Mock-up de alta fidelidad integra el isotipo de Refrio, la paleta de colores oficial y tipografía Roboto con Montserrat. Se evidencia la aplicación de atributos ARIA para accesibilidad (a11y) y selectores de idioma.

### Mockups Desktop de la Landing Page

**Landing Mockup Desktop 1**

![Landing Mockup Desktop 1](../assets/LandingDM1.png)

**Landing Mockup Desktop 2**

![Landing Mockup Desktop 2](../assets/LandingDM2.png)

**Landing Mockup Desktop 3**

![Landing Mockup Desktop 3](../assets/LandingDM3.png)

**Landing Mockup Desktop 4**

![Landing Mockup Desktop 4](../assets/LandingDM4.png)

**Landing Mockup Desktop 5**

![Landing Mockup Desktop 5](../assets/LandingDM5.png)

**Landing Mockup Desktop 6**

![Landing Mockup Desktop 6](../assets/LandingDM6.png)

**Landing Mockup Desktop 7**

![Landing Mockup Desktop 7](../assets/LandingDM7.png)

**Landing Mockup Desktop 8**

![Landing Mockup Desktop 8](../assets/LandingDM8.png)

**Landing Mockup Desktop 9**

![Landing Mockup Desktop 9](../assets/LandingDM9.png)

### Mockups Mobile de la Landing Page

**Landing Mockup Mobile 1**

![Landing Mockup Mobile 1](../assets/LandingMM1.png)

**Landing Mockup Mobile 2**

![Landing Mockup Mobile 2](../assets/LandingMM2.png)

**Landing Mockup Mobile 3**

![Landing Mockup Mobile 3](../assets/LandingMM3.png)

**Landing Mockup Mobile 4**

![Landing Mockup Mobile 4](../assets/LandingMM4.png)

**Landing Mockup Mobile 5**

![Landing Mockup Mobile 5](../assets/LandingMM5.png)

**Landing Mockup Mobile 6**

![Landing Mockup Mobile 6](../assets/LandingMM6.png)

**Landing Mockup Mobile 7**

![Landing Mockup Mobile 7](../assets/LandingMM7.png)

**Landing Mockup Mobile 8**

![Landing Mockup Mobile 8](../assets/LandingMM8.png)

**Landing Mockup Mobile 9**

![Landing Mockup Mobile 9](../assets/LandingMM9.png)

**Link de figma:** [Ver en Figma](https://www.figma.com/design/Lwm01etaYmdrIBXZvc4gdc/Landing-Page---Refrio?node-id=0-1&t=2zBsZuwWfCntnQbN-1)

### 4.3.3. Auditoría responsive y contenido verificable

La revisión de la versión de cierre del portal público considera la estructura HTML, los estilos responsivos y las interacciones de JavaScript. Se identifican la navegación, los selectores ES/EN, la periodicidad mensual/anual, el carrusel de testimonios, los formularios y la integración de los videos mediante YouTube. La publicación de GitHub Pages se acredita mediante [la ejecución de despliegue #45915193197](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-website/actions/runs/45915193197). Los testimonios y las cifras comerciales requieren sustento independiente del código.

| Viewport de referencia | Criterio de revisión del diseño |
|---|---|
| 375 × 812 px | Navegación móvil, legibilidad, tarjetas y formulario sin desbordamiento. |
| 768 × 1024 px | Distribución adaptable de tarjetas y navegación. |
| 1024 × 768 px | Navegación de escritorio, selector de idioma y CTA. |
| 1440 × 900 px | Hero, planes, testimonios, videos y formulario de contacto. |

Los criterios anteriores se conservan para la revisión visual del producto; las capturas finales de ejecución se documentan en 5.2.4.5. No se atribuyen nuevas pruebas de viewport sin su evidencia.

## 4.4. Web Applications UX/UI Design

El diseño de la aplicacion web de Refrio organiza las experiencias de los dos roles principales: Empresa distribuidora, encargado de gestionar los envíos, y bodeguero, responsable de la gestión de inventario y recepción de productos.

El trabajo registrado en Figma comprende wireframes, mockups y represtaciones de flujos. Su relación con las historias de usuario permite revisar que las interfaces respondan a las tareas del negocio y que las acciones ofrecidas sean coherentes con el rol y el estado de cada operacion.

### 4.4.1. Web Applications Wireframes

Los wireframes elaborados establecen la distribución estructural de los contenidos y controles de la aplicación Refrio. En el dashboard principal se diseñó una composición equilibrada donde el 50% del espacio superior se destina a la gráfica de tendencias de inventario y envíos junto con el desempeño térmico de los almacenes, y el 50% restante a la distribución de productos por categoría y la tabla de envíos recientes con sus lecturas de temperatura. Esta distribución cuenta con una adaptación responsiva para navegadores móviles, reorganizando los paneles en una columna fluida que conserva la información esencial, como alertas de caducidad FEFO y el estado de la cadena de frío, sin saturar la pantalla ni reducir excesivamente el tamaño de los elementos interactivos.

![Login](../assets/Refrio%20-%20Login%20%28Wireframe%29.png)
![Register](../assets/Refrio%20-%20Registro%20%28Wireframe%29.png)
![Reset Password](../assets/Refrio%20-%20Reset%20Password%20Paso%201%20%28Wireframe%29.png)
![Reset Password Confirmation](../assets/Refrio%20-%20Reset%20Password%20Paso%202%20%28Wireframe%29.png)
![Plans](../assets/Refrio%20-%20Planes%20de%20Registro%20%28Wireframe%29.png)
![Dashboard Basic](../assets/Refrio%20-%20Dashboard%20Basic%20%28Wireframe%29.png)
![Dashboard Professional](../assets/Dashboard%20Professional%20Wireframe.png)
![Inventory](../assets/Refrio%20-%20Inventory%20%28Wireframe%29.png)
![Shipments](../assets/Refrio%20-%20Shipments%20%28Wireframe%29.png)
![Suppliers](../assets/Refrio%20-%20Suppliers%20%28Wireframe%29.png)
![Analytics](../assets/Refrio%20-%20Analytics%20%28Wireframe%29.png)
![Alerts](../assets/Refrio%20-%20Alerts%20%28Wireframe%29.png)
![Order history](../assets/Refrio%20-%20Order%20History%20%28Wireframe%29.png)
![Clients](../assets/Refrio%20-%20Clients%20%28Wireframe%29.png)
![View Product](../assets/Refrio%20-%20View%20Product%20%28Wireframe%29.png)
![View Batch](../assets/Refrio%20-%20View%20batch%20%28Wireframe%29.png)
![View Shipment Professional](../assets/Refrio%20-%20View%20Shipments%20Profesional%20%28Wireframe%29.png)
![Notification - Order](../assets/Refrio%20-%20Notification%20-_%20Pedido%20%28Wireframe%29.png)
![Settings Basic](../assets/Refrio%20-%20Perfil%20B%C3%A1sico%20%28Wireframe%29.png)
![Settings Professional](../assets/Refrio%20-%20Perfil%20Profesional%20%28Wireframe%29.png)
![Settings Plans](../assets/Refrio%20-%20Planes%20y%20Facturaci%C3%B3n%20%28Wireframe%29.png)
![QR Code](../assets/Refrio%20-%20My%20QR%20%28Wireframe%29.png)
![Add Batch](../assets/Refrio%20-%20Add%20Batch%20%28Wireframe%29.png)
![Add Product](../assets/Refrio%20-%20Add%20Product%20%28Wireframe%29.png)
![Edit Product](../assets/Refrio%20-%20Edit%20Product%20%28Wireframe%29.png)
![Create Shipment](../assets/Refrio%20-%20Create%20Shipment%20%28Wireframe%29.png)
![Add Supplier](../assets/Refrio%20-%20Add%20Supplier%20%28Wireframe%29.png)
![Add Client](../assets/Refrio%20-%20Add%20Client%20%28Wireframe%29.png)

### 4.4.2. Web Applications Wireflow Diagrams

Los wireflows organizan la secuencia de pantallas que recorre el usuario para alcanzar un objetivo. El registro de elaboración incluye estos artefactos, cuya revisión permite relacionar las acciones del usuario con los cambios representados en las interfaces.

![Wireflow Diagram 1](../assets/Wireflow_diagram1.png)
![Wireflow Diagram 2](../assets/Wireflow_diagram2.png)
![Wireflow Diagram 3](../assets/Wireflow_diagram3.png)

### 4.4.3. Web Applications Mock-ups

Los mockups desarrollan las interfaces de Refrio con mayor detalle visual, incorporando la organización de contenidos, los controles, los estados de las operaciones de frío y los elementos de navegación para la gestión de productos perecibles. El trabajo registrado incluye el dashboard segmentado (Control Tower y panel del comerciante), el inventario con control de caducidad FEFO, el seguimiento de despachos y los modales conectados para el registro de productos y lotes.

La propuesta toma como referencia un diseño basado en Material Design. Los mockups representan decisiones visuales y de experiencia de usuario; la implementación final está desarrollada en Angular 22 y TypeScript, según el manifiesto del frontend.

La diferenciación entre roles constituye un criterio central de revisión: la empresa distribuidora dispone de acciones avanzadas de despacho, gestión de lotes y supervisión, mientras que el bodeguero consulta de manera simplificada sus pedidos entrantes, el estado de frescura de la carga y las alertas de vencimiento para la rotación en mostrador.

![Log in](../assets/Landing%20page%20Login.png)
![Register](../assets/Landing%20page%20register.png)
![Reset Password](../assets/Landing%20page%20reset%20your%20password%20-%201.png)
![Reset Password Confirmation](../assets/Reset%20your%20password%20-%202.png)
![Plans](../assets/Landing%20Register%20-_%20Plans.png)
![Dashboard Basic](../assets/Dashboard%20Basic.png)
![Dashboard Professional](../assets/Dashboard%20Profesional.png)
![Inventory](../assets/Inventory.png)
![Shipments](../assets/Shipments.png)
![Suppliers](../assets/Suppliers.png)
![Analytics](../assets/Analytics.png)
![Alerts](../assets/Alerts.png)
![Order history](../assets/Order_history.png)
![Clients](../assets/Clients.png)
![View Product](../assets/View%20Product.png)
![View Batch](../assets/View%20batch.png)
![View Shipment Professional](../assets/View%20Shipments%20Profesional.png)
![Notification - Order](../assets/Notification%20-_%20Pedido.png)
![Settings Basic](../assets/Profile%20Basic.png)
![Settings Professional](../assets/Profile%20Professional.png)
![Settings Plans](../assets/Plans.png)
![QR Code](../assets/My%20code.png)
![Add Batch](../assets/Add%20Batch.png)
![Add Product](../assets/Add%20Product.png)
![Edit Product](../assets/Edit%20Product.png)
![Create Shipment](../assets/Create%20Shipment.png)
![Add Supplier](../assets/Add%20Supplier.png)
![Add Client](../assets/Add%20Client.png)

### 4.4.4. Web Applications User Flow Diagrams

Los siguientes recorridos corresponden al diseño original del producto. La relación con las rutas y servicios de la release TB2 se precisa en 4.4.5.

### Happy Path 1 - Comerciante (Bodeguero) - Agregar a un nuevo proveedor

1. El comerciante ingresa a la aplicación web
2. Se dirige a la sección de proveedores (Suppliers)

3. El sistema muestra:
    - Nombre de los proveedores existentes
    - Categoría de productos que suministran
    - Cantidad de pedidos realizados
    - Los botones de acción: "Agregar proveedor" y "Escanear QR de proveedor"

4. El comerciante hace clic en "Agregar proveedor"
5. El sistema despliega un formulario para registrar un nuevo proveedor, solicitando:
    - Código único del proveedor
    - Espacio para escribir alguna observación adicional

6. El comerciante completa los campos requeridos y hace clic en "Añadir proveedor"
7. El sistema registra el nuevo proveedor y lo muestra en la lista de proveedores.

![Happy Path 1](../assets/UserFlows1.png)

### Happy Path 2 - Comerciante (Bodeguero) - Agregar un nuevo lote de producto

1. El comerciante ingresa a la aplicación web
2. Se dirige a la sección de inventario (Inventory)
3. El sistema muestra:
    - Lista de productos organizados por categoría
    - Productos que expirarán pronto
    - Todos los productos disponibles registrados en el inventario
    - Botón de acción: "Agregar lote" y "Escanear QR de lote"

4. El comerciante hace clic en "Agregar lote"
5. El sistema despliega un formulario para registrar un nuevo lote, solicitando:
    - Nombre del producto
    - Código único del lote
    - Cantidad
    - Día de recepción
    - Fecha de caducidad
    - Proveedor

6. El comerciante completa los campos requeridos y hace clic en "Añadir lote"
7. El sistema registra el nuevo lote y lo muestra en la lista de inventario.
8. El sistema lo redirige al producto con los otros lotes registrados.
9. El comerciante ingresa al lote creado y puede visualizar toda la información.

![Happy Path 2](../assets/UserFlows2.png)

### Happy Path 3 - Empresa distribuidora - Registrar un nuevo envío

1. La persona encargada de la logística en la empresa distribuidora ingresa a la aplicación web
2. Se dirige a la sección de envíos (Shipments)
3. El sistema muestra:
    - Unas tarjetas con información resumida de cada envío
    - Mapa con la ubicación de los envíos en tránsito
    - Todos los envíos realizados, pendientes y en tránsito
    - Botón de acción: "Crear nuevo envío" y "Ver todas las rutas"

4. La persona encargada hace clic en "Crear nuevo envío"
5. El sistema despliega un formulario para registrar un nuevo envío, solicitando:
    - Nombre del producto
    - Código único del lote
    - Lugar de origen
    - Lugar de destino
    - Temperatura de transporte requerida
    - Tiempo estimado de entrega

6. La persona encargada completa los campos requeridos y hace clic en "Crear envío"
7. El sistema registra el nuevo envío y lo muestra en la lista de envíos, actualizando el mapa con la nueva ruta.
8. Ingresa al envío creado y puede visualizar toda la información del envío, incluyendo la temperatura de la carga, el conductor y el estado del envío, el detalle del producto y el progreso del envío en vivo.

![Happy Path 3](../assets/UserFlows3.png)

### Unhappy Path - Comerciante (Bodeguero) - Rechazar un lote de producto por alguna incidencia

1. El comerciante se encuentra en su tienda y recibe una notificación de que un lote de producto ha llegado con una incidencia (por ejemplo, temperatura fuera del rango seguro).
2. Entonces, el comerciante abre la aplicación web y se dirige a la sección de notificaciones o "Historial de pedidos".
3. El sistema muestra los pedidos realizados anteriormente y el pedido con la incidencia resaltado con los datos de:
    - Código del pedido
    - Fecha/hora de entrega
    - Mercadería
    - Proveedor
    - Monto
    - Estado del pedido
4. El comerciante ingresa al detalle del pedido con la incidencia y presiona "¿El producto llegó caliente o con daño? Reportar incidencia / Rechazar carga".
5. El sistema actualiza ese pedido como "Rechazado".

![Unhappy Path](../assets/UserFlows4.png)

### 4.4.5. Auditoría de flujos implementados y responsive

La trazabilidad entre el diseño y el cliente Angular distingue los recorridos de Figma de los comportamientos acreditados en el código de la versión final.

| Flujo de diseño | Vista / ruta relacionada | Correspondencia en TB2 |
|---|---|---|
| Agregar proveedor | `suppliers.ts`, `/suppliers` | Gestión de proveedores y clientes mediante el contexto Operations; comprobar la variante Minorista en la evidencia de ejecución. |
| Agregar lote | `inventory-detail.ts`, `inventory-batch-detail.ts`, `/inventory/:id` | Registro y detalle de lote mediante servicios de inventario; el reconocimiento óptico del diseño no está acreditado. |
| Crear envío | `shipments.ts`, `/shipments` | Creación, asignación FEFO y avance de estado mediante Operations; el seguimiento GPS físico en vivo no se acredita por el mapa. |
| Rechazar lote por incidencia | `order-history.ts`, `shipment-detail.ts` | Recepción y rechazo en la máquina de estados del despacho; demostrar el flujo completo en 5.2.4.5. |

La compilación y publicación de Angular se respaldan con [GitHub Actions #45877597775](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-frontend/actions/runs/45877597775). El resultado de compilación no sustituye las capturas y pruebas de aceptación de los recorridos ni la revisión visual en 375, 768, 1024 y 1440 px.

## 4.5. Web Applications Prototyping

El prototipo interactivo de Refrio reúne las interfaces y conexiones de navegación para validar la experiencia de usuario antes de su desarrollo. El registro de trabajo incluye modales conectados y transiciones de estado que representan con fidelidad la navegación entre vistas, la apertura de formularios contextuales y la respuesta inmediata ante acciones operativas.

Los flujos priorizados se orientan a la gestión de inventarios perecibles bajo política FEFO, el registro ágil de lotes, la consulta de telemetría de frío en tiempo real y la validación digital de recepciones por parte de distribuidores y comerciantes locales o bodegueros.

![Image Prototyping](../assets/ImgPrototyping.png)

Enlace de la grabación: [Ver video](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241d920_upc_edu_pe/IQAuqpuK1WgrSLDpGkr5069iAeczX2Tym-ncmW4HSat6vsY?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Zcczji)

## 4.6. Domain-Driven Software Architecture

Refrio adopta Domain-Driven Design (DDD) para alinear la arquitectura con los procesos de conservación de alimentos, inventario perecible, despacho prioritario, gestión de incidencias y trazabilidad. En AV1 se identificaron siete contextos estratégicos. A partir del desarrollo del backend, estos evolucionaron hacia ocho Bounded Contexts implementados en un monolito modular. Esta evolución conserva los objetivos de negocio, pero separa las responsabilidades transaccionales y de auditoría conforme a la estructura real del código.

| Bounded Context implementado | Paquete Java | Responsabilidad en el TB2 |
|---|---|---|
| **IAM (Identity & Access Management)** | `iam` | Registro, autenticación JWT, autorización por roles Supervisor y Minorista, perfil, plan, sede y tokens de recuperación. |
| **Inventory** | `inventory` | Catálogo de productos, lotes, mermas, lecturas térmicas registradas y política FEFO. |
| **Operations** | `operations` | Clientes, proveedores, identificación de receptores, creación de despachos, asignaciones FEFO, avance y recepción; consulta de clima ambiental. |
| **Alerting** | `alerting` | Alertas internas, gestión de incidentes y registro de acción correctiva y verificación. |
| **Traceability** | `traceability` | Certificados estructurados por despacho, consolidación de evidencia térmica y consulta por identificador o código QR. |
| **Analytics** | `analytics` | Proyecciones e indicadores operativos calculados desde los registros persistidos. |
| **Public Portal** | `publicportal` | Captación y seguimiento de prospectos comerciales mediante servicios REST. |
| **Events** | `events` | Registro, consulta y auditoría de eventos operativos asociados a las mutaciones de negocio. |

El paquete `shared` proporciona infraestructura común: excepciones, persistencia, compatibilidad de contratos, seguridad y utilidades. No constituye un noveno Bounded Context.

Fuente: [DDD_ARCHITECTURE.md](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/blob/e0e3c9eadc70d27922ccc5b26cd163ecd3622c2d/docs/DDD_ARCHITECTURE.md).

### 4.6.1. Design-Level EventStorming

El EventStorming de AV1 delimitó siete contextos estratégicos y representó los comandos, agregados, políticas y eventos de dominio necesarios para atender las necesidades de los usuarios. Se conservan a continuación sus artefactos como antecedentes del diseño. Las integraciones IoT físicas, los envíos externos multicanal, el PDF firmado y los indicadores económicos avanzados expresados en dichos diagramas representan requisitos iniciales, no funcionalidades que hayan quedado íntegramente acreditadas en el TB2.

| Origen conceptual | Destino conceptual | Propósito del diseño inicial |
|---|---|---|
| IAM: `SubscriptionPlanAssigned` | Storage & Telemetry: `Enforce Device Quotas` | Asociar límites del servicio al plan de suscripción. |
| Storage & Telemetry: `ColdBreachDetected` | Alerting: `Trigger Thermal Breach Incident` | Detectar quiebres térmicos y comunicar riesgos. |
| Storage & Telemetry: `SensorOfflineDetected` | Alerting: `Trigger Offline Emergency Protocol` | Identificar pérdida de conectividad de sensores. |
| Inventory & FEFO: `BatchCriticalExpirationDetected` | Alerting: `Broadcast Expiration Warning` | Comunicar riesgos de caducidad. |
| Inventory & FEFO: `BatchDispatched` | Traceability: `Consolidate Thermal Journey` | Consolidar el historial de frío de la mercadería despachada. |
| Alerting: `IncidentResolved` | Alerting: `Acknowledge Incident` | Registrar causa y acción correctiva. |
| Traceability: `ShrinkageLogged` | Analytics: `Ingest Operational Historical Data` | Incorporar pérdidas a la evaluación del desempeño. |

#### Diagrama General — Event Storming Design Level

El siguiente diagrama representa la visión estratégica inicial de los siete contextos, sus comandos, agregados, políticas y conexiones.

![Event Storming General](../assets/00-general-event-storming.png)

#### BC1 — IAM (Identity & Access Management)

Diseño inicial del ciclo de vida de las cuentas, credenciales y suscripciones mediante los agregados Account, Session y Subscription. Los comandos conceptuales incluyen `RegisterCompany`, `LoginWithCredentials` y `SelectSubscriptionTier`; las validaciones fiscales y las cuotas avanzadas pertenecen a la propuesta de diseño.

![Event Storming IAM](../assets/01-iam-event-storming.png)

#### BC2 — Storage & Device Telemetry Context

Diseño inicial de nodos sensores, cámaras, visicoolers y unidades de transporte. Representa ColdRoom, SensorNode y Telemetry, así como `PairSensorNode`, `CalibrateSensorOffset` e `IngestThermalMetricStream`. En TB2 se acredita el manejo de lecturas térmicas asociadas a recursos de Inventory, no una infraestructura de sensores físicos desplegada.

![Event Storming Storage Telemetry](../assets/02-storage-telemetry-event-storming.png)

##### Detalle de Procesamiento: Telemetría, Evaluación Térmica y Salud del Enlace

El diseño conceptual distingue la evaluación de rangos térmicos, la vida útil del producto y el estado de comunicación del hardware.

![Event Storming Monitoring and Telemetry Detail](../assets/04-1-monitoring-telemetry-detail.png)

#### BC3 — Inventory & FEFO Dispatch Operations Context

Diseño inicial del ciclo de ingreso, control de vencimiento y picking. Los agregados conceptuales Batch, FoodCategory y PickingPlan evolucionaron hacia las responsabilidades separadas de Inventory y Operations en el monolito modular.

![Event Storming Inventory FEFO](../assets/03-inventory-fefo-event-storming.png)

#### BC4 — Incident, Alert & Audit Management Context

Diseño inicial de incidentes, notificaciones y escalamiento. La versión TB2 separa Alerting de Events y registra acciones correctivas; los proveedores externos de mensajería permanecen como extensión propuesta.

![Event Storming Incident Alert](../assets/04-incident-alert-event-storming.png)

#### BC5 — Cold Chain Traceability & Certification Context

Diseño inicial de trazabilidad, certificados y mermas. En la implementación, Traceability concentra el certificado y la evidencia térmica, mientras que Inventory registra las bajas y pérdidas.

![Event Storming Cold Chain Traceability](../assets/05-traceability-certification-event-storming.png)

#### BC6 — Analytics & Business Impact Context

Diseño inicial de métricas operativas y económicas, proyecciones y exportación. Analytics en la versión TB2 calcula indicadores desde hechos persistidos; no se atribuye un modelo predictivo de IA ni una exportación masiva implementada.

![Event Storming Analytics Impact](../assets/06-analytics-impact-event-storming.png)

#### BC7 — Customer Acquisition & Public Portal Context

Diseño inicial de captación comercial, planes y verificación de certificados. El portal público final administra leads; la consulta de certificados corresponde a Traceability y la ruta QR localizada exige autenticación.

![Event Storming Customer Acquisition](../assets/07-customer-acquisition-event-storming.png)

Para visualizar el EventStorming original y navegar por el detalle de cada Bounded Context: [Visualizar EventStorming en Miro](https://miro.com/app/board/uXjVHn63Wg4=/?share_link_id=370048675014).

#### EventStorming actualizado — ocho contextos de TB2

La siguiente matriz se basa en la documentación del backend y en sus agregados y políticas. Expresa comandos y eventos del modelo de negocio; los nombres conceptuales no se interpretan como clases Java independientes cuando no existen como tales. Es una reconstrucción documental de la implementación, no una nueva sesión de taller colaborativo.

| Bounded Context | Actor / comando | Evento de dominio | Aggregate Root | Consulta / proyección | Invariante |
|---|---|---|---|---|---|
| IAM | Visitante: `RegisterUser`, `SignIn`; usuario: actualizar perfil | UserRegistered, SessionIssued | `UserAccount` | GetCurrentUser | Credencial BCrypt, identidad y rol válidos. |
| Inventory | Supervisor: `RegisterBatch`, `RecordLoss`, `RecordTemperature` | BatchRegistered, LossRecorded, ReadingRecorded | `InventoryProduct`, `StockBatch`, `InventoryLoss`, `TemperatureReading` | GetProducts, GetBatchesFefo | Stock no negativo; FEFO excluye lotes no elegibles. |
| Operations | Supervisor: `CreateShipment`, `AdvanceShipment`; receptor: `ReceiveShipment` | ShipmentCreated, ShipmentAdvanced, ShipmentReceived | `ShipmentAggregate`, `ClientAggregate`, `SupplierAggregate` | ListShipments, GetShipment | Transición, cantidades y receptor válidos. |
| Alerting | Usuario: `ReviewIncident`, `ResolveIncident` | IncidentReviewed, IncidentResolved | `IncidentAggregate`, `AlertAggregate` | GetAlerts, GetIncidents | Acción y verificación requeridas para resolver. |
| Traceability | Usuario: `IssueCertificate` | CertificateIssued | `ColdChainCertificateAggregate` | GetCertificate, FindByQr | Muestras del intervalo y productos del despacho. |
| Analytics | Usuario: `GenerateOperationalReport` | ReportGenerated (proyección) | `AnalyticsReportAggregate` | GetOperationalReport | Métricas calculadas desde hechos persistidos. |
| Public Portal | Visitante: `SubmitLead`; supervisor: `UpdateLeadStatus` | LeadSubmitted, LeadProgressed | `LeadAggregate` | GetLeads | Correo válido y transición de estado comercial. |
| Events | Sistema: `PublishOperationalEvent` | OperationalEventStored | `OperationalEventAggregate` | ListOperationalEvents | Registro append-only, asociado a la operación de negocio. |

```mermaid
flowchart LR
  A[Registrar lote] --> B[BatchRegistered]
  B --> C[Stock disponible]
  C --> D[Planificar FEFO]
  D --> E{Asignación válida}
  E -->|No| F[Rechazar sin descontar]
  E -->|Sí| G[ShipmentCreated]
  G --> H[ShipmentAdvanced]
  H --> I[ShipmentReceived]
  I --> J[Emitir certificado]
  J --> K{Lecturas válidas del despacho}
  K -->|No| L[Rechazar certificación]
  K -->|Sí| M[CertificateIssued]
  G --> N[Auditoría de eventos]
  I --> N
  M --> N
  N --> O[Consulta de historial]
```

Fuente editable: [EVENTSTORMING_DESIGN.md](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/blob/e0e3c9eadc70d27922ccc5b26cd163ecd3622c2d/docs/EVENTSTORMING_DESIGN.md).

### 4.6.2. Software Architecture Context Level Diagram

El Nivel 1 del Modelo C4 delimita la plataforma y sus relaciones con los usuarios y sistemas externos. El Supervisor gestiona inventario, despachos, incidencias y métricas; el Minorista consulta y recibe envíos, registra existencias y revisa sus alertas; el visitante conoce los servicios y puede iniciar el contacto comercial.

**Diagrama inicial (AV1)**

<p align="center">
  <img src="../assets/SystemContext-Refrio.png" title="System Context Diagram - Refrio" width="1000">
</p>
<p align="center"><em>Nota.</em> Diagrama de contexto original elaborado con Structurizr; incluye integraciones externas previstas en el diseño inicial.</p>

**Diagrama de contexto actualizado (TB2)**

```mermaid
flowchart LR
  supervisor[Supervisor logístico] -->|Gestiona inventario y despachos| refrio[Plataforma Refrio]
  retail[Comerciante minorista] -->|Consulta y recibe pedidos| refrio
  visitor[Visitante comercial] -->|Consulta planes y contacto| refrio
  refrio -->|Consulta clima ambiental| weather[Open-Meteo]
```

Open-Meteo constituye el adaptador externo documentado para temperatura ambiente y humedad por coordenadas. Estos datos no sustituyen las mediciones térmicas de alimentos ni certifican la cadena de frío. La disponibilidad del servicio externo depende de su configuración. MQTT, Firebase Cloud Messaging, WhatsApp Cloud API, SendGrid y la pasarela de pagos del diagrama inicial no se presentan como integraciones productivas acreditadas.

### 4.6.3. Software Architecture Container Level Diagrams

El Nivel 2 del Modelo C4 describe las unidades de ejecución y despliegue de la versión final: portal web público, cliente Angular, API Spring Boot y base de datos PostgreSQL.

| Contenedor | Tecnología efectiva | Responsabilidad |
|---|---|---|
| Landing Page | HTML, CSS y JavaScript | Propuesta de valor, planes, navegación, internacionalización y formularios de contacto. |
| Web Application | Angular 22.2.3 (rango de dependencias), TypeScript 6.0.x, RxJS 7.8.x | SPA responsiva, autenticación, vistas operativas, estado reactivo y consumo HTTP. |
| Backend REST API | Java 21, Spring Boot 3.5.7, Spring Security, Spring Data JPA, Springdoc 2.8.13 | Casos de uso, reglas DDD, autorización JWT, contratos REST y acceso transaccional. |
| Database | PostgreSQL, migraciones Flyway V1–V3 | Persistencia de cuentas, tokens, recursos de negocio y control de concurrencia. |

La versión móvil corresponde al cliente web responsivo, no a un contenedor nativo independiente. La infraestructura de publicación del TB2 se registra en 5.2.4.7: Landing Page y Frontend en GitHub Pages y Backend en Render, con PostgreSQL asociado. Los manifiestos del frontend y backend sustentan las versiones tecnológicas.

**Diagrama inicial (AV1)**

<p align="center">
  <img src="../assets/Containers-Refrio.png" title="Container Diagram - Refrio" width="1000">
</p>
<p align="center"><em>Nota.</em> Diagrama de contenedores original elaborado con Structurizr. React y ASP.NET Core fueron alternativas del diseño inicial, no el stack entregado.</p>

**Diagrama de contenedores actualizado (TB2)**

```mermaid
flowchart LR
  user[Visitante y usuarios] --> landing[Landing Page HTML CSS JS]
  user --> spa[Web Application Angular]
  landing -->|CTA de acceso y registro| spa
  spa -->|HTTP REST y JWT| api[Backend Java 21 Spring Boot]
  api -->|JPA y Flyway| db[(PostgreSQL)]
  api -->|HTTP| weather[Open-Meteo]
  api --> swagger[Springdoc OpenAPI y Swagger UI]
```

Fuentes: [C4_MODELS.md](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/blob/e0e3c9eadc70d27922ccc5b26cd163ecd3622c2d/docs/C4_MODELS.md), [pom.xml](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/blob/e0e3c9eadc70d27922ccc5b26cd163ecd3622c2d/pom.xml) y [package.json](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-frontend/blob/7fae0efb35b8d050ff9102534a5656bc0bb2050d/package.json).

### 4.6.4. Software Architecture Component Level Diagrams

El Nivel 3 del Modelo C4 describe los componentes del Backend API. Los ocho Bounded Contexts contienen controladores REST, servicios de aplicación, agregados, objetos de valor, puertos de repositorio y adaptadores de infraestructura. Las reglas de dominio se mantienen separadas de la representación JSON de compatibilidad y de los detalles del almacenamiento.

**Diagrama inicial (AV1)**

<p align="center">
  <img src="../assets/Components-Refrio.png" title="Component Diagram - Refrio Backend API" width="1000">
</p>
<p align="center"><em>Nota.</em> Diagrama histórico de componentes elaborado con Structurizr. Su distribución se refinó en la implementación de ocho contextos.</p>

**Diagrama de componentes actualizado (TB2)**

```mermaid
flowchart TB
  rest[API REST: controladores y DTOs] --> iam[IAM]
  rest --> inventory[Inventory]
  rest --> operations[Operations]
  rest --> alerting[Alerting]
  rest --> traceability[Traceability]
  rest --> analytics[Analytics]
  rest --> publicportal[Public Portal]
  rest --> events[Events]
  operations --> inventory
  operations --> alerting
  operations --> events
  inventory --> events
  traceability --> operations
  traceability --> inventory
  analytics --> inventory
  analytics --> operations
  publicportal --> events
  iam --> persist[Adaptadores JPA y persistencia de recursos]
  inventory --> persist
  operations --> persist
  alerting --> persist
  traceability --> persist
  analytics --> persist
  publicportal --> persist
  events --> persist
  persist --> db[(PostgreSQL)]
  operations --> port[WeatherProvider]
  port --> adapter[OpenMeteoWeatherProvider]
  shared[shared: infraestructura transversal] -.-> rest
  shared -.-> persist
```

**Descomposición interna de los ocho contextos**

| Contexto | Controlador REST | Servicio de aplicación | Puerto y agregado de dominio |
|---|---|---|---|
| IAM | `IamController`, `IamV1Controller`, `ProfileController` | `IamApplicationService`, `ProfileUpdateService` | `UserAccountRepository` / `UserAccount` |
| Inventory | `InventoryV1Controller` | `InventoryCommandService`, `InventoryQueryService` | `InventoryProductRepository`, `StockBatchRepository` / `InventoryProduct`, `StockBatch` |
| Operations | `ShipmentCommandController`, `RecipientAccountsController`, `WeatherController` | `OperationsApplicationService`, `OperationsQueryService`, `ExternalWeatherService` | `ShipmentRepository`, `BusinessPartnerRepository` / `ShipmentAggregate` |
| Alerting | `AlertingV1Controller` | `AlertingApplicationService` | `IncidentRepository`, `AlertRepository` / `IncidentAggregate` |
| Traceability | `TraceabilityV1Controller`, `ShipmentCertificateLookupController` | `CertificationService`, `TraceabilityQueryService` | `CertificateRepository` / `ColdChainCertificateAggregate` |
| Analytics | `AnalyticsV1Controller` | `AnalyticsReportService` | `AnalyticsReadRepository` / `AnalyticsReportAggregate` |
| Public Portal | `PublicPortalV1Controller`, `LeadsController` | `LeadApplicationService`, `LeadQueryService` | `LeadRepository` / `LeadAggregate` |
| Events | `EventsV1Controller` | `EventsQueryService`, `OperationalEventPublisher` | `OperationalEventRepository` / `OperationalEventAggregate` |

El contrato heredado `/api/operations` actúa como capa de compatibilidad con el cliente Angular, mientras que `/api/v1/...` ofrece contratos REST tipados. Esta coexistencia no representa dos backends independientes. La capa de persistencia implementa los puertos de repositorio sobre JPA y conserva el formato documental de los recursos operativos. La estructura por contexto se documenta adicionalmente en [C4_MODELS.md](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/blob/e0e3c9eadc70d27922ccc5b26cd163ecd3622c2d/docs/C4_MODELS.md).

### 4.6.5. Evolución controlada de bounded contexts (7 → 8)

El EventStorming original de AV1/TB1 delimitó siete contextos. En AV2/TB2 la separación de Inventory y Operations, el tratamiento diferenciado de la auditoría en Events y la reasignación de las lecturas térmicas a Inventory originaron ocho módulos de negocio. `shared` conserva las funciones transversales de infraestructura.

#### Matriz de Unificación Arquitectónica DDD (Del Diseño Estratégico a la Implementación)

| Contexto estratégico inicial | Bounded Context implementado | Paquete Java | Agregados principales | Persistencia física / lógica |
|---|---|---|---|---|
| BC 01: IAM | IAM | `iam` | `UserAccount` | `app_users`; `password_reset_tokens` |
| BC 02: Storage & Telemetry + BC 03: Inventory | Inventory | `inventory` | `InventoryProduct`, `StockBatch`, `InventoryLoss`, `TemperatureReading` | `resource_records`: inventory, bodeguero-inventory, batches, losses, telemetry |
| BC 03: FEFO Dispatch | Operations | `operations` | `ShipmentAggregate`, `ClientAggregate`, `SupplierAggregate` | `resource_records`: shipments, clients, suppliers |
| BC 04: Alerting & Incident Management | Alerting | `alerting` | `IncidentAggregate`, `AlertAggregate` | `resource_records`: alerts, incidents |
| BC 05: Cold Chain Traceability | Traceability | `traceability` | `ColdChainCertificateAggregate` | `resource_records`: certificates |
| BC 06: Analytics & Business Impact | Analytics | `analytics` | `AnalyticsReportAggregate` | Proyección calculada de recursos; vista `bc_analytics_snapshot` |
| BC 07: Public Portal | Public Portal | `publicportal` | `LeadAggregate` | `resource_records`: leads |
| Auditoría transversal del diseño original | Events | `events` | `OperationalEventAggregate` | `resource_records`: events |

**Evolución tecnológica:** React, ASP.NET Core y TimescaleDB pertenecen a alternativas iniciales. La versión final utiliza Angular 22, Java 21, Spring Boot 3.5.7, Spring Data JPA, PostgreSQL y Flyway. La representación de agregados en el modelo de dominio no implica automáticamente una tabla relacional por agregado.

### 4.6.6. Verificación del diseño contra la implementación

| Elemento de verificación | Evidencia de código o configuración | Resultado de la revisión documental |
|---|---|---|
| Ocho Bounded Contexts y separación de capas | [src/main/java/com/refrio/platform](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/tree/e0e3c9eadc70d27922ccc5b26cd163ecd3622c2d/src/main/java/com/refrio/platform) | Ocho paquetes de negocio y un paquete transversal `shared`. |
| Arquitectura DDD y dependencias | [DDD_ARCHITECTURE.md](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/blob/e0e3c9eadc70d27922ccc5b26cd163ecd3622c2d/docs/DDD_ARCHITECTURE.md) | Agregados y puertos tipados, adaptadores JPA y compatibilidad REST. |
| Contratos REST | [API_CONTRACT.md](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/blob/e0e3c9eadc70d27922ccc5b26cd163ecd3622c2d/docs/API_CONTRACT.md) | Contratos heredados y versionados, documentación OpenAPI. |
| Reglas FEFO, recepción y certificación | [UML_DETAILED_8_BC.md](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/blob/e0e3c9eadc70d27922ccc5b26cd163ecd3622c2d/docs/UML_DETAILED_8_BC.md) | Políticas de inventario, estado de despacho y evidencia térmica. |
| Persistencia | [Migraciones Flyway V1–V3](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/tree/e0e3c9eadc70d27922ccc5b26cd163ecd3622c2d/src/main/resources/db/migration) | Cuatro tablas físicas, restricciones e índices y ocho vistas SQL. |
| Cliente Angular | [src/app](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-frontend/tree/7fae0efb35b8d050ff9102534a5656bc0bb2050d/src/app) | Módulos, vistas, stores y servicios HTTP correspondientes al diseño final. |
| Integración y pruebas | [Backend CI #45898129506](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/actions/runs/45898129506) | Quality gates de estructura DDD, invariantes, JUnit/H2, construcción Docker, PostgreSQL, migración y comprobaciones HTTP exitosos. |

La correspondencia se limita al alcance sustentado por el código y las ejecuciones de integración continua. La cobertura técnica de las historias originales se mantiene diferenciada del estado declarado del Product Backlog en los capítulos III y V. Las pruebas de navegación y capturas de la versión desplegada corresponden a 5.2.4.5; no se deducen del éxito de la compilación.

## 4.7. Software Object-Oriented Design

El diseño orientado a objetos aplica principios de cohesión, desacoplamiento y separación de responsabilidades. En el Backend, Tactical DDD organiza las invariantes en agregados y objetos de valor, los casos de uso en servicios de aplicación y los detalles de persistencia en adaptadores. En el Frontend, la arquitectura modular por componentes separa presentación, gestión reactiva de estado, contratos HTTP y tipos de dominio.

### 4.7.1. Class Diagrams

**Backend Class Diagram — antecedente de diseño**

![Diagrama de Clases del Backend - Tactical DDD](../assets/backend-diagram.png)

El diagrama original se conserva como referencia de los módulos conceptuales iniciales. El diseño táctico de TB2 se expresa a continuación con los ocho contextos y los nombres localizados en la implementación. Las relaciones entre contextos mediante identificadores son relaciones lógicas, no asociaciones físicas de JPA implícitas.

#### Backend — IAM

```mermaid
classDiagram
    class UserAccount {
      -Long id
      -String username
      -String email
      -String role
      -String subscriptionPlan
    }
    class Username
    class EmailAddress
    class UserAccountRepository {
      <<interface>>
    }
    class IamApplicationService
    class ProfileUpdateService
    IamApplicationService --> UserAccountRepository
    ProfileUpdateService --> UserAccountRepository
    UserAccount ..> Username
    UserAccount ..> EmailAddress
```

#### Backend — Inventory

```mermaid
classDiagram
    class InventoryProduct {
      -String id
      -String name
      -String category
      +availableUnits() int
      +withStockAdjustment(int) InventoryProduct
    }
    class StockBatch {
      -String id
      -String productId
      -int quantity
      -String expirationDate
      +canDispatch(LocalDate) boolean
      +debit(int) StockBatch
    }
    class InventoryLoss
    class TemperatureReading
    class FefoPolicy
    class InventoryCommandService
    class InventoryProductRepository {
      <<interface>>
    }
    class StockBatchRepository {
      <<interface>>
    }
    StockBatch "0..*" --> "1" InventoryProduct : productId
    InventoryCommandService --> InventoryProductRepository
    InventoryCommandService --> StockBatchRepository
    InventoryCommandService --> InventoryLoss
    InventoryCommandService --> TemperatureReading
    FefoPolicy ..> StockBatch
```

#### Backend — Operations

```mermaid
classDiagram
    class ShipmentAggregate {
      -String id
      -String status
      -String recipientId
      -List~Allocation~ allocations
      +advance() ShipmentAggregate
      +canReceive(Long, boolean) boolean
    }
    class Allocation
    class ShipmentPolicy
    class ClientAggregate
    class SupplierAggregate
    class ShipmentRepository {
      <<interface>>
    }
    class BusinessPartnerRepository {
      <<interface>>
    }
    class OperationsApplicationService
    ShipmentAggregate "1" o-- "0..*" Allocation
    ShipmentAggregate ..> ShipmentPolicy
    OperationsApplicationService --> ShipmentRepository
    OperationsApplicationService --> BusinessPartnerRepository
    BusinessPartnerRepository ..> ClientAggregate
    BusinessPartnerRepository ..> SupplierAggregate
```

#### Backend — Alerting

```mermaid
classDiagram
    class IncidentAggregate {
      -String id
      -String status
      -String cause
      -String action
      -String verification
    }
    class AlertAggregate
    class IncidentState {
      <<enumeration>>
      IN_REVIEW
      ACTION_RECORDED
      RESOLVED
    }
    class IncidentRepository {
      <<interface>>
    }
    class AlertRepository {
      <<interface>>
    }
    class AlertingApplicationService
    IncidentAggregate ..> IncidentState
    AlertingApplicationService --> IncidentRepository
    AlertingApplicationService --> AlertRepository
    AlertRepository ..> AlertAggregate
```

#### Backend — Traceability

```mermaid
classDiagram
    class ColdChainCertificateAggregate {
      -String id
      -String shipmentId
      -Double minTemp
      -Double maxTemp
      -Double avgTemp
      -Integer samples
      +hasReadings() boolean
    }
    class TemperatureEvidence
    class CertificateFingerprint
    class ShipmentTemperaturePolicy
    class CertificateIssuancePolicy
    class CertificationService
    class CertificateRepository {
      <<interface>>
    }
    CertificationService ..> ShipmentTemperaturePolicy
    CertificationService ..> CertificateIssuancePolicy
    CertificationService --> CertificateRepository
    CertificationService --> ColdChainCertificateAggregate
    ShipmentTemperaturePolicy ..> TemperatureEvidence
    ColdChainCertificateAggregate ..> CertificateFingerprint
```

#### Backend — Analytics

```mermaid
classDiagram
    class AnalyticsReportAggregate {
      -String audience
      -String generatedAt
      -OperationalMetrics metrics
      -Percentage deliveryRate
    }
    class OperationalMetrics
    class Percentage
    class AnalyticsReadRepository {
      <<interface>>
    }
    class AnalyticsReportService
    AnalyticsReportAggregate *-- OperationalMetrics
    AnalyticsReportAggregate ..> Percentage
    AnalyticsReportService --> AnalyticsReadRepository
```

#### Backend — Public Portal

```mermaid
classDiagram
    class LeadAggregate {
      -String id
      -String companyName
      -String email
      -String status
      +moveTo(LeadStatus) LeadAggregate
    }
    class LeadStatus {
      <<enumeration>>
      NEW
      CONTACTED
      QUALIFIED
      CLOSED
    }
    class ContactEmail
    class LeadApplicationService
    class LeadRepository {
      <<interface>>
    }
    LeadAggregate ..> ContactEmail
    LeadAggregate ..> LeadStatus
    LeadApplicationService --> LeadRepository
```

#### Backend — Events

```mermaid
classDiagram
    class OperationalEventAggregate {
      -String id
      -String name
      -String aggregateId
      -String occurredAt
      -String outcome
      -String actor
      +visibleTo(String, boolean) boolean
    }
    class EventOutcome {
      <<enumeration>>
      SUCCESS
      WARNING
      BLOCKED
      FAILURE
    }
    class OperationalEventRepository {
      <<interface>>
    }
    class OperationalEventPublisher
    OperationalEventAggregate ..> EventOutcome
    OperationalEventPublisher --> OperationalEventRepository
```

Los diagramas seleccionan los atributos, operaciones y dependencias centrales del diseño táctico, sin pretender enumerar todos los métodos triviales. El detalle ampliado se encuentra en [UML_DETAILED_8_BC.md](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/blob/e0e3c9eadc70d27922ccc5b26cd163ecd3622c2d/docs/UML_DETAILED_8_BC.md). La huella SHA-256 del certificado es un checksum de integridad, no una firma digital acreditada.

**Frontend Class Diagram — antecedente de diseño**

![Diagrama de Clases del Frontend](../assets/frontend-diagram.png)

El diseño de la aplicación web se estructura mediante los siguientes estereotipos:

- `<<page>>` / `<<component>>`: componentes visuales que renderizan vistas y capturan acciones.
- `<<service>>`: servicios cliente que consumen endpoints REST mediante HTTP.
- `<<store>>`: gestión de estado reactivo compartido.
- `<<view-model>>`: modelos de datos adaptados a las necesidades de presentación.
- `<<DTO>>`: contratos tipados de solicitud y respuesta.

**Frontend Class Diagram actualizado — componentes y servicios principales**

```mermaid
classDiagram
    class IamStore
    class IamService
    class IamGuard
    class IamInterceptor
    class OperationsStore
    class OperationsApiService
    class InventoryStore
    class AlertingStore
    class AnalyticsStore
    class TraceabilityStore
    class PublicPortalStore
    class OperationalMonitoringService
    class LayoutComponent
    class InventoryListComponent
    class InventoryDetailComponent
    class ShipmentsComponent
    class ShipmentDetailComponent
    class DashboardComponent
    class BodegueroDashboardComponent
    class SettingsComponent
    class EventsViewComponent
    class HttpClient
    IamStore --> IamService
    IamGuard --> IamStore
    IamInterceptor ..> HttpClient
    IamService --> HttpClient
    OperationsStore --> OperationsApiService
    OperationsApiService --> HttpClient
    InventoryListComponent ..> InventoryStore
    InventoryDetailComponent ..> OperationsStore
    ShipmentsComponent ..> OperationsStore
    ShipmentDetailComponent ..> OperationsStore
    DashboardComponent ..> OperationsStore
    BodegueroDashboardComponent ..> OperationsStore
    SettingsComponent ..> IamStore
    OperationalMonitoringService ..> OperationsStore
    EventsViewComponent ..> OperationsStore
    LayoutComponent ..> IamStore
    TraceabilityStore --> HttpClient
```

La representación sintetiza los componentes y stores identificados en el repositorio; las dependencias punteadas expresan colaboración funcional, no una transcripción exhaustiva de todos los imports. Se complementa con la siguiente correspondencia entre módulos del cliente y las funciones del producto:

| Módulo | Clases / archivos de referencia | Función |
|---|---|---|
| IAM | `IamStore`, `IamService`, `IamGuard`, `IamInterceptor` | Acceso, registro, sesión, control de navegación y autorización de peticiones. |
| Inventory | `InventoryStore`, `inventory-list.ts`, `inventory-detail.ts`, `inventory-batch-detail.ts` | Inventario, lotes, detalle y registro de merma. |
| Operations | `OperationsStore`, `OperationsApiService`, `shipments.ts`, `shipment-detail.ts`, `suppliers.ts`, `order-history.ts` | Consulta operativa, despachos, recepción y directorio de socios comerciales. |
| Alerting | `AlertingStore`, `alerts-view.ts`, `alert-detail.ts` | Consulta y gestión de alertas e incidencias. |
| Traceability | `TraceabilityStore` | Consulta de certificados estructurados. |
| Analytics | `AnalyticsStore`, `analytics-view.ts` | Indicadores de operación. |
| Public Portal | `PublicPortalStore` | Contratos de datos de prospectos comerciales. |
| Events | `OperationalMonitoringService`, `events-view.ts` | Monitoreo y visualización del historial operativo. |
| Shared (transversal) | `LayoutComponent`, `dashboard.ts`, `bodeguero-dashboard.ts`, `settings.ts`, servicio de traducción | Navegación, paneles por rol, perfil y recursos comunes. |

## 4.8. Database Design

### 4.8.1. Database Diagrams

La versión final utiliza PostgreSQL con Spring Data JPA y migraciones Flyway. El modelo físico combina tablas relacionales específicas para las cuentas y recuperación de credenciales con una tabla de recursos que conserva la representación JSON de los agregados operativos. Esta decisión facilita la compatibilidad con el frontend y los contratos de la etapa anterior sin confundir el modelo lógico DDD con un esquema físico completamente normalizado.

**Modelo conceptual inicial (AV1)**

![Database diagram](../assets/Refrio-DB.png)

El diagrama anterior conserva el diseño conceptual inicial del dominio. Las entidades y relaciones de ese diseño no equivalen a tablas y claves foráneas ya creadas en PostgreSQL. El esquema efectivo se determina a partir de las migraciones de la versión TB2.

**Modelo físico implementado (TB2)**

```mermaid
erDiagram
    APP_USERS ||--o{ PASSWORD_RESET_TOKENS : user_id
    APP_USERS {
        BIGINT id PK
        VARCHAR username UK
        VARCHAR email UK
        VARCHAR password_hash
        VARCHAR first_name
        VARCHAR last_name
        VARCHAR role
        VARCHAR subscription_plan
        VARCHAR sede
        TIMESTAMPTZ created_at
    }
    PASSWORD_RESET_TOKENS {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR token_hash UK
        TIMESTAMPTZ expires_at
        TIMESTAMPTZ used_at
        TIMESTAMPTZ created_at
    }
    RESOURCE_RECORDS {
        BIGINT id PK
        VARCHAR resource
        VARCHAR external_id
        TEXT payload
        TIMESTAMPTZ created_at
        BIGINT version
    }
    OPERATION_MUTEX {
        INTEGER id PK
    }
```

| Tabla | Propósito | Restricciones físicas |
|---|---|---|
| `app_users` | Credenciales y atributos de identidad, rol, plan y sede. | PK `id`; unicidad de `username` y `email`; campos obligatorios. |
| `password_reset_tokens` | Persistencia de hashes de tokens temporales de recuperación, vencimiento y uso. | PK `id`; FK `user_id` a `app_users(id)` con `ON DELETE CASCADE`; `token_hash` único; índice por usuario. |
| `resource_records` | Persistencia documental de recursos de los contextos operativos. | PK `id`; `UNIQUE(resource, external_id)`; `payload` de tipo TEXT serializado en JSON; versión para bloqueo optimista. |
| `operation_mutex` | Serialización de operaciones transaccionales críticas sobre stock y despacho. | PK `id`; `CHECK(id = 1)`; fila de control inicial con ID 1. |

**Modelo lógico de los ocho Bounded Contexts**

| Bounded Context | Recurso o estructura efectiva | Referencia lógica |
|---|---|---|
| IAM | `app_users`, `password_reset_tokens` | Relación física por `user_id`. |
| Inventory | `resource_records`: inventory, bodeguero-inventory, batches, losses, telemetry | `batches.productId` → identificador de producto. |
| Operations | `resource_records`: shipments, clients, suppliers | `shipment.clientId` → cliente; `shipment.recipientId` → usuario; `allocations.batchId` → lote. |
| Alerting | `resource_records`: alerts, incidents | Identificador de la alerta o incidente asociado. |
| Traceability | `resource_records`: certificates | `certificate.shipmentId` → despacho. |
| Analytics | Proyecciones de inventario, despachos y mermas | Métricas calculadas desde recursos; sin tabla física mutable de reportes. |
| Public Portal | `resource_records`: leads | Identificador del prospecto. |
| Events | `resource_records`: events | `aggregateId` identifica el objeto auditado según el contexto. |

Las referencias internas de `payload` representan relaciones lógicas validadas en la aplicación; no se dibujan como claves foráneas SQL físicas. El modelo de recursos utiliza `@Version` para control optimista y un mutex transaccional para serializar las operaciones críticas de inventario y FEFO.

**Vistas de lectura SQL**

La migración V2 crea índices por atributos JSON y vistas de lectura sobre los registros existentes, sin duplicar el almacenamiento ni introducir tablas por agregado:

| Vista | Proyección |
|---|---|
| `bc_inventory_products` | Productos y alcance de inventario. |
| `bc_inventory_batches` | Lotes y producto asociado. |
| `bc_operations_shipments` | Despachos y receptor. |
| `bc_alerting_incidents` | Incidentes registrados. |
| `bc_traceability_certificates` | Certificados y despacho asociado. |
| `bc_publicportal_leads` | Prospectos comerciales. |
| `bc_events_operational_events` | Eventos y agregado relacionado. |
| `bc_analytics_snapshot` | Conteo de productos, despachos y mermas. |

**Control de versiones del esquema**

| Migración | Cambios |
|---|---|
| [V1__initial.sql](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/blob/e0e3c9eadc70d27922ccc5b26cd163ecd3622c2d/src/main/resources/db/migration/V1__initial.sql) | Creación de `app_users`, `resource_records`, `operation_mutex`, restricciones e índice inicial. |
| [V2__resource_json_indexes.sql](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/blob/e0e3c9eadc70d27922ccc5b26cd163ecd3622c2d/src/main/resources/db/migration/V2__resource_json_indexes.sql) | Cinco índices de expresión sobre JSON y ocho vistas SQL de lectura. |
| [V3__password_reset_tokens.sql](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/blob/e0e3c9eadc70d27922ccc5b26cd163ecd3622c2d/src/main/resources/db/migration/V3__password_reset_tokens.sql) | Tabla de tokens, FK a usuarios, unicidad del hash e índice de búsqueda. |

La evidencia de migración y arranque con PostgreSQL forma parte del workflow [Refrio API quality gates #45898129506](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/actions/runs/45898129506). La normalización futura mediante tablas independientes por agregado se considera una oportunidad de evolución y no se atribuye a la release actual.

Fuente complementaria: [PHYSICAL_DATA_MODEL.md](https://github.com/upc-pre-202620-1asi0729-7747-refrio/refrio-backend/blob/e0e3c9eadc70d27922ccc5b26cd163ecd3622c2d/docs/PHYSICAL_DATA_MODEL.md).
