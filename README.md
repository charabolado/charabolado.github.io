    <!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Calculadora de Mana · Professional (Verde)</title>
<style> :root {
  --bg-primary: linear-gradient(160deg, #050a08 0%, #0a1510 40%, #071208 100%);
  --bg-card: rgba(12, 22, 18, 0.98);
  --text-primary: #e8f5e9;
  --text-secondary: #8aab94;
  --primary: #22c55e;
  --secondary: #16a34a;
  --success: #4ade80;
  --danger: #ef4444;
  --warning: #f59e0b;
  --border: #1a3d2b;
  --shadow: 0 20px 60px rgba(0,0,0,0.55);
  --section-bg: linear-gradient(135deg, #0c1a14 0%, #0a1610 100%);
} [data-theme="dark"] {
  --bg-primary: linear-gradient(160deg, #050a08 0%, #0a1510 40%, #071208 100%);
  --bg-card: rgba(12, 22, 18, 0.98);
  --text-primary: #e8f5e9;
  --text-secondary: #8aab94;
  --primary: #22c55e;
  --secondary: #16a34a;
  --border: #1a3d2b;
  --section-bg: linear-gradient(135deg, #0c1a14 0%, #0a1610 100%);
}
[data-theme="light"] {
  --bg-primary: linear-gradient(135deg, #ecfdf5 0%, #d1fae5 100%);
  --bg-card: rgba(255,255,255,0.98);
  --text-primary: #064e3b;
  --text-secondary: #047857;
  --primary: #16a34a;
  --secondary: #15803d;
  --border: #a7f3d0;
  --section-bg: linear-gradient(135deg, #f0fdf4 0%, #ecfdf5 100%);
} * { margin:0; padding:0; box-sizing:border-box; } body { font-family:'Inter',sans-serif; background:var(--bg-primary); min-height:100vh; padding:20px; color:var(--text-primary); transition:background 0.3s,color 0.3s; }
    /* VERSION BADGE */
    .version-badge {
        position: fixed; top: 80px; right: 20px; z-index: 1001;
        background: linear-gradient(135deg, #7c3aed, #6d28d9);
        color: white; padding: 8px 16px; border-radius: 100px;
        font-size: 0.78em; font-weight: 800; letter-spacing: 0.05em;
        box-shadow: 0 4px 20px rgba(124,58,237,0.5);
        font-family: 'Orbitron', sans-serif;
        animation: badge-pulse 2s ease-in-out infinite;
    }
    @keyframes badge-pulse {
        0%,100%{ box-shadow: 0 4px 20px rgba(239,68,68,0.5); }
        50%{ box-shadow: 0 4px 30px rgba(124,58,237,0.9); }
    }

    #bg-status-bar { position:fixed; bottom:0; left:0; right:0; padding:10px 20px; background:rgba(0,0,0,0.85); color:#fff; font-size:0.82em; font-family:'Orbitron',monospace; display:flex; align-items:center; gap:12px; z-index:9999; backdrop-filter:blur(10px); border-top:1px solid rgba(255,255,255,0.1); }
    #bg-status-bar .dot { width:8px; height:8px; border-radius:50%; flex-shrink:0; animation:pulse-dot 2s ease-in-out infinite; }
    .dot-green { background:#10b981; box-shadow:0 0 8px #10b981; }
    .dot-yellow { background:#f59e0b; box-shadow:0 0 8px #f59e0b; }
    .dot-red { background:#ef4444; box-shadow:0 0 8px #ef4444; }
    @keyframes pulse-dot { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:0.5;transform:scale(0.7)} }
    #bg-status-text { flex:1; }
    #bg-enable-btn { padding:6px 14px; border-radius:8px; border:none; font-size:0.85em; font-weight:700; cursor:pointer; background:#667eea; color:white; transition:all 0.2s; font-family:'Orbitron',monospace; }
    #bg-enable-btn:hover { background:#5568d3; transform:scale(1.05); }
    #bg-enable-btn.hidden { display:none; }

    #toast-container { position:fixed; top:20px; left:50%; transform:translateX(-50%); z-index:10000; display:flex; flex-direction:column; gap:10px; pointer-events:none; width:min(500px,90vw); }
    .toast { background:#1a1a2e; color:white; padding:16px 22px; border-radius:14px; border-left:4px solid #10b981; box-shadow:0 8px 32px rgba(0,0,0,0.5); font-weight:600; font-size:1em; pointer-events:all; animation:toast-in 0.4s cubic-bezier(0.34,1.56,0.64,1) forwards; display:flex; align-items:center; gap:12px; }
    .toast.warning { border-left-color:#f59e0b; }
    .toast.error { border-left-color:#ef4444; }
    @keyframes toast-in { from{opacity:0;transform:translateY(-20px) scale(0.9)} to{opacity:1;transform:translateY(0) scale(1)} }
    @keyframes toast-out { from{opacity:1;transform:translateY(0) scale(1)} to{opacity:0;transform:translateY(-20px) scale(0.9)} }

    .settings-toggle { position:fixed; top:20px; right:20px; z-index:1000; display:flex; gap:10px; }
    .settings-btn { width:50px; height:50px; border-radius:50%; background:var(--bg-card); border:2px solid var(--border); cursor:pointer; display:flex; align-items:center; justify-content:center; font-size:1.5em; transition:all 0.3s; box-shadow:0 4px 12px rgba(0,0,0,0.15); }
    .settings-btn:hover { transform:translateY(-2px); box-shadow:0 8px 20px rgba(0,0,0,0.25); }
    .settings-panel { position:fixed; top:0; right:-400px; width:400px; height:100vh; background:var(--bg-card); box-shadow:-5px 0 30px rgba(0,0,0,0.3); padding:30px; z-index:999; transition:right 0.4s cubic-bezier(0.4,0,0.2,1); overflow-y:auto; }
    .settings-panel.active { right:0; }
    .settings-header { display:flex; justify-content:space-between; align-items:center; margin-bottom:30px; padding-bottom:20px; border-bottom:2px solid var(--border); }
    .settings-header h2 { font-family:'Orbitron',sans-serif; font-size:1.8em; color:var(--primary); }
    .close-settings { background:none; border:none; font-size:2em; cursor:pointer; color:var(--text-secondary); transition:color 0.2s; }
    .close-settings:hover { color:var(--danger); }
    .setting-group { margin-bottom:30px; }
    .setting-group h3 { font-size:1.1em; margin-bottom:15px; color:var(--text-primary); font-weight:600; }
    .setting-item { display:flex; justify-content:space-between; align-items:center; padding:15px; background:var(--section-bg); border-radius:12px; margin-bottom:10px; transition:all 0.2s; }
    .setting-item:hover { transform:translateX(5px); }
    .toggle-switch { position:relative; width:60px; height:30px; }
    .toggle-switch input { opacity:0; width:0; height:0; }
    .toggle-slider { position:absolute; cursor:pointer; top:0; left:0; right:0; bottom:0; background-color:#cbd5e1; transition:0.4s; border-radius:30px; }
    .toggle-slider:before { position:absolute; content:""; height:22px; width:22px; left:4px; bottom:4px; background:white; transition:0.4s; border-radius:50%; }
    input:checked + .toggle-slider { background:linear-gradient(135deg,var(--primary),var(--secondary)); }
    input:checked + .toggle-slider:before { transform:translateX(30px); }
    .color-picker-group { display:grid; grid-template-columns:repeat(4,1fr); gap:10px; margin-top:10px; }
    .color-option { width:100%; aspect-ratio:1; border-radius:12px; border:3px solid transparent; cursor:pointer; transition:all 0.2s; position:relative; }
    .color-option:hover { transform:scale(1.1); border-color:var(--text-primary); }
    .color-option.active { border-color:var(--text-primary); box-shadow:0 0 0 4px rgba(102,126,234,0.2); }
    .color-option::after { content:'✓'; position:absolute; top:50%; left:50%; transform:translate(-50%,-50%); color:white; font-size:1.5em; font-weight:bold; opacity:0; transition:opacity 0.2s; }
    .color-option.active::after { opacity:1; }
    .icon-picker-group { display:grid; grid-template-columns:repeat(5,1fr); gap:10px; margin-top:10px; }
    .icon-option { aspect-ratio:1; border-radius:12px; border:2px solid var(--border); cursor:pointer; display:flex; align-items:center; justify-content:center; font-size:1.5em; transition:all 0.2s; background:var(--section-bg); }
    .icon-option:hover { transform:scale(1.1); border-color:var(--primary); }
    .icon-option.active { background:linear-gradient(135deg,var(--primary),var(--secondary)); color:white; border-color:transparent; }

    
    /* === MAIN MODE NAV === */
    .main-nav {
        display:flex; gap:12px; justify-content:center; margin-bottom:30px; flex-wrap:wrap;
    }
    .main-nav-btn {
        padding:14px 28px; border-radius:14px; border:2px solid var(--border);
        background:var(--bg-card); color:var(--text-primary); font-weight:700; font-size:1.05em;
        cursor:pointer; transition:all 0.3s; font-family:'Orbitron',sans-serif;
    }
    .main-nav-btn:hover { transform:translateY(-2px); box-shadow:0 8px 20px rgba(0,0,0,0.15); border-color:var(--primary); }
    .main-nav-btn.active {
        background:linear-gradient(135deg,var(--primary),var(--secondary));
        color:white; border-color:transparent; box-shadow:0 8px 25px rgba(102,126,234,0.4);
    }
    .mode-panel { display:none; }
    .mode-panel.active { display:block; }

    /* Time/Food styles */
    .tf-grid {
        display:grid; grid-template-columns:repeat(auto-fill,minmax(160px,1fr)); gap:14px;
    }
    .tf-card {
        background:var(--bg-card); border:2px solid var(--border); border-radius:14px;
        padding:16px 12px; text-align:center; cursor:pointer; transition:all 0.25s;
    }
    .tf-card:hover { transform:translateY(-4px); border-color:var(--primary); box-shadow:0 10px 25px rgba(102,126,234,0.2); }
    .tf-card.active { border-color:var(--primary); background:linear-gradient(135deg,#dbeafe,#bfdbfe); }
    [data-theme="dark"] .tf-card.active { background:linear-gradient(135deg,#1e3a8a,#1e40af); }
    .tf-emoji { font-size:2em; margin-bottom:6px; }
    .tf-name { font-weight:700; font-size:0.92em; color:var(--primary); }
    .tf-mana { font-size:0.82em; color:var(--text-secondary); margin-top:4px; }

    .tf-detail {
        margin-top:30px; padding:30px; background:var(--section-bg); border-radius:20px; border:2px solid var(--border);
    }
    .tf-detail-header { display:flex; align-items:center; gap:16px; margin-bottom:24px; flex-wrap:wrap; }
    .tf-detail-title { font-family:'Orbitron',sans-serif; font-size:1.8em; color:var(--primary); }
    .tf-spell { background:var(--primary); color:white; padding:6px 14px; border-radius:8px; font-weight:600; font-size:0.95em; }

    .tf-compare {
        display:grid; grid-template-columns:1fr 1fr; gap:24px; margin-top:20px;
    }
    @media(max-width:800px){ .tf-compare{ grid-template-columns:1fr; } }
    .tf-col {
        background:var(--bg-card); border-radius:16px; padding:24px; border:2px solid var(--border);
    }
    .tf-col h3 { font-family:'Orbitron',sans-serif; margin-bottom:12px; color:var(--secondary); }
    .tf-time { font-size:1.4em; font-weight:800; margin-bottom:16px; color:var(--primary); }
    .tf-foods { display:grid; grid-template-columns:repeat(auto-fill,minmax(110px,1fr)); gap:10px; }
    .tf-food {
        background:var(--section-bg); border-radius:10px; padding:10px; text-align:center; border:1px solid var(--border);
    }
    .tf-food-emoji { font-size:1.6em; }
    .tf-food-qty { font-weight:800; font-size:1.1em; color:var(--primary); }
    .tf-food-name { font-size:0.75em; color:var(--text-secondary); }

    /* Database table */
    .db-controls { display:flex; gap:12px; flex-wrap:wrap; margin-bottom:20px; align-items:center; }
    .db-search {
        flex:1; min-width:220px; padding:14px 18px; border:2px solid var(--border); border-radius:12px;
        background:var(--bg-card); color:var(--text-primary); font-size:1em;
    }
    .db-search:focus { outline:none; border-color:var(--primary); }
    .db-filter {
        padding:12px 16px; border:2px solid var(--border); border-radius:12px;
        background:var(--bg-card); color:var(--text-primary); font-weight:600; cursor:pointer;
    }
    .db-table-wrap { overflow-x:auto; border-radius:16px; border:2px solid var(--border); }
    table.db-table { width:100%; border-collapse:collapse; background:var(--bg-card); table-layout:fixed; }
    table.db-table th {
        background:linear-gradient(135deg,var(--primary),var(--secondary)); color:white;
        padding:14px 10px; text-align:left; font-size:0.8em; white-space:nowrap; font-weight:700;
    }
    table.db-table td { padding:12px 10px; border-bottom:1px solid var(--border); font-size:0.9em; vertical-align:middle; overflow:hidden; text-overflow:ellipsis; }
    table.db-table tr:hover td { background:rgba(34,197,94,0.1); }
    table.db-table th:nth-child(1), table.db-table td:nth-child(1) { width:56px; text-align:center; }
    table.db-table th:nth-child(2), table.db-table td:nth-child(2) { width:22%; }
    table.db-table th:nth-child(3), table.db-table td:nth-child(3) { width:16%; }
    table.db-table th:nth-child(4), table.db-table td:nth-child(4) { width:18%; }
    table.db-table th:nth-child(5), table.db-table td:nth-child(5) { width:80px; text-align:center; }
    table.db-table th:nth-child(6), table.db-table td:nth-child(6) { width:64px; text-align:center; }
    table.db-table th:nth-child(7), table.db-table td:nth-child(7) { width:70px; text-align:center; }
    table.db-table th:nth-child(8), table.db-table td:nth-child(8) { width:64px; text-align:center; }
    table.db-table th:nth-child(9), table.db-table td:nth-child(9) { width:100px; text-align:center; }
    .premium-badge { background:#f59e0b; color:#1a1a2e; padding:3px 8px; border-radius:6px; font-size:0.75em; font-weight:800; }
    .voc-tag { display:inline-block; background:var(--section-bg); padding:2px 8px; border-radius:6px; margin:2px; font-size:0.8em; border:1px solid var(--border); }

    .add-rune-btn {
        margin-top:10px; padding:10px 18px; background:linear-gradient(135deg,var(--success),#059669);
        color:white; border:none; border-radius:10px; font-weight:700; cursor:pointer; font-size:0.9em;
    }
    .add-rune-btn:hover { transform:translateY(-2px); }

    .main-container { max-width:1400px; margin:0 auto; }
    .header { text-align:center; margin-bottom:40px; }
    h1 { font-family:'Orbitron',sans-serif; color:var(--text-primary); font-size:3.5em; font-weight:900; text-shadow:0 4px 12px rgba(0,0,0,0.2); letter-spacing:2px; margin-bottom:15px; }
    .subtitle { color:var(--text-secondary); font-size:1.2em; font-weight:300; }
    .tabs-controls { display:flex; flex-direction:column; gap:15px; margin-bottom:30px; }
    .tab-row { display:flex; gap:15px; align-items:center; flex-wrap:wrap; background:var(--bg-card); padding:15px; border-radius:15px; backdrop-filter:blur(20px); border:2px solid var(--border); transition:all 0.3s; }
    .tab-row:hover { transform:translateY(-2px); box-shadow:var(--shadow); }
    .tab-icon { width:45px; height:45px; border-radius:12px; display:flex; align-items:center; justify-content:center; font-size:1.5em; background:var(--section-bg); flex-shrink:0; }
    .tab-button { padding:12px 28px; background:var(--section-bg); color:var(--text-primary); border:2px solid var(--border); border-radius:12px; cursor:pointer; transition:all 0.3s; font-weight:600; font-size:1em; }
    .tab-button:hover { transform:translateY(-2px); box-shadow:0 8px 20px rgba(0,0,0,0.15); }
    .tab-button.active { background:linear-gradient(135deg,var(--primary),var(--secondary)); color:white; border-color:transparent; }
    .add-tab-btn { padding:15px 30px; background:linear-gradient(135deg,var(--success),#059669); color:white; border:none; border-radius:12px; cursor:pointer; font-weight:700; font-size:1.1em; transition:all 0.3s; box-shadow:0 8px 20px rgba(16,185,129,0.3); }
    .add-tab-btn:hover { transform:translateY(-3px); box-shadow:0 12px 30px rgba(16,185,129,0.5); }
    .remove-tab-btn { padding:12px 24px; background:linear-gradient(135deg,var(--danger),#dc2626); color:white; border:none; border-radius:12px; cursor:pointer; font-weight:600; transition:all 0.3s; }
    .remove-tab-btn:hover { transform:translateY(-2px); box-shadow:0 8px 20px rgba(239,68,68,0.4); }
    .container { background:var(--bg-card); border-radius:25px; padding:40px; box-shadow:var(--shadow); display:none; }
    .container.active { display:block; }
    .section { margin-bottom:35px; padding:30px; background:var(--section-bg); border-radius:20px; border:2px solid var(--border); transition:all 0.3s; }
    .section:hover { transform:translateY(-2px); box-shadow:0 12px 30px rgba(0,0,0,0.08); }
    .section-title { font-family:'Orbitron',sans-serif; font-size:1.6em; color:var(--primary); margin-bottom:20px; font-weight:700; display:flex; align-items:center; gap:10px; }
    .tab-name-input { flex:1; padding:14px 20px; border:2px solid var(--border); background:var(--bg-card); color:var(--text-primary); border-radius:12px; font-size:1.1em; font-weight:600; transition:all 0.3s; }
    .tab-name-input:focus { outline:none; border-color:var(--primary); box-shadow:0 0 0 4px rgba(102,126,234,0.1); }
    .promotion-options { display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:20px; }
    .promotion-btn { padding:20px; border:3px solid var(--border); background:var(--bg-card); border-radius:16px; cursor:pointer; transition:all 0.3s; text-align:center; }
    .promotion-btn:hover { transform:translateY(-4px); box-shadow:0 12px 30px rgba(102,126,234,0.2); border-color:var(--primary); }
    .promotion-btn.active { background:linear-gradient(135deg,var(--primary),var(--secondary)); color:white; border-color:transparent; box-shadow:0 8px 25px rgba(102,126,234,0.4); }
    .promotion-btn div { font-size:1.3em; font-weight:700; margin-bottom:8px; }
    .promotion-btn small { font-size:0.95em; opacity:0.9; }
    .runes-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:20px; }
    .rune-option { display:flex; align-items:center; gap:15px; padding:20px; background:var(--bg-card); border:3px solid var(--border); border-radius:16px; cursor:pointer; transition:all 0.3s; }
    .rune-option:hover { transform:translateY(-4px); box-shadow:0 12px 30px rgba(102,126,234,0.2); border-color:var(--primary); }
    .rune-option.selected { background:linear-gradient(135deg,#dbeafe,#bfdbfe); border-color:var(--primary); box-shadow:0 0 20px rgba(102,126,234,0.3); }
    [data-theme="dark"] .rune-option.selected { background:linear-gradient(135deg,#1e3a8a,#1e40af); }
    .rune-image { width:60px; height:60px; border-radius:12px; display:flex; align-items:center; justify-content:center; flex-shrink:0; overflow:hidden; border:2px solid var(--border); background:var(--section-bg); }
    .rune-image img { width:100%; height:100%; object-fit:contain; }
    .rune-info { flex:1; }
    .rune-name { font-weight:700; color:var(--primary); font-size:1.2em; margin-bottom:4px; }
    .rune-mana { color:var(--text-secondary); font-size:0.95em; }
    .rune-time { color:var(--secondary); font-size:0.9em; font-weight:600; margin-top:6px; }
    .sound-selector { display:grid; grid-template-columns:repeat(auto-fit,minmax(180px,1fr)); gap:15px; }
    .sound-option { position:relative; padding:20px; background:var(--bg-card); border:3px solid var(--border); border-radius:16px; cursor:pointer; transition:all 0.3s; text-align:center; }
    .sound-option:hover { transform:translateY(-3px); box-shadow:0 8px 20px rgba(0,0,0,0.1); border-color:var(--primary); }
    .sound-option.active { background:linear-gradient(135deg,var(--primary),var(--secondary)); color:white; border-color:transparent; box-shadow:0 8px 25px rgba(102,126,234,0.4); }
    .sound-name { font-weight:600; font-size:1.05em; margin-bottom:10px; }
    .volume-control { display:flex; align-items:center; gap:8px; margin-top:10px; }
    .volume-slider { flex:1; height:6px; border-radius:3px; background:rgba(0,0,0,0.1); outline:none; -webkit-appearance:none; }
    .sound-option.active .volume-slider { background:rgba(255,255,255,0.3); }
    .volume-slider::-webkit-slider-thumb { -webkit-appearance:none; width:16px; height:16px; border-radius:50%; background:var(--primary); cursor:pointer; }
    .sound-option.active .volume-slider::-webkit-slider-thumb { background:white; }
    .volume-label { font-size:0.85em; font-weight:600; min-width:35px; }
    .timer-section { text-align:center; padding:40px; background:linear-gradient(135deg,var(--primary) 0%,var(--secondary) 100%); border-radius:20px; color:white; box-shadow:0 8px 30px rgba(102,126,234,0.4); }
    .timer-display { font-family:'Orbitron',monospace; font-size:4em; font-weight:900; margin:30px 0; text-shadow:0 0 30px rgba(255,255,255,0.5); letter-spacing:8px; }
    .timer-display.finishing { animation:flash-timer 0.5s ease-in-out infinite; }
    @keyframes flash-timer { 0%,100%{opacity:1} 50%{opacity:0.3} }
    .timer-progress { width:100%; height:8px; background:rgba(255,255,255,0.2); border-radius:4px; margin-bottom:25px; overflow:hidden; }
    .timer-progress-bar { height:100%; background:rgba(255,255,255,0.8); border-radius:4px; transition:width 0.5s linear; box-shadow:0 0 10px rgba(255,255,255,0.5); }
    .timer-status { font-size:1em; font-weight:700; margin-bottom:15px; padding:8px 20px; border-radius:20px; display:inline-block; }
    .timer-status.running { background:rgba(16,185,129,0.3); border:1px solid rgba(16,185,129,0.5); }
    .timer-status.paused { background:rgba(245,158,11,0.3); border:1px solid rgba(245,158,11,0.5); }
    .timer-status.stopped { background:rgba(255,255,255,0.1); border:1px solid rgba(255,255,255,0.2); }
    .timer-controls { display:flex; gap:20px; justify-content:center; flex-wrap:wrap; }
    .btn { padding:16px 40px; border:none; border-radius:12px; font-size:1.2em; font-weight:700; cursor:pointer; transition:all 0.3s; text-transform:uppercase; letter-spacing:1px; }
    .btn-start { background:linear-gradient(135deg,var(--success),#059669); color:white; box-shadow:0 8px 20px rgba(16,185,129,0.4); }
    .btn-start:hover { transform:translateY(-3px); box-shadow:0 12px 30px rgba(16,185,129,0.6); }
    .btn-stop { background:linear-gradient(135deg,var(--danger),#dc2626); color:white; box-shadow:0 8px 20px rgba(239,68,68,0.4); }
    .btn-stop:hover { transform:translateY(-3px); box-shadow:0 12px 30px rgba(239,68,68,0.6); }
    .btn-reset { background:linear-gradient(135deg,var(--warning),#d97706); color:white; box-shadow:0 8px 20px rgba(245,158,11,0.4); }
    .btn-reset:hover { transform:translateY(-3px); box-shadow:0 12px 30px rgba(245,158,11,0.6); }
    .custom-mana { display:flex; gap:15px; align-items:center; margin-top:20px; }
    .custom-mana input { flex:1; padding:16px 20px; border:3px solid var(--border); border-radius:12px; font-size:1.1em; background:var(--bg-card); color:var(--text-primary); transition:all 0.3s; }
    .custom-mana input:focus { outline:none; border-color:var(--primary); box-shadow:0 0 0 4px rgba(102,126,234,0.1); }
    .custom-mana button { padding:16px 32px; background:linear-gradient(135deg,var(--primary),var(--secondary)); color:white; border:none; border-radius:12px; cursor:pointer; font-weight:700; font-size:1.1em; transition:all 0.3s; }
    .custom-mana button:hover { transform:translateY(-2px); box-shadow:0 8px 25px rgba(102,126,234,0.4); }
    .settings-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(280px,1fr)); gap:20px; }
    .setting-option { display:flex; align-items:center; gap:12px; padding:18px 20px; background:var(--bg-card); border:3px solid var(--border); border-radius:12px; cursor:pointer; transition:all 0.3s; }
    .setting-option:hover { border-color:var(--primary); transform:translateY(-2px); }
    .setting-option input[type="checkbox"] { width:24px; height:24px; cursor:pointer; accent-color:var(--primary); }
    .setting-option label { cursor:pointer; font-size:1.05em; font-weight:600; }
    .alert { position:fixed; top:50%; left:50%; transform:translate(-50%,-50%); background:var(--bg-card); padding:50px; border-radius:25px; box-shadow:0 30px 80px rgba(0,0,0,0.5); z-index:10001; text-align:center; display:none; min-width:400px; }
    .alert h2 { font-family:'Orbitron',sans-serif; color:var(--success); font-size:2.5em; margin-bottom:15px; }
    .alert p { color:var(--text-primary); font-size:1.4em; font-weight:600; }
    .overlay { position:fixed; top:0; left:0; width:100%; height:100%; background:rgba(0,0,0,0.8); backdrop-filter:blur(5px); z-index:10000; display:none; }
    @media(max-width:768px) { h1{font-size:2.2em} .timer-display{font-size:2.5em} .container{padding:25px} .section{padding:20px} .settings-panel{width:100%;right:-100%} }
    .color-blue{background:linear-gradient(135deg,#667eea,#764ba2) !important}
    .color-green{background:linear-gradient(135deg,#10b981,#059669) !important}
    .color-red{background:linear-gradient(135deg,#ef4444,#dc2626) !important}
    .color-orange{background:linear-gradient(135deg,#f59e0b,#d97706) !important}
    .color-purple{background:linear-gradient(135deg,#8b5cf6,#7c3aed) !important}
    .color-pink{background:linear-gradient(135deg,#ec4899,#db2777) !important}
    .color-cyan{background:linear-gradient(135deg,#06b6d4,#0891b2) !important}
    .color-emerald{background:linear-gradient(135deg,#34d399,#10b981) !important}
    #body-spacer{height:50px}
</style>
</head>
<body>
🎵 20 SONS
<div class="settings-toggle">
    <button class="settings-btn" onclick="toggleSettings()" title="Configurações">⚙️</button>
    <button class="settings-btn" onclick="toggleDarkMode()" id="themeBtn" title="Alternar Tema">🌙</button>
</div>

<div class="settings-panel" id="settingsPanel">
    <div class="settings-header">
        <h2>⚙️ Configurações</h2>
        <button class="close-settings" onclick="toggleSettings()">×</button>
    </div>
    <div class="setting-group">
        <h3>🎨 Personalizar Aba Ativa</h3>
        <div class="setting-item"><span>Cor da Aba</span></div>
        <div class="color-picker-group">
            <div class="color-option color-blue active" onclick="setTabColor('blue')" data-color="blue"></div>
            <div class="color-option color-green" onclick="setTabColor('green')" data-color="green"></div>
            <div class="color-option color-red" onclick="setTabColor('red')" data-color="red"></div>
            <div class="color-option color-orange" onclick="setTabColor('orange')" data-color="orange"></div>
            <div class="color-option color-purple" onclick="setTabColor('purple')" data-color="purple"></div>
            <div class="color-option color-pink" onclick="setTabColor('pink')" data-color="pink"></div>
            <div class="color-option color-cyan" onclick="setTabColor('cyan')" data-color="cyan"></div>
            <div class="color-option color-emerald" onclick="setTabColor('emerald')" data-color="emerald"></div>
        </div>
        <div class="setting-item" style="margin-top:20px;"><span>Ícone da Aba</span></div>
        <div class="icon-picker-group">
            <div class="icon-option active" onclick="setTabIcon('⚡')" data-icon="⚡">⚡</div>
            <div class="icon-option" onclick="setTabIcon('🔥')" data-icon="🔥">🔥</div>
            <div class="icon-option" onclick="setTabIcon('💎')" data-icon="💎">💎</div>
            <div class="icon-option" onclick="setTabIcon('⭐')" data-icon="⭐">⭐</div>
            <div class="icon-option" onclick="setTabIcon('🎯')" data-icon="🎯">🎯</div>
            <div class="icon-option" onclick="setTabIcon('🏆')" data-icon="🏆">🏆</div>
            <div class="icon-option" onclick="setTabIcon('🎮')" data-icon="🎮">🎮</div>
            <div class="icon-option" onclick="setTabIcon('🚀')" data-icon="🚀">🚀</div>
            <div class="icon-option" onclick="setTabIcon('✨')" data-icon="✨">✨</div>
            <div class="icon-option" onclick="setTabIcon('🌟')" data-icon="🌟">🌟</div>
        </div>
    </div>
    <div class="setting-group">
        <h3>🔔 Notificações em Segundo Plano</h3>
        <div class="setting-item">
            <span>Ativar Notificações</span>
            <label class="toggle-switch">
                <input type="checkbox" id="notificationsToggle" onchange="toggleNotifications()">
                <span class="toggle-slider"></span>
            </label>
        </div>
    </div>
    <div class="setting-group">
        <h3>🌙 Aparência</h3>
        <div class="setting-item">
            <span>Modo Escuro</span>
            <label class="toggle-switch">
                <input type="checkbox" id="darkModeToggle" onchange="toggleDarkMode()">
                <span class="toggle-slider"></span>
            </label>
        </div>
    </div>
</div>

<div class="main-container">
    <div class="header">
        <h1>⚡ CALCULADORA DE MANA</h1>
        <p class="subtitle">Sistema Profissional de Regeneração - Blindones • Runas + Time/Food</p>
    </div>

    <div class="main-nav">
        <button class="main-nav-btn active" onclick="switchMode('mana')" id="nav-mana">⏱️ Mana Timer</button>
        <button class="main-nav-btn" onclick="switchMode('timefood')" id="nav-timefood">📜 Runes – Time / Food</button>
        <button class="main-nav-btn" onclick="switchMode('database')" id="nav-database">📋 Database de Runas</button>
    </div>

    <!-- MODE: MANA TIMER (original) -->
    <div class="mode-panel active" id="mode-mana">
        <div class="tabs-controls" id="tabsControls">
            <button class="add-tab-btn" onclick="addNewTab()">➕ ADICIONAR NOVA ABA</button>
        </div>
        <div id="tabsContent"></div>
    </div>

    <!-- MODE: TIME / FOOD -->
    <div class="mode-panel" id="mode-timefood">
        <div class="section">
            <div class="section-title">📜 Selecione uma Runa para ver Tempo + Food de 1 BP</div>
            <p style="color:var(--text-secondary);margin-bottom:20px;">Clique em uma runa. Dados completos de food/tempo disponíveis para Ultimate Healing. Os demais serão preenchidos assim que você mandar os prints.</p>
            <div class="tf-grid" id="tfGrid"></div>
            <div class="tf-detail" id="tfDetail" style="display:none;"></div>
        </div>
    </div>

    <!-- MODE: DATABASE -->
    <div class="mode-panel" id="mode-database">
        <div class="section">
            <div class="section-title">📋 Database Completa de Runas</div>
            <div class="db-controls">
                <input type="text" class="db-search" id="dbSearch" placeholder="🔍 Buscar por nome, spell, vocação..." oninput="filterDatabase()">
                <select class="db-filter" id="dbVocFilter" onchange="filterDatabase()">
                    <option value="">Todas Vocações</option>
                    <option value="Druid">Druid</option>
                    <option value="Sorcerer">Sorcerer</option>
                    <option value="Paladin">Paladin</option>
                </select>
                <select class="db-filter" id="dbPremFilter" onchange="filterDatabase()">
                    <option value="">Premium + Free</option>
                    <option value="true">Só Premium</option>
                    <option value="false">Só Free</option>
                </select>
            </div>
            <div class="db-table-wrap">
                <table class="db-table">
                    <thead>
                        <tr>
                            <th>ML Cast</th>
                            <th>Nome</th>
                            <th>Spell</th>
                            <th>Vocações</th>
                            <th>Premium</th>
                            <th>Mana</th>
                            <th>Charges</th>
                            <th>ML Use</th>
                            <th>Ação</th>
                        </tr>
                    </thead>
                    <tbody id="dbBody"></tbody>
                </table>
            </div>
        </div>
    </div>
</div>

<div id="body-spacer"></div>
<div id="bg-status-bar">
    <div class="dot dot-yellow" id="status-dot"></div>
    <span id="bg-status-text">Inicializando...</span>
    <button id="bg-enable-btn" class="hidden" onclick="enableBackground()">ATIVAR SEGUNDO PLANO</button>
</div>
<div class="overlay" id="overlay" onclick="closeAlert()"></div>
<div class="alert" id="alert">
    <h2>✅ RUNA PRONTA!</h2>
    <p id="alertMessage">Sua runa está pronta!</p>
    <button class="btn btn-start" onclick="closeAlert()" style="margin-top:25px;">FECHAR</button>
</div>
<div id="toast-container"></div>
<script id="worker-code" type="text/worker">
    let timers = {};
    let checkInterval = null;
    self.onmessage = function(e) {
        const { type, payload } = e.data;
        switch(type) {
            case 'SET_TIMER':
                timers[payload.tabId] = payload;
                if (!checkInterval) startChecking();
                break;
            case 'CLEAR_TIMER':
                delete timers[payload.tabId];
                if (Object.keys(timers).length === 0) stopChecking();
                break;
            case 'CLEAR_ALL':
                timers = {};
                stopChecking();
                break;
        }
    };
    function startChecking() {
        if (checkInterval) return;
        checkInterval = setInterval(checkAll, 500);
    }
    function stopChecking() {
        if (checkInterval) { clearInterval(checkInterval); checkInterval = null; }
    }
    function checkAll() {
        const now = Date.now();
        for (const tabId in timers) {
            const timer = timers[tabId];
            const elapsed = now - timer.startTimestamp;
            const remaining = timer.targetMs - elapsed;
            self.postMessage({ type:'TICK', tabId:parseInt(tabId), elapsed:Math.floor(elapsed/1000), remaining:Math.max(0,Math.floor(remaining/1000)), progress:Math.min(1,elapsed/timer.targetMs) });
            if (elapsed >= timer.targetMs && !timer.fired) {
                timer.fired = true;
                self.postMessage({ type:'TIMER_DONE', tabId:parseInt(tabId), name:timer.name, runeName:timer.runeName, sound:timer.sound, volumes:timer.volumes, autoReset:!!timer.autoReset });
                if (timer.autoReset) { timer.startTimestamp = Date.now(); timer.fired = false; }
                else { delete timers[tabId]; if (Object.keys(timers).length === 0) stopChecking(); }
            }
        }
    }
</script>
<script>
'use strict';

const RUNES_DATABASE = [
  {id:'lmm', name:'Light Magic Missile', spell:'Adori', mlCast:1, mlUse:0, mana:40, charges:5, voc:['Druid','Sorcerer','Paladin'], premium:false, emoji:'🟢'},
  {id:'pf', name:'Poison Field', spell:'Adevo Grav Pox', mlCast:2, mlUse:0, mana:50, charges:3, voc:['Druid','Sorcerer'], premium:false, emoji:'🟢'},
  {id:'ar', name:'Antidote Rune', spell:'Adana Pox', mlCast:4, mlUse:0, mana:50, charges:1, voc:['Druid'], premium:false, emoji:'⚪'},
  {id:'hmm', name:'Heavy Magic Missile', spell:'Adori Gran', mlCast:3, mlUse:1, mana:70, charges:5, voc:['Druid','Sorcerer','Paladin'], premium:false, emoji:'🟣'},
  {id:'ff', name:'Fire Field', spell:'Adevo Grav Flam', mlCast:3, mlUse:1, mana:60, charges:3, voc:['Druid','Sorcerer'], premium:false, emoji:'🔴'},
  {id:'ih', name:'Intense Healing Rune', spell:'Adura Gran', mlCast:4, mlUse:1, mana:60, charges:1, voc:['Druid'], premium:false, emoji:'🔵'},
  {id:'fb', name:'Fireball', spell:'Adori Flam', mlCast:5, mlUse:2, mana:60, charges:3, voc:['Druid','Sorcerer','Paladin'], premium:false, emoji:'🔴'},
  {id:'ef', name:'Energy Field', spell:'Adevo Grav Vis', mlCast:5, mlUse:3, mana:80, charges:3, voc:['Druid','Sorcerer'], premium:false, emoji:'🔵'},
  {id:'df', name:'Destroy Field', spell:'Adito Grav', mlCast:6, mlUse:3, mana:60, charges:3, voc:['Druid','Sorcerer','Paladin'], premium:false, emoji:'⚪'},
  {id:'ad', name:'Animate Dead', spell:'Adana Mort', mlCast:7, mlUse:4, mana:300, charges:2, voc:['Druid','Sorcerer'], premium:true, emoji:'🟣'},
  {id:'env', name:'Envenom', spell:'Adevo Res Pox', mlCast:7, mlUse:4, mana:100, charges:3, voc:['Druid'], premium:true, emoji:'🟢'},
  {id:'des', name:'Desintegrate', spell:'Adito Tera', mlCast:8, mlUse:4, mana:100, charges:3, voc:['Druid','Sorcerer','Paladin'], premium:true, emoji:'🟣'},
  {id:'pb', name:'Poisonbomb', spell:'Adevo Mas Pox', mlCast:8, mlUse:4, mana:130, charges:2, voc:['Druid'], premium:true, emoji:'🟢'},
  {id:'gfb', name:'Great Fireball', spell:'Adori Gran Flam', mlCast:9, mlUse:4, mana:120, charges:2, voc:['Druid','Sorcerer'], premium:false, emoji:'🔴'},
  {id:'cha', name:'Chameleon', spell:'Adevo Ina', mlCast:11, mlUse:4, mana:150, charges:1, voc:['Druid'], premium:false, emoji:'🟢'},
  {id:'uh', name:'Ultimate Healing Rune', spell:'Adura Vita', mlCast:11, mlUse:4, mana:100, charges:1, voc:['Druid'], premium:false, emoji:'🔵'},
  {id:'fbo', name:'Firebomb', spell:'Adevo Mas Flam', mlCast:9, mlUse:5, mana:150, charges:2, voc:['Druid','Sorcerer'], premium:false, emoji:'🔴'},
  {id:'cc', name:'Convince Creature', spell:'Adeta Sio', mlCast:10, mlUse:5, mana:100, charges:1, voc:['Druid'], premium:false, emoji:'🟢'},
  {id:'pw', name:'Poison Wall', spell:'Adevo Mas Grav Pox', mlCast:11, mlUse:5, mana:160, charges:4, voc:['Druid','Sorcerer'], premium:false, emoji:'🟢'},
  {id:'exp', name:'Explosion', spell:'Adevo Mas Hur', mlCast:12, mlUse:6, mana:180, charges:3, voc:['Druid','Sorcerer'], premium:false, emoji:'🟣'},
  {id:'sf', name:'Soulfire', spell:'Adevo Res Flam', mlCast:13, mlUse:7, mana:150, charges:2, voc:['Druid','Sorcerer'], premium:true, emoji:'🔴'},
  {id:'mw', name:'Magic Wall', spell:'Adevo Grav Tera', mlCast:14, mlUse:9, mana:250, charges:4, voc:['Sorcerer'], premium:true, emoji:'🟡'},
  {id:'ew', name:'Energy Wall', spell:'Adevo Mas Grav Vis', mlCast:18, mlUse:9, mana:250, charges:4, voc:['Druid','Sorcerer'], premium:false, emoji:'🔵'},
  {id:'eb', name:'Energy Bomb', spell:'Adevo Mas Vis', mlCast:18, mlUse:10, mana:220, charges:2, voc:['Sorcerer'], premium:true, emoji:'🔵'},
  {id:'fw', name:'Fire Wall', spell:'Adevo Mas Grav Flam', mlCast:13, mlUse:13, mana:200, charges:4, voc:['Druid','Sorcerer'], premium:false, emoji:'🔴'},
  {id:'sd', name:'Sudden Death', spell:'Adori Vita Vis', mlCast:25, mlUse:15, mana:220, charges:1, voc:['Sorcerer'], premium:false, emoji:'⚫'},
  {id:'par', name:'Paralyze', spell:'Adana Ani', mlCast:35, mlUse:18, mana:600, charges:1, voc:['Druid'], premium:true, emoji:'🔵'}
];

const FOOD_DATA = {
  lmm: {
    name: 'Light Magic Missile',
    spell: 'Adori',
    mana: 40,
    charges: 5,
    druid: {
      time: '1h 46min 40sec',
      foods: [{'name': 'Dragon Ham', 'qty': 9, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 18, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 25, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 36, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 45, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 60, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '1h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 7, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 14, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 19, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 27, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 34, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 45, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 50, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  pf: {
    name: 'Poison Field',
    spell: 'Adevo Grav Pox',
    mana: 50,
    charges: 3,
    druid: {
      time: '1h 40min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 9, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 17, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 23, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 34, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 42, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 56, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 63, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '1h 6min 40sec',
      foods: [{'name': 'Dragon Ham', 'qty': 6, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 12, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 16, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 23, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 28, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 38, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 42, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  hmm: {
    name: 'Heavy Magic Missile',
    spell: 'Adori Gran',
    mana: 70,
    charges: 5,
    druid: {
      time: '3h 6min 40sec',
      foods: [{'name': 'Dragon Ham', 'qty': 16, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 32, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 43, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 63, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 78, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 104, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 117, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '2h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 12, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 24, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 32, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 47, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 59, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 78, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 88, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  ff: {
    name: 'Fire Field',
    spell: 'Adevo Grav Flam',
    mana: 60,
    charges: 3,
    druid: {
      time: '2h 0min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 10, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 20, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 28, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 40, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 50, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 75, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '1h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 7, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 14, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 19, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 27, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 34, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 45, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 50, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  ar: {
    name: 'Antidote Rune',
    spell: 'Adana Pox',
    mana: 50,
    charges: 1,
    druid: {
      time: '1h 40min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 9, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 17, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 23, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 34, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 42, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 56, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 63, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '1h 6min 40sec',
      foods: [{'name': 'Dragon Ham', 'qty': 6, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 12, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 16, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 23, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 28, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 38, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 42, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  ih: {
    name: 'Intense Healing Rune',
    spell: 'Adura Gran',
    mana: 60,
    charges: 1,
    druid: {
      time: '2h 0min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 10, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 20, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 28, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 40, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 50, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 75, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '1h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 7, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 14, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 19, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 27, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 34, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 45, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 50, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  fb: {
    name: 'Fireball',
    spell: 'Adori Flam',
    mana: 60,
    charges: 3,
    druid: {
      time: '2h 40min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 14, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 27, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 37, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 54, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 89, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 100, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '2h 0min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 10, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 20, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 28, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 40, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 50, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 75, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  ef: {
    name: 'Energy Field',
    spell: 'Adevo Grav Vis',
    mana: 80,
    charges: 3,
    druid: {
      time: '2h 40min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 14, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 27, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 37, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 54, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 89, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 100, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '1h 46min 40sec',
      foods: [{'name': 'Dragon Ham', 'qty': 9, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 18, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 25, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 36, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 45, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 60, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  df: {
    name: 'Destroy Field',
    spell: 'Adito Grav',
    mana: 60,
    charges: 3,
    druid: {
      time: '2h 40min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 14, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 27, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 37, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 54, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 89, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 100, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '2h 0min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 10, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 20, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 28, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 40, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 50, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 75, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  ad: {
    name: 'Animate Dead',
    spell: 'Adana Mort',
    mana: 300,
    charges: 2,
    druid: {
      time: '10h 0min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 50, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 100, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 136, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 200, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 250, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 334, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 375, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '6h 40min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 34, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 91, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 134, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 167, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 223, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 250, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  env: {
    name: 'Envenom',
    spell: 'Adevo Res Pox',
    mana: 100,
    charges: 3,
    druid: {
      time: '3h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 17, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 34, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 46, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 84, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 112, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 125, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '2h 13min 20sec',
      foods: [{'name': 'Dragon Ham', 'qty': 12, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 23, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 31, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 45, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 56, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 75, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 84, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  des: {
    name: 'Desintegrate',
    spell: 'Adito Tera',
    mana: 100,
    charges: 3,
    druid: {
      time: '4h 26min 40sec',
      foods: [{'name': 'Dragon Ham', 'qty': 23, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 45, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 61, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 89, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 112, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 149, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 167, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '3h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 17, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 34, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 46, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 84, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 112, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 125, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  pb: {
    name: 'Poisonbomb',
    spell: 'Adevo Mas Pox',
    mana: 130,
    charges: 2,
    druid: {
      time: '4h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 22, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 44, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 59, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 87, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 109, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 145, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 163, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '2h 53min 20sec',
      foods: [{'name': 'Dragon Ham', 'qty': 15, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 29, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 40, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 58, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 73, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 97, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 109, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  gfb: {
    name: 'Great Fireball',
    spell: 'Adori Gran Flam',
    mana: 120,
    charges: 2,
    druid: {
      time: '4h 0min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 20, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 40, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 55, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 80, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 100, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 134, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 150, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '2h 40min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 14, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 27, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 37, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 54, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 89, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 100, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  cha: {
    name: 'Chameleon',
    spell: 'Adevo Ina',
    mana: 150,
    charges: 1,
    druid: {
      time: '5h 0min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 25, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 50, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 68, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 100, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 125, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 167, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 188, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '3h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 17, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 34, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 46, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 84, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 112, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 125, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  uh: {
    name: 'Ultimate Healing Rune',
    spell: 'Adura Vita',
    mana: 100,
    charges: 1,
    druid: {
      time: '3h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 17, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 34, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 46, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 84, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 112, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 125, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '2h 13min 20sec',
      foods: [{'name': 'Dragon Ham', 'qty': 12, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 23, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 31, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 45, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 56, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 75, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 84, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  fbo: {
    name: 'Firebomb',
    spell: 'Adevo Mas Flam',
    mana: 150,
    charges: 2,
    druid: {
      time: '5h 0min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 25, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 50, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 68, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 100, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 125, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 167, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 188, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '3h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 17, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 34, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 46, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 84, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 112, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 125, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  cc: {
    name: 'Convince Creature',
    spell: 'Adeta Sio',
    mana: 100,
    charges: 1,
    druid: {
      time: '3h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 17, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 34, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 46, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 84, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 112, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 125, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '2h 13min 20sec',
      foods: [{'name': 'Dragon Ham', 'qty': 12, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 23, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 31, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 45, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 56, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 75, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 84, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  pw: {
    name: 'Poison Wall',
    spell: 'Adevo Mas Grav Pox',
    mana: 160,
    charges: 4,
    druid: {
      time: '5h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 27, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 54, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 73, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 107, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 134, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 178, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 200, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '3h 33min 20sec',
      foods: [{'name': 'Dragon Ham', 'qty': 18, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 36, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 49, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 72, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 89, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 119, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 134, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  exp: {
    name: 'Explosion',
    spell: 'Adevo Mas Hur',
    mana: 180,
    charges: 3,
    druid: {
      time: '6h 0min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 30, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 60, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 82, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 120, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 150, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 200, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 225, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '4h 0min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 20, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 40, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 55, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 80, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 100, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 134, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 150, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  sf: {
    name: 'Soulfire',
    spell: 'Adevo Res Flam',
    mana: 150,
    charges: 2,
    druid: {
      time: '5h 0min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 25, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 50, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 68, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 100, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 125, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 167, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 188, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '3h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 17, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 34, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 46, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 84, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 112, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 125, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  mw: {
    name: 'Magic Wall',
    spell: 'Adevo Grav Tera',
    mana: 250,
    charges: 4,
    druid: {
      time: '8h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 42, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 84, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 113, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 167, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 209, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 278, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 313, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '5h 33min 20sec',
      foods: [{'name': 'Dragon Ham', 'qty': 28, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 56, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 76, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 112, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 139, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 186, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 209, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  ew: {
    name: 'Energy Wall',
    spell: 'Adevo Mas Grav Vis',
    mana: 250,
    charges: 4,
    druid: {
      time: '8h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 42, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 84, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 113, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 167, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 209, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 278, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 313, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '5h 33min 20sec',
      foods: [{'name': 'Dragon Ham', 'qty': 28, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 56, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 76, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 112, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 139, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 186, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 209, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  eb: {
    name: 'Energy Bomb',
    spell: 'Adevo Mas Vis',
    mana: 220,
    charges: 2,
    druid: {
      time: '7h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 37, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 74, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 100, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 147, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 184, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 245, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 275, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '4h 53min 20sec',
      foods: [{'name': 'Dragon Ham', 'qty': 25, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 49, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 98, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 123, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 163, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 184, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  fw: {
    name: 'Fire Wall',
    spell: 'Adevo Mas Grav Flam',
    mana: 200,
    charges: 4,
    druid: {
      time: '6h 40min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 34, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 91, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 134, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 167, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 223, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 250, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '4h 26min 40sec',
      foods: [{'name': 'Dragon Ham', 'qty': 23, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 45, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 61, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 89, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 112, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 149, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 167, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  sd: {
    name: 'Sudden Death',
    spell: 'Adori Vita Vis',
    mana: 220,
    charges: 1,
    druid: {
      time: '7h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 37, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 74, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 100, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 147, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 184, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 245, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 275, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '4h 53min 20sec',
      foods: [{'name': 'Dragon Ham', 'qty': 25, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 49, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 98, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 123, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 163, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 184, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
  par: {
    name: 'Paralyze',
    spell: 'Adana Ani',
    mana: 600,
    charges: 1,
    druid: {
      time: '20h 0min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 100, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 200, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 271, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 400, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 500, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 667, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 750, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    },
    elder: {
      time: '13h 20min 0sec',
      foods: [{'name': 'Dragon Ham', 'qty': 67, 'img': 'https://tibiantis.xyz/img/food/dragon_meat.gif'}, {'name': 'Ham', 'qty': 134, 'img': 'https://tibiantis.xyz/img/food/199.gif'}, {'name': 'Brown Mushroom', 'qty': 181, 'img': 'https://tibiantis.xyz/img/food/620.gif'}, {'name': 'Meat', 'qty': 267, 'img': 'https://tibiantis.xyz/img/food/200.gif'}, {'name': 'Fish', 'qty': 334, 'img': 'https://tibiantis.xyz/img/food/194.gif'}, {'name': 'White Mushroom', 'qty': 445, 'img': 'https://tibiantis.xyz/img/food/344.gif'}, {'name': 'Eggs', 'qty': 500, 'img': 'https://tibiantis.xyz/img/food/203.gif'}]
    }
  },
};


let tabs = [], activeTabId = null, tabCounter = 0;
let notificationsEnabled = false, darkMode = false;
let bgWorker = null, serviceWorkerReady = false;
let audioContext = null, pendingAlerts = [];

// ── TODOS OS 20 SONS (15 originais + 5 novos ultra altos) ───────────────
const soundConfigs = {
    // --- ALERTAS CURTOS ---
    'beep_hi':        { name: '🔔 Beep Agudo',        volume: 0.85, wave: 'sine',     pattern: [{freq:1200,d:0.12},{freq:0,d:0.08,gap:0},{freq:1200,d:0.12}] },
    'beep_lo':        { name: '🔕 Beep Grave',        volume: 0.9,  wave: 'sine',     pattern: [{freq:280,d:0.18},{freq:0,d:0.1},{freq:280,d:0.18}] },
    'double_click':   { name: '🖱️ Clique Duplo',      volume: 0.8,  wave: 'square',   pattern: [{freq:1800,d:0.04},{freq:0,d:0.06},{freq:1800,d:0.04}] },
    'tick':           { name: '⏱️ Tick',              volume: 0.75, wave: 'triangle', pattern: [{freq:2200,d:0.03}] },
    'tock':           { name: '⏱️ Tock',              volume: 0.8,  wave: 'triangle', pattern: [{freq:900,d:0.05}] },

    // --- SIRENES CURTAS ---
    'siren_up':       { name: '🚨 Sirene Sobe',       volume: 0.9,  wave: 'sawtooth', stack: true, pattern: [{freq:600,d:0.25,slide:1100},{freq:1100,d:0.25,slide:600}] },
    'siren_down':     { name: '🚨 Sirene Desce',      volume: 0.9,  wave: 'sawtooth', stack: true, pattern: [{freq:1000,d:0.3,slide:400}] },
    'police_short':   { name: '👮 Polícia Curto',     volume: 0.9,  wave: 'square',   pattern: [{freq:800,d:0.12},{freq:1000,d:0.12},{freq:800,d:0.12},{freq:1000,d:0.12}] },
    'ambulance':      { name: '🚑 Ambulância',        volume: 0.88, wave: 'sine',     pattern: [{freq:650,d:0.2},{freq:850,d:0.2},{freq:650,d:0.2}] },

    // --- JOGOS / ARCADE ---
    'coin':           { name: '🪙 Moeda',             volume: 0.85, wave: 'square',   pattern: [{freq:988,d:0.07},{freq:1319,d:0.18}] },
    'powerup':        { name: '⭐ Power Up',          volume: 0.85, wave: 'square',   pattern: [{freq:300,d:0.06},{freq:400,d:0.06},{freq:500,d:0.06},{freq:700,d:0.12}] },
    '1up':            { name: '🍄 1-UP',              volume: 0.85, wave: 'square',   pattern: [{freq:523,d:0.07},{freq:659,d:0.07},{freq:784,d:0.07},{freq:1047,d:0.15}] },
    'jump':           { name: '🦘 Pulo',              volume: 0.8,  wave: 'square',   pattern: [{freq:250,d:0.05,slide:600}] },
    'laser':          { name: '🔫 Laser',             volume: 0.85, wave: 'sawtooth', pattern: [{freq:1600,d:0.15,slide:200}] },
    'explosion':      { name: '💥 Explosão',          volume: 0.95, wave: 'sawtooth', stack: true, pattern: [{freq:120,d:0.08},{freq:80,d:0.12},{freq:40,d:0.25}] },
    'hit':            { name: '⚔️ Hit',               volume: 0.9,  wave: 'square',   pattern: [{freq:200,d:0.05},{freq:90,d:0.1}] },
    'crit':           { name: '💢 Critical',          volume: 0.92, wave: 'sawtooth', pattern: [{freq:150,d:0.04},{freq:400,d:0.06},{freq:80,d:0.12}] },
    'select':         { name: '✅ Select',            volume: 0.8,  wave: 'triangle', pattern: [{freq:600,d:0.05},{freq:900,d:0.08}] },
    'cancel':         { name: '❌ Cancel',            volume: 0.85, wave: 'triangle', pattern: [{freq:500,d:0.08},{freq:300,d:0.12}] },
    'levelup':        { name: '📈 Level Up',          volume: 0.85, wave: 'square',   pattern: [{freq:400,d:0.08},{freq:500,d:0.08},{freq:600,d:0.08},{freq:800,d:0.08},{freq:1000,d:0.15}] },
    'gameover':       { name: '☠️ Game Over',         volume: 0.9,  wave: 'sawtooth', pattern: [{freq:400,d:0.15},{freq:320,d:0.15},{freq:250,d:0.15},{freq:180,d:0.3}] },

    // --- NOTIFICAÇÕES ---
    'notify':         { name: '💬 Notify',            volume: 0.8,  wave: 'sine',     pattern: [{freq:880,d:0.1},{freq:1175,d:0.15}] },
    'message':        { name: '📨 Mensagem',          volume: 0.8,  wave: 'sine',     pattern: [{freq:700,d:0.08},{freq:0,d:0.05},{freq:700,d:0.08},{freq:0,d:0.05},{freq:900,d:0.12}] },
    'success':        { name: '🎉 Sucesso',           volume: 0.85, wave: 'sine',     pattern: [{freq:523,d:0.1},{freq:659,d:0.1},{freq:784,d:0.2}] },
    'error':          { name: '⚠️ Erro',              volume: 0.9,  wave: 'square',   pattern: [{freq:200,d:0.15},{freq:160,d:0.2}] },
    'warning':        { name: '⚡ Aviso',             volume: 0.88, wave: 'square',   pattern: [{freq:700,d:0.1},{freq:0,d:0.08},{freq:700,d:0.1},{freq:0,d:0.08},{freq:700,d:0.12}] },
    'ding':           { name: '🛎️ Ding',              volume: 0.8,  wave: 'sine',     pattern: [{freq:1400,d:0.25}] },
    'dong':           { name: '🛎️ Dong',              volume: 0.85, wave: 'sine',     pattern: [{freq:500,d:0.35}] },
    'chime':          { name: '✨ Chime',             volume: 0.8,  wave: 'sine',     pattern: [{freq:1047,d:0.12},{freq:1319,d:0.12},{freq:1568,d:0.2}] },

    // --- TIBIA / RPG ---
    'mana':           { name: '🔵 Mana',              volume: 0.8,  wave: 'sine',     pattern: [{freq:400,d:0.08},{freq:600,d:0.1},{freq:800,d:0.15}] },
    'heal':           { name: '💚 Heal',              volume: 0.8,  wave: 'sine',     pattern: [{freq:600,d:0.08},{freq:800,d:0.08},{freq:1000,d:0.08},{freq:1200,d:0.12}] },
    'rune':           { name: '📜 Runa',              volume: 0.85, wave: 'triangle', pattern: [{freq:500,d:0.06},{freq:750,d:0.08},{freq:1000,d:0.12}] },
    'spell':          { name: '✨ Spell',             volume: 0.85, wave: 'sawtooth', pattern: [{freq:300,d:0.08,slide:900},{freq:900,d:0.1}] },
    'death':          { name: '💀 Death',             volume: 0.9,  wave: 'sawtooth', pattern: [{freq:200,d:0.2,slide:60}] },
    'loot':           { name: '💎 Loot',              volume: 0.85, wave: 'square',   pattern: [{freq:800,d:0.05},{freq:1000,d:0.05},{freq:1200,d:0.05},{freq:1600,d:0.12}] },
    'door':           { name: '🚪 Porta',             volume: 0.85, wave: 'triangle', pattern: [{freq:150,d:0.08},{freq:100,d:0.12}] },
    'footstep':       { name: '👣 Passo',             volume: 0.8,  wave: 'triangle', pattern: [{freq:80,d:0.06}] },

    // --- ALARMES RÁPIDOS ---
    'alarm_fast':     { name: '⏰ Alarme Rápido',     volume: 0.92, wave: 'square',   pattern: [{freq:1000,d:0.08},{freq:0,d:0.05},{freq:1000,d:0.08},{freq:0,d:0.05},{freq:1000,d:0.08},{freq:0,d:0.05},{freq:1000,d:0.1}] },
    'buzzer':         { name: '📢 Buzzer',            volume: 0.9,  wave: 'sawtooth', pattern: [{freq:150,d:0.4}] },
    'horn':           { name: '📯 Buzina',            volume: 0.92, wave: 'sawtooth', stack: true, pattern: [{freq:350,d:0.35}] },
    'whistle':        { name: '🎵 Apito',             volume: 0.85, wave: 'sine',     pattern: [{freq:1800,d:0.15},{freq:2000,d:0.2}] },
    'bell_fast':      { name: '🔔 Sino Rápido',       volume: 0.85, wave: 'sine',     pattern: [{freq:1200,d:0.1},{freq:0,d:0.05},{freq:1200,d:0.1},{freq:0,d:0.05},{freq:1200,d:0.15}] },

    // --- ESPECIAIS ---
    'radar':          { name: '📡 Radar',             volume: 0.8,  wave: 'sine',     pattern: [{freq:1400,d:0.05},{freq:0,d:0.15},{freq:1400,d:0.05},{freq:0,d:0.15},{freq:1400,d:0.05}] },
    'sonar':          { name: '🌊 Sonar',             volume: 0.85, wave: 'sine',     pattern: [{freq:600,d:0.2,slide:200}] },
    'robot':          { name: '🤖 Robô',              volume: 0.85, wave: 'square',   pattern: [{freq:400,d:0.06},{freq:500,d:0.06},{freq:600,d:0.06},{freq:400,d:0.1}] },
    'glitch':         { name: '📺 Glitch',            volume: 0.85, wave: 'sawtooth', pattern: [{freq:100,d:0.03},{freq:800,d:0.03},{freq:200,d:0.03},{freq:1200,d:0.03},{freq:50,d:0.08}] },
    'zap':            { name: '⚡ Zap',               volume: 0.88, wave: 'sawtooth', pattern: [{freq:2000,d:0.04},{freq:400,d:0.08}] },
    'boop':           { name: '🔵 Boop',              volume: 0.8,  wave: 'sine',     pattern: [{freq:450,d:0.12}] },
    'pop':            { name: '🫧 Pop',               volume: 0.8,  wave: 'triangle', pattern: [{freq:600,d:0.04,slide:150}] },
    'drop':           { name: '📉 Drop',              volume: 0.85, wave: 'square',   pattern: [{freq:800,d:0.1,slide:150}] },
    'rise':           { name: '📈 Rise',              volume: 0.85, wave: 'square',   pattern: [{freq:150,d:0.15,slide:900}] },
    'fanfare':        { name: '🏆 Fanfarra',          volume: 0.88, wave: 'square',   pattern: [{freq:523,d:0.1},{freq:659,d:0.1},{freq:784,d:0.1},{freq:1047,d:0.25}] }
};


class ManaTab {
    constructor(id, name) {
        this.id = id; this.name = name || `Timer ${id}`;
        this.tibiaVersion = '7.4'; this.promotion = false;
        this.selectedMana = 0; this.selectedRuneName = '';
        this.targetTime = 0; this.currentDisplay = 0; this.progressDisplay = 0;
        this.isRunning = false; this.startTimestamp = null; this.pausedRemaining = null;
        this.selectedSound = 'beep_hi'; this.soundVolumes = {}; this.soundRepeatTimes = 2;
        this.autoReset = false; this.tabColor = 'blue'; this.tabIcon = '⚡';
        this.extraRunes = []; // runes added from Database (2nd row)
        Object.keys(soundConfigs).forEach(k => { this.soundVolumes[k] = soundConfigs[k].volume; });
    }
    calculateTime(mana) {
        const s = this.tibiaVersion === '7.4' ? (this.promotion ? 4 : 6) : (this.promotion ? 2 : 3);
        const t = this.tibiaVersion === '7.4' ? 1 : 2;
        return Math.ceil(mana / t) * s;
    }
    getRuneMana(r) {
        return this.tibiaVersion === '7.4' ? {IH:60,UH:100,HMM:70,GFB:120}[r] : {IH:240,UH:400,HMM:280,GFB:480}[r];
    }
    formatTime(s) {
        const sec = Math.max(0, Math.floor(s));
        return `${Math.floor(sec/60)}:${(sec%60).toString().padStart(2,'0')}`;
    }
    toStorage() {
        return { id:this.id, name:this.name, tibiaVersion:this.tibiaVersion, promotion:this.promotion,
            selectedMana:this.selectedMana, selectedRuneName:this.selectedRuneName, targetTime:this.targetTime,
            isRunning:this.isRunning, startTimestamp:this.startTimestamp, pausedRemaining:this.pausedRemaining,
            selectedSound:this.selectedSound, soundVolumes:this.soundVolumes, soundRepeatTimes:this.soundRepeatTimes||2,
            autoReset:this.autoReset, tabColor:this.tabColor, tabIcon:this.tabIcon,
            extraRunes:this.extraRunes || [] };
    }
    static fromStorage(d) {
        const t = new ManaTab(d.id, d.name);
        Object.assign(t, d);
        if (!t.extraRunes) t.extraRunes = [];
        if (!t.soundRepeatTimes) t.soundRepeatTimes = 2;
        if (!t.soundVolumes) t.soundVolumes = {};
        Object.keys(soundConfigs).forEach(k => {
            if (t.soundVolumes[k] === undefined) t.soundVolumes[k] = soundConfigs[k].volume;
        });
        return t;
    }
}

// ── AUDIO ──────────────────────────────────────────────────────────────
function getAudioContext() {
    if (!audioContext) audioContext = new (window.AudioContext || window.webkitAudioContext)();
    if (audioContext.state === 'suspended') audioContext.resume();
    return audioContext;
}

function playSound(soundType, customVolume) {
    try {
        const cfg = soundConfigs[soundType]; if (!cfg) return;
        const ctx = getAudioContext();
        const baseVol = customVolume !== undefined ? customVolume : (cfg.volume || 0.8);
        let t = ctx.currentTime;
        const wave = cfg.wave || 'square';

        cfg.pattern.forEach(note => {
            if (note.freq > 0) {
                const dur = Math.min(note.d || 0.1, 0.6);
                const nv = (note.vol !== undefined ? note.vol : 1) * baseVol;
                const type = note.type || wave;

                const osc = ctx.createOscillator();
                const g = ctx.createGain();
                osc.connect(g); g.connect(ctx.destination);
                osc.type = type;
                osc.frequency.setValueAtTime(note.freq, t);
                if (note.slide) {
                    osc.frequency.linearRampToValueAtTime(note.slide, t + dur);
                }
                g.gain.setValueAtTime(0.0001, t);
                g.gain.exponentialRampToValueAtTime(Math.max(nv, 0.001), t + 0.01);
                g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
                osc.start(t);
                osc.stop(t + dur + 0.02);

                // optional second layer only if cfg.stack
                if (cfg.stack) {
                    const osc2 = ctx.createOscillator();
                    const g2 = ctx.createGain();
                    osc2.connect(g2); g2.connect(ctx.destination);
                    osc2.type = type === 'sawtooth' ? 'square' : 'triangle';
                    osc2.frequency.setValueAtTime(note.freq * 1.01, t);
                    g2.gain.setValueAtTime(0.0001, t);
                    g2.gain.exponentialRampToValueAtTime(Math.max(nv * 0.35, 0.001), t + 0.01);
                    g2.gain.exponentialRampToValueAtTime(0.0001, t + dur);
                    osc2.start(t);
                    osc2.stop(t + dur + 0.02);
                }
            }
            t += (note.d || 0.1) + (note.gap || 0);
        });
    } catch(e) { console.warn('[Audio]', e); }
}

function playSoundRepeat(soundType, volumes, times) {
    const n = (times !== undefined && times !== null) ? times : 2; // sempre 2 vezes
    for (let i = 0; i < n; i++) {
        setTimeout(() => playSound(soundType, volumes ? volumes[soundType] : undefined), i * 700);
    }
}

// ── WORKER ─────────────────────────────────────────────────────────────
function initWorker() {
    try {
        const code = document.getElementById('worker-code').textContent;
        const blob = new Blob([code], { type:'application/javascript' });
        bgWorker = new Worker(URL.createObjectURL(blob));
        bgWorker.onmessage = handleWorkerMessage;
        bgWorker.onerror = () => { updateStatus('yellow','⚠️ Worker falhou — usando fallback'); initFallbackTimer(); };
        updateStatus('green','🟢 Worker ativo — timers rodam em segundo plano');
    } catch(e) {
        updateStatus('yellow','⚠️ Web Worker indisponível — usando fallback');
        initFallbackTimer();
    }
}

function handleWorkerMessage(e) {
    const { type, tabId } = e.data;
    if (type === 'TICK') {
        const tab = getTab(tabId); if (!tab) return;
        tab.currentDisplay = e.data.remaining;
        tab.progressDisplay = e.data.progress;
        updateTimerDisplayLive(tab);
        saveState();
    } else if (type === 'TIMER_DONE') {
        const tab = getTab(tabId);
        const autoReset = !!(e.data && e.data.autoReset);
        if (tab) {
            if (autoReset) {
                // Worker already restarted the clock — keep running
                tab.isRunning = true;
                tab.startTimestamp = Date.now();
                tab.currentDisplay = tab.targetTime;
                tab.progressDisplay = 0;
                tab.pausedRemaining = null;
            } else {
                tab.isRunning = false;
                tab.startTimestamp = null;
                tab.currentDisplay = 0;
                tab.progressDisplay = 1;
                tab.pausedRemaining = null;
            }
        }
        onTimerDone(e.data); saveState();
    }
}

function initFallbackTimer() {
    setInterval(() => {
        let needsRender = false;
        tabs.forEach(tab => {
            if (!tab.isRunning || !tab.startTimestamp) return;
            const elapsed = (Date.now() - tab.startTimestamp) / 1000;
            tab.currentDisplay = Math.max(0, tab.targetTime - elapsed);
            tab.progressDisplay = Math.min(1, elapsed / tab.targetTime);
            updateTimerDisplayLive(tab);
            if (elapsed >= tab.targetTime) {
                if (tab.autoReset && tab.selectedMana > 0) {
                    onTimerDone({ tabId:tab.id, name:tab.name, runeName:tab.selectedRuneName, sound:tab.selectedSound, volumes:tab.soundVolumes, autoReset:true });
                    tab.startTimestamp = Date.now();
                    tab.isRunning = true;
                    tab.currentDisplay = tab.targetTime;
                    tab.progressDisplay = 0;
                } else {
                    tab.isRunning = false; tab.startTimestamp = null; tab.currentDisplay = 0; tab.progressDisplay = 1;
                    onTimerDone({ tabId:tab.id, name:tab.name, runeName:tab.selectedRuneName, sound:tab.selectedSound, volumes:tab.soundVolumes, autoReset:false });
                }
                needsRender = true;
            }
        });
        if (needsRender) renderTabs();
        saveState();
    }, 500);
}

async function initServiceWorker() {
    if (!('serviceWorker' in navigator)) return;
    try {
        const reg = await navigator.serviceWorker.register('sw.js', { scope:'./' });
        serviceWorkerReady = true;
        navigator.serviceWorker.onmessage = e => { if (e.data?.type === 'SW_CHECK_TIMERS') checkAndNotifyFromSW(); };
        if (reg.active) reg.active.postMessage({ type:'START_BACKGROUND_CHECK' });
    } catch(e) { console.warn('[SW]', e); }
}

function checkAndNotifyFromSW() {
    tabs.forEach(tab => {
        if (!tab.isRunning || !tab.startTimestamp) return;
        if ((Date.now() - tab.startTimestamp) / 1000 >= tab.targetTime) sendDesktopNotification(tab.name, tab.selectedRuneName);
    });
}

async function toggleNotifications() {
    const cb = document.getElementById('notificationsToggle');
    if (!cb.checked) { notificationsEnabled = false; showToast('🔕 Notificações desativadas','warning'); return; }
    if (!('Notification' in window)) { cb.checked = false; showToast('❌ Navegador não suporta notificações','error'); return; }
    const perm = await Notification.requestPermission();
    if (perm === 'granted') {
        notificationsEnabled = true;
        new Notification('✅ Notificações Ativadas!', { body:'Avisos quando suas runas ficarem prontas.', tag:'mana-test' });
        showToast('✅ Notificações ativadas!');
        document.getElementById('bg-enable-btn').classList.add('hidden');
        updateStatusFromCapabilities();
    } else { cb.checked = false; notificationsEnabled = false; showToast('⚠️ Permissão negada.','warning'); }
}

function sendDesktopNotification(tabName, runeName) {
    if (!notificationsEnabled || Notification.permission !== 'granted') return;
    new Notification('⚡ RUNA PRONTA!', {
        body:`[${tabName}] Sua runa ${runeName} está pronta!`,
        icon:'data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><text y="80" font-size="80">⚡</text></svg>',
        requireInteraction:true, tag:`mana-${tabName}`, renotify:true
    });
}

async function enableBackground() {
    document.getElementById('notificationsToggle').checked = true;
    await toggleNotifications();
}

function onTimerDone({ tabId, name, runeName, sound, volumes, autoReset }) {
    const tab = getTab(tabId);
    const times = (tab && tab.soundRepeatTimes) ? tab.soundRepeatTimes : 2;
    sendDesktopNotification(name, runeName);
    if (!document.hidden) { showAlert(`[${name}] Sua runa ${runeName || ''} está pronta!`); playSoundRepeat(sound, volumes, times); }
    else { pendingAlerts.push({ tabId, name, runeName, sound, volumes, times }); try { playSoundRepeat(sound, volumes, times); } catch(e){} }
    if (tab) renderTabs();
}

// ── TIMER CONTROLS — PAUSE BUG FIXED ──────────────────────────────────
function startTimer(tabId) {
    const tab = getTab(tabId);
    if (!tab || tab.selectedMana === 0) { showToast('⚠️ Selecione uma runa primeiro!','warning'); return; }
    if (tab.isRunning) return;

    if (tab.pausedRemaining != null && tab.pausedRemaining > 0) {
        tab.startTimestamp = Date.now() - ((tab.targetTime - tab.pausedRemaining) * 1000);
        tab.pausedRemaining = null;
    } else {
        tab.startTimestamp = Date.now();
        tab.pausedRemaining = null;
    }
    tab.isRunning = true;
    tab.currentDisplay = tab.targetTime;
    tab.progressDisplay = 0;

    try { syncWorkerTimer(tab); } catch(e) { console.warn(e); }
    try { saveState(); } catch(e) {}
    try { renderTabs(); } catch(e) { console.warn(e); }
    showToast('▶️ Timer iniciado: ' + tab.name);
}

function stopTimer(tabId) {
    const tab = getTab(tabId);
    if (!tab || !tab.isRunning) return;
    // ✅ Save exactly how much time is remaining
    const elapsed = (Date.now() - tab.startTimestamp) / 1000;
    tab.pausedRemaining = Math.max(0, tab.targetTime - elapsed);
    tab.isRunning = false; tab.startTimestamp = null;
    if (bgWorker) bgWorker.postMessage({ type:'CLEAR_TIMER', payload:{ tabId } });
    saveState(); renderTabs();
    showToast(`⏸️ Timer pausado: ${tab.name} — ${tab.formatTime(tab.pausedRemaining)} restante`, 'warning');
}

function resetTimer(tabId) {
    const tab = getTab(tabId); if (!tab) return;
    tab.isRunning = false; tab.startTimestamp = null;
    tab.pausedRemaining = null;
    tab.currentDisplay = tab.targetTime || 0;
    tab.progressDisplay = 0;
    if (bgWorker) bgWorker.postMessage({ type:'CLEAR_TIMER', payload:{ tabId } });
    saveState(); renderTabs();
}

function syncWorkerTimer(tab) {
    if (!bgWorker) return;
    bgWorker.postMessage({ type:'SET_TIMER', payload:{ tabId:tab.id, startTimestamp:tab.startTimestamp, targetMs:tab.targetTime*1000, name:tab.name, runeName:tab.selectedRuneName, sound:tab.selectedSound, volumes:tab.soundVolumes, autoReset:tab.autoReset } });
}

function updateTimerDisplayLive(tab) {
    const d = document.getElementById(`timer-${tab.id}`);
    const b = document.getElementById(`progress-${tab.id}`);
    const s = document.getElementById(`status-${tab.id}`);
    if (d) {
        d.textContent = tab.formatTime(tab.currentDisplay);
        d.classList.toggle('finishing', tab.currentDisplay <= 10 && tab.isRunning);
    }
    if (b) b.style.width = `${Math.round(tab.progressDisplay * 100)}%`;
    if (s) {
        s.className = 'timer-status ' + (tab.isRunning ? 'running' : (tab.pausedRemaining > 0 ? 'paused' : 'stopped'));
        s.textContent = tab.isRunning ? '▶ RODANDO' : (tab.pausedRemaining > 0 ? `⏸ PAUSADO — ${tab.formatTime(tab.pausedRemaining)} restante` : '⏹ PARADO');
    }
}

function saveState() {
    try { localStorage.setItem('mana_todos_v1', JSON.stringify({ tabs:tabs.map(t=>t.toStorage()), activeTabId, tabCounter, darkMode })); } catch(e){}
}
function loadState() {
    try {
        const raw = localStorage.getItem('mana_todos_v1'); if (!raw) return false;
        const s = JSON.parse(raw);
        tabCounter = s.tabCounter||0; activeTabId = s.activeTabId||null; darkMode = s.darkMode||false;
        if (s.tabs && s.tabs.length > 0) {
            tabs = s.tabs.map(d => ManaTab.fromStorage(d));
            tabs.forEach(tab => {
                if (tab.isRunning && tab.startTimestamp) {
                    const elapsed = (Date.now() - tab.startTimestamp) / 1000;
                    if (elapsed >= tab.targetTime) {
                        tab.isRunning = false;
                        showToast(`⚠️ Runa ${tab.selectedRuneName} (${tab.name}) terminou ${formatMissedTime(elapsed - tab.targetTime)} atrás!`, 'warning');
                        if (tab.autoReset) {
                            const adj = elapsed - (Math.floor(elapsed/tab.targetTime) * tab.targetTime);
                            tab.startTimestamp = Date.now() - (adj * 1000); tab.isRunning = true; syncWorkerTimer(tab);
                        }
                    } else { tab.currentDisplay = tab.targetTime - elapsed; syncWorkerTimer(tab); }
                }
            });
            return true;
        }
    } catch(e){}
    return false;
}
function formatMissedTime(s) { if(s<60) return `${Math.floor(s)}s`; if(s<3600) return `${Math.floor(s/60)}m`; return `${Math.floor(s/3600)}h`; }

function updateStatus(color, text, showBtn) {
    document.getElementById('status-dot').className = `dot dot-${color}`;
    document.getElementById('bg-status-text').textContent = text;
    document.getElementById('bg-enable-btn').classList.toggle('hidden', !showBtn);
}
function updateStatusFromCapabilities() {
    const hw = bgWorker !== null, hn = notificationsEnabled;
    if (hw && hn) updateStatus('green','🟢 SEGUNDO PLANO ATIVO — Timer + notificações funcionam com aba minimizada');
    else if (hw) updateStatus('yellow','🟡 Timer ativo em segundo plano | Ative notificações para alertas',true);
    else if (hn) updateStatus('yellow','🟡 Notificações ativas | Worker indisponível');
    else updateStatus('red','🔴 Segundo plano limitado — mantenha a aba visível',true);
}

function showToast(msg, type) {
    try {
        let c = document.getElementById('toast-container');
        if (!c) {
            c = document.createElement('div');
            c.id = 'toast-container';
            (document.body || document.documentElement).appendChild(c);
        }
        const t = document.createElement('div');
        t.className = 'toast ' + (type || '');
        t.innerHTML = '<span>' + String(msg) + '</span>';
        c.appendChild(t);
        setTimeout(function() {
            try { t.style.animation = 'toast-out 0.3s ease forwards'; setTimeout(function(){ t.remove(); }, 300); } catch(e){}
        }, 4000);
    } catch(e) { console.warn('toast', e); }
}

document.addEventListener('visibilitychange', () => {
    if (!document.hidden) {
        if (pendingAlerts.length > 0) { pendingAlerts.forEach(a => { showAlert(`[${a.name}] Sua runa ${a.runeName} está pronta!`); playSoundRepeat(a.sound, a.volumes, a.times || 2); }); pendingAlerts = []; }
        tabs.forEach(tab => { if (tab.isRunning && tab.startTimestamp) { const e = (Date.now()-tab.startTimestamp)/1000; tab.currentDisplay = Math.max(0,tab.targetTime-e); tab.progressDisplay = Math.min(1,e/tab.targetTime); updateTimerDisplayLive(tab); } });
    }
});

function showAlert(msg) { document.getElementById('alertMessage').textContent = msg; document.getElementById('overlay').style.display='block'; document.getElementById('alert').style.display='block'; }
function closeAlert() { document.getElementById('overlay').style.display='none'; document.getElementById('alert').style.display='none'; }

function addNewTab() { tabCounter++; const t = new ManaTab(tabCounter); tabs.push(t); activeTabId = t.id; saveState(); renderTabs(); showToast(`➕ Nova aba criada: ${t.name}`); }
function removeTab(id) {
    if (tabs.length===1) { showToast('⚠️ Precisa ter pelo menos uma aba!','warning'); return; }
    const tab = getTab(id); if (!tab) return;
    if (bgWorker) bgWorker.postMessage({ type:'CLEAR_TIMER', payload:{tabId:id} });
    tabs = tabs.filter(t=>t.id!==id); if (activeTabId===id) activeTabId = tabs[0].id;
    saveState(); renderTabs();
}
function switchTab(id) {
    activeTabId = id; const tab = getTab(id);
    if (tab) {
        document.querySelectorAll('.color-option').forEach(o=>o.classList.remove('active'));
        document.querySelector(`[data-color="${tab.tabColor}"]`)?.classList.add('active');
        document.querySelectorAll('.icon-option').forEach(o=>o.classList.remove('active'));
        document.querySelector(`[data-icon="${tab.tabIcon}"]`)?.classList.add('active');
    }
    renderTabs();
}
function getTab(id) { return tabs.find(t=>t.id===id); }
function updateTabName(id, name) { const t = getTab(id); if(t){ t.name = name||`Timer ${id}`; saveState(); } }
function setTabColor(c) { const t=getTab(activeTabId); if(t){ t.tabColor=c; document.querySelectorAll('.color-option').forEach(o=>o.classList.remove('active')); document.querySelector(`[data-color="${c}"]`)?.classList.add('active'); saveState(); renderTabs(); } }
function setTabIcon(i) { const t=getTab(activeTabId); if(t){ t.tabIcon=i; document.querySelectorAll('.icon-option').forEach(o=>o.classList.remove('active')); document.querySelector(`[data-icon="${i}"]`)?.classList.add('active'); saveState(); renderTabs(); } }
function setTibiaVersion(id, v) { const t=getTab(id); if(!t) return; t.tibiaVersion=v; if(t.selectedMana>0){ const m={'Intense Healing (IH)':'IH','Ultimate Healing (UH)':'UH','Heavy Magic Missile (HMM)':'HMM','Great Fireball (GFB)':'GFB'}; for(const[n,k] of Object.entries(m)){ if(t.selectedRuneName===n){ t.selectedMana=t.getRuneMana(k); break; } } t.targetTime=t.calculateTime(t.selectedMana); } saveState(); renderTabs(); }
function setPromotion(id, p) { const t=getTab(id); if(!t) return; t.promotion=p; if(t.selectedMana>0) t.targetTime=t.calculateTime(t.selectedMana); saveState(); renderTabs(); }
function selectRune(id, type, name) { const t=getTab(id); if(!t) return; t.selectedMana=t.getRuneMana(type); t.selectedRuneName=name; t.targetTime=t.calculateTime(t.selectedMana); resetTimer(id); }
function selectExtraRune(tabId, runeId) {
    const t = getTab(tabId); if (!t || !t.extraRunes) return;
    const er = t.extraRunes.find(e => e.id === runeId);
    if (!er) return;
    t.selectedMana = er.mana;
    t.selectedRuneName = er.name;
    t.targetTime = t.calculateTime(er.mana);
    resetTimer(tabId);
}
function removeExtraRune(tabId, runeId) {
    const t = getTab(tabId); if (!t || !t.extraRunes) return;
    t.extraRunes = t.extraRunes.filter(e => e.id !== runeId);
    if (t.selectedRuneName && !(t.extraRunes||[]).some(e => e.name === t.selectedRuneName)) {
        const fixed = {IH:t.getRuneMana('IH'),UH:t.getRuneMana('UH'),HMM:t.getRuneMana('HMM'),GFB:t.getRuneMana('GFB')};
        const isFixed = Object.values(fixed).includes(t.selectedMana) && ['Intense Healing (IH)','Ultimate Healing (UH)','Heavy Magic Missile (HMM)','Great Fireball (GFB)'].includes(t.selectedRuneName);
        if (!isFixed) {
            t.selectedMana = 0; t.selectedRuneName = ''; t.targetTime = 0; t.currentDisplay = 0;
        }
    }
    saveState(); renderTabs();
    showToast('🗑️ Runa removida do Timer');
}

function setSoundRepeat(id, val) {
    const t = getTab(id); if (!t) return;
    let n = parseInt(val, 10);
    if (isNaN(n) || n < 1) n = 1;
    if (n > 20) n = 20;
    t.soundRepeatTimes = n;
    saveState();
}
function setCustomMana(id) { const t=getTab(id); const inp=document.getElementById(`customMana-${id}`); const m=parseInt(inp.value); if(t&&m>0){ t.selectedMana=m; t.selectedRuneName=`Mana Customizada (${m})`; t.targetTime=t.calculateTime(m); resetTimer(id); } }
function selectSound(id, sound) { const t=getTab(id); if(!t) return; t.selectedSound=sound; saveState(); renderTabs(); getAudioContext(); playSound(sound, t.soundVolumes[sound]); }
function updateVolume(id, sound, val) { const t=getTab(id); if(t) t.soundVolumes[sound]=val/100; const l=event.target.parentElement.querySelector('.volume-label'); if(l) l.textContent=val+'%'; saveState(); }
function toggleAutoReset(id) { const t=getTab(id); const cb=document.getElementById(`autoReset-${id}`); if(t&&cb){ t.autoReset=cb.checked; saveState(); } }
function toggleSettings() { document.getElementById('settingsPanel').classList.toggle('active'); }
function toggleDarkMode() { darkMode=!darkMode; document.body.dataset.theme=darkMode?'dark':''; document.getElementById('darkModeToggle').checked=darkMode; document.getElementById('themeBtn').textContent=darkMode?'☀️':'🌙'; saveState(); }

const ihImage='https://tibiantis.xyz/img/runes/ih.gif';
const uhImage='https://tibiantis.xyz/img/runes/uh.gif';
const hmmImage='https://tibiantis.xyz/img/runes/hmm.gif';
const gfbImage='https://tibiantis.xyz/img/runes/gfb.gif';

function renderTabs() {
    const ctrl = document.getElementById('tabsControls');
    const content = document.getElementById('tabsContent');
    ctrl.innerHTML = '<button class="add-tab-btn" onclick="addNewTab()">➕ ADICIONAR NOVA ABA</button>';
    tabs.forEach(tab => {
        const row = document.createElement('div'); row.className='tab-row';
        const icon = document.createElement('div'); icon.className=`tab-icon color-${tab.tabColor}`; icon.textContent=tab.tabIcon;
        const nameInp = document.createElement('input'); nameInp.type='text'; nameInp.className='tab-name-input'; nameInp.value=tab.name; nameInp.placeholder='Nome da aba'; nameInp.onchange=e=>updateTabName(tab.id,e.target.value);
        const selBtn = document.createElement('button'); selBtn.className=`tab-button ${activeTabId===tab.id?'active':''}`; selBtn.textContent='👁️ Ver Aba'; selBtn.onclick=()=>switchTab(tab.id);
        const rmBtn = document.createElement('button'); rmBtn.className='remove-tab-btn'; rmBtn.textContent='❌ Remover'; rmBtn.onclick=()=>removeTab(tab.id);
        row.append(icon,nameInp,selBtn,rmBtn); ctrl.appendChild(row);
    });
    content.innerHTML='';
    tabs.forEach(tab=>content.appendChild(createTabContent(tab)));
}

function createTabContent(tab) {
    const c = document.createElement('div');
    c.className=`container ${activeTabId===tab.id?'active':''}`; c.id=`tab-content-${tab.id}`;
    const iM=tab.getRuneMana('IH'), uM=tab.getRuneMana('UH'), hM=tab.getRuneMana('HMM'), gM=tab.getRuneMana('GFB');
    const rd = tab.tibiaVersion==='7.4' ? {noPromo:'+1 mana a cada 6s',promo:'+1 mana a cada 4s'} : {noPromo:'+2 mana a cada 3s',promo:'+2 mana a cada 2s'};
    let sHtml='';
    Object.keys(soundConfigs).forEach(k=>{
        const cfg=soundConfigs[k]; const v=Math.round((tab.soundVolumes[k]!==undefined?tab.soundVolumes[k]:cfg.volume)*100);
        sHtml+=`<div class="sound-option ${tab.selectedSound===k?'active':''}" onclick="selectSound(${tab.id},'${k}')"><div class="sound-name">${cfg.name}</div><div style="font-size:0.78em;opacity:0.75;margin-bottom:8px;">Volume máximo — ${v}%</div><div class="volume-control"><span class="volume-label">${v}%</span><input type="range" class="volume-slider" min="0" max="100" value="${v}" onclick="event.stopPropagation()" oninput="updateVolume(${tab.id},'${k}',this.value)"></div></div>`;
    });
    // Build extra runes HTML OUTSIDE main template (avoids nested backticks breaking JS)
    let extraHtml = '';
    if (tab.extraRunes && tab.extraRunes.length) {
        extraHtml = '<div style="margin-top:12px;margin-bottom:4px;font-size:0.75rem;font-weight:700;color:var(--text-secondary);text-transform:uppercase;letter-spacing:0.04em;">Runas adicionadas</div><div class="runes-grid" style="margin-top:8px;">';
        tab.extraRunes.forEach(er => {
            const sel = (tab.selectedMana===er.mana && tab.selectedRuneName===er.name) ? 'selected' : '';
            const short = er.short || er.name;
            const tStr = tab.formatTime(tab.calculateTime(er.mana));
            extraHtml += '<div class="rune-option '+sel+'" style="position:relative;">' +
                '<button type="button" title="Remover" onclick="event.stopPropagation();removeExtraRune('+tab.id+',\''+er.id+'\')" ' +
                'style="position:absolute;top:4px;right:4px;width:22px;height:22px;border:none;border-radius:6px;background:#ef4444;color:#fff;font-size:12px;font-weight:700;cursor:pointer;line-height:1;z-index:2;">×</button>' +
                '<div onclick="selectExtraRune('+tab.id+',\''+er.id+'\')" style="display:flex;align-items:center;gap:12px;width:100%;cursor:pointer;">' +
                '<div class="rune-image"><img src="'+er.img+'" alt="'+short+'"></div>' +
                '<div class="rune-info"><div class="rune-name">'+short+'</div><div class="rune-mana">'+er.mana+' mana</div><div class="rune-time">'+tStr+'</div></div>' +
                '</div></div>';
        });
        extraHtml += '</div>';
    }
    const elapsed = tab.isRunning&&tab.startTimestamp ? (Date.now()-tab.startTimestamp)/1000 : 0;
    const remaining = tab.isRunning ? Math.max(0,tab.targetTime-elapsed) : (tab.pausedRemaining!=null ? tab.pausedRemaining : (tab.targetTime||tab.currentDisplay||0));
    const progress = tab.isRunning&&tab.targetTime>0 ? Math.min(1,elapsed/tab.targetTime) : (tab.pausedRemaining!=null&&tab.targetTime>0 ? (tab.targetTime-tab.pausedRemaining)/tab.targetTime : 0);
    const statusClass = tab.isRunning ? 'running' : (tab.pausedRemaining>0 ? 'paused' : 'stopped');
    const statusText = tab.isRunning ? '▶ RODANDO' : (tab.pausedRemaining>0 ? `⏸ PAUSADO — ${tab.formatTime(tab.pausedRemaining)} restante` : '⏹ PARADO');

    c.innerHTML=`
    <div class="section"><div class="section-title">🎮 Versão do Tibia</div><div class="promotion-options">
        <div class="promotion-btn ${tab.tibiaVersion==='7.4'?'active':''}" onclick="setTibiaVersion(${tab.id},'7.4')"><div>Tibia 7.4</div><small>Sistema clássico</small></div>
        <div class="promotion-btn ${tab.tibiaVersion==='8.0'?'active':''}" onclick="setTibiaVersion(${tab.id},'8.0')"><div>Tibia 8.0</div><small>Sistema novo</small></div>
    </div></div>
    <div class="section"><div class="section-title">🎖️ Selecione sua Vocação</div><div class="promotion-options">
        <div class="promotion-btn ${!tab.promotion?'active':''}" onclick="setPromotion(${tab.id},false)"><div>No Promotion</div><small>${rd.noPromo}</small></div>
        <div class="promotion-btn ${tab.promotion?'active':''}" onclick="setPromotion(${tab.id},true)"><div>Promotion</div><small>${rd.promo}</small></div>
    </div></div>
    <div class="section"><div class="section-title">📜 Selecione uma Runa</div><div class="runes-grid">
        <div class="rune-option ${tab.selectedMana===iM && !(tab.extraRunes||[]).some(e=>e.mana===tab.selectedMana && e.name===tab.selectedRuneName)?'selected':''}" onclick="selectRune(${tab.id},'IH','Intense Healing (IH)')"><div class="rune-image"><img src="${ihImage}" alt="IH"></div><div class="rune-info"><div class="rune-name">IH</div><div class="rune-mana">${iM} mana</div><div class="rune-time">${tab.formatTime(tab.calculateTime(iM))}</div></div></div>
        <div class="rune-option ${tab.selectedMana===uM && !(tab.extraRunes||[]).some(e=>e.mana===tab.selectedMana && e.name===tab.selectedRuneName)?'selected':''}" onclick="selectRune(${tab.id},'UH','Ultimate Healing (UH)')"><div class="rune-image"><img src="${uhImage}" alt="UH"></div><div class="rune-info"><div class="rune-name">UH</div><div class="rune-mana">${uM} mana</div><div class="rune-time">${tab.formatTime(tab.calculateTime(uM))}</div></div></div>
        <div class="rune-option ${tab.selectedMana===hM && !(tab.extraRunes||[]).some(e=>e.mana===tab.selectedMana && e.name===tab.selectedRuneName)?'selected':''}" onclick="selectRune(${tab.id},'HMM','Heavy Magic Missile (HMM)')"><div class="rune-image"><img src="${hmmImage}" alt="HMM"></div><div class="rune-info"><div class="rune-name">HMM</div><div class="rune-mana">${hM} mana</div><div class="rune-time">${tab.formatTime(tab.calculateTime(hM))}</div></div></div>
        <div class="rune-option ${tab.selectedMana===gM && !(tab.extraRunes||[]).some(e=>e.mana===tab.selectedMana && e.name===tab.selectedRuneName)?'selected':''}" onclick="selectRune(${tab.id},'GFB','Great Fireball (GFB)')"><div class="rune-image"><img src="${gfbImage}" alt="GFB"></div><div class="rune-info"><div class="rune-name">GFB</div><div class="rune-mana">${gM} mana</div><div class="rune-time">${tab.formatTime(tab.calculateTime(gM))}</div></div></div>
    </div>
    ${extraHtml}
    <div class="custom-mana"><input type="number" id="customMana-${tab.id}" placeholder="Digite quantidade de mana customizada..." min="1"><button onclick="setCustomMana(${tab.id})">CALCULAR</button></div>
    <div class="custom-mana" style="margin-top:12px;">
      <label style="font-weight:600;white-space:nowrap;color:var(--text-secondary);">🔊 Vezes que o som toca:</label>
      <input type="number" id="soundRepeat-${tab.id}" value="${tab.soundRepeatTimes||2}" min="1" max="20" style="max-width:100px;" onchange="setSoundRepeat(${tab.id}, this.value)" oninput="setSoundRepeat(${tab.id}, this.value)">
      <span style="font-size:0.85em;color:var(--text-secondary);">vezes (1–20)</span>
    </div>
    </div>
    <div class="section"><div class="section-title">🔊 Todos os Sons (52)</div><div class="sound-selector">${sHtml}</div></div>
    <div class="section"><div class="section-title">⚙️ Configurações</div><div class="settings-grid"><div class="setting-option"><input type="checkbox" id="autoReset-${tab.id}" ${tab.autoReset?'checked':''} onchange="toggleAutoReset(${tab.id})"><label for="autoReset-${tab.id}">🔄 Resetar automaticamente</label></div></div></div>
    <div class="section timer-section">
        <div class="section-title" style="color:rgba(255,255,255,0.9);">⏱️ TIMER DE REGENERAÇÃO</div>
        <div class="timer-progress"><div class="timer-progress-bar" id="progress-${tab.id}" style="width:${Math.round(progress*100)}%"></div></div>
        <div class="timer-display ${tab.currentDisplay<=10&&tab.isRunning?'finishing':''}" id="timer-${tab.id}">${tab.formatTime(remaining)}</div>
        <div class="timer-status ${statusClass}" id="status-${tab.id}">${statusText}</div>
        <div style="margin-bottom:25px;font-size:1.2em;font-weight:600;">${tab.selectedMana>0?`<strong>${tab.selectedRuneName}</strong> — ${tab.selectedMana} mana — ${tab.formatTime(tab.targetTime)}`:'Selecione uma runa para começar'}</div>
        <div class="timer-controls">
            <button class="btn btn-start" onclick="startTimer(${tab.id})">▶️ INICIAR</button>
            <button class="btn btn-stop" onclick="stopTimer(${tab.id})">⏸️ PAUSAR</button>
            <button class="btn btn-reset" onclick="resetTimer(${tab.id})">🔄 RESETAR</button>
        </div>
    </div>`;
    return c;
}


// ========== NEW FEATURES ==========
let currentMode = 'mana';
let selectedTfRune = null;

function switchMode(mode) {
    currentMode = mode;
    document.querySelectorAll('.mode-panel').forEach(p => p.classList.remove('active'));
    document.querySelectorAll('.main-nav-btn').forEach(b => b.classList.remove('active'));
    document.getElementById('mode-' + mode).classList.add('active');
    document.getElementById('nav-' + mode).classList.add('active');
    if (mode === 'timefood') renderTimeFoodGrid();
    if (mode === 'database') renderDatabase();
}

function renderTimeFoodGrid() {
    const grid = document.getElementById('tfGrid');
    if (!grid) return;

    // Imagens oficiais do tibiantis.xyz
    const RUNE_IMG = {
        lmm: 'https://tibiantis.xyz/img/runes/lmm.gif',
        pf: 'https://tibiantis.xyz/img/runes/pf.gif',
        ar: 'https://tibiantis.xyz/img/runes/antidote_rune.gif',
        hmm: 'https://tibiantis.xyz/img/runes/hmm.gif',
        ff: 'https://tibiantis.xyz/img/runes/ff.gif',
        ih: 'https://tibiantis.xyz/img/runes/ih.gif',
        fb: 'https://tibiantis.xyz/img/runes/fb.gif',
        ef: 'https://tibiantis.xyz/img/runes/ef.gif',
        df: 'https://tibiantis.xyz/img/runes/df.gif',
        ad: 'https://tibiantis.xyz/img/runes/animate_dead.gif',
        env: 'https://tibiantis.xyz/img/runes/envenom.gif',
        des: 'https://tibiantis.xyz/img/runes/desintegrate.gif',
        pb: 'https://tibiantis.xyz/img/runes/pb.gif',
        gfb: 'https://tibiantis.xyz/img/runes/gfb.gif',
        cha: 'https://tibiantis.xyz/img/runes/chameleon.gif',
        uh: 'https://tibiantis.xyz/img/runes/uh.gif',
        fbo: 'https://tibiantis.xyz/img/runes/fbo.gif',
        cc: 'https://tibiantis.xyz/img/runes/co.gif',
        pw: 'https://tibiantis.xyz/img/runes/pw.gif',
        exp: 'https://tibiantis.xyz/img/runes/ex.gif',
        sf: 'https://tibiantis.xyz/img/runes/soulfire.gif',
        mw: 'https://tibiantis.xyz/img/runes/mw.gif',
        ew: 'https://tibiantis.xyz/img/runes/ew.gif',
        eb: 'https://tibiantis.xyz/img/runes/eb.gif',
        fw: 'https://tibiantis.xyz/img/runes/fw.gif',
        sd: 'https://tibiantis.xyz/img/runes/sd.gif',
        par: 'https://tibiantis.xyz/img/runes/paralyze.gif'
    };

    grid.innerHTML = RUNES_DATABASE.map(r => {
        const imgSrc = RUNE_IMG[r.id] || '';
        const icon = imgSrc 
            ? `<img src="${imgSrc}" style="width:48px;height:48px;object-fit:contain;image-rendering:pixelated;" alt="${r.name}" onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
               <div style="display:none;width:48px;height:48px;border-radius:10px;background:var(--section-bg);align-items:center;justify-content:center;font-size:1.8em;margin:0 auto;border:2px solid var(--border);">${r.emoji}</div>`
            : `<div style="width:48px;height:48px;border-radius:10px;background:var(--section-bg);display:flex;align-items:center;justify-content:center;font-size:1.8em;margin:0 auto;border:2px solid var(--border);">${r.emoji}</div>`;
        return `
        <div class="tf-card ${selectedTfRune===r.id?'active':''}" onclick="selectTimeFoodRune('${r.id}')">
            <div style="margin-bottom:8px;">${icon}</div>
            <div class="tf-name">${r.name}</div>
            <div class="tf-mana">${r.mana} mana</div>
        </div>`;
    }).join('');
}

function selectTimeFoodRune(id) {
    selectedTfRune = id;
    renderTimeFoodGrid();
    const rune = RUNES_DATABASE.find(r => r.id === id);
    const detail = document.getElementById('tfDetail');
    if (!rune) return;

    const food = FOOD_DATA[id];
    if (food) {
        detail.style.display = 'block';
        detail.innerHTML = `
            <div class="tf-detail-header">
                <img src="https://tibiantis.xyz/img/runes/${id}.gif" style="width:48px;height:48px;image-rendering:pixelated;" onerror="this.style.display='none'" alt="">
                <div>
                    <div class="tf-detail-title">${food.name}</div>
                    <span class="tf-spell">${food.spell}</span>
                    <span style="margin-left:12px;font-weight:600;color:var(--text-secondary)">${food.mana} mana • ${food.charges} charge(s)</span>
                </div>
            </div>
            <div class="tf-compare">
                <div class="tf-col">
                    <h3>🌿 Druid</h3>
                    <div class="tf-time">⏱️ ${food.druid.time}</div>
                    <div class="tf-foods">
                        ${food.druid.foods.map(f => `
                            <div class="tf-food">
                                <div class="tf-food-emoji"><img src="${f.img}" style="width:32px;height:32px;image-rendering:pixelated;" alt="${f.name}"></div>
                                <div class="tf-food-qty">x${f.qty}</div>
                                <div class="tf-food-name">${f.name}</div>
                            </div>
                        `).join('')}
                    </div>
                </div>
                <div class="tf-col">
                    <h3>🌳 Elder Druid</h3>
                    <div class="tf-time">⏱️ ${food.elder.time}</div>
                    <div class="tf-foods">
                        ${food.elder.foods.map(f => `
                            <div class="tf-food">
                                <div class="tf-food-emoji"><img src="${f.img}" style="width:32px;height:32px;image-rendering:pixelated;" alt="${f.name}"></div>
                                <div class="tf-food-qty">x${f.qty}</div>
                                <div class="tf-food-name">${f.name}</div>
                            </div>
                        `).join('')}
                    </div>
                </div>
            </div>
            <p style="margin-top:20px;color:var(--text-secondary);font-size:0.9em;">* Tempo e foods para fabricar 1 Backpack completa de runas.</p>
        `;
    } else {
        detail.style.display = 'block';
        detail.innerHTML = `
            <div class="tf-detail-header">
                <img src="https://tibiantis.xyz/img/runes/${id}.gif" style="width:48px;height:48px;image-rendering:pixelated;" onerror="this.style.display='none'" alt="">
                <div>
                    <div class="tf-detail-title">${rune.name}</div>
                    <span class="tf-spell">${rune.spell}</span>
                    <span style="margin-left:12px;font-weight:600;color:var(--text-secondary)">${rune.mana} mana</span>
                </div>
            </div>
            <div style="padding:30px;text-align:center;color:var(--text-secondary);">
                <p style="font-size:1.2em;margin-bottom:12px;">📦 Dados de Time / Food ainda não cadastrados para esta runa.</p>
                <p>Mande o print desta runa (igual o da UH) que eu adiciono imediatamente.</p>
            </div>
        `;
    }
}

function renderDatabase() {
    filterDatabase();
}

function filterDatabase() {
    const q = (document.getElementById('dbSearch')?.value || '').toLowerCase();
    const voc = document.getElementById('dbVocFilter')?.value || '';
    const prem = document.getElementById('dbPremFilter')?.value || '';
    const tbody = document.getElementById('dbBody');
    if (!tbody) return;

    const filtered = RUNES_DATABASE.filter(r => {
        const matchQ = !q || r.name.toLowerCase().includes(q) || r.spell.toLowerCase().includes(q) || r.voc.some(v => v.toLowerCase().includes(q));
        const matchVoc = !voc || r.voc.includes(voc);
        const matchPrem = prem === '' || String(r.premium) === prem;
        return matchQ && matchVoc && matchPrem;
    });

    const RUNE_IMG = {
        lmm:'lmm.gif', pf:'pf.gif', ar:'antidote.gif', hmm:'hmm.gif', ff:'ff.gif', ih:'ih.gif',
        fb:'fb.gif', ef:'ef.gif', df:'df.gif', ad:'dead.gif', env:'envenom.gif', des:'dezintegracja.gif',
        pb:'pb.gif', gfb:'gfb.gif', cha:'ca.gif', uh:'uh.gif', fbo:'fbo.gif', cc:'co.gif',
        pw:'pw.gif', exp:'ex.gif', sf:'soulfire.gif', mw:'mw.gif', ew:'ew.gif', eb:'eb.gif',
        fw:'fw.gif', sd:'sd.gif', par:'paraliz.gif'
    };
    tbody.innerHTML = filtered.map(r => {
        const imgFile = RUNE_IMG[r.id] || 'uh.gif';
        return `
        <tr>
            <td><strong>${r.mlCast}</strong></td>
            <td><div style="display:flex;align-items:center;gap:10px;"><img src="https://tibiantis.xyz/img/runes/${imgFile}" style="width:32px;height:32px;image-rendering:pixelated;flex-shrink:0;" alt=""><strong>${r.name}</strong></div></td>
            <td><code>${r.spell}</code></td>
            <td>${r.voc.map(v => `<span class="voc-tag">${v}</span>`).join('')}</td>
            <td>${r.premium ? '<span class="premium-badge">PREMIUM</span>' : '—'}</td>
            <td><strong>${r.mana}</strong></td>
            <td>${r.charges}</td>
            <td>${r.mlUse}</td>
            <td><button class="add-rune-btn" onclick="addRuneToTimer('${r.id}')">➕ Timer</button></td>
        </tr>`;
    }).join('') || '<tr><td colspan="9" style="text-align:center;padding:30px;color:var(--text-secondary)">Nenhuma runa encontrada</td></tr>';
}

function addRuneToTimer(id) {
    const rune = RUNES_DATABASE.find(r => r.id === id);
    if (!rune) return;
    switchMode('mana');
    let tab = getTab(activeTabId);
    if (!tab) { addNewTab(); tab = getTab(activeTabId); }
    if (!tab) { showToast('Crie uma aba primeiro', 'warning'); return; }

    const mana = tab.tibiaVersion === '7.4' ? rune.mana : Math.round(rune.mana * 4);
    const imgMap = {'lmm': 'lmm.gif', 'pf': 'pf.gif', 'ar': 'antidote.gif', 'hmm': 'hmm.gif', 'ff': 'ff.gif', 'ih': 'ih.gif', 'fb': 'fb.gif', 'ef': 'ef.gif', 'df': 'df.gif', 'ad': 'dead.gif', 'env': 'envenom.gif', 'des': 'dezintegracja.gif', 'pb': 'pb.gif', 'gfb': 'gfb.gif', 'cha': 'ca.gif', 'uh': 'uh.gif', 'fbo': 'fbo.gif', 'cc': 'co.gif', 'pw': 'pw.gif', 'exp': 'ex.gif', 'sf': 'soulfire.gif', 'mw': 'mw.gif', 'ew': 'ew.gif', 'eb': 'eb.gif', 'fw': 'fw.gif', 'sd': 'sd.gif', 'par': 'paraliz.gif'};
    const imgFile = imgMap[id] || 'uh.gif';
    const imgUrl = 'https://tibiantis.xyz/img/runes/' + imgFile;

    // Ensure extraRunes array
    if (!tab.extraRunes) tab.extraRunes = [];

    // Don't duplicate
    const exists = tab.extraRunes.find(e => e.id === id);
    if (!exists) {
        tab.extraRunes.push({ id: id, name: rune.name, mana: mana, img: imgUrl, short: rune.name.replace(' Rune','').replace('Heavy Magic Missile','HMM').replace('Great Fireball','GFB').replace('Light Magic Missile','LMM').replace('Intense Healing','IH').replace('Ultimate Healing','UH') });
        // keep max 8 extra
        if (tab.extraRunes.length > 8) tab.extraRunes.shift();
    }

    tab.selectedMana = mana;
    tab.selectedRuneName = rune.name;
    tab.targetTime = tab.calculateTime(mana);
    tab.currentDisplay = tab.targetTime;
    tab.isRunning = false;
    tab.startTimestamp = null;
    tab.pausedRemaining = null;
    saveState();
    renderTabs();
    showToast('✅ ' + rune.name + ' adicionada ao Timer (' + mana + ' mana)');
    window.scrollTo({ top: 0, behavior: 'smooth' });
}


function init() {
    const loaded = loadState();
    if (darkMode) { document.body.dataset.theme='dark'; document.getElementById('darkModeToggle').checked=true; document.getElementById('themeBtn').textContent='☀️'; }
    if ('Notification' in window && Notification.permission==='granted') { notificationsEnabled=true; document.getElementById('notificationsToggle').checked=true; }
    initWorker(); initServiceWorker();
    if (!loaded || tabs.length===0) addNewTab(); else renderTabs();
    // new modes ready
    setTimeout(updateStatusFromCapabilities, 500);
    setInterval(updateStatusFromCapabilities, 5000);
    document.addEventListener('click', ()=>{ try{ getAudioContext(); }catch(e){} }, { once:true });
}

init();
</script>
</body>
</html>
