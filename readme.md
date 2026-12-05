# Estimación Bayesiana de la Tasa de Peticiones en Servidores Cloud (MCMC) TAREA 2

Este repositorio contiene el desarrollo, implementación y análisis de un modelo de simulación estocástica utilizando métodos de **Monte Carlo vía Cadenas de Markov (MCMC)** aplicado a la estimación de demanda en la nube.

## 🚀 Objetivo de la Actividad
Modelar y estimar la tasa promedio de peticiones por minuto ($\lambda$) que recibe un microservicio web de autenticación bajo un enfoque Bayesiano, validando la convergencia computacional de un algoritmo de **Metropolis-Hastings** por caminata aleatoria.

## 📊 Variable de Estudio
- **Variable:** Número de solicitudes por minuto en el servidor de autenticación.
- **Naturaleza:** Discreta ($X \in \mathbb{N}_0$).
- **Modelo Probabilístico:** Distribución de Poisson con parámetro $\lambda > 0$ ($X \sim \text{Poisson}(\lambda)$).
- **Distribución a Priori:** Distribución Gamma (conjugada débilmente informativa: $\alpha=2.0, \beta=0.5$).

## 🛠️ Estructura del Repositorio
- `MCMC_Simulacion_Servidores.ipynb`: Notebook de Google Colab completamente documentado y ejecutado con explicaciones matemáticas, códigos fuente en Python, diagnósticos visuales y análisis de resultados.
- `README.md`: Este archivo informativo con el resumen del proyecto.

## 🖥️ Algoritmo Implementado
Se implementó un muestreador de **Metropolis-Hastings (Caminata Aleatoria)** con las siguientes especificaciones:
- **Iteraciones:** 15,000 por cadena.
- **Burn-in (Calentamiento):** 3,000 iteraciones eliminadas.
- **Número de Cadenas:** 3 cadenas independientes con inicializaciones dispersas (5.0, 15.0 y 30.0).
- **Distribución de Propuesta:** Normal simétrica con $\sigma_{prop} = 0.35$ (Tasa de aceptación óptima de ~40%).

## 📈 Diagnósticos de Convergencia Implementados
- **Gráficas de trayectoria (Trace plots)**
- **Análisis de la posterior vs. Solución analítica**
- **Estadístico de Gelman-Rubin (R-hat):** Logrando $\hat{R} = 1.000$ (convergencia perfecta).
- **Análisis de Autocorrelación (ACF)**

## 📋 Requisitos para Ejecución Local
Para reproducir la simulación de forma local o en tu entorno virtual de Python, instala las librerías necesarias:
```bash
pip install numpy scipy matplotlib seaborn pandas
