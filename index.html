<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>Closet Tracker — Laundry & Hallway Vision</title>
  <style>
    :root {
      --bg: #0f172a;
      --panel: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --green: #22c55e;
      --amber: #f59e0b;
      --red: #ef4444;
      --border: #334155;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      overflow-x: hidden;
    }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 14px;
      background: var(--panel);
      border-bottom: 1px solid var(--border);
      gap: 8px;
      flex-wrap: wrap;
    }

    .brand {
      font-weight: 700;
      font-size: 1rem;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .status-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: var(--red);
      display: inline-block;
    }
    .status-dot.active { background: var(--green); box-shadow: 0 0 8px var(--green); }

    .mode-switch {
      display: flex;
      background: var(--bg);
      border-radius: 8px;
      padding: 3px;
      border: 1px solid var(--border);
    }

    .mode-btn {
      border: none;
      background: transparent;
      color: var(--muted);
      padding: 7px 14px;
      border-radius: 6px;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
    }
    .mode-btn.active {
      background: var(--accent);
      color: #0f172a;
    }

    .header-actions {
      display: flex;
      gap: 6px;
    }

    button.ctrl-btn {
      background: var(--bg);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 7px 11px;
      font-size: 0.8rem;
      font-weight: 600;
      cursor: pointer;
    }
    button.ctrl-btn.primary { background: var(--green); color: #052e16; border-color: var(--green); }
    button.ctrl-btn.danger { background: var(--red); color: #fff; border-color: var(--red); }

    .main-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 12px;
      padding: 12px;
      flex: 1;
    }

    @media (min-width: 820px) {
      .main-grid { grid-template-columns: 1.15fr 0.85fr; }
    }

    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }

    .viewport-wrap {
      position: relative;
      width: 100%;
      aspect-ratio: 4 / 3;
      background: #000;
      overflow: hidden;
    }

    video, #overlayCanvas {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    #overlayCanvas { pointer-events: none; }

    .flash {
      position: absolute;
      inset: 0;
      background: rgba(34, 197, 94, 0.45);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease;
    }
    .flash.on { opacity: 1; }

    .hud {
      position: absolute;
      left: 10px;
      right: 10px;
      bottom: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      pointer-events: none;
      gap: 8px;
    }

    .badge {
      background: rgba(15, 23, 42, 0.82);
      border: 1px solid rgba(255, 255, 255, 0.15);
      padding: 5px 10px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 600;
      backdrop-filter: blur(4px);
    }

    .controls-bar {
      padding: 12px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 10px;
      border-top: 1px solid var(--border);
    }

    .slider-group {
      display: flex;
      flex-direction: column;
      gap: 4px;
      font-size: 0.78rem;
      color: var(--muted);
    }
    .slider-group label {
      display: flex;
      justify-content: space-between;
      color: var(--text);
      font-weight: 500;
    }
    input[type="range"] { width: 100%; accent-color: var(--accent); }

    .manual-row {
      padding: 10px 12px;
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      border-top: 1px solid var(--border);
      background: rgba(15, 23, 42, 0.4);
    }

    .tabs {
      display: flex;
      border-bottom: 1px solid var(--border);
      background: rgba(15, 23, 42, 0.5);
    }
    .tab-btn {
      flex: 1;
      padding: 11px 6px;
      border: none;
      background: transparent;
      color: var(--muted);
      font-size: 0.84rem;
      font-weight: 600;
      cursor: pointer;
      border-bottom: 2px solid transparent;
    }
    .tab-btn.active {
      color: var(--accent);
      border-bottom-color: var(--accent);
    }

    .inventory-toolbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 8px 12px;
      border-bottom: 1px solid var(--border);
      font-size: 0.8rem;
      color: var(--muted);
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
      gap: 10px;
      padding: 12px;
      overflow-y: auto;
      max-height: 62vh;
    }

    .item {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 10px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }

    .item img {
      width: 100%;
      aspect-ratio: 1 / 1;
      object-fit: cover;
      background: #020617;
    }

    .item-body {
      padding: 7px;
      display: flex;
      flex-direction: column;
      gap: 4px;
      font-size: 0.74rem;
    }

    .color-row {
      display: flex;
      align-items: center;
      gap: 5px;
      font-weight: 600;
    }
    .swatch {
      width: 11px;
      height: 11px;
      border-radius: 3px;
      border: 1px solid rgba(255,255,255,0.3);
      flex-shrink: 0;
    }

    .item-actions {
      display: flex;
      gap: 4px;
      margin-top: 3px;
    }
    .item-actions button {
      flex: 1;
      padding: 5px 4px;
      font-size: 0.7rem;
      font-weight: 600;
      border-radius: 5px;
      border: 1px solid var(--border);
      background: var(--panel);
      color: var(--text);
      cursor: pointer;
    }
    .item-actions button.status-toggle { background: #1d4ed8; border-color: #2563eb; }
    .item-actions button.del-btn { flex: 0 0 28px; color: var(--red); }

    .empty {
      grid-column: 1 / -1;
      text-align: center;
      padding: 36px 12px;
      color: var(--muted);
      font-size: 0.88rem;
    }

    /* Dimmer overlay for 24/7 hallway mode */
    #dimOverlay {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.92);
      color: #475569;
      display: none;
      align-items: center;
      justify-content: center;
      flex-direction: column;
      gap: 10px;
      z-index: 999;
      font-size: 0.95rem;
    }
    #dimOverlay.on { display: flex; }

    canvas.hidden { display: none; }
  </style>
</head>
<body>

  <header>
    <div class="brand">
      <span id="statusDot" class="status-dot"></span>
      Closet Tracker
    </div>

    <div class="mode-switch">
      <button id="btnLaundry" class="mode-btn active">Laundry Mode</button>
      <button id="btnHallway" class="mode-btn">Hallway Mode</button>
    </div>

    <div class="header-actions">
      <button id="btnStart" class="ctrl-btn primary">Start Camera</button>
      <button id="btnFlip" class="ctrl-btn">Flip Cam</button>
      <button id="btnDim" class="ctrl-btn">Dim</button>
    </div>
  </header>

  <main class="main-grid">
    <!-- Camera Panel -->
    <section class="card">
      <div class="viewport-wrap">
        <video id="video" playsinline muted autoplay></video>
        <canvas id="overlayCanvas"></canvas>
        <div id="flash" class="flash"></div>
        <div class="hud">
          <span id="stateBadge" class="badge">Camera stopped</span>
          <span id="motionBadge" class="badge">Motion: 0%</span>
        </div>
      </div>

      <div class="controls-bar">
        <div class="slider-group">
          <label><span>Sensitivity</span><span id="lblSens">18</span></label>
          <input id="rngSens" type="range" min="5" max="60" value="18" />
        </div>
        <div class="slider-group" id="settleWrap">
          <label><span>Hold-Still (sec)</span><span id="lblSettle">0.6s</span></label>
          <input id="rngSettle" type="range" min="0.2" max="2.0" step="0.1" value="0.6" />
        </div>
        <div class="slider-group" id="tripWrap" style="display:none;">
          <label><span>Tripwire X (%)</span><span id="lblTrip">50%</span></label>
          <input id="rngTrip" type="range" min="15" max="85" value="50" />
        </div>
        <div class="slider-group">
          <label><span>Cooldown (sec)</span><span id="lblCool">2.5s</span></label>
          <input id="rngCool" type="range" min="1" max="20" step="0.5" value="2.5" />
        </div>
      </div>

      <div class="manual-row">
        <button id="btnSnap" class="ctrl-btn">Manual Snap Now</button>
        <button id="btnSound" class="ctrl-btn">Beep: ON</button>
        <button id="btnWake" class="ctrl-btn">Wake Lock: OFF</button>
      </div>
    </section>

    <!-- Inventory Panel -->
    <section class="card">
      <div class="tabs">
        <button class="tab-btn active" data-tab="clean">Clean (<span id="cntClean">0</span>)</button>
        <button class="tab-btn" data-tab="worn">Laundry (<span id="cntWorn">0</span>)</button>
        <button class="tab-btn" data-tab="unmatched">Hallway Log (<span id="cntUnmatched">0</span>)</button>
      </div>

      <div class="inventory-toolbar">
        <span id="dbStatus">IndexedDB ready</span>
        <button id="btnResetWash" class="ctrl-btn">Wash Done (Reset All)</button>
      </div>

      <div id="grid" class="grid">
        <div class="empty">No items yet. Start the camera in Laundry Mode to auto-capture garments.</div>
      </div>
    </section>
  </main>

  <div id="dimOverlay">
    <div id="dimStatus">Hallway Monitoring Active</div>
    <small>Tap anywhere to wake screen</small>
  </div>

  <!-- Offscreen canvases for pixel diffing & snapshots -->
  <canvas id="workCanvas" class="hidden" width="160" height="120"></canvas>
  <canvas id="snapCanvas" class="hidden" width="480" height="360"></canvas>

  <script>
    // ---------- State ----------
    const DB_NAME = 'ClosetTrackerDB';
    const STORE_NAME = 'garments';
    let db = null;
    let stream = null;
    let facingMode = 'environment';
    let mode = 'laundry'; // 'laundry' | 'hallway'
    let activeTab = 'clean';
    let running = false;
    let soundOn = true;
    let wakeLock = null;
    let rafId = null;

    // Motion tracking state
    let prevFrame = null;
    let laundryPhase = 'idle'; // 'idle' | 'moving' | 'settling'
    let settleStart = 0;
    let lastCaptureTime = 0;
    let lastMotionScore = 0;

    // ---------- DOM ----------
    const video = document.getElementById('video');
    const overlayCanvas = document.getElementById('overlayCanvas');
    const octx = overlayCanvas.getContext('2d');
    const workCanvas = document.getElementById('workCanvas');
    const wctx = workCanvas.getContext('2d', { willReadFrequently: true });
    const snapCanvas = document.getElementById('snapCanvas');
    const sctx = snapCanvas.getContext('2d', { willReadFrequently: true });

    const statusDot = document.getElementById('statusDot');
    const stateBadge = document.getElementById('stateBadge');
    const motionBadge = document.getElementById('motionBadge');
    const flash = document.getElementById('flash');
    const btnStart = document.getElementById('btnStart');
    const btnFlip = document.getElementById('btnFlip');
    const btnDim = document.getElementById('btnDim');
    const dimOverlay = document.getElementById('dimOverlay');
    const dimStatus = document.getElementById('dimStatus');
    const btnLaundry = document.getElementById('btnLaundry');
    const btnHallway = document.getElementById('btnHallway');
    const btnSnap = document.getElementById('btnSnap');
    const btnSound = document.getElementById('btnSound');
    const btnWake = document.getElementById('btnWake');
    const btnResetWash = document.getElementById('btnResetWash');
    const settleWrap = document.getElementById('settleWrap');
    const tripWrap = document.getElementById('tripWrap');
    const rngSens = document.getElementById('rngSens');
    const rngSettle = document.getElementById('rngSettle');
    const rngTrip = document.getElementById('rngTrip');
    const rngCool = document.getElementById('rngCool');
    const lblSens = document.getElementById('lblSens');
    const lblSettle = document.getElementById('lblSettle');
    const lblTrip = document.getElementById('lblTrip');
    const lblCool = document.getElementById('lblCool');
    const grid = document.getElementById('grid');

    // ---------- IndexedDB ----------
    function initDB() {
      return new Promise((resolve, reject) => {
        const req = indexedDB.open(DB_NAME, 1);
        req.onupgradeneeded = (e) => {
          const d = e.target.result;
          if (!d.objectStoreNames.contains(STORE_NAME)) {
            d.createObjectStore(STORE_NAME, { keyPath: 'id', autoIncrement: true });
          }
        };
        req.onsuccess = (e) => {
          db = e.target.result;
          resolve(db);
          renderInventory();
        };
        req.onerror = (e) => reject(e);
      });
    }

    function dbAdd(item) {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, 'readwrite');
        const req = tx.objectStore(STORE_NAME).add(item);
        req.onsuccess = () => resolve(req.result);
        req.onerror = reject;
      });
    }

    function dbPut(item) {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, 'readwrite');
        const req = tx.objectStore(STORE_NAME).put(item);
        req.onsuccess = () => resolve(req.result);
        req.onerror = reject;
      });
    }

    function dbDelete(id) {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, 'readwrite');
        const req = tx.objectStore(STORE_NAME).delete(id);
        req.onsuccess = () => resolve();
        req.onerror = reject;
      });
    }

    function dbGetAll() {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, 'readonly');
        const req = tx.objectStore(STORE_NAME).getAll();
        req.onsuccess = () => resolve(req.result || []);
        req.onerror = reject;
      });
    }

    // ---------- Audio Beep ----------
    function beep(freq = 880, dur = 0.09) {
      if (!soundOn) return;
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'sine';
        osc.frequency.value = freq;
        gain.gain.value = 0.12;
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        setTimeout(() => { osc.stop(); ctx.close(); }, dur * 1000);
      } catch (_) {}
    }

    // ---------- Wake Lock ----------
    async function requestWakeLock() {
      if (!('wakeLock' in navigator)) return;
      try {
        wakeLock = await navigator.wakeLock.request('screen');
        btnWake.textContent = 'Wake Lock: ON';
        wakeLock.addEventListener('release', () => {
          btnWake.textContent = 'Wake Lock: OFF';
        });
      } catch (_) {}
    }

    // ---------- Color Signature Helper ----------
    function computeAvgRGB(canvas, ctx) {
      // Sample center 40% x 50% (where the garment torso naturally sits)
      const w = canvas.width;
      const h = canvas.height;
      const x0 = Math.floor(w * 0.30);
      const y0 = Math.floor(h * 0.25);
      const sw = Math.floor(w * 0.40);
      const sh = Math.floor(h * 0.50);
      const data = ctx.getImageData(x0, y0, sw, sh).data;
      let r = 0, g = 0, b = 0, count = 0;
      for (let i = 0; i < data.length; i += 16) {
        r += data[i];
        g += data[i + 1];
        b += data[i + 2];
        count++;
      }
      return [Math.round(r / count), Math.round(g / count), Math.round(b / count)];
    }

    function rgbDist(a, b) {
      return Math.sqrt((a[0] - b[0]) ** 2 + (a[1] - b[1]) ** 2 + (a[2] - b[2]) ** 2);
    }

    function rgbToHex(rgb) {
      return '#' + rgb.map(v => v.toString(16).padStart(2, '0')).join('');
    }

    // ---------- Camera ----------
    async function startCamera() {
      stopCamera();
      try {
        stream = await navigator.mediaDevices.getUserMedia({
          video: { facingMode, width: { ideal: 1280 }, height: { ideal: 960 } },
          audio: false
        });
        video.srcObject = stream;
        await video.play();
        running = true;
        prevFrame = null;
        laundryPhase = 'idle';
        statusDot.classList.add('active');
        btnStart.textContent = 'Stop Camera';
        btnStart.classList.remove('primary');
        btnStart.classList.add('danger');
        stateBadge.textContent = mode === 'laundry' ? 'Waiting for garment…' : 'Watching tripwire…';
        requestWakeLock();
        loop();
      } catch (err) {
        alert('Camera error: ' + err.message + '\n(Make sure this page is served over HTTPS or localhost.)');
      }
    }

    function stopCamera() {
      if (rafId) cancelAnimationFrame(rafId);
      rafId = null;
      running = false;
      if (stream) {
        stream.getTracks().forEach(t => t.stop());
        stream = null;
      }
      statusDot.classList.remove('active');
      btnStart.textContent = 'Start Camera';
      btnStart.classList.add('primary');
      btnStart.classList.remove('danger');
      stateBadge.textContent = 'Camera stopped';
    }

    // ---------- Capture & Matching ----------
    async function captureFrame(source) {
      const now = Date.now();
      lastCaptureTime = now;

      // Visual flash + sound
      flash.classList.add('on');
      setTimeout(() => flash.classList.remove('on'), 220);
      beep(source === 'laundry' ? 920 : 620, 0.08);

      sctx.drawImage(video, 0, 0, snapCanvas.width, snapCanvas.height);
      const dataUrl = snapCanvas.toDataURL('image/jpeg', 0.72);
      const rgb = computeAvgRGB(snapCanvas, sctx);
      const today = new Date().toISOString().slice(0, 10);

      if (source === 'laundry') {
        await dbAdd({
          img: dataUrl,
          rgb,
          status: 'clean',
          wears: 0,
          lastWorn: null,
          createdAt: now,
          label: `Garment (${rgbToHex(rgb)})`
        });
        stateBadge.textContent = 'Saved to Clean!';
      } else {
        // Hallway mode: try to match against clean items
        const items = await dbGetAll();
        const cleanItems = items.filter(i => i.status === 'clean');
        let best = null;
        let bestDist = Infinity;

        for (const item of cleanItems) {
          if (!item.rgb) continue;
          const d = rgbDist(rgb, item.rgb);
          if (d < bestDist) {
            bestDist = d;
            best = item;
          }
        }

        // Threshold for automatic color match
        if (best && bestDist < 55) {
          if (best.lastWorn !== today) {
            best.wears = (best.wears || 0) + 1;
            best.lastWorn = today;
          }
          best.status = 'worn';
          await dbPut(best);
          stateBadge.textContent = `Logged worn: ${best.label}`;
          dimStatus.textContent = `Last logged: ${best.label} (${new Date().toLocaleTimeString()})`;
        } else {
          await dbAdd({
            img: dataUrl,
            rgb,
            status: 'unmatched',
            wears: 1,
            lastWorn: today,
            createdAt: now,
            label: `Hallway (${new Date().toLocaleTimeString()})`
          });
          stateBadge.textContent = 'Logged to Hallway Log';
          dimStatus.textContent = `Hallway snap at ${new Date().toLocaleTimeString()}`;
        }
      }

      renderInventory();
    }

    // ---------- Vision Loop ----------
    function loop() {
      if (!running) return;

      const W = workCanvas.width;
      const H = workCanvas.height;
      overlayCanvas.width = overlayCanvas.clientWidth || W;
      overlayCanvas.height = overlayCanvas.clientHeight || H;
      octx.clearRect(0, 0, overlayCanvas.width, overlayCanvas.height);

      wctx.drawImage(video, 0, 0, W, H);
      const curr = wctx.getImageData(0, 0, W, H).data;

      if (prevFrame) {
        const sens = Number(rngSens.value);
        const cooldownMs = Number(rngCool.value) * 1000;
        const settleMs = Number(rngSettle.value) * 1000;
        const now = Date.now();
        const inCooldown = (now - lastCaptureTime) < cooldownMs;

        if (mode === 'laundry') {
          let diffCount = 0;
          const totalPixels = (W * H) / 4; // sample every 4th pixel
          for (let i = 0; i < curr.length; i += 16) {
            const d = (
              Math.abs(curr[i] - prevFrame[i]) +
              Math.abs(curr[i + 1] - prevFrame[i + 1]) +
              Math.abs(curr[i + 2] - prevFrame[i + 2])
            ) / 3;
            if (d > sens) diffCount++;
          }
          const pct = (diffCount / totalPixels) * 100;
          lastMotionScore = pct;
          motionBadge.textContent = `Motion: ${pct.toFixed(1)}%`;

          // Draw subtle center target box for hanging alignment
          const ow = overlayCanvas.width;
          const oh = overlayCanvas.height;
          octx.strokeStyle = laundryPhase === 'settling' ? '#22c55e' : 'rgba(56, 189, 248, 0.5)';
          octx.lineWidth = 2;
          octx.strokeRect(ow * 0.25, oh * 0.2, ow * 0.5, oh * 0.6);

          if (!inCooldown) {
            if (pct > 6.5) {
              laundryPhase = 'moving';
              stateBadge.textContent = 'Garment detected… hold still';
            } else if (laundryPhase === 'moving' && pct < 2.2) {
              laundryPhase = 'settling';
              settleStart = now;
            } else if (laundryPhase === 'settling') {
              if (pct > 4.0) {
                laundryPhase = 'moving';
              } else if ((now - settleStart) >= settleMs) {
                laundryPhase = 'idle';
                captureFrame('laundry');
              } else {
                stateBadge.textContent = 'Capturing…';
              }
            }
          }
        } else {
          // Hallway Tripwire Mode
          const tripPct = Number(rngTrip.value) / 100;
          const tx = Math.floor(W * tripPct);
          const band = 6; // pixels wide
          let diffCount = 0;
          let sampled = 0;

          for (let y = 0; y < H; y += 2) {
            for (let x = Math.max(0, tx - band); x < Math.min(W, tx + band); x++) {
              const i = (y * W + x) * 4;
              const d = (
                Math.abs(curr[i] - prevFrame[i]) +
                Math.abs(curr[i + 1] - prevFrame[i + 1]) +
                Math.abs(curr[i + 2] - prevFrame[i + 2])
              ) / 3;
              if (d > sens) diffCount++;
              sampled++;
            }
          }

          const pct = (diffCount / Math.max(1, sampled)) * 100;
          motionBadge.textContent = `Tripwire: ${pct.toFixed(1)}%`;

          // Draw tripwire line
          const lx = overlayCanvas.width * tripPct;
          octx.strokeStyle = pct > 12 ? '#ef4444' : '#38bdf8';
          octx.lineWidth = 3;
          octx.setLineDash([8, 6]);
          octx.beginPath();
          octx.moveTo(lx, 0);
          octx.lineTo(lx, overlayCanvas.height);
          octx.stroke();
          octx.setLineDash([]);

          if (!inCooldown && pct > 14) {
            captureFrame('hallway');
          }
        }
      }

      prevFrame = new Uint8ClampedArray(curr);
      rafId = requestAnimationFrame(loop);
    }

    // ---------- Inventory Rendering ----------
    async function renderInventory() {
      const items = (await dbGetAll()).sort((a, b) => b.createdAt - a.createdAt);
      const clean = items.filter(i => i.status === 'clean');
      const worn = items.filter(i => i.status === 'worn');
      const unmatched = items.filter(i => i.status === 'unmatched');

      document.getElementById('cntClean').textContent = clean.length;
      document.getElementById('cntWorn').textContent = worn.length;
      document.getElementById('cntUnmatched').textContent = unmatched.length;

      const list = activeTab === 'clean' ? clean : activeTab === 'worn' ? worn : unmatched;
      grid.innerHTML = '';

      if (list.length === 0) {
        grid.innerHTML = `<div class="empty">No items in ${activeTab === 'clean' ? 'Clean' : activeTab === 'worn' ? 'Laundry' : 'Hallway Log'}.</div>`;
        return;
      }

      for (const item of list) {
        const card = document.createElement('div');
        card.className = 'item';
        const hex = item.rgb ? rgbToHex(item.rgb) : '#64748b';
        const toggleLabel = item.status === 'clean' ? 'Mark Worn' : 'Mark Clean';

        card.innerHTML = `
          <img src="${item.img}" alt="Garment" />
          <div class="item-body">
            <div class="color-row">
              <span class="swatch" style="background:${hex}"></span>
              <span>${item.label || 'Garment'}</span>
            </div>
            <div style="color:var(--muted);">Wears: ${item.wears || 0}${item.lastWorn ? ` · ${item.lastWorn}` : ''}</div>
            <div class="item-actions">
              <button class="status-toggle" data-id="${item.id}">${toggleLabel}</button>
              <button class="del-btn" data-del="${item.id}" title="Delete">✕</button>
            </div>
          </div>
        `;
        grid.appendChild(card);
      }

      grid.querySelectorAll('[data-id]').forEach(btn => {
        btn.addEventListener('click', async () => {
          const id = Number(btn.getAttribute('data-id'));
          const all = await dbGetAll();
          const it = all.find(x => x.id === id);
          if (!it) return;
          it.status = it.status === 'clean' ? 'worn' : 'clean';
          if (it.status === 'worn') {
            it.wears = (it.wears || 0) + 1;
            it.lastWorn = new Date().toISOString().slice(0, 10);
          }
          await dbPut(it);
          renderInventory();
        });
      });

      grid.querySelectorAll('[data-del]').forEach(btn => {
        btn.addEventListener('click', async () => {
          await dbDelete(Number(btn.getAttribute('data-del')));
          renderInventory();
        });
      });
    }

    // ---------- Event Listeners ----------
    btnStart.addEventListener('click', () => (running ? stopCamera() : startCamera()));

    btnFlip.addEventListener('click', () => {
      facingMode = facingMode === 'environment' ? 'user' : 'environment';
      if (running) startCamera();
    });

    btnLaundry.addEventListener('click', () => {
      mode = 'laundry';
      btnLaundry.classList.add('active');
      btnHallway.classList.remove('active');
      settleWrap.style.display = 'flex';
      tripWrap.style.display = 'none';
      rngCool.value = 2.5;
      lblCool.textContent = '2.5s';
      laundryPhase = 'idle';
      if (running) stateBadge.textContent = 'Waiting for garment…';
    });

    btnHallway.addEventListener('click', () => {
      mode = 'hallway';
      btnHallway.classList.add('active');
      btnLaundry.classList.remove('active');
      settleWrap.style.display = 'none';
      tripWrap.style.display = 'flex';
      rngCool.value = 10;
      lblCool.textContent = '10s';
      if (running) stateBadge.textContent = 'Watching tripwire…';
    });

    btnSnap.addEventListener('click', () => {
      if (!running) return alert('Start the camera first.');
      captureFrame(mode);
    });

    btnSound.addEventListener('click', () => {
      soundOn = !soundOn;
      btnSound.textContent = `Beep: ${soundOn ? 'ON' : 'OFF'}`;
    });

    btnWake.addEventListener('click', () => requestWakeLock());

    btnDim.addEventListener('click', () => dimOverlay.classList.add('on'));
    dimOverlay.addEventListener('click', () => dimOverlay.classList.remove('on'));

    btnResetWash.addEventListener('click', async () => {
      const all = await dbGetAll();
      for (const item of all) {
        if (item.status === 'worn') {
          item.status = 'clean';
          await dbPut(item);
        }
      }
      renderInventory();
    });

    document.querySelectorAll('.tab-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        activeTab = btn.getAttribute('data-tab');
        renderInventory();
      });
    });

    rngSens.addEventListener('input', () => (lblSens.textContent = rngSens.value));
    rngSettle.addEventListener('input', () => (lblSettle.textContent = `${Number(rngSettle.value).toFixed(1)}s`));
    rngTrip.addEventListener('input', () => (lblTrip.textContent = `${rngTrip.value}%`));
    rngCool.addEventListener('input', () => (lblCool.textContent = `${rngCool.value}s`));

    // Boot
    initDB();
  </script>
</body>
</html>
