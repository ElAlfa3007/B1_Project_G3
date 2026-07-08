# Sistema de Business Intelligence para el Análisis de Plataformas de Streaming

## Integrantes - Grupo 3
* Bravo Leandro
* Enríquez Michael
* Hernández Mark
* Jiménez Yasid 

---

## Descripción del Proyecto
Este proyecto implementa un pipeline analítico completo de Business Intelligence (BI) para la auditoría, gobernanza y análisis de rendimiento de catálogos globales de streaming (Netflix, Prime Video, HBO Max y Disney+). 

La solución abarca desde la ingesta y limpieza de datos crudos utilizando un entorno local estructurado con **DuckDB** y **Jupyter Notebooks (VS Code)**, hasta la construcción de un Data Warehouse funcional conectado de forma nativa a **Power BI Desktop** para el despliegue de reportes gerenciales interactivos.

---

## Arquitectura del Pipeline de Datos
El flujo de datos se divide en tres capas principales que garantizan la estabilidad y velocidad del sistema:

1. **Capa de Ingesta (ETL):** Procesamiento y depuración de inconsistencias (registros corruptos, duraciones en cero) mediante scripts de Python en Jupyter.
2. **Capa de Almacenamiento (Data Warehouse):** Modelado multidimensional optimizado físicamente mediante almacenamiento columnar y ordenamiento en disco (**Zone Maps**) con DuckDB.
3. **Capa de Semántica y Presentación (Power BI):** Consolidación de métricas de negocio, lógicas DAX automatizadas y formatos condicionales ejecutivos.

---

## Documentación de los Dashboards

### 1. Dashboard 1: Visión Ejecutiva (Evolución Temporal)
* **Propósito:** Evaluar la evolución del volumen y la inversión del catálogo global a lo largo de un histórico continuo de 18 meses (Enero 2025 - Junio 2026).
* **KPIs Clave:** Total de Títulos Disponibles, Score Promedio Global IMDb, Inversión Total del Catálogo (USD).
* **Campos Visuales:** `Periodo` (`AAAA-MM` en Eje X), `Total_Titulos` (Eje Y), `Plataforma` (Leyenda).
* **Filtros Activos:** Segmentación jerárquica por Año y Región Geográfica.

### 2. Dashboard 2: Análisis Operativo (Formatos y Certificaciones)
* **Propósito:** Analizar la distribución física del contenido y la segmentación del público objetivo por plataforma.
* **KPIs Clave:** Peso porcentual por formato (Películas vs. Series) y Duración Media de reproducción por clasificación.
* **Campos Visuales:** `Departamento_Formato` (Gráfico de anillos), `Certificación` (Eje Y de Barras), `Volumen_Contenido` (Valores).
* **Filtros Activos:** Segmentador interactivo de alta disponibilidad tipo azulejo por `Plataforma`.

### 3. Dashboard 3: Detección de Problemas y Oportunidades (Gobernanza)
* **Propósito:** Identificar desviaciones de calidad en el catálogo mediante métricas condicionales para la toma de decisiones críticas sobre directores.
* **KPIs Clave:** Alertas de Baja Calidad, Oportunidades Élite, Rankings automáticos Top 10 y Bottom 10 de Directores.
* **Lógica Visual Implementada:** Formato condicional nativo mediante **Reglas de Negocio por Valor de Texto** aplicadas directamente sobre la columna de Gobernanza, automatizando el semáforo ejecutivo (Rojo/Verde) sin recargar el modelo con medidas adicionales.
* **Filtros Activos:** Filtros avanzados avanzados *Top N* acoplados al rendimiento del Director.

### 4. Dashboard Plus: Pestaña de Infraestructura y Rendimiento
* **Propósito:** Auditar el pipeline de datos físico y demostrar visualmente el impacto de la optimización del Data Warehouse en disco.
* **KPIs Clave:** Total de Registros Auditados ($21,025$), Inconsistencias Corregidas en Pipeline ($14$), Tiempos de Respuesta de Consultas SQL (ms).
* **Métrica Técnica:** Demostración del descarte de bloques mediante **Zone Maps**, reduciendo los tiempos de procesamiento de consultas de ~1800 ms a un promedio óptimo de ~180 ms.

---