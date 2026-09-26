# 🎮 Análisis de Rentabilidad y Tendencias en la Industria de Videojuegos

## 📌 Descripción del Proyecto
Este proyecto analiza datos históricos de ventas de videojuegos, clasificaciones por edad (ESRB), reseñas de usuarios y críticas para identificar patrones que determinan el éxito comercial de un juego. El objetivo principal es detectar las plataformas y géneros más rentables, construir perfiles de consumo por región (Norteamérica, Europa y Japón) y evaluar hipótesis estadísticas para optimizar campañas de marketing.

---

## 🛠️ Tecnologías y Librerías
* **Lenguaje:** Python 3.x
* **Análisis y Manipulación de Datos:** `Pandas`, `NumPy`
* **Visualización de Datos:** `Matplotlib`, `Seaborn`
* **Pruebas Estadísticas:** `SciPy` (módulo `stats`)
* **Entorno de Trabajo:** VS Code / Jupyter Notebook

---

## 🔍 Metodología del Análisis

1. **Preprocesamiento de Datos:**
   * Limpieza de nombres de columnas y conversión de tipos de datos.
   * Tratamiento de valores ausentes e imputación condicional.
   * Cálculo de las ventas totales globales combinando regiones (NA, EU, JP y otros).

2. **Análisis Exploratorio de Datos (EDA):**
   * Determinación del ciclo de vida promedio de las plataformas de videojuegos.
   * Identificación de plataformas líderes y emergentes en la última generación.
   * Evaluación de la correlación entre las calificaciones de la crítica/usuarios y las ventas totales.
   * Análisis del rendimiento por género de videojuego.

3. **Perfil de Usuario por Región:**
   * Comparación de las cuotas de mercado de las principales plataformas en NA, EU y JP.
   * Preferencias de géneros y el impacto de las clasificaciones ESRB en cada región.

4. **Pruebas de Hipótesis Estadísticas:**
   * **Hipótesis 1:** Las calificaciones promedio de los usuarios para las plataformas Xbox One y PC son iguales.
   * **Hipótesis 2:** Las calificaciones promedio de los usuarios para los géneros Acción y Deportes son diferentes.

---

## 📈 Hallazgos e Insights Clave
* **Ciclo de vida de plataformas:** Las plataformas tardan en promedio entre 10 y 11 años en completar su ciclo de vida, alcanzando su pico de ventas entre los 3 y 5 años desde su lanzamiento.
* **Diferencias regionales:** El mercado japonés difiere significativamente del norteamericano y europeo, mostrando una fuerte preferencia por consolas portátiles y juegos de rol (RPG), mientras que NA y EU priorizan consolas de sobremesa y juegos de Acción/Shooter.
* **Impacto de las reseñas:** Existe una correlación positiva moderada entre las puntuaciones de los críticos y las ventas de los juegos, mientras que las calificaciones de los usuarios muestran un impacto menor en las ventas globales.

---

## 📂 Cómo ejecutar este proyecto

1. Clona el repositorio:
   ```bash
   git clone [https://github.com/jairogualteros/Analisis-de-rentabilidad-y-tendencias.git](https://github.com/jairogualteros/Analisis-de-rentabilidad-y-tendencias.git)
