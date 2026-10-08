# Tonic One：JFrog／Self-hosted esm.sh 設定、建置與部署

> **公開版注意事項：** 本頁保留架構、雙寫遷移與 consumer routing 的完整設計；公司內部 hostname、repository keys 與 OIDC provider names 已改為 `example` 示意值，不能直接用於公司環境。實際值以內部安裝／發布文件為準。未公開內部連結、個人資料或 credential。

日期：2026-10-08  
本方案依既有 JFrog consumer endpoint 與 OIDC onboarding，自行維運受控 builder／origin／gateway。實際內部連線與部署尚未執行。

> 文件入口：[共用架構與 release plan](https://github.com/trendmicro-frontend/tonic-ui/wiki/ESM-CDN-Architecture) · [Tonic UI 公開 CDN 部署](https://github.com/trendmicro-frontend/tonic-ui/wiki/Tonic-UI-Public-ESM-Deployment) · [Tonic One 自架部署](https://github.com/trendmicro-frontend/tonic-ui/wiki/Tonic-One-Self-Hosted-ESM-Deployment)

### Tonic One：self-hosted esm.sh

```mermaid
flowchart LR
    Registry["公司內部 JFrog Artifactory<br/>既有 consumer npm endpoint"]
    ESM["Self-hosted esm.sh<br/>固定版本的 builder／origin"]
    Storage["持久化產物儲存<br/>FS 或 S3-compatible"]
    Gateway["TLS／授權 Gateway<br/>依需求設置內部 CDN"]
    Apps["授權的產品／Micro-frontends"]
    CI["Runtime Release CI"]
    Map["版本化 Import Map"]

    Registry --> ESM
    ESM --> Storage
    ESM --> Gateway
    Gateway --> Apps
    CI -->|"預建置、預熱、驗證"| ESM
    CI -->|"發布完整依賴圖"| Map
    Map --> Apps
```

先部署單一 origin 加持久化磁碟。流量由前方 CDN 吸收，並在發布前完成建置。不要因為支援 S3 storage，就假設多個 origin 已具有分散式建置鎖、排程與去重。

## Tonic One 獨立部署 Plan

| 階段 | 執行方式 | 驗收／交付物 |
|---|---|---|
| ONE-1：基礎設施 smoke | 依本文固定 image＋FS volume，以公開 Tonic UI 測試相同 self-hosted origin | 可取得 ESM 且 browser click 正常；僅基礎 smoke，不代表 One 已驗收 |
| ONE-2：Consumer 接入 | 既有 consumer OIDC／registry routing；root 為產品選用的 `@tonic-one` packages | metadata／tarballs／peer versions 可取得且 integrity 一致 |
| ONE-3：受控建置 | 短效 consumer CI identity 在建置窗內預建置完整 release graph | Map／lock／hashes／資產 inventory 與所有 gates 通過 |
| ONE-4：配送部署 | 部署自架 serving origin、persistent storage、HTTPS／授權 gateway；只配送核准 graph | 不對外開放任意 cold build；不能繞過授權；重啟及 credential 到期測試通過 |
| ONE-5：產品上線 | App externalize 並嵌入選定 map，以既有產品流程部署 | chart／grid 等選用 packages 的功能、資產與 SSR（如有）通過 |

### Developer 安裝與 CDN 的關係

既有開發者仍使用 JFrog 安裝流程；這與 browser CDN 配送並不互相取代。已完成核准的登入後，可依原文件安裝：

```bash
rtk npm install @tonic-one/react @emotion/react @emotion/styled
rtk npm install @tonic-one/react-charts
rtk npm install @tonic-one/react-data-grid
```

後兩個是 optional，產品需要時才執行。上面保留原安裝文件的浮動版本語法，不是 production lock 指令；production release 以 metadata 確認過的 exact versions 固定全部依賴。React／React DOM 等其他 peers 以實際 package metadata 確認。

不在報告流程執行 npm login、不修改使用者 credential，也不照抄會覆寫 `~/.npmrc` 的 echo 指令。開發者互動登入、個人 token 與 CI consumer OIDC 是不同用途。

### Tonic One 獨立上線與回退

- 專用 CDN origin、gateway policy、storage 與 builder provenance 與 Tonic UI public 方案分開維運。
- Production `cdnOrigin` 使用核准的 HTTPS hostname；下面 localhost 設定只供 staging。
- Builder 使用短效 reader；serving 路徑不得使用 producer token。Scoped read credential 注入 server-only JSON，不是注入 browser map。
- 發布新 image／gateway routing／runtime map 都經既有 deployment approval；本文 Docker run 不代表遠端部署。
- 回退 app build、map 及必要的 builder／origin generation，保留舊產物；registry migration 不等於 app release。
- Charts／grid 可能有第三方 packages、workers、CSS 或商用授權要求；以 metadata 與實際功能檢查，不先假設有或沒有。

## Tonic One：self-hosted 建置與啟動

### 導入前置條件

| 待確認資訊 | 對方案的影響 | 通過條件 |
|---|---|---|
| Exact versions 與 package metadata | 已知 `@tonic-one/react`、`react-charts`、`react-data-grid`，需鎖定實際版本 | 可取得固定版本的 metadata 與 tarball |
| ESM／CJS／browser exports | esm.sh 轉換與 browser 相容性 | 沒有瀏覽器不可實作的 Node-only 功能 |
| Shared peers 與 Tonic UI 相依版本 | singleton 與 provider identity | 與產品 runtime release 相容 |
| JFrog consumer reader 權限與網路邊界 | 從既有 `example-npm-tonic-one` endpoint 讀取、如何取得第三方 transitives | metadata、tarball 與全部依賴可由獲允許來源取得 |
| 授權、機密性與使用者存取模型 | public CDN、內部 CDN 或授權 gateway | 產物不會被未授權使用者取得 |
| SSR、CSS、fonts、images、workers、WASM | 額外資產配送與 hydration | 所需資產在允許 origin 可載入 |

安裝文件已確認 `@tonic-one/react` 為 core package，`@tonic-one/react-charts` 與 `@tonic-one/react-data-grid` 為 optional packages；Emotion 是明確要求的 peers。各套件是否適合瀏覽器、其他 React／asset／worker dependencies，仍以實際 metadata、exports 與產物驗證，不只根據安裝成功推定。

### 建置前提

- 已安裝 Docker；使用有足夠磁碟與 outbound registry access 的主機。
- 初期容量可參考 HOSTING：4 CPU、8 GB RAM、100 GB disk；實際依建置尖峰與套件圖量測。
- 以下命令在 esm.sh repository 根目錄執行，範例名稱只用於本地 staging。
- 目前 `go.mod` 要求 Go 1.26.0；repository Dockerfile 使用 Go 1.27 Alpine builder。不要將 HOSTING 中的 Go 1.25+ 敘述當成本 checkout 的實際最低版本。

### 建置固定映像

```bash
rtk docker build \
  --build-arg SERVER_VERSION=tonic-cdn-poc-001 \
  --tag tonic-esm:tonic-cdn-poc-001 \
  .
```

這使用 repository 的 Dockerfile 與 `server/esmd/main.go`。根目錄 `main.go` 是 CLI，不是 server。

Production 在核准的固定 source revision 建置，記錄 image digest。原 Dockerfile 含浮動 base image references；若要求可重現映像，必須在建置流程固定所有 base image digests，並記錄 builder、Deno 與設定版本。`SERVER_VERSION` label 本身不是供應鏈鎖定。

### 本地 staging 設定

建立 `config.tonic-poc.json`，內容如下。這是無秘密、只接公開 npm 的基礎設施設定，不是 Tonic One 的正式 registry 設定。

```json
{
  "port": 8080,
  "cdnOrigin": "http://127.0.0.1:8080",
  "corsAllowOrigins": ["http://127.0.0.1:4173"],
  "trustedProxies": [],
  "buildConcurrency": 2,
  "buildWaitTime": 120,
  "buildTimeout": 600,
  "compress": true,
  "minify": true,
  "sourceMap": false,
  "workDir": "/esm",
  "logDir": "/esm/log",
  "storage": {
    "type": "fs",
    "endpoint": "/esm/storage"
  },
  "npmRegistry": "https://registry.npmjs.org/",
  "purgeAPI": {
    "enable": false
  }
}
```

啟動命令會建立本地 Docker volume 與 container，不會部署到遠端。先確認這兩個名稱沒有既有工作負載：

```bash
rtk docker volume create tonic-esm-poc-data
rtk docker run --detach \
  --name tonic-esm-poc \
  --publish 127.0.0.1:8080:8080 \
  --mount type=volume,source=tonic-esm-poc-data,target=/esm \
  --mount "type=bind,source=$(rtk pwd)/config.tonic-poc.json,target=/etc/esmd/config.json,readonly" \
  tonic-esm:tonic-cdn-poc-001 \
  esmd --config=/etc/esmd/config.json
```

Dockerfile 以 UID 1000 的 `esm` 使用者執行；volume／storage 必須可寫。首次建立 named volume 時會使用 image 中 `/esm` 的內容；若改用 bind mount，需另行確認 ownership，不要把容器改成 root 來掩蓋權限問題。

探測與查 log：

```bash
rtk docker logs tonic-esm-poc
rtk curl --fail --show-error --silent --max-time 180 -i \
  'http://127.0.0.1:8080/@tonic-ui/react@3.0.0-alpha.1?target=es2022&external=react,react-dom,@emotion/react,@emotion/styled'
```

將[Tonic UI 公開 CDN 設定文件](https://github.com/trendmicro-frontend/tonic-ui/wiki/Tonic-UI-Public-ESM-Deployment) HTML 中所有 `https://esm.sh` 改為 `http://127.0.0.1:8080`，仍從 port 4173 載入頁面；用同一測試驗證自架配送。不要只替換最上層 Tonic URL，卻留下第二份不同 origin 的 React／Emotion。

`make run/server` 會刪除 `.esmd/log` 與 `.esmd/storage`，不適合作為保留產物的 staging／production 啟動方式。

### 既有 Tonic One 發布流程與 JFrog 接入

#### 使用者提供的現況

以下資訊來自使用者提供的發布 workflow 與安裝文件，不代表已連線確認公司內部 server：

| 項目 | 已知設定／行為 |
|---|---|
| JFrog server | `https://jfrog.example.com/` |
| 舊發布目標 | `example-npm-tonic-one-local`；deprecated、逐步停用 |
| Go-forward 發布目標 | `example-npm-tonic-one-archive-local` |
| 過渡期預設 | 兩個 publish inputs 都是 `true`，以 matrix 平行發布 |
| Scope／套件 | `@tonic-one`；core：`@tonic-one/react`，optional：`@tonic-one/react-charts`、`@tonic-one/react-data-grid` |
| Producer CI 身分 | `jfrog/setup-jfrog-cli@v4` 搭配 `example-lib-producer` |
| Consumer CI 身分 | 同一 CLI action 搭配 `example-lib-consumer`；依提供的文件，OIDC token 有效 1 小時 |
| Consumer endpoint | `https://jfrog.example.com/artifactory/api/npm/example-npm-tonic-one/` |
| 建置環境 | Node 24；先執行 `yarn up`、`yarn install`，再執行 `yarn publish-packages` |
| Dry run | 使用 `NPM_CONFIG_DRY_RUN`；依提供的 workflow 說明，build／pack 可執行，但不 upload |
| Matrix 失敗 | `fail-fast: false`；一個 repository 失敗不會自動取消另一個 |

**CDN 是既有發布流程的 consumer。** 不改變目前雙寫 defaults，也不以 CDN pipeline 再次發布 npm packages。

#### 讀取來源與設定

**Consumer 與 publish targets 分開。** 保留安裝文件中的既有 consumer endpoint；不要因為 archive-local 是 go-forward publish target，就把所有 consumers 改為直接讀該 local repository。

```text
https://jfrog.example.com/artifactory/api/npm/example-npm-tonic-one/
```

此 endpoint 已由使用者文件確認，是否為 virtual repository、包含哪些 upstream repositories、resolution precedence 與 archive-local 的可見性，仍需由 JFrog 管理設定或實際 metadata 查核。workflow 的 `/auth/tonic-one` 是產生 client auth 設定的路徑，不是 registry base URL。

在 server 設定中合併以下非秘密 routing。Production 必須由部署層注入 scoped reader credential：

```json
{
  "npmRegistry": "https://registry.npmjs.org/",
  "npmScopedRegistries": {
    "@tonic-one": {
      "registry": "https://jfrog.example.com/artifactory/api/npm/example-npm-tonic-one/"
    }
  }
}
```

- 此組合讓 Tonic One scope 經 JFrog，公開第三方 packages 經公開 npm；是否允許 outbound 公開 npm，需依公司 policy 決定。
- 如全部來源必須經 JFrog，先確認既有 consumer endpoint 是否能取得所有第三方依賴；只有在驗證通過時才將 global `npmRegistry` 指向它。若不能，使用獲核准的其他 virtual endpoint；本文不建立新的 JFrog repository。
- `npmScopedRegistries` 不能用兩個相同 scope entries 表示雙 repository。若 consumer endpoint 聚合新舊來源，必須確認 resolution precedence，並檢查同版本 tarball integrity，避免雙寫／遷移改變內容。
- 驗證 metadata 的 `dist.tarball` endpoint、TLS trust、DNS 與 reader 權限；不要使用跳過 TLS 驗證的設定。
- 已知套件名可用於 generator roots；exact versions 必須從發布產物或 metadata 取得。charts／data-grid 僅在產品使用時納入，不預設全部載入。

#### Producer／consumer OIDC 與短效 credential

既有 producer 使用 `example-lib-producer`；新的 CDN 建置工作使用已有 consumer onboarding 路徑與 `example-lib-consumer`，不複製 producer 權限。依提供文件，consumer OIDC token 有效 1 小時：

1. CI 設定 `contents: read`、`id-token: write` 與適用的核准 runner；完成既有 TCP consumer onboarding／trust 後，使用 `jfrog/setup-jfrog-cli@v4` 取得短效 read credential。
2. 只在建置 job 期間，將 action outputs 注入受保護的 server-only JSON 的 scoped `token`，或經確認適用的 `user`／`password`；不要輸出 credential，不使用使用者個人 identity token 作服務設定。
3. `NPM_TOKEN` 是 global registry 設定，不能假設它自動替 `npmScopedRegistries` 填入 token。CI 的 `~/.npmrc` 也不會自動成為 server 的 scoped auth。
4. 1 小時 token 不能直接當成永久服務 credential。建議採 **CI-controlled builder**：新 release 由短效 consumer identity 預建置，production gateway 只允許已核准 graph 的產物路徑；不向使用者開放任意 package 的 cold build。
5. 在 token 到期前完成 job；有效時間不足或建置失敗時阻止發布。若改採長駐可建置 origin，必須另外實作核准的 workload identity、token 更新與設定 reload／受控重啟流程，不能宣稱已有內建 refresh。
6. 沒有 registry credential 的 serving instance，只能在已預熱產物完整且 request routing 禁止新建置時使用；需測試重啟、storage restore 與 cache miss。遺失產物應報錯，由授權 CI 重建，不回退至公開 CDN。
7. Metadata、tarballs、npm store 與 build workspace 也含內部套件；限制 CI artifact／volume 可見性、保留期限與工作負載權限。

Developer 仍可沿用文件中的 npm web login 或 token auth；它與 esm.sh service 設定是不同層。不要覆寫既有 `~/.npmrc` 來完成報告驗證；Yarn 的 registry/token 配置需按該 repository 的實際 Yarn 版本處理，不假設所有版本都讀取 `.npmrc`。

#### Package publish 與 CDN release 串接

在既有 publish workflow **結束後**執行 runtime consumer pipeline，保留既有 npm publish 行為：

1. `dry_run=true`：只保留建置／pack 驗證結果，不發布 CDN release 或產品 map。Lerna success 訊息不能作為 registry upload 證據。
2. `dry_run=false`：取得本次真正發布的 package name、exact version、tarball integrity 與選定 target 的結果。
3. 過渡期若選了兩個 targets，先完成兩個 target 的結果判定；partial failure 不自動推進產品 release，交由既有發布政策處理。
4. 從 go-forward publish target 與既有 consumer endpoint 驗證 metadata／tarball：consumer 必須看得到本次 exact version，且 integrity 與發布產物一致；若選了兩個 targets，確認相同版本的 integrity 相同。
5. Consumer 看不到版本、內容不一致或 dual-write partial failure 時，不更新 production map，也不繞過 consumer routing 直接使用另一個 repository。僅發布到 deprecated local 的執行不自動成為新的 CDN release。
6. 通過可取得性與 integrity 檢查後，執行[共用 runtime release 建置計畫](https://github.com/trendmicro-frontend/tonic-ui/wiki/ESM-CDN-Architecture) graph lock、ESM 預建置、預熱及瀏覽器驗證。
7. 全部 gates 通過，才經應用發布系統選用新 runtime release；registry package 成功發布不等於 CDN release 完成。

舊 repository 停用按照既有 transition plan：先停止新版本寫入，再改 `publish_to_local` default，最後確認無引用才移除 input；不是本文會執行的變更。

#### 現有 workflow 的風險與建議

- `Show npmrc` 執行 `cat ~/.npmrc`，可能將 auth values 寫入 logs。建議移除此輸出；檢查 routing 時只輸出經允許的非秘密欄位，不依賴 secret masking。
- `curl -u` 在 command arguments 使用 credential；建議按既有 CI secret-handling 規範改為受保護的 credential 輸入方式，避免 shell tracing 與 process argument 洩漏。
- `yarn up` 可能改變版本解析；各 matrix job 又獨立建置，因此不能假設雙寫版本的 tarball 必然相同。短期加 integrity gate；若要改善，可經獨立核准改為 immutable install，並「build／pack 一次，再將同一組 tarballs upload 到選定 targets」。
- `contents: write` 及 `id-token: write` 是否都是必要權限，依 `publish-packages` 的實際行為確認；不要未檢查就移除。
- `dry_run` 沒有 upload 不代表整個 workflow 沒有其他 writes／side effects；需要檢查 `yarn publish-packages` 實際 scripts。本文未將 workflow dry run 當成可任意執行的 read-only 操作。
- 安裝文件的 Docker 範例雖使用 secret mount，但將 token 寫入普通 `~/.npmrc` 並留在 RUN layer，仍可能把 credential 固化到 image／build cache。應把完整 npmrc 本身作 secret mount，並在同一 RUN 中安裝；不要另寫成永久檔案。以下是有 `package-lock.json` 的 npm 專案模式，不是 esm.sh server Dockerfile 必須新增的步驟：

```dockerfile
# syntax=docker/dockerfile:1
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc,required=true \
    npm ci
```

部署層把受保護的 npmrc 作 BuildKit secret 提供；不能 COPY／ARG／ENV token。`npm ci` 需已有 lockfile；Yarn 專案改用版本對應的 secret-mounted registry 設定與 immutable install。Secret mount 保護 credential，不會自動保護安裝後的 private package bytes。

上述是風險與後續變更建議，不宣稱 workflow 已修改。本文不連線內部 JFrog，不取得或檢查 credential，也不執行 publish workflow。

## Self-hosted production 配置與安全

### Origin 與 proxy

- 設定 `cdnOrigin` 為正式 HTTPS CDN origin；不是 container hostname。
- Origin 只接受 gateway／CDN 與獲授權 CI 的流量，避免繞過授權直接存取。
- 設定正確 CORS origins；需要多個產品時列出允許的 origins。
- 只在有 reverse proxy 時設定 `trustedProxies`，僅信任受控 CIDRs；proxy 必須正確處理 forwarded client IP。
- 設定 build concurrency、timeouts、request limits，依尖峰量測調整。
- 初期使用 FS persistent volume。改為 S3 時，依 repository storage 設定實作並重新驗證效能、權限與恢復流程。

### 快取規則

| 類型 | 規則 |
|---|---|
| Exact-version modules，且參數、產物不變 | 長期快取；保留舊版，不覆寫已使用的 bytes |
| `latest`／版本範圍／dist-tags | 不作 production entry；解析結果不與固定產物混用 |
| Query-dependent build URLs | cache key 保留 `target`、`external`、`deps`、`dev` 等全部影響內容的參數 |
| 4xx／5xx／未授權／建置錯誤 | 不沿用正常產物的長期快取規則 |
| `/purge`、callback、`/pow/challenge` | Bypass cache；production 預設關閉公開 purge |
| 認證相關 HTML／import maps | 依授權模型設定 private/no-store，或使用不會跨使用者洩漏的設計 |

固定 browser target，並確認 CDN 是否遵守 origin 的 Vary。server／Deno／Node 請求若與 browser 共用服務，需使用獨立路徑／cache policy 或按 HOSTING 指引 bypass；不能讓 runtime-specific 回應混入 browser cache。

### 私有套件配送

CORS 不是授權。Registry token 只保護來源取得，不會自動保護已建置的 JS／types／source maps／assets。

- 如要求限制閱讀，gateway 必須對所有可達產物施行授權，含直接 module URLs、types、assets 與 release metadata。
- 普通 native ESM imports 不會替每個請求加任意 bearer header；跨站 cookie 又受 credentials 與瀏覽器政策限制。
- 優先選擇已授權的內部網路，或各產品的同源授權 proxy；此時可能犧牲跨產品「完全相同瀏覽器 URL」，但仍可共用上游 CDN/origin 產物。
- 簽名 URL 若無法覆蓋整張模組圖，不足以保護遞迴 imports。不得只保護頂層入口。
- 授權與 cache key 必須一起設計；未授權使用者不得命中已授權使用者建立的 shared response。
- 瀏覽器必須收到可執行的 JS；不能向有權執行者承諾 client-side code 的機密性。

如 Tonic One 的機密性與跨站載入模型互相衝突，先解決配送邊界，再選 CDN；不要先部署公開 origin 再補 CORS。


## 共用契約與參考

完整 runtime graph／lock／map、bundler external、SSR 與 release gates 見 [共用架構](https://github.com/trendmicro-frontend/tonic-ui/wiki/ESM-CDN-Architecture)。

- [Server configuration](https://github.com/esm-dev/esm.sh/blob/main/config.example.jsonc)
- [Hosting](https://github.com/esm-dev/esm.sh/blob/main/HOSTING.md)
- [Dockerfile](https://github.com/esm-dev/esm.sh/blob/main/Dockerfile)
- [JFrog npm repositories](https://docs.jfrog.com/artifactory/docs/npm-repositories)
