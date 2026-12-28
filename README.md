# Lucky 777



<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Lucky 777 — Brass Lever Slots</title>
  <meta name="description" content="Pull the brass lever, spin the curved vintage reels, and trigger a full-screen shower of gold coins when you hit 777." />
  <script src="https://www.gstatic.com/antigravity/web/dev/tailwindcss.min.js"></script>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 0;
      background: var(--background);
      color: var(--foreground);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", sans-serif;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    .font-serif-display {
      font-family: "Iowan Old Style", "Palatino Linotype", "Book Antiqua", Georgia, Cambria, serif;
    }

    /* Vintage walnut & brushed brass slot cabinet */
    .cabinet-shell {
      position: relative;
      background:
        linear-gradient(160deg, #4b2a1c 0%, #2e170e 42%, #3a1f13 78%, #241109 100%);
      border-radius: 1.75rem 1.75rem 1.25rem 1.25rem;
      padding: 14px;
      box-shadow:
        0 26px 55px -18px rgba(0, 0, 0, 0.58),
        0 2px 0 rgba(255, 224, 152, 0.35) inset,
        0 -4px 10px rgba(0, 0, 0, 0.5) inset;
      border: 3px solid #b98a38;
    }

    .brass-bezel {
      background: linear-gradient(145deg, #f3d689 0%, #c6963c 28%, #8f6420 62%, #e6c16c 100%);
      border-radius: 1.15rem;
      padding: 5px;
      box-shadow:
        0 6px 14px rgba(0,0,0,0.42),
        inset 0 1px 1px rgba(255,250,220,0.7);
    }

    .marquee-box {
      background: radial-gradient(circle at 50% 35%, #8f1f1f 0%, #5b1111 72%, #3b0a0a 100%);
      border-radius: 0.9rem;
      padding: 10px 14px;
      position: relative;
      overflow: hidden;
      box-shadow: inset 0 4px 14px rgba(0,0,0,0.55);
    }

    .marquee-bulb {
      width: 9px;
      height: 9px;
      border-radius: 999px;
      background: #4f2c15;
      box-shadow: inset 0 1px 2px rgba(0,0,0,0.65);
      transition: background 120ms ease, box-shadow 120ms ease;
    }
    .marquee-bulb.is-lit {
      background: radial-gradient(circle at 35% 30%, #fffbe0 0%, #ffd55c 58%, #e09a1d 100%);
      box-shadow: 0 0 8px 2px rgba(255, 210, 82, 0.85), 0 0 16px rgba(255, 178, 46, 0.45);
    }
    .marquee-bulb.is-ruby {
      background: radial-gradient(circle at 35% 30%, #ffe6e6 0%, #ff5c5c 58%, #b81d1d 100%);
      box-shadow: 0 0 9px 2px rgba(255, 92, 92, 0.85);
    }

    .reel-well {
      background: linear-gradient(180deg, #1b110b 0%, #2d1d12 50%, #1b110b 100%);
      border-radius: 0.85rem;
      padding: 8px;
      box-shadow: inset 0 6px 18px rgba(0,0,0,0.85);
    }

    .coin-tray {
      background: linear-gradient(180deg, #1a120d 0%, #3a2619 55%, #1d120b 100%);
      border-radius: 0.65rem;
      border: 2px solid #9f752b;
      box-shadow:
        inset 0 8px 16px rgba(0,0,0,0.8),
        0 2px 0 rgba(255,220,140,0.22);
    }

    /* Interactive lever assembly on the right side */
    .lever-stage {
      width: 68px;
      height: 226px;
      position: relative;
      touch-action: none;
      user-select: none;
      -webkit-user-select: none;
      cursor: grab;
      flex-shrink: 0;
    }
    .lever-stage:active { cursor: grabbing; }

    @media (max-width: 480px) {
      .lever-stage {
        width: 54px;
        height: 190px;
      }
      .cabinet-shell {
        padding: 10px;
      }
    }

    @keyframes jackpotShake {
      0%, 100% { transform: translate(0, 0) rotate(0deg); }
      15% { transform: translate(-4px, 2px) rotate(-0.4deg); }
      30% { transform: translate(4px, -2px) rotate(0.4deg); }
      45% { transform: translate(-3px, -1px) rotate(-0.3deg); }
      60% { transform: translate(3px, 2px) rotate(0.25deg); }
      75% { transform: translate(-2px, 0) rotate(-0.15deg); }
    }
    .cabinet-shake {
      animation: jackpotShake 480ms ease-in-out 2;
    }

    @keyframes bannerPop {
      0% { transform: scale(0.85); opacity: 0; }
      65% { transform: scale(1.06); opacity: 1; }
      100% { transform: scale(1); opacity: 1; }
    }
    .banner-pop {
      animation: bannerPop 320ms cubic-bezier(0.22, 1.4, 0.36, 1) forwards;
    }

    .bet-chip {
      transition: transform 140ms ease, background 140ms ease, color 140ms ease, border-color 140ms ease;
    }
    .bet-chip:hover { transform: translateY(-1px); }
    .bet-chip:active { transform: scale(0.96); }

    .win-flash {
      color: #ffe285;
      text-shadow: 0 0 12px rgba(255, 210, 74, 0.75);
    }
  </style>
</head>
<body class="bg-[var(--background)] text-[var(--foreground)] min-h-full">

  <!-- FULL-SCREEN GOLD COIN RAIN PHYSICS CANVAS -->
  <canvas id="coin-canvas" class="fixed inset-0 pointer-events-none z-40"></canvas>

  <!-- MAIN CONTAINER -->
  <div class="max-w-2xl mx-auto px-3 sm:px-6 pt-5 pb-12 space-y-5 relative z-10">

    <!-- HEADER -->
    <header class="flex items-start justify-between gap-3">
      <div class="min-w-0">
        <h1 class="font-serif-display text-2xl sm:text-3xl font-bold tracking-tight leading-none text-[var(--foreground)]">
          Lucky 777
        </h1>
        <p class="mt-1.5 text-xs sm:text-sm text-[var(--muted-foreground)]">
          Twist &amp; pull the brass lever to spin — hit <strong class="font-semibold text-[var(--foreground)]">7-7-7</strong> and watch gold coins rain.
        </p>
      </div>
      <div class="flex items-center gap-2 shrink-0">
        <button id="btn-paytable" type="button"
          class="h-9 px-3 rounded-full border border-[var(--border)] bg-[var(--card)] text-xs font-medium text-[var(--foreground)] hover:opacity-85 transition cursor-pointer">
          Payouts
        </button>
        <button id="btn-sound" type="button" aria-label="Toggle sound"
          class="h-9 w-9 rounded-full border border-[var(--border)] bg-[var(--card)] text-[var(--foreground)] flex items-center justify-center hover:opacity-85 transition cursor-pointer"
          title="Toggle mechanical sounds &amp; coin clinks">
          <svg id="icon-sound-on" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
            <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
            <path d="M19.07 4.93a10 10 0 0 1 0 14.14"></path>
          </svg>
          <svg id="icon-sound-off" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="hidden">
            <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
            <line x1="23" y1="9" x2="17" y2="15"></line>
            <line x1="17" y1="9" x2="23" y2="15"></line>
          </svg>
        </button>
      </div>
    </header>

    <!-- STATS STRIP -->
    <section class="grid grid-cols-4 gap-2 sm:gap-2.5" aria-label="Machine counters">
      <div class="rounded-xl border border-[var(--border)] bg-[var(--card)] px-2.5 sm:px-3 py-2 min-w-0">
        <div class="text-xs text-[var(--muted-foreground)] truncate">Coins</div>
        <div id="stat-coins" class="font-mono text-sm sm:text-base font-bold tabular-nums text-[var(--foreground)]">500</div>
      </div>
      <div class="rounded-xl border border-[var(--border)] bg-[var(--card)] px-2.5 sm:px-3 py-2 min-w-0">
        <div class="text-xs text-[var(--muted-foreground)] truncate">Last win</div>
        <div id="stat-last" class="font-mono text-sm sm:text-base font-bold tabular-nums text-[var(--foreground)]">0</div>
      </div>
      <div class="rounded-xl border border-[var(--border)] bg-[var(--card)] px-2.5 sm:px-3 py-2 min-w-0">
        <div class="text-xs text-[var(--muted-foreground)] truncate">Best win</div>
        <div id="stat-best" class="font-mono text-sm sm:text-base font-bold tabular-nums text-[var(--foreground)]">0</div>
      </div>
      <div class="rounded-xl border border-[var(--border)] bg-[var(--card)] px-2.5 sm:px-3 py-2 min-w-0">
        <div class="text-xs text-[var(--muted-foreground)] truncate">777 hits</div>
        <div id="stat-jackpots" class="font-mono text-sm sm:text-base font-bold tabular-nums text-[var(--foreground)]">0</div>
      </div>
    </section>

    <!-- SLOT MACHINE + INTERACTIVE LEVER -->
    <section class="flex items-center justify-center gap-0.5 sm:gap-1 select-none" aria-label="Slot machine">

      <!-- CABINET -->
      <div id="cabinet" class="cabinet-shell flex-1 max-w-[490px] space-y-3.5 min-w-0">

        <!-- TOP MARQUEE CROWN -->
        <div class="brass-bezel">
          <div class="marquee-box space-y-2">
            <!-- Top row of bulbs -->
            <div id="bulbs-top" class="flex items-center justify-between px-1"></div>

            <div class="flex items-center justify-center gap-2 sm:gap-3">
              <span class="hidden sm:inline-block text-xs tracking-widest uppercase font-semibold" style="color: #f3ce74;">★</span>
              <div class="text-center leading-none">
                <div class="font-serif-display text-2xl sm:text-3xl font-bold tracking-wider"
                  style="color: #ffe8a3; text-shadow: 0 2px 0 #5b1111, 0 0 18px rgba(255, 209, 92, 0.55);">
                  LUCKY 777
                </div>
                <div id="marquee-status" class="mt-1 text-xs uppercase tracking-widest font-medium"
                  style="color: #f5d896;">
                  Pull lever to spin
                </div>
              </div>
              <span class="hidden sm:inline-block text-xs tracking-widest uppercase font-semibold" style="color: #f3ce74;">★</span>
            </div>

            <!-- Bottom row of bulbs -->
            <div id="bulbs-bot" class="flex items-center justify-between px-1"></div>
          </div>
        </div>

        <!-- THREE CURVED REELS -->
        <div class="brass-bezel">
          <div class="reel-well relative">
            <canvas id="reels-canvas" class="block w-full rounded-lg" style="aspect-ratio: 16 / 9;"></canvas>
            <!-- Subtle payline brass triangles on left & right -->
            <div class="pointer-events-none absolute left-0 top-1/2 -translate-y-1/2 w-0 h-0"
              style="border-top: 8px solid transparent; border-bottom: 8px solid transparent; border-left: 11px solid #e6b84c; filter: drop-shadow(0 1px 2px rgba(0,0,0,0.8));"></div>
            <div class="pointer-events-none absolute right-0 top-1/2 -translate-y-1/2 w-0 h-0"
              style="border-top: 8px solid transparent; border-bottom: 8px solid transparent; border-right: 11px solid #e6b84c; filter: drop-shadow(0 1px 2px rgba(0,0,0,0.8));"></div>
          </div>
        </div>

        <!-- DIGITAL / BRASS BET BAR & COIN TRAY -->
        <div class="space-y-2.5">
          <!-- Bet selector -->
          <div class="flex flex-wrap items-center justify-between gap-2 px-1">
            <div class="flex items-center gap-1.5" id="bet-group">
              <span class="text-xs uppercase tracking-wider font-semibold mr-0.5" style="color: #e6c98a;">Bet</span>
              <!-- Populated by JS -->
            </div>
            <button id="btn-demo-777" type="button"
              class="text-xs font-semibold px-2.5 py-1 rounded-full cursor-pointer transition hover:brightness-110"
              style="background: linear-gradient(135deg, #c93732 0%, #8f1d19 100%); color: #fff2cf; border: 1px solid #f0be59;"
              title="Trigger a guaranteed 7-7-7 spin to see the gold coin rain!">
              Try 777
            </button>
          </div>

          <!-- Brass Coin Chute / Tray -->
          <div class="coin-tray px-3.5 py-3 flex items-center justify-between gap-2 min-h-[52px]">
            <div class="flex items-center gap-2 min-w-0">
              <span class="inline-flex h-6 w-6 items-center justify-center rounded-full shrink-0"
                style="background: radial-gradient(circle at 35% 30%, #fff0a8, #d49d27 72%, #8a5d11); border: 1px solid #6b470c; color: #4f3205; font-size: 12px; font-weight: 800;">
                7
              </span>
              <span id="tray-message" class="text-xs sm:text-sm font-medium truncate" style="color: #eedfb9;">
                Twist the lever downward or press Space
              </span>
            </div>
            <span id="tray-payout" class="font-mono text-sm font-bold tabular-nums shrink-0" style="color: #ffd96a;"></span>
          </div>
        </div>
      </div>

      <!-- INTERACTIVE BRASS LEVER / CRANK -->
      <div class="flex flex-col items-center gap-1.5 shrink-0">
        <div id="lever-stage" class="lever-stage" role="button" tabindex="0" aria-label="Pull lever to spin the slots">
          <!-- Static housing socket on the side of cabinet -->
          <div class="absolute left-0 top-1/2 -translate-y-1/2 w-6 h-16 rounded-r-xl"
            style="background: linear-gradient(180deg, #f0cf7b 0%, #a57726 52%, #684612 100%); border: 2px solid #593b0e; border-left: none; box-shadow: 2px 4px 10px rgba(0,0,0,0.45);">
            <!-- Vertical slot track -->
            <div class="absolute right-1.5 top-2.5 bottom-2.5 w-2 rounded-full" style="background: #1b0f09; box-shadow: inset 0 1px 3px rgba(0,0,0,0.9);"></div>
          </div>

          <!-- Canvas draws the smooth 3D twisting brass shaft & glossy ruby knob -->
          <canvas id="lever-canvas" class="absolute inset-0 w-full h-full pointer-events-none"></canvas>
        </div>

        <span id="lever-hint" class="text-xs font-medium text-[var(--muted-foreground)] whitespace-nowrap">Pull ↓</span>
      </div>
    </section>

    <!-- FREE REFILL BAR (appears if coins < min bet) -->
    <div id="refill-banner" class="hidden rounded-xl border border-[var(--border)] bg-[var(--card)] px-4 py-3 flex items-center justify-between gap-3">
      <span class="text-xs sm:text-sm text-[var(--foreground)]">Out of play coins! Claim a free brass tray refill to keep spinning.</span>
      <button id="btn-refill" type="button"
        class="shrink-0 text-xs sm:text-sm font-semibold px-3.5 py-1.5 rounded-lg cursor-pointer transition hover:brightness-105"
        style="background: linear-gradient(135deg, #d8a53a 0%, #a8751d 100%); color: #241604;">
        +250 Coins
      </button>
    </div>

    <!-- PAYTABLE DRAWER (toggleable) -->
    <section id="paytable-panel" class="hidden rounded-2xl border border-[var(--border)] bg-[var(--card)] p-4 sm:p-5 space-y-3">
      <div class="flex items-center justify-between">
        <h2 class="font-serif-display text-lg font-semibold text-[var(--foreground)]">Paytable</h2>
        <button id="btn-close-paytable" type="button" class="text-xs text-[var(--muted-foreground)] hover:text-[var(--foreground)] cursor-pointer">Close</button>
      </div>
      <div id="paytable-grid" class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-xs">
        <!-- Populated by JS -->
      </div>
      <p class="text-xs text-[var(--muted-foreground)]">
        Play tokens only — no real money involved. Hitting <strong class="text-[var(--foreground)]">7-7-7</strong> triggers a full-screen physics coin rain and <strong class="text-[var(--foreground)]">25×</strong> your bet.
      </p>
    </section>

    <!-- SUBTLE FOOTER CONTROLS -->
    <footer class="flex flex-wrap items-center justify-between gap-2 px-1 text-xs text-[var(--muted-foreground)]">
      <span>Tip: drag the red knob down past the midpoint, tap it, or hit <kbd class="px-1.5 py-0.5 rounded border border-[var(--border)] bg-[var(--card)] font-mono">Space</kbd>.</span>
      <button id="btn-rain-replay" type="button" class="underline hover:text-[var(--foreground)] cursor-pointer">
        Replay coin rain
      </button>
    </footer>

  </div>

  <script>
    (() => {
      'use strict';

      /* ---------------------------------------------------------------
         CONSTANTS & STATE
      --------------------------------------------------------------- */
      const STORAGE_KEY = 'lucky_777_state_v1';
      const BET_OPTIONS = [10, 25, 50, 100];

      const SYMBOLS = [
        { id: 'seven',   label: '7',       mult3: 25, mult2: 2, weight: 10 },
        { id: 'diamond', label: 'Diamond', mult3: 12, mult2: 0, weight: 12 },
        { id: 'bar',     label: 'BAR',     mult3: 8,  mult2: 0, weight: 15 },
        { id: 'bell',    label: 'Bell',    mult3: 6,  mult2: 0, weight: 18 },
        { id: 'clover',  label: 'Clover',  mult3: 4,  mult2: 0, weight: 21 },
        { id: 'cherry',  label: 'Cherry',  mult3: 3,  mult2: 1, weight: 24 }
      ];

      // Build repeatable visual strip order so spinning drums look rich & varied
      const STRIP = [
        'cherry', 'clover', 'seven', 'bar', 'bell',
        'cherry', 'diamond', 'clover', 'seven', 'bell',
        'bar', 'cherry', 'clover', 'diamond', 'bell',
        'seven', 'cherry', 'bar'
      ];
      const STRIP_LEN = STRIP.length;
      const symIndexInStrip = (id) => {
        const matches = [];
        for (let i = 0; i < STRIP_LEN; i++) if (STRIP[i] === id) matches.push(i);
        return matches[Math.floor(Math.random() * matches.length)];
      };

      const loadState = () => {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return { coins: 500, bet: 25, lastWin: 0, bestWin: 0, jackpots: 0, soundOn: true };
          const p = JSON.parse(raw);
          return {
            coins: typeof p.coins === 'number' ? p.coins : 500,
            bet: BET_OPTIONS.includes(p.bet) ? p.bet : 25,
            lastWin: Number(p.lastWin) || 0,
            bestWin: Number(p.bestWin) || 0,
            jackpots: Number(p.jackpots) || 0,
            soundOn: p.soundOn !== false
          };
        } catch {
          return { coins: 500, bet: 25, lastWin: 0, bestWin: 0, jackpots: 0, soundOn: true };
        }
      };
      let state = loadState();
      const saveState = () => {
        try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch {}
      };

      const $ = (id) => document.getElementById(id);

      /* ---------------------------------------------------------------
         PROCEDURAL WEB AUDIO (mechanical lever, reel clunks, coin rain)
      --------------------------------------------------------------- */
      let audioCtx = null;
      const getAudio = () => {
        if (!state.soundOn) return null;
        if (!audioCtx) {
          const Ctx = window.AudioContext || window.webkitAudioContext;
          if (!Ctx) return null;
          audioCtx = new Ctx();
        }
        if (audioCtx.state === 'suspended') audioCtx.resume().catch(() => {});
        return audioCtx;
      };

      const tone = (freq, start = 0, dur = 0.12, type = 'triangle', vol = 0.06, slideTo = null) => {
        const ctx = getAudio();
        if (!ctx) return;
        const t = ctx.currentTime + start;
        const osc = ctx.createOscillator();
        const g = ctx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, t);
        if (slideTo !== null) osc.frequency.exponentialRampToValueAtTime(slideTo, t + dur);
        g.gain.setValueAtTime(0.0001, t);
        g.gain.exponentialRampToValueAtTime(vol, t + 0.008);
        g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
        osc.connect(g);
        g.connect(ctx.destination);
        osc.start(t);
        osc.stop(t + dur + 0.03);
      };

      const sfx = {
        ratchet(step = 0) {
          tone(180 + step * 35, 0, 0.04, 'square', 0.025, 110);
        },
        latch() {
          tone(140, 0, 0.09, 'sawtooth', 0.045, 72);
          tone(420, 0.015, 0.06, 'triangle', 0.04, 240);
        },
        reelTick() {
          tone(520 + Math.random() * 140, 0, 0.028, 'triangle', 0.018);
        },
        reelStop(idx) {
          tone(115 - idx * 8, 0, 0.11, 'triangle', 0.085, 58);
          tone(280 + 