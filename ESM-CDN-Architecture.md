# ESM CDN：共用架構與完整 Release Plan

日期：2026-10-08  
狀態：設計與執行計畫。Tonic UI 與 Tonic One 各自部署；本文件只集中共用規則，不要求兩者使用同一個 server。

> 文件入口：[共用架構與 release plan](https://github.com/trendmicro-frontend/tonic-ui/wiki/ESM-CDN-Architecture) · [Tonic UI 公開 CDN 部署](https://github.com/trendmicro-frontend/tonic-ui/wiki/Tonic-UI-Public-ESM-Deployment) · [Tonic One 自架部署](https://github.com/trendmicro-frontend/tonic-ui/wiki/Tonic-One-Self-Hosted-ESM-Deployment)

## 結論與範圍

採用兩條路徑，共用同一套 runtime 依賴治理原則：

| 對象 | 建議路徑 | 原因 |
|---|---|---|
| Tonic UI | 直接使用公開 `https://esm.sh` | 已有公開 npm packages，可先驗證瀏覽器載入與依賴共用，不需先維運 server |
| Tonic One | 公司內部 JFrog 作套件來源，建議使用 self-hosted esm.sh | 將內部套件讀取、ESM 建置及瀏覽器配送分離，控制來源、產物與授權邊界 |

Tonic UI repository 為 `trendmicro-frontend/tonic-ui`；實際 npm 套件為 `@tonic-ui/react`、`@tonic-ui/react-icons` 等，不是 `@trendmicro-frontend/tonic-ui`。

本計畫涵蓋：套件建置、ESM 轉換、CDN 配送、import map、應用整合、驗收、發布與回退。不涵蓋將所有 CLI、MCP 或其他 Node-only packages 改為 browser packages。

Tonic One 的既有 JFrog consumer routing、publish targets 與 OIDC 設定集中於其部署文件。兩份部署文件各自定義 setup、上線與回退方式；本頁只定義共用 runtime release contract。

### 成功條件

- Tonic UI 能透過公開 esm.sh 在瀏覽器顯示元件，且 hooks、theme、互動正常。
- 同一 document 的共用 React、React DOM、Emotion 與 provider/context 模組具有一致 module identity。
- Production 使用固定 runtime release；完整可達依賴圖沒有浮動版本解析。
- Tonic One 若採自架，套件與產物都在要求的信任邊界內。
- 新 release 可在不移除舊產物的情況下切換與回退。
- 建置失敗、未授權、缺少 import mapping 等情況會阻止發布，而不是使用假資料或回退至公開 CDN。

## 共用 release 流程

```mermaid
flowchart LR
    Roots["選定根套件與 exact versions"]
    Lock["依賴解析／Peer 檢查<br/>Runtime Lock"]
    Build["選定配送來源<br/>取得實際 ESM 產物"]
    Graph["完整 Module Graph<br/>Import Map／Hashes"]
    Verify["預熱／瀏覽器／負向驗證"]
    Release["不可變 Runtime Release"]
    App["各應用固定選用版本"]

    Roots --> Lock --> Build --> Graph --> Verify --> Release --> App
```

兩個配送方案的拓撲與操作命令各在其部署文件；共用的是依賴 contract、graph audit 與 release gates。

## 「共用」的邊界

| 目標 | 能否達成 | 必要條件 |
|---|---|---|
| CDN edge 快取共用 | 可以 | 相同 URL、版本、建置參數與正確 cache key |
| 跨網站瀏覽器 HTTP cache 共用 | 不保證 | 瀏覽器會依網站等資訊分割 cache |
| 同一 document 的 runtime 共用 | 可以 | 相同 module identity，且沒有被另一個 bundle 再包入 |
| 不同 iframe／JavaScript realm 的實例共用 | 不直接共用 | 各 realm 有自己的模組實例；可共享配送，不代表共享 React context |

CDN 共用不等於 React singleton，也不等於跨網站零下載。Chrome 的 HTTP cache partitioning 說明見[官方文件](https://developer.chrome.com/blog/http-cache-partitioning)。

## 依賴與版本策略

### PoC 與 production 分開處理

| 階段 | 策略 | 邊界 |
|---|---|---|
| Tonic UI PoC | 指定 `external=react,react-dom,@emotion/react,@emotion/styled`，手動固定 shared peers | 可快速驗證；其餘遞迴依賴仍由 esm.sh 解析，不是完整 lock |
| Production | external-all 加完整、產生式 import map | runtime release 管理全部可達依賴與 subpaths；第三方多版本使用 scopes |

不要把下面的 PoC HTML 直接當成 production release。

### Production external-all

範例入口：

```text
https://esm.sh/*@tonic-ui/react@3.0.0-alpha.1?target=es2022
```

`*` 使套件依賴保留 bare imports。每個相依套件也必須採用受控建置策略；只將最上層入口設為 external-all，不能保證整張圖沒有浮動解析。

import map 必須涵蓋實際發生的 imports，例如：

- `react`、`react/jsx-runtime`、`react-dom`、`react-dom/client`。
- `@emotion/react`、`@emotion/react/jsx-runtime`、`@emotion/styled`。
- Tonic UI runtime packages 與其可用 subpaths。
- `@tonic-ui/react-base/internal`、`@tonic-ui/utils/internal`。
- `react-focus-lock/dist/cjs` 等第三方 subpaths。

development 使用獨立 map，包含需要的 `jsx-dev-runtime` 等項目；不得混入 production 模組圖。

**固定入口版本不等於固定完整依賴圖。** 實際檢查 `@tonic-ui/react@3.0.0-alpha.1` 的一般輸出，仍包含 `@tonic-ui/react-base@^3.0.0-alpha.1`、`react-transition-group@4.x` 等範圍。

### Module identity invariant

同一 document 的共用 React、React DOM、Emotion 與 Tonic provider/context 必須解析到同一組模組。版本號相同，但 URL、external 參數或建置模式不同，仍可能產生不同實例。

- 同頁面若同時使用公開 CDN 與 self-hosted CDN，不要從兩個 origin 各載一份共用 runtime。
- 若 Tonic One 依賴 Tonic UI，可讓兩者在同一份 map 中解析到選定的 Tonic UI 版本。
- Context-bearing packages 不應以 scopes 切成多個不相容實例；需要不同 React major 時，改用獨立 realm 隔離。
- 不使用 `standalone` 大包作為 singleton 管理方式。

## Production runtime release 的建置計畫

以下是需要實作的 release pipeline contract，不宣稱 repository 已有完整 graph generator。現有 esm.sh CLI 文件標示仍在開發；不可未驗證就把 `add`／`tidy` 當成 production lock generator。

### 發布產物

每個 release 至少保存：

| 產物 | 必要內容 |
|---|---|
| `runtime-lock.json` | exact package versions、registry tarball integrity、dependency／peer edges、subpaths、target、build mode、builder provenance |
| `importmap.json` | 完整 imports、必要的 scopes；每個值指向受控 exact-version module URL |
| `graph.json` | 可達 modules、最終 URL、content hash、static／literal dynamic import edges、需配送的資產 |
| `verification.json` | 瀏覽器、build、負向驗證結果；release gate 是否通過 |

所有檔案以不可變 release ID 保存，例如 `runtime-2026-10-08-001`。此 ID 是應用發布系統的命名方式，不是 esm.sh 內建 API。

### Pipeline 步驟與演算法

1. **選定根套件。** 包含應用真正使用的 Tonic entry、React、Emotion 與直接使用的 icons／hooks／其他元件套件；指定 exact versions。
2. **解析 package graph。** 在獨立 release workspace 使用 lockfile 解析 registry metadata、dependencies、peerDependencies、optional/browser 條件與 subpaths；不可直接將 workspace source graph 當成發布後 npm graph。
3. **解決版本衝突。** React／Emotion／context-bearing packages 使用相容的一組實例。純第三方套件允許多版本時，以 importing package 的 CDN path 作為 scopes；不相容 shared peers 直接 fail。
4. **產生 module URLs。** 固定 origin、target、production/dev 與 external-all 模式；明確列出已使用的 subpaths，避免手寫 trailing-slash prefix 遺失 query semantics。
5. **取得並解析轉換結果。** 從 entry wrapper 遍歷 final module、static imports、`export ... from`、literal dynamic imports。使用 ESM parser，不用 regex 當正式 import parser。
6. **用瀏覽器 import-map 規則驗證每條 edge。** bare specifier 必須由 imports／scopes 解出。映射不能指向錯版本。發現 range URL、非核准 host 或第二份 shared module 時 fail。
7. **處理無法靜態閉合的依賴。** 非 literal dynamic imports、workers、WASM、CSS 與資產需明確列入 inventory 並執行相對應的 scenario；未完成驗證，不得宣稱 graph 已完整預熱。
8. **預熱所有可達 URLs。** GET 實際產物，不只 HEAD 或 entry wrapper；檢查 status、MIME、ESM 解析與錯誤模組。HTTP 200 仍可能是包含錯誤的 JS，不能單靠 status 判定成功。
9. **計算 hash 並保存證據。** 保存 final URL 與 bytes hash；對已有 immutable URL 不允許默默替換 bytes。Browser integrity 支援需另驗證，不能假設一個頂層 SRI 自動保護整張 graph。
10. **執行[共用 release gates](https://github.com/trendmicro-frontend/tonic-ui/wiki/ESM-CDN-Architecture)驗收。** 全部 release gates 通過後才交給既有應用發布系統，更新各產品選用的 release ID。

第一版 generator 的範圍應限於選定產品的實際 runtime graph；不是建立任意 npm package 的通用 dependency platform。未涵蓋的 root entry 應拒絕，不應用假成功掩蓋。

## 應用與 micro-frontend 整合

### 應用建置

一般應用仍在本地編譯 TS／JSX；CDN 處理的是共用 package，不是應用原始碼。npm dev/type dependencies 可留在工作區，但版本必須與 runtime release 對齊。

Bundler 必須將所有選定的 shared packages 與 subpaths 設為 external。以 Rollup／Vite production build 為例，external predicate 的邏輯應為：

```js
const sharedPackages = [
  'react',
  'react-dom',
  '@emotion/react',
  '@emotion/styled',
  '@tonic-ui/react',
];

const isSharedExternal = id => sharedPackages.some(
  name => id === name || id.startsWith(`${name}/`)
);
```

把這個 predicate 整合進既有 `rollupOptions.external`，不要覆蓋原有 external 規則。若應用直接使用其他 Tonic packages，將其加入 release contract 與 external 清單。

Production external 設定不代表 Vite dev dependency optimizer 或 HMR 自動相容。開發環境可先使用本地 dependencies；但 staging 必須以 production build 執行完整 CDN 驗收。

### Import map 載入

- 在第一個 application module 與相關 modulepreload 之前插入完整 import map。
- Native import map 使用 inline JSON；不能假設 `<script type="importmap" src="...">` 可直接載入外部 map。
- 建議由應用 build 或 server template 讀取選定的 `importmap.json`，安全序列化到 HTML；採用平台標準 HTML escaping，不直接拼接不可信 JSON。
- 一個 document 由 shell 管理統一 map；remote 不各自替換 shared React URL。
- Map 發布不會熱替換已載入的 ESM；release 切換與回退要更新 HTML 並重新載入。

### CSS 與 SSR

Emotion 的 CSS 主要在 runtime 注入；若應用使用 CacheProvider，provider/cache ownership 必須明確。SSR 需對齊 server package versions、Emotion cache key、theme 與 browser release，並驗證 hydration。fonts、global CSS、images 與其他 assets 不會因 JS 可 import 就自動驗收完成。

## 完整執行 plan 與 release gates

| 階段 | 工作與交付物 | 驗收／退出條件 |
|---|---|---|
| P0：定義邊界 | 盤點 roots、shared peers、Tonic One registry、授權、資產與 SSR | [Tonic One 前置條件](https://github.com/trendmicro-frontend/tonic-ui/wiki/Tonic-One-Self-Hosted-ESM-Deployment)的資訊已取得；非 browser package 不混入方案 |
| P1：Tonic UI public PoC | 使用[Tonic UI 公開 CDN 設定文件](https://github.com/trendmicro-frontend/tonic-ui/wiki/Tonic-UI-Public-ESM-Deployment) HTML；記錄 module graph 與 UI 結果 | Button click、provider、Emotion 正常；無 unresolved imports／hook errors |
| P2：應用整合 | 改用 production external build；測試 shell 與兩個 remotes | 共用 module identity；remote 升降載與 theme 切換正常 |
| P3：鎖定與發布工具 | 實作[共用 runtime release 建置計畫](https://github.com/trendmicro-frontend/tonic-ui/wiki/ESM-CDN-Architecture) generator、完整 map、graph audit 與預熱 | 無浮動解析、缺 mapping、非核准 host 或 peer conflict；負向 gates 可確實阻止發布 |
| P4：Tonic One self-hosted | 固定 image、persistent storage、registry routing、gateway policy | 真正套件可建置；所有資產可達；不能繞過授權 |
| P5：Production readiness | 負载、容量、告警、備份、CSP、SSR（如有）與回退演練 | 熱快取不觸發建置；重啟可重用產物；回退可恢復舊版本 |
| P6：產品導入 | 產品固定選用已驗證 release，逐一 rollout | 選定頁面與跨產品配送觀察通過；舊 release 保留 |

P1 不依賴 Tonic One registry，可先執行。P4 依賴 P0 的 Tonic One 資訊與已有的自架基礎設施驗證；正式發布必須完成 P3、P5。

### 必要的功能驗證

- Button／input 互動與 hooks 更新，不只檢查元素存在。
- Theme／color mode 切換、provider 值，以及 Emotion styles。
- Modal／portal、keyboard focus、focus lock 與退出後的 focus restoration。
- 選定應用需要的 icons、transitions、assets 與 dynamic imports。
- 同頁面 shell 和兩個 remotes 的 shared runtime；若 iframe 隔離，明確記錄並非實例共用。
- SSR hydration 與 console mismatch（如使用 SSR）。

### 必要的負向驗證

- 移除一條實際使用的 mapping：release gate 必須失敗。
- 指定不存在版本或無法取得的 tarball：不得發布新的 map。
- 引入 range URL、未核准 host 或不相容 shared peer：graph audit 必須失敗。
- 未授權請求直接 module、types、asset、source map：不得取得受保護內容。
- 授權請求先填入 cache，再送未授權請求：不能命中並洩漏內容。
- 使用 origin hostname 或 IP 繞過 gateway：不能取得私有產物。
- 上游 registry 暫時無法使用：已預熱 release 仍可服務；未建置的新 package 不假成功。

### 營運與證據

監測 origin build queue／duration／failures、CPU／RAM／disk、CDN hit ratio／latency／errors、registry fetch failures，以及應用載入與渲染錯誤。先量測 baseline 再制定 latency、容量與告警門檻，不在缺少資料時宣稱 SLA。

保存 browser/network 證據、build logs 與 artifact hashes；不要在 logs 或 report 中保存 secrets。

## 發布、升級與回退

1. 在 staging 產生新 release；不要修改 production 已使用的 map 或 module bytes。
2. 完成全部 gates，保留 source、builder provenance、設定與驗證結果。
3. 經既有核准程序發布 map 與產物；各應用選用新的 release ID。
4. 觀察產品行為與載入錯誤，失敗則切回舊 release 並重新載入頁面。
5. 保留舊 map、modules、資產與 app build；不要用 purge 當正常升級流程。

esm.sh builder 升級也走 staging。若新 builder 對同 URL 產生不同 bytes，不能覆寫舊產物；使用新的配送 origin／build generation 並重建、驗證 map。generation 的路由是部署層設計，不是 esm.sh 內建的 release namespace。

備份不只 storage：還需保存 import maps、lock、graph、image provenance、非秘密設定與必要 registry mirror。Secret 恢復使用既有 secret manager 流程。

## 目前已知證據與尚未執行項目

### 已確認

- 本地 `packages/react/package.json` 為 `@tonic-ui/react@3.0.0-alpha.1`，有 ESM／CJS／types，並宣告 React／Emotion peers。
- npm registry 存在該固定版本。
- 公開 esm.sh 的 selective-external 與 external-all 入口均回傳 HTTP 200。
- 取得的實際 module 保留 `Button` 與 `TonicProvider` exports。
- external-all 的實際輸出保留 bare imports，包含 Emotion JSX runtime 與 Tonic internal subpaths。
- Docker／server 路徑、設定欄位、root package scripts、Go 版本與現有 CLI 限制已依本 checkout 查核。
- Tonic One 的發布／consumer 現況依使用者提供文件整理，詳見其部署文件；未連線公司內部 server。
- 公開 CDN HTML 已在真實瀏覽器執行：Button 點擊由 0 變 1，觀察到 Emotion style element；該次修正後頁面無 browser error。已記錄必要的 styled subpath 與 focus-lock ESM routing，詳見 Tonic UI 文件。

### 不代表已完成

- Tonic One 已知從公司 JFrog 發布；實際 package metadata、reader 權限、endpoint 可達性、browser 相容性與配送授權仍未驗證。
- 本文不代表已執行 Docker build、self-hosted deploy、完整 graph generator、production bundler cutover、負載或私有內容授權驗收。
- Public esm.sh HTTP／module 檢查不能替代完整瀏覽器功能與 release gates。
- 所有操作命令是供執行計畫使用；涉及安裝、套件發布、外部設定或部署時，需依既有授權程序執行。

## 參考資料

- [esm.sh 使用方式與 import maps](https://github.com/esm-dev/esm.sh#using-import-maps)
- [本 checkout 的 esm.sh README](https://github.com/esm-dev/esm.sh/blob/main/README.md)
- [Self-hosting 與 CDN cache 指引](https://github.com/esm-dev/esm.sh/blob/main/HOSTING.md)
- [完整 server configuration 範例](https://github.com/esm-dev/esm.sh/blob/main/config.example.jsonc)
- [Dockerfile](https://github.com/esm-dev/esm.sh/blob/main/Dockerfile)
- [Go module 版本要求](https://github.com/esm-dev/esm.sh/blob/main/go.mod)
- [esm.sh CLI 狀態與使用方式](https://github.com/esm-dev/esm.sh/blob/main/cli/README.md)
- [Tonic UI repository](https://github.com/trendmicro-frontend/tonic-ui)
- [Tonic UI package metadata](https://registry.npmjs.org/@tonic-ui%2freact/3.0.0-alpha.1)
- [Native import map 規則](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script/type/importmap)
- [Chrome HTTP cache partitioning](https://developer.chrome.com/blog/http-cache-partitioning)
- [JFrog npm repositories、local／remote／virtual 與 endpoint 格式](https://docs.jfrog.com/artifactory/docs/npm-repositories)
