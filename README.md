# Análisis Comercial y Dashboard Ejecutivo — RappiPlus

Proyecto integral de análisis de datos desarrollado como parte de la formación en **Data Analytics (TripleTen)**. El objetivo fue evaluar el rendimiento comercial, financiero y de adquisición de usuarios de **RappiPlus**, transformando datos crudos en insights accionables y un tablero ejecutivo interactivo en **Power BI**.

---

## 🎯 Objetivos del Proyecto
* Integrar y limpiar múltiples tablas relacionales (`users`, `orders`, `catalog`, `marketing`) para asegurar la integridad de los datos.
* Construir un modelo de datos robusto y un dashboard ejecutivo en Power BI para monitorear los KPIs principales del negocio.
* Analizar la retención de clientes mediante **análisis de cohortes** y evaluar el impacto de cambios en producto/negocio a través de **pruebas A/B**.

---

## 📊 Principales Métricas Monitoreadas (KPIs)
El dashboard ejecutivo (construido con tabla calendario `dim_fecha` y medidas **DAX** de *YTD*, *Revenue*, *Profit* y formato condicional) permite dar seguimiento a:
* **Ingresos totales (Revenue):** $9.50M
* **Utilidad neta (Profit):** $2.84M
* **Gasto en marketing:** $2.87M
* **Ticket promedio:** $385.94

---

## 🛠️ Herramientas y Tecnologías Utilizadas
* **SQL (PostgreSQL):** Extracción, cruces de tablas (`JOIN`), agregaciones y preparación de datos.
* **Python (Pandas, Jupyter Notebook):** Limpieza de datos, análisis exploratorio (EDA), análisis de cohortes y evaluación estadística de pruebas A/B.
* **Power BI & DAX:** Modelado de datos, creación de tabla calendario (`dim_fecha`), medidas dinámicas (*YTD*, márgenes, comparativos) y visualización ejecutiva (*storytelling*).
* **Buenas prácticas de seguridad:** Gestión de credenciales de base de datos mediante archivo `.env` excluido con `.gitignore`.

---

## 📁 Estructura del Repositorio
```text
├── data/                   # (Opcional) Muestras o datos anonimizados
├── notebooks/              # Jupyter Notebook con el análisis en SQL y Python
├── powerbi/                # Archivo .pbix del dashboard ejecutivo
├── images/                 # Capturas de pantalla del dashboard y gráficos clave
├── .gitignore              # Protección para no subir archivos .env ni temporales
└── README.md               # Documentación del proyecto
