<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Taskly — Get things done</title>
  <meta name="description" content="A colorful, fast to-do app. Add tasks, set priorities, track progress." />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
 
  <style>
    /* ==========================================================
       DESIGN TOKENS — change these to retheme the whole app
    ========================================================== */
    :root {
      /* Brand gradient — used on header & accents */
      --grad-main:    linear-gradient(135deg, #7C3AED 0%, #4F46E5 50%, #2563EB 100%);
      --grad-card:    linear-gradient(135deg, #EDE9FE 0%, #E0E7FF 100%);
 
      /* Surface colors */
      --clr-bg:       #F1F0FB;      /* soft lavender page bg      */
      --clr-surface:  #FFFFFF;      /* white cards                */
      --clr-border:   #DDD9F7;      /* purple-tinted borders      */
 
      /* Text */
      --clr-ink:      #1E1B4B;      /* deep indigo for headings   */
      --clr-body:     #3730A3;      /* medium indigo body text    */
      --clr-muted:    #6B7280;      /* grey for secondary text    */
 
      /* Accent — buttons, links */
      --clr-accent:   #4F46E5;
      --clr-accent-h: #4338CA;      /* hover state                */
 
      /* Priority palette — vivid & distinct */
      --high-bg:  #FEE2E2; --high-txt: #991B1B; --high-dot: #EF4444;
      --med-bg:   #FEF3C7; --med-txt:  #92400E; --med-dot:  #F59E0B;
      --low-bg:   #D1FAE5; --low-txt:  #065F46; --low-dot:  #10B981;
 
      /* Done state */
      --done-bg:  #F0FDF4; --done-txt: #166534;
 
      /* Stat card accent colors */
      --stat1: #7C3AED;  /* total  — violet  */
      --stat2: #2563EB;  /* open   — blue    */
      --stat3: #059669;  /* done   — emerald */
 
      --radius-sm:   8px;
      --radius-md:   12px;
      --radius-lg:   20px;
      --radius-full: 999px;
 
      --shadow-sm:   0 1px 3px rgba(79,70,229,.10), 0 1px 2px rgba(0,0,0,.04);
      --shadow-md:   0 4px 20px rgba(79,70,229,.15);
      --shadow-glow: 0 0 0 3px rgba(79,70,229,.25);
 
      --ease: cubic-bezier(.4,0,.2,1);
    }
 
    /* ==========================================================
       RESET & BASE
    ========================================================== */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
 
    body {
      font-family: 'Plus Jakarta Sans', system-ui, sans-serif;
      font-size: 15px;
      line-height: 1.6;
      color: var(--clr-body);
      background: var(--clr-bg);
      min-height: 100vh;
    }
 
    button { font-family: inherit; cursor: pointer; }
    input, select { font-family: inherit; }
 
    @media (prefers-reduced-motion: reduce) {
      * { transition: none !important; animation: none !important; }
    }
 
    /* ==========================================================
       HERO HEADER
    ========================================================== */
    .hero {
      background: var(--grad-main);
      padding: 2.5rem 1rem 5rem;     /* extra bottom for overlap   */
      text-align: center;
      position: relative;
      overflow: hidden;
    }
 
    /* decorative blobs — pure CSS, no images */
    .hero::before,
    .hero::after {
      content: '';
      position: absolute;
      border-radius: 50%;
      opacity: .18;
      pointer-events: none;
    }
    .hero::before {
      width: 340px; height: 340px;
      background: #A78BFA;
      top: -80px; left: -80px;
    }
    .hero::after {
      width: 260px; height: 260px;
      background: #60A5FA;
      bottom: -60px; right: -40px;
    }
 
    .hero-inner { position: relative; z-index: 1; }
 
    .hero-logo {
      font-size: 13px;
      font-weight: 600;
      letter-spacing: .12em;
      text-transform: uppercase;
      color: rgba(255,255,255,.7);
      margin-bottom: 10px;
    }
 
    .hero-title {
      font-size: clamp(28px, 6vw, 42px);
      font-weight: 700;
      color: #fff;
      letter-spacing: -1px;
      line-height: 1.15;
    }
 
    .hero-title span {
      color: #C4B5FD;   /* lavender accent on title word */
    }
 
    .hero-sub {
      margin-top: 8px;
      font-size: 15px;
      color: rgba(255,255,255,.72);
    }
 
    .hero-date {
      display: inline-block;
      margin-top: 16px;
      background: rgba(255,255,255,.15);
      color: rgba(255,255,255,.9);
      font-size: 13px;
      font-weight: 500;
      padding: 5px 14px;
      border-radius: var(--radius-full);
      backdrop-filter: blur(4px);
    }
 
    /* ==========================================================
       MAIN CONTENT — overlaps hero with white card feel
    ========================================================== */
    .page {
      max-width: 680px;
      margin: -3rem auto 0;
      padding: 0 1rem 5rem;
      position: relative;
      z-index: 2;
    }
 
    /* ==========================================================
       STAT CARDS
    ========================================================== */
    .stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin-bottom: 1.5rem;
    }
 
    .stat-card {
      background: var(--clr-surface);
      border-radius: var(--radius-lg);
      padding: 18px 16px;
      box-shadow: var(--shadow-md);
      border-top: 4px solid;
      position: relative;
      overflow: hidden;
    }
 
    .stat-card::after {           /* subtle diagonal stripe */
      content: '';
      position: absolute;
      right: -18px; top: -18px;
      width: 80px; height: 80px;
      border-radius: 50%;
      opacity: .06;
      background: currentColor;
    }
 
    .stat-card:nth-child(1) { border-color: var(--stat1); color: var(--stat1); }
    .stat-card:nth-child(2) { border-color: var(--stat2); color: var(--stat2); }
    .stat-card:nth-child(3) { border-color: var(--stat3); color: var(--stat3); }
 
    .stat-num {
      font-size: 30px;
      font-weight: 700;
      line-height: 1;
    }
 
    .stat-lbl {
      font-size: 12px;
      font-weight: 500;
      margin-top: 4px;
      opacity: .7;
      text-transform: uppercase;
      letter-spacing: .06em;
    }
 
    /* ==========================================================
       PROGRESS BAR
    ========================================================== */
    .prog-wrap {
      background: var(--clr-surface);
      border-radius: var(--radius-md);
      padding: 14px 16px;
      box-shadow: var(--shadow-sm);
      margin-bottom: 1.25rem;
    }
 
    .prog-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 13px;
      font-weight: 600;
      color: var(--clr-ink);
      margin-bottom: 8px;
    }
 
    .prog-pct {
      font-size: 13px;
      color: var(--clr-accent);
      font-weight: 700;
    }
 
    .prog-track {
      height: 8px;
      background: #E0E7FF;
      border-radius: var(--radius-full);
      overflow: hidden;
    }
 
    .prog-fill {
      height: 100%;
      background: var(--grad-main);
      border-radius: var(--radius-full);
      transition: width .5s var(--ease);
    }
 
    /* ==========================================================
       ADD TASK PANEL
    ========================================================== */
    .add-panel {
      background: var(--clr-surface);
      border-radius: var(--radius-lg);
      padding: 20px;
      box-shadow: var(--shadow-md);
      margin-bottom: 1.25rem;
      border: 1.5px solid var(--clr-border);
    }
 
    .add-panel-label {
      font-size: 12px;
      font-weight: 700;
      letter-spacing: .09em;
      text-transform: uppercase;
      color: var(--clr-accent);
      margin-bottom: 12px;
    }
 
    .add-row {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }
 
    /* ── text input ── */
    .task-input {
      flex: 1;
      min-width: 160px;
      padding: 10px 14px;
      border: 1.5px solid var(--clr-border);
      border-radius: var(--radius-md);
      background: var(--clr-bg);
      color: var(--clr-ink);
      font-size: 15px;
      outline: none;
      transition: border-color .18s, box-shadow .18s;
    }
    .task-input:focus {
      border-color: var(--clr-accent);
      box-shadow: var(--shadow-glow);
      background: #fff;
    }
    .task-input::placeholder { color: var(--clr-muted); }
 
    /* ── priority select ── */
    .pri-select {
      padding: 10px 12px;
      border: 1.5px solid var(--clr-border);
      border-radius: var(--radius-md);
      background: var(--clr-bg);
      color: var(--clr-ink);
      font-size: 14px;
      font-weight: 500;
      outline: none;
      cursor: pointer;
      transition: border-color .18s;
    }
    .pri-select:focus { border-color: var(--clr-accent); }
 
    /* ── add button ── */
    .btn-add {
      display: flex;
      align-items: center;
      gap: 6px;
      padding: 10px 20px;
      background: var(--grad-main);
      color: #fff;
      border: none;
      border-radius: var(--radius-md);
      font-size: 14px;
      font-weight: 600;
      box-shadow: 0 4px 12px rgba(79,70,229,.4);
      transition: opacity .18s, transform .18s, box-shadow .18s;
    }
    .btn-add:hover  { opacity: .9; box-shadow: 0 6px 18px rgba(79,70,229,.5); }
    .btn-add:active { transform: scale(.97); }
    .btn-add svg    { width: 16px; height: 16px; }
 
    /* ==========================================================
       FILTER BAR
    ========================================================== */
    .filter-bar {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
      margin-bottom: 1.25rem;
    }
 
    .filter-btn {
      font-size: 13px;
      font-weight: 500;
      padding: 6px 14px;
      border: 1.5px solid var(--clr-border);
      border-radius: var(--radius-full);
      background: var(--clr-surface);
      color: var(--clr-muted);
      transition: all .18s var(--ease);
    }
    .filter-btn:hover {
      border-color: var(--clr-accent);
      color: var(--clr-accent);
    }
    .filter-btn.active {
      background: var(--grad-main);
      color: #fff;
      border-color: transparent;
      box-shadow: 0 3px 10px rgba(79,70,229,.35);
    }
 
    /* ==========================================================
       TASK LIST
    ========================================================== */
    .task-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
      list-style: none;
    }
 
    /* ==========================================================
       TASK CARD
    ========================================================== */
    .task-card {
      display: flex;
      align-items: center;
      gap: 12px;
      background: var(--clr-surface);
      border: 1.5px solid var(--clr-border);
      border-radius: var(--radius-lg);
      padding: 14px 16px;
      box-shadow: var(--shadow-sm);
      transition: border-color .2s, box-shadow .2s, opacity .2s;
      animation: pop-in .2s var(--ease);
    }
 
    @keyframes pop-in {
      from { opacity: 0; transform: translateY(-8px) scale(.98); }
      to   { opacity: 1; transform: translateY(0)   scale(1);    }
    }
 
    .task-card:hover {
      border-color: var(--clr-accent);
      box-shadow: var(--shadow-md);
    }
 
    /* done dimming */
    .task-card.is-done { opacity: .5; }
    .task-card.is-done .task-title {
      text-decoration: line-through;
      color: var(--clr-muted);
    }
 
    /* ── left color strip = priority indicator ── */
    .task-card[data-pri="high"]   { border-left: 4px solid var(--high-dot); }
    .task-card[data-pri="medium"] { border-left: 4px solid var(--med-dot);  }
    .task-card[data-pri="low"]    { border-left: 4px solid var(--low-dot);  }
 
    /* ── checkbox ── */
    .check-btn {
      flex-shrink: 0;
      width: 26px; height: 26px;
      border-radius: 50%;
      border: 2px solid var(--clr-border);
      background: transparent;
      display: flex; align-items: center; justify-content: center;
      color: #fff;
      transition: background .2s, border-color .2s, transform .15s;
    }
    .check-btn:hover { border-color: #10B981; transform: scale(1.1); }
    .check-btn.checked { background: #10B981; border-color: #10B981; }
    .check-btn svg { width: 13px; height: 13px; }
 
    /* ── content ── */
    .task-body { flex: 1; min-width: 0; }
 
    .task-title {
      font-size: 15px;
      font-weight: 500;
      color: var(--clr-ink);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
 
    .task-meta {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-top: 4px;
    }
 
    /* priority badge */
    .badge {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font-size: 11px;
      font-weight: 600;
      padding: 2px 9px;
      border-radius: var(--radius-full);
    }
    .badge-dot {
      width: 6px; height: 6px;
      border-radius: 50%;
      display: inline-block;
    }
 
    .badge-high   { background: var(--high-bg); color: var(--high-txt); }
    .badge-high   .badge-dot { background: var(--high-dot); }
    .badge-medium { background: var(--med-bg);  color: var(--med-txt);  }
    .badge-medium .badge-dot { background: var(--med-dot);  }
    .badge-low    { background: var(--low-bg);  color: var(--low-txt);  }
    .badge-low    .badge-dot { background: var(--low-dot);  }
 
    .task-time { font-size: 12px; color: var(--clr-muted); }
 
    /* ── action buttons ── */
    .task-actions { display: flex; gap: 2px; flex-shrink: 0; }
 
    .icon-btn {
      width: 34px; height: 34px;
      display: flex; align-items: center; justify-content: center;
      border: none;
      border-radius: var(--radius-sm);
      background: transparent;
      color: var(--clr-muted);
      transition: background .18s, color .18s, transform .15s;
    }
    .icon-btn:hover        { background: #EDE9FE; color: var(--clr-accent); transform: scale(1.08); }
    .icon-btn.danger:hover { background: #FEE2E2; color: #DC2626; }
    .icon-btn svg { width: 16px; height: 16px; }
 
    /* inline edit */
    .edit-input {
      font-family: inherit;
      font-size: 15px;
      font-weight: 500;
      color: var(--clr-ink);
      background: transparent;
      border: none;
      border-bottom: 2px solid var(--clr-accent);
      outline: none;
      width: 100%;
      padding: 2px 0;
    }
 
    /* ==========================================================
       EMPTY STATE
    ========================================================== */
    .empty-state {
      text-align: center;
      padding: 4rem 1rem;
      color: var(--clr-muted);
    }
    .empty-state svg {
      width: 56px; height: 56px;
      margin: 0 auto 1rem;
      display: block;
      opacity: .35;
    }
    .empty-state p { font-size: 15px; }
 
    /* ==========================================================
       TOAST NOTIFICATION
    ========================================================== */
    .toast {
      position: fixed;
      bottom: 1.5rem;
      left: 50%;
      transform: translateX(-50%) translateY(80px);
      background: var(--clr-ink);
      color: #fff;
      font-size: 13px;
      font-weight: 500;
      padding: 10px 20px;
      border-radius: var(--radius-full);
      box-shadow: var(--shadow-md);
      opacity: 0;
      pointer-events: none;
      transition: transform .3s var(--ease), opacity .3s;
      z-index: 100;
      white-space: nowrap;
    }
    .toast.show {
      transform: translateX(-50%) translateY(0);
      opacity: 1;
    }
 
    /* ==========================================================
       FOOTER
    ========================================================== */
    .footer {
      text-align: center;
      margin-top: 3rem;
      font-size: 12px;
      color: var(--clr-muted);
    }
    .footer a { color: var(--clr-accent); text-decoration: none; font-weight: 500; }
 
    /* ==========================================================
       RESPONSIVE
    ========================================================== */
    @media (max-width: 480px) {
      .add-row        { flex-direction: column; }
      .btn-add        { justify-content: center; }
      .pri-select     { width: 100%; }
      .hero-title     { font-size: 26px; }
      .stat-num       { font-size: 24px; }
    }
  </style>
</head>
<body>
 
<!-- ════════════════════════════════
     HERO HEADER
════════════════════════════════ -->
<header class="hero">
  <div class="hero-inner">
    <p class="hero-logo">Taskly</p>
    <h1 class="hero-title">Stay on top of<br><span>your day</span></h1>
    <p class="hero-sub">Simple tasks. Big progress.</p>
    <div class="hero-date" id="js-date"></div>
  </div>
</header>
 
<!-- ════════════════════════════════
     MAIN PAGE CONTENT
════════════════════════════════ -->
<div class="page">
 
  <!-- Stats row -->
  <section class="stats" aria-label="Task summary">
    <div class="stat-card">
      <div class="stat-num" id="js-total">0</div>
      <div class="stat-lbl">Total</div>
    </div>
    <div class="stat-card">
      <div class="stat-num" id="js-open">0</div>
      <div class="stat-lbl">Open</div>
    </div>
    <div class="stat-card">
      <div class="stat-num" id="js-done">0</div>
      <div class="stat-lbl">Done</div>
    </div>
  </section>
 
  <!-- Progress bar -->
  <div class="prog-wrap">
    <div class="prog-header">
      <span>Today's progress</span>
      <span class="prog-pct" id="js-pct">0%</span>
    </div>
    <div class="prog-track" role="progressbar" aria-valuenow="0" aria-valuemin="0" aria-valuemax="100" id="js-track">
      <div class="prog-fill" id="js-bar" style="width:0%"></div>
    </div>
  </div>
 
  <!-- Add task -->
  <div class="add-panel">
    <p class="add-panel-label">＋ New task</p>
    <div class="add-row">
      <input
        type="text"
        class="task-input"
        id="js-input"
        placeholder="What needs to be done?"
        maxlength="120"
        aria-label="Task title"
        autocomplete="off"
      />
      <select class="pri-select" id="js-priority" aria-label="Priority level">
        <option value="medium">⚡ Medium</option>
        <option value="high">🔥 High</option>
        <option value="low">🌿 Low</option>
      </select>
      <button class="btn-add" id="js-add-btn" aria-label="Add task">
        <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" aria-hidden="true">
          <line x1="8" y1="2" x2="8" y2="14"/><line x1="2" y1="8" x2="14" y2="8"/>
        </svg>
        Add task
      </button>
    </div>
  </div>
 
  <!-- Filters -->
  <div class="filter-bar" role="group" aria-label="Filter tasks">
    <button class="filter-btn active" data-filter="all">All tasks</button>
    <button class="filter-btn" data-filter="open">Open</button>
    <button class="filter-btn" data-filter="done">Done</button>
    <button class="filter-btn" data-filter="high">🔥 High priority</button>
  </div>
 
  <!-- Task list -->
  <main>
    <ul class="task-list" id="js-list" aria-live="polite" aria-label="Tasks"></ul>
  </main>
 
  <footer class="footer">
    Built with HTML, CSS &amp; JS ·
    <a href="https://pages.github.com" target="_blank" rel="noopener">GitHub Pages</a>
  </footer>
</div>
 
<!-- Toast -->
<div class="toast" id="js-toast" role="status" aria-live="polite"></div>
 
 
<!-- ════════════════════════════════
     JAVASCRIPT
     Sections:
       1. State
       2. Persistence (localStorage)
       3. Pure helpers
       4. Render functions
       5. Action handlers
       6. Event listeners
       7. Init
════════════════════════════════ -->
<script>
 
/* ----------------------------------------------------------
   1. STATE
---------------------------------------------------------- */
let tasks        = [];
let activeFilter = 'all';   // 'all' | 'open' | 'done' | 'high'
 
 
/* ----------------------------------------------------------
   2. PERSISTENCE
---------------------------------------------------------- */
const STORAGE_KEY = 'taskly-v2';
 
function saveToStorage() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(tasks));
}
 
function loadFromStorage() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    tasks = raw ? JSON.parse(raw) : [];
  } catch {
    tasks = [];
  }
}
 
 
/* ----------------------------------------------------------
   3. PURE HELPERS
---------------------------------------------------------- */
 
/** Generate a short unique ID */
function uid() {
  return Date.now().toString(36) + Math.random().toString(36).slice(2, 5);
}
 
/** Escape HTML to prevent XSS */
function esc(str) {
  return str
    .replace(/&/g, '&amp;').replace(/</g, '&lt;')
    .replace(/>/g, '&gt;').replace(/"/g, '&quot;');
}
 
/** Human-friendly relative timestamp */
function timeAgo(ts) {
  const m = Math.floor((Date.now() - ts) / 60000);
  if (m < 1)  return 'just now';
  if (m < 60) return `${m}m ago`;
  const h = Math.floor(m / 60);
  if (h < 24) return `${h}h ago`;
  return `${Math.floor(h / 24)}d ago`;
}
 
/** Tasks visible under current filter */
function visible() {
  if (activeFilter === 'open') return tasks.filter(t => !t.done);
  if (activeFilter === 'done') return tasks.filter(t =>  t.done);
  if (activeFilter === 'high') return tasks.filter(t => t.priority === 'high');
  return tasks;
}
 
/** Completion % (0-100) */
function pct() {
  if (!tasks.length) return 0;
  return Math.round(tasks.filter(t => t.done).length / tasks.length * 100);
}
 
/* ----------------------------------------------------------
   4. RENDER FUNCTIONS
---------------------------------------------------------- */
 
function renderStats() {
  document.getElementById('js-total').textContent = tasks.length;
  document.getElementById('js-open').textContent  = tasks.filter(t => !t.done).length;
  document.getElementById('js-done').textContent  = tasks.filter(t =>  t.done).length;
}
 
function renderProgress() {
  const p = pct();
  document.getElementById('js-bar').style.width = p + '%';
  document.getElementById('js-pct').textContent  = p + '%';
  document.getElementById('js-track').setAttribute('aria-valuenow', p);
}
 
/** Build the HTML string for one task card */
function cardHTML(task) {
  const safe    = esc(task.title);
  const checkMark = task.done
    ? `<svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2.5"
           stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
         <polyline points="2.5 8 6.5 12 13.5 4"/>
       </svg>`
    : '';
 
  return `
    <li class="task-card ${task.done ? 'is-done' : ''}" data-id="${task.id}" data-pri="${task.priority}">
 
      <!-- Checkbox -->
      <button class="check-btn ${task.done ? 'checked' : ''}"
              data-action="toggle"
              aria-label="${task.done ? 'Mark as open' : 'Mark as done'}"
              aria-pressed="${task.done}">
        ${checkMark}
      </button>
 
      <!-- Title + meta -->
      <div class="task-body">
        <div class="task-title">${safe}</div>
        <div class="task-meta">
          <span class="badge badge-${task.priority}">
            <span class="badge-dot" aria-hidden="true"></span>
            ${task.priority}
          </span>
          <span class="task-time">${timeAgo(task.createdAt)}</span>
        </div>
      </div>
 
      <!-- Actions -->
      <div class="task-actions">
        <button class="icon-btn" data-action="edit" aria-label="Edit task">
          <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6"
               stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M11.5 2.5a1.414 1.414 0 0 1 2 2L5 13H3v-2L11.5 2.5z"/>
          </svg>
        </button>
        <button class="icon-btn danger" data-action="delete" aria-label="Delete task">
          <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6"
               stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <polyline points="2 4 14 4"/>
            <path d="M6 4V2h4v2"/><path d="M5 4l.5 9h5l.5-9"/>
          </svg>
        </button>
      </div>
    </li>`;
}
 
function renderList() {
  const list = document.getElementById('js-list');
  const show = visible();
 
  if (!show.length) {
    list.innerHTML = `
      <li class="empty-state">
        <svg viewBox="0 0 48 48" fill="none" stroke="currentColor" stroke-width="1.5"
             stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <rect x="8" y="6" width="32" height="38" rx="4"/>
          <line x1="15" y1="16" x2="33" y2="16"/>
          <line x1="15" y1="23" x2="33" y2="23"/>
          <line x1="15" y1="30" x2="24" y2="30"/>
        </svg>
        <p>No tasks here — add one above.</p>
      </li>`;
    return;
  }
 
  list.innerHTML = show.map(cardHTML).join('');
}
 
/** Call this after every state change */
function render() {
  renderStats();
  renderProgress();
  renderList();
}
 
/* ----------------------------------------------------------
   5. ACTION HANDLERS
---------------------------------------------------------- */
 
/** Show a brief toast message at the bottom of the screen */
let toastTimer;
function showToast(msg) {
  const t = document.getElementById('js-toast');
  t.textContent = msg;
  t.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => t.classList.remove('show'), 2200);
}
 
/** Add a new task */
function handleAdd() {
  const inp = document.getElementById('js-input');
  const pri = document.getElementById('js-priority');
  const title = inp.value.trim();
 
  if (!title) {
    inp.focus();
    inp.style.borderColor = '#EF4444';
    setTimeout(() => inp.style.borderColor = '', 700);
    return;
  }
 
  tasks.unshift({
    id:        uid(),
    title:     title,
    priority:  pri.value,
    done:      false,
    createdAt: Date.now()
  });
 
  saveToStorage();
  render();
  showToast('Task added ✓');
 
  inp.value   = '';
  pri.value   = 'medium';
  inp.focus();
}
 
/** Toggle done / not done */
function handleToggle(id) {
  const t = tasks.find(t => t.id === id);
  if (!t) return;
  t.done = !t.done;
  saveToStorage();
  render();
  showToast(t.done ? 'Marked as done 🎉' : 'Marked as open');
}
 
/** Delete a task */
function handleDelete(id) {
  tasks = tasks.filter(t => t.id !== id);
  saveToStorage();
  render();
  showToast('Task deleted');
}
 
/** Inline edit: swap title div → text input */
function handleEdit(id) {
  const task = tasks.find(t => t.id === id);
  if (!task) return;
 
  const card  = document.querySelector(`.task-card[data-id="${id}"]`);
  const body  = card.querySelector('.task-body');
  const inp   = document.createElement('input');
 
  inp.className = 'edit-input';
  inp.type      = 'text';
  inp.value     = task.title;
  inp.maxLength = 120;
  inp.setAttribute('aria-label', 'Edit task title');
 
  body.querySelector('.task-title').replaceWith(inp);
  inp.focus();
  inp.select();
 
  function commit() {
    const val = inp.value.trim();
    if (val) task.title = val;
    saveToStorage();
    render();
  }
 
  inp.addEventListener('keydown', e => {
    if (e.key === 'Enter')  { e.preventDefault(); commit(); }
    if (e.key === 'Escape') render();   // cancel
  });
  inp.addEventListener('blur', commit);
}
 
/* ----------------------------------------------------------
   6. EVENT LISTENERS
---------------------------------------------------------- */
 
// Add button
document.getElementById('js-add-btn').addEventListener('click', handleAdd);
 
// Enter key in input
document.getElementById('js-input').addEventListener('keydown', e => {
  if (e.key === 'Enter') handleAdd();
});
 
// Filter pills
document.querySelectorAll('.filter-btn').forEach(btn => {
  btn.addEventListener('click', () => {
    activeFilter = btn.dataset.filter;
    document.querySelectorAll('.filter-btn')
      .forEach(b => b.classList.toggle('active', b === btn));
    renderList();
  });
});
 
// Task card actions — event delegation on the list
document.getElementById('js-list').addEventListener('click', e => {
  const btn  = e.target.closest('[data-action]');
  const card = e.target.closest('[data-id]');
  if (!btn || !card) return;
 
  const id     = card.dataset.id;
  const action = btn.dataset.action;
 
  if (action === 'toggle') handleToggle(id);
  if (action === 'edit')   handleEdit(id);
  if (action === 'delete') handleDelete(id);
});
 
/* ----------------------------------------------------------
   7. INIT
---------------------------------------------------------- */
function init() {
  // Show today's date
  document.getElementById('js-date').textContent = new Date().toLocaleDateString('en-IN', {
    weekday: 'long', day: 'numeric', month: 'long', year: 'numeric'
  });
 
  // Load saved data
  loadFromStorage();
 
  // Seed demo tasks on first visit
  if (!tasks.length) {
    tasks = [
      { id: uid(), title: 'Review project proposal',       priority: 'high',   done: false, createdAt: Date.now() - 7_200_000 },
      { id: uid(), title: 'Send weekly status update',     priority: 'medium', done: false, createdAt: Date.now() - 3_600_000 },
      { id: uid(), title: 'Buy groceries',                 priority: 'low',    done: true,  createdAt: Date.now() - 86_400_000 },
      { id: uid(), title: 'Schedule team retrospective',   priority: 'medium', done: false, createdAt: Date.now() - 1_800_000 },
    ];
    saveToStorage();
  }
 
  render();
}
 
init();
</script>
</body>
</html>
