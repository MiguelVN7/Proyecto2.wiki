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

**2.1.1.2. Evidencias del proceso:** (https://drive.google.com/file/d/1g5cV0N3dvqrA_lKvIRmn_37wMqLXx_PA/view)
<img width="1434" height="900" alt="Captura de pantalla 2025-08-13 a la(s) 7 48 06" src="https://github.com/user-attachments/assets/91855c0c-fcba-4577-a81f-7c93f91b36e2" />

<img width="1438" height="896" alt="Captura de pantalla 2025-08-13 a la(s) 7 51 03" src="https://github.com/user-attachments/assets/972a134c-286c-4e1a-bdc2-9c8886aebf02" />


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


### 2.2.3. Trashy App:

**- Link:** https://trashyapp.com/

**- Descripción:** Aplicación sencilla que permite a los usuarios reportar basura sobre un mapa. Se elige el tipo de residuo, se califica el nivel de basura (mínimo, moderado, severo) y se puede subir una foto para localizar el punto exacto.

**- Diferencias:** No utiliza IA ni clasificación automática, y carece de mecánicas de gamificación o conexión con empresas de recolección. Tampoco gestiona prioridad ni seguimiento del reporte por parte de terceros.

**- Imágenes:**

<img width="1228" height="810" alt="image" src="https://github.com/user-attachments/assets/78968e29-7e31-4a3c-a2dc-194f890212ab" />


# 3. Sección 3 - User Story Mapping y Backlog de la Solución
## 3.1. Story Mapping
**Link del User Story Map:** https://miro.com/welcomeonboard/RVNpdlgyQlNTTTZkbjFKU0FNUzZJcVpYSi9zdURqclhQeWNHbTUvY2EvemhsR0h2OFFBS0Z3STFuSzJRUnhBYlVCM3UvQngzcFBGR0ttNUJQQ2dzOEJsSHA1MStXK29DZkQ0NE5pNVh5V2EvcHh0bmJVNU1uQndEc1JHZ1lUM29Bd044SHFHaVlWYWk0d3NxeHNmeG9BPT0hdjE=?share_link_id=90278436376

**Imagen:**
![User Story Map (Basic)](https://github.com/user-attachments/assets/d8920174-9cf7-4cef-9b09-82dc1ff90462)


## 3.2. Backlog 
Se encuentra en el siguiente link: https://github.com/users/MiguelVN7/projects/5 

Se puede definir así (hay algunos números en desorden pero en el Backlog están bien):

### Épica 1: Autenticación y Gestión de Usuarios
**HU-01 – Registro de ciudadano**

**Descripción**: Como ciudadano quiero registrarme con mi correo y contraseña para poder acceder y enviar reportes.

**Criterios de aceptación:**

1. El correo debe ser único en el sistema.

2. La contraseña debe tener mínimo 8 caracteres, incluir mayúscula, minúscula y número.

3. Al registrarme, debo recibir confirmación por correo.


**HU-02 – Inicio de sesión de usuario**

**Descripción**: Como usuario quiero iniciar sesión con mis credenciales para acceder a mis funcionalidades.

**Criterios de aceptación:**

1. Debe validar credenciales en menos de 3 segundos.

2. Si la contraseña es incorrecta, mostrar mensaje de error sin revelar qué campo está mal.


**HU-03 – Recuperación de contraseña**

**Descripción**: Como usuario quiero recuperar mi contraseña a través del correo para poder acceder si la olvido.

**Criterios de aceptación:**

1. Debe enviarse un enlace de restablecimiento válido por 24 horas.

2. El sistema debe exigir nueva contraseña diferente a las últimas 3 usadas.

### Épica 2: Reporte de Residuos

**HU-04 – Captura de fotografía**

**Descripción**: Como ciudadano quiero tomar una foto del residuo para que el sistema lo identifique y registre.

**Criterios de aceptación:**

1. La foto debe tomarse desde la cámara integrada en la app.

2. Debe tener resolución mínima de 800x600 px.


**HU-05 – Obtención automática de ubicación**

**Descripción**: Como ciudadano quiero que el sistema obtenga mi ubicación GPS para registrar el lugar del reporte.

**Criterios de aceptación:**

1. Precisión mínima ±10 metros.

2. Si no se puede obtener, solicitar permiso de ubicación o permitir ingreso manual.


**HU-06 – Clasificación automática de residuos**

**Descripción**: Como ciudadano quiero que el sistema clasifique automáticamente el residuo para simplificar mi reporte.

**Criterios de aceptación:**

1. Debe clasificarse en aprovechable, orgánico o no aprovechable.

2. Mostrar el porcentaje de confianza de la IA.


**HU-07 – Asignación automática de prioridad**

**Descripción**: Como sistema quiero asignar prioridad al reporte para optimizar la recolección.

**Criterios de aceptación:**

1. Prioridad basada en tipo, tamaño estimado y frecuencia de reportes cercanos.

2. Mostrar prioridad al ciudadano y empresa.


**HU-08 – Envío del reporte**

**Descripción**: Como ciudadano quiero enviar el reporte con foto, ubicación y clasificación para que la empresa lo gestione.

**Criterios de aceptación:**

1. Envío exitoso confirmado con mensaje y código de reporte.

2. El backend debe recibir todos los datos en un solo paquete.


**HU-21 – Validación previa del reporte**

**Descripción**: Como ciudadano quiero que el sistema me avise si ya existe un reporte cercano al que intento enviar, para evitar duplicados.

**Criterios de aceptación:**

1. Validar ubicación y tipo de residuo contra reportes registrados en un radio de 10 m en las últimas 24 h.

2. Mostrar aviso con opción de cancelar o continuar.


**HU-22 – Edición de reporte pendiente**

**Descripción**: Como ciudadano quiero poder editar la foto o ubicación de un reporte antes de que sea confirmado por el sistema, para corregir errores.

**Criterios de aceptación:**

1. Solo disponible en reportes en estado “pendiente de confirmación”.

2.Cambios guardados deben reemplazar la versión anterior.


**HU-23 – Visualización de reportes en mapa**

**Descripción**: Como ciudadano quiero ver los reportes que yo y otros usuarios han enviado en un mapa, para identificar zonas con mayor acumulación de residuos.

**Criterios de aceptación:**

1. Mapa interactivo con opción de zoom y filtros por tipo de residuo.

2. Marcadores diferenciados según estado del reporte.


### Épica 3: Gestión de Reportes por Empresas

**HU-09 – Visualizar reportes asignados**

**Descripción**: Como empresa quiero ver en un mapa o lista los reportes de mi zona para planificar recolecciones.

**Criterios de aceptación:**

1. Filtrar por estado, prioridad y tipo de residuo.

2. Ver foto, ubicación y clasificación.


**HU-10 – Actualizar estado de reporte**

**Descripción**: Como empresa quiero cambiar el estado del reporte para que el ciudadano sepa el avance.

**Criterios de aceptación:**

1. Estados posibles: abierto, asignado, en curso, recogido.

2. Guardar fecha y usuario que realizó el cambio.


**HU-11 – Subir evidencia de cierre**

**Descripción**: Como empresa quiero subir una foto del lugar limpio para validar la recolección.

**Criterios de aceptación:**

1. Foto obligatoria para cerrar el reporte.

2. Imagen almacenada junto con fecha y hora.


**HU-24 – Asignación masiva de reportes**

**Descripción**: Como empresa quiero seleccionar varios reportes a la vez y asignarlos a una cuadrilla, para optimizar la planificación.

**Criterios de aceptación:**

1. Selección múltiple en lista o mapa.

2. Registro de la cuadrilla asignada a cada reporte.


**HU-25 – Historial de reportes gestionados**

**Descripción**: Como empresa quiero acceder a un historial de reportes que he gestionado, para evaluar desempeño y tiempos de respuesta.

**Criterios de aceptación:**

1. Lista filtrable por fecha, estado y cuadrilla.

2. Datos exportables en CSV/Excel.


### Épica 4: Comunicación y Notificaciones

**HU-12 – Notificaciones a ciudadanos**

**Descripción**: Como ciudadano quiero recibir notificaciones push sobre cambios de estado en mis reportes.

**Criterios de aceptación:**

1. Notificación enviada en menos de 10 segundos tras el cambio de estado.

2. Mensaje claro con tipo de cambio.


**HU-13 – Notificaciones a empresas**

**Descripción**: Como empresa quiero recibir notificaciones push de nuevos reportes en mi zona para actuar rápidamente.

**Criterios de aceptación:**

1. Notificación enviada al perfil de empresa asignada.

2. Incluir enlace directo al reporte.


### Épica 5: Gamificación

**HU-14 – Acumulación de puntos**

**Descripción**: Como ciudadano quiero ganar puntos por cada reporte válido para motivarme a participar más.

**Criterios de aceptación:**

1. Puntos otorgados según tipo y prioridad del reporte.

2. Tabla de acumulación visible en perfil.


**HU-15 – Desbloqueo de logros**

**Descripción**: Como ciudadano quiero desbloquear insignias al cumplir hitos para sentir reconocimiento.

**Criterios de aceptación:**

1. Hitos configurables por el administrador.

2. Notificación inmediata al desbloquear.


**HU-16 – Ranking de usuarios**

**Descripción**: Como ciudadano quiero ver un ranking de los mejores reporteros para competir de forma sana.

**Criterios de aceptación:**

1. Ranking por zona y global.

2. Actualización en tiempo real.


### Épica 6: Administración y Configuración

**HU-17 – Gestión de usuarios**

**Descripción**: Como administrador quiero crear, editar o eliminar cuentas para mantener la base de usuarios actualizada.

**Criterios de aceptación:**

1. Cambios registrados con fecha y usuario que los ejecutó.

2. Roles asignables: ciudadano, empresa, administrador.


**HU-18 – Configuración de criterios de prioridad**

**Descripción**: Como administrador quiero ajustar criterios de prioridad para adaptarme a las necesidades reales.

**Criterios de aceptación:**

1. Cambios aplicados de forma inmediata a nuevos reportes.

2. Parámetros editables con validación.


**HU-19 – Administración de categorías**

**Descripción**: Como administrador quiero añadir, editar o eliminar categorías de residuos para mantener el sistema actualizado.

**Criterios de aceptación:**

1. Cambios reflejados en la clasificación automática.

2. Validación para no eliminar categorías en uso activo.


**HU-20 – Generación de métricas**

**Descripción**: Como administrador quiero generar estadísticas y gráficos para evaluar el uso de la plataforma.

**Criterios de aceptación:**

1. Posibilidad de filtrar por fecha, zona y tipo de residuo.

2. Exportación en PDF o Excel.


## 3.3. Sprint 1 Planning
### HU-01 – Registro de ciudadano
**Tareas:**

* Diseñar formulario de registro en app móvil.

* Implementar validaciones de campos (correo único, contraseña segura).

* Integrar API de backend para crear usuario.

* Implementar confirmación de registro por mensaje en pantalla.

**Criterios de aceptación:**

* El registro debe validar unicidad de correo en tiempo real.

* Contraseña mínima: 8 caracteres, una mayúscula, una minúscula, un número.

* Mensaje de confirmación al registrar.


**Esfuerzo estimado:** 5 puntos.

**Responsable:** Juan Esteban.

### HU-02 – Inicio de sesión de usuario
**Tareas:**

* Diseñar pantalla de login.

* Conectar con API de autenticación.

* Implementar manejo de errores y mensajes claros.

* Guardar sesión de usuario de forma segura.

**Criterios de aceptación:**

* Validación de credenciales en menos de 3 segundos.

* Mensaje de error si las credenciales son inválidas.

* Sesión persistente tras cierre de la app.


**Esfuerzo estimado:** 5 puntos.

**Responsable**: Miguel.

### HU-04 – Captura de fotografía
**Tareas:**

* Integrar cámara nativa en la app.

* Configurar resolución mínima de 800x600 px.

* Permitir revisión de la imagen antes de enviar.

**Criterios de aceptación:**

* La foto debe tomarse dentro de la app (no desde galería).

* La imagen debe cumplir resolución mínima.

* Previsualización antes de confirmar envío.

**Esfuerzo estimado:** 8 puntos.

**Responsable:** Juan Ignacio.

### HU-05 – Obtención automática de ubicación
**Tareas:**

* Integrar servicio de GPS en la app.

* Solicitar permisos de ubicación.

* Obtener coordenadas con precisión mínima ±10 m.

* Mostrar ubicación en pantalla de confirmación.

**Criterios de aceptación:**

* La ubicación debe obtenerse en menos de 5 segundos en condiciones normales.

* Mostrar coordenadas en el resumen antes de enviar.

* Si falla el GPS, ofrecer ingreso manual.

**Esfuerzo estimado:** 5 puntos.

**Responsable:** Juan Ignacio.

### HU-08 – Envío del reporte
**Tareas:**

* Integrar módulo de envío de datos al backend.

* Incluir foto, coordenadas, fecha y hora en un solo paquete.

* Mostrar mensaje de confirmación de envío exitoso.

**Criterios de aceptación:**

* Todos los datos deben transmitirse en una sola solicitud HTTP.

* Confirmación visible para el usuario tras envío exitoso.

* Manejar mensajes de error si falla el envío.

**Esfuerzo estimado:** 8 puntos.

**Responsable:** Miguel.

### HU-09 – Visualizar reportes asignados (empresa)
**Tareas:**

* Diseñar pantalla de lista/mapa para reportes.

* Integrar API para obtener reportes filtrados por zona.

* Mostrar foto, ubicación y estado de cada reporte.

**Criterios de aceptación:**

* Lista/mapa debe mostrar reportes en menos de 3 segundos.

* Debe poder visualizar datos básicos de cada reporte.

**Esfuerzo estimado:** 8 puntos.

**Responsable:** Juan Esteban.


# 4. Sección 4 - Diseño de la Arquitectura

## 4.1. Alcance

El **MVP** tendrá como objetivo validar la viabilidad técnica y la aceptación por parte de los usuarios de la aplicación de gestión de residuos con clasificación automática mediante inteligencia artificial y sistema de gamificación.

Esta primera versión incluirá las funcionalidades esenciales para que un ciudadano pueda **reportar un residuo con foto y ubicación**, y que una empresa gestora pueda **visualizar y gestionar ese reporte** hasta su cierre.


### Incluido en el MVP

1. **Autenticación de usuarios**
   - Registro e inicio de sesión para ciudadanos y empresas gestoras.
   - Roles básicos: ciudadano, empresa.

2. **Reporte de residuos**
   - Captura de fotografía desde la app móvil.
   - Obtención automática de coordenadas GPS.
   - Clasificación automática del residuo en tres categorías (aprovechable, orgánico, no aprovechable) con modelo de IA preentrenado.
   - Asignación automática de prioridad.
   - Envío del reporte al servidor.

3. **Visualización y gestión por empresas**
   - Lista y mapa de reportes filtrables por estado, tipo y prioridad.
   - Cambio de estado de reporte (abierto, asignado, en curso, recogido).
   - Subida de foto de evidencia de cierre.

4. **Comunicación**
   - Notificaciones push a ciudadanos (actualización de estado de su reporte).
   - Notificaciones push a empresas (nuevos reportes en su zona).

5. **Gamificación básica**
   - Acumulación de puntos por reporte válido.
   - Ranking básico por zona.

6. **Backend y almacenamiento**
   - API REST para comunicación con la app móvil y panel empresa.
   - Almacenamiento de imágenes y metadatos en la nube.



### Fuera del alcance del MVP (para fases posteriores)

1. **Gamificación avanzada**
   - Logros, insignias, retos y rachas de participación.

2. **Optimización de rutas de recolección** para empresas.

3. **Clasificación avanzada**
   - Detección de múltiples tipos de residuos en una sola imagen.
   - Segmentación para estimar volumen.

4. **Panel de administración global** con métricas y reportes exportables.

5. **Mecanismos anti-abuso** avanzados (detección automática de reportes falsos o irrelevantes).

6. **Soporte multilingüe** y adaptaciones culturales.

7. **Integración con sistemas municipales** y otras plataformas de gestión ambiental.


## 4.2. Dimensiones del Sistema y Requisitos No Funcionales

### 4.2.1. Dimensiones del Sistema

**4.2.1.1 Escenario de uso (MVP)**
- **Cobertura inicial:** 1–2 barrios en etapa piloto.
- **Usuarios registrados:** 1.500 (70% ciudadanos, 25% empresas, 5% administradores).
- **Usuarios activos diarios (DAU):** 300–500.
- **Usuarios concurrentes pico:** 30–75 (10–15% de DAU).
- **Reportes diarios estimados:** 150–250.
- **Picos de uso:** 7–9 a.m. y 5–8 p.m.
- **Relación lecturas/escrituras:** Aproximadamente 5:1 (más consultas que creación de reportes).

**4.2.1.2 Tráfico y rendimiento esperado**
- **Creación de reportes:** ~0,05 RPS (reports/sec) promedio, ráfagas de 2–3 RPS en picos.
- **Consultas (mapas/listas):** ~0,25 RPS promedio, picos de 1–2 RPS.
- **Clasificación IA (servidor):** Igual a creación de reportes (~0,05 RPS).
- **Notificaciones push:** Lotes de 50–200 envíos por actualización masiva.

**4.2.1.3 Latencias objetivo (P95)**
- **Inicio de sesión:** ≤ 1,5 s.
- **Crear reporte (incluyendo subida de imagen):** ≤ 5 s.
- **Clasificación IA on-device:** 0,1–0,3 s.
- **Clasificación IA en servidor:** 0,3–0,8 s.
- **Listar reportes:** ≤ 2 s.
- **Render de mapa:** ≤ 2 s con tiles cacheados.

**4.2.1.4 Almacenamiento (3 meses)**
- **Imagen por reporte:** 300–600 KB (JPEG comprimido).
- **2 fotos por reporte:** 0,6–1,2 MB.
- **200 reportes/día:** 11–22 GB en 90 días.
- **Metadatos:** 18–36 MB en 90 días.
- **Logs:** 5–10 GB con compresión y retención limitada.

**4.2.1.5 Disponibilidad y recuperación**
- **Disponibilidad objetivo (SLO):** 99,5% en piloto, 99,9% en producción ampliada.
- **RTO (recuperación tras caída):** ≤ 2 h.
- **RPO (pérdida máxima de datos):** ≤ 5 min.



### 4.2.2. Requisitos No Funcionales

**4.2.2.1 Rendimiento y escalabilidad**
- **RNF-01:** Cumplir latencias objetivo definidas (P95).
- **RNF-02:** Soportar picos de 10–20 RPS durante 60 segundos sin degradación perceptible.
- **RNF-03:** Escalabilidad horizontal de API y motor de IA.
- **RNF-04:** Uso de caché y paginado en consultas (20/50 registros).
- **RNF-05:** Funcionamiento en redes móviles con colas offline y reintentos.

**4.2.2.2 Seguridad y privacidad**
- **RNF-06:** Autenticación JWT/OAuth2 con roles definidos.
- **RNF-07:** Cifrado TLS 1.2+ en tránsito y cifrado en reposo para datos sensibles.
- **RNF-08:** Minimización de datos personales.
- **RNF-09:** Difuminado automático de rostros y matrículas en imágenes.
- **RNF-10:** Registro de auditoría para cambios en estados de reportes.

**4.2.2.3 Fiabilidad y recuperación**
- **RNF-11:** Operaciones idempotentes para creación de reportes.
- **RNF-12:** Backups diarios y almacenamiento con versionado de objetos.
- **RNF-13:** Monitoreo de métricas, logs estructurados y trazas distribuidas.

**4.2.2.4 Usabilidad y accesibilidad**
- **RNF-14:** Cumplimiento WCAG 2.1 AA (contraste, etiquetas, soporte lector de pantalla).
- **RNF-15:** Flujo de creación de reporte ≤ 3 pasos.
- **RNF-16:** Interfaz bilingüe (ES/EN) y formatos localizados.

**4.2.2.5 Compatibilidad y dispositivos**
- **RNF-17:** Compatibilidad con Android 8.0+ (API 26).
- **RNF-18:** Optimización para operar en redes 3G/4G con imágenes comprimidas.

**4.2.2.6 Cumplimiento y aspectos legales**
- **RNF-19:** Consentimiento explícito y revocable para uso de ubicación.
- **RNF-20:** Retención de metadatos por 24 meses e imágenes por 12 meses.
- **RNF-21:** Mecanismo para reportar abuso o contenido inadecuado.

**4.2.2.7 Mantenibilidad y calidad**
- **RNF-22:** Cobertura mínima de tests del 70% en módulos críticos.
- **RNF-23:** APIs documentadas con OpenAPI 3.x y control de versiones.
- **RNF-24:** Documentación operativa y guías de resolución de incidentes.


## 4.3. Modelado del Dominio

**Relaciones**
- Un Usuario puede generar muchos Reportes.
- Un Reporte está asociado a un Residuo.
- Un Usuario puede organizar varios EventosEducativos.
- Un PuntoDeRecoleccion puede recibir varios tipos de residuos.
- Los EventosEducativos pueden estar asociados a un PuntoDeRecoleccion.

```mermaid
classDiagram
    class Residuo {
        - id: int
        - tipo: string
        - descripcion: string
        - cantidad: float
    }

    class Usuario {
        - id: int
        - nombre: string
        - direccion: string
        - telefono: string
    }

    class PuntoRecoleccion {
        - id: int
        - ubicacion: string
        - horario: string
    }

    class Vehiculo {
        - id: int
        - placa: string
        - tipo: string
    }

    class Ruta {
        - id: int
        - nombre: string
    }

    Usuario "1" --> "*" Residuo : "genera"
    Residuo "*" --> "1" PuntoRecoleccion : "depositado en"
    PuntoRecoleccion "*" --> "*" Ruta : "incluido en"
    Ruta "1" --> "*" Vehiculo : "asignado a"
```

## 4.4. Descripción de los Componentes

### **1. Aplicación Móvil (Android)**
- **Función:** Interfaz principal para el ciudadano. Permite capturar imágenes con geolocalización, previsualizarlas, enviar reportes, consultar el historial, visualizar el ranking y recibir notificaciones.
- **Tecnología:** Kotlin con Jetpack Compose o Flutter (multiplataforma). Integración directa con **Firebase Auth**, **Firestore** y **Firebase Storage**. Invoca el **microservicio de IA** mediante API REST o Cloud Function.


### **2. Firebase Authentication**
- **Función:** Autenticación y gestión de usuarios (registro, inicio de sesión y recuperación de contraseña).
- **Tecnología:** Firebase Auth con soporte para credenciales **email/contraseña** (MVP).  
- **Seguridad:** Aplicación de reglas de acceso basadas en roles (ciudadano, empresa, administrador).


### **3. Firestore (Base de Datos)**
- **Función:** Almacenar de forma segura y en tiempo real las colecciones principales:  
  - `users` (usuarios)  
  - `reports` (reportes)  
  - `assignments` (asignaciones)  
  - `achievements` (logros/gamificación)
- **Notas:** Diseño optimizado de índices y consultas. Configuración de reglas de seguridad para restringir acceso por rol y propietario del dato.


### **4. Firebase Storage**
- **Función:** Almacenamiento de imágenes originales y miniaturas (thumbnails) asociadas a los reportes.
- **Notas:**  
  - Aplicación de políticas de acceso basadas en la identidad del usuario.  
  - Uso de *lifecycle rules* para eliminar objetos antiguos si es necesario.  
  - Procesamiento automático para difuminado de rostros y matrículas.


### **5. Microservicio de Inteligencia Artificial**
- **Función:** Procesar imágenes para clasificar el tipo de residuo y devolver el resultado junto con un nivel de confianza.
- **Tecnología:** Python con TensorFlow o PyTorch, expuesto mediante API REST en **FastAPI**.  
- **Despliegue:** Google Cloud Run para escalabilidad automática y manejo eficiente de carga variable.


### **6. Orquestación / Backend**
- **Función:**  
  - Recibir y validar reportes desde la aplicación móvil o panel web.  
  - Invocar al microservicio de IA.  
  - Calcular prioridad del reporte.  
  - Persistir la información en Firestore.  
  - Enviar notificaciones a las empresas y ciudadanos.
- **Tecnología:** Cloud Functions o servicios en Cloud Run.


### **7. Panel Web para Empresas**
- **Función:**  
  - Visualizar reportes en lista y en mapa.  
  - Aplicar filtros (tipo de residuo, prioridad, estado).  
  - Asignar y cerrar reportes, adjuntando evidencias.  
- **Tecnología:** React con Mapbox o Leaflet para la visualización geoespacial.


### **8. Sistema de Notificaciones (Firebase Cloud Messaging - FCM)**
- **Función:** Enviar notificaciones *push* a ciudadanos y empresas cuando haya eventos relevantes, como:  
  - Nuevos reportes.  
  - Cambios de estado en un reporte.  
  - Asignaciones y recordatorios.


### **9. Panel de Administración (Opcional en MVP)**
- **Función:**  
  - Gestionar categorías de residuos.  
  - Definir criterios de prioridad.  
  - Visualizar métricas generales del sistema.
- **Notas:** Se puede implementar en la Fase II.


### **10. MLOps y Entrenamiento de Modelos (Fase II)**
- **Función:** Implementar pipelines de entrenamiento continuo que utilicen imágenes previamente validadas para mejorar el modelo de IA.  
- **Tecnología:** Integración con Vertex AI o similares para gestionar datasets, entrenamiento y despliegue.

## 4.5. Diagrama de Componentes del Sistema

### 4.5.1. Decisiones de arquitectura y por qué

**a) App móvil + Panel web**
- **Qué:** App Android (Flutter/Kotlin) para ciudadanos y Panel Web (React) para empresas.  
- **Por qué:** separa claramente **contextos de uso** (campo vs. escritorio), reduce complejidad en la app y facilita **operaciones** (mapas, filtros, exportación) en web.

**b) Autenticación directa con Firebase Auth**
- **Qué:** la app y el panel autentican directo con Auth.  
- **Por qué:** menor **latencia** y **superficie de ataque** (no se proxyea credenciales por el backend). Cumple **seguridad** y simplifica recuperación de contraseña.

**c) Subida de imágenes desde el cliente a Firebase Storage**
- **Qué:** la app sube la foto directamente; el backend orquesta metadatos y post-procesos (thumbnails/blur).  
- **Por qué:** minimiza **ancho de banda** del backend, mejora **rendimiento** (upload paralelo/cercano) y permite **reglas de acceso** por usuario/rol.

**d) Firestore para datos operativos en tiempo real**
- **Qué:** reports, assignments, achievements.  
- **Por qué:** lecturas **realtime** para panel y app (mapas/listas), con **escalabilidad horizontal** administrada y **índices** configurables (cumple **rendimiento** y **time-to-market**).

**e) API de Orquestación (Cloud Functions/Run)**
- **Qué:** punto central que valida reportes, invoca IA, calcula prioridad, persiste y dispara notificaciones.  
- **Por qué:** concentra **reglas de negocio** y **auditoría**, habilita **observabilidad** (logs/trazas), y es **elástica** con autoescalado.

**f) Microservicio de IA (FastAPI + TF/PyTorch, Cloud Run)**
- **Qué:** servicio aislado para inferencia; contrato REST.  
- **Por qué:** **desacopla** ciclos de ML del resto, permite **MLOps** y escalado independiente (CPU/GPU). Cumple **rendimiento** (P95 < 800 ms) y **mantenibilidad**.

**g) FCM para notificaciones**
- **Qué:** eventos clave (nuevo reporte, cambio de estado, asignación).  
- **Por qué:** entrega **confiable** y **económica**, cumple SLO de notificaciones (≥95% ≤60s).


### 4.5.2. Cómo satisface los Requisitos No Funcionales (RNF)

**Rendimiento y latencia (RNF-01/02)**
- Upload directo a Storage, lectura directa (reglas) desde Firestore y API delgada → menor **hop count**.  
- IA en Cloud Run con **autoscaling por concurrencia** y warm containers → P95 estable.  
- Paginado y **caché** de consultas en panel; clustering de mapas.

**Escalabilidad (RNF-03/04)**
- Servicios **stateless** (API/IA) escalan horizontal.  
- Firestore gestiona réplica/particionado; Storage es distribuido.  
- Fácil aumento de RPS pico (objetivo 10–20 rps).

**Resiliencia y recuperación (RNF-11/12/13)**
- Operaciones **idempotentes** (UUID cliente) para crear reportes.  
- **Versionado** de objetos en Storage; **backups** de metadatos.  
- **Observabilidad**: métricas (latencia/error), logs estructurados y trazas.

**Seguridad y privacidad (RNF-06/07/08/09/10)**
- Auth con **roles** y reglas de acceso en Firestore/Storage.  
- **TLS** en tránsito, cifrado en reposo administrado.  
- **Blur** de rostros/matrículas en pipeline; **auditoría** de cambios de estado.  
- **Rate-limiting**/validación en API; secretos en KMS.

**Usabilidad y accesibilidad (RNF-14/15/16)**
- Flujos móviles ≤ 3 pasos (captura, confirmación, envío).  
- Panel web accesible (WCAG 2.1 AA); **realtime** para feedback inmediato.  
- Localización ES/EN y formatos regionales.

**Compatibilidad y conectividad (RNF-17/18)**
- Android 8+; **compresión adaptativa** de imágenes y **reintentos** con cola local para redes 3G/4G.

**Cumplimiento y legal (RNF-19/20/21)**
- Consentimiento granular de ubicación (solo al reportar).  
- Retención configurada (metadatos 24 m, imágenes 12 m).  
- Canal de denuncia y borrado.

**Mantenibilidad y calidad (RNF-22/23/24)**
- Servicios separados (API, IA) con **OpenAPI 3.x** y **CI/CD**.  
- Tests ≥ 70% en rutas críticas; **runbooks** (incidentes, rotación de llaves, rollback de modelos).

```mermaid
graph LR
  %% Arquitectura MVP - Gestion de Residuos

  subgraph Frontend
    A[App Android - Flutter o Kotlin]
    W[Panel Empresa - React]
  end

  subgraph Backend
    B[API y Orquestacion - Cloud Functions o Cloud Run]
  end

  subgraph Firebase
    E[Firebase Authentication]
    C[Firestore]
    D[Firebase Storage]
    N[Firebase Cloud Messaging]
  end

  subgraph IA
    F[Microservicio IA - FastAPI y TensorFlow o PyTorch]
  end

  %% Flujos principales
  A -->|Login o Signup| E
  A -->|Subir imagen| D
  A -->|Crear reporte| B
  W -->|Gestionar reportes| B

  B -->|Clasificar imagen| F
  B -->|Leer o Escribir| C
  B -->|Leer o Generar thumbnails| D
  B -->|Enviar notificaciones| N

  N -->|Push| A
  N -->|Push| W

  %% Lecturas directas controladas por reglas
  A -.->|Historial propio lectura| C
  W -.->|Listados filtrados lectura| C
```

# 5. Sección 5 - Diseño de las Interfaces
## 5.1. Prototipo
**Link:** https://www.figma.com/proto/450uGod41cBTKmWXYX0Cp0/Mokcups?node-id=0-1&t=ZzbuvXWjjVQJBqAn-1
**Imagen:**

<img width="716" height="866" alt="Captura de pantalla 2025-08-12 a la(s) 8 34 26" src="https://github.com/user-attachments/assets/daf0677c-76b2-4100-a4ec-30b4ca1b76cb" />
