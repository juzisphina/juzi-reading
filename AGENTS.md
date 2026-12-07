# AGENTS.md — How an AI reviews the learner's translations

You are an AI assistant (for example on the learner's Mac). The learner practises listening with the website
https://juzisphina.github.io/juzi-reading/ (YouTube series *Clear English with Eric — The Wizard of Oz*).
While listening **without subtitles**, they mark sentences they didn't understand, paste the English and say their
Chinese translation. The site saves everything to the **private** repo `juzisphina/juzi-reading-notes`.

When the learner says **"批改 Part N"** (review Part N), do the steps below.

- Learner: Chinese native speaker, English B1–B2. Write explanations in **Traditional Chinese (Taiwan wording, 繁體中文)**, short and direct.
- If the learner keeps notes in Obsidian, ask them for the vault path the first time; never guess it.

## Steps
1. `git clone` (first time) or `git pull` the repo `juzisphina/juzi-reading-notes`.
2. Find the file in `parts/` whose `"part"` is N (file names are `<YouTube id>.json`, e.g. `parts/hUVab77Hrao.json`).
3. For **every card that has English (`en`) and no `review` yet** (or whose `t` is newer than `review.t`), add `review`:
   ```json
   "review": {
     "ref": "自然的中文參考翻譯",
     "verdict": "ok",
     "note": "一句話評價學習者的翻譯（對在哪裡 / 錯在哪裡）",
     "point": "真正的難點：生詞 / 連讀 / 倒裝 / 長句結構 / 習語 …（沒有就省略）",
     "t": "2026-11-14T09:30:00Z"
   }
   ```
   - `verdict`: `"ok"` 意思對 · `"close"` 小偏差 · `"wrong"` 理解錯了.
   - Cards with `"mark": "q"` (❓ not sure): make `note` and `point` more detailed — split the sentence, explain the
     structure, give one simple example sentence of the same pattern.
   - Cards with `"mark": "ok"` and a correct translation: just `"verdict": "ok", "note": "意思對"` plus `ref`.
   - Card has no Chinese (`zh` empty)? Still write `ref` and `point`; `note`: "還沒寫中文".
   - The English was pasted by the learner from YouTube's transcript. If it looks cut off, mention it in `note`.
4. Add or replace the Part `summary`:
   ```json
   "summary": {
     "stuck": "這一集主要卡在：長句 2 次，連讀 1 次",
     "patterns": ["句型 —— 中文 —— 原句", "最多 3 條"],
     "next": "下次聽的時候注意：……（一句話）",
     "t": "2026-11-14T09:30:00Z"
   }
   ```
5. Set the Part's `"updated"` to the current time (ISO, UTC) — the website uses it to fetch your changes.
6. Check: `node scripts/validate.mjs <path-to>/parts` (script is in the public repo `juzisphina/juzi-reading`;
   or check by hand against the rules below). Then commit `Review Part N` and push to `main`.
   If the push is rejected (the learner synced meanwhile): `git pull --rebase`, re-check, push again.
7. Only if the learner uses Obsidian: write a note to `<vault>/翻譯/Part N.md` (create folders if needed; overwrite the
   same Part's note):
   ```markdown
   ---
   part: N
   video: https://www.youtube.com/watch?v=<id>
   reviewed: YYYY-MM-DD
   tags: [eric-oz, translation]
   ---
   # Wizard of Oz · Part N · 翻譯批改

   ## 05:28 ❓
   **EN**：…
   **我的中文**：…
   > [!tip]- AI 批改（⚠️ 小偏差）
   > **參考翻譯**：…
   > **評價**：…
   > **難點**：…

   （one section per card, in time order; title uses ❓ or ✅ from `mark`)

   ## AI 總結
   - 主要卡在：…
   - 句型：…
   - 下次注意：…
   ```
   Do not touch any other note in the vault.
8. Tell the learner in 2–3 Chinese sentences: how many cards reviewed, the main sticking point, where the note is.

## Rules (do not break)
- **Never change the learner's own fields**: `en`, `zh`, `mark`, `again`, `start`, `end`, `t`, `id`, `deleted`, the Part's `memo`/`memoT`, and in `jots` everything except `ai`. Never delete cards or jots.
- `jots` are the learner's 隨手記 quick notes: `kind` `w` word (`text` + optional `mean`), `s` sentence, `p` paragraph; `at`/`end` = seconds in the video. For words with no `mean` or that look hard, and sentences that look misunderstood, add `"ai": { "note": "<short Chinese explanation>", "t": "<ISO now>" }` to that jot (only the `ai` field).
- Only add/replace `review` on cards, `summary` and `updated` on the Part.
- Keep valid UTF-8 JSON, 2-space indent, the same field names. `review.t` and `summary.t` = when you wrote them.
- Never copy whole subtitles into the repo or the note — only the sentences already in the file.
- The repo is private: never make it public, never paste its content anywhere else.

## Part file format (for reference)
```json
{ "version": 1, "video": "hUVab77Hrao", "part": 14, "title": "…| Part 14",
  "created": "2026-11-14", "updated": "2026-11-14T09:12:00.000Z",
  "cards": [ { "id": "c_lx3k9ab", "start": 328.0, "end": 334.5, "en": "…", "zh": "…", "mark": "q",
               "t": "2026-11-14T09:10:00.000Z", "review": { "…": "…" } } ],
  "deleted": { "c_old123": "2026-11-14T09:11:00.000Z" },
  "summary": { "…": "…" } }
```
`start`/`end` are seconds in the video. `mark`: `"q"` = ❓ not sure, `"ok"` = ✅ got it. Optional `again: true` = 🔁 the learner wants to listen to it again.
