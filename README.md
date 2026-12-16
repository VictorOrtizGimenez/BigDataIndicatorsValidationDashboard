# Dashboard de validacion / Validation dashboard

## Archivos que se publican / Files to publish

Sube a la raiz del repositorio: `index.md`, `styles.css`, `_config.yml`, `logo-vector-bbva-research.jpg` y la carpeta `assets/` con `bbva-mark.svg`. Conserva un solo workflow de GitHub Pages y elimina cualquier `index.html` antiguo que tenga prioridad sobre `index.md`.

Upload to the repository root: `index.md`, `styles.css`, `_config.yml`, `logo-vector-bbva-research.jpg`, and the `assets/` folder containing `bbva-mark.svg`. Keep only one GitHub Pages workflow and remove any old `index.html` that would take precedence over `index.md`.

`index.md` incluye el codigo de la interfaz y del motor de calculo. `app.js` y `analysis-worker.js` son copias fuente para mantenimiento; GitHub Pages no las carga por separado y no necesitas subirlas para que funcione la pagina.

`index.md` contains the interface and calculation engine inline. `app.js` and `analysis-worker.js` are source copies for maintenance; GitHub Pages does not load them separately, so uploading them is not required for the page to work.

## Datos y metodo / Inputs and method

La herramienta admite CSV, XLSX (primera hoja) y JSON tabular. Carga tres bases: Big Data, benchmark final y benchmarks parciales. Los datos se procesan en el navegador.

The tool accepts CSV, XLSX (first worksheet), and tabular JSON. Load three datasets: Big Data, final benchmark, and partial benchmarks. Data are processed in the browser.

El flujo reproduce el notebook: detecta Big Data diaria y, si lo es, suma por mes y elimina el mes final incompleto; aplica diferencias logaritmicas y desestacionaliza; convierte los benchmarks parciales mensuales a trimestre con Mariano-Murasawa para la primera etapa; ejecuta correlaciones de Spearman por rezago y bootstrap por bloques; filtra benchmarks parciales con `p_gt < 0.60`; y calcula el score final ponderado.

The workflow follows the notebook: it detects daily Big Data and, when found, sums it by month and drops an incomplete final month; applies log differences and deseasonalization; converts monthly partial benchmarks to quarterly with Mariano-Murasawa for stage one; runs lagged Spearman correlations and block bootstrap; filters partial benchmarks with `p_gt < 0.60`; and calculates the weighted final score.

GitHub Pages no ejecuta notebooks Python. Los archivos CSV/XLSX/JSON se leen en la sesion del navegador; no se envian a un servidor.

GitHub Pages does not run Python notebooks. CSV/XLSX/JSON files are read in the browser session and are not sent to a server.

## Publicacion / Publishing

En `Settings > Pages`, selecciona `GitHub Actions` como origen. Sube o reemplaza los archivos de la lista anterior en la raiz del repositorio. Para actualizar el codigo de calculo, publica la nueva version de `index.md`; no es necesario subir archivos `.js` por separado.

In `Settings > Pages`, select `GitHub Actions` as the source. Upload or replace the files listed above at the repository root. To update the calculation code, publish the updated `index.md`; separate `.js` uploads are not required.
