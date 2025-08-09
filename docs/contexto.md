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
- Resultados: `R² = 0.202` (ajustado 0.194); coeficiente de `Tasa de política` positivo y significativo (`coef ≈ 0.043`, `p < 0.001`); `Petróleo (US$ por barril)` no significativo (`p ≈ 0.906`). Se observa fuerte autocorrelación de residuos (`Durbin-Watson ≈ 0.03`), por lo que conviene considerar dinámicas (rezagos) o modelos con corrección de autocorrelación.
