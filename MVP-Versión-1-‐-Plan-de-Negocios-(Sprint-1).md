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

## Objetivos a Corto y Largo Plazo
### Objetivos a Corto Plazo (12-24 meses)
**Desarrollo y Lanzamiento del MVP:** EcoTrack completará el desarrollo de su aplicación móvil con funcionalidades core de captura fotográfica, clasificación automática mediante inteligencia artificial y sistema de reportes integrado. Durante los primeros 18 meses, la empresa se enfocará en lanzar la aplicación en el mercado colombiano, comenzando con una fase piloto en Medellín que incluya 100 usuarios beta y al menos 3 empresas gestoras de residuos como socios estratégicos. El objetivo es procesar 500 reportes mensuales con una tasa de resolución del 70% y alcanzar 5,000 descargas en Google Play Store.

**Consolidación Técnica y Operativa:** La empresa establecerá su infraestructura tecnológica robusta en Google Cloud Platform con capacidad para manejar 10,000 usuarios concurrentes, mientras optimiza su modelo de inteligencia artificial para alcanzar una precisión mínima del 85% en la clasificación de residuos. Simultáneamente, EcoTrack desarrollará su modelo de ingresos a través de suscripciones empresariales, con la meta de generar $5,000 USD en ingresos mensuales recurrentes al final del primer año y establecer las bases operativas para expansión nacional.

**Expansión Nacional:** Durante el segundo año, EcoTrack expandirá sus operaciones a las principales ciudades colombianas incluyendo Bogotá, Cali y Barranquilla, con el objetivo de alcanzar 25,000 usuarios registrados y 8,000 usuarios activos mensuales. Esta expansión incluye el establecimiento de partnerships con 15 empresas gestoras a nivel nacional, el procesamiento de 2,500 reportes mensuales y la generación de $25,000 USD en ingresos mensuales recurrentes, posicionando a la empresa para su primera ronda de inversión seed.

### Objetivos a Largo Plazo (3-5 años)
**Expansión Regional Latinoamericana:** EcoTrack se consolidará como la plataforma líder de gestión colaborativa de residuos en Latinoamérica mediante su expansión a México y Chile como mercados prioritarios, estableciendo operaciones locales en al menos 3 países de la región. La empresa alcanzará 500,000 usuarios registrados y 150,000 usuarios activos mensuales, procesando 50,000 reportes mensuales a través de una red de más de 200 empresas gestoras asociadas, generando un impacto mensurable en la limpieza urbana de más de 50 ciudades latinoamericanas.

**Diversificación Tecnológica y de Servicios:** La compañía desarrollará capacidades tecnológicas avanzadas incluyendo visión computacional para estimación de volumen de residuos, algoritmos de optimización de rutas con machine learning e integración de tecnologías emergentes como realidad aumentada e Internet of Things para contenedores inteligentes. Paralelamente, EcoTrack diversificará sus fuentes de ingresos lanzando servicios de consultoría en gestión de residuos urbanos, productos de inteligencia de mercado basados en datos agregados y un marketplace de servicios ambientales, alcanzando $200,000 USD en ingresos mensuales recurrentes.

**Consolidación como Plataforma de Impacto:** EcoTrack se posicionará como la empresa de referencia en gestión colaborativa de residuos capturando el 15% del mercado direccionable serviceable en sus países objetivo, procesando 1 millón de reportes anuales y facilitando la recolección de 100,000 toneladas de residuos. La empresa alcanzará $2 millones USD en ingresos anuales recurrentes, completará su Serie A de $2-5 millones USD para acelerar expansión internacional, y establecerá un programa de impacto social que genere empleos directos e indirectos para más de 1,000 personas mientras educa ambientalmente a 100,000 estudiantes a través de sus iniciativas comunitarias.

# Descripción del Negocio
## Historia y Antecedentes
EcoTrack nació en 2025 como respuesta directa a la problemática observada por sus fundadores durante sus estudios de ingeniería en Medellín, donde constataron la desconexión entre ciudadanos que identifican problemas de residuos sólidos y las empresas encargadas de su recolección. El proyecto surgió inicialmente como una iniciativa académica cuando el equipo fundador - Miguel Villegas, Juan Esteban Zuluaga y Juan Ignacio Lotero - identificaron que muchas ciudades latinoamericanas carecían de mecanismos efectivos para el reporte y seguimiento de residuos mal dispuestos.


La idea evolucionó significativamente cuando el equipo reconoció que el problema no era solo la falta de comunicación, sino también la ausencia de incentivos para la participación ciudadana y la ineficiencia en la clasificación manual de reportes. Esta observación los llevó a integrar inteligencia artificial para clasificación automática de residuos y elementos de gamificación para motivar la participación sostenida de los usuarios.

## Misión y Visión
**Misión:** Facilitar la gestión colaborativa de residuos sólidos urbanos mediante una plataforma tecnológica que conecta ciudadanos y empresas gestoras, utilizando inteligencia artificial para optimizar la clasificación y gamificación para incentivar la participación comunitaria, creando ciudades más limpias y sostenibles.

**Visión:** Convertirnos en la plataforma líder de gestión colaborativa de residuos en Latinoamérica, transformando la manera como las comunidades urbanas abordan los desafíos ambientales y estableciendo un nuevo estándar de participación ciudadana en la sostenibilidad urbana que pueda replicarse globalmente.

## Valores
**Transparencia:** Mantenemos comunicación abierta y honesta con todos nuestros stakeholders - ciudadanos, empresas gestoras y gobiernos locales - proporcionando información clara sobre el estado de reportes, tiempos de respuesta y impacto generado. Creemos que la transparencia es fundamental para construir confianza en un sistema que depende de la participación voluntaria de la comunidad.

**Impacto Social:** Priorizamos el beneficio colectivo sobre el individual, diseñando cada funcionalidad y decisión comercial con el objetivo primario de generar un impacto positivo medible en la limpieza urbana y la calidad de vida comunitaria. Nuestro éxito se mide tanto en métricas financieras como en toneladas de residuos gestionadas y ciudades impactadas positivamente.

**Accesibilidad:** Desarrollamos tecnología inclusiva que puede ser utilizada efectivamente por personas de diferentes niveles socioeconómicos, educativos y tecnológicos. Esto se refleja en nuestras decisiones de diseño, desde la optimización para dispositivos de gama media hasta la simplicidad de la interfaz de usuario y el soporte para conectividad limitada.

**Innovación Responsable:** Implementamos tecnologías avanzadas como inteligencia artificial y cloud computing, pero siempre con consideración cuidadosa de sus implicaciones éticas, ambientales y sociales. Innovamos no por el avance tecnológico en sí mismo, sino para resolver problemas reales de manera más eficiente y sostenible.

**Colaboración:** Reconocemos que la gestión de residuos es un desafío sistémico que requiere cooperación entre múltiples actores. Fomentamos partnerships estratégicos, compartimos datos para investigación académica y políticas públicas, y diseñamos nuestra plataforma para facilitar la coordinación entre ciudadanos, empresas y gobiernos locales.

# Análisis del Mercado
## Investigación del Mercado 
### Panorama General del Sector
El mercado de gestión de residuos en América Latina alcanzó un valor estimado de USD 103,35 mil millones en 2024, con proyecciones de crecimiento a una TCAC del 5,20% entre 2025 y 2034 para alcanzar los USD 171,58 mil millones en 2034. Este crecimiento está impulsado por el rápido crecimiento demográfico y económico, el aumento de la industrialización, la infraestructura inadecuada de gestión de residuos y las iniciativas gubernamentales de apoyo.

### Datos Críticos de la Problemática Regional
**Generación y Disposición de Residuos:**

* El promedio regional de generación per cápita de Residuos Sólidos Urbanos (RSU) es de 0,9 kg/hab/día
* Un tercio de todos los residuos urbanos generados en América Latina y el Caribe termina en basurales a cielo abierto o en el medio ambiente
* Cada día 145.000 toneladas de residuos son dispuestos inadecuadamente, equivalente a los desechos generados por el 27% de la población regional (170 millones de personas)

**Participación Ciudadana:**
Estudios específicos revelan deficiencias significativas en la participación ciudadana: el 52,2% de ciudadanos considera que la gestión de residuos se ejecuta de forma inapropiada, y el 53,1% percibe una participación ciudadana regular, evidenciando la necesidad crítica de mecanismos efectivos de participación como los que propone EcoTrack.

### Tendencias del Mercado
**Crecimiento Proyectado:**

* La generación de residuos sólidos urbanos aumentará de 2.100 millones de toneladas en 2023 a 3.800 millones de toneladas en 2050
* Se espera que la región genere más de 671.000 t/día de residuos urbanos en 2050, frente a las 541.000 t/día que se producían en 2014

**Digitalización y Conciencia Ambiental:**

* Las campañas de concienciación pública y las iniciativas educativas están ayudando a promover prácticas responsables de eliminación de residuos
* Mayor concienciación sobre los riesgos medioambientales y sanitarios asociados a la eliminación inadecuada de residuos está influyendo en las perspectivas del mercado

**Fuentes:** Informes de Expertos (2024), UNEP Perspectiva Mundial 2024, BID (2015), MQRInvestigar (2024)

## Segmentación del Mercado
### Segmentación de Ciudadanos Reportantes - EcoTrack

**Segmento A1: "Eco-Activistas Jóvenes"**

Los Eco-Activistas Jóvenes son estudiantes universitarios y recién graduados de 18 a 28 años que viven en zonas urbanas centrales. Pertenecen principalmente a estratos socioeconómicos 3 y 4, son usuarios intensivos de redes sociales y aplicaciones móviles, y tienen una alta conciencia ambiental. Están motivados por el reconocimiento social y la gamificación, reportando residuos tanto por convicción ambiental como por competir en rankings. Tienden a usar la aplicación de forma regular, especialmente durante desplazamientos en transporte público, y son influencers naturales que pueden generar adopción viral entre sus pares.

**Segmento A2: "Padres de Familia Responsables"**

Los Padres de Familia Responsables son adultos de 28 a 40 años con hijos menores, residentes de barrios familiares en estratos 2 y 3. Trabajan en empleos formales y están preocupados por la seguridad y limpieza del entorno donde crecen sus hijos. Su motivación principal es crear un ambiente más saludable para sus familias y dar el ejemplo de responsabilidad cívica. Reportan residuos principalmente en rutas escolares, parques y zonas recreativas durante fines de semana. Son usuarios constantes pero no intensivos, valorando más la funcionalidad práctica que los elementos de gamificación.

**Segmento A3: "Comerciantes Locales Interesados"**

Los Comerciantes Locales Interesados son propietarios de pequeños negocios y vendedores ambulantes de 25 a 45 años ubicados en zonas comerciales y mercados populares. Pertenecen a estratos 2 y 3, tienen educación secundaria o técnica, y ven la limpieza del entorno como fundamental para atraer clientes a sus establecimientos. Reportan residuos principalmente en sus áreas de trabajo y rutas comerciales, motivados por el beneficio económico indirecto de mantener zonas comerciales atractivas. Son adoptadores pragmáticos que necesitan ver resultados rápidos y tangibles para mantener el uso de la aplicación.

**Segmento A4: "Ciudadanos Ocasionales Sensibilizados"**

Los Ciudadanos Ocasionales Sensibilizados son trabajadores adultos de 30 a 50 años con conciencia ambiental moderada pero sin activismo previo. Viven en barrios residenciales de estratos 3 y 4, tienen empleos estables y rutinas establecidas. Su uso de la aplicación es esporádico, activándose principalmente cuando encuentran situaciones de residuos que afectan directamente su calidad de vida o la de su vecindario. Necesitan interfaces muy simples y procesos de reporte extremadamente rápidos, ya que no están dispuestos a invertir tiempo significativo en la actividad de reporte. Responden mejor a notificaciones sobre el impacto de sus reportes que a elementos de gamificación.

### Segmentación de Empresas Gestoras - EcoTrack

**Segmento B1: "Gestores Municipales Tradicionales"**

Los Gestores Municipales Tradicionales son empresas contratistas de alcaldías con 50 a 200 empleados que operan bajo esquemas de concesión municipal. Tienen estructuras organizacionales jerárquicas, procesos establecidos y limitaciones presupuestarias estrictas. Su principal motivación es cumplir con indicadores contractuales municipales y evitar multas por incumplimiento. Son adoptadores lentos de tecnología, requieren demostraciones claras de ROI y aprobaciones burocráticas extensas. Necesitan soluciones que se integren con sus sistemas existentes y que demuestren mejoras inmediatas en métricas de cobertura y tiempos de respuesta.

**Segmento B2: "Empresas Privadas Innovadoras"**

Las Empresas Privadas Innovadoras son compañías de aseo con 20 a 100 empleados que buscan diferenciarse competitivamente a través de tecnología y servicio superior. Tienen estructuras más ágiles, presupuestos dedicados a innovación y libertad para tomar decisiones rápidas de inversión. Están motivadas por ganar nuevos contratos municipales y expandir su participación de mercado mediante propuestas técnicas superiores. Son adoptadores tempranos de tecnología, dispuestas a pagar precios premium por soluciones que les proporcionen ventajas competitivas claras y les permitan presentar ofertas más atractivas en licitaciones públicas.

## Clientes Objetivo
### Público Objetivo Ciudadanos
El público objetivo ciudadano de EcoTrack está compuesto por residentes urbanos de Colombia de 18 a 40 años, pertenecientes a estratos socioeconómicos 2, 3 y 4, con acceso a smartphones Android y conectividad regular a internet. Este segmento incluye estudiantes universitarios, trabajadores formales, padres de familia y comerciantes locales que comparten una preocupación moderada a alta por el bienestar de su entorno inmediato y están dispuestos a participar activamente en la solución de problemáticas comunitarias. Se caracterizan por ser usuarios regulares de aplicaciones móviles, activos en redes sociales, y motivados tanto por el impacto social de sus acciones como por elementos de reconocimiento y gamificación que validen su contribución al mejoramiento de su ciudad.

### Público Objetivo Empresas
El público objetivo empresarial de EcoTrack comprende empresas gestoras de residuos sólidos urbanos con 20 a 200 empleados operativos, establecidas en las principales ciudades colombianas y con contratos municipales de aseo público o servicios privados de recolección. Incluye tanto empresas privadas con estructura corporativa como contratistas municipales que buscan optimizar sus operaciones mediante tecnología, cumplir más eficientemente con indicadores de gestión contractuales y diferenciarse competitivamente en procesos de licitación. Estas organizaciones tienen capacidad de inversión en tecnología empresarial, procesos de toma de decisiones que involucran múltiples stakeholders, y necesidad demostrable de herramientas que reduzcan costos operativos entre 15% y 25% mientras mejoran métricas de tiempo de respuesta y cobertura de servicio.

### Buyer Persona Ciudadano: "Camila Rodríguez"
**Datos Demográficos:** Camila tiene 29 años, es ingeniera industrial, vive en el barrio Laureles de Medellín en un apartamento de estrato 4 que comparte con su pareja. Trabaja para una empresa mediana del sector textil y gana aproximadamente 3.5 salarios mínimos mensuales. Tiene educación universitaria completa y maneja un nivel de inglés intermedio.

**Perfil Psicográfico:** Es una profesional consciente del impacto ambiental, especialmente motivada por crear un mejor entorno para cuando tenga hijos en los próximos años. Valora la eficiencia y la tecnología que simplifique su vida, es activa en Instagram y LinkedIn, y participa ocasionalmente en actividades comunitarias de su conjunto residencial. Le molesta profundamente ver basura mal dispuesta durante sus caminatas matutinas al trabajo y se siente frustrada cuando no encuentra canales efectivos para reportar estas situaciones a las autoridades competentes.

**Comportamiento y Necesidades:** Camila usa su smartphone Android 4-6 horas diarias, principalmente para redes sociales, aplicaciones de transporte y mensajería. Camina 15 minutos diarios al trabajo y utiliza transporte público los fines de semana. Necesita una solución simple y rápida que le permita reportar residuos sin interrumpir significativamente su rutina, que le confirme que su reporte fue recibido y procesado, y que le muestre el impacto tangible de su participación. Está dispuesta a usar una aplicación gratuita que le tome máximo 2 minutos reportar una incidencia, especialmente si incluye elementos de gamificación que reconozcan su contribución social y le permitan competir sanamente con amigos y colegas en rankings de participación ciudadana.

### Buyer Persona Empresa: "Gestiones Urbanas Medellín Ltda."
**Perfil Organizacional:** Gestiones Urbanas Medellín es una empresa privada de 85 empleados fundada en 2015 que opera como contratista principal de aseo urbano para 3 comunas de Medellín. Su gerente general, Carlos Henao de 45 años, es ingeniero civil con 15 años de experiencia en servicios públicos. La empresa maneja un presupuesto anual de $2.8 mil millones de pesos colombianos y debe cumplir estrictos indicadores municipales de cobertura (95% de calles atendidas semanalmente) y tiempo de respuesta a quejas ciudadanas (máximo 48 horas).

**Desafíos y Motivaciones:** Carlos enfrenta presión constante por optimizar rutas de recolección que actualmente operan con eficiencia del 70%, reducir costos de combustible que representan el 35% de gastos operativos, y mejorar la respuesta a reportes ciudadanos que llegan de forma desorganizada través de múltiples canales (línea telefónica, redes sociales, oficinas municipales). Su principal motivación es renovar el contrato municipal en 2026 demostrando mejoras cuantificables en eficiencia operativa y satisfacción ciudadana. Necesita herramientas que centralicen la recepción de reportes, optimicen la asignación de cuadrillas de trabajo y generen métricas automatizadas para presentar en informes municipales mensuales.

**Comportamiento de Adopción:** La empresa toma decisiones tecnológicas mediante un comité conformado por Carlos, el jefe de operaciones y el contador, con un proceso de evaluación de 3 a 6 meses que incluye referencias comerciales, pruebas piloto y análisis detallado de retorno de inversión. Están dispuestos a pagar entre $2-5 millones de pesos mensuales por una solución SaaS que demuestre ahorro operativo del 20% y mejore indicadores de gestión municipal. Prefieren proveedores tecnológicos locales que ofrezcan capacitación presencial, soporte técnico inmediato y integración con sus sistemas contables existentes desarrollados en plataformas Microsoft.

## Análisis de Competencia
### **Contexto del Mercado**

El mercado de aplicaciones para gestión colaborativa de residuos presenta fragmentación significativa, sin líderes dominantes que integren completamente la cadena ciudadano-empresa-gobierno. Las soluciones existentes abordan aspectos parciales del problema, creando oportunidades para una plataforma integral como EcoTrack.

| Competidor | Fortalezas | Debilidades |
|-----------|------------|-------------|
| **Snap Send Solve** | Posee más de 2 millones de reportes gestionados y partnerships establecidos con 300+ autoridades gubernamentales en Australia y Nueva Zelanda. Su modelo de negocio B2G (Business to Government) les proporciona ingresos estables y credibilidad institucional. | Limitación geográfica extrema que los excluye de mercados emergentes. Carece de tecnologías diferenciadas como IA o gamificación. Su enfoque exclusivo en autoridades gubernamentales limita escalabilidad en mercados con débil infraestructura municipal. |
| **Litterati** | Reconocimiento global y base de datos masiva que genera valor para investigación académica y políticas públicas. Partnerships con universidades y ONGs internacionales les proporcionan credibilidad científica y acceso a grants de investigación. | Ausencia total de modelo de monetización sostenible y conexión operativa con gestores de residuos. Su enfoque académico los posiciona como herramienta de investigación, no como solución empresarial escalable. |
| **Trashy App** | Simplicidad de uso que facilita adopción rápida y costos operativos mínimos por su funcionalidad básica. | Falta de diferenciación competitiva significativa y ausencia de barreras de entrada. Su modelo simplista es fácilmente replicable y carece de elementos que generen lealtad de usuarios. |
| **Apps Municipales Genéricas** | Respaldo gubernamental que les proporciona acceso directo a presupuestos públicos y integración con procesos administrativos establecidos. | Procesos burocráticos que generan tiempos de respuesta lentos y experiencia de usuario deficiente. Dependencia de ciclos políticos que afecta continuidad de proyectos y financiamiento. |

### Estrategias Competitivas Identificadas
**Snap Send Solve: Estrategia de Integración Institucional**

Su enfoque se centra en establecer partnerships directos con autoridades municipales y gubernamentales, posicionándose como canal oficial de comunicación ciudadano-gobierno. Esta estrategia les proporciona legitimidad institucional pero limita su agilidad para expandirse a nuevos mercados debido a los largos procesos de aprobación gubernamental requeridos.

**Litterati: Estrategia de Impacto Social y Datos**

Litterati construye valor a través de la generación de insights ambientales y datasets para investigación, monetizando indirectamente a través de partnerships académicos y grants internacionales. Su estrategia es sostenible a largo plazo pero no genera ingresos recurrentes significativos ni impacto operativo inmediato en gestión de residuos.

**Apps Municipales: Estrategia de Monopolio Local**

Las aplicaciones municipales aprovechan su posición como canal oficial único, eliminando competencia directa en su jurisdicción. Sin embargo, esta estrategia resulta en productos de baja calidad técnica debido a la ausencia de presión competitiva y limitaciones presupuestarias del sector público.

### Análisis de Fortalezas y Debilidades Competitivas
**Fortalezas del Ecosistema Competitivo:**
Las soluciones existentes han validado la demanda de mercado y educado a usuarios sobre la importancia del reporte ciudadano de residuos. Algunas han establecido relationships valiosos con stakeholders gubernamentales y académicos que podrían convertirse en partners estratégicos. La experiencia operativa acumulada por estos competidores proporciona lecciones valiosas sobre desafíos de implementación y escalabilidad.

**Debilidades Sistémicas del Mercado:**
La fragmentación de soluciones crea fricción para usuarios que deben usar múltiples plataformas según su ubicación geográfica o tipo de problemática. Ningún competidor ha logrado crear efectos de red sostenibles que generen barreras de entrada significativas. La ausencia de modelos de monetización claros en muchos competidores indica oportunidades para modelos de negocio más robustos.

### Oportunidad de Posicionamiento para EcoTrack
EcoTrack puede posicionarse como la "primera plataforma integral de gestión colaborativa de residuos" que une ciudadanos, empresas gestoras y datos de impacto en un ecosistema cohesivo. Esta diferenciación se basa en tres pilares competitivos únicos: tecnología de IA para clasificación automática que reduce costos operativos empresariales, gamificación efectiva que genera engagement ciudadano sostenible, y arquitectura cloud-native optimizada para mercados emergentes latinoamericanos.

La estrategia competitiva óptima involucra capturar market share rápidamente en Colombia mediante superior experiencia de usuario y resultados medibles, establecer partnerships con empresas gestoras privadas que valoren innovación por encima de procesos burocráticos tradicionales, y construir barreras de entrada a través de efectos de red bidireccionales donde más ciudadanos atraen más empresas gestoras y viceversa.

**Ventaja Competitiva Sostenible**

EcoTrack puede desarrollar ventaja competitiva sostenible a través de la combinación única de especialización geográfica (conocimiento profundo de mercados latinoamericanos), integración tecnológica completa (IA + gamificación + gestión empresarial), y modelo de datos abierto que genera valor adicional para stakeholders gubernamentales y académicos sin comprometer la monetización empresarial principal.

# Producto
## Descripción del Producto
### ¿Qué es EcoTrack?
EcoTrack es una plataforma digital integral compuesta por una aplicación móvil Android para ciudadanos y un panel web para empresas gestoras de residuos. La solución conecta la identificación ciudadana de residuos mal dispuestos con la operación de recolección empresarial mediante clasificación automática por inteligencia artificial y gamificación para incentivar participación sostenible.

### Para Quién Está Diseñada
**Usuarios Primarios:** Ciudadanos urbanos colombianos de 18-40 años con smartphones Android que desean contribuir al mejoramiento de su entorno mediante reportes de residuos georreferenciados.

**Clientes Pagadores:** Empresas gestoras de residuos sólidos urbanos de 20-200 empleados operativos que requieren optimizar rutas de recolección, mejorar tiempos de respuesta y cumplir indicadores municipales de manera más eficiente.

### Problema que Atiende
Resuelve la desconexión entre ciudadanos que identifican residuos mal dispuestos y empresas gestoras que necesitan esta información para optimizar operaciones. El 52,2% de ciudadanos considera inapropiada la gestión actual de residuos, mientras las empresas operan reactivamente sin visibilidad de problemáticas en tiempo real, generando ineficiencias operativas del 30% en rutas de recolección.

### Funcionalidades Esenciales
**Aplicación Móvil:**

* Captura fotográfica con validación automática de calidad mínima (800x600px)
* Geolocalización automática con precisión ±10 metros
* Clasificación automática de residuos en tres categorías mediante modelo de IA
* Sistema de gamificación con puntos, rankings y logros
* Seguimiento en tiempo real del estado de reportes
* Notificaciones push sobre actualizaciones de estado

**Panel Web Empresarial:**

* Dashboard con reportes filtrados por ubicación, tipo y prioridad
* Mapa interactivo con clustering de incidencias
* Asignación de reportes a cuadrillas operativas
* Actualización de estados con carga de evidencia fotográfica
* Métricas operativas y reportes de rendimiento exportables

### Estado Actual (MVP - Fase 1)
**Alcance Implementado:**

* Aplicación Android funcional con captura, geolocalización y envío básico
* Modelo de IA entrenado con precisión del 85% para clasificación de residuos
* Panel web básico para visualización y gestión de reportes
* Infraestructura Firebase operativa para 10,000 usuarios concurrentes
* Sistema básico de gamificación con puntos y ranking simple

**Fuera del Alcance MVP:**

* Optimización avanzada de rutas con algoritmos de machine learning
* Integración con sistemas municipales y ERP empresariales existentes
* Funcionalidades de inteligencia de negocio y analytics predictivos
* Logros complejos, retos comunitarios y gamificación social avanzada
* Soporte multiidioma y personalización cultural por región
* APIs públicas para terceros y marketplace de servicios ambientales

### Requisitos Técnicos Críticos

**Integración obligatoria:** Firebase Authentication, Firestore, Firebase Storage, Firebase Cloud Messaging

**Dependencias externas:** Google Maps API para geocoding y visualización de mapas

**Requisitos de performance:** Latencia <2s para carga de reportes, <5s para clasificación IA

**Infraestructura:** Google Cloud Platform con autoescalado para manejo de picos de tráfico

**Seguridad:** Implementación de Security Rules de Firebase para control de acceso granular

## Propuesta de Valor
### Beneficio Principal Medible
EcoTrack reduce en 25% los costos operativos de empresas gestoras mediante optimización de rutas basada en reportes ciudadanos georreferenciados, mientras incrementa la participación ciudadana en gestión de residuos de 53,1% (nivel actual "regular") a 80% (nivel "activo") a través de gamificación efectiva y feedback inmediato sobre el impacto de sus reportes.

### Comparación con Método Actual
**Situación Actual:** Las empresas gestoras operan con rutas predefinidas sin visibilidad en tiempo real de problemáticas específicas. Los ciudadanos reportan mediante llamadas telefónicas o redes sociales sin seguimiento ni retroalimentación, generando frustración y abandono de participación.

**Con EcoTrack:** Las empresas reciben reportes clasificados automáticamente con ubicación precisa y prioridad asignada, permitiendo asignación inteligente de recursos. Los ciudadanos obtienen confirmación inmediata de recepción, seguimiento del progreso y reconocimiento por su contribución mediante sistema de puntos y rankings.

### Diferenciador Defendible
**Combinación Única de Tecnologías:** EcoTrack es la única solución que integra clasificación automática mediante IA, gamificación comportamental y gestión empresarial en una plataforma cohesiva. Esta integración genera efectos de red bidireccionales donde más ciudadanos activos atraen más empresas gestoras, y mejor respuesta empresarial incentiva mayor participación ciudadana.
Especialización en Mercados Emergentes: Arquitectura cloud-native optimizada para conectividad limitada, dispositivos Android de gama media-baja, y dinámicas sociales específicas de América Latina. Competidores internacionales no pueden replicar fácilmente esta especialización geográfica y cultural.

### Evidencia de Credibilidad
**Validación Técnica:** Modelo de IA alcanza 85% de precisión en clasificación, comparable a soluciones enterprise de computer vision

**Demanda de Mercado:** Estudios regionales confirman que 52,2% de ciudadanos considera inadecuada la gestión actual, validando necesidad del problema

**Viabilidad Económica:** Empresas gestoras en Colombia manejan presupuestos de $2-10 mil millones anuales con 35% destinado a costos operativos optimizables

**Adopción Tecnológica:** 73% de colombianos compraron smartphone en 2016, con crecimiento del 19% en usuarios 45-70 años, confirmando accesibilidad del mercado objetivo

### ¿Por Qué Elegir EcoTrack Primero?
EcoTrack ofrece el único ROI cuantificable inmediato para empresas gestoras (reducción 25% costos operativos en 6 meses) combinado con engagement ciudadano medible (participación activa 80% vs 53% actual). Competidores requieren inversiones en múltiples soluciones separadas sin integración garantizada, mientras EcoTrack proporciona ecosistema completo con implementación en 30 días y soporte técnico local en español.

## Ciclo de Vida del Producto
### Fase 1: Introducción (Meses 1-12)
**Objetivos:** Validar product-market fit, alcanzar 5,000 usuarios activos mensuales, establecer 3 partnerships empresariales piloto en Medellín.

**Métricas Clave:**

* Tasa de retención usuarios a 30 días: >40%
* Tiempo promedio de resolución reportes: <48 horas
* Precisión IA en clasificación: >85%
* Net Promoter Score ciudadanos: >30

**Criterios de Paso a Fase 2:** 500 reportes procesados mensualmente, 70% tasa de resolución exitosa, $5,000 USD ingresos mensuales recurrentes, feedback positivo de empresas piloto.

### Fase 2: Crecimiento (Años 2-3)
**Objetivos:** Expansión nacional a 4 ciudades principales, escalamiento a 25,000 usuarios activos, establecimiento de 15 partnerships empresariales.

**Métricas Clave:**

* Monthly Recurring Revenue: $25,000 USD
* Customer Acquisition Cost ciudadanos: <$2 USD
* Lifetime Value empresas gestoras: >$15,000 USD
* Tiempo de implementación empresarial: <30 días

**Criterios de Paso a Fase 3:** Penetración >2% mercado objetivo en ciudades operativas, márgenes brutos >70%, churn rate empresarial <10% anual.

### Fase 3: Madurez (Años 4-5)
**Objetivos:** Expansión regional (México, Chile), diversificación servicios, establecimiento como plataforma líder en gestión colaborativa de residuos.

**Métricas Clave:**

* Revenue Run Rate: $2M USD anuales
* Market Share en ciudades principales: >15%
* Enterprise NPS: >50
* Tiempo de recuperación Customer Acquisition Cost: <12 meses

### Política de Actualizaciones y Soporte
**Actualizaciones Aplicación Móvil:**

* Releases menores cada 4 semanas con mejoras incrementales
* Releases mayores cada 6 meses con nuevas funcionalidades core
* Hotfixes críticos dentro de 48 horas para issues de seguridad o performance

**Soporte Técnico:**

* **Nivel 1:** Chat en vivo para ciudadanos, respuesta <2 horas
* **Nivel 2:** Soporte dedicado para empresas gestoras, respuesta <4 horas
* **Nivel 3:** Soporte técnico especializado para integraciones, respuesta <24 horas

### Riesgos de Obsolescencia y Estrategia de Evolución
**Riesgos Identificados:**

* **Tecnológico:** Evolución de modelos de IA que superen significantly la precisión actual
* **Regulatorio:** Cambios en normativas municipales de gestión de residuos que afecten operación
* **Competitivo:** Entrada de players tecnológicos grandes con recursos superiores
* **Mercado:** Consolidación del sector de empresas gestoras reduciendo número de clientes potenciales

### Estrategia de Evolución:

* **Años 2-3:** Migración a arquitectura de microservicios para mayor flexibilidad y escalabilidad
* **Años 3-4:** Incorporación de tecnologías emergentes (IoT, blockchain para trazabilidad)
* **Años 4-5:** Evolución hacia plataforma de economía circular con marketplace de servicios ambientales

### Criterios de Retiro del Producto:
Si después de 18 meses no se alcanzan métricas mínimas de tracción (1,000 usuarios activos mensuales, $10,000 MRR) o si costos de adquisición de cliente superan 3x el lifetime value por más de 12 meses consecutivos, se ejecutará plan de sunset con migración de datos a partners y devolución proporcional de pagos empresariales anticipados.

# Implementación
## Cronograma

## Hitos Clave

## Recursos Necesarios
<html><head></head><body><h1>Cronograma, Hitos Clave y Recursos Necesarios - EcoTrack</h1>
<h2>Cronograma por Fases</h2>
<h3>Fase 1: Desarrollo MVP (Enero - Junio 2025)</h3>
<p><strong>Duración:</strong> 6 meses<br>
<strong>Responsable General:</strong> Miguel Villegas (Backend) + Juan Ignacio Lotero (Frontend)</p>

Sprint | Fechas | Responsable | Entregables Verificables
-- | -- | -- | --
Sprint 1-2 | 15 Ene - 15 Feb | Juan Ignacio | App Android funcional con captura fotografía (HU-04) y geolocalización (HU-05). Criterio: APK instalable que capture fotos >800x600px con coordenadas GPS precisión ±10m
Sprint 3-4 | 16 Feb - 15 Mar | Miguel | Microservicio IA operativo con 85% precisión clasificación. Criterio: API REST que recibe imagen y retorna categoría con confidence score >0.85
Sprint 5-6 | 16 Mar - 15 Abr | Juan Ignacio + Miguel | Integración completa app-backend con envío reportes (HU-08). Criterio: Reporte end-to-end desde captura hasta almacenamiento Firestore <5 segundos
Sprint 7-8 | 16 Abr - 15 May | Juan Ignacio | Panel web empresarial básico (HU-09, HU-10). Criterio: Dashboard funcional que muestra reportes en mapa y permite cambiar estados
Sprint 9-10 | 16 May - 15 Jun | Juan Esteban + Miguel | Testing integral y deploy producción. Criterio: Aplicación en Google Play Store y panel web accesible públicamente con uptime >99%


<h2>Hitos Clave</h2>
<h3>Hito 1: MVP Funcional Desplegado</h3>
<p><strong>Fecha Objetivo:</strong> 15 Junio 2025<br>
<strong>Resultado Observable:</strong> Aplicación Android disponible en Google Play Store con &gt;100 descargas orgánicas y panel web empresarial accesible públicamente<br>
<strong>Criterio de Aceptación:</strong></p>
<ul>
<li>App funciona en dispositivos Android 8.0+ sin crashes críticos</li>
<li>Tiempo carga inicial &lt;3 segundos en conexión 4G</li>
<li>Panel web compatible con Chrome, Firefox, Safari últimas 2 versiones</li>
<li>Uptime sistema &gt;99% medido por Google Cloud Monitoring</li>
</ul>
<h3>Hito 2: Primera Empresa Gestora Pagadora</h3>
<p><strong>Fecha Objetivo:</strong> 31 Agosto 2025<br>
<strong>Resultado Observable:</strong> Contrato firmado por empresa gestora de residuos por mínimo $1.5M COP mensuales durante 6 meses<br>
<strong>Criterio de Aceptación:</strong></p>
<ul>
<li>Contrato legal firmado con términos de pago netos 30 días</li>
<li>Empresa procesa mínimo 50 reportes mensuales a través de la plataforma</li>
<li>Facturación mensual automatizada y cobro exitoso primer mes</li>
<li>Métricas operativas empresa muestran reducción &gt;15% tiempo respuesta vs baseline</li>
</ul>
<h3>Hito 3: Tracción Ciudadana Sostenible</h3>
<p><strong>Fecha Objetivo:</strong> 31 Octubre 2025<br>
<strong>Resultado Observable:</strong> 1,000 usuarios activos mensuales con tasa retención 30 días &gt;40%<br>
<strong>Criterio de Aceptación:</strong></p>
<ul>
<li>1,000 usuarios únicos con al menos 1 reporte en últimos 30 días</li>
<li>Cohorte de usuarios mes anterior mantiene &gt;400 usuarios activos</li>
<li>Promedio 2.5 reportes por usuario activo mensual</li>
<li>Net Promoter Score &gt;30 basado en encuesta mínimo 100 usuarios</li>
</ul>
<h3>Hito 4: Break-Even Operativo</h3>
<p><strong>Fecha Objetivo:</strong> 31 Marzo 2026<br>
<strong>Resultado Observable:</strong> Ingresos mensuales recurrentes igualan o superan gastos operativos mensuales<br>
<strong>Criterio de Aceptación:</strong></p>
<ul>
<li>Monthly Recurring Revenue &gt;$8,000 USD</li>
<li>Gastos operativos (infraestructura + salarios + marketing) &lt;$8,000 USD</li>
<li>Cash flow operativo positivo por 3 meses consecutivos</li>
<li>Customer Acquisition Cost &lt;$50 USD para empresas gestoras</li>
</ul>
<h3>Hito 5: Validación de Escalabilidad</h3>
<p><strong>Fecha Objetivo:</strong> 31 Agosto 2026<br>
<strong>Resultado Observable:</strong> 10,000 reportes procesados mensualmente sin degradación de performance<br>
<strong>Criterios de Aceptación:</strong></p>
<ul>
<li>Sistema maneja 10,000 reportes/mes con latencia promedio &lt;2 segundos</li>
<li>10 empresas gestoras activas procesando reportes regularmente</li>
<li>Infraestructura auto-escala correctamente en picos de tráfico</li>
<li>Uptime &gt;99.9% durante mes de máximo volumen</li>
</ul>
<h2>Recursos Necesarios</h2>
<h3>Recursos Humanos Indispensables</h3>
<p><strong>Equipo Core (Meses 1-12):</strong></p>
<ul>
<li>Miguel Villegas (Backend Developer, 40h/semana): Desarrollo backend, arquitectura cloud, integración IA</li>
<li>Juan Ignacio Lotero (Frontend Developer, 40h/semana): Desarrollo app Android, panel web empresarial</li>
<li>Juan Esteban Zuluaga (QA/Operations, 30h/semana): Testing, deployment, soporte técnico inicial</li>
</ul>
<p><strong>Competencias Críticas Requeridas:</strong></p>
<ul>
<li>Backend: Node.js/TypeScript, Google Cloud Platform, Firebase, APIs RESTful</li>
<li>Frontend: Flutter/Kotlin Android, React, integración APIs, UX/UI básico</li>
<li>QA: Testing automatizado, metodologías ágiles, documentación técnica</li>
<li>ML: Python, TensorFlow/PyTorch, computer vision (outsourcing inicial aceptable)</li>
</ul>
<h3>Recursos Humanos Deseables</h3>
<p><strong>Expansión Equipo (Meses 13-24):</strong></p>
<ul>
<li>Desarrollador Full-Stack Senior (para acelerar desarrollo)</li>
<li>Especialista Growth Marketing (adquisición usuario y empresa)</li>
<li>Customer Success Manager (onboarding y retención empresas)</li>
</ul>
<h3>Infraestructura y Herramientas Indispensables</h3>
<p><strong>Tecnología Core:</strong></p>
<ul>
<li>Google Cloud Platform: $500-2,000 USD/mes según escala usuarios</li>
<li>Firebase (Auth, Firestore, Storage, FCM): incluido en GCP</li>
<li>Google Play Store: $25 USD registro + 30% comisión</li>
<li>Dominio y SSL: $50 USD/año</li>
<li>Herramientas desarrollo: GitHub, VSCode, Android Studio (gratuitas)</li>
</ul>
<p><strong>Servicios Externos:</strong></p>
<ul>
<li>Modelo IA pre-entrenado: $1,000-5,000 USD setup + $0.01-0.05/imagen procesada</li>
<li>Mapas (Google Maps API): $0.005-0.02/request según volumen</li>
<li>Comunicaciones (SendGrid/Twilio): $50-200 USD/mes según usuarios</li>
</ul>
<h3>Infraestructura Deseable</h3>
<ul>
<li>Herramientas analytics (Mixpanel/Amplitude): $100-500 USD/mes</li>
<li>Monitoring avanzado (DataDog): $200-1,000 USD/mes</li>
<li>CDN global (CloudFlare): $200-500 USD/mes</li>
</ul>
<h3>Datos y Accesos Indispensables</h3>
<ul>
<li>Dataset imágenes residuos para entrenamiento IA: 10,000+ imágenes etiquetadas</li>
<li>Acceso APIs Google (Maps, Firebase): cuentas corporativas configuradas</li>
<li>Registros legales: registro mercantil, RUT, cuentas bancarias empresariales</li>
<li>Contratos proveedores cloud con términos comerciales negociados</li>
</ul>
<h3>Presupuesto Operativo Estimado</h3>
<p><strong>Meses 1-6 (Desarrollo MVP):</strong></p>
<ul>
<li>Salarios equipo: $18,000 USD (3 personas x 6 meses x promedio $1,000)</li>
<li>Infraestructura y servicios: $2,000 USD</li>
<li>Legal y administrativo: $1,000 USD</li>
<li><strong>Total Fase 1: $21,000 USD</strong></li>
</ul>
<p><strong>Meses 7-12 (Validación):</strong></p>
<ul>
<li>Salarios: $18,000 USD</li>
<li>Infraestructura: $6,000 USD (incremento por usuarios)</li>
<li>Marketing y ventas: $5,000 USD</li>
<li><strong>Total Fase 2: $29,000 USD</strong></li>
</ul>
<p><strong>Meses 13-24 (Escalamiento):</strong></p>
<ul>
<li>Salarios expandidos: $60,000 USD (6 personas)</li>
<li>Infraestructura: $24,000 USD</li>
<li>Marketing y ventas: $20,000 USD</li>
<li><strong>Total Fase 3: $104,000 USD</strong></li>
</ul>
<h3>Supuestos Críticos y Planes de Respaldo</h3>
<p><strong>Supuesto 1:</strong> Disponibilidad equipo core 40h/semana durante 24 meses
<strong>Riesgo:</strong> Pérdida miembro clave del equipo
<strong>Plan Respaldo:</strong> Budget adicional $10,000 USD para outsourcing temporal + proceso documentación conocimiento crítico</p>
<p><strong>Supuesto 2:</strong> Costos infraestructura escalan linealmente con adopción
<strong>Riesgo:</strong> Costos cloud crecen exponencialmente por ineficiencias arquitectura
<strong>Plan Respaldo:</strong> Revisión arquitectura en Hito 3, migración microservicios si costos &gt;$0.50/usuario/mes</p>
<p><strong>Supuesto 3:</strong> Modelo IA alcanza 85% precisión con dataset disponible
<strong>Riesgo:</strong> Precisión insuficiente impacta adopción empresarial
<strong>Plan Respaldo:</strong> Presupuesto adicional $15,000 USD para etiquetado manual dataset + consultoría ML especializada</p>
<p><strong>Supuesto 4:</strong> Empresas gestoras adoptarán solución con ciclo venta 3-6 meses
<strong>Riesgo:</strong> Ciclo venta &gt;12 meses por resistencia cambio organizacional
<strong>Plan Respaldo:</strong> Pivotar a modelo freemium empresarial + foco inicial cooperativas pequeñas con menor resistencia</p></body></html>
