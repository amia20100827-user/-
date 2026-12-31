<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>鱈魚戰爭 Cod Wars — 冰島 vs 英國國家球</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@600;700&family=Noto+Sans+TC:wght@500;700;900&display=swap" rel="stylesheet" />
  <style>
    :root {
      color-scheme: dark;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      background: #070d1a;
      color: #f8fafc;
      font-family: 'Noto Sans TC', 'Fredoka', system-ui, -apple-system, sans-serif;
      overflow: hidden;
      touch-action: none;
    }
    .font-arcade {
      font-family: 'Fredoka', 'Noto Sans TC', sans-serif;
    }
    canvas {
      display: block;
      width: 100%;
      height: 100%;
    }
    .arcade-btn {
      transition: transform 0.12s ease, box-shadow 0.12s ease, filter 0.12s ease;
      box-shadow: 0 4px 0 rgba(2, 6, 23, 0.75);
    }
    .arcade-btn:active {
      transform: translateY(2px);
      box-shadow: 0 2px 0 rgba(2, 6, 23, 0.75);
    }
    .glass-panel {
      background: rgba(7, 15, 32, 0.84);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(148, 163, 184, 0.25);
    }
  </style>
</head>
<body class="flex flex-col h-screen w-screen select-none">
  <!-- Top HUD Bar -->
  <header class="glass-panel z-20 flex flex-wrap items-center justify-between gap-2 px-3 py-2 sm:px-5">
    <!-- Iceland Score -->
    <div class="flex items-center gap-2.5 rounded-xl bg-sky-950/70 border border-sky-400/40 px-3 py-1.5">
      <span class="inline-flex h-7 w-7 items-center justify-center rounded-full bg-sky-600 text-white font-black text-xs border border-red-400">冰</span>
      <div class="leading-tight">
        <div class="text-[11px] text-sky-200 font-bold" id="hudIceTag">冰島 (WASD)</div>
        <div class="font-arcade text-lg sm:text-xl font-bold text-white" id="scoreIceland">0</div>
      </div>
      <span id="statusIceland" class="hidden sm:inline-flex text-[11px] px-2 py-0.5 rounded-full bg-sky-900/80 text-sky-200 border border-sky-500/30">正常</span>
      <span id="arcticDistIceland" class="hidden md:inline-flex text-[11px] px-2 py-0.5 rounded-full bg-cyan-950/90 text-cyan-200 border border-cyan-400/30 tabular-nums">距北冰洋 --px</span>
      <div class="hidden lg:flex items-center gap-1 w-20">
        <div class="flex-1 h-2 rounded-full bg-slate-900 border border-cyan-400/30 overflow-hidden">
          <div id="arcticMeterIceland" class="h-full bg-gradient-to-r from-emerald-400 via-amber-400 to-rose-500 transition-all duration-150" style="width: 0%"></div>
        </div>
      </div>
    </div>

    <!-- Center Timer & Controls -->
    <div class="flex items-center gap-2 sm:gap-3">
      <div class="flex flex-col items-center px-3 py-1 rounded-xl bg-slate-900/90 border border-amber-400/40">
        <span class="text-[10px] uppercase tracking-wider text-amber-300 font-bold">剩餘時間</span>
        <span id="timerDisplay" class="font-arcade text-xl sm:text-2xl font-bold text-amber-300 tabular-nums">01:30</span>
      </div>
      <button id="btnModeToggle" type="button" class="arcade-btn px-2.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-xs sm:text-sm font-bold">
        1P 對 AI
      </button>
      <button id="btnSound" type="button" class="arcade-btn px-2.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-100 text-xs sm:text-sm font-bold" title="切換音效">
        🔊 音效
      </button>
      <button id="btnPause" type="button" class="arcade-btn px-2.5 py-2 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 text-xs sm:text-sm font-bold">
        暫停
      </button>
      <button id="btnRestartTop" type="button" class="arcade-btn px-2.5 py-2 rounded-xl bg-rose-600 hover:bg-rose-500 text-white text-xs sm:text-sm font-bold">
        重開
      </button>
    </div>

    <!-- UK Score -->
    <div class="flex items-center gap-2.5 rounded-xl bg-rose-950/70 border border-rose-400/40 px-3 py-1.5">
      <div class="hidden lg:flex items-center gap-1 w-20">
        <div class="flex-1 h-2 rounded-full bg-slate-900 border border-cyan-400/30 overflow-hidden">
          <div id="arcticMeterUK" class="h-full bg-gradient-to-r from-emerald-400 via-amber-400 to-rose-500 transition-all duration-150" style="width: 0%"></div>
        </div>
      </div>
      <span id="arcticDistUK" class="hidden md:inline-flex text-[11px] px-2 py-0.5 rounded-full bg-cyan-950/90 text-cyan-200 border border-cyan-400/30 tabular-nums">距北冰洋 --px</span>
      <span id="statusUK" class="hidden sm:inline-flex text-[11px] px-2 py-0.5 rounded-full bg-rose-900/80 text-rose-200 border border-rose-500/30">正常</span>
      <div class="leading-tight text-right">
        <div class="text-[11px] text-rose-200 font-bold" id="hudUkTag">英國 (AI / ↑↓←→)</div>
        <div class="font-arcade text-lg sm:text-xl font-bold text-white" id="scoreUK">0</div>
      </div>
      <span class="inline-flex h-7 w-7 items-center justify-center rounded-full bg-blue-900 text-white font-black text-xs border border-rose-400">英</span>
    </div>
  </header>

  <!-- Main Game Stage -->
  <main class="relative flex-1 w-full overflow-hidden">
    <canvas id="gameCanvas"></canvas>

    <!-- Flashing Arctic Drift Warning Banner -->
    <div id="arcticWarningBanner" class="hidden pointer-events-none absolute top-3 left-1/2 -translate-x-1/2 z-20 px-4 py-1.5 rounded-full bg-orange-950/90 border-2 border-amber-300 text-amber-100 font-black text-xs sm:text-sm shadow-xl animate-pulse">
      ⚠ 警告：正被北大西洋暖流推向北冰洋危險區！
    </div>

    <!-- Bottom-Left Legend -->
    <div class="pointer-events-none absolute bottom-2.5 left-2.5 z-10 flex flex-wrap gap-1.5 sm:gap-2 text-[11px] sm:text-xs font-bold">
      <span class="px-2.5 py-1 rounded-full bg-cyan-950/90 border border-cyan-400/60 text-cyan-200 backdrop-blur-sm">
        ❄ 寒流箭頭：定住 5 秒
      </span>
      <span class="px-2.5 py-1 rounded-full bg-orange-950/90 border border-orange-400/60 text-orange-200 backdrop-blur-sm">
        🔥 北大西洋暖流箭頭：推向北冰洋凍死
      </span>
      <span class="px-2.5 py-1 rounded-full bg-slate-900/90 border border-amber-300/50 text-amber-200 backdrop-blur-sm">
        🐟 鱈魚 +1 分（金鱈魚 +3 分）
      </span>
    </div>

    <!-- Bottom-Right Custom Map & Sprite Loaders -->
    <div class="absolute bottom-2.5 right-2.5 z-20 flex flex-wrap items-center justify-end gap-1.5 text-[11px] sm:text-xs">
      <label for="mapFileInput" class="arcade-btn cursor-pointer px-2.5 py-1 rounded-full bg-slate-900/90 hover:bg-slate-800 border border-sky-400/50 text-sky-200 font-bold backdrop-blur-sm">
        🗺 載入地圖.jpg
      </label>
      <input id="mapFileInput" type="file" accept="image/*" class="hidden" />
      <label for="iceSpriteInput" class="arcade-btn cursor-pointer px-2 py-1 rounded-full bg-slate-900/90 hover:bg-slate-800 border border-cyan-400/50 text-cyan-200 font-bold backdrop-blur-sm">
        🧊 冰島球圖
      </label>
      <input id="iceSpriteInput" type="file" accept="image/*" class="hidden" />
      <label for="ukSpriteInput" class="arcade-btn cursor-pointer px-2 py-1 rounded-full bg-slate-900/90 hover:bg-slate-800 border border-rose-400/50 text-rose-200 font-bold backdrop-blur-sm">
        🎩 英國球圖
      </label>
      <input id="ukSpriteInput" type="file" accept="image/*" class="hidden" />
      <button id="btnResetAssets" type="button" class="arcade-btn px-2 py-1 rounded-full bg-slate-900/85 hover:bg-slate-800 border border-slate-600/70 text-slate-300 font-bold hidden">
        還原預設
      </button>
      <span id="assetStatusBadge" class="px-2 py-1 rounded-full bg-slate-950/85 border border-slate-700/80 text-slate-300">
        預設衛星地圖＋繪製球體
      </span>
    </div>

    <!-- Mobile / Touch Virtual D-Pad -->
    <div id="touchControls" class="hidden md:hidden absolute bottom-16 right-3 z-20 grid grid-cols-3 gap-1.5 w-32 h-32 opacity-85">
      <div></div>
      <button data-dir="up" type="button" class="touch-pad rounded-xl bg-slate-900/90 border border-sky-400/50 text-white font-bold text-lg">▲</button>
      <div></div>
      <button data-dir="left" type="button" class="touch-pad rounded-xl bg-slate-900/90 border border-sky-400/50 text-white font-bold text-lg">◀</button>
      <div class="rounded-xl bg-slate-950/60 border border-slate-700/50 flex items-center justify-center text-[10px] text-slate-400">冰島</div>
      <button data-dir="right" type="button" class="touch-pad rounded-xl bg-slate-900/90 border border-sky-400/50 text-white font-bold text-lg">▶</button>
      <div></div>
      <button data-dir="down" type="button" class="touch-pad rounded-xl bg-slate-900/90 border border-sky-400/50 text-white font-bold text-lg">▼</button>
      <div></div>
    </div>

    <!-- Start Overlay -->
    <div id="startOverlay" class="absolute inset-0 z-30 flex items-center justify-center bg-slate-950/70 backdrop-blur-sm p-4">
      <div class="glass-panel max-w-lg w-full rounded-2xl p-6 text-center shadow-2xl">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/20 border border-amber-400/40 text-amber-200 text-xs font-bold mb-2">
          COD WARS · 1958–1976 歷史街機
        </div>
        <h1 class="font-arcade text-3xl sm:text-4xl font-bold text-white tracking-wide">
          鱈魚戰爭 <span class="text-sky-300">冰島</span> vs <span class="text-rose-400">英國</span>
        </h1>
        <p class="mt-2 text-sm text-slate-300 leading-relaxed">
          在冰島周圍海域搶奪鱈魚！小心<strong class="text-cyan-300">寒流箭頭</strong>會讓你定住 5 秒，
          <strong class="text-orange-300">暖流箭頭</strong>會把你一路推向北冰洋。
        </p>

        <div class="mt-4 grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-left text-xs">
          <div class="rounded-xl bg-sky-950/60 border border-sky-400/35 p-3">
            <div class="font-bold text-sky-200 text-sm">🧊 冰島國家球 (P1)</div>
            <div class="mt-1 text-slate-300">操作：<kbd class="px-1.5 py-0.5 rounded bg-slate-800 text-sky-200">W A S D</kbd></div>
            <div class="text-slate-400 mt-0.5">北歐十字旗＋金色旗桿光澤</div>
          </div>
          <div class="rounded-xl bg-rose-950/60 border border-rose-400/35 p-3">
            <div class="font-bold text-rose-200 text-sm">🎩 英國國家球 (AI / P2)</div>
            <div class="mt-1 text-slate-300">操作：<kbd class="px-1.5 py-0.5 rounded bg-slate-800 text-rose-200">↑ ↓ ← →</kbd>（雙人模式）</div>
            <div class="text-slate-400 mt-0.5">高帽、懷錶、紅白玫瑰與手杖</div>
          </div>
        </div>

        <button id="btnStart" type="button" class="arcade-btn mt-5 w-full py-3.5 rounded-xl bg-gradient-to-r from-amber-400 via-orange-500 to-rose-500 hover:brightness-110 text-slate-950 font-arcade font-bold text-xl tracking-wide">
          開始 90 秒鱈魚大戰
        </button>
        <p class="mt-2.5 text-[11px] text-slate-400">
          可直接拖曳 <span class="text-slate-200">地圖.jpg</span> 或兩張國家球圖片到畫面上載入（支援瀏覽器本機記憶）。
        </p>
      </div>
    </div>

    <!-- Pause Overlay -->
    <div id="pauseOverlay" class="hidden absolute inset-0 z-30 flex items-center justify-center bg-slate-950/70 backdrop-blur-sm p-4">
      <div class="glass-panel max-w-sm w-full rounded-2xl p-6 text-center">
        <h2 class="font-arcade text-3xl font-bold text-amber-300">遊戲暫停</h2>
        <p class="mt-1 text-sm text-slate-300">洋流仍在海面下低語……</p>
        <div class="mt-5 flex flex-col gap-2.5">
          <button id="btnResume" type="button" class="arcade-btn py-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold">繼續戰鬥</button>
          <button id="btnMenuFromPause" type="button" class="arcade-btn py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-100 font-bold">返回主選單</button>
        </div>
      </div>
    </div>

    <!-- Game Over Overlay -->
    <div id="gameOverOverlay" class="hidden absolute inset-0 z-30 flex items-center justify-center bg-slate-950/75 backdrop-blur-sm p-4">
      <div class="glass-panel max-w-md w-full rounded-2xl p-6 text-center">
        <div id="winnerBadge" class="inline-block px-3 py-1 rounded-full bg-amber-500/20 border border-amber-400/40 text-amber-200 text-xs font-bold mb-2">
          比賽結束
        </div>
        <h2 id="winnerTitle" class="font-arcade text-3xl font-bold text-white">冰島獲勝！</h2>
        <p id="winnerSub" class="mt-1 text-sm text-slate-300">成功守住 200 海里專屬經濟區！</p>
        <div class="mt-4 grid grid-cols-2 gap-3">
          <div class="rounded-xl bg-sky-950/70 border border-sky-400/40 p-3">
            <div class="text-xs text-sky-200">冰島得分</div>
            <div id="finalIceland" class="font-arcade text-3xl font-bold text-white">0</div>
            <div id="freezesIceland" class="text-[11px] text-cyan-200 mt-1">寒流定住：0 次</div>
          </div>
          <div class="rounded-xl bg-rose-950/70 border border-rose-400/40 p-3">
            <div class="text-xs text-rose-200">英國得分</div>
            <div id="finalUK" class="font-arcade text-3xl font-bold text-white">0</div>
            <div id="freezesUK" class="text-[11px] text-cyan-200 mt-1">寒流定住：0 次</div>
          </div>
        </div>
        <div id="gameOverCause" class="mt-3 rounded-xl bg-slate-900/90 border border-cyan-400/35 px-3 py-2 text-xs text-cyan-100">
          結束原因：時間到
        </div>
        <div class="mt-5 flex gap-2.5">
          <button id="btnPlayAgain" type="button" class="arcade-btn flex-1 py-3 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-bold">再玩一次</button>
          <button id="btnChangeMode" type="button" class="arcade-btn px-4 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-bold">切換模式</button>
        </div>
      </div>
    </div>
  </main>

  <script>
    (() => {
      'use strict';

      // =========================================================
      // 1. Constants & Logical World Dimensions
      // =========================================================
      const WORLD = { w: 1280, h: 720 };
      const MATCH_DURATION = 90;
      const ARCTIC_ZONE_RATIO = 0.12; // Top ~12% Arctic Ocean danger zone (北冰洋禁區 / 凍死線)
      const FREEZE_DURATION = 5.0; // 撞上寒流定住 5 秒
      const STORAGE_KEYS = {
        map: 'cod_wars_map_v2',
        ice: 'cod_wars_ice_sprite_v2',
        uk: 'cod_wars_uk_sprite_v2'
      };

      const canvas = document.getElementById('gameCanvas');
      const ctx = canvas.getContext('2d');

      const ui = {
        scoreIceland: document.getElementById('scoreIceland'),
        scoreUK: document.getElementById('scoreUK'),
        statusIceland: document.getElementById('statusIceland'),
        statusUK: document.getElementById('statusUK'),
        arcticDistIceland: document.getElementById('arcticDistIceland'),
        arcticDistUK: document.getElementById('arcticDistUK'),
        arcticMeterIceland: document.getElementById('arcticMeterIceland'),
        arcticMeterUK: document.getElementById('arcticMeterUK'),
        arcticWarningBanner: document.getElementById('arcticWarningBanner'),
        timerDisplay: document.getElementById('timerDisplay'),
        hudIceTag: document.getElementById('hudIceTag'),
        hudUkTag: document.getElementById('hudUkTag'),
        btnModeToggle: document.getElementById('btnModeToggle'),
        btnSound: document.getElementById('btnSound'),
        btnPause: document.getElementById('btnPause'),
        btnRestartTop: document.getElementById('btnRestartTop'),
        startOverlay: document.getElementById('startOverlay'),
        pauseOverlay: document.getElementById('pauseOverlay'),
        gameOverOverlay: document.getElementById('gameOverOverlay'),
        winnerBadge: document.getElementById('winnerBadge'),
        winnerTitle: document.getElementById('winnerTitle'),
        winnerSub: document.getElementById('winnerSub'),
        finalIceland: document.getElementById('finalIceland'),
        finalUK: document.getElementById('finalUK'),
        freezesIceland: document.getElementById('freezesIceland'),
        freezesUK: document.getElementById('freezesUK'),
        gameOverCause: document.getElementById('gameOverCause'),
        btnStart: document.getElementById('btnStart'),
        btnResume: document.getElementById('btnResume'),
        btnMenuFromPause: document.getElementById('btnMenuFromPause'),
        btnPlayAgain: document.getElementById('btnPlayAgain'),
        btnChangeMode: document.getElementById('btnChangeMode'),
        mapFileInput: document.getElementById('mapFileInput'),
        iceSpriteInput: document.getElementById('iceSpriteInput'),
        ukSpriteInput: document.getElementById('ukSpriteInput'),
        btnResetAssets: document.getElementById('btnResetAssets'),
        assetStatusBadge: document.getElementById('assetStatusBadge'),
        touchControls: document.getElementById('touchControls'),
        stageMain: document.querySelector('main')
      };

      // =========================================================
      // 2. Web Audio Synthesizer (Zero external sound assets)
      // =========================================================
      const sound = {
        enabled: true,
        ctx: null,
        ensure() {
          if (!this.enabled) return null;
          if (!this.ctx) {
            const AudioCtx = window.AudioContext || window.webkitAudioContext;
            if (AudioCtx) this.ctx = new AudioCtx();
          }
          if (this.ctx && this.ctx.state === 'suspended') {
            this.ctx.resume().catch(() => {});
          }
          return this.ctx;
        },
        playTone(freq, endFreq, duration, type = 'sine', gainVal = 0.08) {
          const ac = this.ensure();
          if (!ac) return;
          try {
            const now = ac.currentTime;
            const osc = ac.createOscillator();
            const gain = ac.createGain();
            osc.type = type;
            osc.frequency.setValueAtTime(freq, now);
            osc.frequency.exponentialRampToValueAtTime(Math.max(40, endFreq), now + duration);
            gain.gain.setValueAtTime(gainVal, now);
            gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
            osc.connect(gain);
            gain.connect(ac.destination);
            osc.start(now);
            osc.stop(now + duration);
          } catch (_) {}
        },
        catchCod(golden = false) {
          if (golden) {
            this.playTone(660, 1320, 0.16, 'triangle', 0.11);
            setTimeout(() => this.playTone(990, 1580, 0.18, 'sine', 0.09), 70);
          } else {
            this.playTone(520, 880, 0.12, 'triangle', 0.08);
          }
        },
        freeze() {
          this.playTone(1100, 260, 0.35, 'sawtooth', 0.07);
        },
        warmDrift() {
          this.playTone(260, 740, 0.42, 'sine', 0.09);
        },
        arcticExit() {
          this.playTone(620, 110, 0.65, 'sawtooth', 0.12);
          setTimeout(() => this.playTone(220, 75, 0.55, 'triangle', 0.11), 160);
          setTimeout(() => this.playTone(1480, 320, 0.42, 'sine', 0.10), 55);
          setTimeout(() => this.playTone(2100, 520, 0.35, 'triangle', 0.08), 190);
        },
        warmAlertTick() {
          this.playTone(760, 540, 0.12, 'square', 0.045);
        },
        gameOver() {
          this.playTone(440, 220, 0.45, 'triangle', 0.1);
        }
      };

      // =========================================================
      // 3. Game State & Entities
      // =========================================================
      const state = {
        phase: 'menu', // 'menu' | 'playing' | 'paused' | 'gameover'
        mode: 'ai', // 'ai' | '2p'
        timeLeft: MATCH_DURATION,
        elapsed: 0,
        lastTs: 0,
        codTimer: 0,
        endReason: '時間到',
        eliminatedBallId: null,
        eliminationCause: null, // 'self' | 'warm' | null
        arcticFlashTimer: 0,
        shatterTimer: 0,
        shatterOrigin: { x: 0, y: 0 },
        warmAlertCooldown: 0,
        keys: new Set(),
<!-- ... existing ... -->
      function computeAiInput(aiBall, opponent) {
        const arcticDangerY = WORLD.h * ARCTIC_ZONE_RATIO + aiBall.radius + 54;
        // If already being pushed by warm current, try to steer sideways/down to fight it
        if (aiBall.driftTimer > 0) {
          const awayX = aiBall.x < WORLD.w * 0.5 ? 0.6 : -0.6;
          return { x: awayX, y: 1 };
        }

        // Strongly avoid the Arctic Ocean danger zone at the top
        if (aiBall.y < arcticDangerY) {
          const pushSide = aiBall.x < WORLD.w * 0.5 ? 0.45 : -0.45;
          return { x: pushSide, y: 1 };
        }

        let steerX = 0;
        let steerY = 0;
<!-- ... existing ... -->
        // Avoid warm current arrows (especially near top half) and cold arrows
        for (const c of state.currents) {
          const d = Math.hypot(aiBall.x - c.x, aiBall.y - c.y);
          const avoidRadius = c.type === 'warm' ? 165 : 120;
          if (d < avoidRadius) {
            const w = (avoidRadius - d) / avoidRadius;
            const mult = c.type === 'warm' ? 2.4 : 1.5;
            steerX += ((aiBall.x - c.x) / (d || 1)) * w * mult;
            steerY += ((aiBall.y - c.y) / (d || 1)) * w * mult;
          }
        }
<!-- ... existing ... -->
        // Check Arctic Ocean danger zone entry (self-driven OR warm-current push = frozen elimination)
        const arcticBoundaryY = WORLD.h * ARCTIC_ZONE_RATIO;
        if (ball.y - ball.radius * 0.35 <= arcticBoundaryY) {
          const cause = (ball.driftTimer > 0 || ball.lastDriftCause === 'warm') ? 'warm' : 'self';
          handleArcticExit(ball, cause);
          return;
        }
<!-- ... existing ... -->
        // Arctic Ocean Danger Zone (top ~12%) with pack ice, frost haze, warning line & label
        const arcticGrad = ctx.createLinearGradient(0, 0, 0, arcticH);
        arcticGrad.addColorStop(0, 'rgba(224, 242, 254, 0.88)');
        arcticGrad.addColorStop(0.65, 'rgba(125, 211, 252, 0.44)');
        arcticGrad.addColorStop(1, 'rgba(56, 189, 248, 0.14)');
        ctx.fillStyle = arcticGrad;
        ctx.fillRect(0, 0, WORLD.w, arcticH);

        // Animated red/ice hazard line along the Arctic freeze boundary
        ctx.save();
        const stripeShift = (state.elapsed * 32) % 32;
        ctx.strokeStyle = 'rgba(244, 63, 94, 0.92)';
        ctx.lineWidth = 5;
        ctx.setLineDash([16, 16]);
        ctx.lineDashOffset = -stripeShift;
        ctx.beginPath();
        ctx.moveTo(0, arcticH);
        ctx.lineTo(WORLD.w, arcticH);
        ctx.stroke();

        // Floating pack ice & drift ice floes
        ctx.setLineDash([]);
        for (let i = 0; i < 14; i++) {
          const fx = ((i * 112 + state.elapsed * 15) % (WORLD.w + 140)) - 70;
          const fy = 15 + (i % 3) * 23;
          ctx.fillStyle = 'rgba(248, 250, 252, 0.86)';
          ctx.beginPath();
          ctx.ellipse(fx, fy, 28 + (i % 3) * 9, 8, 0.05 * (i % 2 ? 1 : -1), 0, Math.PI * 2);
          ctx.fill();
        }
        ctx.restore();

        // Frost haze & warm-current danger glow when either ball is drifting toward Arctic
        if (iceland.driftTimer > 0 || uk.driftTimer > 0) {
          const pulse = 0.35 + 0.25 * Math.sin(state.elapsed * 14);
          const glow = ctx.createLinearGradient(0, 0, 0, arcticH * 2.8);
          glow.addColorStop(0, `rgba(251, 146, 60, ${pulse + 0.22})`);
          glow.addColorStop(1, 'rgba(251, 146, 60, 0)');
          ctx.fillStyle = glow;
          ctx.fillRect(0, 0, WORLD.w, arcticH * 2.8);
        }

        // Dramatic freeze/shatter elimination flash & ice crystals
        if (state.arcticFlashTimer > 0) {
          const flashAlpha = Math.min(0.82, state.arcticFlashTimer * 1.15);
          ctx.fillStyle = `rgba(224, 242, 254, ${flashAlpha * 0.65})`;
          ctx.fillRect(0, 0, WORLD.w, WORLD.h);
          ctx.strokeStyle = `rgba(244, 63, 94, ${flashAlpha})`;
          ctx.lineWidth = 14;
          ctx.strokeRect(7, 7, WORLD.w - 14, WORLD.h - 14);
        }
        if (state.shatterTimer > 0) {
          const p = 1 - state.shatterTimer / 0.85;
          ctx.save();
          ctx.translate(state.shatterOrigin.x, state.shatterOrigin.y);
          ctx.strokeStyle = `rgba(240, 249, 255, ${1 - p})`;
          ctx.lineWidth = 4;
          for (let i = 0; i < 10; i++) {
            const ang = (Math.PI * 2 * i) / 10 + p * 0.35;
            const r1 = 12 + p * 26;
            const r2 = 48 + p * 105;
            ctx.beginPath();
            ctx.moveTo(Math.cos(ang) * r1, Math.sin(ang) * r1);
            ctx.lineTo(Math.cos(ang) * r2, Math.sin(ang) * r2);
            ctx.stroke();
          }
          ctx.restore();
        }

        ctx.fillStyle = '#082f49';
        ctx.font = '900 16px "Noto Sans TC", sans-serif';
        ctx.textAlign = 'left';
        ctx.fillText('❄ 北冰洋禁區 / 凍死線（自己衝進或暖流推入皆凍死淘汰）', 20, 31);
      }
<!-- ... existing ... -->
        // Frost buildup overlay when warm-current drifting toward Arctic
        if (ball.driftTimer > 0) {
          const frostAlpha = 0.35 + 0.3 * Math.sin(state.elapsed * 18);
          ctx.save();
          ctx.beginPath();
          ctx.arc(0, 0, r + 6, 0, Math.PI * 2);
          ctx.fillStyle = `rgba(186, 230, 253, ${frostAlpha})`;
          ctx.fill();
          ctx.strokeStyle = '#fb923c';
          ctx.lineWidth = 3.5;
          ctx.stroke();
          ctx.restore();
        }

        // Freeze cage indicator (5s cold current)
<!-- ... existing ... -->
        const anyDrifting = state.phase === 'playing' && (iceland.driftTimer > 0 || uk.driftTimer > 0);
        ui.arcticWarningBanner.classList.toggle('hidden', !anyDrifting);
        if (anyDrifting) {
          const who = iceland.driftTimer > 0 && uk.driftTimer > 0
            ? '冰島與英國'
            : iceland.driftTimer > 0 ? '冰島' : '英國';
          ui.arcticWarningBanner.textContent = `🔥 暖流推向北冰洋！${who} 正在被推向凍死線！`;
          if (state.warmAlertCooldown <= 0) {
            state.warmAlertCooldown = 0.65;
            sound.warmAlertTick();
          }
        } else {
          state.warmAlertCooldown = 0;
        }
<!-- ... existing ... -->
      function handleArcticExit(ball, causeType = 'self') {
        if (state.phase !== 'playing' || ball.eliminated) return;
        ball.eliminated = true;
        ball.eliminationCause = causeType;
        ball.alpha = 0;
        state.eliminatedBallId = ball.id;
        state.eliminationCause = causeType;
        state.arcticFlashTimer = 0.85;

        const impactX = ball.x;
        const impactY = Math.max(26, WORLD.h * ARCTIC_ZONE_RATIO);
        spawnFreezeShatter(impactX, impactY);
        sound.arcticExit();

        const causeText = causeType === 'warm'
          ? '被北大西洋暖流推入北冰洋凍死'
          : '自己衝進北冰洋凍死';

        spawnPopup(impactX, impactY + 34, `${ball.name} ${causeText}！`, '#fef08a');

        const winnerName = ball.id === 'iceland' ? '英國' : '冰島';
        const winnerBadge = causeType === 'warm' ? '暖流凍死淘汰' : '北冰洋凍死淘汰';
        const subText = causeType === 'warm'
          ? `${ball.name} 被北大西洋暖流推入北冰洋凍死，瞬間冰封碎裂淘汰！`
          : `${ball.name} 自己衝進北冰洋凍死，遭到極地寒冰淘汰！`;

        finishMatch(
          `${winnerName}獲勝！`,
          subText,
          winnerBadge,
          `淘汰原因：${ball.name} ${causeText}`
        );
      }
<!-- ... existing ... -->
        state.arcticFlashTimer = 0;
        state.shatterTimer = 0;
        state.warmAlertCooldown = 0;
        state.endReason = '時間到';
<!-- ... existing ... --><!-- ... existing code ... -->
      <!-- Legend Pill Strip (Bottom Left) -->
      <div class="pointer-events-none absolute bottom-2.5 left-2.5 z-10 flex flex-wrap gap-1.5 sm:gap-2 text-[11px] sm:text-xs font-medium">
        <span class="px-2.5 py-1 rounded-full bg-cyan-950/85 border border-cyan-400/50 text-cyan-200 backdrop-blur-sm">
          ❄ Cold Arrow: Freeze 5s
        </span>
        <span class="px-2.5 py-1 rounded-full bg-rose-950/85 border border-orange-400/50 text-orange-200 backdrop-blur-sm">
          🔥 Warm Arrow: Drift to Arctic
        </span>
        <span class="px-2.5 py-1 rounded-full bg-slate-900/85 border border-amber-300/40 text-amber-200 backdrop-blur-sm">
          🐟 Cod: +1 pt (Golden +3)
        </span>
      </div>

      <!-- Map Loader Bar (Bottom Right) -->
      <div id="mapLoaderBar" class="absolute bottom-2.5 right-2.5 z-20 flex flex-wrap items-center justify-end gap-1.5 text-[11px] sm:text-xs">
        <label for="mapFileInput" class="arcade-btn cursor-pointer px-2.5 py-1 rounded-full bg-slate-900/90 hover:bg-slate-800 border border-sky-400/50 text-sky-200 font-semibold backdrop-blur-sm">
          🗺 Load Map Image (地圖.jpg)
        </label>
        <input id="mapFileInput" type="file" accept="image/*" class="hidden" />
        <button id="btnResetMap" type="button" class="arcade-btn px-2 py-1 rounded-full bg-slate-900/85 hover:bg-slate-800 border border-slate-600/70 text-slate-300 font-semibold hidden" title="Revert to embedded satellite map">
          Default
        </button>
        <span id="mapStatusBadge" class="px-2 py-1 rounded-full bg-slate-950/80 border border-slate-700/80 text-slate-300">
          Embedded Satellite Map
        </span>
      </div>

      <!-- Touch Controls for Mobile/Tablet (Shown when playing) -->
<!-- ... existing code ... -->
          <button id="btnStart" type="button" class="arcade-btn mt-5 w-full py-3.5 rounded-xl bg-gradient-to-r from-amber-500 to-orange-500 hover:from-amber-400 hover:to-orange-400 text-slate-950 font-arcade font-bold text-xl tracking-wide">
            START 90s MATCH
          </button>
          <p class="mt-2.5 text-[11px] text-slate-400">
            GitHub Pages ready as a single file. You can also drag &amp; drop <span class="text-slate-200 font-medium">地圖.jpg</span> onto the stage anytime (saved locally in your browser).
          </p>
        </div>
      </div>

      <!-- Pause Overlay -->
<!-- ... existing code ... -->
      const ui = {
        scoreIceland: document.getElementById('scoreIceland'),
        scoreUK: document.getElementById('scoreUK'),
        timerDisplay: document.getElementById('timerDisplay'),
        hudIceTag: document.getElementById('hudIceTag'),
        hudUkTag: document.getElementById('hudUkTag'),
        startOverlay: document.getElementById('startOverlay'),
        pauseOverlay: document.getElementById('pauseOverlay'),
        gameOverOverlay: document.getElementById('gameOverOverlay'),
        winnerBadge: document.getElementById('winnerBadge'),
        winnerTitle: document.getElementById('winnerTitle'),
        winnerSub: document.getElementById('winnerSub'),
        finalIceland: document.getElementById('finalIceland'),
        finalUK: document.getElementById('finalUK'),
        btnStart: document.getElementById('btnStart'),
        btnSound: document.getElementById('btnSound'),
        btnPause: document.getElementById('btnPause'),
        btnRestartTop: document.getElementById('btnRestartTop'),
        btnResume: document.getElementById('btnResume'),
        btnMenuFromPause: document.getElementById('btnMenuFromPause'),
        btnPlayAgain: document.getElementById('btnPlayAgain'),
        btnChangeMode: document.getElementById('btnChangeMode'),
        touchControls: document.getElementById('touchControls'),
        mapFileInput: document.getElementById('mapFileInput'),
        btnResetMap: document.getElementById('btnResetMap'),
        mapStatusBadge: document.getElementById('mapStatusBadge'),
        stageMain: document.querySelector('main')
      };

      const MAP_STORAGE_KEY = 'cod_wars_custom_map_v1';

      const state = {
        phase: 'menu', // 'menu' | 'playing' | 'paused' | 'gameover'
        mode: 'ai-iceland', // 'ai-iceland' | 'ai-uk' | '2p'
        timeLeft: MATCH_DURATION,
        lastTimestamp: 0,
        elapsed: 0,
        codSpawnTimer: 0,
        particles: [],
        popups: [],
        currents: [],
        codList: [],
        keys: new Set(),
        touchDir: { up: false, down: false, left: false, right: false },
        view: { scale: 1, offsetX: 0, offsetY: 0, dpr: 1 },
        customMapImg: null,
        customMapName: ''
      };
// ... existing code ...
      function getIcelandPolygon() {
        return ICELAND_POLY_NORM.map(([nx, ny]) => [nx * WORLD.w, ny * WORLD.h]);
      }

      // Normalized landmasses matching the uploaded satellite map:
      // Iceland (top-left/center), Faroe Islands (mid-right), Northern Scotland/UK (bottom-right)
      const FAROE_POLY_NORM = [
        [0.715, 0.425], [0.735, 0.415], [0.752, 0.435], [0.746, 0.478],
        [0.732, 0.502], [0.714, 0.488], [0.708, 0.452]
      ];

      const SCOTLAND_POLY_NORM = [
        [0.765, 0.995], [0.785, 0.935], [0.818, 0.875], [0.855, 0.825],
        [0.892, 0.785], [0.928, 0.745], [0.955, 0.755], [0.972, 0.815],
        [0.996, 0.865], [0.996, 0.995]
      ];

      const LAND_POLYGONS_NORM = [ICELAND_POLY_NORM, FAROE_POLY_NORM, SCOTLAND_POLY_NORM];

      function getLandPolygons() {
        return LAND_POLYGONS_NORM.map((poly) => poly.map(([nx, ny]) => [nx * WORLD.w, ny * WORLD.h]));
      }

      function isPointInPolygon(px, py, poly) {
// ... existing code ...
        // Push out of Iceland, Faroe Islands, and Scotland landmasses
        const landPolys = getLandPolygons();
        const hitPoly = landPolys.find((poly) => isPointInPolygon(ball.x, ball.y, poly));
        if (hitPoly) {
          let sumX = 0, sumY = 0;
          for (const [px, py] of hitPoly) { sumX += px; sumY += py; }
          const cx = sumX / hitPoly.length;
          const cy = sumY / hitPoly.length;
          const dx = ball.x - cx;
          const dy = ball.y - cy;
          const len = Math.hypot(dx, dy) || 1;
          ball.x += (dx / len) * 14;
          ball.y += (dy / len) * 14;
          ball.vx = (dx / len) * 180;
          ball.vy = (dy / len) * 180;
        }
      }
// ... existing code ...
      // =========================================================
      // 8. Canvas Rendering (Satellite Map, Arrows, Cod, Balls)
      // =========================================================
      function traceNormPolygon(polyNorm) {
        ctx.beginPath();
        polyNorm.forEach(([nx, ny], idx) => {
          const x = nx * WORLD.w;
          const y = ny * WORLD.h;
          if (idx === 0) ctx.moveTo(x, y);
          else ctx.lineTo(x, y);
        });
        ctx.closePath();
      }

      function drawProceduralSatelliteMap() {
        const arcticH = WORLD.h * ARCTIC_ZONE_RATIO;

        // Deep North Atlantic bathymetry matching 地圖.jpg
        const oceanGrad = ctx.createLinearGradient(0, 0, WORLD.w, WORLD.h);
        oceanGrad.addColorStop(0, '#2a457a');
        oceanGrad.addColorStop(0.35, '#263e6e');
        oceanGrad.addColorStop(0.7, '#294273');
        oceanGrad.addColorStop(1, '#1f355e');
        ctx.fillStyle = oceanGrad;
        ctx.fillRect(0, 0, WORLD.w, WORLD.h);

        // Mid-Atlantic Ridge & bathymetric streaks
        ctx.save();
        ctx.strokeStyle = 'rgba(130, 165, 220, 0.14)';
        ctx.lineWidth = 28;
        ctx.beginPath();
        ctx.moveTo(WORLD.w * 0.12, WORLD.h * 0.96);
        ctx.quadraticCurveTo(WORLD.w * 0.34, WORLD.h * 0.62, WORLD.w * 0.48, WORLD.h * 0.32);
        ctx.stroke();

        ctx.strokeStyle = 'rgba(15, 26, 52, 0.22)';
        ctx.lineWidth = 42;
        ctx.beginPath();
        ctx.moveTo(WORLD.w * 0.65, WORLD.h * 0.18);
        ctx.quadraticCurveTo(WORLD.w * 0.82, WORLD.h * 0.28, WORLD.w * 0.98, WORLD.h * 0.24);
        ctx.stroke();
        ctx.restore();

        // Continental shelf halos (Iceland, Faroes, Scotland)
        const shelves = [
          { x: 0.495 * WORLD.w, y: 0.535 * WORLD.h, rx: 195, ry: 125, rot: -0.08 },
          { x: 0.73 * WORLD.w, y: 0.46 * WORLD.h, rx: 68, ry: 62, rot: 0.2 },
          { x: 0.89 * WORLD.w, y: 0.89 * WORLD.h, rx: 185, ry: 130, rot: -0.35 }
        ];
        for (const s of shelves) {
          ctx.save();
          ctx.translate(s.x, s.y);
          ctx.rotate(s.rot);
          const shelfGrad = ctx.createRadialGradient(0, 0, s.rx * 0.25, 0, 0, s.rx);
          shelfGrad.addColorStop(0, 'rgba(109, 142, 198, 0.36)');
          shelfGrad.addColorStop(1, 'rgba(109, 142, 198, 0)');
          ctx.fillStyle = shelfGrad;
          ctx.beginPath();
          ctx.ellipse(0, 0, s.rx, s.ry, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.restore();
        }

        // Arctic Ocean Zone tint at top
        const arcticGrad = ctx.createLinearGradient(0, 0, 0, arcticH);
        arcticGrad.addColorStop(0, 'rgba(207, 250, 254, 0.26)');
        arcticGrad.addColorStop(1, 'rgba(103, 232, 249, 0.06)');
        ctx.fillStyle = arcticGrad;
        ctx.fillRect(0, 0, WORLD.w, arcticH);

        // Floating Arctic ice floes
        ctx.fillStyle = 'rgba(224, 242, 254, 0.48)';
        for (let i = 0; i < 7; i++) {
          const fx = ((i * 195 + state.elapsed * 14) % (WORLD.w + 120)) - 60;
          const fy = 26 + (i % 3) * 26;
          ctx.beginPath();
          ctx.ellipse(fx, fy, 34 + (i % 2) * 14, 9, 0, 0, Math.PI * 2);
          ctx.fill();
        }

        // Arctic border line
        ctx.save();
        ctx.setLineDash([10, 8]);
        ctx.strokeStyle = 'rgba(186, 230, 253, 0.55)';
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.moveTo(0, arcticH);
        ctx.lineTo(WORLD.w, arcticH);
        ctx.stroke();
        ctx.restore();

        ctx.fillStyle = 'rgba(224, 242, 254, 0.85)';
        ctx.font = '700 15px Fredoka, Inter, sans-serif';
        ctx.fillText('❄ ARCTIC OCEAN ZONE (WARM CURRENT DRIFT)', 20, 26);

        // Faroe Islands satellite landmass
        ctx.save();
        traceNormPolygon(FAROE_POLY_NORM);
        ctx.fillStyle = '#4e5f44';
        ctx.fill();
        ctx.lineWidth = 1.5;
        ctx.strokeStyle = 'rgba(214, 211, 209, 0.45)';
        ctx.stroke();
        ctx.restore();

        // Northern Scotland / UK satellite landmass (bottom-right)
        ctx.save();
        traceNormPolygon(SCOTLAND_POLY_NORM);
        const ukGrad = ctx.createLinearGradient(WORLD.w * 0.76, WORLD.h * 0.75, WORLD.w, WORLD.h);
        ukGrad.addColorStop(0, '#5a6b48');
        ukGrad.addColorStop(1, '#3e4d34');
        ctx.fillStyle = ukGrad;
        ctx.fill();
        ctx.lineWidth = 2;
        ctx.strokeStyle = 'rgba(226, 232, 240, 0.45)';
        ctx.stroke();
        ctx.fillStyle = 'rgba(248, 250, 252, 0.78)';
        ctx.font = '700 15px Fredoka, Inter, sans-serif';
        ctx.fillText('SCOTLAND / UK', WORLD.w * 0.835, WORLD.h * 0.945);
        ctx.restore();

        // Iceland satellite landmass with glaciers
        ctx.save();
        ctx.shadowColor = 'rgba(0, 0, 0, 0.45)';
        ctx.shadowBlur = 16;
        traceNormPolygon(ICELAND_POLY_NORM);
        const iceGrad = ctx.createLinearGradient(WORLD.w * 0.36, WORLD.h * 0.43, WORLD.w * 0.63, WORLD.h * 0.65);
        iceGrad.addColorStop(0, '#586944');
        iceGrad.addColorStop(0.55, '#6b7546');
        iceGrad.addColorStop(1, '#475639');
        ctx.fillStyle = iceGrad;
        ctx.fill();
        ctx.lineWidth = 3;
        ctx.strokeStyle = 'rgba(226, 232, 240, 0.65)';
        ctx.stroke();

        // Glaciers (Vatnajökull, Langjökull, Hofsjökull, Drangajökull)
        ctx.shadowBlur = 0;
        ctx.fillStyle = 'rgba(248, 250, 252, 0.92)';
        ctx.beginPath();
        ctx.ellipse(WORLD.w * 0.565, WORLD.h * 0.545, 34, 15, -0.12, 0, Math.PI * 2);
        ctx.ellipse(WORLD.w * 0.495, WORLD.h * 0.515, 13, 10, 0.1, 0, Math.PI * 2);
        ctx.ellipse(WORLD.w * 0.525, WORLD.h * 0.512, 10, 8, 0, 0, Math.PI * 2);
        ctx.ellipse(WORLD.w * 0.415, WORLD.h * 0.455, 8, 6, -0.2, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = '#f8fafc';
        ctx.font = '700 19px Fredoka, Inter, sans-serif';
        ctx.textAlign = 'center';
        ctx.fillText('ICELAND', WORLD.w * 0.50, WORLD.h * 0.595);
        ctx.textAlign = 'left';
        ctx.restore();
      }

      function drawOceanAndIceland() {
        if (state.customMapImg) {
          // Draw user-loaded satellite map (e.g. 地圖.jpg) filling the logical world
          ctx.drawImage(state.customMapImg, 0, 0, WORLD.w, WORLD.h);

          // Subtle Arctic Ocean zone overlay so players still see the drift boundary
          const arcticH = WORLD.h * ARCTIC_ZONE_RATIO;
          const arcticGrad = ctx.createLinearGradient(0, 0, 0, arcticH);
          arcticGrad.addColorStop(0, 'rgba(207, 250, 254, 0.25)');
          arcticGrad.addColorStop(1, 'rgba(103, 232, 249, 0.04)');
          ctx.fillStyle = arcticGrad;
          ctx.fillRect(0, 0, WORLD.w, arcticH);

          ctx.save();
          ctx.setLineDash([10, 8]);
          ctx.strokeStyle = 'rgba(224, 242, 254, 0.65)';
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.moveTo(0, arcticH);
          ctx.lineTo(WORLD.w, arcticH);
          ctx.stroke();
          ctx.restore();

          ctx.fillStyle = 'rgba(240, 249, 255, 0.9)';
          ctx.font = '700 15px Fredoka, Inter, sans-serif';
          ctx.fillText('❄ ARCTIC OCEAN ZONE (WARM CURRENT DRIFT)', 20, 26);
          return;
        }

        drawProceduralSatelliteMap();
      }
// ... existing code ...
      // Custom Map Loader (File Input + Drag & Drop + localStorage)
      function applyCustomMapDataURL(dataUrl, label = '地圖.jpg', persist = true) {
        const img = new Image();
        img.onload = () => {
          state.customMapImg = img;
          state.customMapName = label;
          ui.mapStatusBadge.textContent = `Custom: ${label}`;
          ui.btnResetMap.classList.remove('hidden');
          if (persist) {
            try {
              localStorage.setItem(MAP_STORAGE_KEY, JSON.stringify({ name: label, dataUrl }));
            } catch (_) {
              // Ignore quota errors for very large images; map still works for the session
            }
          }
          spawnPopup(WORLD.w * 0.5, WORLD.h * 0.35, `MAP LOADED: ${label}`, '#7dd3fc');
        };
        img.src = dataUrl;
      }

      function loadMapFromFile(file) {
        if (!file || !file.type.startsWith('image/')) return;
        const reader = new FileReader();
        reader.onload = (ev) => {
          if (typeof ev.target?.result === 'string') {
            applyCustomMapDataURL(ev.target.result, file.name, true);
          }
        };
        reader.readAsDataURL(file);
      }

      function restoreSavedMap() {
        try {
          const raw = localStorage.getItem(MAP_STORAGE_KEY);
          if (!raw) return;
          const parsed = JSON.parse(raw);
          if (parsed && typeof parsed.dataUrl === 'string') {
            applyCustomMapDataURL(parsed.dataUrl, parsed.name || '地圖.jpg', false);
          }
        } catch (_) {}
      }

      ui.mapFileInput.addEventListener('change', (e) => {
        const file = e.target.files && e.target.files[0];
        if (file) loadMapFromFile(file);
        e.target.value = '';
      });

      ui.btnResetMap.addEventListener('click', () => {
        state.customMapImg = null;
        state.customMapName = '';
        ui.mapStatusBadge.textContent = 'Embedded Satellite Map';
        ui.btnResetMap.classList.add('hidden');
        try { localStorage.removeItem(MAP_STORAGE_KEY); } catch (_) {}
      });

      // Drag-and-drop 地圖.jpg onto the game stage
      ui.stageMain.addEventListener('dragover', (e) => {
        e.preventDefault();
        ui.stageMain.classList.add('ring-2', 'ring-sky-400');
      });
      ui.stageMain.addEventListener('dragleave', () => {
        ui.stageMain.classList.remove('ring-2', 'ring-sky-400');
      });
      ui.stageMain.addEventListener('drop', (e) => {
        e.preventDefault();
        ui.stageMain.classList.remove('ring-2', 'ring-sky-400');
        const file = e.dataTransfer && e.dataTransfer.files && e.dataTransfer.files[0];
        if (file) loadMapFromFile(file);
      });

      // Initialize & start loop
      restoreSavedMap();
      initCurrents();
      ensureCodPopulation();
      applyModeTags();
      updateHUD();
      requestAnimationFrame(loop);
    })();
  </script>
</body>
</html>
