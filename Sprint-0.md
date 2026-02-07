# Sprint 0 – Definición del Producto

## 1. Generalidades del Proyecto

### 1.1 Descripción del problema y su solución software

El proyecto que se desarrollará aborda una necesidad investigativa relacionada con la evaluación de técnicas de destilación aplicadas a modelos de lenguaje de gran tamaño (LLMs). En particular, se busca analizar qué enfoque de destilación ofrece un mejor desempeño cuando se evalúa mediante métricas objetivas y cuantificables.

Actualmente existe la destilación tradicional que se basa en entrenar un LLM pequeño mediante un LLM grande, para posteriormente agregarle un sistema RAG. La propuesta que ofrecemos consiste en alimentar el LLM grande con el RAG antes del proceso de destilación. Sin embargo, no es evidente cuál de estas técnicas produce mejores resultados en términos de calidad, eficiencia y desempeño del modelo resultante.

Como respuesta a esta necesidad, el proyecto propone el desarrollo de un software experimental que permita llevar a cabo una comparación sistemática entre ambos enfoques. El sistema implementará dos escenarios principales:

- Destilación clásica de un LLM profesor hacia un LLM estudiante.
- Destilación de un LLM profesor apoyado por un sistema RAG hacia un LLM estudiante.

Ambos enfoques serán evaluados utilizando métricas objetivas y cuantificables, con el fin de determinar cuál proceso de destilación genera un mejor desempeño. De esta manera, el proyecto busca aportar evidencia que sirva como base para la toma de decisiones en el diseño y optimización de sistemas basados en LLMs.

### 1.2 Personas y roles del proyecto

### 1.3 Público objetivo y contexto

El sistema a desarrollar está orientado principalmente a investigadores de la empresa Provectus, quienes actúan como cliente del proyecto. Estos usuarios cuentan con formación técnica en áreas relacionadas con ciencia de datos, aprendizaje automático y modelos de lenguaje, y están interesados en analizar y comparar el desempeño de diferentes técnicas de destilación de LLMs.

Los investigadores interactuarán con el sistema con el fin de observar los diferentes escenarios de destilación y analizar los resultados obtenidos. Se espera que los usuarios tengan conocimientos previos sobre modelos de lenguaje, metodologías experimentales y análisis de resultados, por lo que el sistema prioriza la claridad en la presentación de métricas y resultados.

En cuanto al contexto tecnológico, el sistema se ejecutará en un entorno computacional que permita el entrenamiento y evaluación de modelos de lenguaje. Esto incluye infraestructura de software compuesta por sistemas operativos basados en Linux, bibliotecas especializadas en aprendizaje automático y procesamiento de lenguaje natural. A nivel de hardware, el sistema interactuará con equipos de cómputo de alto rendimiento, preferiblemente con acceso a unidades de procesamiento gráfico (GPU), necesarias para la ejecución eficiente de los procesos de destilación y evaluación.

Adicionalmente, el sistema podrá interactuar con servicios externos para la gestión de datos, almacenamiento de resultados y recuperación de información en el caso del enfoque basado en RAG.

### 1.4 Descripción del proceso de interacción

### 1.5 Glosario de términos

## 2. Determinación de Necesidades

### 2.1 Requisitos funcionales

### 2.2 Análisis de la competencia

## 3. User Story Mapping y Backlog del Producto

### 3.1 Story Mapping

### 3.2 Backlog del producto

### 3.3 Planeación del Sprint 1

## 4. Diseño de la Arquitectura

### 4.1 Alcance del MVP

### 4.2 Dimensiones del sistema y requisitos no funcionales

### 4.3 Modelado del dominio

### 4.4 Descripción de los componentes

### 4.5 Diagrama de componentes del sistema

## 5. Diseño de Interfaces

### 5.1 Prototipo

### 5.2 Prueba de prototipo

## 6. Evidencias de Ceremonias

### 6.1 Actas de reuniones

### 6.2 Fotografías

### 6.3 Grabaciones
