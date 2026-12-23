# M_LAB_SB
<!doctype html>
<html lang="it">
<head>
<meta charset="utf-8">
<title>MLAB</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Space+Grotesk:wght@500;700&display=swap">
<style>
/* Laboratorio: un sandbox a celle, scuro come una vasca da laboratorio.
   Layout: scena in alto, strumenti sotto, elementi e reazioni in fondo. */
:root{
  --bg:#0b0c0f;
  --panel:#14161b;
  --panel-2:#1b1e25;
  --line:#2a2e38;
  --fg:#ece8df;
  --muted:#8d919c;
  --accent:#ff7a3d;
  color-scheme:dark;
}
*{box-sizing:border-box}
body{
  margin:0;
  background:var(--bg);
  color:var(--fg);
  font-family:Inter,system-ui,-apple-system,sans-serif;
  font-size:14px;
  line-height:1.5;
  padding-left:max(16px,env(safe-area-inset-left,0px));
  padding-right:max(16px,env(safe-area-inset-right,0px));
  padding-block:16px;
}
h1,h2{font-family:"Space Grotesk",system-ui,sans-serif;margin:0;font-weight:700;color:var(--fg)}
h1{font-size:clamp(20px,4vw,28px);letter-spacing:-0.01em;text-wrap:balance}
h2{font-size:15px;margin-bottom:10px}
.wrap{max-width:1100px;margin:0 auto;display:grid;gap:12px}
.top{display:flex;gap:12px;align-items:flex-end;justify-content:space-between;flex-wrap:wrap;padding:4px 2px}
.sub{margin:6px 0 0;color:var(--muted);max-width:60ch}
.panel{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:12px;min-width:0}
.stage{padding:8px}
canvas{
  display:block;width:100%;height:auto;aspect-ratio:160/100;
  image-rendering:pixelated;touch-action:none;cursor:crosshair;
  background:#060709;border-radius:8px;
}
.toolbar{display:flex;flex-wrap:wrap;gap:12px 18px;align-items:center}
.row{display:flex;gap:8px;flex-wrap:wrap}
.btn{
  font:inherit;color:var(--fg);background:var(--panel-2);
  border:1px solid var(--line);border-radius:8px;
  padding:8px 12px;min-height:36px;cursor:pointer;
}
.btn:hover{border-color:#3b4150}
.btn[aria-pressed="true"]{border-color:var(--accent);color:var(--accent)}
.btn.danger:hover{color:#ff8a8a}
.btn:focus-visible,.el:focus-visible,input:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.slider{display:flex;align-items:center;gap:8px;color:var(--muted)}
.slider input{accent-color:var(--accent);width:120px}
output{color:var(--fg);font-variant-numeric:tabular-nums;min-width:2ch}
.legend{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:6px}
.el{
  display:flex;align-items:center;gap:8px;min-width:0;
  font:inherit;color:var(--fg);background:var(--panel-2);
  border:1px solid var(--line);border-radius:8px;
  padding:7px 9px;cursor:pointer;text-align:left;
}
.el[aria-pressed="true"]{border-color:var(--accent)}
.chip{width:14px;height:14px;border-radius:4px;flex:none;border:1px solid rgba(255,255,255,.12)}
.el .name{flex:1;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.el .n{color:var(--muted);font-variant-numeric:tabular-nums;font-size:12px}
ul.rx{margin:0;padding-left:18px;color:var(--muted);line-height:1.7}
ul.rx b{color:var(--fg);font-weight:600}
.hint{color:var(--muted);font-size:12px;margin:0;padding:0 2px}
[hidden]{display:none!important}
.set-row{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin-top:10px}
summary{cursor:pointer;font-family:"Space Grotesk",system-ui,sans-serif;font-weight:700}
select,input[type=text]{font:inherit;color:var(--fg);background:var(--panel-2);border:1px solid var(--line);border-radius:8px;padding:8px 10px;min-height:36px;min-width:0}
input[type=text]{flex:1;min-width:160px}
html:not([data-lang="en"]) .en{display:none}
html[data-lang="en"] .it{display:none}
</style>
</head>
<body>
<div class="wrap">
  <header class="top">
    <div>
      <h1 id="ttl">MLAB</h1>
      <p class="sub" id="sub">Un sandbox a celle: ogni granello, goccia, fiamma e creatura segue le sue regole. Trascina sulla scena per disegnare.</p>
    </div>
  </header>

  <section class="panel stage" aria-label="Scena">
    <canvas id="view" width="160" height="100" role="img" aria-label="Scena di simulazione"></canvas>
  </section>

  <section class="panel toolbar" aria-label="Strumenti">
    <div class="row">
      <button class="btn" id="pause" aria-pressed="false">Pausa</button>
      <button class="btn" id="step">Passo</button>
      <button class="btn danger" id="clear">Svuota</button>
      <button class="btn" id="heatBtn" aria-pressed="false">Calore</button>
      <button class="btn" id="coldBtn" aria-pressed="false">Freddo</button>
    </div>
    <label class="slider"><span id="lblBrush">Pennello</span> <input type="range" id="size" min="1" max="12" value="4"><output id="sizeOut">4</output></label>
    <label class="slider"><span id="lblSpeed">Velocità</span> <input type="range" id="speed" min="1" max="4" value="2"><output id="speedOut">2</output></label>
    <span class="slider"><span id="lblMix">Celle in miscela</span> <output id="mixOut">0</output></span>
  </section>

  <section class="panel">
    <details>
      <summary id="summSettings">Impostazioni</summary>
      <div class="set-row">
        <label for="lang" id="lblLang">Lingua</label>
        <select id="lang"><option value="it">Italiano</option><option value="en">English</option></select>
      </div>
    </details>
    <details>
      <summary id="summCode">Pannello codice</summary>
      <div class="set-row">
        <input id="code" type="text" autocomplete="off" spellcheck="false" placeholder="Inserisci un codice">
        <button class="btn" id="codeBtn">Inserisci</button>
      </div>
      <p class="hint" id="codeMsg" aria-live="polite"></p>
    </details>
  </section>

  <section class="panel" aria-label="Elementi">
    <h2 id="legendTitle">Elementi</h2>
    <div id="legend" class="legend"></div>
  </section>

  <section class="panel">
    <h2 id="rulesTitle">Come reagiscono</h2>
    <ul class="rx it">
      <li><b>Liquidi miscibili</b> (acqua, alcol, acido, miele, inchiostro, sapone) si mescolano a contatto. Ogni combinazione genera una miscela nuova, con colore e densità medi dei componenti.</li>
      <li><b>Olio e benzina</b> restano separati da acqua e alcol, e si dispongono per densità. Il <b>sapone</b> li unisce in un'emulsione.</li>
      <li><b>Miele</b> scorre lentamente. <b>Mercurio</b> non si mescola con nulla e affonda sotto tutti i liquidi.</li>
      <li><b>Lava</b> a contatto fa evaporare tutti gli altri liquidi, acqua compresa.</li>
      <li>Dai liquidi evaporati dalla lava nascono vapori diversi: la <b>soluzione uranica</b> produce <b>vapore radioattivo</b>, l'<b>inchiostro</b> produce una <b>nebbia colorata</b>, il <b>mercurio</b> produce <b>vapore tossico</b>, l'<b>acido</b> produce <b>aria acida</b>. L'aria acida corrode legno, pietra, ghiaccio e piante, e a fine vita ricade come <b>pioggia acida</b>. Il vapore radioattivo irradia le celle vicine, quello tossico uccide creature e piante.</li>
      <li><b>Acqua e lava</b> si scontrano: l'acqua a contatto evapora e la lava si solidifica gradualmente in pietra. Solo la lava fa evaporare l'acqua, anche nelle miscele acquose.</li>
      <li><b>Lava</b> trasforma la sabbia in vetro e il ghiaccio in acqua.</li>
      <li><b>Fuoco</b> accende olio, benzina, alcol, legno, piante e fungo. A contatto con l'acqua si spegne, senza farla evaporare.</li>
      <li><b>Metano</b> esplode se tocca il fuoco. Galleggia verso l'alto.</li>
      <li><b>Polvere da sparo</b> esplode quando tocca fuoco o lava.</li>
      <li><b>Uranio</b> emette radiazioni. La <b>radiazione</b> uccide formiche, pesci, piante e fungo vicini, poi svanisce.</li>
      <li><b>Uranio</b> si scioglie lentamente nell'acido, e più lentamente nell'acqua, diventando soluzione uranica. Le soluzioni radioattive emettono radiazione e si mescolano con gli altri liquidi come le altre miscele.</li>
      <li><b>Ewingella americana</b>, il farmaco antitumorale del gioco, è un liquido che non si mescola con gli altri. A contatto impregna il tessuto, che trasmette il farmaco cellula per cellula: così raggiunge anche i tumori interni e li riporta a cellule sane. A volte danneggia anche quelle sane. Si esaurisce col tempo.</li>
      <li><b>Cellule sane</b> crescono lentamente nello spazio libero. La radiazione può alterarle e trasformarle in <b>cellule tumorali</b>, che si dividono più in fretta, invadono il tessuto sano e resistono meglio alle radiazioni. Solo dosi molto alte uccidono parte dei tumori. Il fuoco e la lava bruciano entrambi i tipi.</li>
      <li><b>Seme</b> a contatto con l'acqua germoglia in pianta; la pianta beve acqua e cresce.</li>
      <li><b>Formiche</b> camminano su terra, sabbia e pietra, mangiano semi e piante e possono moltiplicarsi. Muoiono nel fuoco, nella lava o nella radiazione.</li>
      <li><b>Pesci</b> nuotano nell'acqua e nelle miscele acquose, e muoiono fuori da esse.</li>
      <li><b>Fungo</b> si diffonde su legno, terra e piante, e brucia.</li>
      <li><b>Acido</b>, anche diluito nelle miscele, scioglie lentamente pietra, legno, sabbia, ghiaccio e piante.</li>
      <li><b>Ghiaccio</b> fonde vicino a fuoco o lava.</li>
    </ul>
    <ul class="rx en">
      <li><b>Liquids</b> that mix (water, alcohol, acid, honey, ink, soap) combine on contact into new mixtures.</li>
      <li><b>Oil and gasoline</b> stay apart from water and alcohol; <b>soap</b> emulsifies them.</li>
      <li><b>Honey</b> flows slowly. <b>Mercury</b> mixes with nothing and sinks under every liquid.</li>
      <li><b>Lava</b> makes every other liquid evaporate on contact, water included. Water touching lava slowly turns the lava into stone.</li>
      <li><b>Lava</b> turns sand into glass and ice into water.</li>
      <li>Evaporated liquids become vapors: uranium solution gives <b>radioactive vapor</b>, ink gives <b>colored fog</b>, mercury gives <b>toxic vapor</b>, acid gives <b>acid air</b>.</li>
      <li><b>Acid air</b> corrodes wood, stone, ice and plants, and at the end of its life falls as <b>acid rain</b>.</li>
      <li><b>Fire</b> ignites oil, gasoline, alcohol, wood, plants and fungus. Water puts it out without evaporating.</li>
      <li><b>Methane</b> explodes on contact with fire. <b>Gunpowder</b> explodes with fire or lava.</li>
      <li><b>Uranium</b> emits radiation. <b>Radiation</b> kills nearby ants, fish, plants and fungus, and turns healthy cells into tumor cells.</li>
      <li><b>Uranium</b> dissolves slowly in acid and water, making a radioactive solution.</li>
      <li><b>Ewingella americana</b>, the game's anti-tumor drug, soaks into tissue and passes from cell to cell, turning tumor cells back into healthy ones. Sometimes it harms healthy cells.</li>
      <li><b>Healthy cells</b> grow slowly. <b>Tumor cells</b> divide faster, invade tissue and resist radiation.</li>
      <li><b>Seed</b> in water sprouts into a <b>plant</b>, which drinks water and grows.</li>
      <li><b>Ants</b> walk, eat seeds and plants, and multiply. <b>Fish</b> swim in water and die out of it.</li>
      <li><b>Fungus</b> spreads on wood, earth and plants, and burns.</li>
      <li><b>Ice</b> melts near fire or lava.</li>
    </ul>
  </section>

  <p class="hint" id="hint">Scorciatoie: Spazio pausa · S passo · C svuota · D scena demo · E gomma · 1–9 e 0 per i primi dieci elementi</p>
</div>

<script>
(() => {
  const W = 160, H = 100;
  const MIX_BASE = 99; // le miscele hanno id = 99 + maschera, con maschera da 2 a 255

  // Identificatori degli elementi
  const E = {
    EMPTY: 0, SAND: 1, WATER: 2, STONE: 3, WOOD: 4, OIL: 5, FIRE: 6, SMOKE: 7,
    LAVA: 8, ICE: 9, STEAM: 10, SEED: 11, PLANT: 12, ACID: 13, POWDER: 14,
    TERRA: 15, METANO: 16, MERCURIO: 17, VETRO: 18, URANIO: 19, RADIAZIONE: 20,
    FORMICA: 21, PESCE: 22, FUNGO: 23,
    ALCOOL: 24, BENZINA: 25, MIELE: 26, INCHIOSTRO: 27, SAPONE: 28, SOL_URANICA: 29, CELLULA: 30, TUMORE: 31, FARMACO: 32, VAP_RAD: 33, NEBBIA: 34, VAP_TOS: 35, ARIA_ACIDA: 36, ZETA: 37
  };

  // Tipo di movimento: 1 polvere, 2 liquido, 3 gas, 4 solido, 5 creatura
  const KP = 1, KL = 2, KG = 3, KS = 4, KC = 5;
  const EL = [
    { id: E.SAND,       name: 'Sabbia',           kind: KP, dens: 4,    color: [214, 180, 110] },
    { id: E.WATER,      name: 'Acqua',            kind: KL, dens: 3,    color: [58, 116, 214] },
    { id: E.STONE,      name: 'Pietra',           kind: KS, dens: 9,    color: [118, 118, 126] },
    { id: E.WOOD,       name: 'Legno',            kind: KS, dens: 9,    color: [122, 80, 42] },
    { id: E.OIL,        name: 'Olio',             kind: KL, dens: 2,    color: [88, 70, 34] },
    { id: E.FIRE,       name: 'Fuoco',            kind: KG, dens: 0.3,  color: [255, 138, 40] },
    { id: E.SMOKE,      name: 'Fumo',             kind: KG, dens: 0.5,  color: [96, 96, 104] },
    { id: E.LAVA,       name: 'Lava',             kind: KL, dens: 5,    color: [236, 82, 24] },
    { id: E.ICE,        name: 'Ghiaccio',         kind: KS, dens: 9,    color: [168, 224, 246] },
    { id: E.STEAM,      name: 'Vapore',           kind: KG, dens: 0.2,  color: [205, 214, 226] },
    { id: E.SEED,       name: 'Seme',             kind: KP, dens: 3.5,  color: [160, 124, 64] },
    { id: E.PLANT,      name: 'Pianta',           kind: KS, dens: 9,    color: [66, 176, 82] },
    { id: E.ACID,       name: 'Acido',            kind: KL, dens: 3.2,  color: [120, 236, 84] },
    { id: E.POWDER,     name: 'Polvere da sparo', kind: KP, dens: 4.2,  color: [70, 70, 74] },
    { id: E.TERRA,      name: 'Terra',            kind: KP, dens: 3.8,  color: [112, 80, 52] },
    { id: E.METANO,     name: 'Metano',           kind: KG, dens: 0.15, color: [150, 200, 255] },
    { id: E.MERCURIO,   name: 'Mercurio',         kind: KL, dens: 6,    color: [190, 190, 200] },
    { id: E.VETRO,      name: 'Vetro',            kind: KS, dens: 9,    color: [190, 235, 240] },
    { id: E.URANIO,     name: 'Uranio',           kind: KP, dens: 5,    color: [120, 140, 60] },
    { id: E.RADIAZIONE, name: 'Radiazione',       kind: KG, dens: 0.1,  color: [255, 236, 90] },
    { id: E.FORMICA,    name: 'Formica',          kind: KC, dens: 4,    color: [60, 40, 30] },
    { id: E.PESCE,      name: 'Pesce',            kind: KC, dens: 4,    color: [90, 200, 220] },
    { id: E.FUNGO,      name: 'Fungo',            kind: KS, dens: 9,    color: [200, 170, 230] },
    { id: E.ALCOOL,     name: 'Alcol',            kind: KL, dens: 2.5,  color: [200, 230, 240] },
    { id: E.BENZINA,    name: 'Benzina',          kind: KL, dens: 1.8,  color: [235, 220, 120] },
    { id: E.MIELE,      name: 'Miele',            kind: KL, dens: 3.6,  color: [230, 160, 40] },
    { id: E.INCHIOSTRO, name: 'Inchiostro',       kind: KL, dens: 3.1,  color: [30, 40, 120] },
    { id: E.SAPONE,     name: 'Sapone',           kind: KL, dens: 2.4,  color: [250, 240, 210] },
    { id: E.SOL_URANICA, name: 'Soluzione uranica', kind: KL, dens: 3.5, color: [150, 240, 90] },
    { id: E.CELLULA,    name: 'Cellule sane',     kind: KS, dens: 9,    color: [236, 170, 170] },
    { id: E.TUMORE,     name: 'Cellule tumorali', kind: KS, dens: 9,    color: [110, 20, 60] },
    { id: E.FARMACO,    name: 'Ewingella americana', kind: KL, dens: 2.8, color: [120, 230, 200] },
    { id: E.VAP_RAD,    name: 'Vapore radioattivo', kind: KG, dens: 0.2,  color: [190, 255, 120] },
    { id: E.NEBBIA,     name: 'Nebbia colorata',    kind: KG, dens: 0.25, color: [90, 120, 220] },
    { id: E.VAP_TOS,    name: 'Vapore tossico',     kind: KG, dens: 0.22, color: [170, 90, 210] },
    { id: E.ARIA_ACIDA,  name: 'Aria acida',         kind: KG, dens: 0.22, color: [200, 240, 90] },
    { id: E.ZETA, name: 'Cristallo Zeta', kind: KP, dens: 5, color: [170, 120, 255] },
  ];

  const KIND = new Uint8Array(1024);
  const DENS = new Float32Array(1024);
  const COL = new Array(1024);
  for (const e of EL) { KIND[e.id] = e.kind; DENS[e.id] = e.dens; COL[e.id] = e.color; }

  // Maschere dei liquidi miscibili: ogni bit è un componente
  const BIT = new Uint16Array(40); // Uint8 perderebbe il bit 256 della soluzione uranica
  const PURE_OF_BIT = new Uint8Array(512);
  const LIQ_BITS = [
    [E.WATER, 1], [E.ACID, 2], [E.ALCOOL, 4], [E.MIELE, 8],
    [E.INCHIOSTRO, 16], [E.SAPONE, 32], [E.OIL, 64], [E.BENZINA, 128], [E.SOL_URANICA, 256]
  ];
  for (const [id, b] of LIQ_BITS) { BIT[id] = b; PURE_OF_BIT[b] = id; }
  const POLAR = 1 | 2 | 4 | 8 | 16 | 256; // acqua, acido, alcol, miele, inchiostro, soluzione uranica
  const APOLAR = 64 | 128;            // olio, benzina
  const SAPONE_B = 32;                // emulsionante
  const FLAM = 4 | 64 | 128;          // alcol, olio, benzina
  const ACIDB = 2;
  const VISC = 8;                     // miele
  const WATERB = 1;
  const RADB = 256;                   // radioattività: soluzione uranica

  const maskOf = (t) => (t >= 100 ? t - MIX_BASE : BIT[t]);
  const idOf = (m) => ((m & (m - 1)) === 0 ? PURE_OF_BIT[m] : MIX_BASE + m);
  const compat = (m) => !((m & POLAR) && (m & APOLAR)) || (m & SAPONE_B) !== 0;

  // Proprietà delle miscele: media dei componenti
  for (let m = 2; m < 512; m++) {
    if (m & (m - 1)) {
      let n = 0, d = 0, r = 0, g = 0, b = 0;
      for (let k = 0; k < 9; k++) {
        if (!(m & (1 << k))) continue;
        const id = PURE_OF_BIT[1 << k];
        n++; d += DENS[id];
        r += COL[id][0]; g += COL[id][1]; b += COL[id][2];
      }
      const id = MIX_BASE + m;
      KIND[id] = KL;
      DENS[id] = d / n;
      COL[id] = [Math.round(r / n), Math.round(g / n), Math.round(b / n)];
    }
  }

  const N4 = [[1, 0], [-1, 0], [0, 1], [0, -1]];

  const cells = new Uint16Array(W * H);
  const life = new Uint8Array(W * H);
  const stamp = new Uint32Array(W * H);
  // temperatura per cella (gradi), ambiente 20; tmp serve alla diffusione del calore
  const temp = new Int16Array(W * H).fill(20);
  const tmp = new Int16Array(W * H);
  const TEMP0 = { [E.FIRE]: 600, [E.LAVA]: 1000, [E.STEAM]: 110, [E.ICE]: -5 };
  const HEAT = 1000, COLD = 1001; // pennelli termici (non sono elementi)
  let frame = 1;

  const inb = (x, y) => x >= 0 && x < W && y >= 0 && y < H;
  const hasWater = (t) => (maskOf(t) & WATERB) !== 0;

  function lifeFor(t) {
    if (t === E.FIRE) return 25 + ((Math.random() * 45) | 0);
    if (t === E.SMOKE) return 90 + ((Math.random() * 120) | 0);
    if (t === E.STEAM) return 120 + ((Math.random() * 160) | 0);
    if (t === E.RADIAZIONE) return 40 + ((Math.random() * 60) | 0);
    if (t === E.FARMACO) return 120 + ((Math.random() * 120) | 0);
    if (t === E.VAP_RAD) return 90 + ((Math.random() * 110) | 0);
    if (t === E.NEBBIA) return 80 + ((Math.random() * 120) | 0);
    if (t === E.VAP_TOS) return 80 + ((Math.random() * 120) | 0);
    if (t === E.ARIA_ACIDA) return 80 + ((Math.random() * 120) | 0);
    return 0;
  }

  function spawn(i, t) {
    cells[i] = t;
    temp[i] = TEMP0[t] ?? 20;
    life[i] = lifeFor(t);
    stamp[i] = frame;
  }

  function swap(a, b) {
    const t = cells[a]; cells[a] = cells[b]; cells[b] = t;
    const l = life[a]; life[a] = life[b]; life[b] = l;
    const tp = temp[a]; temp[a] = temp[b]; temp[b] = tp;
    stamp[a] = frame; stamp[b] = frame;
  }

  // Può il materiale t entrare nella cella j scambiandosi con ciò che c'è?
  function canMove(t, j) {
    const tt = cells[j];
    if (tt === 0) return true;
    const k = KIND[tt];
    if (k === KS || k === KP || k === KC) return false;
    return DENS[tt] < DENS[t];
  }

  function explode(cx, cy, r) {
    for (let dy = -r; dy <= r; dy++) {
      for (let dx = -r; dx <= r; dx++) {
        if (dx * dx + dy * dy > r * r) continue;
        const nx = cx + dx, ny = cy + dy;
        if (!inb(nx, ny)) continue;
        const n = nx + ny * W;
        if (cells[n] === E.STONE) continue;
        spawn(n, Math.random() < 0.6 ? E.FIRE : E.SMOKE);
      }
    }
  }

  // Miscelazione: due liquidi compatibili, a contatto, si fondono in una miscela
  function mixLiquids(x, y, i, t) {
    const mA = maskOf(t);
    if (mA === 0) return false;
    for (const [dx, dy] of N4) {
      const nx = x + dx, ny = y + dy;
      if (!inb(nx, ny)) continue;
      const n = nx + ny * W, tn = cells[n];
      if (KIND[tn] !== KL) continue;
      const mB = maskOf(tn);
      if (mB === 0 || mB === mA) continue;
      const u = mA | mB;
      if (!compat(u)) continue;
      if (Math.random() < 0.06) {
        const id = idOf(u);
        cells[i] = id; cells[n] = id;
        stamp[i] = frame; stamp[n] = frame;
        return true;
      }
    }
    return false;
  }

  // Evaporazione: tutta l'acqua connessa alla cella di contatto diventa vapore
  function evaporateWater(sx, sy) {
    const seen = new Uint8Array(W * H);
    const stack = [sx + sy * W];
    while (stack.length) {
      const idx = stack.pop();
      if (seen[idx]) continue;
      seen[idx] = 1;
      const t = cells[idx];
      if (!(KIND[t] === KL && hasWater(t))) continue;
      spawn(idx, E.STEAM);
      const x = idx % W, y = (idx - x) / W;
      for (const [dx, dy] of N4) {
        const nx = x + dx, ny = y + dy;
        if (inb(nx, ny)) stack.push(nx + ny * W);
      }
    }
  }

  // Il farmaco si diffonde nel tessuto di cellula in cellula: life[] di una cellula
  // del tessuto misura quanto farmaco ha dentro. Restituisce true se la cella è cambiata.
  function tissueInfusion(x, y, i, t) {
    if (life[i] > 0) {
      life[i]--;
      for (const [dx, dy] of N4) {
        const nx = x + dx, ny = y + dy;
        if (!inb(nx, ny)) continue;
        const n = nx + ny * W, tn = cells[n];
        if ((tn === E.CELLULA || tn === E.TUMORE) && life[n] < life[i] - 1 && Math.random() < 0.25) life[n] = life[i] - 1;
      }
    }
    if (t === E.TUMORE && life[i] > 0 && Math.random() < 0.08) { spawn(i, E.CELLULA); return true; }
    return false;
  }

  // Acido (puro o diluito): scioglie i materiali solidi vicini
  function acidReact(x, y) {
    for (const [dx, dy] of N4) {
      const nx = x + dx, ny = y + dy;
      if (!inb(nx, ny)) continue;
      const n = nx + ny * W, tn = cells[n];
      const dissolvable = tn === E.STONE || tn === E.WOOD || tn === E.SAND || tn === E.ICE ||
                          tn === E.PLANT || tn === E.SEED || tn === E.TERRA || tn === E.FUNGO ||
                          tn === E.CELLULA || tn === E.TUMORE;
      if (dissolvable && Math.random() < 0.03) { cells[n] = 0; life[n] = 0; }
    }
    return false;
  }

  // Vapore prodotto dalla lava a contatto con un liquido
  function vaporOf(tn) {
    if (maskOf(tn) & RADB) return E.VAP_RAD;
    if (tn === E.INCHIOSTRO || (maskOf(tn) & 16)) return E.NEBBIA;
    if (tn === E.MERCURIO) return E.VAP_TOS;
    if (tn === E.ACID || (maskOf(tn) & ACIDB)) return E.ARIA_ACIDA;
    return E.STEAM;
  }

  // Reazioni tra vicini. Restituisce true se la cella i ha cambiato o perso il suo ruolo.
  function react(x, y, i, t) {
    if (KIND[t] === KL) {
      // il farmaco riporta le cellule tumorali vicine a cellule sane, poi si esaurisce
      if (t === E.FARMACO) {
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const n = nx + ny * W;
          if (cells[n] === E.TUMORE && Math.random() < 0.15) spawn(n, E.CELLULA);
          // il farmaco impregna il tessuto a contatto, da cui poi si diffonde dentro
          if ((cells[n] === E.CELLULA || cells[n] === E.TUMORE) && life[n] < 40) life[n] = 40;
        }
      }
      // le soluzioni radioattive emettono radiazione nelle celle libere vicine
      if (maskOf(t) & RADB) {
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const n = nx + ny * W;
          if (cells[n] === 0 && Math.random() < 0.03) spawn(n, E.RADIAZIONE);
        }
      }
      if (mixLiquids(x, y, i, t)) return true;
      if ((maskOf(t) & ACIDB) && acidReact(x, y)) return true;
    }
    switch (t) {
      case E.FIRE: {
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const n = nx + ny * W, tn = cells[n];
          // il fuoco a contatto con l'acqua si spegne, ma l'acqua non evapora
          if (hasWater(tn) && KIND[tn] === KL && Math.random() < 0.3) { spawn(i, E.EMPTY); return true; }
          if (tn === E.POWDER || tn === E.METANO) { explode(nx, ny, tn === E.POWDER ? 5 : 4); return true; }
          if (tn === E.WOOD && Math.random() < 0.05) spawn(n, E.FIRE);
          else if (((maskOf(tn) & FLAM) || tn === E.PLANT || tn === E.FUNGO) && Math.random() < 0.12) spawn(n, E.FIRE);
          else if ((tn === E.FORMICA || tn === E.PESCE) && Math.random() < 0.3) spawn(n, E.SMOKE);
        }
        return false;
      }
      case E.LAVA: {
        // il fronte di raffreddamento avanza gradualmente nella lava (life[] = 1 se raffreddandosi)
        if (life[i] > 0 && Math.random() < 0.08) {
          spawn(i, E.STONE);
          for (const [dx, dy] of N4) {
            const nx = x + dx, ny = y + dy;
            if (!inb(nx, ny)) continue;
            const n = nx + ny * W;
            if (cells[n] === E.LAVA && Math.random() < 0.5) life[n] = 1;
          }
          return true;
        }
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const n = nx + ny * W, tn = cells[n];
          // ogni acqua a contatto evapora subito; la lava si solidifica in un blocco
          if (hasWater(tn)) { evaporateWater(nx, ny); life[i] = 1; }
          // la lava fa evaporare tutti gli altri liquidi a contatto
          else if (KIND[tn] === KL && tn !== E.LAVA && Math.random() < 0.1) spawn(n, vaporOf(tn));
          if (tn === E.POWDER) { explode(nx, ny, 5); return true; }
          if ((tn === E.WOOD || tn === E.PLANT || tn === E.SEED || tn === E.FUNGO || (maskOf(tn) & FLAM)) && Math.random() < 0.1) spawn(n, E.FIRE);
          else if (tn === E.ICE && Math.random() < 0.1) spawn(n, E.WATER);
          else if (tn === E.SAND && Math.random() < 0.03) spawn(n, E.VETRO);
          else if ((tn === E.FORMICA || tn === E.PESCE) && Math.random() < 0.3) spawn(n, E.SMOKE);
        }
        return false;
      }
      case E.ICE: {
        // il ghiaccio prodotto dal cristallo Zeta (life[] = 1) congela l'acqua vicina, passo dopo passo
        if (life[i] > 0) {
          for (const [dx, dy] of N4) {
            const nx = x + dx, ny = y + dy;
            if (!inb(nx, ny)) continue;
            const n = nx + ny * W;
            if (cells[n] === E.WATER && Math.random() < 0.15) { spawn(n, E.ICE); life[n] = 1; }
          }
        }
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const tn = cells[nx + ny * W];
          if ((tn === E.FIRE || tn === E.LAVA) && Math.random() < 0.03) { spawn(i, E.WATER); return true; }
        }
        return false;
      }
      case E.POWDER: {
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const tn = cells[nx + ny * W];
          if (tn === E.FIRE || tn === E.LAVA) { explode(x, y, 5); return true; }
        }
        return false;
      }
      case E.METANO: {
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          if (cells[nx + ny * W] === E.FIRE) { explode(x, y, 4); return true; }
        }
        return false;
      }
      case E.URANIO: {
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const n = nx + ny * W, tn = cells[n];
          // l'uranio si scioglie nell'acido e, più lentamente, nell'acqua
          if (KIND[tn] === KL && (maskOf(tn) & ACIDB) && Math.random() < 0.04) { spawn(i, idOf(ACIDB | RADB)); return true; }
          if (KIND[tn] === KL && (maskOf(tn) & WATERB) && Math.random() < 0.01) { spawn(i, E.SOL_URANICA); return true; }
          if (cells[n] === 0 && Math.random() < 0.03) spawn(n, E.RADIAZIONE);
        }
        return false;
      }
      case E.RADIAZIONE: {
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const n = nx + ny * W, tn = cells[n];
          if ((tn === E.FORMICA || tn === E.PESCE) && Math.random() < 0.05) { cells[n] = 0; life[n] = 0; }
          else if ((tn === E.PLANT || tn === E.FUNGO || tn === E.SEED) && Math.random() < 0.02) { cells[n] = 0; life[n] = 0; }
          else if (tn === E.CELLULA && Math.random() < 0.01) { cells[n] = 0; life[n] = 0; }
        }
        return false;
      }
      case E.CELLULA: {
        if (tissueInfusion(x, y, i, E.CELLULA)) return true;
        let rad = 0, hot = false;
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const tn = cells[nx + ny * W];
          if (tn === E.RADIAZIONE) rad++;
          else if (tn === E.FIRE || tn === E.LAVA) hot = true;
        }
        // effetti collaterali del farmaco: raramente danneggia il tessuto sano
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (inb(nx, ny) && cells[nx + ny * W] === E.FARMACO && Math.random() < 0.003) { cells[i] = 0; life[i] = 0; return true; }
        }
        if (hot && Math.random() < 0.1) { spawn(i, E.SMOKE); return true; }
        // la radiazione può danneggiare il DNA: la cellula sana diventa tumorale
        if (rad && Math.random() < 0.02 * rad) { spawn(i, E.TUMORE); return true; }
        // crescita lenta del tessuto sano
        if (Math.random() < 0.004) {
          const [gx, gy] = N4[(Math.random() * 4) | 0];
          const ux = x + gx, uy = y + gy;
          if (inb(ux, uy) && cells[ux + uy * W] === 0) spawn(ux + uy * W, E.CELLULA);
        }
        return false;
      }
      case E.TUMORE: {
        if (tissueInfusion(x, y, i, E.TUMORE)) return true;
        let rad = 0, hot = false;
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const tn = cells[nx + ny * W];
          if (tn === E.RADIAZIONE) rad++;
          else if (tn === E.FIRE || tn === E.LAVA) hot = true;
        }
        if (hot && Math.random() < 0.3) { spawn(i, E.FIRE); return true; }
        // dosi molto alte uccidono anche parte dei tumori
        if (rad >= 2 && Math.random() < 0.02) { cells[i] = 0; life[i] = 0; return true; }
        // divisione: invade lo spazio libero e il tessuto sano vicino
        const [gx, gy] = N4[(Math.random() * 4) | 0];
        const ux = x + gx, uy = y + gy;
        if (inb(ux, uy)) {
          const u = ux + uy * W, tu = cells[u];
          if (tu === 0 && Math.random() < 0.05) spawn(u, E.TUMORE);
          else if (tu === E.CELLULA && Math.random() < 0.03) spawn(u, E.TUMORE);
        }
        return false;
      }
      case E.VAP_RAD: {
        // il vapore radioattivo irradia le celle vicine e uccide piccole creature
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const n = nx + ny * W, tn = cells[n];
          if (tn === 0 && Math.random() < 0.04) spawn(n, E.RADIAZIONE);
          else if ((tn === E.FORMICA || tn === E.PESCE) && Math.random() < 0.05) { cells[n] = 0; life[n] = 0; }
        }
        return false;
      }
      case E.ZETA: {
        // il cristallo Zeta congela l'acqua a contatto
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const n = nx + ny * W;
          if (cells[n] === E.WATER && Math.random() < 0.2) { spawn(n, E.ICE); life[n] = 1; }
        }
        return false;
      }
      case E.ARIA_ACIDA: {
        // l'aria acida corrode oggetti, piante e piccole creature vicine
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const n = nx + ny * W, tn = cells[n];
          if ((tn === E.PLANT || tn === E.SEED || tn === E.FUNGO || tn === E.FORMICA || tn === E.PESCE) && Math.random() < 0.04) { cells[n] = 0; life[n] = 0; }
          else if ((tn === E.STONE || tn === E.WOOD || tn === E.ICE || tn === E.TERRA || tn === E.VETRO) && Math.random() < 0.01) { cells[n] = 0; life[n] = 0; }
        }
        return false;
      }
      case E.VAP_TOS: {
        // il vapore tossico uccide le creature e le piante vicine
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const n = nx + ny * W, tn = cells[n];
          if ((tn === E.FORMICA || tn === E.PESCE || tn === E.PLANT || tn === E.SEED || tn === E.FUNGO) && Math.random() < 0.05) { cells[n] = 0; life[n] = 0; }
        }
        return false;
      }
      case E.FUNGO: {
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const n = nx + ny * W, tn = cells[n];
          if (tn === E.FIRE && Math.random() < 0.15) { spawn(i, E.FIRE); return true; }
          if ((tn === E.WOOD || tn === E.TERRA || tn === E.PLANT) && Math.random() < 0.01) spawn(n, E.FUNGO);
        }
        return false;
      }
      case E.SEED: {
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          if (cells[nx + ny * W] === E.WATER) { spawn(i, E.PLANT); return true; }
        }
        return false;
      }
      case E.PLANT: {
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const n = nx + ny * W;
          if (hasWater(cells[n]) && KIND[cells[n]] === KL && Math.random() < 0.04) {
            cells[n] = 0; life[n] = 0;
            const [gx, gy] = N4[(Math.random() * 4) | 0];
            const ux = x + gx, uy = y + gy;
            if (inb(ux, uy) && cells[ux + uy * W] === 0) spawn(ux + uy * W, E.PLANT);
            return true;
          }
        }
        return false;
      }
      case E.FORMICA: {
        let hot = false, rad = false, wet = false;
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const n = nx + ny * W, tn = cells[n];
          if (tn === E.FIRE || tn === E.LAVA) hot = true;
          else if (tn === E.RADIAZIONE) rad = true;
          else if (hasWater(tn) && KIND[tn] === KL) wet = true;
          else if (tn === E.SEED || tn === E.PLANT || tn === E.FUNGO) {
            if (Math.random() < 0.03) {
              cells[n] = 0; life[n] = 0;
              if (Math.random() < 0.3) {
                const [gx, gy] = N4[(Math.random() * 4) | 0];
                const ux = x + gx, uy = y + gy;
                if (inb(ux, uy) && cells[ux + uy * W] === 0) spawn(ux + uy * W, E.FORMICA);
              }
            }
          }
        }
        if (hot || rad || (wet && Math.random() < 0.03)) { spawn(i, E.SMOKE); return true; }
        return false;
      }
      case E.PESCE: {
        let water = false, hot = false, rad = false;
        for (const [dx, dy] of N4) {
          const nx = x + dx, ny = y + dy;
          if (!inb(nx, ny)) continue;
          const tn = cells[nx + ny * W];
          if (hasWater(tn) && KIND[tn] === KL) water = true;
          else if (tn === E.FIRE || tn === E.LAVA) hot = true;
          else if (tn === E.RADIAZIONE) rad = true;
        }
        if (hot || rad || (!water && Math.random() < 0.03)) { spawn(i, 0); return true; }
        return false;
      }
      default:
        return false;
    }
  }

  function movePowder(x, y, i, t) {
    if (y + 1 < H && canMove(t, i + W)) { swap(i, i + W); return; }
    const d = Math.random() < 0.5 ? 1 : -1;
    if (y + 1 < H) {
      if (inb(x + d, y + 1) && canMove(t, i + d + W)) { swap(i, i + d + W); return; }
      if (inb(x - d, y + 1) && canMove(t, i - d + W)) { swap(i, i - d + W); }
    }
  }

  function moveLiquid(x, y, i, t) {
    // il miele è viscoso: scorre solo una volta su più
    if ((maskOf(t) & VISC) && Math.random() < 0.6) return;
    if (y + 1 < H && canMove(t, i + W)) { swap(i, i + W); return; }
    const d = Math.random() < 0.5 ? 1 : -1;
    if (y + 1 < H) {
      if (inb(x + d, y + 1) && canMove(t, i + d + W)) { swap(i, i + d + W); return; }
      if (inb(x - d, y + 1) && canMove(t, i - d + W)) { swap(i, i - d + W); return; }
    }
    // scorrimento laterale: va il più lontano possibile, fino a 4 celle
    for (const dir of [d, -d]) {
      let best = -1;
      for (let k = 1; k <= 4; k++) {
        const nx = x + dir * k;
        if (!inb(nx, y)) break;
        const j = nx + y * W;
        if (!canMove(t, j)) break;
        best = j;
      }
      if (best >= 0) { swap(i, best); return; }
    }
  }

  function moveGas(x, y, i, t) {
    const d = Math.random() < 0.5 ? 1 : -1;
    const cand = Math.random() < 0.35
      ? [[d, -1], [d, 0], [-d, -1], [0, -1]]
      : [[0, -1], [d, -1], [-d, -1], [d, 0], [-d, 0]];
    for (const [dx, dy] of cand) {
      const nx = x + dx, ny = y + dy;
      if (!inb(nx, ny)) continue;
      const j = nx + ny * W;
      if (canMove(t, j)) { swap(i, j); return; }
    }
  }

  // Formiche: cadono, camminano sulle superfici, salgono un gradino
  function moveFormica(x, y, i) {
    if (y + 1 < H && cells[i + W] === 0) { swap(i, i + W); return; }
    const d = Math.random() < 0.5 ? 1 : -1;
    const nx = x + d;
    if (!inb(nx, y)) return;
    const j = nx + y * W;
    if (cells[j] === 0) { swap(i, j); return; }
    if (y - 1 >= 0 && cells[j] !== 0 && cells[nx + (y - 1) * W] === 0 && cells[x + (y - 1) * W] === 0) {
      swap(i, nx + (y - 1) * W);
    }
  }

  // Pesci: nuotano nell'acqua e nelle miscele acquose, cadono fuori da esse
  function movePesce(x, y, i) {
    if (y + 1 < H && cells[i + W] === 0) { swap(i, i + W); return; }
    const [dx, dy] = N4[(Math.random() * 4) | 0];
    const nx = x + dx, ny = y + dy;
    if (!inb(nx, ny)) return;
    const j = nx + ny * W;
    if (hasWater(cells[j]) && KIND[cells[j]] === KL) swap(i, j);
  }

  function update(x, y) {
    const i = x + y * W;
    let t = cells[i];
    if (t === 0 || stamp[i] === frame) return;

    // invecchiamento: fuoco, fumo, vapore e radiazione finiscono
    if (t === E.FIRE || t === E.SMOKE || t === E.STEAM || t === E.RADIAZIONE || t === E.FARMACO ||
        t === E.VAP_RAD || t === E.NEBBIA || t === E.VAP_TOS || t === E.ARIA_ACIDA) {
      if (life[i] > 0) life[i]--;
      if (life[i] === 0) {
        if (t === E.FIRE) spawn(i, Math.random() < 0.35 ? E.SMOKE : E.EMPTY);
        else if (t === E.STEAM) spawn(i, Math.random() < 0.4 ? E.WATER : E.EMPTY);
        // l'aria acida a fine vita ricade come pioggia acida
        else if (t === E.ARIA_ACIDA) spawn(i, Math.random() < 0.4 ? E.ACID : E.EMPTY);
        else cells[i] = 0;
        stamp[i] = frame;
        return;
      }
    }

    // cambi di stato guidati dalla temperatura
    const T = temp[i];
    if (t === E.WATER && T >= 100) { spawn(i, E.STEAM); return; }
    if (t === E.WATER && T <= -2) { spawn(i, E.ICE); return; }
    if (t === E.ICE && T >= 5) { spawn(i, E.WATER); return; }
    if (t === E.STEAM && T < 60 && Math.random() < 0.05) { spawn(i, E.WATER); return; }
    if (t === E.WOOD && T >= 300 && Math.random() < 0.05) { spawn(i, E.FIRE); return; }

    if (react(x, y, i, t)) return;

    t = cells[i];
    if (t === 0) return;
    switch (KIND[t]) {
      case KP: movePowder(x, y, i, t); break;
      case KL: moveLiquid(x, y, i, t); break;
      case KG: moveGas(x, y, i, t); break;
      case KC:
        if (t === E.FORMICA) moveFormica(x, y, i);
        else movePesce(x, y, i);
        break;
      default: break;
    }
  }

  // Diffusione del calore: ogni cella tende alla media dei vicini, e lentamente torna a 20 gradi
  function diffuseHeat() {
    for (let y = 0; y < H; y++) {
      for (let x = 0; x < W; x++) {
        const i = x + y * W, t = temp[i];
        let sum = 0, c = 0;
        if (x > 0) { sum += temp[i - 1]; c++; }
        if (x < W - 1) { sum += temp[i + 1]; c++; }
        if (y > 0) { sum += temp[i - W]; c++; }
        if (y < H - 1) { sum += temp[i + W]; c++; }
        tmp[i] = Math.round(t + (sum / c - t) * 0.08 + (20 - t) * 0.002);
      }
    }
    temp.set(tmp);
  }

  function step() {
    frame++;
    diffuseHeat();
    for (let y = H - 1; y >= 0; y--) {
      const left = Math.random() < 0.5;
      for (let k = 0; k < W; k++) {
        update(left ? k : W - 1 - k, y);
      }
    }
  }

  // Pennello
  let brush = E.SAND;
  let brushR = 4;

  function paint(cx, cy, el, r) {
    if (el === HEAT || el === COLD) {
      // il pennello termico cambia la temperatura delle celle, vuote o piene
      const d = el === HEAT ? 12 : -12;
      for (let dy = -r; dy <= r; dy++) {
        for (let dx = -r; dx <= r; dx++) {
          if (dx * dx + dy * dy > r * r + 0.5) continue;
          const nx = cx + dx, ny = cy + dy;
          if (!inb(nx, ny)) continue;
          const n = nx + ny * W;
          temp[n] = Math.max(-273, Math.min(2000, temp[n] + d));
        }
      }
      return;
    }
    const erase = el === 0;
    let density = 0.75;
    if (erase) density = 1;
    else if (KIND[el] === KS) density = 1;
    else if (KIND[el] === KC) density = 0.15;
    for (let dy = -r; dy <= r; dy++) {
      for (let dx = -r; dx <= r; dx++) {
        if (dx * dx + dy * dy > r * r + 0.5) continue;
        const nx = cx + dx, ny = cy + dy;
        if (!inb(nx, ny)) continue;
        const n = nx + ny * W;
        if (erase) { cells[n] = 0; life[n] = 0; }
        else if (cells[n] === 0 && Math.random() < density) spawn(n, el);
      }
    }
  }

  function paintLine(x0, y0, x1, y1) {
    const n = Math.max(Math.abs(x1 - x0), Math.abs(y1 - y0));
    for (let s = 0; s <= n; s++) {
      const x = Math.round(x0 + (x1 - x0) * (n ? s / n : 0));
      const y = Math.round(y0 + (y1 - y0) * (n ? s / n : 0));
      paint(x, y, brush, brushR);
    }
  }

  // Scena demo
  function put(x, y, t) { if (inb(x, y)) spawn(x + y * W, t); }
  function rect(x1, y1, x2, y2, t) {
    for (let y = y1; y <= y2; y++) for (let x = x1; x <= x2; x++) put(x, y, t);
  }
  function fillRandom(x1, y1, x2, y2, t, p) {
    for (let y = y1; y <= y2; y++) for (let x = x1; x <= x2; x++) if (Math.random() < p) put(x, y, t);
  }

  function clearAll() {
    cells.fill(0); life.fill(0); temp.fill(20);
  }

  function buildDemo() {
    clearAll();
    const ground = (x) => 92 + Math.round(Math.sin(x * 0.05) * 2 + Math.sin(x * 0.13) * 1.5);
    for (let x = 0; x < W; x++) for (let y = ground(x); y < H; y++) put(x, y, E.STONE);
    // vasca con pareti, acqua, olio sopra e pesci dentro
    rect(18, 74, 20, 91, E.STONE);
    rect(50, 74, 52, 91, E.STONE);
    rect(21, 80, 49, 89, E.WATER);
    rect(21, 76, 49, 77, E.OIL);
    put(30, 84, E.PESCE); put(38, 85, E.PESCE); put(44, 83, E.PESCE);
    // provetta a strati di liquidi miscibili, con gocce di sapone e inchiostro
    rect(4, 58, 5, 79, E.STONE);
    rect(15, 58, 16, 79, E.STONE);
    rect(4, 79, 16, 79, E.STONE);
    rect(6, 76, 14, 78, E.MIELE);
    rect(6, 71, 14, 75, E.WATER);
    rect(6, 66, 14, 70, E.ALCOOL);
    rect(6, 62, 14, 65, E.BENZINA);
    put(10, 56, E.SAPONE);
    put(12, 54, E.INCHIOSTRO);
    // mucchio di sabbia che cade e uno strato di terra accanto
    fillRandom(58, 48, 74, 62, E.SAND, 0.85);
    fillRandom(24, 84, 34, 89, E.TERRA, 0.9);
    // rubinetto d'acqua sopra la sabbia
    fillRandom(60, 30, 66, 36, E.WATER, 0.8);
    // semi nel terreno e una formica
    fillRandom(40, 46, 50, 52, E.SEED, 0.4);
    put(60, ground(60) - 1, E.FORMICA); put(63, ground(63) - 1, E.FORMICA);
    // torre di legno con fungo sul lato e una scintilla
    rect(112, 70, 116, 89, E.WOOD);
    fillRandom(111, 72, 111, 89, E.FUNGO, 0.5);
    put(108, 88, E.FIRE);
    // ghiaccio sospeso
    rect(80, 58, 92, 62, E.ICE);
    // acido sul sasso
    fillRandom(96, 46, 100, 56, E.ACID, 0.8);
    // pozza di lava con polvere da sparo accanto
    rect(140, 80, 147, 86, E.LAVA);
    fillRandom(150, 84, 155, 89, E.POWDER, 0.7);
    // uranio con la sua nube di radiazione
    // tessuto sano intorno alla sorgente, con qualche cellula già tumorale
    fillRandom(118, 78, 138, 89, E.CELLULA, 0.85);
    put(134, 81, E.TUMORE); put(135, 82, E.TUMORE);
    // un tumore interno, lontano dalla superficie
    put(132, 87, E.TUMORE);
    // una pioggia di farmaco antitumorale sul tessuto
    fillRandom(122, 66, 134, 70, E.FARMACO, 0.5);
    fillRandom(126, 85, 130, 89, E.URANIO, 0.7);
    // uranio che cade sull'acido: si scioglie e fa una soluzione radioattiva
    fillRandom(94, 82, 99, 86, E.URANIO, 0.5);
    // campo di prova: oggetti che prendono fuoco, un po' d'acqua che non evapora
    rect(80, 85, 83, 91, E.WOOD);
    fillRandom(84, 86, 87, 90, E.PLANT, 0.5);
    put(81, 84, E.FUNGO);
    rect(89, 86, 91, 87, E.OIL);
    fillRandom(76, 88, 78, 90, E.WATER, 0.9);
    put(79, 88, E.FIRE);
    // una goccia di mercurio che affonda nell'acqua
    put(40, 60, E.MERCURIO);
  }

  // Interfaccia
  const canvas = document.getElementById('view');
  const ctx = canvas.getContext('2d');
  const img = ctx.createImageData(W, H);
  const data = img.data;

  let running = true;
  let pendingStep = false;
  let stepsPerFrame = 2;
  let tick = 0;

  // Lingua e nomi degli elementi
  const I18N = {
    it: { ttl: 'MLAB', sub: 'Un sandbox a celle: ogni granello, goccia, fiamma e creatura segue le sue regole. Trascina sulla scena per disegnare.', pause: 'Pausa', resume: 'Riprendi', step: 'Passo', clear: 'Svuota', lblBrush: 'Pennello', lblSpeed: 'Velocità', lblMix: 'Celle in miscela', legendTitle: 'Elementi', rulesTitle: 'Come reagiscono', hint: 'Scorciatoie: Spazio pausa · S passo · C svuota · E gomma · 1–9 e 0 per i primi dieci elementi', settings: 'Impostazioni', language: 'Lingua', codePanel: 'Pannello codice', codeBtn: 'Inserisci', codePh: 'Inserisci un codice', codeBad: 'Codice non valido.', codeOk: 'Materiale sbloccato: Cristallo Zeta.', codeAlready: 'Il materiale è già sbloccato.', heat: 'Calore', cold: 'Freddo' },
    en: { ttl: 'MLAB', sub: 'A cell sandbox: every grain, drop, flame and creature follows its rules. Drag on the scene to draw.', pause: 'Pause', resume: 'Resume', step: 'Step', clear: 'Clear', lblBrush: 'Brush', lblSpeed: 'Speed', lblMix: 'Mixture cells', legendTitle: 'Elements', rulesTitle: 'How they react', hint: 'Shortcuts: Space pause · S step · C clear · E eraser · 1–9 and 0 for the first ten elements', settings: 'Settings', language: 'Language', codePanel: 'Code panel', codeBtn: 'Enter', codePh: 'Enter a code', codeBad: 'Invalid code.', codeOk: 'Material unlocked: Zeta Crystal.', codeAlready: 'The material is already unlocked.', heat: 'Heat', cold: 'Cold' }
  };
  const EN_NAMES = { 0: 'Eraser', 1: 'Sand', 2: 'Water', 3: 'Stone', 4: 'Wood', 5: 'Oil', 6: 'Fire', 7: 'Smoke', 8: 'Lava', 9: 'Ice', 10: 'Steam', 11: 'Seed', 12: 'Plant', 13: 'Acid', 14: 'Gunpowder', 15: 'Earth', 16: 'Methane', 17: 'Mercury', 18: 'Glass', 19: 'Uranium', 20: 'Radiation', 21: 'Ant', 22: 'Fish', 23: 'Fungus', 24: 'Alcohol', 25: 'Gasoline', 26: 'Honey', 27: 'Ink', 28: 'Soap', 29: 'Uranium solution', 30: 'Healthy cells', 31: 'Tumor cells', 32: 'Ewingella americana', 33: 'Radioactive vapor', 34: 'Colored fog', 35: 'Toxic vapor', 36: 'Acid air', 37: 'Zeta Crystal' };
  const ITN = { 0: 'Gomma' };
  for (const e of EL) ITN[e.id] = e.name;
  const names = {};
  const heatBtn = document.getElementById('heatBtn');
  const coldBtn = document.getElementById('coldBtn');
  let unlocked = false;
  const getLang = () => { try { return localStorage.getItem('lab-lang') === 'en' ? 'en' : 'it'; } catch (e) { return 'it'; } };
  const setLang = (l) => { try { localStorage.setItem('lab-lang', l); } catch (e) { /* memoria non disponibile */ } };
  const elName = (id, l) => (l === 'en' ? (EN_NAMES[id] || '') : (ITN[id] || ''));
  function applyLang(l) {
    const D = I18N[l] || I18N.it;
    const set = (id, txt) => { const el = document.getElementById(id); if (el) el.textContent = txt; };
    document.documentElement.dataset.lang = l;
    document.documentElement.lang = l;
    set('ttl', D.ttl); set('sub', D.sub); set('step', D.step); set('clear', D.clear);
    set('lblBrush', D.lblBrush); set('lblSpeed', D.lblSpeed); set('lblMix', D.lblMix);
    set('legendTitle', D.legendTitle); set('rulesTitle', D.rulesTitle); set('hint', D.hint);
    set('summSettings', D.settings); set('lblLang', D.language); set('summCode', D.codePanel); set('codeBtn', D.codeBtn);
    set('heatBtn', D.heat); set('coldBtn', D.cold);
    document.getElementById('code').placeholder = D.codePh;
    document.getElementById('lang').value = l;
    document.getElementById('codeMsg').textContent = '';
    document.getElementById('pause').textContent = running ? D.pause : D.resume;
    for (const id in names) names[id].textContent = elName(Number(id), l);
  }

  const legend = document.getElementById('legend');
  const counters = {};
  const buttons = [];

  const items = [{ id: 0, name: 'Gomma', color: [11, 12, 15] }].concat(EL);
  for (const it of items) {
    const b = document.createElement('button');
    b.className = 'el';
    b.type = 'button';
    b.setAttribute('aria-pressed', 'false');
    b.dataset.id = String(it.id);
    const chip = document.createElement('span');
    chip.className = 'chip';
    chip.style.background = `rgb(${it.color[0]},${it.color[1]},${it.color[2]})`;
    const name = document.createElement('span');
    name.className = 'name';
    name.textContent = elName(it.id, getLang());
    names[it.id] = name;
    const n = document.createElement('span');
    n.className = 'n';
    n.textContent = '0';
    b.append(chip, name, n);
    if (it.id === E.ZETA) b.hidden = true; // si sblocca con il codice
    b.addEventListener('click', () => select(it.id));
    legend.appendChild(b);
    buttons.push(b);
    counters[it.id] = n;
  }

  function select(id) {
    brush = id;
    for (const b of buttons) b.setAttribute('aria-pressed', String(Number(b.dataset.id) === id));
    heatBtn.setAttribute('aria-pressed', String(id === HEAT));
    coldBtn.setAttribute('aria-pressed', String(id === COLD));
  }
  select(E.SAND);

  const pauseBtn = document.getElementById('pause');
  const sizeIn = document.getElementById('size');
  const sizeOut = document.getElementById('sizeOut');
  const speedIn = document.getElementById('speed');
  const speedOut = document.getElementById('speedOut');
  const mixOut = document.getElementById('mixOut');

  function setPaused(p) {
    running = !p;
    const D = I18N[getLang()] || I18N.it;
    pauseBtn.textContent = p ? D.resume : D.pause;
    pauseBtn.setAttribute('aria-pressed', String(p));
  }

  pauseBtn.addEventListener('click', () => setPaused(running));
  document.getElementById('step').addEventListener('click', () => { setPaused(true); pendingStep = true; });
  document.getElementById('code').addEventListener('keydown', (e) => {
    if (e.key === 'Enter') document.getElementById('codeBtn').click();
  });
  document.getElementById('lang').addEventListener('change', (e) => {
    setLang(e.target.value);
    applyLang(e.target.value);
  });
  document.getElementById('codeBtn').addEventListener('click', () => {
    const v = document.getElementById('code').value.trim().toUpperCase();
    const msg = document.getElementById('codeMsg');
    const D = I18N[getLang()] || I18N.it;
    if (v !== 'ZETA-7741') { msg.textContent = D.codeBad; return; }
    const was = unlocked;
    unlocked = true;
    buttons.find(b => b.dataset.id === String(E.ZETA)).hidden = false;
    msg.textContent = was ? D.codeAlready : D.codeOk;
  });
  document.getElementById('clear').addEventListener('click', clearAll);
  heatBtn.addEventListener('click', () => select(HEAT));
  coldBtn.addEventListener('click', () => select(COLD));

  sizeIn.addEventListener('input', () => { brushR = Number(sizeIn.value); sizeOut.textContent = sizeIn.value; });
  speedIn.addEventListener('input', () => { stepsPerFrame = Number(speedIn.value); speedOut.textContent = speedIn.value; });

  function gridPos(e) {
    const r = canvas.getBoundingClientRect();
    const x = Math.floor((e.clientX - r.left) / r.width * W);
    const y = Math.floor((e.clientY - r.top) / r.height * H);
    return { x: Math.max(0, Math.min(W - 1, x)), y: Math.max(0, Math.min(H - 1, y)) };
  }

  let drawing = false;
  let last = null;
  canvas.addEventListener('pointerdown', (e) => {
    canvas.setPointerCapture(e.pointerId);
    drawing = true;
    last = gridPos(e);
    paintLine(last.x, last.y, last.x, last.y);
  });
  canvas.addEventListener('pointermove', (e) => {
    if (!drawing) return;
    const p = gridPos(e);
    paintLine(last.x, last.y, p.x, p.y);
    last = p;
  });
  const endDraw = () => { drawing = false; last = null; };
  canvas.addEventListener('pointerup', endDraw);
  canvas.addEventListener('pointercancel', endDraw);

  window.addEventListener('keydown', (e) => {
    // le scorciatoie non devono scattare mentre si usano controlli di form, menu o riquadri
    if (e.target && ['INPUT', 'BUTTON', 'SELECT', 'SUMMARY'].includes(e.target.tagName)) return;
    const k = e.key.toLowerCase();
    if (k === ' ') { e.preventDefault(); setPaused(running); }
    else if (k === 's') { setPaused(true); pendingStep = true; }
    else if (k === 'c') clearAll();
    else if (k === 'e') select(0);
    else if (k >= '1' && k <= '9') select(EL[Number(k) - 1].id);
    else if (k === '0') select(EL[9].id);
  });

  // Colori: variazione stabile per cella, casuale per fuoco, lava, fumo, vapore e radiazione
  function render() {
    for (let i = 0; i < W * H; i++) {
      const t = cells[i];
      const p = i * 4;
      if (t === 0) {
        data[p] = 8; data[p + 1] = 9; data[p + 2] = 11; data[p + 3] = 255;
        continue;
      }
      const c = COL[t];
      let v;
      if (t === E.FIRE || t === E.LAVA) v = ((Math.random() * 44) | 0) - 22;
      else if (t === E.SMOKE || t === E.STEAM || t === E.RADIAZIONE) v = ((Math.random() * 14) | 0) - 7;
      else v = (((i * 2654435761) >>> 0) % 23) - 11;
      data[p] = c[0] + v;
      data[p + 1] = c[1] + v;
      data[p + 2] = c[2] + v;
      data[p + 3] = 255;
    }
    // tinta termica: calore tende al rosso, freddo al blu
    for (let i = 0; i < W * H; i++) {
      const h = temp[i] - 20, p = i * 4;
      if (h > 25) data[p] += Math.min(90, (h - 25) * 0.25);
      else if (h < -15) data[p + 2] += Math.min(90, (-15 - h) * 0.25);
    }
    ctx.putImageData(img, 0, 0);
  }

  const counts = new Int32Array(1024);
  function updateCounts() {
    counts.fill(0);
    for (let i = 0; i < W * H; i++) counts[cells[i]]++;
    for (const id in counters) counters[id].textContent = String(counts[id]);
    let mix = 0;
    for (let t = 100; t < 1024; t++) mix += counts[t];
    mixOut.textContent = String(mix);
  }

  function loop() {
    if (running) {
      for (let s = 0; s < stepsPerFrame; s++) step();
    } else if (pendingStep) {
      step();
      pendingStep = false;
    }
    // il pennello termico agisce in continuo finché il mouse è premuto
    if (drawing && last && (brush === HEAT || brush === COLD)) paint(last.x, last.y, brush, brushR);
    render();
    if (++tick % 6 === 0) updateCounts();
    requestAnimationFrame(loop);
  }

  applyLang(getLang());
  loop();
})();
</script>
</body>
</html>
