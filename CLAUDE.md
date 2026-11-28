# fcknggn-dev — sandbox copy of the fcknggn app

This repository is a **sandbox copy** of the cycle and mood tracker fcknggn. The owner uses it to try changes safely. The real app lives in a separate repository (akimyanola/fcknggn) and must not be touched from here unless the owner explicitly asks.

Live sandbox: https://akimyanola.github.io/fcknggn-dev/ (GitHub Pages, branch `main`, root folder). It is the owner's assignment submission, so it carries no «черновик» label (removed 2026-11-28).

## How to work with the owner
- Talk to her in Russian, warmly and plainly, without technical jargon. She is a designer, not a developer.
- Make the change she asks for, test it, push to `main`, then tell her in a couple of lines what changed and that it appears on the site in about a minute.
- After every change that users should get, bump `VERSION` in `sw.js` (`fcknggn-dev-v1` → `fcknggn-dev-v2` …). Without it installed copies keep the old version.
- Every UI string exists in Russian and English in the `STR` object in `index.html`. Change both.
- Commit as `akimyanola <akimyanola@users.noreply.github.com>`.

## What the app is
A single-page installable web app (PWA), no build step, no server.
- `index.html` — all markup, styles and script. Views: Сегодня (cycle ring with phases, picture of the day, caption «сука, опять» / «fucking again..»), Календарь (cells filled with photos: hen = period, egg = ovulation, rooster = sex, daisy fur = feelings, chicken-in-daisy logo = feelings forecast), Статистика (averages, cycle history, feelings by phase, «Любимый» — one-tap WhatsApp/SMS warning to a partner on hard days, doctor summary, backup).
- Entry sheet «Как ты сегодня, моя радость?»: period, mood, energy, anxiety (1–5), feelings and body tags (users add their own), sex (protected / unprotected / withdrawal), note.
- `sw.js` — offline cache. `manifest.webmanifest` — install name and icons. `icons/`, `img/` — artwork. `privacy.html` — privacy page.

## Data
Everything is stored only on the user's device in `localStorage`:
- `fcknggn-dev-v1` — entries by date (`YYYY-MM-DD` → entry object).
- `fcknggn-dev-v1-settings` — custom tags, hidden tags, partner phone/channel/text.
- `fcknggn-dev-lang` — `ru` or `en`.

These keys and the cache names (`fcknggn-dev-…`) are deliberately different from the real app, which uses `cycle-mood-v1` and `fcknggn-v…` on the same origin. **Never change them to the real app's names**, or the sandbox would read and overwrite the owner's real entries.

Keep the entry format backward compatible: only add fields, never rename or remove them.

## Safety notes kept in the app
- Logging «тёмные мысли» shows a short note pointing to findahelpline.com and emergency numbers.
- The app says predictions are estimates, not contraception and not a doctor.
