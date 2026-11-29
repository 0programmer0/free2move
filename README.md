<!doctype html>
<html lang="el">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Free2Move - ΕΚΠΑ Πληροφορικής</title>
  <style>
    :root {
      --free-dark: #07474e;
      --move-teal: #128c96;
      --bg: #f3f6f7;
      --card: #ffffff;
      --ink: #0f172a;
      --muted: #64748b;
      --line: #dbe3e6;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: var(--bg);
      color: var(--ink);
      padding-bottom: 72px;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 20;
      background: #ffffff;
      border-bottom: 1px solid var(--line);
      padding: 12px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .brand {
      font-size: 22px;
      font-weight: 800;
      letter-spacing: -0.4px;
      user-select: none;
    }
    .brand .free-word { color: var(--free-dark); }
    .brand .move-word { color: var(--move-teal); }

    .top-tabs { display: flex; gap: 6px; }
    .tab-pill {
      border: 1px solid var(--line);
      background: #f8fafc;
      color: var(--ink);
      padding: 6px 12px;
      border-radius: 6px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
    }
    .tab-pill.active {
      background: var(--move-teal);
      color: #fff;
      border-color: var(--move-teal);
    }

    main {
      max-width: 680px;
      margin: 0 auto;
      padding: 14px;
    }

    /* Feed Cards */
    .post-card {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: 12px;
      overflow: hidden;
      margin-bottom: 15px;
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.04);
    }
    .post-head {
      padding: 12px 14px 8px;
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 8px;
    }
    .post-title {
      margin: 0;
      font-size: 16px;
      font-weight: 700;
    }
    .post-author {
      font-size: 12px;
      color: var(--muted);
      white-space: nowrap;
    }
    .post-media {
      width: 100%;
      aspect-ratio: 16 / 10;
      background: #e2e8f0;
      overflow: hidden;
    }
    .post-media img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }
    .post-footer {
      padding: 10px 14px 12px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }
    .vote-wrap {
      display: flex;
      align-items: center;
      gap: 10px;
      flex: 1;
      min-width: 190px;
    }
    .upvote-btn {
      border: 1px solid var(--move-teal);
      background: #ecfeff;
      color: var(--free-dark);
      font-weight: 700;
      font-size: 13px;
      padding: 6px 12px;
      border-radius: 6px;
      cursor: pointer;
    }
    .goal-bar-outer {
      flex: 1;
      height: 9px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
    }
    .goal-bar-inner {
      height: 100%;
      background: var(--move-teal);
      transition: width 0.2s ease;
    }
    .goal-meta {
      font-size: 12px;
      color: var(--muted);
      white-space: nowrap;
    }
    .report-btn {
      border: 1px solid var(--line);
      background: #fff;
      color: var(--ink);
      font-size: 12.5px;
      font-weight: 600;
      padding: 6px 10px;
      border-radius: 6px;
      cursor: pointer;
    }

    /* Post Flow: 1. Camera/AR -> 2. 3D Editor -> 3. Title */
    .stage-box {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: 12px;
      padding: 14px;
    }
    video {
      width: 100%;
      max-height: 360px;
      border-radius: 8px;
      background: #0f172a;
      object-fit: cover;
      display: block;
    }
    #editor-stage {
      width: 100%;
      height: 340px;
      border-radius: 8px;
      overflow: hidden;
      background: #0f172a;
      position: relative;
      margin-bottom: 10px;
    }
    #editor-bg-img {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      opacity: 0.72;
      pointer-events: none;
    }
    #editor-three-mount {
      position: absolute;
      inset: 0;
    }
    .controls-row {
      display: flex;
      flex-wrap: wrap;
      gap: 7px;
      margin-bottom: 10px;
    }
    .btn-primary {
      background: var(--move-teal);
      color: #fff;
      border: 0;
      padding: 9px 14px;
      border-radius: 6px;
      font-weight: 700;
      font-size: 13px;
      cursor: pointer;
    }
    .btn-secondary {
      background: #e2e8f0;
      color: var(--ink);
      border: 0;
      padding: 9px 13px;
      border-radius: 6px;
      font-weight: 600;
      font-size: 13px;
      cursor: pointer;
    }
    .btn-ar {
      background: var(--free-dark);
      color: #fff;
      border: 0;
      padding: 9px 13px;
      border-radius: 6px;
      font-weight: 600;
      font-size: 13px;
      cursor: pointer;
    }
    input[type="text"], select {
      width: 100%;
      padding: 9px 11px;
      border: 1px solid var(--line);
      border-radius: 6px;
      font-size: 14px;
      margin-bottom: 10px;
    }

    /* Live AR Overlay HUD */
    #ar-hud {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 50;
      pointer-events: none;
      flex-direction: column;
      justify-content: space-between;
      padding: 14px;
    }
    .ar-bar {
      pointer-events: auto;
      background: rgba(15, 23, 42, 0.84);
      color: #fff;
      border-radius: 10px;
      padding: 10px 12px;
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
      justify-content: space-between;
      font-size: 13px;
    }

    /* Campus Map: EKPA Informatics & Telecommunications */
    #map-viewport {
      width: 100%;
      height: 410px;
      background: #dce6e9;
      border: 1px solid var(--line);
      border-radius: 8px;
      overflow: hidden;
      position: relative;
      touch-action: none;
      cursor: grab;
    }
    #map-viewport:active { cursor: grabbing; }
    #map-canvas {
      width: 960px;
      height: 680px;
      position: relative;
      transform-origin: 0 0;
      background: #e9eff1;
    }
    #map-canvas svg {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
    }
    .map-pin {
      position: absolute;
      width: 20px;
      height: 20px;
      margin-left: -10px;
      margin-top: -10px;
      border-radius: 50%;
      background: var(--free-dark);
      border: 3px solid #ffffff;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.35);
      cursor: pointer;
    }
    .map-pin.selected {
      background: #dc2626;
      transform: scale(1.22);
    }
    #map-bottom-card {
      margin-top: 10px;
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: 6px;
      padding: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }
    .map-rect-btn {
      border-radius: 4px !important;
      padding: 8px 13px;
      font-weight: 700;
      font-size: 13px;
      border: 0;
      background: var(--move-teal);
      color: #fff;
      cursor: pointer;
    }

    /* Report Modal */
    #report-modal {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 40;
      background: rgba(15, 23, 42, 0.55);
      align-items: center;
      justify-content: center;
      padding: 14px;
    }
    #report-modal.open { display: flex; }
    .modal-card {
      width: 100%;
      max-width: 440px;
      max-height: 88vh;
      overflow-y: auto;
      background: #fff;
      border-radius: 10px;
      padding: 16px;
    }

    /* Bottom Navigation */
    nav.bottom-nav {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      z-index: 25;
      background: #ffffff;
      border-top: 1px solid var(--line);
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      padding: 8px 12px;
      gap: 8px;
    }
    .nav-btn {
      border: 0;
      background: transparent;
      color: var(--muted);
      font-weight: 700;
      font-size: 13px;
      padding: 8px;
      border-radius: 6px;
      cursor: pointer;
    }
    .nav-btn.active {
      background: #ecfeff;
      color: var(--free-dark);
    }
  </style>
  <script type="importmap">
    {
      "imports": {
        "three": "https://esm.sh/three@0.170.0",
        "three/addons/": "https://esm.sh/three@0.170.0/examples/jsm/"
      }
    }
  </script>
</head>
<body>
  <header>
    <div class="brand"><span class="free-word">Free</span><span class="move-word">2Move</span></div>
    <div class="top-tabs">
      <button class="tab-pill active" data-tab="feed">Home</button>
      <button class="tab-pill" data-tab="post">Post</button>
      <button class="tab-pill" data-tab="map">Campus Map</button>
    </div>
  </header>

  <main>
    <!-- 1. FEED VIEW -->
    <section id="view-feed"></section>

    <!-- 2. CAMERA-FIRST POST VIEW -->
    <section id="view-post" style="display:none;">
      <div class="stage-box" id="step-camera">
        <h3 style="margin-top:0;">Λήψη Φωτογραφίας Σημείου</h3>
        <video id="camera-video" autoplay playsinline></video>
        <canvas id="snapshot-canvas" style="display:none;"></canvas>
        <div class="controls-row" style="margin-top:10px;">
          <button class="btn-primary" id="btn-take-photo">Λήψη Φωτογραφίας</button>
          <label class="btn-secondary" style="cursor:pointer;">
            Επιλογή Αρχείου
            <input type="file" id="input-photo-file" accept="image/*" capture="environment" style="display:none;" />
          </label>
          <button class="btn-ar" id="btn-launch-ar">Ζωντανή Μέτρηση AR</button>
        </div>
      </div>

      <div class="stage-box" id="step-editor" style="display:none;">
        <h3 style="margin-top:0;">Τοποθέτηση 3D Μοντέλου</h3>
        <div id="editor-stage">
          <img id="editor-bg-img" alt="" />
          <div id="editor-three-mount"></div>
        </div>
        <div class="controls-row">
          <button class="tab-pill active" id="model-ramp-btn">Ράμπα</button>
          <button class="tab-pill" id="model-lift-btn">Αναβατόριο Καρέκλας</button>
          <button class="btn-secondary" id="btn-rot-left">Περιστροφή -15°</button>
          <button class="btn-secondary" id="btn-rot-right">Περιστροφή +15°</button>
          <button class="btn-secondary" id="btn-scale-up">Μέγεθος +</button>
          <button class="btn-secondary" id="btn-scale-down">Μέγεθος -</button>
          <button class="btn-secondary" id="btn-retake">Νέα Φωτογραφία</button>
        </div>
        <button class="btn-primary" id="btn-go-title">Συνέχεια: Τίτλος</button>
      </div>

      <div class="stage-box" id="step-title" style="display:none;">
        <h3 style="margin-top:0;">Τίτλος Σημείου</h3>
        <input type="text" id="post-title-input" placeholder="π.χ. Σκαλιά Εισόδου Αμφιθεάτρου Α" maxlength="80" />
        <div class="controls-row">
          <button class="btn-secondary" id="btn-back-editor">Πίσω στο 3D</button>
          <button class="btn-primary" id="btn-submit-post">Δημοσίευση</button>
        </div>
      </div>
    </section>

    <!-- 3. CAMPUS MAP: ΕΚΠΑ ΤΜΗΜΑ ΠΛΗΡΟΦΟΡΙΚΗΣ ΚΑΙ ΤΗΛΕΠΙΚΟΙΝΩΝΙΩΝ -->
    <section id="view-map" style="display:none;">
      <div id="map-viewport">
        <div id="map-canvas">
          <svg viewBox="0 0 960 680" xmlns="http://www.w3.org/2000/svg">
            <rect x="0" y="0" width="960" height="680" fill="#e6eeef" />
            <rect x="40" y="470" width="880" height="175" rx="6" fill="#d7e4dc" stroke="#9ab5a5" stroke-width="2" />
            <text x="65" y="502" font-size="14" font-weight="700" fill="#2d4f3e">ΕΞΩΤΕΡΙΚΟΣ ΑΥΛΕΙΟΣ ΧΩΡΟΣ &amp; ΠΡΟΣΒΑΣΗ ΠΑΝΕΠΙΣΤΗΜΙΟΥΠΟΛΗΣ</text>

            <path d="M 460 645 L 460 440 L 180 440" stroke="#ffffff" stroke-width="22" fill="none" />
            <path d="M 460 440 L 790 440" stroke="#ffffff" stroke-width="22" fill="none" />

            <rect x="90" y="55" width="780" height="375" rx="4" fill="#f8fafc" stroke="#07474e" stroke-width="3" />
            <text x="110" y="82" font-size="14" font-weight="800" fill="#07474e">ΚΤΙΡΙΟ ΤΜΗΜΑΤΟΣ ΠΛΗΡΟΦΟΡΙΚΗΣ &amp; ΤΗΛΕΠΙΚΟΙΝΩΝΙΩΝ (ΕΚΠΑ)</text>

            <rect x="115" y="105" width="240" height="145" fill="#d8eff1" stroke="#128c96" stroke-width="2" />
            <text x="132" y="135" font-size="13" font-weight="700" fill="#07474e">Αμφιθέατρο Α</text>
            <text x="132" y="155" font-size="11" fill="#334155">Ισόγειο - Δυτική Πτέρυγα</text>

            <rect x="115" y="265" width="115" height="135" fill="#e2eff1" stroke="#128c96" stroke-width="1.5" />
            <text x="130" y="295" font-size="12" font-weight="700" fill="#07474e">Αίθουσα Α1</text>

            <rect x="240" y="265" width="115" height="135" fill="#e2eff1" stroke="#128c96" stroke-width="1.5" />
            <text x="255" y="295" font-size="12" font-weight="700" fill="#07474e">Αίθουσα Α2</text>

            <rect x="375" y="105" width="210" height="165" fill="#fef3c7" stroke="#b45309" stroke-width="1.5" />
            <text x="392" y="135" font-size="13" font-weight="700" fill="#78350f">Κεντρικό Κλιμακοστάσιο</text>
            <text x="392" y="155" font-size="11" fill="#78350f">Πρόσβαση σε Εργαστήρια Β' Ορόφου</text>

            <rect x="375" y="285" width="210" height="125" fill="#ecfeff" stroke="#07474e" stroke-width="2" />
            <text x="395" y="315" font-size="13" font-weight="700" fill="#07474e">Κεντρικό Αίθριο &amp; Είσοδος</text>
            <text x="395" y="335" font-size="11" fill="#334155">Γραμματεία / Υποδοχή</text>

            <rect x="605" y="105" width="240" height="145" fill="#d8eff1" stroke="#128c96" stroke-width="2" />
            <text x="622" y="135" font-size="13" font-weight="700" fill="#07474e">Εργαστήρια Η/Υ &amp; Βιβλιοθήκη</text>
            <text x="622" y="155" font-size="11" fill="#334155">Ανατολική Πτέρυγα</text>

            <rect x="605" y="265" width="115" height="135" fill="#e2eff1" stroke="#128c96" stroke-width="1.5" />
            <text x="620" y="295" font-size="12" font-weight="700" fill="#07474e">Αίθουσα Β1</text>

            <rect x="730" y="265" width="115" height="135" fill="#e2eff1" stroke="#128c96" stroke-width="1.5" />
            <text x="745" y="295" font-size="12" font-weight="700" fill="#07474e">Αίθουσα Β2</text>

            <rect x="425" y="422" width="110" height="16" fill="#07474e" />
            <text x="434" y="434" font-size="10" font-weight="700" fill="#ffffff">ΚΕΝΤΡΙΚΗ ΕΙΣΟΔΟΣ</text>
          </svg>
          <div id="map-pins-layer"></div>
        </div>
      </div>

      <div id="map-bottom-card">
        <div id="map-selected-info">Επίλεξε πινέζα στον χάρτη</div>
        <button class="map-rect-btn" id="map-propose-btn">Πρόταση Εδώ</button>
      </div>
    </section>
  </main>

  <!-- LIVE WEBXR AR OVERLAY HUD -->
  <div id="ar-hud">
    <div class="ar-bar">
      <div id="ar-hint">1/3: Στόχευσε την αρχή του χώρου.</div>
      <button class="btn-secondary" id="btn-exit-ar">Έξοδος AR</button>
    </div>
    <div class="ar-bar">
      <div class="controls-row" style="margin:0;">
        <button class="btn-primary" id="ar-step-1">1. Αρχή</button>
        <button class="btn-primary" id="ar-step-2" disabled>2. Τέλος</button>
        <button class="btn-primary" id="ar-step-3" disabled>3. Άνω</button>
        <button class="btn-primary" id="ar-confirm" style="display:none; background:#16a34a;">Ναι, θέλω εδώ</button>
      </div>
      <div class="controls-row" style="margin:0;">
        <button class="btn-secondary" id="ar-undo" disabled>Αναίρεση</button>
      </div>
    </div>
  </div>

  <!-- REPORT & CONFLICT MODAL -->
  <div id="report-modal">
    <div class="modal-card">
      <h3 style="margin-top:0;">Αναφορά Δημοσίευσης</h3>
      <div class="controls-row">
        <button class="tab-pill active" id="rep-obstacle">Δημιουργεί εμπόδιο</button>
        <button class="tab-pill" id="rep-not-useful">Δεν είναι χρήσιμο</button>
      </div>

      <hr style="border:0; border-top:1px solid var(--line); margin:12px 0;" />
      <div style="font-size:13px; font-weight:700; margin-bottom:6px;">Εναλλακτική / Αντίθετη Πρόταση (Προαιρετικό)</div>
      <input type="text" id="conflict-title" placeholder="Τίτλος της δικής σου πρότασης" />
      <select id="conflict-model">
        <option value="">Χωρίς εναλλακτικό μοντέλο</option>
        <option value="ramp">Ράμπα</option>
        <option value="chair_lift">Αναβατόριο Καρέκλας</option>
      </select>
      <label class="btn-secondary" style="display:inline-block; margin-bottom:10px; cursor:pointer;">
        Φωτογραφία Ιδίου Σημείου
        <input type="file" id="conflict-photo-file" accept="image/*" capture="environment" style="display:none;" />
      </label>

      <div class="controls-row" style="justify-content:flex-end; margin-top:8px;">
        <button class="btn-secondary" id="btn-cancel-report">Ακύρωση</button>
        <button class="btn-primary" id="btn-send-report">Υποβολή</button>
      </div>
    </div>
  </div>

  <nav class="bottom-nav">
    <button class="nav-btn active" data-tab="feed">Home</button>
    <button class="nav-btn" data-tab="post">Post</button>
    <button class="nav-btn" data-tab="map">Campus Map</button>
  </nav>

  <script type="module">
    import * as THREE from 'three';
    import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

    const HIDDEN_POLICY = {
      maxRampSlope: 0.08,
      minClearWidthM: 1.15,
      defaultWidthM: 1.25,
      hasWall: true
    };

    let posts = [];
    let currentTab = 'feed';
    let capturedPhoto = '';
    let selectedModel = 'ramp';
    let modelRotY = 0;
    let modelScale = 1.0;
    let hiddenTelemetry = null;
    let cameraStream = null;
    let selectedPinPost = null;
    let pendingMapCoords = { map_x: 0.48, map_y: 0.78, zone: 'Κεντρική Είσοδος (Εξωτερικός Χώρος)' };

    let reportingPostId = null;
    let reportReason = 'obstacle';
    let conflictPhoto = '';

    // -----------------------------------------------------------------------
    // REALISTIC 3D RAMP & CHAIR LIFT BUILDERS (WITH FLAT TOP LANDING)
    // -----------------------------------------------------------------------
    function buildRealisticRampGroup({ slopeLen, flatLandingLen = 0.45, height, width = 0.92, opacity = 0.94 }) {
      const group = new THREE.Group();
      const sLen = Math.max(slopeLen, 0.25);
      const lLen = Math.max(flatLandingLen, 0);
      const totalLen = sLen + lLen;
      const h = Math.max(height, 0.06);

      // 1. Concrete/Composite Ramp Body: rises linearly to `h` over `sLen`,
      // then continues flat at constant height `h` over `lLen` (zero extra slope).
      const profile = new THREE.Shape();
      profile.moveTo(0, 0);
      profile.lineTo(totalLen, 0);
      profile.lineTo(totalLen, h);
      if (lLen > 0.01) {
        profile.lineTo(sLen, h);
      }
      profile.closePath();

      const bodyGeo = new THREE.ExtrudeGeometry(profile, {
        depth: width,
        bevelEnabled: true,
        bevelSegments: 2,
        steps: 1,
        bevelSize: 0.012,
        bevelThickness: 0.012
      });
      bodyGeo.translate(0, 0, -width / 2);

      const deckMat = new THREE.MeshStandardMaterial({
        color: 0x0f766e,
        roughness: 0.62,
        metalness: 0.15,
        transparent: opacity < 1,
        opacity
      });
      const bodyMesh = new THREE.Mesh(bodyGeo, deckMat);
      group.add(bodyMesh);

      // 2. Anti-slip surface ribs along the incline & flat landing
      const ribMat = new THREE.MeshStandardMaterial({
        color: 0xe2e8f0,
        roughness: 0.45,
        metalness: 0.35,
        transparent: opacity < 1,
        opacity
      });
      const slopeAngle = Math.atan2(h, sLen);
      const slopeHyp = Math.hypot(sLen, h);
      const ribCount = Math.max(4, Math.floor(slopeHyp / 0.16));

      for (let i = 1; i < ribCount; i++) {
        const t = i / ribCount;
        const rx = t * sLen;
        const ry = t * h + 0.014;
        const rib = new THREE.Mesh(new THREE.BoxGeometry(0.025, 0.008, width - 0.08), ribMat);
        rib.position.set(rx, ry, 0);
        rib.rotation.z = slopeAngle;
        group.add(rib);
      }

      if (lLen > 0.15) {
        const flatRibs = Math.max(1, Math.floor(lLen / 0.18));
        for (let j = 1; j <= flatRibs; j++) {
          const fx = sLen + (j / (flatRibs + 1)) * lLen;
          const rib = new THREE.Mesh(new THREE.BoxGeometry(0.025, 0.008, width - 0.08), ribMat);
          rib.position.set(fx, h + 0.014, 0);
          group.add(rib);
        }
      }

      // 3. Side Safety Curbs + Metallic Handrails (following incline then flattening at top)
      const railMat = new THREE.MeshStandardMaterial({
        color: 0xcbd5e1,
        roughness: 0.25,
        metalness: 0.85,
        transparent: opacity < 1,
        opacity
      });
      const curbMat = new THREE.MeshStandardMaterial({
        color: 0x07474e,
        roughness: 0.5,
        transparent: opacity < 1,
        opacity
      });

      const railH = 0.86;
      [-1, 1].forEach(side => {
        const zOff = side * (width / 2 - 0.025);

        // Low side wheel-guard curb
        const curbShape = new THREE.Shape();
        curbShape.moveTo(0, 0);
        curbShape.lineTo(sLen, h);
        curbShape.lineTo(totalLen, h);
        curbShape.lineTo(totalLen, h + 0.07);
        curbShape.lineTo(sLen, h + 0.07);
        curbShape.lineTo(0, 0.07);
        curbShape.closePath();

        const curbGeo = new THREE.ExtrudeGeometry(curbShape, { depth: 0.04, bevelEnabled: false });
        curbGeo.translate(0, 0, -0.02);
        const curbMesh = new THREE.Mesh(curbGeo, curbMat);
        curbMesh.position.z = zOff;
        group.add(curbMesh);

        // Vertical stanchion posts at start, knee (where slope reaches target height), and end
        const postXs = lLen > 0.05 ? [0.05, sLen, totalLen - 0.05] : [0.05, sLen - 0.05];
        postXs.forEach(px => {
          const baseY = px <= sLen ? (px / sLen) * h : h;
          const post = new THREE.Mesh(new THREE.CylinderGeometry(0.018, 0.018, railH, 12), railMat);
          post.position.set(px, baseY + railH / 2, zOff);
          group.add(post);
        });

        // Inclined handrail segment
        const slopeRail = new THREE.Mesh(new THREE.CylinderGeometry(0.02, 0.02, slopeHyp + 0.04, 12), railMat);
        slopeRail.position.set(sLen / 2, h / 2 + railH, zOff);
        slopeRail.rotation.z = slopeAngle - Math.PI / 2;
        group.add(slopeRail);

        // Flat top landing handrail segment (horizontal at height `h + railH`)
        if (lLen > 0.05) {
          const flatRail = new THREE.Mesh(new THREE.CylinderGeometry(0.02, 0.02, lLen + 0.04, 12), railMat);
          flatRail.position.set(sLen + lLen / 2, h + railH, zOff);
          flatRail.rotation.z = Math.PI / 2;
          group.add(flatRail);
        }
      });

      return group;
    }

    function buildRealisticLiftGroup({ height, width = 0.88, depth = 0.80, opacity = 0.94 }) {
      const group = new THREE.Group();
      const h = Math.max(height, 0.12);
      const mastH = Math.max(h + 0.85, 1.15);

      const frameMat = new THREE.MeshStandardMaterial({
        color: 0x07474e,
        roughness: 0.4,
        metalness: 0.5,
        transparent: opacity < 1,
        opacity
      });
      const seatMat = new THREE.MeshStandardMaterial({
        color: 0xd97706,
        roughness: 0.55,
        transparent: opacity < 1,
        opacity
      });
      const chromeMat = new THREE.MeshStandardMaterial({
        color: 0xe2e8f0,
        roughness: 0.25,
        metalness: 0.85,
        transparent: opacity < 1,
        opacity
      });

      // Vertical guide column
      const mast = new THREE.Mesh(new THREE.BoxGeometry(0.12, mastH, width), frameMat);
      mast.position.set(depth / 2 - 0.06, mastH / 2, 0);
      group.add(mast);

      // Platform / Footrest at target height
      const platform = new THREE.Mesh(new THREE.BoxGeometry(depth, 0.06, width), chromeMat);
      platform.position.set(0, h + 0.03, 0);
      group.add(platform);

      // Seat & Backrest
      const seat = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.07, 0.46), seatMat);
      seat.position.set(0.08, h + 0.46, 0);
      group.add(seat);

      const backrest = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.46, 0.46), seatMat);
      backrest.position.set(0.26, h + 0.68, 0);
      group.add(backrest);

      return group;
    }

    // -----------------------------------------------------------------------
    // NAVIGATION & SWIPE BETWEEN TABS
    // -----------------------------------------------------------------------
    const tabSequence = ['feed', 'post', 'map'];

    async function switchTab(tab) {
      currentTab = tab;
      document.getElementById('view-feed').style.display = tab === 'feed' ? 'block' : 'none';
      document.getElementById('view-post').style.display = tab === 'post' ? 'block' : 'none';
      document.getElementById('view-map').style.display = tab === 'map' ? 'block' : 'none';

      document.querySelectorAll('[data-tab]').forEach(el => {
        el.classList.toggle('active', el.dataset.tab === tab);
      });

      if (tab === 'feed') {
        stopCamera();
        await loadPosts();
      } else if (tab === 'post') {
        openCameraFirstStep();
      } else if (tab === 'map') {
        stopCamera();
        await loadPosts();
        renderMapPins();
      }
    }

    document.querySelectorAll('[data-tab]').forEach(btn => {
      btn.addEventListener('click', () => switchTab(btn.dataset.tab));
    });

    let swipeStartX = 0;
    let swipeStartY = 0;
    document.addEventListener('touchstart', e => {
      if (e.target.closest('#map-viewport') || e.target.closest('#editor-stage')) return;
      if (e.touches.length === 1) {
        swipeStartX = e.touches[0].clientX;
        swipeStartY = e.touches[0].clientY;
      }
    }, { passive: true });

    document.addEventListener('touchend', e => {
      if (e.target.closest('#map-viewport') || e.target.closest('#editor-stage')) return;
      if (e.changedTouches.length === 1) {
        const dx = e.changedTouches[0].clientX - swipeStartX;
        const dy = e.changedTouches[0].clientY - swipeStartY;
        if (Math.abs(dx) > 75 && Math.abs(dx) > Math.abs(dy) * 1.5) {
          const i = tabSequence.indexOf(currentTab);
          if (dx < 0 && i < tabSequence.length - 1) switchTab(tabSequence[i + 1]);
          if (dx > 0 && i > 0) switchTab(tabSequence[i - 1]);
        }
      }
    }, { passive: true });

    // -----------------------------------------------------------------------
    // FEED (UPVOTE ONLY, NO DESCRIPTION, REPORT BUTTON)
    // -----------------------------------------------------------------------
    function buildPreviewIllustration(modelType) {
      const c = document.createElement('canvas');
      c.width = 640;
      c.height = 400;
      const ctx = c.getContext('2d');
      ctx.fillStyle = '#d8e3e6';
      ctx.fillRect(0, 0, 640, 400);

      // Steps & upper landing
      ctx.fillStyle = '#64748b';
      for (let i = 0; i < 4; i++) {
        ctx.fillRect(240 + i * 50, 280 - i * 32, 320 - i * 50, 32);
      }

      if (modelType === 'ramp') {
        // Ramp rises to target height then continues flat at constant height
        ctx.fillStyle = '#0f766e';
        ctx.beginPath();
        ctx.moveTo(85, 312);
        ctx.lineTo(290, 184);
        ctx.lineTo(425, 184);
        ctx.lineTo(425, 312);
        ctx.closePath();
        ctx.fill();

        // Handrail following slope + flat top
        ctx.strokeStyle = '#cbd5e1';
        ctx.lineWidth = 4;
        ctx.beginPath();
        ctx.moveTo(85, 272);
        ctx.lineTo(290, 144);
        ctx.lineTo(425, 144);
        ctx.stroke();
      } else {
        ctx.fillStyle = '#07474e';
        ctx.fillRect(340, 120, 75, 64);
        ctx.fillStyle = '#d97706';
        ctx.fillRect(305, 184, 82, 18);
      }
      return c.toDataURL('image/png');
    }

    async function loadPosts() {
      try {
        const res = await fetch('/api/posts');
        const data = await res.json();
        posts = data.posts || [];
      } catch (_) {}
      renderFeed();
    }

    function escapeHtml(s) {
      return String(s).replace(/[&<>"']/g, ch => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[ch]));
    }

    function renderFeed() {
      const feed = document.getElementById('view-feed');
      feed.innerHTML = posts.map(p => {
        const pct = Math.min(100, Math.round((p.votes / Math.max(1, p.goal)) * 100));
        const imgSrc = p.photo_data || buildPreviewIllustration(p.model_type);
        return `
          <article class="post-card">
            <div class="post-head">
              <h2 class="post-title">${escapeHtml(p.title)}</h2>
              <span class="post-author">${escapeHtml(p.author || '@MemberDI')}</span>
            </div>
            <div class="post-media">
              <img src="${imgSrc}" alt="${escapeHtml(p.title)}" />
            </div>
            <div class="post-footer">
              <div class="vote-wrap">
                <button class="upvote-btn" data-upvote="${p.id}">Upvote (${p.votes})</button>
                <div class="goal-bar-outer">
                  <div class="goal-bar-inner" style="width:${pct}%;"></div>
                </div>
                <span class="goal-meta">${p.votes}/${p.goal} · €${p.estimated_cost}</span>
              </div>
              <button class="report-btn" data-report="${p.id}">Report</button>
            </div>
          </article>
        `;
      }).join('');

      feed.querySelectorAll('[data-upvote]').forEach(btn => {
        btn.addEventListener('click', async () => {
          const id = btn.dataset.upvote;
          const item = posts.find(x => x.id === id);
          if (item) item.votes += 1;
          renderFeed();
          try {
            await fetch(`/api/posts/${id}/upvote`, { method: 'POST' });
          } catch (_) {}
        });
      });

      feed.querySelectorAll('[data-report]').forEach(btn => {
        btn.addEventListener('click', () => openReportModal(btn.dataset.report));
      });
    }

    // -----------------------------------------------------------------------
    // POST FLOW: 1. CAMERA/AR -> 2. 3D EDITOR -> 3. TITLE
    // -----------------------------------------------------------------------
    let edScene, edCamera, edRenderer, edControls, edModelGroup;

    function ensure3DEditor() {
      const mount = document.getElementById('editor-three-mount');
      if (edRenderer) {
        edRenderer.setSize(mount.clientWidth || 320, mount.clientHeight || 340);
        return;
      }
      edScene = new THREE.Scene();
      edCamera = new THREE.PerspectiveCamera(50, (mount.clientWidth || 320) / (mount.clientHeight || 340), 0.1, 40);
      edCamera.position.set(2.4, 1.95, 2.85);

      edRenderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
      edRenderer.setSize(mount.clientWidth || 320, mount.clientHeight || 340);
      mount.innerHTML = '';
      mount.appendChild(edRenderer.domElement);

      edControls = new OrbitControls(edCamera, edRenderer.domElement);
      edControls.enableDamping = true;

      edScene.add(new THREE.HemisphereLight(0xffffff, 0x334155, 1.5));
      const dir = new THREE.DirectionalLight(0xffffff, 1.0);
      dir.position.set(3, 5, 3);
      edScene.add(dir);

      edScene.add(new THREE.GridHelper(6, 12, 0x64748b, 0x334155));

      rebuild3DEditorModel();

      edRenderer.setAnimationLoop(() => {
        edControls.update();
        edRenderer.render(edScene, edCamera);
      });
    }

    function rebuild3DEditorModel() {
      if (!edScene) return;
      if (edModelGroup) edScene.remove(edModelGroup);

      const wrapper = new THREE.Group();
      if (selectedModel === 'ramp') {
        const slopeLen = hiddenTelemetry?.rampSlopeLen || 1.45;
        const flatLen = hiddenTelemetry?.flatLandingLen ?? 0.55;
        const height = hiddenTelemetry?.deltaH || 0.36;
        const ramp = buildRealisticRampGroup({
          slopeLen,
          flatLandingLen: flatLen,
          height,
          width: 0.92,
          opacity: 0.96
        });
        ramp.position.set(-(slopeLen + flatLen) / 2, 0, 0);
        wrapper.add(ramp);
      } else {
        const height = hiddenTelemetry?.deltaH || 0.42;
        const lift = buildRealisticLiftGroup({
          height,
          width: 0.88,
          depth: 0.80,
          opacity: 0.96
        });
        wrapper.add(lift);
      }

      wrapper.rotation.y = THREE.MathUtils.degToRad(modelRotY);
      wrapper.scale.setScalar(modelScale);
      edModelGroup = wrapper;
      edScene.add(edModelGroup);
    }

    async function openCameraFirstStep() {
      capturedPhoto = '';
      hiddenTelemetry = null;
      document.getElementById('step-camera').style.display = 'block';
      document.getElementById('step-editor').style.display = 'none';
      document.getElementById('step-title').style.display = 'none';

      if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
        try {
          cameraStream = await navigator.mediaDevices.getUserMedia({
            video: { facingMode: { ideal: 'environment' } },
            audio: false
          });
          document.getElementById('camera-video').srcObject = cameraStream;
        } catch (_) {}
      }
    }

    function stopCamera() {
      if (cameraStream) {
        cameraStream.getTracks().forEach(t => t.stop());
        cameraStream = null;
      }
    }

    function enter3DEditorStep(photoUrl) {
      capturedPhoto = photoUrl;
      stopCamera();
      document.getElementById('step-camera').style.display = 'none';
      document.getElementById('step-editor').style.display = 'block';
      document.getElementById('step-title').style.display = 'none';

      const bgImg = document.getElementById('editor-bg-img');
      if (capturedPhoto) {
        bgImg.src = capturedPhoto;
        bgImg.style.display = 'block';
      } else {
        bgImg.style.display = 'none';
      }

      document.getElementById('model-ramp-btn').classList.toggle('active', selectedModel === 'ramp');
      document.getElementById('model-lift-btn').classList.toggle('active', selectedModel === 'chair_lift');
      ensure3DEditor();
      rebuild3DEditorModel();
    }

    document.getElementById('btn-take-photo').addEventListener('click', () => {
      const video = document.getElementById('camera-video');
      const canvas = document.getElementById('snapshot-canvas');
      if (video.videoWidth && video.videoHeight) {
        canvas.width = video.videoWidth;
        canvas.height = video.videoHeight;
        canvas.getContext('2d').drawImage(video, 0, 0);
        enter3DEditorStep(canvas.toDataURL('image/jpeg', 0.82));
      } else {
        enter3DEditorStep(buildPreviewIllustration(selectedModel));
      }
    });

    document.getElementById('input-photo-file').addEventListener('change', e => {
      const f = e.target.files?.[0];
      if (!f) return;
      const reader = new FileReader();
      reader.onload = () => enter3DEditorStep(String(reader.result || ''));
      reader.readAsDataURL(f);
    });

    document.getElementById('model-ramp-btn').addEventListener('click', () => {
      selectedModel = 'ramp';
      document.getElementById('model-ramp-btn').classList.add('active');
      document.getElementById('model-lift-btn').classList.remove('active');
      rebuild3DEditorModel();
    });

    document.getElementById('model-lift-btn').addEventListener('click', () => {
      selectedModel = 'chair_lift';
      document.getElementById('model-lift-btn').classList.add('active');
      document.getElementById('model-ramp-btn').classList.remove('active');
      rebuild3DEditorModel();
    });

    document.getElementById('btn-rot-left').addEventListener('click', () => {
      modelRotY -= 15;
      rebuild3DEditorModel();
    });
    document.getElementById('btn-rot-right').addEventListener('click', () => {
      modelRotY += 15;
      rebuild3DEditorModel();
    });
    document.getElementById('btn-scale-up').addEventListener('click', () => {
      modelScale = Math.min(1.6, Number((modelScale + 0.1).toFixed(2)));
      rebuild3DEditorModel();
    });
    document.getElementById('btn-scale-down').addEventListener('click', () => {
      modelScale = Math.max(0.7, Number((modelScale - 0.1).toFixed(2)));
      rebuild3DEditorModel();
    });
    document.getElementById('btn-retake').addEventListener('click', () => {
      openCameraFirstStep();
    });

    document.getElementById('btn-go-title').addEventListener('click', () => {
      document.getElementById('step-editor').style.display = 'none';
      document.getElementById('step-title').style.display = 'block';
      document.getElementById('post-title-input').focus();
    });

    document.getElementById('btn-back-editor').addEventListener('click', () => {
      document.getElementById('step-title').style.display = 'none';
      document.getElementById('step-editor').style.display = 'block';
    });

    document.getElementById('btn-submit-post').addEventListener('click', async () => {
      const titleEl = document.getElementById('post-title-input');
      const title = (titleEl.value || '').trim() || 'Νέο Σημείο Πρόσβασης';
      try {
        await fetch('/api/posts', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            title,
            model_type: selectedModel,
            photo_data: capturedPhoto,
            zone: pendingMapCoords.zone,
            map_x: pendingMapCoords.map_x,
            map_y: pendingMapCoords.map_y,
            hidden_compliance: hiddenTelemetry || { availLen: 1.8, deltaH: 0.22 }
          })
        });
      } catch (_) {}

      titleEl.value = '';
      modelRotY = 0;
      modelScale = 1.0;
      switchTab('feed');
    });

    // -----------------------------------------------------------------------
    // LIVE WEBXR AR SESSION (REALISTIC RAMP WITH FLAT LANDING AT TARGET HEIGHT)
    // -----------------------------------------------------------------------
    let xrSession = null;
    let xrRenderer = null;
    let xrScene = null;
    let xrCamera = null;
    let xrReticle = null;
    let xrWorld = null;
    let hitTestSource = null;
    let xrSteps = [];
    let pStart = null, pEnd = null, pTop = null, lastHit = null;

    function evaluateStealthCompliance(availLen, deltaH) {
      const neededRampLen = deltaH / HIDDEN_POLICY.maxRampSlope;
      const fitsRamp = availLen >= neededRampLen && HIDDEN_POLICY.defaultWidthM >= HIDDEN_POLICY.minClearWidthM;
      const choice = fitsRamp ? 'ramp' : (HIDDEN_POLICY.hasWall ? 'chair_lift' : 'ramp');

      // Once the ramp reaches `deltaH` at `rampSlopeLen`, any remaining length
      // continues completely flat (0% extra incline) at height `deltaH`.
      const rampSlopeLen = Math.min(neededRampLen, availLen);
      const flatLandingLen = Math.max(0, availLen - rampSlopeLen);

      return {
        choice,
        status: fitsRamp ? 'PASS' : 'ADAPTED_LIFT',
        availLen: Number(availLen.toFixed(3)),
        deltaH: Number(deltaH.toFixed(3)),
        neededRampLen: Number(neededRampLen.toFixed(3)),
        rampSlopeLen: Number(rampSlopeLen.toFixed(3)),
        flatLandingLen: Number(flatLandingLen.toFixed(3))
      };
    }

    document.getElementById('btn-launch-ar').addEventListener('click', async () => {
      if (!navigator.xr) {
        alert('Το WebXR AR υποστηρίζεται σε Android Chrome μέσω HTTPS.');
        return;
      }
      const supported = await navigator.xr.isSessionSupported('immersive-ar').catch(() => false);
      if (!supported) {
        alert('Η συσκευή δεν υποστηρίζει immersive-ar.');
        return;
      }

      stopCamera();
      const arHud = document.getElementById('ar-hud');
      arHud.style.display = 'flex';

      xrScene = new THREE.Scene();
      xrCamera = new THREE.PerspectiveCamera(70, window.innerWidth / window.innerHeight, 0.01, 20);
      xrRenderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
      xrRenderer.setSize(window.innerWidth, window.innerHeight);
      xrRenderer.xr.enabled = true;
      document.body.appendChild(xrRenderer.domElement);

      xrScene.add(new THREE.HemisphereLight(0xffffff, 0x444444, 1.5));
      const dLight = new THREE.DirectionalLight(0xffffff, 0.9);
      dLight.position.set(2, 4, 2);
      xrScene.add(dLight);

      xrReticle = new THREE.Mesh(
        new THREE.RingGeometry(0.05, 0.07, 32).rotateX(-Math.PI / 2),
        new THREE.MeshBasicMaterial({ color: 0x38bdf8 })
      );
      xrReticle.matrixAutoUpdate = false;
      xrReticle.visible = false;
      xrScene.add(xrReticle);

      xrWorld = new THREE.Group();
      xrScene.add(xrWorld);

      xrSession = await navigator.xr.requestSession('immersive-ar', {
        requiredFeatures: ['hit-test'],
        optionalFeatures: ['dom-overlay'],
        domOverlay: { root: arHud }
      });
      xrRenderer.xr.setReferenceSpaceType('local');
      await xrRenderer.xr.setSession(xrSession);

      const viewerSpace = await xrSession.requestReferenceSpace('viewer');
      hitTestSource = await xrSession.requestHitTestSource({ space: viewerSpace });

      xrSession.addEventListener('end', () => {
        arHud.style.display = 'none';
        if (xrRenderer && xrRenderer.domElement) xrRenderer.domElement.remove();
        xrSession = null;
        hitTestSource = null;
      });

      xrRenderer.setAnimationLoop((_, frame) => {
        if (frame && hitTestSource) {
          const refSpace = xrRenderer.xr.getReferenceSpace();
          const hits = frame.getHitTestResults(hitTestSource);
          if (hits.length > 0) {
            xrReticle.visible = true;
            xrReticle.matrix.fromArray(hits[0].getPose(refSpace).transform.matrix);
            lastHit = new THREE.Vector3().setFromMatrixPosition(xrReticle.matrix);
          } else {
            xrReticle.visible = false;
          }
        }
        xrRenderer.render(xrScene, xrCamera);
      });
    });

    function syncArButtons() {
      document.getElementById('ar-step-1').disabled = xrSteps.includes('s');
      document.getElementById('ar-step-2').disabled = !xrSteps.includes('s') || xrSteps.includes('e');
      document.getElementById('ar-step-3').disabled = !xrSteps.includes('e') || xrSteps.includes('t');
      document.getElementById('ar-undo').disabled = xrSteps.length === 0;
    }

    function rebuildArPreview() {
      if (!xrWorld) return;
      xrWorld.clear();
      document.getElementById('ar-confirm').style.display = 'none';

      [pStart, pEnd, pTop].filter(Boolean).forEach(pt => {
        const dot = new THREE.Mesh(
          new THREE.SphereGeometry(0.02, 12, 12),
          new THREE.MeshBasicMaterial({ color: 0x38bdf8 })
        );
        dot.position.copy(pt);
        xrWorld.add(dot);
      });

      if (pStart && pEnd && pTop) {
        const dx = pEnd.x - pStart.x;
        const dz = pEnd.z - pStart.z;
        const availLen = Math.max(Math.hypot(dx, dz), 0.25);
        const deltaH = Math.max(Math.abs(pTop.y - pStart.y), 0.06);
        const yawAngle = Math.atan2(-dz, dx);

        hiddenTelemetry = evaluateStealthCompliance(availLen, deltaH);
        selectedModel = hiddenTelemetry.choice;

        const modelObj = selectedModel === 'ramp'
          ? buildRealisticRampGroup({
              slopeLen: hiddenTelemetry.rampSlopeLen,
              flatLandingLen: hiddenTelemetry.flatLandingLen,
              height: deltaH,
              width: 0.92,
              opacity: 0.85
            })
          : buildRealisticLiftGroup({
              height: deltaH,
              width: 0.88,
              depth: 0.80,
              opacity: 0.85
            });

        modelObj.position.copy(pStart);
        modelObj.rotation.y = yawAngle;
        xrWorld.add(modelObj);

        document.getElementById('ar-confirm').style.display = 'inline-block';
        document.getElementById('ar-hint').textContent = 'Προτείνεται λύση στον χώρο. Πατά «Ναι, θέλω εδώ».';
      }
    }

    document.getElementById('ar-step-1').addEventListener('click', () => {
      if (!lastHit) return;
      pStart = lastHit.clone();
      xrSteps.push('s');
      syncArButtons();
      rebuildArPreview();
      document.getElementById('ar-hint').textContent = '2/3: Στόχευσε το τέλος του διαθέσιμου χώρου.';
    });

    document.getElementById('ar-step-2').addEventListener('click', () => {
      if (!lastHit) return;
      pEnd = lastHit.clone();
      xrSteps.push('e');
      syncArButtons();
      rebuildArPreview();
      document.getElementById('ar-hint').textContent = '3/3: Στόχευσε το πάνω επίπεδο (σκαλοπάτι).';
    });

    document.getElementById('ar-step-3').addEventListener('click', () => {
      if (!lastHit) return;
      pTop = lastHit.clone();
      xrSteps.push('t');
      syncArButtons();
      rebuildArPreview();
    });

    document.getElementById('ar-undo').addEventListener('click', () => {
      const last = xrSteps.pop();
      if (last === 't') pTop = null;
      if (last === 'e') pEnd = null;
      if (last === 's') pStart = null;
      syncArButtons();
      rebuildArPreview();
    });

    document.getElementById('ar-confirm').addEventListener('click', async () => {
      const preview = buildPreviewIllustration(selectedModel);
      if (xrSession) await xrSession.end();
      enter3DEditorStep(preview);
    });

    document.getElementById('btn-exit-ar').addEventListener('click', async () => {
      if (xrSession) await xrSession.end();
    });

    // -----------------------------------------------------------------------
    // REPORT MODAL (OBSTACLE / NOT USEFUL + ALTERNATIVE IDEA)
    // -----------------------------------------------------------------------
    const reportModal = document.getElementById('report-modal');

    function openReportModal(postId) {
      reportingPostId = postId;
      reportReason = 'obstacle';
      conflictPhoto = '';
      document.getElementById('conflict-title').value = '';
      document.getElementById('conflict-model').value = '';
      document.getElementById('rep-obstacle').classList.add('active');
      document.getElementById('rep-not-useful').classList.remove('active');
      reportModal.classList.add('open');
    }

    document.getElementById('rep-obstacle').addEventListener('click', () => {
      reportReason = 'obstacle';
      document.getElementById('rep-obstacle').classList.add('active');
      document.getElementById('rep-not-useful').classList.remove('active');
    });

    document.getElementById('rep-not-useful').addEventListener('click', () => {
      reportReason = 'not_useful';
      document.getElementById('rep-not-useful').classList.add('active');
      document.getElementById('rep-obstacle').classList.remove('active');
    });

    document.getElementById('conflict-photo-file').addEventListener('change', e => {
      const f = e.target.files?.[0];
      if (!f) return;
      const reader = new FileReader();
      reader.onload = () => { conflictPhoto = String(reader.result || ''); };
      reader.readAsDataURL(f);
    });

    document.getElementById('btn-cancel-report').addEventListener('click', () => {
      reportModal.classList.remove('open');
    });

    document.getElementById('btn-send-report').addEventListener('click', async () => {
      if (!reportingPostId) return;
      try {
        await fetch(`/api/posts/${reportingPostId}/report`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            reason: reportReason,
            conflict_title: document.getElementById('conflict-title').value.trim(),
            conflict_model: document.getElementById('conflict-model').value,
            conflict_photo: conflictPhoto
          })
        });
      } catch (_) {}
      reportModal.classList.remove('open');
      await loadPosts();
    });

    // -----------------------------------------------------------------------
    // CAMPUS MAP (GESTURE PAN + PINCH/WHEEL ZOOM, SINGLE BOTTOM CARD)
    // -----------------------------------------------------------------------
    const mapViewport = document.getElementById('map-viewport');
    const mapCanvas = document.getElementById('map-canvas');
    let mapScale = 0.85;
    let mapTx = -95;
    let mapTy = -60;

    function updateMapTransform() {
      mapScale = Math.max(0.55, Math.min(2.4, mapScale));
      mapCanvas.style.transform = `translate(${mapTx}px, ${mapTy}px) scale(${mapScale})`;
    }
    updateMapTransform();

    const pointers = new Map();
    let dragging = false;
    let startDragX = 0;
    let startDragY = 0;
    let pinchStartDist = null;

    mapViewport.addEventListener('pointerdown', e => {
      if (e.target.classList.contains('map-pin')) return;
      pointers.set(e.pointerId, { x: e.clientX, y: e.clientY });
      if (pointers.size === 1) {
        dragging = true;
        startDragX = e.clientX - mapTx;
        startDragY = e.clientY - mapTy;
      } else if (pointers.size === 2) {
        dragging = false;
        const pts = Array.from(pointers.values());
        pinchStartDist = Math.hypot(pts[0].x - pts[1].x, pts[0].y - pts[1].y);
      }
    });

    mapViewport.addEventListener('pointermove', e => {
      if (!pointers.has(e.pointerId)) return;
      pointers.set(e.pointerId, { x: e.clientX, y: e.clientY });

      if (pointers.size === 2) {
        const pts = Array.from(pointers.values());
        const dist = Math.hypot(pts[0].x - pts[1].x, pts[0].y - pts[1].y);
        if (pinchStartDist && dist > 0) {
          mapScale *= dist / pinchStartDist;
          updateMapTransform();
        }
        pinchStartDist = dist;
      } else if (dragging) {
        mapTx = e.clientX - startDragX;
        mapTy = e.clientY - startDragY;
        updateMapTransform();
      }
    });

    function releasePointer(e) {
      pointers.delete(e.pointerId);
      if (pointers.size < 2) pinchStartDist = null;
      if (pointers.size === 0) dragging = false;
    }
    mapViewport.addEventListener('pointerup', releasePointer);
    mapViewport.addEventListener('pointercancel', releasePointer);

    mapViewport.addEventListener('wheel', e => {
      e.preventDefault();
      mapScale *= e.deltaY < 0 ? 1.1 : 0.9;
      updateMapTransform();
    }, { passive: false });

    function renderMapPins() {
      const layer = document.getElementById('map-pins-layer');
      layer.innerHTML = '';
      if (!selectedPinPost && posts.length > 0) {
        selectedPinPost = posts[0];
      }

      posts.forEach(p => {
        const pin = document.createElement('div');
        pin.className = 'map-pin' + (selectedPinPost && selectedPinPost.id === p.id ? ' selected' : '');
        pin.style.left = `${(p.map_x || 0.5) * 960}px`;
        pin.style.top = `${(p.map_y || 0.5) * 680}px`;
        pin.addEventListener('click', ev => {
          ev.stopPropagation();
          selectedPinPost = p;
          pendingMapCoords = {
            map_x: p.map_x || 0.5,
            map_y: p.map_y || 0.5,
            zone: p.zone || 'Τμήμα Πληροφορικής ΕΚΠΑ'
          };
          renderMapPins();
        });
        layer.appendChild(pin);
      });

      const info = document.getElementById('map-selected-info');
      if (selectedPinPost) {
        info.innerHTML = `<strong>${escapeHtml(selectedPinPost.title)}</strong> (${escapeHtml(selectedPinPost.zone || '')}) · ${selectedPinPost.votes}/${selectedPinPost.goal} ψήφοι · €${selectedPinPost.estimated_cost}`;
      } else {
        info.textContent = 'Επίλεξε πινέζα στον χάρτη';
      }
    }

    document.getElementById('map-propose-btn').addEventListener('click', () => {
      switchTab('post');
    });

    loadPosts();
  </script>
</body>
</html>
