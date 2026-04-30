# OEE Production Analysis

## 📌 Descripción

Este proyecto tiene como objetivo analizar la eficiencia operativa de un proceso productivo mediante el indicador OEE (Overall Equipment Effectiveness), utilizando técnicas de análisis de datos y visualización.

El análisis se centra en identificar pérdidas operativas relacionadas con:

- Disponibilidad
- Rendimiento
- Calidad

A partir de datos simulados de producción, se construyó un modelo analítico y un dashboard interactivo para facilitar la toma de decisiones.

## 🎯 Objetivo

Evaluar la eficiencia de las máquinas y detectar oportunidades de mejora en el proceso productivo mediante el cálculo y análisis del OEE.

## 🧠 Concepto de OEE

El OEE se calcula como:

- **Disponibilidad** = Tiempo operativo / Tiempo planificado
- **Rendimiento** = Producción real / Producción ideal
- **Calidad** = Unidades buenas / Unidades totales

*OEE = Disponibilidad × Rendimiento × Calidad*

## 🛠️ Tecnologías utilizadas

- **Python (Pandas, NumPy)** → generación y procesamiento de datos
- **Tableau** → visualización y dashboard interactivo
- **GitHub** → documentación del proyecto

## 📊 Dataset

Se generó un dataset simulado con las siguientes variables:

- Fecha
- Máquina (M1, M2, M3)
- Turno (mañana, tarde, noche)
- Tiempo planificado (minutos)
- Tiempo de paradas (minutos)
- Producción total
- Producción ideal
- Unidades defectuosas

## ⚙️ Desarrollo

1. Preparación de datos
   - Generación de dataset simulado en Python
   - Limpieza y estructuración de datos
2. Cálculo de métricas
   - Tiempo operativo = tiempo planificado - tiempo de paradas
   - Cálculo de disponibilidad, rendimiento y calidad
   - Cálculo del OEE
3. Análisis exploratorio
   - Comparación del OEE por máquina y turno
   - Evaluación del impacto de las paradas en la eficiencia
   - Identificación de defectos por máquina
4. Visualización
   Se desarrolló un dashboard en Tableau con:
   - KPIs: OEE, disponibilidad, rendimiento y calidad
   - OEE por máquina
   - OEE por turno
   - Evolución temporal del OEE
   - Relación entre paradas y eficiencia
   - Análisis de defectos

## 📈 Resultados clave

- El OEE se mantiene relativamente estable entre máquinas
- Las paradas tienen un impacto directo en la disponibilidad
- Se identifican variaciones de eficiencia entre turnos
- Los defectos afectan directamente el indicador de calidad

## 💡 Conclusiones

El análisis demuestra que el OEE es una métrica clave para evaluar la eficiencia operativa.

Se identificaron tres factores críticos:

- Reducción de tiempos de parada
- Optimización del rendimiento productivo
- Control de defectos

## 🚀 Posibles mejoras

- Implementación de modelos predictivos para anticipar fallos
- Integración con datos reales de producción
- Automatización del pipeline de datos
- Uso de machine learning para análisis predictivo

## 🔗 Enlaces

📊 Dashboard Tableau: [[Ver Dashboard OEE](https://public.tableau.com/app/profile/jazmin.sanchez8559/viz/OEE_Production_Dashboard/OEE)]

## Visualizaciones del análisis

A continuación, se muestra el dashboard final desarrollado:

![Dashboard Tableau](Imagenes/Dashboard_OEE.png)

