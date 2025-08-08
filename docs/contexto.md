**Objetivo:** Analizar la relación entre variables de inflación usando Python.
**Dataset:** `datasets/variables_inflacion.csv`

**Estado Actual:**
- [x] **Paso 0:** Configuración del Entorno (venv, requirements, git).
- [x] **Paso A:** Carga y Exploración Inicial.
- [x] **Paso B:** Limpieza y Preprocesamiento (Conversión de Fecha).
- [ ] **Paso C:** Visualización de Correlaciones.
- [ ] **Paso D:** Modelado Estadístico Básico.

**Última Acción Exitosa:**
- Conversión de la columna `Fecha` a tipo datetime con `pd.to_datetime(dayfirst=True)` y establecimiento de `Fecha` como índice del DataFrame (`df.set_index('Fecha', inplace=True)`), verificando `df.index` y `df.head(5)`.
