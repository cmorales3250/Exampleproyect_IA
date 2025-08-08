

# Proyecto Final: El Manifiesto del Desarrollador Moderno (v3.0 - La Versión Consolidada)
### Orquestando Python, Entornos Virtuales, Git y Asistentes de IA

Este documento no es un tutorial. Es una **recalibración fundamental de tu rol como desarrollador**. Hemos aprendido a usar herramientas por separado; ahora aprenderemos a fusionarlas en un sistema de trabajo coherente, profesional y exponencialmente más productivo.

Nuestra misión es trascender el acto de "picar código". Ascenderemos al rol de **Arquitecto de Soluciones**, donde nuestra principal habilidad no es la velocidad de tecleo, sino la claridad de pensamiento, la estrategia y la capacidad de dirigir herramientas complejas —incluida la inteligencia artificial— para construir algo útil y robusto.

## La Nueva Filosofía: De Solista a Director de Orquesta

Imagina que el asistente de IA es un violinista virtuoso: tiene una técnica impecable, conoce miles de partituras (sintaxis y librerías) y puede tocar pasajes complejos a una velocidad sobrehumana. Sin embargo, este virtuoso tiene debilidades críticas:

*   **Es olvidadizo (Contexto Limitado):** Después de unas cuantas líneas, no recuerda qué se tocó al principio de la conversación.
*   **Carece de visión global (Ceguera de Proyecto):** No entiende la "emoción" de la pieza completa, solo la nota que está tocando ahora. No sabe lo que hay en otros archivos.
*   **Puede improvisar erróneamente (Alucinaciones):** A veces, cuando no sabe qué tocar, inventa una melodía que no encaja en absoluto, produciendo código que parece plausible pero es incorrecto o inventa librerías que no existen.

**Tu rol ya no es ser otro violinista. Tu rol es ser el Director de la Orquesta.** Tú tienes la partitura completa (el plan del proyecto), marcas el tempo (divides el trabajo en fases), corriges a los músicos cuando se desvían y te aseguras de que el resultado final sea una sinfonía coherente y no una cacofonía de notas sueltas.

---

## 1. Construyendo Tu Fortaleza: El Entorno de Trabajo Profesional

Antes de dirigir la orquesta, debemos construir el teatro: un espacio aislado, controlado y versionado. Un profesional nunca trabaja en un entorno caótico.

### 1.1. Aislamiento con Entornos Virtuales (`venv`)

**El Porqué:** Imagina que trabajas en dos proyectos. El Proyecto A necesita la librería `pandas` versión 1.5, y el Proyecto B necesita la versión 2.0. Si las instalas globalmente, un proyecto romperá al otro. Un entorno virtual es una **"burbuja"** que contiene todas las dependencias de un proyecto específico, manteniéndolo aislado y reproducible en cualquier máquina.

**La Acción:**
1.  Abre una terminal en la carpeta raíz de tu proyecto.
2.  Crea el entorno virtual (una carpeta `venv` aparecerá):
    ```bash
    # En Windows
    python -m venv venv
    # En macOS/Linux
    python3 -m venv venv
    ```
3.  Activa el entorno. Notarás que el prompt de tu terminal cambia, indicando que estás "dentro" de la burbuja.
    ```bash
    # En Windows
    .\venv\Scripts\activate
    # En macOS/Linux
    source venv/bin/activate
    ```
    *De ahora en adelante, todos los comandos `pip` se ejecutarán dentro de este entorno aislado.*

### 1.2. Gestión de Dependencias con `requirements.txt`

**El Porqué:** Este archivo es la "lista de ingredientes" oficial de tu proyecto. Permite a cualquier otra persona (o a ti mismo en el futuro) recrear tu entorno de trabajo exacto con un solo comando. Es la clave de la reproducibilidad.

**La Acción:**
1.  Crea un archivo llamado `requirements.txt` en la raíz de tu proyecto.
2.  Pega el siguiente contenido, que lista nuestras librerías necesarias:
    ```
    pandas
    numpy
    matplotlib
    seaborn
    statsmodels
    scipy
    ```
3.  Instala todas las dependencias de la lista en tu entorno activado:
    ```bash
    pip install -r requirements.txt
    ```
### 1.3. Estructura de Carpetas: El Mapa del Proyecto

**El Porqué:** Un proyecto ordenado es un proyecto fácil de entender, tanto para ti como para tus colaboradores (incluida la IA). Separar los datos, la documentación, el código y los resultados evita el caos y clarifica la función de cada archivo.

**La Acción:**
Crea la siguiente estructura de carpetas en la raíz de tu proyecto. Esto nos dará un espacio de trabajo limpio y profesional.

```
proyecto-raiz/
├── datasets/
│   └── (Aquí moverás tu archivo variables_inflacion.csv)
├── doc/
│   ├── contexto.md
│   └── estructura.md
├── results/
│   └── (Aquí guardaremos gráficos e imágenes generados)
├── .gitignore
├── analisis_inflacion.py
├── README.md
└── requirements.txt
```

Ahora, crea el archivo `doc/estructura.md` y pega el siguiente contenido. Servirá como una referencia rápida de nuestra organización.

```markdown
# Estructura del Proyecto

Este documento describe la organización de las carpetas.

- **/data:** Contiene los datasets crudos y procesados. Es la fuente de nuestros datos.
- **/doc:** Contiene toda la documentación del proyecto, como esta guía de estructura y la bitácora de contexto.
- **/results:** Carpeta de salida para todos los artefactos generados, como gráficos, tablas de resultados o modelos guardados.
- **Raíz del proyecto:** Contiene el código principal (`.py` o `.ipynb`), el `README`, y los archivos de configuración del entorno.
```


### 1.4. Control de Versiones con Git: Nuestra Máquina del Tiempo

**El Porqué:** Git es nuestra red de seguridad. Nos permite guardar "fotos" (commits) de nuestro proyecto, experimentar en "líneas de tiempo" paralelas (ramas) y revertir cualquier desastre sin perder trabajo. Es indispensable cuando se colabora con un agente de IA impredecible.

**El Protocolo de Ramas (Branches):**
*   **`main` (La Versión Dorada):** Esta rama es sagrada. Contiene únicamente código que **funciona, ha sido verificado y cumple un objetivo**. Nunca, jamás, se trabaja directamente sobre `main`.
*   **`feature/nombre-del-experimento` (El Laboratorio):** Para CADA nueva funcionalidad, mejora o experimento, creamos una rama descriptiva. Aquí puedes romper cosas, seguir las sugerencias de la IA sin miedo y experimentar. Si es un desastre, la desechas y `main` permanece intacta.

**La Acción:**
1.  Inicializa tu repositorio: `git init` y conéctalo a tu repositorio remoto en GitHub.
2.  Crea tu primera rama de trabajo para la configuración:
    ```bash
    git checkout -b feature/setup-inicial-proyecto
    ```
3.  Añade tus archivos iniciales (`.gitignore`, `requirements.txt`, este `README.md`) y haz tu primer commit:
    ```bash
    git add .
    git commit -m "feat: Configuración inicial del proyecto con venv, requirements y README"
    ```

---

## 2. El Arte de la Conversación: El Ciclo de Prompt Iterativo

Nuestra interacción con la IA no es un monólogo, es un diálogo. Es un ciclo disciplinado de **Prompt -> Revisión -> Refinamiento**.

1.  **Prompt Inicial:** Das una instrucción clara, específica y con contexto.
2.  **Revisión Crítica:** La IA genera código. No lo aceptas ciegamente. Lo lees. ¿Tiene sentido? ¿Es eficiente? ¿Hace lo que pediste? ¿Usa las librerías correctas?
3.  **Refinamiento y Consolidación:**
    *   **Si el código es incorrecto:** No solo lo corrijas. Piensa: "¿Cómo podría haber formulado mi prompt para evitar este error?". Inténtalo de nuevo con un prompt mejorado.
    *   **Si el código es correcto, pero quieres más:** Construye sobre él con tu siguiente prompt, aportando contexto.
    *   **Si el código es correcto y completo:** Haz `commit` del cambio con un mensaje claro. El trabajo no está hecho hasta que está versionado.

### Nuestras Técnicas de Diálogo:

*   **Divide y Vencerás (Chunking):** No pidas un castillo, pide un ladrillo.
    *   **❌ Malo:** "Analiza los datos de inflación."
    *   **✔️ Bueno:** "Carga el archivo CSV 'X' en un DataFrame de pandas llamado `df`."
*   **El Poder del Contexto (Chaining):** Enlaza tus prompts.
    *   **✔️ Bueno:** "**Contexto: Ya cargamos el DataFrame `df`. Ahora,** convierte la columna 'Fecha' a formato datetime."
*   **Especificidad Absoluta (Zero Ambiguity):** No dejes espacio para la interpretación.
    *   **❌ Malo:** "Haz un gráfico de correlación."
    *   **✔️ Bueno:** "Usando `seaborn`, genera un `heatmap` de la matriz de correlación de `df`. Usa el colormap `'coolwarm'` y anota los valores con 2 decimales."
*   **Asignación de Rol (Role Prompting):** Activa el conocimiento especializado de la IA.
    *   **✔️ Bueno:** "**Actuando como un analista de datos experto en Python**, escribe el código para..."

---

## 3. La Bitácora del Director: Nuestro `contexto.md`

Para combatir el problema del "violinista olvidadizo", le daremos una libreta de apuntes. **Tú** la lees antes de cada prompt para recordar el estado actual y formular la siguiente instrucción con precisión.

**Crea el archivo `contexto.md`:**
```markdown
# Bitácora del Proyecto: Análisis de Inflación

**Objetivo:** Analizar la relación entre variables de inflación usando Python.
**Dataset:** `Datasets/variables_inflacion.csv`

**Estado Actual:**
- [x] **Paso 0:** Configuración del Entorno (venv, requirements, git).
- [ ] **Paso A:** Carga y Exploración Inicial.
- [ ] **Paso B:** Limpieza y Preprocesamiento (Conversión de Fecha).
- [ ] **Paso C:** Visualización de Correlaciones.
- [ ] **Paso D:** Modelado Estadístico Básico.

**Última Acción Exitosa:**
- Rama de trabajo `feature/setup-inicial-proyecto` creada y commit inicial realizado.
```
**Tu trabajo es actualizar este archivo disciplinadamente después de cada `commit` exitoso.**

---

## 4. La Sinfonía: Plan de Acción Incremental

Ahora, a dirigir. Abre tu archivo `analisis_inflacion.py` (o Notebook) y empecemos, movimiento por movimiento.

### **Movimiento I: Preludio (Carga y Exploración)**

*   **🎯 Objetivo:** Cargar los datos en memoria y tener una primera impresión de su estructura.
*   **🌿 Rama Git:** `git checkout main; git pull; git checkout -b feature/carga-exploracion-datos`
*   **🧠 Plan Mental:** Necesito importar la librería correcta, usar la función `read_csv` y luego los métodos `head()` e `info()` para una inspección rápida y fundamental.
*   **🗣️ Prompt (Para Copiar y Pegar):**
    ```
    Actuando como un analista de datos experto en Python, escribe el código para realizar las siguientes tareas iniciales:
    1. Importa la librería pandas con el alias `pd`.
    2. Define una variable `path_datos` con la ruta al archivo "Datasets/variables_inflacion.csv".
    3. Carga el archivo CSV en un DataFrame de pandas llamado `df`.
    4. Imprime las 10 primeras filas del DataFrame para una inspección visual.
    5. Imprime un resumen conciso del DataFrame usando el método `.info()` para ver los tipos de datos y valores nulos.
    ```
*   **🔍 Guía de Revisión:**
    *   ¿Se importó `pandas` como `pd`?
    *   ¿La salida de `.head(10)` muestra los datos que esperas?
    *   En la salida de `.info()`, ¿la columna `Fecha` es de tipo `object`? (Correcto por ahora). ¿Hay nulos (`non-null count`)?
*   **📓 Consolidación:**
    *   `git commit -m "feat: Carga y exploración inicial de los datos"`
    *   Actualiza tu `contexto.md`: Marca el Paso A y la última acción.

### **Movimiento II: Allegro (Limpieza y Preparación)**

*   **🎯 Objetivo:** Transformar la columna de fecha en un índice funcional para análisis de series de tiempo.
*   **🌿 Rama Git:** `git checkout main; git pull; git checkout -b feature/preprocesamiento-fechas`
*   **🧠 Plan Mental:** La columna 'Fecha' es un texto. Necesito convertirla a un objeto `datetime` y luego hacerla el índice del DataFrame para que las librerías de series de tiempo funcionen correctamente.
*   **🗣️ Prompt (Para Copiar y Pegar):**
    ```
    Contexto: Ya tenemos un DataFrame `df` cargado. La columna 'Fecha' es actualmente de tipo 'object'.

    Escribe el código para realizar las siguientes acciones de preprocesamiento en el DataFrame `df`:
    1. Convierte la columna 'Fecha' a un formato de fecha y hora (datetime) usando `pd.to_datetime`.
    2. Establece esta columna 'Fecha' ya convertida como el nuevo índice del DataFrame, modificando el DataFrame en el lugar.
    3. Imprime el índice del DataFrame (`df.index`) y las primeras 5 filas para verificar que los cambios se aplicaron correctamente.
    ```
*   **🔍 Guía de Revisión:**
    *   ¿La salida de `df.index` muestra `DatetimeIndex`? Esto es crucial.
    *   ¿Las primeras filas ahora muestran la fecha en negrita, en la posición del índice?
*   **📓 Consolidación:**
    *   `git commit -m "feat: Convierte la columna Fecha a DatetimeIndex"`
    *   Actualiza `contexto.md`.

### **Movimiento III: Scherzo (Análisis Visual de Correlaciones)**

*   **🎯 Objetivo:** Entender visualmente y de un vistazo cómo se relacionan las variables entre sí.
*   **🌿 Rama Git:** `git checkout main; git pull; git checkout -b feature/visualizacion-correlacion`
*   **🧠 Plan Mental:** Una matriz de correlación es la herramienta estándar. Un mapa de calor (heatmap) es la mejor forma de visualizarla. Necesito `matplotlib` para la figura y `seaborn` para el gráfico en sí.
*   **🗣️ Prompt (Para Copiar y Pegar):**
    ```
    Contexto: El DataFrame `df` está limpio y con un índice de fecha.

    Usando las librerías `matplotlib.pyplot` y `seaborn`, genera una visualización para entender las relaciones entre las variables:
    1. Importa `matplotlib.pyplot` como `plt` y `seaborn` como `sns`.
    2. Calcula la matriz de correlación de todas las columnas en `df`.
    3. Crea una figura de tamaño adecuado (ej. 12x8 pulgadas) para que sea legible.
    4. Dibuja un mapa de calor (heatmap) de la matriz de correlación. Configúralo para que:
       - Muestre los valores numéricos en las celdas (`annot=True`).
       - Use un formato de dos decimales (`fmt='.2f'`).
       - Utilice un mapa de colores divergente como 'coolwarm' para distinguir fácilmente correlaciones positivas y negativas.
    5. Añade un título descriptivo al gráfico, como "Matriz de Correlación de Variables Económicas".
    6. Muestra el gráfico de forma limpia usando `plt.show()`.
    ```
*   **🔍 Guía de Revisión:**
    *   ¿El gráfico es legible? ¿El tamaño es adecuado?
    *   ¿El mapa de colores muestra claramente las correlaciones positivas (cálidas) y negativas (frías)?
    *   ¿Puedes identificar rápidamente las 2-3 correlaciones más fuertes (positivas y negativas)?
*   **📓 Consolidación:**
    *   `git commit -m "feat: Añade heatmap de correlación de variables"`
    *   Actualiza `contexto.md`.

### **Movimiento IV: Finale (Modelado Estadístico Básico)**

*   **🎯 Objetivo:** Cuantificar la relación entre la inflación (nuestra variable objetivo) y otras variables clave.
*   **🌿 Rama Git:** `git checkout main; git pull; git checkout -b feature/modelo-regresion-ols`
*   **🧠 Plan Mental:** Usaré un modelo de Mínimos Cuadrados Ordinarios (OLS) de `statsmodels`, que es el estándar para regresión lineal. Necesito definir mi variable 'y' (lo que quiero explicar) y mis variables 'X' (las que explican), y no olvidar añadir una constante (intercepto) al modelo.
*   **🗣️ Prompt (Para Copiar y Pegar):**
    ```
    Contexto: Ya hemos explorado las correlaciones en el DataFrame `df`.

    Ahora, construye un modelo estadístico básico usando `statsmodels`:
    1. Importa la librería `statsmodels.api` con el alias `sm`.
    2. Define la variable dependiente `y` como la columna 'IPC' del DataFrame.
    3. Define las variables independientes `X` como un sub-DataFrame que contenga las columnas 'Tasa de política' y 'Petróleo (US$ por barril)'.
    4. Añade una constante (intercepto) a las variables independientes `X`. Esto es crucial para un modelo de regresión correcto.
    5. Crea y ajusta el modelo OLS (Mínimos Cuadrados Ordinarios).
    6. Imprime el resumen completo del modelo para analizar los resultados.
    ```
*   **🔍 Guía de Revisión:**
    *   ¿El resumen del modelo se imprime correctamente?
    *   **R-squared (R-cuadrado):** ¿Qué porcentaje de la variación del IPC explica nuestro modelo?
    *   **Coeficientes (coef):** ¿Son positivos o negativos? ¿Tienen sentido económico?
    *   **P>|t| (P-valor):** ¿Son los coeficientes estadísticamente significativos (usualmente, p < 0.05)?
*   **📓 Consolidación:**
    *   `git commit -m "feat: Construye y evalúa modelo de regresión OLS básico"`
    *   Actualiza `contexto.md`.

---

## 5. El Encore: El Laboratorio de Innovación

Una vez que la sinfonía principal está completa y fusionada en `main`, comienza la verdadera diversión. Cada nueva pregunta es una oportunidad para crear una nueva rama y aplicar nuestro flujo de trabajo.

**Ejemplo de Experimento: ¿El efecto de la Tasa de Política es inmediato?**
*   **🌿 Rama Git:** `git checkout -b experiment/analisis-rezagos-tasa`
*   **🗣️ Prompt:** "Contexto: Quiero investigar si el efecto de la 'Tasa de política' en el 'IPC' tiene un retardo. Crea 3 nuevas columnas en `df`: 'Tasa_Lag_3M', 'Tasa_Lag_6M', y 'Tasa_Lag_12M', que contengan la 'Tasa de política' rezagada 3, 6 y 12 meses respectivamente. Luego, calcula y muestra la correlación solo entre el 'IPC' y estas tres nuevas columnas rezagadas."
*   **🔍 Revisión:** Compara estas nuevas correlaciones con la correlación original (sin rezago). ¿La relación se fortalece o debilita con el tiempo? Aquí es donde tu análisis aporta verdadero valor.
*   **📓 Consolidación:** Si el experimento es exitoso y quieres conservarlo:
    ```bash
    git commit -m "experiment: Analiza correlación con rezagos de la tasa de política"
    git checkout main
    git merge experiment/analisis-rezagos-tasa
    ```

---

## Conclusión: Has Desbloqueado un Superpoder

Al finalizar este proyecto, no solo has analizado un dataset. Has internalizado un **sistema**. Un sistema que te permite:
*   **Trabajar de forma segura y organizada** (`venv`, `git`).
*   **Comunicarte eficazmente con una IA** (Ciclo de Prompt Iterativo).
*   **Mantener el control y la visión estratégica** (`contexto.md`).
*   **Transformar ideas en código robusto y verificado**.

Este es el flujo de trabajo del desarrollador moderno. Has aprendido a dirigir. Ahora, la orquesta está a tu disposición. **Adelante.**