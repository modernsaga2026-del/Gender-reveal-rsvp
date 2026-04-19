<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no"/>
<meta name="apple-mobile-web-app-capable" content="yes"/>
<meta name="apple-mobile-web-app-status-bar-style" content="default"/>
<meta name="apple-mobile-web-app-title" content="Gender Reveal"/>
<title>Gender Reveal RSVP</title>
<style>
  *{box-sizing:border-box;-webkit-tap-highlight-color:transparent;margin:0;padding:0}
  body{font-family:Georgia,serif;background:linear-gradient(135deg,#fce4ec 0%,#e8eaf6 50%,#e3f2fd 100%);min-height:100vh;padding-bottom:60px}
  button{cursor:pointer;font-family:inherit}
  input,select,textarea{font-family:inherit}

/* Header */
.header{background:linear-gradient(135deg,#ec407a,#ab47bc,#5c6bc0);padding:22px 16px 18px;text-align:center;box-shadow:0 4px 24px rgba(171,71,188,.25)}
.header h1{color:#fff;font-size:22px;font-weight:800;text-shadow:0 2px 8px rgba(0,0,0,.2);margin:4px 0 2px}
.header p{color:rgba(255,255,255,.8);font-size:10px;letter-spacing:2px;text-transform:uppercase}
.save-badge{display:inline-flex;align-items:center;gap:5px;background:rgba(255,255,255,.15);border-radius:20px;padding:3px 12px;font-size:11px;color:#fff;margin-top:8px}

/* Wrap */
.wrap{max-width:500px;margin:0 auto;padding:0 12px}

/* Stat cards */
.stats-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:14px}
.stat-card{border-radius:14px;padding:12px;box-shadow:0 2px 8px rgba(0,0,0,.05)}
.stat-label{font-size:9px;font-weight:800;letter-spacing:1.5px;text-transform:uppercase}
.stat-num{font-size:28px;font-weight:900;line-height:1.1;margin-top:2px}
.stat-sub{font-size:10px;color:#888;margin-top:1px}
.stat-icon{width:34px;height:34px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:15px;font-weight:900}

/* Call progress */
.call-box{background:#fff;border-radius:14px;border:1.5px solid #b2dfdb;padding:12px 14px;margin-top:10px;box-shadow:0 2px 8px rgba(0,0,0,.04)}
.call-title{font-weight:800;color:#00796b;font-size:13px}
.call-counts{font-size:11px;display:flex;gap:10px;flex-wrap:wrap;margin-top:2px}
.progress-bar{height:10px;background:#e0f2f1;border-radius:99px;overflow:hidden;margin-top:8px}
.progress-inner{height:100%;display:flex;border-radius:99px;overflow:hidden;transition:width .5s}
.progress-label{margin-top:4px;font-size:10px;color:#aaa;text-align:right}

/* Import */
.import-btn{width:100%;padding:11px;border-radius:12px;border:none;font-size:14px;font-weight:700;color:#fff;margin-top:10px;background:linear-gradient(135deg,#ec407a,#ab47bc);box-shadow:0 3px 12px rgba(171,71,188,.25)}
.import-panel{background:#fff;border-radius:14px;border:1.5px solid #e0b4f0;padding:14px;margin-top:10px}
.import-hint{color:#999;font-size:12px;margin-bottom:8px}
.drop-zone{border:2px dashed #ddd;border-radius:9px;padding:10px;text-align:center;color:#bbb;font-size:12px;margin-bottom:8px}
.import-textarea{width:100%;min-height:90px;border-radius:9px;border:1.5px solid #ddd;padding:10px;font-size:12px;font-family:monospace;resize:vertical;outline:none;color:#444}
.import-submit{width:100%;padding:10px;background:linear-gradient(135deg,#ec407a,#ab47bc);color:#fff;border:none;border-radius:9px;font-size:14px;font-weight:700;margin-top:6px}
.import-msg{color:#ab47bc;font-weight:700;margin:6px 0;font-size:13px}

/* Filters */
.filters{display:flex;gap:5px;flex-wrap:wrap;margin-top:12px}
.filter-btn{padding:6px 11px;border-radius:18px;border:none;font-size:11px;font-weight:700;background:#fff;color:#888;box-shadow:0 1px 3px rgba(0,0,0,.07);transition:all .15s}
.filter-btn.active{color:#fff}

/* Search */
.search-input{width:100%;padding:10px 14px;border-radius:11px;border:1.5px solid #e0b4f0;font-size:14px;outline:none;background:#fff;color:#444;margin-top:8px}

/* Table */
.table-wrap{background:#fff;border-radius:14px;border:1.5px solid #e8d5f5;overflow:hidden;box-shadow:0 4px 16px rgba(0,0,0,.06);margin-top:10px}
.table-header{display:grid;grid-template-columns:22px 34px 1fr 42px 88px 58px;padding:8px 10px;background:linear-gradient(135deg,#f3e5f5,#e8eaf6);border-bottom:1px solid #e0d0f0;gap:4px}
.th{font-size:10px;font-weight:800;color:#9c6cb0;text-transform:uppercase;letter-spacing:.8px}
.table-row{display:grid;grid-template-columns:22px 34px 1fr 42px 88px 58px;padding:9px 10px;border-bottom:1px solid #f5f0fb;align-items:center;gap:4px;transition:background .2s}
.table-row.even{background:#fff}
.table-row.odd{background:#fdf7ff}
.table-row.called-bg{background:rgba(255,248,225,.7)}
.table-row.confirmed-bg{background:rgba(232,245,233,.7)}
.row-num{color:#ccc;font-size:10px;font-weight:700}
.call-btn{width:28px;height:28px;border-radius:50%;border:none;font-size:14px;display:flex;align-items:center;justify-content:center;transition:transform .15s;flex-shrink:0}
.name-cell{font-size:13px;font-weight:600;color:#333;line-height:1.3;word-break:break-word}
.name-badge{font-size:9px;font-weight:800;text-transform:uppercase;margin-left:4px}
.guest-input{border:1.5px solid #e0b4f0;border-radius:7px;padding:4px 2px;font-size:13px;font-weight:700;outline:none;width:40px;text-align:center;color:#ab47bc;background:#fdf4ff}
.rsvp-btns{display:flex;gap:3px}
.rsvp-btn{padding:4px 6px;border-radius:7px;border:none;font-size:11px;font-weight:700;transition:all .12s}
.action-btns{display:flex;gap:3px}
.edit-btn{padding:4px 7px;border-radius:7px;border:none;background:#f3e5f5;color:#ab47bc;font-size:12px}
.del-btn{padding:4px 7px;border-radius:7px;border:none;background:#fce4ec;color:#ec407a;font-size:12px}
.save-btn{padding:4px 7px;border-radius:7px;border:none;background:#ec407a;color:#fff;font-size:12px;font-weight:700}
.cancel-btn{padding:4px 7px;border-radius:7px;border:none;background:#eee;color:#666;font-size:12px}
.edit-input{border:1.5px solid #ab47bc;border-radius:7px;padding:3px 7px;font-size:13px;outline:none;width:100%}

/* Add row */
.add-row{display:grid;grid-template-columns:22px 34px 1fr 42px 88px 58px;padding:10px 10px;border-top:2px dashed #e0b4f0;background:#fdf4ff;gap:4px;align-items:center}
.add-input{border:1.5px solid #e0b4f0;border-radius:7px;padding:7px 8px;font-size:13px;outline:none;width:100%}
.add-num{border:1.5px solid #e0b4f0;border-radius:7px;padding:7px 4px;font-size:13px;outline:none;width:40px;text-align:center}
.add-select{border:1.5px solid #e0b4f0;border-radius:7px;padding:7px 5px;font-size:12px;outline:none;width:100%}
.add-btn{padding:8px 0;border-radius:8px;border:none;background:linear-gradient(135deg,#ec407a,#ab47bc);color:#fff;font-size:13px;font-weight:800;box-shadow:0 2px 7px rgba(171,71,188,.26);width:100%}

/* Legend */
.legend{background:#fff;border-radius:11px;border:1px solid #f0e6fa;padding:9px 14px;display:flex;gap:12px;flex-wrap:wrap;justify-content:center;align-items:center;margin-top:10px}
.legend-item{display:flex;align-items:center;gap:5px;font-size:12px}
.footer{margin-top:12px;text-align:center;color:#ab47bc;font-size:12px;font-weight:600;padding-bottom:20px}

/* Add to home screen banner */
.pwa-banner{background:linear-gradient(135deg,#f3e5f5,#e8eaf6);border:1.5px solid #e0b4f0;border-radius:12px;padding:12px 14px;margin-top:10px;font-size:12px;color:#666;display:flex;gap:10px;align-items:flex-start}
.pwa-banner b{color:#ab47bc}
.pwa-close{background:none;border:none;color:#bbb;font-size:16px;margin-left:auto;padding:0 4px;flex-shrink:0}

@media(max-width:380px){
.table-header,.table-row,.add-row{grid-template-columns:18px 30px 1fr 38px 82px 52px;padding:7px 8px}
.stat-num{font-size:24px}
}
</style>

</head>
<body>

<div class="header">
  <div style="font-size:26px;letter-spacing:8px;margin-bottom:3px">💙 🩷</div>
  <h1>Gender Reveal</h1>
  <p>RSVP · Call Tracker Dashboard</p>
  <div class="save-badge" id="saveBadge">✅ All changes saved</div>
</div>

<div class="wrap">

  <!-- PWA install hint -->

  <div class="pwa-banner" id="pwaBanner">
    <div>📱 <b>Add to Home Screen</b> — tap Share then "Add to Home Screen" in Safari to use this like an app. Your data saves permanently in this browser.</div>
    <button class="pwa-close" onclick="document.getElementById('pwaBanner').style.display='none'">✕</button>
  </div>

  <!-- Stats -->

  <div class="stats-grid" id="statsGrid"></div>

  <!-- Call Progress -->

  <div class="call-box">
    <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:4px">
      <div class="call-title">📞 Call Progress</div>
      <div class="call-counts" id="callCounts"></div>
    </div>
    <div class="progress-bar">
      <div class="progress-inner" id="progressInner"></div>
    </div>
    <div class="progress-label" id="progressLabel"></div>
  </div>

  <!-- Import -->

<button class="import-btn" id="importToggleBtn" onclick="toggleImport()">📋 Import Guest List</button>

  <div class="import-panel" id="importPanel" style="display:none">
    <p class="import-hint">Paste from iPhone Notes. Format: <em>Name  Guests  RSVP</em></p>
    <div class="drop-zone">📂 Tap to upload a .txt file
      <input type="file" accept=".txt,.csv" style="display:none" id="fileInput" onchange="handleFile(this)"/>
    </div>
    <textarea class="import-textarea" id="importText" placeholder="Paste list here...&#10;1  Sarah  2  Yes&#10;2  Mike   1  No"></textarea>
    <div class="import-msg" id="importMsg"></div>
    <button class="import-submit" onclick="handleImport()">Import & Add to List</button>
  </div>

  <!-- Filters -->

  <div class="filters" id="filtersBar"></div>

  <!-- Search -->

  <input class="search-input" id="searchInput" placeholder="🔍 Search by name..." oninput="render()"/>

  <!-- Table -->

  <div class="table-wrap">
    <div class="table-header">
      <div class="th">#</div>
      <div class="th">📞</div>
      <div class="th">Name</div>
      <div class="th">👥</div>
      <div class="th">RSVP</div>
      <div class="th"></div>
    </div>
    <div id="tableBody"></div>
    <!-- Add row -->
    <div class="add-row">
      <div style="color:#ddd;font-size:14px;text-align:center">+</div>
      <div style="font-size:17px;text-align:center;color:#ddd">📞</div>
      <input class="add-input" id="newName" placeholder="Full name..." onkeydown="if(event.key==='Enter')addGuest()"/>
      <input class="add-num" type="number" id="newGuests" value="1" min="1" max="99"/>
      <select class="add-select" id="newRsvp">
        <option value="">Pending</option>
        <option value="yes">Yes</option>
        <option value="no">No</option>
      </select>
      <button class="add-btn" onclick="addGuest()">Add</button>
    </div>
  </div>

  <!-- Legend -->

  <div class="legend">
    <div class="legend-item"><span style="font-size:15px">📞</span><span style="color:#c9b8e8;font-weight:700">Not called</span></div>
    <div class="legend-item"><span style="font-size:15px">📲</span><span style="color:#f59e0b;font-weight:700">Called · awaiting</span></div>
    <div class="legend-item"><span style="font-size:15px">✅</span><span style="color:#43a047;font-weight:700">Confirmed</span></div>
    <span style="font-size:10px;color:#ccc">· tap icon to cycle</span>
  </div>

  <div class="footer" id="footer"></div>
</div>

<script>
const STORAGE_KEY = 'gender-reveal-v1';
const INITIAL = [
  {id:1, name:"Gc",                         guests:2, rsvp:"yes", called:null},
  {id:2, name:"Nihal",                      guests:2, rsvp:"yes", called:null},
  {id:3, name:"Dangi",                      guests:3, rsvp:null,  called:null},
  {id:4, name:"Rudresh",                    guests:2, rsvp:"yes", called:null},
  {id:5, name:"Maulik",                     guests:1, rsvp:"yes", called:null},
  {id:6, name:"Aryan",                      guests:4, rsvp:"yes", called:null},
  {id:7, name:"Hitesh",                     guests:2, rsvp:null,  called:null},
  {id:8, name:"Jigo",                       guests:3, rsvp:null,  called:null},
  {id:9, name:"Chirag Vagela",              guests:2, rsvp:null,  called:null},
  {id:10,name:"Mayank Nanak",               guests:2, rsvp:null,  called:null},
  {id:11,name:"Vatsal Nanak",               guests:4, rsvp:null,  called:null},
  {id:12,name:"Yuvraj Nanak",               guests:2, rsvp:null,  called:null},
  {id:13,name:"Manan",                      guests:2, rsvp:null,  called:null},
  {id:14,name:"Parth Dave",                 guests:2, rsvp:null,  called:null},
  {id:15,name:"Meet",                       guests:2, rsvp:"yes", called:null},
  {id:16,name:"Shraddha",                   guests:2, rsvp:null,  called:null},
  {id:17,name:"Arsh & Japp & Shivani CCRM",guests:3, rsvp:null,  called:null},
  {id:18,name:"Jake Vishal Shivani Mitsue", guests:4, rsvp:null,  called:null},
  {id:19,name:"Zeel and Raano",             guests:3, rsvp:"no",  called:null},
  {id:20,name:"Saumil",                     guests:3, rsvp:"yes", called:null},
  {id:21,name:"Zubin",                      guests:2, rsvp:null,  called:null},
  {id:22,name:"Sandeepbhai / Mayurbhai",    guests:8, rsvp:"yes", called:null},
  {id:23,name:"Pratikshaben",               guests:3, rsvp:null,  called:null},
  {id:24,name:"Darshit",                    guests:2, rsvp:null,  called:null},
  {id:25,name:"Dhara",                      guests:2, rsvp:"yes", called:null},
  {id:26,name:"Bhaumik",                    guests:3, rsvp:"yes", called:null},
  {id:27,name:"Vivek Rostam Faizul",        guests:5, rsvp:"yes", called:null},
  {id:28,name:"Vikas",                      guests:2, rsvp:null,  called:null},
  {id:29,name:"Kashyap",                    guests:2, rsvp:null,  called:null},
  {id:30,name:"Dipen",                      guests:2, rsvp:null,  called:null},
  {id:31,name:"Ajay",                       guests:2, rsvp:null,  called:null},
  {id:32,name:"Sohil",                      guests:1, rsvp:null,  called:null},
  {id:33,name:"Vivek (Riddhi side)",        guests:2, rsvp:"yes", called:null},
  {id:34,name:"Family",                     guests:7, rsvp:"yes", called:null},
  {id:35,name:"Parth Lambton",              guests:2, rsvp:null,  called:null},
];

const CALL_CYCLE = {null:"called", called:"confirmed", confirmed:null};
const CALL_INFO  = {
  null:      {bg:"#f0edf8", color:"#c9b8e8", icon:"📞", badge:null},
  called:    {bg:"#fff8e1", color:"#f59e0b", icon:"📲", badge:"awaiting"},
  confirmed: {bg:"#e8f5e9", color:"#43a047", icon:"✅", badge:"confirmed"},
};

// ── State ──
let guests = [];
let activeFilter = "all";
let editId = null;
let saveTimer = null;

// ── Load ──
function load() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) { guests = JSON.parse(raw); return; }
  } catch(_){}
  guests = JSON.parse(JSON.stringify(INITIAL));
}

// ── Save ──
function save() {
  setSaveBadge("saving");
  clearTimeout(saveTimer);
  saveTimer = setTimeout(() => {
    try { localStorage.setItem(STORAGE_KEY, JSON.stringify(guests)); } catch(_){}
    setSaveBadge("saved");
  }, 500);
}

function setSaveBadge(state) {
  const el = document.getElementById("saveBadge");
  el.textContent = state === "saving" ? "💾 Saving…" : "✅ All changes saved";
}

// ── Stats ──
function getStats() {
  const yes = guests.filter(g=>g.rsvp==="yes");
  const no  = guests.filter(g=>g.rsvp==="no");
  const pend= guests.filter(g=>!g.rsvp);
  return {
    totalGroups:    guests.length,
    yesGroups: yes.length, noGroups: no.length, pendingGroups: pend.length,
    yesHeads:     yes.reduce((s,g)=>s+g.guests,0),
    noHeads:      no.reduce((s,g)=>s+g.guests,0),
    pendingHeads: pend.reduce((s,g)=>s+g.guests,0),
    totalHeads:   guests.reduce((s,g)=>s+g.guests,0),
    notCalledCount:  guests.filter(g=>!g.called).length,
    calledCount:     guests.filter(g=>g.called==="called").length,
    confirmedCount:  guests.filter(g=>g.called==="confirmed").length,
  };
}

// ── Filter list ──
function getFiltered(st) {
  let list = [...guests];
  if      (activeFilter==="yes")       list=list.filter(g=>g.rsvp==="yes");
  else if (activeFilter==="no")        list=list.filter(g=>g.rsvp==="no");
  else if (activeFilter==="pending")   list=list.filter(g=>!g.rsvp);
  else if (activeFilter==="uncalled")  list=list.filter(g=>!g.called);
  else if (activeFilter==="called")    list=list.filter(g=>g.called==="called");
  else if (activeFilter==="confirmed") list=list.filter(g=>g.called==="confirmed");
  const q = document.getElementById("searchInput").value.toLowerCase();
  if (q) list=list.filter(g=>g.name.toLowerCase().includes(q));
  return list;
}

// ── Render ──
function render() {
  const st = getStats();
  renderStats(st);
  renderCallProgress(st);
  renderFilters(st);
  renderTable(st);
  renderFooter(st);
}

function renderStats(st) {
  const cards = [
    {label:"Attending",     n:st.yesGroups,     h:st.yesHeads,     color:"#ec407a", bg:"linear-gradient(135deg,#fce4ec,#f8bbd0)", border:"#f48fb1", icon:"✓"},
    {label:"Declined",      n:st.noGroups,       h:st.noHeads,      color:"#5c6bc0", bg:"linear-gradient(135deg,#e8eaf6,#c5cae9)", border:"#9fa8da", icon:"✕"},
    {label:"Pending RSVP",  n:st.pendingGroups,  h:st.pendingHeads, color:"#f57c00", bg:"linear-gradient(135deg,#fff8e1,#ffe0b2)", border:"#ffcc80", icon:"?"},
    {label:"Total Invited", n:st.totalGroups,    h:st.totalHeads,   color:"#ab47bc", bg:"linear-gradient(135deg,#f3e5f5,#e1bee7)", border:"#ce93d8", icon:"♥"},
  ];
  document.getElementById("statsGrid").innerHTML = cards.map(c=>`
    <div class="stat-card" style="background:${c.bg};border:1.5px solid ${c.border}">
      <div style="display:flex;justify-content:space-between;align-items:flex-start">
        <div>
          <div class="stat-label" style="color:${c.color}">${c.label}</div>
          <div class="stat-num" style="color:${c.color}">${c.h}</div>
          <div class="stat-sub">${c.n} groups</div>
        </div>
        <div class="stat-icon" style="background:${c.color};color:#fff;box-shadow:0 3px 8px ${c.color}55">${c.icon}</div>
      </div>
    </div>`).join("");
}

function renderCallProgress(st) {
  document.getElementById("callCounts").innerHTML =
    `<span style="color:#c9b8e8;font-weight:700">📞 ${st.notCalledCount} to call</span>
     <span style="color:#f59e0b;font-weight:700">📲 ${st.calledCount} called</span>
     <span style="color:#43a047;font-weight:700">✅ ${st.confirmedCount} confirmed</span>`;
  const confPct = st.totalGroups ? Math.round(st.confirmedCount/st.totalGroups*100) : 0;
  const callPct = st.totalGroups ? Math.round(st.calledCount/st.totalGroups*100) : 0;
  const total   = st.totalGroups ? Math.round((st.confirmedCount+st.calledCount)/st.totalGroups*100) : 0;
  document.getElementById("progressInner").innerHTML =
    `<div style="width:${confPct}%;background:#43a047;height:100%;transition:width .5s"></div>
     <div style="width:${callPct}%;background:#f59e0b;height:100%;transition:width .5s"></div>`;
  document.getElementById("progressLabel").textContent =
    `${total}% contacted (${st.calledCount+st.confirmedCount} of ${st.totalGroups} groups)`;
}

function renderFilters(st) {
  const filters = [
    {key:"all",       label:`All (${st.totalGroups})`,           ac:"#ab47bc"},
    {key:"yes",       label:`✓ Yes (${st.yesGroups})`,            ac:"#ec407a"},
    {key:"no",        label:`✕ No (${st.noGroups})`,              ac:"#5c6bc0"},
    {key:"pending",   label:`? RSVP (${st.pendingGroups})`,       ac:"#f57c00"},
    {key:"uncalled",  label:`📞 To Call (${st.notCalledCount})`,  ac:"#9e9e9e"},
    {key:"called",    label:`📲 Called (${st.calledCount})`,      ac:"#f59e0b"},
    {key:"confirmed", label:`✅ Done (${st.confirmedCount})`,     ac:"#43a047"},
  ];
  document.getElementById("filtersBar").innerHTML = filters.map(f=>`
    <button class="filter-btn ${activeFilter===f.key?"active":""}"
      style="${activeFilter===f.key?`background:${f.ac};box-shadow:0 3px 9px ${f.ac}55`:""}"
      onclick="setFilter('${f.key}')">${f.label}</button>`).join("");
}

function renderTable(st) {
  const list = getFiltered(st);
  if (list.length===0) {
    document.getElementById("tableBody").innerHTML =
      `<div style="padding:28px;text-align:center;color:#ccc;font-size:14px">No guests found</div>`;
    return;
  }
  document.getElementById("tableBody").innerHTML = list.map((g,idx)=>{
    const globalIdx = guests.findIndex(x=>x.id===g.id);
    const ci = CALL_INFO[g.called];
    const isEditing = editId===g.id;
    let rowClass = idx%2===0?"even":"odd";
    if (g.called==="confirmed") rowClass="confirmed-bg";
    else if (g.called==="called") rowClass="called-bg";

    const nameCell = isEditing
      ? `<input class="edit-input" id="editName_${g.id}" value="${escHtml(g.name)}" />`
      : `<div class="name-cell">${escHtml(g.name)}${ci.badge?`<span class="name-badge" style="color:${ci.color}">· ${ci.badge}</span>`:""}</div>`;

    const actions = isEditing
      ? `<div class="action-btns">
           <button class="save-btn" onclick="saveEdit(${g.id})">✓</button>
           <button class="cancel-btn" onclick="cancelEdit()">✕</button>
         </div>`
      : `<div class="action-btns">
           <button class="edit-btn" onclick="startEdit(${g.id})">✏️</button>
           <button class="del-btn" onclick="removeGuest(${g.id})">🗑</button>
         </div>`;

    return `<div class="table-row ${rowClass}">
      <div class="row-num">${globalIdx+1}</div>
      <button class="call-btn" style="background:${ci.bg};box-shadow:${g.called?`0 2px 7px ${ci.color}55`:'0 1px 4px rgba(0,0,0,.08)'}"
        onclick="cycleCall(${g.id})" title="${ci.badge||'Not called'}">${ci.icon}</button>
      ${nameCell}
      <input class="guest-input" type="number" min="1" max="99" value="${g.guests}"
        onchange="updateGuests(${g.id},this.value)" onfocus="this.style.borderColor='#ab47bc'" onblur="this.style.borderColor='#e0b4f0'"/>
      <div class="rsvp-btns">
        <button class="rsvp-btn" style="background:${g.rsvp==='yes'?'#ec407a':'#f0eaf8'};color:${g.rsvp==='yes'?'#fff':'#bbb'}"
          onclick="setRsvp(${g.id},'yes')">Y</button>
        <button class="rsvp-btn" style="background:${g.rsvp==='no'?'#5c6bc0':'#f0eaf8'};color:${g.rsvp==='no'?'#fff':'#bbb'}"
          onclick="setRsvp(${g.id},'no')">N</button>
        <button class="rsvp-btn" style="background:${g.rsvp===null?'#f57c00':'#f0eaf8'};color:${g.rsvp===null?'#fff':'#bbb'}"
          onclick="setRsvp(${g.id},null)">?</button>
      </div>
      ${actions}
    </div>`;
  }).join("");
}

function renderFooter(st) {
  document.getElementById("footer").textContent =
    `💙 ${st.yesHeads} confirmed · ${st.pendingHeads} pending · ${st.noHeads} declined · ${st.totalHeads} total invited 🩷`;
}

// ── Actions ──
function setFilter(key) { activeFilter=key; render(); }

function cycleCall(id) {
  const g = guests.find(x=>x.id===id);
  if(!g) return;
  g.called = CALL_CYCLE[g.called];
  save(); render();
}

function setRsvp(id, val) {
  const g = guests.find(x=>x.id===id);
  if(!g) return;
  g.rsvp = val;
  save(); render();
}

function updateGuests(id, val) {
  const g = guests.find(x=>x.id===id);
  if(!g) return;
  g.guests = parseInt(val)||1;
  save(); render();
}

function startEdit(id) { editId=id; render(); setTimeout(()=>{ const el=document.getElementById(`editName_${id}`); if(el) el.focus(); },50); }
function cancelEdit() { editId=null; render(); }
function saveEdit(id) {
  const g = guests.find(x=>x.id===id);
  const el = document.getElementById(`editName_${id}`);
  if(g && el) g.name = el.value.trim() || g.name;
  editId=null; save(); render();
}

function removeGuest(id) {
  if(!confirm("Remove this guest?")) return;
  guests = guests.filter(g=>g.id!==id);
  save(); render();
}

function addGuest() {
  const name = document.getElementById("newName").value.trim();
  if(!name) return;
  const g = parseInt(document.getElementById("newGuests").value)||1;
  const r = document.getElementById("newRsvp").value||null;
  guests.push({id:Date.now(), name, guests:g, rsvp:r, called:null});
  document.getElementById("newName").value="";
  document.getElementById("newGuests").value="1";
  document.getElementById("newRsvp").value="";
  save(); render();
}

// ── Import ──
function toggleImport() {
  const p=document.getElementById("importPanel");
  const b=document.getElementById("importToggleBtn");
  const open=p.style.display==="none";
  p.style.display=open?"block":"none";
  b.textContent=open?"✕ Close Import":"📋 Import Guest List";
}

function handleFile(input) {
  const file=input.files[0]; if(!file) return;
  const r=new FileReader();
  r.onload=e=>{document.getElementById("importText").value=e.target.result;};
  r.readAsText(file);
}

function handleImport() {
  const text=document.getElementById("importText").value.trim();
  if(!text) return;
  const parsed=parseText(text);
  const existing=new Set(guests.map(g=>g.name.toLowerCase()));
  const fresh=parsed.filter(g=>!existing.has(g.name.toLowerCase()));
  guests=[...guests,...fresh];
  const msg=document.getElementById("importMsg");
  msg.textContent=`✓ Added ${fresh.length} guest${fresh.length!==1?"s":""}${parsed.length-fresh.length>0?`, skipped ${parsed.length-fresh.length} duplicates`:""}`;
  document.getElementById("importText").value="";
  save(); render();
  setTimeout(()=>{ msg.textContent=""; toggleImport(); },2500);
}

function parseText(text) {
  const lines=text.split("\n").map(l=>l.trim()).filter(Boolean);
  return lines.map((line,i)=>{
    const cleaned=line.replace(/^\d+[\.\)#\t\s]+/,"").trim();
    const parts=cleaned.split(/\t|\s{2,}|\|/).map(p=>p.trim()).filter(Boolean);
    if(!parts.length) return null;
    let name=parts[0],guestCount=1,rsvp=null;
    parts.forEach((p,idx)=>{
      if(idx===0) return;
      const n=parseInt(p);
      if(!isNaN(n)&&n>=1&&n<=20) guestCount=n;
      const lower=p.toLowerCase();
      if(lower==="y"||lower==="yes") rsvp="yes";
      else if(lower==="n"||lower==="no") rsvp="no";
    });
    return name?{id:Date.now()+i,name,guests:guestCount,rsvp,called:null}:null;
  }).filter(Boolean);
}

function escHtml(s){ return s.replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;"); }

// ── Boot ──
load();
render();
</script>

</body>
</html>
