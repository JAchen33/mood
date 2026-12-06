# 🌡️ 3D 心情溫度計療癒教室 (Mood Thermometer 3D Interactive Classroom)

結合 **心情溫度計（簡式健康量表 BSRS-5）**、**Three.js 擬真 3D 教室場景** 與 **Tone.js 頌缽音療／呼吸調節** 的社會情緒學習（SEL）正念減壓互動網頁應用程式。支援 **RWD 響應式跨裝置排版** 與 **PWA 漸進式網頁應用程式**（可安裝至手機、平板與電腦主畫面並支援離線快取）。

## 📁 GitHub 專案完整目錄架構

將以下檔案上傳至您的 GitHub 儲存庫根目錄，即可直接透過 **GitHub Pages** 發布上線：

```text
mood-thermometer-3d-classroom/
├── index.html          # 首頁主程式（含 3D 教室、BSRS-5 量表、Tone.js 音療、RWD 與 PWA 註冊）
├── manifest.json       # PWA 應用程式設定檔（定義名稱、顏色、Standalone 全螢幕模式與圖示）
├── sw.js               # PWA Service Worker（快取 index.html 與 Three.js / Tone.js 等核心資源）
├── .nojekyll           # 停用 GitHub Pages 預設 Jekyll 編譯，加速靜態資源載入
├── README.md           # 專案架構說明、教學功能導覽與部署指南
└── icons/              # PWA 跨平台應用程式圖示
    ├── icon.svg        # 向量心情溫度計圖示
    ├── icon-192.png    # Android / iOS 主畫面圖示 (192x192)
    └── icon-512.png    # PWA 啟動畫面與高解析度圖示 (512x512)
```

## ✨ 核心互動功能與教學設計

| 模組名稱 | 3D 幾何模型與互動方式 | 正念減壓與 SEL 教育價值 |
| :--- | :--- | :--- |
| **心情溫度計 (BSRS-5)** | 完整收錄前 5 題情緒量表與 ★ 第 6 題附加題（0 至 4 分），即時連動 3D 智慧黑板、講台生物回饋儀表與牆面立體溫度計。 | 協助師生覺察近一週的情緒困擾程度，提供對應的正念處方箋與專業心理諮詢資源（安心專線 `1925`、生命線 `1995`、張老師 `1980`）。 |
| **靜心雪花瓶 (Mind Jar)** | 支援滑鼠／單指拖曳旋轉、滾輪／雙指縮放；點擊後雪花與亮片會**由上而下緩慢垂直飄落**，最終完全靜止於瓶底（含 0% 至 100% 沉澱進度）。 | 雪花代表腦中紛飛的念頭，讓孩子專注看著雪花從上而下慢慢落定，訓練視覺追視專注力，讓呼吸與混亂思緒隨之安靜沉澱。 |
| **桌面減壓扭曲繩 (Tangle)** | 點擊可從桌面拿起浮空把玩，並動態變換 5 種 3D 參數曲線幾何形狀（無限流暢環、螺旋減壓結、溫暖愛心環、星芒三葉結、波浪麻花圈）。 | 透過視覺與觸覺幾何形變轉移焦慮注意力，釋放考前或課堂中的緊繃張力。 |
| **生態療癒魚缸** | 支援單指旋轉、雙指張合或滾輪縮放；點擊可投餵飼料呼喚 5 隻 3D 魚兒加速游動吐泡泡，並可切換 3 種生態燈光。 | 營造生機盎然的教室自然角落，透過觀察水草搖曳與魚群游動帶來平靜陪伴感。 |
| **3D 頌缽音療與呼吸調節** | 點擊課桌上的 3D 頌缽可觸發木槌敲擊、3D 金色聲波漣漪與 Tone.js 泛音共鳴（432Hz / 528Hz / 639Hz）；中央 3D 呼吸光球支援 `4-7-8`、`4-4-4-4 方塊` 與 `5-5 諧振` 呼吸。 | 僅在使用者主動點擊互動時才發出療癒泛音（無背景干擾音），引導交感與副交感神經平衡。 |
| **擬真建築、設備與人物** | 包含窗外校園建築與綠樹、可開關運轉的天花板吊扇、即時走動的牆面時鐘、情緒淨化燈塔，以及可點擊對話的佳慧老師、小安與小樂同學。 | 建立溫暖熟悉的教室安全感，隨時可點擊頂部「回到全景」按鈕一鍵返回教室全景視角。 |

## 📊 心情溫度計（簡式健康量表 BSRS-5）計分標準

量表請使用者回想「最近一星期中（包含今天）」困擾或苦惱的程度（`0` 完全沒有、`1` 輕微、`2` 中等程度、`3` 厲害、`4` 非常厲害）：

1. **睡眠困難，譬如難以入睡、易醒或早醒**（0–4 分）
2. **感覺緊張不安**（0–4 分）
3. **覺得容易苦惱或動怒**（0–4 分）
4. **感覺憂鬱、心情低落**（0–4 分）
5. **覺得比不上別人**（0–4 分）
- **★ 附加題：有自殺的想法**（0–4 分，單獨計分）

| 前 5 題總分區間 | 情緒困擾程度 | 系統正向協助與處方建議 |
| :--- | :--- | :--- |
| **0–5 分** | 一般正常範圍 | 身心狀態平穩，可自由體驗教室內的減壓小物與呼吸練習，維持日常好心情。 |
| **6–9 分** | 輕度情緒困擾 | 建議找親友或師長談談、抒發情緒，並搭配桌面扭曲繩、靜心雪花瓶與 4-7-8 呼吸放鬆。 |
| **10–14 分** | 中度情緒困擾 | 建議尋求心理衛生或精神醫療專業諮詢，善用校園輔導室與專業諮商資源。 |
| **15 分以上** | 重度情緒困擾 | 建議尋求精神醫療專業諮詢，由專業醫師與心理師提供完整支持與陪伴。 |
| **★ 附加題 ≥ 2 分** | 特別關懷指標 | 當「有自殺的想法」評分達 2 分（中等程度）以上時，建議立即尋求精神醫療專業諮詢，並可撥打 24 小時免費安心專線 `1925`、生命線 `1995` 或張老師 `1980`。 |

## 📱 RWD 與 PWA 設定檔案內容

### 1. `manifest.json`

```json
{
  "name": "3D 心情溫度計療癒教室 (BSRS-5 正念減壓空間)",
  "short_name": "心情溫度計3D",
  "description": "結合 Three.js 3D 教室場景、Tone.js 頌缽與呼吸音療、心情溫度計 (簡式健康量表 BSRS-5) 的正念減壓互動網頁應用程式",
  "lang": "zh-TW",
  "start_url": "./index.html",
  "scope": "./",
  "display": "standalone",
  "orientation": "any",
  "background_color": "#0f172a",
  "theme_color": "#0f172a",
  "categories": ["education", "health", "lifestyle"],
  "icons": [
    {
      "src": "icons/icon.svg",
      "sizes": "any",
      "type": "image/svg+xml",
      "purpose": "any"
    },
    {
      "src": "icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any maskable"
    },
    {
      "src": "icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any maskable"
    }
  ]
}
```

### 2. `sw.js` (Service Worker)

```javascript
const CACHE_NAME = 'mood-thermometer-3d-v1.2';
const PRECACHE_ASSETS = [
  './',
  './index.html',
  './manifest.json',
  './icons/icon.svg',
  './icons/icon-192.png',
  './icons/icon-512.png',
  'https://cdn.tailwindcss.com/3.4.17',
  'https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js',
  'https://cdn.jsdelivr.net/npm/tone@14.8.49/build/Tone.js',
  'https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js'
];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => cache.addAll(PRECACHE_ASSETS)).then(() => self.skipWaiting())
  );
});

self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((keys) =>
      Promise.all(keys.filter((k) => k !== CACHE_NAME).map((k) => caches.delete(k)))
    ).then(() => self.clients.claim())
  );
});

self.addEventListener('fetch', (event) => {
  if (event.request.method !== 'GET') return;
  event.respondWith(
    caches.match(event.request).then((cachedResponse) => {
      if (cachedResponse) return cachedResponse;
      return fetch(event.request).then((networkResponse) => {
        if (networkResponse && networkResponse.status === 200) {
          const responseClone = networkResponse.clone();
          caches.open(CACHE_NAME).then((cache) => cache.put(event.request, responseClone));
        }
        return networkResponse;
      }).catch(() => caches.match('./index.html'));
    })
  );
});
```

## 🚀 如何上傳至 GitHub 並開啟 GitHub Pages

### 方法一：網頁直接上傳（最快速）
1. 解壓縮專案壓縮包 `mood-thermometer-3d-pwa-github.zip`。
2. 登入 GitHub 建立一個公開儲存庫（例如 `mood-thermometer-3d`）。
3. 點擊 **Add file** → **Upload files**，將 `index.html`、`manifest.json`、`sw.js`、`.nojekyll`、`README.md` 與 `icons/` 資料夾拖曳上傳並點擊 **Commit changes**。
4. 前往儲存庫的 **Settings** → **Pages**，在 **Build and deployment** 選擇 `Deploy from a branch`，分支選擇 `main` / `(root)` 並按下 **Save**。
5. 等待約 1 分鐘後，即可取得 `https://<您的帳號>.github.io/mood-thermometer-3d/` 網址，供師生在平板、手機或教室大屏開啟並安裝為 PWA App！

### 方法二：使用 Git / GitHub CLI 一鍵部署
```bash
git init
git add .
git commit -m "Initial commit: 3D Mood Thermometer Classroom PWA"
gh repo create mood-thermometer-3d --public --source=. --push
```
