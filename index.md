---
layout: null
---

{::nomarkdown}
<!doctype html>
{:/}
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#072146">
  <meta name="description" content="Espacio de validación de indicadores Big Data de BBVA Research.">
  <title>Big Data Indicators Validation | BBVA Research</title>
  <link rel="icon" href="assets/bbva-mark.svg" type="image/svg+xml">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="topbar">
    <a class="brand" href="#top" aria-label="BBVA Research, inicio">
      <img src="logo-vector-bbva-research.jpg" alt="BBVA Research">
    </a>
    <div class="topbar-meta"><span class="live-dot"></span><span>INDICATORS VALIDATION</span><span class="topbar-divider"></span><span>Workspace local</span></div>
    <button class="language-toggle" id="languageToggle" type="button" aria-label="Switch interface language" title="Switch interface language">EN</button>
    <button class="help-button" id="methodLink" type="button" title="Ver metodología" aria-label="Ver metodología">?</button>
  </header>

  <div class="app-shell" id="top">
    <aside class="sidebar" aria-label="Navegación principal">
      <div class="sidebar-kicker">VALIDATION TOOL</div>
      <a class="nav-link active" href="#setup"><span class="nav-icon">01</span><span>Configuración</span></a>
      <a class="nav-link" href="#inputs"><span class="nav-icon">02</span><span>Datos y benchmarks</span></a>
      <a class="nav-link" href="#results"><span class="nav-icon">03</span><span>Resultados</span></a>
      <a class="nav-link" href="#method"><span class="nav-icon">04</span><span>Metodología</span></a>
      <div class="sidebar-bottom">
        <div class="privacy-icon">▣</div>
        <strong>Datos en tu navegador</strong>
        <p>Los CSV se procesan localmente y no se envían a un servidor.</p>
        <span class="version-label">VALIDATION ENGINE · 0.1</span>
      </div>
    </aside>

    <main class="main-content">
      <section class="page-heading" id="setup">
        <div>
          <div class="eyebrow">BIG DATA · QUALITY &amp; COHERENCE</div>
          <h1>Validación de indicadores</h1>
          <p class="lead">Evalúa si las series Big Data aportan una señal robusta para el análisis económico.</p>
        </div>
        <div class="heading-mark"><span>BR</span><small>BBVA<br>Research</small></div>
      </section>

      <section class="config-card" aria-labelledby="configTitle">
        <div class="section-head"><div><span class="step-pill">01</span><h2 id="configTitle">Define el ámbito de validación</h2></div><span class="muted">Configura una ejecución</span></div>
        <div class="config-grid">
          <label class="field"><span>País</span><input id="country" list="countryOptions" value="España" placeholder="Escribe un país"><datalist id="countryOptions"><option>España</option><option>México</option><option>Colombia</option><option>Perú</option><option>Argentina</option><option>Chile</option><option>Turquía</option></datalist></label>
          <label class="field"><span>Desagregación</span><select id="level"><option value="national">Nacional agregado</option><option value="region">CCAA / región</option><option value="province">Provincia / estado</option><option value="sector">Nacional por sector</option><option value="city">Ciudad</option><option value="custom">Otra desagregación</option></select></label>
          <label class="field"><span>Escenario</span><select id="scenario"><option value="case1">Caso 1 · Benchmarks nacionales</option><option value="case2">Caso 2 · Benchmarks desagregados</option><option value="case3">Caso 3 · Sin benchmarks</option></select></label>
        </div>
        <div class="config-note" id="scenarioNote"><span class="info-dot">i</span><span>Compara benchmarks con una referencia oficial y, después, valida cada indicador Big Data frente a los benchmarks.</span></div>
      </section>

      <section class="inputs-section" id="inputs">
        <div class="section-head"><div><span class="step-pill">02</span><h2>Datos y benchmarks</h2></div><span class="muted">Tres bases CSV/XLSX/JSON · fecha por fila y serie por columna</span></div>
        <div class="upload-grid upload-grid-three">
          <article class="upload-card">
            <div class="upload-card-head"><div class="upload-icon bd-icon">↗</div><div><h3>Indicadores Big Data</h3><p>Una columna por código de serie</p></div><span class="required-tag">REQUERIDO</span></div>
            <label class="drop-zone" for="bdFile"><span class="upload-arrow">↑</span><strong>Selecciona Big Data (CSV, XLSX o JSON)</strong><small>JSON tabular: filas con fecha y columnas de series</small><span class="file-name" id="bdFileName">Ningún archivo seleccionado</span></label>
            <input id="bdFile" type="file" accept=".csv,.xlsx,.json,text/csv,application/json,application/vnd.openxmlformats-officedocument.spreadsheetml.sheet">
            <label class="compact-field">Frecuencia Big Data<select id="bdFrequency"><option value="monthly" selected>Mensual</option><option value="quarterly">Trimestral</option></select></label>
          </article>
          <article class="upload-card" id="finalCard">
            <div class="upload-card-head"><div class="upload-icon bench-icon">⌑</div><div><h3>Benchmark final</h3><p>Referencia oficial · normalmente trimestral</p></div><span class="required-tag">REQUERIDO</span></div>
            <label class="drop-zone" for="finalFile"><span class="upload-arrow">↑</span><strong>Selecciona el benchmark final</strong><small>CSV, Excel (.xlsx) o JSON tabular</small><span class="file-name" id="finalFileName">Ningún archivo seleccionado</span></label>
            <input id="finalFile" type="file" accept=".csv,.xlsx,.json,text/csv,application/json,application/vnd.openxmlformats-officedocument.spreadsheetml.sheet">
            <label class="compact-field">Frecuencia benchmark final<select id="finalFrequency"><option value="quarterly" selected>Trimestral</option><option value="monthly">Mensual</option></select></label>
          </article>
          <article class="upload-card" id="partialCard">
            <div class="upload-card-head"><div class="upload-icon bd-icon">↗</div><div><h3>Benchmarks parciales</h3><p>Indicadores intermedios · normalmente mensuales</p></div><span class="required-tag">REQUERIDO</span></div>
            <label class="drop-zone" for="partialFile"><span class="upload-arrow">↑</span><strong>Selecciona benchmarks parciales</strong><small>CSV, Excel (.xlsx) o JSON tabular</small><span class="file-name" id="partialFileName">Ningún archivo seleccionado</span></label>
            <input id="partialFile" type="file" accept=".csv,.xlsx,.json,text/csv,application/json,application/vnd.openxmlformats-officedocument.spreadsheetml.sheet">
            <label class="compact-field">Frecuencia benchmarks parciales<select id="partialFrequency"><option value="monthly" selected>Mensual</option><option value="quarterly">Trimestral</option></select></label>
          </article>
        </div>
        <div class="mapping-panel" id="mappingPanel" hidden>
          <div class="mapping-heading"><div><h3>Mapeo de columnas</h3><p>Elige la fecha y las series; los códigos no necesitan seguir una nomenclatura fija.</p></div><span class="detected-chip" id="observationCount">0 observaciones</span></div>
          <div class="mapping-grid">
            <div class="mapping-block"><div class="mapping-title"><span class="mapping-dot blue"></span><strong>Big Data</strong></div><label class="compact-field">Columna de fecha<select id="bdDate"></select></label><div class="series-list" id="bdSeriesList"></div><label class="compact-field" id="parentWrap" hidden>Agregado padre<select id="parentSeries"></select></label></div>
            <div class="mapping-block" id="finalMapping"><div class="mapping-title"><span class="mapping-dot teal"></span><strong>Benchmark final</strong></div><label class="compact-field">Columna de fecha<select id="finalDate"></select></label><label class="compact-field">Referencia oficial<select id="finalTarget"></select></label></div>
            <div class="mapping-block" id="partialMapping"><div class="mapping-title"><span class="mapping-dot blue"></span><strong>Benchmarks parciales</strong></div><label class="compact-field">Columna de fecha<select id="partialDate"></select></label><div class="series-list" id="partialSeriesList"></div></div>
          </div>
        </div>
      </section>

      <section class="options-card">
        <div class="section-head"><div><span class="step-pill">03</span><h2>Parámetros de análisis</h2></div><button class="text-button" id="resetButton" type="button">Restablecer</button></div>
        <div class="config-grid options-grid">
          <label class="field"><span>Transformaci&oacute;n</span><select id="transform"><option value="logdiff" selected>Primera diferencia logar&iacute;tmica &middot; m&eacute;todo del notebook</option><option value="none">Sin transformaci&oacute;n adicional</option><option value="diff">Primera diferencia</option></select></label>
          <label class="field"><span>Rezagos y adelantos</span><select id="lags"><option value="3">−3 a +3 periodos</option><option value="6" selected>−6 a +6 periodos</option><option value="12">−12 a +12 periodos</option></select></label>
          <label class="field"><span>R&eacute;plicas bootstrap</span><select id="replicates"><option value="500">500 &middot; r&aacute;pido</option><option value="1000">1.000 &middot; est&aacute;ndar</option><option value="5000" selected>5.000 &middot; notebook</option></select></label>
          <label class="field"><span>Mínimo de observaciones</span><input id="minObservations" type="number" min="8" max="1000" value="24"></label>
        </div>
        <div class="method-note"><span class="info-dot">i</span><span>El m&eacute;todo aplica diferencias logar&iacute;tmicas y desestacionaliza Big Data mensual. Los benchmarks parciales se convierten a trimestre con Mariano&ndash;Murasawa para la etapa 1; la etapa 2 conserva la frecuencia mensual.</span></div>
      </section>

      <div class="run-row"><div class="privacy-inline"><span class="live-dot"></span>Los datos no salen de esta sesión del navegador</div><button id="runButton" class="primary-button" type="button" disabled><span>Ejecutar validación</span><b>→</b></button></div>

      <section class="results-section" id="results" hidden>
        <div class="results-heading"><div><div class="eyebrow">RESULTADO DE LA EJECUCIÓN</div><h2 id="resultsTitle">Indicadores validados</h2><p id="resultsSubtitle"></p></div><button id="downloadResults" class="secondary-button" type="button">Descargar CSV <span>↓</span></button></div>
        <div class="result-kpis" id="resultKpis"></div>
        <div class="results-card"><div class="table-heading"><div><h3>Confianza por indicador</h3><p>La recomendación considera evidencia estadística y suficiencia de datos.</p></div><div class="table-legend"><span class="status high">Confianza alta</span><span class="status medium">Media</span><span class="status low">Baja</span><span class="status avoid">No usar</span></div></div><div class="table-scroll"><table><thead id="resultsHead"></thead><tbody id="resultsBody"></tbody></table></div></div>
        <div class="chart-card"><div><h3>Señal por indicador</h3><p>Probabilidad bootstrap o score final, en escala de 0 a 1.</p></div><div id="resultsChart" class="chart-area"></div></div>
        <p class="result-footnote">La etiqueta es una recomendación metodológica, no una garantía de causalidad ni una aprobación automática de publicación.</p>
      </section>

      <section class="method-section" id="method">
        <div class="section-head"><div><span class="step-pill">i</span><h2>Cómo se interpreta</h2></div></div>
        <div class="method-grid">
          <article class="method-card"><span class="method-number">01</span><h3>Benchmarks disponibles</h3><p>Se estima p1 (benchmark frente a la referencia), p2 (Big Data frente a benchmark) y una ponderación que reduce redundancia entre benchmarks. El score agregado es la suma ponderada de p1 × p2.</p></article>
          <article class="method-card"><span class="method-number">02</span><h3>Sin benchmarks</h3><p>Se estima p3 (coherencia con el agregado padre) y p4 (coherencia con otras series comparables). Para considerar la señal utilizable, ambas probabilidades deben superar 0,5; el score mostrado es el mínimo entre p3 y p4.</p></article>
          <article class="method-card"><span class="method-number">03</span><h3>Confianza</h3><p>El score ≥ 0,80 indica confianza alta; ≥ 0,60, media; ≥ 0,50, baja; por debajo de 0,50 se recomienda no usar. Los umbrales de p3 y p4 siguen la regla de 0,5 de la metodología.</p></article>
        </div>
        <div class="integration-note"><div class="integration-icon">⌘</div><div><strong>Integración de códigos desde Drive</strong><p>GitHub Pages sirve archivos estáticos y no ejecuta notebooks Python privados ni accede a Drive con credenciales. El motor de esta versión está empaquetado en el repositorio y corre en el navegador. Para incorporar otro código, hay que revisarlo y adaptarlo como módulo versionado; no se ejecutan scripts arbitrarios subidos por usuarios.</p></div></div>
      </section>
      <footer class="footer"><span>BBVA Research · Indicators Validation Tool</span><span>Prototipo de análisis local · No subas datos confidenciales a un sitio público.</span></footer>
    </main>
  </div>
  <div class="toast" id="toast" role="status" aria-live="polite"></div>
  <script src="app.js" defer></script>
</body>
</html>
