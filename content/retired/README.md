# Retired pages

Pages for products Aquemi does not offer at this time. They are kept here unchanged so they can come back, and the build does not read this folder.

| Page | Retired | Why |
| --- | --- | --- |
| `04-sys-wfi-distillation.json` | 2026-10-30 | WFI and multi-effect stills not offered |
| `05-sys-wfi-membrane.json` | 2026-10-30 | WFI not offered |
| `06-sys-pure-steam.json` | 2026-10-30 | Pure steam not offered |
| `19-ind-biotech.json` | 2026-10-30 | Page is built on WFI and pure steam for biologics |
| `21-ind-cdmo.json` | 2026-11-05 | Contract manufacturers: mostly repeated the pharma page, which now has a contract-manufacturing row |

The current offering is a modular polypropylene (PP) package with PVC pretreatment: pretreatment, RO, DI/EDI and distribution. Stainless steel piped systems are not offered.

## EMI and Products restructure (retired 2026-11-23)

The Systems section became **EMI**, the modular skid system (PT, RO, EDI, SDS skids and Controls), and a **Products** section was added for the standard items (P-40, P-80, dosing tank, A-9 (first drafted as AeroWell; renamed 2026-11-29)). Two pages were retired to `products-2026-11/`; nothing of theirs that buyers use was lost:

| Page | Where its content went |
| --- | --- |
| `22-compliance.json` (Standards we design to) | The Purified Water limits block is on `emi#limits`. The standards map and the water-standards table are retired (their looks stay in the section library). |
| `25-projects.json` (Applications) | The typical configurations are on `emi#configurations`; the supplier-check table is on `quality#verify`. |

Two pages moved rather than retired: Documentation package is now `svc-documentation` under Services, and Quality management is now `quality` under Company. Every link to the old ids was rewritten (`sys-pw` → `emi-ro`, `sys-pretreatment` → `emi-pt`, `sys-storage` → `emi-sds`, `sys-monitoring` → `emi-controls`, `systems` → `emi`, `cmp-documentation` → `svc-documentation`, `cmp-quality` → `quality`, `compliance` → `emi#limits`, `projects` → `emi#configurations`), and the illustrations were renamed to match.

## Site simplification (retired 2026-11-05)

The owner asked for a site that shows only what Aquemi offers today, with less repetition and less technical depth up front. Technical detail now comes in discovery meetings, per client. Every page was simplified and about 60 sections were retired. `simplify-2026-11/` holds every page file (and `core.js`, the nav) exactly as it was before. The section library (`sections.html`) keeps every retired section with its last content.

What came out:
- **Standards:** European standards (Ph. Eur., EU GMP and its Annexes, EMA, EN) and WHO TRS 1033. The focus is North America.
- **Equipment options:** second-pass RO, CO2 removal, hot-water sanitization, duplex RO trains, and dead-leg specifications and registers.
- **Controls:** SCADA, historian, network and remote-access options, and controls replacement. Process design and automation for other water system builders is offered instead, as one line on Services.
- **Technical and compliance depth:** dense spec tables, clause tables, and compliance detail beyond surface level.
- **Repetition:** repeated document lists, FAQs, PP heat-rating sentences and exclusion lines, each now kept in one place.
- **Bottom band:** the water animation (`CLOSE_WATER` in `assets/src/parts/Closing.js`).

To bring something back, compare the file in `simplify-2026-11/` with its live copy and restore the parts you want. A retired section comes back by restoring its block. Its look is still in the library.

## Part 11 content (retired 2026-11-04)

The first systems use polypropylene piping with simplified controls, which may not meet 21 CFR Part 11. So the site no longer claims or maps to 21 CFR Part 11, EU GMP Annex 11 or GUI-0050, and promises no audit trails, electronic records or electronic signatures. `part-11/` holds each affected page file exactly as it was before that change (commit 503a507). The pages themselves stay live, without that content. The biggest cuts:

- `09-sys-monitoring.json`: the "Data integrity, clause by clause" section (look `clause-crosswalk`, `#data-integrity`) and the FAQ "Which Part 11 clauses need our procedures?".
- `16-svc-upgrades.json`: "Data integrity gaps in older controls" (`#data-integrity-gaps`) is now "Gaps in older controls" (`#controls-gaps`), with risks in place of Part 11 and Annex 11 clauses.
- Rows, tags and FAQ lines on the other pages, the standards entries on `22-compliance.json`, and the signature placeholders on `23-cmp-documentation.json`.

The section library (`sections.html`) keeps the earlier versions of every changed section as retired specimens. To bring the content back, compare a file in `part-11/` with its live copy in `content/pages/` and restore the parts you want. Do this once the controls can support Part 11.

To bring a page back: move it to `content/pages/`, add its id back to the footer in `assets/src/parts/Footer.js` and to the related links of the pages that pointed to it, list it in `design-system/page-inventory.md`, then run `python tools/design_system.py build`. Its drawing and icon entries in `assets/src/` were left in place.
