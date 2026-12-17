# Dashboard de validacion / Validation dashboard

## Archivos que se publican / Files to publish

Sube a la raiz del repositorio: `index.md`, `styles.css`, `_config.yml`, `logo-vector-bbva-research.jpg` y la carpeta `assets/` con `bbva-mark.svg`. Conserva un solo workflow de GitHub Pages y elimina cualquier `index.html` antiguo que tenga prioridad sobre `index.md`.

Upload to the repository root: `index.md`, `styles.css`, `_config.yml`, `logo-vector-bbva-research.jpg`, and the `assets/` folder containing `bbva-mark.svg`. Keep only one GitHub Pages workflow and remove any old `index.html` that would take precedence over `index.md`.

`index.md` incluye el codigo de la interfaz y del motor de calculo. `app.js` y `analysis-worker.js` son copias fuente para mantenimiento; GitHub Pages no las carga por separado y no necesitas subirlas para que funcione la pagina.

`index.md` contains the interface and calculation engine inline. `app.js` and `analysis-worker.js` are source copies for maintenance; GitHub Pages does not load them separately, so uploading them is not required for the page to work.

## Datos y metodo / Inputs and method

La herramienta admite CSV, XLSX (primera hoja) y JSON tabular. Carga tres bases: Big Data, benchmark final y benchmarks parciales. Los datos se procesan en el navegador.

The tool accepts CSV, XLSX (first worksheet), and tabular JSON. Load three datasets: Big Data, final benchmark, and partial benchmarks. Data are processed in the browser.

El flujo reproduce el notebook: detecta Big Data diaria y, si lo es, suma por mes y elimina el mes final incompleto; aplica diferencias logaritmicas y desestacionaliza; detecta la frecuencia del benchmark final y solo convierte los benchmarks parciales mensuales a trimestre con Mariano-Murasawa cuando el benchmark final es trimestral; si el benchmark final es mensual, toda la comparativa se mantiene mensual; ejecuta correlaciones de Spearman por rezago y bootstrap por bloques; filtra benchmarks parciales con `p_gt < 0.60`; y calcula el Score Final como suma ponderada de los productos emparejados `p1*p2`, igual a `(w * p_bench) @ p_indic` en la celda 65 del notebook. Para Big Data diaria aplica `resample("MS").sum()` y elimina el ultimo mes con la misma comparacion de `end_time`; conserva la fecha inicial y el modelo usa las fechas coincidentes entre series. La base de transformacion `2019-12-01` y sus valores faltantes se respetan; no se fija un ano inicial y el ajuste usa el solapamiento real de fechas. El tamano minimo de muestra trimestral sigue la celda 50 y el tamano mensual de Big Data sigue la celda 58. La interfaz presenta el campo como "Score Final".

The workflow follows the notebook: it detects daily Big Data and, when found, sums it by month and drops an incomplete final month; applies log differences and deseasonalization; detects the final benchmark frequency and converts monthly partial benchmarks to quarterly with Mariano-Murasawa only when the final benchmark is quarterly; when it is monthly, the entire comparison remains monthly; runs lagged Spearman correlations and block bootstrap; filters partial benchmarks with `p_gt < 0.60`; and calculates the Final Score as the weighted sum of paired `p1*p2` products, matching `(w * p_bench) @ p_indic` in notebook cell 65. For daily Big Data it applies `resample("MS").sum()` and removes the last month using the same `end_time` comparison; it retains the first date and the model uses dates shared across series. The `2019-12-01` transformation base and its missing-value behavior are preserved; no start year is hard-coded and the model uses actual date overlap. The quarterly minimum sample size follows cell 50, while the monthly Big Data sample size follows cell 58. The interface labels the field "Final Score".

GitHub Pages no ejecuta notebooks Python. Los archivos CSV/XLSX/JSON se leen en la sesion del navegador; no se envian a un servidor.

GitHub Pages does not run Python notebooks. CSV/XLSX/JSON files are read in the browser session and are not sent to a server.

## Publicacion / Publishing

En `Settings > Pages`, selecciona `GitHub Actions` como origen. Sube o reemplaza los archivos de la lista anterior en la raiz del repositorio. Para actualizar el codigo de calculo, publica la nueva version de `index.md`; no es necesario subir archivos `.js` por separado.

In `Settings > Pages`, select `GitHub Actions` as the source. Upload or replace the files listed above at the repository root. To update the calculation code, publish the updated `index.md`; separate `.js` uploads are not required.


## Correspondencia del pipeline con Colab / Colab pipeline mapping

- Cell 40 -> `autoMonthlyDaily`: daily frequency detection, month-start sum, and removal of the final partial month. No start-year cutoff is applied.
- Cell 7 and the loading blocks -> `notebookTransform`: the `2019-12-01` base date, first log differences, missing rows, and unemployment inversion are preserved. The base cancels algebraically in log differences, but a missing or non-positive base invalidates that series as in pandas.
- Cell 42 -> `notebookDeseasonalize`: additive monthly decomposition with a 12-month period; fewer than 24 observations stops the analysis, as `seasonal_decompose` does.
- Cell 50 -> quarterly benchmark sample size and the seeded bootstrap stream for `p_gt`.
- Cell 58 -> Big Data minimum sample size, lag selection, and a seeded stream per benchmark across its indicator series.
- Cells 61 and 65 -> pairwise benchmark correlation matrix, normalized inverse-redundancy weights, and the weighted `p1*p2` result shown as Score Final.

The first modeled date comes from transformed dates shared by the relevant series and the selected lag. It is not forced to 2018 in the code.
