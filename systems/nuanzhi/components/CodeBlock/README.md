# CodeBlock

程式碼區塊：跟頁面同色調、只深一階的底，工整的小圓角，不用手繪框。

- 結構：`<pre class="nz-code">…</pre>`，上方可加 `.nz-code-head`（左邊檔名、右邊語言）。
- 程式碼要精確，所以這裡刻意不歪：`radius-sm`、`code-bg`、`code-ink`。
- 語法上色只用三種：`.c` 註解（ink-muted）、`.k` 關鍵字（accent）、`.s` 字串（warn）。不要彩虹色。
- 行內 code 用 `.nz-prose code` 或 `code.nz-inline`。
