# 🧩 IELTS Writing Task 1 — Milestone ↔ Wiki 連動模板

> 本文件用於建立「錯誤魔王」的雙向追蹤系統。  
> 每一個 **Milestone** 對應一場「魔王挑戰」，並連結至 Wiki 的錯誤分析頁。  
> 所有記錄皆以一致命名規範與可追蹤標籤管理。

---

## 🧭 1. 命名規範（Naming Convention）

| 元件 | 格式 | 範例 | 備註 |
|------|------|------|------|
| **Milestone Title** | `[Boss] <錯誤類別> Lv.<等級> Challenge` | `[Boss] Overview Lv.5 Challenge` | 建議使用「Lv」作為進度標識 |
| **Milestone Description** | 包含 Wiki 反向連結 | `See: [Overview Boss Wiki](../../wiki/Boss/OverviewBoss)` | 提供跳轉至分析頁 |
| **Wiki Page 名稱** | `/wiki/Boss/<錯誤類別>Boss` | `/wiki/Boss/OverviewBoss` | 對應 Milestone Title 中的 `<錯誤類別>` |
| **Issue Title（選擇性）** | `[Boss][<錯誤類別>] <具體任務描述>` | `[Boss][Overview] Rewrite overview for accuracy` | 用於細項挑戰或技能練習 |

---

## ⚙️ 2. Wiki Dashboard 表格模板

| 魔王名稱 | 錯誤分類 | 等級 | 狀態 | 對應 Milestone | Wiki 分析頁 | 技能卡 |
|-----------|------------|--------|---------|----------------|-------------|----------|
| 🧠 Overview Boss | Task Achievement | Lv.5 | 🟡 改善中 | [Milestone](../../milestone/3) | [Wiki Page](../../wiki/Boss/OverviewBoss) | [Trend Template #03](../../wiki/SkillDeck/OverviewTemplates) |
| ⚙️ Logic Boss | Coherence & Cohesion | Lv.4 | 🔴 待突破 | [Milestone](../../milestone/4) | [Wiki Page](../../wiki/Boss/LogicBoss) | [Grouping Card #07](../../wiki/SkillDeck/LogicConnectors) |
| 🧩 Lexical Boss | Lexical Resource | Lv.6 | 🟢 穩定掌握 | [Milestone](../../milestone/5) | [Wiki Page](../../wiki/Boss/LexicalBoss) | [Collocation Chain #22](../../wiki/SkillDeck/CollocationFixes) |

🟢 穩定掌握　🟡 改善中　🔴 待突破  

---

## 🧠 3. Milestone Description 標準格式

```markdown
# 🧠 Overview Boss Lv.5 Challenge

### 🎯 目標 (Objective)
修正過去作品中 Overview 部分的「不明確趨勢總結」問題，確保描述具邏輯對比與整體視角。

---

### 🧩 對應 Wiki
- [Overview Boss Wiki Page](../../wiki/Boss/OverviewBoss)
- [Skill Deck: Trend Summary Template #03](../../wiki/SkillDeck/OverviewTemplates)

---

### 📊 評估指標
| 維度 | 判定條件 |
|------|------------|
| 任務完成 | 具體重寫 3 篇含 Overview 的作品 |
| 錯誤頻率 | 連續 3 次無「模糊或重複描述」現象 |
| 綜合表現 | Examiner 模擬評分 ≥ Band 7.0 |

---

### 📈 狀態追蹤
- [x] 分析歷史錯誤樣本  
- [x] 產出修正版模板  
- [ ] 實作 3 次反覆演練  
- [ ] 提交最終檢測樣本  

---
📅 **Due Date:** 2025-10-31  
🔗 **Linked Issue:** [#42 Rewrite Overview for Trends](../../issues/42)

