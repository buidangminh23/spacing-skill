# Field Learnings — `design-spacing-rhythm`

Append-only journal for the **§15 Continuous-Improvement loop** in
`skills/spacing-skill/SKILL.md`. Every real spacing/alignment edit lands here as
one dated entry; lessons that generalize are distilled into the skill (with a
`CHANGELOG.md` bump) and then pruned here to a one-line pointer.

> Accessibility floors (§9) outrank any preference recorded in this file. Log
> only edits you actually made — **evidence, not vibes.**

## How to add an entry

1. Make (and ideally render) the spacing/alignment edit.
2. Append one entry at the **top** of *Entries* using the template below.
3. If the verdict is `gap` or `refinement` **and** the lesson generalizes, fold
   it into the right section of `SKILL.md`, bump `CHANGELOG.md`, then replace the
   entry here with a one-line pointer: `→ folded into §n @ vX.Y.Z`.

The owner has standing opt-in to capture every new, verified spacing or alignment
method from their projects in this repository. See §15 for the maintainer and
recipient boundaries.

### 2026-12-31 — School web app — a week table and a contact row that must fit a 304 px screen

- Space Read: dashboard with dense tables · balanced (packed on phones) · STEP 8 (4 inside the table) · DENSITY 6 · RIGOR 8 · one shared page edge; seven table columns visible at once on a phone.
- Did: (1) every page shares one measure: content runs 272–1319 at 1366 px and 16–359 at 390 px. (2) The timetable showed one weekday at a time on phones. It now shows all six days with no inner scroll: 12 px text with a 40 px first column at 390 px, 11 px text, a 34 px first column and no inline cell padding at 320 px, where a day column is 42 px and the longest unbreakable word still fits. Start and end times stack under the period number instead of taking a column. (3) A subject picker with chips in one scrolling row hid its last chips. Wrapping showed all of them, but the bar grew to 364 px and covered the table, so it opens only after a cell is tapped. (4) A contact row held a phone number, a round call button and a labelled button; at 320 px the label wrapped and the button passed the card edge. The number moved into the text block as its third line, leaving two 44 px round buttons that share one trailing column on every row.
- Taught: in a table of narrow columns, the limit is the longest unbreakable word at the rendered font, so measure words against the cell's content width, not only `scrollWidth`. A row's fixed controls set its minimum width: move values that are read, not pressed, into the wrapping text block, and give the controls equal sizes so they form columns.
- Verdict: covered (§4.C, §8.B, §9.D); the per-word measurement is a refinement.
- Action: logged here as measurement evidence; not yet folded into the skill.

### 2026-12-22 — Receipt Tools web — a widened document left its action row on the old measure

- Space Read: document form · balanced · STEP 8 (inherited) · DENSITY 5 · RIGOR 8 · the action row shares both edges with the document it acts on.
- Did: the sales form had grown from 860 to 1200 px, but the rule capping its action row, messages and totals at 860 px stayed. At 1600 px the document and the panels above and below started at x=332 while the buttons started at x=502, 170 px in; at 1200 px both caps exceeded the container, so nothing looked wrong. The row now follows the document (332 to 1532). The primary action comes first, and the destructive reset sits alone at the trailing edge. At 390 px the first two buttons share the row (168 px each, 44 px high) and reset takes its own; no label clips at 320 px.
- Taught: a max-width repeated on siblings is a hidden pair. When one container is widened, search for every sibling carrying the old number, and measure the leading edges at a viewport wider than the largest cap.
- Verdict: refinement(§4.B, §4.C).
- Action: logged here as measurement evidence; not yet folded into the skill.

### 2026-12-19 — Receipt Tools web — a new sidebar label fit when idle and touched the edge when selected

- Space Read: sidebar-nav · balanced · STEP 8 (inherited) · DENSITY 5 · RIGOR 8 · the longest label in its widest state keeps the same trailing space as the leading padding.
- Did: adding the entry "Bộ chứng từ Đông Anh" to a 248 px rail left the label whole at regular weight, but the selected state switches it to weight 600. Measured with a text `Range` in Chromium at 1366 px: button 215 px, padding 12 px each side, ink to the button's right edge 1.2 px (next longest label 22.8 px). `scrollWidth` equalled `clientWidth`, so an overflow check alone reported nothing. The rail token went 248 → 264 px, one 16 px step; ink to edge is now 17.2 px, every label stays on one line, and the page still has no horizontal scroll at 1366, 900 and 390 px.
- Taught: a label can pass the overflow check and still sit flush against its container. Measure the ink of every label with the state that makes it widest (selected, bold, with a badge) applied, and require the trailing space to be at least the container's padding. Widen the track by a scale step before shortening a name the owner chose.
- Verdict: refinement(§9.D worst-case label width, §4.C).
- Action: logged here as measurement evidence; not yet folded into the skill.

### 2026-12-15 — Generated Word tables — one layout function for alignment, number fit and page breaks

- Space Read: business forms with 6–7 column tables on A4 · balanced · STEP 4 · DENSITY 6 · RIGOR 9 · headers and cells share one axis per column, totals sit beside their amount.
- Did: five generated tables mixed left-aligned headers over centred cells, put total labels in the 1.2 cm number column, and kept cell spacing from a pasted web table. One function now sets a fixed grid equal to the 16 cm text width, centres headers, keeps names left and money right, and merges the total label across the columns before the amount. Money columns grow from the longest value (0.215 cm per digit at 12 pt plus 0.45 cm padding) and take the width from the name column, which never drops below 2.8 cm. Before: 2.056.006.800 broke onto a second line in a 2.4 cm column. After: 86 real sets opened in Word showed 0 wrapped amounts, 0 headers alone at a page end and 0 signature blocks split across pages.
- Taught: a fixed column width tuned on sample amounts fails on the first large contract, so derive it from the widest value. Keep-with-next on every row of a short table, and on the header, the last item and the totals of a long one, prevents stranded headers without forcing a long table onto one page. Blank signing lines need zero paragraph spacing, otherwise four of them push the names to a new page.
- Verdict: refinement(§14).
- Action: logged here as measurement evidence; not yet folded into the skill.

### 2026-11-14 — Pinned feature scene under a 72 px sticky header — fit the stage to the pinned pane

- Space Read: pinned scroll scene (image + caption) under a sticky header · airy · STEP 8 · DENSITY 2 · RIGOR 5 · stage = 100svh − header − 2 × inset, caption block reserved before the image gets any height.
- Did: the sticky pane used `top:0; height:100vh` and a fixed 820 px stage, so the header covered the pane's top 72 px and `overflow:hidden` clipped the rest. Measured at 1280 × 680 before: image top 0–64 under the header, caption 688–721 below the 680 px fold at every scroll position, so it could never be reached. Changed the pane to `top:var(--header-h); height:calc(100svh - var(--header-h))` with a `clamp(16px,4svh,32px)` inset, sized the image `min(640px, pane − 2 × inset − caption block)` (caption gap and size also clamped on `svh`), and computed scroll progress from the pane's computed `top` and `offsetHeight` instead of the viewport top. Below 480 px tall the scene unpins and shows its end state. After, with a real 720 × 640 image: image and caption fully inside the visible band (72 → bottom) at p = 0, 0.5 and 1 for 1280 × 520, 1280 × 680, 1440 × 760, 1470 × 820 and 1920 × 1080; at 1920 × 1080 the image is still 640 px with the full 0.8 → 1 scale and caption fade.
- Taught: a pinned scene is a fixed-height region, so the content has to be fitted to the pane, not the pane to the content. Reserve every fixed-height part (caption, controls) first and give the media the remainder, capped at its design size so large screens are unchanged. The pin offset and the progress formula must both use the header height, or the effect starts and ends while the stage sits under the header. Give very short viewports an unpinned fallback rather than shrinking the media without limit.
- Verdict: gap (§8.G covers anchored scroll under a sticky header, not pinned scroll scenes).
- Action: logged here as measurement evidence; not yet folded into the skill.

### 2026-11-14 — Search preview card — reserve five rows in a fixed video canvas

- Space Read: search panel in a 640 × 360 landing card · balanced · STEP 8 · DENSITY 6 · RIGOR 9 · shared text spine, at most five visible rows.
- Did: built the panel from an empty HTML fixture; measured a 640 × 346 px panel at y=8, five 48 px rows, and every title/excerpt starting at x=49. Reserved the 240 px results area so filtering from five to four to two notes kept panel and footer geometry unchanged. The two remaining rows retained the same x=49 spine; page overflow was false. Verified the selected second row in a decoded 1280 × 720 H.264 frame, rather than only the HTML source.
- Taught: a bounded product demo benefits from a stable results region while search content narrows; reserve the maximum row count before animating content, and check the encoded output at its intended CSS display size.
- Verdict: covered (§4 shared alignment, §8 motion and fixed media framing).
- Action: journal only; existing guidance covers the method.

- Follow-up 2026-11-17: a second verified search rebuild used a 640×336px panel centered at y=12 in the 640×360px canvas, five 48px rows and title/excerpt edges at x=48. Filtering 5→4→3 kept those measurements unchanged at 0, 1.6, 2.6, 4.0 and 5.9 seconds. The landing card passed 320→640→1280→320px reflow with zero horizontal overflow and a 44px Play/Pause target; all 180 master frames were 1280×720. This confirms the existing stable-results-region method; verdict covered, no rule or version change.

### 2026-11-05 — Gemera dashboard / review queue — size columns by content, not by equal share

- Space Read: review queue on a 3180 px screen · packed · STEP 4 · DENSITY 8 · RIGOR 8 · 94 of 97 posts sit in one of six buckets, so equal columns leave most of the width blank
- Did: three equal channel columns, each with two equal buckets, gave the busiest bucket about 1/6 of the width. Changed to a stack: a group with content takes the full row and flows cards in `repeat(auto-fill,minmax(min(100%,360px),1fr))`, and an empty group keeps its required toolbar in a shared row. Groups sort by item count so short groups never sit below a long list. Measured on the mock at 3175 px: 7 card columns, fill 1.0, first card 453 px below the queue top; no overflow at 7 widths from 320 to 3175 in 3 scenarios.
- Taught: a toolbar laid out for a narrow column turns into a tall block with very wide buttons when its column becomes full width. A container query on the column switches it from 2×2 to 4 across, independent of the viewport. Sorting by count needs a mobile exception, because stacked empty toolbars would otherwise push the first card down by more than one screen.
- Verdict: refinement(§3, §8).
- Action: logged here as measurement evidence; not yet folded into the skill.

### 2026-10-26 — Personal-Web / invoice PDF payment row — align the label with the R in VietQR

- Space Read: exported invoice payment row · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · the text's visible midpoint must match the blue R, not the full logo box.
- Did: rendered the PDF at 4× and isolated the blue R and payment-label ink. Their midpoints were 237 and 223 px before correction. Changed the bank label's PDF `baselineOffset` from -3.5 to -7 pt; both midpoints became 237 px in the local render. The served invoice independently measured both midpoints at 405 px in a 4× render.
- Taught: centering against a multicolor logo's full image box can leave text visibly high relative to the letter the reader uses as its anchor. Measure the requested glyph's ink bounds on the final output, convert the pixel delta back to document units, and re-render; do not reuse the -7 pt value for other logos or fonts.
- Verdict: refinement(§7.G).
- Action: folded into §7.G in this update; the example remains here as measurement evidence.

### 2026-10-26 — Personal-Web / invoice PDF payment row — use a rendered baseline check

- Space Read: payment logo beside bank-transfer text · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · both items must read as one level row in the exported PDF.
- Did: used one PDF payment row with a logo scaled to fit a 64 × 22 pt box and text starting 78 pt from the left margin. Added a paragraph baseline adjustment, first -3 pt and then -3.5 pt, to bring the text closer to the logo's visible lettering. The whole-mark visual check still left the bank text 14 px above the blue R at a 4× render, leading to the glyph-specific correction recorded above. The shared invoice PDF renderer feeds the actual, downloaded, emailed, and Telegram invoice paths.
- Taught: a PDF text baseline and an image's bounding box do not express the same visual center. Keep the horizontal row geometry stable, adjust the text baseline from a rendered measurement, and check the real PDF delivered through the shared renderer instead of accepting only a local preview.
- Verdict: refinement(§7.G).
- Action: folded into §7.G with the glyph-specific correction above.

### 2026-10-26 — Personal-Web / VietQR invoice logo — transparent containment removes false rules

- Space Read: wide brand mark in a narrow PDF row · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · logo edges must remain clean after raster containment.
- Did: the contained VietQR PNG showed two dark horizontal bars absent from its source SVG. Regenerated the PNG with an explicit transparent resize background (`alpha: 0`); the top and bottom rows of the result were transparent, and the actual invoice PDF no longer showed the bars.
- Taught: when a transparent wide logo is fitted inside a raster box, the renderer's default padding color can become visible on an exported document. Inspect the generated image's alpha and the delivered PDF, not only the source SVG.
- Verdict: gap(§7.G).
- Action: folded into §7.G in this update.

### 2026-10-26 — Personal-Web / invoice payment brands — one PDF layout for every delivery

- Space Read: branded payment method in a financial document · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · logo and label need one repeatable row across all invoice copies.
- Did: added bank and card payment logos to the invoice brand mapping and shared PDF renderer. Kept the original method text beside the corresponding logo and checked a real served bank invoice plus its downloaded copy, rather than testing only a constructed invoice object.
- Taught: when a document has live, download, email, and messaging copies, put the layout in their common renderer and verify a delivered artifact. Otherwise a logo may appear only in one path while the other copies retain the text-only row.
- Verdict: covered(§4, §14).
- Action: journal evidence; the shared-renderer lesson is application architecture rather than a new default spacing rule.

### 2026-10-20 — Application form and shared footer — align paired controls without styling native choice inputs

- Space Read: application form and four-column footer · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · inherited 16 px row gaps and 24 px column gaps; pair controls on a shared top edge.
- Did: scoped full-width control styling to direct field children so nested radios no longer inherit text-input padding. Reserved a 56 px label region above desktop controls, with an 8 px label gap; removed that reserve when the form stacks below 768 px. Text inputs and select measured 48 px high. First/last name, street/suburb, state/postcode and email/phone pairs measured identical top coordinates at desktop widths. Choice label specificity is reset explicitly at both mobile breakpoints. Footer columns collapse from four to two at 1024 px and one at 480 px; a 240 px-high map sits beside navigation. Connected Chrome checks across four pages and five widths (320, 375, 768, 1024 and 1280 px) measured zero horizontal page overflow in all 20 cases.
- Taught: align the label region as well as the control box when helper text differs; scope generic input rules so nested radios and checkboxes retain native geometry. Reflow long footer contact content before compressing its essential text.
- Verdict: covered (§4 alignment, §8 responsive reflow, §9 target sizes).
- Action: journal only; existing rules cover this case.

### 2026-10-13 — Repository badges and skill-card artwork — intrinsic SVG sizes survive host CSS

- Space Read: GitHub README badge rows and portfolio skill cards · balanced · STEP 4 · DENSITY 5 · RIGOR 8 · web badges 24 px, wrapping gap 8 px, artwork 144 × 52 px.
- Did: GitHub rendered the generated analytics badges at 24 px while adjacent external badges were 20 px; the host's image height:auto overrode HTML height attributes. Normalized the three generated SVGs to intrinsic height 20 px with proportional widths and unchanged viewBox. On the portfolio, a shared component sets all badge images and link targets to 24 px, with an 8 px flex gap. Chrome measurements at 320 px and 390 px viewport widths found zero horizontal overflow; all loaded bridge badges were 24 px high. Changed the shared bridge artwork from self-start to self-center for both card sections. After reconnecting Chrome, both production cards measured equal left/right insets: 207 px on desktop and 91.5 px at a 390 px viewport, with the artwork still 144 × 52 px and no horizontal overflow. GitHub README readback confirmed all seven badges at 20 px and identical top coordinates within each row.
- Taught: HTML dimension attributes do not override host CSS. Normalize the delivered asset dimensions when the host owns image sizing, and use one shared layout component where the application owns CSS. Preserve image aspect ratios rather than stretching each badge to the same width.
- Verdict: covered (§3 — consistent rhythm; §4 — one owner per space and cross-axis alignment; §9 — minimum target floor; §15 — verify the rendered result).
- Action: journal only; existing guidance covers this case. Renderer regression tests and public SVG readback verified 20 px intrinsic height. Portfolio unit suite passed 404/404 locally and in a fresh source archive.

### 2026-09-25 — Gemera dashboard / mobile login card — a status line reserved *below* the last control is dead space: the card's bottom inset came out twice its top

- Space Read: web login page for a dark admin dashboard, one centred card · balanced · STEP 8 · card `max-width:380px`, padding 32 px block / 24 px inline, field groups 16 px apart, label → input 8 px, inputs and button `min-height:48px` (touch floor), input text 16 px so iOS does not zoom · DENSITY 5 · RIGOR 7 · rendered in WebKit 26.5 with Playwright's iPhone 15 Pro and iPad Pro 11 profiles.
- Did: the status line under the submit button (`#msg{min-height:20px}`, filled only on error) was reserved so an error would not shift anything. Empty, it still cost the flex `gap` (16 px) plus its own 20 px: measured on the 3× screenshot, card top → logo = 34 px, button → card bottom = 69 px. Changed to `#msg:empty{display:none}`: an element with `display:none` is not a flex item, so the gap goes with it and the bottom inset returns to the 32 px padding. The line sits below the last control, so when an error appears only the card's own bottom grows (16 + 20 px); the fields and the button do not move. Same pass: inputs and the button drew in the UA serif because form controls do not inherit `font-family`; `input,button{font:inherit}`.
- Taught: reserving space for dynamic text prevents layout shift only when something *after* the slot would move. A slot that is the last thing in its box protects nothing and instead adds its height plus one gap to the container's end inset, which reads as unbalanced padding. Reserve slots that sit above other content; collapse trailing ones when empty, and collapse them with `display:none` (or `:empty`) rather than `height:0`, so the parent's `gap` disappears with them.
- Verdict: refinement(§4 — one owner per space: a reserved-but-empty trailing slot silently becomes a second owner of the container's end inset) · covered(§9 — 48 px targets, 16 px input text).
- Action: pending pattern — first datapoint; per §15.D fold into §4 on a repeat. Verified by rendering both device profiles before and after (`bot-tele` commit for the dashboard login page, 2026-09-25).

### 2026-09-24 — CongCuDoiTen / WinForms results table with a new image column — a resize is a round trip: sizes the toolkit measured while narrow stay cached when the table widens → folded into §8.I

- Space Read: offline WinForms tool, results table (checkbox · corner-number picture · catalog no. · name · status · file · score) beside a preview and a catalog pane · balanced · rows 54 px (48 px picture + 6) · DENSITY 6 · RIGOR 8 · every row the same height unless its text truly needs more; the three text columns keep their ratio 46 : 30 : 18 at every window size from 1000×600 to 1680×940.
- Did: added a 120×48 picture column that shows at full size when the table has room, draws zoomed with a short header when it is tight, and hides below 72 px; the thresholds use the table's client width minus the vertical scrollbar, so the column does not flip when the scrollbar appears. Then drove a narrow → wide → narrow round trip at five window sizes and measured every row, including rows scrolled out of view. Two cached sizes survived: (1) rows that grew to 78 px at 1000 px kept 78 px at 1680 px where they needed the 54 px floor — `AutoResizeRows(DisplayedCellsExceptHeaders)` changed nothing, because while an autosize mode is active WinForms only caches heights set through the public API; (2) the fill columns came back as 216 · 151 · 112 px instead of 226 · 157 · 96 px at the same 1366 px, because the File column hit its minimum at 1000 px and the grid kept the adjusted working ratio. Fix: one pass 150 ms after a text column stops changing width — nudge one FillWeight up and back (the grid redistributes from the weights; now 235 · 153 · 91 → 234 · 153 · 92, ≤ 2 px of rounding), then autosize mode to None, `AutoResizeRows(AllCellsExceptHeaders)`, mode back (39 ms at 50 rows, 131 ms at 300; a drag step stays ~15 ms). Two follow-ups from an adversarial review: resetting the ratio on every resize step made window drags ~58% slower at 300 rows, so it moved into the settle pass; and the first version of that pass re-armed itself through its own width-changed events, firing every 150 ms forever (the harness waiting for an idle table timed out at 240 s) — the pass now ignores the events it raises and re-measures only when widths really moved. Hiding the picture column while it held the current cell also cleared the grid's current row (F8 and arrow keys restarted from the ends), so the current cell moves to the name cell first, keeping selection and scroll.
- Taught: a layout checked once at each size can still be wrong after the user resizes, because toolkits keep what they measured while narrow: row heights of rows that were visible, auto-sized controls that only grow, fill ratios adjusted at a minimum width. Virtualized lists on the web cache measured heights the same way. Re-measure every item, off-screen ones included, once the width settles; test the round trip, not each size; and make sure the settle pass cannot trigger itself.
- Verdict: gap(§8) — second CongCuDoiTen datapoint for "sizes stay cached across a resize" (the first was the `GrowOnly` toolbar in the entry below).
- Action: folded into §8.I (new), the §13.C Responsive checklist and anti-pattern #25 @ v2.13.0. Verified by the tool's harness, 58/58 at 1000×600, 1200×700, 1280×720, 1366×768 and 1680×940.
### 2026-09-24 — CongCuDoiTen / WinForms three-pane window (table · preview · catalog) — a label that grows with data needs its widest text reserved, and "fits?" must be measured against the slot, not the auto-sized control

- Space Read: offline WinForms tool, three panes side by side under one toolbar band · balanced · STEP 3 px control margins, 12 px outer gutter · DENSITY 6 · RIGOR 8 · pane headings and second rows must share one line across all three panes; nothing may clip or wrap at 1000×600 (minimum) … 1680×940.
- Did: measured control bounds in the running form at 1000/1366/1680/maximized instead of eyeballing. At 1680×940 every outer edge sits at x=12 / x=1652, the toolbar and both pane titles share centre y=134, second rows start at y=157, picture and catalog box end at y=790. Three dynamic-text fixes: (1) the table toolbar wrapped (42 → 80 px, table header dropped 38 px below the other panes) as soon as 2 rows were selected, because `Chọn loại tài liệu…` became `…cho 2 dòng…` (127 → 193 px) and New-Nut buttons use AutoSizeMode `GrowOnly`, so the bar stayed wrapped after the selection went back to one row; kept the label constant (count moved to the tooltip) and pinned the other counter button to the width of its widest caption (`▶ Cần xem: 999 dòng (F8)`). (2) The step strip, the name-column header and the footer count line got short variants chosen by measuring the long text against the width the parent cell allots (`TableLayoutPanel.GetColumnWidths`), not against the control's own auto-sized width. (3) A rules line measured 255 px by `TextRenderer.MeasureText` still wrapped under `MaximumSize.Width = 258`, because an AutoSize `Label` adds ~7 px around its text; the fit test now adds 8 px.
- Taught: (a) text that changes with data (counts, selection size) inside a no-wrap row must either stay constant or reserve its widest value, and `GrowOnly` autosize never gives the space back, so one transient long label breaks alignment for the rest of the session. (b) Choosing a short text variant by comparing with the control's own auto-sized width is self-referential: once short, the control shrinks and the long text never fits again; compare with the slot the container gives. (c) A text-fits check must include the host control's own padding, not just the renderer's glyph width.
- Verdict: covered(§4.C — one shared band across panes, measured) · refinement(§9.D/§14 — verify dynamic text at its widest value, and measure fit against the allotted slot including control padding).
- Action: pending pattern — first datapoint for the autosize-`GrowOnly` and self-referential-fit traps; per §15.D fold into §9.D on a repeat. Verified by the tool's harness (43/43 at 1366×768 and 1680×940) plus probes at 1000–1680 px wide. → the `GrowOnly` half repeated the same day (grid rows and fill ratios kept across a resize) and was folded into §8.I @ v2.13.0. → the widest-dynamic-text half repeated on 2026-09-27 (Quota Control free-reset caption) and was folded into §9.D @ v2.15.0.
### 2026-09-22 — PCC4SH / kho-vat-tu.xlsm bảng lịch sử hiện tại chỗ dưới bảng tồn kho và dưới tờ phiếu — "below the last filled cell" is not "below the layout"

- Space Read: Excel workbook; a button pastes a hidden history table underneath whatever the reader is looking at (stock list or a 02-VT invoice form) and pastes it away again on the next press · balanced · STEP 1 row.
- Did: placed the pasted table `last used row + 2 blank rows + 1`, where "last used" came from `Cells.Find("*")`. On the invoice sheet that landed the table on row 36 — the signer-name row, which is *inside the print area* but empty on the blank template — and collapsing the table deleted that row. Fixed by taking `max(last filled row, bottom of PageSetup.PrintArea)` as the anchor (invoice: 37 → table starts at 39). Second bug: the italic hint under the title inherited a right-aligned column A on the stock sheet, so the overflow ran left off the sheet and read as "bấm để thu gọn bảng này." (front half missing); forced `xlLeft`.
- Taught: the bottom of a form is defined by its **print/layout box**, not by its last non-empty cell — a template's reserved rows are blank by design. And overflow direction follows text alignment: a long label in a narrow left column must be left-aligned or it spills into nothing.
- Verdict: refinement(§4 — a reserved-but-empty slot still occupies space; anchor "after" on the declared box) · covered(§9/§14 — render with real data; the blank template hid both bugs, the COM run with three filled rows exposed them).
- Action: `ModKho.HienBangTaiCho` anchors on `max(Find, PrintArea)`, hint cell `HorizontalAlignment = xlLeft`; verified by running the macros through Excel COM and `CopyPicture` (PR #425). Not bumping the skill version — folding into §4 wording later if it recurs.

### 2026-09-22 — PCC4SH / kho-vat-tu.xlsm trang Tồn kho + nút quay về — a width table keyed by column letter drifts from a header list keyed by name

- Space Read: Excel workbook the warehouse staff download from the web (Rules §0.49: must mirror the web table) · balanced · STEP 1 char (Excel column units) · DENSITY 5 · RIGOR 7 · column widths by content, buttons 150×22pt in a 26pt row
- Did: the owner reported "vẫn còn mấy chỗ bị mất chữ". Measured every button caption against its box (TextRenderer vs `btn.Width`) and every cell in the first 12 rows on all 22 sheets: no caption was cut, no title clipped. Then screenshotted each sheet through Excel COM (`Range.CopyPicture`, which includes form buttons the PDF export drops) and the defect was on **Tồn kho**: the name column ("Tên nhãn hiệu và quy cách") was 14 chars wide and "ĐVT" was 50 — the `Set-Widths @{A=6;B=18;C=14;D=50;…}` table had been written for an older header order and never re-read when a column was removed, so it was off by one. Set `C=50, D=8, E=14, F=12, G=18, H=16` and re-aimed the alignment ranges the same way (names left, numbers right, ĐVT centre). Also the "◀ VỀ TỒN KHO" button on the ledger sheets was 20pt tall around 11pt bold text (26px box, 20px glyphs): raised to 22pt, still inside the 26pt row.
- Taught: a width table addressed **positionally** (column letters) next to a header list addressed **by name** is two sources of truth, and removing one header silently shifts every width after it by one column. The template looked fine empty — headers wrap, so the narrow name column still read "Tên nhãn hiệu và quy cách" on two lines — and only the *filled* download showed names truncated. The same file already had a by-name `Get-KhoColSpec` table for the other sheets; Tồn kho bypassed it. Second: measuring text-vs-box catches clipped captions but not *wrong* boxes; a screenshot of the rendered artifact with real content is the only check that sees a column that is merely too narrow for what will go in it.
- Verdict: covered(§1 — widths by content, not one number) · refinement(§14 — verify on the rendered artifact with real content; an empty template hides a narrow column)
- Action: pinned in `_kho-xlsm.test.ts` (name column ≥40, ĐVT ≤10, name widest). Switching the sheet to by-name specs is the follow-up, not done yet. No SKILL bump — §14 already says render-and-measure; the new wrinkle is only that an empty template is not the artifact.

### 2026-09-20 — spacing-skill / video giới thiệu repo (một template, hai khung 1920×1080 + 1080×1920) — an auto-margin with no slack is `0`, and a burnt-in caption is a safe area

- Space Read: title-and-panel slide deck for a 2-minute repo video, one HTML template rendered at both aspect ratios · balanced · STEP 8 · DENSITY 3 · RIGOR 7 · 64px background grid; ladder 8 → 24 (inside panels) → 64 (column gap)
- Did: three spacing bugs, each caught only by looking at the rendered artifact. (1) Titles were set `line-height:1.08`; on Vietnamese all-caps two-liners the `Ề` of "ĐỀU NHAU" collided with "PADDING" above it — the skill's own anti-pattern #15, committed while building a video that *teaches* anti-pattern #15. Raised to `1.15`. (2) The copy column's footer used `margin-top:auto`; it rendered 44px clear in the landscape build and **0px** in the portrait build, footer jammed against the subtitle — portrait made that column `flex:none`, so there was no free space for `auto` to eat. Replaced with a literal `44px`. (3) Burnt-in ASS captions (46px, `MarginV 56`) landed on top of the panels: the page reserved only 72px of block-end padding, so the caption box covered the last two lines of the SLOP panel's note and, in portrait, the `line-height 1.15` badge — the exact evidence the slide existed to show. Reserved a real band: block-end padding 72 → **184px** (landscape) and 88 → **208px** (portrait), caption `MarginV` 56/64.
- Taught: two failure modes that share one shape — *a spacing value that is computed from leftover space, or from an assumption about empty space, is not a spacing value.* `margin-top:auto` is the first: it is a claim on free space, so the identical declaration yields 44px or 0px depending on whether an ancestor happened to stretch the box, and it fails silently in the variant you did not look at. A composited overlay is the second: `env(safe-area-inset-*)` covers the notch but knows nothing about a caption, HUD, or control bar the renderer paints later, so the layout verifies clean in the browser and ships broken in the frame. Both are invisible to every check performed on the page rather than on the finished output. Third, smaller, lesson: shipping a skill's own anti-pattern inside that skill's marketing is the cheapest possible proof the rule is worth having — and it took a rendered screenshot, not a code review, to catch.
- Verdict: gap(§4.C, §8.E) · covered(§5.A — #15 fired exactly as written)
- Action: folded into §4.C (auto-margin needs slack, with the 44/0 measurement) and §8.E (composited overlays are safe areas, with the 72 → 184px measurement) @ v2.12.2, plus anti-patterns #23 and #24. Both are failure-mode warnings from real defects, hardened on first occurrence per the §15.D carve-out.

### 2026-09-09 — PCC4SH / màn Cài đặt + menu tài khoản — `w-auto` loses to the Stack, and a leading icon moves the spine

- Space Read: settings screen (PWA mobile-first, also used on desktop) · balanced · STEP 4 (inherited Tailwind v4 + PCC4SH tokens) · DENSITY 5 · RIGOR 8 · ladder 8 → 16 → 24; every tap target ≥48px and ≥12px apart (the brief's a11y floor outranks every dial)
- Did: the screen was four white cards stacked, each holding exactly one full-bleed navy 64px button, so nothing read as more or less important than anything else — textbook anti-pattern #7 (a card per group) plus #1 (uniform weight). Collapsed them into three labelled cards ("Tài khoản" / "Trên máy này" / "Thoát tài khoản") whose members are rows: 44px icon tile, title + description, then the action. Secondary actions moved to a new 48px `inline` size (`w-full sm:w-auto`) instead of the 64px full-bleed primary. Two alignment bugs surfaced only after rendering: (1) at 1280px the `inline` buttons were still 640px wide — `sm:w-auto` was set but the row is a `flex-col`, so `align-items:stretch` overrode it; `sm:self-start` fixed it to 184px. (2) the action sat at the card inset while its own description started 56px in, behind the icon tile — added `sm:pl-14` (44 + 12) so title, copy and control share one left edge (measured descLeft 554 = btnLeft 554).
- Taught: `width` is a main-axis word. In a vertical Stack the cross axis belongs to `align-items`, so every "hug your content" utility is a no-op until an `align-self` backs it — and the failure is invisible on mobile, where full-bleed happened to be the intent, then appears at the first wide breakpoint. Second: a leading icon silently defines a text column, and any control that is a sibling of the icon block re-aligns to the container inset instead. The two edges are 56px apart, which reads as sloppy rather than as a deliberate outdent.
- Verdict: gap(§4.C)
- Action: folded into §4.C @ v2.11.0 — both bullets. Visible-misalignment failure modes caught on first render, so hardened on first occurrence per the §15.D carve-out.
- Follow-up (same day, after the owner asked for a different look): the row/button split was dropped entirely for the **whole row as the tap target** — 64px rows carrying icon tile, one-line label and a chevron, with the long explanation moved to a note at the foot of the group. Measured 341×65px per target versus 279×48px before, ~1.7× the area, and the §4.C indent problem stopped existing because there is no separate control to align. Kept both §4.C bullets: the `align-self` trap is general, and the measurement stands. Added the row-as-target rule to §10.B @ v2.12.0.


### 2026-09-05 — PCC4SH / Mẫu 02-VT print margins — the page margin box is also the browser's header/footer canvas

- Space Read: printed A4 accounting form · balanced · STEP 4 · RIGOR 8 · paper margin must stay ~10mm, but nothing may print inside it
- Did: the user saw `11:52 5/9/26 · Hệ thống quản lý công trình` across the top of every printed slip and the page URL across the bottom. Those are Chrome's own header/footer, drawn **inside the `@page` margin box** — not content, so no selector reaches them. Moved the slip to a named page `@page phieu-mot-trang { margin: 0 }` and put the 10mm back as `padding` on the print root (`main[data-print-page='phieu-kho']`). Kept the default `@page { margin: 10mm }` for the multi-page reports.
- Taught: `@page` margin is doing **two** jobs — paper whitespace *and* the browser chrome's canvas. Zeroing it is the only CSS lever that removes the chrome, and the whitespace then has to be re-created as padding on the content. The catch that decides where you can apply it: **body/root padding is not per-page.** Left/right padding repeats on every sheet, but top/bottom lands only on the first and last page — so a multi-page document with `margin: 0` prints its middle pages edge-to-edge and the printer's hardware margin clips the top and bottom rows. Safe for a one-page form, a defect for a long report. Scope the named page accordingly, and prefer the failure that adds whitespace (named page ignored ⇒ 10mm margin + 10mm padding) over the one that removes it.
- Verdict: gap(§12)
- Action: folded into §12 @ v2.10.0 — added the print-margin dual-role rule and anti-pattern #22. A user-visible defect with no selector-based fix, so hardened on first occurrence per §15.D's failure-mode carve-out.

### 2026-09-05 — PCC4SH / Mẫu 02-VT slip signature row — bottom-aligned boxes ≠ bottom-aligned text → folded into §4.C

- Space Read: printed accounting form, 4-column signature block · balanced · STEP 4 · DENSITY 4 · RIGOR 8 · four signer names must land on one baseline; the gap above them is hand-signing space
- Did: signature row was a 4-track grid, each column `flex-col` with `margin-top:auto` on the name. Two columns held `<input class="mau02vt-input">` (`min-height:44px`, `padding:.3rem .2rem`), two held a bare `<span>` (~22px, line-height 1.3 × 1.05rem). Both flush at the bottom, yet the input text sat ~11px higher — the user rejected it on sight. Fix: `.mau02vt-signature-name { min-height:44px; padding:.3rem .2rem; text-align:center }` on **all four**, plus `span.mau02vt-signature-name { display:flex; align-items:center; justify-content:center }`. Print keeps only the spans, so `@media print` resets `min-height:0; padding:0`.
- Taught: `margin-top:auto` bottom-aligns the **box**; the reader sees the **text**. Any row mixing an editable control with static text inherits the control's touch-target `min-height` (44/48px) as an alignment constraint — the control centers its text inside that tall box, the span fills its short one. Invisible until the two sit side by side. The a11y floor (§9) silently authored a layout rule.
- Verdict: gap(§4.C)
- Action: folded into §4.C @ v2.9.1 — added the mixed-control/text bullet and anti-pattern #21. A visible misalignment the user caught on first render → hardened on first occurrence, per the §15.D carve-out for failure-mode warnings.

### 2026-09-01 — PCC4SH / shell taskbar — a centered clock needs balanced grid tracks and a compact mobile face

- Space Read: authenticated app shell header · balanced · STEP 8 (Tailwind 4px utilities, 8px layout rhythm) · DENSITY 4 · RIGOR 8 · title/control groups stay at the edges while the clock owns the center track
- Did: changed the header row from one flex line to `grid-template-columns: minmax(0,1fr) auto minmax(0,1fr)` with `gap-2` (8px) below `sm` and `gap-3` (12px) from `sm` upward. Measured the built CSS at 320px: header inner row 288px after 16px side padding, clock 65.86px, clock center delta **−0.0078px**, edge overlap **0px**; the clock keeps only `HH:mm` visually while its DOM/accessible label retains seconds. Measured the desktop shell at 1440px with the 368px navigation rail: taskbar content center x=904, clock center x=904, delta **0px**, overlap **0px**, inner row 1040px.
- Taught: the first symmetric grid was mathematically centered but left only 92px per side at 320px while the sync icon + avatar cluster needed 104px, creating a 4px collision. A responsive clock face is the smallest change that preserves the center track, the existing controls, and the 48px touch floor; keep the full seconds display where the side groups have room.
- Verdict: covered
- Action: none

### 2026-08-30 — PCC4SH / login screen — unlayered critical CSS beats `@layer utilities` → folded into §12

- Space Read: `auth form · balanced · STEP 4 (Tailwind inherited) · DENSITY 4 · RIGOR 8 · label↔input 8 < field↔field 20 < group↔group 32`
- Did: user reported the login field's text "starts small, then grows a moment later". Measured by disabling the built stylesheet in the live page: field `13.33px` (UA default for `<input>`; box 22px tall) vs `22px` with CSS (box 60px) — the only element on the screen whose size visibly changes, because the UA sheet renders body text at 16px but form controls at ~13.3px. Fixed delivery two ways: `experimental.inlineCss` (production; CSS ships inside the HTML, no render-blocking round trip) plus a two-line critical `<style>` in the root layout for dev/stale-cache/404-chunk paths. Then rebuilt the screen's ladder: dropped a stray `my-auto` on the `<h1>` that fought the action block's `mt-auto` for the leftover height, so two sibling gaps had been landing at a *random* 46px/47px; now a fixed 32px each. Field internals `gap-1.5` (6px, off a 4-grid) → `gap-2` (8px). Repo-wide: 84 half-step spacing utilities snapped onto the grid, and 153 ad-hoc `text-[…rem]` magic sizes folded into named tokens so one type scale remains.
- Taught: **the critical block itself was the regression.** Written unlayered, `input,button,select,textarea{font:inherit}` outranked `.text-input{font-size:1.375rem}` — Tailwind v4 puts utilities in `@layer utilities`, and layer order is resolved *before* specificity, so a bare element selector wins over a class. Field silently rendered 18px instead of 22px with the class still on the element, the rule still in the stylesheet, and all 901 tests green. Wrapping it in `@layer base { … }` restored 22px while keeping the 18px floor when the stylesheet is missing. Second, smaller lesson: because only `<input>` moves visibly, users describe late-CSS as a *field* bug, so the hunt starts in the wrong component.
- Verdict: gap(§12)
- Action: folded into §12 @ v2.9.0 — added the unlayered-CSS rule + the "only inputs visibly resize" note, and anti-pattern #20. A visible, silent, green-tests failure mode → hardened on first occurrence (§15.D's wait-for-a-repeat gates default changes, not failure-mode warnings).

### Template

```text
### YYYY-MM-DD — <project / surface> — <one-line lesson>
- Space Read: <surface · airy|balanced|packed · STEP · DENSITY · RIGOR · the ratio that mattered>
- Did: <the change + the real numbers>
- Taught: <what the situation revealed>
- Verdict: covered | gap(§n) | refinement(§n)
- Action: none | folded into §n @ vX.Y.Z | pending pattern
```

## Entries

<!-- newest first -->

### 2026-11-26 — Minh Spark Office / MOS certification studio — split master-detail workbench with an app-tinted masthead and a 68 px inline task spine

- Space Read: `mos-certification-studio · balanced · STEP 8 (4px local inside dense control & task rows) · DENSITY 6 · RIGOR 8 · committed Office-tinted masthead + 304px syllabus rail + 1fr stage so all 5 exam sets, 4 drill modes, and 7 projects fit one desktop viewport`
- Did: replaced the vertical stack of full-width dashboard cards with a two-zone studio on `container: mos-page / inline-size`: (1) an app-tinted masthead (`238.2px` high) housing the 3-app dock, `MOS 365/2019/2016` + `Associate/Expert` switches, and a linear `0 → 700 → 1000` Certiport ruler; (2) an asymmetric `304px` + `minmax(0, 1fr)` split (`gap: 16px`) holding the 5-exam syllabus rail + 2×2 hairline drill grid (`670px` high) beside a tabbed stage (`Cấu trúc dự án | Miền kỹ năng | Phiếu điểm`). Expandable project rows indent their inline 5-task blueprint by `padding-inline-start: 68px` (`20px` row inset + `36px` project badge + `12px` gap) so `T1..T5` lock onto the project title's text spine (`§4.C`), dropping to `16px` below `680cqi`. Flush hairline items inside `overflow: hidden` panels pull focus rings inward (`outline-offset: -2px; z-index: 2`). Verified in Chromium across Light/Dark themes and Word/Excel/PowerPoint palettes: `0` of `488` elements overflowed `272px` at `320×800`, `0` overflow at `390×844` (`342px` net), `1440×960`, and `2014×1266`.
- Taught: moving 5 peer exam sets into a fixed `304px` vertical syllabus rail and switching secondary panels (`domains`, `history`) via stage sub-tabs cuts page height nearly in half (`~1980px` → single-screen studio at `1440×960` when collapsed) while giving every exam title full horizontal legibility. Below `980cqi`, converting that rail list into a `gap: 1px` multi-column hairline grid keeps the exam switcher compact above the stage without duplicating markup.
- Verdict: covered (§4.C leading-icon spine, §6.F separation ladder, §8.C container queries, §9.D 320px reflow, §9.E focus indicator budget).
- Action: journal measurement evidence; existing rules cover these methods.

### 2026-11-25 — Release notes dialog — preserve reading width and close target size

- Space Read: informational dialog · balanced · STEP 4 · DENSITY 4 · RIGOR 7 · 44 × 44 px targets and a scrollable reading area at 320 CSS px.
- Did: replaced 20% horizontal offsets and clipped overflow with 16 px viewport gutters at the default root size, a 34 rem width cap, and vertical scrolling. At 320 CSS px the CSS sizing calculation gives 192 → 288 px for the outer box and 144 → 254 px for the content, before any scrollbar. DOM tests confirmed the 44 px minimum in both axes on all three release controls, up from 8 px page dots and 20 px arrows. Live browser reflow was unavailable.
- Taught: give narrow dialogs a fixed gutter at the default text size, then cap the reading width on large screens. Let content scroll and allocate room for the focus outline.
- Verdict: covered (§8.B, §9.A, §9.D, §9.E).
- Follow-up: a two-page release dialog on STEP 8 used 3 rem minimum width and height for all three controls. The production stylesheet parsed with both axes set to that token, equivalent to 48 × 48 CSS px at the default root size. The 16 px gutter and inset leave 254 CSS px of reading width at 320 CSS px before any scrollbar. The DOM check covered switching both ways without losing the controls. Live reflow was unavailable.
- Action: journal measurements only.

### 2026-11-22 — Menu bar launch page — verify the phone headline against the inner width

- Space Read: marketing hero · airy · STEP 8 · DENSITY 2 · RIGOR 5 · 16 px phone gutters and tile gaps with 64–96 px section padding.
- Did: started from an empty page and used one page gutter and one grid gap as the owners of horizontal space. At 320 CSS px, the declared 16 px gutters leave a 288 px headline column. Core Text measured the widest line of a feasible two-line wrap at 220.8 px using the 39 px semibold system face and the declared tracking. The same measurement passed at 390, 640, 1024, and 1440 px using their corresponding type and column widths. Column widths were calculated from the CSS. The result is a font-metric check, with browser reflow and zoom still unverified.
- Taught: check a meaningful line break against the column after gutters and grid gaps, including the breakpoint where the hero first splits into two columns. Let the content determine height.
- Verdict: covered (§8.B, §9.D).
- Action: journal measurements only.

### 2026-11-07 — Spreadsheet editor workbench — own the toolbar chrome once and size dense ribbons to the viewport
- Space Read: web spreadsheet editor at 1440×900 · packed · STEP 4 · DENSITY 8 · RIGOR 8 · 6px inside ribbon groups, 8px between groups, one chrome owner per horizontal band.
- Did: at 1440×900, the host app's .editor-top overflowed horizontally (scrollWidth 1454 vs clientWidth 1440) and wrapped .save-pill into two lines (39×36px), .ribbon-body overflowed on wide tabs (scrollWidth 1702 vs 1440), and the embedded spreadsheet engine rendered a second internal 62px toolbar header beneath the host ribbon, pushing the grid top down to y=267px (633px canvas height). Disabled the engine's duplicate header (header: false, toolbar: false), added a single 31px formula bar row, gave .save-pill and .topbar-right white-space: nowrap; flex-shrink: 0 with compact padding (48px topbar), and tightened .ribbon.sheet group padding (4px 8px) and button padding (4px 6px, 86px ribbon body). Re-measured in Chromium at 1440×900 across all 12 ribbon tabs: .editor-top 1440/1440px, .save-pill single-line 66×27px, .ribbon-body 1440/1440px (nyTabOverflow: false), and .sheet-container top 200px (672px canvas height).
- Taught: embedding a third-party editor canvas with its own default toolbar under an application ribbon creates two competing toolbar owners and steals vertical canvas height. Turn off the embedded chrome and expose one formula/coordinate strip owned by the host layout; in a multi-tab dense ribbon, measure scrollWidth === clientWidth across every tab, not only the default tab.
- Verdict: covered (§4.A one owner per space, §6.B packed workbench density, §9.D no-wrap pill integrity, §14 verify every state).
- Action: journal measurement evidence; existing rules cover this case.

### 2026-11-02 — Embedded operations dashboard — reserve space for related work without compressing the primary pane
- Space Read: operations dashboard with agent review and communication · packed · STEP 4 · DENSITY 8 · RIGOR 8 · 8px inside groups, 16px between panels.
- Did: at 1440×1000, replaced a 1132px-wide, 705px-high agent-only split with 744px and 372px columns separated by 16px; the agent split is 550px high and the three-machine strip 63px high. Folded secondary replay controls and the composer behind explicit actions, and limited the initial communication history to four expandable records. Kept numeric cards two-up on mobile. At 320px the nested workspace's implicit auto grid produced 360px content width; an explicit minmax(0, 1fr) track removed the overflow. Verified no horizontal overflow at 320, 390, 760, 1024, 1350 and 1440px, including the expanded composer, mobile detail and text-spacing overrides.
- Taught: when embedding a second task surface, give the parent a deliberate flow/grid instead of appending to a flex-filling split. Apply shrinking tracks at each nested grid boundary; a zero-minimum outer column cannot constrain an inner implicit auto track. Keep collapsible control state in application state so live updates preserve edits and disclosure state.
- Verdict: covered (§3.A, §4.A, §8.B, §9.C–D).
- Action: recorded verified measurements; existing guidance covers the method, no new spacing rule or version change.

### 2026-09-27 — Quota Control / plan expiry corner in the card header — a second column can share the title's baseline only through the title's line box
- Space Read: desktop tray popup, 320px, account card header: brand mark, name (14px semibold) and plan badge (11px) on row 1, email (11px) on row 2 on the name's text spine; the owner asked for the plan's paid period in the empty right corner beside them · packed · STEP 4 · DENSITY 7 · RIGOR 8 · the corner's two lines must sit on the title row's and the email row's baselines, and the owner's 23-character email must stay whole.
- Did: made the header a two-column grid (`minmax(0, 1fr) auto`) and gave the corner `grid-row: 1 / span 2` with `grid-template-rows: subgrid`, so its lines take exactly the heights of the title row and the email row. Line 2 met the email at once (both text tops at 227.39px). Line 1, `align-self: center` at the plan size, sat 2.00px above the plan badge (box tops 210.5px vs 212.5px at the same font size), because the badge rides the 14px name's baseline while the corner was a centered 11px box. `align-self: baseline` could not help: the title row is a flex container whose first item is the icon, so its baseline is not the text's. Fix: the corner's first line gets `font-size` of the name (the line box's strut) and the words sit inside it as an inline span at the plan size, the same structure as name + badge, so both line boxes are centered in the same row: text tops then matched to 0.00px (211.52 = 211.52, and 194.72 = 194.72 in English, light theme). A first attempt with a zero-width `::before` character failed for an unrelated reason (the escape was mangled into U+0080 on the way to the file and drew a tofu box); the line-box strut needs no generated content. Width: measured every wording at its widest combination before choosing (§9.D): `Hết kỳ T7 17/10` / `Khoảng T4 30/09` made the column 98–105px and cut `buidangminh23@gmail.com` by 2–9px; `tới T7 17/10` / `tới ~T4 30/09` (worst `tới ~CN 31/12`, 74.7px; English drops the verb, worst `~23 hours left`, 74.1px) keeps the column at 77.6–95.5px and the email whole with ≥9px to spare.
- Taught: baseline alignment does not cross container boundaries. Text placed in another grid column than the text it must line up with (a meta corner beside a heading, a price beside a product name) gets the other column's baseline only if its line box is built the same way: give its container the reference text's font size as the strut and nest the smaller text inline, then center both line boxes in the same row. Use `subgrid` so a multi-line side block shares the sibling column's row heights instead of guessing them. Prefer the structural strut over an invisible generated character: it survives escaping, copy-paste and fonts without that glyph.
- Verdict: refinement(§4.C — cross-column baseline via a line-box strut and subgrid rows) · covered(§9.D — the widest-value rule from v2.15.0 picked the wording before it shipped).
- Action: pending pattern — first datapoint; per §15.D fold into §4.C on a repeat. quota-control branch `claude/plan-term` (commit follows); verified in Chromium at 320px, Vietnamese and English 12-hour, dark and light.

### 2026-09-27 — Quota Control / free-reset countdown row — a caption that fits in one locale overflows in another, and the ellipsis cuts the part that names the clock → folded into §9.D @ v2.15.0
- Space Read: desktop tray popup, fixed 320px wide, a Codex account card gaining a "next free reset" row · packed · STEP 4 · DENSITY 7 · RIGOR 8 · metric captions are 10px, one line, `white-space:nowrap` + ellipsis, right-aligned in a 256px slot (card and row insets taken off the 320); the time must never lose its zone.
- Did: the caption carried an estimated time, the day, a GMT offset and the announcement's own day word. Language, 12/24-hour clock and time zone all come from the viewer's machine, so I measured every combination the data can produce instead of the one on my screen: Vietnamese 24-hour fitted at 244px, but Vietnamese 12-hour (260px), a half-hour zone `GMT+5:30` (258px) and English (296–298px) overflowed the 256px slot. Three shorter wordings still reached 257–271px at their worst combination. The ellipsis would have cut the tail, which is the offset: the one piece that says which clock the time is in. Split the caption into two lines by meaning, time and zone (`Khoảng 9:06 · T2 28/09 · GMT+7`) and the announcer's day word (`“Ngày mai” theo giờ Mỹ`). Re-measured with clones of the live caption at the worst combination: time line 197.5px (VI) and 210.5px (EN, `Around 12:48 PM · Wed, Sep 30 · GMT+5:30`), day line 149.5px (EN), and the longest caption in the same row family (the "possible reset" line) 237.9px, all inside 256. The row went from one caption line to two (57px row), and no spacing value changed.
- Taught: a no-wrap caption assembled from parts the viewer's settings choose (language, 12/24-hour clock, time zone, date order, currency) has no single width. Its width is the sum of each part's widest form, and the developer's own combination is rarely the widest. Enumerate the widest form of every part and measure that string at the narrowest slot. When it does not fit and the tail carries meaning (an offset, a unit, a status), splitting the text into lines by meaning beats shortening words until one combination happens to fit, and beats an ellipsis that removes the meaning.
- Verdict: refinement(§9.D — verify no-wrap text at its widest dynamic value) — second datapoint after the 2026-09-24 CongCuDoiTen toolbar label (`…cho 2 dòng…`, 127 → 193px).
- Action: folded into §9.D, anti-pattern #27 and a §13.C Responsive item @ v2.15.0. Verified by vitest (25 files, 275 tests), by measuring in Chromium at 320px in Vietnamese and English 12-hour, light and dark, and live in an isolated Tauri debug build on Windows.

### 2026-09-26 — Quota Control / Benchmark scan status beside its button — renaming a `flex:none` button moves its neighbour's wrap point; put the break at the seam between the two facts
- Space Read: desktop tray popup (320px), a status row: two facts ("1.284 tệp nhật ký" scanned · "7 phút trước") in a `flex: 1 1 auto; min-width: 0` text column beside a `flex:none` small button, 10px gap, row 284px between 8px paddings · packed · STEP 4 · DENSITY 8 · RIGOR 8 · the wrap must never split a number from its unit
- Did: the owner asked to rename the button "Đọc lại" to "Quét lại nhật ký". Measured with clones of the live row: the button grew 58 → 105px, so the text column shrank 200 → 153px. As one string the status wrapped "Đã quét 1.284 tệp nhật ký · 7 " / "phút trước", splitting "7" from "phút"; the old label had already stranded "trước" ("… · 7 phút " / "trước"). Split the catalog entry into two (files, age) and joined them with a `<br>`: "Đã quét 1.284 tệp nhật ký" / "7 phút trước". The row stays 30px (2 × 14.85px lines, the 22px button centred) and no spacing value changed. The same pass added a fetch-time + "Làm mới" row to four public boards on the unchanged `.uc-insight-status` class; "Tải 2 giờ 3 phút trước" fits one line beside the 66px button.
- Taught: a label change on a `flex:none` control is a spacing change for the flexible item next to it, because every pixel the label gains comes out of the neighbour's measure and moves its wrap point. When a two-fact sentence wraps anyway at the narrowest width, choose the break in the markup at the seam between the facts instead of leaving it wherever the column ends; the number↔unit atom stays whole at every width and the "·" separator disappears instead of dangling at a line end.
- Verdict: covered(§6 intra-item atoms — number↔unit is one unit; §4.E — make the wrap deterministic by forcing the break)
- Action: none. quota-control 8a8cfc4.

### 2026-09-26 — Quota Control / Codex "Lượt đặt lại hạn mức" row — an action for one row hangs under its value and reuses the row's inset as the tie
- Space Read: desktop tray popup (320px), a text row ("Lượt đặt lại hạn mức · ● 2 khả dụng") that gains a "Dùng 1 lượt" button acting on that row alone · packed · STEP 4 · DENSITY 7 · RIGOR 7 · the button must read as belonging to that value, not as a new row or a card footer
- Did: put the button on its own right-aligned line (`.uc-row-action { display:flex; justify-content:flex-end; padding: 0 var(--uc-pad-x) var(--uc-text-row-pad) }`) inside the same row host, with no top padding. The row's existing 6px bottom inset is therefore the only value→button gap. Measured in the preview: value bottom to button top 6.00px; right edges 308 = 308; button 22px tall; 6px under the button before the card's caret.
- Taught: an action scoped to one row reads as that row's when it sits in the row's own box and its gap is the row inset (intra-item), not a new stack item with its own margin. Right-aligning it to the value's edge ties it to the number it changes.
- Verdict: covered(§6.B proximity ladder; §3.A single owner — the row inset is the only owner of the value→button gap)
- Action: none. quota-control 11f006f.

### 2026-09-26 — Quota Control / Windows taskbar strip beside a Windhawk tray island — docking into OS chrome: the host's measured geometry is the scale
- Space Read: OS chrome (Windows 11 taskbar restyled by Windhawk into centered islands) · packed · STEP 4 (the host's) · DENSITY 8 · RIGOR 9 · the strip must read as a sibling island of the tray: same inter-island gap, top, height, radius and fill
- Did: measured the host through UI Automation and pixel scans:
  - islands 48px tall at y 4–52 in a 56px bar;
  - 4px between the apps island and the tray island;
  - a ≈4px corner radius, antialiased over 4 rows;
  - a fill of ≈#23293D with a 2-level vertical gradient.
  Then drew the strip as its own island 4pt after the tray:
  - height taken from the TaskbarFrame element;
  - 6pt inner padding (the content keeps its own 6pt, so 12px from edge to glyph, beside the tray's ≈16px);
  - antialiased 4pt corners;
  - a flat fill sampled with GetPixel in the island's top padding, above the buttons.
  Verified live: the tray ends at 1284 and the strip starts at 1288 (a 4px gap); both span rows 1028–1075; the fill is within 2 levels; the corner antialiasing rows match.
- Taught:
  (a) when docking into a layout system that exposes no tokens (OS chrome, a third-party skin), §0.A's detect-and-conform means *measure*: take gap, height, radius and fill from the host's pixels and reuse them exactly instead of applying our own STEP;
  (b) sample a host's fill where no interactive state can tint it (padding outside any button), never on a hoverable sliver;
  (c) read gaps on straight-edge rows, because corner rows read 1–3px wider through the radius.
- Verdict: refinement(§0.A — "existing scale / tokens" assumes tokens you can read; a host you can only measure has none)
- Action: pending pattern — single datapoint; per §15.D fold into §0.A on a repeat. quota-control 93decc6.

### 2026-09-26 — Quota Control / bounded metric row — a caption tied to one line gets its own 2px stack; pulling the row gap back with a negative margin is two owners
- Space Read: desktop tray popup (320px), a bounded metric row (label · meter · headline and countdown) gaining an exact restore-time caption under the countdown · packed · STEP 4 · DENSITY 7 · RIGOR 7 · the caption is intra-item (it belongs to the countdown) inside a 4px inter-item row stack, and it shares the countdown's right edge
- Did:
  - 14f5600 first shipped `margin-top: calc(2px - var(--uc-row-gap))` on the caption. That gives exactly 2px in both densities, but with two owners (the row gap of 4 plus a margin of −2).
  - f6e5706 wraps the countdown and the caption in `.uc-row-readout { display:flex; flex-direction:column; gap:2px }`. The caption is 10px, right-aligned, `--uc-tertiary`.
  - Measured in the preview: meter to readout 4px, countdown to caption 2.00px, right edges 308 = 308; contrast ≈4.8:1 light and ≈4.75:1 dark.
  - In compact density the row gap is 3px against the caption's 2px: 1.5×, the ladder's floor.
- Taught: a sub-caption attached to one line is intra-item space inside an inter-item stack. The tempting fix is to pull the parent gap back with a negative margin written against the gap token. It measures right, but it is a sum of two owners and drifts as soon as the gap token changes shape (a clamp, a density rung). Group the pair in its own stack instead.
- Verdict: covered(§3.A single-owner law; §6.B proximity ladder)
- Action: none — §3.A already forbids the sum ("8 here plus 8 there"); the self-correction is the datapoint. quota-control 14f5600 → f6e5706.

### 2026-09-26 — Quota Control / dashboard tab bar — a switch added to an existing bar takes the bar's metrics; nested padded shapes keep concentric radii; fixed chrome outside a scroller loses the scrollbar's width on its right edge
- Space Read: desktop tray popup (320px), a new two-tab switch ("Hạn mức" | "Token") above a stack of cards, where the Token tab holds a card with its own capsule period picker · balanced · STEP 4 (inherited popup tokens: 14px inline inset, 44px top bar, 28px bar controls) · DENSITY 6 · RIGOR 8 · the switch must read as navigation rather than a second filter, and its left edge must sit on the cards' 14px spine.
- Did: put the tab bar in the top-bar slot the other screens already use, with the same class (`.uc-topbar`: 44px, 14px inline inset, translucent bar, 0.5px bottom rule) instead of new bar CSS, and sized the switch to the bars' 28px control height (the top bar's circle buttons, the footer's Options pill): 2px track padding + 24px segments, 2px between segments, 12px labels. Measured in the preview: bar 44px, switch 28px at y=7.5 (centred in the 43px above the rule), segments 143×24 at x=16 and x=161, switch x=14 → 306, first card x=14. Radii: segment 6px (`--uc-control-radius`), track 8px = 6 + 2 padding, so the 2px band between the curves stays even round the corners. To keep it from reading as the in-card period picker (capsule, 11px), the tab switch is a rounded rectangle in the bar and the picker stays a capsule in the card. The first render left-aligned both labels, because the reset's `button { text-align: inherit }` reached them; segments are now `inline-flex` with `justify-content: center`. The right edge does not share the spine while the list scrolls: the switch ends at 306px and the cards at 298px, because the scroller's classic 8px scrollbar takes layout width and the bar sits outside the scroller. The footer's Options pill already had the same offset, so the bar stays consistent with it rather than changing every screen's inset.
- Taught: (a) a control added to an existing bar should take that bar's control metrics (height and inset), which keeps the new bar in the same rhythm as the old ones; (b) nested rounded shapes separated by padding need `outer radius = inner radius + padding`, or the band between them thickens or thins at the corners; (c) fixed chrome outside a scroll container shares the content's left edge but not its right edge whenever a classic (non-overlay) scrollbar appears, so decide it deliberately: `scrollbar-gutter: stable` plus an inline-end inset reduced by the scrollbar's width keeps both edges where the engine supports it.
- Verdict: covered(§0.A detect-and-conform; §4.E centring text in its box) · gap(§4 — concentric radii for nested padded shapes; right-edge divergence between fixed chrome and a scrolling region)
- Action: pending pattern — first datapoint for both gaps; per §15.D fold on a repeat. quota-control commit 686cb6a.

### 2026-09-26 — Quota Control / card header — the account's email moves to a line of its own on the title's text spine (covered)
- Space Read: desktop tray popup, provider card header (mark · title · plan · controls) · packed · STEP 4 · DENSITY 7 · RIGOR 8 · the first line must keep its 26px row (22px controls + 2/2 padding) so cards with and without an email still line up.
- Did: the owner wanted the email out of "Claude · nhhai1234@gma…" (cut at 20 characters beside "Pro"), placed "under the plan". The header became a column: the unchanged row (mark · "Claude" · plan · share button) plus an email line (plan-size 11px, secondary color, `padding-inline-start: calc(10px + var(--uc-header-icon) + 5px)`, i.e. the row's inset + the mark + the row gap). Measured at 320px: the row stays 26px (same as a card with no email), the email's ink starts at 59px, exactly the name's left edge, 3.9px below the name's ink; the email line to the card is about 8px (2px bottom padding + half-leading + the 4px header-card gap), so the email reads as part of the title. A long email truncates with an ellipsis, with a hover tooltip. Rejected `flex-wrap: wrap` on the row itself: lines are broken before shrinking, so a long title would jump to a new line instead of truncating.
- Taught: nothing new. §4.C already says a leading icon opens a text column that the row's secondary content should share, and §6.B's proximity ladder decides the gaps (tight inside the title unit, wider to the card).
- Verdict: covered(§4.C, §6.B)
- Action: none. quota-control commit 6e00280.

### 2026-09-26 — Quota Control / dashboard card header — a `flex:none` title starves the plan badge beside it → folded into §4.C @ v2.14.0
- Space Read: desktop tray popup, provider card header (mark · title · plan badge · controls) · packed · STEP 4 · DENSITY 7 · RIGOR 8 · the title slot is 209px of a 284px header at the popup's 320px width
- Did: account cards will be named by email, so measured a title "Claude · minh.spark.personal@gmail.com": `.uc-section-name` was `flex:none; white-space:nowrap` inside `.uc-section-titles { overflow:hidden }`, so the 283px title was cut at the slot edge with no ellipsis, and the plan badge ("Max 5x", 38px) was squeezed to 0px, hiding the one thing that told two accounts apart. Fix: the name is `flex:0 1 auto; min-width:0; overflow:hidden; text-overflow:ellipsis`, and the plan is `flex:none; max-width:9em`. Measured after: the title truncates at 166.3px, the plan keeps 37.8px, the slot no longer overflows, and short titles are unchanged ("Claude · Công ty" 112.3px + "Max 5x"). A hover tooltip shows the full title only while it is truncated (`scrollWidth > clientWidth`). quota-control commit 8f90cc3.
- Taught: the same lesson as the add-account row earlier today, from the other side. There the shrinkable button clipped; here the unshrinkable title starved its badge. In both cases nobody had decided which item yields. Decide it explicitly: long tail-tolerant text truncates, short fixed-meaning items keep their size.
- Verdict: refinement(§4.C) — second datapoint of the same pattern within a day, on a different surface
- Action: folded into §4.C @ v2.14.0 with anti-pattern #26 and a §13.C checklist item.

### 2026-09-26 — Quota Control / dashboard add-account row — a button that allows `min-width: 0` beside a flexible label is the item that gets squeezed and clipped → folded into §4.C @ v2.14.0
- Space Read: desktop tray popup, a one-line prompt row on the dashboard · packed · STEP 4 · DENSITY 7 · RIGOR 8 · label plus a prominent 22px button in the popup's list row (padding 9/12, gap 10) inside a 284px card; mouse-driven, so the AA 24px floor applies through its spacing exception
- Did: reused `.uc-list-row` for a new "no accounts" row: `.uc-list-text` (`flex: 1 1 auto; min-width: 0`) holding a 14px/600 title, then an `is-small` prominent button. Measured at the popup's 320px width: with "Chưa có tài khoản để xem hạn mức" the title took 170.8px on two lines (row 53px) and the button was squeezed to 79.2px, below its roughly 102px label, because `.uc-button` sets `min-width: 0` so full-width buttons can truncate. Fix: `.uc-list-row > .uc-button { flex: none; }` plus a shorter label ("Chưa có tài khoản"): title 147.3px on one 17.5px line, button 102.7px with `scrollWidth ≤ clientWidth`, row 40px = 9 + 22 + 9, title and button centres 0px apart. Same pass, no change needed: the sign-in waiting card's two split buttons measured 130px each with an 8px gap, and the longer label "Mở lại trang đăng nhập" fits its 128px content box exactly.
- Taught: flex shrink is shared by every item whose minimum can shrink. A component that opts into `min-width: 0` everywhere (to truncate inside full-width stacks) becomes shrinkable in every row it is dropped into, and it is the one that fails: the label wraps gracefully, the button clips its own text. In a label + action row, the content-sized action must be `flex: none` and only the label column (`min-width: 0`, wrapping) yields. This is the dual of anti-pattern #18: there a `shrink-0` child overflows a slot that is too narrow; here a shrinkable child is cut inside a slot that is wide enough.
- Verdict: refinement(§5.E — the inline floor also needs a "does not shrink" guarantee for content-sized actions) · covered(§9 — the 22px-tall target passes through the 24px spacing exception, 10px from the nearest target)
- Action: folded into §4.C @ v2.14.0 on its repeat the same day (the card-header entry above), with anti-pattern #26. Measured in the 320px dev popup (Vite + fixtures); the other new cards were checked in the live Windows popup. quota-control commit 20d9f62.

### 2026-08-17 — PCC4SH / login screen — a lockup is centred by its box, not by its ink → folded into §4.E
- Space Read: login-form · balanced · STEP 4 (Tailwind inherited) · DENSITY 4 · RIGOR 6 · one 400px measure for fields and buttons alike; the logo group must shrink to its rendered text before centring means anything
- Did: two edits on `apps/web`. (1) `Logo.tsx` — the company name's two parts became `block` spans for the `surface` tone, so the span's `max-content` equals its longer line (205.6px) instead of the whole name on one line. The lockup went from filling the column to shrink-wrapping at 321.6px. Measured left/right gaps before → after: 375px wide `0/21.4` → `10.7/10.7`; 674px wide `0/126.4` → `63.2/63.2`; 360px `3.2/3.2`; 320px still wraps (the existing `min-[360px]` breakpoint already concedes that) with no h-scroll. (2) `dang-nhap/page.tsx` — the button column was `w-full` (448px) against a `max-w-[400px]` field column, **24px proud each side** at 674px and matching only by accident on phones where both hit the viewport cap; both now read one `FORM_COLUMN` constant, re-measured identical at `137 → 537`.
- Taught: §4.E lists four centring strategies but assumes the item's box *is* its content. When `max-content` exceeds the container the item is clamped to the container, the text wraps inside it, and the trailing dead space becomes pure offset — `align-items:center` then centres a box wider than anything it paints. The failure is invisible on a phone (leftover ≈ 10px reads as a rendering quirk) and screams on a laptop (63px), so the usual mobile-first check certifies it as fine. It is a *sizing* bug wearing an alignment costume: no nudge, `justify-*` or `text-align` fixes it, because every one of them still operates on the oversized box. Sibling columns that must share a measure have the same shape — two literals of the same width match by luck until one viewport separates them.
- Verdict: gap(§4.E)
- Action: folded into §4.E @ v2.8.0 — also added anti-pattern #19. Hardened on first occurrence: a visible, measurable rendering bug rather than a baseline-default change, same precedent as §9.D @ v2.2.1 and §5.E @ v2.7.0.

### 2026-08-13 — Personal-Web / checkout method list — a fixed-width icon rail overflows onto its own label → folded into §5.E
- Space Read: payment-method-list (modal) · balanced · STEP 8 (Tailwind inherited) · DENSITY 5 · RIGOR 8 · the logo rail must be a floor, not a clamp
- Did: logo rail `w-16` → `min-w-16` on both method rows in `src/PaymentModal.tsx`. The rail held one VietQR badge (58px) and fit 64px; a second row added Visa (52px) + `gap-1` (4) + Mastercard (40) = 96px into the same 64px. Measured in the browser: box 64 / content 96 → **32px overflow**, logo content edge at x=127 against a text edge at x=107 = **20px of glyph-on-glyph overlap**. After: box 96 = content 96, overflow 0, logo↔text gap back to the row's own `gap-3` (12). Re-measured at button widths 268/300/340px (320px viewport upward): overflow 0, gap 12, no in-button h-scroll.
- Taught: §5.E already says *use a floor (`min-height`), never a clamp (`height`)* — but states it only for the **block** axis on controls, so it does not fire when the fixed dimension is an inline-axis **slot** (icon rail, logo strip, avatar column, badge tray). The inline case is worse than the block case: a too-short box clips or scrolls, whereas a too-narrow slot whose children are `shrink-0` with `max-w-none` **paints over the next flex sibling** — no clip, no scrollbar, no console warning. It also stays invisible until someone adds item N+1 to *one* row, so it reads as "that one row is broken" rather than a systemic sizing error, and the row that still has N items keeps looking correct.
- Verdict: refinement(§5.E)
- Action: folded into §5.E @ v2.7.0 — also added anti-pattern #18. Hardened on first occurrence (visible rendering bug / failure-mode warning, not a baseline-default change), same precedent as §9.D @ v2.2.1.

### 2026-08-06 — EduPortal / sweeping 90 inline grids — the conversion is a judgement per site (covered; §12 clarified)
- Space Read: `whole app, mobile · balanced · STEP 8 · DENSITY 6 · RIGOR 7 · each two-column grid stacks or stays two-up by what its narrower cell holds`
- Did: converted every inline two-column grid in the app after v2.6.0 named the defect — **82 sites in 29 files**, plus **8 fixed rails** (`1fr 340px`, `1fr 300px`) found on the way. 59 took a collapsing class, 23 a stay-two-up class, 33 more were correctly left alone (`auto-fit` already reflows, three-plus columns are not splits, one column count is driven by state). 14 sites had the wide cell second and kept their proportions via `--split-main: 0.667fr` rather than being flipped.
- Taught: two things, neither a new rule. First, the fixed rails are **already forbidden** — §4.A says column widths are fluid and §9.D says no fixed-px widths on layout containers — and they were still there on eight screens, leaving the main column **7px** on a 375px phone after the pane padding. A rule that exists and is violated eight times is evidence about how the value spreads: one inline layout property gets copy-pasted, and neither the author nor a reviewer sees a breakpoint failing because nothing fails loudly. Second, and worth adding to §12: the conversion cannot be mechanical. Sending all 82 to the collapsing class would reproduce anti-pattern #16, so the class you convert to has to carry §8.B's judgement, which means you need at least two classes before you start.
- Verdict: covered
- Action: one clarifying sentence into §12 @ v2.6.1 tying the mechanism to §8.B's judgement, with the 59/23 split as the evidence. No new rule — §4.A, §9.D, §12 and §8.B each already say their half.

### 2026-08-06 — EduPortal / admin + teacher dashboards on a phone — an inline style outranks every media query → folded into §12
- Space Read: `dashboard mobile · balanced · STEP 8 · DENSITY 6 · RIGOR 7 · content column and side column must stack; every control clears 44px`
- Did: the main split of four dashboards was `style={{ gridTemplateColumns: '1.5fr 1fr' }}` inline, so `@media (max-width: 760px)` never reached it — admin, teacher, parent and pupil all stayed two-column on a phone, the narrow side measuring **107px** on the teacher screen. Nine call sites in all. Replaced with a `.ds-split` class whose ratio comes from `var(--split-main, 1.5fr)`, so a screen sets a **variable** and CSS keeps the **property**. Measured the targets at the same time: **eleven** controls at 33px tall on the admin screen (the tab row), 42px buttons and fixed 40×40 icon buttons on the teacher screen. `.btn`, `.icon-btn`, `.tab-btn` floored at 44 on the phone breakpoint. After: admin 0 controls under 44, no grid still split.
- Taught: the responsive section of this skill assumes the breakpoint can reach the value. In a JSX codebase it frequently cannot, and the failure is **silent in both directions** — the rule is written and correct, the breakpoint fires, the layout does not move, and nothing in devtools flags it as a conflict because there is no conflict: inline simply wins. `!important` "fixes" it and is the wrong tool, since it then wins at every width rather than the one you meant. The custom-property indirection is the fix that keeps both: inline expresses intent, CSS keeps authority.
- Verdict: gap(§12)
- Action: folded into §12 @ v2.6.0 — also added anti-pattern #17. Per §15.D this is a failure-mode warning with a measured before and after, not a baseline-dial change, so the wait-for-a-repeat guardrail does not gate it.

### 2026-08-06 — EduPortal / mobile command dock — size the children, don't pick a `justify-content` (covered; §4.C refinement pending)
- Space Read: `command-dock mobile · balanced · STEP 8 · DENSITY 6 · RIGOR 7 · six icon targets share the bar width, 44px touch floor does not yield`
- Did: a full-width bar of six icon buttons sat `justify-content: flex-start` with fixed-width children — ink ended at 315px of a 512px bar, **187px empty**. Measured the buttons at the same time: **44×38**, so width cleared the touch floor and height did not. Put `flex: 1 1 0; min-width: 44px; min-height: 44px` on the actions: 75×44 each, gap 8, dead space 187 → **1px**, floor met on all six.
- Taught: nothing the skill lacks — §9.A and §10.A both put the mobile tap target at 44 hard, and §4.C already says `space-evenly` for a segmented control, which is what a six-action dock is. Logged because the *reason* the wrong value was there is worth naming: `flex-start` is correct for the **overflow** case this bar also has (`overflow-x: auto`), and it had been chosen for that case and left to govern the case where everything fits. One alignment cannot answer both.
- Refinement worth watching: for a row that is scrollable *and* usually fits, put the sizing on the **children** (`flex: 1 1 0` + `min-width:` the a11y floor) rather than choosing a `justify-content` on the parent. Children fill the space when there is room, hold their floor when there is not, and the overflow scrolls — one declaration covers both states, where §4.C's `justify-content` table only answers the fits-case. Minimum width is then arithmetic and checkable: `n × floor + (n−1) × gap + padding` (here 6×44 + 5×8 + 20 = 324px).
- Verdict: covered
- Action: none for §9/§10 — the floor was already written and was simply violated. The §4.C sizing-vs-alignment point is a single datapoint; per §15.D, harden into §4.C only on a repeat.

### 2026-08-06 — EduPortal / student + admin dashboards on a phone — a blanket one-column collapse spends the screen → folded into §8.B
- Space Read: `dashboard mobile · balanced · STEP 8 · DENSITY 6 · RIGOR 7 · four one-number stat cards must not each take a phone's width; ladder 8→16→24`
- Did: the only phone breakpoint was `@media (max-width:760px) { .cols-2,.cols-3,.cols-4 { 1fr } }`, so a four-up stat row became four full-width blocks — measured **822px** of stat cards (4 × 189 + gaps) before the first real content on a 375px screen. Added `.ds-grid:has(> .card.stat) { repeat(2,1fr) }` in its own rule so a browser without `:has()` falls back to the old one-column behaviour rather than a broken one: **371px** after. Also `.card` 22→16 padding, `.stat .stat-val` 2.1rem→1.55rem, `.page-title` 2rem→1.5rem (32px of Fredoka took two lines for a greeting and pushed the page's own action below the fold), `.page-head` wrap→`flex-direction:column` (`align-items:flex-end` only reads as alignment while the row fits), and `.sidebar` `100vh`→`100dvh`.
- Taught: **reflow is "no horizontal scroll", not "one column"** — §9.D's collapse language invites a blanket single-column mobile rule, and §8.B's compressible-vs-not test was written only about *gaps*. The same test governs column count, and the deciding fact is what the narrowest **cell** holds, not what the grid is: one number + label wants half a phone's width, a table or prose wants all of it. There is no repo-wide scale here (values ran 7/12/13/14/16/20/22/52), so §0.A signal 1 gave nothing to conform to — which is exactly when the magic numbers creep in.
- Verdict: gap(§8.B)
- Action: folded into §8.B @ v2.5.0 — also added anti-pattern #16. Per §15.D this is a failure-mode warning with a measured before/after, not a baseline-dial change, so the wait-for-a-repeat guardrail does not gate it.

### 2026-08-06 — EduPortal / same edit, self-audit — I shipped three magic numbers into the fix (covered, no skill gap)
- Space Read: as above
- Did: the first pass of that same breakpoint wrote `.ds-grid{gap:14px}`, `.stat{gap:10px}`, `.page-head{margin-bottom:18px}`. All three are off-scale. Snapped per §11 triage (`10–15→8/12/16`, `17–22→16`) to `16 / 8 / 24`, which also restores a clean ladder: intra-card **8** → grid gutter **16** → head↔content **24** (2×, then 1.5× — §6.B's floor, not its target).
- Taught: nothing the skill does not already say — §2 and §11 cover this exactly. Worth logging as evidence rather than as a lesson: the numbers appeared because I set them to "feel tighter on a phone" *before* deriving the ramp, i.e. I skipped §13.A step 3. The failure mode is reaching for a value while thinking about the viewport instead of about the tier.
- Verdict: covered
- Action: none. Logged because §15 asks for evidence, and a violation of a rule that exists is evidence about the operator, not about the skill.

### 2026-07-04 — Personal-Web / policy hub — mobile pill-nav blew out the whole page → folded into §9.D
- Space Read: docs/policy hub · balanced · STEP 8 · DENSITY 4 · RIGOR 7 · aside pill-nav must scroll-x inside its box, page contained at 320
- Did: policy grid `grid gap-8 lg:grid-cols-[240px_1fr_280px]` → added base `grid-cols-1` + `min-w-0` on the nav `<aside>`. The mobile pill-nav (10 `shrink-0` items in an `overflow-x-auto` row) had inflated the implicit `auto` grid column to ~2390px → page h-scroll at EVERY width <1024px (both VI & EN). After: 0 overflow at 320–1280 both langs; the nav scrolls internally.
- Taught: an `overflow-x-auto` scroller does NOT contain itself when its wrapper sits in an `auto`-sized grid/flex track — the track grows to the scroller's max-content and the page overflows. A grid defined with only `lg:grid-cols-[…]` falls back to an implicit `auto` column on mobile. Cap the track (`grid-cols-1` = `minmax(0,1fr)`) + `min-w-0` on the item so the scroll engages. Extends §9.D from nowrap-text to scroll-regions.
- Verdict: gap(§9.D)
- Action: folded into §9.D @ v2.4.1

### 2026-07-04 — Personal-Web / mobile header — enlarge tap targets without moving the row → folded into §9.A
- Space Read: mobile app-bar (nav utility) · balanced · STEP 8 · DENSITY 4 · RIGOR 7 · header controls on a fixed `gap-4`; targets must reach 44 without shifting the row
- Did: cart icon-button 20×20 → 40×40, hamburger 24×18 → 44×38, VN/EN toggle 16 → 36, close-× 28 → 48 — all via net-zero `-m-2.5 p-2.5` (`-my-2.5 py-2.5` on the inline VN/EN); wrapped the cart icon+badge in an inner `relative` span so the count badge stayed on the glyph, not the padded corner. Verified 0 layout shift (before/after screenshots identical) and no 320–390px overflow.
- Taught: §9.A said "pad the hit area" but was silent on the tight-cluster case where padding visibly spreads a fixed-`gap` row. An equal negative margin cancels the padding's margin-box, so the target grows at zero layout cost; and an `absolute` overlay must be re-anchored to an inner icon wrapper or it drifts to the enlarged box's corner.
- Verdict: refinement(§9.A)
- Action: folded into §9.A @ v2.4.0

### 2026-06-30 — Personal-Web / policy hub → scroll-spy (all sections, one scroll) — §8 scroll-margin under sticky aside (covered)
- Space Read: docs/policy hub · balanced · STEP 8 · DENSITY 4 · RIGOR 7 · sticky aside + sections stacked `gap-8`, active follows scroll
- Did: switched from tab (1 section) to all sections stacked; IntersectionObserver `rootMargin: "-25% 0px -60% 0px"` picks the topmost in-view section to highlight the sticky menu; nav anchors smooth-scroll with `scroll-mt-24` so the target clears the top edge; footer `#hash` still lands correctly.
- Taught: nothing new — §8 scroll-margin/scroll-padding under a sticky element + §4 sticky-aside. The rootMargin band (top ~25–40%) is the standard scroll-spy trigger zone; keep `scroll-mt` ≥ the visual top offset so anchored sections aren't clipped.
- Verdict: covered
- Action: none

### 2026-06-30 — Personal-Web / policy page → sidebar policy hub — §4 grid + sticky sidebar + tab nav (covered)
- Space Read: docs/policy hub · balanced · STEP 8 · DENSITY 4 · RIGOR 7 · two-col `[280px_1fr]`, sticky menu (top-24), one section shown at a time
- Did: redesigned `/chinh-sach` to breadcrumb + title, `lg:grid-cols-[280px_1fr]` gap-12, sticky left menu (`lg:sticky lg:top-24 lg:self-start`) with numbered active-highlight items, content card `p-10`. Menu collapses to horizontal pill tabs on mobile (`flex overflow-x-auto` → `lg:flex-col`). Active section tied to URL hash so footer `#hoan-tien` opens the right tab.
- Taught: nothing new — §4 layout grid + sticky-aside pattern + §10 nav/section recipe applied to a CellphoneS-style policy hub. Mobile menu = compressible layout region (§8.B) so it drops to a scroll-row.
- Verdict: covered
- Action: none

### 2026-06-30 — Personal-Web / shared footer + policy page — §6 ladder + §10 footer recipe + §4 measure (covered)
- Space Read: site footer (utility) · balanced · STEP 8 · DENSITY 4 · RIGOR 7 · group↔group 40px > intra 8–12px; policy = long-form, measure ~70ch
- Did: shared Footer (brand / 3 policy links / 6 payment logos / copyright) with proximity ladder — link list `gap-2.5` (10) < column groups `gap-10` (40) < copyright divider `pt-6` (24) after `border-t`; `py-12` footer band (lighter than the `py-24` CTA above it). Policy page `max-w-3xl` (~70ch), section `gap-14`, bullet list `gap-3.5`, heading↔items `mt-5`, `scroll-mt-28` for anchored links.
- Taught: nothing new — textbook §6 proximity ladder, §10 footer/section recipe, §4 measure for the long-form policy. No skill gap.
- Verdict: covered
- Action: none

### 2026-06-30 — Personal-Web / footer CTA heading — tight display leading collides Vietnamese diacritics → folded into §5.A
- Space Read: marketing closing-CTA · airy · STEP 8 · DENSITY 2 · RIGOR 4 · two-line VN display heading must clear stacked tone marks
- Did: heading `leading-[0.95]` → `leading-[1.1]` across the footer CTA + 4 section headings (footer later nudged to `1.2`); the dot-below on line 1 (`TẠO`/`TUYỆT`) was touching the circumflex/breve on line 2 (`ĐIỀU`/`Ờ`/`Ệ`).
- Taught: Vietnamese (and Thai / Arabic / Devanagari) caps stack marks both above AND below; sub-1.05 display leading that is fine for Latin all-caps collides marks between wrapped lines. The floor is set by content language, not aesthetics, and stays latent until the heading wraps to two lines.
- Verdict: gap(§5.A)
- Action: folded into §5.A @ v2.3.0 — also added anti-pattern #15.

### 2026-06-29 — Personal-Web / stat-card grid — `whitespace-nowrap` values overflow narrow columns → folded into §9.D
- Space Read: stat-card grid · packed · STEP 4 · DENSITY 6 · RIGOR 8 · value must fit its column at the *narrowest* breakpoint
- Did: capped value font `md:text-3xl`(30) → `sm:text-2xl`(24); stat grid `sm:grid-cols-3` → `+ lg:grid-cols-2` (both `MY_CREATED_SKILLS` & `shownAiSkills` blocks sit in `lg:grid-cols-2` cards). Measured 8 values overflowing a 102px column at 1024px (Telegraphic +63, AI→Human +53, SKILL.md +32, Universal +30, …); after fix 0/52 overflow at 375/900/1024/1280.
- Taught: `whitespace-nowrap` + a multi-col stat grid inside a half-width (2-col) card = guaranteed edge overflow at desktop. It hides at wide viewports (columns wide) and bites at the `lg` breakpoint where cards halve but font/columns don't. Always verify at the narrowest column, not the widest.
- Verdict: gap(§9.D)
- Action: folded into §9.D @ v2.2.1 — a clear, visible bug → hardened on first occurrence; it's a failure-mode warning, not a baseline-default change, so §15.D's "wait for a repeat" doesn't gate it.

### 2026-06-29 — Personal-Web / project stat-card grid — bottom-align captions with `flex-1` value, not bare `mt-auto`
- Space Read: stat-card grid · balanced · STEP 4 · DENSITY 6 · RIGOR 8 · captions must baseline-align across the row; tile inset on-scale & uncramped
- Did: per-card `px-2 py-3` → `p-3` (kept `sm:p-4`); added `flex flex-col` to the card and `flex-1` to the value block; value↔label `mt-1` → `mt-2` (4 → 8px). Applied to both stat-grid blocks in `src/App.tsx`.
- Taught: to bottom-align captions across a row of unequal-length values, `flex-col` card + `flex-1` on the value keeps a fixed value↔label min-gap, whereas the bare §4.C `mt-auto`-on-footer collapses that gap to 0 when a row's cards are already equal height (no free space for the auto-margin to absorb).
- Verdict: refinement(§4.C)
- Action: pending pattern — single datapoint; per §15.D, harden into §4.C/§10 only on a repeat.

### 2026-09-05 — PCC4SH / Mẫu 02-VT slip grid — read-only cells were the ones breaking the row's shared box
- Space Read: data-entry grid row · packed · STEP 3 · DENSITY 7 · RIGOR 9 · every cell in a row must sit on one baseline; gloved outdoor use sets a 44px floor
- Did: converted the 3 computed cells (ĐVT, Thực xuất, Thành tiền) from bare `<td>{text}` to `<input class="mau02vt-input">`, the same class the row's other 4 cells already used (`min-height: 44px`). Changed **no** spacing value — the 44px floor and cell padding were already there.
- Taught: in a grid that mixes input cells and read-only cells, the **read-only cells are the defect**, not the inputs. Each input carries its own 44px min-height box; a text-only `<td>` is one line tall and rides on the cell's vertical centring instead, so its content sits on a different optical line from its neighbours — visible as a wobble that reads like a random rendering bug rather than a spacing decision. Making the row homogeneous (every cell the same box) fixes alignment as a side effect of fixing the affordance. Second datapoint for the same rule as the 2026-09-05 signature-row case: **the touch-target floor only aligns a row if every cell in that row is subject to it.**
- Verdict: covered(§4.C + §9)
- Action: no skill change — §4.C already says the shared box governs the row, and §9's 44px floor already applies per control. Logged as the second occurrence in a different surface (grid row, not signature row); if a third appears, promote to an explicit anti-pattern "read-only cell inside an input row".
- CORRECTION, same day: the inputs were reverted — the warehouse model forbids editing those three cells (a DB `CHECK (issued_quantity = 1)`, and the issue/cancel flow moves exactly one slot). Final fix is the *general* form of the lesson, and it is the better one: the cells stay read-only but get a `min-height:44px` flex box of their own (`.mau02vt-computed`), so the row is homogeneous **without** making anything editable. Turning them into inputs was never the point — **matching the box was**. Second-order win: with the input fill colour now removed from exactly the non-editable cells, the on-screen instruction "type into the coloured cells" became literally true again, so the affordance and the alignment were one fix, not two.

### 2026-09-17 — PCC4SH / app shell chrome — a rule drawn by two sibling elements only reads as one line when both weight AND colour match
- Space Read: app shell chrome (fixed sidebar + sticky header) · balanced · STEP 8 · DENSITY 6 · RIGOR 9 · the vertical rule beside the logo and the horizontal rule under the title are drawn by two different components and must meet flush at the corner
- Did: three borders went from `border-b border-line` (1px `#c6ccd9`) to `border-b-[3px] border-accent` (`#303070`, the token the sidebar already fills with) — logo strip bottom, sticky header bottom, mobile drawer header bottom — plus a new `border-r-[3px]` on the logo strip. Changed **no** padding, gap or height: the strip stays `h-[76px]`, the header `min-h-[76px]`, and with border-box the touch targets are untouched (e2e `vung-cham` 130/130 across 11 screens confirms).
- Taught: two things, both latent until the corner is inspected. (1) Rules drawn by *separate* elements read as one continuous frame only when weight and colour both match; the original had matching geometry but a pale border meeting a navy one, and the eye reads that as a broken seam, not as two deliberate lines. The fix is not "add a divider" but "make every element contributing to the frame use the same pen". (2) When one element needs two edges in the same colour, spend **one** colour class (`border-accent`) rather than per-edge colours (`border-b-line` + `border-r-accent`): both are single-class specificity, so which edge wins is decided by the framework's CSS emit order — a coin-flip that can silently change on a Tailwind upgrade. Per-edge colour is only justified when the edges genuinely differ.
- Verdict: refinement(§4.C) — pending pattern, single datapoint
- Action: not folded into SKILL.md. §15.D gates hardening on a repeat, and this is one occurrence; it is also not a visible bug in production (the pale seam was merely ugly, not broken), so the first-occurrence exception used for the 2026-06-29 overflow case does not apply. If a second surface shows the same broken-seam signature, promote to §4.C as "a frame is one pen" plus an anti-pattern for per-edge colour classes.

### 2026-09-26 — Quota Control / Settings global-shortcut row — an undersized icon beside a full-size target needs `12 − size/2`, not `24 − size`
- Space Read: desktop tray popup, settings row · packed · STEP 4 · DENSITY 7 · RIGOR 8 · the recorder field and its clear (✕) must end on the same right edge as the row's pickers and toggles; mouse-driven, so the AA 24px floor applies, not 44
- Did: `.uc-shortcut` inline-flex, `gap: 4px`. The field reuses the popup's 22px-tall picker plus `min-width: 92px; padding: 0 9px`, so the widest combination (`Ctrl+Alt+Shift+U`) fits without resizing the row. The clear button is a 16×16 circle. Added `.uc-settings-api { margin-top: 0 }` so the API note sits under the command-line notes with no extra gap. Checked in the live 320px Windows popup: the ✕ closes the row flush with the toggles above.
- Taught: §9.B states the exception as `min edge-gap = 24 − targetSize`, which is only right when **both** neighbours are undersized. WCAG 2.5.8 requires the 24px circle around an undersized target to stay clear of another *target*, and clear of another undersized target's *circle*. Beside a target that is wide enough that its own circle stays inside its box (here the ✕'s neighbour is ≥92px wide), only the icon's circle counts: `gap ≥ 12 − size/2`. For a 16px icon that is 4px (tangent at exactly 4), where the skill's formula demands 8px. Applying the skill literally would widen every clear/stepper/chevron icon that sits against a field by 4px for no compliance gain.
- Verdict: refinement(§9.B) — pending pattern, single datapoint
- Action: not folded. Not a visible bug, and §15.D gates hardening on a repeat. If another surface pairs an undersized icon with a full-size control, split §9.B into two cases: `24 − (a + b)/2` between two undersized targets, and `12 − size/2` against a target whose own circle stays inside it.

### 2026-09-26 — Quota Control / five-tab dashboard bar — `min-width: 0` on the tabs does not let the bar shrink; the bar itself needs it
- Space Read: desktop tray popup top bar · packed · STEP 2 · DENSITY 8 · RIGOR 8 · five nowrap tab labels (Hạn mức, Token, Bảng giá, Benchmark, Reset) must fit the 292px slot between the 14px insets of a 320px window
- Did: adding Benchmark and Reset made the segmented `.uc-tabs` (a `flex: 1 1 auto` item of the top bar) 306px wide in a 292px slot, 14px past the right inset, although every `.uc-tab` already had `min-width: 0`. With more than three tabs the bar now gets `min-width: 0`, each tab `flex: 1 1 auto` (label width plus an even share of the rest) with `padding: 0 4px` and 11.5px labels. Measured in the 320px preview: bar exactly 14→306px; tabs 60.7 / 44.6 / 58.9 / 73.8 / 42.1px; no label clipped (`scrollWidth == clientWidth`) with any tab selected; the bold selected label moves its neighbours by at most 0.7px.
- Taught: a flex container's automatic minimum is its min-content size, which sums its children's min-content sizes; a child's own `min-width: 0` lowers the child's minimum, not what it contributes to the parent's. So a row of `nowrap` items inside a flex item keeps the parent at the labels' full width until the parent (the item of the outer row) gets `min-width: 0`, and even then the labels only fit if the paddings leave room, because nothing else can shrink.
- Verdict: covered(§9.D)
- Action: no skill change. §9.D's scroll-region note already prescribes `min-w-0` on the flex/grid item holding the row and verifying at the narrowest width; this is the same failure without a scroller.

### 2026-09-27 — Quota Control / Windows taskbar strip — a per-row label column costs (widest label + gap) × groups; on a fixed slot the lever is the slot, not the type
- Space Read: Windows taskbar strip inside a fixed 212×42 tray slot · packed · STEP 1 · DENSITY 9 · RIGOR 8 · each account's two stacked readings get their limit window's name ("5h", "week") and must stay legible; the native side shrinks anything wider to fit, never below 0.75
- Did: a label column after each account's mark, as wide as its widest label plus 3px, labels left-aligned and values still right-aligned; labels 10px/500 at 80% alpha. Kept the group gap (14), mark gap (5) and side padding (6). Measured in the popup's WebView with Segoe UI Variable Text: a three-account strip went from 190 to 260px natural width ("week 24%" = 23.4 + 3 + 23.7). In the slot that is 248px of ink for 204px of room (212 minus a 4px margin each end), so the native side shrinks it to 0.829 and the 12px readings render near 10px. A 262px slot keeps full size.
- Taught: (1) a label column is paid once per group, so its cost is (widest label + gap) × groups, 26px × 3 here. Fitting it by shaving type and gaps moves little: 9px labels plus 10px group gaps only brought the scale from 0.83 to 0.88, with 8px labels. On a fixed-width slot, measure the natural width against the slot first; if the gap is a whole label column, the lever is the slot's width, not the type sizes. (2) Mixing sizes on one canvas row under `textBaseline = "middle"` centres each em box, so the smaller label floats above the value's baseline. Read the value font's `TextMetrics.alphabeticBaseline` under `middle` (−3.31px for 600 12px here) and draw the label with `textBaseline = "alphabetic"` at that line. This is the canvas counterpart of the line-box rule for a second column sharing a title's baseline.
- Verdict: covered(§9.D + §4.C)
- Action: no skill change. §9.D already says to measure at the widest value against the real container, and §4.C covers shared baselines. The owner decides whether to widen the Windhawk slot rule from 212 to 262.

### 2026-09-29 — icons-pro-max / brand-mark tiles — pad a mark from its path bbox, not from the source viewBox
- Space Read: icon catalog, standalone SVG assets shown in a README grid on light and dark backdrops · balanced · STEP 4 · DENSITY 5 · RIGOR 9 · every mark sits on a white rounded tile so dark marks survive a dark page; square app marks and wide payment wordmarks share one grid
- Did: generated the tile from the path's own bounding box (svgelements `Path.bbox()`), never from the source `0 0 24 24` viewBox. Square marks: side = 1.25 × max(bbox w, h), centred, tile `rx` = 16% of the side. Wide wordmarks (payment chips): bbox plus 0.3 × bbox height on every edge. LinkedIn, which had no current source, got the same 1.25 square by widening its viewBox to `-3 -3 30 30`. Checked by rendering all 44 social and payment files at 40px on `#0d1117` in headless Chrome: no mark touches its tile edge, and Google Pay, JCB and Grab now read at the same optical size as the square marks instead of as thin strips.
- Taught: an icon set's viewBox is a design grid, not the mark's extent. Simple Icons draws every brand to touch the 24-unit box on its long axis, so a tile that equals the viewBox gives square marks zero margin and turns wordmarks into slivers inside a square. Two ratios cover both shapes: a 12.5% margin per side (1.25×) for square marks, and a margin that scales with the wordmark's height (0.3 h) for wide ones, since cap height is what the eye reads.
- Verdict: gap(§10) — pending pattern, single datapoint
- Action: not folded. §15.D gates hardening on a repeat. If a second surface builds brand tiles or chips, add a §10 recipe "brand mark on a tile": margin from the path bbox, 1.25× for square marks, 0.3 × cap height for wordmarks.

### 2026-09-29 — Quota Control / Claude vs Codex comparison table — percentage widths on value columns starve the label column; let the values shrink-wrap
- Space Read: desktop tray popup card · packed · STEP 4 · DENSITY 8 · RIGOR 8 · a three-column table (row label, Claude value, Codex value) inside a card with 12px padding at the 320px popup; six rows that must each stay on one line
- Did: the two header cells had `width: 27%`, which left the label column too narrow: in the 320px preview "Trung bình giữa hai lần" wrapped to two lines while both value columns had spare room around values such as `22,8 ngày`. Removed the fixed width; value cells got `white-space: nowrap` and `padding-left: 10px`, the row label `width: 100%` with wrapping still allowed. Measured after in the same preview: columns 133 / 63 / 63px, every row 22 to 23px tall, no cell with `scrollWidth > clientWidth`, page `scrollWidth` 320 = viewport.
- Taught: a percentage width on a value column reserves room for a value that never comes and takes it from the one column whose text is long. In a label-plus-values table on a narrow card the values are short and known (a number and a unit), so they should size to their content with `nowrap`, and the label takes the remainder. The label is the only cell allowed to wrap, as the fallback for a longer language.
- Verdict: covered(§9.D)
- Action: no skill change. §9.D already says to measure at the narrowest width with the widest real value; this is that rule applied to table columns.

### 2026-09-29 — Quota Control / paired monthly bars and history row heads — cap the column count from the widest real value, and let a row head wrap once it gains an optional item
- Space Read: desktop tray popup card · packed · STEP 4 · DENSITY 8 · RIGOR 8 · a bar chart of month columns, each holding two counts side by side over two bars, inside a card 260px wide at the 320px popup; and a history row head (avatar, badge, time, link) that gains an author handle on some rows
- Did: a review found the chart had no month cap. Twelve columns were tried first because twelve month names never repeat. Measured in the 320px preview with the widest real pair (`12` and `14`): each column was 18px while the pair of counts needs 11 + 2 + 11 = 24px, and the chart's `scrollWidth` was 266 against a `clientWidth` of 260. With eight columns each is 29px and `scrollWidth` equals `clientWidth` (260). The cap is eight. The row head got `flex-wrap: wrap` with `row-gap: 2px`, since a row by another account now prints its handle; measured on the real row (`@lydiahallie`): head 260px wide, `scrollWidth` 260, 18px tall, no child past the right edge.
- Taught: the number of columns in a fixed-width chart is a spacing decision. It follows from the narrowest container and the widest value a column can hold, not from what the data offers or from a round number such as twelve. When a row gains an optional item, measure the row with that item present and give it a wrap path before the item appears in real data.
- Verdict: covered(§9.D)
- Action: no skill change. §9.D (measure at the narrowest width with the widest real value) decided both the cap and the wrap.

### 2026-09-30 — Quota Control / latest-reset card — group a quoted post inside a card with a tint, and measure which of two cuts binds first
- Space Read: desktop tray popup card · packed · STEP 2 · DENSITY 8 · RIGOR 8 · the Reset tab's latest-reset card gains the announcement (author, up to 280 characters, an observed-by-the-site note, a link) under its time line, while a watch or scheduled card may follow below it
- Did: the announcement sits in `.uc-reset-message`, a tint box inside the card (`background: var(--uc-quinary)`, `border-radius: 8px`, `padding: 8px 10px`, column `gap: 6px`, `align-self: stretch`), not a border or a nested card; its link uses the status cards' 12px/500. Measured in the 320px preview: box 256px, text 236px at 11px/15.95px, a 280-character post ran to 7 lines at 40 characters per line and all 7 show; page `scrollWidth` 320; contrast 13.92:1 text and 5.79:1 meta in light, 9.71:1 and 5.56:1 in dark.
- Taught: (1) Inside a card, a tint is the lightest step of the separation ladder that still reads as one group; a border would repeat the card's own edge. (2) A text cut twice, by a character limit and by a line clamp, is cut by whichever binds first at the narrowest width. In the 256px status cards a 215-character excerpt needed 5 lines at 43 characters per line, and the 4-line clamp showed 4, so the clamp, not the 280-character limit, decided what the reader saw. The quoted message therefore drops the clamp and keeps the character cut plus "Đọc tiếp".
- Verdict: covered(§6.F + §9.D)
- Action: no skill change. §6.F already orders tint before hairline and border, and §9.D already asks for the widest real value at the narrowest width; this entry records that the rule applies to stacked truncation too.

### 2026-10-02 — Quota Control / limit row with countdown and exact reset moment — on a line too narrow for a phrase, drop its lead-in before cutting its payload; give a per-second text its own fixed slot
- Space Read: desktop tray popup card · packed · STEP 2 · DENSITY 8 · RIGOR 8 · each limit row went from three text lines (title + pace note, reading + countdown, restore time) to two around the meter: title left and countdown right above it, reading left and exact moment right below it, at the 320px popup with a 256px row
- Did: title line `gap: 6px`, the countdown `flex: none; margin-left: auto; white-space: nowrap` at the support size; the reading line keeps headline left and the moment right. Measured in the 320px preview: row 64.3px tall, 4px title line to meter and 4px meter to reading line, countdown and moment both end at x = 284; the countdown is 96.2px wide for every value from `05:00` to `00:01` with tabular digits. A sweep of 16 settings (vi/en × 12h/24h × regular/compact × Left/Used) found one overflow: `Đã dùng 100%` beside `Đặt lại lúc 10:59 CH · hôm nay` cut the day with an ellipsis. The moment is now two flex items (lead-in `Đặt lại lúc ` and `10:59 CH · hôm nay`) in a `flex-wrap: wrap; justify-content: flex-end; align-content: flex-end` box one line tall (`height: 1.25em; line-height: 1.25`), so the lead-in wraps out of view first. After: no ellipsis and no overflow in all 16; the lead-in is dropped only in that one setting, and the gap between reading and moment stays 56 to 66px. The full phrase is the tooltip while any part is hidden.
- Taught: (1) A right-aligned phrase is a lead-in plus a payload, and they are not worth the same. An ellipsis always cuts the end, which here is the payload (the day). Splitting the phrase and letting the lead-in leave first keeps the reader's answer whole at the narrowest width; cut the payload only when it alone does not fit. (2) A wrapped flex line moves the box's baseline, so a box that hides a wrapped line must be aligned by its edge (`align-self: flex-end`), not by baseline. (3) A text that changes every second needs its own slot: `flex: none` plus tabular digits, with the neighbour (the title) taking the truncation, or the row jitters once a second.
- Verdict: gap(§8) — pending pattern, single datapoint; (3) covered(§9.D)
- Action: not folded. §15.D gates hardening on a repeat. If a second surface needs a phrase to degrade at a narrow width, add a §8 recipe "priority drop": split lead-in and payload, wrap the lead-in out of a one-line box, align the box by its edge, keep the full phrase as the tooltip.

### 2026-10-06 — codex-mcp-bridge / GitHub README pet heading — center separate image and heading blocks in the actual Markdown renderer
- Space Read: repository README header · balanced · STEP 8 · DENSITY 3 · RIGOR 8 · two mascot images with opposing arrows above the repository name, both centered inside GitHub's article column
- Did: one 144×52px composite SVG sits in a centered paragraph, followed by a separate centered H1. Measured on the live GitHub branch page: article and heading width 838px at x=80; image x=427, width 144px, height 52px; image center error 0px; image bottom to heading top 30px. Both original mascot proportions are preserved, and the right arrow is above the left arrow. The SVG loaded successfully in GitHub's renderer.
- Taught: a README renderer supplies its own vertical rhythm. Use semantic blocks and supported alignment attributes, then measure the rendered article; a local mockup's gap does not establish the gap on GitHub. Independent centered blocks can share the same axis without a flex layout or custom CSS.
- Verdict: covered(§4.C + §14)
- Action: no skill or version change. Existing alignment and renderer rules cover this case; recorded the actual GitHub measurements.

### 2026-10-06 — codex-mcp-bridge / README views badge — keep a single metric at its intrinsic size
- Space Read: repository README header · balanced · STEP 8 · DENSITY 3 · RIGOR 8 · one GitHub views badge joins the existing package badges; the separate statistics panel is removed at the owner's request
- Did: added the badge as an ordinary linked Markdown image, with a 24px SVG height and width determined by its label and value. Measured on the actual GitHub branch page: badge 184×24px, loaded successfully, within the 838px article column. The label reads GitHub views / 14d and the source value is 207. The Project statistics heading is absent.
- Taught: the renderer already supplies the inline badge flow. Keep the metric at its intrinsic size and measure it in the real article; no custom grid or compressed type is needed for one additional value.
- Verdict: covered(§9.D + §14)
- Action: no skill or version change. Existing intrinsic sizing and renderer checks cover this edit.

### 2026-10-10 — Vue 3 equipment-booking prototype / requisition, equipment, admin and availability screens — conform to the app's off-grid control height, and measure computed styles because ancestor element selectors reach into a control row
- Space Read: form + data-table + dashboard app UI · balanced · STEP 4 (Tailwind 4) · DENSITY 6 · RIGOR 8 · label to control < field to field < panel to panel, and every control in one row the same height
- Did: an audit of the scoped styles of five Vue screens found 47 off-grid paddings, margins and gaps (0.35/0.45/0.65/0.85/1.1rem and similar). Snapped them to one ladder: label to control 8px, field to field and panel to panel 16px, helper text 4px, table cells 8×12px, button inset 16px with an 8px icon gap. First pass set controls to 40px; measuring the shared `main.css` showed every button and input in the app at 38px, so controls went back to 38px. Measured after at 1280px: admin role row six controls all 38px with equal bottoms, requisition row index text, inputs, select, subtotal text and remove button all centred at y=758, equipment item number, input and remove button all centred at y=848, availability selects, mode buttons and week arrows all 38px (were 41/38/36), both statistic grids 174×71px tiles on shared tracks (were 71 vs 86px tall). No page overflowed at 375px for four roles.
- Taught: (1) An existing control height wins over the grid even when it is off-grid; 40px on four screens beside 38px everywhere else is two scales in one app. (2) Element-type selectors in an ancestor's styles restyle what you put inside it: a Vue parent's scoped `label { font-size: 0.7rem }` reached a child component whose root is a `<label>` (an import button), so it rendered 11.2px beside a 13px button in the same row, and a page-wide `small { display: block; margin-top: 0.2rem }` pushed a note 3px below the button it sat beside. Neither shows in the component's own CSS; only computed styles of the whole row reveal it. (3) A hand-picked `margin-top: 1.5rem` meant to drop an item number and a button to their input's level missed by 4px and 12px once the label gap changed; deriving it as label line box + gap (`calc(0.8rem * 1.5 + 0.5rem)`) holds when either changes.
- Verdict: (1) covered(§0.A) · (2) gap(§12) — pending pattern, single datapoint · (3) covered(§4.C)
- Action: not folded. If a second case shows an ancestor's element selector changing a control's size inside a row, add a §12 note beside the unlayered-CSS trap: compare computed font-size and height of every control in a row, and give a reusable control component explicit typography instead of inheriting it.

### 2026-10-10 — Vue 3 equipment-booking prototype / login identity list and a lecturer card beside a select — an implicit auto grid track, a badge group that must keep shrinking, and a summary card that must match a field's shape
- Space Read: login card + form row · balanced · STEP 4 · DENSITY 5 · RIGOR 8 · the panel must fit 375px, and a summary card sharing a row with a labelled select must share its label line and box edges
- Did: (1) the login page is `display:grid` with only `align-items` set, so its implicit `auto` column grew to the identity list's min-content and pushed the panel to 383px on a 375px viewport (8px overflow, equal to the scrollbar width, so it looked like a scrollbar artefact); `grid-template-columns: minmax(0, 1fr)` brought it to 24–351px. (2) One row then overflowed by 15px because a monospace email could not break; adding `shrink-0` to the badge group made it worse (5 of 9 rows overflowing by 27–226px) because the group's `flex-wrap` only works while the group can shrink; the fix was `min-width:0` + `break-all` on the email column and leaving the group shrinkable, 0 of 9 rows overflowing. (3) A three-line lecturer card (72px) beside a label + 38px select read as unbalanced although both columns spanned the same row; rebuilding it as a label line + a 38px box with the long ID truncated put both labels at y=351 and both boxes at 376–414.
- Taught: a wrapping flex group needs room to shrink — pinning it with `flex:none`/`shrink-0` turns `flex-wrap` off in practice and moves the overflow to its neighbours. And a card that sits in a form row should take the field's shape (label above, control-height box), not merely span the row height.
- Verdict: (1) covered(§9.D) · (2) refinement(§4.C) — pending, single datapoint · (3) covered(§4.C)
- Action: not folded. If it recurs, extend the §4.C "decide which item yields" bullet: a group that wraps its children must itself stay shrinkable; give `flex:none` only to atomic items.
### 2026-10-11 — spacing-skill / npm download badges — retain intrinsic segment widths
- Space Read: centered README badge row · balanced · STEP 8 · DENSITY 3 · RIGOR 8 · two related download metrics share one 24px height and 16px text baseline.
- Did: reused the reference badge's 12px monospace type, 4px corner radius and content-derived segment widths. Generated SVG dimensions with the real count 676 are 148×24px for the total and 191×24px for the 30-day count. Removed the six owner-selected metadata badges, retaining License. These are generated SVG measurements, not GitHub layout measurements.
- Taught: preserve intrinsic widths when labels differ; equal height and baseline group the metrics without stretching the shorter label.
- Verdict: covered(§9.D + §14)
- Action: no skill or version change; existing content sizing guidance covers this edit.

### 2026-10-15 — PCC4SH stock voucher sheet / per-line VAT select and a print-only footnote toggle inside a fixed eight-column paper form
- Space Read: paper-form replica (Mẫu 01-VT/02-VT) · dense · STEP 4 · DENSITY 7 · RIGOR 8 · the printed sheet keeps its eight fixed columns; screen-only controls must not change print geometry
- Did: put the per-line VAT select inside the existing Thành tiền cell below the computed amount (`min-width: 6.5rem`, hidden in print) instead of adding a ninth column, because every colSpan in the sheet and the A4 column widths were tuned to eight columns. The footnote toggle is a `label` with `inline-flex`, `gap: 0.5rem` and `min-height: 48px`, also hidden in print; the printed footnote is a separate print-only span in the same row. Values are from the CSS, not a browser measurement.
- Taught: when a screen form mirrors a fixed paper layout, nest screen-only controls inside an existing cell and hide them in print; adding a column re-flows every spanned row and the print widths.
- Verdict: covered(§9 a11y floor + §4.C)
- Action: no skill or version change.

### 2026-10-23 — Four member portraits in a coursework site

- Space Read: member portrait gallery · inherited STEP 16 px gap · DENSITY 4 · RIGOR 8 · preserve each photo and pair the four figures in two rows.
- Did: changed the desktop grid from three columns to two, retaining a 16 px gap and the existing one-column rule at 600 px. Connected Chrome checks at 320, 375, 600, 601, 768 and 1280 px found no horizontal page overflow; all four images loaded with object-fit contain. Desktop columns measured 382 px each at 1280 px; the single column measured 253.102 px at 320 px.
- Taught: reuse the existing gap and change the column count to fit the number of complete portrait-caption units; retain full images instead of cropping to equal aspect ratios.
- Verdict: covered (§0 detect-and-conform, §8.B content-led columns, §9.D reflow).

### 2026-10-23 — Center a bounded portrait gallery within its section

- Space Read: portrait gallery · inherited STEP 16 px · DENSITY 4 · RIGOR 8 · center the heading and bounded figure within the main content without changing other section headings.
- Did: scoped text-align center to the photo section and changed the bordered figure margin from 1em 0 to 1em auto. Retained its 820 px maximum width, 16 px grid gap, two desktop columns and one column at 600 px and below. Connected Chrome checks at 320, 375, 600, 601, 768 and 1280 px measured 0 px horizontal center difference between section and figure and no page overflow.
- Taught: center the bounded block with automatic inline margins and center its heading at the section scope; text alignment alone does not center a block.
- Verdict: covered (§4 layout alignment, §9.D reflow).

### 2026-10-23 — Keep a single original-photo collage responsive

- Space Read: member portrait collage · inherited STEP 16 px · DENSITY 4 · RIGOR 8 · retain the centered 820 px figure and preserve the supplied image aspect ratio.
- Did: replaced four nested portrait figures with one 1200 x 1320 image using width 100% and height auto; removed obsolete grid rules and retained a real-text caption with all four full names. Connected Chrome checks at 320, 375, 768 and 1280 px, then back to 320 px, measured 0 px horizontal center difference in all five cases and no horizontal page overflow. At 1280 px the image measured 786.40625 px wide inside the bounded figure.
- Taught: an intrinsically sized composite can reuse the existing container rhythm; keep names in real text because raster labels shrink with the image. Verify the narrow-wide-narrow transition after removing responsive grid rules.
- Verdict: covered (§0 detect-and-conform, §9.D reflow).

### 2026-10-31 — Office HUD panels over a full-viewport 3D map

- Space Read: HUD overlay on a map · packed · STEP 4 · DENSITY 7 · RIGOR 9 · one 12 px gutter between every floating panel, a 16 px screen edge, and the map framed only in the area the panels leave free.
- Did: measured at 1920 x 900 in the browser. Brand to rail was 17 px, brand to strip 12 px, card to card 9.6 px, and the collapse button hung 13 px over the last card. The orthographic map filled 0,0 to 1920,900 under the rail (right edge 232) and the strip (bottom 124). Put the edge, gutter, brand height and card height into tokens; derived the rail top from brand height plus gutter; moved the collapse button into its own grid column. Fitted the scene to the free rectangle and shifted it with `setViewOffset`; re-measured with a `ResizeObserver`. After: every gap 12 px, map at 244,136. At 1100 px the brand bar is wider than the narrow rail, so its bottom also counts as a top inset.
- Taught: a canvas behind floating panels needs its scene framed into the free area, with the offset in screen pixels so zoom stays centred there; padding the canvas would also shrink its background.
- Verdict: refinement(§8.E)
- Action: added the canvas framing method to §8.E in references/responsive-accessibility.md; version 2.18.0.

### 2026-10-31 — Keep a HUD rail and metric strip whole on medium screens

- Space Read: HUD overlay on a map · packed · STEP 4 · DENSITY 7 · RIGOR 9 · the owner asked that the rail and the cards never collapse, so the cards must reflow, not be hidden.
- Did: removed the 1180px breakpoint that shrank the rail to icons and hid the strip, and the 1280px rule that hid the fourth card. Below 1280px the four cards now form a 2 x 2 grid with the same 12px gutter. The selected-agent card is positioned using a --hud-strip-h token that grows with the second row. The map now spans the full width below the strip; the owner chose to let the rail float over its top-left corner. At 1100 x 800 the cards measured 414px wide with 0 clipped text nodes; the rail kept full labels at 216px.
- Taught: when a layout must not collapse, reflow the repeated units into more rows and derive dependent offsets from one token for the stack height.
- Verdict: covered (§8.B reflow, do not shrink; §3 single owner via tokens)
- Action: no skill or version change.

### 2026-10-31 — Fill the empty column with the rail, not the canvas

- Space Read: HUD overlay on a map · packed · STEP 4 · DENSITY 7 · RIGOR 9 · no floating panel may cover the map.
- Did: the previous entry let the map run under the rail to fill the empty L-shaped area, and the owner reported that the left rooms were hidden again. Anchoring the rail to both the top (below the brand) and the bottom edge (bottom: 16px) filled the column. The map went back to the area right of the rail. Measured at 1920 x 900: rail 16,80 to 232,884; strip bottom 124; nothing drawn under either.
- Taught: an empty strip beside a fixed-aspect canvas is filled by stretching the adjacent panel, not by sliding the canvas under it.
- Verdict: covered (§6.F whitespace before boxes; §8.E reserve the band)
- Action: no skill or version change.

## 2026-10-31 · Minh Spark Company · calendar sidebar and short events

- Space Read: Google Calendar style week grid · balanced · STEP 4 · DENSITY 6 · RIGOR 8 · labels and chips must stay inside their column.
- Did: (1) the sidebar list item "Lịch chung 3/3" ran to x=508 inside a 460px aside, over the week grid starting at 476. The `ul` was a grid whose implicit track grew to the nowrap label. `grid-template-columns: minmax(0, 1fr)` plus `min-width: 0` on the aside brought the right edge back to 460. (2) 22px-tall events stacked title and "08:00 – 08:30" vertically, so the time (71px) overflowed a 56px chip. Short events now render one line: start time (`flex: none`) then title (`flex: 1 1 auto; min-width: 0`, ellipsis). Day columns are size containers, and below 6rem the time hides. Measured: 1024px viewport, column 61px, title width 9px → 44px, no horizontal overflow; 1600px, column 107px, time shown and inside the chip, title 55px.
- Taught: a nowrap label inside an auto grid track widens the track, not the label; cap the track with minmax(0, 1fr). When one-line chips get narrower than "time + a few letters", drop the secondary field with a container query on the column, not a viewport breakpoint, because column width depends on how many days are shown.
- Verdict: refinement (§4 grid/flex min-width; §8 long values)
- Action: no version change yet; candidate for §8 "secondary field yields by container width".

### 2026-10-31 — Minh Spark Company · mascot and quota cards in a fixed-height HUD strip

- Space Read: HUD summary cards · packed · STEP 4 · DENSITY 7 · RIGOR 8 · card height is fixed at 108px, so everything must fit the ~55px content band; intra 4px < inter 12px.
- Did: (1) the agent card shows three mascot cells. With the name beside the count, "Antigravity" clipped at 1600px (57px of text in a 38px slot). Moving the name to its own grid row (`grid-template-areas: "img count" "name name"`, image 36px) made each cell 61px wide at 1280px and 86px at 1600px with no clipped text. (2) The quota card shows six accounts as a 3 x 2 grid: 14px logo, then one line per window (label left, value right, 0.68rem at line-height 1.2), gaps 4px row / 12px column. Two rows plus the gap measured 56px in a 56px band at 1600px. The strip columns moved from 1 / 1.4 / 1 / 1.05 to 1.05 / 1.2 / 1.35 / 0.9 so the denser card gets the width. Checked 1000, 1280, 1600 and 1920px: no card content past its padding box, 0 clipped labels.
- Taught: in a fixed-height card, when a label clips beside a big number, give the label its own row under both instead of shrinking the number; the cell then needs only max(image + number, label) of width. When the band is fixed, rebalance the strip's fr weights toward the card with the most cells before shrinking type.
- Verdict: covered (§4.C who yields in a flex row; §8.B reflow by content demand)
- Action: no skill or version change.

### 2026-11-01 — Minh Spark Company · account names in the fixed-height quota card

- Space Read: HUD summary cards · packed · STEP 4 · DENSITY 7 · RIGOR 8 · the card height stays 108px, so adding the account name must not add a line per window.
- Did: each account cell became two lines: logo + name (local part of the email, ellipsis, full address in the tooltip), then all windows inline ("5h 100%  Tuần 50%", 4px label↔value, 8px window↔window). Measured needs: up to 120px per cell for the long labels. Cells measured 95px at 1440, 110px at 1600 and 141px at 1920, so a container query on the cell (`container-type: inline-size`, `@container (max-width: 7.5rem)`) swaps "Tuần/Fable" for "T/F". The four-card row went from 4 columns at ≥1280 to ≥1440 (below that, 2 x 2), and the fr weights became 1 / 1.3 / 1.3 / 0.9 because "Nghiệm thu" needed 56px per stage. Result at 1280, 1440, 1600, 1920: 0 window rows overflowing, 0 clipped stage/check labels; only the long account names truncate.
- Taught: when a fixed-height cell gains a line, put the variable-count items on one inline row and let a container query on the cell, not a viewport breakpoint, shorten their labels; measure the widest real combination before picking the threshold.
- Verdict: covered (§9.D worst combination; §8 container queries)
- Action: no skill or version change.

### 2026-11-01 — Minh Spark Company · side column left empty after hiding its only content per tab

- Space Read: dashboard shell · balanced · STEP 8 (inherited) · DENSITY 6 · RIGOR 8 · when a tab hides a region, the remaining regions keep their edges and no dead column stays behind.
- Did: the operations dashboard shows the machine/website status block only on the overview tab. In HUD mode the side column holds nothing else (brand and nav already live in the HUD rail), so on the other 8 tabs a 248px column stayed blank except a duplicate "live" status line at its foot (the HUD brand already shows live state). The layout now carries `data-side="system|none"` set together with the block's `hidden`, and a HUD rule at ≥761px drops the grid to `minmax(0, 1fr)` and hides the side. Measured at 1680×830: on all 8 tabs the main area went 1172 → 1420px wide and the title sits 24px from the shell edge, equal to the content inset; overview unchanged (side 248px). At 375px the bottom tab bar (side reused as nav) stays 359px wide, no horizontal scroll.
- Taught: hiding content per state is a layout change, not a visibility change. Check whether the container still has a job; if not, collapse its track from the same state flag instead of leaving an empty column. Scope the collapse to the layouts where the container held only that content, not to breakpoints where it doubles as navigation.
- Verdict: refinement (§6.F reach for whitespace before boxes; §8 reflow)
- Action: no version change; candidate for §8 "collapse a track whose only content is hidden".

### 2026-11-01 — Minh Spark Company · inline mail reader and calendar toolbar

- Space Read: Gmail/Calendar style panels inside a dashboard · balanced · STEP 4 (inherited 0.25/0.5/0.75/1rem) · DENSITY 6 · RIGOR 8 · one scroll owner per view; controls in a toolbar share one height; groups that belong together wrap together.
- Did: (1) the mail reader (header + sandboxed iframe) ran 63px past the viewport at 1680×830 (frame `min-height: 32rem`), giving an outer scroll plus the frame's own. The view root got `height: 100%` while reading, the frame `flex: 1; min-height: 16rem`; measured: outer scrollHeight = clientHeight, reader bottom 792 = content bottom 820 − 28px padding. The same fill pattern removed the month grid's 176px overflow (rows `minmax(5.5rem, 1fr)`) and the week grid's 7px (`flex: 1` instead of `max-height: calc(100dvh - 19rem)`). (2) Toolbar controls measured 35 vs 37px: the input and the segmented group added their 1px borders on top of `height: 2.25rem`. `box-sizing: border-box` on each, and inner segment buttons at `height: 100%`, brought all four to the same height. (3) At 1100px the view switch wrapped alone to the left of row 2 while the date picker stayed on row 1. Wrapping both in one group with `margin-left: auto` keeps them together and right-aligned (group right edge 1054 = toolbar right edge). At 375px no horizontal overflow in any mode.
- Taught: a view that holds its own scroller (iframe, time grid, month grid) should fill its parent from the same height chain instead of carrying a min-height or a viewport calc, so exactly one element scrolls. Controls meant to line up need the same box model, not just the same `height`. Items that must stay adjacent when a toolbar wraps belong in one flex group.
- Verdict: refinement (§3.A one owner, applied to scroll; §4.C row alignment; §8 reflow)
- Action: no version change; candidate for §8 "one scroll owner per view".

### 2026-11-01 — Minh Spark Company · mail rows collapsed to centered text after becoming buttons

- Space Read: Gmail-style message list · balanced · STEP 4 · DENSITY 6 · RIGOR 9 · dot / sender / subject / date must stay on shared column tracks.
- Did: rows changed from `<a>` to `<button>` so a click opens the message in place. The dashboard's generic `.ops-shell button` rule (0,1,1: `display: inline-flex; justify-content: center; padding; gap`) outranked the row's `.gm-row` grid (0,1,0), so every row became a centered inline run of text. One `.gm .gm-row` rule (0,2,0) now owns display grid, tracks, padding and font; the duplicate low-specificity rules were deleted. Measured at 1680/1100: dot 572, sender 603, subject 827 on every row, dates right-aligned at the same edge (row right − 16px); at 375 the two-line area layout returns, no horizontal scroll. The account column became `fit-content(22rem)` with a 15rem floor, so the longest address (24 chars) shows in full: column 267px, 0 of 4 names clipped.
- Taught: when an element changes tag, re-check which generic element rules now reach it; a component's layout rule must outrank the app's element-level defaults or it silently loses its display/justify. Size a label column with `fit-content(cap)` plus a floor instead of a fixed width when the labels are data.
- Verdict: refinement (§4 grid ownership; §9.D data-driven labels)
- Action: no version change.

### 2026-11-01 — Minh Spark Company · calendar sidebar removed, events became buttons

- Space Read: calendar panel · balanced · STEP 4 · DENSITY 6 · RIGOR 8 · grid spans the tab; clickable chips keep their chip geometry.
- Did: dropped the 12rem "Lịch của tôi" column; `.gc-body` is one `minmax(0, 1fr)` track, so the week grid now starts at the toolbar's left edge (278) and matches its width (1351px at 1680). Events, all-day chips and month chips became `<button>`s to open a detail dialog; each got a `.gc .x` rule resetting the dashboard's generic button defaults (min-height, centering, border, padding). Measured: month chips 184px in 193px cells, all-day chip inset 4px, 0 vertical scroll; dialog `min(32rem, 100vw − 2rem)` sits 19px from both edges at 375px.
- Taught: same lesson as the mail rows: converting display elements to buttons inside an app with element-level button styles needs a component rule that resets min-height and justification, or chips grow to 36px and center their text.
- Verdict: covered (previous entry, §4 grid ownership)
- Action: no change.

### 2026-11-01 — Minh Spark Company · speech bubble and agent tags covering each other in the meeting room

- Space Read: floating labels over a 3D office · packed · STEP 4 · DENSITY 8 · RIGOR 6 · every bubble at least 8px from the next; the manager's speech bubble keeps its place and agent tags move around it.
- Did: the meeting animation added a CSS2D speech bubble above the seated manager. Agent tags already avoided each other in `layoutLabels`, but the bubble belonged to another object, so the tag of the agent seated next to the manager sat on top of it. Measured at the same frame by toggling the reservation: 6,919 px² overlap ("Sếp × AI Engineer"). The bubble's box is now reserved first in the same pass (clamped inside the viewport with the 8px edge gap), and the vertical-only dodge capped at 96px became a four-direction search (above, below, left, right of each hit) within 128px that hides a tag when nothing fits. After: 0 px² overlap, closest pair 8px apart, and in a second run 17px. At 392px wide the bubble had run past the right edge and shrunk to 145px; with the clamp and `width: 14rem; max-width: calc(100vw - 2rem)` its right edge sits 8px inside the viewport.
- Taught: collision avoidance must include every floating box over the scene, not only the ones one module owns. Reserve the foreign box first, search in four directions, and prefer hiding to overlapping. Absolutely positioned bubbles need a fixed width or they shrink near the edge.
- Verdict: gap (no section covered labels from two systems over one scene)
- Action: distilled into §8.E of `references/responsive-accessibility.md`; 2.19.0.


### 2026-11-01 — Minh Spark Company · event form edges vs a scrolling field area

- Space Read: modal form · balanced · STEP 4 · DENSITY 5 · RIGOR 8 · label↔input 4px < field↔field 16px; inputs and footer actions share one right edge.
- Did: the create/edit dialog capped at 36rem made its field area scroll at 830px tall, and the scrollbar took 15px, so the fields ended at x=1168 while the Save button ended at 1183. `scrollbar-gutter: stable` would make the mismatch permanent (gutter reserved even with no overflow), so instead the form's cap became `calc(100dvh − 4rem)`: no overflow at 830px, fields and Save both end at 1183; at 375px the dialog sits 19px from both edges with fields and Save on one edge (333).
- Taught: a scroll container's scrollbar shifts its content edge off the edge of siblings outside it (footer, header). Prefer giving the container room so it does not scroll at common heights; reserve a gutter only when the siblings reserve the same gutter.
- Verdict: refinement (§4 shared edges; §8 one scroll owner)
- Action: no version change.

### 2026-11-01 — Minh Spark Company · Gmail labels in the mail sidebar and label chips in rows

- Space Read: mail sidebar + list · balanced · STEP 4 · DENSITY 6 · RIGOR 8 · every folder kind (inbox icon, account dot, label tag) shares one 20px icon column; nested labels step in by one 16px rung; chips sit 8px before the subject.
- Did: added a "Nhãn" section that mirrors Gmail labels. The tag icon got the same 1.25rem box as the inbox glyph and the account dot (10px + 5px side margins), so all three centres sit at x=42; a child label (`swinburne/Rewards`) is indented `calc(1rem + depth × 1rem)` and its icon lands at x=48 (+16). Label chips (20px tall, 6px side padding, 4px apart) live inside the subject cell as a `flex: none` group with the subject text as the only shrinking child, so long subjects still ellipsize: at 1280px the clipped subject ends at 1198 and the time starts at 1214 (the row's 16px column gap). At 375px no row, chip or folder crosses the 16px gutter and the page has no horizontal scroll (scrollWidth 375).
- Taught: when a list mixes several marker types (glyph, dot, tag), give each the same box width rather than matching visual sizes, so their centres and the names after them share one column; nest by whole spacing steps.
- Verdict: covered (§4 shared edges, §6 proximity)
- Action: no change.

### 2026-11-01 — Minh Spark Company · agent tags flickering when collision avoidance flips each frame

- Space Read: floating labels over a 3D office · packed · STEP 4 · DENSITY 8 · RIGOR 6 · a tag keeps its slot until another box takes it; showing or hiding never happens within one frame.
- Did: tags such as "AI Engineer · Rảnh · codex-mcp-bridge" blinked because `layoutLabels` decided visibility fresh every frame: when two walking agents brushed past each other the search alternated between "slot found" and "no slot", toggling `offview` dozens of times a second. Added hysteresis: a tag hides only after 900 ms without a slot and reappears only after 350 ms with one; while a hide is pending it stays at its last slot and still reserves that box, and tags already shown are placed before hidden ones so a newcomer cannot evict them. Markup is rewritten only when the text actually changes. Simulated 240 frames of jittered movement: from many flips per tag to one.
- Taught: label placement over moving objects needs temporal stability as well as spatial separation. Give visibility changes asymmetric delays, let shown labels keep priority and their slot, and never decide show/hide from a single frame.
- Verdict: refinement (§8.E floating labels)
- Action: no version change.

### 2026-11-01 — Minh Spark Company · GitHub tab KPI strip and sync line

- Space Read: dashboard tab · balanced · STEP 4 · DENSITY 6 · RIGOR 8 · the sync caption sits 8px under the KPI strip and 16px above the split view; five KPI cells share the split's left and right edges.
- Did: the GitHub tab shows five counters (CI, PR, issue, security, unread notifications). The project's base `.ops-kpis` rule loads after the tab's stylesheet and reset it to four columns, so the fifth cell wrapped; the selector became `.ops-kpis.gh-kpis` (two classes) so the tab wins without `!important`. At 1440px the cells are 5 × 223px, the strip ends at x=1392 like the split, caption 8px below and split 16px below that. On the narrow pane (392px) the grid drops to two columns and the odd fifth cell spans `1 / -1`, so it runs 15 → 366, matching the strip, instead of leaving half a row empty; scrollWidth equals the viewport.
- Taught: with an odd number of cells in a two-column fallback, make the last cell span the row so the strip keeps one right edge. A caption that belongs to the strip sits at half the gap that separates the strip from the next block.
- Verdict: covered (§4 shared edges, §6 proximity)
- Action: no change.

### 2026-11-01 — Minh Spark Company · personal to-do board with three columns

- Space Read: personal board · balanced · STEP 4 · DENSITY 6 · RIGOR 8 · chip 4px < card 8px < column inset 12px < column gap 16px; the round check sits on the title's first line, not the card's middle.
- Did: replaced the agent board with a three-column to-do board (Cần làm, Đang làm, Xong). Measured at 1280px: column gap 16/16, all three column tops at y=179, card-to-card 8, column head → add form 12, hint → list 12, row icons 32px. The 22px check first sat 2.3px below the centre of the title's first line (1.19rem line box); `margin-top: -0.1rem` brought it to −0.25px. At 375px the columns stack at 341px each, icons grow to 44px, the check to 28px with `margin-top: -0.28rem` (offset −0.13px), inputs use 16px text, and the page has no horizontal scroll. A drop indicator is a 2px bar placed half a card gap above the target card (`top: calc(-0.25rem - 1px)`), so it sits in the gap instead of on the card border.
- Taught: a leading control in a multi-line card aligns to the first line's centre (line-height × font-size ÷ 2), not to the card; recompute the nudge whenever the control grows for touch. Put drag-and-drop insertion bars at the midpoint of the gap they will open.
- Verdict: covered (§7 optical alignment, §6 proximity)
- Action: no change.

### 2026-11-01 — Minh Spark Company · traffic and automation tabs

- Space Read: dashboard tab · balanced-dense · STEP 8 (existing ops rem scale) · DENSITY 7 · RIGOR 8 · label↔share bar 4px, row↔row 8px, card↔card 16px, section↔section ~32px.
- Did: built a traffic tab (KPI strip, day/hour bar chart, six breakdown cards) and an automation tab (five-cell KPI strip, attention list, job cards per machine). Measured at 1440px: in "Trang xem nhiều" the card's `scrollWidth − clientWidth` was 451px and 11 of 21 counts sat outside the card, although each row already had `min-width:0` and the label had `flex:0 1 auto; min-width:0` with an ellipsis. Each row `li` was itself `display:grid` with no template, so its implicit `auto` track grew to the max-content of the nowrap path. Adding `grid-template-columns:minmax(0,1fr)` to the list and to every row brought all six cards to 0px overflow and every count inside its card; 375px showed no page overflow. Bar values were also moved from the chart's top row to `bottom: calc(var(--h) + 0.25rem)` so each number sits on its own bar.
- Taught: `min-width:0` on a grid item does not cap that item's own inner grid; a nested `display:grid` needs its own `minmax(0,1fr)` track, otherwise one long unbroken string widens the row past its card even when every outer track is capped.
- Verdict: covered (§4.A `minmax(0, 1fr)`), applied one level deeper
- Action: no change.

### 2026-11-01 — Minh Spark Company · GitHub list grouped by repo

- Space Read: split list · balanced · STEP 4 · DENSITY 6 · RIGOR 8 · repo heading shares the row's left edge; badges share the row's right edge; heading sits 4px above its first row and groups are split by a hairline.
- Did: grouped GitHub items per repo. The heading reuses the group heading's 0.65rem side padding, so the repo name starts at x=287.4, exactly the LED column of the rows below; the kind badges are pushed right with `margin-left: auto` and end at 639.6 inside the 650 row edge (the row's own padding). Heading → first row 4px, groups separated by a 1px line plus 4px, so the eye reads repo blocks before rows. At 375px the heading wraps to two lines (38px) when name + commit count + badges do not fit, and the list has no horizontal overflow.
- Taught: when a flat list becomes grouped, keep group headings on the same left column as the row markers and let the summary badges take the row's right edge; a hairline plus a small gap separates groups without adding a second indent level.
- Verdict: covered (§4 shared edges, §6 proximity)
- Action: no change.

### 2026-11-01 — Minh Spark Company · minhspark.com admin tab and chart kit

- Space Read: dashboard · packed · STEP 4 (existing ops rem scale) · DENSITY 7 · RIGOR 8 · chart cards share the 12px grid gap, form rows 12px, subheading above 24 / below 12.
- Did: added a tenth dashboard tab and three measured fixes. (1) Mobile bottom tab bar at 375px: buttons were `flex:1` with nowrap labels, so each kept its min-content width and the tenth tab pushed the bar to 408px in 359px, hiding the last tab. `flex:1 1 0; min-width:0`, `white-space:normal; text-wrap:balance` and a short label ("Web") for the one long name fit all ten (scrollWidth 359 = clientWidth), every label inside its button, 1–2 lines each. (2) A form card measured 29.6px between title and description: h3 margin 4.8 + grid gap 12 + p margin 12.8, three owners. Zeroing children's margins (selector raised to `.ops-shell .pw-form > *` because `.ops-card h3` outranked the plain reset) left 11.8px owned by the gap; the select rendered 45px against a 36px input until both got `box-sizing:border-box; height:2.25rem`. (3) Stat values in two-up tiles overflowed by 28px at 375px ("37.643.000₫" in 134px); `container-type:inline-size` on the tile plus `font-size:clamp(1rem,12cqi,1.6rem)` fit all values, and an essential name ("@minhspark_bot") moved from the value slot into the label instead of being ellipsized.
- Taught: adding one item to an equal-share flex bar breaks it when items keep `min-width:auto`; give them `flex-basis:0` + `min-width:0` and let labels wrap to two balanced lines before reaching for horizontal scroll. Re-measure a reset that should own spacing: a component's own `h3` rule can outrank it and keep a second owner alive.
- Verdict: covered (§3.A single owner, §11 #26 yielding, §9.D worst-case slot), applied to a mobile tab bar and stat tiles
- Action: no change.

### 2026-11-01 — Minh Spark Company · buyer tab, order progress and customer messages

- Space Read: dashboard · packed · STEP 4 (ops rem scale) · DENSITY 7 · RIGOR 8 · filter row → segment 16, segment → stat tiles 16, step dot ↔ label 8, steps 8/12, chat bubbles 8.
- Did: three measured fixes. (1) The HUD side rail is a `display:grid` column with `overflow-y:auto`. One more tab made it 843px tall in a 794px box; the thin scrollbar took 8px, but the buttons kept their 201px min-content width, so `scrollWidth` went to 214 against `clientWidth` 206 and a horizontal scrollbar appeared. `grid-template-columns:minmax(0,1fr)` on the rail let the buttons shrink to 193px; 206 = 206 after reload. (2) A filter segment sat flush on the stat tiles (0px measured), while the search row above it had 16px; giving the segment `margin:0 0 1rem` restored the 16/16 rhythm. (3) A chat thread and the reply form below it both owned the gap (thread `margin-bottom` 16 + form `margin-top` 16 = 32); zeroing the thread margin left the form's 16px as the only owner.
- Taught: a scroll container whose items have intrinsic width will overflow sideways the moment its vertical scrollbar appears; cap the grid track (`minmax(0,1fr)`) so adding content never produces a second scrollbar. When a section gains a new control row (segment, filter), measure its distance to the next block; new rows often arrive with no outer spacing at all.
- Verdict: covered (§4.A `minmax(0, 1fr)`, §3.A single owner)
- Action: no change.

### 2026-11-01 — Minh Spark Company · automation tab split by machine

- Space Read: dashboard tab · balanced · STEP 8 (ops rem scale) · DENSITY 6 · RIGOR 8 · machine cards 12px apart, card row → machine panel 24px, group heading above 24 / below 8.
- Did: replaced three stacked machine sections with a row of three machine cards (one pressed) and one panel grouped by job type. Measured at 1440px: cards 361px wide at x 276/649/1021 (12px gaps), card row → panel 24px, no card overflows (`scrollWidth ≤ clientWidth`); at 375px the cards stack at 346×82 and the content has no horizontal overflow. Two fixes found by measuring: (1) the group heading rule `.au-group h3` also restyled every job card title nested in the group (14.4px titles turned into 12.8px group labels); the child combinator `.au-group > h3` scoped it. (2) The pressed state set `border-color`, which replaced the card's 3px left status stripe with the accent colour; setting only the top/right/bottom border colours kept the red/amber/green stripe (left border computed rgb(240,68,56) while pressed).
- Taught: a group heading styled by tag inside a container that also holds cards with the same heading tag must use a child combinator. A selected state on a card that already encodes status in one border side must recolour only the other sides, or selection hides the status.
- Verdict: covered (§6 proximity, §11 #7 over-boxing avoided by one panel)
- Action: no change.

### 2026-11-01 — Minh Spark Company · Quota Control popup filling the quota tab

- Space Read: dashboard embed · balanced · STEP inherited (popup tokens: section gap 14px, side pad 14px) · DENSITY 6 · RIGOR 8 · account cards in an auto-fill grid once the popup's own scroll container passes 46rem; column and row gutter 28px (2× the section gap).
- Did: the hub showed the Quota Control popup in an iframe capped at `min(100%, 25rem)`, centred in a 705–1351px tab, so the tab was mostly empty. Stretching the iframe alone would have turned each card into a 1,300px-wide single column. Instead the iframe takes the full tab (`flex:1; width:100%`) and the popup answers its own width: `container: uc-scroll / inline-size` on the scroll area and `@container uc-scroll (min-width: 46rem)` turns only the limits stack into `grid-template-columns: repeat(auto-fill, minmax(22rem, 1fr))`, with non-card children (hints, sign-in progress) spanning all columns. Measured: 1680px viewport → frame 1351px, 4 columns of 313px, side padding 14/14, no horizontal overflow, no clipped button; 1024px → 2 columns; the frame squeezed to the real popup width (400px) → `display:flex`, 1 column, identical to the app window; narrow → wide → narrow returned the same columns.
- Taught: when a fixed-width app view is reused in a wide host, key the reflow on the view's own container, not a viewport media query or a host-side flag, so the native window cannot cross the threshold and stays untouched. Measuring trap: a 14px horizontal overflow came from an enter animation frozen at frame 0 (`translateX(14px)`, `currentTime 0`) in a test pane whose animation clock had stopped; finish the element's animations (`getAnimations().forEach(a => a.finish())`) before reading layout, or a transient transform reads as a layout bug.
- Verdict: covered (§8.C container queries, §8.I round trip)
- Action: no change.

### 2026-11-01 — Minh Spark Company · full add-task form in a kanban column

- Space Read: form · balanced · STEP 4 (ops rem scale) · DENSITY 5 · RIGOR 8 · label ↔ input 4, field ↔ field 12, card inset 12, form card ↔ task list 12 (separated by the card's own surface).
- Did: replaced a one-line quick-add with a labelled form (title, note, due date, priority, project) inside a 396px column. Measured: label → input 4px, every field gap 12px, inset 12px, no horizontal overflow at 1600, 1200 and 375px. First pass put date/priority/project in `repeat(auto-fit, minmax(6.5rem, 1fr))`: three tracks of 118px fit, but the empty native date input painted `mm/dd/yyy` and clipped the last character under its calendar icon (value dates like `11/06/2026` fitted, so the bug only showed while empty). Second pass: `display:flex; flex-wrap:wrap; gap:12px 8px` with `flex:1 1 8rem` on each field. At 370px inner width date and priority sit at 181px each and project wraps to a full 370px row; the wrapped row keeps the same 12px gap as the field stack, so the ladder holds.
- Taught: size a native date or time input from its empty placeholder plus the picker icon, not from a filled value. When the last item of a field row may wrap, use flex-wrap with a basis instead of an auto-fit grid, so the orphan spans the full row rather than sitting in half a track, and set row-gap equal to the form's field gap.
- Verdict: covered (§8 reflow, §6 proximity ladder)
- Action: no change.

### 2026-11-02 — Circular 3D cafe seating within one compact group

- Space Read: 3D cafe furniture group · packed · STEP inherited from scene proportions · DENSITY 7 · RIGOR 8 · four inward-facing stools share radius 1.85 around a counter of outer radius 1.35, preserving a central pickup lane.
- Did: removed two detached tables and moved four stools from two rows at z=2.22/3.85 to angles ±60°/±120° on the counter's radius. Cushion radius 0.24 leaves a 0.26 gap to the counter edge; seat top rises from 0.47 to 0.65. Reserved depth shrank from 5.7 to 3.7 scene units (35%). Updated actor seats, inward yaw, cup rest points on the counter at radius 1.12 and height 0.98, and furniture collision regions from the same seat coordinates. Verified the built local app visually in Chromium; 23 focused animation/navigation checks passed, including clear former table locations at office widths 30/42/60 and continuous cup ownership over both guests' cycles.
- Taught: furniture belongs to its service surface through proximity and a shared radial anchor; compacting the visual arrangement also requires moving the actor and collision anchors so the freed space remains usable.
- Verdict: covered (§6 proximity and §8.H motion preserves the scale), applied to scene units and shared furniture anchors.
- Action: no skill rule change.

### 2026-11-02 — A stocked circular beverage station with reachable tool groups

- Space Read: 3D service counter · packed · STEP inherited from scene proportions · DENSITY 7 · RIGOR 8 · group tools by task on the existing 0.72–1.35 annulus, while the front pickup and return trays remain open.
- Did: stocked 22 named equipment groups without enlarging the counter. Coffee works at the rear, matcha on the left and cold drinks on the right. Measured conservative world-space bounding-box corners for every equipment group: the bean jar initially reached radius 1.36061 beyond the 1.35 edge; moving its centre from (-1.06,-0.65) to (-1.04,-0.64) brought the maximum equipment radius to 1.33838. Tools used by the worker sit within two fixed 0.44 arm segments rather than stretching the old 0.14 limb as far as 1.594. Pickup, turning, pouring and release use separate eased phases; the matcha whisk stays inside the bowl during the full 15-second M stroke. Chromium renders of sifting, water, whisking, pouring and milk were inspected, and the full project suite passed 360 checks with 9 focused drink-bar checks.
- Taught: compact grouping needs both a surface budget and a reachable working anchor. A tool can fit the countertop while its handle remains out of reach; measure the handle that the animation actually grips, then preserve that anchor through turning and release. Check the final prop bounds, including handles and lids, against the surface edge.
- Verdict: covered (§6 proximity, §8.H motion preserves the scale), applied to equipment and animated hand anchors in scene units.
- Action: no skill rule change.

### 2026-11-02 — Reach limits must apply to every actor, not just the worker

- Space Read: shared 3D actor interactions · balanced · STEP inherited from model proportions · DENSITY 6 · RIGOR 9 · immutable limb lengths and shoulder anchors constrain every target, regardless of activity.
- Did: a follow-up screenshot exposed the cafe guest's stretched arm after the bartender alone had been corrected. Replaced shared unlimited arm stretching with two fixed segments: upper length inherited from each model and lower length 0.9 times the upper, giving body-local maximum reaches 0.266 (Claude), 0.304 (Codex) and 0.456 (Antigravity). Updated coffee delivery trays, fridge access steps and handle-following route, classroom pullout tools, rack controls, console grips and pool mechanical bridge. The cafe service route now climbs before each tread; a 120Hz raycast test checks feet against the real stair meshes instead of only checking endpoint height. Inspected Chromium renders for games, study, pool, cafe and fridge. Final build passed and the complete suite passed 367 checks, including immutable geometry, unit mesh scale, fixed joint lengths, unchanged shoulders, reachable contact and seek determinism.
- Taught: fixing one owner of an interaction misses the other participant. Audit every caller of a shared reach routine and every independent rig; check actual geometry and joints, not just a scale property. Reposition the actor or the service mechanism for distant targets rather than increasing the allowed arm length. For a route over steps, verify the foot height against the solid tread at intermediate frames, not only the destination.
- Verdict: covered (§6 proximity and §8.H motion preserves the scale), extended verification to all participants and solid route geometry.
- Action: corrected the earlier partial visual acceptance; no new skill rule.

### 2026-11-02 — PS5 and speaker must occupy separate shelf footprints

- Space Read: 3D TV equipment group · packed · STEP inherited from scene proportions · DENSITY 6 · RIGOR 9 · separate console and speaker volumes and anchor all equipment to the same shelf top.
- Did: the right speaker overlapped the PS5's conservative footprint by 0.155 × 0.300 × 0.065 scene units. Moved the PS5 centre from (1.02,-0.78) to (1.08,-0.80), moved both speakers symmetrically from x=±0.95 to ±0.80, and seated equipment at shelf y=0.43. The console stand now starts exactly at 0.43, body and tilted panels rest at its 0.022 top, and the cable follows the new rear connector. Final bounds: speaker-to-stand gap 0.055, stand-to-right shelf edge 0.055, no volume intersection. Inspected a close Chromium render and the fresh local build; build and 6 existing game checks passed.
- Taught: an apparent misaligned object may be two independently placed objects occupying the same volume. Measure their complete footprints, including stands, before changing the silhouette; use the shelf top as one vertical anchor and derive tilted-panel bottoms from their rotated extent.
- Verdict: covered (§4 shared anchors and §6 proximity), applied to 3D equipment footprints.
- Action: no skill rule change.

### 2026-11-02 — Desktop controls need physical surface anchors and preserved moving geometry

- Space Read: 3D agent workstation · packed · STEP inherited from model proportions · DENSITY 7 · RIGOR 9 · keep controls on the desktop and move the seat into fixed-length arm reach.
- Did: moved the shared seat offset from 0.95 to 0.58 scene units instead of lowering the keyboard and mouse trays toward distant actors. Controls stay at tray y=0.76 on a 1.78 by 0.82 desk; mouse body height changed from 0.045 to 0.035 relative to the tray to meet its surface. Keyboard contact now uses a real keycap top, including its 0.003 press travel, and the pressed key is under the hand. The full office static merge initially consumed the moving meshes and reduced instanced keycaps to static geometry; preserving only the animated descendants retained all 56 keys on each of 60 workstations. Chromium checks found no missing controls after the real full-office build; real keyboard/mouse contact error across the three full-size models was below 2.3e-16 scene units. A regression test also checks full and small models against the real moving key surfaces after static meshes are removed.
- Follow-up correction: the first contact checks proved proximity but missed handedness. With faces along local +Z, anatomical right is local -X; an agent turned toward the desk therefore needs the mouse at positive desk X and the negative-X arm must hold it. Swapped mouse ownership to that arm, moved the keyboard centre from +0.05 to -0.10 and its depth from 0.32 to 0.29, and placed the mouse pad at positive X (0.36 normally, 0.64 for the broad model). The visible keyboard-to-pad gap is now 0.09 or 0.11 scene units; small controls scale with their actor. Moved the phone back to clear this workspace. Signed actor-right assertions now accompany real keycap/wrist checks; all six model/size combinations pass. Inspected right-side Chromium renders and a fresh clip of all three models; the full suite passed 378 checks.
- Follow-up pose correction: hand contact alone also missed body clearance. Claude and Codex faces overlapped the keyboard footprint after seats were pulled forward. Their full-size desk seat now sits at z=0.75 (previously 0.53/0.58) and rises by 0.12; the desk-only reaching pose places the shoulder on the forward side of the torso while preserving both limb lengths and restoring the original joint when leaving the desk. Compact torso yaw is halved and forward lean is capped at 0.035. The chair gas lift and pad follow the actual seated hip, and the backward seat offset eases with the sitting blend. A full-office 60-second simulation of both models in full and small sizes measured a minimum face-to-keyboard gap above 0.031 and maximum typing/mouse contact error below 3.2e-9 scene units. Added core-geometry clearance and neutral-joint restoration checks to the existing regression. Removed two broad black floor supports under the footrest at the owner's request; one thin metal mount now joins the pad to the chair column. Inspected final side views and recorded a new clip; build and all 378 tests passed. Interaction acceptance must check both real hand contact and the surrounding body envelope.
- Two-hand correction: the broad-model condition still reserved Claude's right hand for the mouse during typing, so changing only the left-hand target did not satisfy a two-handed interaction. Typing now drives both hands with separate, half-cycle-offset key sequences; the mouse owns the right hand only in the mouse phase. Each Claude hand visits five real keycaps with a lifted travel phase before pressing the current cap. To keep both sides reachable without stretching limbs, the broad keyboard is centred at x=0 with width factor 2.2 (was x=-0.1 and factor 2), the right mouse moves to x=0.72 with a narrower pad, and the desk-only shoulder pose advances to z=0.27. The full-size keyboard-to-pad gap remains 0.0655 scene units and small controls preserve a proportional gap. Tests now require independent multi-key contact and horizontal wrist travel for each hand, and browser renders from both sides show both hands on the keyboard. The full 378-check suite and a fresh build passed.
- Taught: an isolated prop preview does not prove that its moving geometry survives the application's scene optimization. Verify the final scene graph and actual rendered contact surfaces; preserve dynamic descendants while leaving fixed furniture eligible for global batching. Resolve unreachable interaction by moving the seat and its actor together, keeping equipment on its intended surface.
- Verdict: covered (§6 shared anchors and §8.H motion preserves the scale), verified through full-scene batching and real key geometry.
- Action: no skill rule change.

### 2026-11-02 — Machine status popup as one responsive canvas surface

- Space Read: machine monitoring popup · packed · STEP 4 inherited from dashboard · DENSITY 8 · RIGOR 9 · one canvas owns the visible surface, with no duplicate profile or footer wrapper.
- Did: machine operation popups now contain only the existing status canvas, using zero wrapper padding and a width capped at 30rem. All three machines measured 480px wide on desktop with no profile, facts or footer. At a 375px viewport the popup measured 343px wide with its right edge at 351px and no horizontal overflow. Escape closes the popup; selecting a normal agent restores the normal agent card. Browser checks reported no page errors.
- Taught: a reusable card can switch to a canvas-only surface without shrinking the canvas through inherited card padding. Scope the variant to the selected content and verify the round trip back to the normal card, not only the compact state.
- Verdict: covered (§8 reflow and round trip, §6 proximity).
- Action: no skill rule change.

### 2026-11-03 — Admin dashboard: one gutter, flex headers that a grid rule silently overrode

- Space Read: admin dashboard (KPI row + chart/table column + side widgets + paginated tables + right drawer) · packed · STEP 4 inside tables, 8 layout · DENSITY 7 · RIGOR 8 · one 12px gutter for every card gap, 16px card inset.
- Did: rebuilt the minhspark.com admin sub-tabs of Minh Spark Company. Measured at 1440×960 (dashboard width 1121px): KPI gap 12, KPI-row-to-board 12, board column gap 12, side column 352px, card inset 16 (+1px border), four KPI cards equal height 166px. At 320px all four tabs had page scrollWidth = clientWidth and no clipped KPI value; wide tables scroll inside their own container. Three silent failures were caught only by measuring: (1) the card header was written as `.pw-card-head { display:flex }`, but the existing `.viz-card > header { display:grid }` (0,1,1) beat it (0,1,0), so the total pill wrapped under the title; fixed by matching the same selector shape `.viz-card > .pw-card-head`. (2) A reset button turned into a grid list item still inherited `.ops-shell button { justify-content:center }`, which centres the auto-sized grid track, so activity rows looked centre-aligned even with `justify-items:start`; fixed with `grid-template-columns:minmax(0,1fr); justify-content:stretch`. (3) A 4-up widget row first collapsed to 2-up at the real width because its container breakpoint (72rem) sat above the measured container (1121px); lowered to 60rem after measuring.
- Also: a 7–8 column table in a 737px main column overflowed by 47–65px; merged secondary columns into stacked cells (time under the reference, refund under the net amount) instead of shrinking type — final 755/755px.
- Taught: when adding a layout rule beside an existing component, give it at least the specificity of the rule it must replace (same selector shape), and measure the computed `display` rather than trusting the class. Any reset applied to a button that becomes a grid container must also reset `justify-content`. Set container-query breakpoints from the measured container width, not the viewport.
- Verdict: refinement (§4 alignment ownership and §12 cascade), the cascade check generalises.
- Action: logged; no rule text change yet (fits existing §12 cascade guidance).

### 2026-11-03 — Nested form popup anchored to its drawer, not the viewport

- Space Read: modal form inside a right-hand detail drawer · balanced · STEP 8 inherited · DENSITY 5 · RIGOR 8 · four fields two-up, header 16/16/0/24, body 4/24/24, footer 12/24, matching the existing task popup.
- Did: replaced the always-visible "Thêm đơn thủ công" block at the bottom of the Minh Spark Company customer drawer with a "Thêm đơn" button beside the "Đơn của khách" heading that opens a popup. The first version used `position:fixed` centred on the viewport. At 1440px it looked right, but at 800px the fixed app sidebar (a separate stacking context) painted over the left third of the popup. The popup now sits in an absolute layer that has the same box as the drawer (`top/right/bottom:0; width:min(42rem,100%)`, grid `place-items:center`, 16px padding), and the popup is capped at `min(34rem,100%)`. Measured centring at 1440px: drawer 751–1424, popup 816–1360 (left 65, right 64). At 800px: drawer 243–784, popup 260–768, with 16px inset on both sides and body scrollWidth ≤ clientWidth. The focus trap had to keep the popup's backdrop interactive; the backdrop class was added to its inert exclusion list.
- Taught: a dialog opened from inside a panel should be anchored to that panel's box, not the viewport, when any fixed chrome can overlap the viewport centre. Verify at the narrowest width where that chrome overlaps the content, not only at desktop width.
- Verdict: covered (§8 reflow, §9 focus), logged as a placement check.
- Action: no skill rule change.

### 2026-11-03 — Visually hidden caption escaped its scroller and shifted the whole panel

- Space Read: admin detail pane with inline edit form · balanced · STEP 8 inherited · DENSITY 5 · RIGOR 8 · action row Xác nhận/Huỷ at the top of the pane, fields two-up, order blocks with 12/16/16 inset.
- Did: replaced the Minh Spark Company customer/order popups with in-place editing. While the popup existed, its layer made `.ops-main` `position: relative`. A chart's visually hidden `<figcaption class="pw-sr">` (`position:absolute`, no `top`/`left`) then took `.ops-main` as its containing block but kept its static position deep inside the scrolling `.ops-content`, 1133px down a 736px shell. The `overflow:hidden` shell gained scrollable overflow and focusing the form scrolled it by 382px, leaving the lower half of the screen blank. Measured with a scan for elements whose bottom exceeded the shell, then fixed with `top:0; left:0` on `.pw-sr`; shell scrollHeight went from 1133 to 736 and scrollTop stayed 0.
- Taught: give every visually hidden absolute element explicit `top/left` (or `inset:0` + clip). Without them it sits at its static position, which can land outside a scroll container whose ancestor becomes the containing block, and an `overflow:hidden` ancestor will still scroll programmatically on focus.
- Verdict: gap (§12 cascade / implementation, sr-only pattern).
- Action: logged; candidate for the sr-only snippet in references/implementation.md.

### 2026-11-03 — Inline editor stacked into one column because the detail pane was too narrow

- Space Read: admin list + detail split with an inline edit form · balanced · STEP 4 · DENSITY 5 · RIGOR 8 · six customer fields in full rows, label↔input 8 < field gap 12.
- Did: the Minh Spark Company customer editor rendered inside the detail pane of a 22rem list + pane split. The field grid used `repeat(auto-fill, minmax(min(100%,12rem),1fr))`, which needs ≥ 396px for two columns; the pane gave the form 286px, so every field stacked vertically and the owner asked why. While editing, the split now drops the list (`[data-editing] { grid-template-columns: minmax(0,1fr) }`, list `display:none`), caps the form at 60rem, and the editor grid uses a 15rem minimum. Measured at 1280×800: form grid 832px, three columns of 269px with 12px gaps, six fields in two full rows (top 0 and 67); previously one column of 286px with six rows.
- Taught: an auto-fill grid's column count is decided by its container, not the viewport. Compute the two-column threshold (2 × min + gap) and compare it with the measured container before blaming the grid. For a data-entry form inside a narrow detail pane, give the editor the pane's sibling space while editing, and choose the column minimum so the field count fills whole rows at the expected width.
- Verdict: refinement (§4 grid sizing, §8 container-driven reflow).
- Action: logged; no rule text change.

### 2026-11-03 — A taller sibling cell pushed the neighbouring inputs down (grid `align-content` default)

- Space Read: admin order form, 3-column field grid · balanced · STEP 4 · DENSITY 5 · RIGOR 8 · inputs in one row share one top edge; label→input 4 < field row gap 12.
- Did: added a purchase-date field with a row of quick-pick chips ("Hôm nay", "Hôm qua") under its input in the Minh Spark Company order editor. The chip row made that cell 83px tall instead of 55px; the grid stretched the two neighbouring cells to 83px, and because each `.pw-field` is itself `display:grid` with the default `align-content: normal` (stretch for auto rows), the extra 28px went into the label row. Measured before: purchase input top 86px, expiry and reference inputs 100px (14px off). Fix: `.pw-field { align-content: start }`. After: all three input tops 86px, label→input gap 4px in every cell, next row at 162px (83 + 12 + 67).
- Taught: when a field wrapper is a grid or column flex and the parent grid stretches rows, pack the wrapper's own rows to the start (`align-content:start`, or `justify-content:flex-start` for flex). Otherwise any helper text or chips added under one input silently shift the label/input pair in every sibling cell. Measure input tops across the row, not cell tops — the cells were all aligned while the inputs were not.
- Verdict: refinement (§4 alignment ownership, §6.C label↔input unit).
- Action: logged; no rule text change.

### 2026-11-03 — Text date field plus calendar button kept on the same input line as its neighbours

- Space Read: admin order form, 3-column field grid · balanced · STEP 4 · DENSITY 5 · RIGOR 8 · input + 36px icon button inline (gap 4), calendar popover 17rem anchored under the field.
- Did: replaced a native date input (its display follows the browser locale, so dd/mm/yyyy could not be forced) with a text input and a square calendar toggle in a flex row (`gap:0.25rem`, input `flex:1; min-width:0`, toggle `flex:none` 36×36 to match the 36px input height), quick-pick chips below, and an absolutely positioned calendar (`top: calc(100% + 0.25rem)`) so opening it never moves the grid. Measured at 1280px: the three row inputs and the toggle all start at 86px and are 36px tall; day cells 32px tall (≥ 24px target).
- Taught: when an inline control joins an input inside a grid cell, size it to the input's computed height and keep the popover out of flow; then re-measure input tops across the row, not only inside the edited cell.
- Verdict: covered (§4 alignment, §9 targets).
- Action: logged; no rule text change.


### 2026-11-04 — A `flex:none` action bar never wrapped, so the header clipped its last buttons

- Space Read: admin detail pane header (title block + action bar) · balanced · STEP 8 inherited · DENSITY 5 · RIGOR 7 · buttons keep their size; the bar wraps inside the pane instead of overflowing.
- Did: the Minh Spark Company customer profile header grew from two to four actions ("Thêm đơn", "Thêm email khác", "Sửa thông tin", "Xoá khách"). The header is `display:flex; flex-wrap:wrap`, the bar inside it was `.pw-pane-head > .pw-action-bar { flex:none }` with its own `flex-wrap:wrap`. Because the bar itself could not shrink, its width stayed max-content (538px) inside a 285px header, its own wrap never triggered, and the last two buttons were painted 225px past the pane edge (pane scrollWidth 566 vs clientWidth 341 at an 800px viewport). Fix: `flex:0 1 auto; min-width:0` on the bar, buttons stay `flex:none`. After: pane scrollWidth 341 = clientWidth, buttons in two rows (tops 144 and 188, 8px row gap), none with scrollWidth > clientWidth.
- Taught: `flex-wrap` on a container only fires when that container is given less than its max-content width. A wrapping group nested as a flex item must be allowed to shrink (`flex-shrink:1; min-width:0`); keep `flex:none` on the leaves (buttons, badges), not on the group that holds them. Re-measure whenever an action set grows.
- Verdict: refinement (§4.C which item yields, §8 reflow).
- Action: logged; no rule text change.

### 2026-11-04 — A fifth KPI card: column count keyed to the card count, not a blanket repeat(4)

- Space Read: dashboard KPI row · balanced · STEP 4 inherited (gap 12px) · DENSITY 6 · RIGOR 8 · five equal tracks share one 12px gutter; the longest value ("4.852.000₫") must never truncate.
- Did: added a "Lợi nhuận" card to the Minh Spark Company minhspark.com overview, making five KPI cards in a row built for four (`repeat(4, minmax(0,1fr))`). Rather than change every KPI row, the renderer now writes `data-count="${cards.length}"` and the CSS adds `.kpi-cards[data-count="5"] { repeat(5, …) }`, with container steps 3 columns at ≤ 68rem and 2 at ≤ 48rem; the existing 48rem/20rem rules list `[data-count="5"]` too so the higher-specificity selector cannot override them. 68rem = 5 × 13rem minimum card + 4 × 0.75rem gaps. Measured: 1600px viewport 5 × 243px with 12px gaps; 1200px 3 + 2 × 286px; 900px and 400px 2 columns; every `.kpi-value` scrollWidth ≤ clientWidth; narrow → wide round trip back to 5 columns.
- Taught: when one instance of a shared row component gets an extra cell, key the track count on the cell count (a data attribute from the renderer) and give it its own container breakpoints; repeat the attribute selector inside the narrower existing breakpoints, or the more specific base rule silently wins over them.
- Verdict: covered (§8.B columns from content demand, §11 #17 layout stays in CSS).
- Action: logged; no rule text change.

### 2026-11-04 — An HTML panel laid over a 3D screen mesh with CSS3DRenderer: no manual view-offset shift

- Space Read: in-scene TV screen (HTML over a WebGL plane) · balanced · STEP 8 · DENSITY 5 · RIGOR 7 · the HTML box must cover the mesh edge-to-edge at every zoom; header↔body 24, columns 32, items 16, label↔value 8.
- Did: replaced the canvas-textured LED wall in the Minh Spark Company 3D office with a YouTube TV built as HTML (2400 design px wide, height = 2400 × meshHeight / meshWidth) and placed with three.js `CSS3DRenderer`: copy the mesh's `matrixWorld` into the `CSS3DObject`, then scale by `meshWidth / 2400`. The orthographic camera uses `setViewOffset` to keep the room clear of a left sidebar and a top HUD. A first version also translated the CSS3D layer by that offset (`shiftX, shiftY`); measured result: the HTML box sat at 777,230 while the mesh's black area started at 655,162, exactly the 122 / 68 px offset too far. Removing the manual translate: box 655,162 · 534×134 at home zoom, 290,70 · 1264×318 after zooming in, edges on the mesh border both times.
- Taught: CSS3DRenderer already folds the camera's view offset into its CSS camera transform, so do not shift its layer again. Set the HTML element's aspect ratio from the mesh's own width/height instead of a fixed design height, and verify by comparing the element's bounding box with the visible mesh edges at two zoom levels.
- Verdict: gap (overlay alignment for 3D scenes is not covered).
- Action: logged; no rule text change.

### 2026-11-04 — Framing a tilted in-scene screen: fit by its projected height, centre in the free area

- Space Read: in-scene YouTube app on a tilted 3D screen · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · the screen must fill the free viewport (right of a 244px sidebar, below a 136px HUD) at 94% without touching either.
- Did: added a "fit screen" button to the Minh Spark Company YouTube TV. Zoom = min(freeWidth / meshWidth, freeHeight / projectedHeight) × 0.94, where projectedHeight = |(top − bottom of the mesh in world space) · camera up|, so the screen's tilt toward the camera is counted instead of its raw height; the camera target is the ground point on the view ray through the mesh centre. Measured at 1600×950: screen box 1275 px wide = 94% of the 1356 px free width, vertical centre 543 = centre of the free band (136–950). Before, manual zooming left the search bar of the screen under the HUD.
- Taught: to frame a tilted surface, measure its height along the camera's up vector, not its own height, and centre it on the free area that the view offset already describes; then verify the element's bounding box against the free area, not the window.
- Verdict: gap (camera framing of overlays is not covered).
- Action: logged; no rule text change.

### 2026-11-04 — Rebuilding YouTube desktop at 1.5x inside a 2400×1350 in-scene screen

- Space Read: YouTube desktop on a 2400×1350 TV · balanced · STEP 6 (YouTube's own ramp × 1.5) · DENSITY 5 · RIGOR 8 · masthead 84, guide 360, grid 3 columns gap 24 / rows 60, avatar↔text 18, thumbnail↔details 18.
- Did: the Minh Spark Company CEO screen was raised to 16:9 and its YouTube app redrawn to match the owner's screenshot of real YouTube Premium. Every size is YouTube's 1x value times 1.5 (the screen is 1.5 × a 1600 CSS px desktop): masthead 56→84, guide 240→360 (mini 72→108), guide row 40→60 with radius 10→15, search 640×40→960×60, chip 32→48, avatar 36→54, title 16/22→24/33, meta 14/20→21/30. Measured in the DOM: column gap 24, row gap 60, avatar→text 18, thumbnail→details 18, masthead 84, guide 360, three 639px tracks. The 4K player is a separate 3840×2160 box scaled by min(W/3840, H/2160) and, in the miniplayer, by 600/3840 with its corner radius divided by the same factor (18 / 0.156 ≈ 115).
- Taught: when cloning a known product UI at a non-1x canvas, take the product's 1x spacing ramp and multiply it by one factor instead of inventing a new ramp; any element drawn in a different scaled coordinate space (here the player box) needs its radii and insets divided by that space's scale. Third-party iframe chrome cannot be resized, so rendering it at 3840 px for 4K makes its controls ~1/3 size; flag that trade-off instead of hiding it.
- Verdict: refinement (§10 recipes assume native scale; scaled clones need the single-factor rule).
- Action: logged; no rule text change.

### 2026-11-04 — Office tool UI on a localhost page: inline table links fell under the 24px target

- Space Read: office forms + result tables (Recipt Tools web UI) · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · label↔input 8 < field↔field 16 < group 24, card inset 24.
- Did: built a 5-tab localhost UI (statements, contracts, customer editor, invoice drop zone) on one 8px ramp: `.field` gap 8, `.grid` gap 16, `.stack` gap 24, card padding 24, controls min-height 40. Measured at 320 px on every tab: `scrollWidth` = 320, no horizontal scroll. The audit of targets under 24×24 found the inline "open folder / download" text links in result tables at under 24 px tall (plain inline text at 15px / 1.5). Fix: `.link, td a { display: inline-flex; align-items: center; min-height: 24px; min-width: 24px }`; re-measured 0 of 8 links under 24 px, layout unchanged.
- Taught: text links that act as row actions inside a table are interactive targets too; an inline run of text is only as tall as its line box, so give them an inline-flex box with a 24px floor instead of padding that would change the row rhythm. Audit with a DOM pass over every visible `button, a` in each tab, not only the primary buttons.
- Verdict: covered (§9 target floor); this records the table-link case and the cheap fix.
- Action: logged; no rule text change.

### 2026-11-05 — A fixed sidebar ate the width of the densest editor; collapse it to icons while that editor is open

- Space Read: office app shell (Receipt Tools, desktop only) · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · sidebar 248, page padding 32, card↔card 24, label↔input 8 < field↔field 16.
- Did: moved the top tab bar into a 248px left sidebar with grouped, icon-led items. Measured at 1366 px: the slip editor's line-item table (min content 1162 px) now had a 493 px viewport and scrolled sideways, worse than before the sidebar. Fix with CSS only: `.app:has(#slip-editor:not([hidden])) { --sidebar: 72px }`, nav labels visually hidden (accessible name and `title` kept), and when the editor has no file preview (`.slip-editor:has(#slip-preview > p.hint:only-child)`) the two-column grid becomes one column. Re-measured: sidebar 72 px, table viewport 1113 px; no page-level horizontal scroll on any of 8 tabs at 1366 and 1024 px.
- Taught: adding persistent chrome is a width budget decision for the densest workflow, not only for the landing page. Measure the widest working surface (here a data-entry table's scrollWidth vs clientWidth) before and after; when it regresses, shrink the chrome contextually with `:has()` on the open editor instead of shrinking the table's columns. An empty side panel should release its column.
- Verdict: gap (§8 covers viewport reflow, not chrome competing with an in-page dense editor).
- Action: logged; no rule text change.

### 2026-11-05 — Ultrawide ops dashboard: a page cap, a half-empty row and a width leak behind a fixed sidebar

- Space Read: bot operations dashboard (Gemera, light only) · balanced to packed · STEP 8 · DENSITY 7 · RIGOR 8 · page gutter clamp(16px, 1.6vw, 32px) shared by topbar and content, section 24, card gap 16, card inset 20.
- Did: the owner's screenshot put the sidebar at 139 image px; it is 220 CSS px, so scale 0.63 and a real viewport of about 3175 CSS px. Rebuilt the view at that width and measured: content 1800px wide starting at x=793 while the topbar control sat at x=244, so 573px of misaligned empty space on the left. Removed the cap, so both left edges land on x=252. A panel alone in a two-column grid left half its row empty; paired it with the short schedule panel at 1fr/2fr. Replaced an inline `auto-fit, minmax(180px, 1fr)` stat row, which left orphans and outranked every media query, with explicit 6/3/2 columns. Added `min-width: 0` to the flex item beside the fixed sidebar: at 390px one 940px table had widened the page to 992px. Checked 7 widths × 5 tabs: 35/35 with `scrollWidth` = viewport, and a 390 → 3175 → 1440 → 390 → 3175 round trip returned identical columns and heights.
- Taught: derive the owner's viewport from a known fixed-width element in their screenshot before judging a layout, because a capped layout looks fine at every width the agent normally tests. A breakpoint ladder that ends in `max-width` is a decision about the widest screen, so check it against the widest screen actually in use. When a row holds one short card beside full-span siblings, pair it with another short card instead of stretching it.
- Verdict: refinement (§8 and §9.D cover reflow and the `min-width: 0` leak; reading the real viewport from a screenshot was not written down).
- Action: logged; no rule text change.

### 2026-11-05 — Excel statement: compute wrapped row heights, then calibrate against AutoFit in real Excel

- Space Read: A4 billing table in Excel (Receipt Tools) · packed · STEP 4 · DENSITY 8 · RIGOR 9 · description column wraps, numbers share one right edge, total label sits next to the amount.
- Did: 127/336 descriptions were cut at column width 29.43. Widened to 40, wrapped, set explicit row heights from Pillow text measurement, right-aligned every numeric column with one number format, merged the total label A:H right-aligned against the amount column, removed stray formulas below the table, and set A4 fit-to-one-page-wide with a repeating header. The first estimate made rows of one line as tall as two. Real Excel gave column px = width x 8 for Arial 11, line height 14.25pt, and a wrap boundary at about 319-323 measured px. After calibration, AutoFit across 20 files and 336 rows: 0 rows too short, 3 slightly tall, 0 `###` cells.
- Taught: a spreadsheet cannot be judged from file properties. openpyxl reported Calibri while the theme rendered Arial, so measure with the font Excel reports. Calibrate an estimated row height by comparing it with AutoFit on all real rows, and choose the padding so an error can only make a row taller, never clip it. Put a total label next to its value; a label across empty numeric columns detaches it from the number it names.
- Verdict: gap (§14 covers documents, not spreadsheet row and column calibration).
- Action: logged; no rule text change.

### 2026-11-05 — Answer form trapped in a capped pane: move the action up, not the scrollbar

- Space Read: agent question form inside an ops overview · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · label↔description 0, option↔option 8, block↔block 12–16, row min-height 44.
- Did: the form sat in a detail pane capped at clamp(400px, 55dvh, 640px), below KPI cards, with a second scrollbar on the page. Measured 1280×900: pane 480px tall holding 1337px of content, form 792px. Moved the pending question into a full-width band directly under the page heading, turned options into `repeat(auto-fit, minmax(min(100%, 16rem), 1fr))` and fields into `minmax(min(100%, 20rem), 1fr)`, set the free-text row on one line. Result: form 390px at 1280×900 and 403px at 1024×768, both fully inside the viewport with no scroll; a real mouse run confirmed selection and send.
- Taught: when the primary action of a screen needs scrolling inside a nested scroller, measure `scrollHeight` against `clientHeight` for every ancestor, then relocate the action to where the width is, because tightening gaps alone would not close a 2.8× overflow. Separately, count how often a live view replaces its DOM: at one swap per 3 s, a press spanning a swap lands on a new node and the click is lost, so hold the swap from pointerdown to pointerup.
- Verdict: refinement (§8 covers reflow; nested-scroller height budgeting for a primary action was not written down).
- Action: logged; no rule text change.

### 2026-11-05 — Phone popup under a fixed logo: size the popup to the free band, not to the viewport

- Space Read: floating agent popup on a phone HUD · balanced · STEP 4 · DENSITY 5 · RIGOR 8 · popup must sit between the fixed logo pill and the bottom-right buttons with one 12px gap each side.
- Did: at 375×812 the popup ran top 40 to bottom 740 while the logo pill (higher z-index) ended at 68, so the logo hid the popup title by 28px and the buttons covered its footer by 40px. Anchored it at `bottom: 7.75rem` and set `max-height: calc(100dvh - 7.75rem - edge - logo height - gap)`. Measured gaps afterwards: 12px top and 12px bottom at 375×812 and 320×568, no horizontal scroll, `elementFromPoint` on the title returns the popup. Content still scrolls inside the popup (738px in 608px).
- Taught: raising the popup's z-index would only swap which element is hidden. When fixed chrome sits at both ends, compute the popup's height budget from those elements and verify with `elementFromPoint` on the title, not only with rectangles.
- Verdict: refinement (§8 covers reflow; the height budget between fixed chrome on phones was not written down).
- Action: logged; no rule text change.

### 2026-11-05 — Spreadsheet preview with many columns: allot widths from measured words, not character counts

- Space Read: source spreadsheet viewer · packed · STEP 4 · DENSITY 8 · RIGOR 9 · 15 columns must fit a 901px panel with no scrollbar inside the table.
- Did: the table used `width: max-content` with a 100px minimum per cell and a 580px inner scroller: 1909px wide in an 886px panel. Switched to `table-layout: fixed` and computed each `col` from canvas `measureText`: the longest word sets the minimum, the longest line sets the wish, spare width fills wishes. Removed the inner height so the header sticks under the page's own jump bar. Measured 9 sheets at 1280 and 1500: `scrollWidth` equals `clientWidth`, 0 clipped cells, only tokens without spaces wrap.
- Taught: a first pass sized by character count broke "NGÀY" mid-word because Vietnamese capitals run wider than digits, so measure with the real font. When word minimums exceed the panel, lower a cap on long tokens step by step before allowing a scrollbar, and enable horizontal scrolling only for the sheet that still cannot fit, because a blanket media query would keep sticky headers off everywhere.
- Verdict: refinement (§8 covers overflow; measured column allotment for dense tables was not written down).
- Action: logged; no rule text change.

### 2026-11-05 — Link beside a button in a form footer: one action group, one owner of the gap

- Space Read: agent answer form footer · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · note text left, actions right, 8px between actions, 40px control height.
- Did: added an anchor next to the send button. Grouped both in one actions wrapper that owns the auto margin and the 8px gap, and removed the auto margin from the buttons inside it. Measured: link and button 40px tall with an 8px gap at 1024px, and 44px with the same gap on a touch width of 320px, where the group wraps under the note with no overflow.
- Taught: a button-only selector leaves an anchor styled as a button at a different height. Extend every state selector (base, hover, focus, coarse pointer) to the anchor, then compare measured heights.
- Verdict: covered (§3 single-owner gap, §9 targets).
- Action: logged; no rule text change.

### 2026-11-05 — Inputs without a type attribute skipped the form styling

- Space Read: settings form in a price card · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · three fields in one row, 16px field to actions, 41px controls.
- Did: added an edit form for prices using the page's field class. Measured the inputs at 21px tall while sibling forms had 41px, because the stylesheet targets `input[type=text]`. Added the attribute: inputs 41px, buttons 41px, 16px to the actions row, no page overflow at 1280px.
- Taught: an attribute selector silently misses a control that relies on the default type, so the form looks broken only at render time. Measure control heights against a sibling form rather than reading the markup.
- Verdict: covered (§9 targets, §3 gap owner).
- Action: logged; no rule text change.

### 2026-11-05 — Inline form row and a collapsible card: buttons above the inputs, filters flush with the table

- Space Read: price ledger edit row and unmatched-rows panel · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · buttons share the input row's edges, 16px between every block in the panel.
- Did: the actions cell in a four-column form grid stretched to label plus input height and centered its buttons, so they sat 14.5px above the inputs. Added `align-self: end` to that cell: 0px offset at the top and bottom at 1500px, 16px under the last field once it wraps at 375px. In a `<details class="card">` styled as a flex column with a 16px gap, the summary also had a 12px margin (28px to the hint), while the filter grid touched the table (0px). Removed the summary margin and gave the table a 16px top margin: 16/16/16. Set `white-space: nowrap` on table headers: header 56px to 36px, no horizontal scroll at 1500px.
- Taught: in Chrome, the children of `<details>` after the summary sit in the `::details-content` slot, so the details element's own flex `gap` only spaces the summary from that slot, not the blocks inside it. Measure each gap between the children instead of trusting the card's gap value.
- Verdict: refinement (§4.C covers bottom-aligned rows; the `<details>` gap boundary was not written down).
- Action: logged; no rule text change.

### 2026-11-05 — Filter bar with the submit button stacked inside the last field

- Space Read: document search filter · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · every control on one bottom edge, 16px between tracks, 40px controls.
- Did: the third field held both a checkbox and the submit button in its column, so in an `auto-fit` grid the row ended at 761px while the inputs ended at 635px (1024px viewport). Moved the button into its own track, set `align-items: end` on the form grid, gave the checkbox label `min-height: 40px` to match the inputs, and used `minmax(0, 2fr) minmax(176px, 1fr) max-content max-content` with two columns at ≤1100px and one at ≤640px. Measured at 1560: all four controls end at 590px with 16px gaps; at 1101 the select keeps 176px; at 1024 and 800 two rows share their bottoms; at 320 one column, no horizontal overflow; 1560 → 1024 → 1560 returns the same geometry.
- Taught: a first pass with `minmax(0, 1fr)` for the select squeezed it to 116px at 1024, too narrow for its longest option, while the `max-content` tracks kept their width. Give a select a floor sized to its longest option, and move the breakpoint up rather than letting it shrink. Parsing the markup also found a malformed closing tag that hid one option.
- Verdict: covered (§4.C bottom-aligned rows, §8.I round trip).
- Action: logged; no rule text change.


### 2026-11-05 — Generated contract: a template's hard page breaks left most of a page empty

- Space Read: Word contract filled from a template · airy · STEP 6pt · DENSITY 3 · RIGOR 6 · each article follows the previous one at the template's own article spacing, page count matches the count the contract states.
- Did: the template had `<w:br w:type="page"/>` at the start of the "Điều 4" heading and a second one in the empty paragraph after the signature block. Exported via Word to PDF and measured text bounds: before, 5 pages, page 3 ended 131.9/841.9pt (710pt blank) and page 5 was fully blank. The export step now removes hard page breaks from article headings and trailing empty paragraphs, and sets keep-with-next on every article heading; the template file stays untouched. After: 3 pages, matching the contract's "gồm 03 trang"; space above Điều 4 is 12.5pt against 12.7pt above Điều 3 and 11.1pt above Điều 5–6.
- Taught: §14.G covers using a real page break and not faking one with Enter, but not the reverse case: a hard break inherited from a template goes stale once filled-in data changes the length of earlier sections. In generated documents, replace hard breaks before headings with keep-with-next, and check the trailing empty paragraphs for a break that adds a blank last page. Measure in Word's own PDF export (text bottom per page) rather than reading the XML.
- Verdict: refinement (§14.G).
- Action: logged; no rule text change.

### 2026-11-05 — Line-item table: untyped inputs, a dark native datalist, and fixed columns that starved the free-text cell

- Space Read: slip line-item table inside a form · balanced · STEP 8 · DENSITY 6 · RIGOR 8 · every control in a row shares one 36px box, one radius, one font and one vertical centre.
- Did: row inputs built in JS had no `type`, so the `input[type=text]` rule skipped 14 of them across three tables (13.3px font, 0px radius, grey 118 border beside 8px-radius selects). Added `input:not([type])` to the selector. The datalist popup rendered dark because the page left `color-scheme` at `normal` and Chrome followed the OS theme; set `color-scheme: light` on `:root`. Gave number columns preferred widths (88/120/112px) so the free-text column takes the slack: at 1500px description 186 → 462px. At 1024px that starved description to 55px, so added a 160px floor and narrower widths below 1280px (description 160px, wrapper 771/771, six digits fit a 64px input). Delete button 41 → 36px and amount `line-height: 36px`: input, button and amount text centres all at 22.5px. Invoice rows: `vertical-align: middle`, all centres 22px. 375 → 1500 → 375 returned identical geometry; at 375 the table scrolls inside its wrapper, page width unchanged.
- Taught: a native picker (datalist, select popup, date picker) takes its theme from `color-scheme`, not from page CSS, so a light-only page must declare `color-scheme: light` or its popups follow the OS dark mode. In an auto-layout table, preferred widths on narrow columns hand all slack to the free column at wide viewports but starve it at narrow ones; pair them with a floor on the free column and measure at the narrowest common laptop width, not only the wide one.
- Verdict: refinement (§4.C rows, §8.I round trip; the `color-scheme` / native-popup link was not written down).
- Action: logged; no rule text change.

### 2026-11-06 — Printed form with dotted fill-in lines at two paper sizes

- Space Read: printed sales receipt · balanced · STEP 2mm · DENSITY 6 · RIGOR 9 · labels and values share one baseline, fill-in lines end on one right edge, one sheet in A5 and in A4.
- Did: built the sheet in mm for A5 (136mm content, 6mm page margin) and scaled it for A4 with `zoom: 1.414` and an 8.5mm margin. With `align-items: flex-end` the label sat about 2px below its value, because the value box carries min-height, padding and a dotted border; `align-items: baseline` put them on one line. "SỐ LƯỢNG" wrapped in a 16mm column at 2.8mm type; 18mm with `white-space: nowrap` fixed it. Chrome print-to-PDF measured: A5 148×210mm, 1 page; A4 210×297mm, 1 page; 24 item rows flow to 2 pages with the table header repeated.
- Taught: for a label beside a ruled fill-in value, align by baseline, not by box bottom, since the ruled box is taller than the text. Scaling one mm layout with `zoom` keeps every ratio across paper sizes; verify each size through print-to-PDF page size and page count, not the on-screen view.
- Verdict: refinement (§4.C shared baselines, §12 print).
- Action: logged; no rule text change.
### 2026-11-06 — Sparse matrix table that overflowed sideways, and action rows on a phone

- Space Read: price grid inside a card · packed · STEP 4/8 · DENSITY 8 · RIGOR 9 · numbers right-aligned per column, service names on one line, every value visible without a sideways scroll.
- Did: the grid had one column per paper size, 16 of them almost empty, so at a 697px card the table scrolled and hid its right half. Kept six columns that most services use (A0 to A5) and moved rare sizes into one "Khổ khác" column of `paper + price` buttons in a wrapping flex row (gap 4 / 12). Table width at the same card went from 1000+ to 645/645 with all 56 prices still present and editable. Cell inline padding 12 → 8, last column floor 200 → 140 closed the final 3px. On the recent-files table, a 528/301 scroller hid the date and download action at 375px; below 640px each row became a two-column grid (document spans both, date left, actions right), giving 301/301. A 48px select and button share one bottom edge with `align-items: flex-end`, and the row breaks by container query on the card, not the viewport, because the sidebar changes the available width. Fixed 52px format badge min-width so title text starts on one x across DOCX and XLSX rows (was 4px apart).
- Taught: when a matrix is sparse, the fix for sideways scroll is not smaller type; split dense columns from rare ones and let rare values carry their own label in a wrapping cell. Prove nothing was lost by counting priced cells before and after. Rows holding actions must not rely on an overflow scroller at phone width, since the action column is the part that disappears. A short varying-width badge before a text column needs a min-width, or the text column jitters between rows.
- Verdict: refinement (§8.B column demand, §9.D no-wrap labels, §4.C flex yield).
- Action: logged; no rule text change.

### 2026-11-06 — The same sparse price grid, back to one column per size, fitted instead of split

- Space Read: price grid inside a card · packed · STEP 4 · DENSITY 9 · RIGOR 9 · every paper size keeps its own column, all 20 columns visible without a sideways scroll at 1280px and wider.
- Did: the owner rejected the "Khổ khác" grouping from the entry above and wanted each size back in its own column. Restored 19 paper columns plus the service column, then fitted them: cell padding 8 → 4px (service column left edge 8px), grid text 15 → 13px, and 12px at 1360px and below; paper headers wrap only at spaces (each word in a `white-space: nowrap` span, so `A3->A4` no longer broke at the hyphen); headers right-aligned over their numbers; service names may wrap. Measured table vs wrapper: 1440px viewport 1064/1064, 1280px 916/916 (932/916 before the 12px step), 0 cells with `scrollWidth > clientWidth`. Below about 1250px the table still scrolls inside its own wrapper; the page does not.
- Taught: splitting rare columns out is a layout decision the reader may not accept when their habit is to scan by column position; ask before regrouping a matrix someone already reads every day. When every column must stay, budget the width: at a fixed column count the floor is the sum of the widest value per column plus padding, so padding (×2 per column) and one font step are the levers, and header text should wrap only at word boundaries so the header never sets the column's minimum width. A hyphen is a line-break opportunity, so codes like `A3->A4` need a no-wrap span.
- Verdict: refinement (§8.B column demand, §9.D no-wrap labels).
- Action: logged; no rule text change.

### 2026-11-06 — Custom video controls drawn inside a 4K player that is scaled down

- Space Read: video player overlay · balanced · STEP 8 (in 3840-wide player px) · DENSITY 4 · RIGOR 7 · control size is set in the frame that gets scaled, so the on-screen size is size × scale, not the CSS number.
- Did: the YouTube iframe is built at 3840×2160 so it streams 4K, then scaled 0.625 into a 2400px TV that is itself scaled again by the 3D scene; the native control bar ended at about 13 CSS px per button. Hid it (`controls: 0`) and drew our own bar inside the same scaled box: buttons 160, icons 96, seek track 16 (24 on hover) in an 80 hit band, knob 48, time 64px tabular, title 80/104, gaps 16/24, insets 64/40, menu rows 144. Measured at a 1024px viewport: buttons 42.7 CSS px (about 3.3× native). Seek uses `event.offsetX / clientWidth` on the track, which Chrome maps through the CSS transforms, so the click landed at 321 s of 634 s for a click at the middle.
- Taught: inside a box that is scaled for a quality or layout reason, size controls in the box own unit and verify the rendered `getBoundingClientRect` size, since the CSS number is multiplied by every ancestor scale. For seek or scrub positions under transforms, use `offsetX` on the captured target instead of `clientX - rect.left`, which breaks under 3D transforms. In fullscreen the UA stylesheet resets `transform` to none, so the overlay needs its own `zoom` to keep the same proportion.
- Verdict: refinement (§9 targets measured after transforms; §8.E overlay bands).
- Action: logged; no rule text change.

### 2026-11-06 — A resume row above a video grid, and a status pill that became a button

- Space Read: video browse grid + player control row · balanced · STEP 6 (inherited 18/24/36/60 from a 1.5× layout) · DENSITY 5 · RIGOR 8 · the new row must share the grid's columns, and a short pill must keep a full-height target in a row of 160px buttons.
- Did: added a "continue watching" row above the existing three-column grid by reusing the same grid class. Measured in 2400 design px: chips → heading 36, heading → grid 18 (2:1), row → main grid 60 (the grid's own row gap), first thumbnails share the left edge and width. A 54px dismiss button sits 12/12 inside the thumbnail corner, on the same inset as the duration badge. A 6px progress bar sits flush at the thumbnail's bottom edge, below the badge's 12px inset, so they never touch. In the 160px control row the live label became a real button; its 80px pill height stayed, and `::after { inset: -40px 0 }` extended the hit area to the row height without moving anything (`elementFromPoint` 4px above the pill still returned the button).
- Taught: when a label turns into a control inside a row of larger targets, extend the hit area with a pseudo-element instead of growing the pill, so the row's visual rhythm stays and the target matches its neighbours. Verify with `elementFromPoint` outside the painted box, not by reading the CSS.
- Verdict: covered (§6.B ladder, §6.C parent owns the gap, §9 targets).
- Action: logged; no rule text change.

### 2026-11-06 — Thumbnail action buttons and queue rows in a scaled player menu

- Space Read: video card + player menu · balanced · STEP 6 on cards, STEP 8 in 4K player px · DENSITY 5 · RIGOR 8 · a new corner action reuses the inset of the corner action beside it; a three-button row keeps the menu's row height.
- Did: the add-to-queue button sits top-left of the thumbnail at 12/12, size 54, the same inset and size as the dismiss button top-right (measured 12, 12, 54×54 in 2400 design px). Queue rows keep the menu's 144 min-height with three 112 buttons, gap 8; the long title takes `flex: 1 1 auto; min-width: 0` with ellipsis, so buttons never shrink (title scrollWidth 696 = clientWidth 696 in a 576 CSS px row).
- Taught: nothing new; the title yields and the buttons hold, per the flex-yield rule. Hidden-until-hover actions need a `hover: none` fallback so touch screens still see them.
- Verdict: covered (§4.C flex yield, §9 targets).
- Action: logged; no rule text change.

### 2026-11-07 — Ribbon dropdowns clipped by a scrollable toolbar

- Space Read: office-ribbon editor chrome · packed · STEP 4 · DENSITY 8 · RIGOR 9 · a menu opened from a toolbar must escape the toolbar's box, not grow it.
- Did: in a Word-style editor every ribbon dropdown (font list, colour grid, margins) was `position: absolute` inside `.ribbon-body`, which has `overflow-x: auto` so the ribbon can scroll sideways on narrow screens. Setting one axis to `auto` makes the other compute to `auto` too, so the 572px font menu was cut at the ribbon's bottom edge (ribbon 122px tall, only the search box showed). Fixed in the shared popover hook, not per menu: on open, a layout effect sets the menu to `position: fixed`, `left = clamp(8, anchor.left, innerWidth − menuWidth − 8)`, `top = anchor.bottom + 4`, `max-height = innerHeight − top − 8`, and repeats on `resize` and on `scroll` in capture phase so it follows the ribbon when it scrolls. Measured at 1440×900: menu 132→703 (572px) against ribbon bottom 204, `position: fixed`, `elementFromPoint` 20px above the menu's bottom edge returns a node inside the menu.
- Taught: `overflow-x: auto` alone still clips vertical overflow, because `visible` cannot pair with a non-visible value on the other axis. A horizontally scrollable toolbar therefore needs its popovers anchored with fixed (or portalled) positioning; fix it once where the popover is opened so every menu inherits it, then verify with the rendered rect and a hit test below the toolbar.
- Verdict: refinement (§8.E overlays and stacking).
- Action: logged; no rule text change.

### 2026-11-07 — Visually hidden labels widened the whole page from inside a scroller

- Space Read: admin data table · packed · STEP 4 · DENSITY 8 · RIGOR 9 · a wide table scrolls inside its own wrapper, and nothing inside it may widen the page.
- Did: a 12-column applications table sat in `.table-wrapper { overflow-x: auto }`, with one `position: absolute` visually hidden `<label>` per row. At 768px the document measured 1121px wide (`scrollWidth`), although the wrapper itself reported 301px at 320px and clipped the table correctly. No positioned ancestor existed between the labels and the page, so the labels used the page as their containing block and escaped the wrapper's clip. Adding `position: relative` to the wrapper brought the document to 753px at 768px and 320px at 320px, with the wrapper still scrolling (client 301, scroll 1250).
- Taught: `overflow` only clips absolutely positioned descendants when the scroller, or something inside it, is their containing block. Any scroller that holds visually hidden or absolute children needs `position: relative`. To find the culprit, measure `documentElement.scrollWidth` first, because the table and the wrapper both look correct.
- Verdict: refinement (§8 reflow).
- Action: logged; no rule text change.

### 2026-11-07 — Paged document editor: gaps that exist on screen must collapse for export

- Space Read: doc-editor · packed ribbon + airy paper · STEP 4 · DENSITY 8 · RIGOR 9 · a 24px gap between pages on screen, with headers and footers aligned to the page margins and every chrome gap taken from one scale.
- Did: pages are absolute sheets behind one continuous editor, with widget spacers pushing content past each page's margins and `--page-gap: 24px` on the paper. Print and raster export set `--page-gap: 0`, so the layout height becomes an exact multiple of the page height and each page can be cut by offset; a 4-page A4 export measured 595.5×842.25 pt per page in the PDF. Layers that must not appear in the output were hidden with `visibility: hidden` instead of being removed, because removal changes the geometry that pagination already measured. Icons in export tiles shrank in a flex row until they got `flex: none`.
- Taught: a decorative gap between pages belongs in one variable, so export can collapse it instead of recomputing offsets. When rendering a clone of a measured layout, hide with `visibility` and keep the box. Also, a rule filter that matches descendants with `querySelector` misses the root element, so rules on the root (here the cell padding variables) silently vanish; wrap the root in a holder before filtering. The symptom was shorter table rows in the PDF than on screen.
- Verdict: refinement (§12 implementation, print).
- Action: logged; no rule text change.

### 2026-11-07 — Side panel header: title wrapped beside its summary

- Space Read: doc-editor side panel · packed · STEP 4 · DENSITY 8 · RIGOR 9 · a panel title stays on one line, its summary sits under it on the same left edge, and the close button keeps the right edge.
- Did: the review pane header put the title ("Khung xem lại · 2 mục") and a summary line as two flex siblings in one row beside the close button. In a 319px pane the title wrapped onto two lines while the summary took the right half. Grouping both in one column (`display: flex; flex-direction: column; gap: 4px; flex: 1; min-width: 0`) and `white-space: nowrap` on the title fixed the wrap, but the group inherited centring from the header and the title sat 27px right of the summary (title x 1245, summary x 1218). Adding `align-items: flex-start; text-align: left` to the group put both at x 1193, exactly the header's 12px padding, with the title one line (19px) and 4px to the summary.
- Taught: when two siblings fight for one row in a narrow panel, stack them in their own column instead of shrinking type, and set the column's cross-axis alignment explicitly, because a header that centres its children will centre the new group's lines too. Verify with the left x of each line, not a screenshot glance.
- Verdict: covered (§6 proximity, §3 gap ownership).
- Action: logged; no rule text change.

### 2026-11-07 — Centred modal overflowed a phone because the backdrop grid track grew to the dialog

- Space Read: spreadsheet editor dialogs · balanced · STEP 4 · DENSITY 6 · RIGOR 8 · label↔input 6 < field↔field 12, and every dialog fits a 375px screen with an equal side margin.
- Did: dialogs sit in `.dialog-backdrop { display: grid; place-items: center; padding: 20px }` with an inline `width` (460–760px) and `max-width: 100%`. At 375px a 700px dialog still measured 700px wide. The implicit grid column sizes to the item's content, so `100%` resolved against a 700px track and clamped nothing. Clamping the dialog alone (`max-width: min(100%, calc(100vw - 32px))`) shrank it to 343px but left it at x 149–199, centred in the still-700px track. Adding `grid-template-columns: minmax(0, 1fr)` to the backdrop gave every dialog 335px with 20px on both sides and `documentElement.scrollWidth − innerWidth = 0`, including the older Goal Seek dialog. In the same pass, zeroing `.field` margins inside the new dialog body (the body owns a 12px `gap`) left fields in nested columns touching (0px); giving the column wrappers their own flex `gap: 12px` and removing the leftover `margin-bottom: 12px` on two blocks restored a single owner per gap (measured 12,12,12,12,12; label→input 6).
- Taught: a grid item's percentage `max-width` is relative to its track, and an auto track grows to the item, so a centring grid needs `minmax(0, 1fr)` before `max-width: 100%` means "the screen". Measure left and right offsets, not just width. When a container takes over gap ownership from child margins, every nested wrapper needs its own `gap` too.
- Verdict: refinement (§8 reflow, §3.A gap ownership).
- Action: logged; no rule text change.

### 2026-11-07 — Template thumbnails in a fixed-height flex column lost their titles

- Space Read: app dashboard · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · thumbnail pages share one height so the template row aligns, and each page shows its title in full above the mock content.
- Did: Minh Spark Office home template cards draw a mock page (`.tt-page { height: 152px; display: flex; flex-direction: column; gap: 8px }`) holding a title, a few 4px lines and a small chart or table. Two of four pages hid their titles: the column overflowed (`scrollHeight` 160 and 187 against `clientHeight` 150), and flex shrank the title row first, so it painted over the next row instead of pushing the content down. `.tt-page > * { flex-shrink: 0 }` stopped the squeeze but left the overflow; raising the page to 168px (21 × 8), dropping a 4px top margin, tightening bullet rows to 8px with a 6px gap and the bar chart to 48px brought all four to `scrollHeight == clientHeight` (166 = 166).
- Taught: in a fixed-height flex column, children shrink silently instead of overflowing, and the first casualty is often the title. Set `flex-shrink: 0` on the rows that carry meaning, then measure `scrollHeight` against `clientHeight` for every card, not one screenshot.
- Verdict: refinement (§4.C flex rows, applied to the column axis).
- Action: logged; no rule text change.

### 2026-11-07 — Fixed update pill grew past the status bar's reserved band; ring tile corners cut the stroke

- Space Read: app status bar + update dialog · balanced · STEP 8 · DENSITY 6 · RIGOR 8 · reserved right band = pill right offset + widest pill + the bar's own item gap; the logo tile stays inside the progress ring's inner edge.
- Did: Minh Spark Office's fixed update pill (`right: 16px`) gained a 16px progress ring/check and longer labels. Measuring every label the state machine can show, the widest ("Cài bản mới 10.12.10" + check) was 177px, so the status bar's `padding-right: 176px` left the pill overlapping its last items. Reservation = 16 + 177 + 12 (the bar's inter-item gap) = 205 → snapped to 208px; worst-case clearance 15px. In the update dialog an 84px tile with 24px corners sat inside a 104px ring (r 50, stroke 4, inner edge 48px): the rounded corners reach 18√2 + 24 ≈ 49.5px from the centre, so the later-painted tile covered ~1.5px of the stroke at the four diagonals. An 80px tile reaches 16√2 + 24 ≈ 46.6px, inside 48, leaving an 8px ring-to-tile gap.
- Taught: a space reservation for a fixed overlay must be computed from the overlay's widest reachable state (enumerate every label and icon combination), not from the state on screen. For a rounded square nested in a ring, check the corner distance `(w/2 − r)·√2 + r` against the stroke's inner radius, not the tile's half-width.
- Verdict: refinement (§8.E overlay reservation, §7 optical/geometry check).
- Action: logged; no rule text change.

### 2026-11-08 — Picker dialogs: off-scale 2px cell gaps, and a fixed preview column squeezed the grid on a phone

- Space Read: insert dialogs (picker grids) · packed · STEP 4 (inherited `--doc-gap`) · DENSITY 7 · RIGOR 9 · cell↔cell 4 < group↔group 20 (12px gap + 8px heading pad), heading text→grid 4; every target ≥24px.
- Did: Minh Docs' Insert dialogs (symbols, icons, 3D models, SmartArt, charts) were built without the skill. Measured live at 1280px and 390px before touching CSS: the symbol recent row, symbol set list, icon grid and shape grid used `gap: 2px` and the set rows `padding: 6px 8px`, all off the editor's 4px scale; filter chips were 26px tall. At 390px the 3D and SmartArt dialog bodies scrolled sideways (`scrollWidth/clientWidth` 312/310 and 336/310) because `.insert-graphic-editor` kept `minmax(240px, 300px) minmax(0, 1fr)`, and the icon dialog did not overflow at all but its fixed `210px` preview column left the icon grid 84px wide, one cell per row. Snapping every gap to `--doc-gap-1` (4px), set rows to 4px 8px padding (28px tall), chips to 28px, giving the thumbnail list `display: flex; flex-direction: column; gap: 12px` (group separation 20px to the heading text, 4px heading to grid), and collapsing `.insert-graphic-editor, .insert-icon-layout` to `minmax(0, 1fr)` below 760px gave: no body overflow in all five dialogs at 390px and 1280px, icon cells 48px with several per row at 390px, every control ≥24px except 18px colour swatches, which pass the 2.5.8 spacing exception with an 8px edge gap.
- Taught: a fixed-width side column in a two-column dialog can fail on a phone without any horizontal overflow, because the flexible column absorbs the shortfall and its grid collapses to one cell per row. Measure the content column's width or cell count at the narrowest width, not only `scrollWidth`.
- Verdict: covered (§2 scale, §11 #2 magic numbers, §9.D reflow, §6.B ladder).
- Action: logged; no rule text change.

### 2026-11-08 — Resize handles: 12px visual, 24px hit area centred on the edge, pushed out on tiny objects

- Space Read: doc editor object chrome (images, tables, text boxes, videos) · balanced · STEP 4 · DENSITY 6 · RIGOR 8 · handle visual 12px, hit area 24px centred on the edge or corner, handle centres at least 24px apart.
- Did: Minh Docs' image handles were 10px boxes placed by the library at `top: 0; left: 0` inside the image wrapper, so on a 24×16 inline flag the eight handles covered the whole picture. Each handle became a 24×24 hit box with a 12px `::before` square (`inset: 6px`), offset by `-12px` so its centre sits on the outline. Measured centres on a 240×160 image: corners at (0,0) and (240,160), edges at (120,0) and (240,80). Two measurement traps showed up first: the image kept its 4px block margin inside the wrapper and, as an inline element, an 8px baseline gap below it, so bottom handles sat at y 167 instead of 160 (fixed with `display: block; margin: 0` on the image inside the wrapper, the margin moved to the container). For objects under 48px in a dimension the edge handles are hidden and the corners move out by `max(0, (24 − size) / 2)`; on the 24×16 flag the corner centres measured 24px apart horizontally (0 → 24) and vertically (−4 → 20), so no two 24px hit circles overlap. Tables got a move button 24px with a 4px gap outside the top-left corner (`top/left: -28px`) and a corner sizer on the same 12/24 geometry.
- Taught: for on-object chrome, separate the drawn handle from its hit box and centre the hit box on the outline. Keep handle centres ≥24px apart by pushing them outward on small objects (WCAG 2.5.8 spacing exception) instead of shrinking the hit area, and drop the mid-edge handles once the side is under twice the hit size. Measure handle centres against the object's own box, after removing any margin or inline baseline gap the wrapper adds.
- Verdict: refinement (§9.A target size and spacing exception, applied to resize handles).
- Action: logged; no rule text change.

### 2026-11-08 — Scaled slide previews: size text in container units, not a guessed divisor

- Space Read: editor side pane (design suggestions) · balanced · STEP 4 (inherited from sibling panes) · DENSITY 6 · RIGOR 8 · title↔description 4 < card parts 8 < card↔card 12, pane inset 16.
- Did: Minh Slides' Designer pane rendered a 16:9 mini preview of each layout with `font-size: max(3px, fontSize / 7)`, a fixed guess that matched no real width. The stage is 960px wide; the preview measured 254px (252 inside its border). With `container-type: inline-size` on the preview and every slide length (font size, padding, corner radius) converted as `px / 960 * 100cqw`, a 32px title measured 8.4px, the exact 252/960 ratio, and it keeps that ratio if the pane width changes. Pane 320px, list padding 16px, card gap 12px, horizontal overflow 0.
- Taught: when a thumbnail re-renders a fixed-size canvas, express every canvas length in container query units relative to the canvas's design width instead of a hand-tuned divisor. The preview stays proportional at any width, and the only number to keep correct is the canvas width.
- Verdict: refinement (§12 implementation, scaled previews).
- Action: logged; no rule text change.

### 2026-11-08 — Same ribbon clipping in the Slides editor; effect icon tiles on the 4px scale

- Space Read: Slides ribbon galleries + dropdowns · balanced · STEP 4 · DENSITY 6 · RIGOR 8 · gallery card 58×52 holds a 24px tile + 10px label; full gallery tiles 28px; menu rows tile 24px.
- Did: Minh Slides repeated the Docs bug: `.ppt-ribbon-body { overflow-x: auto; overflow-y: hidden }` clipped every dropdown, so the full transition gallery opened at y 250 while the ribbon ended at 176 and `elementFromPoint` inside the menu returned the canvas. One layout-effect hook on the ribbon body now fixes all three dropdown classes with `position: fixed` at anchor bottom + 4, clamped 8px from the viewport, `max-height = innerHeight − top − 8`. Measured: gallery 157→756 visible, add-animation menu 154→892 visible, both hit-tests inside the menu. Emoji gallery glyphs became lucide icons in tinted tiles (24/28/36px, radius 6/8/10, glyph 14/16/20 at stroke 1.75); every off-scale icon size (11/13/15/18/22) snapped to 12/14/16/24, and the 5 ribbon gallery cards measured 0 clipped labels.
- Taught: nothing new; the 2026-11-07 rule applied unchanged to a second editor.
- Verdict: covered (§8 overflow, §2 scale).
- Action: logged; no rule text change.

### 2026-11-08 — A control added to a fixed-height brand card: give it a grid cell, not a flex slot

- Space Read: HUD brand card (title + live status) · balanced · STEP 4 · DENSITY 7 · RIGOR 8 · title one line, status + control share row 2, card height fixed at 52px.
- Did: a language toggle was appended to the AI Agent Company brand header, which in HUD mode is a fixed-height (52px) flex column. The column had no room for a third child, so flex shrink squeezed the status line to 3px tall and the toggle overflowed into it. A first fix (two-column grid, toggle spanning both rows) cost the title 44px of width: it measured 145px against the 170px it needs and wrapped to two lines. Final layout: title spans both columns with `white-space: nowrap` (189px, one line), row 2 holds the status (`minmax(0, 1fr)`, ellipsis) and the toggle (`auto`, 32×24). Content measured y 21→63 inside the 16→68 card, 5px clear top and bottom; toggle meets the 24×24 AA target.
- Taught: before adding a control to a fixed-height card, count its rows. If a third flex child does not fit, place the control in an existing row's spare width with a grid cell, and let the tail-tolerant text (a live status) take the ellipsis, not the title.
- Verdict: covered (§4.C yield rules, §9.A target size).
- Action: logged; no rule text change.

### 2026-11-08 — Centering a GitHub README title: `align="center"`, not CSS

- Space Read: markdown-readme-header · balanced · STEP 8 · DENSITY 4 · RIGOR 5 · only the title line centred, body left-aligned.
- Did: the AI Agent Company README opened with a left-aligned `# AI Agent Company` and a language-switch line under the screenshot. The title became `<h1 align="center">AI Agent Company</h1>` and the language line was removed from both README.md and README.vi.md. GitHub's markdown API (`gh api markdown`, gfm mode) returned `<h1 align="center" dir="auto">`, so the sanitiser keeps the attribute; a `style="text-align:center"` would be stripped. The heading keeps its GitHub h1 rule and anchor because it is still an `h1` element.
- Taught: in GitHub-rendered Markdown, layout comes only from attributes the sanitiser allows. Centre a block with `align="center"` on the HTML element itself and confirm the output through the `/markdown` API before pushing; keep the body left-aligned.
- Verdict: gap (§14 Markdown says rhythm comes from the renderer, but not which alignment controls survive GitHub's sanitiser).
- Action: logged; no rule text change.

### 2026-11-08 — One "Tính năng" dropdown shared by three ribbons: portal it, size rows to the 44px target

- Space Read: ribbon dropdown list · packed · STEP 4 · DENSITY 7 · RIGOR 8 · icon↔text 12 < item inset 8 · group gap 12 above a heading that sits 4 above its rows.
- Did: Minh Office's own features (Minh PDF tab, VietQR, signatures, accounting macros, SQL, live market data, polls, brand palette…) were pulled out of the Docs, Sheets and Slides ribbons into one searchable list behind a "Tính năng" button beside Minh AI / Add-in. One component serves three ribbons with different button classes, so the panel renders through a portal to `document.body` with `position: fixed` at anchor bottom + 4, left clamped 8px from the viewport, `max-height = innerHeight − top − 8`; this sidesteps both ribbon bodies' `overflow` clipping without per-editor fixes. Rows are 44px minimum (28px icon tile, title 1.35 + description 1.4 line-height). Measured in Slides at 1440×900: panel 340×596 at (1092, 154), `elementFromPoint` inside the panel returns the panel's own search box; Sheets list of 22 items scrolls inside the panel, page does not scroll.
- Taught: nothing new; the 2026-11-07 overflow rule and §9 target sizes applied unchanged to a shared component.
- Verdict: covered (§8 overflow, §9.A targets, §6.B ladder).
- Action: logged; no rule text change.

### 2026-11-08 — Editable price column inside a read-only price table: match the numeric edge, not the input's own box

- Space Read: price-table editor (app UI) · balanced · STEP 8 (inherited `--space-*`) · DENSITY 6 · RIGOR 8 · input right edge on the same line as the read-only number columns, input height equal to the slip-row inputs.
- Did: Receipt Tools' "Bảng giá riêng theo khách" card puts one text input per row in a `.price-table` whose other numeric columns are plain right-aligned text. The input reuses the slip-table inset (`--space-half` × `--space-1`, `min-height: 36px`), gets `text-align: right` and a fixed `9rem` width so every row's input shares one column. Group rows (one contract service spanning several codes) get a 2px top rule instead of an extra card. Measured: input 135×36, its right edge 12px from the cell edge, the read-only "Khách đã trả" text also 12px from its cell edge, so digits line up across columns; at 320px the page is 320/320 wide, the table scrolls inside `.table-wrap` (808/645), no button clips.
- Taught: nothing new; the cell's padding owns the edge for both the input and the text, so right-aligned digits line up without per-column nudges.
- Verdict: covered (§4 numeric alignment, §8 isolated scroll container, §9.A targets).
- Action: logged; no rule text change.

### 2026-11-09 — Ultrawide dashboard: drop the content cap, let the content box pick the columns

- Space Read: workspace dashboard (app UI) · balanced · STEP 8 (inherited) · DENSITY 5 · RIGOR 8 · section gap 40 held at every width; only column counts change.
- Did: Minh Spark Office's home page capped `.ws-content` at `max-width: 1440px`, so on a 3440×1440 monitor (sidebar 248) about 1750px of the 3192px content box stayed blank on the right. The cap was removed and `.ws-content` became a size container (`container: ws-content / inline-size`). App cards step 1 → 2 → 3 → 5 columns at content 560 / 880 / 1440px; from 1800px "recent files" and "templates" sit side by side (`1.6fr | 1fr`), templates 2-up in the side column and 4-up from 2900px; the gutter rises 32 → 48px from a 2200px viewport. Templates moved from `auto-fill` to `auto-fit`: with 4 featured items at 1920px, auto-fill left two empty 0px tracks and the cards covered two thirds of the row, auto-fit gives 4 × 386px. Measured at 375 / 768 / 1280 / 1920 / 2560 / 3440: apps 1 / 2 / 3 / 5 / 5 / 5 columns, no horizontal scroll at any width, the two columns at 3440 end at 316 / 319px tall, and 3440 → 1280 returns to 3 columns in one flex column.
- Taught: before turning a wrapper into a size container, list the `position: fixed` descendants; `container-type: inline-size` adds layout containment, which makes the wrapper their containing block (checked here: the drop overlay and dialogs render outside `.ws-content`). For a short fixed list in a fluid grid, `auto-fit` fills the row; `auto-fill` keeps empty tracks.
- Verdict: refinement (§8.C container queries; the containing-block side effect is not written down).
- Action: logged; no rule text change.

### 2026-11-09 — Same dashboard on phones: two-up tiles, and an inline size the media query could not reach

- Space Read: workspace dashboard on phones · balanced · STEP 8 (inherited) · DENSITY 6 · RIGOR 8 · section gap 32, tile gap 12, page gutter 16 held from 320 to 430px.
- Did: at 375px the five app cards were one 96px row each (561px stacked) and four template cards 263px each, so "recent files" started at 1021px. Under a 560px content box the cards became two-up tiles (logo 40, chip 32 pinned top-right, text below; an odd last card spans the row via `:last-child:nth-child(odd)`, reaching through a `display: contents` label) and templates went two-up with 120px thumbs. Recent files now start at 807px at 390px and the scroll height fell about 900px. The logo kept 56px at first: `SuiteLogo` wrote `style={{ width, height }}`, which no stylesheet rule can beat. It now sets `--suite-logo-size` inline and the class reads `var(--suite-logo-override, var(--suite-logo-size))`, so a layout overrides it from an ancestor. Two more fixes from the same pass: in landscape (844×390, desktop sidebar kept) the search box was squeezed to about 90px; a container query on the main column under 720px hides action labels (each keeps an `aria-label`) and the search returns to 291px. "Tất cả" wrapped onto two lines inside the scrolling tab strip until the tabs got `flex: none; white-space: nowrap`. At 320px every header control now ends at x=304, inside the 16px gutter.
- Taught: (1) a container-query block must come after the base rules it overrides; `@container` adds no specificity, so the base `.ws-app` padding that appeared later in the file won. (2) A scrolling strip of labels needs nowrap children, or the row shrinks them before it scrolls.
- Verdict: covered (anti-pattern #17, §8.B small cells two-up, §4.C yield rules); the cascade-order note is a refinement of §12.
- Action: logged; no rule text change.

### 2026-11-09 · Minh Spark Office download page (public/tai-ung-dung.html)

- Space Read: marketing download page · airy · STEP 8 · DENSITY 3 · RIGOR 6 · section gap 96 (64 under 760px), card inset 32 (24 under 480px), two platform cards equal height with specs pinned to the card foot.
- Did: a one-line copy-to-clipboard command (`curl -fsSL <url> | bash`, 63 monospace chars) beside a 96px button overflowed a 326px code box at 1440 (scrollWidth 485) and showed a horizontal scrollbar. Letting it wrap broke `install-macos.sh` at the hyphen, because a hyphen is a soft-wrap opportunity. Fix: stack the command (code full width, button below, right-aligned; full width under 480px) and wrap only the URL in a `white-space: nowrap` span, released to `normal` under 480px so 320px still reflows. Copy reads `textContent`, so the span does not change what is copied. Checked: no element wider than the viewport at 1440, 375 and 320; buttons 48px, copy button 40px, FAQ rows 56px+.
- Taught: wrapping a command or URL needs an explicit "unbreakable" span; `overflow-wrap: anywhere` plus a hyphen breaks inside the filename first.
- Verdict: refinement (§9.D long values).
- Action: logged; no rule text change.

### 2026-11-09 — Fit-to-container for four editors: transform does not shrink the layout box, and a hidden pane freezes ResizeObserver

- Space Read: document/slide/PDF/image editors (app UI) · packed chrome, airy stage · STEP 4/8 (inherited) · DENSITY 7 · RIGOR 8 · the page/slide/image must fit the stage at every viewport; chrome rows scroll, never wrap.
- Did: Minh Spark Office's Docs, Slides, PDF and Photos editors each opened at a fixed 100% (A4 794px, slide 960×540, PDF 595px, image natural size), so at 390px the page was cut off. Each now measures its stage with a ResizeObserver and fits (Docs 47% at 390, 88% at 768, back to 100% from 1440; Slides 365 → 883 → 1843 → 365px wide across 390 → 1440 → 3440 → 390). A zoom the user picks wins until they choose "fit" again; Docs persists the user's zoom, not the fitted one. Slides scaled the canvas with `transform: scale()`, which keeps the 960px layout box, so in a centred flex container the left part was clipped and unscrollable. A wrapper sized to the scaled box, with the canvas pulled back by negative margins from two CSS variables (`(base × (s − 1)) / 2`), reserves exactly the visible box; the container uses `align-items: safe center` / `justify-content: safe center`. Measured headless at 8 viewports × 5 editors: no page-level horizontal scroll, no title/action overlap, slide, PDF page and image inside their stage everywhere.
- Taught: (1) `transform: scale()` never shrinks layout: reserve the scaled box yourself, and `place-items: center` in grid falls back to start for an overflowing item, so it cannot replace the offset. (2) If the measuring container is centred on the cross axis (`align-items: center`), it is only as tall as its content and the fit measures itself; stretch the measured box. (3) Observe through a callback ref (state), not `useRef` plus an effect: a container that mounts after the first render leaves the effect with `null` forever. (4) A hidden preview pane renders no frames, so ResizeObserver callbacks and CSS transitions never run; layout numbers taken there are stale. Verify in a visible or headless browser.
- Verdict: gap (no rule covers fit-to-container scaling or the transform layout-box trap; §8.I covers re-measuring cached sizes, not this).
- Action: logged; no rule text change.

### 2026-11-09 — Print mode for a whole office suite: n-up sheets need zoom, not transform, and named pages must stay on the top-level sheet

- Space Read: print output (paper) plus a Word-style print dialog (app UI) · balanced · STEP 1mm on paper, 8px in the dialog (gaps 8/16/24) · DENSITY 5 · RIGOR 9 · every sheet is an exact-paper-size box, margins in mm, auto margins shrink toward a 5mm hardware floor and centre the content.
- Did: Minh Spark Office prints Docs, Sheets, Slides, PDF and Photos through one portal (`#minh-print-root`, `@page { margin: 0 }`, named pages `mp-portrait` / `mp-landscape`). With 2 pages per sheet a 5-page contract printed 7 sheets: 3 correct landscape sheets and 4 blank ones. Two causes. (1) The page rules used a descendant selector, so the scaled portrait sheets inside each n-up slot also got `page: mp-portrait` and `break-after: page`. Scoping them to `#minh-print-root > .mp-sheet` did not remove the blanks on its own. (2) The slot scaled the inner A4 sheet with `transform: scale(0.5)`, which keeps the 297mm layout box, and each Docs page clone kept the whole document height (5711px) and was shifted up with `translateY`. Chrome paginated that unclipped layout overflow even under `overflow: hidden`. `contain: strict` or `contain: layout paint` on the slot collapsed the output to one page instead. Fix: scale n-up slots with `zoom` (the layout box shrinks with the content) and cut each Docs clone to one page (`margin-top: -pageTop`, `height: pageTop + pageHeight`, `overflow: hidden`). Print-to-PDF measured: 1-up 5 A4 pages, text block 25.4mm from left and right, 26.1mm from the top, articles continuing 16/32/48/64 with no repeats; 2-up 3 landscape sheets; 4-up 2 portrait sheets; PDF 3 pages with the page image at 5mm sides, centred; a 16:9 photo auto-landscape at 5/24.3mm, centred; a slide auto-landscape and centred.
- Taught: (1) in print, anything inside a sheet must not carry `page`/`break-*`; scope page rules with the child combinator. (2) A scaled thumbnail of a page inside another page must shrink its layout box (`zoom`), because paged media fragments layout overflow that `overflow: hidden` only clips visually. (3) Count pages in the PDF itself (PyMuPDF page count and text per page), not in the preview or the DOM: the DOM had exactly 3 sheets while Chrome printed 7.
- Verdict: gap (§12 print covers page size and margins, not nested scaled sheets or named-page leakage).
- Action: logged; no rule text change.

### 2026-11-10 — Generated CAD drawing set: place labels against an occupancy map, and route wires orthogonally

- Space Read: A3 MEP plan sheets (DXF, plotted by AutoCAD to PDF) · packed · STEP = label height (80–120 mm in model space, about 1.5 mm on paper) · DENSITY 8 · RIGOR 9 · no label may sit on another label, a device symbol, or the architectural background text it is drawn over.
- Did: a script converts a vector interior-design PDF into a gray DXF background, then draws lighting, socket, low-voltage and air-conditioning layers on 26 sheets. A checker that reads the DXF back (TEXT boxes estimated as 0.62 × height × characters, halign/valign honoured; INSERT boxes ±0.45 × symbol size) counted 7 label/label, 17 label/background-text and 23 label/symbol overlaps on 16 plan sheets. Fix: one occupancy list per build. Background text is registered right after the background is emitted, every device insert registers its box, and each new annotation tries candidate offsets (in place, then ±1.35 h steps up to 6 rows, then ±w/2 steps sideways) and takes the first slot clear by 0.25 h. Labels written before their neighbours' symbols existed still landed on symbols (6 left), so switch labels are now queued and placed after all fixtures on the sheet. Result: 0 / 0 / 0. Two more visible defects were not text: wiring drawn as straight minimum-spanning-tree edges ran diagonally through rooms (now L-shaped routes with Manhattan-distance MST), and a frame line from the copied title-block page crossed the notes block on every sheet because an exclusion rectangle missed it by 1.5 pt (the rectangle must contain the whole drawing item, so measure the item's rect, not the visible segment).
- Taught: (1) automatic label placement needs the obstacles registered before the label, so emit symbols first and labels last. (2) Measure overlap from the output file, not from the generating code: the checker caught a pass that the visual review had missed. (3) An overlap count of zero is not the end: re-render and look, because a label pushed six rows away is "clear" but no longer reads as attached to its device.
- Verdict: gap (the skill covers UI and documents; it has no rule for generated technical drawings or label collision avoidance).
- Action: logged; no rule text change.

### 2026-11-10 — Same CAD set, second pass: the checker's width model was wrong, so "zero overlaps" still overflowed on paper

- Space Read: A3 MEP sheets plotted by AutoCAD · packed · STEP = text height · DENSITY 8 · RIGOR 9 · copied legend and note text must stay inside its table cell and its column.
- Did: the owner sent four crops after the first pass reported zero overlaps: legend text running past cell borders, two note columns overlapping each other and the title block, a riser line through a box title, and legend symbols overlapping. Root cause: the checker estimated width as 0.62 × height × characters, but AutoCAD sizes a TrueType TEXT by cap height, so the real width is 1.396 × height × (Arial advance width in em), measured by comparing DXF heights with span boxes in the plotted PDF (1.396 on every sample, which is 1 / Arial's 0.716 cap height). Uppercase Vietnamese ran about a third wider than the estimate. With the real metric (PIL `getlength` on arial.ttf / arialbd.ttf) the same file measured 9 text/text, 18 line-through-text and 57 frame overflows. Fixes: each copied PDF span gets a width factor equal to source span width / AutoCAD width (clamped at 0.45), own labels take a `maxw` that sets a width factor down to 0.7 and then shrinks the height, plan legends switched to 4 columns with the row height derived from the free band and symbols capped to the row height, riser circuit lists got their own bus per column, and a frame line from the copied page was excluded by containing its full rectangle. The checker also wraps MTEXT by word with the same metric. Result on 32 sheets: 0 / 0 / 0, and the plotted pages matched.
- Taught: (1) calibrate the measuring model against the renderer before trusting a zero: one plotted page and a ratio check would have caught it in the first pass. (2) When text is copied from a PDF into another renderer, preserve the source extent (width factor), not the source font size, because the fonts differ.
- Verdict: gap (no rule about cross-renderer text metrics or calibrating overlap checkers).
- Action: logged; no rule text change.

### 2026-11-10 — Review-queue toolbar: two button rows in one box must share column tracks

- Space Read: admin dashboard review queue (light theme, iframe in a hub) · packed · STEP 4 (existing 4/8/12 literals) · DENSITY 7 · RIGOR 8 · the four bulk buttons of row 1 and the four review buttons of row 2 sit on one set of columns; channel headers beside each other are one height.
- Did: each bucket toolbar had row 1 = "Chọn tất cả / Đã chọn" + a 4-column action grid, and row 2 = a separate 4-column grid. Above a 720px container the action grid took `flex:1 1 0` after the selection text, so its columns started 158/118/79/40px to the right of row 2's (measured at 1440px: row 1 left edges 433/673/913/1153, row 2 275/555/834/1113). Fix: wrap the selection label and count in one `.ch-sel`, and in the container query make the toolbar a `max-content minmax(0,1fr)` grid; row 1 becomes `display:contents`, `.ch-sel` spans both rows in column 1 with a vertical hairline, and both 4-column grids live in column 2. Measured after: row 1 and row 2 left edges identical at 360, 768, 1100, 1440, 1920 and 3175px, no button with `scrollWidth > clientWidth`, no page overflow. Two smaller fixes in the same pass: side-by-side channel headers measured 34 and 36px (a 3px-padded refresh button in one of them), so every bucket below sat 2px lower in that column; a shared `min-height:40px` made all three 40px and the bucket titles share one top. And `.panel h3{display:flex;gap:8px}` turned "(", the count span and ")" into three flex items, rendering "( 5 )"; wrapping the bracketed count in one span fixed it in five titles. Card action buttons (Giữ / Sửa hashtag / Edit / Xoá) wrapped 3+1 in a 340px card; a 2×2 grid (4 columns at a 480px card container) pinned with `margin-top:auto` in a flex-column card puts them on one line per grid row (measured identical tops per row).
- Taught: (1) a leading label in only one of two stacked button rows silently shifts that row's columns; give the label its own column spanning both rows so the button grids share tracks. (2) A flex heading turns every text run into a flex item, so punctuation around an inline count gets the heading's gap; wrap the count with its brackets.
- Verdict: refinement (§4.C/§4.D cover shared spines and subgrid for cards, not a label that exists in only one row of a stacked toolbar).
- Action: logged; no rule text change.

### 2026-11-10 — Quota Control / scoped quota titles: wrap the countdown before hiding the window name

- Space Read: tray quota card · packed · STEP 4 (inherited) · DENSITY 9 · RIGOR 9 · keep the complete model group and limit window readable inside the existing card gutter.
- Did: Antigravity gained distinct Gemini, Claude/GPT and Argon weekly/five-hour labels. In the real React metric row at a 284px card width (256px content), the Vietnamese Argon title required 139px but received only 110px beside a 140px reset countdown; Claude/GPT needed 118px and received 110px. At a 256px card width (228px content), the title slot shrank to 82px. Scoped the change to Antigravity cards: the label flex row wraps, its row gap inherits --uc-row-gap (4px normal / 3px compact), and the title keeps its intrinsic width up to the content width with normal wrapping. The countdown retains its right alignment and moves to its own line when needed. Chromium measurements of all five real metric components in Vietnamese/English at 284px and Vietnamese at 256px then showed full title widths (139/118px), no clipped titles, zero title/countdown overlap, and no row overflow.
- Taught: a group name and its trailing weekly/five-hour qualifier form one meaningful label. When a fixed countdown consumes its space, let the sibling move to another flex line instead of ellipsizing away the qualifier. Keep the rule scoped to the provider whose longer labels need it.
- Verdict: covered (§8.C component width, §9.D dynamic text at its widest value).
- Action: logged; no rule text change.

### 2026-11-10 — Receipt Tools sidebar: fit the nav to the viewport height with height media queries, not a scrollbar

- Space Read: app sidebar navigation (light theme) · balanced · STEP 8 (existing `--space-*` tokens; 4 inside the nav) · DENSITY 5→6 · RIGOR 8 · all 14 nav items and 4 group labels visible without a scrollbar at common laptop heights, nav targets never below 24px.
- Did: the owner saw a vertical scrollbar in the 248px sidebar. Measured from the DOM (children heights + row gap + block padding, not `height:auto`, which a grid item stretches to the main column): the content needed 934px against a 923px viewport, so 11px of overflow produced the scrollbar. Fix in two layers. Always: sidebar block padding 24→16, sidebar gap 24→16, group-label top margin 16→12 (still above the 4px item gap, so the label→items→next label ladder holds). Then height queries: `max-height:900px` → buttons min-height 40→32 with 4/12 padding and the "Chạy trên máy này" footer hidden; `max-height:760px` → brand subtitle hidden and label margin 8; `max-height:680px` → item gap 0 and buttons 28px. `overflow-y:auto` stays as the last-resort fallback with `scrollbar-width:thin`. Measured scroll overflow after: 0px at viewport heights 1000, 923, 768 and 657; button heights 40/40/32/31px. The same pass removed the rule that collapsed this sidebar to a 72px icon rail while the receipt editor was open (the owner chose "always show in full").
- Taught: (1) a sidebar of fixed-height items is a vertical-reflow problem: shrink spacing in steps keyed to `max-height`, smallest losses first (outer padding, then item height, then decorative text), instead of letting a scrollbar appear for a few pixels. (2) Measure the content need as the sum of the children; a grid-item sidebar set to `height:auto` stretches to the page and reports a meaningless height.
- Verdict: gap (§8 covers width breakpoints; it has no rule for height-driven compaction of fixed navigation).
- Action: logged; no rule text change.

### 2026-11-10 — Receipt Tools company pages: a day-picker strip of 44px targets and a two-column record row that stacks under 640px

- Space Read: business dashboard card (light theme) · balanced · STEP 8 (existing `--space-*` tokens) · DENSITY 6 · RIGOR 7 · one day's slips or service reports listed under a month strip of day buttons, with total, unpriced-line tag and actions on the right.
- Did: the month strip is a wrapping flex row of buttons with `min-width/min-height:44px` and a 4px (`--space-half`) gap; each button stacks the day number over its record count in 12px muted text, disabled for days without records. Each record is a `minmax(0,1fr) auto` grid (8px row / 16px column gap, 16px block padding, hairline separators, first item without top padding), the left column holding customer, title, item list and people, the right column right-aligned total, tag and actions. Under 640px the grid becomes one column and the right block left-aligns. Measured in Chromium at 375px: document scrollWidth 375 = viewport, card scrollWidth 349 = clientWidth, 7 records with no overflow; at 800px the strip wraps to three rows of up to 13 buttons.
- Taught: nothing new; tabular-nums on both the strip and the totals keeps the day counts and money aligned without fixed widths.
- Verdict: covered (§9 target size, §8 reflow, §4 two-column item rows).
- Action: logged; no rule text change.

### 2026-11-11 — Receipt Tools receipt editor: move the status slot to the top of a gap stack and hide it while empty

- Space Read: invoice form (light theme) · balanced · STEP 8 (existing `--space-*` tokens) · DENSITY 5 · RIGOR 8 · the reading/saving status belongs to the invoice, so it sits above the paper at the stack's 24px gap and shares the paper's edges.
- Did: the owner could not see "Đang lưu file và đọc phiếu…" because the status `div` was the last child of the form, below the details panel and buttons. Moved it to be the first child of the `.stack` (flex column, `gap: 24px`). An empty first child of a gap stack still takes one gap slot, which would push the invoice down 24px whenever no message is shown, so added `#slip-msg:empty { display: none; }`. The helper writes `innerHTML = ""` for no message, so `:empty` matches. Measured in Chromium: empty → paper top − form top = 0px; with a message → message at 0px, message→paper gap 24px, left edges 37/37 and widths 654/654 (the existing `max-width: 860px; margin-inline: auto` rule still applies because the slot stays a direct child). Because save results now land at the top while the save button is at the bottom, the save handler scrolls the slot into view with `block: "nearest"` once a message exists.
- Taught: a message slot placed inside a `gap` stack must collapse when empty (`:empty { display: none }`, and the writer must clear to an empty string, not whitespace); otherwise it adds a phantom gap. Moving feedback away from the control that triggers it needs a scroll-into-view so the result stays visible.
- Verdict: refinement (§3.A single-owner gap: an empty child still owns a gap slot in a flex stack).
- Action: logged; no rule text change.

### 2026-11-11 — Receipt Tools receipt editor: an ordered batch list above the form in the right column

- Space Read: invoice editor with a batch of read slips · balanced · STEP 8 (existing `--space-*` tokens) · DENSITY 6 · RIGOR 8 · list rows scan like a table (number, file, unit, date, status) yet stay one tap target each, and the list must not push the invoice off screen.
- Did: wrapped the form in a `.slip-side` flex column (gap 16) so the list and the form share the right grid column and its left edge (both 749px at a 1280px viewport). Rows are full-width buttons with a `3ch | minmax(0,1.3fr) | minmax(0,1fr) | auto | 11ch` grid, min-height 36px, file and unit truncating with ellipsis, date and number in tabular figures, status as a fixed-width pill so live "Đang đọc 6s" updates do not shift other columns. The list caps at 264px and scrolls. Under 640px, rows become two lines (unit and date on the second). Measured: 10 rows, row height 36px desktop / 47px at 375px, 0 rows with `scrollWidth > clientWidth`, no page overflow at 375px, list→form gap 16px, message→paper gap 24px.
- Taught: a status cell that changes every second needs a fixed track, or the neighbouring truncating columns reflow on each tick.
- Verdict: covered (§4.C truncation roles, §8 reflow, §9 targets).
- Action: logged; no rule text change.

### 2026-11-11 — Minh Spark Office: a conversion menu that floats beside a fixed, scrolling sidebar

- Space Read: floating menu off a dark 248px sidebar (light menu) · balanced · STEP 4 · DENSITY 6 · RIGOR 7 · the menu must clear the sidebar edge, not the button edge, and 40 rows must fit any viewport.
- Did: the sidebar is `position:fixed; overflow-y:auto`, so an absolutely positioned popover inside it is clipped; rendered the menu through a portal with `position:fixed`. The first placement used the button's right edge (232px) + 8, which put the menu 8px over the sidebar (menu left 240 vs sidebar right 248); now it uses `anchor.closest('aside').right` + 8 → gap 8px. Top is clamped to [16, viewport − menu − 16] and the menu caps at `calc(100dvh − 32px)` with its own scroll. Rows: pair of 26px logos with a 4px internal gap, 12px to the text, min-height 48px, two columns at 640px wide, one column under 620px. At 600px "PowerPoint sang Markdown" truncated; 640px left 0 truncated labels. Measured 1440×900: left 256, top 16, height 868; 390×844: left 16, width 358, document scrollWidth 375 (no overflow). Initial off-screen state uses `left:-9999` instead of `visibility:hidden`, because focusing the first item while hidden silently fails.
- Taught: a menu anchored to an item inside a fixed sidebar measures its gap from the sidebar's edge, not the item's; and a hidden-while-measuring popover must stay focusable (park it off-screen) so focus can move into it.
- Verdict: refinement (§8 overlay placement next to fixed chrome).
- Action: logged; no rule text change.

### 2026-11-11 — Minh Spark Office CSV → Excel: column separation in a generated table

- Space Read: data table in an .xlsx (Excel table style) · packed · DENSITY 8 · RIGOR 9 · columns must read as separate even when banded rows are the only cue.
- Did: the owner said "chia cột rõ ràng hơn" on a TableStyleMedium2 table that only had row bands. Added a thin border (#B4C0D3 body, #8EA9CC header) on every cell, `indent: 1` on left- and right-aligned cells so text no longer touches the column line, header centred at 24pt, body rows 20pt (rows with a wrapping cell keep auto height). Column width = longest line + 5 (was + 3) to pay for the two indents. Verified in Microsoft Excel 16 export: widths 11.4–33.4, 1 ListObject, no clipped text.
- Taught: row banding alone separates rows, not columns; a generated sheet needs vertical hairlines plus an inset (Excel `indent`) on both alignments, and the width formula must include that inset.
- Verdict: covered (§6.F hairline before card, §14 tables).
- Action: logged; no rule text change.

### 2026-11-12 — Minh Spark Office: desktop sign-in page rebuilt from a generic dialog into a centered auth card

- Space Read: standalone sign-in page · balanced · STEP 8 · DENSITY 3 · RIGOR 6 · single centered column; logo→title 16, title→intro 8, group↔group 32; one full-width action.
- Did: the page reused the app's generic `.dialog` (left-aligned text, `.dialog-actions { justify-content: flex-end }`), so the only action, "Đăng nhập bằng Google", sat flush right while every line of text sat flush left: two alignment spines for one column. Switched to the unused `.auth-card`, rewritten as a single-owner flex stack: card gap 32 owns header / body; `.auth-head` gap 16 owns logo → title block; `.auth-title` gap 8 owns h1 → intro; `.auth-body` gap 16 owns error → button → note; all children `margin: 0`. Removed an off-scale `28px` intro margin and a bottom `24px` disclosure margin that stacked on the 40px card inset (bottom read 64 vs top 40). Page gutter 20 → 16 on mobile. Measured with headless Chrome: 1280px card 460 wide, inset 40/40 top/bottom, logo→h1 16, h1→intro 8, intro→alert 32, alert→button 16, button→note 16, button 378×48; 320px inset 24, button 230×48, no horizontal scroll.
- Taught: a dialog shell with right-aligned actions is the wrong primitive for a page whose single action is the point; when the column is centered, the one action spans the column, otherwise text and button form two spines. Also: a trailing margin on the last child silently adds to the container inset; let the stack own every gap.
- Verdict: covered (§3.A single owner, §6.C/§6.E emphasis by isolation, §11 #8 alignment spine).
- Action: logged; no rule text change.

### 2026-11-12 — Minh Spark Office: settings dialog with grouped nav and Word-style option cards

- Space Read: settings-form (modal, sidebar + content) · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · option label↔hint 4, row↔row 16, card↔card 24; content and header share one left edge.
- Did: rebuilt the Settings modal as a 248px nav plus a scrolling content pane. Each option card owns a 24px inset; rows inside use one flex column with gap 16 (no row margins), label→hint 4. The page header (category caption + title) and the cards start at the same x (32 from the pane edge). Nav entries are grouped under small-caps headings ("Chung", "Minh Docs", "Minh Sheets", "Minh Slides"); the group caption above the page title is shown only for app groups, because "Chung / Chung" read as a stutter. Breakpoints at 900px (nav narrows) and 760px (nav becomes a top strip). Measured in Chrome at 1568px: card gap 24, row gap 16, card padding 24, content left = header left = 32, label→hint 4, content `scrollWidth − clientWidth` 0.
- Taught: in a grouped settings nav the group label belongs in the nav and, at most once, above the page title; repeating it as a caption when it equals the page name adds a line without information.
- Verdict: covered (§6.B proximity ladder, §3.A single owner, §11 alignment spine).
- Action: logged; no rule text change.

### 2026-11-12 — Minh Spark Office: a document tab strip above a page whose sidebar is `position: fixed`

- Space Read: app-chrome tab strip · balanced · STEP 4 (matches the 48px editor top bar) · DENSITY 7 · RIGOR 9 · tab 32 inside a 40px strip, tab↔tab 4, icon↔name 8, name↔close 4; names truncate, close and "+" keep their size.
- Did: added a 40px strip above the workspace (Home + one tab per open document, each document in its own same-origin iframe). Tabs are `flex: 0 1 220px; min-width: 120px` with the name as the only shrinking child (`min-width: 0` + ellipsis), the close button `flex: none` 24×24, the strip `overflow-x: auto` so many tabs scroll inside the strip instead of the page. The active tab is 1px taller with `margin-bottom: -1px` so it covers the strip's bottom hairline and joins the page below. The Home sidebar is `position: fixed; inset: 0 auto 0 0`, so it would have painted over the first 248px of the strip; with tabs present it gets `top: var(--doc-tabs-height)`. Hidden layers (Home or inactive frames) use `visibility: hidden` + `inert`, not `display: none`, so editors keep their measured size and a spreadsheet canvas does not re-layout from 0×0 on every switch. Measured in Chrome at 1920px with 5 tabs: strip 40, tabs 32 (active 33), all gaps 4 except "+" 8, icon→name 8, close 24×24, strip scrollWidth = clientWidth, sidebar top 40.
- Taught: adding chrome above a page means auditing every `position: fixed; inset: 0 …` descendant, because it measures from the viewport, not from the content box under the new bar; and keeping hidden panes laid out (visibility, not display) avoids zero-size reflow in canvas-based editors.
- Verdict: refinement (§8 fixed chrome offsets, §4.C truncation roles).
- Action: logged; no rule text change.

### 2026-11-12 — Minh Spark Office: team tab cards, member stack and a two-column publish dialog

- Space Read: card grid + dialog-form · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · repeated cards share one row line for description, footer and button; two dialog columns share a label row and a bottom edge.
- Did: (1) card titles of one and two lines pushed descriptions to different heights (two rows 22px apart); the title row now reserves two lines (`min-height: 44px`, `align-items: flex-start`, 2-line clamp) and every description starts at 616px. (2) A long category chip plus author wrapped the card footer to two lines in one card only; the footer is `flex-wrap: nowrap`, the chip `flex: 0 0 auto`, the author truncates, and all footers sit at 666px, all buttons at 706px. (3) Overlapping 24px initials avatars with an 8px overlap cut two-letter initials ("NH" read "NI"); overlap reduced to 4px. (4) In the publish dialog the left column started with the search box while the right started with a label, so the search sat 29px above the "Tên mẫu" input; a label row "Tài liệu của bạn" was added with an 8px column gap, giving labels at 242, search and first input both 271–315, and both columns ending at 612.
- Taught: in a two-column form, both columns need the same first row type (label row) or their controls drift by one label height; in a card grid, a variable-height title must reserve its maximum lines or every row below misaligns.
- Verdict: covered (§4 shared row lines, §11 alignment spine).
- Action: logged; no rule text change.

### 2026-11-12 — Minh Spark Office: Office-style ribbon with mixed large buttons, small-button rows and a horizontal scrollbar

- Space Read: ribbon toolbar · packed · STEP 4 · DENSITY 8 · RIGOR 9 · every large button's icon on one line per tab, labels ≤ 2 lines, button gap 4, group padding 8, rows 24 + gap 4.
- Did: (1) the ribbon body had `height: 96px; overflow-x: auto`; once new groups made it wider than the window, the horizontal scrollbar took 16px out of the fixed height and every group footer was clipped (Font group needed 92 + 16). Switched to `height: auto; min-height: 104px` so the scrollbar adds height instead of eating content; groups measured with `scrollHeight > clientHeight` → 0 overflow in all 10 tabs. (2) Large buttons centered their content vertically, so a one-line label pushed its icon 7–23px lower than a two-line neighbour (4 different icon tops in one tab). Made them `height: 60px; justify-content: flex-start` with a fixed top inset and clamped labels to 2 lines with `max-width: 80px`; icons then share one top per tab. (3) Owner asked to centre the groups: `.ppt-group-content { align-items: center }`; since every large button has the same fixed height, centering keeps one icon line, and top space = bottom space (diff 0px) in every group. (4) Owner asked for "compact but not cramped": small buttons 28 → 24, rows gap 2 first (owner: "đừng sát nhau"), settled on 4 between buttons and rows, 8 between groups; ribbon 126 → 104px. (5) Two buttons doing the same job ("Hình ảnh" + "Hình ảnh ⌄", "Video Studio" + "Video ⌄") were merged into one split button.
- Taught: a fixed-height scroller loses the scrollbar's thickness from its content; use min-height. Inside a row of buttons whose labels vary in line count, fix the button height and align content to the top, then align the buttons themselves however the owner wants — the icon line survives either choice. Gap 2 between 24px controls read as glued; 4 is the floor for a packed toolbar.
- Verdict: refinement (§4 shared row lines, §11 #23 hug height, §3.B packed rungs).
- Action: logged; no rule text change.

### 2026-11-12 — Minh Spark Office: a ribbon gallery that should take the free width, and a full-pane recovery state

- Space Read: ribbon toolbar · packed · STEP 4 · DENSITY 8 · RIGOR 9 · gallery owns all free row width, thumb gap 4, ribbon padding 6 unchanged; recovery state: empty-state · balanced · STEP 8 · title→text 8, text→actions 24, button gap 12, side gutter 16.
- Did: (1) The Design tab's style gallery strip had `width: min(46vw, 508px)` and fixed 66px thumbs, so at 1920px the last group ended 890px before the ribbon edge. The group holding the gallery is now `flex: 1 0 auto` (`:has(> .ribbon-controls > .style-gallery)`), the gallery `flex: 1 0 auto`, the strip `flex: 1 0 min(46vw, 508px)` with the old width as its basis, and thumbs `flex: 1 0 66px`. The old width stays the floor, so narrow windows scroll inside the strip as before; extra width first shows more thumbs, then widens them evenly. Measured by resizing the tab frame 1024 → 1280 → 1600 → 1024 → 1920: free space after the last group 6px (the ribbon padding) at every width, ribbon `scrollWidth = clientWidth`, strip 496/752/1072/1392px, thumbs 66px until all 18 fit, 73px at 1920. Before the change at 1920: 890px empty, strip 508 with 1262 of thumbs hidden. (2) A tab frame that navigated away now shows a centered recovery state over the pane: heading, one line of text (max 440px), then "Quay lại tài liệu" + "Đóng tab" with a wrapping 12px gap.
- Taught: to make one control fill a toolbar row, keep its previous width as the flex basis and grow from there (`flex: 1 0 <old width>`), and let the repeated children grow too (`flex: 1 0 <tile>`), otherwise the container grows but its content sits left with an empty tail. Using the old width as the basis keeps every narrower layout identical to before.
- Verdict: refinement (§3.A gap ownership unchanged, §8.I round trip measured).
- Action: logged; no rule text change.

## 2026-11-12 — Minh Spark Office: invite row with an inline add button

- **Space Read:** form · balanced · STEP 4 · DENSITY 5 · RIGOR 8 · one 44px control row (email input, role select, submit) with the "+" inside the input.
- **Change:** the multi-line email textarea became a single input with an absolutely positioned "+" button inset 4px; queued addresses render as chips below; one submit sends the whole batch.
- **Measured:** input, select and submit all span y 402–446 (44px, same top and bottom); the submit had `margin-top: 29px` to clear the label row above the other two controls, so its box lines up with the inputs, not with the labels.
- **Verdict:** covered (§4 shared row alignment, §9 44px targets). Lesson already in the skill: align a label-less button to the controls, not to the label row, by offsetting it by the label's height plus the label→control gap.

### 2026-11-12 — Minh Spark Office: legacy Office ribbon skins and scaled theme previews

- Space Read: ribbon toolbar skins · packed · STEP 4 · DENSITY 8 · RIGOR 8 · geometry of the existing ribbon kept, only colors, borders and tab shapes change; settings cards · balanced · STEP 4 · card gap 12, group title→cards 8, group→group 24.
- Did: (1) The active tab had to cover the tab bar's bottom line (Office 2010/2013 "raised tab"). The bar has `overflow-y: hidden`, so a child shadow painted over the bar's `border-bottom` was clipped. Drew the line with `box-shadow: inset 0 -1px 0` on the bar instead: it paints in the padding box under the children, and the active tab's own background hides it. (2) Office 2007 boxed groups: the group label strip spans the full box with negative margins equal to the section padding (`margin: 2px -7px 0 -6px` for padding `2px 7px 2px 6px`; sheet sections use `-6px`), so the strip meets both side borders. (3) Theme cards render a real mini window from the same CSS variables as the editor chrome, sized with one unit `--u` (1px full, 0.35px in cards); at 0.42 the window's minimum width (330u = 139px) overflowed the 116px card and cut the last tabs, 0.35 (116px) fits.
- Taught: to draw a separator that a child must be able to cover, inside a scroller, use an inset shadow on the container, not a border; and scale a preview with one length unit so every dimension stays proportional.
- Verdict: covered (§6.F separator ladder, §11 #13 inset scales with surface).
- Action: logged; no rule text change.

### 2026-11-12 — Minh Spark Office: large dropdown buttons beside plain large buttons, and a tips side pane

- Space Read: ribbon toolbar · packed · STEP 4 · DENSITY 7 · RIGOR 9 · every large control in a group puts its icon at the same y and its label at the same y; tips pane · balanced · STEP 4 · inside one tip 4, tip↔tip 12, section↔section 16, inset 12.
- Did: (1) Docs large dropdowns (`Chuyển cửa sổ`, `Macro` and 53 others) stacked icon, label and a 10px caret in one flex column of a 64px button. Centering three rows lifted icon and label 6px above the neighbouring two-row buttons: icon 102 vs 108, label 127 vs 133. The dropdown button became a two-column grid: the icon spans both columns, and label + caret share row 2 (`column-gap: 2px`, same `row-gap` as the flex gap). Measured after: all six controls icon 108, label 133, caret 2px right of the label and centered on it (offset 0), no overflow. (2) The new 360px tips pane uses the add-in pane's header inset and a 4/12/16 ladder; a hairline divides tips, so the gap is not doubled.
- Taught: a trailing affordance (caret, badge) must not add a row to one control in a row of fixed-height controls, or that control's content recenters and its icon and label drop off the shared lines. Put the affordance on an existing row.
- Verdict: refinement (§4 shared row lines; extends the 2026-11-12 ribbon note that fixed height + top alignment protects the icon line).
- Action: logged; no rule text change.

### 2026-11-13 — Orbit Book product page: laptop pinned under a fixed nav, zooming into its screen, caption pill over the zoomed screen

- Space Read: scroll scene · airy · STEP 8 · DENSITY 2 · RIGOR 5 · sticky stage = 100svh − 64px nav; caption pill 32px above the stage bottom, 24px side gutters like the page, padding 8/16.
- Did: (1) The nav height, `main` top padding and the scene's sticky offset all read one `--nav-height` token (64px). Measured: sticky child 836 + 64 = 900 at 1440×900, 780 + 64 = 844 at 390×844, held at top 64 for the whole 180vh travel. (2) The stage contains only the image, so the image center is the stage center. `transform-origin` sits on the screen's center (0.5, 0.46 of the image) and `translate((0.5 − center) × 100% × t)` moves that center onto the image center while `scale` grows to max(stage W / screen W, stage H / screen H) × 1.02. Measured on a fixture with a known screen box: the screen covers the stage from progress 0.75 at 1440×900 (zoom 2.15), 390×844 (4.54) and 320×640 (4.08); the screen's center dot ends at y 483 against a stage center of 482; same result after resizing 1440 → 390 → 1680 → 390 mid-scene. (3) Pinned caption: `position: absolute; left: 24px; right: 24px; width: fit-content; margin: 0 auto`, measured 216×34px, 32px above the stage bottom, no horizontal scroll at 320px. In the static layout it stays in flow under the laptop.
- Taught: to bring a sub-region of an element (a device's screen) to the center of its container while zooming, put `transform-origin` on the sub-region's center and translate by `(0.5 − center) × 100%`; translate percentages refer to the element's own box, so the CSS needs no measured pixels.
- Follow-up (CSS scroll-timeline variant): kept the same Space Read and 64px header clearance, with symmetric 48px stage insets and a 180svh scroll runway. An image-readiness gate leaves the section in normal flow when the asset is missing; its pending, broken, loaded, later-error and cached-image states passed 5/5 Node checks. Geometry calculations gave stage heights 836/780/576px at viewport heights 900/844/640px. These are source-derived calculations, not browser measurements: browser access and the actual laptop image were unavailable, so focal-point accuracy and visual clipping remain unverified. Verdict: covered (§8.G header clearance, §8.H reduced motion); no rule change.
- Follow-up (inline JS variant): STEP 8, DENSITY 3, RIGOR 6. Replaced the original 80px section inset with a 32px stage inset and a single 24px image-to-caption gap; header offset remains 64px, travel is 160svh. Stage fit uses intrinsic content height plus the measured header bottom; progress uses (header bottom - section top) / (section height - sticky height), so its endpoints include the fixed header. A mocked-DOM driver passed 19/19 checks for progress bounds, motion preference, image readiness, short viewports and resize. Source values and mocked geometry only: the laptop asset was absent and Chrome was unavailable, so rendered alignment and screen focal point remain unverified. Verdict: covered; no rule change.
- Verdict: covered (§8.H transform-only motion, §8.E overlay over composited content, §9.D 320px reflow).
- Action: logged; no rule text change.

### 2026-11-13 — Kettle landing page: testimonials pinned for 200vh, fit gate measuring two different boxes

- Space Read: marketing section (pinned scene) · airy · STEP 8 (inherited 24/96) · DENSITY 2 · RIGOR 5 · end state = the static grid unchanged (section inset 96, gutter 24); the box drops its block padding only while pinned so the sticky child starts at the box top.
- Did: wrapped the heading and the three-quote grid in a sticky stage; the gate pins only when stage height + sticky offset ≤ viewport height. The probe failed at 390×367: the stage measured 348px in normal flow (the h2's 19.9px top margin collapsed out of it) but 368px once pinned, because the pinned sticky child is `display: grid` and a grid item contains its children's margins. Gave the stage `display: flow-root`; it now measures 368px in both states. Measured before/after against the original page at 1440×900 and 390×844: h2 and every quote at identical offsets and sizes to 0.1px, gap from the last quote to the next section 96px as before (383/238px while pinned, because the stage is centered in 100svh). Probe 32/32 at 1440×900, 390×844, 768×1024.
- Taught: when a container's height is measured to make a layout decision and the container switches formatting context between states (block flow ↔ grid/flex item), make it a formatting root in both states (`display: flow-root`), so collapsing margins of its first and last children count the same each time. Otherwise the decision flips at the boundary.
- Verdict: refinement (§3.A margin ownership).
- Action: logged; no rule text change.

### 2026-11-13 — Lumen feature page: pinned stage cut off on a 13-inch laptop under a 72px sticky header

- Space Read: pinned scroll scene · airy · STEP 8 (inherited 24/48/120) · DENSITY 2 · RIGOR 5 · sticky stage = 100svh − 72px header; the stage pins only when stage height + 72 ≤ viewport height, otherwise it stays in flow with a 48px top inset.
- Did: (1) The sticky child sat at `top: 0` under a sticky 72px header, so the header covered the stage top; the header height, the sticky offset and the sticky height now read one `--header-height` token. (2) The stage had a fixed `height: 820px` with 99px of empty space under its content (content measured 721px), centered in a 100vh `overflow: hidden` grid. Chromium did not center the overflowing stage: it start-aligned it, so the whole overflow landed at the bottom and the caption was clipped. Measured before: at 1280×680 the caption was 0% visible at every scroll position; the header covered or clipped 72px of the image at 1280×680 and 1440×780, 66px at 1470×832 and 32px at 1440×900. (3) The stage is now as tall as its content (caption bottom margin removed, 48px top kept), so the fit threshold dropped from 892 to 793px and a 1470×832 laptop keeps the pin. The stage takes `width: 100%` in both states so its measured box does not change when the scene flips between pinned and static; a ResizeObserver on it and window resize queue the gate check for the next frame. Measured after: caption 100% visible and 0px of the image covered at 1280×680, 1440×780, 1470×832, 1440×900, 1920×969, 2560×1300 and 390×844; resize 1920×969 → 1280×680 → 1920×969 → 1440×792 (static) → 1440×793 (pinned) with no console errors; launch-scroll probe 47 passed, 0 errors.
- Taught: a stage taller than its scroll-container parent does not overflow evenly when centered; it overflows at the end edge, so the last item (a caption, a CTA) is the first thing lost. A fixed stage height with empty space below the content raises the fit gate by that empty space. Size the stage to the content that must be visible and gate on that.
- Verdict: refinement (§8 responsive reflow; extends the 2026-11-13 Orbit Book sticky-offset and Kettle fit-gate entries).
- Action: logged; no rule text change.
- Follow-up (standalone fixture, content-fit variant): Space Read marketing scene · airy · STEP 8 · DENSITY 2 · RIGOR 4. Removed the 820px fixed stage; retained a 48px image-to-caption gap and added 24px stage insets. Pin eligibility measures stage scrollHeight + 48px against viewport height − measured 72px header. Static mode has no artificial runway and defaults caption opacity and image scale to 1, including without JavaScript; reduced motion uses static mode. A mocked-DOM driver passed 15/15 checks: a 722px content fixture stays static through 841px viewport height and pins from 842px; progress is 0/0.5/1 at its start/middle/release, and resize, content growth and motion-preference changes recompute eligibility. These are source values and mocked geometry, not rendered measurements; Chrome browser access host was unavailable and the fixture omitted assets/device.webp. Verdict: covered (§8.G, §8.H, §8.I, §9.C); no rule or version change.

- Follow-up 2026-11-17 (intrinsic-stage fixture): Space Read pinned scene · airy · STEP 8 (existing 24/48/120 spacing) · DENSITY 2 · RIGOR 5. Removed the 820px stage height and overflow clipping; retained the 48px caption gap and 28px paragraph bottom margin, with 24px inline insets. The stage now sizes to its image and caption; the gate compares its measured height/scrollHeight with viewport height minus the measured 72px header. Progress uses (header height - scene top) / (scene height - sticky height). Node mocked-DOM checks passed 30/30, including a synthetic 820px stage switching from static at 891px viewport height to pinned at 892px, clamped monotonic progress, reduced-motion changes, content/header growth and resize round trips. Final CSS checks passed 4/4 for intrinsic height, no clipping, visible static caption and header clearance. These are source and simulated measurements only: the actual image asset is absent, Chrome CUA reported its browser access host unavailable, and the rendered probe exited 2 because project Playwright is missing. Rendered reflow and device behavior remain unverified. Verdict: covered; no rule or version change.

- Follow-up 2026-11-17 (820px desktop composition variant): Space Read pinned scene, airy, STEP 8, DENSITY 2, RIGOR 5. Kept the desktop stage as an 820px minimum only while pinned; static flow has intrinsic height. With 24px top/bottom insets and a 72px header, mocked geometry pins at 940px viewport height and falls back at 939px; 768/900px use static flow and 1080px preserves the scroll effect. Final Node VM assertions passed 18/18 for fit, progress endpoints/midpoint, bounds, resize round trips, content/header growth and reduced motion. ResizeObserver schedules its fit check in requestAnimationFrame. Source and mocked geometry only: assets/device.webp is absent and Chrome CUA reported its browser access host unavailable, so rendered caption visibility is unverified. Verdict: covered; no rule or version change.

### 2026-11-13 — Receipt Tools invoice table: long goods names clipped in a one-line input cell

- Space Read: data-table (form-in-table) · packed · STEP 4 (inherited 4/8/16) · DENSITY 8 · RIGOR 9 · name cell grows by whole 20px line-boxes; one-line rows keep the 36px row floor; other cells stay vertically centered.
- Did: the "Tên hàng" cell held an `<input>` inside a `table-layout: fixed` column (328px), so AI-read names such as "Bộ vi xử lý Intel Core i5 14400F ( 10 nhân, 16 luồng, xung nhịp tối đa 4.7 Ghz, LGA1700 )" were cut at the cell edge. Replaced it with `<textarea rows="1">` + `field-sizing: content`, `line-height: 20px`, `padding: 6px 8px` (6 = (32 − 20)/2, so a one-line box keeps the input's 32px), `overflow-wrap: anywhere`, `resize: none`; fallback sets `height = scrollHeight` when `CSS.supports("field-sizing", "content")` is false. Enter is prevented and pasted newlines collapse to spaces, so the value stays one logical line. Measured in Chrome at 3440px: before, scrollWidth > clientWidth on 4 of 6 rows; after, scrollWidth = clientWidth = 328 on all rows, box heights 32/52/72px for 1/2/3 lines, row heights 36/53/73px, combobox suggestions and Enter-to-pick unchanged.
- Taught: in a fixed-layout table, a cell whose text length comes from data (OCR/AI reads) must wrap, not truncate; an auto-growing textarea with `field-sizing: content` keeps the one-line row height when the vertical padding is derived as (control min-height − line-height) / 2.
- Verdict: covered (§9.D long values that must remain fully readable; §9.C no fixed-height text boxes).
- Action: logged; no rule text change.

### 2026-11-13 — Receipt Tools slip editor: scan preview stuck at 420px beside an 860px invoice

- Space Read: workspace split view · balanced · STEP 8 · DENSITY 5 · RIGOR 7 · preview takes the width the invoice does not need; invoice 656–860px (656 keeps its 620px item table from scrolling); 24px gutter; sticky preview height = 100dvh − 2×16px edge inset − 32px "Mở to" row.
- Did: columns were `minmax(0, 420px) minmax(0, 1fr)` with the invoice capped at 860px inside the 1fr track, so on a 3440px screen the preview stayed 420×640 and 115px of the right track sat empty. Changed to `minmax(420px, 1fr) minmax(0, min(860px, max(656px, 44%)))` and `--preview-height: max(640px, calc(100dvh - 32px - 32px))`; the main container cap for this tab went from 1600 to 2112px. A first try with a hard `max(640px, 44%)` floor overflowed the editor by 98px at a 986px editor and made the invoice table scroll at 1126px; wrapping the track in `minmax(0, …)` and raising the floor to 656 fixed both. Measured by narrowing `main` in place (the window was maximized, so resizing it had no effect): editor 1998 → preview 1114×1199, invoice 860; 1586 → 864/698; 1286 → 606/656; 1126 → 446/656; overflow 0 and gap 24 at every width; table scroll only below a 1100px editor, as before.
- Taught: in a two-column split where one side has a natural maximum (a form or a printed-page mock-up), give that side a percentage track clamped between its content floor and its maximum, and let the other side take `1fr`. A fixed `minmax(0, max)` on the content side makes it win all spare width first. Wrap a hard floor in `minmax(0, …)` so the grid shrinks instead of overflowing between breakpoints, and set the floor from the widest unbreakable child (here the 620px table plus its padding), not a round number.
- Verdict: refinement (§4 track sizing; §9.D reflow between breakpoints).
- Action: logged; no rule text change.

### 2026-11-13 — 600-frame canvas hero: bounded rendering and a static short-viewport layout

- Space Read: marketing hero · airy · STEP 8 · DENSITY 2 · RIGOR 5 · outer inset 24–64px, related gaps 16px, group gaps 32px.
- Did: built a new standalone hero in an empty fixture. The sticky stage uses 100svh with a 600svh section; viewports up to 640px tall use a static stage in normal flow, avoiding a 640px mobile stage pinned into a shorter viewport. Poster and canvas share cover fitting with a 70% horizontal focal point.
- Evidence: source-derived spacing values only, not rendered browser measurements. A mocked DOM verified canvas backing dimensions 640×960 for a 320×480 visual and 1920px wide after returning to a 1440px visual; 12/12 automated checks passed, including short-viewport and reduced-motion static fallbacks. The 600/600 sample images were validated at 1920×1080. Chrome was not running and its browser access host was unavailable, so visual overlap, 320px reflow and real-device smoothness remain unverified.
- Taught: reserve a static short-viewport treatment alongside a pinned media scene, and distinguish backing-store dimensions and mocked lifecycle checks from a rendered layout measurement.
- Verdict: covered (§8 responsive reflow, §8.H reduced motion, §8.I resize round trip). No skill rule or version change.

- Follow-up 2026-11-17, separate standalone hero: Space Read remained STEP 8 / DENSITY 2 / RIGOR 5. With no existing layout, declared 24–64px text insets, 16px related gaps, 24px footer insets and a normal-flow status row with a 44px minimum height. Moved the status out of a fixed overlay so retry controls contribute to the stage height. A viewport height of 640px or less uses ordinary document flow. Mocked-controller checks verified a 960×540 CSS visual produces a 1920×1080 backing store with DPR capped at 2, and resize while awaiting a frame reveals the poster instead of a cleared opaque canvas. Loader/controller tests passed 18/18. The 600 preview SVG descriptions specify 1920×1080; production image assets were not supplied. These are source and mocked-DOM checks, not rendered spacing measurements: Chrome was running but its browser access host was unavailable, so live reflow, overlap and scrolling performance remain unverified. Verdict: covered (§8.E overlay reservation, §8.H reduced motion, §8.I resize round trip); no rule or version change.

### 2026-11-13 — Office 23 sidebar brand: "Office" word sat left of the 23 mark on narrow sidebars

- Space Read: brand lockup · balanced · STEP 4 · DENSITY 5 · RIGOR 8 · the word and the image mark share one center axis.
- Did: the brand stacked the text "Office" and a 26px-tall "23" image (53.3px wide) as two left-aligned lines inside a `<span>`. At 20px type the word is 55.8px of ink, so the lines looked aligned; at the 15px and 17px mobile sizes the word shrank to 43.3px while the image kept 53.3px, leaving the word 5px left of the mark's center. Made the span `display:flex; flex-direction:column; align-items:center` and removed the `<br>`. Measured in Chromium (Segoe UI): word-center minus mark-box-center 1440px wide +0.19px; 380px wide (15px type) went from −5.0px to 0.00px against the box and +1.0px against the italic mark's alpha-weighted mass center. A tried alternative, stretching the image to the word's width (`width:0; min-width:100%`), also balanced the lines but resized the mark; the owner wanted the mark kept and the word moved, and `width:100%` alone failed because the image's 197px natural width fed the `max-content` width (132px wide mark).
- Taught: in a stacked text-plus-image lockup, center the lines on one axis instead of left-aligning them. The text width changes with font fallback and responsive type while the image is fixed, so a left-aligned lockup that looks balanced at one size drifts at others. Measure ink, not boxes: for the text use `measureText().actualBoundingBox*`, for the image the alpha bounding box and mass center (an italic mark's mass sits about 2% of its width right of its box center).
- Verdict: covered (§7 optical alignment of brand marks; §8 re-check every breakpoint's type size).
- Action: logged; no rule text change.

### 2026-11-13 — Office 23 merge/split dialog: squashed name field and overlapping stacked columns

- Space Read: two-column tool dialog · balanced · STEP 4 · DENSITY 5 · RIGOR 8 · row gap 8px, section gap 12–16px, column inset 20/24px.
- Did: built a 1160×760 dialog with a left settings column and a right preview column. Two collapses showed up in Chromium measurement. (1) The 44px "file name" box sat in a `flex-direction: column` label with `flex: 1` inherited from its row use, so in the column the 0% basis overrode `height` and it rendered 22px tall; giving the box `flex: none` inside the label restored 44px (measured 40–44px boxes in every panel). (2) Under 900px the two columns became one grid column inside a fixed-height scrolling body; both tracks were `auto` but the items had `min-height: 0`, so the grid shrank the rows to the container and the first column's list drew over the preview (bottom of column 1 below top of column 2). Switching the stacked layout to `display:flex; flex-direction:column` with `flex: none` columns gave column-1 bottom = column-2 top (676.4 = 676.4px at 390px wide), scrollWidth 354 = clientWidth 354.
- Taught: a control with a fixed height that is reused in both row and column flex containers must not carry `flex: 1` into the column case; scope the grow to the row. When a scrolling region stacks panels that set `min-height: 0` (needed for their own inner scroll on desktop), stack them with column flex and `flex: none`, not a one-column grid, or the rows compress to the container instead of overflowing it.
- Verdict: refinement (§3 primitives; §8 reflow under breakpoint).
- Action: logged; no rule text change.

### 2026-11-13 — Center the complete Windows taskbar, including a wide notification area

- Space Read: Windows taskbar · packed · STEP 4 · DENSITY 9 · RIGOR 10 · center both clusters as one group, with an 8px internal gap and transparent outside areas.
- Did: initially centered two Auto columns under Taskbar Styler 1.10, with app/tray columns 0/1. During verification the installed mod changed to 1.11.1, whose TaskbarXII theme assigns those children to columns 1/3 and adds a width-dependent MaxWidth. The previous two-column override then overlapped the clusters; disabling the transparency helper did not resolve it. Adapted the override to five tracks (* / Auto / 8px / Auto / *), explicit columns 1/3, zero frame margins, stretched outer grid, transparent outer background and unrestricted app-frame MaxWidth. Kept existing tray sizing, quota rendering and dock animation.
- Evidence: before the update, the two-column correction produced equal 160px margins on a 1920px screen. After the five-track correction, with Windhawk itself also open, UI Automation measured the app frame x=135,width=653,height=48, an 8px gap, and both quota overlay and tray button x=836,y=1031,width=736,height=42. Live screenshots showed app icons, quota and clock separately without overlap.
- Transparency: installed the official Windhawk taskbar-auto-hide-when-maximized 1.2.6 package, set mode=never, enabled native Windows auto-hide and Taskbar Styler click-through. Windows work area changed from 1920x1024 to 1920x1080 while the taskbar stayed visible at y=1024..1080. Final screenshot showed the maximized app beneath both outside regions instead of exposed blue desktop wallpaper. Registry and loaded-module checks passed; click-through behavior itself was not independently verified by a user click.
- Taught: column definitions and each child's Grid.Column must be treated as one contract. A theme update can alter child columns and introduce measurement feedback through MaxWidth; re-read the owning theme before keeping old overrides. Equal flexible outside tracks center the combined intrinsic-width content. Transparent pixels and reserved desktop work area are separate concerns: removing the brush alone cannot make maximized windows occupy the taskbar band.
- Verdict: covered (§4.C shared layout, §4.E center the actual box, §5.E content-driven inline sizing, §8.E overlays).
- Action: corrected the same learning with final live evidence. The earlier quota-number adjustment was the wrong interpretation and was fully reverted before release; no skill rule or version change.

### 2026-11-14 — Tally launch page: static-first layout and explicit verification boundaries

- Space Read: launch page · airy · STEP 8 · DENSITY 2 · RIGOR 6 · related gaps 8–24px, group gaps 48px, section padding 96px.
- Did: built a standalone page with a two-column hero and a three-column feature grid. Source values: page gutters 64px on wide desktop, 32px by default and 24px on mobile; hero column gap 64/48/32px, then one column below 768px; features use 32/24px gaps, then one column below 541px; primary targets have a 52px minimum height and navigation targets 44px. No layout existed before this edit.
- Evidence: static CSS/HTML lint returned 0 errors and 0 warnings; 16/16 mocked-DOM interaction checks and 15/15 source-color contrast pairs passed. These are source values and simulated behavior, not rendered spacing measurements. Chrome was not running and its browser access host was unavailable; the bundled rendered checker stopped with exit 2 because Playwright was absent. Reflow, real keyboard focus and composited contrast remain unverified.
- Taught: an interactive product illustration can remain visible in normal flow without entrance motion; keep a clear boundary between inspected source spacing and measured browser geometry.
- Verdict: covered (§3 gap ownership, §6 proximity, §8 responsive layout, §9 accessibility floors).
- Action: logged; no rule or version change.

### 2026-11-14 — Small focus widget: measure intrinsic content inside system margins

- Space Read: compact macOS utility · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · 16pt widget margins, 8pt related gaps, 16–24pt group gaps and 28pt minimum widget controls.
- Did: built ready, running, paused and completed views in light and dark appearances. Replaced the initial bordered widget button styling with explicit plain button labels and fills while retaining native Button intents. Removed a fixed content frame from the measurement fixture so the checker could observe intrinsic height.
- Evidence: initial widget content required 161pt of a 170pt slot; the final layout required 153pt including the 16pt system margins. All eight fixtures fit at 170×170pt and rendered at 340×340px. A second render matched all eight checked-in baselines byte for byte, with zero errors. The offscreen checker retained three warnings about native controls and real WidgetKit presentation; actual desktop placement, tinting and interaction were not verified.
- Taught: measure the intrinsic view plus its system margins rather than constraining the content to the slot before testing fit. Preserve a separate verification boundary for offscreen layout and interactive desktop widgets.
- Verdict: covered (§3 gap ownership, §6 proximity, §8 responsive geometry, §9 accessibility floors).
- Action: logged; no rule or version change.

### 2026-11-14 — Relay tour: accessible progress targets and a full-width logo loop

- Space Read: launch-page gallery and logo marquee · airy · STEP 8 · DENSITY 2 · RIGOR 6 · related gaps 16–32px, section spacing 64–96px, controls at least 48px.
- Did: replaced empty gallery and customer placeholders with four six-second clips and five supplied logo paths. Each progress dot has a 48×48px hit box around an 8px dot (32px active bar); controls sit in normal flow below the media with a 16px gap. Static logo lists wrap with 32px gaps; moving lists use 64px gaps and a matching end inset. Source-derived loop width is 5 × (160 + 64) = 1120px, exceeding the maximum 1080px content width, so the duplicate covers the trailing edge for the whole translation. Mobile text gutters are 16px.
- Evidence: final script passed 25/25 mocked-DOM and source checks, including pause/resume, visibility, reduced motion and loop-width arithmetic; CSS static lint returned 0 errors and 0 warnings. These are source values and simulated behavior, not rendered measurements. Media assets are absent; Chrome is not running and browser access is unavailable; the rendered checker cannot run because project Playwright is absent. Rendered reflow, logo artwork, playback and real-device focus remain unverified.
- Taught: a duplicated marquee group must span at least its viewport; otherwise the trailing edge exposes a blank interval even when the -50% translation closes mathematically. Keep timing/visibility proof separate from rendered geometry.
- Verdict: covered (§3 gap ownership, §8 responsive layout, §9 target-size floors).
- Action: logged; no rule or version change.

### 2026-11-14 — Search demo: anchor the click to the panel coordinate space

- Space Read: search panel in a landing card · balanced · STEP 8 · DENSITY 6 · RIGOR 8 · 640×360 CSS px slot, shared search/title left edge, 16px icon-to-copy gap.
- Did: rebuilt the five-row panel, with the footer in normal flex flow so increased text spacing cannot overlap the final row. The animated pointer originally relied on grid static positioning: at 2.6s it appeared at y=336.59px while the intended second row began at y=142.59px. Explicit block-start and inline-start zero moved it to y=170.59px, inside the 44px row. On 320px layouts, hiding the off-canvas pointer with visibility:hidden still left a 559px scroll width; display:none removed that decorative overflow.
- Evidence: final headless Chromium checks passed 29/29. The 640px panel sits in a 640×360 slot; query and title share x=65px; last-row bottom and footer top both equal 318.30px. Resize round trips 320→640→390→960→320 produced no horizontal page overflow. Increased text spacing kept all five rows clear of the footer. The final 180-frame MP4 was decoded and its selected state visually inspected.
- Taught: verify decorative overlay coordinates in the same containing block as their targets; a visually hidden transformed element can still enlarge the scrollable area. Keep the live replica's reflow checks separate from the fixed-aspect media slot.
- Verdict: covered (§4 positioning and layout, §8 responsive geometry, §9 reflow and text-spacing floors).
- Action: logged; no rule or version change.

### 2026-11-15 — MS Key README: center the logo's ink, not its canvas

- Space Read: README hero (GitHub/npm Markdown) · airy · STEP 8 · DENSITY 2 · RIGOR 5 · logo, title and two badge rows share one center axis.
- Did: replaced a left-aligned `# MS Key` and a single badge row with centered `<p>`/`<h1>` blocks and two `<br />`-separated badge rows, each badge 20px high. The supplied transparent mark (1254×1254) had its opaque ink (alpha > 200) at x 46–1183, y 218–970, so the canvas gaps were left 46 / right 71 / top 218 / bottom 284px; centering the `<img>` would still show the mark low and left. Cropped the ink box with a 6px margin, masked stray specks outside it, scaled to 640px and padded 24px on every side.
- Evidence: README copy is 688×474px with opaque ink inset 28px on all four sides (measured). GitHub's rendered README HTML keeps `align="center"` on the logo paragraph, the h1 and the badge paragraph. Visual check in a browser was not possible: Chrome extension disconnected and Playwright had no installed browser.
- Taught: before centering an image, measure its non-transparent bounding box; an off-center canvas defeats every container-level centering rule. Fix the asset (or crop a display copy), not the wrapper.
- Verdict: covered (§7 optical alignment).
- Action: logged; no rule or version change.

### 2026-11-16 — Stream Deck dial panel and key icons: measure the widest value, not the typical one

- Space Read: dial-screen panel 200×100 px + 144×144 px key icons · packed · STEP 4 · DENSITY 8 · RIGOR 8 · 8px side margins, progress bar to percentage gap at least 8px.
- Did: the first panel draft gave the quota bar 140px (x 8 to 148). With the widest value, "100%" at 17px bold (about 44px wide, right-aligned at x 192), the number started near x 146 and overlapped the bar by about 2px; typical values such as "28%" hid the collision. Shortened the bar to 128px (ends at x 136), leaving a 12px gap to "100%". On key icons the 19px bold label "Toàn màn hình" left only 6px of side margin; labels now step the font down until ink width is at most 144 - 16 px.
- Evidence: rasterized SVG previews with real data from all 8 accounts, including 100% rows, showed no overlap. Pixel scan of the label band (y >= 96, luminance > 60): "Toàn màn hình" ink x 8–134 (margins 8/9px), "/compact" label 10/9px, "Đổi chế độ" 25/25px. Previews in the Stream Deck app confirmed all three pages; the physical device was not photographed.
- Taught: on fixed-canvas widgets, size the bar track against the widest possible value string (100%, the longest label), not the value on screen today.
- Verdict: covered (§9.D worst-combination measurement, §11 #27).
- Action: logged; no rule or version change.

### 2026-11-16 — Stream Deck panel: two accounts in one 200×100 cell, account gap ≥ 2× bar gap

- Space Read: dial-screen panel 200×100 px holding two stacked accounts · packed · STEP 4 · DENSITY 9 · RIGOR 9 · gap between accounts at least twice the gap between one account's two bars.
- Did: the top row of panels went back to the device's page and volume dials, so each bottom panel now carries two accounts (Claude pair left, Codex pair right). Each 44px block: 12px logo + 11px bold name + 9px plan on one header line, then two 6px bars on a 14px pitch with 9px labels in an 8–36px column and 12px bold percentages right-aligned at x 192. Bars x 40–152. Blocks start at y 4 and 54 with a 1px divider at y 49.5; reset times were dropped because they no longer fit.
- Evidence: Edge headless render at 3× of live data: label "Fable" ends near x 29 (11px before the bar), "100%" starts near x 161 (9px after the bar), bars of one account are 4px apart, account blocks 10px apart plus the hairline, last bar ends at y 92 (8px bottom margin). The physical LCD was not photographed.
- Taught: when two records share a fixed cell, set the intra-record gap first (smallest rung) and give the inter-record gap at least 2× plus a hairline; drop secondary data (reset times) before shrinking type below 9px.
- Verdict: covered (§6.B proximity ladder, §6.F hairline before box).
- Action: logged; no rule or version change.

### 2026-11-16 — Stream Deck session key: budget the descender, not the baseline, above a pill

- Space Read: 144×144 px key with logo row, wrapped title and a status pill · packed · STEP 4 · DENSITY 8 · RIGOR 8 · last title line must clear the pill by at least 8px.
- Did: the first draft wrapped titles to 3 lines at 18px bold on a 22px pitch (baselines 70/92/114) with the pill at y 116; Vietnamese descenders on the third line reached about y 118 and cut into the pill. Dropped the title to 15px on an 18px pitch (leading 1.2, enough for stacked diacritics) with baselines 64/82/100, moved the pill to y 112–132 so its bottom margin (12px) matches the 12px side margin, capped the project tag at 8 characters plus "…", and widened the question text wrap from 12 to 15 characters to use the key width.
- Evidence: Edge headless render of keys built from the live collector feed (3 real sessions, one waiting question): 3-line titles end near y 104, 8px above the pill; project tags no longer clip at the key edge. The physical LCD was not photographed at this point.
- Taught: when text stacks above a fixed element, place the element from the last line's descender (baseline + ~0.25 em), not from its baseline.
- Verdict: covered (§6.B proximity ladder, §5 rhythm, §11 #15 diacritic leading).
- Action: logged; no rule or version change.

### 2026-11-17 — MS Key settings: reserve command width before filling the rest of a native row

- Space Read: dense desktop settings · balanced · STEP 4 · DENSITY 7 · RIGOR 8 · shared card edges and 8px between paired controls.
- Did: the Windows client changed from 580×636 to 640×620 at 96 dpi, with 20px outside margins and a 16px two-column gutter. The first render truncated two toolbar buttons. The custom-key action changed from 64px to 68px with the shorter label “Sửa phím”. The save-profile action grew from 68px to 84px by reducing the adjacent combo from 152px to 136px. Both rows kept their 8px control gaps.
- Evidence: Win32 captures showed the full final Vietnamese labels in light mode and the system pane in dark mode. The macOS captures also showed the 24pt outside gutters, 16pt between groups and 8pt between headings and controls in a 704×676pt viewport, with a 640×480pt minimum and scrolling content.
- Taught: for a fixed native toolbar, allocate each action using the actual localized label plus its internal padding, then give the flexible combo the remaining width. The outer grid can stay fixed while the internal split changes.
- Verdict: covered (§4.C native control alignment, §9.D worst-combination measurement).
- Action: logged; no rule or version change.

### 2026-11-17 — Search card: keep the border outside the row budget

- Space Read: search panel in a 640×360 landing card · packed · STEP 4 · DENSITY 7 · RIGOR 8 · 44px row rhythm and one title/excerpt left edge.
- Did: kept the 640×344px panel and 64 + 24 + 220 + 36px section budget. A layout border initially consumed 2px of inner height and clipped the footer; moved the 1px boundary to an inset pseudo-element, preserving the section geometry. Below 640px, retained 16px root type and 16px outside gutters instead of scaling the live replica down with the exported video.
- Evidence: final headless geometry at the 640px slot: panel x=0, y=8, width=640, height=344; footer bottom=352 equals panel bottom=352; rows=44px; both title and excerpt begin at x=44. Resize round trip 320→640→390→960→320 had page scrollWidth equal viewport width in every sample. Decoded the final 180-frame, six-second MP4 at four seconds and inspected the second selected row.
- Taught: fixed-aspect media can scale as an image, but its standalone live source should retain readable type and reflow. A visual border need not consume the fixed content-height budget.
- Verdict: covered (§4 box geometry, §8 responsive layout, §9 reflow).
- Action: logged; no rule or version change.

### 2026-11-17 — MS Key macOS updater: preserve the primary action when the footer runs out of width

- Space Read: native update window · balanced · STEP 4 · DENSITY 5 · RIGOR 8 · 24pt window inset, 16pt between content groups and 8pt within controls.
- Did: replaced modal alerts with a 560×416pt window and a 448×336pt minimum. At minimum width the first layout put the actions on two lines, making the footer about 88pt tall. Moving secondary actions into a native options menu reduced it to about 52pt and returned 36pt to the scrollable release notes. The update-and-reopen action stays visible.
- Evidence: the SwiftUI view built on macOS and was rendered at 2× scale in available, downloading, and recovery states, including the 448×336pt minimum. The preview's transfer percentage came from fixture data; production transfer reporting is verified separately.
- Taught: when a native footer has both primary and secondary actions, fold secondary actions into a menu at the constrained width so scrollable content keeps a usable height and the primary action stays accessible.
- Verdict: covered (§8 responsive layout, §9 focus and target-size floors).
- Action: logged; no rule or version change.

### 2026-11-18 — Receipt Tools stock summary: stack paired columns instead of letting a 13-column table overflow its card

- Space Read: data-table + form · packed · STEP 4 · DENSITY 8 · RIGOR 9 · thirteen numeric columns were clipped at the card edge; the browser datalist for item codes covered the viewport.
- Did: each period's quantity and value now share one right-aligned cell (quantity on the first line, value as a muted second line), taking the table from 13 to 8 columns. The header names the pair once ("SL · giá trị"). Item-code fields use the app's existing styled picker: code in a fixed 64px column, item name in a truncating flex track, and a 480px minimum width capped at 100vw − 32px.
- Evidence: column count only (13 → 8); JS parse and 168 tests pass. Chrome measurement was blocked because the extension was disconnected, so overflow at the real card width remains unmeasured.
- Taught: when a data table repeats a quantity/value pair per period, stack the pair in one cell before reaching for horizontal scroll; the pair stays scannable and the column count halves. Native datalist popups cannot be styled or sized, so a picker with long secondary text belongs in the app's own listbox.
- Verdict: refinement candidate (§8 responsive tables); needs a measured case before distilling.
- Action: logged; no rule or version change.

### 2026-11-18 — Wrapped spreadsheet cells: measure the gap between glyphs

- Space Read — dense inventory grid, 4px step, density 7, alignment rigor 9. Three wrapped lines needed more leading and space at the cell edges.
- Applied the existing line-height and inset guidance to the sheet renderer. Native drawing and automatic row measurement shared a 4px line gap and a 4px cell inset.
- Measured a three-line cell at the same width, font and zoom before and after. Row height grew from 50 to 64px, baseline pitch from 16 to 20px and clear space between glyphs from 2 to 6px.
- Verdict — covered by §5.A and §5.E. Recorded the rendered measurements.

### 2026-11-18 — Format conversion queue with optional download buttons

- The queue uses a 4px grid, density 7 and alignment rigor 9. Each row has a labeled select and a download button that appears after conversion.
- At 1440px the download button started 12.25px above the select, and a pending row's select began 120.22px farther right. Aligning the controls at their bottom edges and sharing column tracks across rows removed both offsets.
- Measured actual ready and finished rows at 320, 390, 620, 768 and 1440px. The select and download button had identical top and bottom edges at all five widths. They measured 40px on desktop and 44px on mobile.
- Covered by §4.C, §4.D and §5.E. The mixed-state measurements are recorded here as a field example.

### 2026-11-19 — Receipt Tools stock summary: find which cell sets the table's minimum width

- Space Read: data-table · packed · STEP 4 · DENSITY 8 · RIGOR 9 · nine columns overflowed a 976px card at a 1340px viewport, cutting off the average-price column.
- Measured each column's min-content per row in headless Chrome. The name column needed 347px because one product name held an unbreakable token (`MP2000/2016/2501/3054/40…`); the code column carried two inline links on one nowrap line.
- Did: name cell `overflow-wrap: anywhere` with a 200px floor; row links moved to a trailing actions column that may wrap; table cell inline padding 12 → 8px (DENSITY 8 rung); the stock tab joins the wide-layout tabs.
- Evidence: scrollWidth/clientWidth 1167/976 → 976/976 at 1340px, 1316/1316 at 1680px. At 1000px the table still scrolls inside its own wrapper (920/636), the sanctioned fallback.
- Taught: before shrinking spacing, measure min-content per column. One unbreakable token can set a column's minimum width and push the whole table into horizontal scroll.
- Verdict: refinement candidate (§8 responsive tables); complements the 2026-11-18 entry with a measured case.
- Action: logged; no rule or version change.

### 2026-11-19 — Slide chevron flow: text inset must clear the notch at mid-height

- Space Read: slide flow strip · balanced · STEP 0.08in · three PowerPoint chevrons (2.05 × 0.90in) carrying a bold step name and a one-line note.
- Problem: labels sat in a separate text box inset 0.25in, while the default chevron notch (adjustment 0.5) is 0.45in deep at mid-height, so the first letters ran 0.20in into the notch ("Filter" and "buttons" visibly clipped).
- Did: put the text in the shape's own text frame, vertically centred; set the notch depth to 0.25in (adjustment = depth / height); left inset = notch depth + 0.12in (pentagon: 0.12in); right inset 0.06in, because a centred line sits where the arrow tip is widest. Shortened one note so all three chips hold exactly two lines.
- Evidence: rendered with PowerPoint export at 1280×720 before and after; usable text width 1.39in → 1.62in, no glyph inside the notch, all three chips two lines.
- Taught: for chevron/arrow shapes, the clear text area is set by the notch depth at the text's own height, not by the shape box; inset the leading edge by the notch depth plus a gap, and the trailing edge only by the gap when text is vertically centred.
- Verdict: refinement candidate (§7 optical alignment, non-rectangular containers).
- Action: logged; no rule or version change.
- Follow-up (same day): the owner's viewer was not PowerPoint and ignored both the chevron adjustment and the text-frame insets, so the notch returned to its 0.45in default and the text sat on the left edge again. Replaced the chevrons with plain rectangles, separate absolutely positioned text boxes (0.14in inset on every side, frame margins 0) and a ▶ glyph centred in each 0.36in gap.
- Taught (refined): in decks that may open outside PowerPoint, do not rely on shape adjustments or text-frame insets for clearance; put text in its own positioned box inside a plain rectangle, so every renderer draws the same geometry.

### 2026-11-21 — Receipt Tools settings: independent cards need column stacks, not a row grid

- Space Read: settings-form · balanced · STEP 8 · DENSITY 5 · RIGOR 7 · six unrelated cards in two columns must not overlap and must keep one 24px card gap.
- Problem: the settings tab reused the list+editor `.workspace` grid. Its `> .card:first-child { position: sticky }` made the first settings card ride over the cards below while scrolling, and the 2-column row grid sized each row by its tallest card, leaving a ~100px hole above the shorter column's next card.
- Did: a dedicated `.settings-grid` (2 × `minmax(0,1fr)`, `align-items:start`) holding two `.stack` columns (flex column, gap 24px); one column ≤1100px. No sticky.
- Evidence (headless Chrome, 1560 and 1000px): after a 600px wheel scroll every card moved exactly 600px; both columns start at y=257; card-to-card gaps 24/24/24/24px; scrollWidth equals the viewport at both widths.
- Taught: a layout class written for one page pattern (sticky editor beside a list) leaks behaviour when reused for a set of peer cards. For independent cards of different heights, use one stack per column instead of row-aligned grid cells, and test by scrolling, not from a static screenshot.
- Verdict: covered by §3 (Stack primitive) and §6; logged as a field example.
- Action: logged; no rule or version change.

### 2026-11-21 — Receipt Tools tablet slip form: cards and signature pads had no owned gaps

- Space Read: tablet-form · balanced · STEP 8 · DENSITY 4 · RIGOR 7 · card header→pad 16, pad→name field 8, card→card 16, label→input 8 < input→next label 16.
- Measured (headless Chrome, 1152×720): stacked cards 0px apart (no parent gap, cards had no margins), "Ký lại" header button touching the pad (0px), pad→signer input 5px, label→input 4px vs input→next label 10px.
- Did: `main > section` became a flex column with `gap:16px` (single owner; `.grid` lost its own margin-bottom); `.card-head` owns `margin-bottom:16px` with its `h2` margin zeroed; labels `16px 0 8px`; first label in a card has no top margin so card padding owns the edge; pad→next control 8px.
- Bug found while measuring: the 8px pad→input gap read 13px because `<canvas>` is inline and left a 5px descender strip. `display:block` on the pad brought it to exactly 8.
- Evidence after: cardGaps 16/16, header→pad 16/16, pad→input 8, label→input 8, input→next label 16.
- Taught: canvas/img used as block widgets must be `display:block`, or every gap below them is inflated by the line box; measure the gap, don't trust the CSS value.
- Verdict: covered by §3.A and §6.C; the inline-canvas descender strip is a field example for §4.
- Action: logged; no rule or version change.

### 2026-11-21 — Receipt Tools tablet: invoice preview dialog overflowed the screen; status and button misaligned

- Space Read: modal-preview · balanced · STEP 8 · DENSITY 4 · RIGOR 7 · dialog must sit inside the viewport minus 16px margins and the OS taskbar; preview shrinks, actions never scroll away.
- Measured before (Galaxy Tab S10 FE, 2304×1440 landscape): preview fixed at `max-height:60dvh`, so on a short viewport the dialog ran past the bottom and "Xong" was half hidden behind the Samsung taskbar; history row "Đã gửi" sat 10px below the "Mở" button centre because the shared `.row` used `align-items:flex-end`.
- Did: `dialog[open]` became a flex column (`gap:12px`, inner margins zeroed so the gap is the only owner); preview `flex:1 1 auto; min-height:160px` so it absorbs the squeeze; dialog `max-height: calc(100dvh - 32px - env(safe-area-inset-top) - env(safe-area-inset-bottom))` with `inset` set to the safe-area insets; history row got its own `.slip-side { align-items:center }` instead of reusing the form `.row`.
- Evidence after (headless Chrome 360×640, 412×915, 800×1280, 1280×800, 1024×600): dialog within 16px of every edge, "Xong" visible, no internal scroll, status and button centres equal (139/139, 76/76). On the tablet the dialog now ends above the taskbar.
- Taught: with `viewport-fit=cover`, `100dvh` includes the area under the OS taskbar; a fixed overlay must subtract `env(safe-area-inset-*)` just like a sticky footer does. Do not reuse a form row (bottom-aligned for label+input) for a status+button cluster.
- Verdict: refinement of §8 (viewport/safe-area) and §5 shared-centre alignment.
- Action: logged; no rule or version change.

### 2026-11-21 — Receipt Tools tablet: editable invoice page after save

- Space Read: app-page + paper-form · balanced · STEP 8 · DENSITY 5 · RIGOR 7 · action panel groups 24 apart, buttons inside a group 8 apart (3×), form field rows 8, table and signature blocks 16–24 from the fields.
- Built: two-column page (paper form `minmax(0,1fr)` + 340px sticky panel, `gap:24px`); below 820px the panel moves above the paper and secondary buttons wrap three across. Panel is one flex column with `gap:24px` as the only owner; head/actions/email/new-document are its groups.
- Bug found while measuring: the editable 8-column table squeezed "TÊN HÀNG" to ~180px and clipped the item name, because each fixed-width column took its width but the auto table still grew the delete-button column to the button's 48px min-width plus padding. `table-layout:fixed` plus trimmed fixed widths (40/64/56/112/120/88/48) gave the name column the remainder and the full name showed at 1280 and 800px.
- Evidence (headless Chrome 1280×800 and 800×1280): no horizontal page scroll; panel group gaps 24, button gaps 8; signature roles aligned (left column padded by the date line height so both role labels share a baseline).
- Taught: in an editable table with fixed-width numeric columns and one free text column, use `table-layout:fixed` so the free column gets the remainder; auto layout lets control min-widths steal it.
- Verdict: covered by §4 (tracks) and §6; logged as a field example.
- Action: logged; no rule or version change.

### 2026-11-22 — Receipt Tools tablet invoice: payment method tiles and VietQR ticket

- Space Read: app-form section · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · totals→payment section 24, section heading→tiles 8, tile→tile 12, tiles→QR ticket 32; QR tile padding 16 doubles as the scanner quiet zone.
- Built: three radio tiles (icon 40 + title + one-line hint, min-height 72) in a `repeat(3, minmax(0,1fr))` grid; ticket = 280px dark QR column + main column whose groups (head, amount, 3-step bar, facts, note) share one `gap:16px`. Facts rows are `grid-template-columns: 112px minmax(0,1fr) 64px` with `dd { display: contents }`, so the value always starts on the same x and the optional "Chép" button sits in its own column instead of pushing only some values left.
- Bug found while reviewing: the QR looked broken (uneven module widths). The canvas was drawn at 8px per module (424px) and CSS-scaled to 216px, a 0.51 factor that rounds modules to 3 or 4 px. Fix: choose the scale as `floor(displaySize × devicePixelRatio / modules)`, size the canvas to `modules × scale` device pixels and set its CSS size to that ÷ DPR; move the quiet zone into the tile padding so the code itself can use the full width (49 modules → 196px at 4 px/module).
- Evidence (headless Chrome 1280×800 and 360×800): `scrollWidth` 360 at 360px; QR crop decodes to the exact payload with OpenCV; value column start x equal on all four fact rows.
- Taught: anything drawn on a pixel grid (QR, barcodes, pixel art) must be scaled by an integer factor of device pixels; a non-integer CSS downscale is an alignment bug, not a styling choice. When a list has an optional trailing action on some rows, give the action its own track so the values stay aligned.
- Verdict: refinement of §7 (optical/pixel alignment) and §4 (shared tracks); field example.
- Action: logged; no rule or version change.

### 2026-11-22 — Receipt Tools: route map with an action bar under the map (tablet dialog + web card)

- Space Read: map + action bar · balanced · STEP 8 · DENSITY 5 · RIGOR 7 · ETA/distance/arrival cluster 4 vertical × 12 horizontal, info↔button 16, bar inset 16, primary button 48 tall.
- Built: one flex column (map `flex:1 1 auto; min-height:240px`, bar `flex:none`). The bar is a wrapping flex row: info block `flex:1 1 240px; min-width:0`, button `flex:0 1 auto; white-space:nowrap`, so on narrow widths the button drops under the info instead of squeezing the label. Tablet dialog header truncates the long customer address with ellipsis while the close button stays `flex:none`.
- First version put the panel on top of the map as an overlay; replaced by a bar below the map so it never covers the map's own controls and attribution (§8.E overlay band).
- Evidence (headless Chrome 1280×800 dialog, 1400 web card 570 wide): bar 16 inset on all sides, button 48 tall, info and button vertically centred, no clipping of "Mở Google Maps".
- Taught: for an embedded third-party map, put your own controls in a sibling band rather than an overlay; the map renders its own controls at fixed insets you do not own.
- Verdict: covered by §4.C (who yields in a flex row) and §8.E; field example.
- Action: logged; no rule or version change.

### 2026-11-24 — macOS SwiftUI: stable three-page release sheet

- Space Read: macOS sheet · balanced · STEP 4 pt · DENSITY 4 · RIGOR 8 · keep the 16:9 media and navigation geometry constant across pages.
- Built: 520 pt sheet width, 24 pt insets, 16 pt between groups, 8 pt between heading and body, and 44×44 pt arrow and dot targets. Text shares one measured stack and hidden pages stay out of hit testing and accessibility.
- Evidence: SwiftUI hosting-view fitting sizes were 520×588 pt on all three pages, including a video page with longer copy. This measured native view layout in a test harness.
- Follow-up: a second sheet using an 8 pt base step and 24 pt between media and copy measured 520×631 pt across all three pages. Control glyphs stayed at 16 pt within 44×44 pt targets when increasing Dynamic Type.
- iOS follow-up • In an iPhone 18 Pro Simulator, a compact sheet's presentation scaled declared 44×44 pt targets to about 42.25×42.25 pt. At a declared 48×48 pt, all five navigation targets measured at least 44×44 pt. The arrow frames stayed fixed when the selected page changed. The existing responsive-layout and target-size guidance covers this result.
- Verdict: covered by §6 and §8.H. Logged as an example without a skill version change.

### 2026-11-25 — Web pager targets and release-dialog reflow

- Space Read • balanced dialog · STEP 4 · DENSITY 4 · RIGOR 8 · 44 CSS px targets and 16 CSS px minimum outer gutters at the default root size.
- The original CSS sized the dot itself at 8×8 CSS px and the arrows at 20×20 CSS px. The replacement declares a 44×44 CSS px minimum for all dialog buttons with a separate 12×12 CSS px dot glyph. The pages share one grid cell. Inactive pages still reserve layout space and are excluded from navigation and assistive technology.
- Evidence • Source checks confirmed the old and new sizes. Calculated secondary text contrast improved from 2.32:1 to 7.58:1 in light mode and 10.88:1 in dark mode. A simulated DOM confirmed one active page at each of the three stops. Rendered geometry was not measured.
- Follow-up • A two-page web dialog rendered in WebKit at 320×568, 390×844, and 1280×900. Page changes moved the dialog by 0 CSS px and changed its size by 0 CSS px at each viewport. The 320 px viewport kept 16 px gutters and had 0 px horizontal overflow. Each navigation target was 44×44 px around an 8 px dot or an arrow. Keeping the dot label accessible without rendering it reduced the 320 px dialog height from 410 to 373.5 px.
- Verdict • covered by §8 and §9. The existing guidance on responsive layout and independent hit areas applies.

### 2026-11-25 — Single-feature release sheet with full-width artwork

- Space Read • airy macOS sheet · STEP 8 pt · DENSITY 1 · RIGOR 4 · keep the 16:9 artwork on the card edges and use one 24 pt inset for the copy.
- The first native render was 448×440 pt. Its flexible artwork fitted to roughly 413×232 pt and left side gutters. Giving the artwork a 448×252 pt frame derived from the same width as the sheet filled those gutters. The final light and dark renders both measured 448×460 pt at 2×, with 8 pt within the text group, 24 pt from the group to the action, and a 40×40 pt rendered close control.
- In the light render, the body text measured 3.10:1 contrast with the initial semantic secondary style. The primary label color measured 12.49:1 in light mode and 11.55:1 in dark mode. The type hierarchy still separated the heading from the body.
- Verdict • covered by §6 and §9. The existing guidance on a shared alignment edge, proximity and visible controls applies.

### 2026-11-25 — Generated PowerPoint decks: one title→body gap and an 8 px slide grid

- Space Read • slide-deck 16:9 (1280×720 px at 96 dpi) · balanced · STEP 8 px (1/12 in) · DENSITY 4 · RIGOR 8 · one title→body gap on every slide type.
- Context • `genz-slide-design` builds 12 costume styles with python-pptx. Each slide type had its own hand-tuned inch offsets (0.3, 0.35, 1.15, 1.2, 1.25, 1.6 in).
- Before (layout_audit.py, three decks) • 82–92 % of content edges were off the 8 px grid (325/356, 273/352, 343/392). Title→body gap measured 19, 24, 34, 55, 58, 82 and 96 px depending on slide type, because members, agenda and stats rows were vertically centred into the leftover height. Card-to-card gaps were 29 and 34 px for the same role. Charts started 29 px right of the title edge.
- Built • tokens in 1/12 in units: TIGHT 8 · INNER 16 · INSET = CARD_GAP 24 · TITLE_GAP 40 · TITLE_H 72 · margins snapped to the grid. Every body starts at `body_top = top + 72 + 40` and is top-aligned. Card rows come from one `row_slots()` helper (width floored to the grid, one gap, left edge = title edge under a left-aligned title). Cards hug content up to a 288 px cap, and labels sit on the bottom inset so a row shares its bottom edge. Covers and closing slides stack title → subtitle (16) → button (24) from one snapped baseline.
- After (all 12 decks) • 0 off-grid content edges; one title→body value (40 px) and one card gap (24 px) everywhere; 0 text overflow in a PowerPoint render of 180 slides.
- Visual pass caught what the numbers could not: a 72 px title band let the right-hand "home" button overlap the quiz question bar (no title band on that slide), a cover button overlapped its subtitle by 8 px after a title-height change, and decor blobs entered the title band. Fixed by removing the button on quiz slides, recomputing the cover stack, and moving decor out of the band.
- Taught • on slides, vertical centring of each body block makes the title→body distance a function of content height, so it changes on every slide and breaks Morph continuity; a fixed title band with top-aligned bodies is the slide equivalent of a stable heading rhythm. Measure decks from the file (shape boxes in px), not from screenshots.
- Verdict • gap: the skill had no slide-deck guidance. Distilled into §14.J of `references/documents.md`; minor version bump.


## 2026-11-25 · Slide member cards: names drift when one wraps (genz-slide-design)

- Space Read • slide-members · balanced · STEP 8 · DENSITY 4 · RIGOR 8 · every card's name shares one top edge 16 px under the photo.
- Before • name box 40 px, anchored bottom, 17 pt per card fitted with the condensed title width (0.42). The app (23 Slides) renders with a wider fallback font, so "Nguyen Nhu Tuan Long" wrapped to two lines and grew upward over the photo, while "Bui Dang Minh" stayed on one line: two cards, two name baselines.
- After • one shared size for all names (14 pt, the largest that fits every name on one line with a conservative 0.6 character width), box anchored top: both names at top 432 px, 16 px under the photo bottom (416 px), 0 off-grid edges.
- Taught • sibling cards need one shared text size computed from the longest item, not a per-card fit; anchor labels at the edge that faces their owner (top, under the photo), never toward it; estimate width with the fallback font, not the intended one, when the renderer may substitute.
- Verdict • refinement: added to §14.J slide decks.


## 2026-11-25 · Invoice total box: a longer label wraps beside a fixed input (Receipt Tools tablet)

- Space Read • form-summary · balanced · STEP 4 (inherited: 6/12 padding, 8 gap) · DENSITY 5 · RIGOR 7 · every label stays on one line beside its own input.
- Before • adding "Chuyển khoản đã đưa" to the total box: label needs 164 px on one line, but the 298 px row (278 px on an 800 px portrait tablet) minus 24 padding, 8 gap and a fixed 120 px input leaves 146 / 126 px, so it wrapped and the row grew to 58 px while sibling rows are 45 px.
- After • shorter labels that keep the meaning ("Đã chuyển khoản" 130 px, "Đã trả tiền mặt" 113 px), `white-space: nowrap` on the label, input `flex: 0 1 120px; min-width: 96px` (96 fits a 9-digit amount). Every row 45 px at 1280 and 800; at 800 the input yields to 116 px; nothing clipped.
- Taught • when the label carries meaning and must not truncate, the field yields instead, but only down to a floor measured from the widest value it must show; check the narrowest real container, not the design width.
- Verdict • covered: §4.C (decide which item yields in a flex row) and anti-pattern #26; no skill change.


## 2026-11-25 · Debt sub-panel under payment tiles (Receipt Tools tablet)

- Space Read • form-subpanel · balanced · STEP 4 (inherited: tiles gap 12, ticket margin 32) · DENSITY 5 · RIGOR 7 · the follow-up choice reads as part of the chosen tile, the QR ticket stays a separate group.
- Before • new "Công nợ" options (pay part now / pay later) plus an amount field and note had no place; dropping them as loose controls between the tiles and the QR ticket would sit at the same distance as both neighbours.
- After • one tinted panel in the Công nợ tone, 16 px below the tiles (closer than the 32 px gap to the QR ticket), 16 px inset, 12 px between its rows, two choice buttons on the same 12 px gap as the tiles. Measured at 1280 and 800: buttons 379/345 × 67 px, no clipping, document overflow 0.
- Taught • a follow-up control for one option belongs inside that option's tint at the inter-item gap, while the next independent block keeps the larger inter-group gap; the tint does the grouping, no extra border needed.
- Verdict • covered: §6.B proximity ladder and §6.F (tint before border).


## 2026-11-25 · Field rows in a tinted panel spread 32 px apart (Receipt Tools tablet)

- Space Read • form-subpanel · balanced · STEP 4 · DENSITY 5 · RIGOR 7 · three amount fields read as one group, then a hairline and the owed total.
- Before • `.debt-fields { gap: 8px }` but each row is a `<label>`, and the app's global `label { margin: 16px 0 8px }` added on top: rows 40 px tall at a 72 px pitch, so the fields looked like separate sections.
- After • `.debt-row { margin: 0 }`, inputs 44 px tall: rows 44 px at a 52 px pitch (gap 8 is the only owner), measured at 1280 and 800, overflow 0.
- Taught • when a flex/grid row element is a `<label>` (or another element with a global margin reset), zero its margin as soon as the parent owns spacing with `gap`; measure the row pitch, not only the declared gap.
- Verdict • covered: §3.A single-owner law.


## 2026-11-25 · Analyzer page rebuilt as a sidebar dashboard (COS30049 SMS spam screening)

- Space Read • dashboard · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · one 24 px gutter owns every gap between cards, so the input/result pair, the four analysis cards and the tab card read as one grid.
- Before • stacked instrument panels at a fluid 16–26 px rhythm (`clamp()` margins on each section), 18 px panel inset (off-scale), and two one-sided 3 px accent stripes (`.caution`, `.score-line`).
- After • a single `gap: 24px` on `.page`, `.grid-2` and `.grid-4` (16 px under 820 px), card inset 24 / 16 px, mini cards 16 px inset with 12 px inner gaps; stripes replaced by a tinted card and a full 1 px border. Measured with Playwright at 1440: input/result cards 272–853 and 878–1407, analysis cards 272–558 / 582–868 / …, tab card 24 px below them; at 390, 900 and 1440 document overflow 0 on four pages, light and dark.
- Taught • when converting a stacked page to a card grid, delete every per-section margin and let the grid gap be the only owner; one gutter value for both axes keeps rows and columns visibly aligned.
- Verdict • covered: §3.A single-owner law and §2 scale; no skill change.


## 2026-11-25 · Android adaptive launcher icon cropped by the mask (Office 23 tablet app)

- Space Read • launcher-icon · airy · STEP 4 (on the 108 dp canvas) · DENSITY 2 · RIGOR 6 · the logo's ink must sit inside the 66 dp safe circle and be centred on its ink, not on its file box.
- Before • `tauri icon` scaled the 512 px logo onto the 108 dp foreground layer: ink 380/432 px = 88 % of the canvas. Samsung's squircle mask shows only ~72 dp (67 %), so the cube touched and lost its edges on the home screen.
- After • cropped the source to its alpha bounding box (alpha > 16), scaled the longest side to 60/108 dp = 55.6 %, centred on the ink box for every density (108/162/216/324/432 px). Measured on xxxhdpi: ink box 96–336 × 100–331, centre 216.0 × 215.5 (canvas centre 216), fully inside the 66 dp circle; the white `ic_launcher_background` fills the rest.
- Taught • for an adaptive icon, generators size the art to the full 108 dp layer; resize the ink (not the PNG box) to ~55–60 % of the canvas so any OEM mask keeps a margin, and verify by measuring the alpha bounding box after export rather than looking at the PNG.
- Verdict • gap → §7 optical alignment: add "launcher/app icons: size by ink bbox against the platform safe zone".


## 2026-11-25 · Launcher icon follow-up: 60 dp still too large on device

- Space Read • launcher-icon · airy · STEP 4 · DENSITY 2 · RIGOR 6 · compare against neighbouring app icons on the real home screen, not against the mask alone.
- Before • ink at 60/108 dp (55.6 %) cleared the safe circle but filled ~83 % of the visible 72 dp tile on a Samsung tablet, visibly bigger than Zalo, iCabinet and H-cabinet.
- After • ink at 46/108 dp: xxxhdpi bbox 124–308 × 127–304 = 42.6 % of canvas, 63.9 % of the visible area; on the device the white margin matches iCabinet / H-cabinet.
- Taught • "inside the safe zone" is necessary but not sufficient; size the ink to ~64 % of the visible tile and confirm with an on-device screenshot beside other apps.
- Verdict • refinement → §7.G figures corrected (55–60 % → 42–45 %).


## 2026-11-25 · Model card tab: sparse key-value column beside a long text column (COS30049 spam screening app)

- Space Read • model-card panel · balanced · STEP 8 (existing 4/8/12/16/24 literals) · DENSITY 5 · RIGOR 8 · intra 4 → inter 12 → group 24, and the two columns must carry similar weight.
- Before • `grid-2` split: left column was six short `dt/dd` rows (~170 px tall), right column held labels, limitations and attribution (~330 px), leaving a large empty block under the left column at 1440 px. Dash bullets sat at `top: 0.62em` on a 1.7 line-height, so each marker sat above the first line's optical middle (0.85 em).
- After • stack of four groups with one 24 px gap owner: model tiles (`auto-fit minmax(240px,1fr)`, 12 px gap, 16 px inset, 4 px intra), scope facts (`minmax(160px,1fr)`, 8 px gap), a 1fr/2fr labels/limitations grid (24 px, collapses below 900 px), and a hairline-topped source block (16 px). Limitation markers became a 16 px icon column with `margin-top: 3px` on 1.5 line-height text. At 375 px: document scrollWidth 360, no overflowing descendants.
- Taught • when one column of a two-column card is a short key-value list and the other is long prose, stop splitting by content type; split by group and let full-width tile grids carry the short facts, so neither column leaves a dead block.
- Verdict • covered: §6 proximity ladder, §6.F lightest separator, §8.B column count from content; no skill change.


## 2026-11-26 · Tablet signing dialog: tall invoice preview pushed the confirm button off-screen (Receipt Tools)

- Space Read • tablet modal · balanced · STEP 8 · DENSITY 5 · RIGOR 7 · on a landscape tablet the invoice preview scrolls in its own column, and the signature pad plus the 44 px confirm row stay visible.
- Before • a single-column dialog (`max-height: calc(100dvh - 32px)`, `overflow-y: auto`) stacked a 934 px invoice image (sheet `max-height: 46dvh`) above a 200 px pad and the buttons. At 1340 × 800 the confirm button sat at y = 810, below the visible dialog, and Playwright reported the preview intercepting its clicks.
- After • the dialog is fixed to the viewport height and the form is a grid `minmax(0,1.25fr) minmax(320px,1fr)` with rows `auto minmax(0,1fr)`. The preview column scrolls on its own (`min-height: 0; overflow: auto`). The signing column is a flex stack with `gap: 16px`: the pad grows (`flex: 1 1 240px`) and the action row is pushed to the bottom with `margin-top: auto`. Measured at 1340 × 800: dialog 1240 × 768, confirm button 1113,724 (161 × 44) inside the dialog, preview 656 px wide. Below 900 px the form becomes one column.
- Taught • in a modal that pairs a long read-only document with an input area, give each its own grid track and let only the document scroll. With `minmax(0,1fr)` rows and `min-height: 0` on the scroller, the actions stay on screen at any document length.
- Verdict • covered: §8 reflow and §4.C `margin-top: auto` (used here where the column is stretched, as the guidance requires); no skill change.

## 2026-11-27 · Invoice line table: hidden per-row control kept every row 59 px tall (Receipt Tools)

- Space Read • data-table · packed · STEP 4 · DENSITY 8 · RIGOR 9 · every row on one 36 px rhythm, the table fits its paper without a scrollbar on desktop.
- Before • each row carried a price-type `<select>` under the price input. Empty rows hid it with `visibility: hidden`, which keeps its box, so all eight rows measured 59 px; the table had `min-width: 860px` inside an 826 px wrap, so it always scrolled sideways and clipped the last column.
- After • the select uses `display: none` on empty rows and on rows whose value is the default and that are not `:focus-within` (`select:has(option[value="auto"]:checked)`); fixed columns trimmed to 80/96/112 px and `min-width: 800px`. Measured at 1280 px: rows 36/36/36, wrap 826 = scrollWidth 826; first-row inputs, STT and amount all start at the same top.
- Taught • `visibility: hidden` reserves layout; when a per-row control is optional, remove it from flow and show it only when it carries a non-default value or the row has focus, so the table keeps one row height.
- Verdict • covered: §6.F lightest separator and §11 #14 rhythm; no skill change.

## 2026-11-28 · Tablet invoice line table: stacked price cell split the row's text line, delete button clipped (Receipt Tools)

- Space Read • data-table on a tablet form · packed · STEP 4 · DENSITY 7 · RIGOR 9 · every cell of a row starts on one 40 px line; the delete target stays ≥ 44 px wide inside its column.
- Before • cells used `vertical-align: middle`, but the price cell stacked a 40 px input over a 44 px price-type select, so its input sat at top 5 while every other input sat at top 29 (24 px apart in a 97 px row). The 48 px `.remove` button lived in a 36 px column with `overflow: hidden`, so 12 px of it was cut. Blank padding rows were 97 px tall only because of the select.
- After • body cells `vertical-align: top`, inputs `min-height: 40px`, STT and amount `line-height: 40px`; delete column 52 px with a 44 × 40 button. The select is `display: none` while the row has no name (`:placeholder-shown` on a `placeholder=" "` input) or holds the default value outside `:focus-within`, matching the web table. Measured at 1280 and 800 px: rows 49/49/49 when idle, 97 only on the row being edited; all first-line controls at top 5; delete button 44 px inside a 52 px column; wrap scrollWidth = clientWidth.
- Taught • when one cell in a row stacks two controls, middle alignment puts that cell's first line on a different height from its neighbours; top-align the row on a shared control height so the stacked control hangs below the common line.
- Verdict • covered: §4 shared baseline and the 2026-11-27 optional-control entry; no skill change.

## 2026-11-28 · Tablet customer list: action buttons wrapped left on long rows and shifted when a label toggled (Receipt Tools)

- Space Read • data list on a tablet · balanced · STEP 8 · DENSITY 6 · RIGOR 9 · the three row actions keep one column on every row, whatever the length of the customer details or the toggle label.
- Before • each row was `flex-wrap: wrap; justify-content: space-between`. At 1316 px CSS (landscape tablet) rows with short details put the buttons at x 902/1024/1161, but a row with a two-line address wrapped the whole button group to x 24 on the next line. The first button toggles "Xem phiếu" ↔ "Ẩn phiếu"; the shorter label made that row start 12 px further right (914). On the device (Roboto, DPR 1.75) the first fix's `min-width: 7.5em` was still below "Xem phiếu" (≈123 px), leaving a 6 px shift.
- After • row is a grid `minmax(0,1fr) auto` with `gap: 8px 16px`; the text column has `min-width: 0` and wraps; the actions are a 3-column auto grid; the toggle button gets `min-width: 8.5em` (wider than both labels on desktop and device fonts). Below 600 px the row becomes one column and the actions three equal columns. Measured: 1316 px → every row 880/1024/1161; 823 px → 387/531/668; 360 px → 24/131/237 (99 px each), no button overflow, no horizontal scroll; on the tablet every first button starts at the same x, including the expanded row.
- Taught • a wrapping space-between row moves its trailing group to the start of a new line as soon as the leading text grows; give the text a shrinkable grid track instead. A button whose label toggles needs a min-width measured against the widest label in the target font, not the development machine's font.
- Verdict • covered: §4.C (who yields in a row) and §8.I-style device measurement; no skill change.

## 2026-11-29 · Tablet invoice table: input and auto-grow textarea cells on one first line (Receipt Tools)

- Space Read • data-table on a tablet form · packed · STEP 4 · DENSITY 8 · RIGOR 9 · every text cell (single-line input or multi-line textarea) has its first line centred on the same 20 px of a 40 px control; long values wrap, never clip.
- Before • MODEL was a 40 px single-line input in an 80 px column, so "Asus Vivobook" was cut; the new spec textarea used `line-height: 1.35` with 8 px padding, putting its first line 1.2 px above the inputs' centre and drawing a focus underline the inputs did not have (they use `border-bottom: 0 !important`).
- After • text cells that can run long (model, maker part number, specs) are `textarea` with `line-height: 24px; padding: 8px 4px; min-height: 40px; field-sizing: content`, so first-line centre = 8 + 12 = 20 px, the same as a 40 px input's centre; one focus treatment for both (`background` tint, no underline); the part-number cell uses a monospace stack with `font-variant-numeric: slashed-zero`. Measured at 1340 × 800: first-line centre 24.5 px from the row top for all ten visible controls (0 px spread), no control with `scrollWidth > clientWidth`.
- Taught • to mix single-line inputs and wrapping textareas in one row, derive the textarea's padding-top from the input box: `padding-top = control-height / 2 − line-height / 2`, and use a px line-height so the arithmetic holds; then the first lines align and only extra lines grow downward.
- Verdict • covered: §4 shared baseline and the 2026-11-28 tablet line-table entry; no skill change.

## 2026-11-30 · Dashboard network topology: labels sat on the next row's connectors (InfraMonitor)

- Space Read • topology-diagram in a dashboard card · balanced · STEP 4 · DENSITY 6 · RIGOR 9 · each tier = 44 px mark + ≥ 32 px clear band, so a node's label never lands on the connector into the row below.
- Before • node y was a percentage of a fixed 288 px box with five tiers (≈ 57 px pitch) and every label hung below its 44 px chip; "Firewall (1)", "Router (1)", "Switch (1)" and "PoE Switch (1)" were drawn across the next tier's chip and its elbow connector, and the rightmost label pushed the page 14 px wide (horizontal scrollbar).
- After • y in px (`top = 28 + tier × 76`), SVG `viewBox="0 0 100 H"` with `preserveAspectRatio="none"` so x stays % and y maps 1:1; trunk and switch labels moved beside the mark (`left:100%; margin-left:8px`), only leaf labels stay below; two-node switch tier at 27 % / 73 % instead of 10 % / 90 %; bottom pad 60 px. Measured at 1672 × 941: 0 label-label overlaps, labels ≥ 17 px inside the left edge and 24 px inside the right, page scrollWidth − clientWidth = 0, leaf boxes 0 px past the container.
- Taught • in a tiered diagram, put the label on the axis the connectors do not use: trunk nodes connect vertically, so their labels go sideways; leaves have nothing below, so their labels go under. Use a px pitch for the tier axis so text height is guaranteed, and keep % only on the axis that must stretch.
- Verdict • refinement-candidate: §5.E/§8 cover overflow, but no section names the "label on the free axis" rule for node-link diagrams; logged, not distilled yet.

### 2026-12-02 · Section intro text aligned to the chart card width (COS30045 scrollytelling page)

- Space Read • editorial data story · balanced · STEP 8 · DENSITY 4 · RIGOR 7 · intro paragraph under each question shares both edges with the chart card below it.
- Before • `.section-head { max-width: 820px }` and `.section-lead, .section-text { max-width: 75ch }` inside a 1056 px content column; at 1280 × 900 the lead ended at ~x 760 while the white chart card ran to x 1161, so the text block looked unfinished next to the full-width card.
- After • removed both caps so the text spans the same column as the card. Measured at 1280 × 900 on 5/5 sections: text left/right = 105/1161, card left/right = 105/1161 (0 px delta both edges). Line length grew to ~120 characters at 18 px, accepted because the owner asked for the shared right edge.
- Taught • when a text block sits directly above a full-width container in the same column, a readability cap creates a ragged right edge against that container; decide explicitly between measure (cap) and edge alignment (no cap) instead of inheriting both.
- Verdict • covered: §4 shared-edge alignment; owner preference overrode the line-length guideline.
- Follow-up • the same cap existed on `.chart-note` (90ch, ended at x 956 vs card 1161). Removed; full-page audit at 320/375/768/1024/1280/1680: every block outside a card shares both column edges (0 mismatches), page horizontal overflow 0, 0 clipped buttons.

## 2026-12-02 · Empty master-detail pane replaced by an always-on overview (Receipt Tools jobs page)

- Space Read • dashboard (list + detail) · balanced · STEP 8 · DENSITY 6 · RIGOR 8 · the right pane is never blank; tab row → stat tiles → list/detail each separated by one 24 px section gap.
- Before • the detail card was `hidden` until a job was picked, so at 1600 px wide only a 380 px list card showed and ~1150 px stayed empty; an empty `#jobs-msg` div sat in the flex stack and doubled the gap under the tab row to 49 px; inside the detail the "Ảnh hiện trường" heading touched the photo grid (0 px) because the wrapper was not a flex stack, and on wide screens the form ran as one 1180 px column.
- After • a stat row (5 tiles, 16 px gap) and a staff-workload overview card fill the right pane when nothing is open; `#jobs-msg:empty { display: none }`; detail wrapper is a column flex with 12 px gap and, at ≥ 1400 px, a two-column grid (form | photos + chat, 16/24 px gaps). Measured at 1600 px: tabs→stats 25 px, stats→cards 25 px, staff-card gap 16 px, heading→photos 12 px, tablet nav buttons one row (no wrap) at 1280 px with badges.
- Taught • an empty element in a gap-owned stack still claims a gap; hide it with `:empty` rather than adjusting margins. A master-detail page should give the detail slot a useful default (overview/empty state) so the layout never collapses to the master alone.
- Verdict • covered: §3.A single-owner gap and §6 proximity ladder; no skill change.

## 2026-12-02 · Status stepper labels wrapped in a narrow form column (Receipt Tools jobs page)

- Space Read • form inside a two-column detail card · balanced · STEP 8 · DENSITY 6 · RIGOR 8 · four step chips share one row and every label stays on one line.
- Before • `.job-steps { grid-template-columns: repeat(4, minmax(0, 1fr)) }` in a ~405 px column gave each chip ~97 px; with a 22 px number circle, 8 px gap and 12 px side padding the labels "Mới giao", "Đã nhận", "Đang làm" wrapped to two lines and the row height doubled.
- After • flex row with `flex: 1 1 auto; white-space: nowrap; padding: 8px; gap: 6px` and an 18 px circle: content widths 52–60 px fit, row stays 38 px tall; the chat composer in the same column also dropped its long placeholder ("Nhắn cho thợ… (Enter để gửi)" → "Nhắn cho thợ…") because two buttons squeezed the textarea to ~150 px and the placeholder wrapped.
- Taught • equal-width grid tracks are wrong for labels of unequal length in a tight column; let flex size tracks to content and grow the remainder, and shorten secondary text before shrinking controls.
- Verdict • covered: §8 long values / reflow; no skill change.

## 2026-12-02 · Shared right-hand document viewer beside a centred max-width page (Receipt Tools)

- Space Read • app pages with file lists · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · "Xem" opens a fixed right panel beside the list; list↔panel gap 32 px (the page inset), never an overlay that hides the list on wide screens.
- Before • "Xem" opened a new browser tab (company folders, home recent files, export results, photos), and the archive showed its preview in a card below a 100-row list, so the page scrolled away from the list. First attempt reserved the panel width with `padding-inline-end` on `main`, but `main { max-width: 1440px; margin: 0 auto }` kept centring, so the measured list↔panel gap at 1920 px was 141 px instead of 32.
- After • `body:has(#viewer:not([hidden])) main { max-width: none; padding-inline-end: calc(var(--viewer-width) + var(--space-4)) }` with one `--viewer-width: min(100vw, clamp(420px, 44vw, 880px))` token shared by the panel and the reservation. Measured at 1920 px: gap 32 px, panel 845 px, no horizontal scroll. Archive list + editor became a two-track grid (5fr | minmax(480px, 6fr)) only while the editor is open, 24 px gap = the existing `.stack` gap, both tops aligned (664/664), sticky panel height = 100dvh − 2×16.
- Taught • reserving space for a fixed side panel must also lift any `max-width` + auto-margin centring on the reserved container, otherwise the reservation and the centring add up and the gap balloons; drive both the panel width and the reservation from one token. Also drop duplicate sub-lines (name == original name) before narrowing a table into a split column.
- Verdict • refinement: §8 responsive / §12 implementation — fixed side panels vs centred max-width containers.

## 2026-12-02 · Catalog suggestion list scrolled sideways under a long product name (Receipt Tools slip lines)

- Space Read • combo dropdown under a table cell · packed · STEP 4 · DENSITY 7 · RIGOR 8 · product name over its meta line (4 px), option ↔ option split by a 1 px rule, no horizontal scroll.
- Before • options were a flex row `justify-content: space-between` with the meta `<small>` at `flex: none`; a name like `…/16GD4/512GSSD/15.6FHD_144Hz/IPS/4C/W11SL/…` has no break points, so the name wrapped into a narrow column, the meta ("MTX00001-01 · Acer · tồn 1 Cái · 23.055.556") hung off the right and the box grew a horizontal scrollbar.
- After • `.item-combo button { flex-direction: column; align-items: stretch; gap: 4px; padding: 8px 12px }`, `overflow-wrap: anywhere` on name and meta, `overflow-x: hidden`, one hairline between options (no extra gap, so no double-encoding), and `placeCombo` shifts the box left when its right edge passes viewport − 16. Measured: 1440 px wide → 520 px box, scrollWidth 518 = clientWidth 518; 390 px phone → box 16…374, scrollWidth = clientWidth.
- Taught • when an option's primary text can be very long, stack primary and meta instead of side-by-side space-between; a `flex: none` meta beside an unbreakable string is the horizontal-scroll trigger. Long slash-joined spec strings need `overflow-wrap: anywhere`.
- Verdict • covered: §4.C (who yields in a flex row) and §9.D long values; no skill change.

## 2026-12-03 · Unit price clipped in a fixed-width table input (Receipt Tools slip lines)

- Space Read • sales slip table · packed · STEP 4 · DENSITY 8 · RIGOR 9 · the price column must hold the longest realistic price without clipping.
- Before • `.rp-price { width: 96px }` left a 71 px text box inside the input (cell padding 4 + border 1 + input padding 4 each side); "23055000" in Segoe UI 500 16 px measures 72 px, so it overflowed by 1 px. An overflowing `<input>` always shows its start and clips the end, even with `text-align: right`, so the owner saw "23055" plus a cut glyph.
- After • price column 112 px (same as the amount column, which already holds a larger number) in both normal and rent slips, `font-variant-numeric: tabular-nums` on the right-aligned qty/price inputs. Measured: text box 87 px (fits 10 digits or "123.456.789" at 86 px), table 826 px, no horizontal scroll.
- Taught • size a numeric input column from the widest value it must show, measured in its real font (canvas `measureText`), minus every padding/border layer; `scrollWidth` on an input does not reveal text overflow. A unit-price column should never be narrower than the amount column beside it.
- Verdict • covered: §9.D long values in fixed slots; no skill change.

### 2026-12-03 · Inline video inside printed artwork

The supplied artwork reserved an opening roughly 3.6 times wider than its height. Resizing a 16:9 clip to those bounds would distort it or leave wide side gutters. Keep the top and bottom artwork at their original proportions, preserve the frame corners, and extend the side ornaments to the height of a 16:9 player. At a 390 px viewport the player measured 367.9 × 207.0 px and the access button measured 220 × 48 px. Checks at 320, 390 and 768 px found no horizontal overflow. The hosted clip played inline. This applies the existing responsive media and touch-target guidance.

On tall captive browsers the same page stopped at 692 px in an 844 px viewport. A full-height flex column with proportional artwork, reflowable bilingual text on tall phones, and natural scrolling on short screens eliminated the 152 px gap below the button. Avoid focusing the player on a pointer tap. Keyboard focus uses preventScroll. WebKit and Chromium preserved the top and bottom at 390 × 844 px while video played and authentication was pending.

### 2026-12-03 · Printing a rendered invoice image on A4 or A5

- Space Read • print sheet · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · the whole form must land on one page with even side margins at both paper sizes.
- Before • the print window used `@page { size: A4; margin: 10mm }` with `img { width: 100% }`. Chrome printed the page title and `about:blank` in the margin, and a long slip made the image taller than the 277 mm content box, so the bottom (signatures) was cut onto a second page. The in-app preview iframe was taller than its dialog and clipped the same area.
- After • one-page sheet box sized in mm per paper (A4 210×297 / 10 mm, A5 148×210 / 6 mm), `@page { margin: 0 }`, image `max-width` and `max-height` equal to the inner box so it contains instead of overflows. PDF measurement: A4 margins L/R/T 10.1/9.9/10.1 mm, A5 6.1/6.1/6.1 mm, one page each. The screen preview scales the sheet with `zoom` from the iframe's measured size (ResizeObserver) inside `@media screen`, so print geometry is untouched.
- Taught • for a single rendered page, bound the image by both axes of the printable box, not width alone; fit the preview with a screen-only zoom rule rather than resizing the print layout. Zero `@page` margin is safe here only because the document is one page (§11 #22).
- Verdict • covered: §11 #22 and §12 print; no skill change.

## 2026-12-03 · Flat 16 px rhythm in a map sidebar (Receipt Tools staff locations)

- Space Read • map sidebar panel · balanced · STEP 8 · DENSITY 5 · RIGOR 7 · tablet list, route-day picker and customer section must read as three groups, and the dot legend must stay on one line.
- Before • every child of the 340 px panel sat 16 px apart (card-head → list → date field → route summary → customer section), so the route summary looked as detached from its date picker as from the tablet list. Each card-head wrapped its hint under the title with a 16 px row-gap; the customer divider had 16 px on both sides; the legend at 13 px with a 16 px column gap wrapped "Theo địa chỉ" onto a second line beside a checkbox placed with `space-between`.
- After • date field + summary wrapped in one `.loc-route` group (8 px inside, 24 px from the list), card-heads stacked title/hint with 4 px, customer section 24 px above and below its hairline with 12 px between its parts, tools stacked (checkbox, then legend at 12 px with 12 px column gap). Measured: gaps 16 / 24 / 24, legend one row (x 25, 102, 216), panel content unchanged in width.
- Taught • when a sidebar's children all share the container gap, group the controls that act together (a picker and the line describing its result) into one wrapper with an intra-item gap and give that wrapper an inter-group margin; a two-line card-head needs its own small row-gap, not the container's.
- Verdict • covered: §6.B proximity ladder and §6.C label/result unit; no skill change.

## 2026-12-04 · Yes/No spec rows with conditional detail fields (Receipt Tools T&L report)

- Space Read • tablet form section · balanced · STEP 8 · DENSITY 5 · RIGOR 7 · each spec row is one unit (name + Có/Không), its detail fields belong to it, rows separate from each other.
- Before • new section; the existing report form uses dashed-underline fields with 8 px block margins.
- After • row = flex `space-between` with the name `flex:1 1 auto; min-width:0` and the radio pair `flex:none` (2 × 44 px pill labels, 8 px apart); detail fields indented 16 px with 4 px margins; rows 8 px apart plus a dashed hairline and 8 px bottom padding; under 560 px the head wraps with an 8 px gap. Measured: no horizontal scroll at 1152 and 600 px (scrollWidth = width), pills stay whole, MAC/IP fields full width inside the indent.
- Taught • for a choice row whose detail appears only on "yes", keep the detail tighter to its row (4 px) than rows are to each other (8 px + hairline), and indent it so it reads as belonging to the row above, not as a new row.
- Verdict • covered: §6.B/§6.C proximity and §4.C flex yield; no skill change.

## 2026-12-04 · PDF page grid with resizable previews (Tkinter page fixer)

- Space Read • desktop tool, page-card grid · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · thumbnail ↔ title ↔ actions read as one card, cards separate from each other.
- Before • new tool; first draft gave every card a fixed 176 px thumbnail and no outer canvas padding, so the first column touched the canvas edge.
- After • window margin 16, card inset 8, title 8 above / 4 below, grid gap 16 (measured 418 → 434 between cards), canvas padding 16; columns recomputed from `(width − gap) // (card + gap)` on every resize and on the Nhỏ/Vừa/To size switch (180/260/360 px); large preview opens in its own window, fitted by both axes with 16 px inset.
- Taught • when the thumbnail size is user-selectable, derive the column count from the card width each time instead of a fixed count, and keep the gap tokens constant across sizes so only the content scales.
- Verdict • covered: §3 gap ownership and §6.B proximity; no skill change.

## 2026-12-04 · Signature block on a generated Word payment request (python-docx)

- Space Read • printed form, signer column · balanced · STEP 8 · DENSITY 4 · RIGOR 8 · title, "(Ký, ghi rõ…)" and signer name must share one vertical axis.
- Before • the three lines were right-aligned, so each line's centre depended on its length; the short name sat ~40 pt right of the title's centre (owner flagged it from a screenshot).
- After • every signer paragraph gets `left_indent` = half the text width and `alignment = CENTER`, so they centre inside the right half; three blank lines kept as signing space. Measured on the Word-exported PDF: centres 425.2 / 425.3 / 425.2 pt, page count still 1.
- Taught • in documents, a multi-line signer block is centred on a shared column, never right-aligned line by line; indent + centre does it without a table and survives any name length.
- Verdict • covered: §14 documents (shared column for signature blocks); no skill change.

## 2026-12-04 · Camera wall: three live tiles in one row beside a fixed side panel

- Space Read • dashboard camera wall · balanced · STEP 8 · DENSITY 6 · RIGOR 8 · equal 16:9 tiles sharing one row, tile gap 16 below the 24 layout gutter.
- Before • `auto-fit minmax(min(100%, 480px), 1fr)` plus `grid-column: 1 / -1` on the main camera: one full-width tile, the other two half-width underneath; then a single-column variant that forced scrolling to reach the third camera.
- After • `repeat(auto-fit, minmax(min(100%, 320px), 1fr))`, no spanning, `align-items: start`. Measured at 1920 px: tiles 480 px wide (24→504, 520→1000, 1017→1497), header 56 px with all buttons on one line, no horizontal overflow; side panel 360 px unchanged.
- Taught • for a "show them side by side" request, drop the span rule and let `auto-fit` fill the row; the minimum (320) only decides when tiles wrap, so pick it from the narrowest header that still keeps its buttons on one line.
- Verdict • covered: §4 grid alignment and §8 responsive reflow; no skill change.

## 2026-12-05 · Five tabs in a 360 px side panel and a rule fieldset (Camera AI viewer)

- Space Read • side panel tabs + zone rule form · balanced · STEP 4 (inherited `--space-*`) · DENSITY 6 · RIGOR 8 · checkbox ↔ its detail 8, rule ↔ rule 16, block ↔ block 24.
- Before • adding a fifth tab ("Đếm qua vạch") pushed the tab row past the 360 px panel: page scrollWidth 1680 → horizontal scroll, last tab clipped; with `flex-wrap` alone the fifth tab dropped to a lone 360 px second row.
- After • shorter labels plus a count-gated compaction: `.tabs:has(.tab:not([hidden]) ~ … ×5) .tab { padding-inline: 4px; font-size: 14px }`. Measured: five tabs 66/60/63/82/89 px = 360, one row, every `scrollWidth ≤ clientWidth`; at 390 px viewport page scrollWidth = clientWidth (375). Rule details indent 24 under their checkbox and are hidden while unchecked (`.check:has(input:not(:checked)) + .rule-detail`).
- Taught • when a tab set grows with feature flags, compact only when the visible count actually exceeds the slot (a `:has` sibling-count selector), so setups with fewer tabs keep the roomier padding; measure the summed tab widths against the panel instead of trusting wrap.
- Verdict • covered: §4.C flex yield and §8 reflow; no skill change.

## 2026-12-05 · Featured full-width camera tile in a camera wall (Camera AI viewer)

- Space Read • dashboard camera wall · balanced · STEP 8 · DENSITY 5 · RIGOR 7 · site camera spans the column, the two others split the row below, tile gap 16 everywhere.
- Before • `repeat(auto-fit, minmax(min(100%, 320px), 1fr))` put all three tiles in one row at 1068 px wide; the owner asked for the dumping-site camera to be the biggest. Spanning it inside the same `auto-fit` grid would leave the two remaining tiles at a third each, because the spanning tile keeps all three tracks occupied so none collapse.
- After • only when a featured tile exists, `.cameras:has(> .cam.is-dumping)` switches to `repeat(2, minmax(0, 1fr))` with `container-type: inline-size`; the featured tile gets `grid-column: 1 / -1; order: -1`; `@container (max-width: 655px)` (2 × 320 + 16) sends every tile full-width. Measured: 1500 px viewport → featured 1068×657, others 526×352, gaps 16/16; 1920 → 1488×893 and 736×470; 390 → single column, scrollWidth = viewport.
- Taught • a featured tile needs a fixed track count, not `auto-fit`: span-all keeps every auto-fit track alive, so siblings shrink to 1/n instead of sharing the row. Gate the fixed grid on `:has()` so walls without a featured tile keep the flexible layout, and take the container-query breakpoint from the old minimum (n × min + gaps) so wrapping happens where it did before.
- Verdict • refinement-free: covered by §4 grid alignment and §8 reflow; no skill change.

## 2026-12-06 · Search box rendered as a field inside a field (Receipt Tools web)

- Space Read • global search bar · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · one 44 px frame, icon ↔ text 8, the input itself borderless.
- Before • the wrapper `.gs-box` drew the frame, and `.gs-box input { border: 0; padding: 8px 0; background: transparent }` was meant to reset the inner input. The page's global `input[type=search] { border: 1px; padding: 8px 12px; background: #fff; border-radius }` has the same specificity (0,1,1) and sits in an inline `<style>` loaded after `owner.css`, so it won: a 1px-bordered, white, 12 px-padded input sat inside the frame.
- After • `.gs-box input[type=search]` (0,2,1) with `border: 0; border-radius: 0; min-height: 0; width: auto; padding: 8px 0; background: transparent`, plus `:hover`/`:focus` resets because the global `input:hover`/`input:focus` add a border colour and focus ring. Measured in Chrome: inner border 1 px → 0, background #fff → transparent, padding-left 12 → 0, frame stays 44 px with the focus ring on the wrapper only.
- Taught • a component reset that only ties the global rule's specificity loses whenever the global sheet comes later; check source order before trusting a reset, and add one attribute or class to win, never `!important`.
- Verdict • covered: §12 cascade and stylesheet order; no skill change.

## 2026-12-06 · Path input with a save button beside it (Receipt Tools, Konect24 folder card)

- Space Read • settings row in a card · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · label ↔ input 8, input ↔ button 8, button bottom-aligned with the input.
- Before • `.grid` (auto-fit, minmax 220px) holding a `.field` (label + input) and a separate `.actions` cell: the button centred on the whole label+input stack, so it sat about 15 px above the input, and the input stayed at one grid track (≈530 px), cutting long UNC paths.
- After • reuse the page's existing `.inline-row` inside the `.field`: label on top, then input `flex: 1 1 auto; min-width: 0` + button `flex: none` in one row, form capped at 720 px to match the hint paragraph. Measured: input and button both y=2056, h=42; label→input 8, input→button 8; input 586 px at 1440 viewport, 182 px at 390 with no horizontal overflow; full path kept in `title`.
- Taught • a control and its action belong to one row under the label, not two grid cells: putting the button in a sibling cell aligns it to the label+input box, never to the input.
- Verdict • covered: §4.C alignment and §6.C label/control unit; no skill change.

## 2026-12-06 · Alert settings form in a side panel (Camera AI, Cảnh báo tab)

- Space Read • side-panel settings form · balanced · STEP 8 (inherited `--space-*`) · DENSITY 5 · RIGOR 8 · label ↔ input 4, item ↔ item inside a channel block 8, block ↔ block 24.
- Before • the form stacked its master switch, the Telegram block, the webhook block, the public URL field and the rules block with one `gap: 16px`, while each block's own stack used 8 px. Block titles ("Telegram", "Luật cảnh báo") sat 16 px below the previous block and 8 px above their own content: a 2:1 ratio on paper, but the 16 px also matched the field gap inside each rule card, so the groups read as one list.
- After • the form container owns `gap: 24px` (single owner), channel stacks keep 8 px, labels keep 4 px; the "Thêm luật" button gets 12 px below the rule list. Measured in Chromium at a 360 px panel: form children 24/24/24/24/24 apart, stack 8, label 4; `scrollWidth ≤ clientWidth` on every input+button row and every rule footer.
- Taught • when a nested card already uses the mid rung (12–16) for its fields, the parent form must jump to the next rung (24) or its groups merge with the card's internals; check the ladder against the deepest nested container, not only the parent's own children.
- Verdict • covered: §6.B proximity ladder (tiers ≥ 1.5×); no skill change.

## 2026-12-06 — Receipt Tools web: machine-spec card (printer survey form)

- Space Read • form · balanced · STEP 8 (inherited `--space-*`) · DENSITY 5 · RIGOR 8 · one field per row, every secondary button one style and never wrapping.
- Before • the card was a 2-column grid at ~760 px, so text inputs shrank to ~80 px beside long labels ("Converter (bộ chuyển đổi):") and their "Không áp dụng" buttons wrapped to 2–3 lines. Three button classes added later in the shared JS module (`.mf-na`, `.mf-scan`, `.mf-na-all`) had CSS only in the tablet stylesheet, so the web page drew browser-default buttons beside the styled "Bỏ máy này".
- After • single column, card gap 12, label/input/button centered on one line, the four secondary buttons share one rule (32 px tall, `white-space: nowrap`, `flex: none`). Measured in Chromium at 794 px: inputs 373–473 px, every button 32 px tall, `scrollWidth ≤ clientWidth` on all.
- Taught • when one JS component is rendered under two stylesheets, list every class the component emits and grep each stylesheet for it; a class styled in only one place is an unstyled control in the other.
- Verdict • covered: §4.C (buttons `flex:none`, text yields) and §8 (reflow over squeezing); no skill change.

## 2026-12-07 · Receipt Tools · action button beside a labelled field

- Space Read • form · balanced · STEP 8 (inherited `--space-*`) · DENSITY 5 · RIGOR 8 · the button sits on the input's row, not the label's.
- Before • the button lived in `.field.actions`; `.actions` (declared after `.field`) set `align-items:center` on a column flex box, so the button was centered horizontally in its grid track and started at the top of the cell, level with the label.
- After • `.field-action { justify-content:flex-end; align-items:flex-start }` (no `.actions`). Chromium at 1540 px: input bottom 1333, button bottom 1333, button left = track start (16 px gutter from the input).
- Taught • a shared utility class mixed onto a column flex container changes the cross axis: `align-items:center` that means "vertically centered" in a row means "horizontally centered" in a column.
- Verdict • covered: §4.C (shared baseline/bottom alignment in a mixed row); no skill change.

## 2026-12-08 · Receipt Tools · purchase-invoice line table at 1366 px

- Space Read • data-table (invoice lines, 10 columns of inputs/selects) · packed · STEP 4 · DENSITY 7 · RIGOR 9 · all columns fit the 1002 px editor at 1366, the item name is the one flexible column.
- Before • every column had a generous `min-width` and controls kept the global 12 px inline padding: table 1071 px in a 1002 px wrapper, so "Vào kho" and the delete link were cut; the name input got ~150 px and long names scrolled inside it.
- After • size each fixed column from its worst real content (code `MTX00001-07`, amount `999.999.999`, VAT "10%", unit "Chiếc", warehouse "Thành phẩm"); inline padding of table controls 12 → 8 (same as the slip table); warehouse labels sentence case instead of caps (−24 px); the "Vào kho" header may wrap (56 → 30 px column, checkbox still ≥ 24 px); name cell `width:100%` and a `textarea` with `field-sizing: content` so long names wrap and spare width goes to the name. Measured in Chromium at 1366: table 1002 = wrapper 1002, no control with `scrollWidth > clientWidth`, name column 153 → 213 px.
- Taught • a `canvas.measureText` check on a `<select>` under-reports the space it needs, because the native arrow sits outside the padding; verify select fit on a rendered screenshot (or with `appearance:none` and a known arrow width), not with canvas math.
- Verdict • refinement: worth one line in §8/§9 about measuring select fit visually; not distilled yet.

## 2026-12-08 · Receipt Tools · same line table at 1280 px

- Space Read • data-table · packed · STEP 4 · DENSITY 7 · RIGOR 9 · 916 px wrapper, table 989 px (73 over).
- After • fixed columns were already at their worst-content width, so only the wrapping name column could give: `min-width` 200 → 120 while keeping `width:100%`. Chromium: 1280 table 916 = wrapper, name 127 px; 1366 unchanged at 213 px because the name still takes all spare width; no control clipped at either width.
- Taught • once the flexible column wraps instead of clipping, its `min-width` is only a floor for the narrowest supported width, not its normal size; set it low and let `width:100%` give it the spare space on wider screens.
- Verdict • covered: §8 reflow (yield the tail-tolerant column); no skill change.

## 2026-12-08 · Receipt Tools · same line table below 1280 px

- Space Read • data-table → stacked line blocks · packed · STEP 4 · DENSITY 7 · RIGOR 9 · at 1024 the wrapper is 660 px while the nine fixed columns alone need 789 px, so shrinking is over; reflow.
- After • below 1280 px the table is `display:block`, each `tr` a 4-column grid (code + name spanning 3 / unit, qty, price, amount / VAT, warehouse, stock, delete), two columns below 960 px; `thead` is visually hidden and each `td` shows its label from `data-label`; row gap 12, column gap 8, block padding 16, hairline between blocks. Chromium at 1024, 820 and 390: table width = wrapper, page overflow 0, no clipped control, every control ≥ 24×24 (the checkbox was 22×18 and is now 24×24).
- Taught • (1) pick the grid breakpoint from the wrapper, not the viewport: with a sidebar, an 820 px viewport leaves a 456 px wrapper, so four columns were ~100 px and clipped a 112 px code; (2) a per-cell hover background (`tr:hover td`) turns into patchy tiles once cells become grid items; clear it in the stacked mode.
- Verdict • covered: §8 reflow instead of shrinking and §9 target size; no skill change.

## 2026-12-09 — Windows taskbar dock split into two blocks (Windhawk TaskbarXII, 3440 px)

**Space Read:** `os-taskbar-dock · balanced · STEP 4 · DENSITY 6 · RIGOR 9 · two sibling blocks: equal height, 8 px gap, group centred`

- Before: one merged bar; after the first split the tray block was 44 px tall (y 4..47) beside a 48 px app block (y 4..51) and the gap was 25 px, read by the owner as "still looks off".
- After: app block x 1106..1585, tray block x 1595..2326, both y 4..51, gap 8 px (matches the reference machine), outer margins 1106 / 1113.
- Method: measured block edges from a `PrintWindow` capture by scanning bright pixels on one row and two columns, not by eye and not from UIA rectangles (UIA reported correct positions while the tray was painted 1100 px away).
- Verdict: `refinement` of §4 (sibling blocks on one bar must share top and bottom edges; verify painted edges, since accessibility rectangles can disagree with pixels).

## 2026-12-10 · WacOS · iPhone Mirror waiting-screen footer (rounded phone window)

- Space Read • phone-window placeholder · balanced · STEP 4 · DENSITY 5 · RIGOR 7 · footer must sit inside the rounded safe area: side inset ≥ corner radius, bottom inset clear of the curve.
- Before • one no-wrap 8 pt line ("PC: 4 addresses · iPhone and PC must be on the same Wi-Fi") drawn in a box as wide as the 317 px phone, 51 px above the bottom; the string was wider than the phone, so both ends ran past the 43 px corners and got clipped.
- After • two wrapped lines (addresses, then hint at lower opacity) in a box inset by max(r, 0.1w) = 43 px per side, bottom 26 px (0.6r) above the edge, 4 px intra-item gap; QFontMetrics computes each block height so the stack grows upward when the address list wraps. PrintWindow capture: both lines fully inside the curve.
- Taught • on a rounded surface the safe text width is the surface width minus 2r near the bottom edge, not the surface width; a composed line built from data (address lists) gets measured at its worst case and split by meaning before it is allowed to clip.
- Verdict • covered: §9.D (measure composed labels at their worst, split by meaning) and §8.E (reserve the band); no skill change.

## 2026-12-11 · Receipt Tools · internal stock issue line table (web, 1440 px)

- Space Read • form + data-table · balanced · STEP 8 (inherited) · DENSITY 6 · RIGOR 8 · numeric headers right-aligned with their cells, row text centred on the 48 px quantity input.
- Before • shared `.report-table` sets `td { vertical-align: top }` and has no `th.num` rule, so the "Tồn hiện tại" header text ended 99 px left of its right-aligned value (894 vs 993) and the name text sat 10 px above the input's centre.
- After • table-scoped `.stock-issue-table th.num { text-align: right }` and `td { vertical-align: middle }`: header right edge = value right edge (993 = 993), text centre within 1 px of input centre; page scrollWidth 390 at 390 px.
- Method • measured with Range.getBoundingClientRect on the cell's text (not the cell box) in Playwright, before and after.
- Taught • a row that mixes an input with plain text needs middle alignment even when the shared table rule says top; scope the fix to the new table so existing tables keep their rhythm.
- Verdict • covered: §4 numeric alignment and §11 #21 (inputs beside static text); no skill change.

## 2026-12-12 · WacOS · Finder sidebar icon alignment

- Space Read • desktop navigation sidebar · packed · STEP 4 · DENSITY 7 · RIGOR 9 · preserve the 32 DIP rows and align the icon ink to the existing label column.
- Before • Golden Gate's download arrow had a 9×14 px ink box in a 32 px row. A 2× capture from the reference Finder measured 34×34 device pixels (17×17 pt).
- After • the first circular download symbol measured 18×17 px at 1×. Using the native mask on a 24 DIP canvas aligned to device pixels brought the 2× ink box to 34×34 px. Desktop measured 39×31 px and Documents 28×36 px on both machines. The software and GPU renderers agreed on all three bounds. A 1× window capture confirmed alignment with the labels.
- Taught • check the painted glyph bounds at a normalized scale before changing row metrics. Align the icon in its own column when the row and label are already correctly spaced.
- Verdict • covered: §7 optical alignment and §9 target size.

## 2026-12-13 · Receipt Tools tablet · notification panel items squeezed together

- Space Read • notification list · balanced · STEP 4 (inherited) · DENSITY 5 · RIGOR 7 · each item keeps its content height; intra-item 4 < inter-item 8.
- Before • the list is a `flex-direction: column` `<ul>` inside a panel with `max-height` and `overflow-y: auto`. Each `<li>` has `overflow: hidden` (swipe-to-delete), so its automatic minimum height is 0 and flex-shrink compressed every item. At 1280×800 with 8 items: 70 px rendered vs 119 px needed; the body line was clipped and touched the next card.
- After • `.notices-list > li { flex: none; }`. 8/8 items 119/119 px in landscape 1280×800 and portrait 800×1280; the list scrolls instead.
- Taught • a scrolling flex column whose children have `overflow` other than `visible` must set `flex: none` (or `flex-shrink: 0`) on the children; `min-height: auto` no longer protects them. Test with more items than fit, not with one or two.
- Verdict • gap: add to §4.C flex sizing.

## 2026-12-13 · Receipt Tools web · cash-closing table heading with status pills

- Space Read • control dashboard · balanced · STEP 8 (inherited) · DENSITY 6 · RIGOR 8 · heading and pills share one center line; inter-item 12 < inter-group 24.
- Before • the heading and two status pills were placed in the shared `.ops-row`, which bottom-aligns form rows and gives direct `span` children `min-height: 40px`. Each pill stretched into a 40 px capsule while the 22 px heading sat at the bottom edge, so the heading's center was 14 px lower than the pills' centers.
- After • a separate `.ops-head` row (`flex; align-items: center; gap: 8px`, pills `margin: 0`) measured H3 570/22 and both pills 570/20: same center line, pills at their natural height.
- Taught • a row helper built for form controls (bottom alignment, control-height floor) must not be reused for heading + badge rows. Give status rows their own center-aligned container and measure the centers instead of the boxes.
- Verdict • covered: §4.C row alignment.

## 2026-12-13 · Receipt Tools web · status dot beside a multi-line list item

- Space Read • tablet list · balanced · STEP 8 (inherited) · DENSITY 6 · RIGOR 7 · the dot belongs to the name line, not to the whole item.
- Before • a 32 px "T1" avatar was replaced by a 12 px status dot in an `align-items: center` row. Items wrap to 2–3 lines (name, note, battery/version), so the dot centered on the whole block and sat beside the note line, not the name.
- After • `align-self: flex-start` plus a top margin derived from the name line ((21 px line box − 12 px dot) / 2 ≈ 5 px). The measured center offset from dot to name was −0.2 px on all 5 items, including the single-line item.
- Taught • when a small marker replaces a tall avatar in a wrapping item, re-anchor it to the first line; row centering only worked while the avatar was as tall as the text. Measure marker center vs first-line center across items of different line counts.
- Verdict • covered: §4.C cross-axis alignment, §7 optical anchoring.

## 2026-12-13 · Receipt Tools tablet · avatar added to a wrapping name chip

- Space Read • tablet topbar chip · balanced · STEP 4 · DENSITY 5 · RIGOR 7 · avatar and name share one centered line; the pill keeps one height.
- Before • a 26 px round avatar was prepended inside a `max-width: 16ch; overflow-wrap: anywhere` pill (`padding: 6px 12px; border-radius: 18px`). The avatar ate the width, the name wrapped to two lines, and the pill grew to a lopsided tall capsule.
- After • `.has-avatar` variant: `inline-flex; align-items: center; gap: 8px; padding: 4px 14px 4px 4px; border-radius: 999px; white-space: nowrap`, 32 px avatar `flex: none`, name in a `min-width: 0` ellipsis span, max-width widened to 24ch (30vw / 36vw at the 1120 / 560 breakpoints). Measured at 1280/1024/540: chip 42 px, avatar inset 5 px top/bottom/left, avatar/name/status-text center offset 0 px, name one line, no clipping.
- Taught • adding a leading avatar to a width-capped pill changes its content demand: widen the cap by the avatar + gap, stop wrapping, and inset the avatar equally on all three sides it touches so it reads as concentric with the pill end.
- Verdict • covered: §4.C row alignment, §6.C intra-item gap.

## 2026-12-14 · Receipt Tools tablet · numeric badge centered in Android WebView

- **Space Read:** tablet top bar · balanced · STEP 4 · DENSITY 6 · RIGOR 8 · digit centered in a 22px pill
- **Measured:** WebView 158 on Samsung SM-X236B, system font scale 1.15 (textZoom), font 14.95px. `display:inline-grid; place-items:center; line-height:1` left the digit 3 CSS px above center (4.5 device px). Chrome on the same tablet (no textZoom, different fallback font) was only 0.7px high, so desktop and browser checks could not reproduce it.
- **Tried and rejected:** `text-box: trim-both cap alphabetic` has no effect on a grid container (not a block container); on a block it centered the box but this WebView clipped the glyph bottom at the trimmed edge. Explicit `font-family` changed nothing (Samsung font override). A canvas-painted `background-image` did not render.
- **Fix:** `padding: 0.2em 6px 0` with `box-sizing: border-box; height: 22px` on the grid badge. Measured in the release build: bell badge 0.5 device px, nav badge 0.0.
- **Method:** debug build with `webContentsDebuggingEnabled`, CDP over `adb forward`, live style variants, and per-variant screenshots measured by ink bounding box inside the pill. Check font metrics and textZoom on the real device before trusting any centering rule.
- **Verdict:** refinement (§7 optical alignment: glyph ink can sit far from the line box on mobile system fonts; verify ink on device).

## 2026-12-14 · Flexible invoice rows with a signature block

- Space Read · A4/A5 print form · packed · STEP 0.5 mm · DENSITY 8 · RIGOR 9 · reserve space for the warning and all signature columns.
- Measured in Chrome with print CSS. An extra warning pushed the standard sheet to 214.8 mm on A5 and 303.7 mm on A4. The signatures moved to page two.
- Applied the existing print and pagination guidance. The warning layout uses a 196 mm minimum content height before scaling. The table grows into the remaining space with a 4.75 mm minimum row height. Signature images and type sizes stay unchanged. The sheet measured 208.0 mm on A5 and 294.14 mm on A4 including padding.
- Verified 24 one-page PDFs across two layouts, two renderers, two paper sizes and three field combinations. Eight additional 45-row PDFs flowed to two pages each with totals once and signatures together on the last page. A nonrepeating totals group prevented a trailing blank page.
- Verdict · covered (§12 print and §14.G pagination).

## 2026-12-14 · Receipt Tools web · quiet status line pushed every page down

- Space Read · app form page · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · the page title should start at the main inset (32 px), not below a status line.
- Before • a one-line "Đã đồng bộ · time" status sat in flow above every page (20 px line + 8 px margin), so the title started at about 60 px and the owner asked to move the whole page up.
- After • at ≥ 901 px the quiet state is `position: absolute; top: 8px; right: 32px` inside `main { position: relative }`. Measured at 1680 and 1000 px: status 8–28 px, title 32 px, no overlap. With the side viewer open, `right` adds the viewer width so the line stays visible. Below 901 px the main inset is only 12–16 px, so the absolute line overlapped the title (status 116–136, title 124); the in-flow layout stays there.
- Taught • a low-priority status line may float inside the container's top inset only when that inset is taller than the line plus its offset; measure the narrowest breakpoint where the inset shrinks before taking it out of flow.
- Verdict · refinement (§6.D macro whitespace, §8 responsive).

## 2026-12-14 · Receipt Tools web · inline date inputs drifted off the signature axis

- Space Read · signature block · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · "Ngày [14] tháng [12] năm [2026]" must share the column axis with the role title and the signer name.
- Before • the row box was centered (box center = column center = 1168.5 px), but the 60 px year input held a 4-digit value, leaving about 12 px of empty field at the trailing edge. Ink measured from a screenshot: date 595.5 px vs title and name 601.5 px, 6 px to the left.
- After • under `@supports (field-sizing: content)`, the three inputs use `field-sizing: content; width: auto; min-width: 3ch; padding-inline: 4px`. Fixed widths stay as the fallback. Ink: date 599.5 vs 601.5 px. The remaining 2 px is the italic left bearing of "Ngày".
- Taught • a centered row that ends in a fixed-width input centers its boxes, not its ink. Size inline inputs to their content, or give the leading and trailing ends equal empty space, then measure ink rather than `getBoundingClientRect`.
- Verdict · refinement (§7 optical alignment, §4 shared axis).

## 2026-12-14 · Receipt Tools web · signer name and signature off the column axis

- Space Read · signature block · balanced · STEP 8 · DENSITY 5 · RIGOR 8 · name, signature and title share one axis.
- Before • in a centered `<input list>` the text sat 11 px left of the input center in Chrome even while idle, because Chrome keeps room for the datalist arrow (`::-webkit-calendar-picker-indicator`). Headless Chromium without `channel="chrome"` might not reproduce it. Tablet signature PNGs have uneven blank margins, so the ink sat about 9 px right of a box that was itself centered.
- After • hide the indicator on those centered inputs. Typing still opens the suggestions. Measured ink offset: 0 px idle, hover and focus. On image load, a canvas scan finds the ink bbox (alpha > 40 and not near-white) and applies `translate` by the half-difference. If the image is not laid out yet, the rendered width comes from the `max-width`/`max-height` contain size. A synthetic right-heavy signature moved by −38.7 px and its ink landed on the column center (0 px).
- Taught • centered text in a native input with built-in affordances (datalist arrow, clear button, spinner) is centered in the remaining space, not in the box. Verify ink in real Chrome. Center user-drawn images by their ink, not by their canvas.
- Verdict · refinement (§7 optical alignment).

## 2026-12-15 · Receipt Tools tablet · native view overlay ignored CSS vertical centering

- Space Read · tablet form + table · balanced · STEP 8 · DENSITY 6 · RIGOR 8 · cell text and signer names must share the row's middle line on the real device, not in the browser.
- Before • the app mirrors DOM text into Android `TextView`s laid over the WebView. A plain text view gets `Gravity.TOP` in its element's box, so `vertical-align: middle` (Thành tiền cell, 85 px row) and `line-height: 40px` (signer name) were dropped: the amount sat about 20 px above the price beside it, and the Bên B name 13 px above the Bên A input. A single-line `EditText` kept its scroll at the caret after blur, so a long item name showed its tail (":ho 5 máy…").
- After • pass the text's `Range.getBoundingClientRect()` as the native box for the amount cell; give the signer name real `padding: 8px 0; line-height: 24px` so the text box itself sits centered; `setSelection(0)` on blur for single-line fields. Measured on SM-X236B at 1.5 dpr: amount vs price 2 px, signer names 1 px, long names start at the first character.
- Taught • when a hybrid app re-renders text natively, centering must live in geometry the bridge copies (the text's own rect, padding), not in properties it drops (`vertical-align`, `line-height` on single lines). Verify on the device, because the browser preview is correct.
- Verdict · refinement (§4 shared axis, §8 verification on the real surface).

## 2026-12-20 · Receipt Tools tablet · portrait and narrow widths, measured across 13 viewports

- Space Read · tablet data-entry app · balanced · STEP 4 (inherited) · DENSITY 6 · RIGOR 8 · tables and action rows must fit the 734 px content box of an 800 dp tablet in portrait.
- Before • (1) the report table had `min-width: 800px` inside a 734 px box, so the delete column sat off-screen behind a scroll nobody noticed; (2) a `@media (max-width: 900px) { .pay-icon { grid-row: auto } }` override sat 22 lines above the base rule `.pay-icon { grid-row: span 2 }` with equal specificity, so it never applied and the label sat 11 px above the icon center; (3) the chat log height was `100dvh − topbar − 208px` in both layouts, so in the single-column layout the thread strip (143 px) pushed the composer below the fold; (4) the single-column chat grid used `1fr`, and a horizontally scrolling thread row inflated the track, giving 29–121 px of page overflow below 442 px; (5) three action buttons beside each customer squeezed the name into about 250 px.
- After • table `min-width: 720px` with tighter columns under 820 px (H-scroll 734<800 gone); override rewritten as `.pay-tile .pay-icon` after the base rule (offset 0 px); chat log subtracts the strip height under 820 px (composer ends 68 px above the viewport bottom); `minmax(0, 1fr)` + `min-width: 0` (page overflow 0 at 320–1600 px); customer rows stack under 820 px. Verified on SM-X236B in both rotations.
- Taught • a media-query override placed before its base rule is dead code with no warning; check the computed value at the breakpoint, not the presence of the rule. A viewport-height formula tuned for a two-column layout must subtract whatever stacks above the box once the columns collapse. Existing layout tests may pin minimum field widths (here 48 px quantity, 72 px warranty), so run them before trusting tightened column widths.
- Verdict · covered (§9.D scroll-region overflow, §8.I) + refinement (§12 cascade order of responsive overrides).

## 2026-12-20 · Editable sales table · pinned codes and wrapped item names

- Space Read · compact data entry · STEP 4 · DENSITY 8 · RIGOR 9 · keep the description wider than every other column while the code stays visible.
- Before • At 1440 px the description had 179 px and wrapped to four lines. The code and quantity sat 30 px above the middle of the 93 px row.
- After • The description gained 212 px and fit in two lines. The row measured 57 px and both controls were centered within 1 px. The 128 px code stayed pinned. Chromium checks at 320–1600 px covered horizontal scrolling, saved widths, keyboard focus and the return to desktop size. The price field and amount text shared the horizontal centers of their headers across 14 viewport widths. The text range sat 0.5 px above the row center.
- Taught • Reserve room for the pinned cell in the scroll area and in the width available to the focused editor. Check the editable text separately from its cell. Removing redundant horizontal padding recovered the 6 px that long codes needed under increased letter spacing.
- Verdict · covered (§4 shared axes, §8.I resize round trips, §9 text spacing and focus).

## 2026-12-20 · Tablet tables · Sticky columns in a native scroll view

- Space Read · compact data entry · STEP 4 · DENSITY 8 · RIGOR 9 · preserve the same column centers through a portrait-to-landscape round trip.
- Before • A single-line name overran its visible field by 297 px at 800 px. A side panel left only 578 px for a 752 px table at 1024 px.
- After • At 800 px the same name fit on four lines, then three at 1280 px. At 1024 px the panel stacked above the form, leaving 910 px for the table. The 128 px code remained visible through a full horizontal scroll at 390 px.
- Taught • When mapping a sticky web cell into native views, subtract its sticky displacement before exporting the child rectangles. Translate the cell background, heading and field together using the native scroll offset. Run the pre-draw pass before capturing centered Android text. A measurement-only capture can falsely show an empty field.
- Verdict · covered (§4 shared axes, §8.I resize round trips, §9 focus and clipping).

## 2026-12-24 · Office 23 web · whole-app alignment pass, 320 to 1440 px

- Space Read · office suite (ribbons, grids, dialogs) · packed · STEP 4 · DENSITY 8 · RIGOR 8 · dialogs and panels must work at 390 px without changing the desktop layout.
- Before • (1) two-column dialogs kept inline `gridTemplateColumns`, so the chart preview was cut off at 390 px; (2) a 240 px notes panel squeezed the PDF page to 7% zoom; (3) the print preview bar sat below the 844 px viewport; (4) labelled settings rows dropped their switch to a second line; (5) at 1024 px the title-bar buttons covered the save state; (6) a status button changed to `inline-flex` lost the space between its icon and label.
- After • column widths moved to a custom property read by one `.split-grid` class that stacks on phones; the notes panel covers the canvas, which is hidden with `visibility` so the page keeps its 61% fit; the preview bar has `flex: none` and ends at 804 px of 804; rows holding a switch use `flex-wrap: nowrap`; the title bar falls back to icon buttons; the button has a 4 px gap. Checked in Chromium by screenshot and by a scan of every tab for icon and text nodes less than 2 px apart.
- Taught • turning an inline element into a flex container deletes the whitespace between icon and text, so add `gap` in the same edit. A full-width side panel on a phone should hide the canvas with `visibility`, because `display: none` or squeezing makes fit-to-width recompute. In a flex column, action bars need `flex: none` or the scroll area pushes them out. A density rule that fixes the width of icon buttons must exclude labelled ones. A centered toast at `left: 50%` needs `width: max-content`, or half the viewport caps it. Draw a tab strip's bottom rule as an inset shadow when the active tab must cover it.
- Verdict · covered (§8.B, §12 inline layout properties, §4.C) + refinement (§7 icon and label gap after a display change).
