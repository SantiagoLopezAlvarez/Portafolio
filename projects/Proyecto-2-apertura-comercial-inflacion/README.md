# Apertura comercial e inflación

Proyecto 2 del portafolio de Santiago López · Econometría I · Universidad Nacional de Colombia, Sede Medellín.

[Leer el informe interactivo](https://santiagolopezalvarez.github.io/Portafolio/apertura-comercial-inflacion/) · [Abrir el notebook con las salidas](notebooks/apertura_comercial_inflacion.ipynb) · [Consultar la muestra utilizada](data/processed/openness_muestra_mc2e.csv)

## Pregunta y datos

¿Cómo se relaciona la apertura comercial con la inflación promedio entre países con ingresos por habitante comparables? El análisis utiliza los 114 países de la base `openness` de Wooldridge, procedente del estudio de Romer. La apertura se mide por las importaciones como porcentaje del PIB.

## Método y resultados

Comparamos mínimos cuadrados ordinarios (MCO) y mínimos cuadrados en dos etapas (MC2E), con el logaritmo de la superficie territorial como instrumento para la apertura. Para una diferencia de diez puntos porcentuales de apertura, MCO estima 2,15 puntos porcentuales menos de inflación promedio y MC2E estima 3,37 puntos menos. La prueba de endogeneidad obtuvo un p-valor de 0,142. La interpretación causal depende de la validez del instrumento y de la exogeneidad del ingreso.

El notebook incluye exploración gráfica, intervalos de confianza, diagnósticos y sensibilidad a observaciones influyentes. Una extensión explora las pruebas de Sargan y Hansen con un término cuadrático de superficie.

## Reproducir el análisis

Abre el notebook en Jupyter o VS Code con un kernel de Python. La primera celda incluye la instrucción para instalar las dependencias. Ejecuta todas las celdas en orden. El paquete `wooldridge` proporciona los datos originales y la última celda exporta la muestra utilizada al directorio de ejecución.

El archivo del informe se conserva en [docs/apertura-comercial-inflacion/index.html](../../docs/apertura-comercial-inflacion/index.html), siguiendo la estructura de GitHub Pages del portafolio.

## Referencia

Romer, D. (1993). *Openness and Inflation: Theory and Evidence*. The Quarterly Journal of Economics, 108(4), 869–903. [Artículo publicado](https://doi.org/10.2307/2118453)
