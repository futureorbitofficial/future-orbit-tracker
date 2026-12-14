<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Solar System Tracker | Future Orbit</title>
  <style>
    :root {
      --bg-main: #060b19;
      --bg-card: #0d162c;
      --bg-card-hover: #13203f;
      --border-color: #1e2d4f;
      --text-primary: #f1f5f9;
      --text-secondary: #94a3b8;
      --accent: #38bdf8;
      --accent-glow: rgba(56, 189, 248, 0.25);
      --sun-color: #fbbf24;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    body {
      background-color: var(--bg-main);
      color: var(--text-primary);
      line-height: 1.6;
      padding: 16px;
    }

    .container {
      max-width: 1320px;
      margin: 0 auto;
    }

    /* Header */
    header {
      text-align: center;
      padding: 16px 0 24px;
    }

    .brand-tag {
      font-size: 0.78rem;
      letter-spacing: 2.5px;
      color: var(--accent);
      font-weight: 700;
      text-transform: uppercase;
    }

    h1 {
      font-size: 2.2rem;
      font-weight: 800;
      margin: 4px 0;
      background: linear-gradient(90deg, #ffffff, #38bdf8);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .subtitle {
      color: var(--text-secondary);
      font-size: 0.95rem;
    }

    /* Controls Bar */
    .controls-bar {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: 14px;
      padding: 14px 20px;
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 20px;
    }

    .control-group {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      align-items: center;
    }

    .input-box {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .input-box label {
      font-size: 0.75rem;
      color: var(--text-secondary);
    }

    input[type="date"], select, button {
      background: #091022;
      color: var(--text-primary);
      border: 1px solid var(--border-color);
      padding: 8px 14px;
      border-radius: 8px;
      font-size: 0.9rem;
      outline: none;
      cursor: pointer;
      transition: all 0.2s;
    }

    input[type="date"]:focus, select:focus, button:hover {
      border-color: var(--accent);
      box-shadow: 0 0 10px var(--accent-glow);
    }

    button.primary-btn {
      background: rgba(56, 189, 248, 0.15);
      border-color: var(--accent);
      color: var(--accent);
      font-weight: 600;
    }

    button.primary-btn.active {
      background: var(--accent);
      color: #060b19;
    }

    .status-badge {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.85rem;
      color: #4ade80;
      background: rgba(74, 222, 128, 0.1);
      padding: 6px 12px;
      border-radius: 20px;
      border: 1px solid rgba(74, 222, 128, 0.3);
    }

    .dot {
      width: 8px;
      height: 8px;
      background: #4ade80;
      border-radius: 50%;
      animation: pulse 1.5s infinite;
    }

    @keyframes pulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.4; transform: scale(1.2); }
    }

    /* Main Grid */
    .main-grid {
      display: grid;
      grid-template-columns: 1.5fr 1fr;
      gap: 20px;
    }

    @media (max-width: 960px) {
      .main-grid {
        grid-template-columns: 1fr;
      }
    }

    .panel {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: 16px;
      padding: 20px;
      display: flex;
      flex-direction: column;
    }

    .panel-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      margin-bottom: 12px;
    }

    .panel-title {
      font-size: 1.15rem;
      font-weight: 700;
    }

    .panel-desc {
      font-size: 0.82rem;
      color: var(--text-secondary);
    }

    /* Canvas Wrapper */
    .canvas-wrapper {
      position: relative;
      width: 100%;
      aspect-ratio: 1 / 1;
      max-height: 560px;
      background: radial-gradient(circle at center, #0d1936 0%, #050914 100%);
      border-radius: 12px;
      border: 1px solid var(--border-color);
      overflow: hidden;
      margin: 8px 0 14px;
    }

    canvas {
      width: 100%;
      height: 100%;
      display: block;
      cursor: crosshair;
    }

    .legend {
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
      font-size: 0.8rem;
      color: var(--text-secondary);
      margin-bottom: 14px;
    }

    .legend span {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .sun-dot {
      width: 10px;
      height: 10px;
      background: var(--sun-color);
      border-radius: 50%;
      box-shadow: 0 0 8px var(--sun-color);
    }

    /* Summary Cards below Canvas */
    .stats-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
    }

    .stat-box {
      background: #091022;
      border: 1px solid var(--border-color);
      border-radius: 10px;
      padding: 12px;
    }

    .stat-val {
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--accent);
    }

    .stat-lbl {
      font-size: 0.78rem;
      color: var(--text-secondary);
    }

    /* Right Panel: Selected Planet Spotlight + List */
    .spotlight-card {
      background: linear-gradient(145deg, #101d3b, #091022);
      border: 1px solid var(--accent);
      border-radius: 12px;
      padding: 16px;
      margin-bottom: 16px;
    }

    .spotlight-header {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 10px;
    }

    .planet-orb {
      width: 36px;
      height: 36px;
      border-radius: 50%;
      flex-shrink: 0;
    }

    .spotlight-title h3 {
      font-size: 1.2rem;
      color: #fff;
    }

    .spotlight-title span {
      font-size: 0.8rem;
      color: var(--accent);
    }

    .spotlight-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
      margin: 12px 0;
    }

    .sp-item {
      background: rgba(6, 11, 25, 0.6);
      padding: 8px 10px;
      border-radius: 8px;
      border: 1px solid var(--border-color);
    }

    .sp-item small {
      display: block;
      font-size: 0.72rem;
      color: var(--text-secondary);
    }

    .sp-item strong {
      font-size: 0.92rem;
      color: #f8fafc;
    }

    .planet-fact {
      font-size: 0.84rem;
      color: #cbd5e1;
      background: rgba(56, 189, 248, 0.08);
      padding: 10px;
      border-radius: 8px;
      border-left: 3px solid var(--accent);
    }

    /* Planet List */
    .planet-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
      max-height: 380px;
      overflow-y: auto;
      padding-right: 4px;
    }

    .planet-list::-webkit-scrollbar {
      width: 6px;
    }
    .planet-list::-webkit-scrollbar-thumb {
      background: var(--border-color);
      border-radius: 4px;
    }

    .planet-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: #091022;
      border: 1px solid var(--border-color);
      padding: 10px 14px;
      border-radius: 10px;
      cursor: pointer;
      transition: all 0.2s;
    }

    .planet-row:hover, .planet-row.selected {
      background: var(--bg-card-hover);
      border-color: var(--accent);
    }

    .p-left {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .p-dot {
      width: 14px;
      height: 14px;
      border-radius: 50%;
    }

    .p-name {
      font-weight: 600;
      font-size: 0.95rem;
    }

    .p-sub {
      font-size: 0.75rem;
      color: var(--text-secondary);
    }

    .p-right {
      text-align: right;
    }

    .p-dist {
      font-weight: 700;
      font-size: 0.9rem;
      color: var(--accent);
    }

    .p-speed {
      font-size: 0.75rem;
      color: var(--text-secondary);
    }

    footer {
      text-align: center;
      margin-top: 22px;
      font-size: 0.8rem;
      color: var(--text-secondary);
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand-tag">FUTURE ORBIT • SPACE EXPLORATION</div>
      <h1>Solar System Tracker</h1>
      <p class="subtitle">सूर्य के केंद्र से देखिए आठों ग्रहों की वास्तविक कक्षीय स्थिति, दूरी और गति</p>
    </header>

    <!-- Controls -->
    <div class="controls-bar">
      <div class="control-group">
        <div class="input-box">
          <label for="dateInput">तारीख चुनें (UTC)</label>
          <input type="date" id="dateInput" />
        </div>

        <div class="input-box">
          <label for="scaleSelect">कक्षा का स्केल</label>
          <select id="scaleSelect">
            <option value="compressed" selected>Balanced View (सभी ग्रह स्पष्ट)</option>
            <option value="inner">Inner Planets Focus (बुध से मंगल)</option>
            <option value="true">True Distance Scale (वास्तविक अनुपात)</option>
          </select>
        </div>

        <div class="input-box">
          <label>लाइव एनिमेशन</label>
          <div style="display: flex; gap: 8px;">
            <button id="playBtn" class="primary-btn">▶ Play Motion</button>
            <button id="todayBtn">आज (Today)</button>
          </div>
        </div>
      </div>

      <div class="status-badge">
        <span class="dot"></span>
        <span>NASA/JPL Ephemeris Model Active</span>
      </div>
    </div>

    <!-- Main Dashboard -->
    <div class="main-grid">
      <!-- Left: Solar System Map -->
      <div class="panel">
        <div class="panel-header">
          <div>
            <div class="panel-title">सूर्य-केंद्रित ग्रह स्थिति (Heliocentric View)</div>
            <div class="panel-desc">किसी भी ग्रह पर क्लिक करके उसकी पूरी जानकारी दाईं ओर देखें</div>
          </div>
        </div>

        <div class="canvas-wrapper">
          <canvas id="solarCanvas"></canvas>
        </div>

        <div class="legend">
          <span><i class="sun-dot"></i> सूर्य (Sun)</span>
          <span>◯ कक्षा का पथ (Orbit)</span>
          <span>🖱️ ग्रह पर क्लिक करें</span>
        </div>

        <div class="stats-row">
          <div class="stat-box">
            <div class="stat-val" id="planetCount">8 ग्रह</div>
            <div class="stat-lbl">सक्रिय डेटा उपलब्ध</div>
          </div>
          <div class="stat-box">
            <div class="stat-val" id="displayDate">—</div>
            <div class="stat-lbl">चुनी गई तारीख</div>
          </div>
          <div class="stat-box">
            <div class="stat-val">J2000 / JPL</div>
            <div class="stat-lbl">गणना मॉडल</div>
          </div>
        </div>
      </div>

      <!-- Right: Planet Info & List -->
      <div class="panel">
        <div class="panel-header">
          <div>
            <div class="panel-title">ग्रह विवरण (Planet Details)</div>
            <div class="panel-desc">सूर्य से दूरी (AU व करोड़ km), कक्षीय गति और वैज्ञानिक तथ्य</div>
          </div>
        </div>

        <!-- Selected Planet Card -->
        <div class="spotlight-card" id="spotlightCard"></div>

        <!-- All Planets List -->
        <div class="planet-list" id="planetList"></div>
      </div>
    </div>

    <footer>
      <p>महत्वपूर्ण: यह सूर्य-केंद्रित ecliptic-plane projection है। गणना NASA/JPL Keplerian Orbital Elements पर आधारित है।</p>
      <p style="margin-top:4px;">© Future Orbit Educational Visualization</p>
    </footer>
  </div>

  <script>
    // NASA/JPL J2000 Keplerian Orbital Elements (a: AU, e: eccentricity, I: deg, L: mean longitude deg, w: perihelion deg, O: node deg, rates per century)
    const PLANETS = [
      {
        id: "mercury",
        nameHi: "बुध",
        nameEn: "Mercury",
        type: "चट्टानी ग्रह (Terrestrial)",
        color: "#a8a29e",
        size: 5,
        a: 0.38709927, aRate: 0.00000037,
        e: 0.20563593, eRate: 0.00001906,
        L: 252.25032350, LRate: 149472.67411175,
        w: 77.45779628, wRate: 0.16047689,
        period: "88 पृथ्वी दिन",
        temp: "167°C (औसत)",
        moons: "0",
        fact: "बुध सूर्य के सबसे करीब है, लेकिन घना वायुमंडल न होने के कारण यह शुक्र से ठंडा है। यहाँ एक दिन पृथ्वी के 59 दिनों के बराबर होता है।"
      },
      {
        id: "venus",
        nameHi: "शुक्र",
        nameEn: "Venus",
        type: "चट्टानी ग्रह (Terrestrial)",
        color: "#fde047",
        size: 7,
        a: 0.72333566, aRate: 0.00000390,
        e: 0.00677672, eRate: -0.00004107,
        L: 181.97909950, LRate: 58517.81538729,
        w: 131.60246718, wRate: 0.00268329,
        period: "225 पृथ्वी दिन",
        temp: "464°C",
        moons: "0",
        fact: "शुक्र सौरमंडल का सबसे गर्म ग्रह है क्योंकि इसके CO2 वायुमंडल में भयंकर ग्रीनहाउस प्रभाव होता है। यह अन्य ग्रहों के विपरीत पूर्व से पश्चिम घूमता है।"
      },
      {
        id: "earth",
        nameHi: "पृथ्वी",
        nameEn: "Earth",
        type: "चट्टानी ग्रह (Terrestrial)",
        color: "#38bdf8",
        size: 7.5,
        a: 1.00000261, aRate: 0.00000562,
        e: 0.01671123, eRate: -0.00004392,
        L: 100.46457166, LRate: 35999.37244981,
        w: 102.93768193, wRate: 0.32327364,
        period: "365.25 दिन",
        temp: "15°C (औसत)",
        moons: "1 (चंद्रमा)",
        fact: "पृथ्वी सूर्य से लगभग 14.96 करोड़ किलोमीटर (1 AU) दूर है। यह एकमात्र ज्ञात ग्रह है जिसकी सतह पर तरल जल और जीवन मौजूद है।"
      },
      {
        id: "mars",
        nameHi: "मंगल",
        nameEn: "Mars",
        type: "चट्टानी ग्रह (Terrestrial)",
        color: "#f87171",
        size: 6,
        a: 1.52371034, aRate: 0.00001847,
        e: 0.09339410, eRate: 0.00007882,
        L: -4.55343205, LRate: 19140.30268499,
        w: -23.94362959, wRate: 0.44441088,
        period: "687 पृथ्वी दिन",
        temp: "-65°C (औसत)",
        moons: "2 (फोबोस, डीमोस)",
        fact: "आयरन ऑक्साइड (जंग) की अधिकता के कारण मंगल लाल दिखता है। सौरमंडल का सबसे ऊँचा ज्वालामुखी 'ओलंपस मॉन्स' यहीं स्थित है।"
      },
      {
        id: "jupiter",
        nameHi: "बृहस्पति",
        nameEn: "Jupiter",
        type: "गैस दानव (Gas Giant)",
        color: "#fb923c",
        size: 13,
        a: 5.20288700, aRate: -0.00011607,
        e: 0.04838624, eRate: -0.00013253,
        L: 34.39644051, LRate: 3034.74612775,
        w: 14.72847983, wRate: 0.21252668,
        period: "11.86 पृथ्वी वर्ष",
        temp: "-110°C",
        moons: "95",
        fact: "बृहस्पति सौरमंडल का सबसे बड़ा ग्रह है—बाकी सभी ग्रह मिलकर भी इसके द्रव्यमान के आधे से कम हैं। इसका 'ग्रेट रेड स्पॉट' सदियों से चल रहा विशाल तूफान है।"
      },
      {
        id: "saturn",
        nameHi: "शनि",
        nameEn: "Saturn",
        type: "गैस दानव (Gas Giant)",
        color: "#facc15",
        size: 11,
        hasRing: true,
        a: 9.53667594, aRate: -0.00125060,
        e: 0.05386179, eRate: -0.00050991,
        L: 49.95424423, LRate: 1222.49362201,
        w: 92.59887831, wRate: -0.41897216,
        period: "29.45 पृथ्वी वर्ष",
        temp: "-140°C",
        moons: "146",
        fact: "शनि के चारों ओर बर्फ और चट्टानों के शानदार छल्ले (Rings) हैं। इसका घनत्व पानी से भी कम है।"
      },
      {
        id: "uranus",
        nameHi: "अरुण",
        nameEn: "Uranus",
        type: "बर्फ दानव (Ice Giant)",
        color: "#2dd4bf",
        size: 9,
        a: 19.18916464, aRate: -0.00196176,
        e: 0.04725744, eRate: -0.00004397,
        L: 313.23810451, LRate: 428.48202785,
        w: 170.95427630, wRate: 0.40805281,
        period: "84 पृथ्वी वर्ष",
        temp: "-195°C",
        moons: "28",
        fact: "अरुण अपनी धुरी पर लगभग 98 डिग्री झुका हुआ है, जिससे ऐसा लगता है कि यह अपनी कक्षा में लुढ़कते हुए सूर्य की परिक्रमा कर रहा है।"
      },
      {
        id: "neptune",
        nameHi: "वरुण",
        nameEn: "Neptune",
        type: "बर्फ दानव (Ice Giant)",
        color: "#60a5fa",
        size: 8.5,
        a: 30.06992276, aRate: 0.00026291,
        e: 0.00859048, eRate: 0.00005105,
        L: -55.12002969, LRate: 218.45945325,
        w: 44.96476227, wRate: -0.32241464,
        period: "164.8 पृथ्वी वर्ष",
        temp: "-200°C",
        moons: "16",
        fact: "वरुण सूर्य से सबसे दूर स्थित ग्रह है। यहाँ सौरमंडल की सबसे तेज़ हवाएं चलती हैं, जिनकी रफ्तार 2,100 km/h तक पहुँच सकती है।"
      }
    ];

    const AU_IN_KM = 149597870.7;
    const MU_SUN = 887.13; // AU * (km/s)^2 for vis-viva equation

    let currentDate = new Date();
    let selectedPlanetId = "earth";
    let isPlaying = false;
    let animFrameId = null;
    let planetPositions = [];

    const dateInput = document.getElementById("dateInput");
    const scaleSelect = document.getElementById("scaleSelect");
    const playBtn = document.getElementById("playBtn");
    const todayBtn = document.getElementById("todayBtn");
    const canvas = document.getElementById("solarCanvas");
    const ctx = canvas.getContext("2d");

    // Format Date YYYY-MM-DD
    function formatDateISO(date) {
      return date.toISOString().split("T")[0];
    }

    function formatDateDisplay(date) {
      return date.toLocaleDateString("hi-IN", { day: "2-digit", month: "short", year: "numeric" });
    }

    // Calculate Julian Date and Centuries since J2000.0
    function getJulianCenturies(date) {
      const jd = date.getTime() / 86400000 + 2440587.5;
      return (jd - 2451545.0) / 36525.0;
    }

    // Solve Kepler's Equation M = E - e * sin(E)
    function solveKepler(M, e) {
      let E = M;
      for (let i = 0; i < 8; i++) {
        E = E - (E - e * Math.sin(E) - M) / (1 - e * Math.cos(E));
      }
      return E;
    }

    // Compute Heliocentric Coordinates & Orbital Speed
    function computePlanets(date) {
      const T = getJulianCenturies(date);
      const deg2rad = Math.PI / 180;

      const results = PLANETS.map(p => {
        const a = p.a + p.aRate * T;
        const e = p.e + p.eRate * T;
        const L = (p.L + p.LRate * T) % 360;
        const w = (p.w + p.wRate * T) % 360;

        let M = (L - w) % 360;
        if (M < 0) M += 360;
        const Mrad = M * deg2rad;

        const E = solveKepler(Mrad, e);
        const xv = a * (Math.cos(E) - e);
        const yv = a * (Math.sqrt(1 - e * e) * Math.sin(E));

        const v = Math.atan2(yv, xv); // True anomaly
        const r = Math.sqrt(xv * xv + yv * yv); // Heliocentric distance in AU

        const lon = v + w * deg2rad; // Ecliptic longitude
        const x = r * Math.cos(lon);
        const y = r * Math.sin(lon);

        // Vis-viva equation for orbital velocity (km/s)
        const speed = Math.sqrt(MU_SUN * (2 / r - 1 / a));

        return {
          ...p,
          x,
          y,
          r,
          lon,
          speed
        };
      });

      // Calculate distance from Earth for each planet
      const earth = results.find(p => p.id === "earth");
      results.forEach(p => {
        if (p.id === "earth") {
          p.distEarth = 0;
        } else {
          const dx = p.x - earth.x;
          const dy = p.y - earth.y;
          p.distEarth = Math.sqrt(dx * dx + dy * dy);
        }
      });

      return results;
    }

    // Map AU radius to Canvas Pixels based on Scale Mode
    function getScaledRadius(rAU, maxRadiusPx, mode) {
      if (mode === "true") {
        return (rAU / 31.5) * maxRadiusPx;
      } else if (mode === "inner") {
        return (rAU / 1.75) * maxRadiusPx;
      } else {
        // Balanced square-root/log hybrid scaling so all 8 orbits look clean
        return (Math.pow(rAU, 0.56) / Math.pow(31, 0.56)) * maxRadiusPx;
      }
    }

    // Render Solar System on Canvas
    function drawSolarSystem() {
      const rect = canvas.parentElement.getBoundingClientRect();
      const dpr = window.devicePixelRatio || 1;
      canvas.width = rect.width * dpr;
      canvas.height = rect.height * dpr;
      ctx.scale(dpr, dpr);

      const w = rect.width;
      const h = rect.height;
      const cx = w / 2;
      const cy = h / 2;
      const maxR = Math.min(cx, cy) - 28;
      const mode = scaleSelect.value;

      ctx.clearRect(0, 0, w, h);

      // Subtle background stars
      ctx.fillStyle = "rgba(255, 255, 255, 0.25)";
      for (let i = 0; i < 45; i++) {
        const sx = ((i * 73) % w);
        const sy = ((i * 137) % h);
        ctx.fillRect(sx, sy, 1.2, 1.2);
      }

      // Draw Sun
      const sunGrad = ctx.createRadialGradient(cx, cy, 2, cx, cy, 24);
      sunGrad.addColorStop(0, "#fffbeb");
      sunGrad.addColorStop(0.4, "#fbbf24");
      sunGrad.addColorStop(1, "rgba(251, 191, 36, 0)");
      ctx.fillStyle = sunGrad;
      ctx.beginPath();
      ctx.arc(cx, cy, 24, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#fde047";
      ctx.beginPath();
      ctx.arc(cx, cy, 8, 0, Math.PI * 2);
      ctx.fill();

      // Draw Orbits & Planets
      planetPositions.forEach(p => {
        if (mode === "inner" && p.a > 2) return;

        const orbitPx = getScaledRadius(p.a, maxR, mode);
        const currentPx = getScaledRadius(p.r, maxR, mode);

        const px = cx + currentPx * Math.cos(p.lon);
        const py = cy - currentPx * Math.sin(p.lon); // Counter-clockwise top-down view

        p.screenX = px;
        p.screenY = py;

        const isSelected = p.id === selectedPlanetId;

        // Orbit circle
        ctx.strokeStyle = isSelected ? "rgba(56, 189, 248, 0.55)" : "rgba(148, 163, 184, 0.16)";
        ctx.lineWidth = isSelected ? 1.5 : 1;
        ctx.beginPath();
        ctx.arc(cx, cy, orbitPx, 0, Math.PI * 2);
        ctx.stroke();

        // Selection ring
        if (isSelected) {
          ctx.strokeStyle = "#38bdf8";
          ctx.lineWidth = 1.5;
          ctx.beginPath();
          ctx.arc(px, py, p.size + 6, 0, Math.PI * 2);
          ctx.stroke();
        }

        // Saturn Ring
        if (p.hasRing) {
          ctx.strokeStyle = "rgba(250, 204, 21, 0.65)";
          ctx.lineWidth = 2.5;
          ctx.beginPath();
          ctx.ellipse(px, py, p.size + 6, p.size * 0.45, -0.35, 0, Math.PI * 2);
          ctx.stroke();
        }

        // Planet Body
        ctx.fillStyle = p.color;
        ctx.beginPath();
        ctx.arc(px, py, p.size, 0, Math.PI * 2);
        ctx.fill();

        // Label
        ctx.fillStyle = isSelected ? "#38bdf8" : "#cbd5e1";
        ctx.font = isSelected ? "bold 12px sans-serif" : "11px sans-serif";
        ctx.fillText(p.nameHi, px + p.size + 5, py + 4);
      });
    }

    // Update Right Panel Spotlight & List
    function updateUI() {
      planetPositions = computePlanets(currentDate);
      document.getElementById("displayDate").textContent = formatDateDisplay(currentDate);

      const selected = planetPositions.find(p => p.id === selectedPlanetId) || planetPositions[2];
      const distKmCrore = ((selected.r * AU_IN_KM) / 1e7).toFixed(2);
      const earthDistText = selected.id === "earth"
        ? "0 AU (संदर्भ बिंदु)"
        : `${selected.distEarth.toFixed(3)} AU (${((selected.distEarth * AU_IN_KM) / 1e7).toFixed(2)} करोड़ km)`;

      document.getElementById("spotlightCard").innerHTML = `
        <div class="spotlight-header">
          <div class="planet-orb" style="background:${selected.color}; box-shadow: 0 0 14px ${selected.color};"></div>
          <div class="spotlight-title">
            <h3>${selected.nameHi} (${selected.nameEn})</h3>
            <span>${selected.type}</span>
          </div>
        </div>
        <div class="spotlight-grid">
          <div class="sp-item">
            <small>सूर्य से दूरी</small>
            <strong>${selected.r.toFixed(3)} AU (${distKmCrore} करोड़ km)</strong>
          </div>
          <div class="sp-item">
            <small>कक्षीय गति (Orbital Speed)</small>
            <strong>${selected.speed.toFixed(2)} km/s</strong>
          </div>
          <div class="sp-item">
            <small>पृथ्वी से वर्तमान दूरी</small>
            <strong>${earthDistText}</strong>
          </div>
          <div class="sp-item">
            <small>परिक्रमा काल / चंद्रमा</small>
            <strong>${selected.period} • ${selected.moons} चाँद</strong>
          </div>
        </div>
        <div class="planet-fact">💡 <strong>रोचक तथ्य:</strong> ${selected.fact}</div>
      `;

      const listContainer = document.getElementById("planetList");
      listContainer.innerHTML = planetPositions.map(p => `
        <div class="planet-row ${p.id === selectedPlanetId ? 'selected' : ''}" onclick="selectPlanet('${p.id}')">
          <div class="p-left">
            <span class="p-dot" style="background:${p.color};"></span>
            <div>
              <div class="p-name">${p.nameHi} <span style="color:#94a3b8;font-weight:400;">(${p.nameEn})</span></div>
              <div class="p-sub">परिक्रमा: ${p.period} • तापमान: ${p.temp}</div>
            </div>
          </div>
          <div class="p-right">
            <div class="p-dist">${p.r.toFixed(3)} AU</div>
            <div class="p-speed">${p.speed.toFixed(1)} km/s</div>
          </div>
        </div>
      `).join("");

      drawSolarSystem();
    }

    function selectPlanet(id) {
      selectedPlanetId = id;
      updateUI();
    }

    // Canvas Click Detection
    canvas.addEventListener("click", (e) => {
      const rect = canvas.getBoundingClientRect();
      const clickX = e.clientX - rect.left;
      const clickY = e.clientY - rect.top;

      let closest = null;
      let minDist = 25;

      planetPositions.forEach(p => {
        if (p.screenX === undefined) return;
        const d = Math.hypot(clickX - p.screenX, clickY - p.screenY);
        if (d < minDist) {
          minDist = d;
          closest = p;
        }
      });

      if (closest) {
        selectPlanet(closest.id);
      }
    });

    // Controls Listeners
    dateInput.addEventListener("change", (e) => {
      if (e.target.value) {
        currentDate = new Date(e.target.value + "T12:00:00Z");
        updateUI();
      }
    });

    scaleSelect.addEventListener("change", drawSolarSystem);

    todayBtn.addEventListener("click", () => {
      currentDate = new Date();
      dateInput.value = formatDateISO(currentDate);
      updateUI();
    });

    // Animation Loop (Advances 2 days per frame for smooth orbital motion)
    function animate() {
      if (!isPlaying) return;
      currentDate = new Date(currentDate.getTime() + 2 * 86400000);
      dateInput.value = formatDateISO(currentDate);
      updateUI();
      animFrameId = requestAnimationFrame(animate);
    }

    playBtn.addEventListener("click", () => {
      isPlaying = !isPlaying;
      if (isPlaying) {
        playBtn.textContent = "⏸ Pause Motion";
        playBtn.classList.add("active");
        animate();
      } else {
        playBtn.textContent = "▶ Play Motion";
        playBtn.classList.remove("active");
        cancelAnimationFrame(animFrameId);
      }
    });

    window.addEventListener("resize", drawSolarSystem);

    // Initialize
    dateInput.value = formatDateISO(currentDate);
    updateUI();
  </script>
</body>
</html>
