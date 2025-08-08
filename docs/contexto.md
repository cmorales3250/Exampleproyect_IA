**Objetivo:** Analizar la relación entre variables de inflación usando Python.
**Dataset:** `datasets/variables_inflacion.csv`

**Estado Actual:**
- [x] **Paso 0:** Configuración del Entorno (venv, requirements, git).
- [x] **Paso A:** Carga y Exploración Inicial.
- [x] **Paso B:** Limpieza y Preprocesamiento (Conversión de Fecha).
- [x] **Paso C:** Visualización de Correlaciones.
- [x] **Paso D:** Modelado Estadístico Básico.

**Última Acción Exitosa:**
- Construcción y ajuste de un modelo OLS con `statsmodels` (`sm.OLS`) usando `IPC` como variable dependiente y `Tasa de política` y `Petróleo (US$ por barril)` como independientes, añadiendo intercepto con `sm.add_constant(X)`, e impresión del resumen del modelo (`results.summary()`).
