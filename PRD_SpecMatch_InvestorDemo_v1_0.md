# SpecMatch — Investor Demo PRD
### Fully hardcoded demo MVP website · no backend · no AI · no database
**Version:** Demo-1.0 · **Date:** July 2026
**Relationship to other documents:** This is a SEPARATE, self-contained build from the real SpecMatch application (which exists and is specified in `PRD_SpecMatch_v3.1.md` / `PRD_SpecMatch_v4.0.md`). This demo borrows the real product's design, vocabulary, and verified sample data, but contains **zero backend logic**. Attach `DESIGN-notion.md` and `UIUX_SpecMatch_v1.1.md` alongside this file in every build session — visual tokens and component styling come from there and are binding.

---

# PART 1 — CONTEXT (read before building anything)

## 1.1 What SpecMatch is
SpecMatch reads a specification (a tender's technical requirements or a purchase spec) and a vendor's offer document, then produces a line-by-line compliance verdict — with proof. Built for engineers at Indian equipment manufacturers (OEM/EPC bid teams) who buy sub-components — motors, pumps, valves, dampeners — and must verify vendor offers against tender requirements before committing them to a bid.

**Core job statement:** "Given a requirements document and one or more offer documents, tell me — with proof — exactly which requirements are met, violated, exceeded, or silently omitted."

## 1.2 Why the product matters (the pitch this demo must land)
Indian tender-tech platforms (ContraVault, QuickBid, Minaions) handle **bidder-eligibility** compliance — turnover, certificates, EMD. None handle **engineering compliance**: whether a vendor's motor datasheet actually satisfies the tender's technical clauses. A single silently-omitted deviation (tender says IP66, datasheet says IP55, page 18 vs page 4) surfaces at inspection — after the purchase order. That gap is the product.

**Naming discipline:** never use "Go/No-Go" anywhere (competitor ContraVault's named feature). SpecMatch outcome states: `Acceptable for bid` / `Conditional` / `Not acceptable as-is`.

## 1.3 What THIS build is — and is not
**Is:** a polished, clickable demo website for investor meetings. It looks and feels exactly like the real product, walks through the full workflow, and displays real, verified sample data (a genuine BARC tender's motor requirements vs two sample vendor offers). Everything on screen is pre-written and plays back deterministically — the demo can never fail live.

**Is NOT:** the real product. This build has:
- **No backend.** No API routes, no server logic beyond static serving.
- **No AI/LLM calls.** All "extraction" and "comparison" results are hardcoded and revealed after short, realistic simulated delays.
- **No database.** All state lives in client memory (React state). Refreshing the browser resets the demo — this is acceptable and even useful (fresh start for the next pitch).
- **No auth.** A cosmetic sign-in screen that accepts anything.
- **No file parsing.** Uploading any file just triggers the scripted playback; the three real sample PDFs are bundled as static assets for display.

## 1.4 The demo story (the exact 3-minute walkthrough an investor sees)
1. **Sign in** (cosmetic) → Home with one empty state → "New comparison".
2. Create project "BARC Triplex Pump — Motor Package", subject `motor`.
3. **Upload the specification** (any PDF, or a bundled "Use sample tender" button) → progress plays ("Reading document… Extracting requirements — 9 of 13 sections") → **13 requirements appear, every one with a page/clause citation into the real BARC tender**.
4. Reviewer skims the requirement list → **Lock requirements**.
5. **Upload vendor offer 1** → Apex Motors plays back → **Upload vendor offer 2** → Shakti Electricals plays back.
6. Press **Compare** → verdict counts tick up → two reports:
   - **Apex Motors — "Acceptable for bid"** (12 complies, 1 superior)
   - **Shakti Electricals — "Not acceptable as-is"** (3 complies, 6 deviates, 2 needs review, 2 not stated)
7. Open a `DEVIATES` row → **Evidence Drawer**: the tender clause and the vendor's line side by side, highlighted in the actual PDFs. This is the money shot — "no uncited verdicts, ever."
8. **Vendor matrix**: Apex vs Shakti side-by-side across all 13 parameters.
9. Point at the `NOT STATED` rows: "vendor silence never counts as compliance."

Every screen in Part 4 exists to serve this script. Nothing else is in scope.

---

# PART 2 — TECH STACK (demo build)

| Layer | Choice | Notes |
|---|---|---|
| Framework | Next.js 15 (App Router), React 19, TypeScript | Same stack as the real app so components can migrate later; static/client-only — **no API routes** |
| Styling | Tailwind + shadcn/ui themed to `DESIGN-notion.md` tokens | NOT default shadcn; light-first |
| Icons | Lucide, stroke 1.75 (per UIUX spec §2) | |
| Charts | Recharts | Compliance Snapshot donut/bars |
| PDF display | `react-pdf` (client-side) rendering the three bundled PDFs from `/public/demo-docs/` | Highlight = absolutely-positioned overlay boxes at pre-measured coordinates (hardcoded per citation), no text-layer search needed |
| State | React state/context only. No localStorage, no cookies, no DB | Refresh = reset (intended) |
| Data | ONE file: `src/data/fixtures.ts` — every requirement, offer fact, verdict, citation, chart number, matrix row in this PRD Part 5 | Single source; UI never hardcodes data inline |
| Hosting | Vercel (static) | Shareable URL for investors |

**Bundled assets** (`/public/demo-docs/`): `BARC_Tender.pdf` (real tender — 25 pages), `Apex_Motors_Technical_Offer_AMX-225M-4.pdf` (fictitious sample, Rev 1), `Shakti_Electricals_Quotation_SE-200L-4.pdf` (fictitious sample). The vendor PDFs carry a "fictitious sample" footer; keep it. If this repo will ever be public, confirm with the owner before committing the BARC PDF (real institutional document).

---

# PART 3 — GLOBAL UI RULES (binding)

## 3.1 App shell
- **Header (every page):** left — sidebar toggle + breadcrumbs `Home / {Project} / {Page}`; right — quiet amber pill `Demo data` + user avatar menu (name, "Sign out"). 56px, design tokens.
- **Sidebar:** per UIUX §3 — collapsed 56px icon rail: logo, New comparison (accent CTA), Home, Vendors, Exports, spacer, Settings, Help. Hover-expand overlay.
- **Footer (every page):** slim row — "SpecMatch © 2026" · Help · Privacy note · right: `v-demo` tag.
- **Page title block:** H1 + context line. Report pages MUST read "{Vendor} offer vs BARC Triplex Pump specification". Never a bare title.
- **Stepper (project workspace):** `1. Upload specification → 2. Review & lock requirements → 3. Add vendor offers → 4. Compare → 5. Report`. Completed = checked + clickable; current = highlighted; future = muted.

## 3.2 Loading & motion
- Simulated delays: spec "extraction" ~2.5s with staged progress text; each vendor ~1.8s; compare ~1.2s with verdict counts ticking up.
- Skeletons (shadcn Skeleton) for any view transition; spinners only inside buttons. No bare "Loading…" text anywhere.
- Comparison-complete moment: counts tick up, outcome chip settles (CSS scale 115%→100%, ~600ms). No animation in the report table, Evidence view, or PDF panes (UIUX §10.2 ban).

## 3.3 Vocabulary (binding, from the real product)
- Verdict chips exactly: `COMPLIES · SUPERIOR · DEVIATES · NOT STATED · ASSERTION ONLY · NEEDS REVIEW · NOT APPLICABLE`.
- Outcome banners exactly: `Acceptable for bid` / `Conditional` / `Not acceptable as-is`.
- **Banned words** anywhere in UI copy: engine, module, pipeline, appraisal, gap analysis, OCR, system ready, recommendation, award, bidder ranking, compliance percentages, Go/No-Go, AI-powered (as a crutch), model names.
- One primary CTA per screen. Every report footer carries the sign-off line: "Reviewed by: ______ · SpecMatch surfaces evidence; the engineer signs the bid."

---

# PART 4 — SCREENS (complete inventory, nothing more)

| # | Route | Contents |
|---|---|---|
| S1 | `/` | Mini landing: H1 "Every vendor deviation. Found. Proven.", sub-line, single CTA `Open the demo`, trust strip. (Full marketing landing is out of scope.) |
| S2 | `/login` | Cosmetic email/password + `Sign in` (accepts anything, no validation claims), small print "Demo environment". |
| S3 | `/home` | Empty state card ("No comparisons yet") + primary `New comparison`. After the project is created it lists one project card (title, `motor` chip, stage, Delete in overflow menu — delete just resets state). |
| S4 | `/projects/new` | Title (prefilled "BARC Triplex Pump — Motor Package"), subject item select (`motor`), `Create`. |
| S5 | `/projects/demo` | THE workspace: stepper + two panels. **Spec panel:** drop zone + `Use sample tender` button → progress playback → requirement list (13 rows: parameter, requirement text, page/clause chip; click chip = Evidence Drawer) → `Lock requirements` primary CTA. **Vendor panel:** disabled-waiting before lock ("Lock the specification to start comparing vendor offers"); after lock becomes an active drop zone + `Use sample offers` → offer cards (Apex, Shakti) with processing status. When both processed → single primary `Compare`. |
| S6 | `/reports/apex` and `/reports/shakti` | Outcome banner + verdict distribution bar (counts, not percentages) + Compliance Snapshot (Recharts: verdict donut + per-category bars) + 13-row verdict table (requirement, required, offered, verdict chip, note; assumption note visible on Apex R1) + `View evidence` per row + export tiles (PDF/XLSX/JSON tiles present; clicking downloads a pre-generated static file from `/public/demo-exports/` — generate these once at build time; Email tile shows "Not configured"). |
| S7 | Evidence Drawer (overlay on S5/S6) | 55% split-pane: left = requirement side (BARC PDF page at the citation, highlight box, verbatim quote below); right = offer side (vendor PDF page, highlight, verbatim). Arrow keys move between rows. Caption under each pane: "Sample document (demo)". |
| S8 | `/projects/demo/matrix` | Vendor matrix: 13 parameters × (Required, Apex, Shakti) with verdict chips per cell; column header carries each vendor's outcome banner. |
| S9 | `/settings`, `/help` | Minimal real pages: Settings shows profile fields (static) + a disabled "AI provider" section labeled "Available in the full product"; Help shows the seven-verdict guide (doubles as investor education). |

Out of scope (do NOT build): revisions/delta, chatbot, vendor directory content, templates, usage/billing, email export, real exports generation at runtime, N:1 mode.

---

# PART 5 — THE HARDCODED DATA (complete, verbatim, verified against the real documents)

All of this goes in `src/data/fixtures.ts`. Citations were verified word-for-word against the three bundled PDFs — do not "improve" or paraphrase any `verbatim` string, and do not change any verdict.

## 5.1 Specification requirements (source: BARC_Tender.pdf — real citations)

| ID | Parameter | Requirement (display text) | Citation page | Clause | Verbatim (exact) |
|---|---|---|---|---|---|
| R1 | motor_rated_output | Motor kW rating: 110% of maximum pump kW requirement considering 120% of rated flow | 22 | Annexure-II 2(b) | "kW/ HP rating : Should be 110% of maximum kW/HP Requirement of the pump considering 120 % of the flow corresponding to rated discharge pressure." |
| R2 | efficiency_class | Efficiency IE3 minimum | 22 | Annexure-II 2(g) | "Efficiency : IE3 minimum" |
| R3 | enclosure_protection | TEFC enclosure, degree of protection IP55 | 22 | Annexure-II 4 | "Degree of protection : TEFC, IP-55" |
| R4 | terminal_box_protection | Terminal box protection equal to or better than IP66 | 19 | Section B 4.6 | "Terminal boxes should be totally water proof and protection should be equal to or better than IP 66." |
| R5 | insulation_temp_rise | Class F insulation; temperature rise limited to Class B | 19 | Section B 4.5 | "Motor shall be provided with Class F insulation except when stated otherwise. However the temperature rise of windings should be limited to those for Class-B for normal operation." |
| R6 | starting_current | Starting current not to exceed 6× full load current (DOL) | 23 | Annexure-II 9(c) | "Maximum starting current : Not to exceed 6 times of the rated full load current under DOL starting" |
| R7 | supply_variation | 415 V ± 10%; sustained combined voltage+frequency variation 10% (arithmetic addition) | 17 | Section B 3.1 | "Rated voltage and its variation 415 V ± 10% at 50 Hz." + "Sustained Combined variation of frequency and voltage (arithmetic addition) 10 %" |
| R8 | design_ambient | Suitable for ambient up to 50 °C | 17 | Section B 3.1 | "Ambient temperature at the location of motor 10 to 50 °C" |
| R9 | duty | S1 continuous duty | 22 | Annexure-II 6 | "Duty (whether any service Factor intended) : Yes, S1, Continuous" |
| R10 | winding_thermostat | Stator winding thermostat, one per phase | 5 | Section A 3.7(A) | "Thermostat on stator winding for protection against overheating in each phase." |
| R11 | bearing_type | Antifriction bearing type | 23 | Annexure-II 15 | "Bearing type : antifriction" |
| R12 | vibration | Vibration limit as per ISO 10816 | 23 | Annexure-II 16 | "Vibration limit : as per ISO 10816" |
| R13 | painting | One coat primer + two coats paint per industrial standard and site condition | 20 | Section B 5 | "treated with one coat of primer and finished with two coats of paint as per the industrial standard and as per the site condition." |

## 5.2 Vendor A — Apex Motors India Pvt. Ltd. (Apex_Motors_Technical_Offer_AMX-225M-4.pdf, Rev 1)
Outcome banner: **Acceptable for bid** · Distribution: 12 COMPLIES, 1 SUPERIOR.

| Req | Offered (display) | Cit. page/clause | Verbatim (exact) | Verdict | Note |
|---|---|---|---|---|---|
| R1 | 22 kW | 1 / 2.1 | "Rated output: 22 kW at 415 V, 50 Hz, 4 pole, 1475 rpm (synchronous 1500 rpm)." | COMPLIES | **Assumption (shown on row):** pump maximum requirement ~19 kW → 1.1 × 19 ≈ 21 kW → 22 kW next standard rating |
| R2 | IE4, FL eff. 93.3% | 1 / 2.2 | "Efficiency class: IE4 (Super Premium Efficiency) as per IS 12615 / IEC 60034-30-1. Full load efficiency 93.3 percent." | SUPERIOR | IE4 exceeds IE3 minimum |
| R3 | TEFC IP55 | 1 / 2.3 | "Enclosure: TEFC, degree of protection IP55 as per IS/IEC 60034-5." | COMPLIES | |
| R4 | IP66 cast iron | 1 / 2.4 | "Terminal box: cast iron, degree of protection IP66, rotatable in steps of 90 degrees, positioned right hand side viewed from driving end." | COMPLIES | |
| R5 | Class F / rise Class B | 1 / 2.5 | "Insulation: Class F insulation system with temperature rise limited to Class B limits at rated output." | COMPLIES | |
| R6 | 5.8 × FLC | 1 / 2.6 | "Starting: direct on line (DOL). Starting current 5.8 times full load current." | COMPLIES | 5.8 ≤ 6.0 |
| R7 | Combined ±10% stated | 1 / 2.7 | "Supply system: 415 V plus/minus 10 percent, 50 Hz plus/minus 5 percent, combined variation plus/minus 10 percent (absolute sum)." | COMPLIES | |
| R8 | 50 °C | 1 / 2.8 | "Design ambient temperature: 50 deg C, altitude up to 1000 m above MSL." | COMPLIES | |
| R9 | S1 | 1 / 2.9 | "Duty: S1 (continuous running duty)." | COMPLIES | |
| R10 | Thermostats, 1 per phase | 1 / 2.14 | "Winding protection: stator winding fitted with thermostats, one per phase, wired to the auxiliary terminal box for connection to the purchaser control circuit." | COMPLIES | |
| R11 | Antifriction ball bearings 6312/6309 | 1 / 2.11 | "Bearings: grease lubricated deep groove antifriction ball bearings, DE 6312 ZZ C3 and NDE 6309 ZZ C3." | COMPLIES | |
| R12 | ISO 10816-1 Zone A, 1.8 mm/s RMS | 1 / 2.12 | "Vibration: vibration severity within Zone A limits as per ISO 10816-1. Measured vibration velocity 1.8 mm/s RMS at rated speed, no load." | COMPLIES | |
| R13 | Epoxy primer + two coats epoxy, RAL 5012, 120 µm | 1 / 2.13 | "Painting: surface treated with one coat of epoxy primer and finished with two coats of epoxy paint suitable for industrial site conditions, final shade RAL 5012 blue, total dry film thickness 120 microns minimum." | COMPLIES | |

## 5.3 Vendor B — Shakti Electricals & Engineering Co. (Shakti_Electricals_Quotation_SE-200L-4.pdf)
Outcome banner: **Not acceptable as-is** · Distribution: 3 COMPLIES, 6 DEVIATES, 2 NEEDS REVIEW, 2 NOT STATED.

| Req | Offered (display) | Cit. page/clause | Verbatim (exact) | Verdict | Note |
|---|---|---|---|---|---|
| R1 | 18.5 kW | 1 / 2.1 | "Rated output: 18.5 kW, 415 V, 50 Hz, 4 pole, 1470 rpm, from our standard range." | DEVIATES | Below the 110%-rule rating (≈22 kW required under same assumption) |
| R2 | IE3, 91.2% | 1 / 2.2 | "Efficiency class: IE3 as per IS 12615. Full load efficiency 91.2 percent." | COMPLIES | |
| R3 | TEFC IP54 | 1 / 2.3 | "Enclosure: totally enclosed fan cooled, degree of protection IP54." | DEVIATES | IP54 < IP55 |
| R4 | IP55 sheet steel | 1 / 2.4 | "Terminal box: sheet steel terminal box, degree of protection IP55, top mounted." | DEVIATES | IP55 < IP66 |
| R5 | Class F / rise Class F | 1 / 2.5 | "Insulation: Class F insulation. Temperature rise within Class F limits at rated output." | DEVIATES | Rise not limited to Class B |
| R6 | 7.0 × FLC | 1 / 2.6 | "Starting current: 7.0 times full load current at DOL starting." | DEVIATES | 7.0 > 6.0 |
| R7 | ±10% V, ±5% Hz only | 1 / 2.7 | "Supply: suitable for 415 V plus/minus 10 percent, 50 Hz plus/minus 5 percent." | NEEDS REVIEW | Combined variation not addressed |
| R8 | 45 °C | 1 / 2.8 | "Design ambient temperature: 45 deg C, altitude up to 1000 m." | DEVIATES | Below required 50 °C |
| R9 | S1 | 1 / 2.9 | "Duty: S1 continuous duty." | COMPLIES | |
| R10 | — | — | *(no mention in document)* | NOT STATED | Thermostat never mentioned; silence is not compliance |
| R11 | Ball bearings, reputed make | 1 / 2.11 | "Bearings: ball bearings at both ends, grease lubricated, of reputed make." | COMPLIES | Ball bearings are antifriction type; make/model not specified (noted) |
| R12 | — (noise figure only) | — | *(offers only "Noise level: 82 dB(A)…", vibration never addressed)* | NOT STATED | Vibration per ISO 10816 not addressed |
| R13 | Synthetic enamel, standard shade | 1 / 2.13 | "Painting: synthetic enamel paint, manufacturer standard shade (Siemens grey)." | NEEDS REVIEW | Enamel offered; suitability for site condition to be confirmed |

## 5.4 Derived display data (also in fixtures.ts — never computed live)
- Verdict donut (Apex): complies 12 · superior 1. (Shakti): complies 3 · deviates 6 · needs_review 2 · not_stated 2.
- Category bars (both vendors), categories: Electrical (R1,R2,R6,R7), Mechanical/Construction (R3,R4,R10,R11,R13), Thermal (R5,R8), Operational (R9,R12).
- Matrix rows = R1–R13 × {required, apex: {offered, verdict}, shakti: {offered, verdict}}.
- NOT STATED rows carry the standing footnote: "Not stated never auto-resolves to complies."
- Static export files under `/public/demo-exports/`: `SpecMatch_Report_Apex.pdf/.xlsx/.json`, `SpecMatch_Report_Shakti.pdf/.xlsx/.json` (generated once during build from this same fixture data; each PDF ends with the sign-off line).

## 5.5 Evidence Drawer highlight coordinates
For each citation above, hardcode `{pdf, page, rect: {x, y, w, h}}` in fixtures.ts (percent-of-page units). These must be measured once against the bundled PDFs during build (open each page, locate the verbatim line, record the box). The two "NOT STATED" Shakti rows have no offer-side highlight — the right pane shows an empty-state: "This offer does not address the requirement."

---

# PART 6 — BUILD ORDER & ACCEPTANCE

Build order: (1) tokens + shell (header/footer/sidebar/breadcrumbs) → (2) fixtures.ts complete → (3) workspace + stepper + playback flow → (4) reports + snapshot charts → (5) Evidence Drawer with highlights → (6) matrix → (7) mini landing/login/settings/help → (8) static exports → (9) full click-through of the Part 1.4 script.

**Acceptance checklist (all must pass):**
- [ ] The entire Part 1.4 script runs start-to-finish with zero network calls after page load (verify in DevTools).
- [ ] Every one of the 26 vendor rows and 13 requirements shows its citation; every citation opens the Evidence Drawer at the right page with a visible highlight.
- [ ] Both outcome banners, all verdict counts, and all chips exactly match Part 5 — no drift, no recomputation.
- [ ] No banned words anywhere (grep the build).
- [ ] Refresh resets cleanly to signed-out state; the demo can be re-run immediately.
- [ ] Works on a 13" laptop at 100% zoom (investor meeting reality); no horizontal scroll.
- [ ] Lighthouse performance ≥ 90 on the deployed Vercel URL.

---
*End of Investor Demo PRD Demo-1.0. For the real product architecture (backend, AI extraction, auth, multi-provider), see PRD v4.0 — none of it applies to this build.*
