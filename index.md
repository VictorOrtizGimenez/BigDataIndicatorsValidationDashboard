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
            <label class="compact-field">Frecuencia benchmark final (si no se detecta)<select id="finalFrequency"><option value="quarterly" selected>Trimestral</option><option value="monthly">Mensual</option></select></label>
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
            <div class="mapping-block"><div class="mapping-title"><span class="mapping-dot blue"></span><strong>Big Data</strong></div><label class="compact-field" id="bdHeaderWrap" hidden>Fila de encabezados<select id="bdHeaderRow" data-header-kind="bd"></select></label><label class="compact-field">Columna de fecha<select id="bdDate"></select></label><div class="date-format-warning" id="bdDateWarning" role="status" hidden></div><div class="series-list" id="bdSeriesList"></div><label class="compact-field" id="parentWrap" hidden>Agregado padre<select id="parentSeries"></select></label></div>
            <div class="mapping-block" id="finalMapping"><div class="mapping-title"><span class="mapping-dot teal"></span><strong>Benchmark final</strong></div><label class="compact-field" id="finalHeaderWrap" hidden>Fila de encabezados<select id="finalHeaderRow" data-header-kind="final"></select></label><label class="compact-field">Columna de fecha<select id="finalDate"></select></label><div class="date-format-warning" id="finalDateWarning" role="status" hidden></div><label class="compact-field">Referencia oficial<select id="finalTarget"></select></label></div>
            <div class="mapping-block" id="partialMapping"><div class="mapping-title"><span class="mapping-dot blue"></span><strong>Benchmarks parciales</strong></div><label class="compact-field" id="partialHeaderWrap" hidden>Fila de encabezados<select id="partialHeaderRow" data-header-kind="partial"></select></label><label class="compact-field">Columna de fecha<select id="partialDate"></select></label><div class="date-format-warning" id="partialDateWarning" role="status" hidden></div><div class="series-list" id="partialSeriesList"></div></div>
          </div>
        </div>
      </section>

      <section class="options-card">
        <div class="section-head"><div><span class="step-pill">03</span><h2>Parámetros de análisis</h2></div><button class="text-button" id="resetButton" type="button">Restablecer</button></div>
        <div class="config-grid options-grid">
          <label class="field"><span>Transformaci&oacute;n</span><select id="transform"><option value="logdiff" selected>Primera diferencia logar&iacute;tmica &middot; m&eacute;todo del notebook</option><option value="none">Sin transformaci&oacute;n adicional</option><option value="diff">Primera diferencia</option></select></label>
          <label class="field"><span>Rezagos y adelantos</span><select id="lags"><option value="3">−3 a +3 periodos</option><option value="6" selected>−6 a +6 periodos</option><option value="12">−12 a +12 periodos</option></select></label>
          <label class="field"><span>R&eacute;plicas bootstrap</span><select id="replicates"><option value="500">500 &middot; r&aacute;pido</option><option value="1000">1.000 &middot; est&aacute;ndar</option><option value="5000" selected>5.000 &middot; notebook</option></select></label>
        </div>
        <div class="method-note"><span class="info-dot">i</span><span>Se calcula Spearman con bootstrap por bloques, selecci&oacute;n de rezago y umbral calibrado con ruido blanco. Como en el notebook, se requieren al menos 2 observaciones coincidentes; revisa la transformaci&oacute;n antes de ejecutar.</span></div>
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
  {::nomarkdown}
  <script id="analysisWorkerSource" type="text/plain">"use strict";

// ES: Motor estadístico independiente de la interfaz.
// EN: Statistical engine isolated from the user interface.

const EPS = 1e-12;
const NOTEBOOK_BASE_DATE = "2019-12-01";

// ES: Generador determinista para que una ejecución pueda reproducirse.
// EN: Deterministic random generator so a run can be reproduced.
function makeRandom(seed) {
  let state = seed >>> 0;
  return () => {
    state += 0x6D2B79F5;
    let t = state;
    t = Math.imul(t ^ (t >>> 15), t | 1);
    t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}

function normalRandom(random) {
  const u = Math.max(EPS, random()), v = Math.max(EPS, random());
  return Math.sqrt(-2 * Math.log(u)) * Math.cos(2 * Math.PI * v);
}

// ES: Rangos medios para observaciones empatadas (correlación de Spearman).
// EN: Average ranks for tied observations (Spearman correlation).
function rank(values) {
  const order = values.map((value, index) => ({ value, index })).sort((a, b) => a.value - b.value || a.index - b.index);
  const ranks = new Array(values.length);
  for (let i = 0; i < order.length;) {
    let end = i + 1;
    while (end < order.length && order[end].value === order[i].value) end += 1;
    const average = (i + 1 + end) / 2;
    for (let j = i; j < end; j += 1) ranks[order[j].index] = average;
    i = end;
  }
  return ranks;
}

function pearson(x, y) {
  const n = Math.min(x.length, y.length);
  if (n < 2) return Number.NaN;
  let mx = 0, my = 0;
  for (let i = 0; i < n; i += 1) { mx += x[i]; my += y[i]; }
  mx /= n; my /= n;
  let cov = 0, vx = 0, vy = 0;
  for (let i = 0; i < n; i += 1) {
    const dx = x[i] - mx, dy = y[i] - my;
    cov += dx * dy; vx += dx * dx; vy += dy * dy;
  }
  return vx <= EPS || vy <= EPS ? Number.NaN : cov / Math.sqrt(vx * vy);
}

function spearman(x, y) {
  return pearson(rank(x), rank(y));
}

function transform(series, mode) {
  const clean = series.values.filter((row) => row && row.date && Number.isFinite(row.value)).slice().sort((a, b) => a.date.localeCompare(b.date));
  if (mode === "none") return clean;
  const out = [];
  for (let i = 1; i < clean.length; i += 1) {
    const previous = clean[i - 1].value, current = clean[i].value;
    if (mode === "logdiff") {
      if (previous > 0 && current > 0) out.push({ date: clean[i].date, value: Math.log(current) - Math.log(previous) });
    } else out.push({ date: clean[i].date, value: current - previous });
  }
  return out;
}

// ES: Normaliza el trimestre al primer dia de su mes natural de cierre.
// EN: Normalize quarters to the first day of their natural closing month.
function normalizeQuarterlySeries(series) {
  const values = [];
  for (const row of series.values || []) {
    let date = String(row.date || "").trim();
    let match = date.match(/^(\d{4})\s*[- ]?Q([1-4])$/i) || date.match(/^(\d{4})T([1-4])$/i);
    if (match) {
      const month = Number(match[2]) * 3;
      date = `${match[1]}-${String(month).padStart(2, "0")}-01`;
    } else {
      match = date.match(/^(\d{4})-(\d{2})(?:-\d{2})?$/);
      if (match) {
        const month = Number(match[2]);
        if (month < 1 || month > 12) continue;
        const quarterMonth = Math.ceil(month / 3) * 3;
        date = `${match[1]}-${String(quarterMonth).padStart(2, "0")}-01`;
      }
    }
    if (date && Number.isFinite(row.value)) values.push({ date, value: row.value });
  }
  const byQuarter = new Map();
  for (const row of values) byQuarter.set(row.date.slice(0, 7), row);
  return { name: series.name, values: [...byQuarter.values()].sort((a, b) => a.date.localeCompare(b.date)) };
}

// ES: Agrega a trimestres naturales en el primer dia de marzo, junio, septiembre y diciembre.
// EN: Aggregate to natural quarters at the first day of March, June, September, and December.
function murasawaQuarterly(series) {
  const byMonth = new Map();
  for (const row of series.values || []) {
    const match = String(row.date).match(/^(\d{4})-(\d{2})/);
    if (match) byMonth.set(`${match[1]}-${match[2]}`, row.value);
  }
  const keys = [...byMonth.keys()].sort();
  const monthIndex = (key) => { const [y, m] = key.split("-").map(Number); return y * 12 + m - 1; };
  const keyAt = (index) => `${Math.floor(index / 12)}-${String(index % 12 + 1).padStart(2, "0")}`;
  const output = [];
  for (const key of keys) {
    const [year, month] = key.split("-").map(Number);
    if (month % 3 !== 0) continue;
    const t = monthIndex(key);
    const months = [0, 1, 2, 3, 4].map((back) => byMonth.get(keyAt(t - back)));
    if (months.some((value) => !Number.isFinite(value))) continue;
    const value = (1 / 3) * months[0] + (2 / 3) * months[1] + months[2] + (2 / 3) * months[3] + (1 / 3) * months[4];
    output.push({ date: `${year}-${String(month).padStart(2, "0")}-01`, value });
  }
  return { name: series.name, values: output };
}

// ES: Descomposición aditiva mensual: media móvil trailing de 12 meses y estacionalidad media por mes.
// EN: Additive monthly decomposition: trailing 12-month moving average and mean seasonal effect by month.
function deseasonalizeMonthly(series) {
  const rows = (series.values || []).slice().sort((a, b) => a.date.localeCompare(b.date));
  if (rows.length < 24) return series;
  const trend = new Array(rows.length).fill(null);
  for (let i = 11; i < rows.length; i += 1) {
    let sum = 0;
    for (let j = i - 11; j <= i; j += 1) sum += rows[j].value;
    trend[i] = sum / 12;
  }
  const extrapolate = (start, end, target) => {
    let sx = 0, sy = 0, sxx = 0, sxy = 0, n = 0;
    for (let i = start; i <= end; i += 1) if (Number.isFinite(trend[i])) { sx += i; sy += trend[i]; sxx += i * i; sxy += i * trend[i]; n += 1; }
    const denom = n * sxx - sx * sx;
    const slope = denom ? (n * sxy - sx * sy) / denom : 0;
    const intercept = n ? (sy - slope * sx) / n : 0;
    for (let i = target.start; i <= target.end; i += 1) trend[i] = intercept + slope * i;
  };
  // The one-sided 12-month filter has missing trend values only at the start.
  // ES: statsmodels usa los 12 primeros valores de tendencia disponibles: indices 11..22.
  // EN: statsmodels fits the first 12 available trend values: positions 11..22.
  extrapolate(11, Math.min(22, rows.length - 1), { start: 0, end: 10 });
  const sums = new Array(12).fill(0), counts = new Array(12).fill(0);
  // ES: statsmodels seasonal_decompose agrupa por posici?n (i % period), no por mes calendario.
  // EN: statsmodels seasonal_decompose groups by position (i % period), not calendar month.
  rows.forEach((row, i) => { const season = i % 12; sums[season] += row.value - trend[i]; counts[season] += 1; });
  const seasonal = sums.map((sum, i) => counts[i] ? sum / counts[i] : 0);
  const center = seasonal.reduce((a, b) => a + b, 0) / 12;
  for (let i = 0; i < 12; i += 1) seasonal[i] -= center;
  return { name: series.name, values: rows.map((row, i) => ({ date: row.date, value: row.value - seasonal[i % 12] })) };
}

function intersect(xSeries, ySeries) {
  const yByDate = new Map(ySeries.map((r) => [r.date, r.value]));
  const x = [], y = [], dates = [];
  for (const row of xSeries) {
    if (yByDate.has(row.date)) {
      x.push(row.value); y.push(yByDate.get(row.date)); dates.push(row.date);
    }
  }
  return { x, y, dates };
}

function pairsAtLag(pair, lag) {
  const x = [], y = [];
  for (let i = 0; i < pair.x.length; i += 1) {
    // Match pandas Series.shift(lag): positive lags move the candidate series backwards.
    const j = i - lag;
    if (j >= 0 && j < pair.y.length) { x.push(pair.x[i]); y.push(pair.y[j]); }
  }
  return { x, y };
}

function bestCorrelation(pair, lagMax) {
  let best = { r: null, lag: 0, n: 0, x: [], y: [] };
  for (let lag = -lagMax; lag <= lagMax; lag += 1) {
    const current = pairsAtLag(pair, lag);
    if (current.x.length < 3) continue;
    const r = spearman(current.x, current.y);
    if (best.r === null || Math.abs(r) > Math.abs(best.r)) best = { ...current, r, lag, n: current.x.length };
  }
  return best;
}

// ES: Remuestrea bloques circulares de pares para conservar dependencia temporal.
// EN: Resamples circular paired blocks to preserve temporal dependence.
function bootstrapSample(pair, blockSize, random) {
  const n = pair.x.length, x = [], y = [];
  while (x.length < n) {
    const start = Math.floor(random() * n);
    for (let j = 0; j < blockSize && x.length < n; j += 1) {
      const index = (start + j) % n;
      x.push(pair.x[index]); y.push(pair.y[index]);
    }
  }
  return { x, y };
}

function quantile(values, q) {
  if (!values.length) return 1;
  const sorted = values.slice().sort((a, b) => a - b);
  const at = (sorted.length - 1) * q, lo = Math.floor(at), hi = Math.ceil(at);
  return sorted[lo] + (sorted[hi] - sorted[lo]) * (at - lo);
}

function probabilityAbove(pair, lag, threshold, replicates, blockSize, random) {
  const selected = pairsAtLag(pair, lag);
  if (selected.x.length < 3) return { p: null, n: selected.x.length };
  let above = 0;
  for (let b = 0; b < replicates; b += 1) {
    const sample = bootstrapSample(selected, blockSize, random);
    if (spearman(sample.x, sample.y) > threshold) above += 1;
  }
  return { p: (above + 1) / (replicates + 1), n: selected.x.length };
}

function noiseUpperThreshold(target, lagMax, replicates, random) {
  const values = [];
  for (let b = 0; b < replicates; b += 1) {
    const noise = target.map(() => normalRandom(random));
    const pair = { x: target, y: noise };
    let best = 0;
    for (let lag = -lagMax; lag <= lagMax; lag += 1) {
      const selected = pairsAtLag(pair, lag);
      if (selected.x.length >= 3) best = Math.max(best, Math.abs(spearman(selected.x, selected.y)));
    }
    values.push(best);
  }
  return quantile(values, 0.95);
}

function blockLength(n) { return Math.max(1, Math.round(Math.cbrt(n))); }

// ES: Aproxima el criterio ACF/PACF del notebook (alpha=0,005; máximo 24 rezagos).
// EN: Approximate the notebook's ACF/PACF rule (alpha=0.005; maximum 24 lags).
function directDependence(values) {
  const n = values.length;
  if (n < 4) return 1;
  const maxLag = Math.min(24, n - 1);
  const mean = values.reduce((a, b) => a + b, 0) / n;
  const centered = values.map((v) => v - mean);
  const variance = centered.reduce((a, b) => a + b * b, 0) / n;
  if (variance <= EPS) return 1;
  const acf = [1];
  for (let lag = 1; lag <= maxLag; lag += 1) {
    let covariance = 0;
    for (let i = lag; i < n; i += 1) covariance += centered[i] * centered[i - lag];
    acf.push(covariance / n / variance);
  }
  // Statsmodels' ACF/PACF confidence bands are asymptotic; z=2.807 for alpha=.005.
  const z = 2.807, acfSig = [], pacfSig = [];
  let bartlett = 1;
  for (let lag = 1; lag <= maxLag; lag += 1) {
    if (lag > 1) bartlett += 2 * acf[lag - 1] ** 2;
    if (Math.abs(acf[lag]) > z * Math.sqrt(bartlett / n)) acfSig.push(lag);
    // Durbin-Levinson PACF recursion, equivalent in purpose to Yule-Walker PACF.
    let phi = [], error = 1;
    for (let order = 1; order <= lag; order += 1) {
      let numerator = acf[order];
      for (let j = 1; j < order; j += 1) numerator -= phi[j - 1] * acf[order - j];
      const reflection = Math.max(-0.999999, Math.min(0.999999, numerator / Math.max(EPS, error)));
      const next = new Array(order);
      for (let j = 1; j < order; j += 1) next[j - 1] = phi[j - 1] - reflection * phi[order - j - 1];
      next[order - 1] = reflection; phi = next; error *= 1 - reflection * reflection;
    }
    if (Math.abs(phi[lag - 1]) > z / Math.sqrt(n)) pacfSig.push(lag);
  }
  const consecutive = (lags) => {
    if (!lags.includes(1)) return 0;
    let last = 1; while (lags.includes(last + 1)) last += 1;
    return last;
  };
  const direct = [consecutive(acfSig), consecutive(pacfSig)].filter((v) => v > 0);
  return direct.length ? Math.min(...direct) : 1;
}

function tripletBlockLength(x, y, z) {
  return Math.max(1, directDependence(x), directDependence(y), directDependence(z));
}

function nonCircularBlockSample(pair, size, random, sampleSize = pair.x.length) {
  const n = pair.x.length, x = [], y = [], z = [];
  const block = Math.max(1, Math.min(size, n));
  const k = Math.max(1, Math.min(sampleSize, n));
  while (x.length < k) {
    const start = Math.floor(random() * (n - block + 1));
    for (let j = 0; j < block && x.length < k; j += 1) {
      x.push(pair.x[start + j]); y.push(pair.y[start + j]); z.push(pair.z[start + j]);
    }
  }
  return { x, y, z };
}

function percentile(values, p) { return quantile(values.filter(Number.isFinite), p); }

// ES: Bootstrap conjunto target/serie/ruido; p_gt = P(rho_serie > percentil 97,5% del ruido).
// EN: Joint target/series/noise bootstrap; p_gt = P(series rho > noise's 97.5th percentile).
function pairBootstrap(target, variable, noise, lagMax, replicates, random, sampleSize = Infinity) {
  const noiseMap = new Map(noise.map((r) => [r.date, r.value]));
  const variableMap = new Map(variable.map((r) => [r.date, r.value]));
  const targetMap = new Map(target.map((r) => [r.date, r.value]));
  const dates = target.filter((r) => variableMap.has(r.date) && noiseMap.has(r.date)).map((r) => r.date);
  const x = dates.map((d) => targetMap.get(d));
  const y = dates.map((d) => variableMap.get(d));
  const z = dates.map((d) => noiseMap.get(d));
  const pair = { x, y, z };
  let best = null;
  for (let lag = -lagMax; lag <= lagMax; lag += 1) {
    const aligned = { x: [], y: [], z: [] };
    for (let i = 0; i < x.length; i += 1) {
      const j = i - lag;
      if (j >= 0 && j < y.length) { aligned.x.push(x[i]); aligned.y.push(y[j]); aligned.z.push(z[j]); }
    }
    if (aligned.x.length < 3) continue;
    const corr = spearman(aligned.x, aligned.y);
    if (!best || corr > best.corr) best = { ...aligned, corr, lag, n: aligned.x.length };
  }
  if (!best) return { corr: null, lag: null, n: dates.length, pGt: null, lower: null, median: null, upperNoise: null, threshold: null };
  const randomState = makeRandom(42), repsY = [], repsZ = [];
  const block = Math.max(1,
    directDependence(target.map((r) => r.value)),
    directDependence(variable.map((r) => r.value)),
    directDependence(noise.map((r) => r.value)));
  for (let b = 0; b < replicates; b += 1) {
    const sample = nonCircularBlockSample(best, block, randomState, sampleSize);
    repsY.push(spearman(sample.x, sample.y)); repsZ.push(spearman(sample.x, sample.z));
  }
  const lower = percentile(repsY, 0.025), median = percentile(repsY, 0.5), upperNoise = percentile(repsZ, 0.975);
  const pGt = repsY.filter((v) => v > upperNoise).length / Math.max(1, repsY.length);
  return { corr: best.corr, lag: best.lag, n: best.n, pGt, lower, median, upperNoise, threshold: Math.max(lower, upperNoise), repsY };
}

// ES: Devuelve claves neutrales; la interfaz las traduce según el idioma activo.
// EN: Return neutral keys; the interface translates them in the active language.
function statusForScore(score, sufficient, p3, p4) {
  if (!sufficient || !Number.isFinite(score)) return "avoid";
  if (p3 !== undefined || p4 !== undefined) {
    if (!Number.isFinite(p3) || !Number.isFinite(p4)) return "avoid";
    if (p3 >= 0.8 && p4 >= 0.8) return "high";
    if (p3 >= 0.5 && p4 >= 0.5) return "medium";
    if (p3 >= 0.5 || p4 >= 0.5) return "low";
    return "avoid";
  }
  if (score >= 0.8) return "high";
  if (score >= 0.6) return "medium";
  if (score >= 0.5) return "low";
  return "avoid";
}

function normalized(series, mode) {
  return { name: series.name, values: transform(series, mode) };
}

function benchmarkWeights(series, lagMax) {
  // Notebook final-score rule: inverse sum of pairwise monthly benchmark correlations.
  const raw = series.map((item, i) => {
    const left = item.monthly?.values || item.values;
    let redundancy = 0;
    for (let j = 0; j < series.length; j += 1) {
      const right = series[j].monthly?.values || series[j].values;
      const pair = intersect(left, right);
      if (pair.x.length >= 3) redundancy += spearman(pair.x, pair.y);
    }
    return 1 / Math.max(1e-12, redundancy);
  });
  const total = raw.reduce((a, b) => a + b, 0) || 1;
  return raw.map((v) => v / total);
}

// NumPy RandomState-compatible MT19937 stream for the notebook's seeds.
class NumpyRandomState {
  constructor(seed = 42) {
    this.mt = new Uint32Array(624);
    this.mt[0] = seed >>> 0;
    for (let i = 1; i < 624; i += 1) {
      const x = this.mt[i - 1] ^ (this.mt[i - 1] >>> 30);
      this.mt[i] = (Math.imul(1812433253, x) + i) >>> 0;
    }
    this.index = 624;
    this.hasGaussian = false;
    this.gaussian = 0;
  }
  uint32() {
    if (this.index >= 624) {
      for (let i = 0; i < 624; i += 1) {
        const y = (this.mt[i] & 0x80000000) | (this.mt[(i + 1) % 624] & 0x7fffffff);
        this.mt[i] = this.mt[(i + 397) % 624] ^ (y >>> 1) ^ ((y & 1) ? 0x9908b0df : 0);
      }
      this.index = 0;
    }
    let y = this.mt[this.index++];
    y ^= y >>> 11; y ^= (y << 7) & 0x9d2c5680; y ^= (y << 15) & 0xefc60000; y ^= y >>> 18;
    return y >>> 0;
  }
  random() {
    const a = this.uint32() >>> 5, b = this.uint32() >>> 6;
    return (a * 67108864 + b) / 9007199254740992;
  }
  randint(high) {
    if (high <= 1) return 0;
    let mask = high - 1;
    mask |= mask >>> 1; mask |= mask >>> 2; mask |= mask >>> 4; mask |= mask >>> 8; mask |= mask >>> 16;
    let value;
    do { value = this.uint32() & mask; } while (value >= high);
    return value;
  }
  normal() {
    if (this.hasGaussian) { this.hasGaussian = false; return this.gaussian; }
    let x1, x2, radius;
    do {
      x1 = 2 * this.random() - 1; x2 = 2 * this.random() - 1;
      radius = x1 * x1 + x2 * x2;
    } while (radius >= 1 || radius === 0);
    const factor = Math.sqrt(-2 * Math.log(radius) / radius);
    this.gaussian = x1 * factor; this.hasGaussian = true;
    return x2 * factor;
  }
}

function monthOrdinal(date) { return Number(date.slice(0, 4)) * 12 + Number(date.slice(5, 7)) - 1; }
function monthKey(ordinal) { return `${Math.floor(ordinal / 12)}-${String(ordinal % 12 + 1).padStart(2, "0")}`; }
function sortedTimeline(series) {
  return [...new Set(series.timeline?.length ? series.timeline : (series.values || []).map((r) => r.date))].sort();
}
function inferredFrequency(timeline) {
  const dates = [...new Set(timeline || [])].sort();
  if (dates.length < 3) return "unknown";
  const days = dates.map((d) => Date.parse(`${d}T00:00:00Z`) / 86400000);
  if (days.slice(1).every((d, i) => d - days[i] === 1)) return "daily";
  const months = dates.map(monthOrdinal), diffs = months.slice(1).map((m, i) => m - months[i]);
  // Frequency is inferred from the spacing between months; the day within a month may vary.
  if (diffs.every((d) => d === 1)) return "monthly";
  if (diffs.every((d) => d === 3) && dates.every((d) => ["03", "06", "09", "12"].includes(d.slice(5, 7)))) return "quarterly";
  return "irregular";
}
function monthlyTimeline(timeline) {
  const dates = [...new Set(timeline || [])].sort();
  if (!dates.length) return [];
  const first = monthOrdinal(dates[0]), last = monthOrdinal(dates[dates.length - 1]), out = [];
  for (let m = first; m <= last; m += 1) out.push(`${monthKey(m)}-01`);
  return out;
}
function autoMonthlyDaily(series) {
  const timeline = sortedTimeline(series);
  if (inferredFrequency(timeline) !== "daily") return { ...series, timeline };
  // Keep the full history from the first observed date; the notebook has no start-year filter.
  const last = timeline[timeline.length - 1];
  // Match the notebook's last_date < last_period.end_time comparison. Uploaded dates
  // are normalized to midnight, so even a row on the month's calendar end is before
  // pandas' 23:59:59.999999999 end_time and that final month is removed.
  const completeThrough = monthKey(monthOrdinal(last) - 1);
  const values = new Map();
  for (const row of series.values || []) {
    const key = row.date.slice(0, 7);
    if (key <= completeThrough) values.set(key, (values.get(key) || 0) + row.value);
  }
  const months = [...new Set(timeline.map((date) => date.slice(0, 7)))].filter((mth) => mth <= completeThrough);
  return { ...series, values: [...values].sort(([a], [b]) => a.localeCompare(b)).map(([mth, value]) => ({ date: `${mth}-01`, value })), timeline: months.map((mth) => `${mth}-01`), detectedFrequency: "daily->monthly" };
}
function notebookTransform(series, mode, invert = false) {
  const values = (series.values || []).slice().sort((a, b) => a.date.localeCompare(b.date));
  const timeline = series.timeline?.length ? series.timeline : values.map((row) => row.date);
  if (mode === "none") return { ...series, values, timeline };
  // In the notebook, index_df = df / df.loc[base_date] * 100 and then log().
  // The base cancels in log differences, but a missing/non-positive base makes the whole column NaN.
  const baseRow = values.reduce((best, row) => row.date <= NOTEBOOK_BASE_DATE ? row : best, null) || values[0];
  const validLogBase = Number.isFinite(baseRow?.value) && baseRow.value > 0;
  const output = values.length ? [{ date: values[0].date, value: null }] : [];
  for (let i = 1; i < values.length; i += 1) {
    const previous = values[i - 1].value, current = values[i].value;
    let value = null;
    // ES: diff() de pandas deja NaN si falta el dato actual o el de la fila anterior.
    // EN: pandas diff() yields NaN when the current or immediately previous row is missing.
    if (Number.isFinite(previous) && Number.isFinite(current)) {
      if (mode === "logdiff") {
        if (validLogBase && previous > 0 && current > 0) value = (invert ? -1 : 1) * (Math.log(current) - Math.log(previous));
      } else value = (invert ? -1 : 1) * (current - previous);
    }
    output.push({ date: values[i].date, value });
  }
  return { ...series, values: output, timeline };
}
function notebookDeseasonalize(series) {
  const original = (series.values || []).slice().sort((a, b) => a.date.localeCompare(b.date));
  const clean = { name: series.name, values: original.filter((r) => Number.isFinite(r.value)) };
  const timeline = series.timeline?.length ? series.timeline : original.map((row) => row.date);
  if (clean.values.length < 24) throw new Error("seasonal_decomposition_requires_24_observations");
  const deseasonalized = deseasonalizeMonthly(clean);
  const byDate = new Map((deseasonalized.values || []).map((row) => [row.date, row.value]));
  // ES: Reasigna por fecha y restituye las filas NaN que conserva pandas tras dropna() estacional.
  // EN: Re-align by date and restore NaN rows retained by pandas after seasonal_decompose(dropna()).
  return { ...series, values: original.map((row) => ({ date: row.date, value: Number.isFinite(row.value) ? byDate.get(row.date) : null })), timeline };
}
function makeMonthlyNoise(timeline) {
  const dates = [...new Set((timeline || []).map((date) => `${date.slice(0, 7)}-01`))].sort();
  const random = new NumpyRandomState(1234);
  const draws = Array.from({ length: 10000 }, () => random.normal());
  const tail = draws.slice(Math.max(0, draws.length - dates.length));
  return { name: "ruido", timeline: dates, values: dates.map((date, i) => ({ date, value: tail[i] })) };
}
function fullMurasawa(series, timeline) {
  const completeMonths = monthlyTimeline(timeline);
  const monthly = new Map((series.values || []).map((r) => [r.date.slice(0, 7), r.value]));
  const qTimeline = completeMonths.filter((d) => ["03", "06", "09", "12"].includes(d.slice(5, 7)));
  const values = [];
  for (const qDate of qTimeline) {
    const q = monthOrdinal(qDate), months = [0, 1, 2, 3, 4].map((back) => monthly.get(monthKey(q - back)));
    const value = months.every(Number.isFinite) ? months[2] + (2 / 3) * months[3] + (1 / 3) * months[4] + (2 / 3) * months[1] + (1 / 3) * months[0] : null;
    if (Number.isFinite(value)) values.push({ date: qDate, value });
  }
  return { name: series.name, values, timeline: qTimeline };
}
function finiteMap(series) { return new Map((series.values || []).filter((r) => Number.isFinite(r.value)).map((r) => [r.date, r.value])); }
function finiteCount(series, timeline) { const map = finiteMap(series); return timeline.filter((date) => map.has(date)).length; }
function minCount(seriesList, timeline) { return Math.min(...seriesList.map((s) => finiteCount(s, timeline))); }

// Port of the notebook's max consecutive significant ACF/PACF lag at alpha=.005.
function notebookBlockLength(series) {
  const values = (series.values || []).map((r) => r.value).filter(Number.isFinite);
  const n = values.length;
  if (n < 3) return 1;
  const maxLag = Math.min(24, n - 1), mean = values.reduce((a, b) => a + b, 0) / n;
  const centered = values.map((v) => v - mean), variance = centered.reduce((a, b) => a + b * b, 0) / n;
  if (variance <= EPS) return 1;
  const acf = [1];
  for (let lag = 1; lag <= maxLag; lag += 1) {
    let covariance = 0;
    for (let i = lag; i < n; i += 1) covariance += centered[i] * centered[i - lag];
    acf.push(covariance / n / variance);
  }
  const z = 2.807, acfSignificant = [];
  let bartlett = 1;
  for (let lag = 1; lag <= maxLag; lag += 1) {
    if (lag > 1) bartlett += 2 * acf[lag - 1] ** 2;
    if (Math.abs(acf[lag]) > z * Math.sqrt(bartlett / n)) acfSignificant.push(lag);
  }
  let pacfSignificant = [];
  // statsmodels pacf(method='ywm') rejects nlags > n/2; notebook catches the error and returns [].
  if (maxLag <= Math.floor(n / 2)) {
    const gamma = acf.map((v) => v * variance), phi = [], pacf = [1]; let error = gamma[0];
    for (let order = 1; order <= maxLag; order += 1) {
      let numerator = gamma[order];
      for (let j = 1; j < order; j += 1) numerator -= phi[j - 1] * gamma[order - j];
      const reflection = numerator / Math.max(EPS, error), next = new Array(order);
      for (let j = 1; j < order; j += 1) next[j - 1] = phi[j - 1] - reflection * phi[order - j - 1];
      next[order - 1] = reflection; phi.splice(0, phi.length, ...next); error *= 1 - reflection * reflection; pacf.push(reflection);
      if (Math.abs(reflection) > z / Math.sqrt(n)) pacfSignificant.push(order);
    }
  }
  const consecutive = (lags) => {
    if (!lags.includes(1)) return 0;
    let last = 1; while (lags.includes(last + 1)) last += 1;
    return last;
  };
  const a = consecutive(acfSignificant), p = consecutive(pacfSignificant);
  return Math.max(1, a > 0 && p > 0 ? Math.min(a, p) : Math.max(a, p));
}
function buildLagRows(baseDates, target, variable, noise, lag) {
  const xMap = finiteMap(target), yMap = finiteMap(variable), zMap = finiteMap(noise), x = [], y = [], z = [];
  for (let i = 0; i < baseDates.length; i += 1) {
    const shifted = i - lag;
    if (shifted < 0 || shifted >= baseDates.length) continue;
    const xv = xMap.get(baseDates[i]), yv = yMap.get(baseDates[shifted]), zv = zMap.get(baseDates[shifted]);
    if (Number.isFinite(xv) && Number.isFinite(yv) && Number.isFinite(zv)) { x.push(xv); y.push(yv); z.push(zv); }
  }
  return { x, y, z };
}
function sampleBlock(rows, blockLength, k, rng) {
  const n = rows.x.length, block = Math.max(1, Math.min(blockLength, n)), starts = n - block + 1;
  const x = [], y = [], z = [];
  while (x.length < k) {
    const start = rng.randint(starts);
    for (let j = 0; j < block && x.length < k; j += 1) { x.push(rows.x[start + j]); y.push(rows.y[start + j]); z.push(rows.z[start + j]); }
  }
  return { x, y, z };
}
function sampleStd(values) {
  if (values.length < 2) return null;
  const mean = values.reduce((sum, value) => sum + value, 0) / values.length;
  return Math.sqrt(values.reduce((sum, value) => sum + (value - mean) ** 2, 0) / (values.length - 1));
}
function notebookPairBootstrap(baseDates, target, variable, noise, options, rng, sampleSize, threshold = null, blockContext = "all_series") {
  const lags = [];
  for (let lag = -options.lagMax; lag <= options.lagMax; lag += 1) {
    const rows = buildLagRows(baseDates, target, variable, noise, lag), n = rows.x.length;
    const corr = n >= 2 ? spearman(rows.x, rows.y) : null;
    if (!Number.isFinite(corr)) { lags.push({ lag, corr: null, n, lower: null, median: null, upper: null, upperNoise: null, score: null, pGt: null, thrProb: null }); continue; }
    const k = Math.max(1, Math.min(Number.isFinite(sampleSize) ? sampleSize : n, n));
    // ES: En dlog_df_desest solo la Big Data tiene fila ACF/PACF; benchmark y ruido usan el default=1 del notebook.
    // EN: In dlog_df_desest only Big Data has an ACF/PACF row; benchmark and noise use the notebook's default=1.
    const block = blockContext === "dlog_df_desest"
      ? Math.max(notebookBlockLength(variable), 1)
      : Math.max(notebookBlockLength(target), notebookBlockLength(variable), notebookBlockLength(noise), 1);
    const repsY = [], repsNoise = [];
    for (let b = 0; b < options.replicates; b += 1) {
      const sample = sampleBlock(rows, block, k, rng);
      repsY.push(spearman(sample.x, sample.y)); repsNoise.push(spearman(sample.x, sample.z));
    }
    const lower = percentile(repsY, 0.025), median = percentile(repsY, 0.5), upper = percentile(repsY, 0.975), upperNoise = percentile(repsNoise, 0.975);
    const sd = sampleStd(repsY.filter(Number.isFinite));
    lags.push({ lag, corr, n, lower, median, upper, upperNoise, score: sd ? median / sd : null,
      pGt: repsY.filter((value) => value > upperNoise).length / Math.max(1, repsY.length),
      thrProb: Number.isFinite(threshold) ? repsY.filter((value) => value > threshold).length / Math.max(1, repsY.length) : null });
  }
  const valid = lags.filter((row) => Number.isFinite(row.corr));
  if (!valid.length) return { lag: null, corr: null, n: 0, lower: null, median: null, upperNoise: null, threshold: null, pGt: null, thrProb: null, byLag: lags };
  // pandas Series.idxmax selects the largest signed correlation, retaining the first lag on ties.
  const best = valid.reduce((winner, row) => row.corr > winner.corr ? row : winner, valid[0]);
  return { ...best, threshold: Math.max(best.lower, best.upperNoise), byLag: lags };
}
function alignedPanelTimeline(seriesList, fallback = []) {
  return [...new Set(seriesList.flatMap((s) => sortedTimeline(s)))].sort().length
    ? [...new Set(seriesList.flatMap((s) => sortedTimeline(s)))].sort() : fallback;
}
function maxValid(values) { return Math.max(0, ...values.filter(Number.isFinite)); }

async function benchmarked(payload) {
  const { options } = payload;
  const bdInput = payload.bd.map(autoMonthlyDaily);
  const mode = options.transform || "logdiff";
  const indicators = bdInput.map((s) => notebookDeseasonalize(notebookTransform(s, mode)));
  // Notebook cell 58: sample_size = dlog_df_desest.notna().sum().min().
  const notebookSampleSize = minCount(indicators, alignedPanelTimeline(indicators));
  const partialTimeline = alignedPanelTimeline(payload.benchmarks);
  const monthlyNoise = makeMonthlyNoise(partialTimeline);
  // ES: Colab invierte Paro tras calcular diferencias y al hacerlo lo mueve al final de las columnas.
  // EN: Colab inverts unemployment after differencing and appends that column at the end.
  const regularPartialInputs = payload.benchmarks.filter((s) => s.name.trim().toLowerCase() !== "paro registrado");
  const invertedPartialInputs = payload.benchmarks.filter((s) => s.name.trim().toLowerCase() === "paro registrado");
  const partialMonthly = [...regularPartialInputs, ...invertedPartialInputs].map((s) => {
    const invert = s.name.trim().toLowerCase() === "paro registrado";
    const transformed = notebookTransform(s, mode, invert);
    return invert ? { ...transformed, name: `${s.name}(-)` } : transformed;
  });
  const finalTarget = notebookTransform(payload.target, mode);
  // ES: La frecuencia observada del benchmark final decide la frecuencia de la etapa 1.
  // EN: The observed final-benchmark frequency determines stage-one frequency.
  const detectedFinalFrequency = inferredFrequency(sortedTimeline(payload.target));
  const finalFrequency = detectedFinalFrequency === "quarterly" ? "quarterly"
    : detectedFinalFrequency === "unknown" ? options.finalFrequency : "monthly";
  const useQuarterlyStage = finalFrequency === "quarterly";
  const detectedBdFrequency = inferredFrequency(alignedPanelTimeline(bdInput));
  const detectedPartialFrequency = inferredFrequency(partialTimeline);
  if (!useQuarterlyStage && [detectedBdFrequency, detectedPartialFrequency].includes("quarterly")) {
    throw new Error("monthly_comparison_requires_monthly_inputs");
  }
  // ES: Mariano-Murasawa y la alineacion a trimestre solo se ejecutan si el benchmark final es trimestral.
  // EN: Mariano-Murasawa and quarterly alignment run only when the final benchmark is quarterly.
  const useMurasawa = useQuarterlyStage && detectedPartialFrequency === "monthly";
  const stageOneBenchmarks = useQuarterlyStage
    ? (useMurasawa ? partialMonthly.map((s) => fullMurasawa(s, partialTimeline)) : partialMonthly.map(normalizeQuarterlySeries))
    : partialMonthly;
  const stageOneNoise = useQuarterlyStage
    ? (useMurasawa ? fullMurasawa(monthlyNoise, partialTimeline) : normalizeQuarterlySeries(monthlyNoise))
    : monthlyNoise;
  const finalSeries = useQuarterlyStage ? normalizeQuarterlySeries(finalTarget) : finalTarget;
  const stageOneDates = alignedPanelTimeline(stageOneBenchmarks, stageOneNoise.timeline || []);
  // Notebook cell 50: sample_size is the minimum non-null count in the quarterly benchmark panel.
  const stageOneSampleSize = minCount([finalSeries, stageOneNoise, ...stageOneBenchmarks], stageOneDates);
  // One notebook compute call reuses its seeded RNG across benchmark columns and lags.
  const stageOneRandom = new NumpyRandomState(options.seed ?? 42);
  const firstStage = [];
  for (let i = 0; i < stageOneBenchmarks.length; i += 1) {
    const benchmark = stageOneBenchmarks[i];
    const stats = notebookPairBootstrap(stageOneDates, finalSeries, benchmark, stageOneNoise, options, stageOneRandom, stageOneSampleSize);
    firstStage.push({ benchmark, stats });
    postMessage({ type: "progress", done: i + 1, total: stageOneBenchmarks.length, messageKey: "progress_benchmark", seriesName: benchmark.name });
    await new Promise((resolve) => setTimeout(resolve, 0));
  }
  // Notebook p_gt filter: variables below .60 are removed from the analysis copy.
  const retained = firstStage.filter((item) => Number.isFinite(item.stats.pGt) && item.stats.pGt >= 0.6);
  const removedBenchmarks = firstStage.filter((item) => !retained.includes(item)).map((item) => ({ name: item.benchmark.name, pGt: item.stats.pGt }));
  if (!retained.length) throw new Error("no_valid_benchmark");
  if (retained.length < 2) throw new Error("insufficient_peer_benchmarks");
  if (removedBenchmarks.length) {
    // Notebook reruns stage one on an analysis-only copy after identifying p_gt < .60.
    const rerunRandom = new NumpyRandomState(options.seed ?? 42), rerun = [];
    for (let i = 0; i < retained.length; i += 1) {
      const benchmark = retained[i].benchmark;
      const stats = notebookPairBootstrap(stageOneDates, finalSeries, benchmark, stageOneNoise, options, rerunRandom, stageOneSampleSize);
      rerun.push({ benchmark, stats });
      postMessage({ type: "progress", done: i + 1, total: retained.length, messageKey: "progress_benchmark", seriesName: benchmark.name });
      await new Promise((resolve) => setTimeout(resolve, 0));
    }
    retained.splice(0, retained.length, ...rerun);
  }

  // Notebook benchmark-peer analysis: lagged correlation matrix and weakest-peer thresholds.
  const monthlyDates = partialTimeline;
  const monthlyN = notebookSampleSize;
  const retainedNames = new Set(retained.map((item) => item.benchmark.name));
  const partialMonthlyAnalysis = partialMonthly.filter((series) => retainedNames.has(series.name));
  const correlationMatrix = new Map(), thresholds = new Map();
  for (let targetIndex = 0; targetIndex < partialMonthlyAnalysis.length; targetIndex += 1) {
    const target = partialMonthlyAnalysis[targetIndex];
    const rng = new NumpyRandomState(options.seed ?? 42), peers = partialMonthlyAnalysis.filter((s) => s.name !== target.name), summaries = [];
    for (const peer of peers) {
      const stats = notebookPairBootstrap(monthlyDates, target, peer, monthlyNoise, options, rng, monthlyN);
      summaries.push({ peer, stats });
      if (!correlationMatrix.has(peer.name)) correlationMatrix.set(peer.name, new Map());
      if (Number.isFinite(stats.corr)) correlationMatrix.get(peer.name).set(target.name, stats.corr);
    }
    const weakest = summaries.filter((item) => Number.isFinite(item.stats.median)).sort((a, b) => a.stats.median - b.stats.median)[0];
    if (weakest) thresholds.set(target.name, Math.max(weakest.stats.lower, weakest.stats.upperNoise));
    postMessage({ type: "progress", done: targetIndex + 1, total: partialMonthlyAnalysis.length, messageKey: "progress_benchmark", seriesName: target.name });
    await new Promise((resolve) => setTimeout(resolve, 0));
  }
  const monthlyByName = new Map(partialMonthly.map((series) => [series.name, series]));
  const rawWeights = retained.map(({ benchmark }) => {
    const row = correlationMatrix.get(benchmark.name);
    const redundancy = row ? [...row].filter(([name]) => retainedNames.has(name)).reduce((sum, [, value]) => sum + value, 0) : 0;
    return { name: benchmark.name, value: redundancy === 0 ? null : 1 / redundancy };
  });
  const weightTotal = rawWeights.reduce((sum, item) => sum + (Number.isFinite(item.value) ? item.value : 0), 0);
  const weights = new Map(rawWeights.map((item) => [item.name, Number.isFinite(item.value) && weightTotal !== 0 ? item.value / weightTotal : null]));

  const bdTimeline = alignedPanelTimeline(indicators);
  const bdN = notebookSampleSize;
  const piecesByIndicator = new Map(indicators.map((series) => [series.name, []]));
  // Match cell 58: each partial benchmark gets one seeded stream reused across all Big Data indicators.
  for (let retainedIndex = 0; retainedIndex < retained.length; retainedIndex += 1) {
    const { benchmark, stats: stageOne } = retained[retainedIndex];
    const threshold = thresholds.get(benchmark.name), rng = new NumpyRandomState(options.seed ?? 42);
    const monthlyTarget = monthlyByName.get(benchmark.name);
    for (const indicator of indicators) {
      const stageTwo = notebookPairBootstrap(bdTimeline, monthlyTarget, indicator, monthlyNoise, options, rng, bdN, threshold, "dlog_df_desest");
      piecesByIndicator.get(indicator.name).push({ name: benchmark.name, p1: stageOne.pGt, p2: stageTwo.thrProb, weight: weights.get(benchmark.name), n: stageTwo.n, lag: stageTwo.lag });
    }
    postMessage({ type: "progress", done: retainedIndex + 1, total: retained.length, messageKey: "progress_indicator", seriesName: benchmark.name });
    await new Promise((resolve) => setTimeout(resolve, 0));
  }
  const results = [];
  for (let i = 0; i < indicators.length; i += 1) {
    const indicator = indicators[i], pieces = piecesByIndicator.get(indicator.name) || [];
    const allValid = pieces.length === retained.length && pieces.every((p) => Number.isFinite(p.p1) && Number.isFinite(p.p2) && Number.isFinite(p.weight));
    const weight = allValid ? pieces.reduce((sum, p) => sum + p.weight, 0) : 0;
    // Notebook cell 65: result = (w * p_bench) @ p_indic; weight each paired p1*p2 product.
    const scoreFinal = allValid ? pieces.reduce((sum, p) => sum + p.weight * p.p1 * p.p2, 0) : null;
    const p1 = allValid ? pieces.reduce((sum, p) => sum + p.weight * p.p1, 0) : null;
    const p2 = allValid ? pieces.reduce((sum, p) => sum + p.weight * p.p2, 0) : null;
    const n = pieces.length ? Math.min(...pieces.map((p) => p.n)) : 0;
    const sufficient = allValid && n >= 2;
    const status = statusForScore(sufficient ? scoreFinal : null, sufficient);
    const lag = pieces.length ? pieces[0].lag : null;
    results.push({ name: indicator.name, p1, p2, weight, scoreFinal: sufficient ? scoreFinal : null, n, lag, status,
      reasonKey: sufficient ? "" : "reason_benchmark_sample",
      details: pieces });
    postMessage({ type: "progress", done: i + 1, total: indicators.length, messageKey: "progress_indicator", seriesName: indicator.name });
    await new Promise((resolve) => setTimeout(resolve, 0));
  }
  return { results, removedBenchmarks };
}

async function coherence(payload) {
  const { options } = payload, random = makeRandom(options.seed);
  const parent = normalized(autoMonthlyDaily(payload.parent), options.transform);
  const candidates = payload.candidates.map((s) => normalized(autoMonthlyDaily(s), options.transform));
  const parentPairTarget = parent.values.map((r) => r.value);
  const threshold = noiseUpperThreshold(parentPairTarget, options.lagMax, options.replicates, random);
  const results = [];
  for (let i = 0; i < candidates.length; i += 1) {
    const candidate = candidates[i];
    const parentPair = intersect(candidate.values, parent.values);
    const parentBest = bestCorrelation(parentPair, options.lagMax);
    let p3 = null, p4 = null, n = parentBest.n;
    if (parentBest.n >= 2) p3 = probabilityAbove(parentPair, parentBest.lag, threshold, options.replicates, blockLength(parentBest.n), random).p;
    const peers = candidates.filter((_, j) => j !== i);
    const peerMaps = peers.map((peer) => new Map(peer.values.map((r) => [r.date, r.value])));
    if (peerMaps.length) {
      const peerAverage = [];
      for (const row of candidate.values) {
        const values = peerMaps.map((m) => m.get(row.date)).filter(Number.isFinite);
        if (values.length) peerAverage.push({ date: row.date, value: values.reduce((a, b) => a + b, 0) / values.length });
      }
      const peerPair = intersect(candidate.values, peerAverage);
      const peerBest = bestCorrelation(peerPair, options.lagMax);
      n = Math.min(n || Infinity, peerBest.n);
      if (peerBest.n >= 2) p4 = probabilityAbove(peerPair, peerBest.lag, threshold, options.replicates, blockLength(peerBest.n), random).p;
    }
    const sufficient = Number.isFinite(p3) && Number.isFinite(p4) && n >= 2;
    const scoreFinal = sufficient ? Math.min(p3, p4) : null;
    const status = statusForScore(scoreFinal, sufficient, p3, p4);
    const reasonKey = sufficient ? "" : !peers.length ? "reason_peer_count" : "reason_coherence_sample";
    results.push({ name: candidate.name, p3, p4, scoreFinal, n: Number.isFinite(n) ? n : 0, lag: parentBest.lag, status, reasonKey });
    postMessage({ type: "progress", done: i + 1, total: candidates.length, messageKey: "progress_coherence", seriesName: candidate.name });
    await new Promise((resolve) => setTimeout(resolve, 0));
  }
  return results;
}

self.onmessage = async ({ data }) => {
  try {
    const output = data.mode === "coherence" ? { results: await coherence(data), removedBenchmarks: [] } : await benchmarked(data);
    postMessage({ type: "done", results: output.results, removedBenchmarks: output.removedBenchmarks });
  } catch (error) {
    const messageKey = error?.message === "seasonal_decomposition_requires_24_observations" ? "error_seasonal_sample" : error?.message === "no_valid_benchmark" ? "error_no_benchmark" : error?.message === "insufficient_peer_benchmarks" ? "error_insufficient_peers" : error?.message === "monthly_comparison_requires_monthly_inputs" ? "error_monthly_inputs_required" : "error_analysis";
    postMessage({ type: "error", messageKey });
  }
};</script>
  <script>
(() => {
  "use strict";
  const $ = (selector) => document.querySelector(selector);
  const state = { bd: null, final: null, partial: null, worker: null, workerUrl: null, results: [], lastMode: "" };
  const fileInputs = [["bdFile", "bd"], ["finalFile", "final"], ["partialFile", "partial"]];
  let toastTimer;

  // ES: Guarda las traducciones y el idioma activo de la interfaz.
  // EN: Stores interface translations and the active language.
  const EN={
    "Navegaci\u00f3n principal":"Main navigation","Configuraci\u00f3n":"Setup","Datos y benchmarks":"Data and benchmarks","Resultados":"Results","Metodolog\u00eda":"Methodology",
    "Datos en tu navegador":"Your data stays in your browser","Los CSV se procesan localmente y no se env\u00edan a un servidor.":"CSV files are processed locally and are not sent to a server.",
    "Validaci\u00f3n de indicadores":"Indicator validation","Eval\u00faa si las series Big Data aportan una se\u00f1al robusta para el an\u00e1lisis econ\u00f3mico.":"Assess whether Big Data series provide a robust signal for economic analysis.",
    "Define el \u00e1mbito de validaci\u00f3n":"Define the validation scope","Configura una ejecuci\u00f3n":"Configure a run","Pa\u00eds":"Country","Escribe un pa\u00eds":"Enter a country",
    "Desagregaci\u00f3n":"Breakdown","Nacional agregado":"National aggregate","CCAA / regi\u00f3n":"Autonomous community / region","Provincia / estado":"Province / state","Nacional por sector":"National by sector","Ciudad":"City","Otra desagregaci\u00f3n":"Other breakdown",
    "Frecuencia":"Frequency","Mensual":"Monthly","Trimestral":"Quarterly","Semanal":"Weekly","Diaria":"Daily","Escenario":"Scenario",
    "Caso 1 \u00b7 Benchmarks nacionales":"Case 1 \u00b7 National benchmarks","Caso 2 \u00b7 Benchmarks desagregados":"Case 2 \u00b7 Disaggregated benchmarks","Caso 3 \u00b7 Sin benchmarks":"Case 3 \u00b7 No benchmarks",
    "Compara benchmarks con una referencia oficial y, despu\u00e9s, valida cada indicador Big Data frente a los benchmarks.":"Compare benchmarks with an official reference, then validate each Big Data indicator against them.",
    "Sin benchmarks: se eval\u00faa la coherencia de cada serie con un agregado padre (p3) y con el promedio de las series pares seleccionadas (p4).":"Without benchmarks: assess each series against a parent aggregate (p3) and the average of selected peer series (p4).",
    "CSV ancho \u00b7 una fecha por fila y una serie por columna":"Wide CSV \u00b7 one date per row and one series per column",
    "Tres bases CSV/XLSX/JSON \u00b7 fecha por fila y serie por columna":"Three CSV/XLSX/JSON datasets \u00b7 one date per row and one series per column",
    "Big Data y benchmarks parciales deben tener la misma frecuencia mensual o trimestral para la segunda etapa.":"Big Data and partial benchmarks must have the same monthly or quarterly frequency for stage two.",
    "Benchmark final":"Final benchmark","Benchmarks parciales":"Partial benchmarks","Referencia oficial \u00b7 normalmente trimestral":"Official reference \u00b7 usually quarterly","Indicadores intermedios \u00b7 normalmente mensuales":"Intermediate indicators \u00b7 usually monthly","Selecciona el benchmark final":"Select the final benchmark","Selecciona benchmarks parciales":"Select partial benchmarks","CSV, Excel (.xlsx) o JSON tabular":"CSV, Excel (.xlsx), or tabular JSON","Frecuencia Big Data":"Big Data frequency","Frecuencia benchmark final (si no se detecta)":"Final benchmark frequency (fallback if not detected)","Frecuencia benchmarks parciales":"Partial benchmarks frequency",
    "Indicadores Big Data":"Big Data indicators","Una columna por c\u00f3digo de serie":"One column per series code","REQUERIDO":"REQUIRED","Selecciona Big Data (CSV, XLSX o JSON)":"Select Big Data (CSV, XLSX, or JSON)","JSON tabular: filas con fecha y columnas de series":"Tabular JSON: rows with a date and series columns","Se aceptan nombres de columnas y c\u00f3digos arbitrarios":"Any column names or codes are accepted","Ning\u00fan archivo seleccionado":"No file selected",
    "Referencia oficial y benchmarks intermedios":"Official reference and intermediate benchmarks","OPCIONAL":"OPTIONAL","Selecciona un CSV de benchmarks":"Select a benchmarks CSV","Incluye la serie de referencia (por ejemplo QNA)":"Include the reference series (for example QNA)",
    "Mapeo de columnas":"Column mapping","Fila de encabezados":"Header row","Elige la fecha y las series; los c\u00f3digos no necesitan seguir una nomenclatura fija.":"Choose date and series columns; codes do not need a fixed naming scheme.",
    "observaciones":"observations","Columna de fecha":"Date column","Agregado padre":"Parent aggregate","Referencia oficial":"Official reference",
    "Par\u00e1metros de an\u00e1lisis":"Analysis parameters","Restablecer":"Reset","Transformaci\u00f3n":"Transformation","Sin transformaci\u00f3n adicional":"No additional transformation","Primera diferencia logar\u00edtmica":"First log difference","Primera diferencia":"First difference","Primera diferencia logar\u00edtmica \u00b7 m\u00e9todo del notebook":"First log difference (notebook method)","500 \u00b7 r\u00e1pido":"500 quick","5.000 \u00b7 notebook":"5,000 notebook",
    "El notebook detecta si Big Data es diaria; en ese caso suma por mes y descarta el mes final incompleto. Despu\u00e9s aplica diferencias logar\u00edtmicas y desestacionaliza. La frecuencia del benchmark final determina la comparativa: Mariano\u2013Murasawa solo se aplica si es trimestral; si es mensual, toda la comparativa permanece mensual.":"The notebook detects daily Big Data, sums it by month, and drops an incomplete final month. It then applies log differences and deseasonalizes the series. The final benchmark determines comparison frequency: Mariano\u2013Murasawa is used only when it is quarterly; if it is monthly, all comparisons remain monthly.",
    "Rezagos y adelantos":"Lags and leads"," periodos":" periods","R\u00e9plicas bootstrap":"Bootstrap replicates","exploratorio":"exploratory","est\u00e1ndar":"standard","preciso":"precise",
    "Se calcula Spearman con bootstrap por bloques, selecci\u00f3n de rezago y umbral calibrado con ruido blanco. Revisa la transformaci\u00f3n antes de ejecutar.":"Spearman correlation uses block bootstrap, lag selection, and a threshold calibrated with white noise. As in the notebook, at least 2 matched observations are required; review the transformation before running.",
    "Los datos no salen de esta sesi\u00f3n del navegador":"Data never leaves this browser session","Ejecutar validaci\u00f3n":"Run validation","RESULTADO DE LA EJECUCI\u00d3N":"RUN RESULTS","Indicadores validados":"Validated indicators","Descargar CSV":"Download CSV",
    "Confianza por indicador":"Confidence by indicator","La recomendaci\u00f3n considera evidencia estad\u00edstica y suficiencia de datos.":"The recommendation reflects statistical evidence and data sufficiency.",
    "Confianza alta":"High confidence","Confianza media":"Medium confidence","Confianza baja":"Low confidence","Media":"Medium","Baja":"Low","No usar":"Do not use",
    "Indicador":"Indicator","Peso":"Weight","Score":"Score","Rezago":"Lag","Datos":"Observations","Recomendaci\u00f3n":"Recommendation","Se\u00f1al por indicador":"Signal by indicator",
    "Probabilidad bootstrap o score final, en escala de 0 a 1.":"Bootstrap probability or final score, on a scale from 0 to 1.",
    "La etiqueta es una recomendaci\u00f3n metodol\u00f3gica, no una garant\u00eda de causalidad ni una aprobaci\u00f3n autom\u00e1tica de publicaci\u00f3n.":"The label is a methodological recommendation, not a guarantee of causality or automatic approval for publication.",
    "C\u00f3mo se interpreta":"How to interpret the results","Benchmarks disponibles":"Benchmarks available","Sin benchmarks":"No benchmarks","Confianza":"Confidence","Integraci\u00f3n de c\u00f3digos desde Drive":"Integrating code from Drive",
    "No se detectaron columnas num\u00e9ricas.":"No numeric columns were detected.","A\u00f1ade benchmarks intermedios adem\u00e1s de la referencia oficial.":"Add intermediate benchmarks as well as the official reference.",
    "El CSV debe tener encabezado y al menos una fila.":"The CSV must have a header and at least one data row.","Hay nombres de columna duplicados en el CSV.":"The CSV contains duplicate column names.","No se pudo leer el CSV.":"Could not read the CSV.",
    "Selecciona al menos una serie Big Data.":"Select at least one Big Data series.",
    "Selecciona un agregado padre y al menos dos series comparables para estimar la coherencia espacial.":"Select a parent aggregate and at least two comparable series to estimate spatial coherence.",
    "Selecciona una referencia oficial y al menos un benchmark intermedio.":"Select an official reference and at least one intermediate benchmark.",
    "Sin especificar":"Unspecified","Progreso":"Progress","Calculando\u2026":"Calculating\u2026","Bootstrap por bloques":"Block bootstrap","Estado":"Status","Indicadores":"Indicators",
    "Benchmarks parciales excluidos por p_gt < 0,60:":"Partial benchmarks excluded by p_gt < 0.60:",
    "Formato no compatible. Selecciona CSV, XLSX o JSON tabular.":"Unsupported format. Select CSV, XLSX, or tabular JSON.",
    "El JSON debe contener filas tabulares con fechas y valores (array de objetos o columnas de igual longitud).":"JSON must contain tabular rows with dates and values (an array of objects or equal-length columns).",
    "Series con datos seleccionadas":"Selected series with data","Se\u00f1al m\u00e1s robusta":"Strongest signal","Utilizables":"Usable","Confianza alta, media o baja":"High, medium, or low confidence","Resultado del indicador seleccionado":"Selected indicator result","Consulta Score Final por indicador en la tabla":"See Score Final per indicator in the table","Se requieren al menos 24 observaciones mensuales para desestacionalizar Big Data.":"At least 24 monthly observations are required to deseasonalize Big Data.",
    "CSV le\u00eddo en el navegador: ":"CSV read in browser: ",
    "Fall\u00f3 el c\u00e1lculo. Revisa las fechas, el m\u00ednimo de observaciones y las columnas seleccionadas.":"The calculation failed. Check the dates, minimum observations, and selected columns."
  };
  Object.assign(EN,{
    "BBVA Research, inicio":"BBVA Research, home",
    "Ver metodología":"View methodology",
    "Workspace local":"Local workspace",
    "Coherencia de indicadores sin benchmarks":"Indicator coherence without benchmarks",
    "Indicadores frente a benchmarks":"Indicators vs. benchmarks",
    "p3 \u00b7 agregado":"p3 \u00b7 aggregate",
    "p4 \u00b7 pares":"p4 \u00b7 peers",
    "Se estima p1 (benchmark frente a la referencia), p2 (Big Data frente a benchmark) y una ponderaci\u00f3n que reduce redundancia entre benchmarks. El score agregado es la suma ponderada de p1 \u00d7 p2.":"The method estimates p1 (benchmark versus reference), p2 (Big Data versus benchmark), and weights that reduce redundancy across benchmarks. The aggregate score is the weighted sum of p1 \u00d7 p2.",
    "Se estima p3 (coherencia con el agregado padre) y p4 (coherencia con otras series comparables). Para considerar la se\u00f1al utilizable, ambas probabilidades deben superar 0,5; el score mostrado es el m\u00ednimo entre p3 y p4.":"The method estimates p3 (coherence with the parent aggregate) and p4 (coherence with other comparable series). Both probabilities must exceed 0.5 for the signal to be usable; the displayed score is the lower of p3 and p4.",
    "El score \u2265 0,80 indica confianza alta; \u2265 0,60, media; \u2265 0,50, baja; por debajo de 0,50 se recomienda no usar. Los umbrales de p3 y p4 siguen la regla de 0,5 de la metodolog\u00eda.":"A score \u2265 0.80 indicates high confidence; \u2265 0.60, medium; \u2265 0.50, low; below 0.50, do not use. The p3 and p4 thresholds follow the methodology's 0.5 rule.",
    "GitHub Pages sirve archivos est\u00e1ticos y no ejecuta notebooks Python privados ni accede a Drive con credenciales. El motor de esta versi\u00f3n est\u00e1 empaquetado en el repositorio y corre en el navegador. Para incorporar otro c\u00f3digo, hay que revisarlo y adaptarlo como m\u00f3dulo versionado; no se ejecutan scripts arbitrarios subidos por usuarios.":"GitHub Pages serves static files and cannot run private Python notebooks or access Drive credentials. This version's analysis engine is included in the repository and runs in the browser. To add other code, review and adapt it as a versioned module; arbitrary user-uploaded scripts are not executed.",
    "Prototipo de an\u00e1lisis local \u00b7 No subas datos confidenciales a un sitio p\u00fablico.":"Local analysis prototype \u00b7 Do not upload confidential data to a public site."
  });
  Object.assign(EN,{
    "\u22123 a +3 periodos":"\u22123 to +3 periods","\u22126 a +6 periodos":"\u22126 to +6 periods","\u221212 a +12 periodos":"\u221212 to +12 periods",
    "200 \u00b7 exploratorio":"200 \u00b7 exploratory","500 \u00b7 est\u00e1ndar":"500 \u00b7 standard","1.000 \u00b7 preciso":"1,000 \u00b7 precise",
    "0 observaciones":"0 observations"
  });
  const KEY_EN={high:"High confidence",medium:"Medium confidence",low:"Low confidence",avoid:"Do not use",
    reason_min_observations:"No final score is calculated: fewer than 2 matched observations are available.",reason_benchmark_sample:"Too few matched dates. Check selected columns and overlapping periods. Accepted formats: YYYY-MM-DD (recommended), DD/MM/YYYY, YYYY-MM, YYYYMM, YYYYMMDD, mar-80, YYYY-Q1, or Excel serial dates.",reason_peer_count:"At least two comparable series are needed in addition to the parent aggregate.",reason_coherence_sample:"There are not enough observations for the series pairs.",
    progress_benchmark:"Stage 1",progress_indicator:"Stage 2",progress_coherence:"Coherence",error_no_benchmark:"No partial benchmark passed p_gt >= 0.60 against the final benchmark.",error_insufficient_peers:"Fewer than two partial benchmarks remain after the p_gt filter; the notebook needs peers to set the stage-two threshold.",error_monthly_inputs_required:"The final benchmark is monthly, so the whole comparison must be monthly. Upload monthly Big Data and partial benchmark series.",error_analysis:"The analysis could not be completed. Check the data and settings.",error_seasonal_sample:"At least 24 monthly observations are required to deseasonalize Big Data."};
  const KEY_ES={high:"Confianza alta",medium:"Confianza media",low:"Confianza baja",avoid:"No usar",
    reason_min_observations:"No se calcula el score final: hay menos de 2 observaciones coincidentes.",reason_benchmark_sample:"Hay pocas fechas coincidentes. Revisa las columnas y los periodos comunes. Formatos: YYYY-MM-DD (recomendado), DD/MM/YYYY, YYYY-MM, YYYYMM, YYYYMMDD, mar-80, YYYY-Q1 o fechas seriales de Excel.",reason_peer_count:"Se necesitan al menos dos series comparables adem\u00e1s del agregado padre.",reason_coherence_sample:"No hay suficientes observaciones para los pares de series.",
    progress_benchmark:"Etapa 1",progress_indicator:"Etapa 2",progress_coherence:"Coherencia",error_no_benchmark:"Ning\u00fan benchmark parcial supera p_gt >= 0,60 frente al benchmark final.",error_insufficient_peers:"Tras el filtro p_gt quedan menos de dos benchmarks parciales; el notebook necesita series pares para fijar el umbral de la etapa 2.",error_monthly_inputs_required:"El benchmark final es mensual, as\u00ed que toda la comparativa debe ser mensual. Carga Big Data y benchmarks parciales mensuales.",error_analysis:"No se pudo completar el an\u00e1lisis. Revisa los datos y la configuraci\u00f3n.",error_seasonal_sample:"Se requieren al menos 24 observaciones mensuales para desestacionalizar Big Data."};
  const EN_TO_ES=Object.fromEntries(Object.entries(EN).map(([es,en])=>[en,es]));
  const textSources=new WeakMap(),attributeSources=new WeakMap();
  let language="es";
  try { language=localStorage.getItem("bigdata-validation-language")==="en"?"en":"es"; } catch (_) {}

  // ES: Traduce cadenas del motor y conserva los textos originales al cambiar de idioma.
  // EN: Translates engine messages and preserves source text when switching languages.
  function translateText(value) {
    const source=String(value??""),key=source.trim();
    const mapped=language==="en"?(EN[key]||KEY_EN[key]):(EN_TO_ES[key]||KEY_ES[key]);
    if(language==="en"&&key.startsWith("CSV le\u00eddo en el navegador:"))return source.replace("CSV le\u00eddo en el navegador:","CSV read in browser:");
    if(language==="en"&&key.startsWith("Archivo le\u00eddo en el navegador:"))return source.replace("Archivo le\u00eddo en el navegador:","File read in browser:");
    if(language==="es"&&key.startsWith("File read in browser:"))return source.replace("File read in browser:","Archivo le\u00eddo en el navegador:");
    if(language==="es"&&key.startsWith("CSV read in browser:"))return source.replace("CSV read in browser:","CSV le\u00eddo en el navegador:");
    if(language==="en"&&key.startsWith("Benchmarks parciales excluidos por p_gt < 0,60:"))return source.replace("Benchmarks parciales excluidos por p_gt < 0,60:","Partial benchmarks excluded by p_gt < 0.60:");
    if(language==="es"&&key.startsWith("Partial benchmarks excluded by p_gt < 0.60:"))return source.replace("Partial benchmarks excluded by p_gt < 0.60:","Benchmarks parciales excluidos por p_gt < 0,60:");
    if(!mapped)return source;
    return source.slice(0,source.length-source.trimStart().length)+mapped+source.slice(source.trimEnd().length);
  }
  // ES: Actualiza textos y atributos visibles sin reemplazar los datos de las series.
  // EN: Updates visible text and attributes without changing the series data.
  function applyLanguage() {
    document.documentElement.lang=language;
    const walker=document.createTreeWalker(document.body,NodeFilter.SHOW_TEXT);let node;
    while((node=walker.nextNode())) {
      const original=textSources.has(node)?textSources.get(node):node.nodeValue;
      textSources.set(node,original);node.nodeValue=translateText(original);
    }
    for(const element of document.body.querySelectorAll("*")) {
      let originals=attributeSources.get(element);if(!originals){originals={};attributeSources.set(element,originals);}
      for(const name of ["aria-label","title","placeholder"]) {
        if(!element.hasAttribute(name))continue;
        if(!(name in originals))originals[name]=element.getAttribute(name);
        if(element.id!=="languageToggle")element.setAttribute(name,translateText(originals[name]));
      }
    }
    const toggle=document.getElementById("languageToggle");
    if(toggle){toggle.textContent=language==="es"?"EN":"ES";toggle.title=language==="es"?"Cambiar el idioma a ingl\u00e9s":"Switch the language to Spanish";toggle.setAttribute("aria-label",toggle.title);}
  }


  function showToast(message, error = false) {
    const node = $("#toast");
    node.textContent = translateText(message);
    node.classList.toggle("error", error);
    node.classList.add("show");
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => node.classList.remove("show"), 3600);
  }

  // ES: Detecta el separador usando varias filas, incluso si hay metadatos antes de la tabla.
  // EN: Detects the delimiter across several rows, including files with metadata before the table.
  function detectDelimiter(text) {
    const candidates = [",", ";", "\t", "|"];
    const lines = text.split(/\r?\n/).filter((line) => line.trim()).slice(0, 30);
    const counts = Object.fromEntries(candidates.map((delimiter) => [delimiter, 0]));
    for (const line of lines) {
      let quoted = false;
      for (let i = 0; i < line.length; i += 1) {
        if (line[i] === '"') {
          if (quoted && line[i + 1] === '"') i += 1;
          else quoted = !quoted;
        } else if (!quoted && Object.hasOwn(counts, line[i])) counts[line[i]] += 1;
      }
    }
    return candidates.reduce((best, delimiter) => counts[delimiter] > counts[best] ? delimiter : best, candidates[0]);
  }

  // ES: Encuentra la fila de encabezados entre las primeras 30 filas no vac?as.
  // EN: Finds the header row among the first 30 non-empty rows.
  function findHeaderRow(matrix) {
    let bestIndex = 0, bestScore = -Infinity;
    for (let i = 0; i < Math.min(matrix.length, 100); i += 1) {
      const cells = matrix[i].map((value) => String(value ?? "").replace(/^\uFEFF/, "").trim()).filter(Boolean);
      if (cells.length < 2) continue;
      const hasDateHeader = cells.some((value) => /date|fecha|mes|month|period|time|trimestre|quarter/i.test(value));
      const textCells = cells.filter((value) => Number.isNaN(Number(value)) && Number.isNaN(Date.parse(value)));
      const firstCellLooksLikeDate = !Number.isNaN(Date.parse(cells[0]));
      const numericCellsAfterFirst = cells.slice(1).filter((value) => !Number.isNaN(Number(value))).length;
      const dataRowPenalty = firstCellLooksLikeDate && numericCellsAfterFirst ? 2 : 0;
      const score = cells.length + textCells.length * 0.2 + (hasDateHeader ? 5 : 0) - dataRowPenalty;
      if (score > bestScore) { bestScore = score; bestIndex = i; }
    }
    return bestIndex;
  }


  async function unzipEntry(buffer, wanted) {
    const bytes = new Uint8Array(buffer), view = new DataView(buffer); let eocd = -1;
    for (let i=bytes.length-22; i>=Math.max(0,bytes.length-65558); i--) if(view.getUint32(i,true)===0x06054b50){eocd=i;break;}
    if(eocd<0) throw new Error("El archivo XLSX no parece valido.");
    const entries=view.getUint16(eocd+10,true); let pos=view.getUint32(eocd+16,true);
    for(let i=0;i<entries;i++){
      if(view.getUint32(pos,true)!==0x02014b50) break;
      const method=view.getUint16(pos+10,true), size=view.getUint32(pos+20,true), nl=view.getUint16(pos+28,true), el=view.getUint16(pos+30,true), cl=view.getUint16(pos+32,true), off=view.getUint32(pos+42,true);
      const name=new TextDecoder().decode(bytes.slice(pos+46,pos+46+nl));
      if(name===wanted){
        const start=off+30+view.getUint16(off+26,true)+view.getUint16(off+28,true), chunk=bytes.slice(start,start+size);
        if(method===0)return new TextDecoder().decode(chunk);
        if(method!==8||typeof DecompressionStream==="undefined")throw new Error("El navegador no admite este XLSX; guarda el archivo como CSV.");
        return await new Response(new Blob([chunk]).stream().pipeThrough(new DecompressionStream("deflate-raw"))).text();
      }
      pos+=46+nl+el+cl;
    }
    return null;
  }
  function excelCol(ref){let n=0;for(const c of ref.replace(/[0-9]/g,""))n=n*26+c.charCodeAt(0)-64;return n-1;}
  async function parseXlsx(file, selectedHeaderIndex=null){
    const buffer=await file.arrayBuffer(), workbook=await unzipEntry(buffer,"xl/workbook.xml"), rels=await unzipEntry(buffer,"xl/_rels/workbook.xml.rels");
    if(!workbook||!rels)throw new Error("No se encontro la estructura del libro XLSX.");
    const wx=new DOMParser().parseFromString(workbook,"application/xml"), rx=new DOMParser().parseFromString(rels,"application/xml"), sheet=wx.getElementsByTagNameNS("*","sheet")[0];
    if(!sheet)throw new Error("El XLSX no contiene hojas de datos.");
    const rid=sheet.getAttributeNS("http://schemas.openxmlformats.org/officeDocument/2006/relationships","id"), rel=[...rx.getElementsByTagNameNS("*","Relationship")].find(x=>x.getAttribute("Id")===rid), target=rel?.getAttribute("Target");
    if(!target)throw new Error("No se pudo localizar la primera hoja del XLSX.");
    const sheetPath=target.startsWith("/")?target.slice(1):`xl/${target.replace(/^\.\//,"")}`, xml=await unzipEntry(buffer,sheetPath);
    if(!xml)throw new Error("No se pudo leer la primera hoja del XLSX.");
    const sharedXml=await unzipEntry(buffer,"xl/sharedStrings.xml"), shared=sharedXml?[...new DOMParser().parseFromString(sharedXml,"application/xml").getElementsByTagNameNS("*","si")].map(si=>[...si.getElementsByTagNameNS("*","t")].map(t=>t.textContent).join("")):[];
    const doc=new DOMParser().parseFromString(xml,"application/xml"), sheetRows=[...doc.getElementsByTagNameNS("*","row")].map(row=>{const cells=[];for(const c of row.getElementsByTagNameNS("*","c")){const i=excelCol(c.getAttribute("r")||"A1"),type=c.getAttribute("t"),v=c.getElementsByTagNameNS("*","v")[0]?.textContent??(type==="inlineStr"?[...c.getElementsByTagNameNS("*","t")].map(t=>t.textContent).join(""):"");cells[i]=type==="s"?(shared[Number(v)]??""):v;}return {rowNumber:Number(row.getAttribute("r"))||1,cells};}).filter(item=>item.cells.some(v=>v!==undefined&&String(v).trim()!==""));
    const matrix=sheetRows.map(item=>item.cells), rowNumbers=sheetRows.map(item=>item.rowNumber);
    if(matrix.length<2)throw new Error("La primera hoja necesita encabezados y al menos una fila de datos.");
    const headerChoices=matrix.slice(0,100).map((cells,index)=>({index,rowNumber:rowNumbers[index],preview:cells.map(v=>String(v??"").trim()).filter(Boolean).slice(0,4).join(" | ")}));
    const requested=Number.isInteger(selectedHeaderIndex)&&selectedHeaderIndex>=0&&selectedHeaderIndex<headerChoices.length?selectedHeaderIndex:null;
    const headerIndex=requested??findHeaderRow(matrix), table=matrix.slice(headerIndex);
    const width=Math.max(...table.map(r=>r.length)), headers=Array.from({length:width},(_,i)=>String(table[0][i]??`columna_${i+1}`).trim()||`columna_${i+1}`);
    if(new Set(headers).size!==headers.length)throw new Error("Hay nombres de columna duplicados en el XLSX.");
    return {headers,rows:table.slice(1).map(row=>Object.fromEntries(headers.map((h,i)=>[h,row[i]??""]))),headerChoices,headerIndex};
  }

  // ES: Lee JSON tabular en filas u orientado por columnas; no acepta notebooks .ipynb como base de datos.
  // EN: Reads tabular JSON in row or column form; it does not treat .ipynb notebooks as datasets.
  function parseJson(text) {
    const root = JSON.parse(text);
    const container = root && typeof root === "object" && !Array.isArray(root) ? root : {};
    let rows = Array.isArray(root) ? root : null;
    if (!rows) {
      for (const key of ["rows", "data", "records", "results", "values"]) {
        if (Array.isArray(container[key])) { rows = container[key]; break; }
      }
    }
    let headers = container.headers || container.columns || null;
    if (rows?.length && Array.isArray(rows[0])) {
      if (!Array.isArray(headers)) headers = rows[0].map((value) => String(value));
      else if (rows[0].every((value, i) => String(value) === String(headers[i]))) rows = rows.slice(1);
      rows = rows.map((row) => Object.fromEntries(headers.map((header, i) => [String(header), row[i] ?? ""])));
    } else if (rows?.length && rows[0] && typeof rows[0] === "object") {
      headers = [...new Set(rows.flatMap((row) => Object.keys(row)))];
    } else if (!rows) {
      const source = container.data && typeof container.data === "object" && !Array.isArray(container.data) ? container.data : container;
      const keys = Object.keys(source).filter((key) => Array.isArray(source[key]));
      if (keys.length && keys.every((key) => source[key].length === source[keys[0]].length)) {
        headers = keys;
        rows = source[keys[0]].map((_, i) => Object.fromEntries(keys.map((key) => [key, source[key][i]])));
      }
    }
    if (!rows?.length || !Array.isArray(headers) || !headers.length) {
      throw new Error("El JSON debe contener filas tabulares con fechas y valores (array de objetos o columnas de igual longitud).");
    }
    headers = headers.map((header, i) => String(header ?? `columna_${i + 1}`).trim() || `columna_${i + 1}`);
    if (new Set(headers).size !== headers.length) throw new Error("El JSON contiene nombres de columna duplicados.");
    const normalizedRows = rows.map((row) => Object.fromEntries(headers.map((header) => {
      const value = row?.[header];
      return [header, value && typeof value === "object" ? JSON.stringify(value) : value ?? ""];
    })));
    return { headers, rows: normalizedRows };
  }

  function parseCsv(text, selectedHeaderIndex=null) {
    const delimiter = detectDelimiter(text);
    const rows = [], rowNumbers = [];
    let row = [], cell = "", quoted = false, physicalLine = 1, rowStartLine = 1;
    for (let i = 0; i < text.length; i += 1) {
      const ch = text[i];
      if (ch === '"') {
        if (quoted && text[i + 1] === '"') { cell += '"'; i += 1; }
        else quoted = !quoted;
      } else if (ch === delimiter && !quoted) {
        row.push(cell); cell = "";
      } else if (ch === "\n" || ch === "\r") {
        if (ch === "\r" && text[i + 1] === "\n") i += 1;
        if (quoted) { cell += "\n"; physicalLine += 1; continue; }
        row.push(cell); cell = "";
        if (row.some((value) => value.trim() !== "")) { rows.push(row); rowNumbers.push(rowStartLine); }
        row = []; physicalLine += 1; rowStartLine = physicalLine;
      } else cell += ch;
    }
    row.push(cell);
    if (row.some((value) => value.trim() !== "")) { rows.push(row); rowNumbers.push(rowStartLine); }
    if (rows.length < 2) throw new Error("El CSV debe tener encabezado y al menos una fila.");
    const headerChoices = rows.slice(0, 100).map((cells, index) => ({ index, rowNumber: rowNumbers[index], preview: cells.map((value) => value.trim()).filter(Boolean).slice(0, 4).join(" | ") }));
    const requested = Number.isInteger(selectedHeaderIndex) && selectedHeaderIndex >= 0 && selectedHeaderIndex < headerChoices.length ? selectedHeaderIndex : null;
    const headerIndex = requested ?? findHeaderRow(rows), table = rows.slice(headerIndex);
    const headers = table[0].map((value, i) => (value.replace(/^\uFEFF/, "").trim() || `columna_${i + 1}`));
    if (new Set(headers).size !== headers.length) throw new Error("Hay nombres de columna duplicados en el CSV.");
    return { headers, rows: table.slice(1).map((cells) => Object.fromEntries(headers.map((h, i) => [h, cells[i] ?? ""]))), delimiter, headerChoices, headerIndex };
  }

  function parseNumber(value) {
    if (value === null || value === undefined) return null;
    let s = String(value).trim();
    if (!s || ["na", "n/a", "null", "-", ".."].includes(s.toLowerCase())) return null;
    s = s.replace(/[\s\u00a0]/g, "");
    if (s.includes(",") && s.includes(".")) {
      s = s.lastIndexOf(",") > s.lastIndexOf(".") ? s.replace(/\./g, "").replace(",", ".") : s.replace(/,/g, "");
    } else if (s.includes(",")) s = s.replace(",", ".");
    const n = Number(s);
    return Number.isFinite(n) ? n : null;
  }

  function normalizeDate(value) {
    const s = String(value ?? "").trim();
    if (!s) return "";
    if (/^\d{6}$/.test(s)) {
      const year = Number(s.slice(0, 4)), month = Number(s.slice(4, 6));
      return month >= 1 && month <= 12 ? `${year}-${String(month).padStart(2, "0")}-01` : "";
    }
    if (/^\d{8}$/.test(s)) {
      const year = Number(s.slice(0, 4)), month = Number(s.slice(4, 6)), day = Number(s.slice(6, 8));
      const candidate = new Date(Date.UTC(year, month - 1, day));
      return candidate.getUTCFullYear() === year && candidate.getUTCMonth() === month - 1 && candidate.getUTCDate() === day ? candidate.toISOString().slice(0, 10) : "";
    }
    if (/^\d{4}[- ]?[QqTt][1-4]$/.test(s)) return `${s.slice(0,4)}-Q${s.slice(-1)}`;
    if (/^\d{5}(\.0+)?$/.test(s) && Number(s)>20000 && Number(s)<80000) return new Date(Date.UTC(1899,11,30)+Number(s)*86400000).toISOString().slice(0,10);

    // ES: Date_old suele venir como mar-80; iguala el parseo dayfirst de pandas.
    // EN: Date_old often contains values such as mar-80; mirror pandas dayfirst parsing.
    const monthYear = s.normalize("NFD").replace(/[\u0300-\u036f]/g, "").toLowerCase().match(/^([a-z]{3,4})[-/ ](\d{2,4})$/);
    if (monthYear) {
      const months = { jan: 1, ene: 1, feb: 2, mar: 3, apr: 4, abr: 4, may: 5, jun: 6, jul: 7, aug: 8, ago: 8, sep: 9, sept: 9, oct: 10, nov: 11, dec: 12, dic: 12 };
      const month = months[monthYear[1]], rawYear = Number(monthYear[2]);
      if (month) {
        const year = monthYear[2].length === 2 ? (rawYear >= 50 ? 1900 + rawYear : 2000 + rawYear) : rawYear;
        return `${year}-${String(month).padStart(2, "0")}-01`;
      }
    }
    const dayFirst = s.match(/^(\d{1,2})[/. -](\d{1,2})[/. -](\d{2,4})$/);
    if (dayFirst) {
      const day = Number(dayFirst[1]), month = Number(dayFirst[2]), rawYear = Number(dayFirst[3]);
      const year = dayFirst[3].length === 2 ? (rawYear >= 50 ? 1900 + rawYear : 2000 + rawYear) : rawYear;
      const candidate = new Date(Date.UTC(year, month - 1, day));
      if (candidate.getUTCFullYear() === year && candidate.getUTCMonth() === month - 1 && candidate.getUTCDate() === day) return candidate.toISOString().slice(0, 10);
    }
    const d = new Date(s);
    return Number.isNaN(d.getTime()) ? "" : d.toISOString().slice(0, 10);
  }

  function guessDateColumn(headers) {
    return headers.find((h) => /^date_old$/i.test(h))
      || headers.find((h) => /date|fecha|mes|month|period|time|trimestre|quarter/i.test(h))
      || headers[0];
  }

  function numericColumns(dataset) {
    if (!dataset) return [];
    return dataset.headers.filter((h) => h !== dataset.dateColumn
      && !/date|fecha|mes|month|period|time|trimestre|quarter/i.test(h)
      && dataset.rows.some((r) => parseNumber(r[h]) !== null));
  }

  function seriesValues(dataset, column) {
    const out = [];
    for (const row of dataset.rows) {
      const date = normalizeDate(row[dataset.dateColumn]);
      const value = parseNumber(row[column]);
      // ES: Conserva filas fechadas aunque el dato est? vac?o; pandas mantiene esos NaN al calcular diff/shift.
      // EN: Keep dated rows even when the value is blank; pandas retains these NaNs during diff/shift.
      if (date) out.push({ date, value });
    }
    return out.sort((a, b) => a.date.localeCompare(b.date));
  }

  function updateDateFormatWarning(kind) {
    const prefix = kind === "bd" ? "bd" : kind === "final" ? "final" : "partial";
    const node = $(`#${prefix}DateWarning`), dataset = state[kind];
    if (!node || !dataset) return;
    const values = dataset.rows.map((row) => String(row[dataset.dateColumn] ?? "").trim()).filter(Boolean);
    const invalid = values.filter((value) => !normalizeDate(value)).length;
    if (!values.length) {
      node.textContent = language === "es"
        ? "No hay fechas con contenido en esta columna. Revisa la fila de encabezados y elige otra columna."
        : "This column has no non-empty dates. Check the header row and choose another column.";
      node.hidden = false;
    } else if (invalid) {
      node.textContent = language === "es"
        ? `${invalid} de ${values.length} fechas no se reconocen y se excluir\u00e1n. Usa YYYY-MM-DD (recomendado), DD/MM/YYYY, YYYY-MM, YYYYMM, YYYY-Q1, mar-80 o fechas seriales de Excel.`
        : `${invalid} of ${values.length} dates are unrecognized and will be skipped. Use YYYY-MM-DD (recommended), DD/MM/YYYY, YYYY-MM, YYYYMM, YYYY-Q1, mar-80, or Excel serial dates.`;
      node.hidden = false;
    } else {
      node.textContent = "";
      node.hidden = true;
    }
  }

  function renderDataset(kind) {
    const dataset = state[kind];
    const prefix = kind === "bd" ? "bd" : kind === "final" ? "final" : "partial";
    if (!dataset) return;
    const headerSelect = $(`#${prefix}HeaderRow`), headerWrap = $(`#${prefix}HeaderWrap`);
    if (headerSelect && headerWrap) {
      const choices = dataset.headerChoices || [];
      headerWrap.hidden = !choices.length;
      headerSelect.innerHTML = choices.map((choice) => `<option value="${choice.index}">${language === "es" ? "Fila" : "Row"} ${choice.rowNumber}: ${escapeHtml(choice.preview)}</option>`).join("");
      if (choices.length) headerSelect.value = String(dataset.headerIndex);
    }
    const dateSelect = $(`#${prefix}Date`), previousDate = dataset.dateColumn;
    const dateHeaders = dataset.headers;
    dateSelect.innerHTML = dateHeaders.map((h) => `<option value="${escapeHtml(h)}">${escapeHtml(h)}</option>`).join("");
    dateSelect.value = dateHeaders.includes(previousDate) ? previousDate : guessDateColumn(dateHeaders);
    dataset.dateColumn = dateSelect.value;
    updateDateFormatWarning(kind);
    const numeric = numericColumns(dataset);
    const list = kind === "bd" ? $("#bdSeriesList") : kind === "partial" ? $("#partialSeriesList") : null;
    if (list) {
      dataset.series = new Set([...dataset.series].filter((c) => numeric.includes(c)));
      if (!dataset.series.size) dataset.series = new Set(numeric);
    list.innerHTML = numeric.map((col) => `<label class="series-option"><input type="checkbox" data-series-kind="${kind}" value="${escapeHtml(col)}" ${dataset.series.has(col) ? "checked" : ""}><span title="${escapeHtml(col)}">${escapeHtml(col)}</span></label>`).join("") || `<span class="muted">No se detectaron columnas numericas.</span>`;
    }
    if (kind === "final") {
      const target = $("#finalTarget"), old = dataset.target;
      target.innerHTML = numeric.map((col) => `<option value="${escapeHtml(col)}">${escapeHtml(col)}</option>`).join("");
      target.value = numeric.includes(old) ? old : numeric[0] || ""; dataset.target = target.value;
    }
    if (kind === "bd") renderParentOptions();
    updateObservationCount(); applyLanguage(); updateRunButton();
  }

  function renderParentOptions() {
    const cols = numericColumns(state.bd);
    const select = $("#parentSeries"), old = state.bd?.parent;
    select.innerHTML = cols.map((col) => `<option value="${escapeHtml(col)}">${escapeHtml(col)}</option>`).join("");
    select.value = cols.includes(old) ? old : cols[0] || "";
    if (state.bd) state.bd.parent = select.value;
  }

  function updateObservationCount() {
    const counts = [state.bd, state.final, state.partial].filter(Boolean).map((d) => d.rows.length);
    const n = counts.length ? Math.min(...counts) : 0;
    $("#observationCount").textContent = language === "es" ? n.toLocaleString("es-ES") + " filas aprox." : "Approx. " + n.toLocaleString("en-US") + " rows";
  }

  function updateScenario() {
    const scenario = $("#scenario").value;
    const case3 = scenario === "case3";
    $("#finalCard").classList.toggle("is-optional", case3);
    $("#partialCard").classList.toggle("is-optional", case3);
    $("#finalMapping").hidden = case3;
    $("#partialMapping").hidden = case3;
    $("#parentWrap").hidden = !case3 || !state.bd;
    $("#scenarioNote").lastElementChild.textContent = case3
      ? "Sin benchmarks: se evalúa la coherencia de cada serie con un agregado padre (p3) y con el promedio de las series pares seleccionadas (p4)."
      : "Compara benchmarks con una referencia oficial y, después, valida cada indicador Big Data frente a los benchmarks.";
    updateRunButton();
    applyLanguage();
  }

  async function handleFile(inputId, kind, selectedHeaderIndex=null) {
    const input = $(`#${inputId}`), file = input.files?.[0];
    if (!file) return;
    try {
      const ext = file.name.split(".").pop().toLowerCase();
      if (!["csv", "xlsx", "json"].includes(ext)) throw new Error("Formato no compatible. Selecciona CSV, XLSX o JSON tabular.");
      const text = ext === "xlsx" ? null : await file.text();
      const parsed = ext === "xlsx" ? await parseXlsx(file, selectedHeaderIndex) : ext === "json" ? parseJson(text) : parseCsv(text, selectedHeaderIndex);
      state[kind] = { ...parsed, fileName: file.name, dateColumn: guessDateColumn(parsed.headers), series: new Set(), target: "", parent: "" };
      $(`#${kind}FileName`).textContent = `${file.name} \u00b7 ${(file.size / 1024).toFixed(0)} KB`;
      $("#mappingPanel").hidden = false;
      if (kind === "bd") $("#parentWrap").hidden = $("#scenario").value !== "case3";
      renderDataset(kind); updateScenario();
      showToast(`Archivo le\u00eddo en el navegador: ${file.name}`);
    } catch (error) {
      showToast(error.message || "No se pudo leer el archivo. Comprueba el formato y la primera hoja.", true);
      input.value = ""; state[kind] = null;
      $(`#${kind}FileName`).textContent = "Ning\u00fan archivo seleccionado";
      updateRunButton();
    }
  }

  function updateRunButton() {
    const scenario = $("#scenario").value;
    const ready = Boolean(state.bd) && (scenario === "case3" || Boolean(state.final && state.partial));
    $("#runButton").disabled = !ready || Boolean(state.worker);
  }

  function selectedSeries(dataset) {
    // ES: Conserva el orden de columnas del archivo, igual que pandas; los clics no deben alterar la secuencia del bootstrap.
    // EN: Preserve file column order, as in pandas; checkbox clicks must not change the bootstrap sequence.
    return numericColumns(dataset).filter((column) => dataset?.series?.has(column));
  }

  function payloadSeries(dataset, columns, role = "series") {
    const timeline = [...new Set(dataset.rows.map((row) => normalizeDate(row[dataset.dateColumn])).filter(Boolean))].sort();
    return columns.map((column) => ({ name: column, role, timeline, values: seriesValues(dataset, column) }));
  }

  function runValidation() {
    const scenario = $("#scenario").value;
    const bdColumns = selectedSeries(state.bd);
    if (!bdColumns.length) { showToast("Selecciona al menos una serie Big Data.", true); return; }
    let payload;
    if (scenario === "case3") {
      const parent = $("#parentSeries").value;
      const candidates = bdColumns.filter((c) => c !== parent);
      if (!parent || candidates.length < 2) { showToast("Selecciona un agregado padre y al menos dos series comparables para estimar la coherencia espacial.", true); return; }
      payload = { mode: "coherence", parent: payloadSeries(state.bd, [parent], "bd")[0], candidates: payloadSeries(state.bd, candidates, "bd") };
    } else {
      const target = $("#finalTarget").value, comparisons = selectedSeries(state.partial);
      if ($("#bdFrequency").value !== $("#partialFrequency").value) { showToast("Big Data y benchmarks parciales deben tener la misma frecuencia mensual o trimestral para la segunda etapa.", true); return; }
      if (!target || comparisons.length < 2) { showToast("Carga el benchmark final y selecciona al menos dos benchmarks parciales.", true); return; }
      payload = { mode: "benchmarked", bd: payloadSeries(state.bd, bdColumns, "bd"), target: payloadSeries(state.final, [target], "final")[0], benchmarks: payloadSeries(state.partial, comparisons, "partial") };
    }
    payload.options = {
      country: $("#country").value.trim() || (language === "es" ? "Sin especificar" : "Unspecified"),
      level: $("#level").selectedOptions[0].textContent,
      frequency: $("#bdFrequency").value,
      bdFrequency: $("#bdFrequency").value, finalFrequency: $("#finalFrequency").value, partialFrequency: $("#partialFrequency").value,
      transform: $("#transform").value,
      lagMax: Number($("#lags").value),
      replicates: Number($("#replicates").value),
      seed: 42,
    };
    state.lastMode = scenario;
    state.lastOptions = payload.options;
    state.results = [];
    $("#results").hidden = false;
    $("#resultsTitle").textContent = scenario === "case3" ? "Coherencia de indicadores sin benchmarks" : "Indicadores frente a benchmarks";
    $("#resultsSubtitle").textContent = `${payload.options.country} · ${payload.options.level} · ${payload.options.frequency}`;
    $("#resultKpis").innerHTML = `<div class="kpi-card"><span>Estado</span><strong>Calculando…</strong><small>Bootstrap por bloques</small></div>`;
    $("#resultsBody").innerHTML = "";
    applyLanguage();
    $("#results").scrollIntoView({ behavior: "smooth", block: "start" });
    const workerSource = $("#analysisWorkerSource").textContent;
    state.workerUrl = URL.createObjectURL(new Blob([workerSource], { type: "text/javascript" }));
    state.worker = new Worker(state.workerUrl);
    updateRunButton();
    state.worker.onmessage = ({ data }) => {
      if (data.type === "progress") {
        $("#resultKpis").innerHTML = `<div class="kpi-card"><span>Progreso</span><strong>${Math.round(data.done / data.total * 100)}%</strong><small>${translateText(data.messageKey) + (data.seriesName ? ' · ' + escapeHtml(data.seriesName) : '')}</small></div>`;
      } else if (data.type === "done") {
        state.results = data.results;
        state.worker.terminate(); state.worker = null; if (state.workerUrl) URL.revokeObjectURL(state.workerUrl); state.workerUrl = null;
        renderResults(payload.options);
        if (data.removedBenchmarks?.length) showToast(`Benchmarks parciales excluidos por p_gt < 0,60: ${data.removedBenchmarks.map((item) => `${item.name} (${Number(item.pGt).toFixed(2)})`).join(", ")}`);
        updateRunButton();
      } else if (data.type === "error") {
        state.worker.terminate(); state.worker = null; if (state.workerUrl) URL.revokeObjectURL(state.workerUrl); state.workerUrl = null;
        updateRunButton(); showToast(translateText(data.messageKey), true);
      }
    };
    state.worker.onerror = () => { state.worker?.terminate(); state.worker = null; if (state.workerUrl) URL.revokeObjectURL(state.workerUrl); state.workerUrl = null; updateRunButton(); showToast("Falló el cálculo. Revisa las fechas, el mínimo de observaciones y las columnas seleccionadas.", true); };
    state.worker.postMessage(payload);
  }

  function statusClass(status) {
    return status === "high" ? "high" : status === "medium" ? "medium" : status === "low" ? "low" : "avoid";
  }

  function fmt(value) { return Number.isFinite(value) ? value.toLocaleString("es-ES", { minimumFractionDigits: 3, maximumFractionDigits: 3 }) : "—"; }
  function fmtFinalScore(value) { return Number.isFinite(value) ? value.toLocaleString("es-ES", { minimumFractionDigits: 8, maximumFractionDigits: 8 }) : "\u2014"; }

  function renderResults(options) {
    const rows = state.results;
    const high = rows.filter((r) => r.status === "high").length;
    const usable = rows.filter((r) => r.status !== "avoid").length;
    const singleFinalScore = rows.length === 1 ? rows[0].scoreFinal : null;
    const finalScoreNote = rows.length === 1
      ? "Resultado del indicador seleccionado"
      : "Consulta Score Final por indicador en la tabla";
    $("#resultKpis").innerHTML = [
      ["Indicadores", rows.length, "Series con datos seleccionadas"],
      ["Confianza alta", high, "Se\u00f1al m\u00e1s robusta"],
      ["Utilizables", usable, "Confianza alta, media o baja"],
      ["Score Final", fmtFinalScore(singleFinalScore), finalScoreNote],
    ].map(([label, value, note]) => `<div class="kpi-card"><span>${label}</span><strong>${value}</strong><small>${note}</small></div>`).join("");
    const case3 = state.lastMode === "case3";
    $("#resultsHead").innerHTML = `<tr><th>Indicador</th>${case3 ? "<th>p3 \u00b7 agregado</th><th>p4 \u00b7 pares</th>" : "<th>p1 \u00b7 benchmark</th><th>p2 \u00b7 Big Data</th><th>Peso</th>"}<th>Score Final</th><th>Rezago</th><th>Datos</th><th>Recomendaci\u00f3n</th></tr>`;
    $("#resultsBody").innerHTML = rows.map((r) => `<tr><td title="${escapeHtml(r.name)}">${escapeHtml(r.name)}</td>${case3 ? `<td>${fmt(r.p3)}</td><td>${fmt(r.p4)}</td>` : `<td>${fmt(r.p1)}</td><td>${fmt(r.p2)}</td><td>${fmt(r.weight)}</td>`}<td class="score-cell">${fmtFinalScore(r.scoreFinal)}</td><td>${Number.isFinite(r.lag) ? r.lag : "\u2014"}</td><td>${r.n ?? 0}</td><td><span class="status ${statusClass(r.status)}">${translateText(r.status)}</span>${r.reasonKey ? `<div class="row-reason">${escapeHtml(translateText(r.reasonKey))}</div>` : ""}</td></tr>`).join("");
    $("#resultsChart").innerHTML = rows.map((r) => `<div class="chart-row"><span class="chart-label" title="${escapeHtml(r.name)}">${escapeHtml(r.name)}</span><div class="bar-track"><div class="bar-fill ${statusClass(r.status)}" style="width:${Math.max(0, Math.min(1, r.scoreFinal || 0)) * 100}%"></div></div><span class="chart-value">${fmtFinalScore(r.scoreFinal)}</span></div>`).join("");
    applyLanguage();
    $("#downloadResults").onclick = () => downloadCsv(rows, case3);
  }

  function downloadCsv(rows, case3) {
    const fields=case3?["indicador","p3","p4","score_final","n","recomendacion","motivo"]:["indicador","p1","p2","peso","score_final","n","recomendacion","motivo"];
    const es={indicador:"indicador",p1:"p1",p2:"p2",p3:"p3",p4:"p4",peso:"peso",score_final:"Score Final",n:"n",recomendacion:"recomendacion",motivo:"motivo"};
    const en={indicador:"indicator",p1:"p1",p2:"p2",p3:"p3",p4:"p4",peso:"weight",score_final:"Final Score",n:"n",recomendacion:"recommendation",motivo:"reason"};
    const labels=language==="es"?es:en,quote=(v)=>'"'+String(v??"").replace(/"/g,'""')+'"';
    const lines=[fields.map((f)=>quote(labels[f])).join(";")];
    for(const row of rows){
      const values={indicador:row.name,p1:row.p1,p2:row.p2,p3:row.p3,p4:row.p4,peso:row.weight,score_final:row.scoreFinal,n:row.n,recomendacion:translateText(row.status),motivo:row.reasonKey?translateText(row.reasonKey):""};
      lines.push(fields.map((f)=>quote(values[f])).join(";"));
    }
    const blob=new Blob(["\uFEFF"+lines.join("\r\n")],{type:"text/csv;charset=utf-8"}),url=URL.createObjectURL(blob),a=document.createElement("a");
    a.href=url;a.download=language==="es"?"validacion_bigdata.csv":"bigdata_validation.csv";a.click();URL.revokeObjectURL(url);
  }

  function escapeHtml(value) { return String(value ?? "").replace(/[&<>"']/g, (c) => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c])); }

  function reset() {
    if (state.worker) state.worker.terminate(); if (state.workerUrl) URL.revokeObjectURL(state.workerUrl);
    Object.assign(state, { bd: null, final: null, partial: null, worker: null, workerUrl: null, results: [] });
    for (const [id] of fileInputs) $(`#${id}`).value = "";
    $("#bdFileName").textContent = "Ning\u00fan archivo seleccionado";
    $("#finalFileName").textContent = "Ning\u00fan archivo seleccionado";
    $("#partialFileName").textContent = "Ning\u00fan archivo seleccionado";
    $("#mappingPanel").hidden = true; $("#results").hidden = true;
    updateScenario(); updateRunButton();
  }

  for (const [inputId, kind] of fileInputs) $(`#${inputId}`).addEventListener("change", () => handleFile(inputId, kind));
  $("#scenario").addEventListener("change", updateScenario);
  for (const id of ["bdFrequency", "finalFrequency", "partialFrequency"]) $("#"+id).addEventListener("change", updateRunButton);
  $("#bdDate").addEventListener("change", () => { if (state.bd) { state.bd.dateColumn = $("#bdDate").value; renderDataset("bd"); } });
  $("#finalDate").addEventListener("change", () => { if (state.final) { state.final.dateColumn = $("#finalDate").value; renderDataset("final"); } });
  $("#partialDate").addEventListener("change", () => { if (state.partial) { state.partial.dateColumn = $("#partialDate").value; renderDataset("partial"); } });
  $("#finalTarget").addEventListener("change", () => { if (state.final) state.final.target = $("#finalTarget").value; });
  $("#parentSeries").addEventListener("change", () => { if (state.bd) state.bd.parent = $("#parentSeries").value; });
  $("#mappingPanel").addEventListener("change", (event) => {
    const headerSelect = event.target.closest("select[data-header-kind]");
    if (headerSelect) {
      const kind = headerSelect.dataset.headerKind;
      const inputId = fileInputs.find(([, datasetKind]) => datasetKind === kind)?.[0];
      if (inputId) handleFile(inputId, kind, Number(headerSelect.value));
      return;
    }
    const input = event.target.closest("input[data-series-kind]");
    if (!input) return;
    const dataset = state[input.dataset.seriesKind];
    if (input.checked) dataset.series.add(input.value); else dataset.series.delete(input.value);
    updateRunButton();
  });
  $("#runButton").addEventListener("click", runValidation);
  $("#resetButton").addEventListener("click", reset);
  $("#methodLink").addEventListener("click", () => $("#method").scrollIntoView({ behavior: "smooth" }));
  $("#languageToggle").addEventListener("click", () => {
    language=language==="es"?"en":"es";
    try { localStorage.setItem("bigdata-validation-language",language); } catch (_) {}
    applyLanguage();updateScenario();updateObservationCount();
    for (const kind of ["bd", "final", "partial"]) {
      const prefix = kind === "bd" ? "bd" : kind === "final" ? "final" : "partial";
      const select = $(`#${prefix}HeaderRow`), choices = state[kind]?.headerChoices || [];
      choices.forEach((choice, index) => { if (select?.options[index]) select.options[index].textContent = `${language === "es" ? "Fila" : "Row"} ${choice.rowNumber}: ${choice.preview}`; });
      if (state[kind]) updateDateFormatWarning(kind);
    }
    if(state.results.length&&state.lastOptions){
      state.lastOptions.country=$("#country").value.trim()||(language==="es"?"Sin especificar":"Unspecified");
      state.lastOptions.level=$("#level").selectedOptions[0].textContent;
      state.lastOptions.frequency=$("#bdFrequency").selectedOptions[0].textContent;
      renderResults(state.lastOptions);
    }
  });
  updateScenario();updateObservationCount();applyLanguage();
})();
  </script>
  {:/}
</body>
</html>
