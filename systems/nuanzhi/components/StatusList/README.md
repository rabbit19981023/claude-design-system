# StatusList

一列一個項目的狀態清單：ID、標題、狀態膠囊，用在上版盤點、決定清單、驗收結果。

- 結構：`.nz-list` 裡放 `.nz-list-row`，每列是 `.nz-list-id`（等寬字的 ticket ID）、`.nz-list-title`、一個 Badge。
- 外框是手繪的 `wobble-lg`，列與列之間用 `line` 細線，不再每列加框。
- 排序：先阻擋、再進行中、最後已完成，讓問題浮在上面。
- 超過 4 欄資料時改用表格。
