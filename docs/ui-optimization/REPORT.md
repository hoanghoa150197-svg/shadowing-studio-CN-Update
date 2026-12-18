# UI Optimization Report — Shadowing Studio CN v1.0
Baseline: ZIP shadowing-studio-CN-main, entry index.html, authenticated iframe encoded in RAW. No git metadata or SDD files in archive. Scope: CSS, native details, one presentation-only focus toggle, PWA cache version. No external libraries added. Existing public client configuration retained; no new credentials.

## Inventory / access mapping
| Feature | Priority | New access | Test |
|---|---|---|---|
| Lesson selection/create | P1 import | Management card, visible | T1/T2 |
| Rename/delete/video link, Excel all/current, JSON backup/restore | P3/P4 | Explicit native disclosures in management card | T1 |
| CSV import/sample | P2 | Open CSV disclosure | T1 |
| Manual Chinese/Pinyin/Vietnamese input, insertion, editing | P1 | Manual card, grammar note disclosure | T1/T3 |
| Sentence list, move/edit/delete, CSV export, start study | P1/P2 | Adjacent card on desktop, stacked mobile | T1/T2 |
| Study sentence, Pinyin, translation, note, progress, selection save, play/stop/prev/next | P1 | Main practice card | T1/T2/T4 |
| Speed/repeat/voice/source/translation | P2 | Visible settings card | T1/T2 |
| Pinyin display/size and audio upload | P3 | Named disclosures, player/delete/warning visible | T1 |
| Kokoro voice/source/generation/cancel/status/import/export/delete | P2/P3 | Visible AI card even in focus mode | T1 |
| Jump to sentence list | P2 | Open-by-default disclosure; exit focus to access | T1/T4 |
| Saved words edit/delete/Excel/CSV | P1 words | Words tab | T1/T2 |
| Login/register/recovery/password/logout/sync/conflict/migration/JSON | P1 account | Original account screen, responsive shell | T1 |

## Design decisions
UI01/04: responsive heading/body scale; preserve custom Chinese/Pinyin sizes. UI02: practice and import content prioritized; settings beside study at >=950px. UI03/08: native details, no re-render; video, management, CSV, note and infrequent settings. UI05/07: compact card spacing, reduced redundant header and min-height; consistent spacing. UI06: play prominent, add selection secondary, destructive color plus original labels. UI09: focus expands practice, hides static voice tips/list only; keeps settings, AI status/cancel and stop. UI10: responsive grid, wrap controls; mobile touch sizing. UI11: existing navy/blue palette, focus rings, reduced motion. UI12: old inline scripts and IDs preserved; no data or auth/sync changes.

## Tests
- T1 PASS static: all original iframe IDs retained, all 3 original scripts identical; outer HTML after style identical with RAW normalized; Node syntax check all inline JS and SW passed. Does not establish full functional parity.
- T2 PASS Chromium: before/after iframe with two sample sentences, all 3 tabs at 320/375/768/1024/1440 px, document scrollWidth equals innerWidth. External network blocked. Baseline and new both passed this overflow test. No screenshot baseline captured.
- T3 PASS: close/reopen grammar note preserves note and Chinese draft.
- T4 PASS: focus toggle at five widths retains position and stop visibility; next/prev changes position 1/2 to 2/2 to 1/2.
- Known blocker: IndexedDB denied in test's opaque-origin iframe (same error in baseline and updated). Real authenticated same-origin deployment not tested; Kokoro, Pinyin CDN, audio, real Supabase, CRUD and import/export end-to-end, zoom 200%, contrast audit, keyboard/real devices and PWA upgrade/offline NOT RUN. No claim of full regression coverage.

## Deployment and rollback
Back up JSON and AI audio separately, upload contents to existing GitHub Pages root, keep origin and storage keys. SW version 2026.12.16.1. Rollback using original ZIP with a fresh SW cache version; do not clear user storage.
