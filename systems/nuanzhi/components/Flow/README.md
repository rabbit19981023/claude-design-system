# Flow

手繪的橫向流程圖：節點是手寫字加歪框，箭頭是微彎的手畫線，用來講「誰傳給誰」。

- 結構：`.nz-flow` 裡交錯放 `.nz-node` 和箭頭 SVG：
  `<svg class="nz-arrow" viewBox="0 0 40 16"><path d="M2 9 Q20 4 36 8 M30 3 L37 8 L31 13"/></svg>`。
- 節點語氣：`nz-node-start`（起點，sunk）、`nz-node-key`（主角，accent-soft）、`nz-node-alt`（第二系列／iOS，info-soft）、`nz-node-end`（成功終點，ok-soft）、`nz-node-bad`（失敗）。
- 箭頭預設 `ink`；非同步通知、例外路徑用 `nz-arrow-bad`；第二系列用 `nz-arrow-info`。
- 一列最多 5 個節點；更複雜的時序圖用同樣的節點和箭頭畫成 SVG，維持 `stroke-node` 粗細和手寫字。
- 標籤（`nz-flow-label`）寫在箭頭附近，不要寫在節點裡。
- 不想要外框時加 `nz-flow-bare`。
