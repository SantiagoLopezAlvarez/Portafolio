# Análisis econométrico del crecimiento municipal en cinco departamentos

[Ver la página de resultados del proyecto](https://santiagolopezalvarez.github.io/Portafolio/econometria-municipal/index.html)

Este proyecto estudia las diferencias en el crecimiento del valor agregado per cápita entre municipios de Santander, Norte de Santander, Boyacá, Arauca y Casanare. El análisis se desarrolla en un notebook de Python a partir de indicadores municipales de TerriData, del Departamento Nacional de Planeación (DNP).

## Pregunta y objetivo

¿Cómo se relaciona el nivel económico inicial de los municipios y otras características de educación, infraestructura, empleo, inversión pública y seguridad con su crecimiento promedio anual entre 2012 y 2019?

El ejercicio es observacional: los coeficientes describen asociaciones condicionadas por las demás variables incluidas y no deben interpretarse como efectos causales.

## Datos

- **Fuente:** [TerriData — descargas](https://terridata.dnp.gov.co/index-app.html#/descargas), opción **“Descarga completa”**.
- **Unidad de análisis:** municipios de los cinco departamentos indicados.
- **Base procesada:** [`data/processed/base_modelo.csv`](./data/processed/base_modelo.csv), con 276 municipios y las variables preparadas para el análisis.
- **Base original:** el archivo completo `TerriData.txt` no está incluido en el repositorio. Los archivos de `data/raw/` se excluyen mediante `.gitignore`.

Para ejecutar el notebook desde el inicio, descarga y extrae `TerriData.txt` en la carpeta `Descargas` de Windows. La primera celda lo copia a `data/raw/TerriData.txt` en la raíz local del portafolio. Esa ruta depende de la ubicación local del proyecto y podría requerir ajustes si se clona en otra carpeta o sistema operativo.

## Método

El notebook limpia y filtra los indicadores de TerriData, prepara series municipales y construye la variable de resultado como el promedio aritmético de las variaciones anuales del valor agregado per cápita de 2012 a 2019, tomando 2011 como año inicial. Después estima una regresión lineal por mínimos cuadrados ordinarios (MCO).

La especificación principal relaciona el crecimiento promedio con:

- el logaritmo del valor agregado per cápita inicial (2011);
- el puntaje de Saber 11 en matemáticas (2011);
- la cobertura de alcantarillado (Censo 2005);
- la ocupación formal (2011);
- la participación del gasto público destinada a inversión (2011);
- la tasa de violencia interpersonal.

La regresión principal utiliza 275 municipios por la disponibilidad de datos. Se explora también una especificación con un término cuadrático del nivel económico inicial. Para revisar el modelo se analizan gráficos de residuales, un QQ-plot y la prueba robusta de Breusch–Pagan de Koenker. Al detectar heterocedasticidad, la inferencia se reporta con errores estándar robustos HC3.

## Resultados principales

- El crecimiento promedio anual fue de **6,9 %** y la mediana de **7,0 %**. La mitad central de los municipios se ubicó entre **4,9 % y 9,3 %**; el rango observado fue de **−9,2 % a 25,9 %**.
- La regresión principal fue estadísticamente significativa en conjunto (**F(6, 268) = 7,390; p = 2,49 × 10⁻⁷**) y obtuvo **R² = 0,245**.
- El nivel económico inicial, la cobertura de alcantarillado y la participación del gasto destinada a inversión presentaron coeficientes negativos significativos al 5 % en la especificación reportada.
- Saber 11 y ocupación formal no fueron significativos al 5 %. La tasa de violencia interpersonal tampoco alcanzó ese umbral (**p = 0,06189**).
- La prueba de Breusch–Pagan de Koenker detectó heterocedasticidad (**p = 0,0000195**), por lo que se reportan errores estándar HC3. El QQ-plot mostró desviaciones de normalidad, sobre todo en la cola superior.
- En el modelo con término cuadrático, el término cuadrático individual no fue significativo (**p = 0,60146**); el notebook conserva el modelo lineal como especificación principal.

Estos resultados son asociaciones y dependen de la especificación y de la calidad y disponibilidad de los datos. No prueban que las variables explicativas causen cambios en el crecimiento.

## Limitaciones

- El valor agregado está expresado en pesos corrientes; no se deflactó por falta de un IPC compatible y de un año base documentado.
- Los indicadores no corresponden todos al mismo año: por ejemplo, la cobertura de alcantarillado proviene del Censo 2005.
- El notebook reemplaza tres valores cero de inversión de 2011 por valores de 2010. El significado de esos ceros debe confirmarse con la documentación de TerriData y los resultados deberían evaluarse ante esa decisión.
- Para la variable de seguridad se utilizaron datos de años anteriores a 2011 en algunos municipios; un municipio quedó sin dato y no entró en la regresión.
- La muestra cubre cinco departamentos y no necesariamente representa a todos los municipios de Colombia.
- HC3 ajusta la inferencia ante heterocedasticidad, pero no corrige variables omitidas, errores de medición ni posibles errores de especificación.

## Archivos

- [`notebooks/Notebook.ipynb`](./notebooks/Notebook.ipynb): limpieza, construcción de variables, estimaciones, diagnósticos e interpretación.
- [`data/processed/base_modelo.csv`](./data/processed/base_modelo.csv): base municipal procesada utilizada en el modelo.
