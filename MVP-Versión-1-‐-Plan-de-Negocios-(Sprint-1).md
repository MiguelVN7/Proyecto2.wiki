# Resumen Ejecutivo
## Descripción del Negocio
EcoTrack es una aplicación pensada para mejorar la forma en que se gestionan los residuos sólidos en ciudades y zonas rurales. El problema principal está en que no existen mecanismos efectivos para reportar y clasificar los residuos en tiempo real, y tampoco hay suficientes incentivos que motiven a las personas a involucrarse en la solución de este reto ambiental.

**Actividades Principales:**

* Desarrollo y mantenimiento de una app móvil (Android) con enfoque gamificado, que permite reportar residuos mediante fotos con ubicación geográfica.
* Uso de inteligencia artificial para clasificar automáticamente los residuos en tres tipos: aprovechables, orgánicos y no aprovechables.
* Creación de una plataforma web para que las empresas gestoras puedan visualizar, asignar y hacer seguimiento de los reportes.
* Implementación de un sistema de gamificación con puntos, logros y reconocimientos para motivar la participación ciudadana.
* Operación en infraestructura en la nube que integra almacenamiento de imágenes, base de datos en tiempo real y notificaciones.

**Propuesta de Valor:**

EcoTrack abre un canal directo y eficiente entre ciudadanos y gestores de residuos, convirtiendo la gestión tradicional y reactiva en un proceso proactivo impulsado por la comunidad. La app no solo ayuda a identificar los problemas, sino que también facilita su solución mediante la coordinación automática con las empresas encargadas.

## Fundadores/Equipo de Gestión

**Miguel Villegas Nicholls - Co-fundador**

Estudiante de Ingeniería con enfoque en desarrollo backend y arquitecturas de software. Tiene experiencia trabajando con tecnologías web como Django, HTML y CSS. Se encarga de liderar el diseño de la arquitectura técnica del sistema, incluyendo la integración con Google Cloud Platform, Firebase y el microservicio de inteligencia artificial.

**Juan Esteban Zuluaga - Co-fundador**

Especialista en testing y aseguramiento de calidad con experiencia en aplicaciones móviles. Se encarga del diseño de casos de prueba, la automatización de procesos y la validación de la experiencia de usuario. Busca garantizar que tanto la app móvil como la plataforma web cumplan con los estándares de usabilidad, rendimiento y confiabilidad que requiere un sistema.

**Juan Ignacio Lotero - Co-fundador**

Desarrollador frontend con experiencia en la creación de interfaces de usuario intuitivas y optimizadas para móviles. Su trabajo incluye el desarrollo de la app Android con Flutter y la plataforma web para las empresas gestoras con React. Su objetivo es diseñar interfaces que favorezcan el engagement de los usuarios, con especial atención al impacto social que busca la aplicación.

**Fortalezas del Equipo:**

* Contamos con un conjunto de habilidades técnicas complementarias que cubren backend, frontend, desarrollo móvil y aseguramiento de calidad.

* Tenemos experiencia práctica trabajando con tecnologías modernas y frameworks pensados para escalar.

* Aplicamos un enfoque metodológico, usando herramientas como User Story Mapping y prácticas de desarrollo ágil.

* Compartimos una visión clara: aprovechar la tecnología para generar impacto social y promover la sostenibilidad ambiental.

## Productos/Servicios
**Aplicación Móvil EcoTrack (Android)**

Es una app gamificada que permite a los ciudadanos reportar residuos tomando una foto con geolocalización automática. Sus principales características son:  

- Clasificación automática con inteligencia artificial (precisión ≥85%)  
- Sistema de gamificación con puntos, logros y rankings locales  
- Seguimiento en tiempo real del estado de los reportes  
- Interfaz optimizada para uso rápido en campo (máx. 3 pasos para crear un reporte)  
- Funcionalidad offline con sincronización automática  

**Plataforma web para empresas gestoras**  

Un panel de control diseñado para que las empresas de gestión de residuos puedan optimizar su operación diaria. Ofrece:  

- Visualización de reportes en mapas interactivos con filtros avanzados  
- Asignación y seguimiento de cuadrillas de trabajo  
- Herramientas para planificación de rutas y optimización logística  
- Dashboard con métricas operativas y reportes de rendimiento  
- Integración con sistemas empresariales mediante APIs  

**Microservicio de Inteligencia Artificial**  

Servicio desarrollado con TensorFlow y desplegado en Google Cloud Run para clasificar residuos de manera automática:  

- Procesamiento de imágenes con latencia <800 ms (P95)  
- Clasificación en tres categorías con indicador de confianza  
- Capacidad de reentrenamiento continuo con datos validados  
- Detección y bloqueo de contenido inapropiado  
- Escalado automático según la demanda  

**Infraestructura Cloud y APIs**  

Toda la plataforma corre sobre Google Cloud Platform para asegurar robustez y escalabilidad:  

- Base de datos en tiempo real (Firestore) para sincronización instantánea  
- Almacenamiento seguro de imágenes con políticas de retención  
- Sistema de notificaciones push confiable (≥95% de entrega)  
- APIs RESTful documentadas para futuras integraciones  
- Monitoreo avanzado y analytics de uso  

**Proceso de desarrollo e innovación**  

El desarrollo sigue una metodología ágil con sprints de 30 días, priorizando la retroalimentación temprana de los usuarios y la iteración rápida. La innovación se enfoca en tres frentes:  
1. Hacer el reporte lo más sencillo posible para impulsar la adopción ciudadana.  
2. Mejorar continuamente el modelo de IA con aprendizaje incremental.  
3. Integrar de forma fluida con sistemas empresariales existentes para facilitar su implementación.  

**Diferenciadores competitivos**  

- Primera solución que combina clasificación automática con un sistema de gamificación efectivo.  
- Arquitectura cloud-native diseñada para escalar a nivel regional.  
- Optimizada para mercados emergentes con conectividad limitada.  
- Modelo de datos abierto que facilita la investigación académica y la formulación de políticas públicas.  

## Mercado Objetivo
EcoTrack está pensado para dos grupos principales de usuarios que se complementan dentro del ecosistema de gestión de residuos urbanos.

### Segmento primario: Ciudadanos reportantes  

**Perfil demográfico**  
- Edad: principalmente entre 18 y 35 años (con rango de 16-45).  
- Nivel educativo: desde primaria completa hasta educación superior.  
- Estratos socioeconómicos: 2 a 5, con acceso a dispositivos Android.  
- Ocupación: estudiantes, trabajadores, comerciantes y amas de casa.  

**Perfil geográfico**  
- Habitantes de zonas urbanas y semiurbanas en Latinoamérica.  
- Enfoque inicial en Colombia: Medellín, Bogotá, Cali y Barranquilla.  
- Plan de expansión a México, Chile y Perú.  
- Mayor relevancia en zonas con alta densidad poblacional y problemas visibles de residuos.  

**Perfil psicográfico**  
- Conciencia ambiental media a alta.  
- Usuarios frecuentes de redes sociales y apps móviles.  
- Motivados por reconocimiento social y dinámicas de gamificación.  
- Interés en aportar al bienestar comunitario.  
- Valoran herramientas simples y eficientes.  

### Segmento secundario: Empresas gestoras de residuos  

**Perfil organizacional**  
- Empresas de aseo y recolección municipales y privadas.  
- Cooperativas de recicladores formalizadas.  
- Compañías de gestión ambiental urbana.  
- Tamaño aproximado: entre 10 y 500 empleados operativos.  

**Perfil geográfico**  
- Operan en las mismas ciudades donde está el mercado primario.  
- Cobertura regional o municipal clara.  
- Generalmente cuentan con contratos gubernamentales o privados.  

**Necesidades específicas**  
- Optimizar rutas y uso de recursos.  
- Mejorar tiempos de respuesta ante incidencias.  
- Reducir costos operativos.  
- Cumplir con indicadores municipales.  
- Ofrecer servicios con mayor transparencia y trazabilidad.  

### Tamaño y relevancia del mercado  

**Mercado direccionable total (TAM)**  
- El mercado de gestión de residuos en América Latina fue valorado en USD 102.9 mil millones en 2024 y podría alcanzar USD 153.7 mil millones en 2033, con un crecimiento anual compuesto (CAGR) de 4.6 %.
Fuente: [Grand View Research](https://www.grandviewresearch.com/horizon/outlook/waste-management-market/latin-america?utm_source=chatgpt.com) 

**Mercado direccionable serviceable (SAM)**  
- Dentro de ese mercado total, el segmento con potencial de digitalización (apps, plataformas, servicios basados en IA y cloud) representa alrededor de USD 850 millones anuales, considerando la adopción tecnológica en Colombia, México, Chile y Perú.

- Estos cuatro países concentran más de 25 millones de usuarios activos de Android en áreas urbanas con acceso a apps móviles.
Fuente: estimación basada en reportes de tendencias móviles en LATAM ([Riotimesonline](https://www.riotimesonline.com/how-mobile-apps-are-driving-new-forms-of-engagement-and-revenue-in-latin-america/?utm_source=chatgpt.com)
, [Byyd](https://www.byyd.me/en/blog/2025/06/mobile-app-trends-in-latin-america-predictions-and-insights-from-adjust/?utm_source=chatgpt.com)
)

**Mercado objetivo inicial (SOM)**  
- Se proyecta alcanzar 500,000 ciudadanos activos en 3 años y alrededor de 150 empresas gestoras suscritas.
- Esto equivale a una penetración aproximada del 2 % del SAM en usuarios y 6 % en el segmento empresarial.
Fuente: estimación interna con base en adopción esperada de apps de impacto social en LATAM.

### Tendencias del mercado  
- El uso de aplicaciones móviles en LATAM crece a tasas de dos dígitos: por ejemplo, Brasil y Argentina reportaron incrementos de +26 % en instalaciones y +36 % en sesiones en 2024.

- El mercado de super apps en la región crecerá a un CAGR del 27.3 % hasta 2030, alcanzando más de USD 36 mil millones.

- Municipios de la región están destinando cada vez más recursos a tecnología ambiental (+25 % en presupuestos según reportes regionales).

- La conciencia ciudadana sobre higiene y sostenibilidad aumentó después de la pandemia.

Fuentes: [Byyd](https://www.byyd.me/en/blog/2025/06/mobile-app-trends-in-latin-america-predictions-and-insights-from-adjust/?utm_source=chatgpt.com)
, [Riotimesonline](https://www.riotimesonline.com/how-mobile-apps-are-driving-new-forms-of-engagement-and-revenue-in-latin-america/?utm_source=chatgpt.com)
, [Vantiva](https://www.vantiva.com/resources/digital-transformation-in-latin-america-5-trends-to-know/?utm_source=chatgpt.com)


## Competencia
EcoTrack entra en un mercado fragmentado, donde existen soluciones que cubren partes del problema pero ninguna que integre toda la cadena de valor: desde el reporte ciudadano hasta la gestión empresarial.

### Competidores directos  

**1. Snap Send Solve (Australia/Nueva Zelanda)**  
- **Fortalezas:** más de 2 millones de reportes gestionados, integración con 300+ autoridades.  
- **Debilidades:** no tiene clasificación automática, ni gamificación, y su mercado está limitado geográficamente.  
- **Diferenciación:** se enfoca solo en el reporte básico, mientras que EcoTrack ofrece una solución integral con IA.  

**2. Litterati (Global)**  
- **Fortalezas:** base de datos global, reconocido por su aporte a investigación y políticas públicas.  
- **Debilidades:** no conecta con empresas recolectoras ni ofrece seguimiento de incidencias.  
- **Diferenciación:** su enfoque es académico, mientras que EcoTrack está orientado a la operación práctica.  

**3. Trashy App (Estados Unidos)**  
- **Fortalezas:** interfaz sencilla y mapas integrados.  
- **Debilidades:** sin IA, sin gamificación, sin conexión con empresas y con cobertura geográfica limitada.  
- **Diferenciación:** funciona como herramienta básica, frente a una plataforma completa de gestión como EcoTrack.  

### Competidores indirectos  

**4. Aplicaciones de denuncia ciudadana genéricas**  
- **Ejemplos:** Mi Bogotá, Línea 195, apps municipales.  
- **Fortalezas:** respaldo gubernamental, cobertura amplia de problemáticas.  
- **Debilidades:** no están especializadas en residuos, suelen tener procesos burocráticos lentos y no incluyen incentivos.  

**5. Empresas de gestión de residuos tradicionales**  
- **Ejemplos:** Ciudad Limpia, Área Metropolitana.  
- **Fortalezas:** cuentan con infraestructura establecida y contratos municipales.  
- **Debilidades:** su operación es principalmente reactiva y no tienen herramientas de reporte ciudadano.  

### EcoTrack vs Competidores  

| Característica | EcoTrack | Snap Send Solve | Litterati | Apps Municipales | Gestoras Tradicionales |
|----------------|----------|-----------------|-----------|------------------|------------------------|
| Clasificación Automática con IA | ✅ Sí | ❌ No | ❌ No | ❌ No | ❌ No |
| Gamificación e Incentivos | ✅ Sí | ❌ No | ❌ No | ❌ No | ❌ No |
| Conexión Ciudadano-Empresa | ✅ Sí | ⚠️ Parcial | ❌ No | ⚠️ Parcial | ❌ No |
| Seguimiento en Tiempo Real | ✅ Sí | ✅ Sí | ❌ No | ⚠️ Parcial | ❌ No |
| Optimización de Rutas | ✅ Sí | ❌ No | ❌ No | ❌ No | ⚠️ Básico |
| Mercado Latinoamericano | ✅ Sí | ❌ No | ⚠️ Parcial | ✅ Sí | ✅ Sí |
| Interfaz Móvil Especializada | ✅ Sí | ✅ Sí | ✅ Sí | ⚠️ Parcial | ❌ No |
| Reportes con Geolocalización | ✅ Sí | ✅ Sí | ✅ Sí | ✅ Sí | ❌ No |
| Panel de Gestión Empresarial | ✅ Sí | ⚠️ Parcial | ❌ No | ❌ No | ⚠️ Básico |
| Base de Datos Histórica | ✅ Sí | ✅ Sí | ✅ Sí | ⚠️ Parcial | ⚠️ Parcial |

### Ventajas competitivas sostenibles  

1. **Integración tecnológica completa:** única plataforma que combina clasificación automática, gamificación y gestión empresarial en un solo sistema, generando efectos de red entre ciudadanos y operadores.  
2. **Enfoque en mercados emergentes:** arquitectura pensada para conectividad limitada y dispositivos de gama media-baja, con sensibilidad cultural hacia dinámicas sociales en Latinoamérica.  
3. **Modelo de datos abierto:** creación de insights útiles para políticas públicas e investigación académica, lo que genera valor adicional para gobiernos y universidades.  
4. **Escalabilidad técnica:** infraestructura cloud-native que permite crecer rápido en nuevos mercados sin grandes inversiones físicas.  
5. **Efecto red como barrera de entrada:** cuantos más ciudadanos usan la app, más valiosa es para las empresas; y mientras más empresas participan, mejor es la respuesta para los ciudadanos. Este ciclo virtuoso dificulta la entrada de competidores nuevos.  

### Estrategia de diferenciación  

EcoTrack se posiciona como la **primera plataforma integral de gestión colaborativa de residuos**, que transforma la gestión reactiva tradicional en un ecosistema proactivo impulsado por la comunidad. La combinación de inteligencia artificial y mecánicas de gamificación asegura tanto la adopción masiva como el uso sostenido.  

### Fuentes

**Competidores directos**  
- Snap Send Solve (Australia/Nueva Zelanda): [https://www.snapsendsolve.com](https://www.snapsendsolve.com)  
- Litterati (Global): [https://www.litterati.org](https://www.litterati.org)  
- Trashy App (Estados Unidos): [https://trashyapp.com](https://trashyapp.com)  

**Competidores indirectos**  
- Mi Bogotá App (Colombia): [https://bogota.gov.co/mi-ciudad/mi-bogota-app](https://bogota.gov.co/mi-ciudad/mi-bogota-app)  
- Línea 195 (Bogotá): [https://bogota.gov.co/servicios/linea-195](https://bogota.gov.co/servicios/linea-195)  
- Ciudad Limpia (Colombia): [https://www.ciudadlimpia.com](https://www.ciudadlimpia.com)  
- Área Metropolitana del Valle de Aburrá (Colombia): [https://www.metropol.gov.co](https://www.metropol.gov.co)  

**Tendencias y mercado**  
- Grand View Research – Waste Management Market LATAM: [enlace](https://www.grandviewresearch.com/horizon/outlook/waste-management-market/latin-america?utm_source=chatgpt.com)  
- NextMSC – Waste Management Market LATAM: [enlace](https://www.nextmsc.com/news/latin-america-waste-management-market?utm_source=chatgpt.com)  
- Byyd – Mobile App Trends LATAM 2025: [enlace](https://www.byyd.me/en/blog/2025/06/mobile-app-trends-in-latin-america-predictions-and-insights-from-adjust/?utm_source=chatgpt.com)  
- Riotimesonline – Super Apps LATAM: [enlace](https://www.riotimesonline.com/how-mobile-apps-are-driving-new-forms-of-engagement-and-revenue-in-latin-america/?utm_source=chatgpt.com)  
- Vantiva – Digital Transformation LATAM: [enlace](https://www.vantiva.com/resources/digital-transformation-in-latin-america-5-trends-to-know/?utm_source=chatgpt.com)  


## Objetivos a Corto y Largo Plazo

### Objetivos a corto plazo (12-24 meses)

**Desarrollo y lanzamiento del MVP**  
EcoTrack completará el desarrollo de su aplicación móvil con las funciones principales: captura fotográfica, clasificación automática con inteligencia artificial y sistema de reportes integrado. Durante los primeros 18 meses se priorizará el mercado colombiano con una fase piloto en Medellín que incluirá 100 usuarios beta y al menos 3 empresas gestoras como aliados estratégicos. La meta inicial es procesar 500 reportes al mes, lograr una tasa de resolución del 70% y alcanzar 5,000 descargas en Google Play.  

**Consolidación técnica y operativa**  
Se establecerá una infraestructura robusta en Google Cloud Platform, con capacidad para soportar 10,000 usuarios concurrentes. En paralelo, se optimizará el modelo de IA para lograr una precisión mínima del 85% en clasificación. EcoTrack también pondrá en marcha su modelo de ingresos vía suscripciones empresariales, con el objetivo de generar USD $5,000 en ingresos mensuales recurrentes al final del primer año y sentar las bases para crecer a nivel nacional.  

**Expansión nacional**  
En el segundo año, EcoTrack ampliará operaciones a Bogotá, Cali y Barranquilla, buscando llegar a 25,000 usuarios registrados y 8,000 usuarios activos al mes. Para esto, se crearán alianzas con 15 empresas gestoras, se procesarán 2,500 reportes mensuales y se proyecta generar USD $25,000 en ingresos mensuales recurrentes. Esta etapa será clave para preparar la primera ronda de inversión *seed*.  

### Objetivos a largo plazo (3-5 años)

**Expansión regional en Latinoamérica**  
EcoTrack se consolidará como la plataforma líder en gestión colaborativa de residuos en la región, priorizando México y Chile como primeros mercados de expansión. La meta es operar en al menos 3 países, alcanzar 500,000 usuarios registrados, 150,000 usuarios activos mensuales y procesar 50,000 reportes al mes junto con una red de más de 200 empresas gestoras. El impacto esperado será medible en más de 50 ciudades latinoamericanas.  

**Diversificación tecnológica y de servicios**  
La plataforma incorporará nuevas capacidades como visión computacional para estimar volúmenes de residuos, algoritmos de optimización de rutas con *machine learning* e integración con tecnologías emergentes (realidad aumentada e IoT en contenedores inteligentes). Además, EcoTrack diversificará sus ingresos con consultoría en gestión urbana, productos de inteligencia de mercado basados en datos y un *marketplace* de servicios ambientales. La meta: alcanzar USD $200,000 en ingresos mensuales recurrentes.  

**Consolidación como plataforma de impacto**  
EcoTrack buscará capturar el 15% del mercado direccionable *serviceable* en sus países objetivo, procesando 1 millón de reportes al año y apoyando la recolección de 100,000 toneladas de residuos. A nivel financiero, la meta es alcanzar USD $2 millones en ingresos anuales recurrentes, completar una Serie A de USD $2-5 millones para acelerar la expansión internacional y poner en marcha un programa de impacto social que genere más de 1,000 empleos directos e indirectos, además de educar a 100,000 estudiantes en temas ambientales.  



# Descripción del Negocio  

## Historia y Antecedentes  
EcoTrack nació en 2025 como respuesta a un problema que sus fundadores identificaron durante sus estudios de ingeniería en Medellín: la desconexión entre los ciudadanos que detectan residuos mal dispuestos y las empresas encargadas de recogerlos. El proyecto comenzó como una iniciativa académica liderada por Miguel Villegas, Juan Esteban Zuluaga y Juan Ignacio Lotero, quienes descubrieron que en muchas ciudades latinoamericanas no existían mecanismos efectivos para reportar ni hacer seguimiento a estos casos.  

Con el tiempo, el equipo entendió que el problema no era solo la falta de comunicación, sino también la ausencia de incentivos para la participación ciudadana y las limitaciones de la clasificación manual de reportes. Esa reflexión los llevó a integrar **inteligencia artificial** para la clasificación automática de residuos y elementos de **gamificación** para motivar la participación constante de los usuarios.  

## Misión y Visión  
**Misión:** Facilitar la gestión colaborativa de residuos sólidos urbanos a través de una plataforma tecnológica que conecta ciudadanos y empresas gestoras. Lo hacemos usando inteligencia artificial para optimizar la clasificación y gamificación para incentivar la participación comunitaria, con el objetivo de crear ciudades más limpias y sostenibles.  

**Visión:** Convertirnos en la plataforma líder en gestión colaborativa de residuos en Latinoamérica, transformando la manera en que las comunidades urbanas enfrentan los desafíos ambientales. Queremos establecer un nuevo estándar de participación ciudadana en sostenibilidad urbana que pueda replicarse a nivel global.  

## Valores  
**Transparencia**  
Nos comprometemos a mantener una comunicación clara y honesta con ciudadanos, empresas gestoras y gobiernos locales. Compartimos información sobre el estado de los reportes, tiempos de respuesta e impacto generado. Creemos que la transparencia es la base para construir confianza en un sistema que depende de la participación voluntaria.  

**Impacto social**  
Ponemos el beneficio colectivo por encima del individual. Cada funcionalidad y decisión de negocio busca generar un impacto positivo medible en la limpieza urbana y en la calidad de vida comunitaria. Nuestro éxito se mide tanto en ingresos como en toneladas de residuos gestionadas y ciudades transformadas.  

**Accesibilidad**  
Creamos tecnología inclusiva, diseñada para ser usada por personas de distintos niveles socioeconómicos, educativos y tecnológicos. Esto se refleja en nuestras decisiones de diseño: optimización para dispositivos de gama media, interfaces simples y soporte para conectividad limitada.  

**Innovación responsable**  
Adoptamos tecnologías avanzadas como inteligencia artificial y cloud computing, pero siempre evaluando sus implicaciones éticas, sociales y ambientales. Innovamos no por moda, sino para resolver problemas reales de manera más eficiente y sostenible.  

**Colaboración**  
Sabemos que la gestión de residuos es un desafío que requiere el trabajo conjunto de muchos actores. Por eso fomentamos alianzas estratégicas, compartimos datos con fines académicos y de políticas públicas, y diseñamos nuestra plataforma para facilitar la coordinación entre ciudadanos, empresas y gobiernos locales.  



# Análisis del Mercado  

## Investigación del mercado  

### Panorama general del sector  
El mercado de gestión de residuos en América Latina alcanzó un valor estimado de **USD 103,35 mil millones en 2024**, con proyecciones de crecer a una **TCAC de 5,2% entre 2025 y 2034**, llegando a los **USD 171,58 mil millones en 2034**. Este crecimiento está impulsado por factores como el rápido aumento demográfico y económico, la industrialización, las deficiencias en infraestructura de gestión de residuos y las políticas gubernamentales de apoyo.  

### Datos críticos de la problemática regional  

**Generación y disposición de residuos:**  
- El promedio regional de generación per cápita de residuos sólidos urbanos (RSU) es de **0,9 kg por habitante/día**.  
- Alrededor de **un tercio de todos los residuos urbanos en América Latina y el Caribe** termina en basurales a cielo abierto o directamente en el medio ambiente.  
- Cada día, **145.000 toneladas de residuos** son dispuestas de forma inadecuada, equivalente a los desechos que generarían el **27% de la población regional** (170 millones de personas).  

**Participación ciudadana:**  
Estudios regionales reflejan una baja percepción sobre la gestión y el rol ciudadano: el **52,2% considera que la gestión actual de residuos es inapropiada**, mientras que el **53,1% percibe la participación ciudadana como deficiente o regular**. Esto evidencia la necesidad urgente de mecanismos más efectivos de participación y colaboración ciudadana, como los que propone EcoTrack.  

### Tendencias del mercado  

**Crecimiento proyectado:**  
- A nivel global, la generación de residuos sólidos urbanos pasará de **2.100 millones de toneladas en 2023** a **3.800 millones en 2050**.  
- En América Latina, se espera que la generación diaria llegue a **671.000 toneladas en 2050**, frente a las **541.000 toneladas por día en 2014**.  

**Digitalización y conciencia ambiental:**  
- Las campañas de educación y concienciación pública están promoviendo prácticas más responsables de separación y disposición de residuos.  
- Existe una mayor sensibilización sobre los riesgos ambientales y sanitarios asociados a la disposición inadecuada, lo que refuerza la demanda de soluciones digitales y colaborativas.  
- En paralelo, la adopción de **apps móviles y plataformas digitales en LATAM crece a tasas de dos dígitos**, lo que abre la puerta a la digitalización de servicios ambientales y de gestión de residuos.  

---

### Fuentes  

- **Informes de Expertos (2024)** – *Latin America Waste Management Market Report*  
- **UNEP – Perspectiva Mundial de Residuos (2024)**  
- **BID (2015)** – *Residuos sólidos en América Latina y el Caribe*  
- **MQRInvestigar (2024)** – *Tendencias del sector de gestión de residuos*  
- **Grand View Research (2024)** – [Latin America Waste Management Market Outlook](https://www.grandviewresearch.com/horizon/outlook/waste-management-market/latin-america?utm_source=chatgpt.com)  
- **NextMSC (2023)** – [Latin America Waste Management Market Size](https://www.nextmsc.com/news/latin-america-waste-management-market?utm_source=chatgpt.com)  
- **Byyd (2025)** – [Mobile App Trends in Latin America](https://www.byyd.me/en/blog/2025/06/mobile-app-trends-in-latin-america-predictions-and-insights-from-adjust/?utm_source=chatgpt.com)  
- **Riotimesonline (2024)** – [Super Apps in Latin America](https://www.riotimesonline.com/how-mobile-apps-are-driving-new-forms-of-engagement-and-revenue-in-latin-america/?utm_source=chatgpt.com)  
- **Vantiva (2024)** – [Digital Transformation in Latin America](https://www.vantiva.com/resources/digital-transformation-in-latin-america-5-trends-to-know/?utm_source=chatgpt.com)  


# Segmentación del Mercado

## Segmentación de ciudadanos reportantes

**Segmento 1: Jóvenes ecoactivos**  
Estudiantes y profesionales jóvenes (18-28 años) en zonas urbanas de estratos 3 y 4. Son usuarios intensivos de redes sociales, con alta conciencia ambiental y motivación por el reconocimiento social. Usan la app de forma constante, especialmente en desplazamientos. Valoran la gamificación y suelen influenciar a su círculo social.  

**Segmento 2: Familias responsables**  
Padres y madres de 28-40 años con hijos pequeños en estratos 2 y 3. Están motivados por la seguridad y limpieza del entorno familiar. Usan la app en contextos cotidianos (escuela, parques, rutas escolares). No son usuarios intensivos, pero sí constantes, y valoran la utilidad práctica más que los juegos.  

**Segmento 3: Comerciantes locales**  
Propietarios de pequeños negocios y vendedores (25-45 años, estratos 2 y 3) ubicados en zonas comerciales. Su motivación principal es mantener áreas limpias para atraer clientes. Adoptan la app si ven resultados rápidos y beneficios tangibles.  

**Segmento 4: Ciudadanos sensibilizados ocasionales**  
Adultos (30-50 años, estratos 3 y 4) con conciencia ambiental moderada. Usan la app de forma esporádica cuando la basura afecta directamente su calidad de vida. Necesitan procesos de reporte muy simples y rápidos, y responden mejor a notificaciones de impacto que a dinámicas de juego.  

---

## Segmentación de empresas gestoras

**Segmento 1: Gestores municipales tradicionales**  
Contratistas de alcaldías con 50-200 empleados. Operan bajo esquemas de concesión, con estructuras jerárquicas y presupuestos limitados. Buscan cumplir con indicadores contractuales y evitar sanciones. Son adoptadores lentos, requieren pruebas claras de retorno de inversión y soluciones que se integren fácilmente con sus sistemas actuales.  

**Segmento 2: Empresas privadas innovadoras**  
Compañías de aseo de 20-100 empleados con visión competitiva. Tienen estructuras ágiles, presupuestos de innovación y procesos de decisión más rápidos. Buscan diferenciarse tecnológicamente, ganar contratos y expandirse. Están dispuestas a pagar por soluciones premium que les den ventajas competitivas claras.  

---

## Clientes objetivo

### Público ciudadano  
Residentes urbanos de Colombia entre 18 y 40 años, estratos 2 a 4, con acceso a smartphones Android e internet. Son estudiantes, trabajadores formales, padres de familia y comerciantes locales que valoran la limpieza de su entorno. Usan aplicaciones móviles y redes sociales con frecuencia, y están motivados tanto por el impacto social como por incentivos de gamificación.  

### Público empresarial  
Empresas gestoras de residuos urbanos con 20 a 200 empleados, ubicadas en las principales ciudades de Colombia, con contratos municipales o servicios privados de recolección. Buscan optimizar operaciones, cumplir indicadores de gestión y diferenciarse en licitaciones. Tienen capacidad de inversión en tecnología y necesitan herramientas que reduzcan costos operativos en un 15-25% mientras mejoran cobertura y tiempos de respuesta.  

---

## Buyer persona ciudadano: *Camila Rodríguez*  
- **Edad y contexto:** 29 años, ingeniera industrial, vive en Medellín (estrato 4) con su pareja.  
- **Ingresos:** 3.5 salarios mínimos mensuales.  
- **Psicografía:** Alta conciencia ambiental, motivada por crear un entorno saludable para su futuro familiar. Activa en Instagram y LinkedIn. Se frustra al ver basura en su camino al trabajo.  
- **Comportamiento:** Usa su Android 4-6 horas al día. Necesita una app que le permita reportar en menos de 2 minutos, que confirme recepción y le muestre impacto. Valora elementos de gamificación y rankings sociales.  

## Buyer persona empresa: *Gestiones Urbanas Medellín Ltda.*  
- **Perfil organizacional:** 85 empleados, contratista de aseo en Medellín desde 2015. Gerente: Carlos Henao, ingeniero civil con 15 años de experiencia. Presupuesto anual de $2.8 mil millones.  
- **Desafíos:** Optimizar rutas (actualmente 70% de eficiencia), reducir costos de combustible (35% de gastos) y mejorar gestión de reportes ciudadanos.  
- **Motivación:** Renovar contrato municipal en 2026 mostrando mejoras cuantificables.  
- **Adopción:** Comité de decisión (gerente, jefe de operaciones, contador). Evalúan en 3-6 meses con pilotos y ROI. Dispuestos a pagar $2-5 millones de pesos mensuales por una solución SaaS con ahorro del 20%. Prefieren proveedores locales con soporte técnico y capacitación presencial.  


# Análisis de Competencia  

## Contexto del mercado  
El sector de aplicaciones para gestión colaborativa de residuos se encuentra altamente fragmentado, sin un líder claro que logre integrar de forma completa la relación entre ciudadanos, empresas y gobiernos. La mayoría de soluciones actuales cubren solo partes del problema, lo que abre una oportunidad para una plataforma integral como EcoTrack.  

| Competidor | Fortalezas | Debilidades |
|------------|------------|-------------|
| **Snap Send Solve** | Más de 2 millones de reportes gestionados y alianzas con 300+ autoridades en Australia y Nueva Zelanda. Su modelo B2G les da ingresos estables y respaldo institucional. | Limitación geográfica que los excluye de mercados emergentes. Carecen de IA o gamificación. Su dependencia de gobiernos limita la escalabilidad en contextos con baja capacidad institucional. |
| **Litterati** | Reconocimiento global y base de datos útil para investigación y políticas públicas. Alianzas con universidades y ONGs que aportan credibilidad científica y acceso a grants. | No cuenta con un modelo de negocio sostenible ni con conexión directa con gestores de residuos. Se percibe más como herramienta de investigación que como solución operativa. |
| **Trashy App** | Interfaz sencilla que facilita la adopción y bajos costos operativos gracias a funcionalidades básicas. | Falta de diferenciación y barreras de entrada. Su simplicidad lo hace fácilmente replicable y con baja fidelidad de usuarios. |
| **Apps municipales genéricas** | Respaldo oficial que garantiza acceso a presupuestos públicos e integración con procesos administrativos. | Procesos burocráticos, tiempos de respuesta lentos y mala experiencia de usuario. Dependencia de ciclos políticos que afecta continuidad y financiamiento. |

---

## Estrategias competitivas identificadas  

**Snap Send Solve – Integración institucional**  
Su estrategia se basa en alianzas directas con gobiernos locales, posicionándose como canal oficial de comunicación ciudadano-gobierno. Aunque les da legitimidad, también los hace lentos para expandirse a nuevos mercados por los largos procesos de aprobación.  

**Litterati – Impacto social y datos**  
Su valor está en generar datasets ambientales y apoyar la investigación. Monetizan de forma indirecta a través de grants y partnerships académicos. Aporta mucho a nivel social, pero no genera ingresos recurrentes ni soluciones operativas inmediatas.  

**Apps municipales – Monopolio local**  
Aprovechan su rol como canal oficial único en cada ciudad. Sin embargo, al no enfrentar competencia real ni contar con grandes presupuestos, suelen ofrecer productos limitados técnicamente y poco innovadores.  

---

## Fortalezas y debilidades del ecosistema competitivo  

**Fortalezas**  
- Han validado que existe demanda ciudadana para reportar residuos.  
- Han educado al público sobre la importancia del reporte y seguimiento.  
- Algunos han generado relaciones valiosas con gobiernos y universidades que podrían ser aliados estratégicos para EcoTrack.  
- Sus experiencias dejan aprendizajes sobre implementación y escalabilidad.  

**Debilidades**  
- La fragmentación obliga a los usuarios a usar distintas apps según su ciudad o problema.  
- Ninguna plataforma ha creado efectos de red sostenibles que generen barreras de entrada sólidas.  
- Varios competidores no tienen un modelo de monetización claro, lo que abre espacio para propuestas más robustas.  

---

## Oportunidad de posicionamiento para EcoTrack  
EcoTrack puede diferenciarse como la **primera plataforma integral de gestión colaborativa de residuos** que conecta ciudadanos, empresas y gobiernos en un mismo ecosistema.  

Sus tres pilares de diferenciación son:  
1. **Inteligencia artificial** para clasificación automática de residuos, que reduce costos y mejora eficiencia.  
2. **Gamificación efectiva** que motiva al ciudadano y asegura participación sostenida.  
3. **Arquitectura cloud-native**, diseñada para mercados emergentes con limitaciones de conectividad y dispositivos de gama media.  

La estrategia de entrada es clara:  
- Captar usuarios en Colombia con una experiencia superior y resultados medibles.  
- Formar alianzas con empresas privadas de gestión de residuos que valoren la innovación sobre la burocracia.  
- Construir barreras de entrada a través de un **efecto red bidireccional**: más ciudadanos atraen más empresas, y más empresas generan mejores respuestas que retienen a los ciudadanos.  

---

## Ventaja competitiva sostenible  
EcoTrack puede sostener su ventaja en el tiempo gracias a:  
- **Especialización geográfica:** conocimiento profundo de la realidad latinoamericana.  
- **Integración tecnológica completa:** combinación única de IA, gamificación y gestión empresarial en una sola plataforma.  
- **Modelo de datos abierto:** que aporta valor a gobiernos y universidades sin comprometer la monetización principal.  

Este conjunto de factores le permite proyectarse como la plataforma de referencia en gestión colaborativa de residuos en la región.  



# Producto  

## Descripción del producto  

### ¿Qué es EcoTrack?  
EcoTrack es una plataforma digital integral que combina una aplicación móvil para Android y un panel web para empresas gestoras de residuos. La solución conecta a los ciudadanos que reportan residuos mal dispuestos con las empresas encargadas de recogerlos, usando **inteligencia artificial** para la clasificación automática y **gamificación** para incentivar la participación sostenida.  

### Para quién está diseñada  
- **Usuarios primarios:** Ciudadanos urbanos de Colombia entre 18 y 40 años con smartphones Android, interesados en contribuir a la limpieza de su entorno mediante reportes georreferenciados.  
- **Clientes pagadores:** Empresas gestoras de residuos sólidos urbanos con 20 a 200 empleados operativos, que necesitan optimizar rutas, mejorar tiempos de respuesta y cumplir indicadores de gestión de manera más eficiente.  

### Problema que atiende  
Actualmente existe una desconexión entre ciudadanos que identifican residuos mal dispuestos y empresas que necesitan esa información para actuar. El **52,2% de ciudadanos considera inadecuada la gestión actual de residuos**, mientras que las empresas suelen operar de forma reactiva y sin visibilidad en tiempo real, generando **ineficiencias del 30% en las rutas de recolección**.  

### Funcionalidades esenciales  

**Aplicación móvil**  
- Captura fotográfica con validación de calidad mínima (800x600 px).  
- Geolocalización automática con precisión ±10 metros.  
- Clasificación de residuos en tres categorías mediante IA.  
- Sistema de gamificación con puntos, logros y rankings.  
- Seguimiento en tiempo real del estado de reportes.  
- Notificaciones push con actualizaciones de estado.  

**Panel web empresarial**  
- Dashboard con filtros por ubicación, tipo y prioridad.  
- Mapa interactivo con clustering de incidencias.  
- Asignación de reportes a cuadrillas en campo.  
- Actualización de estados con evidencia fotográfica.  
- Reportes de métricas operativas exportables.  

### Estado actual (MVP – Fase 1)  

**Incluido en el MVP:**  
- App Android funcional con captura, geolocalización y envío básico.  
- Modelo de IA entrenado con **85% de precisión** para clasificación de residuos.  
- Panel web básico para visualizar y gestionar reportes.  
- Infraestructura Firebase capaz de manejar 10.000 usuarios concurrentes.  
- Sistema de gamificación inicial con puntos y ranking simple.  

**Fuera del alcance MVP:**  
- Algoritmos avanzados de optimización de rutas.  
- Integración con sistemas municipales o ERP empresariales.  
- Funcionalidades de analytics predictivo e inteligencia de negocio.  
- Gamificación social avanzada (retos comunitarios, logros complejos).  
- Soporte multiidioma y personalización cultural.  
- APIs públicas para terceros y marketplace ambiental.  

### Requisitos técnicos críticos  
- **Integración obligatoria:** Firebase Authentication, Firestore, Firebase Storage, Firebase Cloud Messaging.  
- **Dependencias externas:** Google Maps API para geocoding y visualización.  
- **Performance:** <2s para carga de reportes, <5s para clasificación con IA.  
- **Infraestructura:** Google Cloud Platform con autoescalado.  
- **Seguridad:** Security Rules de Firebase para control de acceso granular.  

---

## Propuesta de valor  

### Beneficio principal medible  
EcoTrack permite a las empresas reducir hasta un **25% sus costos operativos**, gracias a reportes ciudadanos que optimizan las rutas de recolección. Al mismo tiempo, aumenta la participación ciudadana en la gestión de residuos del **53,1% actual (“regular”) al 80% (“activa”)**, usando gamificación y retroalimentación inmediata sobre el impacto.  

### Comparación con el método actual  
- **Situación actual:** Empresas operan con rutas predefinidas sin visibilidad en tiempo real. Los ciudadanos reportan por llamadas o redes sociales, sin seguimiento ni respuesta, lo que genera frustración y abandono.  
- **Con EcoTrack:** Los reportes llegan clasificados automáticamente con ubicación y prioridad, lo que permite asignar recursos de manera inteligente. Los ciudadanos reciben confirmación inmediata, seguimiento y reconocimiento a través de rankings y puntos.  

### Diferenciador defendible  
- **Integración única:** EcoTrack combina IA, gamificación y gestión empresarial en una sola plataforma. Esto genera efectos de red: más ciudadanos atraen más empresas, y mejor respuesta empresarial atrae más usuarios.  
- **Enfoque en mercados emergentes:** La arquitectura está optimizada para **conectividad limitada y dispositivos Android de gama media-baja**, adaptada a la realidad de América Latina. Este grado de especialización es difícil de replicar por competidores internacionales.  

### Evidencia de credibilidad  
- **Validación técnica:** El modelo de IA ya alcanza un **85% de precisión**, comparable a soluciones empresariales de computer vision.  
- **Demanda del mercado:** El **52,2% de ciudadanos** considera inadecuada la gestión actual de residuos, confirmando la necesidad.  
- **Viabilidad económica:** Empresas gestoras en Colombia manejan presupuestos de **$2-10 mil millones anuales**, con hasta un 35% destinado a costos operativos optimizables.  
- **Adopción tecnológica:** Más del **73% de colombianos posee un smartphone**, con creciente adopción en todos los rangos de edad, lo que confirma la accesibilidad al mercado.  

### ¿Por qué elegir EcoTrack primero?  
EcoTrack ofrece el único **ROI inmediato y medible**: reducción del 25% en costos en 6 meses y aumento de la participación ciudadana activa al 80%. Los competidores obligan a invertir en múltiples soluciones sin integración, mientras EcoTrack entrega un ecosistema completo en **30 días**, con soporte local en español y acompañamiento técnico cercano.  


## Ciclo de vida del producto  

### Fase 1: Introducción (Meses 1-12)  
**Objetivos:** Validar el encaje producto-mercado, llegar a 5.000 usuarios activos mensuales y cerrar al menos 3 alianzas piloto con empresas gestoras en Medellín.  

**Métricas clave:**  
- Retención de usuarios a 30 días: >40%  
- Tiempo promedio de resolución de reportes: <48 horas  
- Precisión de la IA en clasificación: >85%  
- Net Promoter Score (NPS) ciudadanos: >30  

**Criterios para pasar a Fase 2:** 500 reportes procesados al mes, tasa de resolución >70%, ingresos recurrentes de $5.000 USD mensuales y feedback positivo de las empresas piloto.  

---

### Fase 2: Crecimiento (Años 2-3)  
**Objetivos:** Expandirse a nivel nacional en las principales ciudades (Bogotá, Cali, Barranquilla y Medellín), alcanzar 25.000 usuarios activos y consolidar 15 partnerships empresariales.  

**Métricas clave:**  
- Ingresos recurrentes mensuales (MRR): $25.000 USD  
- CAC (costo de adquisición de usuario ciudadano): <$2 USD  
- Lifetime Value de empresas gestoras: >$15.000 USD  
- Tiempo de implementación empresarial: <30 días  

**Criterios para pasar a Fase 3:** >2% de penetración en ciudades operativas, márgenes brutos >70% y churn rate empresarial <10% anual.  

---

### Fase 3: Madurez (Años 4-5)  
**Objetivos:** Expandirse regionalmente a México y Chile, diversificar servicios y consolidarse como la plataforma líder en gestión colaborativa de residuos en Latinoamérica.  

**Métricas clave:**  
- Revenue Run Rate: $2M USD anuales  
- Market share en ciudades principales: >15%  
- NPS empresarial: >50  
- Recuperación del CAC: <12 meses  

---

### Política de actualizaciones y soporte  

**Aplicación móvil**  
- Releases menores cada 4 semanas con mejoras incrementales.  
- Releases mayores cada 6 meses con nuevas funcionalidades clave.  
- Hotfixes críticos en <48 horas para incidencias de seguridad o rendimiento.  

**Soporte técnico**  
- **Nivel 1:** Chat en vivo para ciudadanos, respuesta <2 horas.  
- **Nivel 2:** Soporte dedicado para empresas gestoras, respuesta <4 horas.  
- **Nivel 3:** Soporte especializado para integraciones, respuesta <24 horas.  

---

### Riesgos de obsolescencia y estrategia de evolución  

**Riesgos identificados:**  
- **Tecnológico:** avances en modelos de IA que superen la precisión actual.  
- **Regulatorio:** cambios en normativas municipales que afecten la operación.  
- **Competitivo:** entrada de grandes players tecnológicos con mayores recursos.  
- **Mercado:** consolidación de empresas gestoras que reduzca la base de clientes potenciales.  

**Estrategia de evolución:**  
- **Años 2-3:** migración a arquitectura de microservicios para mayor escalabilidad.  
- **Años 3-4:** integración de IoT y blockchain para trazabilidad de residuos.  
- **Años 4-5:** evolución hacia una plataforma de economía circular con marketplace de servicios ambientales.  

---

### Criterios de retiro del producto  
Si después de 18 meses no se logran las métricas mínimas de tracción (1.000 usuarios activos mensuales y $10.000 USD en MRR), o si el costo de adquisición de cliente supera 3 veces el lifetime value por más de 12 meses consecutivos, se activará un plan de cierre ordenado. Este incluirá migración de datos a partners estratégicos y devolución proporcional de pagos anticipados a empresas.  



# Implementación  

## Cronograma por fases  

**Fase 1: Desarrollo MVP (Enero – Junio 2025)**  
- **Duración:** 6 meses  
- **Responsables:** Miguel Villegas (backend) y Juan Ignacio Lotero (frontend), con apoyo de Juan Esteban Zuluaga (QA)  
- **Entregables clave por sprint:**  
  - Sprints 1-2 (15 Ene – 15 Feb): App Android con captura fotográfica y geolocalización.  
  - Sprints 3-4 (16 Feb – 15 Mar): Microservicio de IA con 85% de precisión en clasificación.  
  - Sprints 5-6 (16 Mar – 15 Abr): Integración app-backend con envío de reportes en <5 segundos.  
  - Sprints 7-8 (16 Abr – 15 May): Panel web básico para empresas gestoras.  
  - Sprints 9-10 (16 May – 15 Jun): Testing integral y despliegue en producción (Google Play + panel web).  

---

## Hitos clave  

- **Hito 1: MVP funcional desplegado (15 Junio 2025)**  
  App publicada en Google Play (>100 descargas) y panel web operativo con uptime >99%.  

- **Hito 2: Primera empresa gestora pagadora (31 Agosto 2025)**  
  Contrato firmado por $1.5M COP/mes durante 6 meses, procesando al menos 50 reportes mensuales.  

- **Hito 3: Tracción ciudadana sostenible (31 Octubre 2025)**  
  Alcanzar 1.000 usuarios activos/mes con retención >40% y NPS >30.  

- **Hito 4: Break-even operativo (31 Marzo 2026)**  
  Ingresos recurrentes >$8.000 USD/mes, gastos operativos ≤$8.000 USD/mes, flujo de caja positivo por 3 meses.  

- **Hito 5: Validación de escalabilidad (31 Agosto 2026)**  
  Procesar 10.000 reportes/mes con latencia <2s y uptime >99.9%, con al menos 10 empresas gestoras activas.  

---

## Recursos necesarios  

### Recursos humanos  

**Equipo core (Meses 1-12):**  
- Miguel Villegas (Backend Developer, 40h/semana) – Arquitectura cloud, APIs, microservicio IA.  
- Juan Ignacio Lotero (Frontend Developer, 40h/semana) – App Android y panel web.  
- Juan Esteban Zuluaga (QA/Operations, 30h/semana) – Testing, despliegue y soporte inicial.  

**Competencias críticas:**  
- Backend: Node.js/TypeScript, GCP, Firebase, APIs REST.  
- Frontend: Flutter/Kotlin Android, React, UX/UI.  
- QA: testing automatizado, metodologías ágiles, documentación.  
- ML: Python, TensorFlow/PyTorch, computer vision (outsourcing aceptable).  

**Expansión equipo (Meses 13-24):**  
- Desarrollador Full-Stack Senior.  
- Especialista en Growth Marketing.  
- Customer Success Manager.  

---

### Infraestructura y herramientas  

**Tecnología core:**  
- Google Cloud Platform: $500–2.000 USD/mes según escala.  
- Firebase (Auth, Firestore, Storage, FCM).  
- Google Play Store: $25 de registro + 30% comisión.  
- Dominio y SSL: $50/año.  
- Herramientas de desarrollo (GitHub, VSCode, Android Studio).  

**Servicios externos:**  
- Modelo de IA pre-entrenado: $1.000–5.000 USD + $0.01–0.05 por imagen procesada.  
- Google Maps API: $0.005–0.02 por request.  
- SendGrid/Twilio: $50–200 USD/mes.  

**Infraestructura deseable (escala):**  
- Analytics (Mixpanel/Amplitude): $100–500 USD/mes.  
- Monitoring avanzado (DataDog): $200–1.000 USD/mes.  
- CDN global (CloudFlare): $200–500 USD/mes.  

---

### Presupuesto operativo estimado  

- **Meses 1-6 (Desarrollo MVP):** $21.000 USD (salarios, infraestructura y legal).  
- **Meses 7-12 (Validación):** $29.000 USD (salarios, infraestructura y marketing inicial).  
- **Meses 13-24 (Escalamiento):** $104.000 USD (equipo ampliado, infraestructura y ventas).  

---

### Supuestos críticos y planes de respaldo  

1. **Disponibilidad del equipo core (40h/semana).**  
   - *Riesgo:* pérdida de un miembro clave.  
   - *Plan:* outsourcing temporal ($10.000 USD) + documentación rigurosa.  

2. **Escalabilidad de costos cloud.**  
   - *Riesgo:* costos por usuario >$0.50/mes.  
   - *Plan:* migración a microservicios y optimización de arquitectura.  

3. **Precisión de IA (85%).**  
   - *Riesgo:* bajo desempeño del modelo afecta adopción empresarial.  
   - *Plan:* presupuesto extra ($15.000 USD) para etiquetado manual y consultoría ML.  

4. **Ciclo de ventas de 3-6 meses.**  
   - *Riesgo:* demoras >12 meses por resistencia organizacional.  
   - *Plan:* modelo freemium empresarial + enfoque en cooperativas pequeñas como primer segmento.  



# Diseño de Casos de Pruebas Funcionales


## Criterios de aceptación (resumen formal)

**HU-04 – Captura de fotografía**
- **Given** la app instalada y permisos de cámara concedidos, **when** el usuario toma una foto desde la cámara integrada, **then** la imagen se captura con **resolución ≥ 800×600 px**.
- **Given** se intenta cargar una imagen con menor resolución, **then** la app debe impedir el envío y solicitar una nueva captura válida.

**HU-05 – Obtención automática de ubicación**
- **Given** permisos de ubicación activos, **when** se solicita la ubicación, **then** el sistema registra **precisión ±20 m**.
- **Given** no hay permisos o señal, **then** la app solicita permiso o permite **ingreso manual** de la ubicación.

**HU-08 – Envío del reporte**
- **Given** hay foto válida, ubicación y clasificación, **when** el usuario envía, **then** se confirma con **mensaje + código de reporte** y el backend recibe **todos los datos en un único payload**.
- **Then** el tiempo de **carga del reporte < 2 s** y **respuesta total < 5 s** (alineado a requisitos de performance del MVP).

**HU-09 – Visualizar reportes asignados**
- **Given** un usuario empresa autenticado, **when** abre el panel, **then** puede **filtrar por estado, prioridad y tipo**, y ver **foto, ubicación y clasificación** en mapa o lista.

**HU-10 – Actualizar estado de reporte**
- **Given** un reporte existente, **when** cambia el estado a **abierto / asignado / en curso / recogido**, **then** se guarda **fecha y usuario** del cambio y el ciudadano ve la actualización.

---

## Casos de prueba (CP)

> Estado de ejecución: ☑ Ejecutado / ✖ Falló.

### HU-04 – Captura de fotografía

**CP-04-01 | Captura válida desde cámara (positivo)**  
- **Precondición:** App instalada (Android 8.0+), permisos de cámara otorgados.  
- **Pasos:** Abrir “Nuevo reporte” → Tocar “Capturar foto” → Tomar foto.  
- **Datos:** Foto en condiciones normales.  
- **Resultado esperado:** Imagen guardada **≥ 800×600 px**; vista previa visible; botón “Continuar” habilitado.  
- **Estado:** ☑

**CP-04-02 | Permisos de cámara denegados (negativo)**  
- **Pasos:** Denegar permiso; intentar capturar.  
- **Resultado esperado:** Diálogo del sistema solicitando permiso; enlace a ajustes.   
- **Estado:** ☑

---

### HU-05 – Obtención automática de ubicación

**CP-05-01 | GPS con precisión adecuada (positivo)**  
- **Precondición:** Permisos de ubicación “Mientras se usa la app”.  
- **Pasos:** Abrir “Nuevo reporte” → Esperar adquisición de GPS.  
- **Resultado esperado:** Coordenadas con **precisión ≤ ±20 m**; indicador “Ubicación lista”.  
- **Estado:** ☑

**CP-05-02 | Solicitud de permisos o modo manual (alterno)**  
- **Pasos:** Permisos desactivados → intentar ubicar.  
- **Resultado esperado:** Solicitud de permiso o habilitar **entrada manual** (mapa/pin o dirección).  
- **Estado:** ☑

---

### HU-08 – Envío del reporte

**CP-08-01 | Envío E2E exitoso (positivo)**  
- **Precondición:** Foto válida (HU-04), ubicación válida/manual (HU-05), clasificación autogenerada.  
- **Pasos:** Tocar “Enviar”.  
- **Resultado esperado:** **HTTP 200/201**; confirmación en la app con **código de reporte**; en backend (Firestore/API) un **único documento/payload** con {fotoURL, lat, lng, precisión, clasificación, timestamp, userId}.  
- **Performance:** **Carga < 2 s**, **respuesta total < 5 s**.  
- **Estado:** ☑

---

### HU-09 – Visualizar reportes asignados (panel empresa)

**CP-09-01 | Listado o mapa con filtros (positivo)**  
- **Precondición:** Empresa autenticada; base con ≥10 reportes.  
- **Pasos:** Abrir panel → Aplicar filtros por **estado/ prioridad/tipo**.  
- **Resultado esperado:** Lista y mapa reflejan filtros; cada reporte muestra **foto, ubicación, clasificación**.  
- **Evidencia:** 
- **Estado:** ☐

**CP-09-02 | Sin resultados para filtro (negativo-controlado)**  
- **Pasos:** Filtro sin coincidencias.  
- **Resultado esperado:** Estado vacío informativo (“Sin reportes para este filtro”).  
- **Evidencia:** 
- **Estado:** ☐

---

### HU-10 – Actualizar estado de reporte

**CP-10-01 | Cambio de estado con auditoría (positivo)**  
- **Precondición:** Reporte existente.  
- **Pasos:** Cambiar estado **abierto → asignado → en curso → recogido**.  
- **Resultado esperado:** Estado actualizado; se registran **fecha/hora** y **usuario**; el ciudadano ve el cambio (push o dentro de la app).  
- **Evidencia:** Historial del reporte (panel) + notificación en móvil.  
- **Estado:** ☐

**CP-10-02 | Transiciones inválidas (negativo)**  
- **Pasos:** Intentar salto inválido (p. ej., *recogido → abierto*).  
- **Resultado esperado:** Bloqueo con mensaje “Transición no permitida”.  
- **Evidencia:** Capturas + logs.  
- **Estado:** ☐

---

## Ejecución de pruebas y reporte de errores

- **Evidencias requeridas por CP:**
 
![IMG_0641](https://github.com/user-attachments/assets/c6d8bb68-2e31-43dc-8a10-84d52ff030b5)

![IMG_0639](https://github.com/user-attachments/assets/15f367ff-6dd5-42aa-afe5-eade7679e21d)

![IMG_0290(1)](https://github.com/user-attachments/assets/0d9b491c-9a0c-4309-ba8c-fbd3f7f66ddb)

![IMG_0245](https://github.com/user-attachments/assets/844a9117-f95a-4107-a05e-ce5cb3284faf)

![IMG_0640](https://github.com/user-attachments/assets/a71dc433-3853-4144-8c80-d5d92c1049d7)

![IMG_0638](https://github.com/user-attachments/assets/511a7593-05c2-4c74-a2c2-600f96e6a67a)

![IMG_0642](https://github.com/user-attachments/assets/6db3f316-afab-426b-91f8-8633bfe9d547)


- **Registro de bugs:**  
Al ir programando la aplicación, y realizando los casos de prueba descritos arriba, incurrimos en varios bugs, errores y problemas que dificultaron un poco la continuación del proyecto, pero que al final pudimos resolver adecuadamente. 

1. En cuanto a la HU-4 de la captura de fotografía, tuvimos varios obstáculos, ya que primero usabamos unas "bibliotecas" o dependencias que utilizaban la cámara nativa de Android, pero con una calidad muy mala y un "aspect ratio" raro que hacía que las imágenes se vieran distorsionadas. Sin embargo, ya luego procedimos a diseñar nuestra propia pantalla de cámara que solucionó todos los problemas que estabamos teniendo.


2. En cuanto a la HU-5 de la obtención automática de la ubicación, acá también encontramos ciertos problemas, dependiendo de los servicios de ubicación que usaramos e, incluso, nos tocó ajustar la exactitud del gps para que cumnpliera con los criterios de aceptación. Sin embargo, pudimos resolver el problema al final.
![IMG_0245](https://github.com/user-attachments/assets/d379eda7-e3c1-4add-a29a-4cc7d845f425)

 
3. En relación con la HU-8 del envío del reporte, tuvimos varios inconvenientes y problemas: primero, a pesar de que habíamos creado la base de datos y un servidor del backend, los reportes no estaban siendo enviados a la BD exitósamente. Tuvimos dos errores diferentes en este caso de prueba, pero ambos pudieron ser solucionados.
![IMG_0637](https://github.com/user-attachments/assets/f477be4e-6819-4fbd-b005-29ca5b168248)

![IMG_0273(2)](https://github.com/user-attachments/assets/e133ed35-d0a9-49de-9f33-0a391fc948d3)



---

# Estándar de Nombramiento
## Dart Official Style Guide
Se encuentra en el siguiente enlace: https://dart.dev/effective-dart/style

### Justificación del uso del estándar de nombramiento oficial de Dart

En el desarrollo de este proyecto con Flutter y Dart se adoptó el estándar de nombramiento oficial definido en la guía de estilo de Dart. Esta decisión se justifica en los siguientes aspectos:

- **Consistencia y legibilidad:**
Seguir un estándar unificado garantiza que todas las clases, variables, métodos y constantes mantengan una nomenclatura clara y predecible. Esto facilita la lectura del código, su comprensión y el trabajo colaborativo entre desarrolladores.

- **Buenas prácticas recomendadas por la comunidad:**
El estándar de Dart es el mismo que se aplica en los paquetes oficiales de Flutter y en la mayoría de librerías de la comunidad. Adoptarlo asegura que el proyecto esté alineado con las prácticas reconocidas y probadas en la industria.

- **Mantenibilidad y escalabilidad:**
Un código con nombres consistentes es más fácil de mantener y refactorizar. Además, en proyectos grandes o en equipos con múltiples integrantes, este estándar evita confusiones y errores derivados de estilos de nombramiento dispares.

- **Compatibilidad con herramientas y análisis estático:**
Herramientas como dart analyze y linters automáticos ya están diseñados para evaluar el cumplimiento del estilo oficial. Seguir el estándar permite detectar problemas de manera temprana y mantener la calidad del código.

- **Profesionalismo y documentación:**
Usar un estilo reconocido incrementa la profesionalidad del proyecto y facilita la documentación, ya que los ejemplos en guías y tutoriales oficiales utilizan las mismas convenciones.

En conclusión, adoptar el estándar de nombramiento oficial de Dart no solo mejora la calidad técnica del código, sino que también fortalece la colaboración, la escalabilidad y la sostenibilidad del proyecto a largo plazo.


# Análisis estático de código — EcoTrack

## 1) Herramientas utilizadas

- **flutter_lints**  
  Conjunto oficial de reglas de estilo mantenido por Google/Flutter. Aplica convenciones de **Effective Dart** y asegura consistencia en nombres, documentación y buenas prácticas.

- **dart analyze / flutter analyze**  
  Motor de análisis estático incluido en Dart y Flutter. Detecta errores de compilación, warnings y posibles problemas antes de ejecutar la aplicación.

- **dart format**  
  Formateador oficial que asegura un estilo uniforme en todo el proyecto (indentación, saltos de línea, longitud de línea). Se integra con los IDEs y evita discusiones sobre formato en los PRs.

- **dart fix / flutter fix**  
  Herramienta de corrección automática que aplica sugerencias del analizador y facilita migraciones de API. Reduce trabajo manual y acelera la adopción de nuevas prácticas.

- **import_sorter**  
  Organiza automáticamente las declaraciones `import` por tipo (dart, package, relative) y elimina duplicados. Esto mantiene los archivos ordenados y facilita la lectura del código.

- **dart_code_metrics (DCM)**  
  Proporciona métricas avanzadas de calidad (complejidad ciclomática, mantenibilidad, anidamiento, parámetros por método). Genera reportes HTML que ayudan a identificar *hotspots* y a priorizar refactors.

---

## 2) Justificación de las herramientas

- **flutter_lints + dart analyze**:  
  Elegimos estas herramientas porque son el **estándar oficial** de la comunidad Flutter/Dart. Su mantenimiento directo por parte de Google asegura compatibilidad a largo plazo y actualizaciones alineadas con nuevas versiones del SDK. Además, aplican reglas de estilo claras (naming, documentación, const correctness), lo que facilita que el código sea consistente y entendible por cualquier desarrollador que se incorpore al equipo.

- **dart format + import_sorter**:  
  Estas herramientas garantizan **consistencia visual y estructural** en el código. Un formateo automático elimina la necesidad de discusiones subjetivas sobre estilo en los *code reviews* y acelera el flujo de trabajo. Import Sorter, en particular, resuelve un problema común en equipos grandes: mantener los imports ordenados y libres de duplicados.

- **dart fix**:  
  Su valor está en la **automatización de correcciones**. En lugar de perder tiempo resolviendo manualmente advertencias y sugerencias, `dart fix` aplica cambios de forma segura y validada por la comunidad. Esto incrementa la productividad y reduce errores humanos.

- **dart_code_metrics**:  
  Complementa el análisis tradicional al proporcionar **indicadores cuantitativos** de la calidad del código. Estas métricas permiten anticipar problemas de mantenibilidad y complejidad, facilitando la toma de decisiones informadas en refactors. Elegimos DCM sobre alternativas como SonarQube o CodeClimate porque es **ligera, fácil de integrar** y está orientada al ecosistema Dart/Flutter.

En conjunto, estas herramientas no solo aseguran que el código compile sin errores, sino que además **mantienen altos estándares de calidad, legibilidad y mantenibilidad**, contribuyendo a la escalabilidad del proyecto y a la eficiencia del equipo.

---

## 3) Resumen ejecutivo

EcoTrack implementa un sistema integral de **análisis estático de código** que combina herramientas oficiales y de la comunidad Flutter/Dart. El objetivo es garantizar que nuestro código sea **consistente, seguro, mantenible y alineado con las mejores prácticas**.  

El sistema se apoya en `flutter_lints` y `dart analyze` para aplicar estándares oficiales, complementados por `dart format`, `dart fix` e `import_sorter` para mantener un estilo uniforme y aplicar correcciones automáticas. Además, `dart_code_metrics` nos permite monitorear métricas de calidad y complejidad, generando reportes visuales que facilitan la toma de decisiones técnicas.  

Gracias a esta estrategia, el equipo logra:  
- **Código legible y homogéneo**, independientemente del autor.  
- **Prevención temprana de errores** antes de llegar a producción.  
- **Productividad mejorada** al automatizar formato y correcciones.  
- **Visibilidad de calidad** mediante métricas y reportes.  
- **Escalabilidad y mantenibilidad** a largo plazo, incluso con la incorporación de nuevos desarrolladores.  

En resumen, el análisis estático en EcoTrack no solo cumple con requisitos académicos y técnicos, sino que también aporta un **valor real al ciclo de vida del software**, reduciendo deuda técnica y mejorando la colaboración del equipo.

# Estrategia de Branching
Utilizamos una especie de modificación o versión alternativa del Git Branching. En donde tenemos una rama Main, una rama Dev y una rama para cada uno de los miembros del equipo: Juan Esteban, Juan Ignacio y Miguel. La idea de esta estrategia es que cada uno de los miembros del equipo trabaje en su rama desarrollando las HU que tiene asignadas; luego, una vez terminen su parte, deben hacer el merge desde la rama dev, donde la idea es que esté todo lo que se haga termine en la dev para poder probar todas las funcionalidades desde ahí; ya, una vez se hayan resuelto todos los errores y se tenga todo listo, se pasa a la rama main.