<!DOCTYPE html>
<html lang="sr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover, user-scalable=no">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Finansije">
<meta name="theme-color" content="#0a0a0f">
<title>Finansije</title>
<link href="https://fonts.googleapis.com/css2?family=Figtree:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #0a0a0f;
  --bg2: #13131a;
  --bg3: #1c1c26;
  --bg4: #252530;
  --bg5: #2e2e3c;
  --border: rgba(255,255,255,0.06);
  --border2: rgba(255,255,255,0.11);
  --text: #f4f4f2;
  --text2: #8b8b99;
  --text3: #4a4a58;
  --green: #30d788;
  --green2: #1a8f55;
  --red: #ff6b6b;
  --red2: #cc4444;
  --amber: #ffbe45;
  --blue: #5b9cf6;
  --purple: #9b7ff0;
  --safe-top: env(safe-area-inset-top, 44px);
  --safe-bottom: env(safe-area-inset-bottom, 34px);
  --tab-h: 83px;
  --font: 'Figtree', -apple-system, sans-serif;
}
* { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
html, body { height: 100%; overflow: hidden; background: var(--bg); }
body { font-family: var(--font); color: var(--text); overscroll-behavior: none; }

/* ── SCREEN SYSTEM ── */
.screen { position: absolute; inset: 0; display: flex; flex-direction: column; background: var(--bg); transform: translateX(100%); transition: transform 0.32s cubic-bezier(0.32,0.72,0,1); opacity: 0; pointer-events: none; }
.screen.active { transform: translateX(0); opacity: 1; pointer-events: all; }
.screen.behind { transform: translateX(-30%); opacity: 0.6; pointer-events: none; }

/* ── STATUS BAR SPACER ── */
.status-space { height: var(--safe-top); flex-shrink: 0; }

/* ── NAV BAR ── */
.nav-bar { display: flex; align-items: center; justify-content: space-between; padding: 8px 20px 4px; flex-shrink: 0; position: relative; }
.nav-title { font-size: 17px; font-weight: 600; letter-spacing: -0.2px; }
.nav-title.large { font-size: 30px; font-weight: 700; letter-spacing: -0.8px; padding: 4px 20px 0; }
.nav-btn { background: var(--bg3); border: none; color: var(--text2); font-family: var(--font); font-size: 15px; padding: 8px 14px; border-radius: 20px; cursor: pointer; display: flex; align-items: center; gap: 5px; }
.nav-btn.primary { background: var(--green); color: #021a0d; font-weight: 600; }
.nav-btn svg { width: 16px; height: 16px; }

/* ── SCROLL CONTENT ── */
.scroll-content { flex: 1; overflow-y: auto; -webkit-overflow-scrolling: touch; padding-bottom: calc(var(--tab-h) + 8px); }
.scroll-content::-webkit-scrollbar { display: none; }

/* ── HOME SCREEN ── */
.balance-card { margin: 12px 16px 0; background: var(--bg2); border-radius: 24px; padding: 24px 22px; border: 1px solid var(--border); position: relative; overflow: hidden; }
.balance-card::before { content: ''; position: absolute; top: -40px; right: -40px; width: 160px; height: 160px; border-radius: 50%; background: radial-gradient(circle, rgba(48,215,136,0.08) 0%, transparent 70%); pointer-events: none; }
.bal-label { font-size: 12px; color: var(--text3); text-transform: uppercase; letter-spacing: 0.8px; font-weight: 500; }
.bal-amount { font-size: 42px; font-weight: 700; letter-spacing: -1.5px; margin: 4px 0 2px; }
.bal-amount.pos { color: var(--text); }
.bal-amount.neg { color: var(--red); }
.bal-sub { font-size: 12px; color: var(--text3); }
.bal-row { display: flex; gap: 10px; margin-top: 18px; }
.bal-stat { flex: 1; background: var(--bg3); border-radius: 14px; padding: 12px 14px; }
.bal-stat-label { font-size: 10px; color: var(--text3); text-transform: uppercase; letter-spacing: 0.6px; margin-bottom: 4px; }
.bal-stat-val { font-size: 17px; font-weight: 600; letter-spacing: -0.4px; }
.bal-stat-val.inc { color: var(--green); }
.bal-stat-val.exp { color: var(--red); }

/* PERIOD SELECTOR */
.period-row { display: flex; gap: 6px; padding: 14px 16px 8px; overflow-x: auto; -webkit-overflow-scrolling: touch; }
.period-row::-webkit-scrollbar { display: none; }
.period-chip { padding: 7px 16px; border-radius: 20px; font-size: 13px; font-weight: 500; border: none; cursor: pointer; white-space: nowrap; transition: all 0.15s; background: var(--bg3); color: var(--text2); font-family: var(--font); }
.period-chip.active { background: var(--green); color: #021a0d; }

/* ACCOUNTS ROW */
.section-header { display: flex; align-items: center; justify-content: space-between; padding: 18px 18px 8px; }
.section-title { font-size: 18px; font-weight: 700; letter-spacing: -0.4px; }
.section-link { font-size: 13px; color: var(--blue); font-weight: 500; background: none; border: none; font-family: var(--font); cursor: pointer; }
.accounts-scroll { display: flex; gap: 10px; padding: 0 16px 4px; overflow-x: auto; -webkit-overflow-scrolling: touch; }
.accounts-scroll::-webkit-scrollbar { display: none; }
.acc-card { flex-shrink: 0; width: 140px; background: var(--bg2); border-radius: 18px; padding: 14px; border: 1px solid var(--border); }
.acc-card-dot { width: 10px; height: 10px; border-radius: 50%; margin-bottom: 10px; }
.acc-card-name { font-size: 12px; color: var(--text2); font-weight: 500; margin-bottom: 4px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.acc-card-bal { font-size: 17px; font-weight: 700; letter-spacing: -0.5px; }

/* TX LIST */
.tx-group { margin: 0 16px 2px; }
.tx-group-label { font-size: 12px; color: var(--text3); font-weight: 600; text-transform: uppercase; letter-spacing: 0.7px; padding: 10px 0 6px; }
.tx-item { display: flex; align-items: center; gap: 12px; padding: 12px 14px; background: var(--bg2); border-radius: 16px; margin-bottom: 6px; cursor: pointer; transition: transform 0.1s, background 0.1s; border: 1px solid var(--border); -webkit-user-select: none; }
.tx-item:active { transform: scale(0.98); background: var(--bg3); }
.tx-icon { width: 44px; height: 44px; border-radius: 14px; display: flex; align-items: center; justify-content: center; font-size: 20px; flex-shrink: 0; }
.tx-info { flex: 1; min-width: 0; }
.tx-contact { font-size: 15px; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.tx-cat { font-size: 12px; color: var(--text2); margin-top: 1px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.tx-right { text-align: right; flex-shrink: 0; }
.tx-amount { font-size: 16px; font-weight: 700; letter-spacing: -0.4px; }
.tx-amount.exp { color: var(--red); }
.tx-amount.inc { color: var(--green); }
.tx-amount.tra { color: var(--blue); }
.tx-date-small { font-size: 11px; color: var(--text3); margin-top: 2px; }

/* ── BOTTOM TAB BAR ── */
.tab-bar { position: fixed; bottom: 0; left: 0; right: 0; height: var(--tab-h); background: rgba(13,13,20,0.92); backdrop-filter: blur(20px) saturate(180%); -webkit-backdrop-filter: blur(20px) saturate(180%); border-top: 1px solid var(--border); display: flex; align-items: flex-start; justify-content: space-around; padding-top: 10px; padding-bottom: var(--safe-bottom); z-index: 50; }
.tab-item { display: flex; flex-direction: column; align-items: center; gap: 4px; cursor: pointer; padding: 0 16px; background: none; border: none; font-family: var(--font); transition: transform 0.1s; }
.tab-item:active { transform: scale(0.9); }
.tab-icon { width: 28px; height: 28px; border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 17px; transition: background 0.15s; }
.tab-item.active .tab-icon { background: rgba(48,215,136,0.15); }
.tab-label { font-size: 10px; font-weight: 500; color: var(--text3); }
.tab-item.active .tab-label { color: var(--green); }

/* ── ADD BUTTON FLOATING ── */
.fab { position: fixed; bottom: calc(var(--tab-h) + 12px); right: 20px; width: 56px; height: 56px; border-radius: 50%; background: var(--green); border: none; font-size: 26px; color: #021a0d; cursor: pointer; z-index: 49; display: flex; align-items: center; justify-content: center; box-shadow: 0 4px 24px rgba(48,215,136,0.35); transition: transform 0.15s; font-family: var(--font); font-weight: 300; line-height: 1; }
.fab:active { transform: scale(0.92); }

/* ── BOTTOM SHEET ── */
.sheet-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0); z-index: 80; pointer-events: none; transition: background 0.3s; }
.sheet-overlay.open { background: rgba(0,0,0,0.6); pointer-events: all; }
.sheet { position: fixed; bottom: 0; left: 0; right: 0; background: var(--bg2); border-radius: 24px 24px 0 0; z-index: 81; transform: translateY(100%); transition: transform 0.35s cubic-bezier(0.32,0.72,0,1); max-height: 92vh; display: flex; flex-direction: column; }
.sheet.open { transform: translateY(0); }
.sheet-handle { width: 36px; height: 4px; background: var(--bg5); border-radius: 2px; margin: 12px auto 0; flex-shrink: 0; }
.sheet-header { padding: 14px 20px 4px; display: flex; align-items: center; justify-content: space-between; flex-shrink: 0; }
.sheet-title { font-size: 18px; font-weight: 700; }
.sheet-close { background: var(--bg4); border: none; color: var(--text2); width: 30px; height: 30px; border-radius: 50%; font-size: 16px; cursor: pointer; display: flex; align-items: center; justify-content: center; }
.sheet-body { overflow-y: auto; -webkit-overflow-scrolling: touch; padding: 8px 20px; padding-bottom: calc(var(--safe-bottom) + 16px); flex: 1; }
.sheet-body::-webkit-scrollbar { display: none; }

/* FORM ELEMENTS */
.type-seg { display: flex; background: var(--bg3); border-radius: 14px; padding: 3px; gap: 2px; margin-bottom: 18px; }
.seg-btn { flex: 1; padding: 9px 4px; border-radius: 11px; border: none; font-family: var(--font); font-size: 13px; font-weight: 600; cursor: pointer; background: none; color: var(--text3); transition: all 0.15s; }
.seg-btn.exp.on { background: rgba(255,107,107,0.2); color: var(--red); }
.seg-btn.inc.on { background: rgba(48,215,136,0.2); color: var(--green); }
.seg-btn.tra.on { background: rgba(91,156,246,0.18); color: var(--blue); }

.amount-big { text-align: center; margin: 4px 0 20px; }
.amount-big input { font-family: var(--font); font-size: 48px; font-weight: 700; letter-spacing: -2px; background: none; border: none; color: var(--text); width: 100%; text-align: center; outline: none; -webkit-appearance: none; }
.amount-big input::placeholder { color: var(--bg5); }

.form-field { background: var(--bg3); border-radius: 14px; margin-bottom: 8px; overflow: hidden; }
.form-field-row { display: flex; align-items: center; padding: 14px 16px; border-bottom: 1px solid var(--border); gap: 12px; }
.form-field-row:last-child { border-bottom: none; }
.field-icon { font-size: 18px; width: 24px; text-align: center; flex-shrink: 0; }
.field-label { font-size: 14px; color: var(--text2); width: 80px; flex-shrink: 0; }
.field-input { flex: 1; background: none; border: none; color: var(--text); font-family: var(--font); font-size: 15px; font-weight: 500; outline: none; text-align: right; -webkit-appearance: none; }
.field-input::placeholder { color: var(--text3); }
.field-input option { background: var(--bg3); }
.field-select { flex: 1; background: none; border: none; color: var(--text); font-family: var(--font); font-size: 15px; font-weight: 500; outline: none; text-align: right; direction: rtl; -webkit-appearance: none; cursor: pointer; }
.field-select option { direction: ltr; background: #1c1c26; }
.field-chevron { color: var(--text3); font-size: 12px; margin-left: 4px; }

.save-btn { width: 100%; padding: 16px; background: var(--green); border: none; border-radius: 16px; font-family: var(--font); font-size: 17px; font-weight: 700; color: #021a0d; cursor: pointer; margin-top: 8px; letter-spacing: -0.2px; transition: opacity 0.15s; }
.save-btn:active { opacity: 0.85; }

/* ── TRANSACTIONS SCREEN ── */
.search-bar { margin: 8px 16px 4px; display: flex; align-items: center; gap: 10px; background: var(--bg3); border-radius: 14px; padding: 10px 14px; }
.search-bar input { flex: 1; background: none; border: none; color: var(--text); font-family: var(--font); font-size: 15px; outline: none; }
.search-bar input::placeholder { color: var(--text3); }
.search-icon { font-size: 16px; }

/* ── STATS SCREEN ── */
.stats-card { margin: 0 16px 10px; background: var(--bg2); border-radius: 20px; padding: 18px; border: 1px solid var(--border); }
.stats-row { display: flex; gap: 8px; }
.stats-half { flex: 1; background: var(--bg3); border-radius: 14px; padding: 14px; }
.stats-half-label { font-size: 11px; color: var(--text3); text-transform: uppercase; letter-spacing: 0.6px; margin-bottom: 6px; }
.stats-half-val { font-size: 22px; font-weight: 700; letter-spacing: -0.8px; }
.cat-bar-item { display: flex; align-items: center; gap: 10px; margin-bottom: 14px; }
.cat-bar-icon { font-size: 18px; width: 30px; text-align: center; }
.cat-bar-info { flex: 1; min-width: 0; }
.cat-bar-name { font-size: 13px; font-weight: 500; margin-bottom: 4px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.cat-bar-bg { height: 4px; background: var(--bg4); border-radius: 2px; overflow: hidden; }
.cat-bar-fill { height: 100%; border-radius: 2px; background: var(--red); transition: width 0.5s; }
.cat-bar-amt { font-size: 13px; font-weight: 600; color: var(--text); white-space: nowrap; }

/* ── SETTINGS SCREEN ── */
.settings-group { margin: 0 16px 10px; background: var(--bg2); border-radius: 20px; overflow: hidden; border: 1px solid var(--border); }
.settings-row { display: flex; align-items: center; gap: 12px; padding: 14px 16px; border-bottom: 1px solid var(--border); cursor: pointer; transition: background 0.1s; }
.settings-row:last-child { border-bottom: none; }
.settings-row:active { background: var(--bg3); }
.settings-icon { width: 32px; height: 32px; border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 16px; flex-shrink: 0; }
.settings-label { flex: 1; font-size: 15px; }
.settings-arrow { color: var(--text3); font-size: 12px; }

/* ── AUTOCOMPLETE DROPDOWN ── */
.ac-drop { position: absolute; left: 0; right: 0; background: var(--bg4); border-radius: 12px; z-index: 200; max-height: 200px; overflow-y: auto; box-shadow: 0 8px 32px rgba(0,0,0,0.5); }
.ac-drop::-webkit-scrollbar { display: none; }
.ac-opt { padding: 12px 16px; font-size: 14px; cursor: pointer; border-bottom: 1px solid var(--border); color: var(--text2); }
.ac-opt:last-child { border-bottom: none; }
.ac-opt:active { background: var(--bg5); }

/* MANAGE LIST MODAL */
.manage-sheet-list { display: flex; flex-direction: column; gap: 6px; margin-bottom: 14px; }
.manage-row { display: flex; align-items: center; gap: 10px; padding: 12px 14px; background: var(--bg3); border-radius: 12px; }
.manage-row-name { flex: 1; font-size: 14px; }
.manage-row-del { background: none; border: none; color: var(--text3); font-size: 18px; padding: 0 4px; cursor: pointer; }
.manage-add { display: flex; gap: 8px; margin-top: 8px; }
.manage-add input { flex: 1; background: var(--bg3); border: 1px solid var(--border2); border-radius: 12px; padding: 12px 14px; color: var(--text); font-family: var(--font); font-size: 14px; outline: none; }
.manage-add-btn { background: var(--green); border: none; border-radius: 12px; padding: 12px 18px; color: #021a0d; font-family: var(--font); font-size: 14px; font-weight: 700; cursor: pointer; white-space: nowrap; }

/* toast */
.toast { position: fixed; top: calc(var(--safe-top) + 10px); left: 50%; transform: translateX(-50%) translateY(-80px); background: var(--bg4); color: var(--text); padding: 10px 20px; border-radius: 20px; font-size: 14px; font-weight: 500; z-index: 200; transition: transform 0.3s; white-space: nowrap; border: 1px solid var(--border2); }
.toast.show { transform: translateX(-50%) translateY(0); }

/* ── SWIPE DELETE ── */
.tx-swipe-wrap { position: relative; overflow: hidden; border-radius: 16px; margin-bottom: 6px; }
.tx-delete-bg { position: absolute; right: 0; top: 0; bottom: 0; width: 80px; background: var(--red2); display: flex; align-items: center; justify-content: center; border-radius: 0 16px 16px 0; }
.tx-delete-bg span { font-size: 20px; }
.tx-item { border-radius: 16px; margin-bottom: 0; transition: transform 0.2s, background 0.1s; }

/* EMPTY */
.empty-wrap { text-align: center; padding: 60px 30px; color: var(--text3); }
.empty-wrap .e-icon { font-size: 48px; margin-bottom: 12px; }
.empty-wrap p { font-size: 14px; line-height: 1.5; }
</style>
</head>
<body>

<!-- ════════════════ SCREEN: HOME ════════════════ -->
<div class="screen active" id="s-home">
  <div class="status-space"></div>
  <div class="nav-bar">
    <div class="nav-title large" id="home-greeting">Finansije</div>
  </div>
  <div class="scroll-content" id="home-scroll">
    <!-- balance card -->
    <div class="balance-card" id="balance-card">
      <div class="bal-label">Neto bilans</div>
      <div class="bal-amount pos" id="main-balance">0 din</div>
      <div class="bal-sub" id="main-period-label">poslednjih 30 dana</div>
      <div class="bal-row">
        <div class="bal-stat">
          <div class="bal-stat-label">Prihodi</div>
          <div class="bal-stat-val inc" id="sum-inc">0 din</div>
        </div>
        <div class="bal-stat">
          <div class="bal-stat-label">Troškovi</div>
          <div class="bal-stat-val exp" id="sum-exp">0 din</div>
        </div>
      </div>
    </div>
    <!-- period -->
    <div class="period-row" id="home-period">
      <button class="period-chip" onclick="setPeriod(7)">7 dana</button>
      <button class="period-chip active" onclick="setPeriod(30)">30 dana</button>
      <button class="period-chip" onclick="setPeriod(90)">3 meseca</button>
      <button class="period-chip" onclick="setPeriod(365)">Godina</button>
      <button class="period-chip" onclick="setPeriod(0)">Sve</button>
    </div>
    <!-- accounts -->
    <div class="section-header">
      <div class="section-title">Računi</div>
      <button class="section-link" onclick="openSheet('acc-sheet')">Upravljaj</button>
    </div>
    <div class="accounts-scroll" id="accounts-scroll"></div>
    <!-- recent tx -->
    <div class="section-header">
      <div class="section-title">Poslednje</div>
      <button class="section-link" onclick="goTab('tx')">Sve</button>
    </div>
    <div id="home-tx-list"></div>
    <div style="height:8px"></div>
  </div>
</div>

<!-- ════════════════ SCREEN: TRANSACTIONS ════════════════ -->
<div class="screen" id="s-tx">
  <div class="status-space"></div>
  <div class="nav-bar"><div class="nav-title large">Transakcije</div></div>
  <div class="search-bar">
    <span class="search-icon">🔍</span>
    <input type="text" placeholder="Pretraži..." id="tx-search" oninput="renderTxScreen()">
  </div>
  <div class="period-row" id="tx-period">
    <button class="period-chip" onclick="setTxPeriod(7)">7 dana</button>
    <button class="period-chip active" onclick="setTxPeriod(30)">30 dana</button>
    <button class="period-chip" onclick="setTxPeriod(90)">3 meseca</button>
    <button class="period-chip" onclick="setTxPeriod(365)">Godina</button>
    <button class="period-chip" onclick="setTxPeriod(0)">Sve</button>
  </div>
  <div class="scroll-content" id="tx-list-wrap"></div>
</div>

<!-- ════════════════ SCREEN: STATS ════════════════ -->
<div class="screen" id="s-stats">
  <div class="status-space"></div>
  <div class="nav-bar"><div class="nav-title large">Analitika</div></div>
  <div class="period-row" id="stats-period">
    <button class="period-chip" onclick="setStatsPeriod(7)">7 dana</button>
    <button class="period-chip active" onclick="setStatsPeriod(30)">30 dana</button>
    <button class="period-chip" onclick="setStatsPeriod(90)">3 meseca</button>
    <button class="period-chip" onclick="setStatsPeriod(365)">Godina</button>
    <button class="period-chip" onclick="setStatsPeriod(0)">Sve</button>
  </div>
  <div class="scroll-content" id="stats-content"></div>
</div>

<!-- ════════════════ SCREEN: SETTINGS ════════════════ -->
<div class="screen" id="s-settings">
  <div class="status-space"></div>
  <div class="nav-bar"><div class="nav-title large">Podešavanja</div></div>
  <div class="scroll-content">
    <div class="settings-group">
      <div class="settings-row" onclick="openSheet('cat-sheet')">
        <div class="settings-icon" style="background:rgba(255,107,107,0.15)">🏷️</div>
        <span class="settings-label">Kategorije</span>
        <span class="settings-arrow">›</span>
      </div>
      <div class="settings-row" onclick="openSheet('contact-sheet')">
        <div class="settings-icon" style="background:rgba(91,156,246,0.15)">👤</div>
        <span class="settings-label">Kontakti / Radnje</span>
        <span class="settings-arrow">›</span>
      </div>
      <div class="settings-row" onclick="openSheet('acc-sheet')">
        <div class="settings-icon" style="background:rgba(48,215,136,0.15)">🏦</div>
        <span class="settings-label">Računi</span>
        <span class="settings-arrow">›</span>
      </div>
    </div>
    <div class="settings-group">
      <div class="settings-row" onclick="exportData()">
        <div class="settings-icon" style="background:rgba(251,190,69,0.15)">💾</div>
        <span class="settings-label">Export podataka (JSON)</span>
        <span class="settings-arrow">›</span>
      </div>
      <div class="settings-row" onclick="document.getElementById('import-file').click()">
        <div class="settings-icon" style="background:rgba(155,127,240,0.15)">📂</div>
        <span class="settings-label">Import podataka (JSON)</span>
        <span class="settings-arrow">›</span>
      </div>
      <input type="file" id="import-file" accept=".json" style="display:none" onchange="importData(event)">
    </div>
    <div style="padding:20px 18px;color:var(--text3);font-size:12px;text-align:center;line-height:1.7">
      Podaci se čuvaju lokalno u Safari browseru.<br>Za backup koristi Export/Import.
    </div>
  </div>
</div>

<!-- ════════════════ TAB BAR ════════════════ -->
<div class="tab-bar">
  <button class="tab-item active" id="tab-home" onclick="goTab('home')">
    <div class="tab-icon">🏠</div>
    <div class="tab-label">Početna</div>
  </button>
  <button class="tab-item" id="tab-tx" onclick="goTab('tx')">
    <div class="tab-icon">📋</div>
    <div class="tab-label">Transakcije</div>
  </button>
  <button class="tab-item" id="tab-stats" onclick="goTab('stats')">
    <div class="tab-icon">📊</div>
    <div class="tab-label">Analitika</div>
  </button>
  <button class="tab-item" id="tab-settings" onclick="goTab('settings')">
    <div class="tab-icon">⚙️</div>
    <div class="tab-label">Podešavanja</div>
  </button>
</div>

<!-- FAB -->
<button class="fab" onclick="openAddSheet()">+</button>

<!-- ════════════════ ADD SHEET ════════════════ -->
<div class="sheet-overlay" id="add-overlay" onclick="closeSheet('add-sheet','add-overlay')"></div>
<div class="sheet" id="add-sheet">
  <div class="sheet-handle"></div>
  <div class="sheet-header">
    <div class="sheet-title" id="add-sheet-title">Nova transakcija</div>
    <button class="sheet-close" onclick="closeSheet('add-sheet','add-overlay')">✕</button>
  </div>
  <div class="sheet-body">
    <div class="type-seg">
      <button class="seg-btn exp on" id="sb-exp" onclick="setFormType('expense')">📉 Trošak</button>
      <button class="seg-btn inc" id="sb-inc" onclick="setFormType('income')">📈 Prihod</button>
      <button class="seg-btn tra" id="sb-tra" onclick="setFormType('transfer')">🔄 Transfer</button>
    </div>
    <div class="amount-big">
      <input type="number" id="f-amount" placeholder="0" min="0" inputmode="decimal">
    </div>
    <div class="form-field">
      <div class="form-field-row">
        <span class="field-icon">📅</span>
        <span class="field-label">Datum</span>
        <input type="date" id="f-date" class="field-input">
      </div>
      <div class="form-field-row">
        <span class="field-icon">🏷️</span>
        <span class="field-label">Kategorija</span>
        <select id="f-cat" class="field-select"><option value="">—</option></select>
        <span class="field-chevron">›</span>
      </div>
      <div class="form-field-row">
        <span class="field-icon">🏦</span>
        <span class="field-label" id="acc-label">Račun</span>
        <select id="f-acc" class="field-select"></select>
        <span class="field-chevron">›</span>
      </div>
      <div class="form-field-row" id="acc2-row" style="display:none">
        <span class="field-icon">→</span>
        <span class="field-label">Ka računu</span>
        <select id="f-acc2" class="field-select"></select>
        <span class="field-chevron">›</span>
      </div>
      <div class="form-field-row">
        <span class="field-icon">⏳</span>
        <span class="field-label">Status</span>
        <select id="f-status" class="field-select">
          <option value="settled">Settled</option>
          <option value="pending">Pending</option>
        </select>
        <span class="field-chevron">›</span>
      </div>
    </div>
    <div class="form-field" style="position:relative">
      <div class="form-field-row">
        <span class="field-icon">👤</span>
        <span class="field-label">Kontakt</span>
        <input type="text" id="f-contact" class="field-input" placeholder="npr. Lidl..." autocomplete="off"
          oninput="acFilter()" onfocus="acFilter()" onblur="setTimeout(acHide, 180)">
      </div>
      <div class="ac-drop" id="ac-drop" style="display:none;left:16px;right:16px;bottom:auto;top:56px;"></div>
    </div>
    <div class="form-field">
      <div class="form-field-row">
        <span class="field-icon">📝</span>
        <span class="field-label">Opis</span>
        <input type="text" id="f-desc" class="field-input" placeholder="Napomena...">
      </div>
    </div>
    <button class="save-btn" onclick="saveTx()">Sačuvaj</button>
  </div>
</div>

<!-- ════════════════ CAT SHEET ════════════════ -->
<div class="sheet-overlay" id="cat-overlay" onclick="closeSheet('cat-sheet','cat-overlay')"></div>
<div class="sheet" id="cat-sheet">
  <div class="sheet-handle"></div>
  <div class="sheet-header"><div class="sheet-title">Kategorije</div><button class="sheet-close" onclick="closeSheet('cat-sheet','cat-overlay')">✕</button></div>
  <div class="sheet-body">
    <div class="manage-sheet-list" id="cat-manage-list"></div>
    <div class="manage-add">
      <input type="text" id="new-cat" placeholder="Nova kategorija...">
      <button class="manage-add-btn" onclick="addCat()">Dodaj</button>
    </div>
  </div>
</div>

<!-- ════════════════ CONTACT SHEET ════════════════ -->
<div class="sheet-overlay" id="contact-overlay" onclick="closeSheet('contact-sheet','contact-overlay')"></div>
<div class="sheet" id="contact-sheet">
  <div class="sheet-handle"></div>
  <div class="sheet-header"><div class="sheet-title">Kontakti</div><button class="sheet-close" onclick="closeSheet('contact-sheet','contact-overlay')">✕</button></div>
  <div class="sheet-body">
    <div class="manage-sheet-list" id="contact-manage-list"></div>
    <div class="manage-add">
      <input type="text" id="new-contact" placeholder="Novi kontakt...">
      <button class="manage-add-btn" onclick="addContactItem()">Dodaj</button>
    </div>
  </div>
</div>

<!-- ════════════════ ACCOUNTS SHEET ════════════════ -->
<div class="sheet-overlay" id="acc-overlay" onclick="closeSheet('acc-sheet','acc-overlay')"></div>
<div class="sheet" id="acc-sheet">
  <div class="sheet-handle"></div>
  <div class="sheet-header"><div class="sheet-title">Računi</div><button class="sheet-close" onclick="closeSheet('acc-sheet','acc-overlay')">✕</button></div>
  <div class="sheet-body">
    <div class="manage-sheet-list" id="acc-manage-list"></div>
    <div class="manage-add" style="flex-wrap:wrap;gap:8px;">
      <input type="text" id="new-acc-name" placeholder="Naziv računa..." style="flex:1;min-width:120px;">
      <input type="color" id="new-acc-color" value="#30d788" style="width:44px;height:44px;border:none;border-radius:10px;cursor:pointer;padding:0;background:none;">
      <button class="manage-add-btn" onclick="addAcc()">Dodaj</button>
    </div>
  </div>
</div>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<script>
// ── DATA ──────────────────────────────────────────────────────
const DEF_ACCOUNTS = [
  {id:'a1',name:'Mrdja Kartica',color:'#30d788'},
  {id:'a2',name:'ASM Digital',color:'#5b9cf6'},
  {id:'a3',name:'Kes',color:'#ffbe45'},
  {id:'a4',name:'Štednja',color:'#9b7ff0'},
  {id:'a5',name:'Zoja Pare',color:'#ff6b6b'},
];
const DEF_CATS = ['Plata 💰','Account Transfer 🔄','Namirnice 🛒','Struja ⚡','Voda 💧','Upravljanje Zgradom 🏢','JKP Smeće 🗑️','Telefon 📱','Going Out 🍕','Stvari za Stan 🪴','Zoja 👶','Everything Else 🛍️','Medicinski 🏥','Prevoz 🚗','Sport 🏃'];
const DEF_CONTACTS = ['Lidl','Maxi','IKEA','Yettel','DM','Benu','Madmazel','Jysk','Mercator','EPS','Infostan','JKP'];

let S = JSON.parse(localStorage.getItem('fin_iphone_v1') || 'null') || {
  accounts: DEF_ACCOUNTS,
  categories: DEF_CATS,
  contacts: DEF_CONTACTS,
  transactions: [],
  nid: 1
};
function save() { localStorage.setItem('fin_iphone_v1', JSON.stringify(S)); }

// ── STATE ─────────────────────────────────────────────────────
let activePeriod = 30, txPeriod = 30, statsPeriod = 30;
let currentTab = 'home';
let editingId = null;
let formType = 'expense';

// ── HELPERS ───────────────────────────────────────────────────
const fmt = n => Math.abs(Math.round(n)).toLocaleString('sr-RS') + ' din';
const today = () => new Date().toISOString().slice(0,10);
function periodCutoff(days) {
  if (!days) return null;
  const d = new Date(); d.setHours(0,0,0,0); d.setDate(d.getDate()-days); return d;
}
function getAcc(id) { return S.accounts.find(a=>a.id===id)||{name:id,color:'#888'}; }
function filterTx(days) {
  const cut = periodCutoff(days);
  return S.transactions.filter(tx => {
    if (!cut) return true;
    const d = new Date(tx.date); d.setHours(0,0,0,0);
    return d >= cut;
  }).sort((a,b) => b.date.localeCompare(a.date)||b.id-a.id);
}
function txIcon(tx) {
  const c = (tx.category||'').toLowerCase();
  if (c.includes('plata')) return '💰';
  if (c.includes('transfer')) return '🔄';
  if (c.includes('namirnic')) return '🛒';
  if (c.includes('struja')) return '⚡';
  if (c.includes('voda')) return '💧';
  if (c.includes('telefon')) return '📱';
  if (c.includes('going')) return '🍕';
  if (c.includes('stan')) return '🪴';
  if (c.includes('zoja')) return '👶';
  if (c.includes('medic')) return '🏥';
  if (c.includes('prevoz')) return '🚗';
  if (c.includes('sport')) return '🏃';
  if (tx.type==='income') return '📈';
  if (tx.type==='transfer') return '🔄';
  return '🛍️';
}
function iconBg(tx) {
  if (tx.type==='income') return 'rgba(48,215,136,0.15)';
  if (tx.type==='transfer') return 'rgba(91,156,246,0.15)';
  return 'rgba(255,107,107,0.12)';
}
function computeBalances() {
  const b = {}; S.accounts.forEach(a=>b[a.id]=0);
  S.transactions.forEach(tx => {
    if (tx.type==='income') b[tx.account]=(b[tx.account]||0)+tx.amount;
    else if (tx.type==='expense') b[tx.account]=(b[tx.account]||0)-tx.amount;
    else if (tx.type==='transfer') { b[tx.account]=(b[tx.account]||0)-tx.amount; if(tx.account2) b[tx.account2]=(b[tx.account2]||0)+tx.amount; }
  });
  return b;
}

// ── TOAST ─────────────────────────────────────────────────────
function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg; t.classList.add('show');
  setTimeout(()=>t.classList.remove('show'), 2000);
}

// ── TABS ──────────────────────────────────────────────────────
function goTab(tab) {
  const screens = {home:'s-home',tx:'s-tx',stats:'s-stats',settings:'s-settings'};
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active','behind'));
  document.querySelectorAll('.tab-item').forEach(t=>t.classList.remove('active'));
  if (currentTab !== tab) {
    document.getElementById(screens[currentTab])?.classList.add('behind');
  }
  document.getElementById(screens[tab])?.classList.add('active');
  document.getElementById('tab-'+tab)?.classList.add('active');
  currentTab = tab;
  if (tab==='tx') renderTxScreen();
  if (tab==='stats') renderStats();
  if (tab==='home') renderHome();
}

// ── PERIOD ────────────────────────────────────────────────────
function setPeriod(d) {
  activePeriod = d;
  document.querySelectorAll('#home-period .period-chip').forEach((b,i)=>{
    b.classList.toggle('active', [7,30,90,365,0][i]===d);
  });
  renderHome();
}
function setTxPeriod(d) {
  txPeriod = d;
  document.querySelectorAll('#tx-period .period-chip').forEach((b,i)=>{
    b.classList.toggle('active', [7,30,90,365,0][i]===d);
  });
  renderTxScreen();
}
function setStatsPeriod(d) {
  statsPeriod = d;
  document.querySelectorAll('#stats-period .period-chip').forEach((b,i)=>{
    b.classList.toggle('active', [7,30,90,365,0][i]===d);
  });
  renderStats();
}

// ── RENDER HOME ───────────────────────────────────────────────
function renderHome() {
  const txs = filterTx(activePeriod);
  const inc = txs.filter(t=>t.type==='income').reduce((s,t)=>s+t.amount,0);
  const exp = txs.filter(t=>t.type==='expense').reduce((s,t)=>s+t.amount,0);
  const net = inc - exp;
  const balEl = document.getElementById('main-balance');
  balEl.textContent = (net>=0?'+':'-') + fmt(net);
  balEl.className = 'bal-amount ' + (net>=0?'pos':'neg');
  document.getElementById('sum-inc').textContent = fmt(inc);
  document.getElementById('sum-exp').textContent = fmt(exp);
  const labels = {7:'poslednjih 7 dana',30:'poslednjih 30 dana',90:'poslednjih 90 dana',365:'ove godine',0:'sve vreme'};
  document.getElementById('main-period-label').textContent = labels[activePeriod]||'';

  // accounts
  const bals = computeBalances();
  let acHtml = '';
  S.accounts.forEach(a => {
    const b = bals[a.id]||0;
    acHtml += `<div class="acc-card">
      <div class="acc-card-dot" style="background:${a.color}"></div>
      <div class="acc-card-name">${a.name}</div>
      <div class="acc-card-bal" style="color:${b>=0?'var(--text)':'var(--red)'}">${fmt(b)}</div>
    </div>`;
  });
  document.getElementById('accounts-scroll').innerHTML = acHtml;

  // recent 8 tx
  const recent = txs.slice(0,8);
  document.getElementById('home-tx-list').innerHTML = recent.length ? recent.map(tx=>txItemHtml(tx)).join('') : '<div class="empty-wrap"><div class="e-icon">💸</div><p>Nema transakcija<br>za ovaj period</p></div>';
  // attach delete listeners
  attachSwipe();
}

// ── TX ITEM HTML ──────────────────────────────────────────────
function txItemHtml(tx) {
  const sign = tx.type==='expense'?'-':tx.type==='income'?'+':'↔';
  const cls = tx.type==='expense'?'exp':tx.type==='income'?'inc':'tra';
  const acc = getAcc(tx.account);
  const label = tx.contact || tx.desc || tx.category || '—';
  const sub = tx.category || (tx.account2 ? `${acc.name} → ${getAcc(tx.account2).name}` : acc.name);
  const d = new Date(tx.date);
  const dateStr = d.toLocaleDateString('sr-RS',{day:'numeric',month:'short'});
  return `<div class="tx-group">
    <div class="tx-item" data-id="${tx.id}" onclick="openEdit(${tx.id})">
      <div class="tx-icon" style="background:${iconBg(tx)}">${txIcon(tx)}</div>
      <div class="tx-info">
        <div class="tx-contact">${label}</div>
        <div class="tx-cat">${sub}</div>
      </div>
      <div class="tx-right">
        <div class="tx-amount ${cls}">${sign}${fmt(tx.amount)}</div>
        <div class="tx-date-small">${dateStr}</div>
      </div>
    </div>
  </div>`;
}

// ── RENDER TX SCREEN ──────────────────────────────────────────
function renderTxScreen() {
  const search = (document.getElementById('tx-search')?.value||'').toLowerCase();
  let txs = filterTx(txPeriod);
  if (search) txs = txs.filter(tx=>[tx.contact||'',tx.desc||'',tx.category||'',getAcc(tx.account).name].join(' ').toLowerCase().includes(search));
  const wrap = document.getElementById('tx-list-wrap');
  if (!txs.length) { wrap.innerHTML='<div class="empty-wrap"><div class="e-icon">🔍</div><p>Nema transakcija<br>za ovaj period</p></div>'; return; }
  // group by date
  const groups = {};
  txs.forEach(tx => { if(!groups[tx.date]) groups[tx.date]=[]; groups[tx.date].push(tx); });
  let html = '';
  Object.keys(groups).sort((a,b)=>b.localeCompare(a)).forEach(date => {
    const d = new Date(date);
    const label = d.toLocaleDateString('sr-RS',{weekday:'long',day:'numeric',month:'long'});
    html += `<div class="tx-group"><div class="tx-group-label">${label}</div></div>`;
    groups[date].forEach(tx => { html += txItemHtml(tx); });
  });
  wrap.innerHTML = html;
  attachSwipe();
}

// ── RENDER STATS ──────────────────────────────────────────────
function renderStats() {
  const txs = filterTx(statsPeriod);
  const inc = txs.filter(t=>t.type==='income').reduce((s,t)=>s+t.amount,0);
  const exp = txs.filter(t=>t.type==='expense').reduce((s,t)=>s+t.amount,0);
  const net = inc - exp;

  // expenses by category
  const catMap = {};
  txs.filter(t=>t.type==='expense').forEach(t => {
    const k = t.category||'Ostalo';
    catMap[k] = (catMap[k]||0) + t.amount;
  });
  const catArr = Object.entries(catMap).sort((a,b)=>b[1]-a[1]).slice(0,8);
  const maxCat = catArr.length ? catArr[0][1] : 1;

  // expenses by account
  const accMap = {};
  txs.filter(t=>t.type==='expense').forEach(t => {
    const k = getAcc(t.account).name;
    accMap[k] = (accMap[k]||0) + t.amount;
  });

  const bals = computeBalances();
  const totalBal = Object.values(bals).reduce((s,v)=>s+v,0);

  let html = `
    <div class="stats-card">
      <div style="font-size:13px;color:var(--text3);margin-bottom:12px;font-weight:600;text-transform:uppercase;letter-spacing:0.7px;">Pregled perioda</div>
      <div class="stats-row" style="margin-bottom:8px;">
        <div class="stats-half">
          <div class="stats-half-label">Prihodi</div>
          <div class="stats-half-val" style="color:var(--green)">${fmt(inc)}</div>
        </div>
        <div class="stats-half">
          <div class="stats-half-label">Troškovi</div>
          <div class="stats-half-val" style="color:var(--red)">${fmt(exp)}</div>
        </div>
      </div>
      <div class="stats-half" style="background:var(--bg3);border-radius:14px;padding:14px">
        <div class="stats-half-label">Neto</div>
        <div class="stats-half-val" style="color:${net>=0?'var(--green)':'var(--red)'}">${net>=0?'+':''}${fmt(net)}</div>
      </div>
    </div>`;

  if (catArr.length) {
    html += `<div class="stats-card">
      <div style="font-size:13px;color:var(--text3);margin-bottom:14px;font-weight:600;text-transform:uppercase;letter-spacing:0.7px;">Troškovi po kategoriji</div>`;
    catArr.forEach(([cat, amt]) => {
      const pct = (amt/maxCat*100).toFixed(0);
      html += `<div class="cat-bar-item">
        <div class="cat-bar-icon">${txIcon({category:cat})}</div>
        <div class="cat-bar-info">
          <div class="cat-bar-name">${cat}</div>
          <div class="cat-bar-bg"><div class="cat-bar-fill" style="width:${pct}%"></div></div>
        </div>
        <div class="cat-bar-amt">${fmt(amt)}</div>
      </div>`;
    });
    html += `</div>`;
  }

  // balances
  html += `<div class="stats-card">
    <div style="font-size:13px;color:var(--text3);margin-bottom:12px;font-weight:600;text-transform:uppercase;letter-spacing:0.7px;">Stanje po računima</div>`;
  S.accounts.forEach(a => {
    const b = bals[a.id]||0;
    html += `<div style="display:flex;align-items:center;gap:10px;padding:8px 0;border-bottom:1px solid var(--border);">
      <div style="width:10px;height:10px;border-radius:50%;background:${a.color};flex-shrink:0"></div>
      <span style="flex:1;font-size:14px;">${a.name}</span>
      <span style="font-size:15px;font-weight:700;color:${b>=0?'var(--text)':'var(--red)'};">${fmt(b)}</span>
    </div>`;
  });
  html += `<div style="display:flex;align-items:center;padding:10px 0 0;">
    <span style="flex:1;font-size:14px;font-weight:600;">Ukupno</span>
    <span style="font-size:16px;font-weight:700;color:${totalBal>=0?'var(--green)':'var(--red)'};">${fmt(totalBal)}</span>
  </div></div>`;

  html += '<div style="height:16px"></div>';
  document.getElementById('stats-content').innerHTML = html;
}

// ── ADD / EDIT SHEET ──────────────────────────────────────────
function populateFormSelects() {
  const catSel = document.getElementById('f-cat');
  catSel.innerHTML = '<option value="">— Kategorija —</option>' + S.categories.map(c=>`<option value="${c}">${c}</option>`).join('');
  const accOpts = S.accounts.map(a=>`<option value="${a.id}">${a.name}</option>`).join('');
  document.getElementById('f-acc').innerHTML = accOpts;
  document.getElementById('f-acc2').innerHTML = accOpts;
}
function setFormType(t) {
  formType = t;
  ['exp','inc','tra'].forEach(x => document.getElementById('sb-'+x).classList.remove('on'));
  const map = {expense:'exp',income:'inc',transfer:'tra'};
  document.getElementById('sb-'+map[t])?.classList.add('on');
  document.getElementById('acc2-row').style.display = t==='transfer'?'flex':'none';
  document.getElementById('acc-label').textContent = t==='transfer'?'Od računa':'Račun';
}
function openAddSheet() {
  editingId = null;
  formType = 'expense';
  document.getElementById('add-sheet-title').textContent = 'Nova transakcija';
  document.getElementById('f-amount').value = '';
  document.getElementById('f-date').value = today();
  document.getElementById('f-contact').value = '';
  document.getElementById('f-desc').value = '';
  document.getElementById('f-status').value = 'settled';
  populateFormSelects();
  setFormType('expense');
  openSheet('add-sheet','add-overlay');
  setTimeout(()=>document.getElementById('f-amount').focus(), 400);
}
function openEdit(id) {
  const tx = S.transactions.find(t=>t.id===id); if(!tx) return;
  editingId = id;
  formType = tx.type;
  document.getElementById('add-sheet-title').textContent = 'Izmeni';
  populateFormSelects();
  setFormType(tx.type);
  document.getElementById('f-amount').value = tx.amount;
  document.getElementById('f-date').value = tx.date;
  document.getElementById('f-cat').value = tx.category||'';
  document.getElementById('f-acc').value = tx.account;
  if (tx.account2) document.getElementById('f-acc2').value = tx.account2;
  document.getElementById('f-contact').value = tx.contact||'';
  document.getElementById('f-desc').value = tx.desc||'';
  document.getElementById('f-status').value = tx.status||'settled';
  openSheet('add-sheet','add-overlay');
}
function saveTx() {
  const amount = parseFloat(document.getElementById('f-amount').value);
  const date = document.getElementById('f-date').value;
  if (!amount || amount<=0 || !date) { showToast('Unesite iznos i datum'); return; }
  const contact = document.getElementById('f-contact').value.trim();
  if (contact && !S.contacts.includes(contact)) S.contacts.push(contact);
  const tx = {
    id: editingId || S.nid++,
    type: formType,
    amount,
    date,
    category: document.getElementById('f-cat').value,
    account: document.getElementById('f-acc').value,
    account2: formType==='transfer'?document.getElementById('f-acc2').value:null,
    contact,
    desc: document.getElementById('f-desc').value.trim(),
    status: document.getElementById('f-status').value
  };
  if (editingId) {
    const i = S.transactions.findIndex(t=>t.id===editingId);
    S.transactions[i] = tx;
  } else {
    S.transactions.push(tx);
  }
  save();
  closeSheet('add-sheet','add-overlay');
  renderHome();
  if (currentTab==='tx') renderTxScreen();
  if (currentTab==='stats') renderStats();
  showToast(editingId ? 'Izmenjeno ✓' : 'Sačuvano ✓');
}

// ── SWIPE TO DELETE ───────────────────────────────────────────
function attachSwipe() {
  document.querySelectorAll('.tx-item[data-id]').forEach(el => {
    let startX, startY, dx;
    el.addEventListener('touchstart', e => {
      startX = e.touches[0].clientX; startY = e.touches[0].clientY; dx=0;
    }, {passive:true});
    el.addEventListener('touchmove', e => {
      dx = e.touches[0].clientX - startX;
      const dy = Math.abs(e.touches[0].clientY - startY);
      if (Math.abs(dx) > dy && dx < 0) {
        el.style.transform = `translateX(${Math.max(dx,-80)}px)`;
      }
    }, {passive:true});
    el.addEventListener('touchend', () => {
      if (dx < -60) {
        el.style.transform = 'translateX(-80px)';
        setTimeout(() => {
          const id = parseInt(el.dataset.id);
          S.transactions = S.transactions.filter(t=>t.id!==id);
          save(); renderHome();
          if (currentTab==='tx') renderTxScreen();
          if (currentTab==='stats') renderStats();
          showToast('Obrisano');
        }, 300);
      } else {
        el.style.transform = '';
      }
    });
  });
}

// ── AUTOCOMPLETE ──────────────────────────────────────────────
function acFilter() {
  const val = document.getElementById('f-contact').value.toLowerCase();
  const items = val ? S.contacts.filter(x=>x.toLowerCase().includes(val)) : S.contacts;
  const drop = document.getElementById('ac-drop');
  if (!items.length) { drop.style.display='none'; return; }
  drop.innerHTML = items.slice(0,8).map(x=>`<div class="ac-opt" onmousedown="acPick('${x.replace(/'/g,"\\'")}')">${x}</div>`).join('');
  drop.style.display = 'block';
}
function acHide() { document.getElementById('ac-drop').style.display='none'; }
function acPick(v) { document.getElementById('f-contact').value=v; acHide(); }

// ── SHEET OPEN/CLOSE ──────────────────────────────────────────
function openSheet(sheetId, overlayId) {
  const overlay = overlayId ? document.getElementById(overlayId) : null;
  if (overlay) overlay.classList.add('open');
  document.getElementById(sheetId).classList.add('open');
}
function closeSheet(sheetId, overlayId) {
  document.getElementById(sheetId).classList.remove('open');
  const overlay = overlayId ? document.getElementById(overlayId) : null;
  if (overlay) overlay.classList.remove('open');
}

// ── MANAGE CATEGORIES ─────────────────────────────────────────
function openSheet_cat() {
  renderCatManage();
  openSheet('cat-sheet','cat-overlay');
}
function renderCatManage() {
  document.getElementById('cat-manage-list').innerHTML = S.categories.map((c,i)=>`
    <div class="manage-row">
      <span class="manage-row-name">${c}</span>
      <button class="manage-row-del" onclick="delCat(${i})">🗑️</button>
    </div>`).join('');
}
function addCat() {
  const v = document.getElementById('new-cat').value.trim(); if(!v) return;
  S.categories.push(v); save(); renderCatManage(); document.getElementById('new-cat').value='';
}
function delCat(i) { S.categories.splice(i,1); save(); renderCatManage(); }

function renderContactManage() {
  document.getElementById('contact-manage-list').innerHTML = S.contacts.map((c,i)=>`
    <div class="manage-row">
      <span class="manage-row-name">${c}</span>
      <button class="manage-row-del" onclick="delContact(${i})">🗑️</button>
    </div>`).join('');
}
function addContactItem() {
  const v = document.getElementById('new-contact').value.trim(); if(!v) return;
  S.contacts.push(v); save(); renderContactManage(); document.getElementById('new-contact').value='';
}
function delContact(i) { S.contacts.splice(i,1); save(); renderContactManage(); }

function renderAccManage() {
  const bals = computeBalances();
  document.getElementById('acc-manage-list').innerHTML = S.accounts.map((a,i)=>`
    <div class="manage-row">
      <div style="width:12px;height:12px;border-radius:50%;background:${a.color};flex-shrink:0"></div>
      <span class="manage-row-name">${a.name} <span style="color:var(--text3);font-size:12px">${fmt(bals[a.id]||0)}</span></span>
      <button class="manage-row-del" onclick="delAcc('${a.id}')">🗑️</button>
    </div>`).join('');
}
function addAcc() {
  const name = document.getElementById('new-acc-name').value.trim(); if(!name) return;
  const color = document.getElementById('new-acc-color').value;
  S.accounts.push({id:'a'+Date.now(),name,color});
  save(); renderAccManage(); renderHome(); document.getElementById('new-acc-name').value='';
}
function delAcc(id) {
  if(S.accounts.length<=1) { showToast('Mora biti bar 1 račun'); return; }
  S.accounts=S.accounts.filter(a=>a.id!==id); save(); renderAccManage(); renderHome();
}

// Hook settings links to sheets with render
const origOpenSheet = openSheet;
function openSheet(sheetId, overlayId) {
  if(sheetId==='cat-sheet') renderCatManage();
  if(sheetId==='contact-sheet') renderContactManage();
  if(sheetId==='acc-sheet') renderAccManage();
  origOpenSheet(sheetId, overlayId);
}

// ── EXPORT / IMPORT ───────────────────────────────────────────
function exportData() {
  const blob = new Blob([JSON.stringify(S,null,2)],{type:'application/json'});
  const a = document.createElement('a'); a.href = URL.createObjectURL(blob);
  a.download = `finansije_${today()}.json`; a.click();
}
function importData(e) {
  const f = e.target.files[0]; if(!f) return;
  const r = new FileReader();
  r.onload = ev => { try { S=JSON.parse(ev.target.result); save(); renderHome(); showToast('Importovano ✓'); } catch { showToast('Greška pri importu'); } };
  r.readAsText(f); e.target.value='';
}

// ── GREETING ──────────────────────────────────────────────────
function setGreeting() {
  const h = new Date().getHours();
  const g = h<12?'Dobro jutro ☀️':h<18?'Dobar dan 👋':'Dobro veče 🌙';
  document.getElementById('home-greeting').textContent = g;
}

// ── KEYBOARD PREVENTION ───────────────────────────────────────
document.addEventListener('touchmove', e => {
  if (e.target.closest('.scroll-content,.sheet-body,.accounts-scroll,.period-row')) return;
  e.preventDefault();
}, {passive:false});

// ── INIT ──────────────────────────────────────────────────────
setGreeting();
renderHome();
</script>
</body>
</html>
