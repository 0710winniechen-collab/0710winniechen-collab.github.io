<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Rui-Wen (Winnie) Chen</title>
  <style>
    :root {
      --bg: #f7f5f0;
      --card: #ffffff;
      --text: #1f2421;
      --muted: #5c6660;
      --accent: #2f6f5e;
      --border: #e3dfd5;
    }
    body.dark {
      --bg: #141816;
      --card: #1d2320;
      --text: #eef2ef;
      --muted: #a4b0a9;
      --accent: #68b59f;
      --border: #2e3833;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.75;
    }
    .wrap { max-width: 860px; margin: 0 auto; padding: 28px 20px 64px; }
    header {
      display: flex; flex-wrap: wrap; gap: 12px;
      justify-content: space-between; align-items: center;
      margin-bottom: 24px;
    }
    .brand { font-weight: 700; font-size: 1.15rem; }
    .controls { display: flex; gap: 8px; }
    button {
      border: 1px solid var(--border);
      background: var(--card);
      color: var(--text);
      padding: 7px 12px;
      border-radius: 999px;
      cursor: pointer;
      font-size: 0.9rem;
    }
    button.active, button:hover {
      border-color: var(--accent);
      color: var(--accent);
    }
    nav {
      display: flex; flex-wrap: wrap; gap: 8px;
      margin-bottom: 22px;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 28px;
      box-shadow: 0 8px 24px rgba(0,0,0,0.04);
    }
    .tab-panel { display: none; }
    .tab-panel.active { display: block; }
    .pill {
      display: inline-block;
      background: color-mix(in srgb, var(--accent) 14%, transparent);
      color: var(--accent);
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.85rem;
      margin-bottom: 10px;
    }
    .bill-entry {
      padding: 16px 0;
      border-bottom: 1px solid var(--border);
    }
    .bill-entry:last-child {
      border-bottom: none;
      padding-bottom: 0;
    }
    .bill-entry h3 {
      margin: 0 0 6px;
      font-size: 1.05rem;
    }
    .bill-entry p {
      margin: 0;
      color: var(--muted);
    }
    .quote-box {
      margin-top: 18px;
      padding: 14px 16px;
      border-left: 3px solid var(--accent);
      background: color-mix(in srgb, var(--accent) 6%, transparent);
      border-radius: 8px;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="brand" id="brand">Rui-Wen (Winnie) Chen</div>
      <div class="controls">
        <button id="langBtn" type="button">EN</button>
        <button id="themeBtn" type="button">🌗</button>
      </div>
    </header>

    <nav aria-label="Sections">
      <button class="tab-btn active" data-tab="bills" id="nav-bills">美國總統與法案</button>
      <button class="tab-btn" data-tab="about" id="nav-about">自我介紹</button>
      <button class="tab-btn" data-tab="research" id="nav-research">研究觀察</button>
    </nav>

    <main class="card">
      <!-- 分頁 1：美國總統與法案（預設主軸） -->
      <section class="tab-panel active" id="panel-bills">
        <span class="pill" id="bills-pill">Main Focus</span>
        <h1 id="bills-title" style="margin:0 0 10px;">美國各總統簽署最多主題的法案</h1>
        <p id="bills-intro">
          這裡以純文字紀錄美國歷任總統任內簽署法案的核心主題分布。每一筆資料都可以逐步補上法案數量、代表性主題與立法背景。
        </p>

        <div id="bills-list">
          <div class="bill-entry">
            <h3>［範例］總統姓名（任期年份）</h3>
            <p>簽署最多主題：例如醫療、經濟、國防或社會福利。之後可直接把 R/API 撈出來的統計文字整理貼在這裡。</p>
          </div>
          <div class="bill-entry">
            <h3>［範例］下一位總統（任期年份）</h3>
            <p>可以在這裡寫下該任期內簽署最多法案的政策領域與簡短觀察。</p>
          </div>
        </div>
      </section>

      <!-- 分頁 2：自我介紹 -->
      <section class="tab-panel" id="panel-about">
        <span class="pill" id="about-pill">個人主頁</span>
        <h2 id="about-title" style="margin:0 0 10px;">嗨，我是 Rui-Wen (Winnie)</h2>
        <p id="about-body">
          這裡是我的個人小站，主軸放在整理美國各總統簽署最多主題的法案，並記錄我在立法政治與政策分析上的觀察。
        </p>
        <div class="quote-box">
          <div id="quote-text" style="margin-bottom:8px;">小彩蛋：議程、門檻與誰能簽名，往往比口號更早決定結果。</div>
          <button id="quoteBtn" type="button">換一句小語</button>
        </div>
      </section>

      <!-- 分頁 3：研究觀察 -->
      <section class="tab-panel" id="panel-research">
        <span class="pill" id="res-pill">Research Notes</span>
        <h2 id="res-title" style="margin:0 0 10px;">研究觀察與筆記</h2>
        <p id="res-body">
          整理立法審查、跨黨派協商、附帶決議與制度規則如何過濾政策訴求，記錄閱讀文獻與資料時的想法。
        </p>
      </section>
    </main>
  </div>

  <script>
    const copy = {
      zh: {
        navBills: "美國總統與法案",
        navAbout: "自我介紹",
        navResearch: "研究觀察",

        billsPill: "網站主軸",
        bills
    render();
  </script>
</body>
</html>
