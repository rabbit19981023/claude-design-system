# Button

手繪歪框的按鈕：預設是安靜的外框按鈕，`nz-btn-primary` 是墨綠填色，一個畫面最多一個。

- 結構：`<button class="nz-btn">查看來源</button>`；主要動作加 `nz-btn-primary`。
- 外框一律 `ink` 色、`stroke-hand` 粗、`wobble-sm` 形狀；主要按鈕底色 `accent`，文字 `on-accent`。
- 文字動詞開頭、2–6 個字：「下載文件」「開始驗收」。不要「點這裡」「確定」。
- 鍵盤焦點是 `accent` 色的虛線外框，和手繪風一致。
- 盡量不要用 disabled；真的要用時，旁邊用 `text-small` 說明原因。
