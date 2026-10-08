# Tonic UI：CDN 優先與 Local Fallback 架構

日期：2026-10-08  
範圍：Tonic UI 使用公開 esm.sh，應用預設以 Vite 或 Webpack 建置。本頁只記錄這個方案的選擇方式；不重複通用的依賴治理與 Release plan。

> 文件入口：[Tonic UI CDN-first 架構](ESM-CDN-Architecture) · [Vite／Webpack 設定與部署](Tonic-UI-Public-ESM-Deployment)

## 選定方案

同一份應用原始碼、lockfile 與 production 設定，產生兩份 app build：

| 產物 | Tonic UI／React／Emotion 的來源 | 用途 |
|---|---|---|
| CDN build | 保留 ESM external imports；由固定版本 import map 指向公開 esm.sh | 對應版本已驗證且可載入時，優先使用 |
| Local build | 從已安裝的 npm dependencies 打包進同源產物 | 沒有對應 CDN release，或 CDN 模組載入失敗時使用 |

Local 是正常 production build，不是另一個 CDN URL。只設 external 不會自動留下可用的 local 副本；兩份產物都要建置與部署。

## Tonic UI 配送與選擇

```mermaid
flowchart LR
    Source["相同 App Source／Lockfile"]
    Bundler["Vite 或 Webpack"]
    CDNBuild["CDN App Build<br/>External imports"]
    LocalBuild["Local App Build<br/>完整 bundled dependencies"]
    Registry["公開 npm Registry"]
    ESM["公開 esm.sh<br/>固定版本 ESM"]
    Manifest["同源 runtime manifest<br/>配對版本／產物 URL／import map"]
    Loader["同源 Bootstrap<br/>App mount 前選擇"]
    Available{"有對應且已驗證的<br/>CDN descriptor？"}
    App["Mount 選定的 App"]
    Reload["CDN 載入失敗<br/>重新載入並強制 local"]

    Source --> Bundler
    Bundler --> CDNBuild
    Bundler --> LocalBuild
    Registry --> ESM
    ESM --> CDNBuild
    Manifest --> Loader
    Loader --> Available
    Available -->|"有，先嘗試 CDN"| CDNBuild
    Available -->|"沒有，直接 local"| LocalBuild
    CDNBuild -->|"載入成功"| App
    CDNBuild -->|"載入失敗／超時"| Reload
    Reload --> LocalBuild
    LocalBuild --> App
```

兩份 app build、bootstrap、runtime manifest 由既有產品的 static hosting／app server 配送；不需要自行部署 esm.sh server。

## 「對應版本存在」的判定

- 以應用 lockfile 對應的 exact versions 配對 CDN map；不得因為某個版本可載入，就自動升級或降級。
- 發布時確認產品實際使用的 Tonic UI、React、React DOM、Emotion 與 subpaths 可解析，並保存該 app build 的 CDN descriptor。
- 未驗證、沒有該版本或不符合配對版本時，descriptor 的 `cdn` 設為 `null`；該 app release 仍可使用已驗收的 local build。
- 只取得 `@tonic-ui/react@版本` 的 HTTP 200 不足以判定可用。Browser 必須成功載入對應 app entry 的實際模組圖；遞迴依賴、CORS 或 module linking 失敗也算 CDN 載入失敗。
- 預設不在每次頁面載入時查詢 `latest` 或掃描其他版本；browser 只嘗試這次 app release 配對且已核准的 CDN descriptor。

## Fallback 邊界

1. 沒有 CDN descriptor：直接載入 local，不發送 CDN module requests。
2. 有 descriptor：先安裝 import map，再載入 CDN-mode app entry；成功後才 mount app。
3. CDN 模組載入失敗或超出載入時間：保留錯誤，使用 `__runtime=local` 重新載入同一頁面，再載入完整 local app。
4. 已強制 local 的頁面不再嘗試 CDN，避免重載循環；再次開啟沒有此參數的 URL 才恢復 CDN-first。產品 route 必須保留這個 bootstrap 參數。
5. Local 產物失敗：顯示啟動錯誤，不再切回 CDN。
6. App mount／執行期錯誤：不當成 CDN 不存在，不做自動 fallback。

Fallback 是整份 app 的切換，不是逐套件替換 React／Emotion／Tonic UI。不在同一 document 中更換已生效的 import map，也不在 app mount 後自動混載兩組 runtime。CDN 預載不在 bootstrap 決定之前執行。

重新載入會丟失尚未持久化的頁面狀態。因此本例只處理啟動期的模組載入；後續 lazy route 若需要同樣的 fallback，必須在該 route 的 loading boundary 明確處理、保留必要狀態，再進行整頁切換。本例不宣稱已涵蓋所有懶載入路徑。

## 建置與操作文件

[Vite／Webpack 設定與部署](Tonic-UI-Public-ESM-Deployment)包含兩份 build 的設定、manifest 產生方式、bootstrap 範例與實際 smoke 結果。通用的版本治理、發布審批與完整產品驗收沿用既有流程，不在本頁建立另一套重複 plan。
