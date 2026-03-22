# Sprint 1 – Primera versión del Caso de Negocio

## 1. Descripción del Negocio

### 1.1 Descripción del Negocio

En un entorno donde la inteligencia artificial se ha convertido en un diferenciador estratégico, las empresas que no la integren en sus procesos corren el riesgo de perder competitividad e incluso desaparecer. Sin embargo, implementar soluciones avanzadas como modelos de lenguaje o sistemas RAG (Retrieval Augmented Generation) implica altos costos computacionales, infraestructura especializada y conocimiento técnico avanzado. Distillited Consulting nace para cerrar esa brecha. Somos una empresa local de tecnología que desarrolla agentes de inteligencia artificial destilados, entrenados a partir de arquitecturas avanzadas con recuperación de conocimiento (RAG), pero optimizados para operar con menor costo y mayor eficiencia.
Nuestros agentes permiten a las empresas:
- Implementar IA sin grandes inversiones en infraestructura.
- Reducir Costos operativos
- Mejorará la precisión en la toma de decisiones
- Automatizar procesos internos con modelos pensados en su caso específico
Distillited Consulting convierte tecnología de frontera en soluciones accesibles, eficientes y listas para producción.

### 1.2 Misión y Visión

**Misión**

La misión de Distillited Consulting es "_traer el poder de la nube, la data y la IA para reimaginar cómo los negocios operan, compiten y entregan valor a los clientes_". En línea con este propósito, la compañía se dedica a transformar la manera en que las organizaciones aprovechan la tecnología para generar ventajas competitivas sostenibles, combinando su experiencia en infraestructura cloud, análisis de datos masivos e inteligencia artificial con un enfoque práctico orientado a resultados.

**Visión**

Distillited Consulting aspira a convertirse en "_el socio de IA más responsable del mundo - uno que no solo aconseje, pero tambien que entregue resultados de negocio cuantificables_". Esta visión refleja su compromiso de trascender el rol tradicional de consultoría tecnológica para posicionarse como un aliado estratégico que garantiza la materialización de valor tangible a través de sus soluciones, respaldado por su estatus como AWS Premier Consulting Partner y su reconocimiento en la industria por proyectos innovadores como su solución de IA generativa para el sector asegurador.

## 2. Análisis del Mercado

### 2.1 Investigación de mercado

**Dimensión Económica:**

El mercado de la IA generativa, impulsado por los LLMs, se encuentra en una fase de expansión acelerada. Según el informe "_The Economic Potential of Generative AI_" (publicado por [McKinsey & Company](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/the-economic-potential-of-generative-ai-the-next-productivity-frontier)), esta tecnología podría añadir entre 2.6 y 4.4 billones de dólares anuales a la economía global. Paralelamente, "_Hype Cycle for Artificial Intelligence_" (publicado en [Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-08-05-gartner-hype-cycle-identifies-top-ai-innovations-in-2025)) sitúa a los LLMs en la fase de "meseta de productividad", indicando una maduración tecnológica y una creciente adopción empresarial. Esta adopción, sin embargo, enfrenta dos barreras críticas: el costo computacional y la necesidad de precisión en dominios específicos.

**Dimensión Tecnológica e Innovación**

En respuesta a estas barreras, la literatura técnica reciente evidencia dos corrientes de innovación claras:

- Eficiencia mediante Destilación: Publicaciones como "_DistilBERT, a distilled version of BERT_" ([Sanh et al., 2020](https://arxiv.org/abs/1910.01108)) sentaron las bases, pero investigaciones más recientes como "_The RefinedWeb Dataset for Falcon LLM_" ([Penedo et al., 2023](https://arxiv.org/abs/2306.01116)) y el lanzamiento de la familia Phi de Microsoft en 2024 muestran el esfuerzo industrial por crear modelos "pequeños pero altamente capaces" mediante técnicas avanzadas de destilación y curado de datos.

- Precisión mediante RAG: La arquitectura RAG se ha convertido en el estándar de facto para integrar conocimiento actualizado y externo. El posterior auge de frameworks como LangChain y LlamaIndex (2023-2025) confirma su adopción masiva en el desarrollo de aplicaciones empresariales.

### 2.2 Segmentación del Mercado

El mercado objetivo del sistema que se quiere desarrollar se segmenta en función del nivel de especialización técnica, el contexto organizacional y la necesidad específica relacionada con la optimización de modelos de lenguaje mediante destilación y arquitecturas RAG.

#### Segmento 1: Equipos de Investigación y Desarrollo en Empresas de IA (Segmento Principal)

Este segmento incluye investigadores técnicos y equipos de I+D en empresas tecnológicas como Provectus, dedicadas al desarrollo y optimización de soluciones basadas en LLMs.

**Características del segmento:**

- Alta formación en Machine Learning y NLP.
- Capacidad de infraestructura computacional (HPC o GPUs).
- Interés en evaluación comparativa rigurosa con métricas.

**Necesidades identificadas:**

- Determinar si el uso de RAG en el teacher mejora efectivamente la calidad del modelo student.
- Reducir costos manteniendo desempeño.
- Tomar decisiones basadas en métricas cuantificables.

#### Segmento 2: Investigación Académica en NLP y Sistemas de IA

Incluye grupos de investigación universitarios e instituciones académicas que trabajan en destilación, evaluación de modelos y sistemas híbridos LLM + RAG.

**Características del segmento:**

- Enfoque en investigación aplicada y generación de conocimiento científico.
- Uso de LLMs como objeto de estudio y no necesariamente como producto comercial.

**Necesidades identificadas:**

- Contar con un entorno experimental reproducible.
- Aplicar métricas estadísticas comparativas.
- Evaluar el impacto de arquitecturas híbridas.
- Generar evidencia empírica para publicaciones científicas.

#### Segmento 3: Empresas que Implementan Sistemas Conversacionales Especializados

Este segmento incluye empresas que utilizan LLMs para asistentes internos, sistemas de atención al cliente o herramientas especializadas de dominio.

**Características del segmento:**

- Implementación práctica de LLMs en entornos productivos.
- Restricciones de costo, latencia y eficiencia computacional.
- Necesidad de confiabilidad y consistencia en respuestas.

**Necesidades identificadas:**

- Disminuir latencia y consumo de recursos.
- Reducir tasas de alucinación.
- Mejorar la eficiencia operativa manteniendo calidad semántica.

### 2.3 Clientes Objetivo

## 3. Producto o Servicio

### 3.1 Descripción del Producto / Servicio

### 3.2 Propuesta de Valor

La propuesta de valor del sistema se fundamenta en ofrecer un entorno experimental controlado que permita comparar, de manera objetiva y cuantificable, dos enfoques de destilación de modelos de lenguaje: destilación tradicional y destilación a partir de un *teacher* apoyado por RAG.

El principal beneficio para el cliente (equipos de investigación y desarrollo en inteligencia artificial) es la reducción de incertidumbre técnica en la toma de decisiones arquitectónicas. En lugar de adoptar el uso de RAG previo a la destilación como una suposición teórica, el sistema permite validar empíricamente si dicho enfoque genera mejoras reales en desempeño, calidad y eficiencia.

Entre los beneficios clave se destacan:

- **Toma de decisiones basada en evidencia:** comparación directa entre enfoques bajo condiciones experimentales controladas.
- **Optimización del balance costo-desempeño:** análisis del impacto del uso de RAG en métricas como calidad de respuesta, latencia y tasas de alucinación.
- **Internalización del conocimiento externo:** evaluación de la posibilidad de transferir capacidades del sistema RAG al modelo estudiante, reduciendo dependencia de recuperación en tiempo de inferencia.

De esta manera, el sistema no solo implementa un experimento comparativo, sino que proporciona una herramienta estratégica para organizaciones que buscan optimizar arquitecturas basadas en LLMs, minimizando riesgos técnicos y maximizando eficiencia operativa.

## 4. Casos de Pruebas (CP)

### 4.1 Casos de Pruebas

En esta sección se documentan los Casos de Prueba (CP) asociados a las Historias de Usuario (HU) del proyecto.

Inicialmente, según lo establecido en el entregable, las HU del Sprint 1 debían contar con criterios de aceptación y casos de prueba funcionales asociados en la herramienta de gestión de proyectos (Backlog). Sin embargo, se realizó la definición de Casos de Prueba no solo para las historias del Sprint 1, sino para la totalidad del backlog del proyecto.

Para cada historia de usuario se estructuró la información de la siguiente manera:

- Definición de la HU (formato: *Como – quiero – para*).
- Criterios de Aceptación (CA).
- Casos de Prueba (CP) asociados explícitamente a cada criterio de aceptación.

Los criterios de aceptación se redactaron siguiendo una estructura verificable y orientada a comportamiento, alineada con el formato sugerido:

> “Dada la situación X, cuando ocurre el evento Y, entonces debe suceder Z”.

Cada Caso de Prueba:

- Está vinculado a un criterio de aceptación específico.
- Describe claramente la acción a ejecutar.
- Define qué se debe verificar para considerar el criterio como cumplido.
- Permite validar funcionalmente la Historia de Usuario.

La estructura utilizada para los Casos de Prueba es la siguiente:

- **ID del Caso de Prueba**
- **Criterio de Aceptación asociado**
- **Descripción del Caso de Prueba**

Para verificar la totalidad de las Historias de Usuario, sus criterios de aceptación y los Casos de Prueba asociados, puede redirigirse al backlog completo en el siguiente enlace:

[Enlace al Backlog](https://github.com/users/Alejoso/projects/6)

### 4.2 Ejecución de Pruebas y Reporte de Errores

### 4.3 Conexión HUCP-Errores