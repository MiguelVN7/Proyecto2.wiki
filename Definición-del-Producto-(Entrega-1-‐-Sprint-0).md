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

  %% Estilos
  classDef actor fill:#f6f8fa,stroke:#57606a,color:#24292f;
  classDef system fill:#e6fffb,stroke:#0b7285,color:#0b7285;
  classDef service fill:#fff3bf,stroke:#e67700,color:#7f4f00;
  classDef datastore fill:#f0ebff,stroke:#5f3dc4,color:#3b2f8f;

  %% Actores externos
  C[(Ciudadano - App Android)]:::actor
  E[(Empresa Gestora - Web/App)]:::actor

  %% Sistema principal
  S[[App de Gestión de Residuos]]:::system

  %% Servicios externos
  G[(Servicios de Geolocalización y Mapas - API)]:::service
  IA[(Microservicio IA - Clasificación de Imágenes)]:::service
  N[(Notificaciones Push - FCM)]:::service
  ST[(Almacenamiento de Imágenes - Cloud Storage/S3)]:::datastore

  %% Flujos principales
  C -- "Foto + Metadatos (GPS, timestamp)" --> S
  S -- "Resultado de clasificación + Confirmación de ticket" --> C
  C <-- "Estado del reporte" --> S

  E <-- "Nuevos reportes" --> S
  E -- "Actualización de estado + Evidencia de cierre" --> S

  %% Integraciones del sistema
  S -- "Reverse geocoding, mapas" --> G
  S -- "Clasificar imagen" --> IA
  S -- "Subir/leer imágenes" --> ST
  S -- "Envío de notificaciones" --> N

  %% Notificaciones
  N -- "Avisos y actualizaciones" --> C
  N -- "Asignaciones y avisos" --> E

```


## 1.4. Descripción del Proceso de Interacción.
La aplicación contempla dos tipos principales de usuarios: Ciudadanos y Empresas Gestoras de Residuos. Cada uno interactúa con el sistema de manera distinta, cumpliendo un rol complementario en el flujo de gestión de incidencias.

### 1.4.1. Interacción del Ciudadano
* **Inicio de sesión/registro:** El usuario accede a la aplicación móvil Android mediante sus credenciales (correo y contraseña) o registro inicial.

* **Reporte de residuos:** El ciudadano, al detectar basura en un espacio público, abre la aplicación y utiliza la cámara integrada para capturar una fotografía del residuo. La aplicación obtiene automáticamente las coordenadas GPS y la fecha/hora de la captura.

* **Clasificación automática:** La imagen es procesada por el microservicio de IA, que determina si el residuo es aprovechable, orgánico o no aprovechable. El sistema asigna un nivel de prioridad según criterios predefinidos (tipo de residuo, tamaño estimado, ubicación, número de reportes cercanos, etc.).

* **Confirmación del reporte:** El ciudadano visualiza un resumen con la categoría y prioridad asignada. Si confirma, el reporte se envía al backend y queda registrado en la base de datos.

* **Seguimiento y notificaciones:** El ciudadano puede consultar el estado de sus reportes (abierto, asignado, en curso, recogido). Recibe notificaciones push sobre cambios en el estado de la incidencia.

* **Gamificación y recompensas:** Al cerrarse un reporte como válido, el ciudadano obtiene puntos, insignias o logros visibles en su perfil y en el ranking local.

### 1.4.2. Interacción de la Empresa Gestora de Residuos
* **Acceso al sistema:** El personal autorizado de la empresa ingresa mediante la aplicación web o versión móvil para empresas.

* **Recepción de reportes:** El sistema muestra una lista y/o mapa con las incidencias abiertas, incluyendo foto, ubicación, categoría de residuo y prioridad. La empresa puede filtrar por zona geográfica o tipo de residuo.

* **Asignación y planificación:** El responsable selecciona reportes y los asigna a cuadrillas o vehículos para su recolección. Esta asignación puede ser manual o automática según reglas predefinidas.

* **Actualización de estado:** Una vez realizada la recolección, la empresa sube una fotografía del lugar limpio como evidencia. Cambia el estado del reporte a “recogido” o “cerrado”.

* **Notificación automática:** El ciudadano que realizó el reporte recibe una notificación push con el estado final y, en caso de validarse como correcto, la asignación de puntos correspondiente.

### 1.4.3. Flujo general
Ciudadano reporta → Sistema procesa → Empresa recibe y actúa → Sistema notifica → Ciudadano confirma cierre.

Este ciclo se repite, generando un historial que sirve para métricas, estadísticas de limpieza y análisis de zonas críticas.

## 1.5. Glosario de Términos
**API (Interfaz de Programación de Aplicaciones):**
Conjunto de definiciones y protocolos que permite la comunicación e intercambio de datos entre diferentes sistemas o servicios.

**Aplicación móvil gamificada:**
Aplicación para dispositivos móviles que incorpora elementos de juego (puntos, niveles, insignias) con el fin de motivar y aumentar la participación de los usuarios en actividades específicas.

**Aprovechables:**
Residuos que pueden ser reciclados o reutilizados, como plásticos, vidrio, metales, papel o cartón.

**Base de datos en la nube:**
Repositorio digital alojado en servidores remotos que permite almacenar, organizar y recuperar información a través de internet, sin necesidad de infraestructura local.

**Backend:**
Parte de la aplicación que se ejecuta en el servidor y gestiona el procesamiento de datos, almacenamiento, lógica de negocio y comunicación con la base de datos y servicios externos.

**Clasificación automática:**
Proceso mediante el cual un sistema de inteligencia artificial analiza una imagen para determinar la categoría del residuo representado.

**Cobertura geográfica:**
Área delimitada (barrios, municipios o regiones) en la cual una empresa o entidad ofrece su servicio de recolección de residuos.

**Coordenadas GPS:**
Valores numéricos que indican la latitud y longitud de una ubicación geográfica obtenida mediante el Sistema de Posicionamiento Global (GPS).

**Credenciales de usuario:**
Conjunto de datos (correo electrónico, contraseña u otros métodos de autenticación) utilizados para verificar la identidad del usuario en el sistema.

**Empresa Gestora de Residuos:**
Organización pública o privada encargada de la recolección, transporte, tratamiento y disposición final de los residuos.

**Flujo de trabajo:**
Secuencia de pasos o tareas que sigue un proceso, desde que se inicia hasta que se completa. En este caso, el ciclo desde que un ciudadano reporta un residuo hasta que la empresa lo recoge.

**Frontend:**
Parte visible e interactiva de una aplicación con la que el usuario final interactúa directamente.

**Gamificación:**
Estrategia que aplica mecánicas y dinámicas de juego en contextos no lúdicos para motivar la participación y mejorar la experiencia del usuario.

**Georreferenciación:**
Proceso de asociar información (en este caso, un reporte de residuo) con coordenadas geográficas para ubicarlo en un mapa.

**Historial de reportes:**
Registro de las incidencias enviadas por un usuario, incluyendo fechas, ubicaciones, estados y recompensas obtenidas.

**Incidencia:**
Reporte generado por un ciudadano que contiene la fotografía de un residuo, su ubicación georreferenciada, clasificación y prioridad para su recolección.

**Inteligencia Artificial (IA):**
Tecnología que permite a las computadoras realizar tareas que normalmente requieren inteligencia humana, como el reconocimiento de imágenes.

**Microservicio de IA:**
Servicio independiente que recibe datos (en este caso, imágenes de residuos), los procesa mediante un modelo entrenado y devuelve un resultado (categoría del residuo y nivel de confianza).

**Modelo entrenado:**
Algoritmo de inteligencia artificial que ha sido ajustado previamente con datos de ejemplo para reconocer patrones y tomar decisiones, como clasificar imágenes de residuos.

**No aprovechables:**
Residuos que no pueden ser reciclados ni reutilizados y deben ser dispuestos en rellenos sanitarios, como papel higiénico usado, colillas de cigarrillo, servilletas sucias o empaques contaminados.

**Notificaciones Push:**
Mensajes enviados por la aplicación a los dispositivos móviles de los usuarios para informar sobre eventos relevantes, incluso si la app no está abierta.

**Optimización de rutas:**
Proceso de cálculo para determinar el orden y trayecto más eficiente para que una empresa recoja los residuos reportados.

**Orgánicos:**
Residuos biodegradables de origen vegetal o animal, como restos de comida, cáscaras, hojas y poda.

**Panel de control:**
Interfaz que concentra datos, métricas y opciones de gestión para administradores o empresas gestoras.

**Prioridad:**
Nivel de urgencia asignado a un reporte según criterios como el tipo de residuo, su tamaño estimado, la ubicación o la cantidad de reportes cercanos.

**Reporte:**
Acción de registrar en el sistema la existencia de un residuo, incluyendo su foto, ubicación, categoría y cualquier otra información asociada.

**Servicios de geolocalización y mapas:**
APIs que permiten obtener, procesar y mostrar en un mapa la ubicación de un reporte.

**Sistema de autenticación:**
Mecanismo que verifica la identidad de un usuario antes de permitirle el acceso al sistema.

**Sistema de Gestión de Residuos (SIGRU):**
Conjunto de herramientas de software y hardware que integran la aplicación móvil, el backend, la inteligencia artificial y los servicios externos para gestionar el flujo de reportes y recolecciones.

# 2. Sección 2 - Determinación de Necesidades
## 2.1. Requisitos Funcionales

**RF-01. Registro y autenticación de usuarios**

El sistema deberá permitir el registro y autenticación de usuarios (ciudadanos y empresas gestoras) mediante correo electrónico y contraseña, validando la unicidad del correo y aplicando cifrado seguro de contraseñas antes de su almacenamiento.

**RF-02. Captura de fotografía de residuo**

El sistema deberá permitir al usuario ciudadano capturar, desde la aplicación móvil, una fotografía del residuo utilizando la cámara del dispositivo, asegurando una resolución mínima de 800x600 píxeles.

**RF-03. Obtención automática de ubicación**

El sistema deberá obtener automáticamente las coordenadas GPS (latitud y longitud) del lugar donde se toma la fotografía, con una precisión mínima de ±10 metros, y asociarlas al reporte.

**RF-04. Clasificación automática de residuos mediante IA**

El sistema deberá procesar cada fotografía enviada por el ciudadano mediante un modelo de inteligencia artificial, clasificando el residuo en una de las categorías predefinidas (aprovechable, orgánico, no aprovechable) y calculando un porcentaje de confianza.

**RF-05. Asignación automática de prioridad**

El sistema deberá asignar un nivel de prioridad (alta, media, baja) a cada reporte, basándose en criterios como tipo de residuo, tamaño estimado y número de reportes cercanos en un radio de 200 metros.

**RF-06. Envío de reporte al servidor**

El sistema deberá enviar al backend la información del reporte (fotografía, coordenadas GPS, fecha/hora, clasificación, prioridad, usuario emisor) en un solo paquete de datos, garantizando su almacenamiento seguro.

**RF-07. Visualización y seguimiento de reportes por el ciudadano**

El sistema deberá permitir al ciudadano visualizar el historial de reportes realizados, junto con su estado actual (abierto, asignado, en curso, recogido) y la fecha de la última actualización.

**RF-08. Recepción y gestión de reportes por la empresa gestora**

El sistema deberá permitir a las empresas gestoras acceder, desde una interfaz web o móvil, a la lista de reportes disponibles, pudiendo filtrarlos por estado, prioridad, tipo de residuo y ubicación.

**RF-09. Actualización de estado de reporte por la empresa**

El sistema deberá permitir a las empresas gestoras modificar el estado de un reporte y subir una fotografía de evidencia posterior a la recolección, almacenando la fecha y hora de cierre.

**RF-10. Sistema de notificaciones push**

El sistema deberá enviar notificaciones push al ciudadano para informar sobre la creación, actualización y cierre de sus reportes, así como a las empresas para avisarles de nuevos reportes en su zona de cobertura.

**RF-11. Módulo de gamificación**

El sistema deberá asignar puntos y logros a los ciudadanos en función del número de reportes válidos y de su impacto, actualizando en tiempo real un ranking visible para todos los usuarios.

**RF-12. Panel de control administrativo**

El sistema deberá contar con un panel de administración que permita gestionar usuarios, revisar métricas de uso, exportar reportes y realizar ajustes a las categorías y prioridades.

**RF-13. Validación de duplicados de reportes**

El sistema deberá detectar y marcar como duplicados aquellos reportes que coincidan en tipo de residuo y estén ubicados en un radio de 10 metros respecto a un reporte previo registrado en las últimas 24 horas, notificando al usuario que el reporte ya existe.

**RF-14. Integración con servicios de mapas interactivos**

El sistema deberá mostrar, tanto a ciudadanos como a empresas gestoras, la ubicación de los reportes sobre un mapa interactivo que permita acercar/alejar (zoom) y cambiar entre vista de mapa y vista satelital.

**RF-15. Exportación de reportes en formato CSV/Excel**

El sistema deberá permitir a los administradores y empresas gestoras exportar los reportes filtrados (por fecha, zona, tipo de residuo o estado) en formato CSV o Excel para análisis externo.

### 2.1.1. Documentación del Proceso
**2.1.1.1. Técnicas Usadas:**
* **Entrevistas semiestructuradas:** se realizaron con el representante de Globant (Juan Guillermo Florez) buscando indagar un poco más en qué era lo que deseaban; cuáles eran las funcionalidades que verían ver en la aplicación; para así poder obtener información directamente y comprender cuáles eran las necesidades de cada tipo de usuario.

* **Brainstorming:** entre los miembros del equipo de desarrollo se llevó a cabo una reunión en donde, a partir de la información obtenida de la entrevista semiestructurada, discutimos sobre cuáles podían ser los requisitos y las funcionalidades más importantes a desarrollar.

* **Análisis de sistemas similares:** como se podrá ver en el siguiente numeral (2.2) se realizó una identificación de aplicaciones o sistemas similares, buscando identificar qué funcionalidades de estos podrían ser traídas al nuestro para construirlo de la forma más completa posible.

**2.1.1.2. Evidencias del proceso:**
Falta ponerlas: capturas de pantalla de las reuniones con fecha y hora.


## 2.2. Exploración de Antecedentes
### 2.2.1. Snap Send Solve:
 
**- Link:** https://www.snapsendsolve.com/  

**- Descripción:** App disponible en Australia y Nueva Zelanda que permite reportar problemas comunitarios (como basura, grafiti, árboles caídos) mediante fotos y geolocalización. La información se envía a autoridades municipales para su gestión.

**- Diferencias:** Tiene una cobertura amplia de autoridades (“solvers”) y ha gestionado millones de reportes. Su enfoque es en colaboración ciudadana con autoridades, pero no incorpora clasificación automática ni gamificación.

**- Imágenes:**

<img width="527" height="900" alt="image" src="https://github.com/user-attachments/assets/a1c05f74-0e04-4297-9146-19b09cbcbff6" />


### 2.2.2. Litterati: 

**- Link:** https://www.litterati.org/ 

**- Descripción:** App global que permite a los usuarios fotografiar basura, etiquetarla, y contribuir a un mapa y base de datos mundial de residuos; útil para políticas ambientales y diseño de empaques.

**- Diferencias:** Su fuerza reside en el etiquetado colaborativo y análisis global de datos. Sin embargo, no está diseñada para que autoridades recojan la basura ni incluye gamificación o clasificación automática.

**- Imágenes:**

<img width="836" height="516" alt="image" src="https://github.com/user-attachments/assets/59df73c1-3020-4802-8c03-b60b3455c57c" />


### 3. Trashy App:

**- Link:** https://trashyapp.com/

**- Descripción:** Aplicación sencilla que permite a los usuarios reportar basura sobre un mapa. Se elige el tipo de residuo, se califica el nivel de basura (mínimo, moderado, severo) y se puede subir una foto para localizar el punto exacto.

**- Diferencias:** No utiliza IA ni clasificación automática, y carece de mecánicas de gamificación o conexión con empresas de recolección. Tampoco gestiona prioridad ni seguimiento del reporte por parte de terceros.

**- Imágenes:**

<img width="1528" height="910" alt="image" src="https://github.com/user-attachments/assets/78968e29-7e31-4a3c-a2dc-194f890212ab" />


# 3. Sección 3 - User Story Mapping y Backlog de la Solución
## 3.1. Story Mapping
**Link del User Story Map:** https://miro.com/welcomeonboard/RVNpdlgyQlNTTTZkbjFKU0FNUzZJcVpYSi9zdURqclhQeWNHbTUvY2EvemhsR0h2OFFBS0Z3STFuSzJRUnhBYlVCM3UvQngzcFBGR0ttNUJQQ2dzOEJsSHA1MStXK29DZkQ0NE5pNVh5V2EvcHh0bmJVNU1uQndEc1JHZ1lUM29Bd044SHFHaVlWYWk0d3NxeHNmeG9BPT0hdjE=?share_link_id=90278436376

**Imagen:**
![User Story Map (Basic)](https://github.com/user-attachments/assets/d8920174-9cf7-4cef-9b09-82dc1ff90462)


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
