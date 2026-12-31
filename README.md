<!-- ... existing code ... -->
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
