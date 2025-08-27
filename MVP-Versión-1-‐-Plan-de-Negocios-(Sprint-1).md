# Resumen Ejecutivo
## Descripción del Negocio
EcoTrack es una solución tecnológica que aborda la problemática crítica de la gestión inadecuada de residuos sólidos en áreas urbanas y rurales. El problema principal radica en la falta de mecanismos efectivos de reporte y clasificación en tiempo real, así como la ausencia de incentivos que promuevan la participación ciudadana activa en la solución ambiental.

**Actividades Principales:**

* Desarrollo y operación de aplicación móvil gamificada para Android que permite reportar residuos mediante fotografías geolocalizadas
* Implementación de sistema de inteligencia artificial para clasificación automática de residuos en tres categorías: aprovechables, orgánicos y no aprovechables
* Provisión de plataforma web para empresas gestoras de residuos que facilita la visualización, asignación y seguimiento de reportes
* Gestión de sistema de gamificación que otorga puntos, logros y reconocimiento para incentivar la participación ciudadana
* Operación de infraestructura cloud que incluye almacenamiento de imágenes, base de datos en tiempo real y sistema de notificaciones

**Propuesta de Valor:**

EcoReport crea un canal de comunicación directo, rápido y eficiente entre ciudadanos y gestores de residuos, transformando la gestión reactiva tradicional en un sistema proactivo impulsado por la comunidad. La aplicación no solo identifica problemas, sino que facilita su resolución mediante la coordinación automatizada con empresas especializadas.

## Fundadores/Equipo de Gestión

**Miguel Villegas Nicholls - Co-fundador y CTO**

Estudiante de ingeniería con especialización en desarrollo backend y arquitecturas de software. Experiencia en tecnologías web con Django, HTML y CSS. Lidera el diseño de la arquitectura técnica del sistema, incluyendo la integración con servicios de Google Cloud Platform, Firebase y el desarrollo del microservicio de inteligencia artificial. Su enfoque técnico se centra en crear soluciones escalables y eficientes que puedan manejar el crecimiento proyectado de usuarios y datos.

**Juan Esteban Zuluaga - Co-fundador y Head of Quality Assurance**

Especialista en testing y aseguramiento de calidad con enfoque en aplicaciones móviles. Su experiencia incluye diseño de casos de prueba, automatización de testing y validación de experiencia de usuario. Lidera la estrategia de calidad del producto, asegurando que tanto la aplicación móvil como la plataforma web cumplan los estándares de usabilidad, rendimiento y confiabilidad requeridos para un sistema de gestión crítico.

**Juan Ignacio Lotero - Co-fundador y Head of Product Development**

Desarrollador frontend con expertise en creación de interfaces de usuario intuitivas y experiencias móviles optimizadas. Su rol abarca el desarrollo de la aplicación Android usando Flutter, así como la plataforma web para empresas gestoras usando React. Su enfoque se centra en crear interfaces que maximicen la adopción y el engagement de usuarios, especialmente en el contexto de aplicaciones de impacto social.

**Fortalezas del Equipo:**

Combinación complementaria de habilidades técnicas que abarca backend, frontend, mobile y quality assurance
Experiencia práctica en tecnologías modernas y frameworks escalables
Enfoque metodológico con uso de herramientas como User Story Mapping y desarrollo ágil
Visión compartida sobre tecnología para impacto social y sostenibilidad ambiental

## Productos/Servicios
**Aplicación Móvil EcoReport (Android)**

Aplicación gamificada que permite a ciudadanos reportar residuos mediante captura fotográfica con geolocalización automática. Características principales:

* Clasificación automática mediante inteligencia artificial con confianza ≥85%
* Sistema de gamificación con puntos, logros y rankings locales
* Seguimiento en tiempo real del estado de reportes
* Interfaz optimizada para uso rápido en campo (≤3 pasos para crear reporte)
* Funcionalidad offline con sincronización automática

**Plataforma Web para Empresas Gestoras**

Panel de control especializado que permite a empresas de gestión de residuos optimizar sus operaciones:

* Visualización de reportes en mapas interactivos con filtros avanzados
* Sistema de asignación y seguimiento de cuadrillas de trabajo
* Herramientas de planificación de rutas y optimización logística
* Dashboard de métricas operativas y reportes de rendimiento
* Integración con sistemas empresariales existentes via APIs

Estos dos productos iniciales usarán a su vez algunos de los siguientes: 

**Microservicio de Inteligencia Artificial**

Sistema de clasificación automática desarrollado con TensorFlow y hospedado en Google Cloud Run:

* Procesamiento de imágenes con latencia <800ms (P95)
* Clasificación en tres categorías con indicador de confianza
* Capacidad de reentrenamiento continuo con datos validados
* Detección y filtrado de contenido inapropiado
* Escalado automático según demanda

**Infraestructura Cloud y APIs**

Plataforma tecnológica robusta basada en Google Cloud Platform:

* Base de datos en tiempo real (Firestore) para sincronización instantánea
* Almacenamiento seguro de imágenes con políticas de retención
* Sistema de notificaciones push confiable (≥95% entrega)
* APIs RESTful documentadas para integraciones futuras
* Monitoreo avanzado y analytics de uso

**Proceso de Desarrollo e Innovación:**

El desarrollo sigue metodología ágil con sprints de 30 días, priorizando feedback temprano de usuarios y iteración rápida. La innovación se centra en tres pilares: (1) simplificación de la experiencia de reporte para maximizar adopción ciudadana, (2) optimización algorítmica del modelo de IA usando aprendizaje continuo, y (3) integración fluida con ecosistemas empresariales existentes para facilitar implementación.

**Diferenciadores Competitivos:**

* Primera solución que combina clasificación automática con gamificación efectiva
* Arquitectura cloud-native diseñada para escalabilidad regional
* Enfoque en mercados emergentes con optimización para conectividad limitada
* Modelo de datos abierto que facilita investigación académica y políticas públicas

## Mercado Objetivo
EcoTrack se dirige a dos segmentos principales de usuarios con necesidades complementarias en el ecosistema de gestión de residuos urbanos.

### Segmento Primario: Ciudadanos Reportantes
**Perfil Demográfico:**

Edad: 16-45 años, con concentración en 18-35 años
Nivel educativo: Secundaria completa o superior
Nivel socioeconómico: Estratos 2-5, con dispositivos Android
Ocupación: Estudiantes, trabajadores, comerciantes, amas de casa

**Perfil Geográfico:**

Residentes de áreas urbanas y semi-urbanas en Latinoamérica
Enfoque inicial: Colombia (Medellín, Bogotá, Cali, Barranquilla)
Expansión planificada: México, Chile, Perú
Zonas con alta densidad poblacional y problemática de residuos visible

**Perfil Psicográfico:**

Conciencia ambiental media-alta
Usuarios activos de redes sociales y aplicaciones móviles
Motivados por reconocimiento social y gamificación
Interés en contribuir al bienestar comunitario
Valoración de la simplicidad y eficiencia en herramientas digitales

### Segmento Secundario: Empresas Gestoras de Residuos
**Perfil Organizacional:**

Empresas de aseo y recolección municipales y privadas
Cooperativas de recicladores formalizadas
Empresas de gestión ambiental urbana
Tamaño: 10-500 empleados operativos

**Perfil Geográfico:**

Operadores en las mismas ciudades del mercado primario
Cobertura regional o municipal definida
Empresas con contratos gubernamentales o privados existentes

**Necesidades Específicas:**

Optimización de rutas y recursos operativos
Mejora en tiempo de respuesta a incidencias
Reducción de costos operativos
Cumplimiento de indicadores municipales
Transparencia y trazabilidad en servicios

### Tamaño y Relevancia del Mercado
**Mercado Direccionable Total (TAM):**

180 millones de usuarios de smartphones en Latinoamérica urbana
15,000 empresas gestoras de residuos en la región
Mercado de gestión de residuos: USD $8.5 billones anuales en LATAM

**Mercado Direccionable Serviceable (SAM):**

25 millones de usuarios Android en ciudades principales de Colombia, México, Chile y Perú
2,500 empresas gestoras con capacidad tecnológica
Segmento de digitización: USD $850 millones anuales

**Mercado Objetivo Inicial (SOM):**

500,000 ciudadanos activos en 3 años
150 empresas gestoras suscritas
Penetración estimada: 2% del SAM de usuarios, 6% del SAM empresarial

### Tendencias del Mercado:

Crecimiento anual del 12% en adopción de apps de impacto social
Incremento del 25% en presupuestos municipales para tecnología ambiental
Regulaciones más estrictas sobre trazabilidad de residuos
Mayor conciencia ciudadana post-pandemia sobre higiene urbana

## Competencia
EcoTrack enfrenta un panorama competitivo fragmentado con soluciones parciales que abordan aspectos específicos del problema, pero ninguna que integre completamente la cadena de valor desde reporte ciudadano hasta gestión empresarial.
### Competidores Directos
**1. Snap Send Solve (Australia/Nueva Zelanda)**

Fortalezas: 2+ millones de reportes gestionados, integración con 300+ autoridades
Debilidades: Sin clasificación automática, sin gamificación, mercado limitado geográficamente
Diferenciación: Solo reporte básico vs solución integral con IA

**2. Litterati (Global)**

Fortalezas: Base de datos global, enfoque en investigación y políticas
Debilidades: No conecta con empresas recolectoras, sin seguimiento de incidencias
Diferenciación: Enfoque académico vs solución operativa práctica

**3. Trashy App (Estados Unidos)**

Fortalezas: Interfaz simple, mapas integrados
Debilidades: Sin IA, sin gamificación, sin conexión empresarial, limitado geográficamente
Diferenciación: Herramienta básica vs plataforma completa de gestión

### Competidores Indirectos
**4. Aplicaciones de Denuncia Ciudadana Genéricas**

Ejemplos: Mi Bogotá, Línea 195, apps municipales
Fortalezas: Respaldo gubernamental, cobertura amplia de problemáticas
Debilidades: Sin especialización en residuos, procesos burocráticos lentos, sin incentivos

**5. Empresas de Gestión de Residuos Tradicionales**

Ejemplos: Ciudad Limpia, Área Metropolitana
Fortalezas: Infraestructura establecida, contratos municipales
Debilidades: Operación reactiva, sin herramientas de reporte ciudadano


### EcoReport vs. Competidores: Fortalezas y Ventajas Competitivas
| Característica | EcoTrack | Snap Send Solve | Litterati | Apps Municipales | Gestoras Tradicionales |
|---------------|-----------|-----------------|-----------|------------------|----------------------|
| Clasificación Automática con IA | ✅ Sí | ❌ No | ❌ No | ❌ No | ❌ No |
| Gamificación y Incentivos | ✅ Sí | ❌ No | ❌ No | ❌ No | ❌ No |
| Conexión Ciudadano-Empresa | ✅ Sí | ⚠️ Parcial | ❌ No | ⚠️ Parcial | ❌ No |
| Seguimiento en Tiempo Real | ✅ Sí | ✅ Sí | ❌ No | ⚠️ Parcial | ❌ No |
| Optimización de Rutas | ✅ Sí | ❌ No | ❌ No | ❌ No | ⚠️ Básico |
| Mercado Latinoamericano | ✅ Sí | ❌ No | ⚠️ Parcial | ✅ Sí | ✅ Sí |
| Interfaz Móvil Especializada | ✅ Sí | ✅ Sí | ✅ Sí | ⚠️ Parcial | ❌ No |
| Reportes con Geolocalización | ✅ Sí | ✅ Sí | ✅ Sí | ✅ Sí | ❌ No |
| Panel de Gestión Empresarial | ✅ Sí | ⚠️ Parcial | ❌ No | ❌ No | ⚠️ Básico |
| Base de Datos Histórica | ✅ Sí | ✅ Sí | ✅ Sí | ⚠️ Parcial | ⚠️ Parcial |

### Ventajas Competitivas Sostenibles
**1. Integración Tecnológica Completa:**

EcoTrack es la única solución que combina clasificación automática, gamificación efectiva y gestión empresarial en una plataforma cohesiva, creando efectos de red entre usuarios y operadores.

**2. Especialización en Mercados Emergentes:**

Arquitectura optimizada para conectividad limitada y dispositivos de gama media-baja, con enfoque cultural específico en dinámicas sociales latinoamericanas.

**3. Modelo de Datos Abierto:**

Generación de insights valiosos para políticas públicas y investigación académica, creando valor adicional para stakeholders gubernamentales y educativos.

**4. Escalabilidad Técnica:**

Infraestructura cloud-native que permite expansión rápida a nuevos mercados sin inversión significativa en infraestructura física.

**5. Barreras de Entrada por Red:**

Mientras más ciudadanos usen la plataforma, más valiosa se vuelve para empresas gestoras. Mientras más empresas participen, mejor es la respuesta para ciudadanos, creando un ciclo virtuoso difícil de replicar para nuevos entrantes.

### Estrategia de Diferenciación
EcoTrack se posiciona como la "primera plataforma integral de gestión colaborativa de residuos" que transforma la gestión reactiva tradicional en un ecosistema proactivo impulsado por la comunidad, con tecnología de inteligencia artificial y mecánicas de engagement que aseguran adopción masiva y uso sostenido.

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

## Clientes Objetivo

## Análisis de Competencia

