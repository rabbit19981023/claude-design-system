# claude-design-system

我的設計系統集合（monorepo）。每套設計系統放在 `systems/<代號>/`，彼此獨立，可以單獨匯入 Claude 的 Design System。

所有設計系統共同遵守 [核心通用原則](principles/README.md)；各系統的 README 只寫自己的風格特色。

## 目前的設計系統

| 代號 | 名稱 | 說明 |
| --- | --- | --- |
| [`nuanzhi`](systems/nuanzhi) | 暖紙墨綠 | 給工程師的技術文件風格：暖色低亮度紙張底、墨綠重點色、手繪歪框。五套亮度、八個元件。 |

## 目錄結構

```
principles/
  README.md            # 核心通用原則（所有系統共用，正本）
skills/
  design-system-principles/
    SKILL.md           # 同一份原則的 Claude skill 版
systems/
  <代號>/
    README.md          # 這套系統的使用規範（Claude 匯入時的入口）
    tokens.json        # 設計 token（匯入用的來源）
    tokens.css         # 由 tokens.json 產生的 CSS 變數
    manifest.json      # 元件清單（由系統產生）
    components/        # 元件 README、preview.html、bundle.css
    api/               # 由系統產生的 token 與元件 API 卡片
```

## 新增一套設計系統

1. 先讀 [核心通用原則](principles/README.md)，照最後的檢查清單做。
2. 建立 `systems/<代號>/`，代號用小寫英文與連字號。
3. 放入該系統匯出的檔案，至少要有 `README.md` 和 `tokens.json`。
4. 在上面的表格加一列。

## 匯入 Claude

把 `systems/<代號>/` 整個資料夾壓縮成 zip，交給 Claude 匯入即可。

## Claude skill

`skills/design-system-principles/SKILL.md` 是核心通用原則的 skill 版，裝進 Claude 後，做任何設計系統都會自動套用，只追問各系統自己的特色。

- 修改原則時，`principles/README.md` 和 `SKILL.md` 要一起改。
- 改完後把 `SKILL.md` 重新匯入 Claude（或請 Claude 更新這個 skill），帳號裡的版本才會跟上。
