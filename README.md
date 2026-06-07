# Steve的搖搖決策球

滑板 Ollie 出答案的單檔 PWA 小玩具。給三個小孩玩,也兼自己的決策球。
沒有 8 號球——主角是一塊滑板:**搖手機或點滑板 → 滑板做 Ollie 跳起落地 → 落地瞬間上方卡片彈出答案**。

定稿:2026-06-07(v4 Ollie 版)。實機飛航模式離線測試通過,加入主畫面後跟電腦無關。

## 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | 全部:畫面 + 滑板 SVG + Ollie 動畫 + 搖晃/點擊邏輯 + 27 條答案 |
| `manifest.webmanifest` | PWA 設定(名稱、圖示、standalone) |
| `sw.js` | service worker,cache-first 離線快取 |
| `icon-180/192/512.png` | app 圖示(180 給 iOS apple-touch-icon) |

純前端,無後端、無資料庫、無外部相依。

## 本機跑

```
cd C:\Users\USER1502\magic8ball
python -m http.server 8770 --bind 127.0.0.1
```
瀏覽器開 http://127.0.0.1:8770/ 。
注意:搖晃感測器與 service worker 需要 **HTTPS 或 localhost** 才會運作;直接雙擊 `index.html`(file://)點擊可玩,但搖晃與 PWA 不會動。

## 在手機上玩(目前做法:Tailscale)

電腦端啟動本機伺服器(上面)後:
```
tailscale serve --bg --https=443 http://127.0.0.1:8770
```
手機(同一 Tailscale 帳號、VPN 開著)用 Safari 開:
`https://laptop-dckjkknu.tail0d29b4.ts.net/`
→ 點「啟用搖一搖」授權 → 分享 → 加入主畫面。
缺點:要電腦+伺服器開著才連得到(裝成主畫面、快取後可離線玩,但更新需重新連線)。

關閉 serve:`tailscale serve --https=443 off`

## 永久化(待辦:Vercel)

要永久、可分享、可更新、跟電腦無關,把整個資料夾丟 Vercel(或 Netlify):
- Vercel:登入 → New Project → 上傳此資料夾(或拖檔)→ 得到永久 https 網址 → 手機加入主畫面。
- 上線後即可關掉電腦上的 `python http.server` 與 `tailscale serve`。

## 怎麼改

- **改答案**:`index.html` 裡的 `const ANSWERS = [...]`,直接增刪字串。
- **改搖晃靈敏度**:`SHAKE_THRESHOLD`(數字越小越靈敏,目前 11)。
- **改完要讓手機更新**:把 `sw.js` 的 `const CACHE = 'm8-vN'` 版號 +1,否則舊快取不會更新。

## 想加的功能(未做,要做再開新階段)

翻板(kickflip)動畫、音效/震動、答案自訂介面、AI 生成真實滑板圖。
