# 橘子讀書 Juzi Reading — notes for Claude

juzisphina's edition of Daily Reading (`apps/daily-reading`, copied 2026-12-05): listening + translation practice
with YouTube videos (start/end a sentence card, fill English from imported subtitles, say the Chinese, replay,
review ❓ cards, AI review via AGENTS.md). Read SPEC.md and PROGRESS.md first.

## Differences from Daily Reading (keep them)
- Account **juzisphina** only: public repo `juzisphina/juzi-reading` (GitHub Pages), PRIVATE data repo
  `juzisphina/juzi-reading-notes`. Push with `GH_TOKEN=$(gh auth token --user juzisphina)` and that account as author.
  Never push this from skot-chen/scottchen123 or Agarandom9.
- Look: warm orange like 橘子存片 / the juzisphina profile (cream paper, orange cover, coral ❓ circles, lilac Chinese).
  Only the variables at the top of `style.css` differ from Daily Reading.
- Text: 繁體中文 (Taiwan wording) + English, e.g. `開始 Start`. New Simplified text → run `python -I tools/convert.py <file>`
  (phrase table first, then characters; prints any character still Simplified).
- Feature fixes made in Daily Reading must be ported here by hand (copy the code, then run the converter on app.js).

## Stack (same as Daily Reading)
Static site, zero dependencies: `index.html`, `style.css`, `app.js`, `lib.js` (pure logic + tests). YouTube IFrame API,
GitHub Contents API for sync (one file per Part: `parts/<YouTube id>.json`).

## Commands
- `npm run check` — syntax check + build `_site/` + unit tests. Must stay green.
- `npm run dev` — http://localhost:8811 (launch config `juzi-reading`); QA on `juzi-reading-test` (8812, separate storage).

## Rules
- Never test with a real token or the real notes repo. Close the browser tab after any test that plays video.
- Never put full subtitles in either repo; imported subtitles stay in the browser (`dr.subs.*`).
- No personal details about anyone in the public repo.
