# Sprint 1 – Primera versión del Caso de Negocio

## 1. Descripción del Negocio

### 1.1 Descripción del Negocio

### 1.2 Misión y Visión

**Misión**

La misión de Provectus es "_bring the power of cloud, data, and AI to reimagine how businesses operate, compete, and deliver customer value_". En línea con este propósito, la compañía se dedica a transformar la manera en que las organizaciones aprovechan la tecnología para generar ventajas competitivas sostenibles, combinando su experiencia en infraestructura cloud, análisis de datos masivos e inteligencia artificial con un enfoque práctico orientado a resultados.

**Visión**

Provectus aspira a convertirse en "_the world's most accountable AI partner – one that doesn't just advise, but delivers measurable business outcomes_". Esta visión refleja su compromiso de trascender el rol tradicional de consultoría tecnológica para posicionarse como un aliado estratégico que garantiza la materialización de valor tangible a través de sus soluciones, respaldado por su estatus como AWS Premier Consulting Partner y su reconocimiento en la industria por proyectos innovadores como su solución de IA generativa para el sector asegurador.

## 2. Análisis del Mercado

### 2.1 Investigación de mercado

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
- Evaluar impacto de arquitecturas híbridas.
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

### 4.2 Ejecución de Pruebas y Reporte de Errores

### 4.3 Conexión HUCP-Errores