<!DOCTYPE html>
<html lang="sr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Finansijski Tracker</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #0f0f11;
  --bg2: #161618;
  --bg3: #1e1e22;
  --bg4: #26262c;
  --border: rgba(255,255,255,0.07);
  --border2: rgba(255,255,255,0.12);
  --text: #f0f0ef;
  --text2: #9a9a98;
  --text3: #5a5a58;
  --green: #3ecf8e;
  --green-bg: rgba(62,207,142,0.1);
  --red: #f87171;
  --red-bg: rgba(248,113,113,0.1);
  --amber: #fbbf24;
  --amber-bg: rgba(251,191,36,0.1);
  --blue: #60a5fa;
  --blue-bg: rgba(96,165,250,0.1);
  --purple: #a78bfa;
  --purple-bg: rgba(167,139,250,0.1);
  --accent: #3ecf8e;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: 'DM Sans', sans-serif; background: var(--bg); color: var(--text); min-height: 100vh; font-size: 14px; }

/* LAYOUT */
.shell { display: grid; grid-template-columns: 240px 1fr; min-height: 100vh; }
.sidebar { background: var(--bg2); border-right: 1px solid var(--border); display: flex; flex-direction: column; padding: 0; position: sticky; top: 0; height: 100vh; overflow-y: auto; }
.main { display: flex; flex-direction: column; overflow: hidden; }

/* SIDEBAR */
.logo { padding: 28px 24px 20px; border-bottom: 1px solid var(--border); }
.logo-title { font-family: 'DM Serif Display', serif; font-size: 20px; color: var(--text); letter-spacing: -0.3px; }
.logo-sub { font-size: 11px; color: var(--text3); margin-top: 2px; letter-spacing: 0.5px; text-transform: uppercase; }

.accounts-section { padding: 20px 16px 0; }
.section-label { font-size: 10px; text-transform: uppercase; letter-spacing: 1px; color: var(--text3); padding: 0 8px; margin-bottom: 8px; }
.account-item { display: flex; align-items: center; gap: 10px; padding: 9px 10px; border-radius: 8px; cursor: pointer; transition: background 0.15s; margin-bottom: 2px; }
.account-item:hover, .account-item.active { background: var(--bg3); }
.account-dot { width: 10px; height: 10px; border-radius: 50%; flex-shrink: 0; }
.account-name { font-size: 13px; color: var(--text2); flex: 1; }
.account-item.active .account-name { color: var(--text); }
.account-bal { font-size: 12px; font-weight: 500; }

.nav-section { padding: 20px 16px; flex: 1; }
.nav-item { display: flex; align-items: center; gap: 10px; padding: 9px 10px; border-radius: 8px; cursor: pointer; transition: background 0.15s; margin-bottom: 2px; color: var(--text2); font-size: 13px; }
.nav-item:hover { background: var(--bg3); color: var(--text); }
.nav-item.active { background: var(--green-bg); color: var(--green); }
.nav-icon { font-size: 15px; width: 18px; text-align: center; }

.add-btn { margin: 0 16px 20px; padding: 11px; background: var(--green); color: #0f1a14; border: none; border-radius: 10px; font-family: 'DM Sans', sans-serif; font-size: 13px; font-weight: 600; cursor: pointer; transition: opacity 0.15s; letter-spacing: 0.2px; }
.add-btn:hover { opacity: 0.88; }

/* TOPBAR */
.topbar { padding: 20px 28px; border-bottom: 1px solid var(--border); display: flex; align-items: center; justify-content: space-between; gap: 16px; flex-wrap: wrap; }
.topbar-title { font-family: 'DM Serif Display', serif; font-size: 22px; }
.topbar-right { display: flex; gap: 10px; align-items: center; }
.filter-group { display: flex; gap: 4px; background: var(--bg3); border-radius: 8px; padding: 3px; }
.filter-btn { padding: 5px 12px; border-radius: 6px; font-size: 12px; border: none; background: none; color: var(--text2); cursor: pointer; font-family: 'DM Sans', sans-serif; transition: all 0.15s; }
.filter-btn.active { background: var(--bg4); color: var(--text); }
.search-wrap { position: relative; }
.search-wrap input { background: var(--bg3); border: 1px solid var(--border); border-radius: 8px; padding: 7px 12px 7px 32px; color: var(--text); font-family: 'DM Sans', sans-serif; font-size: 13px; width: 180px; outline: none; }
.search-wrap input:focus { border-color: var(--border2); }
.search-icon { position: absolute; left: 10px; top: 50%; transform: translateY(-50%); color: var(--text3); font-size: 13px; pointer-events: none; }

/* SUMMARY CARDS */
.summary-row { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; padding: 20px 28px; }
.scard { background: var(--bg2); border: 1px solid var(--border); border-radius: 12px; padding: 16px 18px; }
.scard-label { font-size: 11px; color: var(--text3); text-transform: uppercase; letter-spacing: 0.8px; margin-bottom: 8px; }
.scard-value { font-size: 22px; font-family: 'DM Serif Display', serif; letter-spacing: -0.5px; }
.scard-value.income { color: var(--green); }
.scard-value.expense { color: var(--red); }
.scard-value.neutral { color: var(--text); }
.scard-sub { font-size: 11px; color: var(--text3); margin-top: 4px; }

/* TRANSACTIONS TABLE */
.table-wrap { flex: 1; padding: 0 28px 28px; overflow-x: auto; }
.tx-table { width: 100%; border-collapse: collapse; }
.tx-table thead th { text-align: left; font-size: 10px; text-transform: uppercase; letter-spacing: 0.8px; color: var(--text3); font-weight: 500; padding: 10px 12px; border-bottom: 1px solid var(--border); white-space: nowrap; }
.tx-row { border-bottom: 1px solid var(--border); transition: background 0.1s; cursor: pointer; }
.tx-row:hover { background: rgba(255,255,255,0.02); }
.tx-row td { padding: 11px 12px; vertical-align: middle; }
.date-cell { font-size: 12px; color: var(--text2); white-space: nowrap; min-width: 82px; }
.cat-pill { display: inline-flex; align-items: center; gap: 5px; padding: 3px 9px; border-radius: 20px; font-size: 11px; font-weight: 500; white-space: nowrap; }
.amount-cell { font-size: 13px; font-weight: 600; text-align: right; white-space: nowrap; }
.amount-cell.exp { color: var(--red); }
.amount-cell.inc { color: var(--green); }
.account-cell { font-size: 12px; color: var(--text2); white-space: nowrap; }
.desc-cell { font-size: 12px; color: var(--text2); max-width: 200px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.contact-cell { font-size: 12px; color: var(--text2); }
.status-dot { width: 7px; height: 7px; border-radius: 50%; display: inline-block; }
.status-dot.settled { background: var(--green); }
.status-dot.pending { background: var(--amber); }
.del-x { background: none; border: none; color: var(--text3); cursor: pointer; font-size: 14px; padding: 2px 6px; border-radius: 4px; opacity: 0; transition: opacity 0.15s; }
.tx-row:hover .del-x { opacity: 1; }
.del-x:hover { color: var(--red); }

/* MODAL */
.modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.7); display: flex; align-items: center; justify-content: center; z-index: 100; backdrop-filter: blur(4px); opacity: 0; pointer-events: none; transition: opacity 0.2s; }
.modal-overlay.open { opacity: 1; pointer-events: all; }
.modal { background: var(--bg2); border: 1px solid var(--border2); border-radius: 16px; padding: 28px; width: 520px; max-width: 95vw; max-height: 90vh; overflow-y: auto; transform: translateY(8px); transition: transform 0.2s; }
.modal-overlay.open .modal { transform: translateY(0); }
.modal-title { font-family: 'DM Serif Display', serif; font-size: 20px; margin-bottom: 22px; }
.form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-bottom: 14px; }
.form-row.full { grid-template-columns: 1fr; }
.form-group { display: flex; flex-direction: column; gap: 6px; }
.form-group label { font-size: 11px; color: var(--text3); text-transform: uppercase; letter-spacing: 0.7px; }
.form-group input, .form-group select, .form-group textarea {
  background: var(--bg3); border: 1px solid var(--border); border-radius: 8px;
  color: var(--text); font-family: 'DM Sans', sans-serif; font-size: 13px;
  padding: 9px 12px; outline: none; transition: border-color 0.15s; width: 100%;
}
.form-group input:focus, .form-group select:focus, .form-group textarea:focus { border-color: var(--border2); }
.form-group select option { background: var(--bg3); }
.type-toggle { display: flex; gap: 4px; background: var(--bg3); border-radius: 8px; padding: 3px; }
.type-btn { flex: 1; padding: 7px; border-radius: 6px; border: none; font-family: 'DM Sans', sans-serif; font-size: 12px; font-weight: 500; cursor: pointer; background: none; transition: all 0.15s; color: var(--text2); }
.type-btn.exp.active { background: var(--red-bg); color: var(--red); }
.type-btn.inc.active { background: var(--green-bg); color: var(--green); }
.type-btn.tra.active { background: var(--blue-bg); color: var(--blue); }
.modal-footer { display: flex; justify-content: flex-end; gap: 10px; margin-top: 22px; padding-top: 18px; border-top: 1px solid var(--border); }
.btn-cancel { background: var(--bg3); border: 1px solid var(--border); border-radius: 8px; padding: 9px 18px; color: var(--text2); font-family: 'DM Sans', sans-serif; font-size: 13px; cursor: pointer; }
.btn-cancel:hover { color: var(--text); }
.btn-save { background: var(--green); border: none; border-radius: 8px; padding: 9px 20px; color: #0a1a10; font-family: 'DM Sans', sans-serif; font-size: 13px; font-weight: 600; cursor: pointer; transition: opacity 0.15s; }
.btn-save:hover { opacity: 0.85; }

/* AUTOCOMPLETE */
.ac-wrap { position: relative; }
.ac-list { position: absolute; top: 100%; left: 0; right: 0; background: var(--bg3); border: 1px solid var(--border2); border-radius: 8px; z-index: 200; max-height: 160px; overflow-y: auto; display: none; margin-top: 3px; }
.ac-list.open { display: block; }
.ac-item { padding: 8px 12px; font-size: 12px; cursor: pointer; color: var(--text2); transition: background 0.1s; }
.ac-item:hover { background: var(--bg4); color: var(--text); }

/* CATEGORY COLORS */
.cat-plata { background: rgba(62,207,142,0.15); color: #3ecf8e; }
.cat-transfer { background: rgba(96,165,250,0.15); color: #60a5fa; }
.cat-namirnice { background: rgba(251,191,36,0.15); color: #fbbf24; }
.cat-struja { background: rgba(167,139,250,0.15); color: #a78bfa; }
.cat-voda { background: rgba(96,165,250,0.12); color: #7dd3fc; }
.cat-stan { background: rgba(248,113,113,0.15); color: #f87171; }
.cat-telefon { background: rgba(167,139,250,0.15); color: #c4b5fd; }
.cat-zoja { background: rgba(251,191,36,0.12); color: #fde68a; }
.cat-izlasci { background: rgba(248,113,113,0.12); color: #fca5a5; }
.cat-ostalo { background: rgba(100,100,100,0.2); color: #9ca3af; }
.cat-default { background: rgba(100,100,100,0.15); color: #9ca3af; }

/* MANAGE MODAL */
.manage-list { display: flex; flex-direction: column; gap: 6px; margin-bottom: 14px; max-height: 220px; overflow-y: auto; }
.manage-item { display: flex; align-items: center; gap: 8px; padding: 8px 10px; background: var(--bg3); border-radius: 8px; }
.manage-item-name { flex: 1; font-size: 13px; }
.manage-del { background: none; border: none; color: var(--text3); cursor: pointer; font-size: 13px; padding: 2px 6px; }
.manage-del:hover { color: var(--red); }
.manage-add-row { display: flex; gap: 8px; }
.manage-add-row input { flex: 1; }

/* EMPTY */
.empty-state { text-align: center; padding: 60px 20px; color: var(--text3); }
.empty-state .big { font-size: 36px; margin-bottom: 12px; }
.empty-state p { font-size: 13px; }

/* SCROLLBAR */
::-webkit-scrollbar { width: 5px; height: 5px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: var(--bg4); border-radius: 3px; }
</style>
</head>
<body>

<div class="shell">
  <!-- SIDEBAR -->
  <aside class="sidebar">
    <div class="logo">
      <div class="logo-title">Finansije</div>
      <div class="logo-sub">Personal Tracker</div>
    </div>
    <div class="accounts-section">
      <div class="section-label">Računi</div>
      <div id="accounts-nav"></div>
      <div class="account-item" style="margin-top:4px;" onclick="openManageAccounts()">
        <div class="account-dot" style="background:var(--text3)"></div>
        <span class="account-name" style="font-size:11px;color:var(--text3)">+ Upravljaj računima</span>
      </div>
    </div>
    <div class="nav-section">
      <div class="section-label">Prikaz</div>
      <div class="nav-item active" id="nav-all" onclick="setView('all')"><span class="nav-icon">📋</span> Sve transakcije</div>
      <div class="nav-item" id="nav-income" onclick="setView('income')"><span class="nav-icon">📈</span> Prihodi</div>
      <div class="nav-item" id="nav-expense" onclick="setView('expense')"><span class="nav-icon">📉</span> Troškovi</div>
      <div class="nav-item" id="nav-transfer" onclick="setView('transfer')"><span class="nav-icon">🔄</span> Transferi</div>
      <div class="nav-item" style="margin-top:12px;" onclick="openManageCategories()"><span class="nav-icon">🏷️</span> Kategorije</div>
      <div class="nav-item" onclick="openManageContacts()"><span class="nav-icon">👤</span> Kontakti</div>
      <div class="nav-item" onclick="exportData()"><span class="nav-icon">💾</span> Export JSON</div>
      <div class="nav-item" onclick="document.getElementById('import-file').click()"><span class="nav-icon">📂</span> Import JSON</div>
      <input type="file" id="import-file" accept=".json" style="display:none" onchange="importData(event)">
    </div>
    <button class="add-btn" onclick="openAddModal()">+ Nova transakcija</button>
  </aside>

  <!-- MAIN -->
  <main class="main">
    <div class="topbar">
      <div class="topbar-title" id="view-title">Sve transakcije</div>
      <div class="topbar-right">
        <div class="filter-group" id="period-filter">
          <button class="filter-btn" onclick="setPeriod('7')">7d</button>
          <button class="filter-btn active" onclick="setPeriod('30')">30d</button>
          <button class="filter-btn" onclick="setPeriod('90')">90d</button>
          <button class="filter-btn" onclick="setPeriod('365')">1g</button>
          <button class="filter-btn" onclick="setPeriod('all')">Sve</button>
        </div>
        <div class="search-wrap">
          <span class="search-icon">🔍</span>
          <input type="text" placeholder="Pretraži..." id="search-input" oninput="render()">
        </div>
      </div>
    </div>

    <div class="summary-row" id="summary-row"></div>

    <div class="table-wrap">
      <table class="tx-table">
        <thead>
          <tr>
            <th>Datum</th>
            <th>Kategorija</th>
            <th>Kontakt / Opis</th>
            <th>Račun</th>
            <th style="text-align:right">Iznos</th>
            <th>Status</th>
            <th></th>
          </tr>
        </thead>
        <tbody id="tx-body"></tbody>
      </table>
      <div id="empty-state" class="empty-state" style="display:none">
        <div class="big">💸</div>
        <p>Nema transakcija za izabrani period.</p>
      </div>
    </div>
  </main>
</div>

<!-- ADD TRANSACTION MODAL -->
<div class="modal-overlay" id="add-modal">
  <div class="modal">
    <div class="modal-title" id="modal-title">Nova transakcija</div>
    <div class="form-row full">
      <div class="form-group">
        <label>Tip</label>
        <div class="type-toggle">
          <button class="type-btn exp active" id="t-exp" onclick="setType('expense')">📉 Trošak</button>
          <button class="type-btn inc" id="t-inc" onclick="setType('income')">📈 Prihod</button>
          <button class="type-btn tra" id="t-tra" onclick="setType('transfer')">🔄 Transfer</button>
        </div>
      </div>
    </div>
    <div class="form-row">
      <div class="form-group">
        <label>Iznos (din)</label>
        <input type="number" id="f-amount" placeholder="0" min="0" step="1">
      </div>
      <div class="form-group">
        <label>Datum</label>
        <input type="date" id="f-date">
      </div>
    </div>
    <div class="form-row">
      <div class="form-group">
        <label>Kategorija</label>
        <select id="f-category"></select>
      </div>
      <div class="form-group">
        <label>Status</label>
        <select id="f-status">
          <option value="settled">✅ Settled</option>
          <option value="pending">⏳ Pending</option>
        </select>
      </div>
    </div>
    <div class="form-row" id="account-row">
      <div class="form-group">
        <label id="account-label">Račun</label>
        <select id="f-account"></select>
      </div>
      <div class="form-group" id="account2-group" style="display:none">
        <label>Račun (odredište)</label>
        <select id="f-account2"></select>
      </div>
    </div>
    <div class="form-row full">
      <div class="form-group">
        <label>Kontakt / Radnja</label>
        <div class="ac-wrap">
          <input type="text" id="f-contact" placeholder="npr. Lidl, Yettel..." autocomplete="off" oninput="acFilter('contact')" onfocus="acOpen('contact')" onblur="setTimeout(()=>acClose('contact'),150)">
          <div class="ac-list" id="ac-contact"></div>
        </div>
      </div>
    </div>
    <div class="form-row full">
      <div class="form-group">
        <label>Opis (opciono)</label>
        <input type="text" id="f-desc" placeholder="Napomena...">
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn-cancel" onclick="closeModal('add-modal')">Otkaži</button>
      <button class="btn-save" onclick="saveTransaction()">Sačuvaj</button>
    </div>
  </div>
</div>

<!-- MANAGE CATEGORIES -->
<div class="modal-overlay" id="cat-modal">
  <div class="modal" style="width:400px">
    <div class="modal-title">Kategorije</div>
    <div class="manage-list" id="cat-list"></div>
    <div class="manage-add-row">
      <input type="text" id="new-cat-input" placeholder="Nova kategorija..." class="form-group input" style="background:var(--bg3);border:1px solid var(--border);border-radius:8px;color:var(--text);padding:9px 12px;font-family:'DM Sans',sans-serif;font-size:13px;outline:none;">
      <button class="btn-save" onclick="addCategory()">Dodaj</button>
    </div>
    <div class="modal-footer">
      <button class="btn-cancel" onclick="closeModal('cat-modal')">Zatvori</button>
    </div>
  </div>
</div>

<!-- MANAGE CONTACTS -->
<div class="modal-overlay" id="contact-modal">
  <div class="modal" style="width:400px">
    <div class="modal-title">Kontakti / Radnje</div>
    <div class="manage-list" id="contact-list"></div>
    <div class="manage-add-row">
      <input type="text" id="new-contact-input" placeholder="Novi kontakt..." style="background:var(--bg3);border:1px solid var(--border);border-radius:8px;color:var(--text);padding:9px 12px;font-family:'DM Sans',sans-serif;font-size:13px;outline:none;flex:1;">
      <button class="btn-save" onclick="addContact()">Dodaj</button>
    </div>
    <div class="modal-footer">
      <button class="btn-cancel" onclick="closeModal('contact-modal')">Zatvori</button>
    </div>
  </div>
</div>

<!-- MANAGE ACCOUNTS -->
<div class="modal-overlay" id="acc-modal">
  <div class="modal" style="width:420px">
    <div class="modal-title">Računi</div>
    <div class="manage-list" id="acc-list"></div>
    <div class="manage-add-row" style="gap:8px;flex-wrap:wrap;">
      <input type="text" id="new-acc-name" placeholder="Naziv računa..." style="background:var(--bg3);border:1px solid var(--border);border-radius:8px;color:var(--text);padding:9px 12px;font-family:'DM Sans',sans-serif;font-size:13px;outline:none;flex:1;min-width:120px;">
      <input type="color" id="new-acc-color" value="#3ecf8e" style="width:38px;height:38px;border:none;border-radius:6px;cursor:pointer;background:none;padding:0;">
      <button class="btn-save" onclick="addAccount()">Dodaj</button>
    </div>
    <div class="modal-footer">
      <button class="btn-cancel" onclick="closeModal('acc-modal')">Zatvori</button>
    </div>
  </div>
</div>

<script>
// ── DEFAULT DATA ──────────────────────────────────────────────
const DEFAULT_ACCOUNTS = [
  {id:'a1', name:'Mrdja Kartica', color:'#3ecf8e', balance:0},
  {id:'a2', name:'ASM Digital Kartica', color:'#60a5fa', balance:0},
  {id:'a3', name:'Kes', color:'#fbbf24', balance:0},
  {id:'a4', name:'Štednja', color:'#a78bfa', balance:0},
  {id:'a5', name:'Zoja Pare', color:'#f87171', balance:0},
];
const DEFAULT_CATEGORIES = [
  'Plata 💰','Account Transfer 🔄','Namirnice 🛒','Struja ⚡','Voda 💧',
  'Upravljanje Zgradom 🏢','JKP Smeće 🗑️','Telefon 📱','Going Out 🍕',
  'Stvari za Stan 🪴','Zoja 👶','Everything Else 🛍️','Medicinski 🏥','Prevoz 🚗','Sport 🏃'
];
const DEFAULT_CONTACTS = [
  'Lidl','Maxi','IKEA','Yettel','DM','Benu','Madmazel','Jysk','Mercator',
  'Vip','Telenor','EPS','Infostan','JKP','Ada Mall'
];

// ── STATE ─────────────────────────────────────────────────────
let S = JSON.parse(localStorage.getItem('fin_tracker_v2') || 'null') || {
  accounts: DEFAULT_ACCOUNTS,
  categories: DEFAULT_CATEGORIES,
  contacts: DEFAULT_CONTACTS,
  transactions: [],
  nextId: 1
};
function save() { localStorage.setItem('fin_tracker_v2', JSON.stringify(S)); }

// ── CURRENT FILTERS ───────────────────────────────────────────
let currentView = 'all';
let currentPeriod = '30';
let currentAccount = 'all';
let editingId = null;
let formType = 'expense';

// ── HELPERS ───────────────────────────────────────────────────
function fmt(n) {
  const abs = Math.abs(Math.round(n));
  return abs.toLocaleString('sr-RS') + ' din';
}
function today() {
  return new Date().toISOString().slice(0,10);
}
function parseDateMidnight(s) {
  const d = new Date(s); d.setHours(0,0,0,0); return d;
}
function periodStart() {
  if (currentPeriod === 'all') return null;
  const d = new Date(); d.setHours(0,0,0,0);
  d.setDate(d.getDate() - parseInt(currentPeriod));
  return d;
}
function catClass(cat) {
  if (!cat) return 'cat-default';
  const l = cat.toLowerCase();
  if (l.includes('plata')) return 'cat-plata';
  if (l.includes('transfer')) return 'cat-transfer';
  if (l.includes('namirnic')) return 'cat-namirnice';
  if (l.includes('struja')) return 'cat-struja';
  if (l.includes('voda')) return 'cat-voda';
  if (l.includes('stan')) return 'cat-stan';
  if (l.includes('telefon')) return 'cat-telefon';
  if (l.includes('zoja')) return 'cat-zoja';
  if (l.includes('going') || l.includes('izlasci')) return 'cat-izlasci';
  if (l.includes('everything') || l.includes('ostalo')) return 'cat-ostalo';
  return 'cat-default';
}
function getAccount(id) { return S.accounts.find(a=>a.id===id) || {name:id,color:'#888'}; }

// ── RENDER SIDEBAR ACCOUNTS ───────────────────────────────────
function renderAccountsNav() {
  const el = document.getElementById('accounts-nav');
  const balances = computeBalances();
  let html = `<div class="account-item ${currentAccount==='all'?'active':''}" onclick="setAccount('all')">
    <div class="account-dot" style="background:var(--text2)"></div>
    <span class="account-name">Svi računi</span>
    <span class="account-bal" style="color:var(--text2)">${fmt(Object.values(balances).reduce((s,v)=>s+v,0))}</span>
  </div>`;
  S.accounts.forEach(a => {
    const bal = balances[a.id]||0;
    html += `<div class="account-item ${currentAccount===a.id?'active':''}" onclick="setAccount('${a.id}')">
      <div class="account-dot" style="background:${a.color}"></div>
      <span class="account-name">${a.name}</span>
      <span class="account-bal" style="color:${bal>=0?'var(--green)':'var(--red)'}">${fmt(bal)}</span>
    </div>`;
  });
  el.innerHTML = html;
}

function computeBalances() {
  const b = {};
  S.accounts.forEach(a => b[a.id] = 0);
  S.transactions.forEach(tx => {
    if (tx.type === 'income') b[tx.account] = (b[tx.account]||0) + tx.amount;
    else if (tx.type === 'expense') b[tx.account] = (b[tx.account]||0) - tx.amount;
    else if (tx.type === 'transfer') {
      b[tx.account] = (b[tx.account]||0) - tx.amount;
      if (tx.account2) b[tx.account2] = (b[tx.account2]||0) + tx.amount;
    }
  });
  return b;
}

// ── FILTER TRANSACTIONS ───────────────────────────────────────
function filteredTx() {
  const ps = periodStart();
  const search = document.getElementById('search-input')?.value.toLowerCase() || '';
  return S.transactions.filter(tx => {
    if (currentView !== 'all' && tx.type !== currentView) return false;
    if (currentAccount !== 'all' && tx.account !== currentAccount && tx.account2 !== currentAccount) return false;
    if (ps) { const d = parseDateMidnight(tx.date); if (d < ps) return false; }
    if (search) {
      const hay = [tx.contact||'', tx.desc||'', tx.category||'', getAccount(tx.account).name, tx.date].join(' ').toLowerCase();
      if (!hay.includes(search)) return false;
    }
    return true;
  }).sort((a,b) => b.date.localeCompare(a.date) || b.id - a.id);
}

// ── RENDER SUMMARY ────────────────────────────────────────────
function renderSummary() {
  const txs = filteredTx();
  const income = txs.filter(t=>t.type==='income').reduce((s,t)=>s+t.amount,0);
  const expense = txs.filter(t=>t.type==='expense').reduce((s,t)=>s+t.amount,0);
  const net = income - expense;
  const count = txs.length;
  document.getElementById('summary-row').innerHTML = `
    <div class="scard"><div class="scard-label">Prihodi</div><div class="scard-value income">${fmt(income)}</div><div class="scard-sub">${txs.filter(t=>t.type==='income').length} trans.</div></div>
    <div class="scard"><div class="scard-label">Troškovi</div><div class="scard-value expense">${fmt(expense)}</div><div class="scard-sub">${txs.filter(t=>t.type==='expense').length} trans.</div></div>
    <div class="scard"><div class="scard-label">Neto</div><div class="scard-value ${net>=0?'income':'expense'}">${net>=0?'+':''}${fmt(net)}</div><div class="scard-sub">razlika</div></div>
    <div class="scard"><div class="scard-label">Transakcija</div><div class="scard-value neutral">${count}</div><div class="scard-sub">ukupno u periodu</div></div>
  `;
}

// ── RENDER TABLE ──────────────────────────────────────────────
function renderTable() {
  const txs = filteredTx();
  const tbody = document.getElementById('tx-body');
  const empty = document.getElementById('empty-state');
  if (txs.length === 0) { tbody.innerHTML=''; empty.style.display='block'; return; }
  empty.style.display = 'none';
  const d = new Date();
  tbody.innerHTML = txs.map(tx => {
    const acc = getAccount(tx.account);
    const isExpense = tx.type==='expense';
    const isIncome = tx.type==='income';
    const isTransfer = tx.type==='transfer';
    const amountStr = isExpense ? `-${fmt(tx.amount)}` : isIncome ? `+${fmt(tx.amount)}` : `↔ ${fmt(tx.amount)}`;
    const amtClass = isExpense ? 'exp' : isIncome ? 'inc' : '';
    const accLabel = isTransfer && tx.account2 ? `${acc.name} → ${getAccount(tx.account2).name}` : acc.name;
    const dateStr = new Date(tx.date).toLocaleDateString('sr-RS',{day:'2-digit',month:'2-digit',year:'2-digit'});
    return `<tr class="tx-row" ondblclick="openEdit(${tx.id})">
      <td class="date-cell">${dateStr}</td>
      <td><span class="cat-pill ${catClass(tx.category)}">${tx.category||'—'}</span></td>
      <td><div class="contact-cell" style="font-weight:500;color:var(--text)">${tx.contact||''}</div><div class="desc-cell">${tx.desc||''}</div></td>
      <td><span style="display:inline-flex;align-items:center;gap:5px;font-size:12px;color:var(--text2)"><span style="width:7px;height:7px;border-radius:50%;background:${acc.color};display:inline-block;flex-shrink:0"></span>${accLabel}</span></td>
      <td class="amount-cell ${amtClass}">${amountStr}</td>
      <td><span class="status-dot ${tx.status||'settled'}"></span></td>
      <td><button class="del-x" onclick="deleteTx(${tx.id},event)">✕</button></td>
    </tr>`;
  }).join('');
}

function render() {
  renderAccountsNav();
  renderSummary();
  renderTable();
}

// ── VIEW / PERIOD / ACCOUNT SETTERS ──────────────────────────
function setView(v) {
  currentView = v;
  document.querySelectorAll('.nav-item[id^=nav-]').forEach(el=>el.classList.remove('active'));
  document.getElementById('nav-'+v)?.classList.add('active');
  const titles = {all:'Sve transakcije',income:'Prihodi',expense:'Troškovi',transfer:'Transferi'};
  document.getElementById('view-title').textContent = titles[v]||'Transakcije';
  render();
}
function setPeriod(p) {
  currentPeriod = p;
  document.querySelectorAll('#period-filter .filter-btn').forEach((b,i)=>{
    b.classList.toggle('active', ['7','30','90','365','all'][i]===p);
  });
  render();
}
function setAccount(id) { currentAccount = id; render(); }

// ── ADD / EDIT MODAL ──────────────────────────────────────────
function populateSelects() {
  const catSel = document.getElementById('f-category');
  catSel.innerHTML = S.categories.map(c=>`<option value="${c}">${c}</option>`).join('');
  const accSel = document.getElementById('f-account');
  const acc2Sel = document.getElementById('f-account2');
  const opts = S.accounts.map(a=>`<option value="${a.id}">${a.name}</option>`).join('');
  accSel.innerHTML = opts; acc2Sel.innerHTML = opts;
}

function setType(t) {
  formType = t;
  ['exp','inc','tra'].forEach(x => document.getElementById('t-'+x).classList.remove('active'));
  document.getElementById('t-'+t.slice(0,3)).classList.add('active');
  document.getElementById('account2-group').style.display = t==='transfer'?'flex':'none';
  document.getElementById('account-label').textContent = t==='transfer'?'Račun (izvor)':'Račun';
}

function openAddModal() {
  editingId = null;
  formType = 'expense';
  document.getElementById('modal-title').textContent = 'Nova transakcija';
  document.getElementById('f-amount').value = '';
  document.getElementById('f-date').value = today();
  document.getElementById('f-contact').value = '';
  document.getElementById('f-desc').value = '';
  document.getElementById('f-status').value = 'settled';
  populateSelects();
  setType('expense');
  document.getElementById('add-modal').classList.add('open');
}

function openEdit(id) {
  const tx = S.transactions.find(t=>t.id===id);
  if (!tx) return;
  editingId = id;
  formType = tx.type;
  document.getElementById('modal-title').textContent = 'Izmeni transakciju';
  populateSelects();
  setType(tx.type);
  document.getElementById('f-amount').value = tx.amount;
  document.getElementById('f-date').value = tx.date;
  document.getElementById('f-category').value = tx.category||'';
  document.getElementById('f-account').value = tx.account;
  if (tx.account2) document.getElementById('f-account2').value = tx.account2;
  document.getElementById('f-contact').value = tx.contact||'';
  document.getElementById('f-desc').value = tx.desc||'';
  document.getElementById('f-status').value = tx.status||'settled';
  document.getElementById('add-modal').classList.add('open');
}

function saveTransaction() {
  const amount = parseFloat(document.getElementById('f-amount').value);
  const date = document.getElementById('f-date').value;
  if (!amount || amount<=0 || !date) { document.getElementById('f-amount').focus(); return; }
  const contact = document.getElementById('f-contact').value.trim();
  // auto-add contact if new
  if (contact && !S.contacts.includes(contact)) S.contacts.push(contact);
  const tx = {
    id: editingId || S.nextId++,
    type: formType,
    amount,
    date,
    category: document.getElementById('f-category').value,
    account: document.getElementById('f-account').value,
    account2: formType==='transfer' ? document.getElementById('f-account2').value : null,
    contact,
    desc: document.getElementById('f-desc').value.trim(),
    status: document.getElementById('f-status').value
  };
  if (editingId) {
    const idx = S.transactions.findIndex(t=>t.id===editingId);
    S.transactions[idx] = tx;
  } else {
    S.transactions.push(tx);
  }
  save();
  closeModal('add-modal');
  render();
}

function deleteTx(id, e) {
  e.stopPropagation();
  S.transactions = S.transactions.filter(t=>t.id!==id);
  save(); render();
}

// ── AUTOCOMPLETE ──────────────────────────────────────────────
function acFilter(type) {
  const val = document.getElementById(`f-${type}`).value.toLowerCase();
  const items = S.contacts;
  const filtered = val ? items.filter(x=>x.toLowerCase().includes(val)) : items;
  renderAcList(type, filtered);
}
function acOpen(type) {
  renderAcList(type, S.contacts);
}
function acClose(type) {
  document.getElementById(`ac-${type}`).classList.remove('open');
}
function renderAcList(type, items) {
  const el = document.getElementById(`ac-${type}`);
  if (!items.length) { el.classList.remove('open'); return; }
  el.innerHTML = items.slice(0,12).map(x=>`<div class="ac-item" onmousedown="acSelect('${type}','${x.replace(/'/g,"\\'")}')">${x}</div>`).join('');
  el.classList.add('open');
}
function acSelect(type, val) {
  document.getElementById(`f-${type}`).value = val;
  document.getElementById(`ac-${type}`).classList.remove('open');
}

// ── MANAGE CATEGORIES ─────────────────────────────────────────
function openManageCategories() {
  renderCatList();
  document.getElementById('cat-modal').classList.add('open');
}
function renderCatList() {
  document.getElementById('cat-list').innerHTML = S.categories.map((c,i)=>`
    <div class="manage-item">
      <span class="cat-pill ${catClass(c)}">${c}</span>
      <span class="manage-item-name"></span>
      <button class="manage-del" onclick="deleteCat(${i})">✕</button>
    </div>`).join('');
}
function addCategory() {
  const v = document.getElementById('new-cat-input').value.trim();
  if (!v) return;
  S.categories.push(v); save(); renderCatList();
  document.getElementById('new-cat-input').value = '';
}
function deleteCat(i) { S.categories.splice(i,1); save(); renderCatList(); }

// ── MANAGE CONTACTS ───────────────────────────────────────────
function openManageContacts() {
  renderContactList();
  document.getElementById('contact-modal').classList.add('open');
}
function renderContactList() {
  document.getElementById('contact-list').innerHTML = S.contacts.map((c,i)=>`
    <div class="manage-item">
      <span class="manage-item-name">${c}</span>
      <button class="manage-del" onclick="deleteContact(${i})">✕</button>
    </div>`).join('');
}
function addContact() {
  const v = document.getElementById('new-contact-input').value.trim();
  if (!v) return;
  S.contacts.push(v); save(); renderContactList();
  document.getElementById('new-contact-input').value = '';
}
function deleteContact(i) { S.contacts.splice(i,1); save(); renderContactList(); }

// ── MANAGE ACCOUNTS ───────────────────────────────────────────
function openManageAccounts() {
  renderAccList();
  document.getElementById('acc-modal').classList.add('open');
}
function renderAccList() {
  const balances = computeBalances();
  document.getElementById('acc-list').innerHTML = S.accounts.map((a,i)=>`
    <div class="manage-item">
      <div class="account-dot" style="background:${a.color}"></div>
      <span class="manage-item-name">${a.name} <span style="color:var(--text3);font-size:11px">(${fmt(balances[a.id]||0)})</span></span>
      <button class="manage-del" onclick="deleteAccount('${a.id}')">✕</button>
    </div>`).join('');
}
function addAccount() {
  const name = document.getElementById('new-acc-name').value.trim();
  const color = document.getElementById('new-acc-color').value;
  if (!name) return;
  S.accounts.push({id:'a'+Date.now(), name, color, balance:0});
  save(); renderAccList(); render();
  document.getElementById('new-acc-name').value='';
}
function deleteAccount(id) {
  if (S.accounts.length <= 1) return;
  S.accounts = S.accounts.filter(a=>a.id!==id);
  if (currentAccount===id) currentAccount='all';
  save(); renderAccList(); render();
}

// ── MODAL CLOSE ───────────────────────────────────────────────
function closeModal(id) {
  document.getElementById(id).classList.remove('open');
}
document.querySelectorAll('.modal-overlay').forEach(el => {
  el.addEventListener('click', e => { if(e.target===el) el.classList.remove('open'); });
});

// ── EXPORT / IMPORT ───────────────────────────────────────────
function exportData() {
  const blob = new Blob([JSON.stringify(S, null, 2)], {type:'application/json'});
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = `finansije_${today()}.json`;
  a.click();
}
function importData(e) {
  const f = e.target.files[0]; if(!f) return;
  const r = new FileReader();
  r.onload = ev => {
    try { S = JSON.parse(ev.target.result); save(); render(); } catch(err) { alert('Neispravan JSON fajl.'); }
  };
  r.readAsText(f);
  e.target.value='';
}

// ── KEYBOARD ──────────────────────────────────────────────────
document.addEventListener('keydown', e => {
  if (e.key==='Escape') document.querySelectorAll('.modal-overlay.open').forEach(m=>m.classList.remove('open'));
  if ((e.metaKey||e.ctrlKey) && e.key==='n') { e.preventDefault(); openAddModal(); }
});

// ── INIT ──────────────────────────────────────────────────────
render();
</script>
</body>
</html>
