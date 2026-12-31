# Kandle v2 — design system

Тёмная тема — единственная. Концепция: **«две свечи»** — два рынка как два источника света в ночной комнате. Золото даёт тёплый свет, крипта — холодный фиолетовый. Всё остальное — чернила и стекло. Яркость отдана одному месту: балансу и кривой капитала на первом экране.

## Tokens

### Color
| Token | Value | Use |
|---|---|---|
| `--bg` | `#0A0B10` | page |
| `--s1` | `#101119` | panels, sidebar |
| `--s2` | `#161722` | raised: hover rows, tiles, inputs at rest |
| `--s3` | `#1D1E2B` | active / pressed, selected segment |
| `--line` | `rgba(255,255,255,.07)` | hairlines |
| `--line2` | `rgba(255,255,255,.12)` | input borders, focus-adjacent |
| `--tx` | `#ECEBF2` | primary text (15.8:1 on s1) |
| `--tx2` | `#A6A7BA` | secondary text (7.9:1) |
| `--tx3` | `#8A8BA0` | tertiary / axis (≥4.8:1 on every surface) |
| `--cr` | `#8F80FF` | crypto — marks only (validated, dark band) |
| `--au` | `#C4922B` | gold — marks only (validated, dark band) |
| `--up` | `#33D6B0` | profit — always with + / ▲ |
| `--dn` | `#FF6B6B` | loss — always with − / ▼ (CVD ΔE 9.6 vs up) |
| `--ivory` | `#F3F1EA` | primary button fill |
| `--warn` | `#F5B544` | limits approaching (icon + label) |

Market colors carry identity only. Text never takes a series color; values sit in text inks beside a colored dot.

### Type
- **Unbounded** 400–600 — display: balance, page titles, KPI values, wordmark.
- **Onest** 400–600 — UI, body, tables; `font-variant-numeric: tabular-nums` on all numbers.
- Scale: 12 / 13 / 14 / 15 / 17 / 20 / 26 / 34 / 56–68.
- Sentence case everywhere; no tracked capitals, no monospace labels.

### Space, radius, elevation
- Spacing: 4 · 8 · 12 · 16 · 20 · 24 · 32 · 40.
- Radius by hierarchy: panel 20, tile 14, control 12, input 10, pill 999.
- Elevation: panels are flat with a hairline and a 1px top inner highlight; shadows only for overlays (drawer, palette, menus, toasts).

### Motion
- Durations: 140 (hover), 220 (view change), 380 (drawer), 900–1200 (first-load odometer and chart draw).
- Easing: `cubic-bezier(.2,.8,.2,1)` for entrances, `cubic-bezier(.4,0,.2,1)` for state changes.
- One orchestrated load moment (odometer + curve draw). Everything else answers an action.
- `prefers-reduced-motion: reduce` turns all of it off.

## Components

| Component | Variants | States |
|---|---|---|
| Sidebar nav item | full, rail (icon + tooltip) | default, hover, current (`aria-current`), focus |
| Segmented control | market (with dots), side, result | default, hover, pressed (`aria-pressed`) |
| Period select | native select with calendar icon | default, hover, focus ring |
| Button | primary (ivory), secondary (s2 + line2), ghost, danger | hover, active (scale .97), focus ring, disabled, loading |
| Panel | default, hero (no frame) | — |
| KPI tile | value + caption + micro-visual (sparkline, ring, bar) | count-up on change |
| Table row | trade | hover, selected (checkbox), flash after import |
| Pill | side (long/short), market | toggle chips: pressed |
| Drawer | trade, day, week | open/close (slide 380ms), Esc closes, focus moves in |
| Toast | info, success, with action (Undo) | enter/leave |
| Command palette | — | open (⌘K / Ctrl+K), arrow navigation, Enter runs |
| Balance odometer | crypto, gold, all | rest: plain digits; roll: a changed digit becomes a 0–9 strip for 1.1s |
| Missing note mark («!») | 17px `--warn` disc with a soft static glow on the instrument badge; the same disc in the trade card, the filter «Без заметки N», the Today panel and the reports page | disappears as soon as a note is typed; always paired with words («нет заметки», «Добавить заметку»), so the colour is never the only signal |
| Rules checklist | full‑width rows with a square check; the same list in the trade card, the day journal and the Today panel | a trade card writes to the day the trade was closed; pressed = kept (`--up` check) |
| Report strip | icon, «N торговых дней из 10», ten segments (gold to violet), one button | waiting for the start date (text only, no button, no period choice), counting, due (`--warn` text, a dot in the menu, primary button), working (step text and «Остановить») |
| Report | header with three amounts side by side (actual, avoidable, by the rules), mistakes as expandable rows with bars, facts and scenarios in the right column, advice, rules with «Добавить», questions | Claude supplies only words and the numbers of the trades; every amount is computed from the trades. A scenario that touches fewer than five trades is not shown. Hidden amounts are masked inside Claude's text too |
| Pace rings («В таком темпе») | week and month, under the goal rings on Обзор and under the progress bars on Цели | bright arc: already earned; pale arc: what the pace adds; red arc: what a losing pace takes away; a hint instead of rings until one day has finished |
| Starting balance switch | segmented control under the total: «С минусом −$565,78 / Без минуса» (for a positive start «С начальным / Без начального») | shown only when a general starting balance is set and both markets are selected; changes the total and the balance curve, never the statistics or the stored value; without it the total is titled «Чистый P&L за всё время» if nothing else was deposited; the choice is per device |
| Currency switch | `$ / ₴` segmented control beside the balance label, «курс N» link when hryvnias are on | the rate is the user's own and syncs through settings; the choice of currency is per device; amounts are stored and typed in dollars |
| Trade size | badge after the symbol in trade rows (number alone on phones), under the symbol in the table | lots for gold, volume in money for crypto, short with at most two decimals (`$6,93K`), whole from 100K; a position shows the sum of its parts: 3 × 0,02 reads 0,06; wide screens show crypto volume in full in its own column instead |
| Position | list of parts in the card; one line per instrument and side on the review screen with at most two buttons | storage keeps every trade; the journal shows and counts trades of one instrument and side as one when they were held at the same time (averaging) or closed within 10 seconds (the same minute when seconds are unknown); it is dated by its last closing; split, move one out, join by hand in the card, in the table or while importing, with undo |
| Trade card walk | ‹ N из M › in the card footer | walks the list the card was opened from; the list is kept as it was, so marking never reshuffles it |

Balance odometer rules: at rest every digit is plain text, so all digits share one baseline and take their real width whatever font has loaded. The cents sit on the main baseline (`align-items: baseline`), never on a hand-tuned margin. A rolling strip moves by `top`, not `transform`, so its last frame is pixel-identical to the resting digit at any screen scale.

Money formatting: dollars put the sign first (`$18 104,32`), hryvnias after a no-break space (`18 104,32 ₴`). Every amount shows cents, totals included (a day of trades worth cents must not read as `$0`). Compact `K`/`M` forms appear only in chart labels and calendar cells, and only from 1 000 up; below that they keep cents too. Axis ticks take as many decimals as their step needs. A value too long for its box (calendar cells, week totals, account cards) shrinks to fit instead of being cut off with an ellipsis. Money axes pick round ticks in the currency on screen. Calendar cells drop the hryvnia sign (it stays in screen-reader text) because the month totals above carry the currency.

Duplicates on import: rows match only if everything both sides know agrees (ticket, or instrument, side, minute, P&L, seconds, prices). Matches are paired one for one, so two equal trades against one in the journal leave one new. Between screenshots only a run at the edge counts as overlap. Trades whose time was not on the screenshot never join a position by themselves.

Pace: the average result of a finished day over the last 4 weeks, counted from the first trade in the journal, with days without trades as zero. Today is left out of the average until it ends. Weekends count only if there are trades on weekends. Forecast = earned so far + pace × days left, where days left include the rest of today and are rounded to a tenth, so the sum can be checked from the numbers on screen.

Trades table: date, instrument, side, note and P&L always show; volume from 1040px, entry and exit from 1420px, hold time from 1560px. The note takes the free width and is cut with an ellipsis, so P&L is never pushed off screen.

## Layout
- ≥1180px: sidebar 248px + content up to 1720px.
- Header: one row (title, filters, actions) when the content column is at least 1060px wide, otherwise title and actions on top and filters below.
- 860–1179px: icon rail 76px.
- <860px: top bar + bottom tab bar with a central upload button; drawers become bottom sheets.
