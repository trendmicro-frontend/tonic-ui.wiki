# Tonic UI：Vite／Webpack 建置、CDN 優先與 Local Fallback

日期：2026-10-08  
預設以 Vite 或 Webpack 建置 app，同時保存完整 local 產物。相同版本的公開 esm.sh runtime 可載入時，以 CDN 優先；不部署自架 server，也不需要私有 registry credential。

> 文件入口：[Tonic UI CDN-first 架構](ESM-CDN-Architecture) · [Vite／Webpack 設定與部署](Tonic-UI-Public-ESM-Deployment)

本頁只記錄 Tonic UI 的套件、設定與可執行範例，不重複通用架構與 Release plan。

## 預設 App Build：CDN-first＋Local Fallback

本節是 app 的建置方式，與後面的「Tonic UI 套件建置」不同。預設 build 保留完整 local dependencies；另外產生 externalized CDN build。原始碼、lockfile、API endpoints、feature flags 與 production defines 要一致，只切換 runtime dependency strategy。

建置後 app entry 必須 **export `mount(element)`，且頂層不立即 mount app**。Bootstrap 在整張啟動模組圖載入成功後才呼叫它。下面是可直接用於範例的 `src/app-entry.js`；一般 JSX／TSX app 保留既有編譯 plugins／loaders：

```js
import React, { useState } from 'react';
import { createRoot } from 'react-dom/client';
import { Button, TonicProvider } from '@tonic-ui/react';

function Demo() {
  const [count, setCount] = useState(0);
  return React.createElement(TonicProvider, null,
    React.createElement(Button,
      { onClick: () => setCount(value => value + 1) },
      `Clicked ${count} times`));
}

export function mount(element) {
  createRoot(element).render(React.createElement(Demo));
}
```

### Vite 雙 build

以下範例使用 Vite 6／7 的 `build.rollupOptions`，已以現有 Vite 6.4.3 執行。`preserveEntrySignatures` 保留供 bootstrap 呼叫的 `mount` export；輸入是 JS，不是會自動 mount 的 HTML。Vite 8 需按該版本的 `build.rolldownOptions` API 調整相同選項，不能假設所有版本設定名稱一致。

保存為 `vite.config.mjs`，或將這些變更合併到產品現有設定，不移除既有 plugins／aliases：

```js
import { defineConfig } from 'vite';
import { dirname, resolve } from 'node:path';
import { fileURLToPath } from 'node:url';

const root = dirname(fileURLToPath(import.meta.url));
const sharedPackages = [
  'react', 'react-dom', '@emotion/react', '@emotion/styled', '@tonic-ui/react',
];
const isShared = id => sharedPackages.some(
  name => id === name || id.startsWith(`${name}/`)
);

export default defineConfig(({ mode }) => {
  const strategy = mode === 'cdn' ? 'cdn' : 'local';
  return {
    root,
    base: './',
    publicDir: false,
    build: {
      outDir: `dist/${strategy}`,
      manifest: true,
      target: 'es2022',
      modulePreload: false,
      rollupOptions: {
        input: resolve(root, 'src/app-entry.js'),
        preserveEntrySignatures: 'strict',
        external: strategy === 'cdn' ? isShared : undefined,
      },
    },
  };
});
```

```bash
npx --no-install vite build
npx --no-install vite build --mode cdn
```

第一個命令是普通 production build，輸出 `dist/local`；第二個輸出 `dist/cdn`。不要使用 `--mode local`：Vite 保留 `.local` 作環境檔 suffix，不能以它作 mode name。兩個 mode 的 `.env` 配置需對齊，不能意外改變 API／feature flags。

各自的 `dist/{local,cdn}/.vite/manifest.json` 中，取得 `src/app-entry.js` 的 `file`。CSS 清單來自 entry 的 `css`，以及沿 `imports` 遞迴取得的 chunk `css`，去重後填入下面 descriptor。動態 chunks、assets 與相對路徑保持原輸出，不只部署 entry 檔案。

### Webpack 雙 build

以下為 Webpack 5 的原生 ESM output。`externalsType: 'module'` 不依賴 `window.React`；`output.library.type: 'module'` 保留 `mount` export。範例 entry 是普通 JS；有 JSX／TSX、CSS 時合併既有 loaders／plugins，不用這份精簡範例覆蓋產品完整 config。

保存為 `webpack.config.mjs`：

```js
import { dirname, resolve } from 'node:path';
import { fileURLToPath } from 'node:url';

const root = dirname(fileURLToPath(import.meta.url));
const sharedPackages = [
  'react', 'react-dom', '@emotion/react', '@emotion/styled', '@tonic-ui/react',
];
const isShared = id => sharedPackages.some(
  name => id === name || id.startsWith(`${name}/`)
);

export default (env = {}) => {
  const strategy = env.runtime === 'cdn' ? 'cdn' : 'local';
  return {
    mode: 'production',
    context: root,
    target: ['web', 'es2022'],
    entry: { app: './src/app-entry.js' },
    experiments: { outputModule: true },
    output: {
      path: resolve(root, `dist/${strategy}`),
      filename: '[name].[contenthash].mjs',
      chunkFilename: '[name].[contenthash].mjs',
      publicPath: 'auto',
      module: true,
      library: { type: 'module' },
    },
    externalsType: 'module',
    externals: strategy === 'cdn'
      ? [({ request }, callback) => {
          if (request && isShared(request)) return callback(null, request, 'module');
          callback();
        }]
      : [],
  };
};
```

```bash
npx --no-install webpack --config webpack.config.mjs --json=dist/local/stats.json
npx --no-install webpack --config webpack.config.mjs --env runtime=cdn --json=dist/cdn/stats.json
```

第一個命令是 bundled local build；第二個才 externalize shared packages。從對應 stats 的 `entrypoints.app.assets` 取得 entry `.mjs` 與 CSS，保留全部 chunks／assets，再填入 descriptor。設定以 Webpack 官方 `externalsType.module`／`outputModule` 為依據；本次環境沒有獨立 Webpack CLI，未宣稱已執行 Webpack build。

shared 清單必須包含應用直接使用的其他 Tonic UI packages 與 subpaths；其餘直接 dependencies 依產品選定的策略處理。Local mode 不得繼承原有將 React／Emotion／Tonic UI externalize 的設定。

### 部署產物與 runtime descriptor

同一次 app 部署包含：

```text
app-build-001/
  index.html
  bootstrap.js
  runtime-manifest.json
  cdn/      # CDN-mode app 的完整 chunks／CSS／assets
  local/    # Local-mode app 的完整 chunks／CSS／assets
```

`runtime-manifest.json` 的必要欄位：

- `appBuildId`：此次 app build 的識別值。
- `local.entry`／`local.css`：同源 local build 的 entry 與啟動 CSS。
- `cdn`：沒有可用的對應版本時為 `null`；否則包含 `entry`、`css` 與配對版本的完整 `importMap`。
- Entry／CSS 路徑相對於 manifest URL；實際 hashed 檔名來自上面 bundler 的 manifest／stats，不手寫猜測。

以下是「尚無核准 CDN descriptor」的可用結構範例；entry 名稱要由實際 build manifest 產生：

```json
{
  "appBuildId": "app-build-001",
  "local": {
    "entry": "./local/assets/app-entry-D2ywaxdT.js",
    "css": []
  },
  "cdn": null
}
```

CDN descriptor 的 import map 可先用後面的公開 CDN PoC 理解格式，但 production 必須由該產品安裝的 exact versions 與實際使用的 subpaths 產生，不能直接將 PoC 的 React 18 map 配給另一份 React 19 local build。只有這次 app 的 CDN 版本配對通過驗證才填入 `cdn`；否則保留 `null`，不使用不同版本充當 fallback。

不同平台的 release assembly 沿用現有 CI。Vite／Webpack 都不會自動產生這個 runtime descriptor；assembly 步驟必須將正確的 entry、CSS、import map、兩份完整輸出與 bootstrap 一起發布。部署要保持原子性，避免 HTML 指向另一個 app build 的 manifest。

### HTML 與 Bootstrap

HTML 只啟動同源 classic bootstrap，**不要提前載入 app module、CDN modulepreload 或另一份 React**：

```html
<div id="root"></div>
<p id="startup-error" hidden>無法載入應用，請重新整理或聯絡支援。</p>
<script defer src="./bootstrap.js" data-manifest="./runtime-manifest.json"></script>
```

正式 CSP 如要求 nonce，將既有平台產生的 nonce 放到 bootstrap script；它會傳給動態插入的 import map。Map 使用 `textContent` 安裝，不載入外部 import-map script。

保存為 `bootstrap.js`；不要將它與帶有 shared package imports 的 app 一起打包。以下 8 秒是範例載入 budget，產品需依實際 module waterfall 與網路條件設定；不是重試機制。Native `import()` 無法取消，超時後必須重新載入才能終止舊 document 的載入與副作用。

```js
(() => {
  const script = document.currentScript;
  const manifestUrl = new URL(script.dataset.manifest, location.href);
  const nonce = script.nonce;
  const cdnLoadBudgetMs = 8000;

  function loadCss(files) {
    return Promise.all(files.map(file => new Promise((resolve, reject) => {
      const link = document.createElement('link');
      link.rel = 'stylesheet';
      link.href = new URL(file, manifestUrl).href;
      link.onload = resolve;
      link.onerror = () => reject(new Error(`Cannot load ${link.href}`));
      document.head.append(link);
    })));
  }

  async function loadEntry(assets) {
    await loadCss(assets.css);
    return import(new URL(assets.entry, manifestUrl).href);
  }

  function withBudget(promise) {
    let timer;
    const timeout = new Promise((resolve, reject) => {
      timer = setTimeout(() => reject(new Error('CDN load budget exceeded')), cdnLoadBudgetMs);
    });
    return Promise.race([promise, timeout]).finally(() => clearTimeout(timer));
  }

  async function run() {
    const response = await fetch(manifestUrl);
    if (!response.ok) throw new Error(`Cannot load runtime manifest: ${response.status}`);
    const runtime = await response.json();
    const forceLocal = new URL(location.href).searchParams.get('__runtime') === 'local';
    let entry;

    if (!forceLocal && runtime.cdn !== null) {
      const map = document.createElement('script');
      map.type = 'importmap';
      if (nonce) map.nonce = nonce;
      map.textContent = JSON.stringify(runtime.cdn.importMap);
      document.head.append(map);
      try {
        entry = await withBudget(loadEntry(runtime.cdn));
      } catch (error) {
        console.error('CDN module loading failed; selecting the paired local build', error);
        const fallbackUrl = new URL(location.href);
        fallbackUrl.searchParams.set('__runtime', 'local');
        location.replace(fallbackUrl);
        return;
      }
    } else {
      entry = await loadEntry(runtime.local);
    }

    // Mount only after the selected module graph loads. App errors do not trigger fallback.
    await entry.mount(document.getElementById('root'));
  }

  run().catch(error => {
    console.error(error);
    document.getElementById('startup-error').hidden = false;
  });
})();
```

這個 fallback catch 只包住 app entry／依賴圖／啟動 CSS 的載入，`mount` 不在裡面。Mount errors 不會被誤當成 CDN 版本不存在。Local 失敗只顯示啟動錯誤，不再次選擇 CDN；`__runtime=local` 也會讓重新整理保持 local，除非開啟不帶該參數的 URL。

### 本次雙 build smoke

以同一份實際 Tonic UI app source，使用現有 Vite 6.4.3 產生 CDN 與完整 local bundle；真實瀏覽器載入並點擊 Button。Smoke 的直接依賴為 Tonic UI `3.0.0-alpha.1`、React／React DOM `19.2.7`、Emotion React `11.14.0`、Emotion Styled `11.14.1`；不與後面的 React 18 PoC 混成同一張 map。

| 情境 | 觀察結果 |
|---|---|
| 配對的 CDN entry／模組圖可用 | 使用 CDN，點擊由 0 變 1，不重載 |
| 沒有 CDN descriptor | 直接使用 local，點擊由 0 變 1，不請求 CDN modules |
| 阻擋 CDN，停用 browser cache | 重載為 local，點擊由 0 變 1；新 document 沒有 CDN modules |
| 只阻擋 focus-lock 遞迴依賴 | 整份 app fallback 到 local，不混載依賴 |
| Local entry 不存在 | 顯示啟動錯誤，不循環切換 |
| App mount 主動拋錯 | 顯示 app 啟動錯誤，不自動改用 local |

這驗證的是啟動期選擇與 fallback，不等於完整產品、SSR、所有 lazy routes 或 production 全遞迴版本配對已驗收。已快取的 CDN modules 在網路中斷時仍可能成功載入；此時繼續使用可用 CDN runtime 是正確行為，不需強制 fallback。

以下是獨立的公開 CDN PoC，用來確認直接 import 的格式；它不是預設 app build，也沒有 local fallback。一般產品使用上面的雙 build 與 bootstrap。

## Tonic UI：可操作的公開 esm.sh 範例

### 直接使用已發布套件

本範例使用：Tonic UI `3.0.0-alpha.1`、React／React DOM `18.3.1`、Emotion `11.14.0`。這是固定的 PoC 組合，不代表 alpha 版本已通過產品上線驗收。

將以下內容保存為獨立 PoC 目錄的 `index.html`。不需要 npm install、不使用 JSX，也不會把應用原始碼傳到遠端轉譯服務。

```html
<!doctype html>
<html lang="zh-Hant">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Tonic UI ESM CDN PoC</title>
  <script type="importmap">
  {
    "imports": {
      "react": "https://esm.sh/react@18.3.1?target=es2022",
      "react/jsx-runtime": "https://esm.sh/react@18.3.1/jsx-runtime?target=es2022",
      "react-dom": "https://esm.sh/react-dom@18.3.1?external=react&target=es2022",
      "react-dom/client": "https://esm.sh/react-dom@18.3.1/client?external=react&target=es2022",
      "@emotion/react": "https://esm.sh/@emotion/react@11.14.0?external=react&target=es2022",
      "@emotion/react/jsx-runtime": "https://esm.sh/@emotion/react@11.14.0/jsx-runtime?external=react&target=es2022",
      "@emotion/styled": "https://esm.sh/@emotion/styled@11.14.0?external=react,@emotion/react&target=es2022",
      "@emotion/styled/base": "https://esm.sh/@emotion/styled@11.14.0/base?external=react,@emotion/react&target=es2022",
      "react-focus-lock/dist/cjs": "https://esm.sh/react-focus-lock@2.13.7?external=react&target=es2022",
      "@tonic-ui/react": "https://esm.sh/@tonic-ui/react@3.0.0-alpha.1?external=react,react-dom,@emotion/react,@emotion/styled,react-focus-lock&target=es2022"
    }
  }
  </script>
</head>
<body>
  <div id="root"></div>
  <script type="module">
    import React, { useState } from 'react';
    import { createRoot } from 'react-dom/client';
    import { Button, TonicProvider } from '@tonic-ui/react';

    function Demo() {
      const [count, setCount] = useState(0);
      return React.createElement(
        TonicProvider,
        null,
        React.createElement(
          Button,
          { onClick: () => setCount(value => value + 1) },
          `Clicked ${count} times`
        )
      );
    }

    createRoot(document.getElementById('root')).render(
      React.createElement(Demo)
    );
  </script>
</body>
</html>
```

在保存 HTML 的目錄啟動靜態 server；Python 需已安裝：

```bash
python3 -m http.server 4173 --bind 127.0.0.1
```

開啟 `http://127.0.0.1:4173/`。驗收：按鈕初始顯示 `Clicked 0 times`；每次點擊加一；Console 無 module resolution 或 invalid hook call 錯誤；Emotion style 已注入。

### 已驗證的相容性設定

這個版本的 Tonic UI 會要求 `react-focus-lock/dist/cjs`。本次瀏覽器 smoke 中，該 CJS 路徑的轉換產物在 Babel helper interop 發生 `TypeError: x is not a function`。範例將 `react-focus-lock` 保留 external，並由 import map 將其 CJS specifier 解析到同套件固定版本 `2.13.7` 的 ESM root。

這是明確的 entry routing，不是忽略例外，也不是移除 focus-lock。Production lock／graph 必須記錄這個 mapping，並驗證 modal／focus restoration 等實際功能後才能發布；Button smoke 不代表所有 focus-lock 行為已通過。

同樣必須映射 `@emotion/styled/base`；只映射 `@emotion/styled` 不會自動解析這個 subpath。

### 本次 smoke 證據

- 在真實 Chromium 載入本頁所附 HTML，使用公開 esm.sh。
- 按鈕由 `Clicked 0 times` 點擊後變成 `Clicked 1 times`。
- 觀察到一個 Emotion style element；修正後該次頁面沒有 browser error。
- 這是載入／hook／click smoke，尚未完成 theme 切換、modal、charts 或 production release gates。

HTTP 建置探測可另外執行：

```bash
curl --fail --show-error --silent --max-time 120 -i \
  'https://esm.sh/@tonic-ui/react@3.0.0-alpha.1?target=es2022&external=react,react-dom,@emotion/react,@emotion/styled'
```

HTTP 200 不是 UI 驗收。還需追蹤 wrapper 的 imports 與實際 module graph，並觀察元件互動。

### 需要修改 Tonic UI 時的套件建置

直接使用已發布版本時可跳過此節。需要修改套件時，在 Tonic UI repository 根目錄執行：

```bash
yarn install --immutable
yarn build-public
yarn lint
yarn test
```

環境需已有 repository 指定的 Yarn 4.17.1 與相容 Node。`build-public` 使用現有 Lerna 流程建置非 private workspaces；`lint`／`test` 依現有 root scripts 執行。

現有 React package 產出 `dist/esm`、`dist/cjs` 與 types，Rollup 將 bare imports 保留為 external。新增 exports 時，必須保留既有可用入口，並驗證 internal subpaths；不要為了 CDN 而任意公開整個 source tree。

**本地 build 不會自動讓公開 esm.sh 取得修改。** 修改後的版本必須經既有、獲授權的 package release 流程發布，或在內部 registry 驗證。本文不執行 npm publish、commit、push 或 deploy。


## Tonic UI 參考

- [Tonic UI CDN-first 架構](ESM-CDN-Architecture)
- [Tonic UI](https://github.com/trendmicro-frontend/tonic-ui)
- [esm.sh import maps](https://github.com/esm-dev/esm.sh#using-import-maps)
- [Vite build manifest／backend integration](https://vite.dev/guide/backend-integration)
- [Webpack module externals](https://webpack.js.org/configuration/externals/#externalstypemodule)
- [Webpack output module](https://webpack.js.org/configuration/output/#outputmodule)
