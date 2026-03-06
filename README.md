<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0, user-scalable=no, viewport-fit=cover">
<title>Sprintapp</title>
<link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;500;600;700&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

:root {
  --bg: #000;
  --surface: #111;
  --surface2: #1a1a1a;
  --surface3: #222;
  --surface4: #2a2a2a;
  --text: #fff;
  --text2: rgba(255,255,255,0.5);
  --text3: rgba(255,255,255,0.25);
  --sep: rgba(255,255,255,0.06);
  --red: #e8001c;
  --red2: #ff1a35;
  --red-dim: rgba(232,0,28,0.15);
  --green: #00e676;
  --green-dim: rgba(0,230,118,0.12);
  --orange: #ff6b00;
  --orange-dim: rgba(255,107,0,0.12);
  --blue: #0a84ff;
  --r: 16px;
  --r-sm: 12px;
  --spring: cubic-bezier(0.34, 1.56, 0.64, 1);
  --ease: cubic-bezier(0.4, 0, 0.2, 1);
  --safe-top: env(safe-area-inset-top, 44px);
  --safe-bottom: env(safe-area-inset-bottom, 20px);
}

html, body {
  height: 100%; height: 100dvh;
  background: var(--bg);
  color: var(--text);
  font-family: 'Inter', -apple-system, sans-serif;
  -webkit-font-smoothing: antialiased;
  overscroll-behavior: none;
  touch-action: pan-y;
  -webkit-text-size-adjust: 100%;
  overflow: hidden;
}

/* ─── SCREENS ─── */
#app {
  width: 100%; height: 100dvh;
  position: relative;
  overflow: hidden;
}

.screen {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  background: var(--bg);
  transition: transform 0.4s var(--ease), opacity 0.4s var(--ease);
  will-change: transform;
}

.screen.hidden-left  { transform: translateX(-100%); opacity: 0; pointer-events: none; }
.screen.hidden-right { transform: translateX(100%);  opacity: 0; pointer-events: none; }
.screen.active       { transform: translateX(0);     opacity: 1; pointer-events: all; }

/* ─── STATUS BAR ─── */
.status-bar {
  height: max(44px, var(--safe-top));
  flex-shrink: 0;
}

/* ─── NAV BAR ─── */
.nav-bar {
  flex-shrink: 0;
  padding: 0 20px 14px;
  display: flex; align-items: flex-end; justify-content: space-between;
}
.nav-title {
  font-size: 32px; font-weight: 800; letter-spacing: -0.04em; line-height: 1;
}
.nav-count { font-size: 14px; color: var(--text2); padding-bottom: 4px; }

/* ─── SCROLL AREA ─── */
.scroll-area {
  flex: 1; overflow-y: auto; overflow-x: hidden;
  -webkit-overflow-scrolling: touch;
  padding: 0 16px;
  padding-bottom: calc(110px + var(--safe-bottom));
}
.scroll-area::-webkit-scrollbar { display: none; }
.scroll-area { scrollbar-width: none; }

/* ─── SEARCH ─── */
.search-wrap {
  flex-shrink: 0; padding: 0 16px 10px;
  display: none; opacity: 0; transform: translateY(-4px);
  transition: opacity 0.3s var(--ease), transform 0.3s var(--ease);
}
.search-wrap.visible { display: block; opacity: 1; transform: translateY(0); }
.search-inner { position: relative; }
.search-icon {
  position: absolute; left: 12px; top: 50%; transform: translateY(-50%);
  color: var(--text3); pointer-events: none; width: 15px; height: 15px;
}
.search-input {
  width: 100%; background: var(--surface); border: none;
  border-radius: 12px; padding: 10px 14px 10px 36px;
  color: var(--text); font-family: inherit; font-size: 15px; outline: none;
  -webkit-appearance: none; transition: background 0.2s;
}
.search-input::placeholder { color: var(--text3); }
.search-input:focus { background: var(--surface2); }

/* ─── EMPTY STATE ─── */
.empty {
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  height: 100%; min-height: 300px; text-align: center; padding-bottom: 40px;
  opacity: 0; animation: fadeIn 0.5s var(--ease) 0.3s forwards;
}
.empty-icon { font-size: 52px; margin-bottom: 16px; }
.empty-title { font-size: 22px; font-weight: 700; letter-spacing: -0.02em; margin-bottom: 8px; }
.empty-sub { font-size: 15px; color: var(--text2); line-height: 1.55; max-width: 220px; }

/* ─── LIST SECTIONS ─── */
.list-section { margin-top: 22px; }
.list-section:first-child { margin-top: 10px; }
.section-label {
  font-size: 12px; font-weight: 700; letter-spacing: 0.08em;
  text-transform: uppercase; color: var(--text3); padding: 0 4px; margin-bottom: 8px;
}
.list {
  display: flex; flex-direction: column;
  border-radius: var(--r); overflow: hidden; background: var(--sep); gap: 1px;
}

/* ─── CARD WRAP ─── */
.card-wrap {
  opacity: 0; animation: cardIn 0.4s var(--spring) forwards;
  background: var(--surface); overflow: hidden;
}
.card-wrap.hidden { display: none; }
.card-wrap:first-child { border-radius: var(--r) var(--r) 0 0; }
.card-wrap:last-child  { border-radius: 0 0 var(--r) var(--r); }
.card-wrap:only-child  { border-radius: var(--r); }

.card {
  padding: 13px 16px; display: flex; align-items: center; gap: 13px;
  cursor: pointer; -webkit-tap-highlight-color: transparent;
  transition: background 0.12s; position: relative; min-height: 68px;
}
.card-wrap.active .card { background: var(--surface2); }
.card::after {
  content: ''; position: absolute; right: 16px; top: 50%;
  width: 6px; height: 6px;
  border-right: 1.5px solid var(--text3); border-bottom: 1.5px solid var(--text3);
  transition: transform 0.25s var(--ease), border-color 0.2s;
  transform: translateY(-65%) rotate(45deg);
}
.card-wrap.active .card::after { transform: translateY(-35%) rotate(225deg); border-color: var(--text2); }

.card-icon {
  width: 44px; height: 44px; border-radius: 12px; background: var(--surface3);
  display: flex; align-items: center; justify-content: center;
  font-size: 22px; flex-shrink: 0;
}
.card-body { flex: 1; min-width: 0; padding-right: 14px; }
.card-title {
  font-size: 15px; font-weight: 500;
  white-space: nowrap; overflow: hidden; text-overflow: ellipsis; letter-spacing: -0.01em;
}
.card-sub {
  font-size: 13px; color: var(--text2); margin-top: 2px;
  display: flex; align-items: center; gap: 5px;
}
.badge {
  font-size: 10px; font-weight: 700; letter-spacing: 0.05em;
  padding: 2px 6px; border-radius: 6px; text-transform: uppercase;
}
.badge-best  { background: var(--green-dim); color: var(--green); }
.badge-worst { background: var(--red-dim);   color: var(--red2); }
.card-time {
  font-size: 16px; font-weight: 700; font-variant-numeric: tabular-nums;
  letter-spacing: -0.02em; flex-shrink: 0; padding-right: 14px; transition: color 0.3s;
}
.card-time.best  { color: var(--green); }
.card-time.worst { color: var(--red2); }

/* ─── EXPAND BAR ─── */
.expand-bar {
  display: grid; grid-template-columns: 1fr 1fr;
  max-height: 0; overflow: hidden;
  transition: max-height 0.32s var(--ease); border-top: 0px solid var(--sep);
}
.card-wrap.active .expand-bar { max-height: 56px; border-top-width: 1px; }
.expand-btn {
  padding: 12px 0; border: none; background: transparent;
  font-family: inherit; font-size: 14px; font-weight: 600;
  cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 6px;
  -webkit-tap-highlight-color: transparent; transition: background 0.12s, opacity 0.12s;
}
.expand-btn:active { opacity: 0.6; }
.expand-btn.edit   { color: var(--blue); border-right: 1px solid var(--sep); }
.expand-btn.delete { color: var(--red2); }
.expand-btn svg { width: 14px; height: 14px; stroke: currentColor; stroke-width: 2; fill: none; stroke-linecap: round; stroke-linejoin: round; }

.no-results { display: none; text-align: center; padding: 32px 0; font-size: 15px; color: var(--text2); }

/* ═══════════════════════════════════════════
   BOTTOM NAV BAR (rouge)
═══════════════════════════════════════════ */
.bottom-nav {
  position: fixed;
  bottom: 0; left: 0; right: 0;
  z-index: 100;
  height: calc(64px + var(--safe-bottom));
  padding-bottom: var(--safe-bottom);
  background: #0d0000;
  border-top: 1px solid rgba(232,0,28,0.3);
  display: flex;
  align-items: flex-start;
  justify-content: space-around;
  padding-top: 0;
}

/* glow line on top */
.bottom-nav::before {
  content: '';
  position: absolute;
  top: -1px; left: 10%; right: 10%;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--red), transparent);
  opacity: 0.8;
}

.nav-btn {
  flex: 1;
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  gap: 4px; cursor: pointer; -webkit-tap-highlight-color: transparent;
  padding-top: 12px;
  height: 64px;
  border: none; background: transparent;
  opacity: 0.4; transition: opacity 0.2s;
  position: relative;
}
.nav-btn.active { opacity: 1; }
.nav-btn svg { width: 22px; height: 22px; stroke: var(--text); stroke-width: 1.8; fill: none; stroke-linecap: round; stroke-linejoin: round; }
.nav-btn.active svg { stroke: var(--red2); }
.nav-btn-label { font-size: 10px; font-weight: 600; color: var(--text2); letter-spacing: 0.04em; }
.nav-btn.active .nav-btn-label { color: var(--red2); }

/* FAB center button */
.nav-fab-wrap {
  flex: 0 0 72px;
  display: flex; align-items: flex-start; justify-content: center;
  position: relative;
  padding-top: 0;
  margin-top: -20px; /* pops out */
}

.nav-fab {
  width: 60px; height: 60px; border-radius: 50%;
  background: var(--red);
  border: 3px solid #0d0000;
  cursor: pointer; -webkit-tap-highlight-color: transparent;
  display: flex; align-items: center; justify-content: center;
  box-shadow: 0 0 24px rgba(232,0,28,0.5), 0 4px 12px rgba(0,0,0,0.6);
  transition: transform 0.2s var(--spring), box-shadow 0.2s;
  position: relative;
}
.nav-fab::after {
  content: '';
  position: absolute; inset: -6px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(232,0,28,0.2) 0%, transparent 70%);
  animation: fabPulse 2.5s ease-in-out infinite;
}
.nav-fab:active { transform: scale(0.92); box-shadow: 0 0 12px rgba(232,0,28,0.3); }
.nav-fab svg { width: 26px; height: 26px; stroke: #fff; stroke-width: 2.5; stroke-linecap: round; fill: none; }

@keyframes fabPulse {
  0%, 100% { opacity: 0.6; transform: scale(1); }
  50% { opacity: 0; transform: scale(1.4); }
}

/* ═══════════════════════════════════════════
   SCREEN: CHRONO
═══════════════════════════════════════════ */
#screen-chrono .status-bar { background: #000; }
#screen-chrono .nav-bar { background: #000; }

.chrono-body {
  flex: 1;
  display: flex; flex-direction: column;
  align-items: center; justify-content: center;
  padding-bottom: calc(90px + var(--safe-bottom));
  position: relative;
  overflow: hidden;
}

/* background rings */
.chrono-rings {
  position: absolute; inset: 0;
  display: flex; align-items: center; justify-content: center;
  pointer-events: none;
}
.ring {
  position: absolute; border-radius: 50%;
  border: 1px solid rgba(232,0,28,0.06);
}
.ring-1 { width: 320px; height: 320px; animation: ringPulse 3s ease-in-out infinite; }
.ring-2 { width: 240px; height: 240px; animation: ringPulse 3s ease-in-out 0.5s infinite; }
.ring-3 { width: 160px; height: 160px; animation: ringPulse 3s ease-in-out 1s infinite; }

@keyframes ringPulse {
  0%, 100% { opacity: 0.4; transform: scale(1); }
  50% { opacity: 1; transform: scale(1.02); }
}

/* main display */
.chrono-display {
  position: relative; z-index: 2;
  text-align: center;
}

.chrono-time {
  font-family: 'Rajdhani', monospace;
  font-size: clamp(72px, 20vw, 88px);
  font-weight: 700;
  letter-spacing: -0.02em;
  line-height: 1;
  color: #fff;
  transition: color 0.3s;
  text-shadow: 0 0 40px rgba(255,255,255,0.1);
  font-variant-numeric: tabular-nums;
}

.chrono-time.running { color: var(--red2); text-shadow: 0 0 60px rgba(232,0,28,0.4), 0 0 20px rgba(232,0,28,0.2); }
.chrono-time.paused  { color: rgba(255,255,255,0.5); }

.chrono-ms {
  font-family: 'Rajdhani', monospace;
  font-size: clamp(28px, 8vw, 36px);
  font-weight: 500;
  color: var(--text3);
  letter-spacing: 0.02em;
  margin-top: -4px;
  transition: color 0.3s;
}
.chrono-time.running + .chrono-ms { color: rgba(232,0,28,0.6); }

.chrono-label {
  font-size: 11px; font-weight: 600; letter-spacing: 0.2em;
  text-transform: uppercase; color: var(--text3); margin-top: 16px;
}

/* lap info */
.chrono-lap-info {
  margin-top: 32px;
  display: flex; gap: 32px; align-items: center; justify-content: center;
}
.lap-stat { text-align: center; }
.lap-stat-val {
  font-family: 'Rajdhani', monospace;
  font-size: 22px; font-weight: 700; color: var(--text2); letter-spacing: -0.01em;
}
.lap-stat-label { font-size: 10px; font-weight: 600; color: var(--text3); letter-spacing: 0.1em; text-transform: uppercase; margin-top: 2px; }

/* chrono controls */
.chrono-controls {
  margin-top: 48px;
  display: flex; gap: 20px; align-items: center; justify-content: center;
}

.ctrl-btn {
  border: none; cursor: pointer; -webkit-tap-highlight-color: transparent;
  display: flex; align-items: center; justify-content: center;
  transition: transform 0.15s var(--spring), opacity 0.15s;
  -webkit-appearance: none;
}
.ctrl-btn:active { transform: scale(0.93); opacity: 0.8; }

.ctrl-reset {
  width: 52px; height: 52px; border-radius: 50%;
  background: var(--surface2);
  box-shadow: 0 2px 8px rgba(0,0,0,0.4);
}
.ctrl-reset svg { width: 20px; height: 20px; stroke: var(--text2); stroke-width: 2; fill: none; stroke-linecap: round; }

.ctrl-main {
  width: 80px; height: 80px; border-radius: 50%;
  background: var(--red);
  box-shadow: 0 0 32px rgba(232,0,28,0.4), 0 4px 16px rgba(0,0,0,0.5);
  position: relative;
}
.ctrl-main::after {
  content: '';
  position: absolute; inset: -8px; border-radius: 50%;
  background: radial-gradient(circle, rgba(232,0,28,0.15) 0%, transparent 70%);
}
.ctrl-main svg { width: 28px; height: 28px; stroke: #fff; stroke-width: 2.5; fill: none; stroke-linecap: round; }

.ctrl-lap {
  width: 52px; height: 52px; border-radius: 50%;
  background: var(--surface2);
  box-shadow: 0 2px 8px rgba(0,0,0,0.4);
}
.ctrl-lap svg { width: 20px; height: 20px; stroke: var(--text2); stroke-width: 2; fill: none; stroke-linecap: round; }

/* laps list */
.laps-list {
  width: 100%; max-width: 340px;
  margin-top: 28px;
  max-height: 130px; overflow-y: auto;
  -webkit-overflow-scrolling: touch;
}
.laps-list::-webkit-scrollbar { display: none; }
.lap-row {
  display: flex; justify-content: space-between; align-items: center;
  padding: 8px 16px;
  border-bottom: 1px solid var(--sep);
  animation: fadeIn 0.2s ease;
}
.lap-row:last-child { border-bottom: none; }
.lap-num { font-size: 12px; color: var(--text3); font-weight: 600; letter-spacing: 0.04em; }
.lap-time-val {
  font-family: 'Rajdhani', monospace;
  font-size: 18px; font-weight: 700; color: var(--text); letter-spacing: -0.01em;
}
.lap-row.fastest .lap-time-val { color: var(--green); }
.lap-row.slowest .lap-time-val { color: var(--red2); }

/* ═══════════════════════════════════════════
   SCREEN: INTERVAL TIMER
═══════════════════════════════════════════ */
.interval-body {
  flex: 1; overflow-y: auto; -webkit-overflow-scrolling: touch;
  padding: 0 20px; padding-bottom: calc(110px + var(--safe-bottom));
}
.interval-body::-webkit-scrollbar { display: none; }

.interval-section {
  margin-top: 24px;
}
.interval-section-title {
  font-size: 12px; font-weight: 700; letter-spacing: 0.1em;
  text-transform: uppercase; color: var(--text3); margin-bottom: 14px;
}

/* Wheel picker */
.wheel-card {
  background: var(--surface);
  border-radius: 20px;
  padding: 20px;
  margin-bottom: 12px;
  position: relative;
  overflow: hidden;
}
.wheel-card::before {
  content: '';
  position: absolute; inset: 0;
  background: linear-gradient(135deg, rgba(232,0,28,0.04) 0%, transparent 60%);
  pointer-events: none;
}

.wheel-header {
  display: flex; justify-content: space-between; align-items: center;
  margin-bottom: 16px;
}
.wheel-name {
  font-size: 15px; font-weight: 600; color: var(--text);
}
.wheel-value-display {
  font-family: 'Rajdhani', monospace;
  font-size: 20px; font-weight: 700; color: var(--red2);
  letter-spacing: -0.01em;
}

/* Custom drum roller */
.wheel-container {
  position: relative; height: 120px; overflow: hidden;
  border-radius: 12px; background: var(--surface2);
  cursor: grab;
}
.wheel-container:active { cursor: grabbing; }

/* selection highlight */
.wheel-container::before,
.wheel-container::after {
  content: ''; position: absolute; left: 0; right: 0; z-index: 2; pointer-events: none;
}
.wheel-container::before {
  top: 0; height: 36px;
  background: linear-gradient(to bottom, var(--surface2), transparent);
}
.wheel-container::after {
  bottom: 0; height: 36px;
  background: linear-gradient(to top, var(--surface2), transparent);
}

.wheel-selector {
  position: absolute; left: 0; right: 0; top: 50%; z-index: 1;
  height: 40px; margin-top: -20px;
  border-top: 1px solid rgba(232,0,28,0.3);
  border-bottom: 1px solid rgba(232,0,28,0.3);
  background: rgba(232,0,28,0.05);
  pointer-events: none;
}

.wheel-inner {
  display: flex; flex-direction: column; align-items: center;
  transition: transform 0.1s ease;
  will-change: transform;
  user-select: none;
  -webkit-user-select: none;
  padding: 40px 0;
}

.wheel-item {
  height: 40px; min-height: 40px;
  display: flex; align-items: center; justify-content: center;
  font-family: 'Rajdhani', monospace;
  font-size: 24px; font-weight: 600;
  color: var(--text3);
  transition: color 0.15s, transform 0.15s;
  width: 100%;
  letter-spacing: 0.02em;
}
.wheel-item.selected { color: var(--text); transform: scale(1.1); }
.wheel-item.near     { color: var(--text2); transform: scale(1.04); }

/* interval summary */
.interval-summary {
  background: var(--surface);
  border-radius: 20px; padding: 20px;
  margin-top: 24px;
  position: relative; overflow: hidden;
}
.interval-summary::before {
  content: ''; position: absolute; inset: 0;
  background: linear-gradient(135deg, rgba(232,0,28,0.06) 0%, transparent 60%);
  pointer-events: none;
}

.summary-title { font-size: 12px; font-weight: 700; letter-spacing: 0.1em; text-transform: uppercase; color: var(--text3); margin-bottom: 14px; }
.summary-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; }
.summary-item { text-align: center; }
.summary-val {
  font-family: 'Rajdhani', monospace;
  font-size: 28px; font-weight: 700; color: var(--text); letter-spacing: -0.02em; line-height: 1;
}
.summary-val.red    { color: var(--red2); }
.summary-val.green  { color: var(--green); }
.summary-val.orange { color: var(--orange); }
.summary-label { font-size: 10px; color: var(--text3); font-weight: 600; letter-spacing: 0.06em; text-transform: uppercase; margin-top: 3px; }

.summary-total {
  margin-top: 16px; padding-top: 16px;
  border-top: 1px solid var(--sep);
  display: flex; justify-content: space-between; align-items: center;
}
.summary-total-label { font-size: 13px; color: var(--text2); font-weight: 500; }
.summary-total-val {
  font-family: 'Rajdhani', monospace;
  font-size: 22px; font-weight: 700; color: var(--text); letter-spacing: -0.01em;
}

/* start interval button */
.interval-start-btn {
  width: 100%; padding: 18px; border: none; border-radius: 16px;
  background: var(--red); color: #fff;
  font-family: inherit; font-size: 17px; font-weight: 700;
  cursor: pointer; -webkit-tap-highlight-color: transparent; -webkit-appearance: none;
  margin-top: 20px; letter-spacing: 0.02em;
  box-shadow: 0 4px 20px rgba(232,0,28,0.35);
  transition: transform 0.15s var(--spring), box-shadow 0.15s;
}
.interval-start-btn:active { transform: scale(0.98); box-shadow: 0 2px 10px rgba(232,0,28,0.2); }

/* ═══════════════════════════════════════════
   SHEET / MODAL
═══════════════════════════════════════════ */
.overlay {
  position: fixed; inset: 0; background: transparent;
  z-index: 200; display: flex; align-items: flex-end; justify-content: center;
  pointer-events: none; transition: background 0.35s var(--ease);
}
.overlay.open {
  background: rgba(0,0,0,0.7);
  backdrop-filter: blur(10px); -webkit-backdrop-filter: blur(10px);
  pointer-events: all;
}
.sheet {
  width: 100%; max-width: 430px; background: #111;
  border-radius: 24px 24px 0 0;
  padding: 0 20px; padding-bottom: max(36px, calc(24px + var(--safe-bottom)));
  transform: translateY(100%); transition: transform 0.45s var(--spring);
  will-change: transform; box-shadow: 0 -1px 0 rgba(255,255,255,0.06);
  max-height: 92dvh; overflow-y: auto; -webkit-overflow-scrolling: touch;
}
.overlay.open .sheet { transform: translateY(0); }
.sheet-handle {
  width: 36px; height: 4px; background: rgba(255,255,255,0.18);
  border-radius: 2px; margin: 10px auto 18px;
}
.sheet-title { font-size: 18px; font-weight: 700; letter-spacing: -0.02em; margin-bottom: 22px; }

.field { margin-bottom: 18px; }
.field-label { font-size: 12px; font-weight: 600; letter-spacing: 0.07em; text-transform: uppercase; color: var(--text2); margin-bottom: 8px; }

.dist-row { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
.dist-btn {
  padding: 16px; background: var(--surface2);
  border: 2px solid transparent; border-radius: var(--r-sm);
  color: var(--text); font-family: inherit; font-size: 17px; font-weight: 700;
  cursor: pointer; text-align: center; letter-spacing: -0.01em;
  transition: background 0.15s, border-color 0.2s, transform 0.15s var(--spring);
  -webkit-tap-highlight-color: transparent; -webkit-appearance: none;
}
.dist-btn:active { transform: scale(0.97); }
.dist-btn.active { border-color: var(--red2); background: var(--red-dim); color: var(--red2); }

.time-row { display: grid; grid-template-columns: 1fr 14px 1fr 14px 1fr; align-items: center; gap: 6px; }
.time-field {
  background: var(--surface2); border: 1.5px solid transparent;
  border-radius: var(--r-sm); padding: 13px 8px; color: var(--text);
  font-family: 'Rajdhani', monospace; font-size: 24px; font-weight: 700;
  text-align: center; outline: none; width: 100%;
  -moz-appearance: textfield; -webkit-appearance: none;
  transition: border-color 0.2s, background 0.2s; letter-spacing: -0.02em;
}
.time-field::-webkit-inner-spin-button, .time-field::-webkit-outer-spin-button { -webkit-appearance: none; margin: 0; }
.time-field:focus { border-color: var(--red2); background: var(--surface3); }
.time-sep { text-align: center; color: var(--text2); font-size: 22px; font-weight: 300; }
.time-hints { display: grid; grid-template-columns: 1fr 14px 1fr 14px 1fr; gap: 6px; margin-top: 4px; }
.time-hint { text-align: center; font-size: 10px; color: var(--text3); letter-spacing: 0.02em; }

.text-field {
  width: 100%; background: var(--surface2); border: 1.5px solid transparent;
  border-radius: var(--r-sm); padding: 14px; color: var(--text);
  font-family: inherit; font-size: 15px; outline: none; -webkit-appearance: none;
  transition: border-color 0.2s, background 0.2s;
}
.text-field::placeholder { color: var(--text3); }
.text-field:focus { border-color: var(--red2); background: var(--surface3); }

.actions { display: flex; gap: 10px; margin-top: 22px; }
.btn {
  flex: 1; padding: 15px; border-radius: var(--r-sm);
  font-family: inherit; font-size: 16px; font-weight: 600;
  cursor: pointer; border: none; letter-spacing: -0.01em;
  transition: transform 0.15s var(--spring), opacity 0.2s;
  -webkit-tap-highlight-color: transparent; -webkit-appearance: none;
}
.btn:active { transform: scale(0.97); }
.btn-cancel { background: var(--surface2); color: var(--text2); flex: 0.65; }
.btn-add { background: var(--red); color: #fff; }
.btn-add:disabled { opacity: 0.3; cursor: not-allowed; transform: none; }

/* ─── CONFIRM ─── */
.confirm-overlay {
  position: fixed; inset: 0; background: rgba(0,0,0,0.65);
  backdrop-filter: blur(8px); -webkit-backdrop-filter: blur(8px);
  z-index: 300; display: flex; align-items: center; justify-content: center;
  opacity: 0; pointer-events: none; transition: opacity 0.25s var(--ease); padding: 24px;
}
.confirm-overlay.open { opacity: 1; pointer-events: all; }
.confirm-box {
  background: #1a1a1a; border: 1px solid rgba(255,255,255,0.08);
  border-radius: 20px; padding: 28px 24px 20px;
  width: 100%; max-width: 300px; text-align: center;
  transform: scale(0.9) translateY(10px); transition: transform 0.3s var(--spring);
}
.confirm-overlay.open .confirm-box { transform: scale(1) translateY(0); }
.confirm-icon { font-size: 40px; margin-bottom: 12px; }
.confirm-title { font-size: 17px; font-weight: 700; letter-spacing: -0.02em; margin-bottom: 6px; }
.confirm-sub { font-size: 14px; color: var(--text2); line-height: 1.5; margin-bottom: 20px; }
.confirm-actions { display: flex; flex-direction: column; gap: 8px; }
.confirm-btn {
  padding: 14px; border-radius: var(--r-sm);
  font-family: inherit; font-size: 16px; font-weight: 600;
  cursor: pointer; border: none; transition: transform 0.15s var(--spring), opacity 0.15s;
  -webkit-tap-highlight-color: transparent; -webkit-appearance: none;
}
.confirm-btn:active { transform: scale(0.97); }
.confirm-btn.danger  { background: var(--red); color: #fff; }
.confirm-btn.neutral { background: var(--surface3); color: var(--text2); }

/* ─── TOAST ─── */
.toast {
  position: fixed;
  bottom: calc(74px + var(--safe-bottom) + 12px);
  left: 50%; transform: translateX(-50%) translateY(6px);
  background: rgba(20,20,20,0.95); border: 1px solid rgba(255,255,255,0.08);
  border-radius: 22px; padding: 10px 18px;
  font-size: 14px; font-weight: 500; color: var(--text2);
  opacity: 0; transition: opacity 0.25s, transform 0.25s var(--spring);
  pointer-events: none; z-index: 400; white-space: nowrap;
  backdrop-filter: blur(12px);
}
.toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

/* ─── KEYFRAMES ─── */
@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
@keyframes fadeDown { from { opacity: 0; transform: translateY(-8px); } to { opacity: 1; transform: translateY(0); } }
@keyframes fadeUp { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
@keyframes cardIn { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }
</style>
</head>
<body>
<div id="app">

  <!-- ═══ SCREEN: SPRINTS ═══ -->
  <div class="screen active" id="screen-sprints">
    <div class="status-bar"></div>
    <div class="nav-bar">
      <h1 class="nav-title">Sprintapp</h1>
      <span class="nav-count" id="header-count"></span>
    </div>
    <div class="search-wrap" id="search-wrap">
      <div class="search-inner">
        <svg class="search-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <circle cx="11" cy="11" r="8"/><path d="M21 21l-4.35-4.35"/>
        </svg>
        <input class="search-input" id="search-input" type="text" placeholder="Rechercher…" autocomplete="off">
      </div>
    </div>
    <div class="scroll-area" id="scroll-area">
      <div id="sections-wrap"></div>
      <p class="no-results" id="no-results">Aucun résultat</p>
      <div class="empty" id="empty">
        <div class="empty-icon">🏃</div>
        <p class="empty-title">Aucun sprint</p>
        <p class="empty-sub">Appuie sur + pour enregistrer ton premier chrono.</p>
      </div>
    </div>
  </div>

  <!-- ═══ SCREEN: CHRONO ═══ -->
  <div class="screen hidden-left" id="screen-chrono">
    <div class="status-bar"></div>
    <div class="nav-bar">
      <h1 class="nav-title">Chrono</h1>
    </div>
    <div class="chrono-body">
      <div class="chrono-rings">
        <div class="ring ring-1"></div>
        <div class="ring ring-2"></div>
        <div class="ring ring-3"></div>
      </div>

      <div class="chrono-display">
        <div class="chrono-time" id="chrono-time">00:00</div>
        <div class="chrono-ms" id="chrono-ms">.00</div>
        <div class="chrono-label" id="chrono-label">PRÊT</div>

        <div class="chrono-lap-info">
          <div class="lap-stat">
            <div class="lap-stat-val" id="lap-count">0</div>
            <div class="lap-stat-label">Tours</div>
          </div>
          <div class="lap-stat">
            <div class="lap-stat-val" id="best-lap">—</div>
            <div class="lap-stat-label">Meilleur</div>
          </div>
          <div class="lap-stat">
            <div class="lap-stat-val" id="last-lap">—</div>
            <div class="lap-stat-label">Dernier</div>
          </div>
        </div>

        <div class="chrono-controls">
          <button class="ctrl-btn ctrl-reset" id="ctrl-reset" aria-label="Reset">
            <svg viewBox="0 0 24 24"><polyline points="1 4 1 10 7 10"/><path d="M3.51 15a9 9 0 1 0 .49-4.5"/></svg>
          </button>
          <button class="ctrl-btn ctrl-main" id="ctrl-main" aria-label="Start/Stop">
            <svg id="ctrl-icon-play"  viewBox="0 0 24 24"><polygon points="5 3 19 12 5 21 5 3" fill="white" stroke="none"/></svg>
            <svg id="ctrl-icon-pause" viewBox="0 0 24 24" style="display:none"><rect x="6" y="4" width="4" height="16" rx="1" fill="white" stroke="none"/><rect x="14" y="4" width="4" height="16" rx="1" fill="white" stroke="none"/></svg>
          </button>
          <button class="ctrl-btn ctrl-lap" id="ctrl-lap" aria-label="Lap">
            <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
          </button>
        </div>

        <div class="laps-list" id="laps-list"></div>
      </div>
    </div>
  </div>

  <!-- ═══ SCREEN: INTERVAL ═══ -->
  <div class="screen hidden-right" id="screen-interval">
    <div class="status-bar"></div>
    <div class="nav-bar">
      <h1 class="nav-title">Intervalles</h1>
    </div>
    <div class="interval-body">

      <div class="interval-section">
        <div class="interval-section-title">Réglages</div>

        <!-- Wheel: Exercice -->
        <div class="wheel-card">
          <div class="wheel-header">
            <span class="wheel-name">⚡ Exercice</span>
            <span class="wheel-value-display" id="display-exercise">30s</span>
          </div>
          <div class="wheel-container" id="wheel-exercise" data-wheel="exercise"></div>
        </div>

        <!-- Wheel: Repos -->
        <div class="wheel-card">
          <div class="wheel-header">
            <span class="wheel-name">😮‍💨 Repos</span>
            <span class="wheel-value-display" id="display-rest">15s</span>
          </div>
          <div class="wheel-container" id="wheel-rest" data-wheel="rest"></div>
        </div>

        <!-- Wheel: Répétitions -->
        <div class="wheel-card">
          <div class="wheel-header">
            <span class="wheel-name">🔁 Répétitions</span>
            <span class="wheel-value-display" id="display-reps">8×</span>
          </div>
          <div class="wheel-container" id="wheel-reps" data-wheel="reps"></div>
        </div>
      </div>

      <!-- Summary -->
      <div class="interval-summary">
        <div class="summary-title">Résumé</div>
        <div class="summary-grid">
          <div class="summary-item">
            <div class="summary-val red" id="sum-exercise">30s</div>
            <div class="summary-label">Exercice</div>
          </div>
          <div class="summary-item">
            <div class="summary-val green" id="sum-rest">15s</div>
            <div class="summary-label">Repos</div>
          </div>
          <div class="summary-item">
            <div class="summary-val orange" id="sum-reps">8×</div>
            <div class="summary-label">Séries</div>
          </div>
        </div>
        <div class="summary-total">
          <span class="summary-total-label">Durée totale</span>
          <span class="summary-total-val" id="sum-total">6 min</span>
        </div>
      </div>

      <button class="interval-start-btn" id="interval-start-btn">Lancer</button>

    </div>
  </div>

</div><!-- #app -->

<!-- ═══ BOTTOM NAV ═══ -->
<div class="bottom-nav">
  <button class="nav-btn" id="nav-interval" aria-label="Intervalles">
    <svg viewBox="0 0 24 24"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/></svg>
    <span class="nav-btn-label">Intervalles</span>
  </button>

  <div class="nav-fab-wrap">
    <button class="nav-fab" id="nav-fab" aria-label="Ajouter">
      <svg viewBox="0 0 24 24"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
    </button>
  </div>

  <button class="nav-btn active" id="nav-sprints" aria-label="Sprints" style="display:none"></button>
  <!-- replaced below in JS -->
  <button class="nav-btn" id="nav-chrono" aria-label="Chrono">
    <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><polyline points="12 7 12 12 15 15"/></svg>
    <span class="nav-btn-label">Chrono</span>
  </button>
</div>

<!-- Hidden sprints nav btn (center) -->

<!-- TOAST -->
<div class="toast" id="toast"></div>

<!-- CONFIRM -->
<div class="confirm-overlay" id="confirm-overlay">
  <div class="confirm-box">
    <div class="confirm-icon">🗑️</div>
    <p class="confirm-title">Supprimer ?</p>
    <p class="confirm-sub" id="confirm-sub">Cette action est irréversible.</p>
    <div class="confirm-actions">
      <button class="confirm-btn danger" id="confirm-yes">Supprimer</button>
      <button class="confirm-btn neutral" id="confirm-no">Annuler</button>
    </div>
  </div>
</div>

<!-- SHEET -->
<div class="overlay" id="overlay" role="dialog" aria-modal="true">
  <div class="sheet">
    <div class="sheet-handle"></div>
    <p class="sheet-title" id="sheet-title">Nouveau sprint</p>
    <div class="field">
      <p class="field-label">Distance</p>
      <div class="dist-row">
        <button class="dist-btn" data-dist="60">60 m</button>
        <button class="dist-btn" data-dist="100">100 m</button>
      </div>
    </div>
    <div class="field">
      <p class="field-label">Temps</p>
      <div class="time-row">
        <input class="time-field" id="t-min" type="number" min="0" max="59" placeholder="0" inputmode="numeric" pattern="[0-9]*">
        <span class="time-sep">:</span>
        <input class="time-field" id="t-sec" type="number" min="0" max="59" placeholder="00" inputmode="numeric" pattern="[0-9]*">
        <span class="time-sep">.</span>
        <input class="time-field" id="t-ms"  type="number" min="0" max="99" placeholder="00" inputmode="numeric" pattern="[0-9]*">
      </div>
      <div class="time-hints">
        <span class="time-hint">min</span><span></span>
        <span class="time-hint">sec</span><span></span>
        <span class="time-hint">1/100</span>
      </div>
    </div>
    <div class="field">
      <p class="field-label">Titre</p>
      <input class="text-field" id="sprint-title" type="text" placeholder="ex. Entraînement mardi" maxlength="50"
        autocomplete="off" autocorrect="off" autocapitalize="sentences" spellcheck="false">
    </div>
    <div class="actions">
      <button class="btn btn-cancel" id="btn-cancel">Annuler</button>
      <button class="btn btn-add" id="btn-add" disabled>Ajouter</button>
    </div>
  </div>
</div>

<script>
(function() {
'use strict';

// ── Prevent double-tap zoom ──
let lastTap = 0;
document.addEventListener('touchend', e => {
  const now = Date.now();
  if (now - lastTap < 300) e.preventDefault();
  lastTap = now;
}, { passive: false });

// ═══════════════════════════════
// NAVIGATION
// ═══════════════════════════════
const screens = {
  sprints:  document.getElementById('screen-sprints'),
  chrono:   document.getElementById('screen-chrono'),
  interval: document.getElementById('screen-interval'),
};
let currentScreen = 'sprints';

function goTo(name) {
  if (name === currentScreen) return;
  const order = ['interval','sprints','chrono'];
  const from = order.indexOf(currentScreen);
  const to   = order.indexOf(name);

  screens[currentScreen].classList.remove('active');
  screens[currentScreen].classList.add(from < to ? 'hidden-left' : 'hidden-right');

  screens[name].classList.remove('hidden-left','hidden-right');
  screens[name].classList.add('active');

  currentScreen = name;

  // nav btns
  document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
  const map = { sprints: 'nav-sprints-real', chrono: 'nav-chrono', interval: 'nav-interval' };
  const btn = document.getElementById(map[name]);
  if (btn) btn.classList.add('active');
}

// Rebuild bottom nav properly
(function buildNav() {
  const nav = document.querySelector('.bottom-nav');
  nav.innerHTML = `
    <button class="nav-btn" id="nav-interval" aria-label="Intervalles">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/></svg>
      <span class="nav-btn-label">Intervalles</span>
    </button>
    <div class="nav-fab-wrap">
      <button class="nav-fab" id="nav-fab" aria-label="Ajouter">
        <svg viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.5" stroke-linecap="round"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
      </button>
    </div>
    <button class="nav-btn" id="nav-chrono" aria-label="Chrono">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"><circle cx="12" cy="12" r="9"/><polyline points="12 7 12 12 15 15"/></svg>
      <span class="nav-btn-label">Chrono</span>
    </button>
  `;

  // hidden sprints tracker
  const sprintsId = document.createElement('div');
  sprintsId.id = 'nav-sprints-real';
  document.body.appendChild(sprintsId);

  document.getElementById('nav-interval').addEventListener('click', () => goTo('interval'));
  document.getElementById('nav-chrono').addEventListener('click', () => goTo('chrono'));
  document.getElementById('nav-fab').addEventListener('click', openModal);
})();

// Tap nav-fab area center goes to sprints
document.querySelector('.bottom-nav').addEventListener('click', e => {
  if (e.target.closest('.nav-fab')) {
    if (currentScreen !== 'sprints') goTo('sprints');
    else openModal();
  }
});

// ═══════════════════════════════
// TOAST
// ═══════════════════════════════
const toastEl = document.getElementById('toast');
let toastTimer;
function showToast(msg) {
  toastEl.textContent = msg;
  toastEl.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => toastEl.classList.remove('show'), 2200);
}

// ═══════════════════════════════
// CHRONO
// ═══════════════════════════════
let chronoState = 'idle'; // idle | running | paused
let chronoStart = 0;
let chronoAccum = 0;
let chronoRAF   = null;
let lapStart    = 0;
let lapAccum    = 0;
let laps        = [];

const chronoTimeEl = document.getElementById('chrono-time');
const chronoMsEl   = document.getElementById('chrono-ms');
const chronoLabel  = document.getElementById('chrono-label');
const ctrlMain     = document.getElementById('ctrl-main');
const ctrlReset    = document.getElementById('ctrl-reset');
const ctrlLap      = document.getElementById('ctrl-lap');
const lapCountEl   = document.getElementById('lap-count');
const bestLapEl    = document.getElementById('best-lap');
const lastLapEl    = document.getElementById('last-lap');
const lapsList     = document.getElementById('laps-list');
const iconPlay     = document.getElementById('ctrl-icon-play');
const iconPause    = document.getElementById('ctrl-icon-pause');

function formatMs(ms) {
  const totalSec = Math.floor(ms / 1000);
  const m  = Math.floor(totalSec / 60);
  const s  = totalSec % 60;
  const cs = Math.floor((ms % 1000) / 10);
  return {
    main: String(m).padStart(2,'0') + ':' + String(s).padStart(2,'0'),
    ms:   '.' + String(cs).padStart(2,'0')
  };
}

function chronoTick() {
  const now = Date.now();
  const elapsed = chronoAccum + (now - chronoStart);
  const lapElapsed = lapAccum + (now - lapStart);
  const f = formatMs(elapsed);
  const fl = formatMs(lapElapsed);
  chronoTimeEl.textContent = f.main;
  chronoMsEl.textContent = f.ms;
  chronoLabel.textContent = 'LAP ' + (laps.length + 1) + ' · ' + fl.main + fl.ms;
  chronoRAF = requestAnimationFrame(chronoTick);
}

ctrlMain.addEventListener('click', () => {
  if (chronoState === 'idle' || chronoState === 'paused') {
    chronoStart = Date.now();
    lapStart = Date.now();
    chronoState = 'running';
    iconPlay.style.display  = 'none';
    iconPause.style.display = 'block';
    chronoTimeEl.classList.add('running');
    chronoTimeEl.classList.remove('paused');
    chronoLabel.textContent = 'LAP 1';
    chronoTick();
  } else {
    chronoAccum += Date.now() - chronoStart;
    lapAccum    += Date.now() - lapStart;
    cancelAnimationFrame(chronoRAF);
    chronoState = 'paused';
    iconPlay.style.display  = 'block';
    iconPause.style.display = 'none';
    chronoTimeEl.classList.remove('running');
    chronoTimeEl.classList.add('paused');
    chronoLabel.textContent = 'PAUSE';
  }
});

ctrlReset.addEventListener('click', () => {
  cancelAnimationFrame(chronoRAF);
  chronoState = 'idle';
  chronoAccum = 0; chronoStart = 0;
  lapAccum = 0; lapStart = 0;
  laps = [];
  chronoTimeEl.textContent = '00:00';
  chronoMsEl.textContent = '.00';
  chronoTimeEl.classList.remove('running','paused');
  chronoLabel.textContent = 'PRÊT';
  iconPlay.style.display  = 'block';
  iconPause.style.display = 'none';
  lapCountEl.textContent = '0';
  bestLapEl.textContent  = '—';
  lastLapEl.textContent  = '—';
  lapsList.innerHTML = '';
});

ctrlLap.addEventListener('click', () => {
  if (chronoState !== 'running') return;
  const lapMs = lapAccum + (Date.now() - lapStart);
  laps.push(lapMs);
  lapAccum = 0; lapStart = Date.now();

  lapCountEl.textContent = laps.length;
  const fl = formatMs(lapMs);
  lastLapEl.textContent = fl.main + fl.ms;

  if (laps.length >= 2) {
    const best = Math.min(...laps);
    const bf = formatMs(best);
    bestLapEl.textContent = bf.main + bf.ms;
  }

  renderLaps();
});

function renderLaps() {
  lapsList.innerHTML = '';
  const best = laps.length >= 2 ? Math.min(...laps) : -1;
  const worst = laps.length >= 2 ? Math.max(...laps) : -1;
  [...laps].reverse().forEach((ms, ri) => {
    const i = laps.length - ri;
    const row = document.createElement('div');
    row.className = 'lap-row' + (ms === best ? ' fastest' : ms === worst ? ' slowest' : '');
    const f = formatMs(ms);
    row.innerHTML = `<span class="lap-num">LAP ${i}</span><span class="lap-time-val">${f.main}${f.ms}</span>`;
    lapsList.appendChild(row);
  });
}

// ═══════════════════════════════
// WHEEL PICKERS
// ═══════════════════════════════
const wheelConfigs = {
  exercise: {
    values: [5,10,15,20,25,30,45,60,90,120,180,240,300],
    labels: v => v >= 60 ? (v/60)+'min' : v+'s',
    default: 6, // index 30s
    display: 'display-exercise',
    sum: 'sum-exercise',
  },
  rest: {
    values: [5,10,15,20,30,45,60,90,120],
    labels: v => v >= 60 ? (v/60)+'min' : v+'s',
    default: 2, // 15s
    display: 'display-rest',
    sum: 'sum-rest',
  },
  reps: {
    values: [1,2,3,4,5,6,7,8,9,10,12,15,20],
    labels: v => v+'×',
    default: 7, // 8
    display: 'display-reps',
    sum: 'sum-reps',
  }
};

const wheelState = {};

function buildWheel(key) {
  const cfg = wheelConfigs[key];
  const container = document.querySelector(`[data-wheel="${key}"]`);
  if (!container) return;

  wheelState[key] = cfg.default;

  const inner = document.createElement('div');
  inner.className = 'wheel-inner';

  cfg.values.forEach((v, i) => {
    const item = document.createElement('div');
    item.className = 'wheel-item';
    item.textContent = cfg.labels(v);
    item.dataset.index = i;
    inner.appendChild(item);
  });

  const selector = document.createElement('div');
  selector.className = 'wheel-selector';

  container.appendChild(selector);
  container.appendChild(inner);

  function scrollToIndex(idx, animate) {
    const clampedIdx = Math.max(0, Math.min(cfg.values.length - 1, idx));
    wheelState[key] = clampedIdx;
    const offset = clampedIdx * 40;
    if (animate) {
      inner.style.transition = 'transform 0.25s var(--spring)';
    } else {
      inner.style.transition = 'none';
    }
    inner.style.transform = `translateY(${-offset}px)`;

    // update item styles
    inner.querySelectorAll('.wheel-item').forEach((item, i) => {
      item.classList.remove('selected','near');
      if (i === clampedIdx) item.classList.add('selected');
      else if (Math.abs(i - clampedIdx) === 1) item.classList.add('near');
    });

    // update displays
    const val = cfg.labels(cfg.values[clampedIdx]);
    document.getElementById(cfg.display).textContent = val;
    document.getElementById(cfg.sum).textContent = val;
    updateSummaryTotal();
  }

  // touch/mouse drag
  let startY = 0, startIdx = 0, isDragging = false;

  function onStart(clientY) {
    isDragging = true;
    startY = clientY;
    startIdx = wheelState[key];
    inner.style.transition = 'none';
  }

  function onMove(clientY) {
    if (!isDragging) return;
    const delta = clientY - startY;
    const steps = Math.round(-delta / 40);
    scrollToIndex(startIdx + steps, false);
  }

  function onEnd() {
    if (!isDragging) return;
    isDragging = false;
    scrollToIndex(wheelState[key], true);
  }

  container.addEventListener('touchstart', e => { onStart(e.touches[0].clientY); }, { passive: true });
  container.addEventListener('touchmove',  e => { onMove(e.touches[0].clientY); e.preventDefault(); }, { passive: false });
  container.addEventListener('touchend',   () => onEnd());

  container.addEventListener('mousedown', e => { onStart(e.clientY); });
  window.addEventListener('mousemove', e => { if (isDragging) onMove(e.clientY); });
  window.addEventListener('mouseup',   () => { if (isDragging) onEnd(); });

  scrollToIndex(cfg.default, false);
}

function updateSummaryTotal() {
  const ex   = wheelConfigs.exercise.values[wheelState.exercise] || 30;
  const rest = wheelConfigs.rest.values[wheelState.rest]         || 15;
  const reps = wheelConfigs.reps.values[wheelState.reps]         || 8;
  const total = (ex + rest) * reps;
  const mins = Math.floor(total / 60);
  const secs = total % 60;
  document.getElementById('sum-total').textContent = mins > 0
    ? (secs > 0 ? `${mins}min ${secs}s` : `${mins} min`)
    : `${secs}s`;
}

buildWheel('exercise');
buildWheel('rest');
buildWheel('reps');

document.getElementById('interval-start-btn').addEventListener('click', () => {
  goTo('chrono');
  showToast('Intervalle lancé — chrono démarré');
  setTimeout(() => ctrlMain.click(), 400);
});

// ═══════════════════════════════
// SPRINTS DATA
// ═══════════════════════════════
const STORAGE_KEY = 'sprint-app-v1';
function save() { try { localStorage.setItem(STORAGE_KEY, JSON.stringify(sprints)); } catch(e) {} }
function load() { try { const r = localStorage.getItem(STORAGE_KEY); return r ? JSON.parse(r) : []; } catch(e) { return []; } }

let sprints = load();
let selDist = null, editingId = null, activeWrapId = null, pendingDeleteId = null;

const overlay        = document.getElementById('overlay');
const btnCancel      = document.getElementById('btn-cancel');
const btnAdd         = document.getElementById('btn-add');
const distBtns       = document.querySelectorAll('.dist-btn');
const tMin           = document.getElementById('t-min');
const tSec           = document.getElementById('t-sec');
const tMs            = document.getElementById('t-ms');
const titleInput     = document.getElementById('sprint-title');
const sectionsWrap   = document.getElementById('sections-wrap');
const emptyEl        = document.getElementById('empty');
const searchWrap     = document.getElementById('search-wrap');
const searchInput    = document.getElementById('search-input');
const noResults      = document.getElementById('no-results');
const headerCount    = document.getElementById('header-count');
const sheetTitle     = document.getElementById('sheet-title');
const confirmOverlay = document.getElementById('confirm-overlay');
const confirmSub     = document.getElementById('confirm-sub');
const confirmYes     = document.getElementById('confirm-yes');
const confirmNo      = document.getElementById('confirm-no');

function timeToMs(str) {
  let m = 0, s = 0, ms = 0;
  if (str.includes(':')) {
    const [l, r] = str.split(':');
    m = parseInt(l);
    const [ss, mss] = r.split('.');
    s = parseInt(ss); ms = parseInt(mss || 0);
  } else {
    const [ss, mss] = str.replace('s','').split('.');
    s = parseInt(ss); ms = parseInt(mss || 0);
  }
  return m*60000 + s*1000 + ms*10;
}

function fmtTime() {
  const m  = tMin.value || '0';
  const s  = (tSec.value || '0').padStart(2,'0');
  const ms = (tMs.value  || '0').padStart(2,'0');
  return parseInt(m) > 0 ? `${m}:${s}.${ms}` : `${parseInt(s)}.${ms}s`;
}

function getRankings() {
  const byDist = { '60': [], '100': [] };
  sprints.forEach(s => { if (byDist[s.dist]) byDist[s.dist].push(s); });
  const ranks = {};
  ['60','100'].forEach(d => {
    const g = byDist[d]; if (g.length < 2) return;
    const sorted = [...g].sort((a,b) => timeToMs(a.time) - timeToMs(b.time));
    ranks[sorted[0].id] = 'best';
    ranks[sorted[sorted.length-1].id] = 'worst';
  });
  return ranks;
}

function setActive(id) {
  if (activeWrapId !== null) {
    const prev = document.querySelector(`.card-wrap[data-id="${activeWrapId}"]`);
    if (prev) prev.classList.remove('active');
  }
  if (activeWrapId === id) { activeWrapId = null; return; }
  activeWrapId = id;
  const wrap = document.querySelector(`.card-wrap[data-id="${id}"]`);
  if (wrap) wrap.classList.add('active');
}

document.addEventListener('click', e => {
  if (activeWrapId === null) return;
  const wrap = document.querySelector(`.card-wrap[data-id="${activeWrapId}"]`);
  if (wrap && !wrap.contains(e.target)) { wrap.classList.remove('active'); activeWrapId = null; }
});

function openConfirm(id) {
  pendingDeleteId = id;
  const s = sprints.find(x => x.id === id);
  confirmSub.textContent = s ? `"${s.title}" sera supprimé.` : 'Cette action est irréversible.';
  confirmOverlay.classList.add('open');
}

confirmNo.addEventListener('click', () => { confirmOverlay.classList.remove('open'); pendingDeleteId = null; });
confirmYes.addEventListener('click', () => {
  confirmOverlay.classList.remove('open');
  if (pendingDeleteId !== null) { doDelete(pendingDeleteId); pendingDeleteId = null; }
});
confirmOverlay.addEventListener('click', e => {
  if (e.target === confirmOverlay) { confirmOverlay.classList.remove('open'); pendingDeleteId = null; }
});

function doDelete(id) {
  const wrap = document.querySelector(`.card-wrap[data-id="${id}"]`);
  if (!wrap) return;
  const h = wrap.offsetHeight;
  wrap.style.transition = 'max-height 0.28s var(--ease), opacity 0.22s';
  wrap.style.maxHeight = h + 'px'; wrap.style.overflow = 'hidden';
  requestAnimationFrame(() => { wrap.style.maxHeight = '0'; wrap.style.opacity = '0'; });
  setTimeout(() => {
    sprints = sprints.filter(s => s.id !== id);
    if (activeWrapId === id) activeWrapId = null;
    save(); renderAll(); showToast('Sprint supprimé');
  }, 290);
}

function openModal(forEdit = null) {
  editingId = forEdit ? forEdit.id : null;
  sheetTitle.textContent = forEdit ? 'Modifier' : 'Nouveau sprint';
  btnAdd.textContent = forEdit ? 'Enregistrer' : 'Ajouter';
  if (forEdit) {
    distBtns.forEach(b => b.classList.toggle('active', b.dataset.dist === forEdit.dist));
    selDist = forEdit.dist;
    const raw = timeToMs(forEdit.time);
    const ts = Math.floor(raw / 1000);
    tMin.value = Math.floor(ts/60) || '';
    tSec.value = ts % 60;
    tMs.value  = Math.round((raw % 1000) / 10);
    titleInput.value = forEdit.title;
  } else { resetForm(); }
  validate();
  overlay.classList.add('open');
}

function closeModal() { overlay.classList.remove('open'); }

btnCancel.addEventListener('click', closeModal);
overlay.addEventListener('click', e => { if (e.target === overlay) closeModal(); });
document.addEventListener('keydown', e => { if (e.key === 'Escape') closeModal(); });

distBtns.forEach(b => b.addEventListener('click', () => {
  distBtns.forEach(x => x.classList.remove('active'));
  b.classList.add('active'); selDist = b.dataset.dist; validate();
}));

function clamp(el, max) {
  let v = parseInt(el.value);
  if (isNaN(v) || v < 0) el.value = ''; else if (v > max) el.value = max;
  validate();
}
tMin.addEventListener('input', () => clamp(tMin, 59));
tSec.addEventListener('input', () => clamp(tSec, 59));
tMs.addEventListener('input',  () => clamp(tMs, 99));
titleInput.addEventListener('input', validate);

function validate() {
  btnAdd.disabled = !(selDist && (tSec.value !== '' || tMs.value !== '') && titleInput.value.trim());
}

function resetForm() {
  distBtns.forEach(b => b.classList.remove('active'));
  selDist = null; tMin.value = tSec.value = tMs.value = ''; titleInput.value = ''; btnAdd.disabled = true;
}

btnAdd.addEventListener('click', () => {
  const time = fmtTime(), title = titleInput.value.trim();
  if (editingId) {
    const idx = sprints.findIndex(s => s.id === editingId);
    if (idx !== -1) sprints[idx] = { ...sprints[idx], title, dist: selDist, time, emoji: selDist === '100' ? '🏃' : '⚡' };
    closeModal();
    setTimeout(() => { save(); renderAll(); showToast('Sprint modifié ✓'); }, 380);
  } else {
    sprints.unshift({ id: Date.now(), title, dist: selDist, time, emoji: selDist === '100' ? '🏃' : '⚡' });
    closeModal();
    setTimeout(() => { save(); renderAll(); }, 380);
  }
});

function renderAll() {
  sectionsWrap.innerHTML = '';
  const ranks = getRankings();
  const byDist = { '60': [], '100': [] };
  sprints.forEach(s => { if (byDist[s.dist]) byDist[s.dist].push(s); });

  ['60','100'].forEach(dist => {
    const group = byDist[dist]; if (!group.length) return;
    const section = document.createElement('div');
    section.className = 'list-section';
    const lbl = document.createElement('p');
    lbl.className = 'section-label';
    lbl.textContent = dist + ' mètres';
    section.appendChild(lbl);
    const list = document.createElement('div');
    list.className = 'list';

    group.forEach((s, i) => {
      const rank = ranks[s.id];
      const wrap = document.createElement('div');
      wrap.className = 'card-wrap';
      wrap.dataset.id = s.id; wrap.dataset.title = s.title.toLowerCase();
      wrap.style.animationDelay = (i * 0.05) + 's';
      const badge = rank === 'best' ? `<span class="badge badge-best">Record</span>`
                  : rank === 'worst' ? `<span class="badge badge-worst">+ lent</span>` : '';
      wrap.innerHTML = `
        <div class="card">
          <div class="card-icon">${s.emoji}</div>
          <div class="card-body">
            <p class="card-title">${esc(s.title)}</p>
            <p class="card-sub">${s.dist} m ${badge}</p>
          </div>
          <span class="card-time ${rank||''}">${s.time}</span>
        </div>
        <div class="expand-bar">
          <button class="expand-btn edit">
            <svg viewBox="0 0 24 24"><path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/><path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"/></svg>
            Modifier
          </button>
          <button class="expand-btn delete">
            <svg viewBox="0 0 24 24"><polyline points="3 6 5 6 21 6"/><path d="M19 6l-1 14a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2L5 6"/><path d="M10 11v6"/><path d="M14 11v6"/><path d="M9 6V4a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v2"/></svg>
            Supprimer
          </button>
        </div>`;
      wrap.querySelector('.card').addEventListener('click', e => { e.stopPropagation(); setActive(s.id); });
      wrap.querySelector('.expand-btn.edit').addEventListener('click', e => {
        e.stopPropagation(); wrap.classList.remove('active'); activeWrapId = null;
        setTimeout(() => openModal(s), 80);
      });
      wrap.querySelector('.expand-btn.delete').addEventListener('click', e => {
        e.stopPropagation(); openConfirm(s.id);
      });
      list.appendChild(wrap);
    });

    section.appendChild(list);
    sectionsWrap.appendChild(section);
  });
  updateUI();
}

function updateUI() {
  const n = sprints.length;
  emptyEl.style.display = n === 0 ? 'flex' : 'none';
  headerCount.textContent = n > 0 ? n + ' sprint' + (n > 1 ? 's' : '') : '';
  if (n > 1) {
    searchWrap.style.display = 'block';
    requestAnimationFrame(() => searchWrap.classList.add('visible'));
  } else {
    searchWrap.classList.remove('visible');
    setTimeout(() => { if (sprints.length <= 1) searchWrap.style.display = 'none'; }, 300);
  }
}

searchInput.addEventListener('input', () => {
  const q = searchInput.value.trim().toLowerCase();
  let vis = 0;
  document.querySelectorAll('.card-wrap').forEach(w => {
    const match = !q || w.dataset.title.includes(q);
    w.classList.toggle('hidden', !match);
    if (match) vis++;
  });
  document.querySelectorAll('.list-section').forEach(sec => {
    sec.style.display = [...sec.querySelectorAll('.card-wrap')].some(w => !w.classList.contains('hidden')) ? '' : 'none';
  });
  noResults.style.display = vis === 0 && q.length > 0 ? 'block' : 'none';
});

function esc(s) {
  return s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}

renderAll();

})();
</script>
</body>
</html>
