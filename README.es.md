🇪🇸 **Español** · 🇺🇸 [English](README.md)

# Erick Guarnizo

**Conocimientos en ingeniería de datos · Python, SQL, PostgreSQL, dbt**

Ecuador · Abierto a puestos iniciales de ingeniería de datos, en remoto o en EE. UU./Canadá · [LinkedIn](https://www.linkedin.com/in/erick-g-571a7b3b4)

Todavía no he tenido el cargo de ingeniero de datos en una empresa; mi experiencia laboral hasta ahora es una pasantía
de 4 meses en soporte técnico en el Servicio Nacional de Aduana del Ecuador (SENAE, junio a septiembre de 2025). Lo que
sí tengo es un portafolio público de pipelines de datos que diseñé, construí, probé y documenté yo mismo, y uno de
ellos se ejecuta de forma programada en la nube. Cada cifra de esta página enlaza al archivo o a la ejecución de CI que la produjo, para que puedas
comprobarla en vez de creerme.

## Cómo aprendí

Llevo más de dos años aprendiendo programación y datos, de tres formas.

**Universidad.** Ingeniería en Sistemas en la Universidad ECOTEC (2022–2026, me gradúo en diciembre de 2026). Desde
diciembre de 2026 también estudio la Maestría en Inteligencia de Negocios y Ciencia de Datos en la Universidad Espíritu
Santo (UEES).

**Cursos en línea**, en el orden en que los terminé. Los ID de las credenciales están en mi
[perfil de LinkedIn](https://www.linkedin.com/in/erick-g-571a7b3b4).

| Fecha | Certificado | Emisor |
|---|---|---|
| nov. 2024 | CCNA: Introduction to Networks | Cisco |
| dic. 2024 | SQL – Principiante a Avanzado | Udemy |
| ene. 2025 | Hacking Ético y Ciberseguridad | Udemy |
| may. 2026 | Networking para Redes IP · Seguridad Informática | Udemy |
| jul. 2026 | Google Data Analytics Professional Certificate | Google |
| ago. 2026 | IBM Machine Learning Professional Certificate | IBM |
| sept. 2026 | Inteligencia Artificial | EBAC |
| oct. 2026 | Microsoft Office Specialist: Excel Associate (Office 2019) | Microsoft |

**Construyendo proyectos.** Casi todo lo que hay en estos repositorios lo aprendí construyéndolo, con la documentación
oficial, cada proyecto alrededor de una herramienta o un concepto nuevo. Por eso la lista de herramientas es larga,
pero no tengo la misma profundidad en todas; [Herramientas, según cuánto las he usado](#herramientas-según-cuánto-las-he-usado)
dice dónde estoy con cada una.

Cada proyecto tiene una guía paso a paso (`docs/GUIA_PASO_A_PASO.md`) con el porqué de cada paso y preguntas de
entrevista con su respuesta.

## Cómo leer este portafolio

- **Son proyectos independientes, no trabajo pagado.** Elegí datos públicos con problemas reales (datos tardíos,
  duplicados, cambios de esquema, fallos silenciosos) y construí cada proyecto como esperaría que me lo pidieran en
  un trabajo: tests, CI, decisiones de diseño por escrito y una sección sobre lo que salió mal.
- **Se indica qué está desplegado y qué es local.** El [Observatorio laboral del Ecuador](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/observatorio-laboral-ec)
  corre en capas gratuitas de la nube (GitHub Actions, PostgreSQL en Neon, Streamlit Community Cloud). Los demás
  proyectos corren en local con Docker o en emuladores (LocalStack, kind), y cada README lo dice.
- **Los archivos grandes no están en Git.** Los modelos entrenados, los archivos de Power BI y los datos procesados
  se publican como adjuntos de GitHub Releases y se descargan con un script que verifica su checksum.
- **Por qué algunos repositorios tienen pocos commits.** Los primeros proyectos los trabajé en local, en mi
  computadora, y los publiqué en GitHub en noviembre de 2026 con un solo commit de «primera versión» por repositorio,
  así que su historial no muestra el trabajo paso a paso; sus guías explican cada paso. El [historial del observatorio laboral](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/commits/main/observatorio-laboral-ec)
  muestra cómo trabajo en pasos pequeños: un commit por fase, desde la estructura del proyecto hasta la publicación.
- **Documentación bilingüe.** Todos los repositorios tienen sus README completos en inglés (`README.md`) y
  en español (`README.es.md`).

## Cómo trabajo con IA

Construyo con asistentes de IA para programar, como ya lo hacen muchos equipos de datos. Ellos escriben mucho código
rápido; yo hago la ingeniería alrededor:

- **Decido qué construir.** El problema, la fuente de datos, la arquitectura y los compromisos, escritos como
  decisiones de diseño antes del código.
- **Defino qué significa "correcto".** Cuadre contra la fuente, tests que bloquean la publicación, simulacros de
  fallo (`docker kill`, procesos terminados a la fuerza, días con datos defectuosos) y baselines que el modelo tiene
  que superar.
- **No confío en un resultado que no he verificado.** Cada número de esta página sale de un test o una ejecución que
  puedo reproducir, y los README cuentan lo que falló, no solo lo que funcionó.

Elige cualquier archivo de estos repositorios y pregúntame por él: por qué existe, cómo funciona y qué cambiaría.

## Resultados medidos

| Resultado | Evidencia |
|---|---|
| **20 de 20** tasas laborales oficiales reproducidas desde los microdatos y verificadas con tests en un pipeline semanal programado | [Observatorio: ejecuciones](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/actions/workflows/observatorio-laboral-ec-pipeline.yml) |
| **0 duplicados y 0 mensajes perdidos** en bronze y silver tras 3 `docker kill` (2,9 millones de mensajes) | [Streaming: verificación](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/streaming-github-redpanda-spark/reports/metricas/recuperacion/verificacion.json) |
| **41,2 millones** de viajes cargados; fuente = hechos + cuarentena, diferencia **0** en 12 meses | [Almacén de taxis: cuadre](https://github.com/GUAR-NIX/PORTAFOLIO-SQL/blob/main/dw-taxis-nyc-sqlserver/reports/tablas/cuadre_fuente.csv) |
| **410** ejecuciones de backfill y 6.405 controles de calidad registrados | [Airflow: resultados](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/airflow-apis-postgres/reports/resultados.json) |
| AUC **0,98 offline pero 0,50 en producción** con un join ingenuo; **0,65 en ambos** con un join bitemporal | [Almacén bitemporal: fuga](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/almacen-bitemporal/reports/fuga.json) |
| **0 anomalías** en 21.466 versiones de Delta Lake revisadas una a una, con 434 procesos matados | [Delta ACID: campañas](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/delta-acid-concurrencia/reports/campanas.json) |
| **92,50–99,96 %** menos páginas leídas en nueve experimentos de tuning | [Tuning SQL: experimentos](https://github.com/GUAR-NIX/PORTAFOLIO-SQL/blob/main/tuning-sqlserver-citibike/reports/tablas/experimentos_tuning.csv) |

## Proyectos destacados

### [Observatorio laboral del Ecuador](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/observatorio-laboral-ec/README.es.md) · plataforma de datos automatizada

[![CI](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/actions/workflows/observatorio-laboral-ec.yml/badge.svg)](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/actions/workflows/observatorio-laboral-ec.yml)
[![Pipeline semanal](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/actions/workflows/observatorio-laboral-ec-pipeline.yml/badge.svg)](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/actions/workflows/observatorio-laboral-ec-pipeline.yml)

Microdatos públicos de la encuesta de empleo cargados en PostgreSQL y modelados con dbt, programados cada semana en
GitHub Actions sobre capas gratuitas de la nube: modelos dbt incrementales, 37 tests de dbt que bloquean la
publicación, controles de frescura, una API en contenedor y una app pública.

[App en vivo](https://observatorio-laboral-ec.streamlit.app) ·
[Código](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/observatorio-laboral-ec/src/observatorio) ·
[Modelos dbt](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/observatorio-laboral-ec/dbt) ·
[Tests](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/observatorio-laboral-ec/tests) ·
[Arquitectura](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/observatorio-laboral-ec/README.es.md#arquitectura) ·
[Decisiones](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/observatorio-laboral-ec/docs/adr)

### [Streaming de actividad de GitHub](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/streaming-github-redpanda-spark/README.es.md) · Redpanda, Spark, Delta Lake

[![CI](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/actions/workflows/streaming-github-redpanda-spark.yml/badge.svg)](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/actions/workflows/streaming-github-redpanda-spark.yml)

11,4 millones de eventos públicos reproducidos por las capas bronze, silver y gold con ventanas por tiempo de evento,
deduplicación acotada y escrituras idempotentes. Corre en local, en un solo nodo.

[Código](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/streaming-github-redpanda-spark/src/streaming_gh) ·
[Tests](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/streaming-github-redpanda-spark/tests) ·
[Mediciones](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/streaming-github-redpanda-spark/reports)

## Lo que ya puedo aportar a un equipo

- **Pipelines que se pueden ejecutar dos veces.** Cargas idempotentes, marcas de agua, cambios atómicos de partición y backfills que se reanudan.
- **Datos que cuadran.** Totales de control contra la fuente, cuarentena con el motivo y tests que detienen la publicación.
- **Operar la infraestructura de abajo.** Terraform, Ansible, Docker, CI y simulacros de recuperación, en
  [ANDES-HOMELAB](https://github.com/GUAR-NIX/ANDES-HOMELAB/blob/main/README.es.md): un servidor de laboratorio reconstruido desde Git en 7 min 19 s y 6 de 6 simulacros superados.
- **Decisiones por escrito.** Registros de decisiones de arquitectura, lo que falló y cómo se midió cada resultado.

## Lo que quiero aprender en el trabajo

Trabajar con datos de producción que pertenecen a otros equipos, guardias y respuesta a incidentes en pipelines, y
gestión de costes en un almacén gestionado en la nube (Snowflake, BigQuery o Databricks). Son las partes que un
portafolio individual no puede enseñar.

## Más proyectos de ingeniería de datos

| Proyecto | Tecnologías | Medido |
|---|---|---|
| [Almacén bitemporal](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/almacen-bitemporal/README.es.md) | DuckDB, Hypothesis, scikit-learn | Incremental = reconstrucción completa en 2.000 historias aleatorias; 0,66 s frente a 18,6 s por día con 200.000 clientes |
| [CDC desde Wikipedia en vivo](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/cdc-wikipedia-delta/README.es.md) | Replicación lógica de PostgreSQL, Delta Lake | 167.793 cambios en vivo, 9 fallos inyectados, 0 filas distintas |
| [Delta Lake ACID bajo fuego](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/delta-acid-concurrencia/README.es.md) | delta-rs, multiprocessing, PostgreSQL | 434 procesos matados, 0 anomalías; write skew medido |
| [Laboratorio de rendimiento de lakehouse](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/laboratorio-rendimiento-lakehouse/README.es.md) | TPC-H SF10, DuckDB, DataFusion, Delta Lake | 22 consultas con resultados idénticos en 32 combinaciones de diseño y motor |
| [Ingesta programada](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/airflow-apis-postgres/README.es.md) | Airflow, PostgreSQL, Docker Compose | 384 ejecuciones diarias y 26 anuales, con controles que detienen el DAG |
| [Lakehouse](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/lakehouse-iceberg-trino-nessie/README.es.md) | Iceberg, Trino, Nessie, MinIO | Un día defectuoso falla 3 de 7 controles y nunca llega a `main` |
| [Stack de datos por assets](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/modern-data-stack-dagster-dbt/README.es.md) | Dagster, dbt, DuckDB, MinIO | 177,5 millones de observaciones, 45 controles de calidad |
| [Almacén de taxis de NYC](https://github.com/GUAR-NIX/PORTAFOLIO-SQL/blob/main/dw-taxis-nyc-sqlserver/README.es.md) | SQL Server, columnstore, particionado | `SWITCH` de partición en 12–221 ms |
| [Laboratorio de rendimiento SQL](https://github.com/GUAR-NIX/PORTAFOLIO-SQL/blob/main/tuning-sqlserver-citibike/README.es.md) | SQL Server, planes de ejecución | 260 ejecuciones medidas |
| [Alertas de sismos serverless](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/serverless-sismos-localstack/README.es.md) | Terraform, Lambda, DynamoDB (AWS emulado) | 2.080 eventos repetidos, 0 duplicados |

## Repositorios

| Repositorio | Enfoque |
|---|---|
| [PORTAFOLIO-CLOUD](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/README.es.md) | Once proyectos de ingeniería de datos y cloud |
| [PORTAFOLIO-SQL](https://github.com/GUAR-NIX/PORTAFOLIO-SQL/blob/main/README.es.md) | Data warehouses y tuning de consultas en SQL Server y PostgreSQL |
| [ANDES-HOMELAB](https://github.com/GUAR-NIX/ANDES-HOMELAB/blob/main/README.es.md) | Laboratorio de infraestructura, seguridad y recuperación ante desastres |
| [PORTAFOLIO-PYTHON](https://github.com/GUAR-NIX/PORTAFOLIO-PYTHON/blob/main/README.es.md) | Análisis reproducible de datos públicos |
| [PORTAFOLIO-ML](https://github.com/GUAR-NIX/PORTAFOLIO-ML/blob/main/README.es.md) | Machine learning con validación temporal y APIs |
| [PORTAFOLIO-IA](https://github.com/GUAR-NIX/PORTAFOLIO-IA/blob/main/README.es.md) | Aplicaciones con LLM locales evaluadas contra modelos más simples |

## Herramientas, según cuánto las he usado

| Nivel | Herramientas |
|---|---|
| **A diario: en casi todos los proyectos** | Python (pandas, pytest), SQL, Git, GitHub Actions |
| **Usadas en más de un proyecto** | PostgreSQL, SQL Server (T-SQL), DuckDB, dbt, Docker, Delta Lake, Terraform, FastAPI, Streamlit, Power BI, Prometheus y Grafana, Linux y Bash |
| **Usadas en un solo proyecto, para aprender cómo funcionan** | Airflow, Dagster, Spark, Redpanda (API de Kafka), Iceberg, Trino, Nessie, Kubernetes, Ansible, Wazuh |
| **Fuera de la ingeniería de datos** | Machine learning (scikit-learn, LightGBM, PyTorch) y LLM locales (Ollama), en PORTAFOLIO-ML y PORTAFOLIO-IA |

*Si solo hay tiempo para una conversación, pregúntame por el observatorio laboral: Python, SQL, PostgreSQL y dbt en un
pipeline que se ejecuta cada semana.*
