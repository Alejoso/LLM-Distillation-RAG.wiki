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

| **Nombre**       | **Correo**                                                | **Foto** | **Rol**                                  |
| ---------------- | --------------------------------------------------------- | -------- | ---------------------------------------- |
| Alejandro Tirado | [[atirador1@eafit.edu.co](mailto:atirador1@eafit.edu.co)] | [Foto](#62-fotografías)| Arquitecto RAG                           |
| Simon Garcia     | [[ssgarciav@eafit.edu.co](mailto:ssgarciav@eafit.edu.co)] | [Foto](#62-fotografías)      | Ingeniero de entrenamiento de modelos    |
| Juan Trujillo    | [[jetrujillm@eafit.edu.co](mailto:jetrujillm@eafit.edu.co)] | [Foto](#62-fotografías)      | Ingeniero de datos          |
| Andrés Pérez     | [[aperezq@eafit.edu.co](mailto:aperezq@eafit.edu.co)] | [Foto](#62-fotografías)     | Especialista en evaluación del desempeño |

### 1.3 Público objetivo y contexto

El sistema a desarrollar está orientado principalmente a investigadores de la empresa Provectus, quienes actúan como cliente del proyecto. Estos usuarios cuentan con formación técnica en áreas relacionadas con ciencia de datos, aprendizaje automático y modelos de lenguaje, y están interesados en analizar y comparar el desempeño de diferentes técnicas de destilación de LLMs.

Los investigadores interactuarán con el sistema con el fin de observar los diferentes escenarios de destilación y analizar los resultados obtenidos. Se espera que los usuarios tengan conocimientos previos sobre modelos de lenguaje, metodologías experimentales y análisis de resultados, por lo que el sistema prioriza la claridad en la presentación de métricas y resultados.

En cuanto al contexto tecnológico, el proceso de destilación de ambos LLMs estudiantes se ejecutará en un entorno computacional de alto rendimiento (por ejemplo, Apolo), aprovechando su capacidad de cómputo acelerado mediante GPUs NVIDIA H100. Esto permite reducir significativamente los tiempos de entrenamiento y hacer viable la iteración experimental (ajuste de hiperparámetros, generación de supervisión y reentrenamientos), mejorando la eficiencia del pipeline y garantizando que ambos enfoques se evalúen bajo condiciones controladas y comparables.

Por otro lado, la aplicación podrá ejecutarse en Linux y Windows, priorizando portabilidad y facilidad de acceso para el equipo y los investigadores. Dado que en la fase de uso interactivo la App consumirá principalmente los modelos estudiantes (más ligeros que el teacher), se busca que incluso equipos con recursos moderados puedan correr las pruebas y comparar resultados entre ambos procesos de destilación, sin depender de infraestructura HPC para cada ejecución.

Adicionalmente, el sistema podrá interactuar con servicios externos para la gestión de datos, almacenamiento de resultados y recuperación de información en el caso del enfoque basado en RAG.

#### Diagrama de contexto:
<img width="892" height="411" alt="Diagrama de Contexto drawio (2)" src="https://github.com/user-attachments/assets/8942574c-514d-471c-9235-ccf3d95b197f" />


### 1.4 Descripción del proceso de interacción

El Investigador de Provectus, o Usuario casual, interactúa con una plataforma web diseñada para comparar dos condiciones experimentales asociadas al proceso de destilación: A (Destilación tradicional) y B (Destilación con uso de RAG en el LLM Profesor).
Al ingresar, el usuario visualiza una barra de navegación con cuatro secciones: Home, News, PlayGround y Dashboard. Desde esta barra, el usuario podrá desplazarse libremente entre las vistas del sistema.

En Home, el usuario observa una presentación general del proyecto y su propósito: comparar modelos destilados “con” y “sin” RAG (Retrieval-Augmented Generation). El usuario presiona el botón Explore para continuar a la siguiente sección de News.

En News, el usuario encuentra una vista informativa con tarjetas que describen componentes del estudio (por ejemplo: definición del alcance, diseño del pipeline de destilación y selección de modelos). A la izquierda, el usuario puede filtrar o explorar por categorías.

En PlayGround, el usuario realiza pruebas de forma interactiva mediante una dinámica de “pregunta de prueba”:
1. El usuario escribe una pregunta de evaluación.
2. El usuario presiona el botón Throw it para enviar la consulta.
3. El sistema procesa la misma pregunta bajo las dos condiciones:
   A: respuesta generada por el flujo/modelo destilado tradicionalmente.
   B: respuesta generada por el flujo/modelo asociado a la destilación usando RAG en el LLM Profesor.
4. El sistema muestra ambas respuestas en paralelo para facilitar la comparación visual.
5. Al finalizar, el usuario presiona Analyze results para ver una comparativa de ambas respuestas.
En esta etapa, la interacción es deliberadamente simétrica: el usuario envía una sola pregunta y el sistema garantiza que ambas condiciones respondan sobre el mismo input para preservar la comparabilidad.

En Dashboard, el usuario consulta resultados agregados y métricas comparativas entre A y B. El usuario puede seleccionar el tipo de métrica que desea observar. Al elegir una métrica, el sistema actualiza el panel principal mostrando dos tarjetas comparables:
A (Destilación tradicional)
B (Destilación con RAG en el LLM Profesor)
En cada tarjeta, el sistema presenta el valor correspondiente a la métrica seleccionada, permitiendo contrastar desempeño de manera directa.

### Diagrama de Flujo:
```mermaid
flowchart TD
    A["Actor: Investigador<br/>o Usuario casual"] --> B["Ingresar a la plataforma web"]
    B --> C["Barra de navegación<br/>Home · News · PlayGround · Dashboard"]

    C --> D["Home<br/>Presentación del proyecto y propósito"]
    D --> E{¿Presiona 'Explore'?}
    E -- "Sí" --> F["News<br/>Tarjetas informativas<br/>+ Filtros por categorías"]
    E -- "No" --> C

    F --> G{¿Ir a PlayGround?}
    G -- "Sí" --> H["PlayGround<br/>Escribir pregunta de evaluación"]
    G -- "No" --> C

    H --> I["Click 'Throw it'"]
    I --> J["Condición A<br/>Destilación tradicional"]
    I --> K["Condición B<br/>Teacher con RAG"]

    J --> L["Respuesta A"]
    K --> M["Respuesta B"]
    L --> N["Mostrar comparación lado a lado<br/>A vs B"]
    M --> N

    N --> O{¿Click 'Analyze results'?}
    O -- "Sí" --> P["Consolidar ejecución<br/>Registrar resultados y métricas"]
    O -- "No" --> H

    P --> Q["Dashboard<br/>Seleccionar métrica a visualizar"]
    Q --> R["Mostrar 2 tarjetas comparables<br/>A (tradicional) vs B (RAG)"]
    R --> S{¿Nueva pregunta?}
    S -- "Sí" --> H
    S -- "No" --> T["Fin / Salir"]
```

### 1.5 Glosario de términos

- LLM (Large Language Model):  
Modelo de lenguaje entrenado con grandes volúmenes de texto capaz de comprender y generar lenguaje natural. En el proyecto se utiliza tanto como modelo teacher como student.

- Destilación de Modelos:  
Técnica que transfiere el conocimiento de un modelo grande a uno más pequeño, reduciendo costos computacionales y manteniendo un desempeño aceptable.

- Teacher Model:  
Modelo de mayor tamaño y capacidad que guía el aprendizaje del modelo student durante el proceso de destilación.

- Student Model:  
Modelo más ligero que aprende a imitar el comportamiento del teacher y es el modelo final evaluado en el proyecto.

- Destilación Simple de LLM:  
Proceso de destilación donde el modelo student aprende únicamente a partir de las respuestas generadas por el teacher, sin utilizar información externa.

- RAG (Retrieval-Augmented Generation):  
Arquitectura que combina un modelo generativo con un sistema de recuperación de información externa para generar respuestas más informadas.

- Destilación de LLM con RAG:  
Enfoque de destilación en el cual el modelo student aprende a partir de un teacher que utiliza RAG, incorporando conocimiento externo durante el entrenamiento.

- Retriever:  
Componente del sistema RAG encargado de recuperar documentos relevantes desde una base de conocimiento a partir de una consulta de entrada.

- Base de Conocimiento:  
Conjunto de documentos externos utilizados por el sistema RAG para enriquecer la generación de respuestas.

- Métricas de Evaluación:  
Medidas cuantificables utilizadas para comparar la destilación simple y la destilación con RAG, considerando calidad de respuesta, relevancia y eficiencia.

- Latencia:  
Tiempo que tarda el modelo en generar una respuesta, utilizado como métrica de eficiencia computacional.

- Embeddings:  
Representaciones vectoriales de textos que capturan su significado semántico. Permiten comparar consultas y documentos mediante medidas de similitud y son fundamentales para los procesos de recuperación de información en sistemas RAG.

- Vector Database (Base de Datos Vectorial):  
Sistema de almacenamiento especializado en guardar y consultar vectores de alta dimensión. Se utiliza para realizar búsquedas por similitud semántica de manera eficiente y es un componente clave en la arquitectura RAG.

- Context Augmentation:  
Proceso de enriquecer la entrada del modelo generativo con información externa recuperada.

- Chunking:  
Técnica que divide documentos largos en fragmentos más pequeños para mejorar la calidad de los embeddings y el proceso de recuperación de información.

- Query Embedding:  
Embedding generado a partir de la consulta del usuario, utilizado para compararlo con los embeddings almacenados en la base de datos vectorial.

- Document Embedding:  
Embedding generado a partir de documentos o fragmentos de texto almacenados en la base de conocimiento.

- Overlapping:  
Técnica utilizada junto con el chunking que consiste en solapar parcialmente fragmentos consecutivos de un documento con el fin de preservar contexto y mejorar la recuperación de información relevante.

- Métricas de Similitud:  
Medidas matemáticas utilizadas para cuantificar la cercanía semántica entre embeddings en un espacio vectorial de alta dimensión.

- Similitud de Coseno:  
Métrica de similitud que calcula el coseno del ángulo entre dos vectores y se utiliza ampliamente para comparar embeddings en sistemas de recuperación de información.

- LLM as a Judge:  
Enfoque de evaluación en el cual un modelo de lenguaje actúa como evaluador automático de las respuestas generadas, calificando aspectos como relevancia, coherencia y calidad semántica.

- Baseline:  
Nivel de desempeño inicial utilizado como punto de comparación. En este proyecto corresponde al rendimiento del modelo teacher sin el uso de RAG.

- Lessons:  
Conjunto de datos de entrenamiento curado y generado por el modelo teacher. Incluye consultas, razonamientos intermedios y respuestas finales utilizadas por el modelo student para aprender.

- Data Synthesis:  
Proceso mediante el cual un modelo de lenguaje genera automáticamente sus propios datos de entrenamiento, reduciendo la necesidad de anotación humana y permitiendo escalar el proceso de aprendizaje.

- Soft Targets:  
Distribuciones de probabilidad producidas por el modelo teacher sobre las posibles salidas, utilizadas durante la destilación para proporcionar información más rica que una respuesta discreta.

- Distillation Training Loop:  
Ciclo de entrenamiento en el cual el modelo student genera predicciones, las compara con las soft targets del modelo teacher, calcula una función de pérdida y ajusta sus parámetros para aproximar su comportamiento.

- KL Divergence (Kullback-Leibler Divergence):  
Métrica utilizada para medir la diferencia entre dos distribuciones de probabilidad. En destilación se emplea para cuantificar qué tan cercana es la distribución del modelo student a la del teacher.

- Perplexity:  
Métrica que evalúa la capacidad de un modelo de lenguaje para predecir una secuencia de texto. Valores más bajos indican un mejor ajuste del modelo a los datos de evaluación.

- Factual Accuracy:  
Medida que evalúa el grado en que las respuestas generadas por el modelo corresponden a hechos verificables y correctos.

- Hallucination Rates:  
Frecuencia con la que un modelo genera información incorrecta, inexistente o no sustentada por los datos de entrada o la base de conocimiento.

- Logical Hallucination:  
Tipo de alucinación en la cual el modelo utiliza hechos correctos pero sigue una cadena de razonamiento incorrecta o inconsistente.

- Knowledge Hallucination:  
Tipo de alucinación en la cual el modelo afirma de manera confiada información que no existe en la base de conocimiento ni en las fuentes utilizadas.

- Reasoning (Chain of Thought):  
Proceso de razonamiento paso a paso que sigue un modelo de lenguaje para llegar desde una consulta inicial hasta una respuesta final.

- Performance Profiling:  
Proceso de medición y análisis del desempeño técnico de un modelo, incluyendo métricas como latencia, uso de memoria y eficiencia computacional.


## 2. Determinación de Necesidades

### 2.1 Requisitos funcionales

Tras haber tenido una reunion con todo el equipo de trabajo ([Evidenciado en las fotos](#61-actas-de-reuniones)), y habiendo aplicado la técnica de _poker planning_ para la priorización de requisitos, se llego a la conclusión de que las épicas y las necesidades del proyecto se dividen en los siguientes requisitos funcionales para el producto: 

| **ID**  | **Requisito** |
|---|---|
| RF-01 | El equipo **DEBE** delimitar explícitamente el alcance del estudio comparativo entre destilación baseline y destilación basada en teacher con RAG. |
| RF-02 | El equipo **DEBE** definir criterios de éxito cuantificables y umbrales mínimos de mejora para determinar superioridad entre enfoques. |
| RF-03 | El equipo **DEBE** mapear y documentar técnicas de destilación aplicables al caso de estudio para justificar las decisiones metodológicas. |
| RF-04 | El equipo **DEBE** mapear y documentar enfoques de RAG y variantes (retrieval, reranking y chunking) relevantes para el caso. |
| RF-05 | El equipo **DEBE** revisar y seleccionar métodos estadísticos usados en comparativos de modelos y documentar su justificación. |
| RF-06 | El equipo **DEBE** seleccionar/obtener el dataset del estudio y definir el esquema de partición (train/val/test). |
| RF-07 | El sistema **DEBE** implementar un pipeline de destilación predeterminado (sin recuperación externa de información) para entrenar un modelo student a partir de un teacher. |
| RF-08 | El equipo **DEBE** definir el formato de supervisión (logits, respuestas o cadenas cortas). |
| RF-09 | El sistema **DEBE** entrenar el modelo student baseline. |
| RF-10 | El equipo **DEBE** definir el diseño de la arquitectura teacher con RAG. |
| RF-11 | El equipo **DEBE** definir la estrategia de chunking y embeddings. |
| RF-12 | El equipo **DEBE** definir la estrategia de prompting del teacher con contexto recuperado. |
| RF-13 | El sistema **DEBE** implementar la destilación del modelo student a partir del teacher con RAG, utilizando como supervisión las salidas generadas bajo el esquema de recuperación y prompting definidos. |
| RF-14 | El equipo **DEBE** definir una rúbrica de evaluación humana (criterios, escala y guía de uso) para calificar respuestas de los modelos. |
| RF-15 | El sistema **DEBERÍA** implementar evaluación mediante LLM-as-a-judge para mejorar la consistencia de calificación. |
| RF-16 | El sistema **DEBE** implementar evaluación automática mediante métricas específicas de la tarea. |
| RF-17 | El sistema **DEBE** mostrar las respuestas de baseline y teacher+RAG en comparación lado a lado, para que el usuario pueda interactuar con los LLM estudiantes. |
| RF-18 | El sistema **DEBERÍA** mostrar un panel de resultados globales del estudio, incluyendo métricas agregadas y comparaciones entre enfoques. |
| RF-19 | El sistema **PUEDE** mostrar las métricas exactas asociadas a un prompt.  |
| RF-20 | El usuario **PUEDE** exportar resultados en formatos CSV, JSON y PDF. |

### 2.2 Análisis de la competencia

En un primer momento, se encontraron 3 artículos relacionados con el tema de investigación, todos publicados bajo el dominio de Cornell University.
- Fine-tuning with RAG for Improving LLM Learning of New Skills (https://arxiv.org/abs/2510.01375), el cual fue escrito por Humaid Ibrahim, Nikolai Rozanov y Marek Rei, habla sobre como se usa el RAG para mejorar el rendimiento, evitar el uso de comandos redundantes y el mal manejo de las restricciones generadas por el ambiente del LLM . Pese a estos beneficios, se encontró que esta herramienta tienen algunos desventajas como el constante manejo de entidades externas de conocimiento, generando un costo computacional extra considerable, por lo que se decidió proponer una protocolo para convertir tiempo de inferencia en nuevas competencias adquiridas por medio de destilación. Este es bastante similar a la investigación, sin embargo se diferencia en el punto en que se genera la información para el RAG, puesto que en el articulo se ve que usan “pistas” y “extractos” en lugar de tener un dataset más poblado y robusto.

- LLM Pruning and Distillation in Practice: The Minitron Approach (https://arxiv.org/abs/2408.11796) es otro articulo relevante, puesto que habla sobre distintas estrategias de Destilación y Pruning, y como cada una afecta de manera positiva o negativa a la creación y entrenamiento de nuevos LLMs especializados, en especial cuando el acceso a datasets necesarios para la destilación se ve limitado. Este se diferencia de la investigación en el hecho de que las estrategias del articulo no hacen uso de la herramienta del RAG, y que en la investigación el acceso al dataset sera mas abierto a la hora de destilar.

- El documento “DRAG” (https://arxiv.org/abs/2506.01954), escrito por Jennifer Chen, Aidar Myrzakhan, Yaxin Luo, Hassaan Muhammad Khan, Sondos Mahmoud Bsharat, Zhiqiang Shen, aborda cómo se puede usar RAG (Retrieval-Augmented Generation) para mejorar el aprendizaje de modelos de lenguaje más pequeños (SLMs) a partir de grandes modelos de lenguaje (LLMs). Se muestra que esta técnica permite transferir conocimiento de manera más eficiente, reducir alucinaciones y mejorar la fidelidad de las respuestas al integrar evidencia externa organizada en estructuras de grafos de conocimiento. Pese a estos beneficios, se identifican limitaciones importantes, como el manejo constante de entidades externas y el costo computacional asociado a la recuperación de información y la construcción de grafos, lo que puede afectar la eficiencia general del sistema. Para mitigar esto, los autores proponen un protocolo de destilación que convierte la información generada por los LLMs durante la recuperación y la construcción de grafos en conocimiento internalizado para los SLMs, reduciendo la necesidad de consultas externas continuas. Pese a sus similitudes, el articulo difiere de la investigación en las tecnologías usadas (Tanto modelos como frameworks) así como en las técnicas y métricas usadas para analizar los resultados/desempeño.

## 3. User Story Mapping y Backlog del Producto

### 3.1 Story Mapping

[![Story Mapping P2](https://github.com/user-attachments/assets/11458769-893b-4a4a-bcf4-3d5066eab980)](https://github.com/user-attachments/assets/11458769-893b-4a4a-bcf4-3d5066eab980)

### 3.2 Backlog del producto

El backlog del producto se encuentra en la sección Project del Repositorio.

Enlace al backlog:  
https://github.com/users/Alejoso/projects/6/views/1

### 3.3 Planeación del Sprint 1

El sprint planning se encuentra en la sección Project del Repositorio.

Enlace al backlog:  
https://github.com/users/Alejoso/projects/6/views/1

## 4. Diseño de la Arquitectura

### 4.1 Alcance del MVP

El presente desarrollo de software tiene como finalidad, más allá de su despliegue en un entorno productivo, constituirse como un ejercicio investigativo. Esta iniciativa busca permitir tanto al **equipo de desarrollo** como al cliente **Mateo Ríos Querubín** y a la empresa que representa, **Provectus**, obtener conclusiones técnicas sobre el uso o no uso de un sistema Retrieval-Augmented Generation (RAG) aplicado a un LLM maestro, previo al proceso de destilación del modelo. Asimismo, se pretende analizar el impacto de esta decisión en el desempeño del LLM estudiante.

En este contexto, el proyecto prioriza la experimentación controlada sobre la construcción de un sistema orientado a producción. Por lo tanto, el alcance funcional del sistema será deliberadamente limitado en términos de reglas de negocio, modelado extensivo de entidades y componentes UX/UI.

En contraste, el desarrollo tendrá un enfoque principalmente orientado al Backend, donde se concentrarán los esfuerzos de diseño, implementación y evaluación, especialmente en los mecanismos de integración entre RAG, el entrenamiento y la destilación de modelos de lenguaje, con el objetivo de soportar una aplicación web optimizada para computadores.

Los resultados serán analizados a partir de un conjunto de criterios de evaluación definidos durante las fases posteriores del proyecto, los cuales estarán orientados a observar el impacto del uso de RAG en el desempeño, eficiencia y comportamiento general del modelo estudiante frente al modelo maestro, con el objetivo de generar conocimiento aplicable a futuros desarrollos.

### 4.2 Dimensiones del sistema y requisitos no funcionales

Este sistema se concibe como un prototipo de investigación orientado a ejecutar experimentos reproducibles y a soportar una demo académica en Streamlit, no como un servicio de producción. Por tanto, se espera un uso de baja concurrencia (aprox. 1–3 usuarios simultáneos) y una carga moderada (del orden de 1–5 solicitudes por segundo en picos breves). La meta de rendimiento es mantener una latencia interactiva para consultas individuales bajo estas condiciones, y en caso de sobrecarga o fallos el sistema debe manejarlos de forma robusta dando información al usuario sobre lo ocurrido. El alcance experimental también se acota por el tamaño del escenario: el RAG operará sobre un corpus definido para el estudio (con límites explícitos en número de documentos/chunks y top-k recuperado).

#### Requisitos no funcionales

1. Manejo robusto de fallos (timeouts, reintentos, fallback)
2. UI clara para comparar lado a lado (sin ambigüedad)
3. Controlar la latencia máxima por consulta en la demo
4. Arquitectura modular (UI / core / evaluación / datos)
5. Compatibilidad multi-OS (Windows/Linux)

### 4.3 Modelado del dominio

Dado que el presente proyecto tiene un carácter investigativo y teórico, no cuenta con un componente significativo asociado al dominio del negocio. No obstante, uno de los elementos centrales del desarrollo es la implementación de un esquema de *Retrieval-Augmented Generation* (RAG) para uno de los modelos de lenguaje maestros.

En este contexto, y considerando que dicha arquitectura se apoya en una base de datos vectorial para realizar una recuperación eficiente y precisa de la información utilizada durante la generación de respuestas, se presenta a continuación el diagrama entidad–relación correspondiente a esta base de datos:

<img width="888" height="330" alt="ERP2" src="https://github.com/user-attachments/assets/222c1a51-9eb2-44e5-a384-c841a301a79c" />

*Figura: Diagrama Entidad–Relación de la base de datos vectorial*

En el diagrama se identifica la entidad **Chunk**, la cual representa una porción de texto almacenada en la base de datos vectorial. Las instancias de esta entidad son el resultado del proceso de *text chunking*, en el cual se define de manera uniforme el tamaño de cada fragmento, así como el grado de superposición (*overlapping*) entre fragmentos consecutivos. Esta superposición permite duplicar los últimos caracteres de un *chunk* en el siguiente, con el fin de preservar el contexto semántico del texto original.

Adicionalmente, se presenta la entidad **Documento**, la cual corresponde a la agregación lógica de todos los *chunks* que conforman un mismo texto fuente. Finalmente, el atributo **Embedding** representa la codificación vectorial semántica del contenido textual de cada *chunk*, utilizada posteriormente en los procesos de recuperación y generación de respuestas dentro del sistema RAG.

### 4.4 Descripción de los componentes

**LLM maestro**: Modelo de mayor capacidad que actúa como _teacher_ en el proceso de destilación. Genera salidas supervisadas (p. ej., respuestas y/o distribuciones) y/o ejemplos sintéticos que sirven como señal de entrenamiento para los modelos estudiantes. En la variante con RAG, el maestro incorpora evidencia recuperada desde la base vectorial para producir respuestas más informadas.

**LLM estudiante A (baseline)**: Modelo resultante de la destilación **sin** apoyo de RAG en el teacher. Se integra directamente en la aplicación y responde a las consultas del usuario en tiempo de inferencia.

**LLM estudiante B (teacher con RAG)**: Modelo resultante de la destilación donde el _teacher_ utiliza un sistema RAG durante la generación de la señal de entrenamiento. Este estudiante también se integra directamente en la aplicación para responder consultas. _(Nota: el uso de RAG ocurre en el teacher durante destilación, no necesariamente en el estudiante en producción.)_

**Sistema RAG**: Subsistema encargado de recuperar contexto relevante desde una base de datos vectorial (embeddings) a partir de una consulta. Proporciona al LLM maestro fragmentos de información (top-k) que este usa para generar respuestas con mayor soporte en conocimiento externo.

**Base de datos vectorial**: Almacena documentos y/o _chunks_ del dominio seleccionado junto con sus embeddings, permitiendo búsqueda semántica eficiente. Su propósito es habilitar el acceso a información específica del dominio que el modelo no necesariamente vio durante su entrenamiento original.

**App**: Interfaz (GUI) donde el usuario ingresa prompts y compara, lado a lado, las respuestas del estudiante A y del estudiante B. Además, presenta métricas asociadas al desempeño para apoyar el análisis comparativo del estudio.

### 4.5 Diagrama de componentes del sistema

El diseño propuesto responde a la naturaleza experimental de la aplicación: más que un sistema orientado a producción, se busca una plataforma que permita comparar de forma controlada dos condiciones de destilación y sostener conclusiones defendibles. Por eso el LLM maestro se ubica como generador de supervisión y motor de entrenamiento, mientras que los LLM estudiante A y B quedan como artefactos finales que consumirá la App. Esta separación de responsabilidades favorece la validez interna del experimento (mismas preguntas y misma interfaz, pero distinto proceso de destilación), y reduce el riesgo de mezclar variables al mantener el cambio principal en el mecanismo de generación del teacher (con o sin apoyo del RAG) en lugar de alterar también el flujo de inferencia.

![WhatsApp Image 2026-02-06 at 10 26 32 PM](https://github.com/user-attachments/assets/e10d44b3-8ed3-401d-b6f8-5f8baf2abd15)

## 5. Diseño de Interfaces

### 5.1 Prototipo

Dentro de la concepción del proyecto, se tienen ciertas metricas preliminares pactadas con el cliente (Aún no fijas). Es por este motivo, que dentro del prototipo en la sección dashboard están representadas como rectangulos blancos ya que todo dependerá de como se vaya desarrollando el proyecto y naturalmente al común acuerdo llegado entre el equipo de desarrollo (estudiantes) y el cliente sobre las metricas y graficos a usar. A continuación el link para la visualización del prototipo:

[Link de visualización Prototipo](https://www.figma.com/proto/UAQafADniVv5zuOM9HQTR0/LLM-Distillation-vs-RAG?node-id=30-140&p=f&t=F4vihaGeNA1p2txO-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=2%3A3)

### 5.2 Prueba de prototipo


| ID de Caso | Escenario                                                                                                 | Pasos de Prueba                                                                                                                                  | Resultado Esperado                                                                                                                                                   | Resultado Obtenido                                                                                                                                         | Estatus      | Comentarios                                                                                                         |
| ---------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------- |
| HU-017-CP1 | El usuario de la demo puede ingresar un prompt y comparar respuestas **A vs B** lado a lado (PlayGround). | 1. Abrir la app.2. Ir a **PlayGround**.3. Escribir o pegar una pregunta en **Test Question**.4. Presionar **Throw it**.                          | Se muestran dos respuestas en paralelo: **A** (baseline / teacher sin RAG) y **B** (destilado desde teacher con RAG), claramente separadas y legibles.               | Se generaron dos respuestas en paralelo (A y B). Ambas aparecen en contenedores separados, con scroll interno cuando la respuesta es larga.                | **Aprobado** |                                                                                                                     |
| HU-017-CP3 | Validación de entrada vacía en PlayGround.                                                                | 1. Ir a **PlayGround**.2. Dejar el campo de pregunta vacío.3. Presionar **Throw it**.                                                            | El sistema impide la ejecución (botón deshabilitado o mensaje de validación) y no genera respuestas con input vacío.                                                 | Con el campo vacío, el botón aparece deshabilitado y no permite ejecutar. También se muestra un mensaje corto indicando que se debe ingresar una pregunta. | **Aprobado** |                                                                                                                     |
| HU-018-CP1 | El usuario del proyecto puede ver un panel con resultados globales del estudio (Dashboard).               | 1. Ir a la pestaña **Dashboard**.2. Verificar que existan paneles comparativos para **A** y **B**.                                               | Se renderiza un panel con comparación **A vs B**, mostrando secciones de información y contenedores para métricas globales del estudio sin elementos rotos/cortados. | El Dashboard carga sin errores; se muestran secciones para A y B con contenedores de métricas (placeholders/valores) y elementos alineados correctamente.  | **Aprobado** |                                                                                                                     |
| HU-019-CP2 | Las métricas se presentan con claridad y consistencia entre A y B.                                        | 1. Ejecutar HU-019-CP1.2. Revisar unidades, etiquetas y formato en ambos paneles.                                                                | Cada métrica incluye etiqueta clara (nombre), formato consistente (misma unidad/escala) y permite comparar A vs B sin ambigüedad.                                    | Las métricas revisadas mantienen mismo nombre/formato entre A y B. No se identificaron unidades mezcladas ni escalas inconsistentes en los paneles.        | **Aprobado** | Sugerencia: incluir tooltips con definición corta de cada métrica (y rango esperado) para facilitar interpretación. |
| HU-022-CP1 | La UI es clara y sin ambigüedad para comparar modelos (consistencia visual).                              | 1. Navegar entre **Home / News / PlayGround / Dashboard**.2. Ejecutar una comparación en PlayGround.3. Revisar el Dashboard y alternar métricas. | La navegación funciona, el tab activo se resalta, los elementos clave (A/B, botones, textos) son legibles, y la comparación se entiende sin confusión.               | Navegación correcta entre vistas. El tab activo se identifica claramente. La comparación A/B se entiende y la jerarquía visual guía bien la lectura.       | **Aprobado** |                                                                                                                     |
| HU-022-CP2 | La UI mantiene legibilidad y estructura en diferentes tamaños de ventana.                                 | 1. Abrir la app en pantalla grande.2. Reducir el ancho de la ventana progresivamente.3. Verificar PlayGround y Dashboard.                        | La interfaz no se rompe: no hay solapamientos críticos, los textos no se salen del contenedor y la comparación A/B sigue siendo interpretable.                       | En pantallas medianas se mantiene bien. En ancho reducido, las columnas A/B pasan a layout vertical y siguen siendo legibles.                              | **Aprobado** |                                                                                                                     |


## 6. Evidencias de Ceremonias

### 6.1 Actas de reuniones
<img width="1148" height="729" alt="image" src="https://github.com/user-attachments/assets/0c715b90-81eb-4dcb-921b-2e970dcbf483" />
<img width="1129" height="514" alt="image" src="https://github.com/user-attachments/assets/761462d6-85d6-465f-9667-77a7495c41c2" />

### 6.2 Fotografías
<img width="1280" height="750" alt="image" src="https://github.com/user-attachments/assets/2a18aa55-7979-407e-be45-7e3331d38d61" />
<img width="1600" height="550" alt="image" src="https://github.com/user-attachments/assets/7fd79af2-b137-4407-8aa5-6e6c54b01344" />
