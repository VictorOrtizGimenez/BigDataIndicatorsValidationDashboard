# Dashboard de validacion / Validation dashboard

## Archivos que se suben / Files to upload

Sube el contenido de esta carpeta a la raiz del repositorio. La entrada es index.md; Jekyll la procesa y GitHub Pages sirve la pagina generada. No hay un archivo HTML fuente que subir.
Upload this folder's contents to the repository root. index.md is the entry point; Jekyll builds the page for GitHub Pages. There is no HTML source file to upload.

Archivos: index.md, styles.css, app.js, analysis-worker.js, _config.yml, logo-vector-bbva-research.jpg y assets/bbva-mark.svg. Conserva un solo workflow de Pages.
Files: index.md, styles.css, app.js, analysis-worker.js, _config.yml, logo-vector-bbva-research.jpg, and assets/bbva-mark.svg. Keep only one Pages workflow.

## Datos y método / Inputs and method

La herramienta admite CSV, XLSX (lee la primera hoja) y JSON tabular. El JSON debe ser un array de objetos, un objeto con `rows`/`data`/`records`, o un objeto orientado por columnas con arrays de igual longitud. En todos los formatos debe haber una columna de fecha y columnas numéricas para las series. No se admiten notebooks `.ipynb` como base de datos. Se cargan tres bases: indicadores Big Data, benchmark final y benchmarks parciales. Para el flujo habitual, Big Data y benchmarks parciales son mensuales y el benchmark final trimestral.

The tool accepts CSV, XLSX (first worksheet), and tabular JSON. JSON must be an array of objects, an object containing `rows`/`data`/`records`, or a column-oriented object with equal-length arrays. Every format needs a date column and numeric series columns. Jupyter `.ipynb` notebooks are not data files. Upload three datasets: Big Data indicators, the final benchmark, and partial benchmarks. In the usual setup, Big Data and partial benchmarks are monthly and the final benchmark is quarterly.

El motor aplica primeras diferencias logarítmicas, desestacionaliza Big Data mensual, convierte los benchmarks parciales mensuales a trimestre con Mariano–Murasawa, selecciona el rezago por máxima correlación de Spearman, estima p_gt frente al ruido blanco por bootstrap en bloques y excluye automáticamente los parciales con p_gt < 0,60. Después estima el umbral mensual a partir del benchmark parcial más débil y calcula el score como suma de pesos por p_gt del benchmark y probabilidad del indicador. Los pesos son inversos a la suma de correlaciones entre benchmarks y se normalizan.

The engine applies first log differences, deseasonalizes monthly Big Data, converts monthly partial benchmarks to quarterly with Mariano–Murasawa, selects the lag with the highest Spearman correlation, estimates p_gt against white noise with block bootstrap, and automatically excludes partial benchmarks with p_gt < 0.60. It then derives the monthly threshold from the weakest partial benchmark and computes the score as the sum of weights multiplied by benchmark p_gt and indicator probability. Weights are inversely proportional to the sum of benchmark correlations and are normalized.

La carga de archivos y el cálculo ocurren en el navegador; GitHub Pages no ejecuta notebooks Python. El XLSX debe contener los datos en su primera hoja.

Files are parsed and calculations run in the browser; GitHub Pages does not execute Python notebooks. XLSX data must be on the first worksheet.

## Cambio necesario en el repositorio / Required repository changes

1. Elimina el index.html anterior para que no tenga prioridad sobre index.md.
2. Sube los archivos de la lista a la raiz y conserva la ruta assets/bbva-mark.svg. app.js y analysis-worker.js son necesarios para que las cargas funcionen.
3. Mantiene un solo workflow de Pages: si static.yml ya publica correctamente esta pagina Jekyll, no subas jekyll.yml adicional. Si static.yml sigue siendo el workflow antiguo, sustituye su contenido por .github/workflows/jekyll.yml.
4. En Settings > Pages, deja Source en GitHub Actions.

1. Delete the old index.html; otherwise it may take precedence over index.md.
2. Upload the listed files to the repository root and preserve assets/bbva-mark.svg. app.js and analysis-worker.js are required for file uploads to work.
3. Keep only one Pages workflow: if static.yml already deploys this Jekyll page successfully, do not add another jekyll.yml. If static.yml is still the old workflow, replace its contents with .github/workflows/jekyll.yml.
4. In Settings > Pages, keep Source set to GitHub Actions.
