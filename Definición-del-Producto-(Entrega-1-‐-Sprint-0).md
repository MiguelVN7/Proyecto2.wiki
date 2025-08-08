# 1. Sección 1 - Generalidades del Proyecto
## 1.1. Descripción del Problema y su Solución Software
**El Reto:** En muchas ciudades alrededor del mundo se sufre un problema relacionado con la incorrecta gestión de los residuos sólidos, lo cual genera varias afectaciones de carácter ambiental, de salud pública y de deterioro del espacio urbano. A pesar de haber entidades encargadas de esta tarea, en muchas ciudades y países, esto no es suficiente, debido a falta de recursos, o de educación de los ciudadanos, entre otras razones. A partir de esto, Globant identificó una necesidad en la falta de mecanismos efectivos de reporte y clasificación en tiempo real, los cuales puedan ser usados por las personas para informar sobre la presencia de residuos en algún lugar; al igual que la ausencia de incentivos que busquen incrementar la participación activa de los ciudadanos en la solución de este problema.

**La Solución:** Como respuesta a esta necesidad Globant propone el desarrollo de una aplicación móvil gamificada para Android que permita a los usuarios reportar la presencia de residuos a través de fotografías (geolocalizadas). Mediante el uso de inteligencia artificial y reconocimiento de imágenes, el sistema clasificará automáticamente los desechos en tres categorías: aprovechables, orgánicos y no aprovechables. Cada reporte será almacenado junto con su ubicación y prioridad, y se notificará a un tercero (empresa) que será el encargado de su recolección.

La aplicación integrará elementos de gamificación para incentivar la participación ciudadana, otorgando puntos, logros y reconocimiento a quienes realicen reportes válidos y contribuyan a la limpieza de su comunidad. Con ello, se busca crear un canal de comunicación directo, rápido y eficiente entre ciudadanos y gestores de residuos, promoviendo así un entorno más limpio y sostenible.

## 1.2. Personas y sus Roles en el Proyecto
* **Juan Esteban Zuluaga:** [jezuluagaq@eafit.edu.co](mailto:jezuluagaq@eafit.edu.co) - Tester
* **Juan Ignacio Lotero:** [jiloterof@eafit.edu.co](mailto:jiloterof@eafit.edu.co) - Frontend Developer
* **Miguel Villegas Nicholls:** [mjvillegan@eafit.edu.co](mailto:mjvillegan@eafit.edu.co) - Backend Developer

## 1.3. Público Objetivo y Contexto
La aplicación está diseñada para ser utilizada por dos tipos principales de usuarios:

**1.3.1. Ciudadanos reportantes**

Son personas que transitan o residen en áreas urbanas o rurales y que, durante sus actividades diarias, detectan residuos mal dispuestos en el espacio público. Pueden ser estudiantes, trabajadores, comerciantes, turistas o cualquier miembro de la comunidad con acceso a un dispositivo móvil Android; sin embargo, se buscará que el público objetivo sean niños o adolescentes estudiantes. Estos interactúan con la aplicación para tomar fotografías, enviar reportes con ubicación georreferenciada y obtener recompensas mediante el sistema de gamificación.

**1.3.2. Empresas o entidades gestoras de residuos**

Son organizaciones públicas o privadas responsables de la recolección, transporte y disposición final de residuos. Reciben los reportes generados por los ciudadanos, visualizan la ubicación y el tipo de residuo clasificado por la IA, y actualizan el estado de la recolección en el sistema. Pueden operar en áreas específicas, como barrios, municipios o regiones completas, dependiendo de su cobertura.

**1.3.3. Sistemas de software y hardware involucrados**
* **Dispositivo móvil Android:** utilizado por los ciudadanos para capturar fotografías, obtener coordenadas GPS, visualizar su historial de reportes y consultar el ranking de usuarios.

* **Servidor backend y base de datos:** sistema en la nube encargado de almacenar la información de los reportes, procesar la clasificación de residuos mediante IA, gestionar usuarios y asignar incidencias a las empresas.

* **Modelo de inteligencia artificial:** componente de software que analiza las imágenes capturadas y determina la categoría del residuo (aprovechable, orgánico, no aprovechable).

* **Plataforma web o aplicación para empresas:** interfaz para que las entidades gestoras consulten y gestionen los reportes recibidos.

* **Servicios de geolocalización y mapas:** APIs que permiten registrar y mostrar la ubicación exacta de cada reporte.

* **Sistema de notificaciones push:** herramienta para alertar a las empresas sobre nuevos reportes y a los ciudadanos sobre el estado de sus incidencias.

**1.3.4. Diagrama de Contexto**
```mermaid
flowchart LR
  %% Diagrama de Contexto - Gestión de Residuos (Nivel 0)

  classDef actor fill:#f6f8fa,stroke:#57606a,color:#24292f;
  classDef system fill:#e6fffb,stroke:#0b7285,color:#0b7285;
  classDef service fill:#fff3bf,stroke:#e67700,color:#7f4f00;
  classDef datastore fill:#f0ebff,stroke:#5f3dc4,color:#3b2f8f;

  %% Actores externos
  C[(Ciudadano - App Android)]:::actor
  E[(Empresa Gestora - Web/App)]:::actor

  %% Sistema principal
  S[[App de Gestion de Residuos]]:::system

  %% Servicios externos
  G[(Servicios de Geolocalizacion y Mapas - API)]:::service
  IA[(Microservicio IA - Clasificacion de Imagenes)]:::service
  N[(Servicio de Notificaciones Push - FCM u otro)]:::service
  ST[(Almacenamiento de Imagenes - Cloud Storage/S3)]:::datastore

  %% Flujos principales
  C -- "Foto + Metadatos (GPS, timestamp)" --> S
  S -- "Resultado de clasificacion + Confirmacion de ticket" --> C
  C <-- "Estado del reporte" --> S

  E <-- "Nuevos reportes" --> S
  E -- "Actualizacion de estado + Evidencia de cierre" --> S

  %% Integraciones del sistema
  S -- "Reverse geocoding, mapas" --> G
  S -- "Clasificar imagen" --> IA
  S -- "Subir/leer imagenes" --> ST
  S -- "Envio de notificaciones" --> N

  %% Notificaciones
  N -- "Push: nuevo reporte/actualizacion" --> C
  N -- "Push: asignaciones/avisos" --> E
```


## 1.4. Descripción del Proceso de Interacción.
**Usuarios Internos (Bancolombia)**
* **Administrador del Marketplace:** Interactúa principalmente con el Panel de Administración para supervisar la salud y el valor del ecosistema. Su rol es estratégico: utiliza los dashboards para analizar métricas de uso, gestiona todo el ciclo de vida de las APIs (desde su publicación y versionado hasta su retiro) y configura los productos y planes de monetización, asegurando que el marketplace cumpla los objetivos de negocio.

* **Desarrollador de APIs (Backend):** Es el constructor técnico que interactúa con las herramientas de despliegue de la plataforma. Su proceso consiste en desarrollar la lógica de la API, empaquetarla junto a su especificación OpenAPI, y desplegarla como un proxy en el API Gateway. Desde allí, asocia las políticas de seguridad básicas y realiza pruebas técnicas para asegurar su correcto funcionamiento antes de que sea publicada. También realiza pruebas técnicas automáticas (CI/CD) para asegurar cumplimiento con estándares BIAN, seguridad y calidad antes de publicar la API en producción.

* **Especialista en Seguridad:** Opera como el guardián de la plataforma a través del Panel de Administración. De forma proactiva, configura políticas de seguridad transversales como los estándares FAPI/OAuth 2.0 y defensas contra amenazas. De forma reactiva, audita los registros de actividad para detectar y analizar cualquier comportamiento anómalo o posible incidente, garantizando la integridad del sistema.

**Usuarios Externos y Consumidores Internos**
* **Líder de Producto / Gerente de Alianzas (Externo):**
Este usuario, de perfil de negocio, interactúa exclusivamente con la parte pública del Portal de Desarrolladores. Su interacción se limita a explorar el catálogo de APIs para entender su valor funcional y estratégico y analizar los modelos de precios. Su objetivo es evaluar la viabilidad de una alianza con Bancolombia antes de involucrar a su equipo técnico.

* **Desarrollador Externo (de Fintechs o Socios):**
Es el consumidor técnico principal y su interacción se centra por completo en el Portal de Desarrolladores. Su flujo es un ciclo práctico: descubre una API en el catálogo, lee su documentación, se registra para obtener las credenciales (API keys), la prueba en el ambiente sandbox para entender su comportamiento y, finalmente, la integra en el código de su propia aplicación para consumir los servicios del banco.

* **Desarrollador Interno (Consumidor):**
Este desarrollador de Bancolombia actúa como un consumidor dentro del propio banco, usando APIs creadas por otra áreas. Interactúa con el Portal de Desarrolladores autenticándose con sus credenciales internas (SSO) para descubrir y reutilizar APIs construidas por otras áreas. Su proceso de obtener credenciales, probar e integrar es similar al de un desarrollador externo, pero con el objetivo de acelerar el desarrollo interno y evitar la duplicación de esfuerzos.

## 1.5. Glosario de Términos
**API (Application Programming Interface - Interfaz de Programación de Aplicaciones):**
Es un contrato digital que define cómo dos sistemas de software pueden comunicarse entre sí. En este proyecto, es el "puente" seguro que permite a las aplicaciones de terceros (fintechs) utilizar las funcionalidades y datos de Bancolombia.

**API Gateway (Pasarela de APIs):**
Componente tecnológico central que actúa como el único punto de entrada para todas las solicitudes a las APIs. Funciona como un "policía de tránsito y seguridad" que gestiona el tráfico, aplica políticas de seguridad, dirige las solicitudes a los sistemas internos correctos y registra la actividad.

**API Marketplace (Mercado de APIs):**
Plataforma o "centro comercial digital" donde una organización, en este caso Bancolombia, centraliza, gestiona, expone y potencialmente monetiza su catálogo de APIs. Sirve tanto para consumidores externos (socios, fintechs) como internos (otras áreas del banco).

**BIAN (Banking Industry Architecture Network):**
Un marco de referencia (no es un software) que proporciona un "mapa" o "plano" estandarizado para la arquitectura de la industria bancaria. Descompone al banco en "Dominios de Servicio" (ej. Pagos, Gestión de Clientes), lo que permite diseñar APIs consistentes y estandarizadas.

**Ciclo de Vida de la API (API Lifecycle):**
El proceso completo de gestión de una API, que incluye las fases de diseño, desarrollo, pruebas, publicación, mantenimiento, versionado y, finalmente, su retiro (obsolescencia).

**Core Bancario:**
Se refiere a los sistemas informáticos centrales y a menudo heredados (legacy) que procesan las operaciones diarias de un banco, como transacciones, saldos de cuentas y gestión de clientes. Las APIs actúan como una capa moderna para interactuar con estos sistemas.

**Developer Experience (DevEx - Experiencia del Desarrollador):**
Métrica que califica cuán fácil, agradable y eficiente es para un desarrollador (interno o externo) encontrar, entender, probar e integrar las APIs ofrecidas en el marketplace. Una buena DevEx es crucial para la adopción de la plataforma.

**FAPI (Financial-grade API):**
Un perfil de seguridad avanzado y más estricto que se construye sobre OAuth 2.0. Está diseñado específicamente para proteger transacciones de alto riesgo, como las que ocurren en el ecosistema de Open Banking, previniendo el robo o mal uso de credenciales.

**Monetización de APIs:**
La estrategia de negocio para generar ingresos directamente desde las APIs. Los modelos comunes incluyen el pago por uso (por cada llamada a la API), suscripciones mensuales con un límite de llamadas, o planes por niveles con diferentes capacidades.

**OAuth 2.0:**
El estándar de la industria para la autorización delegada. Permite que una aplicación de terceros obtenga un acceso limitado a los recursos de un usuario (ej. su información de cuenta) en su nombre, sin que el usuario tenga que compartir su contraseña directamente con la aplicación.

**Open Banking (Banca Abierta):**
Un modelo de negocio y práctica regulatoria que exige a los bancos compartir de forma segura los datos financieros de sus clientes con terceros autorizados a través de APIs, siempre con el consentimiento explícito del cliente. Su objetivo es fomentar la competencia y la innovación.

**OpenAPI Specification:**
Un estándar técnico, legible por máquinas y personas, para describir y documentar APIs de tipo RESTful. Funciona como el "manual de instrucciones" o "contrato" de una API, detallando sus endpoints, métodos, parámetros y estructuras de datos.

**Portal de Desarrolladores (Developer Portal):**
El "escaparate" o la "vitrina" pública del Marketplace de APIs. Es el sitio web al que acceden los desarrolladores para descubrir el catálogo de APIs, leer la documentación técnica, registrarse, obtener credenciales de seguridad y probar las APIs en el Sandbox.

**REST (Representational State Transfer):**
Un estilo de arquitectura de software utilizado para diseñar aplicaciones en red. Las APIs RESTful son el estándar de facto para la comunicación web debido a su simplicidad, escalabilidad y uso de protocolos estándar como HTTP.

**Sandbox (Entorno de Pruebas):**
Una "caja de arena" o un ambiente de pruebas seguro y aislado que replica el comportamiento de las APIs de producción. Permite a los desarrolladores experimentar e integrar las APIs sin afectar datos reales ni sistemas productivos.

**Token:**
Una "credencial digital" temporal y segura que una aplicación recibe después de un proceso de autenticación exitoso. La aplicación presenta este token en cada llamada a la API para demostrar que tiene permiso para acceder al recurso solicitado.

**CI/CD (Integración y Entrega Continua):**
Metodología automatizada para integrar, validar y desplegar cambios de software rápidamente.

**API Proxy:**
Componente que actúa como intermediario entre el API Gateway y los sistemas backend, encapsulando lógica técnica y simplificando la exposición de servicios.

**JSON Web Token (JWT):**
Formato estandarizado de tokens de seguridad utilizado frecuentemente en OAuth 2.0 y FAPI.

# 2. Sección 2 - Determinación de Necesidades
## 2.1. Requisitos Funcionales

**RF01** ->	Registro de usuarios desarrolladores ->	Permitir que los usuarios externos se registren en el portal de desarrolladores.

**RF02** -> Autenticación segura -> Proveer un mecanismo de auntenticación basado en OAuth 2.0 para acceso a las APis.

**RF03** -> Consulta de catálogo de un Api -> Mostrar a los usuarios un catálogo con todas las Apis disponibles.

**RF04** -> Solicitud de credenciales Api -> Los usuarios podrán solicitar un Api Key desde el portal.

**RF05** -> Vista detallada de una Api -> Permitir ver detalles técnicos (métodos, parámetros, documentación) de cada Api

**RF06** -> Ambiente de pruebas (Sandbox) -> Proveer un entorno para que los desarrolladores prueben las Apis antes de usarlas en producción.

**RF07** -> Panel administrativo -> Panel exclusivo para gestores del Marketplace para publicar Apis, monitorear uso y administrar los usuarios.

**RF08** -> Gestión del ciclo de vida de Apis -> Funcionabilidad para activar, desactivar, versionar o eliminar Apis desde el panel de administración.

**RF09** -> Mostrar uso de Apis -> Mostrar métricas de consumo, errores, tiempo de respuesta, etc.

## 2.2. Exploración de Antecedentes
**1.** APIDog : https://apidog.com/apihub/
<img width="650" height="500" alt="image" src="https://github.com/user-attachments/assets/4250bf41-c9e9-4f51-819a-52198f7267a9" />


**-Descripción:** Plataforma que permite descubrir APIs públicas, probarlas directamente y acceder a una comunidad activa.
Pantalla:

**-Diferencias:** APIDog se enfoca en pruebas directas de APIs en su plataforma, con un entorno tipo "Postman en línea", ideal para exploración rápida. Nuestra plataforma se enfocará más en la interacción entre proveedor y consumidor, agregando elementos sociales y soporte personalizado.

**2.** RapidAPI : https://rapidapi.com/hub
<img width="650" height="500" alt="image" src="https://github.com/user-attachments/assets/adbf704b-bb1c-4300-89f5-3a0ebd25c139" />


**-Descripción:** Marketplace de APIs más grande del mundo. Permite buscar, suscribirse, y consumir APIs con un sistema de pagos integrado.
Pantalla:

**-Diferencias:** Aunque es muy completo, RapidAPI está más orientado a empresas o desarrolladores avanzados. Nuestra solución estará más enfocada en desarrolladores locales o principiantes, con una experiencia más guiada y sencilla.

**3.** BBVA API Market : https://www.bbvaapimarket.com/es/banking-apis/

**-Descripción:** Plataforma que expone las APIs del banco BBVA para facilitar la integración de servicios financieros (pagos, cuentas, etc.).
Pantalla:

**-Diferencias:** Es una plataforma de APIs de un único proveedor (BBVA), enfocada en servicios financieros. Nuestra plataforma será un marketplace abierto donde cualquier desarrollador o empresa podrá ofrecer y consumir APIs de cualquier tipo (educativas, salud, clima, etc.).

# 3. Sección 3 - User Story Mapping y Backlog de la Solución
## 3.1. Story Mapping
## 3.2. Backlog 

**Épica 1:** Gesatión de Usuarios

**1.** Como usuario, quiero registrarme en la plataforma para acceder a sus funciones.
**2.** Como usuario, quiero iniciar sesión para acceder a mi perfil.
**3.** Como usuario, quiero recuperara mi contraseña para no perder mi acceso.
**4.** Como usuario, quiero editarmi perfil para mantener mi información actualizada.

**Épica 2:** Exploración de APIs

**5.** Como consumidor, quiero ver un catálogo de APIs para elegir la que necesito.
**6.** Como consumidor, quiero filtrar APIs por categoría para encontrar más rápido.
**7.** Como consumidor, quiero buscar APIs por palabra clave.
**8.** Como consumidor, quiero ver los detalles técnicos de una API antes de consumirla.

**Épica 3:** Consumo de APIs

**9.** Como consumidor, quiero solicitar credenciales (API Key) para usar una API.
**10.** Como consumidor, quiero probar la API en un sandbox antes de integrarla.
**11.** Como consumidor, quiero suscribirme a un plan de consumo.
**12.** Como consumidor, quiero ver el historial de llamadas a la API que realicé.

**Épica 4:** Publicación de APIs

**13.** Como proveedor, quiero registrar una nueva API.
**14.** Como proveedor, quiero subir la documentación técnica (OpenAPI).
**15.** Como proveedor,quiero definir los planes de uso de mi API.
**16.** Como proveedor, quiero editar o eliminar una API publicada.

**Épica 5:** Administración de Marketplace 

**17.** Como administrador, quiero aprobar APIs antes de su publicación.
**18.** Como administrador, quiero suspender APIs que incumplan políticas.
**19.** Como administrador, quiero ver estadísticas globales de uso.
**20.** Como administrador, quiero gestionar usuarios y roles.

## 3.3. Sprint 1 Planning

**HU1: Registro de usuarios** ->
**Descripción:** Como usuario, quiero registrarme en la plataforma para acceder a sus funciones.

**Tareas:**
1. Diseñar interfaz de registro (frontend).
2. Implementar formulario con validaciones (campos requeridos, formato de email, contraseñas seguras).
3. Crear endpoint de registro (backend) con encriptación de contraseña.
4. Guardar datos en base de datos (MySQL/PostgreSQL).
5. Pruebas de flujo de registro (manuales y unitarias).

**Criterios de aceptación:**
 - El usuario puede registrarse con email y contraseña válidos.
 - El sistema valida formato de email y longitud mínima de contraseña (8 caracteres).
 - Se muestra mensaje de confirmación tras registro exitoso.

**Estimación de esfuerzo:** 8 horas.

**Responsable:** Juan Ignacio Lotero (Frontend) + Miguel Villegas Nicholls (Backend).

**HU2: Inicio de sesión** -> 
**Descripción:** Como usuario, quiero iniciar sesión para acceder a mi perfil.

**Tareas:**
1. Diseñar interfaz de login (frontend).
2. Implementar formulario con validaciones.
3. Crear endpoint de autenticación (backend) con verificación de credenciales.
4. Generar token JWT en caso de login exitoso.
5. Pruebas del flujo de inicio de sesión.

**Criterios de aceptación:**
 - El usuario puede iniciar sesión con credenciales válidas.
 - Si las credenciales son inválidas, se muestra mensaje de error.
 - El sistema mantiene la sesión activa hasta cerrar sesión.

**Estimación de esfuerzo:** 6 horas.

**Responsable:** Juan Ignacio Lotero (Frontend) + Miguel Villegas Nicholls (Backend).

**HU5: Ver catálogo de APIs ->  
**Descripción:** Como consumidor, quiero ver un catálogo de APIs para elegir la que necesito.

**Tareas:**
1. Diseñar interfaz de catálogo (lista o tarjetas).
2. Conectar con backend para obtener listado de APIs desde base de datos.
3. Mostrar nombre, categoría y breve descripción.
4. Asegurar diseño responsive.

**Criterios de aceptación:**
 - El catálogo muestra todas las APIs registradas.
 - Cada API en el catálogo incluye nombre, categoría y descripción corta.

**Estimación de esfuerzo:** 6 horas.

**Responsable:** Juan Ignacio Lotero (Frontend) + Miguel Villegas Nicholls (Backend para endpoint).

**HU6: Filtrar APIs por categoría** -> 
**Descripción:** Como consumidor, quiero filtrar APIs por categoría para encontrar más rápido la que necesito.

**Tareas:**
1. Diseñar filtro desplegable por categorías en el catálogo.
2. Implementar lógica en frontend para aplicar filtro.
3. Crear/ajustar endpoint en backend que permita filtrar APIs por categoría.
4. Pruebas de filtrado con diferentes categorías.

**Criterios de aceptación:**
 - El usuario puede seleccionar una categoría y el catálogo solo muestra APIs de esa categoría.
 - Si no hay APIs en la categoría seleccionada, se muestra mensaje “No se encontraron resultados”.

**Estimación de esfuerzo:** 4 horas.

**Responsable:** Juan Ignacio Lotero (Frontend) + Miguel Villegas Nicholls (Backend).

**HU8: Ver detalles técnicos de una API** -> 
**Descripción:** Como consumidor, quiero ver los detalles técnicos de una API antes de consumirla.

**Tareas:**
1. Diseñar página de detalle de API.
2. Mostrar descripción completa, endpoints, parámetros y ejemplos de respuesta.
3. Conectar con backend para obtener información completa de la API.
4. Asegurar diseño responsive y legible.

**Criterios de aceptación:**
 - El detalle muestra toda la información de la API, incluyendo endpoints y ejemplos.
 - El usuario accede a la página de detalle desde el catálogo.

**Estimación de esfuerzo:** 5 horas.

**Responsable:** Juan Ignacio Lotero (Frontend) + Miguel Villegas Nicholls (Backend).


# 4. Sección 4 - Diseño de la Arquitectura
## 4.1. Alcance
## 4.2. Dimensiones del Sistema y Requisitos No Funcionales
## 4.3. Modelado del Dominio
## 4.4. Descripción de los Componentes
## 4.5. Diagrama de Componentes del Sistema

# 5. Sección 5 - Diseño de las Interfaces
## 5.1. Prototipo
## 5.2. Prueba de Prototipo
