# 1. Sección 1 - Generalidades del Proyecto
## 1.1. Descripción del Problema y su Solución Software
**El Reto:** Bancolombia se enfrenta a la necesidad crítica de modernizar su arquitectura tecnológica para competir eficazmente en la emergente economía de la banca abierta. Este desafío implica superar obstáculos significativos en la gestión de riesgos de seguridad, la estandarización (estándares BIAN) y calidad de los datos, y la complejidad inherente a la gobernanza de un ecosistema de APIs en constante evolución. La ausencia de una plataforma centralizada y estandarizada limita la capacidad del banco para integrarse con agilidad con fintechs, socios comerciales y otros actores del ecosistema digital, restringiendo su potencial de innovación y crecimiento.

**La Solución:** La concepción, diseño e implementación de un Marketplace de APIs. La solución propuesta está fundamentada en el estándar global de la industria, la Banking Industry Architecture Network (BIAN), garantizando una arquitectura robusta, interoperable y preparada para el futuro. Este Marketplace no debe ser visto meramente como una plataforma tecnológica, sino como un ecosistema de innovación diseñado para desbloquear nuevas fuentes de ingresos, catalizar la eficiencia operativa y solidificar la posición de liderazgo de Bancolombia en el panorama financiero de América Latina.

## 1.2. Personas y sus Roles en el Proyecto
* **Juan Esteban Zuluaga:** [jezuluagaq@eafit.edu.co](mailto:jezuluagaq@eafit.edu.co) - Tester
* **Juan Ignacio Lotero:** [jiloterof@eafit.edu.co](mailto:jiloterof@eafit.edu.co) - Frontend Developer
* **Miguel Villegas Nicholls:** [mjvillegan@eafit.edu.co](mailto:mjvillegan@eafit.edu.co) - Backend Developer

## 1.3. Público Objetivo y Contexto
**Usuarios Internos (Bancolombia)**
* **Gestor de Producto de APIs / Administrador del Marketplace:** Es el dueño de la plataforma. Busca es maximizar el valor del ecosistema de APIs. Se encarga de definir qué APIs se publican, gestionar su ciclo de vida (activación, versionado, retiro), analizar las métricas de uso y rendimiento, y establecer los modelos de negocio (monetización si es para terceros).

* **Desarrollador de APIs (Backend):** Es el constructor técnico. Su meta es crear APIs seguras, eficientes y que cumplan con los estándares definidos (BIAN). Interactúa con la plataforma para desplegar, probar y documentar las APIs que conectan con los sistemas internos del banco.

* **Especialista en Seguridad:** Su principal preocupación es la seguridad y la integridad del banco. Define e implementa las políticas de seguridad (OAuth 2.0, FAPI), audita los registros de acceso y garantiza que la arquitectura sea robusta y cumpla con la regulación.


**Usuarios Externos o Consumidores**
* **Desarrollador Externo (de Fintechs o Socios):** Es el consumidor principal de la plataforma. Su objetivo es integrar las APIs de Bancolombia en sus propias aplicaciones de la forma más rápida y sencilla posible. Su viaje se centra en el Portal de Desarrolladores, donde necesita descubrir APIs, leer documentación clara, obtener credenciales (API keys), y probar las funcionalidades en un entorno seguro (sandbox).

* **Desarrollador Interno:** Es el trabajador de Bancolombia al cual le puede interesar usar una API desarrollada por otra área del Banco. Contará con las mismas herramientas que los desarrolladores internos. Debe estar autenticado con su correo dle banco.

* **Líder de Producto / Gerente de Alianzas (Externo):** Es el decisor de negocio del lado del socio. Su meta es evaluar si las APIs de Bancolombia pueden ayudarle a cumplir sus objetivos de negocio. Explora el catálogo de APIs desde una perspectiva funcional y de costos para decidir si establece una alianza técnica con el banco.

**Software**
* **Sistemas Core Bancarios:** Son el cerebro transaccional del banco (ej. sistemas en AS/400, Mainframes). El marketplace sirve para mostrar, de forma modernizada, segura y controlada las funcionalidades de estos sistemas (como consultas de saldo, transferencias, etc.).

* **Microservicios Internos:** Son servicios más pequeños y modernos que ejecutan funciones específicas (ej. un servicio de cálculo de riesgo, un motor de notificaciones, etc.). Las APIs del marketplace pueden orquestar llamadas a varios de estos microservicios para componer una funcionalidad de negocio completa.

* **Aplicaciones de Terceros (o internas):** Son las aplicaciones de los consumidores. Es el software (apps móviles, plataformas web) desarrollado por los consumidores del marketplace que realiza las llamadas a las APIs de Bancolombia para ofrecer un producto a sus propios clientes.

**Hardware**
* **Infraestructura de Nube:** Donde estará la plataforma. El API Gateway, el Portal de Desarrolladores y los servicios de soporte se desplegarán sobre hardware gestionado por proveedores de nube (ej. AWS, Google Cloud, Azure) para garantizar alta disponibilidad, escalabilidad y seguridad. 

* **Dispositivos de Usuario Final:** Son el punto final de la interacción. Se trata de los celulares, tablets y computadores de los clientes que utilizan las aplicaciones de los socios, las cuales a su vez consumen las APIs del banco.

## 1.4. Descripción del Proceso de Interacción.

## 1.5. Glosario de Términos

# 2. Sección 2 - Determinación de Necesidades
## 2.1. Requisitos Funcionales
## 2.2. Exploración de Antecedentes

# 3. Sección 3 - User Story Mapping y Backlog de la Solución
## 3.1. Story Mapping
## 3.2. Backlog 
## 3.3. Sprint 1 Planning

# 4. Sección 4 - Diseño de la Arquitectura
## 4.1. Alcance
## 4.2. Dimensiones del Sistema y Requisitos No Funcionales
## 4.3. Modelado del Dominio
## 4.4. Descripción de los Componentes
## 4.5. Diagrama de Componentes del Sistema

# 5. Sección 5 - Diseño de las Interfaces
## 5.1. Prototipo
## 5.2. Prueba de Prototipo
