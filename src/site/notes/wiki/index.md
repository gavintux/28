---
{"categories":["[[Wiki]]"],"type":["[[MOC]]"],"created":"2026-12-10","updated":"2026-12-16T12:47:55.208+08:00","deidentified":true,"description":"Campus × LLM-Wiki 全域知識地圖（MOC）：集中導覽所有去識別化教育智慧與個人概念條目","dg-home":false,"dg-publish":true,"permalink":"/wiki/index/","dgPassFrontmatter":true,"dg-note-properties":{"categories":["[[Wiki]]"],"type":["[[MOC]]"],"created":"2026-12-10","updated":"2026-12-16","deidentified":true,"description":"Campus × LLM-Wiki 全域知識地圖（MOC）：集中導覽所有去識別化教育智慧與個人概念條目"}}
---


# 🧭 全域知識地圖（Campus LLM-Wiki Index）

> 本頁為 Karpathy LLM-Wiki 的全域導覽中樞（MOC），由 AI Agent 依 `agent.md` 規範於每次 `INGEST`／`DISTILL`／`SYNTHESIS` 後自動同步維護。本區所有教育條目皆已完成**去識別化**，可安全跨學年累積與分享。

---

## 一、教學策略與迷思（`wiki/教學策略與迷思/`）
> 各年段學科的有效教學法、生活情境破題例子、學生常見迷思概念與差異化鷹架。

- [[wiki/教學策略與迷思/分數概念迷思與視覺化鷹架\|分數概念迷思與視覺化鷹架]] — 針對國小分數三大整數思維干擾，透過等長紙條、等長外框分數牆與常識合理性檢核落實 CPA 差異化鷹架（適用中年級、高年級）。
- [[wiki/教學策略與迷思/課程遊戲化八角分析與心流學習法\|課程遊戲化八角分析與心流學習法]] — 整合 Octalysis 八角分析八大核心驅力、校園戶外課程遊戲化範例與動機平衡警語，以及心流學習法五大原則與四階段帶領步驟（適用國小通用）。

---

## 二、班級經營 SOP（`wiki/班級經營SOP/`）
> 開學第一週常規、分組合作機制、同儕衝突修復流程、班會與大型活動檢查表。

- （尚無條目）

---

## 三、學生輔導與親師心法（`wiki/學生輔導與親師心法/`）
> 已去識別化的動機激發策略、情緒降溫工具、優勢對話提問與高張力親師溝通心法。

- （尚無條目）

---

## 四、通用概念與跨領域知識（`wiki/概念/`）
> 來自閱讀、研習與網頁剪藏（`03資料/Clippings/`、`03資料/研習與文獻/`）之核心概念卡片。

- [[wiki/概念/攀樹器材與繩索安全確保系統\|攀樹器材與繩索安全確保系統]] — 統整攀樹器材認證與自動滯停原則、繩結與金屬器材取捨、SRT／DdRT／DRT 系統差異、多掛點 3D 定位與上樹前備援五問檢核。
- [[wiki/概念/攀樹運動系統與LNT無痕原則\|攀樹運動系統與LNT無痕原則]] — 比較 TCI 休閒攀樹與 ISA 工作攀樹脈絡、On-Rope 基本裝備、三大攀樹目的（第三極生態調查、體驗、樹冠層露營）與 LNT 攀樹低生態衝擊七大原則。
- [[wiki/概念/攀樹架線與實作繩結索引\|攀樹架線與實作繩結索引]] — 彙整攀樹豆袋／沙袋投擲架線要點、10 種豆袋快拆繩結對照清單與布萊克結等 6 支基礎實作影音索引。
- [[wiki/概念/幼童軍技能章架構\|幼童軍技能章架構]] — 彙整中華民國幼童軍技能章三大類 26 項（服務 8、運動 9、技巧 9）核心考驗導向與國小跨域任務應用切點。
- [[wiki/概念/中華民國童軍進程章體系\|中華民國童軍進程章體系]] — 整理稚齡、幼童軍、童軍／行義、羅浮四階段晉級章體系與評定考驗架構，供國小階段自主學習激勵參考。
- [[wiki/概念/深層生態學與深層生態學校建構\|深層生態學與深層生態學校建構]] — 整合深層生態學核心思維轉向、行政／經營／課程三大建構面向、生態智慧七元素與 108 課綱三轉化循環，以及 4P 在地生態與山野實踐架構。
- [[wiki/概念/SPTS策略規劃與自主學習校園實踐\|SPTS策略規劃與自主學習校園實踐]] — 統整 SPTS（策略軸線、關鍵路徑、戰術行動、成功指標）四層規劃規則，以及結合正念安定、BYOD、Logseq／Mindomo 自主學習與去中心化的四軸校園實踐架構。

---

## 五、跨主題綜合論述（`wiki/綜合/`）
> 經多次問答、跨學期觀察或跨書比較後反寫沉澱的高階綜合分析頁。

- （尚無條目）

---

## 六、動態教育智慧檢視表

```base
filters:
  and:
    - file.ext == "md"
    - file.inFolder("wiki")
    - '!file.name.contains("Template")'
    - note.categories.contains(link("Wiki"))
    - 'file.basename != "index"'
    - 'file.basename != "log"'
properties:
  file.name:
    displayName: 智慧條目
  note.domain:
    displayName: 教育領域
  note.grade_band:
    displayName: 適用年段
  note.status:
    displayName: 成熟度
  note.deidentified:
    displayName: 已去識別化
  note.topics:
    displayName: 主題標籤
  note.updated:
    displayName: 更新日期
  note.description:
    displayName: 核心心法
views:
  - type: table
    name: 依教育領域檢視
    groupBy:
      property: domain
      direction: ASC
    order:
      - file.name
      - grade_band
      - status
      - deidentified
      - updated
      - description
    sort:
      - property: updated
        direction: DESC
    columnSize:
      file.name: 180
      note.description: 280
  - type: table
    name: 常青教育智慧
    filters:
      and:
        - note.status == "🌲"
    order:
      - file.name
      - domain
      - grade_band
      - updated
      - description
    sort:
      - property: updated
        direction: DESC
  - type: table
    name: 待補去識別化檢查
    filters:
      and:
        - note.deidentified != true
    order:
      - file.name
      - domain
      - updated
      - description

```

