# B1_Project_G3
TheWatchers  
Integrantes:  
* Bravo Leandro
* Enríquez Michael
* Hernández Mark
* Jiménez Yasid 

## Índice  
1. [Objetivo del Proyecto](#objetivo-del-proyecto)
2. [Estructura del Proyecto y Documentos](#estructura-del-proyecto-y-documentos)
3. [Arquitectura del Pipeline Analítico](#arquitectura-del-pipeline-analítico)
4. [Documentación de los Dashboards en Power BI](#documentación-de-los-dashboards-en-power-bi)
5. [Instrucciones de Reproducibilidad](#instrucciones-de-reproducibilidad)
6. [Archivo Compilado](#archivo-compilado)

## Objetivo del Proyecto:
Consolidar de forma unificada y masiva los catálogos globales de las principales plataformas de streaming competidoras (Netflix, HBO Max, Disney+ y Prime Video), mediante el diseño e implementación de un Data Warehouse de alto rendimiento bajo el enfoque Kimball.  Este repositorio analítico tiene como fin auditar la disponibilidad, el origen territorial y la tropicalización del contenido, permitiendo identificar con precisión científica las "brechas de mercado" y la subrepresentación de producciones hispanohablantes, para optimizar la toma de decisiones financieras en la adquisición de derechos de transmisión y maximizar la retención del usuario local en Ecuador.

## Estructura del Proyecto y Documentos

El repositorio está organizado de la siguiente manera para garantizar su auditabilidad y reproducibilidad técnica:

```text
B1_PROJECT_G3/
│
├── core/
│   ├── BI_G3_KPIs.ipynb                      # Validación y cálculo de KPIs analíticos
│   ├── bitacora_errores_etl.csv              # Registro log de inconsistencias y limpieza
│   ├── documento_resumen_validacion_kpis.csv # Datos consolidados de la calidad de KPIs
│   ├── DW_G3_BI.ipynb / .html                # Modelado físico, DDls y estructuración del DW
│   ├── ETL_G3_BI.ipynb / .html               # Pipeline de extracción, transformación y carga
│   ├── Resumen_Validación_G3.ipynb / .html   # Pruebas de consistencia y validación de datos
│   ├── thewatchers_dw.db                     # Base de datos relacional nativa en DuckDB
│
├── dashboard/
│   ├── dash_analis_operativo.csv          # Dataset consolidado para el Dashboard 2
│   ├── dash_deteccion_problemas.csv       # Dataset consolidado para el Dashboard 3
│   ├── dash_plus_oculto.csv               # Dataset con métricas de Zone Maps e Infraestructura
│   ├── dash_vision_ejecutiva.csv          # Dataset consolidado para el Dashboard 1
│   ├── Dashboards_G3.pbix                 # Archivo ejecutable con los 4 tableros en Power BI
│   ├── Documentación Dashboard G3.md      # Especificaciones técnicas de las vistas de Power BI
│   └── Extrac_dashboard_DW.ipynb          # Script de extracción final del DW hacia los CSVs de BI
│
├── input/datasets/victorsoeiro/           # Orígenes de datos crudos (Raw Data)
│   ├── amazon-prime-tv-shows-and-movies/  # Dataset de Prime Video
│   ├── disney-tv-shows-and-movies/        # Dataset de Disney+
│   ├── hbo-max-tv-shows-and-movies/       # Dataset de HBO Max
│   └── netflix-tv-shows-and-movies/       # Dataset de Netflix
│
├── Bravo.Enriquez.Hernandez.Jimenez.E1.1.pdf           # Descripción del caso y requerimientos del DW
├── Bravo.Enriquez.Hernandez.Jimenez.E1.pdf             # Contextualización de negocio y definición del caso de estudio
├── Bravo.Enriquez.Hernandez.Jimenez.E2.pdf             # Guía: Diseño Inicial del Modelo Dimensional
├── Bravo.Enriquez.Hernandez.Jimenez.E3.pdf             # Diseño Conceptual – Modelo en Estrella
├── Bravo.Enriquez.Hernandez.Jimenez.E4.pdf             # Diseño Lógico – Diccionario de Datos del Data Warehouse
├── Bravo.Enriquez.Hernandez.Jimenez.E5.pdf             # Diseño Físico de Tablas
├── Bravo.Enriquez.Hernandez.Jimenez.E6.pdf             # Proceso ETL
├── Bravo.Enriquez.Hernandez.Jimenez.E7.pdf             # Flujo ETL
├── Bravo.Enriquez.Hernandez.Jimenez.ResumenValid.pdf   # Reporte de Carga de Datos y Pruebas
├── FlujoETL.drawio.png                                 # Diagrama arquitectónico del flujo ETL
└── README.md                                           # Guía principal del proyecto
```

## Arquitectura del Pipeline Analítico
El ecosistema de datos está diseñado bajo las siguientes capas operativas:

- Extracción y Limpieza ([ETL_G3_BI](/core/ETL_G3_BI.ipynb)): Procesa los datasets crudos en input/, gestiona datos nulos, normaliza formatos e intercepta registros corruptos, registrándolos en bitacora_errores_etl.csv.

- Repositorio Central [thewatchers_dw.db](core/thewatchers_dw.db): Base de datos implementada en DuckDB que almacena el modelo estrella (hechos y dimensiones) diseñado en [DW_G3_BI.ipynb](core/DW_G3_BI.ipynb).

- Capa de Consolidación [Extrac_dashboard_DW](Dashboard/Extrac_dashboard_DW.ipynb): Consulta el DW de DuckDB y exporta los subconjuntos optimizados (dash_*.csv) que alimentan las visualizaciones finales de manera eficiente.

## Documentación de los Dashboards en Power BI
El archivo [Dashboards_G3](Dashboard/Dashboards_G3.pbix) contiene cuatro pestañas analíticas interactivas:

1. **Visión Ejecutiva:** Monitorea la evolución temporal de 18 meses continuos *(Enero 2025 - Junio 2026)*, reflejando el volumen de títulos, score promedio global e inversión bruta del catálogo expuesto por región.

2. **Análisis Operativo:** Distribución porcentual y volumétrica de contenidos categorizados por Formato *(Movies vs. Shows)* y clasificaciones por edad *(Certificación)*.

3. **Detección de Problemas:** Matriz de control de gobernanza que aplica reglas de formato condicional nativo *(Semáforo Rojo/Verde)* para identificar directores con calidad crítica o contenido élite, complementado con filtros Top N (Top 10 / Bottom 10).

4. **Pestaña de Infraestructura *(Plus de Ingeniería)*:** Módulo de auditoría de rendimiento que contrasta el impacto de la organización física de datos *(Zone Maps)*, exponiendo cómo las consultas se reducen drásticamente de ~2000 ms a ~170 ms bajo almacenamiento columnar en DuckDB.

## Instrucciones de Reproducibilidad
Siga estos pasos para ejecutar el proyecto desde cero en su entorno local:

1. **Requisitos Previos**

Asegúrese de contar con Python instalado y ejecute el siguiente comando para montar las dependencias analíticas requeridas:

```bash
pip install duckdb pandas matplotlib notebook
```

Luego clone el repositorio.

2. **Ejecución del Ciclo de Datos**  

- Inicie el entorno ejecutando *core/ETL_G3_BI.ipynb* para procesar la data cruda de input/ y poblar el Data Warehouse.

- Corra el notebook *core/DW_G3_BI.ipynb* para verificar las restricciones físicas y el esquema multidimensional.

- Ejecute *core/Extrac_dashboard_DW.ipynb.* Esto regenerará los 4 archivos CSV encargados de servir la data limpia a la capa de BI.

3. **Actualización de Visualizaciones**

- Abra *core/Dashboards_G3.pbix* en Power BI Desktop.

- Haga clic en el botón *Actualizar (Refresh)* de la cinta superior para validar la conexión funcional y sincronizar los datos locales de forma inmediata.

---

## Archivo Compilado

El archivo que está compilado y cargado a modo resumen es: [ResumenValid](Bravo.Enriquez.Hernandez.Jimenez.ResumenValid.pdf)