# 📊 Análisis de Ventas – Comercializadora Andina

**Proyecto de análisis exploratorio de datos (EDA) para evaluar el desempeño comercial de una empresa dedicada a la venta de equipos informáticos y periféricos.**



\


---

## 1. 📌 Descripción del proyecto

Este proyecto consiste en realizar un **análisis exploratorio de datos de ventas (Exploratory Data Analysis - EDA)** de la empresa Comercializadora Andina, dedicada a la comercialización de equipos informáticos y periféricos.

A partir de un conjunto de registros históricos de ventas, se busca identificar patrones comerciales, evaluar el desempeño de los productos y analizar la generación de ingresos de la empresa.

El análisis permitirá transformar los datos transaccionales en información relevante para que la gerencia pueda comprender el comportamiento de las ventas, identificar los productos de mayor importancia y detectar oportunidades de mejora en su estrategia comercial.

El proyecto contempla las etapas de inspección, limpieza, transformación, análisis y visualización de los datos, finalizando con un diagnóstico y recomendaciones basadas en los resultados obtenidos.

## 2. 🏢 Problema empresarial

La gerencia de Comercializadora Andina necesita conocer el comportamiento de sus ventas para evaluar el desempeño comercial de la empresa.

Sin embargo, actualmente desconoce información fundamental para la toma de decisiones:

- ¿Cuáles son los productos más importantes para el negocio?
- ¿Qué productos generan mayores ingresos?
- ¿Qué productos tienen menor participación en las ventas?
- ¿Cómo se comportan las ventas durante el período analizado?
- ¿Existen patrones o tendencias que permitan comprender el desempeño comercial?

**Desafío empresarial:**

Desarrollar un primer diagnóstico basado en datos que permita identificar el comportamiento general de las ventas, determinar la contribución económica de los productos y proporcionar información útil para la toma de decisiones gerenciales.

## 3. 🎯 Objetivos del proyecto

### Objetivo general

Analizar los registros de ventas de Comercializadora Andina mediante técnicas de análisis exploratorio de datos para evaluar su desempeño comercial, identificar los productos que generan mayores ingresos y comprender el comportamiento general de las ventas.

### Objetivos específicos

1. Examinar la estructura y las características del conjunto de datos.
2. Identificar y corregir problemas de calidad de datos, como valores faltantes, duplicados e inconsistencias.
3. Calcular los ingresos totales generados por las ventas.
4. Identificar los productos con mayor volumen de unidades vendidas.
5. Determinar los productos que generan mayores ingresos económicos.
6. Analizar la participación porcentual de cada producto en los ingresos totales.
7. Evaluar el comportamiento temporal de las ventas, según las fechas disponibles.
8. Construir visualizaciones que faciliten la interpretación de los resultados.
9. Formular conclusiones y recomendaciones orientadas a mejorar la gestión comercial.

## 4. 🛠️ Herramientas utilizadas

Para el desarrollo del proyecto se emplearán las siguientes herramientas y tecnologías:

| Herramienta      | Aplicación                                             |
| ---------------- | ------------------------------------------------------ |
| Python           | Lenguaje de programación para el análisis de datos.    |
| Pandas           | Limpieza, transformación y manipulación de datos.      |
| NumPy            | Operaciones numéricas y cálculos estadísticos.         |
| Matplotlib       | Creación de gráficos y visualizaciones.                |
| Seaborn          | Análisis gráfico y exploración de patrones.            |
| Jupyter Notebook | Desarrollo, documentación y presentación del análisis. |
| Git              | Control de versiones.                                  |
| GitHub           | Almacenamiento y publicación del proyecto.             |

## 5. 📁 Dataset

El análisis se realizará utilizando un archivo que contiene registros históricos de ventas de Comercializadora Andina.

El conjunto de datos constituye la fuente principal de información para desarrollar el diagnóstico comercial.

### Características del dataset

| Característica      | Descripción                                |
| ------------------- | ------------------------------------------ |
| Empresa             | Comercializadora Andina                    |
| Tipo de información | Registros de ventas                        |
| Fuente              | Archivo proporcionado para el proyecto     |
| Formato             | Por determinar según el archivo original   |
| Unidad de análisis  | Registro de venta                          |
| Período analizado   | Por determinar según los datos disponibles |

### Variables del conjunto de datos

Las variables se documentarán de acuerdo con las columnas reales del archivo original.

Se prestará especial atención a los siguientes campos, si están disponibles:

- Identificador de venta.
- Fecha de venta.
- Nombre o código del producto.
- Cantidad de unidades vendidas.
- Precio unitario.
- Importe o total de venta.

**Nota:** La estructura definitiva del dataset y sus variables se establecerán después de inspeccionar el archivo original. No se asumirán columnas que no estén presentes en la fuente.

## 6. 🔬 Metodología

El proyecto seguirá un proceso de análisis estructurado en cinco etapas principales.

### 6.1. Inspección y comprensión de los datos

Se realizará una evaluación inicial del conjunto de datos para conocer:

- Dimensiones del dataset.
- Número de registros y columnas.
- Tipos de variables.
- Estructura de los datos.
- Valores únicos.
- Distribución inicial de las variables.

### 6.2. Limpieza y preparación de datos

Se evaluará la calidad de la información mediante:

- Identificación de valores nulos.
- Detección de registros duplicados.
- Revisión de tipos de datos.
- Identificación de valores inconsistentes.
- Validación de cantidades y precios.
- Normalización de formatos cuando sea necesario.

El objetivo es obtener un conjunto de datos consistente y preparado para el análisis.

### 6.3. Análisis exploratorio de datos (EDA)

Se realizarán cálculos y análisis para responder las preguntas empresariales.

**Indicadores principales:**

| Indicador                | Descripción                                                            |
| ------------------------ | ---------------------------------------------------------------------- |
| Ventas totales           | Suma de los ingresos generados.                                        |
| Unidades vendidas        | Cantidad total de productos comercializados.                           |
| Número de transacciones  | Cantidad de operaciones registradas, si existe identificador de venta. |
| Ingresos por producto    | Total de ingresos generado por cada producto.                          |
| Unidades por producto    | Cantidad de unidades vendidas por producto.                            |
| Participación porcentual | Porcentaje de los ingresos correspondiente a cada producto.            |
| Evolución de ventas      | Comportamiento de los ingresos a lo largo del tiempo.                  |

### 6.4. Visualización de datos

Se desarrollarán gráficos para facilitar la interpretación de los resultados:

- Gráfico de barras: productos con mayores ingresos.
- Gráfico de barras: productos con mayor volumen de unidades vendidas.
- Gráfico circular o de barras: participación de los productos en los ingresos.
- Gráfico de líneas: evolución temporal de las ventas.
- Gráficos adicionales según los hallazgos del análisis.

### 6.5. Diagnóstico y comunicación de resultados

Finalmente, se interpretarán los resultados obtenidos para:

- Identificar los productos de mayor importancia económica.
- Reconocer productos con bajo desempeño comercial.
- Evaluar el comportamiento general de las ventas.
- Detectar patrones relevantes.
- Formular conclusiones y recomendaciones para la gerencia.

## 7. 📈 Resultados

En esta sección se documentarán los principales hallazgos obtenidos durante el análisis.

Los resultados se presentarán mediante indicadores cuantitativos y explicaciones que permitan comprender su significado empresarial.

### Indicadores generales de ventas

| Indicador                            | Resultado             |
| ------------------------------------ | --------------------- |
| Ingresos totales                     | Pendiente de análisis |
| Unidades vendidas                    | Pendiente de análisis |
| Número de transacciones              | Pendiente de análisis |
| Producto con mayores ingresos        | Pendiente de análisis |
| Producto con más unidades vendidas   | Pendiente de análisis |
| Período de mayor actividad comercial | Pendiente de análisis |

### Principales hallazgos

Los hallazgos se incorporarán una vez finalizado el análisis exploratorio, priorizando aquellos que tengan mayor relevancia para la toma de decisiones comerciales.

## 8. 📊 Visualizaciones

Las visualizaciones permitirán presentar los resultados de manera clara y comprensible para usuarios técnicos y no técnicos.

Se incluirán los siguientes análisis gráficos:

| Visualización                          | Objetivo                                                 |
| -------------------------------------- | -------------------------------------------------------- |
| Ranking de productos por ingresos      | Identificar los productos que generan mayor facturación. |
| Ranking de productos por unidades      | Identificar los productos con mayor demanda en unidades. |
| Participación de ingresos por producto | Evaluar la contribución económica de cada producto.      |
| Evolución temporal de ventas           | Identificar tendencias y variaciones comerciales.        |

**Galería de visualizaciones**

Las imágenes de los gráficos se incorporarán en esta sección una vez generadas.

\<!-- Ejemplo para insertar gráficos: ![Ingresos por producto]\(visualizaciones/ingresos_por_producto.png) ![Evolución de ventas]\(visualizaciones/evolucion_ventas.png) -->

## 9. 📝 Conclusiones

El análisis permitirá obtener un primer diagnóstico del desempeño comercial de Comercializadora Andina.

Las conclusiones se formularán a partir de los resultados reales y estarán orientadas a responder tres cuestiones fundamentales:

1. **Desempeño de los productos:** identificar cuáles tienen mayor contribución a los ingresos y cuáles destacan por volumen de unidades vendidas.
2. **Comportamiento de las ventas:** comprender la evolución comercial durante el período disponible e identificar patrones relevantes.
3. **Generación de ingresos:** determinar cómo se distribuye la facturación entre los diferentes productos comercializados.

Las conclusiones definitivas se documentarán después de completar el procesamiento y análisis del dataset.

## 10. 💡 Recomendaciones empresariales

A partir de los hallazgos del análisis, se formularán recomendaciones dirigidas a mejorar la gestión comercial de la empresa.

Entre las líneas de acción que se evaluarán se encuentran:

- **Gestión del portafolio:** priorizar el seguimiento de los productos que representan una mayor proporción de los ingresos.
- **Gestión de inventarios:** utilizar el comportamiento de las unidades vendidas como referencia para planificar el abastecimiento.
- **Estrategia comercial:** analizar oportunidades para impulsar productos con baja participación en los ingresos.
- **Seguimiento del desempeño:** establecer indicadores periódicos para monitorear la evolución de las ventas.
- **Toma de decisiones basada en datos:** incorporar el análisis de información comercial como herramienta de apoyo para la gerencia.

Las recomendaciones finales deberán estar respaldadas por evidencia cuantitativa obtenida durante el análisis.

---

## 📂 Estructura del repositorio

```text
analisis-venta-comercializadora-andina/
│
├── data/
│   └── ventas_comercializadora_andina.csv
│
├── notebooks/
│   └── analisis_ventas_comercializadora_andina.ipynb
│
├── visualizaciones/
│   ├── ingresos_por_producto.png
│   ├── unidades_por_producto.png
│   ├── participacion_ingresos.png
│   └── evolucion_ventas.png
│
├── README.md
└── requirements.txt
```

*La estructura es una propuesta inicial y podrá ajustarse según los archivos y herramientas utilizados.*

## 🚀 Instalación y ejecución

Clonar el repositorio:

```bash
git clone https://github.com/USUARIO/analisis-venta-comercializadora-andina.git
```

Ingresar al directorio:

```bash
cd analisis-venta-comercializadora-andina
```

Instalar las dependencias:

```bash
pip install -r requirements.txt
```

Ejecutar Jupyter Notebook:

```bash
jupyter notebook
```

Abrir el notebook ubicado en la carpeta `notebooks/`.

## 👨‍💻 Autor

**Bulmaro Noguera**

Data Analytics | Python | Data Cleaning | Exploratory Data Analysis

Este proyecto forma parte de mi portafolio de análisis de datos y demuestra la aplicación de herramientas de programación y análisis para resolver problemas empresariales reales.

---

**⭐ Si este proyecto te resulta interesante, puedes explorar el repositorio y seguir su evolución.**
