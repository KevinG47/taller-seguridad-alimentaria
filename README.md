# Taller: Seguridad Alimentaria en Colombia

> Análisis estadístico que cruza microdatos del **DANE** y el reporte **WFP 2024** para identificar brechas estructurales de hambre en Colombia, con foco en variables étnicas y socioeconómicas por departamento.

**Autor:** Kevin Leonardo Chaparro Reyes  
**Fecha:** Marzo 2026

---

## Hallazgos principales

- **Hogares jóvenes, más hambre (r = −0.68):** la correlación más fuerte del análisis. Los departamentos donde el jefe de hogar es más joven tienen mayor inseguridad alimentaria.
- **Correlación étnica (r = +0.65):** la proporción de población indígena y afrodescendiente es el segundo predictor más fuerte, reflejando condiciones históricas de exclusión.
- **Jefatura femenina (r = +0.47):** los hogares con jefa mujer tienden a concentrarse en departamentos con mayor inseguridad.
- **Caso crítico:** La Guajira (59%) encabeza el ranking y empeoró 9 puntos frente a 2022.
- **Mayor resiliencia:** Caldas (10%) es el departamento con menor inseguridad alimentaria de la muestra.

---

## Descripción del proyecto

Este proyecto integra dos fuentes complementarias para analizar la seguridad alimentaria a nivel departamental en Colombia:

- **Microdatos DANE – Encuesta de Calidad de Vida (ECV) 2023:** variables de jefatura de hogar, pertenencia étnica, percepción de pobreza y acceso a servicios.
- **Reporte WFP 2024:** datos de prevalencia de inseguridad alimentaria por departamento, medidos con la metodología CARI.

El análisis permite cuantificar la relación entre condiciones socioeconómicas e inseguridad alimentaria, y visualizar las regiones más vulnerables del país.

---

## Requisitos

| Herramienta    | Versión mínima                        |
|----------------|---------------------------------------|
| Docker         | 20.10+                                |
| Docker Compose | 2.0+                                  |
| Python         | 3.10+ *(dentro del contenedor)*       |

---

## Instrucciones para ejecutar con Docker

### 1. Clonar el repositorio

```bash
git clone https://github.com/KevinG47/taller-seguridad-alimentaria.git
cd taller-seguridad-alimentaria
```

### 2. Descargar los datos

Los archivos de datos originales no están incluidos en el repositorio por su tamaño. Descárguelos y ubíquelos dentro de la carpeta `datos_dane/`:

- [Microdatos DANE – ECV 2023](https://microdatos.dane.gov.co/index.php/catalog/782)
- [Reporte WFP – Seguridad Alimentaria Colombia 2024](https://www.wfp.org/countries/colombia)

### 3. Construir y levantar el entorno

```bash
docker-compose up
```

### 4. Acceder a Jupyter

Abra su navegador en:

```
http://localhost:8888
```

> El entorno no requiere token de acceso. JupyterLab abre directamente.

Los notebooks del análisis se encuentran en la carpeta `work/`.

---

## Estructura del proyecto

```text
taller-seguridad-alimentaria/
├── README.md                # Descripción e instrucciones
├── Dockerfile               # Imagen base Python (analisis_docker.py)
├── Dockerfile.jupyter       # Imagen del entorno JupyterLab + PySpark
├── docker-compose.yml       # Orquestación de servicios
├── requirements.txt         # Dependencias de Python
├── datos_dane/             # Datos fuente (no versionados, ver paso 2)
├── notebooks/               # Notebooks del análisis (aparece como work/ en Jupyter)
│   ├── analisis_estadistico.ipynb
│   └── analisis_pyspark.ipynb
├── resultados/              # CSV procesado y gráficos PNG exportados
└── informe/                 # Informe final en PDF
```

---

## Fuentes

| Fuente          | Descripción |
|-----------------|-------------|
| DANE – ECV 2023 | Encuesta Nacional de Calidad de Vida. Variables de jefatura de hogar, pertenencia étnica y acceso a servicios. |
| WFP 2024        | Evaluación de Seguridad Alimentaria en Colombia. Prevalencia por departamento con metodología CARI. |