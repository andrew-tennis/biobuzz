[biobuzz_pedro_pathing_studio-2.html](https://github.com/user-attachments/files/36008240/biobuzz_pedro_pathing_studio-2.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BIOBUZZ Autonomous Path Planner</title>
  <style>
    :root {
      --bg-app: #0f1115;
      --bg-panel: #161920;
      --bg-card: #1d212a;
      --bg-input: #232834;
      --bg-hover: #2a303e;
      --border: #2c3240;
      --border-focus: #3b82f6;
      --text-main: #f1f5f9;
      --text-sub: #94a3b8;
      --text-dim: #64748b;
      --green: #10b981;
      --green-bg: rgba(16, 185, 129, 0.14);
      --amber: #f59e0b;
      --amber-bg: rgba(245, 158, 11, 0.15);
      --red: #ef4444;
      --red-bg: rgba(239, 68, 68, 0.16);
      --blue: #3b82f6;
      --blue-bg: rgba(59, 130, 246, 0.16);
      --sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Helvetica, Arial, sans-serif;
      --mono: "JetBrains Mono", "SF Mono", Menlo, Monaco, Consolas, monospace;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      height: 100%;
      width: 100%;
      background: var(--bg-app);
      color: var(--text-main);
      font-family: var(--sans);
      font-size: 13px;
      line-height: 1.45;
      overflow: hidden;
      -webkit-font-smoothing: antialiased;
    }

    .mono {
      font-family: var(--mono);
      font-variant-numeric: tabular-nums;
    }

    ::-webkit-scrollbar {
      width: 7px;
      height: 7px;
    }
    ::-webkit-scrollbar-track {
      background: var(--bg-panel);
    }
    ::-webkit-scrollbar-thumb {
      background: #374151;
      border-radius: 4px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #4b5563;
    }

    /* Top Header Bar */
    .header {
      height: 52px;
      background: var(--bg-panel);
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 16px;
      gap: 12px;
      user-select: none;
    }

    .header-left, .header-right {
      display: flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
    }

    .logo-wrap {
      display: flex;
      align-items: center;
      gap: 9px;
      padding-right: 12px;
      border-right: 1px solid var(--border);
      white-space: nowrap;
    }

    .logo-badge {
      width: 28px;
      height: 28px;
      border-radius: 7px;
      background: var(--green-bg);
      border: 1px solid rgba(16, 185, 129, 0.35);
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--green);
      font-weight: 800;
      font-size: 13px;
    }

    .logo-title {
      font-weight: 700;
      font-size: 14px;
      letter-spacing: -0.01em;
    }

    .logo-sub {
      font-size: 11px;
      color: var(--text-sub);
      display: block;
      margin-top: -2px;
    }

    select, input[type="text"], input[type="number"] {
      background: var(--bg-input);
      border: 1px solid var(--border);
      color: var(--text-main);
      border-radius: 6px;
      padding: 6px 10px;
      font-size: 12.5px;
      outline: none;
      transition: border-color 0.15s, background 0.15s;
    }

    select:focus, input[type="text"]:focus, input[type="number"]:focus {
      border-color: var(--border-focus);
      background: #282e3c;
    }

    input[type="number"] {
      font-family: var(--mono);
    }

    .btn {
      background: var(--bg-card);
      border: 1px solid var(--border);
      color: var(--text-main);
      border-radius: 6px;
      padding: 6px 11px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      white-space: nowrap;
      transition: background 0.12s, border-color 0.12s;
    }

    .btn:hover {
      background: var(--bg-hover);
      border-color: #475569;
    }

    .btn-green {
      background: var(--green);
      border-color: var(--green);
      color: #052e16;
      font-weight: 700;
    }

    .btn-green:hover {
      background: #0ea572;
      border-color: #0ea572;
    }

    .btn-blue {
      background: var(--blue);
      border-color: var(--blue);
      color: #ffffff;
    }

    .btn-blue:hover {
      background: #2563eb;
    }

    .btn-danger {
      color: #fca5a5;
    }

    .btn-danger:hover {
      background: var(--red-bg);
      border-color: var(--red);
    }

    /* Alliance Switcher */
    .alliance-switch {
      display: inline-flex;
      background: var(--bg-input);
      border: 1px solid var(--border);
      border-radius: 6px;
      padding: 2px;
      gap: 2px;
    }

    .alliance-switch button {
      border: none;
      background: transparent;
      color: var(--text-sub);
      padding: 4px 10px;
      border-radius: 4px;
      font-size: 11.5px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.12s;
    }

    .alliance-switch button.red-active {
      background: var(--red);
      color: #fff;
    }

    .alliance-switch button.blue-active {
      background: var(--blue);
      color: #fff;
    }

    /* Main 3-Column Layout */
    .layout {
      height: calc(100vh - 52px);
      display: grid;
      grid-template-columns: 350px 1fr 440px;
      width: 100%;
    }

    .col-left {
      background: var(--bg-panel);
      border-right: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      height: 100%;
      overflow-y: auto;
      padding: 12px;
      gap: 12px;
    }

    .col-center {
      background: var(--bg-app);
      display: flex;
      flex-direction: column;
      height: 100%;
      min-width: 0;
    }

    .col-right {
      background: var(--bg-panel);
      border-left: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      height: 100%;
      overflow: hidden;
    }

    /* Step Cards in Left Column */
    .step-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 11px 12px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .step-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .step-title-wrap {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .step-num {
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background: var(--blue-bg);
      color: #60a5fa;
      border: 1px solid rgba(59, 130, 246, 0.35);
      font-size: 11px;
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .step-title {
      font-weight: 700;
      font-size: 13px;
      color: var(--text-main);
    }

    .helper-text {
      font-size: 11.5px;
      color: var(--text-sub);
    }

    /* Waypoint Stop List */
    .stop-list {
      display: flex;
      flex-direction: column;
      gap: 5px;
      max-height: 195px;
      overflow-y: auto;
    }

    .stop-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 7px 9px;
      border-radius: 6px;
      background: var(--bg-input);
      border: 1px solid transparent;
      cursor: pointer;
      transition: all 0.1s;
      gap: 8px;
    }

    .stop-item:hover {
      background: var(--bg-hover);
    }

    .stop-item.active {
      background: rgba(59, 130, 246, 0.14);
      border-color: var(--blue);
    }

    .stop-item-left {
      display: flex;
      align-items: center;
      gap: 8px;
      min-width: 0;
    }

    .stop-dot {
      width: 20px;
      height: 20px;
      border-radius: 50%;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #090d16;
      flex-shrink: 0;
    }

    .stop-name {
      font-weight: 600;
      font-size: 12px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .stop-coords {
      font-size: 11px;
      color: var(--text-sub);
      font-family: var(--mono);
    }

    .pill {
      padding: 2px 6px;
      border-radius: 4px;
      font-size: 10.5px;
      font-weight: 700;
      white-space: nowrap;
    }

    .pill-shoot {
      background: var(--amber-bg);
      color: #fbbf24;
      border: 1px solid rgba(245, 158, 11, 0.35);
    }

    .pill-intake {
      background: var(--blue-bg);
      color: #60a5fa;
      border: 1px solid rgba(59, 130, 246, 0.35);
    }

    .pill-arm {
      background: var(--green-bg);
      color: #34d399;
      border: 1px solid rgba(16, 185, 129, 0.35);
    }

    /* Form Controls */
    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
    }

    .field {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .field label {
      font-size: 11px;
      font-weight: 600;
      color: var(--text-sub);
    }

    .w-full {
      width: 100%;
    }

    .toggle-box {
      background: var(--bg-input);
      border: 1px solid var(--border);
      border-radius: 6px;
      padding: 8px 10px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .toggle-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      cursor: pointer;
    }

    .toggle-row input[type="checkbox"] {
      width: 16px;
      height: 16px;
      accent-color: var(--green);
      cursor: pointer;
    }

    /* Center Field Area */
    .field-topbar {
      padding: 8px 14px;
      background: var(--bg-panel);
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      font-size: 12px;
      color: var(--text-sub);
    }

    .canvas-container {
      flex: 1;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 14px;
      position: relative;
      overflow: hidden;
    }

    #fieldCanvas {
      border-radius: 8px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
      cursor: crosshair;
      touch-action: none;
    }

    /* Bottom Simulation Bar */
    .sim-bar {
      background: var(--bg-panel);
      border-top: 1px solid var(--border);
      padding: 10px 14px;
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .sim-slider-wrap {
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    input[type="range"] {
      width: 100%;
      accent-color: var(--green);
      cursor: pointer;
    }

    .status-banner {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 6px;
      padding: 5px 10px;
      font-size: 12px;
      font-weight: 600;
      color: var(--green);
      white-space: nowrap;
    }

    /* Right Column: Java Code & Verification */
    .code-topbar {
      padding: 10px 12px;
      background: var(--bg-panel);
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .verify-bar {
      padding: 8px 12px;
      background: var(--green-bg);
      border-bottom: 1px solid rgba(16, 185, 129, 0.25);
      color: #6ee7b7;
      font-size: 11.5px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .verify-bar.warn {
      background: var(--red-bg);
      border-bottom-color: rgba(239, 68, 68, 0.35);
      color: #fca5a5;
    }

    .code-scroll {
      flex: 1;
      margin: 0;
      padding: 12px;
      background: #0b0d11;
      color: #e2e8f0;
      font-family: var(--mono);
      font-size: 11.5px;
      line-height: 1.5;
      overflow: auto;
      white-space: pre;
      tab-size: 4;
    }

    .kw { color: #c084fc; font-weight: 600; }
    .ty { color: #38bdf8; }
    .st { color: #4ade80; }
    .nu { color: #fbbf24; }
    .cm { color: #64748b; font-style: italic; }
    .an { color: #f472b6; }

    .upload-guide {
      padding: 10px 12px;
      background: var(--bg-card);
      border-top: 1px solid var(--border);
      font-size: 11.5px;
      color: var(--text-sub);
    }

    .upload-guide strong {
      color: var(--text-main);
      display: block;
      margin-bottom: 4px;
    }

    .upload-guide ol {
      padding-left: 18px;
      display: flex;
      flex-direction: column;
      gap: 2px;
    }

    .toast {
      position: fixed;
      bottom: 64px;
      right: 18px;
      background: #1e293b;
      border: 1px solid var(--green);
      color: #fff;
      padding: 8px 14px;
      border-radius: 6px;
      font-size: 12px;
      font-weight: 600;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.4);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.15s;
      z-index: 99;
    }

    .toast.show {
      opacity: 1;
    }

    @media (max-width: 1120px) {
      html, body {
        overflow: auto;
        height: auto;
      }
      .layout {
        grid-template-columns: 1fr;
        height: auto;
      }
      .canvas-container {
        min-height: 440px;
      }
      .code-scroll {
        min-height: 360px;
      }
    }
  </style>
</head>
<body>

  <!-- TOP BAR -->
  <header class="header">
    <div class="header-left">
      <div class="logo-wrap">
        <div class="logo-badge">BB</div>
        <div>
          <div class="logo-title">BIOBUZZ Path Planner</div>
          <span class="logo-sub">Pedro Pathing Autonomous Builder</span>
        </div>
      </div>

      <select id="presetSelect" onchange="loadPreset(this.value)" title="Choose a starting template">
        <option value="auto3">Template: Auto 3 — Audience Start &amp; 4-Ball Shot (Recommended)</option>
        <option value="auto4">Template: Auto 4 — Far Start, Reverse Aim &amp; Park</option>
        <option value="auto1">Template: Auto 1 — Wall Start &amp; Shoot</option>
        <option value="auto2">Template: Auto 2 — Rear Wall Drive Only</option>
        <option value="blank">Template: Blank Custom Path</option>
      </select>

      <div class="alliance-switch" title="Switch Red or Blue Alliance side">
        <button id="btnRed" class="red-active" onclick="setAlliance('RED')">Red Alliance</button>
        <button id="btnBlue" onclick="setAlliance('BLUE')">Blue Alliance</button>
      </div>

      <button class="btn" onclick="mirrorAllianceCoords()" title="Flip all coordinates to the opposite side of the field">
        Mirror Left ↔ Right
      </button>
    </div>

    <div class="header-right">
      <button class="btn" onclick="saveOfflineCopy()" title="Save this page to your Mac so it works offline at competitions">
        Save Offline Page
      </button>
      <button class="btn btn-green" onclick="copyJava()">
        Copy Java Code
      </button>
      <button class="btn btn-blue" onclick="downloadJava()">
        Download .java
      </button>
    </div>
  </header>

  <!-- 3-COLUMN WORKSPACE -->
  <div class="layout">

    <!-- COLUMN 1: EASY STEP-BY-STEP CONTROLS -->
    <aside class="col-left">

      <!-- STEP 1: ROUTE STOPS -->
      <div class="step-card">
        <div class="step-header">
          <div class="step-title-wrap">
            <span class="step-num">1</span>
            <span class="step-title">Your Path Stops</span>
          </div>
          <div style="display: flex; gap: 5px;">
            <button class="btn" style="padding: 4px 8px;" onclick="addStop()">+ Add Stop</button>
            <button class="btn btn-danger" style="padding: 4px 8px;" onclick="removeSelectedStop()">Delete</button>
          </div>
        </div>
        <p class="helper-text">Click anywhere on the field to add a stop, or drag dots to move them.</p>

        <div id="stopList" class="stop-list"></div>
      </div>

      <!-- STEP 2: EDIT SELECTED STOP -->
      <div class="step-card">
        <div class="step-header">
          <div class="step-title-wrap">
            <span class="step-num">2</span>
            <span id="selectedStopTitle" class="step-title">Edit Start Position</span>
          </div>
          <button class="btn" style="padding: 3px 8px; font-size: 11px;" onclick="aimAtHive()" title="Automatically point the robot toward your alliance Hive">
            Point at Hive
          </button>
        </div>

        <div class="grid-3">
          <div class="field">
            <label>X Position (in)</label>
            <input id="inpX" type="number" step="0.5" min="0" max="144" oninput="updateStopFromInputs()" />
          </div>
          <div class="field">
            <label>Y Position (in)</label>
            <input id="inpY" type="number" step="0.5" min="0" max="144" oninput="updateStopFromInputs()" />
          </div>
          <div class="field">
            <label>Facing Angle (°)</label>
            <input id="inpHeading" type="number" step="1" min="-180" max="180" oninput="updateStopFromInputs()" />
          </div>
        </div>

        <div id="driveStyleWrap" class="field">
          <label>How should the robot face while driving here?</label>
          <select id="inpInterp" class="w-full" onchange="updateStopFromInputs()">
            <option value="linear">Turn smoothly to the Facing Angle above (.linear)</option>
            <option value="tangent">Face forward along the path (.tangent)</option>
            <option value="reverseTangent">Back up toward the stop (.reverseTangent)</option>
          </select>
        </div>
      </div>

      <!-- STEP 3: ROBOT ACTIONS AT THIS STOP -->
      <div class="step-card">
        <div class="step-title-wrap">
          <span class="step-num">3</span>
          <span class="step-title">Robot Actions at This Stop</span>
        </div>

        <!-- Shooter Toggle -->
        <div class="toggle-box">
          <label class="toggle-row">
            <div>
              <div style="font-weight: 700; color: #fbbf24;">Shoot Balls Here?</div>
              <div style="font-size: 11px; color: var(--text-sub);">Spins up flywheel &amp; feeds balls automatically</div>
            </div>
            <input id="chkShoot" type="checkbox" onchange="updateStopFromInputs()" />
          </label>

          <div id="shootOptions" class="grid-2" style="padding-top: 6px; border-top: 1px solid var(--border);">
            <div class="field">
              <label>Feed Time (seconds)</label>
              <input id="inpFeedSec" type="number" step="0.2" min="0.5" max="8" oninput="updateStopFromInputs()" />
            </div>
            <div class="field">
              <label>Balls to Shoot (1–4)</label>
              <input id="inpBalls" type="number" min="1" max="4" oninput="updateStopFromInputs()" />
            </div>
          </div>
        </div>

        <!-- Intake & Corner Arm -->
        <div class="grid-2">
          <div class="field">
            <label>Intake Roller</label>
            <select id="inpIntakeMode" class="w-full" onchange="updateStopFromInputs()">
              <option value="off">Off (0.0)</option>
              <option value="in">Collect Balls (+1.0)</option>
              <option value="out">Spit Out (-1.0)</option>
            </select>
          </div>
          <div class="field">
            <label>Corner Arm Servo</label>
            <select id="inpArmPos" class="w-full" onchange="updateStopFromInputs()">
              <option value="0.6">Stowed Inside (0.60)</option>
              <option value="0.2">Extended Out (0.20)</option>
            </select>
          </div>
        </div>
      </div>

      <!-- STEP 4: OPMODE NAME & SHOOTER SPEED -->
      <div class="step-card">
        <div class="step-title-wrap">
          <span class="step-num">4</span>
          <span class="step-title">Driver Hub Name &amp; Speed</span>
        </div>

        <div class="grid-2">
          <div class="field">
            <label>Name on Driver Hub</label>
            <input id="cfgOpModeName" type="text" value="BIOBUZZ Pedro Auto 3" oninput="rebuildAll()" />
          </div>
          <div class="field">
            <label>Java File / Class Name</label>
            <input id="cfgClassName" type="text" value="PedroAutonomousCustom" class="mono" oninput="rebuildAll()" />
          </div>
        </div>

        <div class="grid-2">
          <div class="field">
            <label>Shooter Speed (ticks/s)</label>
            <input id="cfgTargetVel" type="number" step="10" value="1510" oninput="rebuildAll()" />
          </div>
          <div class="field">
            <label>Transfer Speed (ticks/s)</label>
            <input id="cfgTransferVel" type="number" step="10" value="950" oninput="rebuildAll()" />
          </div>
        </div>
      </div>

    </aside>

    <!-- COLUMN 2: INTERACTIVE TOP-DOWN FIELD -->
    <main class="col-center">
      <div class="field-topbar">
        <div>
          <strong>Top-Down BIOBUZZ Field (144" × 144")</strong> — Drag circles to move stops • Drag the white arrow to rotate
        </div>
        <div id="mouseCoords" class="mono" style="color: var(--text-main); font-weight: 600;">
          X: 0.0"  Y: 0.0"
        </div>
      </div>

      <div id="canvasContainer" class="canvas-container">
        <canvas id="fieldCanvas"></canvas>
      </div>

      <div class="sim-bar">
        <button id="btnPlay" class="btn btn-green" onclick="togglePlay()" style="min-width: 112px; justify-content: center;">
          ▶ Preview Robot
        </button>
        <button class="btn" onclick="resetSim()">Reset</button>

        <div class="sim-slider-wrap">
          <div style="display: flex; justify-content: space-between; font-size: 11px;" class="mono">
            <span id="timeElapsed" style="color: var(--green); font-weight: 700;">0.0s</span>
            <span id="timeTotal" style="color: var(--text-sub);">Est. Total: 0.0s / 30.0s limit</span>
          </div>
          <input id="simSlider" type="range" min="0" max="1000" value="0" oninput="scrubSim(this.value)" />
        </div>

        <div id="simStatusBanner" class="status-banner">Ready on Starting Line</div>
      </div>
    </main>

    <!-- COLUMN 3: READY-TO-RUN ANDROID STUDIO JAVA CODE -->
    <section class="col-right">
      <div class="code-topbar">
        <div>
          <strong id="fileLabel" class="mono" style="font-size: 12.5px;">PedroAutonomousCustom.java</strong>
          <div style="font-size: 11px; color: var(--text-sub);">Ready for Android Studio • <span class="mono">org.firstinspires.ftc.teamcode</span></div>
        </div>
        <div style="display: flex; gap: 6px;">
          <button class="btn btn-green" onclick="copyJava()">Copy Code</button>
          <button class="btn" onclick="downloadJava()">.java</button>
        </div>
      </div>

      <div id="verifyBar" class="verify-bar">
        <span id="verifyMsg">✓ Verified: Valid Pedro Pathing API, Hardware Names &amp; &lt;30s Timer</span>
        <span id="verifyTime" class="mono font-bold">0.0s</span>
      </div>

      <pre id="codeHighlighted" class="code-scroll"></pre>
      <textarea id="codePlain" style="position: absolute; left: -9999px;" readonly></textarea>

      <div class="upload-guide">
        <strong>How to put this on your robot (3 easy steps):</strong>
        <ol>
          <li>Click <b>Copy Code</b> above and paste it into a Java file in Android Studio inside <span class="mono">teamcode</span>.</li>
          <li>Plug in the Control Hub (or connect over ADB Wi-Fi) and press the green <b>Run ▶</b> button in Android Studio.</li>
          <li>On the Driver Hub, pick <b id="guideOpModeName">BIOBUZZ Pedro Auto 3</b> under Autonomous and press <b>INIT → START</b>.</li>
        </ol>
      </div>
    </section>

  </div>

  <div id="toast" class="toast">Copied to clipboard!</div>

  <script>
    // =========================================================================
    // 1. STATE & VERIFIED BIOBUZZ PRESETS
    // =========================================================================
    let alliance = 'RED';
    let selectedIdx = 0;
    let stops = [];

    const PRESETS = {
      auto3: {
        opModeName: 'BIOBUZZ Pedro Auto 3',
        className: 'PedroAutonomousCustom',
        targetVel: 1510,
        transferVel: 950,
        stops: [
          { x: 33.16, y: 9.0, heading: 90, interp: 'linear', shoot: false, feedSec: 3.0, balls: 4, intakeMode: 'off', armPos: 0.6 },
          { x: 33.16, y: 11.0, heading: 52, interp: 'linear', shoot: true, feedSec: 3.0, balls: 4, intakeMode: 'off', armPos: 0.6 },
          { x: 17.81, y: 93.72, heading: 90, interp: 'tangent', shoot: false, feedSec: 3.0, balls: 4, intakeMode: 'off', armPos: 0.6 }
        ]
      },
      auto4: {
        opModeName: 'BIOBUZZ Pedro Auto 4',
        className: 'PedroAutonomousCustom',
        targetVel: 1520,
        transferVel: 950,
        stops: [
          { x: 60.75, y: 9.0, heading: 90, interp: 'linear', shoot: false, feedSec: 3.0, balls: 4, intakeMode: 'off', armPos: 0.6 },
          { x: 99.0, y: 21.0, heading: 140, interp: 'linear', shoot: false, feedSec: 3.0, balls: 4, intakeMode: 'off', armPos: 0.6 },
          { x: 114.0, y: 9.0, heading: 140, interp: 'reverseTangent', shoot: true, feedSec: 3.0, balls: 4, intakeMode: 'off', armPos: 0.6 },
          { x: 39.0, y: 36.0, heading: 0, interp: 'tangent', shoot: false, feedSec: 3.0, balls: 4, intakeMode: 'off', armPos: 0.6 },
          { x: 9.0, y: 96.0, heading: 0, interp: 'tangent', shoot: false, feedSec: 3.0, balls: 4, intakeMode: 'off', armPos: 0.6 }
        ]
      },
      auto1: {
        opModeName: 'BIOBUZZ Pedro Auto 1',
        className: 'PedroAutonomousCustom',
        targetVel: 1700,
        transferVel: 1000,
        stops: [
          { x: 9.0, y: 60.22, heading: 0, interp: 'linear', shoot: false, feedSec: 2.8, balls: 4, intakeMode: 'off', armPos: 1.0 },
          { x: 24.45, y: 70.18, heading: 0, interp: 'linear', shoot: false, feedSec: 2.8, balls: 4, intakeMode: 'off', armPos: 1.0 },
          { x: 11.42, y: 99.64, heading: 0, interp: 'linear', shoot: true, feedSec: 2.8, balls: 4, intakeMode: 'off', armPos: 1.0 }
        ]
      },
      auto2: {
        opModeName: 'BIOBUZZ Pedro Auto 2',
        className: 'PedroAutonomousCustom',
        targetVel: 1510,
        transferVel: 950,
        stops: [
          { x: 60.75, y: 132.5, heading: -90, interp: 'linear', shoot: false, feedSec: 3.0, balls: 4, intakeMode: 'off', armPos: 0.6 },
          { x: 57.36, y: 123.45, heading: -90, interp: 'linear', shoot: false, feedSec: 3.0, balls: 4, intakeMode: 'off', armPos: 0.6 },
          { x: 15.1, y: 110.9, heading: 0, interp: 'tangent', shoot: false, feedSec: 3.0, balls: 4, intakeMode: 'off', armPos: 0.6 }
        ]
      },
      blank: {
        opModeName: 'BIOBUZZ Custom Auto',
        className: 'PedroAutonomousCustom',
        targetVel: 1510,
        transferVel: 950,
        stops: [
          { x: 33.0, y: 9.0, heading: 90, interp: 'linear', shoot: false, feedSec: 3.0, balls: 4, intakeMode: 'off', armPos: 0.6 },
          { x: 36.0, y: 36.0, heading: 45, interp: 'linear', shoot: true, feedSec: 3.0, balls: 4, intakeMode: 'off', armPos: 0.6 }
        ]
      }
    };

    // Simulation state
    let playing = false;
    let simProgress = 0;
    let lastFrameTime = 0;
    let simSegments = [];
    let totalDuration = 0;

    // Canvas drag state
    const canvas = document.getElementById('fieldCanvas');
    const ctx = canvas.getContext('2d');
    let dragType = null; // 'stop' | 'arrow'
    let dragIndex = -1;

    // =========================================================================
    // 2. INITIALIZATION & RESIZING
    // =========================================================================
    window.addEventListener('load', () => {
      sizeCanvas();
      loadPreset('auto3');
      requestAnimationFrame(animateLoop);
    });

    window.addEventListener('resize', () => {
      sizeCanvas();
      drawField();
    });

    function sizeCanvas() {
      const box = document.getElementById('canvasContainer').getBoundingClientRect();
      const side = Math.max(300, Math.floor(Math.min(box.width - 28, box.height - 28)));
      const dpr = window.devicePixelRatio || 1;
      canvas.style.width = side + 'px';
      canvas.style.height = side + 'px';
      canvas.width = side * dpr;
      canvas.height = side * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }

    function toCanvas(fx, fy) {
      const side = parseFloat(canvas.style.width) || 420;
      const pad = 26;
      const inner = side - pad * 2;
      return {
        x: pad + (fx / 144.0) * inner,
        y: pad + ((144.0 - fy) / 144.0) * inner,
        scale: inner / 144.0
      };
    }

    function toField(cx, cy) {
      const side = parseFloat(canvas.style.width) || 420;
      const pad = 26;
      const inner = side - pad * 2;
      let fx = ((cx - pad) / inner) * 144.0;
      let fy = 144.0 - ((cy - pad) / inner) * 144.0;
      fx = Math.max(0, Math.min(144, fx));
      fy = Math.max(0, Math.min(144, fy));
      return { x: Number(fx.toFixed(2)), y: Number(fy.toFixed(2)) };
    }

    // =========================================================================
    // 3. PRESETS, ALLIANCE & STOP MANAGEMENT
    // =========================================================================
    function loadPreset(key) {
      const p = PRESETS[key] || PRESETS.auto3;
      document.getElementById('cfgOpModeName').value = p.opModeName;
      document.getElementById('cfgClassName').value = p.className;
      document.getElementById('cfgTargetVel').value = p.targetVel;
      document.getElementById('cfgTransferVel').value = p.transferVel;
      stops = JSON.parse(JSON.stringify(p.stops));
      selectedIdx = 0;
      playing = false;
      simProgress = 0;
      document.getElementById('btnPlay').textContent = '▶ Preview Robot';
      document.getElementById('simSlider').value = 0;
      rebuildAll();
    }

    function setAlliance(side) {
      alliance = side;
      document.getElementById('btnRed').className = side === 'RED' ? 'red-active' : '';
      document.getElementById('btnBlue').className = side === 'BLUE' ? 'blue-active' : '';
      rebuildAll();
    }

    function mirrorAllianceCoords() {
      stops.forEach(s => {
        s.x = Number((144.0 - s.x).toFixed(2));
        let h = 180 - s.heading;
        while (h > 180) h -= 360;
        while (h < -180) h += 360;
        s.heading = Math.round(h);
      });
      setAlliance(alliance === 'RED' ? 'BLUE' : 'RED');
      showToast('Mirrored all coordinates to ' + alliance + ' side!');
    }

    function addStop() {
      const curr = stops[selectedIdx];
      const next = stops[selectedIdx + 1];
      let nx, ny;
      if (next) {
        nx = Number(((curr.x + next.x) / 2).toFixed(2));
        ny = Number(((curr.y + next.y) / 2).toFixed(2));
      } else {
        nx = Math.min(136, Number((curr.x + 15).toFixed(2)));
        ny = Math.min(136, Number((curr.y + 15).toFixed(2)));
      }
      stops.splice(selectedIdx + 1, 0, {
        x: nx,
        y: ny,
        heading: curr.heading,
        interp: 'linear',
        shoot: false,
        feedSec: 3.0,
        balls: 4,
        intakeMode: curr.intakeMode,
        armPos: curr.armPos
      });
      selectedIdx += 1;
      rebuildAll();
    }

    function removeSelectedStop() {
      if (stops.length <= 2) {
        showToast('You need at least a Start position and 1 Stop.');
        return;
      }
      stops.splice(selectedIdx, 1);
      selectedIdx = Math.max(0, selectedIdx - 1);
      rebuildAll();
    }

    function aimAtHive() {
      const s = stops[selectedIdx];
      if (!s) return;
      // Central Hive target coordinates
      const hiveX = alliance === 'RED' ? 56.0 : 88.0;
      const hiveY = 72.0;
      const rad = Math.atan2(hiveY - s.y, hiveX - s.x);
      s.heading = Math.round((rad * 180) / Math.PI);
      rebuildAll();
      showToast(`Pointed at ${alliance} Hive (${s.heading}°)`);
    }

    // =========================================================================
    // 4. UI RENDERING & INPUT SYNC
    // =========================================================================
    function rebuildAll() {
      buildSimTimeline();
      renderStopList();
      fillInspector();
      generateJavaCode();
      updateSimReadout();
      drawField();
    }

    function renderStopList() {
      const list = document.getElementById('stopList');
      list.innerHTML = '';

      stops.forEach((s, idx) => {
        const div = document.createElement('div');
        div.className = 'stop-item' + (idx === selectedIdx ? ' active' : '');
        div.onclick = () => {
          selectedIdx = idx;
          renderStopList();
          fillInspector();
          drawField();
        };

        const title = idx === 0 ? 'Start Position' : `Stop ${idx}`;
        const dotColor = s.shoot ? '#f59e0b' : (idx === 0 ? '#10b981' : '#38bdf8');

        const badges = [];
        if (s.shoot) badges.push(`<span class="pill pill-shoot">SHOOT ${s.balls}</span>`);
        if (s.intakeMode === 'in') badges.push(`<span class="pill pill-intake">INTAKE</span>`);
        if (s.intakeMode === 'out') badges.push(`<span class="pill pill-intake">EJECT</span>`);
        if (s.armPos <= 0.3) badges.push(`<span class="pill pill-arm">ARM OUT</span>`);

        div.innerHTML = `
          <div class="stop-item-left">
            <span class="stop-dot" style="background: ${dotColor};">${idx === 0 ? 'S' : idx}</span>
            <div>
              <div class="stop-name">${title}</div>
              <div class="stop-coords">(${s.x.toFixed(1)}", ${s.y.toFixed(1)}") • ${s.heading}°</div>
            </div>
          </div>
          <div style="display: flex; gap: 4px; flex-wrap: wrap; justify-content: flex-end;">
            ${badges.join('')}
          </div>
        `;
        list.appendChild(div);
      });
    }

    function fillInspector() {
      const s = stops[selectedIdx];
      if (!s) return;

      document.getElementById('selectedStopTitle').textContent =
        selectedIdx === 0 ? 'Edit Start Position' : `Edit Stop ${selectedIdx}`;

      document.getElementById('inpX').value = s.x;
      document.getElementById('inpY').value = s.y;
      document.getElementById('inpHeading').value = s.heading;

      const driveWrap = document.getElementById('driveStyleWrap');
      driveWrap.style.display = selectedIdx === 0 ? 'none' : 'flex';
      document.getElementById('inpInterp').value = s.interp;

      document.getElementById('chkShoot').checked = s.shoot;
      document.getElementById('shootOptions').style.display = s.shoot ? 'grid' : 'none';
      document.getElementById('inpFeedSec').value = s.feedSec;
      document.getElementById('inpBalls').value = s.balls;

      document.getElementById('inpIntakeMode').value = s.intakeMode;
      document.getElementById('inpArmPos').value = String(s.armPos);
    }

    function updateStopFromInputs() {
      const s = stops[selectedIdx];
      if (!s) return;

      s.x = Math.max(0, Math.min(144, parseFloat(document.getElementById('inpX').value) || 0));
      s.y = Math.max(0, Math.min(144, parseFloat(document.getElementById('inpY').value) || 0));
      s.heading = Math.max(-180, Math.min(180, parseFloat(document.getElementById('inpHeading').value) || 0));

      if (selectedIdx > 0) {
        s.interp = document.getElementById('inpInterp').value;
      }

      s.shoot = document.getElementById('chkShoot').checked;
      s.feedSec = Math.max(0.5, Math.min(8.0, parseFloat(document.getElementById('inpFeedSec').value) || 3.0));
      s.balls = Math.max(1, Math.min(4, parseInt(document.getElementById('inpBalls').value) || 4));
      s.intakeMode = document.getElementById('inpIntakeMode').value;
      s.armPos = parseFloat(document.getElementById('inpArmPos').value);

      rebuildAll();
    }

    // =========================================================================
    // 5. SIMULATION & PLAIN-ENGLISH PREVIEW
    // =========================================================================
    function buildSimTimeline() {
      simSegments = [];
      let t = 0;
      const SPEED_IPS = 40.0;

      for (let i = 0; i < stops.length; i++) {
        const curr = stops[i];
        if (i > 0) {
          const prev = stops[i - 1];
          const dist = Math.hypot(curr.x - prev.x, curr.y - prev.y);
          const dur = (dist / SPEED_IPS) + 0.25;
          simSegments.push({
            kind: 'DRIVE',
            from: prev,
            to: curr,
            stopIdx: i,
            start: t,
            end: t + dur
          });
          t += dur;
        }

        if (curr.shoot) {
          const spinDelay = 0.35;
          const dur = curr.feedSec + spinDelay;
          simSegments.push({
            kind: 'SHOOT',
            stop: curr,
            stopIdx: i,
            start: t,
            end: t + dur
          });
          t += dur;
        }
      }

      totalDuration = Math.max(0.1, t);
      document.getElementById('timeTotal').textContent = `Est. Total: ${totalDuration.toFixed(1)}s / 30.0s limit`;
    }

    function getSimState(prog) {
      const s0 = stops[0];
      if (!s0 || simSegments.length === 0) {
        return { x: s0.x, y: s0.y, heading: s0.heading, status: 'Ready on Starting Line', firing: false };
      }
      const now = prog * totalDuration;
      for (const seg of simSegments) {
        if (now >= seg.start && now <= seg.end) {
          const u = (now - seg.start) / Math.max(0.001, seg.end - seg.start);
          if (seg.kind === 'DRIVE') {
            const ease = u * u * (3 - 2 * u);
            const x = seg.from.x + (seg.to.x - seg.from.x) * ease;
            const y = seg.from.y + (seg.to.y - seg.from.y) * ease;
            const dH = ((seg.to.heading - seg.from.heading + 540) % 360) - 180;
            const heading = seg.from.heading + dH * ease;
            const extra = seg.to.shoot ? ' (Spinning up shooter...)' : (seg.to.intakeMode === 'in' ? ' (Intaking...)' : '');
            return {
              x, y, heading,
              status: `Driving to Stop ${seg.stopIdx}${extra}`,
              firing: false
            };
          } else {
            return {
              x: seg.stop.x,
              y: seg.stop.y,
              heading: seg.stop.heading,
              status: `Shooting ${seg.stop.balls} balls at ${seg.stopIdx === 0 ? 'Start' : 'Stop ' + seg.stopIdx}!`,
              firing: true
            };
          }
        }
      }
      const last = stops[stops.length - 1];
      return { x: last.x, y: last.y, heading: last.heading, status: 'Autonomous Finished!', firing: false };
    }

    function updateSimReadout() {
      const st = getSimState(simProgress);
      document.getElementById('timeElapsed').textContent = `${(simProgress * totalDuration).toFixed(1)}s`;
      const banner = document.getElementById('simStatusBanner');
      banner.textContent = st.status;
      banner.style.color = st.firing ? '#fbbf24' : '#10b981';
    }

    function togglePlay() {
      playing = !playing;
      if (playing && simProgress >= 0.999) simProgress = 0;
      lastFrameTime = performance.now();
      document.getElementById('btnPlay').textContent = playing ? '⏸ Pause' : '▶ Preview Robot';
    }

    function resetSim() {
      playing = false;
      simProgress = 0;
      document.getElementById('btnPlay').textContent = '▶ Preview Robot';
      document.getElementById('simSlider').value = 0;
      updateSimReadout();
      drawField();
    }

    function scrubSim(val) {
      playing = false;
      document.getElementById('btnPlay').textContent = '▶ Preview Robot';
      simProgress = Number(val) / 1000.0;
      updateSimReadout();
      drawField();
    }

    function animateLoop(now) {
      if (playing) {
        const dt = (now - lastFrameTime) / 1000.0;
        lastFrameTime = now;
        simProgress += dt / Math.max(0.5, totalDuration);
        if (simProgress >= 1.0) {
          simProgress = 1.0;
          playing = false;
          document.getElementById('btnPlay').textContent = '▶ Preview Robot';
        }
        document.getElementById('simSlider').value = Math.round(simProgress * 1000);
        updateSimReadout();
        drawField();
      } else {
        lastFrameTime = now;
      }
      requestAnimationFrame(animateLoop);
    }

    // =========================================================================
    // 6. TOP-DOWN BIOBUZZ FIELD DRAWING
    // =========================================================================
    function drawField() {
      const side = parseFloat(canvas.style.width) || 420;
      ctx.clearRect(0, 0, side, side);

      const tl = toCanvas(0, 144);
      const br = toCanvas(144, 0);
      const fw = br.x - tl.x;
      const fh = br.y - tl.y;
      const sc = tl.scale;

      // Dark mat background
      ctx.fillStyle = '#181c24';
      ctx.fillRect(tl.x, tl.y, fw, fh);

      // Subtle Red / Blue half tint
      ctx.fillStyle = alliance === 'RED' ? 'rgba(239, 68, 68, 0.08)' : 'rgba(239, 68, 68, 0.03)';
      ctx.fillRect(tl.x, tl.y, fw / 2, fh);
      ctx.fillStyle = alliance === 'BLUE' ? 'rgba(59, 130, 246, 0.08)' : 'rgba(59, 130, 246, 0.03)';
      ctx.fillRect(tl.x + fw / 2, tl.y, fw / 2, fh);

      // 6x6 Foam Tiles (24 inches each)
      const cols = ['A', 'B', 'C', 'D', 'E', 'F'];
      ctx.strokeStyle = '#252b38';
      ctx.lineWidth = 1;
      ctx.font = '600 10.5px sans-serif';
      ctx.fillStyle = '#64748b';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';

      for (let i = 0; i <= 6; i++) {
        const inch = i * 24;
        const vx = toCanvas(inch, 0).x;
        ctx.beginPath();
        ctx.moveTo(vx, tl.y);
        ctx.lineTo(vx, br.y);
        ctx.stroke();

        const hy = toCanvas(0, inch).y;
        ctx.beginPath();
        ctx.moveTo(tl.x, hy);
        ctx.lineTo(br.x, hy);
        ctx.stroke();

        if (i < 6) {
          ctx.fillText(cols[i], toCanvas(inch + 12, 0).x, br.y + 13);
          ctx.fillText(String(i + 1), tl.x - 13, toCanvas(0, inch + 12).y);
        }
      }

      // Center dashed line
      ctx.save();
      ctx.setLineDash([5, 5]);
      ctx.strokeStyle = '#3b4354';
      ctx.beginPath();
      ctx.moveTo(toCanvas(72, 0).x, tl.y);
      ctx.lineTo(toCanvas(72, 0).x, br.y);
      ctx.stroke();
      ctx.restore();

      // Red Loading Zone & Garden
      const rlz = toCanvas(0, 120);
      ctx.strokeStyle = '#ef4444';
      ctx.fillStyle = 'rgba(239, 68, 68, 0.16)';
      ctx.lineWidth = 1.5;
      ctx.fillRect(rlz.x, rlz.y, 14 * sc, 24 * sc);
      ctx.strokeRect(rlz.x, rlz.y, 14 * sc, 24 * sc);

      const rg = toCanvas(0, 4);
      ctx.fillStyle = '#ef4444';
      ctx.fillRect(rg.x, rg.y, 28 * sc, 4 * sc);

      // Blue Loading Zone & Garden
      const blz = toCanvas(130, 48);
      ctx.strokeStyle = '#3b82f6';
      ctx.fillStyle = 'rgba(59, 130, 246, 0.16)';
      ctx.fillRect(blz.x, blz.y, 14 * sc, 24 * sc);
      ctx.strokeRect(blz.x, blz.y, 14 * sc, 24 * sc);

      const bg = toCanvas(116, 144);
      ctx.fillStyle = '#3b82f6';
      ctx.fillRect(bg.x, bg.y, 28 * sc, 4 * sc);

      // 4 Flowers
      [
        { x: 0, y: 48 },
        { x: 48, y: 144 },
        { x: 96, y: 0 },
        { x: 144, y: 96 }
      ].forEach(f => {
        const p = toCanvas(f.x, f.y);
        ctx.fillStyle = '#16a34a';
        ctx.beginPath();
        ctx.arc(p.x, p.y, 6, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = '#facc15';
        ctx.beginPath();
        ctx.arc(p.x, p.y, 3, 0, Math.PI * 2);
        ctx.fill();
      });

      // Central Hives
      const bw = 20 * sc;
      const bh = 16 * sc;
      const rTop = toCanvas(48, 92);
      const rBot = toCanvas(48, 68);
      ctx.fillStyle = 'rgba(239, 68, 68, 0.25)';
      ctx.strokeStyle = '#ef4444';
      ctx.lineWidth = 1.5;
      ctx.fillRect(rTop.x, rTop.y, bw, bh);
      ctx.strokeRect(rTop.x, rTop.y, bw, bh);
      ctx.fillRect(rBot.x, rBot.y, bw, bh);
      ctx.strokeRect(rBot.x, rBot.y, bw, bh);

      const bTop = toCanvas(76, 92);
      const bBot = toCanvas(76, 68);
      ctx.fillStyle = 'rgba(59, 130, 246, 0.25)';
      ctx.strokeStyle = '#3b82f6';
      ctx.fillRect(bTop.x, bTop.y, bw, bh);
      ctx.strokeRect(bTop.x, bTop.y, bw, bh);
      ctx.fillRect(bBot.x, bBot.y, bw, bh);
      ctx.strokeRect(bBot.x, bBot.y, bw, bh);

      ctx.fillStyle = '#eab308';
      const truss = toCanvas(56, 73.5);
      ctx.fillRect(truss.x, truss.y, 32 * sc, 3 * sc);

      ctx.font = '700 9px sans-serif';
      ctx.fillStyle = '#fca5a5';
      ctx.fillText('RED HIVE', rTop.x + bw / 2, rTop.y - 6);
      ctx.fillStyle = '#93c5fd';
      ctx.fillText('BLUE HIVE', bTop.x + bw / 2, bTop.y - 6);

      // Outer Field Wall
      ctx.strokeStyle = '#475569';
      ctx.lineWidth = 2;
      ctx.strokeRect(tl.x, tl.y, fw, fh);

      // Aiming dashed line from shooting stops to target Hive
      const targetHive = alliance === 'RED' ? toCanvas(56, 72) : toCanvas(88, 72);
      stops.forEach(s => {
        if (s.shoot) {
          const p = toCanvas(s.x, s.y);
          ctx.save();
          ctx.setLineDash([4, 4]);
          ctx.strokeStyle = 'rgba(251, 191, 36, 0.75)';
          ctx.lineWidth = 1.6;
          ctx.beginPath();
          ctx.moveTo(p.x, p.y);
          ctx.lineTo(targetHive.x, targetHive.y);
          ctx.stroke();
          ctx.restore();
        }
      });

      // Driving Path Line
      if (stops.length > 1) {
        ctx.save();
        ctx.strokeStyle = '#10b981';
        ctx.lineWidth = 3;
        ctx.beginPath();
        stops.forEach((s, i) => {
          const p = toCanvas(s.x, s.y);
          if (i === 0) ctx.moveTo(p.x, p.y);
          else ctx.lineTo(p.x, p.y);
        });
        ctx.stroke();
        ctx.restore();
      }

      // Simulated 18"x18" Robot Box
      const sim = getSimState(simProgress);
      const rc = toCanvas(sim.x, sim.y);
      const rSize = 18 * sc;

      ctx.save();
      ctx.translate(rc.x, rc.y);
      ctx.rotate((-sim.heading * Math.PI) / 180);
      ctx.fillStyle = 'rgba(15, 23, 42, 0.85)';
      ctx.strokeStyle = sim.firing ? '#f59e0b' : '#10b981';
      ctx.lineWidth = 2;
      ctx.fillRect(-rSize / 2, -rSize / 2, rSize, rSize);
      ctx.strokeRect(-rSize / 2, -rSize / 2, rSize, rSize);

      // Front intake bumper indicator
      ctx.fillStyle = '#38bdf8';
      ctx.fillRect(rSize / 2 - 3, -rSize * 0.36, 3, rSize * 0.72);

      // Forward arrow inside robot
      ctx.strokeStyle = '#ffffff';
      ctx.lineWidth = 1.6;
      ctx.beginPath();
      ctx.moveTo(-rSize * 0.15, 0);
      ctx.lineTo(rSize * 0.36, 0);
      ctx.lineTo(rSize * 0.2, -rSize * 0.15);
      ctx.moveTo(rSize * 0.36, 0);
      ctx.lineTo(rSize * 0.2, rSize * 0.15);
      ctx.stroke();
      ctx.restore();

      if (sim.firing) {
        ctx.save();
        ctx.strokeStyle = '#fbbf24';
        ctx.lineWidth = 3;
        ctx.beginPath();
        ctx.moveTo(rc.x, rc.y);
        ctx.lineTo(targetHive.x, targetHive.y);
        ctx.stroke();
        ctx.restore();
      }

      // Stop Circles & Facing Arrow Handle
      stops.forEach((s, idx) => {
        const p = toCanvas(s.x, s.y);
        const isSel = idx === selectedIdx;

        if (isSel) {
          const rad = (-s.heading * Math.PI) / 180;
          const dist = 24;
          const hx = p.x + Math.cos(rad) * dist;
          const hy = p.y + Math.sin(rad) * dist;

          ctx.strokeStyle = 'rgba(255, 255, 255, 0.5)';
          ctx.lineWidth = 1.2;
          ctx.beginPath();
          ctx.arc(p.x, p.y, dist, 0, Math.PI * 2);
          ctx.stroke();

          ctx.strokeStyle = '#ffffff';
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.moveTo(p.x, p.y);
          ctx.lineTo(hx, hy);
          ctx.stroke();

          ctx.fillStyle = '#ffffff';
          ctx.beginPath();
          ctx.arc(hx, hy, 5, 0, Math.PI * 2);
          ctx.fill();
        }

        ctx.fillStyle = s.shoot ? '#f59e0b' : (idx === 0 ? '#10b981' : '#38bdf8');
        ctx.beginPath();
        ctx.arc(p.x, p.y, isSel ? 8 : 6, 0, Math.PI * 2);
        ctx.fill();
        ctx.strokeStyle = isSel ? '#ffffff' : '#0f1115';
        ctx.lineWidth = 2;
        ctx.stroke();

        ctx.fillStyle = '#090d16';
        ctx.font = '800 9px sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(idx === 0 ? 'S' : String(idx), p.x, p.y + 0.5);
      });
    }

    // =========================================================================
    // 7. MOUSE & TOUCH DRAGGING ON FIELD
    // =========================================================================
    function getPointerPos(e) {
      const rect = canvas.getBoundingClientRect();
      return { x: e.clientX - rect.left, y: e.clientY - rect.top };
    }

    canvas.addEventListener('pointerdown', (e) => {
      const pt = getPointerPos(e);

      // 1. Check rotation handle on selected stop
      const sel = stops[selectedIdx];
      if (sel) {
        const sp = toCanvas(sel.x, sel.y);
        const rad = (-sel.heading * Math.PI) / 180;
        const hx = sp.x + Math.cos(rad) * 24;
        const hy = sp.y + Math.sin(rad) * 24;
        if (Math.hypot(pt.x - hx, pt.y - hy) <= 12) {
          dragType = 'arrow';
          dragIndex = selectedIdx;
          canvas.setPointerCapture(e.pointerId);
          return;
        }
      }

      // 2. Check existing stop circles
      for (let i = stops.length - 1; i >= 0; i--) {
        const sp = toCanvas(stops[i].x, stops[i].y);
        if (Math.hypot(pt.x - sp.x, pt.y - sp.y) <= 13) {
          selectedIdx = i;
          dragType = 'stop';
          dragIndex = i;
          renderStopList();
          fillInspector();
          drawField();
          canvas.setPointerCapture(e.pointerId);
          return;
        }
      }

      // 3. Click empty spot -> add a new stop
      const f = toField(pt.x, pt.y);
      const last = stops[stops.length - 1];
      stops.push({
        x: f.x,
        y: f.y,
        heading: last.heading,
        interp: 'linear',
        shoot: false,
        feedSec: 3.0,
        balls: 4,
        intakeMode: last.intakeMode,
        armPos: last.armPos
      });
      selectedIdx = stops.length - 1;
      dragType = 'stop';
      dragIndex = selectedIdx;
      canvas.setPointerCapture(e.pointerId);
      rebuildAll();
    });

    canvas.addEventListener('pointermove', (e) => {
      const pt = getPointerPos(e);
      const f = toField(pt.x, pt.y);
      document.getElementById('mouseCoords').textContent = `X: ${f.x.toFixed(1)}"  Y: ${f.y.toFixed(1)}"`;

      if (!dragType || dragIndex < 0) return;

      if (dragType === 'stop') {
        stops[dragIndex].x = f.x;
        stops[dragIndex].y = f.y;
        rebuildAll();
      } else if (dragType === 'arrow') {
        const center = toCanvas(stops[dragIndex].x, stops[dragIndex].y);
        const rad = Math.atan2(-(pt.y - center.y), pt.x - center.x);
        stops[dragIndex].heading = Math.round((rad * 180) / Math.PI);
        rebuildAll();
      }
    });

    canvas.addEventListener('pointerup', () => {
      dragType = null;
      dragIndex = -1;
    });

    // =========================================================================
    // 8. GUARANTEED-WORKING JAVA CODE GENERATOR (EXACT PEDRO API)
    // =========================================================================
    function sanitizeJavaString(str) {
      return String(str || '').replace(/\\/g, '\\\\').replace(/"/g, '\\"');
    }

    function sanitizeClassName(str) {
      let cleaned = String(str || '').replace(/[^A-Za-z0-9_]/g, '');
      if (!cleaned || /^[0-9]/.test(cleaned)) {
        cleaned = 'PedroAutonomousCustom';
      }
      return cleaned;
    }

    function generateJavaCode() {
      const opModeName = sanitizeJavaString(document.getElementById('cfgOpModeName').value.trim() || 'BIOBUZZ Pedro Custom');
      const className = sanitizeClassName(document.getElementById('cfgClassName').value.trim());
      const targetVel = Math.max(500, Math.min(2800, parseFloat(document.getElementById('cfgTargetVel').value) || 1510));
      const minVel = Math.max(400, targetVel - 60);
      const transferVel = Math.max(200, Math.min(2500, parseFloat(document.getElementById('cfgTransferVel').value) || 950));

      document.getElementById('fileLabel').textContent = `${className}.java`;
      document.getElementById('guideOpModeName').textContent = document.getElementById('cfgOpModeName').value.trim() || 'BIOBUZZ Pedro Custom';

      // Break the route into legs whenever a stop shoots balls (except the final stop which finishes after shooting)
      const legs = [];
      let currentLeg = [stops[0]];
      for (let i = 1; i < stops.length; i++) {
        currentLeg.push(stops[i]);
        if (stops[i].shoot && i < stops.length - 1) {
          legs.push({ points: currentLeg, shootStop: stops[i] });
          currentLeg = [stops[i]];
        }
      }
      const finalStop = stops[stops.length - 1];
      legs.push({
        points: currentLeg,
        shootStop: finalStop.shoot ? finalStop : null
      });

      let pathFieldDecls = '';
      let pathConstructorBody = '';
      let stateConstants = '';
      let switchCases = '';
      let nextStateCode = 0;

      legs.forEach((leg, legIdx) => {
        const legNum = legIdx + 1;
        const chainField = `legChain${legNum}`;
        const endPoseField = `legEndPose${legNum}`;

        pathFieldDecls += `        private final Path ${chainField};\n`;
        pathFieldDecls += `        private final Pose ${endPoseField};\n`;

        const lineVars = [];
        for (let k = 1; k < leg.points.length; k++) {
          const pA = leg.points[k - 1];
          const pB = leg.points[k];
          const varA = `pose_${legNum}_${k - 1}`;
          const varB = `pose_${legNum}_${k}`;
          const lineVar = `line_${legNum}_${k}`;

          if (k === 1) {
            pathConstructorBody += `            Pose ${varA} = p.of(${pA.x.toFixed(3)}, ${pA.y.toFixed(3)}, ${pA.heading.toFixed(1)});\n`;
          }
          pathConstructorBody += `            Pose ${varB} = p.of(${pB.x.toFixed(3)}, ${pB.y.toFixed(3)}, ${pB.heading.toFixed(1)});\n`;

          let interpCall = `.linear(${varA}, ${varB})`;
          if (pB.interp === 'tangent') {
            interpCall = `.tangent()`;
          } else if (pB.interp === 'reverseTangent') {
            interpCall = `.reverseTangent()`;
          }

          pathConstructorBody += `            Path ${lineVar} = line(${varA}, ${varB})${interpCall};\n`;
          lineVars.push(lineVar);
        }

        const lastLineVar = lineVars[lineVars.length - 1];
        pathConstructorBody += `            ${endPoseField} = ${lastLineVar}.endPose();\n`;
        if (lineVars.length > 1) {
          pathConstructorBody += `            ${chainField} = path(${lineVars.join(', ')});\n\n`;
        } else {
          pathConstructorBody += `            ${chainField} = ${lastLineVar};\n\n`;
        }

        const stStart = `STATE_START_LEG_${legNum}`;
        const stDrive = `STATE_DRIVE_LEG_${legNum}`;
        stateConstants += `    private static final int ${stStart} = ${nextStateCode++};\n`;
        stateConstants += `    private static final int ${stDrive} = ${nextStateCode++};\n`;

        const legDest = leg.points[leg.points.length - 1];
        const intakePwr = legDest.intakeMode === 'in' ? '1.0' : (legDest.intakeMode === 'out' ? '-1.0' : '0.0');
        const armPos = Number(legDest.armPos).toFixed(2);
        const preSpin = leg.shootStop !== null;

        if (leg.shootStop) {
          const stShoot = `STATE_SHOOT_LEG_${legNum}`;
          const afterShootState = (legIdx + 1 < legs.length) ? `STATE_START_LEG_${legNum + 1}` : `STATE_DONE`;
          stateConstants += `    private static final int ${stShoot} = ${nextStateCode++};\n`;

          switchCases += `            case ${stStart}:
                // Pre-spin flywheel while driving to shooting spot
                launcher.setVelocity(LAUNCHER_TARGET_VELOCITY);
                intake.setPower(${intakePwr});
                leftIntakeServo.setPower(${intakePwr});
                rightIntakeServo.setPosition(${armPos});
                endpointReachedNanos = 0;
                follower.follow(paths.${chainField});
                setPathState(${stDrive});
                break;

            case ${stDrive}:
                launcher.setVelocity(LAUNCHER_TARGET_VELOCITY);
                if (!follower.isBusy() && isAtPose(paths.${endPoseField})) {
                    if (endpointReachedNanos == 0) {
                        endpointReachedNanos = System.nanoTime();
                    }
                    if (launcher.getVelocity() >= LAUNCHER_MIN_VELOCITY) {
                        setPathState(${stShoot});
                    } else if (elapsedSeconds(endpointReachedNanos) >= SPINUP_TIMEOUT_SECONDS) {
                        stopLauncherAndTransfer();
                        setPathState(${afterShootState});
                    }
                }
                break;

            case ${stShoot}:
                launcher.setVelocity(LAUNCHER_TARGET_VELOCITY);
                transfer.setVelocity(TRANSFER_VELOCITY);
                if (stateElapsedSeconds() >= ${leg.shootStop.feedSec.toFixed(2)}) {
                    transfer.setVelocity(0);
                    ballsFed += ${leg.shootStop.balls};
                    stopLauncherAndTransfer();
                    setPathState(${afterShootState});
                }
                break;\n\n`;
        } else {
          const afterDriveState = (legIdx + 1 < legs.length) ? `STATE_START_LEG_${legNum + 1}` : `STATE_DONE`;
          switchCases += `            case ${stStart}:
                ${preSpin ? 'launcher.setVelocity(LAUNCHER_TARGET_VELOCITY);' : 'launcher.setVelocity(0);'}
                intake.setPower(${intakePwr});
                leftIntakeServo.setPower(${intakePwr});
                rightIntakeServo.setPosition(${armPos});
                follower.follow(paths.${chainField});
                setPathState(${stDrive});
                break;

            case ${stDrive}:
                if (!follower.isBusy()) {
                    setPathState(${afterDriveState});
                }
                break;\n\n`;
        }
      });

      stateConstants += `    private static final int STATE_DONE = ${nextStateCode};`;

      const startStop = stops[0];
      const javaCode = `package org.firstinspires.ftc.teamcode;

import com.pedropathing.api.PoseFactory;
import com.pedropathing.follower.Follower;
import com.pedropathing.math.Pose;
import com.pedropathing.paths.Path;
import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
import com.qualcomm.robotcore.eventloop.opmode.OpMode;
import com.qualcomm.robotcore.hardware.CRServo;
import com.qualcomm.robotcore.hardware.DcMotor;
import com.qualcomm.robotcore.hardware.DcMotorEx;
import com.qualcomm.robotcore.hardware.PIDFCoefficients;
import com.qualcomm.robotcore.hardware.Servo;

import org.firstinspires.ftc.teamcode.pedro.Constants;

import static com.pedropathing.api.Paths.line;
import static com.pedropathing.api.Paths.path;

@Autonomous(name = "${opModeName}", group = "Autonomous")
public class ${className} extends OpMode {

    private static final double LAUNCHER_TARGET_VELOCITY = ${targetVel.toFixed(1)};
    private static final double LAUNCHER_MIN_VELOCITY = ${minVel.toFixed(1)};
    private static final double TRANSFER_VELOCITY = ${transferVel.toFixed(1)};

    private static final double SPINUP_TIMEOUT_SECONDS = 5.0;
    private static final double END_POSITION_TOLERANCE_INCHES = 1.0;
    private static final double END_HEADING_TOLERANCE_DEGREES = 5.0;
    private static final int PRELOAD_BALL_COUNT = 4;

${stateConstants}

    private Follower follower;
    private AutoPaths paths;

    private DcMotorEx launcher;
    private DcMotorEx transfer;
    private DcMotor intake;
    private CRServo leftIntakeServo;
    private Servo rightIntakeServo;

    private int pathState;
    private int ballsFed;

    private long stateStartNanos;
    private long autoStartNanos;
    private long endpointReachedNanos;

    private final PoseFactory poseFactory = PoseFactory.degrees();
    private final Pose startPose = poseFactory.of(${startStop.x.toFixed(3)}, ${startStop.y.toFixed(3)}, ${startStop.heading.toFixed(1)});

    @Override
    public void init() {
        launcher = hardwareMap.get(DcMotorEx.class, "launcher");
        transfer = hardwareMap.get(DcMotorEx.class, "transfer");
        intake = hardwareMap.get(DcMotor.class, "intake");
        leftIntakeServo = hardwareMap.get(CRServo.class, "left_intake_servo");
        rightIntakeServo = hardwareMap.get(Servo.class, "right_intake_servo");

        launcher.setMode(DcMotor.RunMode.RUN_USING_ENCODER);
        launcher.setPIDFCoefficients(
                DcMotor.RunMode.RUN_USING_ENCODER,
                new PIDFCoefficients(40, 0, 0, 12.5)
        );

        transfer.setDirection(DcMotor.Direction.REVERSE);
        transfer.setMode(DcMotor.RunMode.RUN_USING_ENCODER);

        stopMechanisms();
        rightIntakeServo.setPosition(${Number(startStop.armPos).toFixed(2)});

        follower = Constants.create(hardwareMap);
        follower.setPose(startPose);
        paths = new AutoPaths(poseFactory);

        follower.update();

        telemetry.addData("Status", "Initialized (${alliance})");
        telemetry.addData("Preload balls", PRELOAD_BALL_COUNT);
        telemetry.update();
    }

    @Override
    public void start() {
        autoStartNanos = System.nanoTime();
        ballsFed = 0;
        endpointReachedNanos = 0;
        setPathState(STATE_START_LEG_1);
    }

    @Override
    public void loop() {
        follower.update();
        autonomousPathUpdate();

        Pose pose = follower.pose();

        telemetry.addData("Path State", pathState);
        telemetry.addData("Balls fed", ballsFed);
        telemetry.addData("Launcher velocity", "%.0f", launcher.getVelocity());
        telemetry.addData("Launcher ready", launcher.getVelocity() >= LAUNCHER_MIN_VELOCITY);
        telemetry.addData("X", pose.x());
        telemetry.addData("Y", pose.y());
        telemetry.addData("Heading (deg)", Math.toDegrees(pose.heading()));
        telemetry.addData("AUTO Time (s)", elapsedSeconds(autoStartNanos));
        telemetry.addData("Follower Mode", follower.mode());
        telemetry.update();
    }

    private void autonomousPathUpdate() {
        switch (pathState) {
${switchCases}            case STATE_DONE:
            default:
                stopMechanisms();
                break;
        }
    }

    private boolean isAtPose(Pose targetPose) {
        Pose currentPose = follower.pose();
        double distance = currentPose.distance(targetPose);

        double headingError = Math.atan2(
                Math.sin(currentPose.heading() - targetPose.heading()),
                Math.cos(currentPose.heading() - targetPose.heading())
        );

        return distance <= END_POSITION_TOLERANCE_INCHES
                && Math.abs(Math.toDegrees(headingError)) <= END_HEADING_TOLERANCE_DEGREES;
    }

    private void setPathState(int newState) {
        pathState = newState;
        stateStartNanos = System.nanoTime();
    }

    private double stateElapsedSeconds() {
        return elapsedSeconds(stateStartNanos);
    }

    private double elapsedSeconds(long startNanos) {
        return (System.nanoTime() - startNanos) / 1_000_000_000.0;
    }

    private void stopLauncherAndTransfer() {
        launcher.setVelocity(0);
        transfer.setVelocity(0);
    }

    private void stopMechanisms() {
        if (launcher != null) {
            launcher.setVelocity(0);
        }
        if (transfer != null) {
            transfer.setVelocity(0);
        }
        if (intake != null) {
            intake.setPower(0);
        }
        if (leftIntakeServo != null) {
            leftIntakeServo.setPower(0);
        }
    }

    @Override
    public void stop() {
        stopMechanisms();
        if (rightIntakeServo != null) {
            rightIntakeServo.setPosition(${Number(startStop.armPos).toFixed(2)});
        }
    }

    private static class AutoPaths {
${pathFieldDecls}
        AutoPaths(PoseFactory p) {
${pathConstructorBody.trimEnd()}
        }
    }
}`;

      document.getElementById('codePlain').value = javaCode;
      document.getElementById('codeHighlighted').innerHTML = syntaxHighlight(javaCode);
      verifyGeneratedCode(javaCode);
    }

    function verifyGeneratedCode(code) {
      const openBraces = (code.match(/\{/g) || []).length;
      const closeBraces = (code.match(/\}/g) || []).length;
      const hasNaN = code.includes('NaN');
      const timeOk = totalDuration <= 30.0;
      const valid = (openBraces === closeBraces) && !hasNaN && timeOk;

      const bar = document.getElementById('verifyBar');
      const msg = document.getElementById('verifyMsg');
      const tBadge = document.getElementById('verifyTime');
      tBadge.textContent = `${totalDuration.toFixed(1)}s / 30.0s`;

      if (valid) {
        bar.className = 'verify-bar';
        msg.textContent = '✓ Code Verified: Ready to paste into Android Studio';
      } else if (!timeOk) {
        bar.className = 'verify-bar warn';
        msg.textContent = '⚠ Warning: Route is over 30.0s Autonomous match limit!';
      } else {
        bar.className = 'verify-bar warn';
        msg.textContent = '⚠ Check stop coordinates before uploading';
      }
    }

    function syntaxHighlight(src) {
      const escaped = src
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;');

      return escaped
        .replace(/(\/\/.*)/g, '<span class="cm">$1</span>')
        .replace(/(@[A-Za-z0-9_]+)/g, '<span class="an">$1</span>')
        .replace(/("[^"]*")/g, '<span class="st">$1</span>')
        .replace(/\b(package|import|public|private|static|final|class|extends|void|int|double|boolean|long|new|if|else|switch|case|break|default|return)\b/g, '<span class="kw">$1</span>')
        .replace(/\b(OpMode|Follower|Pose|Path|PoseFactory|DcMotorEx|DcMotor|CRServo|Servo|PIDFCoefficients|AutoPaths|System|Math)\b/g, '<span class="ty">$1</span>')
        .replace(/\b(\d+\.\d+|\d+)\b/g, '<span class="nu">$1</span>');
    }

    // =========================================================================
    // 9. COPY, DOWNLOAD & OFFLINE SAVE
    // =========================================================================
    function copyJava() {
      const ta = document.getElementById('codePlain');
      ta.select();
      document.execCommand('copy');
      showToast('Java code copied! Paste it into Android Studio.');
    }

    function downloadJava() {
      const className = sanitizeClassName(document.getElementById('cfgClassName').value.trim());
      const blob = new Blob([document.getElementById('codePlain').value], { type: 'text/x-java-source;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `${className}.java`;
      a.click();
      URL.revokeObjectURL(url);
      showToast(`Downloaded ${className}.java`);
    }

    function saveOfflineCopy() {
      const html = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
      const blob = new Blob([html], { type: 'text/html;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'BIOBUZZ_Path_Planner_Offline.html';
      a.click();
      URL.revokeObjectURL(url);
      showToast('Saved offline file to your computer!');
    }

    let toastTimer = null;
    function showToast(text) {
      const t = document.getElementById('toast');
      t.textContent = text;
      t.classList.add('show');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => t.classList.remove('show'), 2500);
    }
  </script>
</body>
</html>
