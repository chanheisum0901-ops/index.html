<!doctype html>
<html lang="zh-Hant">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />
  <title>股票平均均價</title>
  <style>
    :root { --bg:#f2f2f7; --card:#fff; --text:#1c1c1e; --muted:#6e6e73; --blue:#007aff; --green:#34c759; --red:#ff3b30; --line:rgba(60,60,67,.12); }
    body { margin:0; font-family:-apple-system,BlinkMacSystemFont,"SF Pro Text","PingFang HK",sans-serif; background:var(--bg); color:var(--text); }
    .wrap { max-width:540px; margin:0 auto; padding:16px 16px calc(32px + env(safe-area-inset-bottom)); }
    .hero { background:linear-gradient(135deg,#007aff,#32ade6); color:#fff; border-radius:22px; padding:20px; margin-bottom:14px; }
    .avg { font-size:36px; font-weight:800; margin:6px 0 12px; }
    .metrics { display:grid; grid-template-columns:repeat(3,1fr); gap:8px; }
    .metric { background:rgba(255,255,255,.18); border-radius:14px; padding:10px; }
    .metric span { display:block; font-size:11px; opacity:.9; }
    .card { background:var(--card); border-radius:20px; padding:16px; margin-bottom:14px; }
    .pills { display:flex; gap:8px; overflow-x:auto; padding-bottom:8px; margin-bottom:8px; }
    .pill { border:none; border-radius:999px; padding:7px 14px; font-size:13px; font-weight:600; background:#e5e5ea; color:var(--text); white-space:nowrap; }
    .pill.active { background:var(--blue); color:#fff; }
    .grid { display:grid; grid-template-columns:1fr 1fr; gap:10px; }
    label { display:block; font-size:12px; color:var(--muted); margin-bottom:4px; }
    input { width:100%; box-sizing:border-box; padding:11px 12px; border:1px solid var(--line); border-radius:12px; font-size:16px; background:#f9f9fb; }
    button.primary { width:100%; margin-top:12px; padding:13px; border:none; border-radius:14px; background:var(--green); color:#fff; font-size:16px; font-weight:700; }
    .row { display:flex; justify-content:space-between; align-items:center; padding:12px 0; border-bottom:1px solid var(--line); }
    .row:last-child { border-bottom:none; }
    .meta { font-size:12px; color:var(--muted); margin-top:2px; }
    .del { border:none; background:rgba(255,59,48,.12); color:var(--red); border-radius:10px; padding:6px 10px; font-size:12px; font-weight:600; }
  </style>
</head>
<body>
  <div id="app"></div>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <script>
    const KEY = "ios_stock_avg_safari_v1";
    const CURRENCY = "HK$";
    let active = "ALL", chart = null;
    let records = JSON.parse(localStorage.getItem(KEY) || "null") || [
      { id: 1, symbol: "0700.HK", amount: 15000, shares: 40, times: 2 },
      { id: 2, symbol: "AAPL", amount: 8000, shares: 4.5, times: 3 }
    ];
    const save = () => localStorage.setItem(KEY, JSON.stringify(records));
    const fmt = (n) => CURRENCY + Number(n || 0).toLocaleString("en-US", { minimumFractionDigits: 2, maximumFractionDigits: 2 });

    function render() {
      const syms = [...new Set(records.map(r => r.symbol))];
      const list = active === "ALL" ? records : records.filter(r => r.symbol === active);
      let amt = 0, sh = 0, times = 0;
      const pts = list.map((r, i) => {
        const t = Math.max(1, Number(r.times) || 1);
        amt += r.amount * t; sh += r.shares * t; times += t;
        return { label: `#${i + 1} ${r.symbol}`, avg: sh > 0 ? +(amt / sh).toFixed(4) : 0 };
      });
      const avgPrice = sh > 0 ? amt / sh : 0;

      document.getElementById("app").innerHTML = `
        <div class="wrap">
          <div class="hero">
            <div>${active === "ALL" ? "全部股票" : active} 加權平均均價</div>
            <div class="avg">${fmt(avgPrice)}</div>
            <div class="metrics">
              <div class="metric"><span>總投入</span><strong>${fmt(amt)}</strong></div>
              <div class="metric"><span>總股數</span><strong>${sh.toLocaleString()}</strong></div>
              <div class="metric"><span>累計次數</span><strong>${times} 次</strong></div>
            </div>
          </div>
          <div class="card">
            <div class="pills">
              <button class="pill ${active === "ALL" ? "active" : ""}" data-s="ALL">全部</button>
              ${syms.map(s => `<button class="pill ${active === s ? "active" : ""}" data-s="${s}">${s}</button>`).join("")}
            </div>
            <canvas id="c" height="170"></canvas>
          </div>
          <form class="card" id="f">
            <div class="grid">
              <div><label>股票代號</label><input name="symbol" required value="${active === "ALL" ? "" : active}" placeholder="0700.HK" /></div>
              <div><label>每次投入金額</label><input name="amount" type="number" step="any" min="0" required placeholder="10000" /></div>
              <div><label>每次股數</label><input name="shares" type="number" step="any" min="0" required placeholder="50" /></div>
              <div><label>投入次數</label><input name="times" type="number" min="1" value="1" required /></div>
            </div>
            <button class="primary" type="submit">加入並重新計算均價</button>
          </form>
          <div class="card">
            ${list.map(r => {
              const t = Math.max(1, Number(r.times) || 1);
              const ba = r.amount * t, bs = r.shares * t;
              return `<div class="row"><div><strong>${r.symbol}</strong> · 均價 ${fmt(bs ? ba / bs : 0)}<div class="meta">每次 ${fmt(r.amount)} ×${t} 次 = ${fmt(ba)}（${bs} 股）</div></div><button class="del" data-d="${r.id}">刪除</button></div>`;
            }).join("") || `<div class="meta">暫無紀錄</div>`}
          </div>
        </div>`;

      document.querySelectorAll("[data-s]").forEach(b => b.onclick = () => { active = b.dataset.s; render(); });
      document.querySelectorAll("[data-d]").forEach(b => b.onclick = () => { records = records.filter(r => r.id !== +b.dataset.d); save(); render(); });
      document.getElementById("f").onsubmit = (e) => {
        e.preventDefault();
        const fd = new FormData(e.target);
        const symbol = String(fd.get("symbol")).trim().toUpperCase();
        const amount = +fd.get("amount"), shares = +fd.get("shares"), times = Math.max(1, parseInt(fd.get("times"), 10) || 1);
        if (!symbol || amount <= 0 || shares <= 0) return;
        records.push({ id: Date.now(), symbol, amount, shares, times });
        active = symbol; save(); render();
      };
      if (window.Chart) {
        chart?.destroy();
        chart = new Chart(document.getElementById("c").getContext("2d"), {
          type: "line",
          data: { labels: pts.map(p => p.label), datasets: [{ data: pts.map(p => p.avg), borderColor: "#007aff", backgroundColor: "rgba(0,122,255,.14)", fill: true, tension: .32, pointRadius: 3 }] },
          options: { responsive: true, plugins: { legend: { display: false } }, scales: { y: { beginAtZero: false } } }
        });
      }
    }
    render();
  </script>
</body>
</html>
