# creative-studio

創作類 skill 的收藏庫，2026-12-07 自 [tiny-agents-skills](https://github.com/TinyWugaga/tiny-agents-skills) 的 `skills/creative/` 搬出，保留原 commit 歷史。

## Skills

| Skill | 職責 |
|---|---|
| [`redraw-from-references`](skills/redraw-from-references) | 依畫風參考圖與角色／概念參考圖重新繪製或設計角色 |
| [`character-consistent-drawing`](skills/character-consistent-drawing) | 依正式角色設計檔繪製已登錄角色，維持角色一致性 |

每個 `skills/<name>/` 都是獨立的 standalone skill，runtime canonical name 即資料夾名稱，不帶 namespace。
`evals/` 是開發用的 fixture，不屬於 runtime 安裝內容。

## 平台

設計目標是 Claude、Codex 等可載入 skill、且具備繪圖能力的 agentic session。本 README 不宣稱已完成逐平台驗證。

## 安裝

Codex（需要 Node.js 與 npm，只裝給 Codex）：

```bash
npx skills@latest add TinyWugaga/creative-studio \
  --skill redraw-from-references character-consistent-drawing \
  --global \
  --agent codex
```

更新時用同一個 `add` 指令重裝。

Claude Code 與 claude.ai：上傳 skill 資料夾到 claude.ai，Claude Code 透過帳號同步取得；不要再用 `npx skills` 裝給 Claude Code，避免同一個 skill 載入兩份。
