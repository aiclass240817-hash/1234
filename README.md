<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>嘉義在地觀光 × 生活服務｜Chiayi Travel & Life</title>
  <meta name="description" content="整合嘉義在地觀光資訊，提供食衣住行服務，並附App模擬：推廣資訊、景點介紹、緊急避難與醫療資訊。" />
  <style>
    :root{
      --bg:#0b0f14; /* 深色主題背景 */
      --fg:#eef2f7; /* 文字顏色 */
      --muted:#9fb0c0;
      --card:#121821;
      --accent:#4ad1c7; /* 湖綠 */
      --accent-2:#ffd166; /* 暖陽黃 */
      --danger:#ff6b6b;
      --ok:#4cd964;
      --shadow:0 10px 30px rgba(0,0,0,.35);
      --radius:18px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{margin:0;background:linear-gradient(180deg,#0a0e13,#101721);color:var(--fg);font:16px/1.6 system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial,"Noto Sans TC","PingFang TC","Microsoft JhengHei",sans-serif;}
    a{color:var(--accent);text-decoration:none}
    .container{max-width:1200px;margin:0 auto;padding:20px}
    header{position:sticky;top:0;z-index:50;background:rgba(10,14,19,.7);backdrop-filter:blur(8px);border-bottom:1px solid rgba(255,255,255,.06)}
    .nav{display:flex;align-items:center;gap:14px;justify-content:space-between;padding:12px 20px}
    .brand{display:flex;align-items:center;gap:10px;font-weight:800;letter-spacing:.5px}
    .brand .logo{width:36px;height:36px;border-radius:50%;background:radial-gradient(circle at 30% 30%,var(--accent),#2e8a82);box-shadow:0 0 24px rgba(74,209,199,.5)}
    .nav a{color:var(--fg);opacity:.9;padding:8px 12px;border-radius:12px}
    .nav a:hover{background:rgba(255,255,255,.06)}

    .hero{display:grid;grid-template-columns:1.2fr .8fr;gap:18px;align-items:stretch;margin-top:18px}
    .card{background:linear-gradient(180deg,#0f1722,#0b1018);border:1px solid rgba(255,255,255,.06);border-radius:var(--radius);box-shadow:var(--shadow);}
    .card.pad{padding:20px}
    .title{font-size:clamp(24px,2.6vw,38px);font-weight:900;line-height:1.2;margin:0}
    .subtitle{color:var(--muted);margin:.4rem 0 1rem}
    .tagbar{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0}
    .tag{padding:6px 12px;border:1px solid rgba(255,255,255,.08);border-radius:999px;color:var(--muted);cursor:pointer}
    .tag.active{background:rgba(74,209,199,.15);border-color:var(--accent);color:var(--fg)}

    .search{display:flex;gap:10px;margin:10px 0}
    .input{flex:1;padding:12px 14px;border-radius:14px;border:1px solid rgba(255,255,255,.08);background:#0b1018;color:var(--fg)}
    .btn{padding:10px 14px;border-radius:12px;border:1px solid rgba(255,255,255,.1);background:linear-gradient(180deg,#17212f,#121a27);color:var(--fg);cursor:pointer}
    .btn:hover{filter:brightness(1.05)}
    .btn.primary{border-color:transparent;background:linear-gradient(180deg,#38c7bc,var(--accent));color:#042d3a;font-weight:800}
    .btn.warn{background:linear-gradient(180deg,#ff8f8f,#ff6b6b);border-color:#ff6b6b;color:#2b0a0a}

    .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
    .place{display:flex;flex-direction:column;height:100%;overflow:hidden}
    .thumb{height:140px;background:#0c121a;border-bottom:1px solid rgba(255,255,255,.06);background-size:cover;background-position:center}
    .place .content{padding:14px}
    .pill{display:inline-block;padding:4px 10px;border-radius:999px;font-size:12px;margin-right:6px;border:1px solid rgba(255,255,255,.12);color:var(--muted)}

    .split{display:grid;grid-template-columns:1fr 1fr;gap:16px}
    .list{display:grid;grid-template-columns:1fr 1fr;gap:10px}
    .li{padding:12px;border-radius:14px;border:1px solid rgba(255,255,255,.06);background:#0b1018}

    /* App 模擬 */
    .app{position:relative;max-width:420px;margin-left:auto;margin-right:auto;border-radius:30px;border:1px solid rgba(255,255,255,.08);overflow:hidden;background:linear-gradient(180deg,#0e1620,#0a0e13)}
    .app-header{display:flex;align-items:center;justify-content:space-between;padding:14px 16px;border-bottom:1px solid rgba(255,255,255,.06)}
    .tabs{display:grid;grid-template-columns:repeat(4,1fr);border-bottom:1px solid rgba(255,255,255,.06)}
    .tab{padding:10px 6px;text-align:center;cursor:pointer;color:var(--muted);font-weight:700}
    .tab.active{color:var(--accent);border-bottom:2px solid var(--accent)}
    .panel{display:none;padding:12px}
    .panel.active{display:block}

    .promo{display:grid;grid-template-columns:1fr 1fr;gap:12px}
    .promo .box{border-radius:16px;padding:12px;background:linear-gradient(180deg,#132030,#0e1520);border:1px solid rgba(255,255,255,.06)}

    .hotlines{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
    .hot{display:flex;align-items:center;justify-content:space-between;padding:12px;border-radius:14px;border:1px solid rgba(255,255,255,.06);background:#0b1018}

    .mapbox{padding:12px;border-radius:16px;border:1px solid rgba(255,255,255,.06);background:#0b1018}
    .small{font-size:12px;color:var(--muted)}

    footer{margin:30px 0 60px;color:var(--muted);text-align:center}

    /* 響應式 */
    @media (max-width: 980px){
      .hero{grid-template-columns:1fr}
      .grid{grid-template-columns:1fr 1fr}
      .split{grid-template-columns:1fr}
    }
    @media (max-width: 640px){
      .grid{grid-template-columns:1fr}
    }
  </style>
</head>
<body>
  <header>
    <nav class="nav container">
      <div class="brand"><div class="logo" aria-hidden></div><span>Chiayi Travel & Life</span></div>
      <div class="links" aria-label="主選單">
        <a href="#tourism">觀光</a>
        <a href="#services">食衣住行</a>
        <a href="#app">App 模擬</a>
        <a href="#emergency">緊急避難</a>
        <a href="#medical">醫療</a>
      </div>
    </nav>
  </header>

  <main class="container">
    <!-- Hero & Search -->
    <section class="hero">
      <div class="card pad">
        <h1 class="title">嘉義在地觀光 × 生活服務整合平台</h1>
        <p class="subtitle">一站式找景點、吃住行，再附上緊急避難與醫療資訊。支援關鍵字搜尋、主題篩選、行程收藏。</p>
        <div class="search" role="search">
          <input id="q" class="input" placeholder="搜尋關鍵字（例如：阿里山、火雞肉飯、親子、日出）" />
          <button class="btn" onclick="filterPlaces()">搜尋</button>
          <button class="btn" onclick="resetFilters()">重置</button>
        </div>
        <div class="tagbar" id="tagbar" aria-label="主題標籤"></div>
      </div>
      <!-- App quick preview -->
      <div class="card pad" style="display:flex;flex-direction:column;gap:10px">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <strong>快速工具</strong>
          <button class="btn" onclick="toggleTheme()" aria-label="切換深淺色">切換主題</button>
        </div>
        <div class="list">
          <div class="li">
            <div style="font-weight:700">現在時間</div>
            <div id="now" class="small"></div>
          </div>
          <div class="li">
            <div style="font-weight:700">我的位置</div>
            <div class="small" id="mypos">尚未取得</div>
            <button class="btn" style="margin-top:8px" onclick="getLocation()">取得定位</button>
          </div>
        </div>
        <div class="mapbox small">提醒：本頁示範之避難點、醫療院所僅為樣例資料，實際資訊請以政府單位公告為準；緊急情況請直接撥打 <a href="tel:119">119</a> 或 <a href="tel:110">110</a>。</div>
      </div>
    </section>

    <!-- Tourism / blog-like cards -->
    <section id="tourism" style="margin-top:24px">
      <h2 style="margin:6px 0 14px">推薦景點</h2>
      <div id="places" class="grid"></div>
    </section>

    <!-- Services: 食衣住行 -->
    <section id="services" style="margin-top:28px">
      <h2 style="margin:6px 0 14px">在地服務｜食・衣・住・行</h2>
      <div class="split">
        <div class="card pad">
          <h3>食｜美食地圖（範例）</h3>
          <div class="list" id="foodList"></div>
        </div>
        <div class="card pad">
          <h3>衣｜特色店家（範例）</h3>
          <div class="list" id="wearList"></div>
        </div>
        <div class="card pad">
          <h3>住｜旅宿（範例）</h3>
          <div class="list" id="stayList"></div>
        </div>
        <div class="card pad">
          <h3>行｜交通（範例）</h3>
          <div class="list" id="moveList"></div>
        </div>
      </div>
    </section>

    <!-- App 模擬：四大功能 -->
    <section id="app" style="margin-top:28px">
      <h2 style="margin:6px 0 14px">App 功能模擬</h2>
      <div class="app card">
        <div class="app-header">
          <strong>Chiayi Go!</strong>
          <div class="small" id="net">網路：偵測中...</div>
        </div>
        <div class="tabs">
          <div class="tab active" data-tab="t1">推廣資訊</div>
          <div class="tab" data-tab="t2">景點介紹</div>
          <div class="tab" data-tab="t3">緊急避難</div>
          <div class="tab" data-tab="t4">醫療</div>
        </div>
        <div class="panel active" id="t1">
          <div class="promo" id="promoList"></div>
          <div style="display:flex;gap:8px;margin-top:10px">
            <button class="btn primary" onclick="notify('🎉 已訂閱嘉義活動推播')">訂閱推播</button>
            <button class="btn" onclick="share()">分享給朋友</button>
          </div>
          <p class="small" style="margin-top:8px">提示：可把這個網站加到主畫面，當成 PWA（漸進式網頁 App）使用。</p>
        </div>
        <div class="panel" id="t2">
          <div id="miniPlaces" class="grid"></div>
        </div>
        <div class="panel" id="t3">
          <div class="hotlines" style="margin-bottom:10px">
            <a class="hot" href="tel:119"><span>🔥 119 救護/消防</span><strong>撥打</strong></a>
            <a class="hot" href="tel:110"><span>🚨 110 警政</span><strong>撥打</strong></a>
            <a class="hot" href="tel:165"><span>🛡️ 165 反詐騙</span><strong>撥打</strong></a>
            <a class="hot" href="tel:113"><span>💛 113 保護專線</span><strong>撥打</strong></a>
          </div>
          <div class="mapbox">
            <strong>就近避難點（示例資料）</strong>
            <div id="shelterList" class="list" style="margin-top:8px"></div>
            <div class="small" style="margin-top:8px">說明：定位後會依距離排序。請依政府與地方公告為準。</div>
            <button class="btn" style="margin-top:10px" onclick="getLocation(true)">重新定位並排序</button>
          </div>
          <div class="mapbox" style="margin-top:10px">
            <strong>遇到「慎核/可疑」問題怎麼求助？</strong>
            <ul>
              <li>立即保留證據（截圖、錄音、匯款資訊），避免被刪除。</li>
              <li>撥打 <a href="tel:165">165 反詐騙專線</a> 咨詢與通報。</li>
              <li>若有人身安全威脅，請直接撥打 <a href="tel:110">110</a> 。</li>
            </ul>
          </div>
        </div>
        <div class="panel" id="t4">
          <div class="list" id="hospitalList"></div>
          <p class="small" style="margin-top:8px">醫療院所資料為示例，用於介面呈現；請依院所官網或衛生單位資訊為準。</p>
        </div>
      </div>
    </section>

    <!-- Emergency & Medical (網頁版區塊) -->
    <section id="emergency" style="margin-top:28px">
      <h2 style="margin:6px 0 14px">緊急避難（網頁版）</h2>
      <div class="split">
        <div class="card pad">
          <h3>一鍵求助</h3>
          <div class="hotlines">
            <a class="hot" href="tel:119"><span>🔥 119 救護/消防</span><strong>撥打</strong></a>
            <a class="hot" href="tel:110"><span>🚨 110 警政</span><strong>撥打</strong></a>
            <a class="hot" href="tel:165"><span>🛡️ 165 反詐騙</span><strong>撥打</strong></a>
            <a class="hot" href="sms:+886911?&body=%E6%88%91%E9%9C%80%E8%A6%81%E6%8F%90%E4%BE%9B%E5%B8%AE%E5%8A%A9">✉️ SMS 模板</a>
          </div>
        </div>
        <div class="card pad">
          <h3>避難檢查清單（簡版）</h3>
          <ul style="margin-top:0">
            <li>攜帶：身分證件、重要藥物、手機與行動電源、簡易乾糧與飲水。</li>
            <li>關閉：瓦斯與電源，鎖門並告知家人集合點。</li>
            <li>確認：官方發布之避難路線與開放處所。</li>
          </ul>
          <button class="btn" onclick="downloadChecklist()">下載離線清單（.txt）</button>
        </div>
      </div>
    </section>

    <section id="medical" style="margin-top:28px">
      <h2 style="margin:6px 0 14px">醫療資訊（網頁版）</h2>
      <div class="grid" id="medicalCards"></div>
    </section>

    <footer>
      <div>© <span id="year"></span> Chiayi Travel & Life · 本頁為範例前端（單檔 HTML + CSS + JS）。</div>
    </footer>
  </main>

  <script>
    // ===== 資料區（可自行替換/擴充） =====
    const TAGS = ["熱門","阿里山","森林步道","親子","文化歷史","市區散策","海港","夜景","日出","夜市","咖啡"];

    const PLACES = [
      { id:1, name:"阿里山國家森林遊樂區", district:"阿里山鄉", tags:["熱門","阿里山","森林步道","日出"],
        cover:"https://images.unsplash.com/photo-1519681393784-d120267933ba?q=80&w=1200&auto=format&fit=crop", // 示意圖
        desc:"看日出、雲海與神木群的經典路線，季節性賞櫻、步道豐富。",
        coords:{lat:23.51,lng:120.80}
      },
      { id:2, name:"檜意森活村", district:"東區", tags:["文化歷史","市區散策","咖啡"],
        cover:"https://images.unsplash.com/photo-1472214103451-9374bd1c798e?q=80&w=1200&auto=format&fit=crop",
        desc:"日式宿舍群改造文創聚落，適合漫步拍照與咖啡小憩。",
        coords:{lat:23.48,lng:120.45}
      },
      { id:3, name:"故宮南院（嘉義院區）", district:"太保市", tags:["文化歷史","親子"],
        cover:"https://images.unsplash.com/photo-1473186578172-c141e6798cf4?q=80&w=1200&auto=format&fit=crop",
        desc:"亞洲藝術文化主題博物館，建築地標與常設/特展。",
        coords:{lat:23.46,lng:120.30}
      },
      { id:4, name:"布袋漁港", district:"布袋鎮", tags:["海港","夜景"],
        cover:"https://images.unsplash.com/photo-1493558103817-58b2924bce98?q=80&w=1200&auto=format&fit=crop",
        desc:"海港風情与海味小吃，黃昏看夕陽、夜晚看港燈。",
        coords:{lat:23.39,lng:120.15}
      },
      { id:5, name:"文化路夜市", district:"東區", tags:["夜市","市區散策","熱門"],
        cover:"https://images.unsplash.com/photo-1536098561742-ca998e48cbcc?q=80&w=1200&auto=format&fit=crop",
        desc:"嘉義經典夜市，火雞肉飯、飲品與各式小吃。",
        coords:{lat:23.48,lng:120.45}
      },
      { id:6, name:"蘭潭風景區", district:"東區", tags:["市區散策","夜景"],
        cover:"https://images.unsplash.com/photo-1501785888041-af3ef285b470?q=80&w=1200&auto=format&fit=crop",
        desc:"環潭步道與夜間燈景，適合慢跑漫步。",
        coords:{lat:23.47,lng:120.48}
      }
    ];

    // 食衣住行（示例）
    const FOODS = [
      {name:"火雞肉飯（在地多店家）", note:"嘉義經典必吃，搭配筍乾與雞油飯香"},
      {name:"砂鍋魚頭", note:"冬日暖胃的人氣料理"},
      {name:"豆花・冰品", note:"消暑甜點，夜市常見"},
      {name:"咖啡館", note:"市中心文青聚落眾多"}
    ];
    const WEARS = [
      {name:"在地設計選物（示例）", note:"文創小店、手作飾品"},
      {name:"雨具與登山用品（示例）", note:"應對山區天氣多變"}
    ];
    const STAYS = [
      {name:"市中心旅店（示例）", note:"步行可達夜市與車站"},
      {name:"山區民宿（示例）", note:"清晨看雲海與日出"}
    ];
    const MOVES = [
      {name:"台鐵嘉義站", note:"銜接阿里山林鐵與市區公車"},
      {name:"高鐵嘉義站", note:"轉乘公車/計程車入市"},
      {name:"林業鐵路（示例）", note:"阿里山路線熱門觀光交通"}
    ];

    // 推廣資訊（App）
    const PROMOS = [
      {title:"🌟 城市光廊活動週", text:"週末晚間音樂與市集，市區散策好去處。"},
      {title:"🚌 親子小旅行加碼", text:"博物館＋森林步道，套票示意。"},
      {title:"☕ 咖啡慢旅月", text:"在地烘豆地圖，打卡送小禮（示例）。"},
      {title:"🎆 光影展演", text:"節慶限定燈光秀時段（示例）。"}
    ];

    // 避難點（示例坐標，不代表真實收容開放）
    const SHELTERS = [
      {name:"嘉義市立體育場（示例）", addr:"東區示例路 1 號", coords:{lat:23.4626,lng:120.4474}},
      {name:"文化公園（示例）", addr:"西區示例街 99 號", coords:{lat:23.4780,lng:120.4410}},
      {name:"太保市民活動中心（示例）", addr:"太保市示例路 88 號", coords:{lat:23.4580,lng:120.3340}}
    ];

    // 醫療院所（示例：用於介面）
    const HOSPITALS = [
      {name:"嘉義基督教醫院（示例）", dept:["急診","內科","外科"], map:"https://maps.google.com/?q=Chiayi+Christian+Hospital", coords:{lat:23.4809,lng:120.4545}},
      {name:"聖馬爾定醫院（示例）", dept:["急診","家醫","兒科"], map:"https://maps.google.com/?q=St.+Martin+De+Porres+Hospital+Chiayi", coords:{lat:23.4876,lng:120.4360}},
      {name:"長庚紀念醫院 嘉義分院（示例）", dept:["急診","內外科"], map:"https://maps.google.com/?q=Chang+Gung+Memorial+Hospital+Chiayi", coords:{lat:23.4630,lng:120.2460}}
    ];

    // ===== 工具函式 =====
    const $ = sel => document.querySelector(sel);
    const $$ = sel => Array.from(document.querySelectorAll(sel));

    function createPlaceCard(p){
      const tagHtml = p.tags.map(t=>`<span class="pill">${t}</span>`).join("");
      return `<article class="card place" data-tags="${p.tags.join(',')}">
        <div class="thumb" style="background-image:url('${p.cover}')"></div>
        <div class="content">
          <h3 style="margin:0 0 4px">${p.name}</h3>
          <div class="small">${p.district} · ${tagHtml}</div>
          <p style="margin:.6rem 0 0">${p.desc}</p>
          <div style="display:flex;gap:8px;margin-top:10px">
            <button class="btn" onclick='saveTrip(${JSON.stringify(p).replace(/'/g,"&apos;")})'>加入行程</button>
            <a class="btn" href="https://maps.google.com/?q=${encodeURIComponent(p.name)}" target="_blank" rel="noopener">導航</a>
          </div>
        </div>
      </article>`;
    }

    function renderPlaces(){
      $('#places').innerHTML = PLACES.map(createPlaceCard).join('');
      $('#miniPlaces').innerHTML = PLACES.slice(0,4).map(createPlaceCard).join('');
    }

    function renderTags(){
      const tags = TAGS.map(t=>`<button class="tag" data-tag="${t}">${t}</button>`).join('');
      $('#tagbar').innerHTML = tags;
      $('#tagbar').addEventListener('click',e=>{
        const el = e.target.closest('.tag'); if(!el) return;
        el.classList.toggle('active'); filterPlaces();
      });
    }

    function filterPlaces(){
      const q = $('#q').value.trim().toLowerCase();
      const active = $$('#tag.active').map(x=>x.dataset.tag); // none (we're not using this id)
      const actTags = Array.from($('#tagbar').querySelectorAll('.tag.active')).map(x=>x.dataset.tag);
      $$('#places .place').forEach(card=>{
        const tags = card.dataset.tags.toLowerCase();
        const text = card.innerText.toLowerCase();
        const okQ = !q || text.includes(q);
        const okT = !actTags.length || actTags.some(t=>tags.includes(t.toLowerCase()));
        card.style.display = (okQ && okT) ? 'flex' : 'none';
      });
    }
    function resetFilters(){
      $('#q').value = '';
      $('#tagbar').querySelectorAll('.tag.active').forEach(x=>x.classList.remove('active'));
      filterPlaces();
    }

    function renderServices(){
      const fill = (id, list) => {
        $(id).innerHTML = list.map(x=>`<div class="li"><strong>${x.name}</strong><div class="small">${x.note||''}</div></div>`).join('');
      }
      fill('#foodList', FOODS); fill('#wearList', WEARS); fill('#stayList', STAYS); fill('#moveList', MOVES);
    }

    function renderPromos(){
      $('#promoList').innerHTML = PROMOS.map(p=>`<div class="box"><div style="font-weight:800">${p.title}</div><div class="small">${p.text}</div></div>`).join('');
    }

    function renderShelters(){
      const items = SHELTERS.map((s,i)=>`<div class="li"><strong>${s.name}</strong><div class="small">${s.addr}</div>
        <div style="display:flex;gap:8px;margin-top:8px">
          <a class="btn" href="https://maps.google.com/?q=${encodeURIComponent(s.name)}" target="_blank">開啟地圖</a>
          <button class="btn" onclick="setNav(${i})">以此為導航目的地</button>
        </div>
      </div>`).join('');
      $('#shelterList').innerHTML = items;
    }

    function renderHospitals(){
      const make = h=>`<div class="li"><strong>${h.name}</strong>
        <div class="small">科別：${h.dept.join('、')}</div>
        <div style="display:flex;gap:8px;margin-top:8px">
          <a class="btn" href="${h.map}" target="_blank" rel="noopener">地圖/導航</a>
        </div>
      </div>`;
      $('#hospitalList').innerHTML = HOSPITALS.map(make).join('');
      $('#medicalCards').innerHTML = HOSPITALS.map(h=>`<article class="card pad"><h3 style="margin-top:0">${h.name}</h3><div class="small">科別：${h.dept.join('、')}</div><div style="margin-top:8px"><a class="btn" href="${h.map}" target="_blank">地圖/導航</a></div></article>`).join('');
    }

    // ===== 互動區 =====
    function notify(msg){
      if(window.Notification && Notification.permission === 'granted') new Notification(msg);
      else alert(msg);
    }

    function share(){
      const data = {title:'Chiayi Travel & Life', text:'嘉義在地觀光×生活服務，一站式平台', url:location.href};
      if(navigator.share) navigator.share(data); else alert('可複製網址分享：\n'+location.href);
    }

    function saveTrip(place){
      const key='trip';
      const cur = JSON.parse(localStorage.getItem(key)||'[]');
      if(!cur.find(x=>x.id===place.id)) cur.push(place);
      localStorage.setItem(key, JSON.stringify(cur));
      notify('✅ 已加入行程：'+place.name);
    }

    function toggleTheme(){
      const dark = document.body.dataset.theme !== 'light';
      document.body.dataset.theme = dark ? 'light' : 'dark';
      if(dark){
        // 簡易淺色切換
        document.documentElement.style.setProperty('--bg','#f7fafc');
        document.documentElement.style.setProperty('--fg','#10141a');
        document.documentElement.style.setProperty('--card','#ffffff');
      }else{
        document.documentElement.style.setProperty('--bg','#0b0f14');
        document.documentElement.style.setProperty('--fg','#eef2f7');
        document.documentElement.style.setProperty('--card','#121821');
      }
    }

    // ---- 定位 & 距離排序 ----
    let myCoord = null;
    function getLocation(silent){
      if(!navigator.geolocation){ $('#mypos').textContent='裝置不支援定位'; return; }
      navigator.geolocation.getCurrentPosition(pos=>{
        myCoord = {lat:pos.coords.latitude, lng:pos.coords.longitude};
        $('#mypos').textContent = `${myCoord.lat.toFixed(4)}, ${myCoord.lng.toFixed(4)}`;
        if(silent!==false) sortSheltersByDistance();
      }, err=>{
        $('#mypos').textContent = '定位失敗：'+err.message;
      }, {enableHighAccuracy:true, timeout:8000, maximumAge:60000});
    }

    function haversine(a,b){
      const toRad = d=>d*Math.PI/180; const R=6371;
      const dLat = toRad(b.lat-a.lat), dLng = toRad(b.lng-a.lng);
      const h = Math.sin(dLat/2)**2 + Math.cos(toRad(a.lat))*Math.cos(toRad(b.lat))*Math.sin(dLng/2)**2;
      return 2*R*Math.asin(Math.sqrt(h)); // km
    }

    function sortSheltersByDistance(){
      if(!myCoord) return;
      SHELTERS.sort((s1,s2)=>haversine(myCoord,s1.coords)-haversine(myCoord,s2.coords));
      renderShelters();
      // 在每個卡片上加距離顯示
      const cards = $('#shelterList').querySelectorAll('.li');
      cards.forEach((el,i)=>{
        const d = haversine(myCoord,SHELTERS[i].coords).toFixed(2);
        const tag = document.createElement('div'); tag.className='small'; tag.textContent=`距離約 ${d} km`;
        el.appendChild(tag);
      });
      notify('📍 依距離重新排序完成');
    }

    function setNav(i){
      const s = SHELTERS[i];
      window.open(`https://maps.google.com/?q=${encodeURIComponent(s.name)}`,'_blank');
    }

    function downloadChecklist(){
      const lines = [
        '【避難檢查清單（簡版）】',
        '- 身分證件、健保卡、重要藥物、現金、手機、充電器/行動電源',
        '- 簡易乾糧與飲水、雨具、保暖衣物、口罩',
        '- 關閉瓦斯與電源，鎖門；與家人約定集合點',
        '- 依政府公告之避難收容處所前往',
        '— 本清單為示例檔案 —'
      ].join('\n');
      const blob = new Blob([lines],{type:'text/plain;charset=utf-8'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a'); a.href=url; a.download='避難檢查清單_示例.txt'; a.click();
      URL.revokeObjectURL(url);
    }

    // ---- 分頁切換 ----
    $$('.tab').forEach(tab=>tab.addEventListener('click',()=>{
      $$('.tab').forEach(x=>x.classList.remove('active'));
      tab.classList.add('active');
      const id = tab.dataset.tab;
      $$('.panel').forEach(p=>p.classList.toggle('active', p.id===id));
    }));

    // ---- 初始化 ----
    function init(){
      renderTags(); renderPlaces(); renderServices(); renderPromos(); renderShelters(); renderHospitals();
      $('#year').textContent = new Date().getFullYear();
      $('#now').textContent = new Date().toLocaleString('zh-TW', { hour12:false });
      setInterval(()=> $('#now').textContent = new Date().toLocaleString('zh-TW', { hour12:false }), 1000*30);
      if('onLine' in navigator){ $('#net').textContent = '網路：'+(navigator.onLine?'已連線':'離線'); }
      window.addEventListener('online', ()=> $('#net').textContent='網路：已連線');
      window.addEventListener('offline', ()=> $('#net').textContent='網路：離線');
    }
    init();
  </script>
</body>
</html>
