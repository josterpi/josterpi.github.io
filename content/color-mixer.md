---
title: RGB Color Mixer
url: /small-websites/color-mixer/
aliases: [/color-mixer/, /color-mixer.html]
---
  <style>
    .mixer-page {
      font-family: system-ui, sans-serif;
      color: #1a1a18;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 2rem 1rem;
    }

    .card {
      background: #fff;
      border-radius: 16px;
      border: 1px solid rgba(0,0,0,0.1);
      padding: 2rem;
      width: 100%;
      max-width: 540px;
    }

    h2 {
      font-size: 20px;
      font-weight: 500;
      margin-bottom: 0.25rem;
    }

    .subtitle {
      font-size: 14px;
      color: #666;
      margin-bottom: 2rem;
    }

    .channel {
      display: flex;
      align-items: center;
      gap: 14px;
      margin-bottom: 1.25rem;
    }

    .channel-swatch {
      width: 36px;
      height: 36px;
      border-radius: 8px;
      flex-shrink: 0;
      border: 1px solid rgba(0,0,0,0.1);
      transition: background 0.05s;
    }

    .channel-label {
      font-size: 14px;
      font-weight: 500;
      width: 52px;
      flex-shrink: 0;
    }

    input[type=range] {
      flex: 1;
      -webkit-appearance: none;
      appearance: none;
      height: 4px;
      border-radius: 4px;
      outline: none;
      cursor: pointer;
    }

    #r-slider { background: linear-gradient(to right, #000, #ff0000); }
    #g-slider { background: linear-gradient(to right, #000, #00cc44); }
    #b-slider { background: linear-gradient(to right, #000, #0055ff); }

    input[type=range]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 18px;
      height: 18px;
      border-radius: 50%;
      background: #fff;
      border: 2px solid #999;
      cursor: pointer;
    }

    input[type=range]::-moz-range-thumb {
      width: 18px;
      height: 18px;
      border-radius: 50%;
      background: #fff;
      border: 2px solid #999;
      cursor: pointer;
    }

    .channel-val {
      font-size: 13px;
      font-family: monospace;
      color: #888;
      width: 28px;
      text-align: right;
      flex-shrink: 0;
    }

    hr {
      border: none;
      border-top: 1px solid rgba(0,0,0,0.08);
      margin: 1.75rem 0;
    }

    .output-section {
      display: flex;
      gap: 1rem;
      align-items: stretch;
    }

    .output-swatch {
      flex: 1;
      min-height: 130px;
      border-radius: 12px;
      border: 1px solid rgba(0,0,0,0.1);
      transition: background 0.08s;
    }

    .output-info {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: center;
      gap: 8px;
    }

    .hex-display {
      font-size: 22px;
      font-weight: 500;
      font-family: monospace;
      margin-bottom: 4px;
    }

    .output-row {
      display: flex;
      justify-content: space-between;
      font-size: 13px;
    }

    .output-label { color: #888; }
    .output-value { font-family: monospace; font-weight: 500; }

    .components-row {
      display: flex;
      gap: 10px;
      margin-top: 1.25rem;
    }

    .comp-chip {
      flex: 1;
      border-radius: 8px;
      padding: 10px 0;
      text-align: center;
      border: 1px solid rgba(0,0,0,0.08);
    }

    .chip-r { background: rgba(255,0,0,0.07); }
    .chip-g { background: rgba(0,180,70,0.07); }
    .chip-b { background: rgba(0,80,255,0.07); }

    .chip-label {
      font-size: 11px;
      color: #888;
      text-transform: uppercase;
      letter-spacing: 0.05em;
    }

    .chip-val {
      font-size: 16px;
      font-weight: 500;
      font-family: monospace;
      margin-top: 3px;
    }

    .tips {
      margin-top: 1.75rem;
      background: #f9f9f6;
      border-radius: 10px;
      padding: 1rem 1.25rem;
      border: 1px solid rgba(0,0,0,0.07);
    }

    .tips-heading {
      font-size: 12px;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: #888;
      margin-bottom: 0.6rem;
    }

    .tips ul {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .tips li {
      font-size: 13px;
      color: #444;
      display: flex;
      align-items: baseline;
      gap: 8px;
    }

    .tip-swatch {
      display: inline-block;
      width: 12px;
      height: 12px;
      border-radius: 3px;
      flex-shrink: 0;
      position: relative;
      top: 1px;
      border: 1px solid rgba(0,0,0,0.15);
    }

    @media (prefers-color-scheme: dark) {
      .mixer-page { background: #1a1a18; color: #e8e8e4; }
      .card { background: #262622; border-color: rgba(255,255,255,0.1); }
      .channel-swatch { border-color: rgba(255,255,255,0.12); }
      .output-swatch { border-color: rgba(255,255,255,0.1); }
      input[type=range]::-webkit-slider-thumb { background: #3a3a36; border-color: #666; }
      input[type=range]::-moz-range-thumb { background: #3a3a36; border-color: #666; }
      hr { border-color: rgba(255,255,255,0.08); }
      .comp-chip { border-color: rgba(255,255,255,0.08); }
      .chip-label { color: #888; }
      .output-label { color: #888; }
      .channel-val { color: #888; }
      .tips { background: #1e1e1c; border-color: rgba(255,255,255,0.07); }
      .tips li { color: #aaa; }
      .subtitle { color: #888; }
    }
  </style>

  <div class="mixer-page">
  <div class="card">
    <h2>RGB Color Mixer</h2>
    <p class="subtitle">Screens mix red, green, and blue light to make every color.</p>
    <div class="channel">
      <div class="channel-swatch" id="swatch-r"></div>
      <span class="channel-label" style="color:#c0392b;">Red</span>
      <input type="range" id="r-slider" min="0" max="255" value="180" step="1" oninput="update()">
      <span class="channel-val" id="val-r">180</span>
    </div>
    <div class="channel">
      <div class="channel-swatch" id="swatch-g"></div>
      <span class="channel-label" style="color:#1e8c45;">Green</span>
      <input type="range" id="g-slider" min="0" max="255" value="100" step="1" oninput="update()">
      <span class="channel-val" id="val-g">100</span>
    </div>
    <div class="channel">
      <div class="channel-swatch" id="swatch-b"></div>
      <span class="channel-label" style="color:#1a5fb4;">Blue</span>
      <input type="range" id="b-slider" min="0" max="255" value="220" step="1" oninput="update()">
      <span class="channel-val" id="val-b">220</span>
    </div>
    <hr>
    <div class="output-section">
      <div class="output-swatch" id="output-swatch"></div>
      <div class="output-info">
        <div class="hex-display" id="hex-display"></div>
        <div class="output-row">
          <span class="output-label">Red</span>
          <span class="output-value" id="info-r"></span>
        </div>
        <div class="output-row">
          <span class="output-label">Green</span>
          <span class="output-value" id="info-g"></span>
        </div>
        <div class="output-row">
          <span class="output-label">Blue</span>
          <span class="output-value" id="info-b"></span>
        </div>
      </div>
    </div>
    <div class="components-row">
      <div class="comp-chip chip-r">
        <div class="chip-label">Red</div>
        <div class="chip-val" id="pct-r"></div>
      </div>
      <div class="comp-chip chip-g">
        <div class="chip-label">Green</div>
        <div class="chip-val" id="pct-g"></div>
      </div>
      <div class="comp-chip chip-b">
        <div class="chip-label">Blue</div>
        <div class="chip-val" id="pct-b"></div>
      </div>
    </div>
    <div class="tips">
      <div class="tips-heading">Things to try</div>
      <ul>
        <li><span class="tip-swatch" style="background:#fff;"></span> All three to 255 → white (all light!)</li>
        <li><span class="tip-swatch" style="background:#000;"></span> All three to 0 → black (no light)</li>
        <li><span class="tip-swatch" style="background:#ffff00;"></span> Max red + max green, no blue → yellow</li>
        <li><span class="tip-swatch" style="background:#ff00ff;"></span> Max red + max blue, no green → magenta</li>
        <li><span class="tip-swatch" style="background:#00ffff;"></span> Max green + max blue, no red → cyan</li>
        <li><span class="tip-swatch" style="background:#888;"></span> Equal amounts of all three → gray</li>
      </ul>
    </div>
  </div>
  </div>

  <script>
    function toHex(n) { return n.toString(16).padStart(2, '0').toUpperCase(); }

    function update() {
      const r = parseInt(document.getElementById('r-slider').value);
      const g = parseInt(document.getElementById('g-slider').value);
      const b = parseInt(document.getElementById('b-slider').value);

      document.getElementById('val-r').textContent = r;
      document.getElementById('val-g').textContent = g;
      document.getElementById('val-b').textContent = b;

      document.getElementById('swatch-r').style.background = `rgb(${r},0,0)`;
      document.getElementById('swatch-g').style.background = `rgb(0,${g},0)`;
      document.getElementById('swatch-b').style.background = `rgb(0,0,${b})`;

      const hex = '#' + toHex(r) + toHex(g) + toHex(b);
      document.getElementById('output-swatch').style.background = `rgb(${r},${g},${b})`;
      document.getElementById('hex-display').textContent = hex;

      document.getElementById('info-r').textContent = r;
      document.getElementById('info-g').textContent = g;
      document.getElementById('info-b').textContent = b;

      document.getElementById('pct-r').textContent = Math.round(r / 255 * 100) + '%';
      document.getElementById('pct-g').textContent = Math.round(g / 255 * 100) + '%';
      document.getElementById('pct-b').textContent = Math.round(b / 255 * 100) + '%';
    }

    update();
  </script>
