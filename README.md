# 🎯 TalentRetention: Inteligencia Predictiva para la Continuidad del Talento

### Sistema de analítica predictiva para predecir la probabilidad de renuncia y optimizar la retención de perfiles clave mediante análisis de supervivencia y desempeño.

---

## 📌 Descripción general

Este proyecto desarrolla una solución de recursos humanos basada en datos para mitigar la rotación involuntaria de talento. Utilizando análisis de supervivencia y modelos de clasificación, el sistema identifica cuándo un empleado clave presenta riesgo de renuncia, permitiendo a la organización intervenir antes de que se produzca la desvinculación.

---

## 🎯 Objetivo

Desarrollar un modelo capaz de predecir el horizonte de permanencia de los empleados y determinar el riesgo de abandono basándose en indicadores de clima organizacional, desempeño y métricas de compromiso, para proponer acciones de retención personalizadas.

### Objetivos específicos
* **Modelar** el riesgo de renuncia mediante técnicas de análisis de supervivencia.
* **Identificar** los factores críticos (drivers) que impulsan a los empleados clave a buscar nuevas oportunidades.
* **Optimizar** las políticas de bienestar basándose en perfiles de riesgo predictivos.

---

## ❗ Descripción del problema

El área de Recursos Humanos enfrenta desafíos críticos en la gestión de capital humano:
* **Fuga de talento crítico:** La pérdida de empleados clave tiene costos altísimos en curva de aprendizaje y pérdida de *know-how*.
* **Reacción tardía:** Generalmente, la gestión de retención comienza cuando el empleado ya ha presentado su carta de renuncia.
* **Complejidad del clima laboral:** Es difícil correlacionar encuestas de clima con el riesgo real de abandono sin modelos estadísticos adecuados.

---

## ⚙️ Metodología paso a paso

1️⃣ **Recolección de datos:** Resultados de encuestas de clima, evaluaciones de desempeño, historial de aumentos salariales, capacitación y antigüedad.

2️⃣ **Limpieza y preparación:** Normalización de escalas de desempeño y gestión de la censura de datos (empleados que aún permanecen en la empresa).

3️⃣ **Análisis exploratorio (EDA):** Identificación de correlaciones entre el nivel de satisfacción reportado y la permanencia real en la organización.

4️⃣ **Ingeniería de características:** Creación de variables como "tiempo desde la última promoción", "índice de carga de trabajo" y "score de satisfacción".

5️⃣ **Entrenamiento:** Implementación de modelos de análisis de supervivencia (Cox Proportional Hazards) y clasificación (XGBoost) para predecir riesgo.

6️⃣ **Evaluación:** Validación mediante métricas de concordancia y precisión de las curvas de supervivencia.

7️⃣ **Predicción:** Generación de una "Alerta de Riesgo de Retención" para cada perfil clave dentro de la organización.

---

## 🧰 Tecnologías utilizadas

* **Lenguaje:** Python
* **Modelado:** Pandas, Scikit-learn, XGBoost, Lifelines (Análisis de Supervivencia)
* **Estadística:** Statsmodels, Análisis de riesgos proporcionales
* **Visualización:** Plotly, Seaborn, Streamlit
* **Entorno:** Jupyter Notebook, Git

---

## 📊 Resultados y métricas

| Modelo | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: |
| Regresión Logística (Base) | 0.60 | 0.45 | 0.51 |
| Random Forest | 0.78 | 0.70 | 0.74 |
| **Análisis de Supervivencia + XGB** | **0.88** | **0.85** | **0.86** |

---

## 💼 Impacto para el sector empresarial

* **Reducción de la rotación:** Disminución de la fuga de talento clave mediante intervenciones preventivas.
* **Optimización de costos:** Ahorro significativo al evitar los costos asociados a procesos de reclutamiento y onboarding por rotación.
* **Mejora del clima:** Acciones basadas en datos que mejoran el compromiso y la satisfacción del colaborador a largo plazo.

## 🏗 Arquitectura general del sistema

```text
    Datos Clima + Desempeño
              │
              ▼
   Ingesta (HRIS / Talent Management System)
              │
              ▼
 Procesamiento (Feature Engineering / Survival Analysis)
              │
              ▼
   Modelado (Cox / XGBoost Retention)
              │
              ▼
    Score Riesgo de Abandono
              │
              ▼
  Estrategias de Retención (One-on-One)
              │
              ▼
    Dashboard de Control (Streamlit)
