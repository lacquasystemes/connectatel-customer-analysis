
# ConnectaTel | Customer Behavior Analysis

## Descripción del proyecto

Proyecto de análisis exploratorio de datos (EDA) orientado a comprender el comportamiento de los clientes de una empresa de telecomunicaciones, identificar patrones de consumo y detectar oportunidades comerciales mediante la segmentación de usuarios.

## Objetivos

- Evaluar la calidad de los datos.
- Identificar y corregir valores inválidos.
- Analizar patrones de consumo.
- Detectar valores atípicos mediante el método IQR.
- Segmentar clientes por edad y nivel de uso.
- Generar recomendaciones estratégicas para el negocio.

## Herramientas utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- GitHub

## Descripción de los datos

| Dataset | Registros | Descripción |
|---|---:|---|
| plans | 2 | Información de planes comerciales |
| users | 4,000 | Información de clientes |
| usage | 40,000 | Registros de actividad |

## Metodología

1. Exploración inicial de los datos.
2. Identificación de valores nulos e inválidos.
3. Limpieza y transformación de datos.
4. Agrupación e integración de datasets.
5. Análisis estadístico descriptivo.
6. Visualización de distribuciones.
7. Detección de outliers mediante IQR.
8. Segmentación de clientes.
9. Elaboración de conclusiones ejecutivas.

## Principales hallazgos

### Segmentación por nivel de uso

| Segmento | Clientes | Porcentaje |
|---|---:|---:|
| Bajo uso | 779 | 19.48% |
| Uso medio | 2,943 | 73.58% |
| Alto uso | 278 | 6.95% |

### Segmentación por edad

| Segmento | Clientes | Porcentaje |
|---|---:|---:|
| Jóvenes | 760 | 19.00% |
| Adultos | 2,018 | 50.45% |
| Adultos mayores | 1,222 | 30.55% |

### Detección de valores atípicos

| Variable | Outliers | Porcentaje |
|---|---:|---:|
| Cantidad de mensajes | 46 | 1.15% |
| Cantidad de llamadas | 30 | 0.75% |
| Minutos de llamadas | 96 | 2.40% |

### Comportamiento por tipo de plan

Los clientes de los planes Básico y Premium presentan patrones similares de consumo de llamadas y mensajes.

Los patrones de consumo de llamadas y mensajes presentan diferencias mínimas entre los grupos de edad y los tipos de plan analizados.

## Recomendaciones comerciales

- Priorizar estrategias de fidelización para clientes de uso medio.
- Evaluar ofertas personalizadas para clientes de alto uso.
- Explorar alternativas flexibles para clientes de bajo consumo.
- Revisar la propuesta de valor del plan Premium.
- Fortalecer los controles de calidad de datos.
- Incorporar información de facturación y consumo de datos móviles.

## Limitaciones

No se dispone de información sobre consumo real de datos móviles, ingresos efectivos ni costos asociados a cada cliente.

Por lo tanto, no es posible determinar la rentabilidad real de cada segmento.

## Archivo principal

[Consultar el notebook del proyecto](ConnectaTel_Proyecto_Final.ipynb)

## Ejecución del proyecto

Para reproducir el análisis se requiere Python, Jupyter Notebook, las librerías indicadas y los tres datasets originales.

Las rutas de los archivos CSV deben adaptarse al entorno de ejecución.

## Conclusión

La segmentación basada en el comportamiento real de los clientes representa una oportunidad para diseñar estrategias comerciales más personalizadas y mejorar la oferta de servicios de ConnectaTel.

---

Proyecto académico de análisis de datos con Python.
