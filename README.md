# EY-Super-Bowl-Squares-boys
super bowl squares
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Super Bowl Squares</title>
<style>
:root {
--bg: #0b1220;
--card: #121a2b;
--accent: #4f7cff;
--text: #e8ecf1;
--muted: #9aa4b2;
--success: #22c55e;
--danger: #ef4444;
--border: #1f2a44;
}
* { box-sizing: border-box; }
body {
margin: 0; font-family: system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial;
background: radial-gradient(1200px 600px at 10% -10%, #1a2750, transparent), var(--bg);
color: var(--text);
}
header { padding: 20px; border-bottom: 1px solid var(--border); }
header h1 { margin: 0 0 6px 0; font-size: 24px; }
header p { margin: 0; color: var(--muted); }


.container { max-width: 1200px; margin: 0 auto; padding: 20px; }
.grid { display: grid; grid-template-columns: 1fr 360px; gap: 20px; }
@media (max-width: 900px) { .grid { grid-template-columns: 1fr; } }


.card { background: linear-gradient(180deg, #141d35, #10182a); border: 1px solid var(--border); border-radius: 14px; box-shadow: 0 10px 30px rgba(0,0,0,.25); }
.card h2 { margin: 0 0 10px 0; font-size: 18px; }
.card .content { padding: 16px; }


.controls label { display: block; font-size: 12px; color: var(--muted); margin-top: 10px; }
.controls input, .controls select, .controls button {
width: 100%; margin-top: 6px; padding: 10px; border-radius: 10px; border: 1px solid var(--border);
background: #0f1730; color: var(--text);
}
.controls button.primary { background: var(--accent); border-color: transparent; font-weight: 600; }
.controls button.warn { background: #7c2d12; }


table { border-collapse: collapse; width: 100%; }
th, td { border: 1px solid var(--border); padding: 6px; text-align: center; }
th { background: #0f1730; font-size: 12px; color: var(--muted); }
td.square { cursor: pointer; height: 48px; font-size: 12px; }
td.square.taken { background: #0e1a33; }
td.square.me { outline: 2px solid var(--accent); }


.legend { display: flex; gap: 12px; font-size: 12px; color: var(--muted); }
.pill { padding: 4px 8px; border-radius: 999px; border: 1px solid var(--border); }


.footer { margin-top: 20px; color: var(--muted); font-size: 12px; }
</style>
</head>
<body>
<header>
<h1>Super Bowl Squares</h1>
<p>Pick a square. Numbers are randomized after the board fills (or when locked).</p>
</header>


<div class="container">
<div class="grid">
<div class="card">
<div class="content">
<h2>Board</h2>
<div class="legend">
<span class="pill">Click an empty square to claim</span>
<span class="pill">Your name highlights</span>
</div>
<div id="board" style="overflow:auto; margin-top:10px;"></div>
</div>
</div>


<div class="card">
<div class="content controls">
<h2>Join</h2>
<label>Your name</label>
<input id="playerName" placeholder="Jane Doe" />
<label>Optional note</label>
<input id="note" placeholder="Venmo paid" />
<button class="primary" onclick="setMe()">Set / Update Name</button>


<h2 style="margin-top:16px;">Admin</h2>
<label>Admin password</label>
<input id="adminPass" type="password" placeholder="set in code" />
<button onclick="lockBoard()">Lock Board</button>
<button onclick="randomizeNumbers()">Randomize Numbers</button>
<button class="warn" onclick="resetBoard()">Reset (Admin)</button>


<div class="footer">
<p><strong>How it works:</strong> 10×10 grid. Players claim squares. When locked, X/Y numbers randomize 0–9.</p>
<p><strong>Hosting:</strong> This is a static file. Upload anywhere (GitHub Pages, Netlify, Vercel).</p>
</div>
</div>
