# swot-game — SWOT 卡牌配對

SWOT 分析的拖放卡牌練習遊戲，單檔前端（`index.html`＋`manual.html`），2026-09-20 上線。玩法骨架與 `crispe-game`、`costar-game` 相同：計時、暫停、結算、答案核對、本機排行榜、成績圖分享、WebAudio 音效、滿分彩帶。

## 玩法
每局隨機抽 5 個主題，每個主題 12 張情境卡，拖進 2×2 的 SWOT 象限；每主題 20 分，滿分 100。

## 設計重點
- **「點卡牌選取，再點象限放入」的非拖曳操作**是本遊戲首創（手機／觸控友善），之後回頭套用到 `crispe-game`、`costar-game`。三款遊戲共用同一套骨架，改共用機制時三邊一起看。
- 無 AI、無序號、無後端；成績與排行只存在瀏覽器。

## 部署
公開 repo，GitHub Actions 部署 Pages：<https://m255525.github.io/swot-game/>。2026-09-20 用 `gh repo create --public --source=. --push` 建立，再用 `gh api -X POST repos/M255525/swot-game/pages -f build_type=workflow` 首次啟用 Pages（新 repo 用 POST）。

## 標準配備
跑馬燈（滑鼠移入暫停）、`manual.html`、使用警語（2026-11-20 補上：入口在訪客計數器旁、首次造訪跳出一次，localStorage `mkw.swot-game.seen`）、PWA（SW 只刪自己前綴的快取）、訪客計數器。

## 驗證
無自動化測試；改動後用工具健康檢查重查，並實際玩一局確認拖放與點選兩種操作。
