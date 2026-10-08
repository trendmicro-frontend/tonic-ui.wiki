# Tonic UI：公開 esm.sh 設定、建置與部署

日期：2026-10-08  
本方案使用公開 npm／esm.sh，不部署自架 server、不需要 JFrog credential。

> 文件入口：[共用架構與 release plan](https://github.com/trendmicro-frontend/tonic-ui/wiki/ESM-CDN-Architecture) · [Tonic UI 公開 CDN 部署](https://github.com/trendmicro-frontend/tonic-ui/wiki/Tonic-UI-Public-ESM-Deployment) · [Tonic One 自架部署](https://github.com/trendmicro-frontend/tonic-ui/wiki/Tonic-One-Self-Hosted-ESM-Deployment)

### Tonic UI：公開 esm.sh

```mermaid
flowchart LR
    Registry["公開 npm Registry"]
    ESM["公開 esm.sh<br/>ESM 轉換與 CDN 配送"]
    Apps["產品／Micro-frontends"]
    CI["Runtime Release CI"]
    Map["版本化 Import Map<br/>由應用發布系統保管"]

    Registry --> ESM
    ESM --> Apps
    CI -->|"預熱與驗證模組圖"| ESM
    CI -->|"驗證通過後發布"| Map
    Map -->|"應用固定選用 release"| Apps
```

此路徑不需要自行建置 esm.sh。使用公開服務代表接受其可用性、建置版本與產物維運方式；如要求獨立於公開服務的 SLA 或長期 byte-level 可重現性，需改用自架或受控產物鏡像。

## Tonic UI 獨立部署 Plan

| 階段 | 執行方式 | 驗收／交付物 |
|---|---|---|
| UI-1：Public PoC | 使用本文 HTML 與 localhost static server | 實際 Button 點擊、styles 與 network 證據 |
| UI-2：Production runtime release | 按共用 plan 鎖定完整 graph；來源選公開 esm.sh | 完整 map／lock／hashes；不使用 PoC map 當 production lock |
| UI-3：應用 production build | 在應用既有建置流程 externalize shared packages，將選定 map 安全嵌入 HTML | 應用 bundle 沒有第二份 React／Emotion；staging 通過 |
| UI-4：產品上線 | 使用產品既有 static hosting／app server 發布 app build 與 map；不部署 esm.sh server | 記錄 app build ID＋runtime release ID，保留前一版並演練回退 |

公開 esm.sh 的 package 轉換不會自動發布應用程式。應用 build／deployment 命令按產品現有流程執行；本文沒有假設每個產品都用相同 hosting。套件需修改時，使用下面的 Tonic UI package build，再經既有獲授權流程發布 npm 版本。

### Public CDN 配送設定

- 所有共用 browser modules 都指向選定的公開 `https://esm.sh` URLs；同頁面不要再引入另一組 React。
- App HTML 的 CSP 允許需要的 ESM CDN 與 inline import map，採既有 nonce／hash policy；Emotion styles 使用核准的 nonce／style policy，不為了測試任意放寬整站 CSP。
- Map 由 app build／template 嵌入，沒有 credential，也不需 JFrog。
- 固定 target 與 build mode；不以 `latest` 作 production entry。可預連線 CDN，但以實際 waterfall 決定 preload，不一次下載全部 optional packages。
- Public origin 掛掉時，不自動切另一個 CDN hostname；不同 origin 會改變 identity。受控可用性要求高時，經重新驗證的另一份 release 切換，不以 runtime fallback 隱藏問題。

### Tonic UI 回退

回退產品 app build 與其 runtime release ID，重新載入 document；保留完整舊 map。公開 CDN 是否長期保留產物不是本產品可控制的保證；需獨立 SLA 時採另一份受控配送方案。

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
rtk python3 -m http.server 4173 --bind 127.0.0.1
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
rtk curl --fail --show-error --silent --max-time 120 -i \
  'https://esm.sh/@tonic-ui/react@3.0.0-alpha.1?target=es2022&external=react,react-dom,@emotion/react,@emotion/styled'
```

HTTP 200 不是 UI 驗收。還需追蹤 wrapper 的 imports 與實際 module graph，並觀察元件互動。

### 需要修改 Tonic UI 時的套件建置

直接使用已發布版本時可跳過此節。需要修改套件時，在 Tonic UI repository 根目錄執行：

```bash
rtk yarn install --immutable
rtk yarn build-public
rtk yarn lint
rtk yarn test
```

環境需已有 repository 指定的 Yarn 4.17.1 與相容 Node。`build-public` 使用現有 Lerna 流程建置非 private workspaces；`lint`／`test` 依現有 root scripts 執行。

現有 React package 產出 `dist/esm`、`dist/cjs` 與 types，Rollup 將 bare imports 保留為 external。新增 exports 時，必須保留既有可用入口，並驗證 internal subpaths；不要為了 CDN 而任意公開整個 source tree。

**本地 build 不會自動讓公開 esm.sh 取得修改。** 修改後的版本必須經既有、獲授權的 package release 流程發布，或在內部 registry 驗證。本文不執行 npm publish、commit、push 或 deploy。


## 共用契約與參考

完整 graph generator、bundler external、SSR、release gates 與版本回退規則見 [共用架構](https://github.com/trendmicro-frontend/tonic-ui/wiki/ESM-CDN-Architecture)。

- [Tonic UI](https://github.com/trendmicro-frontend/tonic-ui)
- [esm.sh import maps](https://github.com/esm-dev/esm.sh#using-import-maps)
