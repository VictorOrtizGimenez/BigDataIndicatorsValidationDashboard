# Dashboard de validacion / Validation dashboard

## Archivos que se suben / Files to upload

Sube el contenido de esta carpeta a la raiz del repositorio. La entrada es index.md; Jekyll la procesa y GitHub Pages sirve la pagina generada. No hay un archivo HTML fuente que subir.
Upload this folder's contents to the repository root. index.md is the entry point; Jekyll builds the page for GitHub Pages. There is no HTML source file to upload.

Archivos: index.md, styles.css, app.js, analysis-worker.js, _config.yml, assets/bbva-mark.svg y .github/workflows/jekyll.yml.
Files: index.md, styles.css, app.js, analysis-worker.js, _config.yml, assets/bbva-mark.svg, and .github/workflows/jekyll.yml.

## Cambio necesario en el repositorio / Required repository changes

1. Elimina el index.html anterior para que no tenga prioridad sobre index.md.
2. Elimina el workflow anterior de despliegue estatico para evitar dos workflows publicando el sitio.
3. Sube estos archivos en la raiz conservando las rutas assets/ y .github/workflows/.
4. En Settings > Pages, deja Source en GitHub Actions. El workflow de esta carpeta construye la pagina Markdown con Jekyll y la publica.

1. Delete the old index.html; otherwise it may take precedence over index.md.
2. Delete the previous static-site deployment workflow so only one workflow publishes the site.
3. Upload these files at the repository root and preserve the assets/ and .github/workflows/ paths.
4. In Settings > Pages, keep Source set to GitHub Actions. The included workflow builds the Markdown page with Jekyll and deploys it.
