# Narrativa Visual: Desigualdades en Emisiones de CO2 y Justicia Climática

## 📊 Descripción del Proyecto

Este proyecto analiza las emisiones globales de CO2 desde 1750 hasta 2024, revelando desigualdades críticas en la distribución per cápita y proponiendo un marco de acción equitativa basado en responsabilidad histórica y actual. Utilizando el framework narrativo **Setup-Insight-Implicación**, transformamos datos complejos en una historia clara, memorable y accionable sobre justicia climática.

**Mensaje Central:**
> "Las emisiones globales de CO2 han aumentado exponencialmente desde 1750, pero la distribución per cápita revela desigualdades críticas que exigen acción global equitativa para la justicia climática."

## 🎯 Framework Narrativo

**Framework seleccionado:** Setup - Insight - Implicación

**Justificación:**
Este framework es ideal para el dataset de emisiones de CO2 porque permite:
- **Setup**: Establecer el contexto histórico del problema (aumento exponencial desde 1750)
- **Insight**: Revelar el descubrimiento clave (desigualdades críticas en emisiones per cápita)
- **Implicación**: Conectar los hallazgos con acciones concretas y justicia climática

**Estructura narrativa:**
1. **SETUP**: Las emisiones globales de CO2 han aumentado exponencialmente desde 1750, con un crecimiento del 397,127% hasta 2024
2. **INSIGHT**: La distribución per cápita revela desigualdades críticas: el ratio máximo/mínimo es de 763.8x
3. **IMPLICACIÓN**: Esta desigualdad tiene implicaciones profundas para la justicia climática y requiere acción global equitativa

## 📁 Estructura del Repositorio

```
Tarea3/
├── code/
│   └── tarea3.ipynb          # Notebook principal con análisis completo
├── dataset/
│   └── owid-co2-data.csv     # Dataset de emisiones de CO2 (OWID)
├── images/                   # Visualizaciones en alta calidad (300 DPI)
│   ├── 01_evolucion_co2_global.png                    # EDA exploratoria
│   ├── 02_top_paises_emisiones_acumuladas.png         # EDA exploratoria
│   ├── 03_emisiones_total_vs_per_capita.png           # EDA exploratoria
│   ├── 04_evolucion_top5_paises.png                   # EDA exploratoria
│   ├── 05_distribucion_emisiones_per_capita.png       # EDA exploratoria
│   ├── 06_setup_evolucion_global.png                 # Visualización explicativa (SETUP)
│   ├── 07_insight_desigualdades_per_capita.png        # Visualización explicativa (INSIGHT)
│   ├── 08_implicacion_historicos_vs_actuales.png      # Visualización explicativa (IMPLICACIÓN)
│   └── 09_sintesis_setup_insight_implicacion.png     # Visualización de síntesis
├── ppt/                      # Presentación PowerPoint (pendiente)
├── README.md                 # Documentación del proyecto
├── tarea3.md                 # Instrucciones de la tarea
├── ESTADO_PROYECTO.md        # Estado del proyecto (referencia)
├── ESTRUCTURA_NOTEBOOK.md    # Guía de estructura del notebook (referencia)
└── RESUMEN_ESTADO_FINAL.md  # Resumen del estado final (referencia)
```

## 🚀 Instrucciones de Reproducción

### Requisitos Previos

- Python 3.8 o superior
- Jupyter Notebook o JupyterLab
- Librerías Python (ver abajo)

### Instalación de Dependencias

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Ejecución del Notebook

1. Clonar o descargar este repositorio
2. Abrir `code/tarea3.ipynb` en Jupyter Notebook
3. Ejecutar todas las celdas en orden (Cell → Run All)
4. Las visualizaciones se guardarán automáticamente en la carpeta `images/`

### Estructura del Notebook

El notebook está organizado en las siguientes secciones:

1. **Configuración e Importación de Datos**: Configuración de visualización y carga del dataset
2. **Análisis Exploratorio Inicial (EDA)**: Exploración de datos, análisis de NaN, cobertura temporal
3. **Framework Narrativo y Mensaje Central**: Documentación del framework elegido
4. **Visualizaciones Explicativas**: 
   - SETUP: Evolución temporal de emisiones globales
   - INSIGHT: Desigualdades en distribución per cápita
   - IMPLICACIÓN: Responsabilidad histórica vs actual
5. **Visualización de Síntesis**: Dashboard integrado
6. **Conclusiones y Recomendación Accionable**: Hallazgos y recomendaciones

## 📊 Dataset

**Fuente:** Our World in Data (OWID) - CO2 and Greenhouse Gas Emissions Dataset

**Repositorio:** [owid/co2-data](https://github.com/owid/co2-data)

**Descripción:**
- **Período**: 1750 - 2024
- **Países/Regiones**: 254
- **Total de observaciones**: 50,411 filas
- **Variables clave**: 
  - `country`: Nombre del país/región
  - `year`: Año de la observación
  - `co2`: Emisiones totales de CO2 (millones de toneladas)
  - `co2_per_capita`: Emisiones de CO2 per cápita (toneladas por persona)
  - `population`: Población del país
  - `gdp`: Producto Interno Bruto

**Descarga del dataset:**
El dataset `owid-co2-data.csv` utilizado en este proyecto fue descargado desde el repositorio oficial de Our World in Data en GitHub: https://github.com/owid/co2-data

**Enlaces adicionales:**
- [Repositorio GitHub](https://github.com/owid/co2-data)
- [Our World in Data - CO2 Emissions](https://ourworldindata.org/co2-and-other-greenhouse-gas-emissions)

## 🛠️ Herramientas de IA Utilizadas

Este proyecto utilizó **Claude Sonnet** mediante prompts directos para asistencia estratégica en tareas específicas:

- **Revisión de estructura de carpetas:** Validación de organización del repositorio y recomendaciones sobre estructura de directorios
- **Recomendaciones sobre el dataset:** Análisis del dataset `owid-co2-data.csv`, sugerencias sobre variables clave y filtrado de agregados regionales
- **Revisión de sintaxis y código:** Verificación de sintaxis Python, corrección de errores de indentación y validación de buenas prácticas
- **Asistencia en narrativa:** Consultas sobre aplicación del framework Setup-Insight-Implicación y revisión de coherencia narrativa

**Transparencia académica:** Todas las decisiones analíticas, interpretaciones de datos, selección de framework, mensaje central y conclusiones fueron desarrolladas por el autor. La IA se utilizó únicamente como herramienta de asistencia mediante prompts específicos para tareas puntuales. El análisis, las visualizaciones y la narrativa son responsabilidad del autor.

## 📚 Bibliografía y Fuentes

### Datos
- **Our World in Data (OWID)**: CO2 and Greenhouse Gas Emissions Dataset. Repositorio: https://github.com/owid/co2-data
- **Global Carbon Project (GCP)**: Datos históricos de emisiones de CO2 desde 1750 (fuente primaria del dataset de OWID)
- **Our World in Data**: https://ourworldindata.org/co2-and-other-greenhouse-gas-emissions

### Referencias Conceptuales
- Framework narrativo "Setup-Insight-Implicación" aplicado a storytelling con datos
- Principios de visualización de datos: Tufte, E. (2001). *The Visual Display of Quantitative Information*
- Justicia climática: Shue, H. (2014). *Climate Justice: Vulnerability and Protection*

### Herramientas y Librerías
- **pandas**: Análisis y manipulación de datos
- **numpy**: Cálculos numéricos
- **matplotlib**: Visualizaciones base
- **seaborn**: Visualizaciones estadísticas avanzadas

## 👥 Autores

Cristóbal Javier Escobar Morales

## 📝 Notas Adicionales

- Todas las visualizaciones están diseñadas siguiendo principios de diseño profesional: títulos activos, subtítulos con contexto, uso estratégico del color, reducción de ruido visual y anotaciones con insights
- La paleta de colores es consistente en todo el proyecto:
  - Azul (`#1f77b4`) para SETUP
  - Naranja (`#ff7f0e`) para INSIGHT
  - Verde (`#2ca02c`) para IMPLICACIÓN
- Las visualizaciones se exportan en alta calidad (300 DPI) para uso en presentaciones



**Última actualización:** Diciembre 2024
s