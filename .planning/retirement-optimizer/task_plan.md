# Task Plan: Retirement Optimizer — Remaining Work

**As of 2026-09-24**, v11.1917, `main` at `d6158bf`. Suites **526 / 47 / 62 / 15 / 46** (`optimizer_core`, `taxengine`, `taxPaymentPlanner`, `doclinks`, `feedback`), `TestTiers.EXPECTED` and `.githooks/README.md` pinned to match. **Fourteen PRs merged between 2026-09-20 and today (#231-#244) and not one was logged here; this line, the table below and the last entry in `progress.md` are the catch-up.** A code quality review of `main` (PR #231, report at `.planning/CODE_QUALITY_REVIEW.md`) opened ten findings and a seven-branch plan A-G: steps A, B, C, E, F, G shipped as PRs #232-#241 with the dead code, mutation runs, state tables and Projection dates among them, the last two section-1 constants got a provenance in #242, the IRMAA ladder was corrected against CMS in #243, and one sourced Medicare escalation path now serves all five tools (#244, plan at `.planning/MEDICARE_TWO_PHASE_PLAN.md`). What that campaign left open is one row in the table, measured on `main` rather than remembered.
**Planning files pruned 2026-09-02.** Every completed phase keeps a one-line stub below; the bodies are in `.planning/task_completed.md`. Phases nobody is working on are in `task_parked.md`. Findings that are no longer live - fixed defects, superseded claims, the pre-`Pnn` legacy block - are in `findings_archive.md`, and the rules they earned sit at the top of `findings.md` under "Rules earned the hard way".
The ID migration table is still below. The Open Task Index and the second recency trail were deleted as stale: **the NOW table here is the only priority list.** Citations into `findings.md` are by HEADING, never by line number - about half the old line cites were already dead. Keep it that way.

## NOW — O0 and O1 only

Priority buckets are **O0..O3** so they cannot be mistaken for phase IDs, which all start `P`.

| Pri | ID | Task | Next item |
|---|---|---|---|
| **O0** | P103 | **`a`-`e` DONE, 3 MC modes.** GK spend + bracket-fill draw wins 12/18 mode-cells at 95-100% survival; ordered seqs hit **0%** and are out | `P103c` / ship |
| **O0** | P35 | **Fixed Split STAYS ON PROBATION** (user, 2026-09-26): not convinced it is better or clearer, and its FIXED nature is the objection - as balances change the optimal draw should change. The real win is e-ORP style analysis, not another opaque strategy. `P104c` un-gating is PARKED, not scheduled | nothing; leave gated |
| **O1** | P100 | SELECTION not RESULT. **`P100b2` now has the user's own specification** (2026-09-26): an heirs rate the user typed wins; otherwise take the rate from a run of THEIR OWN plan and hold it constant for the sweep, re-derived when the plan changes. A documented pinned default is refused - it varies by state and household | `P100b2`, spec below |
| **O1** | P36 | round 2 measures against the `P103a` ceiling, not rank-among-arms | `P36b` |
| **O1** | P34 | NOT a P103 prerequisite (a-d are node harnesses); still the whole slow-machine story | `P34a` |
| **O1** | P28j | `jg`/`jh`/`ji`/`jk` SHIPPED, and `jo`'s Split/Early/Late menu shipped in `a5d8aa9`. `jf` MEASURED and NOT acted on - the trigger is unchanged, and its removal case was withdrawn | `P28jn` / `P28jo` Automatic |
| **O1** | P115 | **tax-payment attribution** (user, 2026-09-09). `a` SHIPPED v11.17b1: cash interest trued up to what the cash earned; `b` CLOSED v11.17f4. Priority is mine, not the user's | `P115c` |
| **O1** | P132 | **MERGED in PR #230, v11.18bf.** The risk-based spend rule with its presets and a box-by-box checked Custom, GK-style made plan-relative (`P132j`), the cut-side landing overshoot closed (`P132g`), the Limit menu ordered by the MAGI each entry caps. Reports: `research/RBG_RULE_VALIDATION.md`, `research/RBG_RULE_THRESHOLDS.md`. Open: the server question, which is the user's call, and the terminal-reserve success test offered as a phase | user: server? |
| **O1** | P137 | **A selectable "success" condition** (user, 2026-10-04): Monte Carlo, the rails and the Optimizer table each define success differently, and the default is "one year of need left", not "$1". Nerdknob-gated "Success means" control. PLAN ONLY, nothing implemented | `P137a` core |
| **O1** | P136 | **Extra Roth Conversion ignores the taxation entanglement** (user, 2026-09-26): a fixed extra amount crosses NIIT, IRMAA and bracket thresholds thoughtlessly, and probably only makes sense for strategies that are not threshold-driven at all | `P136a` measure it |
| **O1** | review F | **Step D shipped as `P133`, step F's first pass as `P134`, finding #9 CLOSED as `P135`** (v11.1933: ND, NE, SC and GA corrected against their own 2026 forms; AZ and NC checked and correct). Step **F** is what is left of the campaign: ~320 blocks carrying one marked line each, and the Monte Carlo files unswept (`mc_tab.js` 53 marked lines, the rest 37). The ceiling in `.githooks/check-comment-history.js` makes a regression visible meanwhile | step F slices |

**Live carry-overs from finished phases** - the rest of what those phases did is in their stubs below:
- `P85` RE-RUN: converting earlier still wins 353 of 499, but **the RMD claim BROKE** - 124 counterexamples, all bracket strategies at a live IRA Goal. `P72` is still pending.
- `P56` open call: the brokerage footnote prints an absolute cost, not extra-vs-Plan-Q.
- `P91` was on `main` too - never a regression from this branch; `P91d` is the one open item left inside that phase: the Monte Carlo controls are in neither the saved scenario nor the share URL.

**Shipped and closed, do not re-open:** `P126` (PR #224), `P127` + `P128` (PRs #227 and #229), `P129` and `P130` inside #229 (round 4, v11.1859), `P132` (PR #230). The 2026-08 and 2026-09 decision trail and the `P95` / `P87` / `P112` / `P131` closures sit BELOW the boundary marker: they were three of the thirty injected lines and were pushing table rows out of the window.
**Open, not in the table, and mine rather than the user's:** `P116` harness and report pruning, `P112c` the `COMMON` block drifted across 24 files, `P101` worked examples served from `examples/`, `P102` Stages C and D behind `P103d`.
<!-- LINE-30 BOUNDARY. The planning hook injects `head -30` of this file on EVERY tool call
     and `head -50` on every prompt. A line added above here silently drops a table row out
     of that window, with no error. Keep this marker on line 30. -->

User 2026-08-07: P28 and P40 demoted to **O3**, P37 and P48 raised to **O2**. 2026-08-29: P19 demoted to **O2**; P88 and P89 opened and closed. 2026-08-31: P98 opened and closed - an in-page test read the Limit menu before `DOMContentLoaded` built it. **2026-08-31 CLEANUP (user):** P35 to **O1** (cannot be "ideal" until P75/P36 land), leaving P87 the sole O0; 34 stale boxes closed under phases already shipped; **29 never-started phases moved to `.planning/retirement-optimizer/task_parked.md`** (nothing deleted); P28f/g/h confirmed shipped v11.162B; the 40/60 closed for good in **`P30i`**. **P101 opened** (2026-08-31, user): worked examples served from `examples/` and loadable by name, with notes - O2. **P102 opened and Stage B SHIPPED** (2026-09-01, user): goal-first mode, an ALTERNATIVE nerdknob-gated surface that drives the classic controls and never replaces them; `P30i` closed inside it. **P103 opened, O0** (2026-09-01, user: "reorder as you proposed"): the ceiling then the rules - `P75` and parked `P5` merged into it, `P100` to O1 as SELECTION not RESULT, `P102` Stages C/D deferred behind `P103d`. **`P103a` DONE same day**: oracle re-run on `1b7b366`, median gap 4.35% -> 1.58%, dominant lever flipped to the withdrawal split, `P51d` closed at <=0.013%. **P113 opened and SHIPPED** (2026-09-06, user) v11.1769: saved plans carry notes, a statistics snapshot and the `appVersion` that produced them; Load and Import unified, which fixed an unversioned import that Load would then refuse forever. **P114 opened and SHIPPED** (2026-09-07, user) v11.1779: the Optimizer table drops both Δ columns, gains **Extra Conv**, keeps a pinned compare row across an objective change and hoists it, and `?tab=optimizer` runs the sweep. **P115 opened and `a` SHIPPED** (2026-09-09, user: "Open a phase for tax-payment attribution and fix the Split interest gap") v11.17b1: interest on cash is now trued up the following year to what the cash actually earned; `b` (the December credit shared by tax paid, not by net withdrawal, and never into basis) is open. **P116 opened** (2026-09-09, user: "add that as a new Phase and I'll undertake it later"): the harness and report pruning - 28 harnesses and 16 reports whose decisions have shipped are deleted with their references, the 20 harnesses and 8 reports belonging to open phases are re-run on the current engine. **O2 at my choice**, not the user's, and therefore not in the table above; promote it when it starts. Full index next.
**P95 CLOSED 2026-09-07** (user: "let's fix P95") v11.177b, and its own diagnosis was wrong: the share link round trip was never broken - 15 of 15 selectable limits survive one - and the real defect was the ACA age gate's fallback, which answered a $84k cap with the $24.8k row at the top of a list sorted by dollars, silently. It now falls to the menu default and the load paths say so.
**P87 CLOSED 2026-09-08** (user: "Do P87") v11.1790. `P87b` needed no work - the federal deduction add-back shipped under `P92a` and its box was never ticked. `P87d` and `P87c4` were the same defect twice: an income aggregate compared against a ceiling written in a different definition of income, always under-reporting. The ACA cap was SIZED on ACA MAGI and MEASURED against `tax.MAGI` (342 of 2,880 plan-years flip clean to breached; 12 of 360 plans ranked feasible while breaching), and the 15% Social Security error survived in the harvest branch (binds in 339 of 648 cyclic cells). `P87e` is five tests, `P87f` names the income each Limit entry measures. **`getLTCGBracketRoom` CLOSED 2026-09-09** v11.17a7: its floor now reads ordinary taxable income, and fixing it exposed a second defect - the strategy's own MAGI ceiling was enforced on only one of the two harvest paths. **P112a SHIPPED 2026-09-08** (user: "supply a number of reference plans that research harnesses should consider") v11.1791. `plans/` holds 19 named households EXTRACTED from what the harnesses already build, not invented: the `COMMON` block crossed with its five-mix ladder (13 harnesses share it), nine harness bases, and the five `P106` households off the captured fixture. Each carries a **plan card** - `summary` (the only line a user sees), `exercises`, **`cannotShow`**, a MEASURED `viability`, and `origin`. Two guards in `optimizer_core.tests.js`. The user's Notes placeholder no longer asks "what can it not show", which was a fixture question in a user's box. **Nothing loads them into the page yet**, though every file now CAN be: they each declared `PLAN` at global scope, so only one could ever load into a page. Inputs are `applyScenario`-shaped, 49 of 54 keys. **Selective refit DONE same day:** ten harnesses now read a named plan instead of a literal (`ssbasis`, `ssbasis_arms`, `underfill`, `harvestceil`, `acamagi`, `betr`, `brokerage`, `growthcredit_check`, `irmaa_margin`, `ordered_fill`), each proved byte-identical by diffing its own stdout before and after. The thirteen sharing `COMMON` are NOT converted - they cross it with a ladder rather than use it whole, which is `P112c`. **Harness-debt sweep DONE 2026-09-08** (user: "do all 7") v11.1792. `COMMON` is in **24** files, not thirteen, and has DRIFTED into at least four distinct households under one name - that is what `P112c` must fix, and it is why no refit was attempted. Two defects found: the `ssbasis` ACA arms were dead rows for the harness's whole life (wrong multiple AND a claim age after the cap lapses), which overturns `10.1`'s regime split without changing its conclusion; and an ABSENT `iraBaseGoal` produced NaN net worth for a whole run on bracket/fixed, now `?? 0` with a test. `getLTCGBracketRoom` SHIPPED 2026-09-09 (see the P87 line above). `P87a`'s figures re-baselined in all five places that quote them. **P131 opened and BUILT 2026-09-17** (user: a feedback mechanism in the Optimizer) v11.1867: Send feedback through a Cloudflare Worker; it goes live only after the owner's one-time setup, see the phase.

## The code quality campaign and the Medicare model  *(PRs #231-#244, 2026-09-21 to 2026-09-24. Written 2026-09-24, after the fact)*

Fourteen PRs merged without a line in this file. The report they all answer to is
`.planning/CODE_QUALITY_REVIEW.md` (PR #231): ten findings, sections 1-5 of evidence, an A-G plan in
section 6, and an Appendix A of every comment block of 8+ lines. **It is annotated in place** - each
row that shipped says so, and three of the findings turned out to be wrong as written, which the
rows also say. Read the report, not this section, before touching any of it.

| PR | step | what shipped |
|---|---|---|
| #231 | the review | The report and `.planning/code-quality-review/`: lexer, literal / comment / clone / magic-string / spelling scanners, a mutation driver that runs on sandbox copies, a node runner for the in-page suite, per-test timing. Documentation only |
| #232 | A | ACA Cliff limits on the 2025 FPL figures, and the extra `(1 + cpi)` removed at all three sites - the review's own fix would have put every cap 2.8% high. One `escapeHtml`. Saved Scenarios survive a double quotation mark in a name. The comment rule into `CLAUDE.md` |
| #233 | B | `.githooks/page-suite.js` runs the page's own suite in headless Chrome or Edge on every commit, no dependencies, serving the repo from 127.0.0.1 and refusing every request but the Chart.js copy it caches. New loader mode `?runtests=page`. Engine tests moved out of `optimizer_tests.js` |
| #234 | C | Tax law into `TAXData`: `RMD_START_AGE` + `rmdStartAge()`, `rmdDivisor()`, `SOCIALSECURITY` claiming rules, `QCD.ELIGIBILITY_AGE`, `CA.HSA_DEDUCTIBLE` read generically, the safe-harbor threshold pinned equal by a test. `Retirement_Projection.html` and `IncomeTaxPlanner.html` read `taxengine.js` instead of their own copies |
| #235 | E | One home each: `taxArgs()`, `repriceYear()`, `ratesAtLimit()`, `drawIRAToCeiling()`, `sharepanel.js` for seven pages, one quarterly-estimate builder, `_s()` state rows, the chart option factories, `standalone/tool.css`. Net -455 lines |
| #236 | F | Every verified defect in section 3.2: line-number cites 3 to 0, retired harness names 7 to 0, stale identifiers 3 to 0. Three comments were structurally broken - one sentence finished 1,600 lines from where it began |
| #237 | - | Finding #8: seven functions with exactly one occurrence each in the tree, `showToast` and the whole dead toast feature, `TAXData` keys nothing reads (`FLAT_RATE` across twelve states was a second source of truth for a rate the brackets govern), `ocWeightedMonths`, a branch pair whose arms equal the `else`. Two of the report's claims did not survive checking |
| #238 | - | Finding #6: the ten targets the review had skipped, 4,079 mutants. The fourteen configs all named deleted worktrees, so `mutate.js` now resolves repo, sandbox and output itself. Scores 78% down to 45%; most of the #6 verdicts moved |
| #239 | - | Finding #9, mostly wrong as written: the four states it cites are cited for NOTE text, and nothing in the tree reads a state year stamp. What checking it found instead: Minnesota silently reverted by `cc27609`, four 2026 rate cuts missed (IN, KY, MS, MT), Wisconsin never got 2025 Act 15, Virginia carried a bracket that does not exist. Seven jurisdictions corrected |
| #240 | - | Finding #7: `Retirement_Projection.html` read `CURRENT_YEAR = 2026; CURRENT_MONTH = 5`, so every birth month after May read a year too young, and the error grew monthly. Both from the clock now, read once at load. The dead `'no'` state branches out |
| #241 | G | Finding #10: 194 replacements across 29 files from the scanner's site list, whole-word, one line at a time. The `code` zone skipped, so no identifier moved. The seventeen chart-axis `tick`s and the other words a scanner must not decide are listed with the reason each stays |
| #242 | - | The last two rows of section 1: `ANNUAL_INCREASE: 0.056` closed by saying it is a modeling assumption with no published source and naming the two figures it can be checked against (9.68% actual 2025-26 Part B, 8.8% Trustees five-year), and `CONTRIB_WARN_ABOVE` stamped `YEAR: 2026` as a display threshold, not an IRS figure |
| #243 | - | The IRMAA ladder disagreed with CMS three ways at once: every boundary a dollar low, Tier 3 starting at 348,000 / 174,000 instead of 342,001 / 171,001, and each row's amount being the TOTAL premium of the band BELOW it. The third one cost money. See `reference_bracket_table_shape` on why the `Infinity` row is Tier 5 and `-none-` is tier zero |
| #244 | - | Five tools projected Medicare and IRMAA forward five different ways, none sourced. They share `medicare_costs.js` now. `research/MEDICARE_ESCALATION.md` measures four models against the 2003-2026 Part B record: a fixed rate fits best in all three windows, but the fitted value runs 6.60% / 5.36% / 4.45% depending only on the window, so there is no "the" rate. Plan and decisions in `.planning/MEDICARE_TWO_PHASE_PLAN.md`. **Any plan reaching an IRMAA tier moves, in both directions** |

**What it left open**, measured on `main` at `d6158bf` rather than remembered:

- **Step D, one home per knob, never ran.** No `GK_DEFAULTS`, `FUNDED_TOLERANCE`, `BE_NEVER`, `EPS_*`,
  `MC_PARAMS`, `STRESS_DEFAULTS`, `PERCENTILES`, `SURVIVAL_BANDS`, `TIMING`, `DAY_MS`, `ASSET_VERSION`,
  and no `STRATEGY` / `SPEND_RULE` / `MC_MODE` / `JOB_KIND` / `ROTH_GAP_FILL` enums. The enum half is the
  one with teeth: a mode typo still falls into the baseline branch silently instead of throwing. Section
  1.3-1.6 of the report has the sites; the acceptance is the byte-identity check over the 20 `plans/`
  households.
- **Step F is part-done.** `optimizer_core.js` carries about 3,100 comment lines and `optimizer_ui.js`
  about 2,700, against the report's ~1,500 target for each. #236 fixed the defects; the block-by-block
  trim through Appendix A is the slow half, and section 3.4 lists what must survive it.
- **Finding #9 still owes** AZ, GA, NC, ND, NE and SC standard deductions, and ND / NE / SC bracket
  structure. The #239 commit carries the evidence gathered on each.
- **`MEDICARE_TWO_PHASE_PLAN.md` section 9 is undecided:** does `Retirement_Projection.html` need an
  override of its own? It has no nerdknob mechanism and the plan assumed no. Section 8 also leaves
  hold-harmless unmodeled and asks for it as a README limitation.

The plan bank is **19 households**, and #244 added none: correcting the IRMAA ladder made
`soft-cap-underfunded` fund every year on its own, so its card now points at
`ira-heavy-couple-overreaching` for a genuine shortfall - a household the bank has held since it was
built in `3c30911`. Measured with `plans.list()` on 2026-09-25, after the 2026-09-24 entry in
`progress.md` said 20 and said the household had been restored. Both halves of that were wrong.

## P142: fix the state taxes that can be fixed without asking the user anything new  *(2026-12-10, user-raised. BUILT 2026-12-11 as v11.2058 / planner v2.18, commit 64392bf)*

**Built 2026-12-11.** All of `P142a`-`P142j`, as data in the state rows of `taxengine.js` read by four
new general rules (`CAPITAL_GAINS`, `FEDERAL_TAX_DEDUCTION`, `SS_SUBTRACTION`, `STD_ADJUST`) plus two
phase-out shapes (`range`, `tiers`); county averages are ordinary `SURTAXES` rows from $0
(Maryland 3.12%, Indiana 1.71%). Still on secondary or prior-year sources, each marked so in its row:
Maine's 2026 phase-out starting incomes, Alabama's and North Dakota's worksheets (2025 forms).
Minnesota's alternate Social Security subtraction is not modeled.

**What this is.** The Retirement Optimizer and the Income Tax Planner share one state tax table. In
eleven states a rule is missing or ignored, so the state tax shown is too high or too low. This phase
adds those rules. Everything is worked out from what the user already enters (state, ages, income
by type). **No step adds an input box.**

**User decisions, 2026-12-10:**

- No additional inputs, by preference.
- Maryland county tax: build in one average rate, weighted so that a high-income, high-population
  county counts for more than a low-income, low-population one.
- Ohio school district taxes and the many city taxes: reaching too far. Out of this phase; the city
  question is asked separately in `P143`.
- **All fixes are data driven. No code that is specific to a state, county or city.**

### The rule every step follows

Every rate, limit, income line and on/off switch goes in the state's own row in `TAXData` (the tax
tables in `taxengine.js`). The code that applies them reads those fields and never asks which state it
is. That is already true today, and TEST CASE 29d in `taxengine.tests.js` fails if a listed function
compares against a state abbreviation. Every new function joins that list.

| Steps | What it takes |
|---|---|
| `b`, `c` county averages | Data only: one surtax row per state, a rule type the engine already has |
| `h` age 65+, `i` phase-outs | Data only: allowance rows. If a state's phase-out has a shape the tables cannot express, the shape is added as a general option any state can use |
| `j` Nebraska | Text only |
| `a`, `f` capital gains | **One new general rule type**, "how this state taxes capital gains": a share left out (SC, WI, ND), its own rates (MT), or an extra rate above an income line (MD). Replaces the `CAPITAL_GAINS` field nothing reads |
| `d`, `e` federal tax paid | **One new general rule type**, "federal tax paid is deductible": whether investment income tax counts, the cap, the phase-out |
| `g` Social Security | **One new general rule type**, "Social Security subtraction": the income line and how fast it fades |

Three new rule types in all. A state added later uses them by adding data.

### The work, in plain words

| Step | State | What is wrong today | What we would change | State tax goes | New input? |
|---|---|---|---|---|---|
| `a` | Maryland | The 2% extra tax on capital gains for incomes over $350,000 is in the table but never charged (a bug) | Charge it | up | No |
| `b` | Maryland | County income tax, which every resident pays, is missing | Add one weighted average county rate, about 3% | up | No |
| `c` | Indiana | Same: county income tax is missing | Same method as Maryland | up | No |
| `d` | Alabama | Federal income tax paid is deductible; the tool ignores that | Subtract the federal tax the tool already calculates | down | No |
| `e` | Oregon | Same, but capped, and gone at higher incomes | Same code as Alabama, plus the cap | down | No |
| `f` | South Carolina, Wisconsin, North Dakota, Montana | Long-term capital gains get a tax break; the tool taxes them in full | Leave out 44% / 30% / 40% of the gain; Montana charges lower rates on it | down | No |
| `g` | Minnesota | Social Security is always taxed; moderate incomes actually pay no state tax on it | Do not tax it below the income limit | down | No |
| `h` | Arizona, Minnesota | The extra break for age 65 and over is missing | Add it (ages are already entered) | down | No |
| `i` | Maine, Wisconsin, South Carolina, Minnesota | The standard deduction should shrink at high incomes and does not | Shrink it | up | No |
| `j` | Nebraska | The on-screen note describes an IRA exclusion that does not appear to exist | Correct the note | no change | No |

Suggested order is the table's: Maryland first, since it holds the bug and the largest dollar error.

### What it is worth, roughly

Change in yearly state tax for a joint couple, both 68, tax year 2026. From a throwaway script that
approximates each rule, not from an implementation. Modest = $45k Social Security + $40k IRA + $11k
investment income; comfortable = $60k + $100k + $33k; large = $70k + $200k + $80k.

| Step | Modest | Comfortable | Large |
|---|---|---|---|
| `b` Maryland county (at 3.02%) | +$1,100 | +$3,700 | +$8,200 |
| `c` Indiana county (1.75% assumed) | +$800 | +$2,300 | +$4,800 |
| `d` Alabama | -$135 | -$920 | -$2,700 |
| `e` Oregon | -$240 | -$770 | $0 |
| `f` South Carolina | $0 | -$460 | -$1,400 |
| `f` Wisconsin | $0 | -$260 | -$950 |
| `f` Montana | -$85 | -$310 | -$930 |
| `f` North Dakota | $0 | -$160 | -$470 |
| `g` Minnesota Social Security | -$2,200 | $0 | $0 |
| `h` Arizona 65+ | -$105 | -$105 | -$105 |

`a` is about $2,000 per $100,000 of gain, only above $350,000 of income. `h` for Minnesota and all of
`i` are not measured.

### Items

- [x] `P142a` **Maryland capital gains surtax.** `TAXData.MD.CAPITAL_GAINS` is read by nothing:
  `calculateTaxes` gives the same Maryland tax for $100k of gain as for $100k of IRA draw at $400k of
  income. Confirm from the statute whether the 2% applies to the whole gain once income passes
  $350,000, and which gains are exempt. Test: the two cases above differ by the surtax.
- [x] `P142b` **Maryland county average.** Rate = sum over counties of (2026 county rate x county net
  taxable income) / total net taxable income. Weighting by taxable income is population and income
  together. Sanity figure: for tax year 2023 residents paid $7.19B of local tax on $238.2B of net
  taxable income, 3.02% (read from a search summary of the Comptroller's `summary23.pdf`; confirm in
  the PDF). County net taxable income is also tabulated by the Department of Legislative Services.
  Anne Arundel and Frederick have graduated county rates, so use each one's effective rate.
  Build: one `SURTAXES` row starting at $0, data only. Two things to check: `calculateProgressive`
  adds a surtax to `total` and `marginal` but not to `nominalRate`, so find every reader of the state
  nominal rate; and the comment there says every surtax line is above $1M, which stops being true.
  The `NOTE` must say an average is used: too high for a low-rate county (Worcester, 2.25%), too low
  for a 3.30% county.
- [x] `P142c` **Indiana county average**, same method and same build. No published weighted figure was
  found, so compute it from the Department of Revenue county rate chart and county income. County
  rates run about 0.5% to 3%, so the average is further off for any one resident than Maryland's.
- [x] `P142d` **Alabama federal tax deduction.** The 2025 Form 40 booklet's worksheet: federal tax
  (Form 1040 line 22) plus net investment income tax, less refundable credits. No cap. The engine
  computes state tax before federal tax (for SALT itemizing), so this needs a second state pass after
  the federal figure, and care when the household itemizes. A data rule on the state row, no state
  name in the code.
- [x] `P142e` **Oregon.** Same rule with a cap and a phase-out: cap $8,750 for 2026 (a tax software
  vendor's figure, confirm with Oregon DOR), phased out between $250k and $290k joint, $125k and
  $145k single. Confirm whether net investment income tax counts.
- [x] `P142f` **Capital gain breaks.** South Carolina 44% deduction, Wisconsin 30% exclusion, North
  Dakota 40% exclusion, Montana 3.0% / 4.1% rates. Percentages come from aggregator sites and the
  tool's own notes; confirm each. Qualified dividends should not get the break (confirm). The
  `stateOrdinaryTax` / `stateCapGainsTax` split must follow. Covers `P118b` and `P118e` for these four.
- [x] `P142g` **Minnesota Social Security subtraction.** Tax year 2025: full below $108,320 joint /
  $84,490 single of income, losing 10% for each $4,000 above. Get the 2026 figures.
- [x] `P142h` **Age 65+ breaks**, Arizona exemption (sources give $2,100 and $2,300, settle it) and
  Minnesota's extra standard deduction. `ALLOWANCES` data only.
- [x] `P142i` **High-income deduction phase-outs** for Maine, Wisconsin, South Carolina, Minnesota.
  Alabama's sliding deduction already uses the mechanism; only the figures are needed.
- [x] `P142j` **Nebraska note.** Secondary sources show no IRA/401(k) exclusion, only military pay and
  Social Security. Confirm against the Form 1040N instructions, then remove the claim.

**Done means, for each step:** the rule checked against the state's own form before coding and
recorded in the row's source; a test with a hand-computed figure; the state `NOTE` and the README
Limitations list updated; test counts reconciled (`TestTiers.EXPECTED`, `.githooks/README.md`). One
changelog entry for the whole run, saying that saved plans in the affected states will show different
numbers.

### Not doing

**Would need a new input, so left out:**

| What | Input it would need |
|---|---|
| A user's own county or city rate | a local tax rate box |
| Government and military pension breaks (MA, NY, NC, AZ) | "is this a government pension?" |
| Wisconsin's 60% break on farm assets | "is this a farm asset?" |
| California renter's credit | "do you rent?" |

**Reaching too far (user, 2026-12-10):** Ohio school districts, New York City and Yonkers, Michigan
cities, Portland, Iowa school surtaxes, Philadelphia. Whether one checkbox could cover the city ones
is `P143`.

**Little to gain:** Connecticut's Social Security income limit ($0 change in all three households),
Georgia's exclusion on investment income ($150 at most in them), Connecticut and New York high-income
recapture, Washington's capital gains tax (very large gains only, stays at `P118c`), Pennsylvania tax
forgiveness, Mississippi's two-earner band.

**Separate job:** the 13 states not modeled at all, `P121`.

## P143: would one checkbox, "I live in a city with local income tax", estimate city taxes well enough?  *(2026-12-10, user-raised. PRIORITY UNASSIGNED. A QUESTION TO ANSWER, THEN DECIDE. NOT STARTED)*

Separate from `P142` because it adds an input.

**The idea.** One checkbox, shown only when the chosen state's row has a local tax entry. The
checkbox's wording, the rates and which income they reach all come from that row, so the code names no
city. Unchecked by default, so no existing plan changes.

**Early read.** From the figures the tool's own state notes already carry. Nothing here is checked
against a city's own source or measured.

| State | What the box would say | What the local tax reaches | How good one box would be |
|---|---|---|---|
| New York | "I live in New York City" | all taxable income, about 3.08% to 3.88% | **Good.** One city with its own brackets, so it can be close to exact. Yonkers works differently and would stay out |
| Oregon | "I live in the Portland area" | income over $125k single / $200k joint: 1%, plus 1.5% to 3% | **Good** in Multnomah County. The rest of the metro pays only the 1%, so it would be too high there |
| Pennsylvania | "I live in Philadelphia" | dividends and some interest, about 3.75% | **Good** on rate. Slightly high, since the tool cannot tell exempt bank interest from other interest |
| Michigan | "I live in a city with income tax" | interest, dividends and gains only | **Rough.** Detroit is 2.4%, most others about 1%. Little money either way |
| Ohio | does not fit | a school district tax, not a city one, 0.25% to 2% | **Poor.** City taxes there do not reach retirement or investment income |
| Iowa | does not fit | a school district surtax, up to about 20% of the state tax | **Poor.** Not a city tax, and most districts have it |

So the likely answer: yes where the box can name one place (New York City, Portland, Philadelphia),
rough for Michigan, no for Ohio and Iowa. The money is mostly New York City: about $2,900 a year for
the comfortable couple in `P142`'s table and $8,500 for the large one (3.8% assumed).

### Items

- [ ] `P143a` Confirm each rate, income line and taxed income against the city's own source.
- [ ] `P143b` Measure how far off one box is in each state: the box's estimate against the true tax in
  the places it would cover, for `P142`'s three households.
- [ ] `P143c` User decides: build it, for which states, or drop it.
- [ ] `P143d` If built: a local tax entry in the state row (wording, rates, which income, source), read
  generically; the checkbox in both tools; saved with a plan and in share links.

## P141: store the solved rails with a saved plan, so a load does not solve again  *(2026-11-26, user-raised. PRIORITY UNASSIGNED. PROPOSAL, NOT STARTED; follows PR #267)*

**Where this came from.** A saved plan using the risk-based spend rule (`spendRule: 'rbg'`) loaded with
a false "12 figure(s) differ on the same release ... may not have been restored exactly". The rule
reads a rails table that `runRails` solves in the background for each plan, and the load report ran
before it existed, so the plan ran without its rule. PR #267 (branch
`worktrees/christenson-optimizer-results-a56c2c`) makes Load and Save WAIT for that solve
(`rbgAwaitingRails`, `settleLoadCompare`, `settleSaveStats`). The user then asked whether the solved
rails could be stored with the plan so there is nothing to wait for. This phase is that build; #267's
waiting stays as the fallback whenever a stored solve cannot be used.

**Why it is worth it.** The wait is the whole solve. Measured 2026-11-26 on the dev box: 18 s for the
default plan with the rule on (25 years), 10-15 s for the reported plan. `P132f` already projected the
default job at 50-85 s on the audience's laptops, so a load of a risk-based plan currently shows the
plan without its rule for about a minute before the real figures appear.

**This reverses a `P132` decision**, which says the table is "derived from the plan and solved again on
load, never saved". The comments stating it sit in `applyScenario`, `getInputs` (the `rbgPreset` block)
and `saveScenario`, and must be rewritten by this phase. Confirm the reversal with the user before
building; asking for this write-up is not that confirmation.

**Sizes, measured 2026-11-26** (default plan, rule on, 25 years, `JSON.stringify` length):

| what | bytes | what it serves |
|---|---|---|
| `RailsState.result`, the full solve | 24,957 | every preset, the rails panel, the charts, After-Tax Spend |
| `lastSimInputs.rbgRails`, the rule's table for one preset | 7,105 | only the rule |
| `getInputs()`, the plan itself | 8,707 | - |
| `RailsState.fingerprint` | 1,876 | the identity check |

**Store the full solve, not the table.** The table alone would let the rule run at once but leave the
panel, the preset menu and After-Tax Spend solving anyway, and a preset change would need a solve the
stored table cannot answer. At about 30 KB a plan, localStorage's ~5 MB holds roughly 150 such plans.

**How it fits the code that exists.** `rbgRuleTable` already refuses a solve whose
`RailsState.fingerprint` is not `railsFingerprint()` of the plan on screen. So a load can SEED
`RailsState` from the file and let that existing check decide: a match runs the rule on the first run
and `railsScheduleAutoRun` starts nothing; a mismatch is ignored and the page solves exactly as #267
does today. No second validity rule is needed for the plan itself.

**The three things that make a stored solve unusable**, each falling back to a fresh solve:
1. **The Monte Carlo tab's settings.** `railsModelCfg` puts method, mu, sigma, seed, bear fraction and
   the inflation model into the fingerprint, and none of them is saved with a plan (that is `P91d`'s
   open item). A loader whose tab differs re-solves.
2. **A different release.** A solve stored under an older engine would hide an engine change from the
   very report that exists to show one. Discard when the entry's `appVersion` is not
   `appVersionString()`, or the result's own `version` is not the rails engine's current one.
3. **A malformed or hand-edited file.** Validate the shape (`years` array of the right length, the
   preset keys) and ignore anything else; never throw on load. A doctored table only steers that
   user's own view, but a bad one must not break the page.

Share links cannot carry 25 KB and are out of scope: opening one still solves.

- [ ] **P141a** - **Save attaches the solve when it is current.** `saveScenario` writes
      `rails: { result, fingerprint, startFingerprint, appVersion }` only when `RailsState.result` exists,
      `RailsState.fingerprint === railsFingerprint()` and no replay is active. A save made mid-solve
      (#267's `settleSaveStats` path) attaches it when it settles. On a quota error, save the plan
      WITHOUT the rails rather than fail the save, and say so.
- [ ] **P141b** - **Load and Import seed it.** `commitScenario` (both Load and `commitImport` pass
      through it) seeds `RailsState.result`, `fingerprint` and `startFingerprint` from a valid, same-release
      entry BEFORE `applyScenario` runs the plan, keeping the solve on screen as `previous`. Everything
      else is the existing fingerprint check. `normalizeScenarioEntry` carries the new key through.
- [ ] **P141c** - **What the load report says.** A stored solve used: nothing extra, the comparison is
      immediate. A stored solve discarded: one short line naming the reason (another release, different
      Monte Carlo settings), so a reader knows why the wait came back.
- [ ] **P141d** - **Tests.** In-page: a save with current rails carries them and one with stale rails does
      not; a load of a same-release entry has `lastSimInputs.rbgRails` on its FIRST run and starts no
      rails job; another release, a changed Monte Carlo seed and a malformed `rails` each fall back to
      the wait. Node, if `normalizeScenarioEntry`'s handling moves to `optimizer_core.js`: the shape check.
- [ ] **P141e** - **Docs and housekeeping.** Rewrite the "never saved" comments named above.
      `ExperimentalFeatures.md` gets a line under the risk-based rule (the rule is nerdknob-gated, so no
      changelog entry and no README text); file tokens only, no release stamp, per the page's own rule.
- [ ] **Verify** with the plan that started this (`Christenson_20261007`, the user's file): save, reload,
      and the report reads "reproduces the numbers it was saved with" with no wait and
      `RailsState.running` false throughout; then change the Monte Carlo seed and reload, and the wait
      returns.

**Open questions for the user, to ask before `P141a`:**
1. The reversal of `P132`'s "never saved" decision - confirm.
2. Attach the solve only to plans with the risk-based rule on (what reproducing their figures needs), or
   to any plan with a current solve (which also spares a GK-style or no-rule plan the panel's solve when
   Auto-run is on)? The first keeps storage small and is the default proposed here.
3. Save and restore the Monte Carlo tab's settings with the plan as well, closing `P91d` and making a
   stored solve usable on any machine, or accept a re-solve when they differ?

## P140: tax tables keyed by year - the published 2027 federal figures, and the prior year  *(2026-11-26, user-raised. PRIORITY UNASSIGNED. `P140a` and `P140b` MERGED (PRs #264, #265; Pages built `15d72dc` 2026-11-26, so the 2027-01-01 deadline is met); `c` NEXT by the user's order; `c`-`g` PROPOSAL)*

**The user's request:** "2027 Federal tax figures are (I believe) now available - propose a plan for
handling real rather than inflated figures for next year - perhaps a parallel table indexed by the
year. A logical extension might be to allow calculation of the prior year taxes, too."

**They are published.** IRS Rev. Proc. 2026-35, released 2026-11-05
([KPMG summary](https://kpmg.com/us/en/taxnewsflash/news/2026/11/rev-proc-2026-35-inflation-adjustments-2027.html)).
Secondary sources agree on: standard deduction $33,200 joint / $16,600 single; the 65+ add-on $1,700
per person joint, $2,100 single; thresholds up about 3.2%; 37% from $793,650 joint / $661,375 single.
**Read the Rev. Proc. itself before typing any figure**; the search results already warn that some
summaries are careless. What every tool prices for 2027 today, at the 2.5% default inflation:

| figure | published 2027 | 2026 x 1.025, what the tools use | tools are |
|---|---|---|---|
| standard deduction, joint | 33,200 | 33,005 | 195 low |
| standard deduction, single | 16,600 | 16,503 | 97 low |
| 65+ add-on, joint, per person | 1,700 | 1,691 | 9 low |
| 37% floor, joint | 793,650 | 787,918 | 5,732 low |
| 37% floor, single | 661,375 | 656,615 | 4,760 low |

Small per figure, one-signed: indexing ran about 3.2% against an assumed 2.5%, so every threshold is
low and every household is priced slightly high.

**How the year works today** (read and measured 2026-11-26):

1. Every table carries ONE `YEAR` (2026), and `calculateTaxes` scales federal, capital-gains, state and
   IRMAA-threshold figures by ONE factor, `inflation`. There is nowhere to put a second year.
2. **The Income Tax Planner is anchored correctly**: year `y` is priced at `(1 + i)^(y - 2026)`
   (`indexFactors` in `taxcalc_core.js`), counted from the tables' year. Its year runs 2026-2035 and
   cannot go back, and it opens on 2026 whatever the date.
3. **The Optimizer is anchored at the wall clock, not at the tables' year.** `simulate` sets
   `cpiRate = (1 + cpi)^(startYear - todayYear)` with `todayYear = new Date().getFullYear()`. That is
   1.0 in 2026 because 2026 is also the tables' year - right by coincidence. **From 2027-01-01 it is a
   year short for every plan, in every year of the plan.** Measured with `todayYear` pinned, one joint
   65+ CA household starting 2027 at 3% CPI: the federal deduction is $35,500 (2026's figure, not
   indexed) against $36,565 with the year indexed, and year-0 tax rises $1,748 (federal $1,356, state
   $393) for no change in the plan. The real 2027 deduction for that couple is $36,600. Medicare
   dollars already had exactly this fixed: `medicareRate` is anchored at `TAXData.IRMAA.YEAR`, and the
   comment in `simulate` says why. Rolling `FEDERAL` to 2027 in January hides the federal half only;
   all 51 state tables stay 2026 and go unindexed in 2027. `QCD.AMOUNT` carries the same dependency,
   stated in its own comment as a refresh chore.
4. `cpiRate` does two jobs: it carries today's-dollar inputs forward (`iraBaseGoal`, spending), which
   SHOULD count from today, and it indexes tax tables, which must count from each table's own year.
   Splitting the two jobs is the core of the fix.
5. `checkStateSources()` fails a state figure older than `TAXData.FEDERAL.YEAR` unless it is marked
   `pending`. Moving `FEDERAL.YEAR` to 2027 now would fail about 40 states whose 2027 figures are not
   out.

**Proposed design: every table is priced from its own year.**

- **One tax index**, answering "CPI from year A to year B". The Income Tax Planner's is
  `(1 + i)^(B - A)`. The Optimizer's records its cumulative factor for each calendar year it simulates
  (a Monte Carlo path included, since CPI differs by path) and extrapolates at the assumed CPI for years
  before the plan starts. Every lookup scales a table by `index(table.YEAR, taxYear)`, so a 2027
  federal table and the 2026 state tables are each right in the same plan year.
- **`TAXData.FEDERAL_BY_YEAR`**, the parallel table the user suggested, keyed by year and holding only
  what a Rev. Proc. indexes: `std`, `stdbump`, the ordinary brackets and the capital-gains brackets,
  each entry with its `YEAR` and a `source` (Rev. Proc. number and date). Figures that never index
  (NIIT thresholds, the $3,000 loss limit, the safe-harbor AGI, the Social Security thresholds) stay
  once, in `FEDERAL`. Every entry ends at the `{ l: Infinity }` row. The `nr` column IS read
  (`nominalRateAtLimit`, the average rate at a band's top); it stays typed, and a test re-derives it.
- **`federalFor(taxYear)`**: a published year gets its own table at factor 1; a later year gets the
  newest published table indexed from ITS year; a year before the earliest table is REFUSED, never
  deflated - a prior-year return priced on deflated current law is wrong wherever the law changed.
- **`TAXData.FEDERAL` stays the anchor**: the year the tool calls "this year", which every state must
  be current for, so `checkStateSources()` keeps its meaning. The 2027 entry is data AHEAD of the
  anchor until January; when the anchor rolls, the state re-check fires as designed.
- **Engine signature.** `calculateTaxes` and the helpers that read a federal table with a factor
  (`getRateBracket`, `findUpperLimitByAmount`, `findLimitByRate`, `computeBracketCeiling`,
  `getLTCGBracketRoom`, `getLTCGBracketTopRate`, `ratesAtLimit`, `nominalRateAtLimit`, `calcIRMAA`,
  `getIRMAATier`, `getQCDLimit`) take `taxYear` and the index instead of a bare factor. About 27
  `calculateTaxes` call sites across `optimizer_core.js`, `taxcalc_core.js`, `Retirement_Projection.html`,
  `standalone/irmaa_and_rmds.html`, the planner page and the suites. Considered and deferred: pricing a
  year's tables ONCE into an object and passing that. Cleaner, and faster on the old laptops the
  audience runs, since the ceiling search calls the engine many times a year, but a much larger diff.
  Thread `(taxYear, index)` first; pre-pricing is a performance follow-up if `P34` measures it worth it.

**The gate: plumbing first, data second.** With `FEDERAL_BY_YEAR` holding only the 2026 entry and
`todayYear` pinned to 2026, the refactor must be byte-identical over the 19 `plans/` households and all
five suites (PR #234's byte-identity harness is the template). Only then does the 2027 entry go in, as
its own commit, with the difference it makes measured. A refactor that moves numbers and a data change
that moves numbers never share a diff.

- [x] **P140a the wall-clock anchor, Optimizer and Projection.** BUILT 2026-11-26, committed `b053c35`,
  MERGED in PR #264 before 2027-01-01. `simulate` now carries `sim.taxIndex`, the statutory clock anchored at
  `TAXData.FEDERAL.YEAR` and stepped by the same `cpi_t` as `cpiRate`; the 16 tax-table call sites
  (brackets, deductions, LTCG, IRMAA thresholds, FPL, QCD, `taxArgs`) read it, and `cpiRate` keeps the
  amounts typed in today's dollars (Social Security, pension, IRA goal, flat advisor fee). New log key
  `-taxIndex`; the four UI readers that convert table figures (threshold series, ACA note, MAGI marker,
  Limit-menu deduction) read it. `Retirement_Projection.html` had the same defect (`inflMult` counted
  from the plan's first year): a `taxMult` from the tables' year now feeds `calculateTaxes`, `calcIRMAA`
  and the chart's threshold lines. Evidence: 95 of 95 plan-bank runs byte-identical to `HEAD` (19
  households x as-is, `todayYear` 2026, start 2029, a bumpy inflation path, the same with fixed
  indexing); under a 2027 clock all 19 move, the old engine overcharging lifetime tax 0.4%-4.7%
  ($8.8k-$90k) and bracket fillers under-filling year 0 by up to $2,453; no success flips. Suites
  545 / 80 / 62 / 15 / 50, page suite 540. No changelog entry and no title bump: nothing a user could see,
  and it reached `main` before 1 January, so no user ever saw 2027 priced on 2026 tables.
- [x] **P140b the index and the resolver. DONE, `b1`-`b4` in PR #264, `b5`-`b6` in PR #265.** `FEDERAL_BY_YEAR` with the 2026
  entry only, `federalFor`, the index, every caller converted. Gate: byte-identical, above. Research it
  builds on: `findings.md`, "Tax tables and the year". Steps, each with what done looks like:
  - [x] **b1 data shape.** BUILT 2026-11-26, committed `2b32fb2`. `FEDERAL_BY_YEAR` in `taxengine.js` (a
    const above `TAXData`, like `IRMAA_SGL_BRACKETS`, exposed as `TAXData.FEDERAL_BY_YEAR`) holds the
    2026 entry: `YEAR`, a `source` (Rev. Proc. 2025-32), `MFJ` / `SGL` with `std`, `age`, `stdbump`
    and the brackets, and `CAPITAL_GAINS.MFJ` / `.SGL`. `FEDERAL.MFJ`, `.SGL` and
    `.CAPITAL_GAINS.MFJ` / `.SGL` reference it - one copy of every figure, key order unchanged.
    `nr` was NOT dead, as first written here: `nominalRateAtLimit` reads it. Deriving it would move
    the 4th decimal and break identity, so it stays typed and TEST CASE 31 re-derives every value to
    0.00005. TEST CASE 31 (sourced, rising, `Infinity`-terminated, `nr` adds up) and 31b (the aliases
    are the anchor entry's objects) both fail on a mistyped `nr` and on a copied table. 95 of 95
    plan-bank runs byte-identical to `b053c35`, and the 2027-clock set too. Suites 545 / 82 / 62 / 15 /
    50, page suite 540, the planner's in-page badge 82 of 82. Tokens `111ef9`.
  - [x] **b2 resolver.** BUILT 2026-11-26, committed `9df5427`. `federalTableFor(taxYear, td = TAXData)` in
    `taxengine.js`, exported in both the node and browser lists, returns `{ table, year }`: the year's
    own entry, else the newest before it, `null` before the earliest. A taxYear that is not a whole
    number THROWS a TypeError. TEST CASE 32 (a gapped synthetic table: exact, between, past the end,
    before the start) and 32b (the real anchor resolves to its own object; undefined, null, NaN,
    2026.5 and the string '2026' all throw). A nearest-year mutant resolves 2024 to 2025 and is
    rejected. Nothing calls it yet, so 95 of 95 plan-bank runs stay identical to `b053c35`. Suites
    545 / 84 / 62 / 15 / 50, page suite 540, the planner's badge 84 of 84. Tokens `111ef9a`.
    **Hazard for `b4`:** `calculateTaxes` defaults `taxYear` to `OBBBA.SALT.indexBaseYear`, 2025, which
    resolves to `null` here. A caller that omits `taxYear` today silently gets that default; under
    `b4` it must be required (throw when absent), and every caller checked for passing it.
  - [x] **b3 the index object.** BUILT 2026-11-26, committed `45811f6` (with b4), PR #264. One shape, `{ year, from(tableYear) }`,
    where `from(T)` is exactly 1 for T at or after `year` (a later table is used as printed, never
    deflated). `taxIndexAtRate(taxYear, rate)` in `taxengine.js` is the closed form,
    `Math.pow(1 + rate, max(0, year - T))` - the very expression the planner and the Projection page
    compute today, so `b4` moves no bit there. `taxIndexOfSim(sim, cpi)` in `optimizer_core.js` is the
    path form: `simulate` now records `sim.taxIndexByYear` (the index each simulated year opened with,
    written in `endYear`), a year before the run is the typed `cpi` from the tables' year, and a
    resumed run copies the record so the rails solver's shared resume record is never written into.
    Tests: TEST CASE 33 (the closed form, bit-exact against `Math.pow`, throws on a non-year or
    non-number), and two core tests - the path form checked against a product built from the
    inflation PATH, not the log's index column (both the path and the typed-rate tail past it, and two
    years before the run), and resume isolation. Each of the two Optimizer lines (the per-year record,
    the copy on resume) was removed in a scratch copy and caught by exactly its own test. Nothing
    reads either form yet: 95 of 95 plan-bank runs identical to `b053c35`, and the 2027-clock set.
    Suites 547 / 85 / 62 / 15 / 50, page suite 540, the planner's badge 85 of 85. Tokens `111ef9b`.
    **Note for `b4`:** for a plan starting BEFORE the tables' year, `taxIndexOfSim(...).from(anchor)`
    is the true index from the tables' year, while today's `sim.taxIndex` is clamped to 1 at the start
    and so over-indexes by the years before the anchor. No plan-bank household and no page-built plan
    starts that early (16 start in 2026, 3 on the wall clock); only test fixtures do, so `b4` may move
    those tests and nothing else.
  - [x] **b4 engine reads.** BUILT 2026-11-26, committed `45811f6` (with b3), PR #264. **One rule changed from the plan:** a bare
    number does NOT throw. The suites pass a plain factor at about 200 sites to test table mechanics,
    where a number is the right input, so a number keeps exactly its old meaning (one factor, FEDERAL
    from the anchor entry) and an index makes a lookup year-aware. What the throw was for - a missed
    PRODUCTION caller - moves to `b5`'s guard tests. Anything that is neither still throws a TypeError.
    In `taxengine.js`: `isTaxIndex`, `federalTablesFor` / `federalFactor` (memoized per index in a
    WeakMap), `factorOf`, `entityFactor` (FEDERAL through its year's entry, any other table from its
    own YEAR - all 42 stamps are 2026 today), `entityBrackets`, `scaleTaxIndex` (for the IRMAA
    forecast factor). `findLimitByRate`, `findUpperLimitByAmount`, `calculateProgressive` (a bare
    bracket array still needs a number), `getIRMAATier`, `getIRMAATierTargetMAGI`, `getQCDLimit` and
    `calculateTaxes` (federal deduction and 65+ add-on, AZ's federal-referenced state deduction, the
    allowance context, the capital-gains schedule) resolve through them. `calculateTaxes` takes its
    tax year from the index and throws a RangeError if a `taxYear` names a different year, which also
    retires the default-2025 hazard for index callers. In `optimizer_core.js`: `getLTCGBracketRoom`,
    `getLTCGBracketTopRate`, `nominalRateAtLimit`, the IRMAA and ACA branches of
    `computeBracketCeiling` and the QCD trim. Remaining direct reads of `TAXData.FEDERAL` in production
    are RATES only (the same every year) and the UI displays (`b5`). Tests: TEST CASE 34 (index and
    factor bit-identical across 7 states x 2 statuses x 4 incomes and every lookup), 34b (a synthetic
    later entry prices its year and after, states and IRMAA still index from their own, a factor
    ignores it), 34c (misuse throws), and a core test for the LTCG and average-rate helpers. 95 of 95
    plan-bank runs and the 2027-clock set identical to `b053c35`; timing on the number path +0.2%
    (77 ms minimum both ways, 6 alternating runs). Suites 548 / 88 / 62 / 15 / 50, page suite 540,
    the planner's badge 88 of 88. Tokens `111ef9c`.
  - [x] **b5 callers.** BUILT 2026-11-26 on `worktrees/tax-index-callers-p140b5` (from `92f807b`, the
    merge of PR #264), committed `e0f5dc2`, PR #265. Engine callers: `simulate` builds `yr.taxIx = taxIndexOfSim(sim)`
    in `resolveHousehold` and all 16 table sites plus `taxArgs` take it; `taxcalc_core.js` adds `ix` to
    `indexFactors` for `calculateTaxes` and both `calcIRMAA` calls; `Retirement_Projection.html` and
    `standalone/irmaa_and_rmds.html` hand `calculateTaxes` / `calcIRMAA` a `taxIndexAtRate`. Display
    readers: the Optimizer's Limit menu, ladder, notes and default deduction read this year's federal
    table through `menuTaxIndex` / `menuFederal`, the ladder taking a factor OR an index like the engine
    (its page test passes factors); the Taxation chart's federal lines read each row's year's table on
    a new log key `-fedFactor`; the planner's summary reads the year's table. Guards, chosen over spies:
    a synthetic federal entry for the year after the anchor must reach the Optimizer's
    `-fedDeduction` and the planner's `deduction`; reverting either caller to a bare factor in a scratch
    copy fails exactly its own guard. Three corrections found on the way, each in the commit: (1)
    `P140a` switched three UI readers to `-taxIndex` that convert a PLAN figure to this year's dollars
    and need `-cpiFactor` (menu deduction, ladder MAGI marker, ACA note) - equal in 2026, a year of CPI
    apart from January; restored. (2) The Projection page never passed `taxYear`, so its SALT cap was
    the 2025 base in every year; the index names the year, so an itemizer above the cap now gets the
    statutory 1%/yr step: federal tax -$96 in 2026 to -$390 in 2029, nothing after. (3) A plan starting
    before the earliest federal table is now refused (RangeError) where it used to price on later law;
    only a test fixture did that, rewritten with a pinned "today". Projection's threshold LINES stay on
    the anchor table by design: they are user-editable amounts, and follow the anchor when it rolls.
  - [x] **b6 gate.** Done inside b5. Optimizer 95 of 95 plan-bank runs and the 2027-clock set
    identical to `b053c35`; planner 70 of 70 (year x state) blocks over 1,680 links x 62 fields
    identical to `main` for 2026-2035; Projection's default rows unchanged in the browser; the IRMAA page
    renders projected years. Timing, index path in production against `b053c35`, minima of 5
    alternating runs: +5.5% / +6.2% at first, then +3.1% on the plan bank and +2.2% on 100 Monte Carlo
    paths after three trims - `taxIndexOfSim` remembers its last answer, `calculateTaxes` passes its
    resolved factors and the federal rows down instead of re-resolving, and `calculateProgressive`
    reads the table's INFLATION_INDEXED flag once per call instead of per row. That last two also
    took `calculateTaxes` from about 400 to 240 ns a call on BOTH paths. Suites 549 / 89 / 62 / 15 / 50,
    page suite 540. Tokens `111efa`.
- [ ] **P140c the 2027 data.** Rev. Proc. 2026-35 read from irs.gov, every figure, both statuses. Add
  ONLY what is published, check each: the CMS 2027 IRMAA ladder and Part B / D premiums (CMS usually
  publishes mid-November; same year-keyed shape, own entry), the 2027 QCD limit (an IRS notice). The
  SALT cap needs nothing: its 1%/yr step is statutory and already computed. Measure the change over
  the plan bank, year-0 and lifetime tax per household, and report it in the commit.
- [ ] **P140d the planner's year.** Range: earliest table year to calendar year + 9. Opens on the
  calendar year, clamped to the range; a share link's `yr` still wins. The year readout says where
  the figures came from, ON the page and not in a tooltip (phones cannot hover over anything):
  "2027: IRS figures, Rev. Proc. 2026-35" or "2030: 2027 IRS figures + 2.5%/yr". `taxcalc.js` gets the
  same range through `configFromParams`.
- [ ] **P140e the prior year.** 2025 federal from Rev. Proc. 2024-40 AS AMENDED by P.L. 119-21, which
  raised the 2025 standard deduction after the Rev. Proc. was issued; read both. The senior deduction
  and the $40,000 SALT cap already begin in 2025 in `TAXData.OBBBA`. **The cheap half first:** from
  January, "last year" is 2026, already the anchor table, so the case most people want - last year's
  return in February - needs only `P140d`'s range to reach below the calendar year. 2025 itself is for
  amended returns and for IRMAA (2025 income sets the 2027 surcharge). State tax: decided below,
  federal plus the states that have a table for that year.
- [ ] **P140f tests**, invariants and not engine-output literals: a published year resolves to its own
  table at factor 1; the year after the newest resolves to it indexed one year; a year before the
  earliest is refused; every entry has a source, a `YEAR`, ascending floors and the `Infinity` row;
  the `P140a` anchor regression. Counts reconciled in `TestTiers.EXPECTED` and `.githooks/README.md`.
- [ ] **P140g docs.** README for both tools ("federal figures are the IRS's published ones through
  2027; later years are indexed at your inflation assumption"); one Optimizer changelog entry for the
  branch; the planner's change note. Also a stale line found while reading: the planner's How to Use
  modal says the SALT cap and its threshold are held at their 2025 amounts and understate the cap by
  about $400 in 2026. Untrue since `P64d`: `calcAt` passes `taxYear` and the engine indexes both.
  Fix it here or sooner.

**DECIDED (user, 2026-11-26): state tax for a prior year is priced only where a table for that year
exists.** The prior year prices federal tax in full; a state with no table for that year shows a line
saying so, and the total says it leaves state tax out. Never deflated from current law. No state table
here is older than 2026 today, except California's 2025 figures in
`research/INCOME_TAX_PLANNER_INPUTS.md`, which `P140e` can turn into the first one. Rejected: deflating
2026 law (wrong wherever a state changed for 2026, on a figure someone may copy onto a return), and
sourcing every state's 2025 table (weeks of work for a year that stops mattering in April).

**Order (user, 2026-11-26):** `P140a` and `P140b` done and on `main` (PRs #264, #265), before
2027-01-01 as required; `P140c` NEXT; then `d` -> `e`, with `f` and `g` riding each. `P139` any time, it does not touch
the engine.

## P139: saved plans for the Income Tax Planner  *(2026-11-26, user-raised. BUILT 2026-11-26 as v2.16 after the user approved the mockup, uncommitted. Build record at the end of this section)*

**The user's request:** "IncomeTaxPlanner.html needs a save function like the RetirementOptimizer."
The page is `standalone/IncomeTaxPlanner.html` (v2.15); the root `IncomeTaxPlanner.html` is a redirect.

**What it has today:** a Share link and a CSV Export. Nothing persists; nothing on the page touches
`localStorage`. A person who wants to come back to a return keeps a URL.

**What "like the Optimizer" means** (`P113`, `P114`; the File tab and the `saveScenario` /
`applyScenario` / `exportScenario` / `importScenario` family in `optimizer_ui.js`): a name box and a
notes box; Save, where saving over a name replaces that plan and says so; Save & Export; one list for
Load, Delete and Export; Import through the same preview Load uses. Every entry carries `version` (the
payload format), `appVersion` (the release that produced its numbers), `savedAt`, `notes`, a `summary`
snapshot and `sourceFile`, and `normalizeScenarioEntry` brings any entry to one shape on the way in, so
Import cannot store something Load refuses.

**The decision that keeps it small: the saved payload IS the share-link parameter set.**
`buildShareParams()` already serializes every input, and `TaxCalc.configFromParams` in
`taxcalc_core.js` already reads it back - snapped to what each control can hold, tolerant of the
retired keys (`me`, `ob`, `sh`, `zl`/`zh`), and shared with the command-line tool. A saved plan stores
that object and Load runs it through the same reader the URL does. One serialization for Share, Save,
Export and `taxcalc.js`: an input added to the share link is saved with no further work, and there is
no second schema to drift. `loadFromURL()` becomes `applyParams(get)`, with the URL as one caller and a
saved plan as the other.

- [x] **P139a a storage module**, `savedplans.js`: storage key, format `version`, normalize,
  list / save / delete, export to `.json` and import with a preview. Page-agnostic: the page supplies
  `getPayload`, `applyPayload`, `summarize` and `appVersion`, the way `sharepanel.js` serves seven
  pages. Key `IncomeTaxPlannerPlans`, and no `ad-` / `ads` / `banner` names anywhere (Brave Shields
  hides them). Every `localStorage` call in try/catch: a blocked store gives a message, not a dead page.
  Reuse the Optimizer's filename rules (`safeExportFilename`, `stripFileExtension`) rather than copy them.
- [x] **P139b the page.** A Saved plans control beside Share and Export: name, notes, Save, Save &
  Export, the Load / Delete / Export list, Import. The list shows name, tax year, state, filing status,
  saved date and the first line of the notes. Usable on a phone: nothing essential in a tooltip. Same
  wording as the Optimizer wherever the action is the same.
  **Mockup for approval (user asked for one before building, 2026-11-26):**
  `.planning/mockups/income_tax_planner_saved_plans.html`, invented data, no storage, an amber bar
  switching ten states. Checked at desktop width and at 375px (no sideways scroll). What it proposes:
  a `Saved plans` header button beside Share opening a dropdown panel, full screen width on a phone;
  the header button row wraps (it overflows a phone today, see findings); a blank name saves as
  "year · state · status"; rows as cards with Load / Delete / Export; the after-load line under the
  header, kept until dismissed or the next load. **Departures from this spec, each for the user to
  accept or refuse:** Delete asks inline (Delete / Keep) rather than with the browser's `confirm()` the
  Optimizer uses; the details view shows a "When saved / Today" tax table, computed before loading,
  which moves some of `P139c` forward; with storage blocked the panel offers Export of the current
  plan and Import with Load only. Build nothing in the page until it is approved.
  **Revised the same day for two user requests.** (1) Every saved plan shows three figures, **Gross
  income, AGI, Total tax**, on its card and at the top of the details table ("clearer than the notes");
  a Total tax a release has moved carries an amber "now $X" under it. The snapshot therefore records
  `grossIncome` and `agi` too (both already `TaxCalc` result fields), not only the taxes. (2) The
  Notes box **opens pre-filled** with one line in the user's order: `Federal 22% bracket · IRMAA 2027
  Tier 1, 2029 Tier 1 · CA 9.3% bracket`. Federal and state are the STATUTORY rates at the ordinary
  income shown (what Explain labels "Fed bracket" / "State bracket"), not `fedMarginal`, which carries
  the torpedo and phase-outs (a 12% filer read 22.2% in the mock household). IRMAA names the tier in
  force this year only when a MAGI from two years back is entered, and always the tier this year's
  MAGI sets two years out. The line follows the entries until the user types in the box; after that a
  "Put the current brackets back" link rewrites it. Cards show two lines of notes. The mock's figures
  come from `taxcalc.js` runs, except the "now" column of the two 2027 plans, which is invented.
- [x] **P139c what changed since the save.** The snapshot is the pinned row's federal, state, NIIT,
  IRMAA, total tax and net income, with `yr` and `appVersion`. On Load the page recomputes, and when
  the total differs says so in one line: "Total tax was $41,210 when saved under v2.15; $40,870 now."
  This is what makes `P140` survivable: a 2027 plan saved on inflated figures moves when the published
  table lands, and the line tells the person a release moved it, not their inputs.
- [x] **P139d import guards.** An Optimizer scenario file is refused by name ("this is a Retirement
  Optimizer plan"), never half-applied. A file from a later planner version loads with a warning, as
  in the Optimizer.
- [x] **P139e tests.** Round trip over every `DETAIL_FIELDS` key (`buildShareParams` -> save -> load ->
  `buildShareParams`, identical); a payload with no `version`; an Optimizer file refused; storage
  that throws. Pick the suite that already covers `taxcalc_core.js`, and reconcile `TestTiers.EXPECTED`
  and `.githooks/README.md` in the same commit.
- [x] **P139f docs.** The How to Use modal, README's Income Tax Planner section, `UsageGuide.md` where
  it lists the page's controls, a v2.16 change note. The privacy line, short and true: saved plans stay
  in this browser on this device; an exported file holds your income figures.

**Not in scope, offered:** moving the Optimizer onto `savedplans.js`. Its store has a legacy key,
`SCENARIO_VERSION` 4, the GK and rails folding in `applyScenario` and the `P113` load report; that is
its own phase with its own zero-diff check. Build the module so it COULD; do not do it here.

**Build record (2026-11-26, v2.16, uncommitted).** The user approved the revised mockup and renamed
the button **Save/Load** (the panel's own heading too). What landed:
- `savedplans.js` (new, ~240 lines, no DOM): `SavedPlans.create({ key, kind, toolName, formatVersion,
  appVersion, storage, now, fileFallback })` with `normalize`, `makeEntry`, `list`, `get`, `put`,
  `save`, `remove`, `fileFor`, `parseFile`, `available`. Key `IncomeTaxPlannerPlans`, kind
  `income-tax-planner`. A store that will not parse is reported and never written over.
- `taxcalc_core.js`: `TaxCalc.planSummary(get)`, the snapshot and the "Today" column alike - gross,
  AGI, the taxes, net, the statutory brackets (`fedBr`, `stMarg`), `stateNoTax`, `irmaaNow` (null
  without a `pm`) and `irmaaAhead`. One function for both sides, so a difference is the release or a
  snapped entry, never two computations.
- The page: `loadFromURL` is now `applyParams(get, { complete })`; `complete` sets EVERY control, a
  key the plan leaves out going to its default, because the share link drops defaults and a saved plan
  is loaded over a filled page. Load puts the View back to Full when the plan has none. After a load
  the page compares the entries back with the payload (view keys excluded) and names any a control
  could not hold, and says "your entries are unchanged, so the difference is this release's figures"
  only when none moved.
- **Departures from the spec above:** (1) the filename rule is a COPY in `savedplans.js`, not a reuse:
  the Monte Carlo worker loads `optimizer_core.js` without `displayhelpers.js`, so moving it out of
  core would break the worker; a parity test holds the two copies equal until the Optimizer moves onto
  the module. (2) P139e's round trip is a config-side test (every key read back whole) plus the
  in-page compare above, which is what catches a page-side drift at run time; `buildShareParams` stays
  in the page because `feedback.tests.js` reads its keys from the page source. (3) On a phone the
  panel is `position:absolute` under the buttons, not `fixed`: the page is 905px wide on a 375px
  phone, and Chrome widens the box fixed elements are placed in to match, so a fixed panel ran off
  the screen (measured 12-893px). The Share panel has the same problem and was left alone.
- Tests: 8 in `taxengine.tests.js` (89 -> 97), pins reconciled. Mutations: the optimizer-refusal
  branch, the scalar filter, the bracket-for-marginal swap and the whole unreadable-store guard each
  fail their own test; removing only the first of the guard's two checks changes nothing (the second
  still refuses) and survives, correctly.
- Docs: How to Use (its own Save/Load section and the v2.16 change note), README, `UsageGuide.md`,
  `ARCHITECTURE.md` (graph node, edges and a file-table row; `check-architecture.js` will require it
  once the file is tracked).
- Not done: a page-level automated test of the panel (no harness runs the planner page's own code;
  the in-browser checks above were by hand), and the Share panel's phone overflow.

**Size:** a module of about 250 lines, about 150 in the page, 6-8 tests. No engine change.

## P138: an age-driven spending shape (the "smirk" and the "smile") as an alternative to Spend Delta  *(2026-11-10, user-raised. PRIORITY UNASSIGNED. PROPOSAL, revised the same day for Tharp (2026): prototype measured in scratch, nothing in the tree)*

**The user's request:** "Tharp proposed that the 'Spending Smile' of Blanchett is in fact a 'Spending
Smirk' (doi 10.1002/cfp2.70032). Add implementation of that finding as an alternative to the Spend
Delta that exists currently. Evaluate the cost, write up a proposal." Follow-up the same day: the user
supplied Tharp's own paper (doi 10.1002/cfp2.70051, PDF in hand) and asked for it to be cited here.

**Sources: two 2026 papers in the same journal, and they are different papers.**

1. **David Blanchett, "How Spending Evolves in Retirement: A Smile, a Smirk, or Something Else?",
   *Financial Planning Review* 9(2), e70032, June 2026, open access.**
   [doi.org/10.1002/cfp2.70032](https://doi.org/10.1002/cfp2.70032). Blanchett revisiting his own 2014 smile with HRS data
   through 2021. It publishes the two curves below. The "smirk" reading it tests comes from Hurd and
   Rohwedder (2022).
2. **Derek Tharp, "The Retirement Spending Smile Revisited: Cross-Sectional Patterns Versus
   Within-Household Dynamics", *Financial Planning Review* (2026, issue 4), e70051, first published
   19 October 2026, open access.** [doi.org/10.1002/cfp2.70051](https://doi.org/10.1002/cfp2.70051). Replication code:
   [github.com/DerekTharp/blanchett-spending-smile-replication](https://github.com/DerekTharp/blanchett-spending-smile-replication). An independent
   reconstruction of Blanchett 2014, then a household-panel extension. It argues the smile is a
   pooled pattern that individual households do not follow. It publishes no smirk equation: its
   planning advice is a constant decline (below).

An earlier draft of this section said Tharp was not an author. That was true of the first DOI only:
Tharp's paper is the second one. Tharp discloses an ownership stake in Income Lab, whose default
age-based income path is Blanchett's smile.

**What Blanchett (2026) finds** (read in full 2026-11-10):

- Data: RAND HRS CAMS 2001-2021 (11 waves) with the RAND HRS Longitudinal File 2022; ages 60-90;
  first-wave real spending $25k-$500k; 7,843 consumption-change observations from 2,262 respondents;
  changes are log changes, annualized, real by CPI-U, weighted.
- The **median** retiree's real spending keeps falling at older ages (the smirk); the **average**
  turns up after about 80 (the smile). The paper puts the gap down to healthcare shocks, which move
  the mean and not the median.
- Even well-funded households cut real spending, so the decline is largely choice. Higher spenders
  cut more: in the fixed-effects regression (Table C1) spending of $100k or more and funded status are
  the largest coefficients, and age is weak.
- In Blanchett's withdrawal model the smile and the smirk each allow about 20% more initial withdrawal
  than constant real spending (6.2% and 6.4% against 5.2%, moderate risk aversion), and are far closer
  to each other than to constant. **Leaving constant spending matters more than which shape.**
- Two published curves, the annual real change `rΔS` at age `Age`:
  - Smile, eq (1): `rΔS = 0.00008·Age² − 0.0125·Age + 0.474589`. This is Blanchett 2014 with its
    spending term fixed at $50,000: `0.546 − 0.0066·ln(50,000) = 0.474589`, checked to six places.
  - Smirk, eq (2): `rΔS = 0.000019·Age² − 0.0036679·Age + 0.155202`. A stylized fit built from 2014
    and this paper's data, published without standard errors.

| age | smile | smirk | Spend Delta default |
|---|---|---|---|
| 60 | +1.26% | +0.35% | -1.00% |
| 65 | +0.01% | -0.29% | -1.00% |
| 70 | -0.84% | -0.85% | -1.00% |
| 75 | -1.29% | -1.30% | -1.00% |
| 80 | -1.34% | -1.66% | -1.00% |
| 85 | -0.99% | -1.93% | -1.00% |
| 90 | -0.24% | -2.10% | -1.00% |
| 95 | +0.91% | -2.18% | -1.00% |

The smirk turns negative at 62.6 and bottoms at 96.5 (-2.18%). The smile is zero at 65, bottoms at 78
(-1.37%) and turns positive at 91. Real spending relative to 65, compounded: at 75, -1% gives 0.904,
smile 0.931, smirk 0.925; at 85, 0.818 / 0.818 / 0.786; at 95, 0.740 / 0.796 / 0.637. Over 30 years
from 65 at a 2% real discount the smirk spends what a constant -1.09% does, and the smile what -0.84%
does. **So the page's -1% default is already close to both in total. What a curve adds is WHEN the
decline happens** (slower in the late 60s, faster after 80) **and that it depends on age**: a household
starting at 58 and one starting at 72 no longer get the same slope.

**What Tharp (2026) finds** (read in full 2026-11-10, from the published PDF):

- **The 2014 smile only partly reproduces.** Same data and period (RAND HRS/CAMS 2001-2009, 679
  households against Blanchett's 591): every coefficient sign matches, but the 95% bootstrap
  intervals for `Age²` and `Age` both include zero, so the curvature cannot be told apart from a
  straight line. The fitted trough moves to 88.7, outside the 60-85 window it was fit on, so any
  late-life rise is extrapolation.
- **The published 2014 equation is partly a calibration, not raw regression output.** Blanchett
  (2014, p. 39) says it "was adjusted slightly so that increases in spending are higher than noted
  by historical data". His 2013 working paper puts that adjustment at about +0.5 points a year for
  households spending over $85,000, and calls it subjective. **The smile curve above uses those
  published coefficients**, so whatever the adjustment did is in eq (1).
- **Following the same households over time removes the curvature.** Extension 2001-2021, 4,900
  households, 20,189 two-year intervals. Pooled, as Blanchett fits it: `Age²` +0.000151. With
  household fixed effects and Blanchett's spending-level term: +0.000011, standard error 0.000039,
  so zero. Without the spending-level term some within-household curvature remains (+0.000141), but
  it is concentrated in the early waves (+0.000460 in 2001-2009, +0.000077 and not significant in
  2011-2021), and its mid-70s trough cannot be separated from calendar-time effects. **No
  specification gives a late-life rise stable enough to plan on.**
- **The spending-level term is fragile.** Its sign flips depending on whether spending is measured at
  the start or the end of the interval (start: negative in 24 of 24 specifications; end: positive in
  12 of 12). Tharp's estimate is about four times Blanchett's (-0.0261 against -0.0066), and it
  reads as mean reversion and measurement coupling rather than behavior.
- **Planning advice:** for an individual household, a **constant real decline of about 1% a year,
  with sensitivity from 0% to 2%**, is a more defensible baseline than a smile. Anchor it to the
  household's actual spending and revise it annually. Put healthcare and long-term care in a separate
  line, not inside a smooth age path. Supporting figures: reconstruction mean -0.9% a year, extension
  median -2.0%; Hurd and Rohwedder (2022) find -1.7% a year for singles and -2.4% for couples.
- **On Blanchett (2026):** Tharp reads its median smirk as pointing the same way as his own result,
  but notes it is still a pooled comparison of different households at different ages, not one
  household's path.

**What Tharp changes in this proposal:**

- **Spend Delta at its -1% default is already Tharp's recommended baseline.** So the smirk is a
  scenario to compare against, not a better default, and the default must not move.
- **The smile loses its case.** Its upturn is the least supported part of the evidence, it carries a
  deliberate upward adjustment, and Tharp's advice to keep health costs out of a smooth age path
  removes the reason the first draft gave for offering it. Decision 5 below now recommends the smirk
  only.
- **The spending-level term should stay out entirely,** not just be deferred.
- **Spend Delta's help text should cite the evidence:** -1% as the baseline, 0% to -2% as the range to
  try. This is worth shipping even if the smirk is not built.

**What the code does today.** Spend Delta (`spendChange`, page default -1%, ±25% accepted) is one
constant. `simulate()` seeds `sim.spendDelta = 1 + spendChange`, and `endYear` multiplies the goal by
it every year in three branches (no rule, GK-style, risk-based) and the Guardrails shape twin
`gkShapeGoal` in two of them. Everything else reads the goal and so would follow a curve with no
change: Additional Spend Control's % amount, `_gkShapeOf`, `resumeInputs` and the rails, Monte Carlo,
the sweep, Optimize Spend, the suggested-spend menu. **One reader assumes a constant:** `gkSpendStable`
rebuilds the plan's own path as `Math.pow(delta, y)`.

**Prototype** (a patched scratch copy of `optimizer_core.js`, nothing in the tree): the five
`sim.spendDelta` reads in `endYear` replaced by a function of the year's age, age = mean of the living
spouses clamped to 60-90, factor `1 + rΔS`.

- Shape off: 19 of 19 `plans/` households byte-identical to the shipped engine (only `loopMs`, a
  timer, differs).
- Run time: none measurable, 0.92 against 0.85 ms per `simulate()` (min of 5x60; that is noise).
- `suggestSustainableSpend` (5-year terminal buffer) against the -1% default, all 19 households:

| arm | median | range |
|---|---|---|
| flat 0% | -11.3% | -12.6% to -3.1% |
| smirk | -0.5% | -4.7% to +4.8% |
| smile | -4.1% | -7.8% to +1.0% |

  Smirk against flat 0% is +12.8% at the median (-1.6% to +17.1%): the paper's direction, smaller
  than its 20% once taxes, Social Security and each plan's own horizon are in it.
- Who moves: households starting at 66-74 gain 2-5%, being already on the curve's steep part; those
  starting at 56-61 lose 4-5%, because the curve is flat or rising before 63, where -1% was cutting.
  The smile costs 3-4 points more than the smirk on every plan: its late upturn is spending the plan
  must fund.
- Whose age: the older spouse instead of the mean moves the median from -0.5% to +0.5%, and only
  age-gapped couples by much (`long-widowhood`, 71/58: +0.5% to +5.9%; `age-gap-ira-heavy-ca`,
  66/74: +3.5% to +6.5%). The clamp, 60-90 against 60-95 against none, moves no plan by more than 0.8
  points.

**Proposal.**

- **Engine.** New input `spendShape`: `'constant'` (the default: Spend Delta exactly as today),
  `'smirk'`, and `'smile'` only if decision 5 keeps it. A coefficient table `SPEND_SHAPES` in `optimizer_core.js` carrying each
  curve's source and fitted range, and one pure `spendShapeChange(inputs, yr)` returning the year's
  real change. `endYear` calls it at all five sites; `'constant'` returns `sim.spendDelta` untouched,
  which is what keeps every existing plan byte-identical.
  - Age: the mean of the living spouses (decision 1), the survivor's own after a death, from the
    year's `age1`/`age2`/`alive1`/`alive2`.
  - Range: hold the age inside 60-95 (decision 2).
  - Timing: the year-t age sets the change from t to t+1, exactly where Spend Delta acts now, so
    year 0 is still the user's After-Tax Spend.
  - Factor `1 + rΔS`, as Spend Delta. The paper's changes are log changes; `exp` against `1 +`
    differs by under 0.03 points a year.
  - `gkSpendStable`: under a shape, the plan's own path is the running product of the per-year
    change, carried on the log row as a new column (`spendShape%`, also worth showing in Annual
    Details). `'constant'` keeps `Math.pow`, so a plan sitting on the floor stays bit-identical.
  - Resume: no new carried state, since the age comes from the calendar year. A resumed run must
    reproduce the full run's goal path, and a test says so.
- **Page.** A "Spending shape" select beside Spend Delta %: `Constant (Spend Delta %)` and
  `Smirk: typical retiree (Blanchett 2026)`, plus `Smile (Blanchett 2014)` only if decision 5 keeps
  it. Spend Delta greys out while a curve is chosen (decision 3). A visible one-line readout at the
  household's own ages ("about -0.3% a year at 65, -1.7% at 80, -2.1% at 90"), since essential
  information is never tooltip-only. Share-link key `shp` (unused today), the saved scenario, the
  comparison label map, and three tooltips: Spend Delta's own, rewritten to the evidence (it says
  "spending smile", which a constant decline is not; the new text gives -1% as the baseline and 0% to
  -2% as the range to try, after Tharp 2026), the `spendGoal` column, and Additional Spend Control's
  % amount ("after Spend Delta").

**Decisions for the user:**

1. **A couple's age:** the mean of the living spouses (recommended: a CAMS respondent can be either
   spouse, the mean is symmetric, and it was measured to matter only for age-gapped couples), or the
   older spouse (+3 to +5 points for those couples).
2. **Age range:** hold the age within 60-95 (recommended: 60 is the data's floor, 95 the end of the
   paper's own 30-year path; measured at under 0.8 points). Below 60 that means +0.35% a year real for
   the smirk and +1.26% for the smile, because the curves rise there. Holding 0% before 63 instead
   would be an invention, not the paper.
3. **Spend Delta while a curve is on:** replaced (recommended), or stacked as an offset. An offset is a
   knob with no source, and its one real use, a high spender declining faster as Table C1 shows, is
   better served by the deferred spending-level term.
4. **Released or gated:** for everyone (recommended: the default is unchanged, the source is
   published, there is no new failure mode; README and changelog), or behind `?nerdknob`
   (`ExperimentalFeatures.md` only).
5. **The smirk only, or both curves:** the smirk only (recommended, changed after reading Tharp
   2026: the smile's late upturn is the part his household-level analysis cannot find, the 2014
   coefficients carry a deliberate upward adjustment, and he advises keeping health costs out of a
   smooth age path, which was the first draft's reason for offering the smile). Both curves remains
   possible as a "what if": Blanchett (2026) still reports the smile as the average retiree's path.

**Left out, not deferred:** the 2014 spending-level term (`−0.0066·ln(spend)`, which at $150k would
take another 0.72 points a year). Blanchett (2026) dropped it from both curves, and Tharp (2026) shows
its sign depends on when spending is measured and its size is four times larger in his estimate, so
there is no stable number to build. **Deferred:** funded-status effects; late-life healthcare and
long-term care as a separate line, which is where Tharp puts them (Medicare premiums and IRMAA are
already modeled; long-term care is not).

**Cost: small.** Smaller than Additional Spend Control, which needed a schedule; this is one table and
one function. No new run time.

- [ ] **P138a engine** - `SPEND_SHAPES`, `spendShapeChange`, `endYear`'s five sites, the log column,
      the cumulative path in `gkSpendStable`. About 60 lines.
- [ ] **P138b page** - the select, the readout, Spend Delta greyed out and its range warning skipped
      under a curve, share key, saved scenario, label map, three tooltips. About 50 lines. Measure the
      control VISIBLE, and click it through its label.
- [ ] **P138c tests** - the curve values at the published ages; shape off byte-identical over the 19
      plans; the mean-age rule and the switch at a death; the clamp; resumed run equals full run on the
      goal path; `gkSpendStable` passes a Guardrails plan riding the smirk and fails a slashed one;
      share-link round trip. About seven. Reconcile `TestTiers.EXPECTED` and `.githooks/README.md` from
      the MEASURED totals of all five suites.
- [ ] **P138d docs** - README Key Features, its Spend Delta paragraph and the Blanchett citation (add
      both 2026 papers, Blanchett's and Tharp's, with their DOIs); one changelog entry and its `<li>`;
      the version stamp at all four sites. If gated, `ExperimentalFeatures.md` instead and README and
      changelog stay silent.
- Nothing to change: Monte Carlo, the rails, the sweep, Optimize Spend, the suggested-spend menu,
  and the other tools, which never read Spend Delta.

**Verify:** five suites green and counts reconciled; constant-mode byte-identity on the 19 plans; the
curve table above reproduced from the shipped function; a browser pass with each shape (readout
visible, Annual Details column, a Monte Carlo run under the smirk, share link round trip).

## P137: a selectable "success" condition for Monte Carlo and the Optimizer  *(2026-10-04, user-raised. O1, PLANNED, NOT STARTED)*

**The user's request:** change the success/fail metric. In some places success means three more years
of expenses past the end of the plan; in Monte Carlo it is "a dollar or more left". Offer a
nerdknob-gated "end metric" the user picks: more than $0, a share of the initial real net worth,
N years of expenses left (3, possibly 7 or 10, so no one needs an unnaturally long lifespan for
safety). Investigate, scope, and say what to add or drop. **Scope chosen (user, 2026-10-04):** the
Monte Carlo tab, the risk-based rails (they follow the selected condition, with a note), and the
deterministic Optimizer table. This is also the "terminal-reserve success test" `P132` offered.

**What the code does today** (verified, not remembered):

| Where | Success means | Code |
|---|---|---|
| Monte Carlo survival rate, stress test, ruin year | no year ends with portfolio < that year's required draw (spend - guaranteed income). At the last year that is "holds one more year of portfolio-funded need", **not "$1 left"** | `yearIsRuined`, `montecarlo/mc_engine.js` |
| Risk-based rails and rule | the same test, shared on purpose | `survives()`, `montecarlo/rails_engine.js` |
| Optimizer green/red dot, ranking, sweeps | `totals.success`: that balance test plus net income >= 99% of target every year | yearly loop of `simulate()` |
| Optimize Spend (✦ rows) | last-year balance >= last-year required draw; the page copy says "2 full years", the code tests one | `optimizeSpend` |
| Suggested spend, "sustainable" | last year holds **5** years of portfolio-funded need (`SUGGEST_BUFFER_YEARS`); the tooltip falls back to 3 | `suggestSustainableSpend` |
| Suggested spend menu | Middle = 50% of REAL starting pre-tax portfolio; Aggressive = 5 years of FULL spend | `suggestSpendMenu` |

The "3 more years" the user remembers is the older buffer constant.

**The conditions**, all applied to the plan's last modeled year, all keeping the per-year solvency test:

| # | Condition | Value | Basis |
|---|---|---|---|
| 1 | Funds every year (default, today's behavior) | none | pre-tax portfolio vs required draw; output identical |
| 2 | N years of need left at the end | 3, 5, 7, 10 or a number | after-tax net worth >= N x last year's portfolio-funded need, last-year dollars; need 0 always passes |
| 3 | Share of starting net worth left, today's dollars | 25, 50, 100% or a number | after-tax terminal net worth deflated by the last inflation factor >= pct x starting after-tax net worth |
| 4 | Dollar legacy target, today's dollars (added) | a number | same deflation as #3 |

Judgment calls, open to the user: **after-tax basis for #2-#4** (an IRA at face overstates what a
survivor can spend; the default stays pre-tax only so it does not move); **dropped** a literal "> $0"
option (the default is already stricter) and a "1 year" preset (duplicates the default); **need, not
full spend, for #2**; **terminal only** (an N-years reserve at every year is a different, stricter
rule). **Deferred addition:** a delivered-spending floor ("never below 80% of the plan's real
spend"). With Guardrails or the risk-based rule on, solvency is satisfied by cutting, and My Plan Only
runs the plan with Guardrails ON and OFF, so the "on" chance of success is flattered. It is a path-wise
second axis, so the condition object is `{ kind, value }` and can grow a `floor` later.

**Design: one function, carried on the inputs.** `endCondition` rides on the `simulate()` inputs
(null = default), so the Monte Carlo worker, the rails and the Optimizer all receive it through the path
they already use. New pure `endConditionMet(lastRow, cond)` and `startNetWealthOf(inputs)` in
`optimizer_core.js`; `simulate()` sets `totals.endMet` / `totals.endShort` after the loop and ANDs
`endMet` into `totals.success`, so every consumer of `totals.success` (ranking, row eligibility,
Optimize Spend, conversion and stop-year searches, `solveMaxSpend`) follows. A path that never runs out
but ends short has no ruin year, so Monte Carlo tracks three outcomes - ruined (year), ends short,
meets - with `survivalRate` = meets / paths (name kept) and a new `endShortCount`. The rails'
`survives()` becomes no ruin year AND `endMet !== false`. All four conditions are monotone in wealth and
spending, which the rails' bracketing needs.

**Build:**

- [ ] **P137a core** - the two pure functions, `simulate()` totals, `optimizeSpend`. Prove default
      byte-identity with the `P133a` identity harness over the 19 `plans/` households. Settle whether
      the resume record carries the reference net worth (`snapshotResume`), else pass it on
      `endCondition.refReal` from the page.
- [ ] **P137b engines** - `mc_engine.js` three-outcome path result and `endShortCount`;
      `rails_engine.js` `survives()`.
- [ ] **P137c page** - nerd-gated "Success means" select and number field in the Monte Carlo
      Simulation Parameters panel; `getInputs()` merges `endCondition` only while `NERD_KNOBS` is on
      (leak guard, the `cey`/`cem` pattern); the sweep hash; Monte Carlo sentences and tooltips naming
      the condition; a stress "Ends short" band; the rails note; red-row tooltip and legend text.
- [ ] **P137d suggestions** - `suggestSustainableSpend` follows the selected condition (default keeps
      `SUGGEST_BUFFER_YEARS`); the menu's Middle and Aggressive become condition objects; drop the
      tooltip's `: 3` fallback; make the Optimize Spend copy say what the code tests.
- [ ] **P137e docs and pins** - `ExperimentalFeatures.md` (README and the changelog stay silent: gated);
      `TestTiers.EXPECTED` and `.githooks/README.md` from MEASURED totals of all five suites; version
      stamp in all four sites.
- [ ] **P137f (deferred, ask first)** - the delivered-spending floor.

**Verify:** five suites green and counts reconciled; default byte-identity before/after; invariant
tests, not golden numbers - survival is monotone non-increasing in N, the share and the dollar target
on one seed and bank, need 0 always passes, a path that ends short has no ruin year, rails at a preset
agree with the tab at the matching spend; the page suite and the self-check badge; a `?nerdknob`
browser pass with each condition, the control measured VISIBLE, and the knob turned off to see the
default return.

## P136: Extra Roth Conversion ignores the taxation entanglement  *(2026-09-26, user-raised. O1, NOT STARTED)*

**The user's observation**, recorded in their own terms: *"the 'Extra Roth Conversion' logic of picking
extra withdrawals completely ignores the taxation entanglement. I suspect the only context in which
extra conversion really makes sense is for strategies that are not threshold driven - but even then a
fixed extra conversion is also unlikely to be optimal as it would tend to cross NIIT/IRMAA and Tax
bracket thresholds 'thoughtlessly'."*

**Their own year is the worked example**, and it is the shape to reproduce in a household: large
capital gains already realized, room for SOME conversion, but an IRA withdrawal on top bumps them into
NIIT territory and creates IRMAA jeopardy. A single flat extra amount cannot see any of that.

**Why the criticism is structural rather than a tuning complaint.** `extraConversionAmount` is one
dollar figure (or a per-year array in research use) added on top of whatever the strategy already drew.
For a ceiling family that is doubly wrong: the draw was sized to fill a ceiling, so anything extra goes
over it by construction - which is what the ⚠ overage glyph on those rows already reports. For a
non-ceiling family (`propwd`, `fixed`, `fixedpct`, Ordered, Guyton-Klinger) there is no ceiling to
break, which is what makes the user's "only makes sense for strategies that are not threshold driven"
the right first cut. But even there the amount is blind to every threshold the extra income crosses:
the NIIT threshold, the IRMAA tier boundaries two years out, the LTCG 0/15/20 breakpoints interacting
with the gains already realized, and the ordinary bracket tops.

**Build, in the order that answers the question before changing behavior:**

- [ ] **P136a** - **MEASURE what the current search buys and what it crosses.** For each family, sweep
      `extraConversionAmount` on the plan bank and record, per winning amount: NIIT crossed or not,
      IRMAA tier moved or not, LTCG breakpoint crossed, bracket top crossed, and the after-tax gain.
      The question this answers: is the optimizer's chosen extra amount ever sitting just past a
      threshold it could have stopped short of, and by how much is it paying for that?
- [ ] **P136b** - **a household that reproduces the user's own year.** Large realized capital gains,
      conversion room that runs out at NIIT, IRMAA jeopardy two years out. Add it to `plans/` with a
      card whose `exercises` names this phase, because none of the 19 has this shape.
- [ ] **P136c** - **restrict, or make it threshold-aware.** Two candidate answers, and `P136a` decides
      between them rather than taste:
      (i) offer the extra-conversion search only for the families where it is not self-defeating, and
      say why it is absent for the others;
      (ii) give the search the threshold lattice - the same `magiEdgesForYear()` artifact `P103c` needs -
      so the candidate amounts ARE the distances to the next edge rather than a $25,000 grid.
- [ ] **P136d** - whichever lands, the ⓘ says which thresholds the chosen amount respects and which it
      crosses on purpose. A number a user cannot audit is the thing this phase is complaining about.

**This is the small-scope version of `P103c`.** That phase's control variable is two per-year income
targets searched over the MAGI edge menu; this one is a single amount that ought to respect the same
menu. Whatever `magiEdgesForYear()` ends up being, both want it - and the user's e-ORP remark about
Fixed Split points the same way: search the tax lattice, do not add another opaque strategy.


## P135: the six states finding #9 left open  *(2026-09-25. CLOSED, v11.1933)*

Finding #9's remainder, from the `P133`-era list: AZ, GA, NC, ND, NE and SC standard deductions, and
ND / NE / SC bracket structure. The #239 commit deliberately left them - "writing an unverified tax
figure into this tool is worse than leaving a known-stale one with a note" - so each was checked
against the state's own 2026 form or schedule before it moved.

| state | was | is, and the source |
|---|---|---|
| **ND** | 1.1% / 2.04%, no zero band, thresholds from a pre-2023 schedule | 0% to 49,575 single and 82,800 joint, then 1.95%, then 2.50% - 2026 Forms ND-1/ND-EZ Tax Rate Schedules, Form ND-1ES SFN 28709 (12-2025). Thresholds index annually, so ND leaves the `INFLATION_INDEXED: false` list |
| **NE** | flat 4.55%, std 8,600 / 17,200 | graduated 2.46% / 3.51% / 4.55% at 4,130 and 24,760 single, 8,250 and 49,530 joint - 2026 Nebraska Tax Calculation Schedule (8-460-2026); std 8,850 / 17,700 - the Department's own rate chronology |
| **SC** | six bands 0-6.1% at 3,200-16,040, std FEDERAL | 1.99% below 30,000 and 5.21% above, std 15,000 / 30,000 - H. 4216 from TY2026, which replaced the federal standard deduction with the SCIAD and moved the starting point to federal AGI |
| **GA** | std 24,000 / 12,000, comment saying the rise lands in 2027 | 30,000 / 15,000 - HB 463 as passed, Section 5-1: "applicable to all taxable years beginning on or after January 1, 2026". The +$750/yr toward 36,000 is what starts in 2027 |
| **AZ** | std `'FEDERAL'` | CORRECT and better than a literal: Arizona's 2025 figures are the federal ones (15,750 / 31,500), so tracking federal updates itself |
| **NC** | std 25,500 / 12,750, 3.99% | CORRECT: NCDOR publishes those figures as current and they are not indexed; 3.99% applies to taxable years after 2025 |

**Every corrected table reproduces a figure PRINTED ON THE FORM** - ND's 3,916.09 and 4,329.98, NE's
1,514.58 and 3,029.16, and SC's "5.21% minus $966" at four incomes. That is `TEST CASE 27` in
`taxengine.tests.js`, and it is the kind of literal worth pinning: it is the state's own arithmetic,
not an engine output.

**All four corrections cut tax**, measured on a couple drawing 60k / 120k / 250k: ND to zero, -91%,
-30%; SC -54%, -25%, -19%; NE -28%, -13%, -6%; GA unchanged, unchanged, -6% (Georgia's retirement
exclusion zeroes the first two). The identity harness reports IDENTICAL, because the plan bank is TX,
CA and NY only - which is itself the proof that nothing outside these states moved.

**Not modeled, and now stated in the SC note:** the SCIAD is reduced at higher federal AGI by a
formula in SCDOR Information Letter #26-20 (an encrypted PDF; SCDOR says a calculator is coming). The
full deduction is always applied, so a higher-income South Carolina plan understates its tax. SC's
30,000 threshold is also held flat rather than indexed, which overstates tax in later plan years.

## P134: comments say what the code does (review step F)  *(2026-09-25. FIRST PASS v11.1931. The budget is the open question)*

Section 3 of `.planning/CODE_QUALITY_REVIEW.md`. #236 already closed every verified DEFECT in 3.2 -
line-number cites, retired harness names, stale identifiers, all three now zero and re-measured as
zero. What was left is the BUDGET in 3.4: `optimizer_core.js` from 3,435 comment lines to about
1,500, `optimizer_ui.js` from 2,752 to about 1,500.

**Measured with the review's own scanner** (`.planning/code-quality-review/tools/inventory.js` then
`commentscan.js`), before this pass and after it:

| | comment lines | history-marked lines | blocks of 8+ | lines in them |
|---|---|---|---|---|
| `optimizer_core.js` before | 3,175 | 232 | 132 | 1,853 |
| `optimizer_core.js` after | 3,127 | 202 | 129 | 1,800 |
| `optimizer_ui.js` before | 2,753 | 335 | 71 | 789 |
| `optimizer_ui.js` after | 2,731 | 300 | 69 | 768 |

**The 1,500 target cannot be met by removing narration, and the arithmetic says so.** The two files
hold **502 history-marked lines between them**, not 2,900. A full sweep of every one of those blocks
removes perhaps 300 lines. Getting to 1,500 means deleting about 2,500 lines of comment that state
what the code does, what it may not do, or which statute it implements - the material 3.4 says to
keep. The budget came from a scanner count of lines sitting in a block that carries at least one
history MARKER, which is not the same as lines that narrate history: a block whose one sentence
says "measured on 20xx" puts its whole length in that column.

**Three options, the user's call:**

- **A. Finish the narration sweep and restate the budget.** About 150 blocks left carrying one or two
  history lines each. Removes roughly 300 lines, leaves the files near 2,800 and 2,450, and the target
  becomes "no history in a comment", which is checkable, instead of a line count.
- **B. Chase 1,500.** Deletes explanation this repo has repeatedly had to re-derive. Not recommended.
- **C. Stop here.** The defects are gone, the worst blocks are trimmed, and the rest is a slow
  background job taken a block at a time as the code is edited, which `CLAUDE.md` already requires.

**Option A taken (user, 2026-09-25).** The sweep ran across both files and the target is now "no
history in a comment", enforced: `.githooks/check-comment-history.js` counts history-marked comment
lines per file against a ceiling and blocks a commit that raises one. Measured with that script, which
counts marked LINES rather than the scanner's whole-block attribution, the ten production files hold
**305** such lines - `optimizer_core.js` 58 and `optimizer_ui.js` 97. Comment totals after the sweep:
core **3,091** (from 3,175) and UI **2,677** (from 2,753).

**What is left of step F**, for whoever picks it up: the ~320 blocks carrying ONE marked line each,
most of them a stray phrase the regex catches rather than narration ("now reads", "by construction",
a phase id used as a pointer). Working them is worth doing a block at a time as the code is edited,
which is what `CLAUDE.md` already requires, and the ceiling makes a regression visible either way.
The Monte Carlo files were not swept at all: `mc_tab.js` holds 53 marked lines, the rest 37 between
them.

**This pass** trimmed the five largest blocks in the engine, the twelve blocks in the UI where history
was the dominant content, and eighteen more blocks whose opening sentences narrated a fix. Nothing
else changed: the identity harness reports 769,128 values identical, and `git diff` shows no
non-comment line removed at all.

## P133: one home per knob  *(2026-09-25, review step D. `a`-`g` DONE, v11.1930)*

Sections 1.3-1.6 of `.planning/CODE_QUALITY_REVIEW.md`, the one step of the A-G plan that never ran.
Read those four tables for the site list; this block holds the slicing, the decisions and what each
slice proved. **Acceptance for every slice is the byte-identity check**, not a green suite: the same
run over the plan bank before and after, diffed field by field.

| slice | what | state |
|---|---|---|
| `P133a` | The identity harness itself: `simulate()`, both optimizers and the Monte Carlo modes over the 19 `plans/` households, dumped to JSON for a before/after diff | DONE: 771,287 values in 12.7 s |
| `P133b` | 1.3 in the engine and UI: `GK_DEFAULTS`, `FUNDED_TOLERANCE`, `IRA_GOAL_UNDERSHOOT`, `CYCLIC_DEPLETION_FRACTION`, `BETR_FLAG_BAND`, `GAP_FILL_DEFAULT_WEIGHTS`, `TAX_RATE_SEED`, `CEILING_RATE_PLACEHOLDERS`, `SS_FAIL_NEVER_BEFORE`, `GROWTH_FALLBACK`, `BASIS_STEP_UP_FALLBACK`, `minSpendFloor()`, and `defaultNumOf(id)` in the UI so the twelve `|| 2.8`-style fallbacks read the control instead of restating its `value=` | DONE v11.1928: 769,128 values identical, 526 node, 491 in-page, badge green. Two findings, see findings.md |
| `P133c` | 1.4 solver knobs: `convStep` and `convRefineFraction` into `OPTIMIZER_GRIDS`, one `BREAK_EVEN_SEARCH`, and six epsilons that keep six DIFFERENT values because a dollar and a rate cannot share one: `EPS_DOLLARS`, `NET_TO_GROSS_RATE_FLOOR`, `EPS_GROWTH_ZERO`, `EPS_REAL_RATE_ZERO`, `EPS_EXACT`, `EPS_TAX_SHARE`, `EPS_SELECTION`. Plus `BE_NEVER`, `GK_SHAPE_CACHE_MAX`, `THIRD_PASS_BROKERAGE_ITER_CAP`, the two refine-iteration caps, `SUGGEST_CEILING_*`, `RAILS_MAX_SOLVE_ROUNDS` and the SS bisection pair in `taxengine.js` | DONE v11.192a: 769,128 values identical, 526/47 node, 491 in-page, badge green |
| `P133d` | 1.5 enums: `STRATEGY` (with `KNOWN_STRATEGIES` derived from it), `SPEND_RULE` + `assertKnownSpendRule` at `simulate()`, `MC_MODE` + `assertKnownMCMode` at `runJob`, `STRESS_WINDOW`, `JOB_KIND` and `MC_SCOPE`, `ROTH_GAP_FILL`. Comparisons converted, not data literals: 34 mode comparisons across the five Monte Carlo files plus the engine's dispatch and log rows. `EMPTY_CELL` deferred to `P133f` with the rest of the UI | DONE v11.192c: 769,128 values identical, 528 node (+2 guards), 495 in-page (+4), badge green |
| `P133e` | 1.3 and 1.6 in the Monte Carlo files and the planner: `MC_DEFAULTS` in `prng.js`, read by the engine's eight fallbacks AND by the page's `MC_PARAMS`; `FAN_PERCENTILES` / `OUTCOME_PERCENTILES` and one `pctOf()` helper; `SURVIVAL_BANDS` with the legend pinned to it; `APRIL_NEXT_YEAR`, `DAY_MS`, `DEC_YEAR_END_WARN_DAY` in the planner. The `?? 2026` start-year fallbacks now read the clock | DONE v11.192e: 769,128 values identical, 528/62 node, 497 in-page. Two report claims corrected, see the notes below |
| `P133f` | 1.6 UI: one `TIMING` block of six intervals (two were already named and fold into it), `INPUT_LIMITS` for the clamps and warning thresholds, `EMPTY_CELL` at 24 code sites, `STAT_TILE_MIN_NET_WORTH` | DONE v11.192f: 769,128 values identical, 497 in-page, badge green; growth warnings and the under-60 note re-checked in the browser at both thresholds |
| `P133g` | 1.6 release tokens: **NOT one `ASSET_VERSION`** - `.githooks/check-asset-tokens.js` blocks a commit whose staged asset kept its token, which is the failure the review was aiming at, and per-asset caching survives. `APP_VERSION` now exists (read off the `<title>`) and the Monte Carlo worker URL carries it instead of `Date.now()` | DONE v11.1930: the guard caught two of my own missed bumps on its first run; worker URL verified as `worker.js?v=111930` in the browser |

**The report is wrong about where the Monte Carlo defaults can live.** Section 1.3 says the engine
should read `MC_PARAMS[...].dflt` because "it is loaded in the worker". It is not: `MC_PARAMS` is
declared in `montecarlo/mc_tab.js`, and `worker.js` imports `taxengine.js`, `medicare_costs.js`,
`optimizer_core.js`, `prng.js`, `stats.js`, `historical_returns.js`, `mc_engine.js` and
`rails_engine.js` - never `mc_tab.js`, which is UI. So `P133e` needs a file both sides load, and the
specs move there with `mc_tab.js` reading them rather than owning them.

**Two more of the review's 1.3 claims did not survive checking** (`P133e`, 2026-09-25):

- *"the percentile list, twice"* in `montecarlo/stats.js` is TWO DIFFERENT lists: the input fan draws
  10/50/90 with the extremes beside them, the outcome bands draw 5/25/50/75/95. One shared
  `PERCENTILES` would have been wrong. Named separately, and the index arithmetic they did share -
  `col[Math.max(0, Math.floor(numPaths * q) - 1)]`, written out five times - is now `pctOf()`.
- The stress *"10 x8"* is two different numbers wearing one value. The COUNT a caller falls back to
  when handed something that is not a positive integer is 10; the count a JOB defaults to is 20. A
  single `STRESS_DEFAULTS.count` would have silently changed one of them, so `MC_DEFAULTS` carries
  `stressCountFallback` and `stressCount` as separate fields.

**And a defect of the same class as finding #7, found while naming:** `base.startYear ?? 2026`, in the
Monte Carlo files, froze the fallback start year the way `Retirement_Projection.html` froze May 2026.
The engine's own rule is `inputs.startInYear || new Date().getFullYear()`, so the fallback disagreed
with the engine from 2027 on. It reads the clock now, which is identical today and correct later.

**The enum rationale needs restating, because a frozen object does not deliver it.** The report sells
1.5 as "a typo then throws instead of falling into the baseline `else`". A misspelled PROPERTY on a
frozen object is `undefined`, the comparison is false, and the baseline branch runs exactly as
before - silently. What actually throws is a check at the boundary where a key arrives from outside:
`assertKnownStrategy` already does this for `inputs.strategy` (it is why `strategy: 'gk'` raises
instead of drawing Proportional 0%), and `irmaaMarginModeOf` does the tolerant version for its own
modes. A `Proxy` that throws on an unknown read would cover code typos too, and is rejected: it sits
in comparisons inside the per-year loop, and this engine is ~1 ms a run on a fast machine and 3.5-6x
that on the audience's laptops. So `P133d` ships frozen objects for readability, an `assert*` per
family at the entry points, and a test that pins each enum's value set against the literals the code
compares - which is the part that catches a drifted key.

## P132: Risk-based guardrails as a Spend rule  *(2026-09-19, user-raised. `a`-`h` BUILT, `g` and `j` included; MERGED in PR #230, v11.18bf. Open: the server question)*

User, after the 2024 kitces article (Tharp and Fitzpatrick, "Why Guyton-Klinger Guardrails Are Too
Risky"): how to add risk-based guardrails as a Spend plan choice, whether there is a trick that
gives CoS for every year AND Monte Carlo on top, what one exact run on one historical sequence costs,
and trials at several Target/Cut/Raise thresholds on worst-case plans. Plus: would Python/Flask be
faster (answer: no - the engine is ~1 ms/run in V8; a port would be slower unless vectorized, and
two engines to keep in parity; if a server, node with the same files).

**The trick.** The rails are solved once per plan (the P128 job) and handed to `simulate()` as a
per-year table of RATIOS: net spending over wealth at which the chance crosses each rail, and a line
through the two solved points of each chance curve for where an adjustment lands. Scale-free because
the solver finds rails by scaling balances; net of Social Security because that is the fixed dollar
a ratio cannot see. The rule is then one comparison a year inside any path.

**Decisions (user, 2026-09-19):** the rule + the one-path validator + the grid harness; the server
decided after measuring node `worker_threads` against browser Web Workers; a Paper preset (the
article's 80/100/25 back to 45) AND custom numbers under the nerdknob. **Mine, from the measurement:**
Never above plan on by default with this rule - with it the cheap rule is exact to the dollar where
the rails never cut and within a few percent elsewhere; without it both the cheap and the exact rule
drift and one case in five fails to fund.

- [x] `P132a` presets and the solver: `paper`, `cutTo`, `cfg.presets`, `spendAtCutTo`, `railsRuleTable`
- [x] `P132b` the rule in `resolveSpendTarget`; `prevNetWealth`; identity; the twin; resume
- [x] `P132c` `rbg_playback_harness.js` and `research/RBG_RULE_VALIDATION.md` - the gate, passed
- [x] `P132d` page wiring, README, changelog, version 11.189d, counts 481
- [x] `P132e` `rbg_grid_harness.js` RUN 2026-09-19, report `research/RBG_RULE_THRESHOLDS.md`: every
      risk-based set funds every historical start on all four households (no rule fails 4/5 and
      5/5); under 400 GBM paths the cut level decides the funded share (cut 50: 92-97%, cut 25:
      62-96%) and returning below the target costs 4-27 points more - Paper funds 72% on
      `soft-cap-underfunded` against GK-style's 100%, at a -20% trough against -46%. Bad-path (p10)
      lifetime spending 25-35% higher under every risk-based set than under GK-style. **Defect
      candidate:** `mixed-portfolio-couple`, the cut-50-back-to-55 sets, 1966/1973: single years at
      -70%/-76% - the cut-side landing line extrapolated far below the cut rail; a third solved point
      below the rail would bound it. Open as `P132g` if wanted.
- [x] `P132f` `rails_parallel_bench.js` MEASURED 2026-09-19 (bracket-filler-texas, 12 solved years,
      100 paths, dev box, best of 2): 1 thread 14.25 s; 2: 12.57 s (1.13x); 4: 9.15 s (1.56x);
      8: 7.06 s (2.02x); 16: 4.53 s (3.14x); answers identical at every count. **Splitting by
      solved year caps near 3x however many cores**: the first solved year alone is about a third
      of the work (it simulates every remaining year), and thread startup adds 1-2 s each. Projected
      on the audience's laptops (3.5-6x slower per core): 1 core 50-85 s, 2 cores 44-75 s, 4 cores
      32-55 s - NOT under 15 s, so a Web Worker split does not meet the bar and was not built.
      Also: the job grew from 10.3 s (11.1859, three presets) to 14.2 s with Paper and `cutTo`, +38%.
      **Server decision - the user's call, with these numbers:** a node service on a many-core box
      (same engine files, `worker_threads`) answers the default job in ~4.5 s split by year, and
      ~2 s if pass 1 were split by PATH instead (each thread bisects its own paths' thresholds
      fully, ~2x the runs, near-linear); Python/Flask is not the lever - the engine is ~1 ms/run in
      V8 and a port would be slower unless rewritten vectorized. The costs of a server: hosting
      (the page is static on Pages), CORS, availability, and a second deploy. Without one, the
      rule's auto-solve is a 50-85 s wait on the audience's machines after every plan edit, once.
- [x] `P132h` (2026-09-19, user): rule cuts and raises as milestones (`-ruleMove`); the rails preset
      one sidebar control in view always, panel menu mirrored both ways; `#rails-method` removed
      (always the Monte Carlo tab's market); the two menus at full width; nerdknob rule table in the
      panel. Growth: the table follows the market model's mu (1.63x cutAt spread 4% to 8% early,
      1.07x late), not the spine (about 1%).
- [x] `P132i` (2026-09-19, user's link): the table interpolated ratios across a Social Security
      start between two solves and fired a raise on a rail the plan had not reached; the job now
      hands the table its spine and the rows between solves are built from interpolated dollars at
      each year's own guaranteed income. Columns renamed `ruleSpend`/`ruleAdj`, new `vsPlan%`;
      choosing a rule no longer touches Never above plan. v11.18a0.
- [x] `P132j` (user, 2026-09-20: "Income increased - there should not be a cut") GK-style now
      measures the portfolio's draw (spending net of Social Security and pension) against the
      plan's OWN ratio for the year (`sim.gkShape`, `_gkShapeOf`: the no-rule twin, memoized on the
      plan minus paths). Shipped on main too (verified: main 191da49 cuts 2031 on the user's link),
      so a correction entry. Consequence: on its own assumptions a plan never adjusts; the rule
      acts under Monte Carlo, replay and the Stress Test; Optimize Spend with GK-style equals the
      no-rule answer deterministically. `test.critical` guard on the user's plan. v11.18b2.
      **Decided 2026-09-20 (user: "do them all", on the open question):** GK-style stays the
      market-reacting rule and does NOT cut a plan for failing on its own assumptions; that case
      is the Risk-based rule's. The grid records the price (51% funded on `soft-cap-underfunded`).
- [x] `P132g` closed another way (2026-09-20): beyond the rail the rule holds the rail's own
      spend-to-wealth ratio instead of extrapolating the line (`cutM`/`raiseM`), and a rail within
      5% of the plan's wealth, or a line that would fall with wealth, reads as the ratio through
      the origin. The dollar interpolation across a benefit start had made the two-point line land
      at $0 (six -100% years in the first re-run of the grid); the re-run after the hold has none,
      deepest trough -63% (GK-style).

## P131: Send feedback from the page  *(2026-09-17, user-raised. BUILT v11.1867; live only after the owner's setup)*

User: a feedback mechanism in `retirement_optimizer.html` - type a message, choose whether the full URL
goes with it, optionally a screen capture, delivered securely to an email or a secure site, and
"better NOT to directly expose" the help address.

**Decisions (user, 2026-09-17):** a Cloudflare Worker that emails the owner (the zone and the help
address already run on Cloudflare Email Routing); automatic page capture; the full plan link opt-in,
with a note that a problem is hard to reproduce without it; an optional reply address; and "if there
is something that does NOT compromise privacy, that should be considered" - built as the
settings-and-errors tier, ticked by default. **Mine, in the approved plan:** Turnstile required, so a
`file://` copy cannot send; GA gets the page address without its query; the page's referrer policy
is `strict-origin`. **Mine, during the build:** no honeypot field (Turnstile covers bots, and browser
autofill filling a hidden field would silently drop a real message), and no `REQUIRE_TURNSTILE`
switch (the bot check cannot be turned off, and a missing secret fails closed).

**Facts that shaped it:** a Worker's `send_email` binding reaches only VERIFIED destination
addresses, so the Worker sends to the inbox the help address forwards to, never to the help address
itself. Free on every plan. The address bar never follows the inputs, so the "full URL" is
`buildShareURL()`, not `location.href`.

- [x] `P131a` `feedback.js`: the dialog, built on first open; the pure half exported for node
- [x] `P131b` `OPT_SHARE_PRIVACY` beside `OPT_LONG_TO_SHORT`: safe vs personal share-link keys; a key
      in neither list is withheld
- [x] `P131c` `.feedback-worker/`: `logic.cjs` (every check, the MIME message, `handle()` with
      injected Cloudflare pieces), `index.js`, `wrangler.jsonc`, setup README
- [x] `P131d` `feedback.tests.js`, the fifth node suite (46 after round 2); `EXPECTED`, the hook,
      `.githooks/README.md` and `CLAUDE.md` updated
- [x] `P131e` the page: two buttons, a Documentation section, the privacy sentence, GA `page_location`,
      the referrer policy, `init`, the tier-2 loader, the release entry
- [x] `P131i` round 2 (user, 2026-09-17, six asks): placeholder "What problem are you finding?"; a
      GitHub issue link in the dialog, filled with message, version and browser only, plus the issue
      form `.github/ISSUE_TEMPLATE/feedback.yml` and `config.yml`; "including your numbers" in bold;
      the plan-link note reworded, with a sentence on sending made-up numbers; the state pinned into
      the settings even at its default; and the page no longer scrolls sideways at 375 px (the
      sidebar table's inherited 600 px floor, two chart button rows, the rails method menu, and `.tog`
      buttons that the global phone rule stretched to full width)
- [x] `P131j` the user asked what stops someone flooding the inbox. Added an exact daily cap,
      `DAILY_LIMIT` (50), counted by a `DailyCounter` Durable Object and consulted only after the bot
      check; a full day answers 429 `daily` and the page points to GitHub
- [ ] `P131f` owner setup (`.feedback-worker/README.md`): verified destination, the Turnstile widget and
      its site key in `SITE_KEY`, three secrets, `wrangler deploy`
- [ ] `P131g` a live send from the localhost preview arrives with the screenshot and Reply-To; merge only then
- [ ] `P131h` later, if wanted: the same widget on the other tools, one script tag and an `init` each

## P106: evaluating conversion-based plans  *(2026-09-03, user-raised. PRIORITY UNASSIGNED, by the user's choice)*

**a, b, c, d and f ALL DONE. `P106e` remains deferred engine work.** `P106f` added 2026-09-04.
**TWO CORRECTIONS to already-written reports, 2026-09-04, both found by the user pushing back.**
(1) UNIT ERROR: `run()` deflated net worth but left the Roth balances nominal, so every
`dRoth / -dNW` exchange rate was inflated by the deflator, about 2x. Fixed via each row's own
`inflationFactor`; 101.80:1 -> 50.08:1. Directions and all 16 B/C verdicts unchanged.
(2) FRAMING ERROR: `CONVERSION_VALUE.md` called the reported two-variable comparison a misreading
and decomposed it away. **It was not a misreading** - comparing your pick to the best plan on the
board is the choice a chooser actually makes, and answers a different question from the attribution.
Both now stand side by side, 12x apart. `P106f` measures the choice. Measurement only - no
product change, per groundrule 7. Three reports: `research/CONVERSION_STOP_YEAR.md`,
`research/CONVERSION_VALUE.md`, `research/CONVERSION_VALUE_HOUSEHOLDS.md`.
**The headline: converting pays on `age-gap-ira-heavy-ca` and on every household tested that converts
at all, and it is far cheaper than their own arithmetic suggested** - $49,121, not $1,732,907,
because 92% of what they were weighing was the withdrawal-strategy change rather than the
conversions. The largest single source of the benefit is the widow penalty, and the canonical
scenario is nearly the worst case for seeing it.
Still deliberately NOT in the NOW table: a row there would push the LINE-30 marker down, and the
user chose to leave the priority unassigned on 2026-09-03.

**Canonical scenario: `age-gap-ira-heavy-ca`** in the plan bank. Every headline claim is about it,
and `plans/age-gap-ira-heavy-ca.js` is the only definition of it - read the card there first.
The standing objection to the fixture set that this scenario answers: the 5-6 households were
chosen as knife-edge defaults and may not reflect realistic balances, ages or spend.

### Groundrules

1. **Primary is `age-gap-ira-heavy-ca`.** Generalization is checked on 3-4 deliberately varied
   households (filing status, state, horizon, IRA-to-taxable ratio), reported SEPARATELY and never
   averaged into the headline.
2. **Heirs rate fixed** for ranking, with a sensitivity band reported. If the ordering flips between
   plausible rates, that flip IS the finding.
3. **Spending is FIXED** - a successful plan delivers the required spend or it is a failure. Assert
   equality on every non-GK arm. **GK exception:** guardrails move the spend goal by design, so GK
   arms carry delivered spend as a reported column rather than being excluded or silently compared.
4. **No single-scalar ranking.** Report the frontier, drop dominated arms, express every trade in
   absolute dollars, as a percentage of NW, and against a funding floor (the assets needed to
   deliver the spending plan with margin). Selection stays with the user; the tool's job is to
   eliminate arms nobody would pick and make the surviving trade legible.
5. **Predictions registered before running** and scored as written, never re-aimed.
6. **Equalize, and state what each pair differs in.** The reported comparison moved the withdrawal
   strategy AND the conversion behavior at once; both equalized pairs are needed to attribute a gain.
7. **Deliverable:** one `research/` report named for its subject, a `README.md` row, a findings
   entry. No product change proposed in the same pass as the measurement.

### The metric, replacing `_convSavings` for this study

`_convSavings` is a lifetime-tax difference that exists only on the sweep's own conversion-optimized
rows, so it is both the wrong quantity and a search artifact. The user's definition instead: **more
Roth from the smallest reduction in net worth, with no reduction in spending.** Against the SAME
strategy with conversions off:

| column | note |
|---|---|
| ΔRoth at END and at FIRST DEATH | terminal-only hides the "Roth earlier" half of the goal |
| ΔNW, real after-tax | |
| exchange rate | `ΔRoth / -ΔNW`, reported only when ΔNW < 0 |
| DOMINANT | ΔNW >= 0 and ΔRoth > 0. Listed first, no trade to weigh |
| spend | asserted equal, or reported for GK |
| widow exposure | **OPEN - the one decision not yet made: survivor-year tax, survivor marginal rate, or both** |

**Worked example, on `age-gap-ira-heavy-ca` (2026-09-03).** Ordered CIBR (no conv) -> Reduce 11yrs
with conversions: ΔNW **-$1,732,907**, ΔRoth **+$5,655,337**, ΔTax **-$660,246**, ΔIRA -$3,068,882.
That is **3.26 Roth dollars per dollar of NW given up**, and the give-up is **15.9%** of NW. The user
would take that trade. Limiting conversions to after 2033 costs BOTH (-$25,445 NW, -$49,324 Roth):
**dominated**, and the kind of arm the frontier must drop automatically.
Two things to explain rather than assume: the pair moves two variables, and *less* lifetime tax
alongside *less* net worth is not the usual conversion signature.

**Why the study exists at all.** After-tax NW already prices Roth above IRA via the heirs rate, so an
arm that gains Roth while losing NW is destroying value UNDER THE MODEL'S OWN VALUATION. The user's
willingness to trade is rational only if NW omits something they value. Name and measure the
omissions: **widow penalty** (survivor filing single), **Roth timing** (optionality, sequence
protection), **bucket diversification** (partly priced by `taxflex`). Measuring what NW omits is the
work; trading NW away on faith is not.
Scale matters and the user said so: *"if my assets were smaller, I would be less aggressive."*
Willingness to trade tracks SURPLUS OVER NEED, not wealth, which is why the funding floor is in
rule 4.

### Items

- [x] **P106a - DONE 2026-09-03. NEITHER a defect nor a flat optimum: a MOVING PEAK.**
      *(user, 2026-09-03: "the Stop Conversion year suggested changes the answer. And it seems
      unstable")*. `research/CONVERSION_STOP_YEAR.md`, harness
      `.test_harnesses/stopyear_stability_harness.js`, on the canonical scenario.
      The search is sound - idempotent from any starting stop year (`A3`), deterministic, and the
      curve really is multi-modal so the linear scan is necessary. The optimum is not flat either:
      under any shared heirs rate exactly ONE cutoff sits within 0.1% of best. But the peak
      RELOCATES across 2027-2030 under input changes of 1% or less, and those years differ by **4.5x
      in lifetime conversions and $3.7M in ending Roth**, worth **1.3-4.6% of net worth**.
      **Consequence for the rest of P106: the stop year is a CONTROLLED VARIABLE.** Hold it fixed
      across arms and say what it was fixed at, or report a band and the cost of the band. An arm at
      its own optimal stop year against another arm at its own is two argmaxes a 1% input change
      would move.
      **Second, separable defect found on the way:** `totalNetWealth` discounts the IRA at
      `sim.nominalTaxRate`, that RUN'S OWN final-year marginal rate, so candidates are scored at
      different rates - 34.21% against 26.89% between two peaks, $277,192 of pure valuation against a
      $6,949 margin. The no-heirs-rate default is the only basis that picks 2032; every shared rate
      12-37% picks 2029 head to head. Not yet an item; see the finding.
      **A mechanism was proposed and refuted by its own test** - a shared rate is MORE perturbation-
      sensitive (7 of 11) than the default (3 of 11), so the discount-rate defect is real but is not
      the cause. The sensitivity remains unexplained and is the follow-up candidate.
      Related: `P24` found the Break Even boundary year is NOT the optimal stop year, $662k apart in
      one scenario. Different failure, both live.
- [x] **P106b - DONE 2026-09-03.** `research/CONVERSION_VALUE.md`, harness
      `.test_harnesses/conversion_value_harness.js`. Widow exposure settled by the user the same day:
      **both columns**, survivor-year tax in dollars AND survivor marginal rate.
      **"Conversions off" is AMBIGUOUS and the verdict flips with the baseline.** ROUTING-OFF
      (`convertExcessToRoth:false`, same draw banked in the Brokerage) vs DRAW-OFF
      (`_cfSuppressConversions`, never withdrawn) convert $0 and spend the same, and end $3,848,523
      apart in the IRA. Against the first the user's conversions are DOMINANT (+$484,409 NW AND
      +$5,000,390 Roth); against the second they cost $49,121. **Any conversion claim naming one
      baseline is under-specified.**
      **The reported comparison was 92% strategy, not conversions.** Decomposed: conversion leg
      dRoth $5,000,390 / dNW -$49,121; strategy leg dRoth $0 / dNW -$532,928. So the conversion
      decision alone is **101.80 : 1**, not the 3.26 the combined pair gave, and costs **2.36% of
      surplus over need** ($2,080,465 against a $2,333,535 funding floor).
      **Widow exposure is the strongest result and `B7` broke badly.** Converting more than halves
      survivor-year tax, $708,658 -> $328,198, on a survivor window only 2 years long - 7.7x the NW
      given up. It is INSIDE dNW, not additive to it.
      Also: Ordered CIBR converts $0 with conversions on (draws only what the year needs, no surplus
      to route), so it is a degenerate arm and that is why `B3` broke. `B8` held - the user's arm
      flips DOMINANT between a 24% and a 32% heirs rate.
- [x] **P106c - DONE 2026-09-03. It GENERALIZES, and three predictions broke toward conversions
      being better than expected.** `research/CONVERSION_VALUE_HOUSEHOLDS.md`, harness
      `.test_harnesses/conversion_value_general_harness.js`. Four varied households plus the
      canonical reference row, reported separately, never averaged.
      **Converting pays in every household that converts at all** - 101.8:1, 40.1:1, DOMINANT,
      31.0:1. `C8` was registered to catch a reversal and found none.
      **The widow mechanism is confirmed and scales with the window, and the canonical scenario is
      nearly its WORST case:** 2y saves $380,460; **24y saves $3,227,336** and drops the survivor's
      average marginal 30.0% -> 19.3%, the one household where converting is DOMINANT against both
      baselines. A single filer (no survivor transition at all) still gains 40.1:1, so compressed
      brackets and the widow penalty are SEPARATE, ADDITIVE sources.
      **Two households differ in kind.** IRA-light converts **$0** - "Reduce IRA in 11 Years" drains
      a small IRA into spending and leaves no surplus to route, so there is no conversion program to
      evaluate; a fact about the strategy, not conversions. And the modest household gives up
      **13.16% of surplus over need** against the canonical's 2.36% while giving up FEWER absolute
      dollars - so **quote the cost against surplus, not net worth; they rank households oppositely.**
      `C5` broke (2 of 5, not >=half): the baseline ambiguity appears where the program is a genuine
      trade, not where it is one-sided. The rule survives - naming one baseline is under-specified.
- [x] **P106d - record correction. DONE 2026-09-03.** `P87g` asserted "nothing in the engine converts
      INTO the ceiling on purpose". False, and the user had said so on 2026-08-30; the correction
      reached the report, its index row and the `P92` status block that day but not the three places
      that still stated it as live. Corrected in all three and `P87g` CLOSED: the item itself
      (`task_plan.md`), finding 2b (`findings.md`), and claim 6 under `bracketbasis_harness.js`
      (`research/HARNESSES.md`). Both of its blockers had already landed - `P88` COMPLETE, `P87c`
      SHIPPED v11.16d4 - so nothing was left to build either. Measurements left untouched; only the
      claims drawn from them changed.
- [x] **P106f - DONE 2026-09-04, user-raised.** *("A rational person SHOULD compare the best networth
      plan with any other plan. That's the only way to understand what decreased networth is
      purchasing.")* `research/CONVERSION_FRONTIER.md`, harness
      `.test_harnesses/conversion_frontier_harness.js`. BEST-NW is an argmax over the WHOLE board,
      10 strategies x {conv on, off}.
      **The choice costs 12x what the attribution says**: $582,049 / 4.23:1 against $49,121 / 50.08:1
      on the canonical household. Across five: give-up 2.07%-14.69% of NW at 2.36-32.74 Roth per
      dollar. **Cheapest on the long widowhood** (2.07%, 32.74:1); **a BAD trade on IRA-light**
      (0.50:1, the only sub-1:1 anywhere in P106).
      **`D2` BROKEN: the best-NW plan is NON-converting in all five.** The finer claim survives -
      conversions DO raise NW within a strategy (H2) - they just never reach the top of the board.
      **Only 3 of 10 strategies convert anything**; for the other 7 the on/off rows are identical
      (no surplus to route), which is why converting plans cluster low on a NW ranking: the ranking
      reads WITHDRAWAL behavior, not conversion.
      **`D5` HELD 4/5: net worth is not measuring the stated objective.** Reduce+conv holds the most
      Roth+Brokerage+Cash on the board while ranking 14th of 18 by net worth.
- [x] **P106g - the widow-scoped terminal rate. SHIPPED v11.1733, 2026-09-04.**
      Replaces `sim.nominalTaxRate` (that run's own final-year ordinary marginal) in
      `evaluateYearOutcome`. **The user rejected modeling the heirs' own rate and was right**: heirs
      are plural, with different filing statuses, in different states, projected 5-30 years out, so
      that target is at least as volatile and its noise is invisible. A trailing average keeps the
      problem self-contained and uses only what the model knows.
      Agreed spec: **effective rate averaged over the trailing years sharing the TERMINAL FILING
      STATUS** (min 2; fall back to the trailing 3 calendar years if fewer exist).
      Measured on the canonical household: last-1 34.21%/26.89% (gap 7.32pp) -> last-3 calendar
      29.58%/26.29% (3.29pp) -> **single-filer-only 34.04%/30.94% (3.10pp)**. The flat last-3
      straddles the death and blends a 17-20% MFJ year into an estate a single filer will hold.
      **Also agreed: report the MAX over the same window as the upper edge of a band**, since that is
      closer to what heirs may face. Measured, max nearly collapses the arm gap (34.21% vs 34.98%,
      0.77pp), so it is a conservative BOUND, not a point estimate - it discards the plan-specific
      signal the average keeps. Default = average, band = [average, max].
      **Do NOT expect this to steady the stop year.** `P106a` measured a shared rate as MORE
      perturbation-sensitive, 7 of 11 against 3 of 11.
      **BUILT AS SPECIFIED, and the prediction above was right about the count and wrong about the
      outcome.** `terminalIRARateFromLog()` + a delta applied to the TERMINAL row only, inside the
      existing `!_cfRun` guard after the 1014 step-up - both of that block's documented placement
      constraints apply here for the same reasons. Per-year rows keep their own marginal, because a
      per-year series is a statement about that year, not about the estate.
      **What it fixed on the canonical household:** the two-peak bistability is GONE (curve now
      UNIMODAL, was 2 maxima), the default now picks 2029 and so agrees with every explicit heirs
      rate 12-37% where it was previously the sole dissenter at 2032, and the largest spend-goal move
      fell 3 years -> 1 year. `A4` and `A7` both broke in the good direction.
      **What it did not fix, stated plainly:** the answer still moves, in 8 of 11 perturbations
      against 3 of 11 before. The moves are ADJACENT (2029->2030) rather than three years wide, so a
      bare count reads an improvement as a regression - `research/CONVERSION_STOP_YEAR.md` section
      "What P106g changed" carries both numbers and section 9 of the harness no longer prints a
      verdict, because the default is now itself a smoothed rate and the comparison is uncontrolled.
      Band fields on the terminal row: `-termIRARate`, `-termIRARateMax`, `-termIRARateYears`,
      `-termIRARateBasis`, `-totalNetWealthAtFinalYearRate`, `-totalNetWealthAtMaxRate`. Max is
      reported, never applied.
      **MARGINAL not effective**, deliberately: an IRA withdrawal is an ordinary dollar, and an
      effective tax/income ratio would mix in cap-gains tax and the untaxed SS share. The two agree
      within ~1pp on the reference household, so it is chosen for kind rather than for level.
      Two tests added (417 total): a synthetic-log unit test pinning the WINDOW RULE, and the GK
      golden re-derived (+$4,744 on finalNW; spend and tax unchanged to the cent, guardrail count
      still 3 - the signature of a valuation change).
- [ ] **P106e (deferred, engine work)** - the hybrid the user floated: route surplus across Cash /
      Brokerage / Roth instead of all-Roth. Does not exist today; out of the first measurement.

**Landmines that constrain interpretation** - any of these can invalidate a conversion result:
`P28j` (the intra-year timing rule is on the wrong side about nine times in ten), `P85` (converting
earlier still wins 353/499 but the RMD reasoning behind it broke, 124 counterexamples), `P106a`/`P24`
(the stop year), `P100` (the ranking/selection defect).

**Out of scope for the first pass:** a flat $100k/yr conversion is a candidate ARM, not a strategy;
shaped policies belong in the grid. No product changes.

## P117: the RMD table is Uniform Lifetime only, and an age-gapped couple is owed a different one  *(NEW 2026-09-11, user-raised, O3)*

`RMD_TABLE` in `taxengine.js` is the **Uniform Lifetime Table** and nothing else. The IRS requires
the **Joint Life and Last Survivor Table** instead when the sole beneficiary of the account is a
spouse **more than ten years younger**, and its divisors are larger, so the required distribution is
smaller.

**Direction, and why it reaches the tool's headline answer.** Too small a divisor means too large an
RMD, which means too much forced ordinary income, too much tax, and too much IRMAA - and therefore
an **overstated case for Roth conversions**, which is the question this tool exists to answer. The
error is not a rounding one for a household with a wide age gap, and it runs for decades.

**The blocker is not the arithmetic, it is the input that does not exist.** The >10-year rule applies
only while the spouse is the **sole beneficiary for the entire year**. This tool has no beneficiary
field. Adding the table without one silently assumes sole-spouse beneficiary for every plan that
happens to have a wide age gap. That is a design decision to take deliberately, not a consequence to
discover later.

`age-gap-ira-heavy-ca` is in the plan bank and is the household this is measured on.

### Items

- [x] `P117a` Caveat first, and it can ship alone: the README **Limitations** list and the RMD help
      text say that only the Uniform Lifetime Table is used, that an age-gapped couple entitled to
      the Joint Life table has its RMDs **overstated**, and that this in turn overstates the case
      for converting. **SHIPPED v11.17f4.**
- [ ] `P117b` Decide the beneficiary question: a checkbox ("spouse is the sole beneficiary"), an
      automatic assumption, or a nerdknob. Write the decision down before building.
- [ ] `P117c` Add the Joint Life and Last Survivor divisors. It is a two-dimensional table (owner
      age x spouse age), unlike the one-dimensional table in place, so `getRMDPercentage` grows a
      spouse-age argument and every caller has to pass it.
- [ ] `P117d` Gate: >10 years younger AND sole beneficiary AND both alive. On the first death the
      IRA merges to the survivor (`optimizer_core.js`, the spousal-inheritance block) and the
      survivor returns to Uniform Lifetime; check that transition explicitly, it is the easy one to
      get wrong.
- [ ] `P117e` MEASURE what it is worth across the age gap, on `age-gap-ira-heavy-ca` and a widened
      variant. The one number the caveat cannot state today is the size.
- [ ] `P117f` Tests: the divisor is larger than Uniform Lifetime at a 15-year gap; a 10-year gap is
      NOT eligible (the rule is *more than* ten); the survivor reverts after the first death.

## P118: state capital gains are taxed at the ordinary rate, and five states are wrong for it  *(NEW 2026-09-11, user-raised, O3. Caveats SHIPPED v11.17f4)*

`calculateTaxes` puts `capGains` into `stateAGI` and takes `stateCapGainsTax` as the difference
between the ordinary tax with and without it (`taxengine.js`, the state-AGI block). So every state
taxes a realized gain at its full ordinary rate. Five of the modeled states do not work that way.

| state | actual treatment | direction of the tool's error |
|---|---|---|
| South Carolina | 44% deduction on net long-term gains | overstates state tax |
| Wisconsin | 30% exclusion (60% qualifying farm assets) | overstates state tax |
| North Dakota | up to a 40% deduction | overstates state tax |
| Montana | reduced long-term rates below the ordinary top rate | overstates state tax |
| Washington | **7%** above a ~$278,000 standard deduction (2025, indexed), **9.9%** above $1,000,000; retirement accounts and real estate exempt | **understates** state tax |

Washington is the one that runs the other way, and it is the one this tool treats as a pure no-tax
state (`NO_TAX_SHELL`). Only realized **Brokerage** gains are reachable by it: IRA, Roth and pension
withdrawals are exempt by statute, so the exposure is exactly the account this tool harvests from.

**`P118a` is DONE** - all five carry a `NOTE` beside the state selector and a README limitation, as
of v11.17f4. What remains is modeling, and it is worth knowing the cost before committing to it.

**2026-12-10:** South Carolina, Wisconsin, North Dakota and Montana are planned as `P142f`.
Washington (`P118c`) and the sweep (`P118d`) stay here.

### Items

- [x] `P118a` Caveats in the five `NOTE` fields and the README Limitations list. **SHIPPED v11.17f4.**
- [ ] `P118b` Decide the data shape. A per-state `capGains` descriptor - `{mode: 'deduction'|'exclusion'|'rate'|'separate', value}` - is the smallest thing that covers all five, and Washington needs a `separate` mode with its own deduction and two-tier rate because it is not an income tax at all.
- [ ] `P118c` Washington specifically: a separate tax on Brokerage gains only, with the retirement-account and real-estate exemptions honored, and its own standard deduction indexed.
- [ ] `P118d` Sweep the other 33 modeled states for the same class of divergence before calling this closed. Five were found by reading four; the rest were not checked. **Widen the sweep beyond capital gains:** `P121f` found Colorado's Social Security treatment wrong by the same method, so the audit is "what does this state actually do to a retiree's income", not "what does it do to gains".
- [ ] `P118e` Tests pinning each of the five against a hand-computed figure, and a guard that a state with no `capGains` descriptor still taxes gains at the ordinary rate.

## P119: local income taxes reach a retiree's investment income and are not modeled  *(NEW 2026-09-11, user-raised, O3)*

**SUPERSEDED 2026-12-10 by `P142b`/`P142c`.** The user now prefers no new input: Maryland (and
Indiana) get a built-in weighted average rate, and Ohio and city taxes are out of scope. The input
box proposed below is not scheduled. A single city checkbox, a narrower idea, is asked about in `P143`.

Ten modeled states already carry a `NOTE` saying their local income taxes are excluded and that
total tax is therefore **understated**: Maryland (every county, 2.25-3.3%), Indiana (all 92
counties), New York City and Yonkers (~3.08-3.88%), Ohio school districts, Portland Metro and
Multnomah County, Philadelphia's School Income Tax, about two dozen Michigan cities, Iowa school
surtaxes, Nebraska, Pennsylvania. For a Maryland or Indiana resident this is not a rounding error,
and it is **documented but not modeled** - the worst of both, because the reader is told it is wrong
and given no way to correct it.

**The user's proposal, and the right scope:** a flat local rate the user enters, applied to income.
That fits MD, IN, NYC/Yonkers and the Ohio school districts, which all levy on a broad base.

**It does NOT fit two of them, and the phase must say so rather than pretend:**

- **Portland Metro / Multnomah** are threshold-triggered ($125k single / $200k joint), so a flat
  rate applied to all income overstates them at low income.
- **Philadelphia's School Income Tax** reaches dividends and some interest only, never retirement
  distributions or capital gains, so a flat rate on everything badly overstates it.

A flat rate on the state taxable base, entered by the user with the state's own `NOTE` quoting the
usual range, is honest and useful. Modeling each jurisdiction is not in scope and should be refused
explicitly if it comes up.

### Items

- [ ] `P119a` One input: local income tax rate, blank meaning none. Default blank, so no existing plan moves.
- [ ] `P119b` Apply to the state taxable base, after state deductions and exemptions, before credits. Decide and document whether the local tax is itself deductible anywhere (it rides the SALT cap federally, which the engine already models).
- [ ] `P119c` Each affected state's `NOTE` names its usual range so the user has a figure to type. The `NOTE` text already carries the numbers; it just has to point at the new input.
- [ ] `P119d` Say plainly in the README that the flat rate cannot express Portland's threshold or Philadelphia's dividend-only base, and which direction each is wrong in.
- [ ] `P119e` Tests: blank is inert; a rate on a no-income-tax state still applies (Tennessee has no state tax and local taxes are still possible in principle - decide and pin the answer).

## P120: no estate tax, federal or state, and the state thresholds are reachable  *(NEW 2026-09-11, user-raised, O3)*

Nothing in the engine models an estate tax. The terminal row values the estate and stops.

**Why it matters here specifically, and not only for the very rich.** Oregon's exemption is **$1M**
and Massachusetts' **$2M**, and **neither is indexed**, against a *nominal* terminal wealth thirty
years out. The plan bank routinely ends between $2M and $26M. The federal exemption is $15M per
person and made permanent by OBBBA, so for this audience the STATE tax is the one that binds.

**Massachusetts is a cliff, not a bump,** and that is a shape this engine already knows how to think
about: crossing $2M taxes the ENTIRE estate, not the excess. It belongs with the ACA and IRMAA
cliffs, not with a bracket. More to the point for this tool's central question: **a Roth
conversion shrinks the taxable estate by the tax it pays.** A tool that ignores estate tax
**understates the case for converting** for a resident of those states, which is the opposite of the
`P117` error and lands on the same decision.

**Scope that keeps this cheap:** it is a TERMINAL-ROW calculation, not a per-year one. One threshold
and one rate schedule per state, applied once, at the second death, after the basis step-up that
already runs there.

### Items

- [ ] `P120a` Federal: $15M per person (OBBBA, permanent), portability between spouses, 40% rate. Re-confirm the figure and its indexing against statute before writing it into `TAXData`; it belongs beside the existing OBBBA constants.
- [ ] `P120b` State thresholds and schedules for the states that levy one. Oregon and Massachusetts are NOT indexed, which is what makes them bite over a long horizon; record indexed-or-not per state as a field, the way `INFLATION_INDEXED` already is. Record cliff-versus-marginal per state too, or Massachusetts will be modeled wrong.
- [ ] `P120c` Apply on the terminal row, after the `IRC 1014` step-up, and show it as its own line rather than folding it into tax.
- [ ] `P120d` Decide what the estate tax does to the comparison metrics (`totalNetWealth`, Break Even, the Optimizer objectives). It is a real reduction in what heirs receive, so it belongs in an after-tax legacy figure, but changing `totalNetWealth` moves every ranking in the tool. Decide before building.
- [ ] `P120e` MEASURE which bank households would owe anything, in which states. If the answer is "almost none", that is a finding worth writing down and the phase can stop at the caveat.

## P121: thirteen states are unmodeled, and the stated reason is not the whole reason  *(NEW 2026-09-11, user-raised, O3)*

Unmodeled: **AR, DE, HI, KS, LA, MO, NJ, NM, OK, RI, UT, VT, WV.** Thirty-eight states plus DC are
modeled.

The README says the excluded ones are those with "weirdness (e.g. those that tax social security)".
That is **not sufficient as a reason** - the engine already has an `SSTaxation` field and Connecticut
uses it at `0.25` - and it is also **not the whole reason**, which is the correction the user made:
several of the thirteen carry preferential capital-gains treatment, retirement-account exemptions and
other structure on top of taxing Social Security. `P118` is the same class of problem inside the
states that ARE modeled, so the two phases share a data shape and should not invent two.

Two of the thirteen, **Louisiana and New Mexico**, are community-property states, which is a
`BasisStepUp` question as well as a bracket one - the README already flags that treating them as
common law would understate their terminal wealth.

### Items

- [x] `P121a` Replace the README's "they tax social security" line with the real reason, state by state. A reader who lives in one of the thirteen currently cannot tell whether their state is hard or merely unfinished. **SHIPPED v11.17f4.**
- [ ] `P121b` Enumerate what each of the thirteen actually needs: brackets, Social Security treatment, retirement-income exclusions, capital-gains treatment, community property. Expect the `P118` descriptor to cover the gains column.
- [ ] `P121c` Add them in whatever order the enumeration says is cheapest, not alphabetically. Some may be a bracket table and nothing else.
- [ ] `P121d` `BasisStepUp: 1.00` for Louisiana and New Mexico when they land, with the community-property note the README already promises.
- [ ] `P121e` A test that every state in the dropdown has the fields the engine reads, so a half-added state cannot ship.
- [ ] `P121f` **A MODELED state is wrong too, found while writing `P121a`.** Colorado carries `SSTaxation: 0`, which is right from age 65, where its Social Security subtraction is unlimited. From 55 to 64 the full subtraction applies only below $75,000 AGI single / $95,000 joint and is capped at $20,000 above that, so the engine **understates** Colorado tax for a 55-64 retiree over the limit. Plans here routinely start at 60, so those years are real. Caveated in the `NOTE` as of v11.17f4; the fix needs an age-and-AGI-conditional `SSTaxation`, which no state has today.

## P122: a realized loss is written off instead of netted against a gain  *(NEW 2026-09-11, user-raised, O3)*

`clampBrokerageBasis` (`optimizer_core.js`) enforces `BrokerageBasis <= Brokerage` and writes the
excess basis down on the spot. Its own comment is accurate about the consequence: the engine models
no capital-loss carryforward, so a plan that dips and recovers is taxed on the whole recovery. The
error can only ever **overstate** tax, never understate it.

**The user's scoping, and it is the right one:** the $3,000-a-year ordinary offset and an indefinite
carryforward are a lot of machinery for a modeled household with no lots. **Netting a realized loss
against a realized gain within the same year** is the part that is both defensible and cheap, and it
is where most of the value sits.

**What has to be settled first:** the engine has no realized-loss concept at all. A withdrawal from
an underwater Brokerage account is currently priced at zero gain, not at a negative one. So this is
not "add a carryforward" - it is "decide whether a sale below basis realizes a loss", and only then
what may be done with it.

**Where it bites:** Monte Carlo, where down years are the point. A deterministic run at a positive
growth rate never reaches this code.

### Items

- [x] `P122a` Caveat: the README Limitations list already covers the absence of a carryforward under the cost-basis item. Make it a limitation in its own right, since it is a separate mechanism, and state the overstates-tax direction. **SHIPPED v11.17f4.**
- [ ] `P122b` Decide whether a Brokerage sale below basis realizes a loss in this model, and write the decision down. Everything else depends on it.
- [ ] `P122c` Same-year netting only: a realized loss offsets realized gains in that year, floored at zero net gain. No carry, no ordinary offset.
- [ ] `P122d` MEASURE in Monte Carlo across the bank. If the effect is inside the noise of a 500-path run, say so and stop.
- [ ] `P122e` A "no free money" test in the existing family: netting may reduce tax owed but may never increase wealth beyond what the gain itself was worth.

## P123: inflation-protected securities and other asset types the model cannot express  *(NEW 2026-09-11, user-raised, O3)*

The tool holds Brokerage as one balance, one basis and one dividend rate. It cannot say what an asset
IS.

**TIPS is the case worth building, and it needs no lot tracking** - which is what separates it from
the lot-selection limit the README already documents and which the user ruled out as high-maintenance.
The inflation accrual on a Treasury Inflation-Protected Security is **taxed as ordinary income in the
year it accrues, with no cash paid until maturity**. That is phantom income: a real tax bill against
money the household cannot spend, and it is the whole reason TIPS are usually held in an IRA. This
tool cannot represent either the phantom income or the reason.

**Tax-exempt and municipal funds are explicitly OUT of scope** - the user excluded them at the top of
this review, and the README already carries a full limitation for them.

### Items

- [x] `P123a` Caveat: the README says what the tool cannot express about asset types, naming TIPS phantom income specifically and the direction (a plan holding TIPS in a taxable account has its tax **understated**). **SHIPPED v11.17f4.**
- [ ] `P123b` Decide whether an asset TYPE is a first-class concept or whether TIPS is a single flag on the Brokerage account. The second is much cheaper and probably sufficient.
- [ ] `P123c` Model the accrual as ordinary income with no cash flow, so the tax is funded by a withdrawal from somewhere else.
- [ ] `P123d` MEASURE whether it changes any decision, or only the arithmetic. The interesting output is whether the tool can now show the IRA-versus-taxable placement argument.

## P124: a plan that moves state partway through  *(NEW 2026-09-11, user-raised, O3)*

No relocation year exists. One state applies for the whole plan. Retiring in California and moving to
Nevada is an ordinary plan and a large tax question, and the tool cannot express it.

**The user's workaround is real and should be documented before it is automated:** run the plan in
state A, stop it at the move year, and start a second plan in state B from the first one's balances.

**Two things do not survive that handoff, and one of them is silent:**

- `BrokerageBasis` **is** a user input, so it can be carried by hand - but only if the user knows to
  read the final year's Basis column and retype it. Nobody is told this.
- `magiHistory` is **not** an input and cannot be carried at all. IRMAA is charged on MAGI from two
  years earlier, and plan B seeds its history from its own first year, so the survivor plan's first
  two years get the surcharge wrong with nothing on screen to say so.

### Items

- [x] `P124a` Document the two-plan workflow in the README, including the Basis retype and the two-year IRMAA warning. This is the whole deliverable if nothing else is built. **SHIPPED v11.17f4.**
- [ ] `P124b` Decide whether a move year is worth a first-class input, given that the workaround exists and that a move changes filing-status-independent things (brackets, Social Security treatment, `BasisStepUp` community property) all at once.
- [ ] `P124c` If built: a move year and a destination state. The `BasisStepUp` fraction is the subtle one - it is decided by the state of residence **at the death**, not at the move.
- [ ] `P124d` Carry `magiHistory` across the boundary, or the feature reproduces the workaround's own defect with more confidence behind it.

## P125: two caveats with no build behind them  *(NEW 2026-09-11, user-raised, O3)*

Both were settled during the 2026-09-11 accuracy review as **documentation, not code**. They are
here so they are not lost; neither should grow an implementation.

**Ordinary dividends are not tracked.** Every Brokerage dividend is passed to the tax engine as
`qualifiedDiv` (14 call sites in `optimizer_core.js`); `ordDivInterest` is never passed at
all and defaults to zero, with cash interest correctly riding in through `earnedIncome` instead. So
all dividend income is priced at long-term capital-gains rates. A household holding bond funds,
REITs, short-held positions or foreign funds has its tax **understated**. The user's ruling: a
"fraction of dividends" input is fake precision without a real portfolio behind it, so the fix is to
**say so**, not to add a slider.

**The ACA subsidy is a constraint, never a dollar.** There is no premium, no premium tax credit and
no applicable-percentage table anywhere in the repo. The FPL cap is enforced as a hard ceiling and a
breach is reported untenable. The tool can show what staying under the cap COSTS and not what it
BUYS. The user's ruling: premiums are state-specific and volatile and should not be modeled. The
**ceiling stays** - the FPL threshold is federal and uniform, it is what serves pre-Medicare
retirees, and dropping it would discard the `P87` ACA-MAGI correction. The README already says this
at the ACA strategy section; it is not in the Limitations list, where a reader looking for what the
tool cannot do will actually look.

### Items

- [x] `P125a` README Limitations: ordinary dividends are not tracked, all dividend income is priced at long-term capital-gains rates, tax is **understated** for anyone holding bond funds, REITs or foreign funds. **SHIPPED v11.17f4.**
- [x] `P125b` README Limitations: the ACA subsidy itself is not modeled, only the income ceiling - lift the existing sentence from the ACA strategy section so it appears where limitations are listed. **SHIPPED v11.17f4.**
- [ ] `P125c` Neither item grows code. If a future session proposes a qualified-dividend fraction or an ACA premium model, this phase is the record that both were considered and declined, and why.

## P126: Guyton-Klinger as a spending control that works with any withdrawal strategy  *(NEW 2026-09-13, user-raised, O1)*

**The user's case, in substance:** Guyton-Klinger is not a withdrawal strategy. It decides how much to
SPEND each year, not which accounts the money comes from, so it belongs beside the spend goal as a
"Guardrails" control that any withdrawal strategy can use. A plan saved with the Guyton-Klinger
strategy should load with the Guardrails control on, and a withdrawal strategy still to be decided.

### Evaluation - sound, and much cheaper than it looks, because the engine already works this way

- **The rule is already separable.** `P103b5b` added `spendRule: 'gk'`, which runs the guardrail
  adjustment under ANY strategy; `_usesGKSpendRule(inputs)` is `strategy === 'gk' || spendRule === 'gk'`.
  The Monte Carlo research ran exactly that combination, and it is the O0 finding in the NOW table:
  guardrail spending over a bracket-fill draw won 12 of 18 mode-cells at 95-100% survival.
- **`strategy: 'gk'` has no draw of its own.** There is no `'gk'` case in the withdrawal dispatch, so it
  falls through to the baseline branch, which the engine's own comment records as **bit-identical to
  Proportional at 0% boost, verified across 15 cells on every log field**. So a saved GK plan can
  migrate with its numbers unchanged: `{strategy: 'gk'}` becomes
  `{strategy: 'propwd', propWithdraw: 0, spendRule: 'gk'}`. "A withdrawal strategy to be decided" has
  a lossless default, which turns the choice from a forced change into a recommendation.
- **The cost is in the surface, not the engine.** Every place below keys on `strategy === 'gk'` today:
  - UI: the `gk` option in `#strategy`; the Guard % / Adjust % panel `#ui-gk`, nerdknob-gated today,
    becomes a visible control beside After-Tax Spend and Spend Delta; share-link keys `gkg`/`gka`
    exist, and the rule needs its own key.
  - Optimizer: `buildStrategyFamilies` pushes one Guyton-Klinger family row.
  - `gkSpendStable` (used by optimizeSpend, optimizeConversionAmount, bestTimeLimitedConversion) checks
    `overrides.strategy !== 'gk'` and must check the rule.
  - `IRA_GOAL_BLIND_STRATEGIES` lists `'gk'`; IRA Goal relevance must follow the DRAW strategy.
  - The `gkSpend` / `gkAdj` log columns appear only when `strategy === 'gk'`.
  - `scheduleOptionsForRun` picks `gapFill` by `strategy === 'fixed' || 'gk'`; with the rule on
    `propwd` it would pick `cascade`, so schedule replay has to be checked for migrated plans.
  - Monte Carlo: `mc_tab.js` branches on `v.strategy === 'gk'`.
  - Tests: 18 core tests build `strategy: 'gk'` (2 already use `spendRule`); the `sweep_golden`
    enumerations include the GK family and will change deliberately.
  - Docs: the How to Use "Guyton-Klinger Guardrails" strategy paragraph, added in 11.1807, and the
    Optimize for "Maximum Spending" note both describe GK as a strategy.

### The two decisions this phase exists to take

1. **The Optimizer's shape.** Either apply the user's Guardrails setting to every family row (no extra
   rows; the table then compares draws under the spending rule the user chose), or sweep fixed spend
   against guardrails as a dimension (every family twice - the run-time cost `P34` exists to control
   on the audience's slow machines). The first is the smaller change and matches "a control"; the
   second is what would reproduce the `P103` finding inside the page.
2. **The draw a migrated plan is offered.** Proportional 0% reproduces it exactly. Bracket fill is what
   the research favors. Recommended: migrate losslessly to Proportional 0%, and let the load report on
   the Import/Export tab say so and suggest trying bracket fill, rather than moving a saved plan's
   numbers on load.

### Risks worth measuring before shipping

- Guardrails over a non-proportional draw have been measured only in the research Monte Carlo runs
  (`P103`), never in the deterministic single-plan view a user reads.
- `gkSpendStable`'s stability floor was tuned against the proportional draw.
- Spend Delta % and guardrails both move the spend goal; decide whether both may be on at once.

### Items

- [x] `P126a` **DONE 2026-09-13, three user decisions:** (1) REVISED 2026-09-14 after seeing the table:
      "Do NOT sweep guardrail on/off" - every row follows the switch, and only the user's own plan is run
      both ways (`planRuleTwin`), in the Optimizer table and in Monte Carlo's Compare All; (2) a saved GK plan loads as Proportional 0% +
      Guardrails, the same numbers, with the load report suggesting Fill Bracket; (3) Guard % and Adjust %
      stay nerdknob-only, the switch is visible to everyone. Spend Delta and Guardrails may both be on.
- [x] `P126b` **DONE.** The engine has no `'gk'` strategy: `_usesGKSpendRule` is the rule alone, and
      `simulate()` and each Monte Carlo variation throw on a name the dispatch does not know. Identity
      measured before and after: 20 households x 4 variants, deterministic, `optimizeSpend`,
      `optimizeConversionAmount` and every path of all four MC modes - **560 of 560 records identical,
      no field excluded.** Load folds in `loadFromURL`, `applyScenario` and `commitScenario`.
- [x] `P126c` **DONE and browser-verified**: the Guardrails switch under Spend Delta, a sentence
      stating the rule in force, the band and step behind the nerdknob, the strategy option removed.
- [x] `P126d` **REWORKED 2026-09-14 (user).** No row is swept both ways: rows follow the switch, and the
      Optimizer and `withCurrentPlan()` each add the plan's rule twin. **Compare All now runs exactly the
      Optimizer's enumeration** (user: "not more, not less") - `MC_GRIDS` deleted, both callers build from
      `buildStrategyFamilies(base, sweepOptions(base, flags))`, pinned by a parity test under every page
      flag. "My Plan Only" and the stress pass now run the plan as configured - a matching swept row only
      lends its labels - which fixes a shipped loss of the Extra Conversion there. Page defaults: Compare
      All 156 -> 122 variations plus the twin, 8.1 -> 6.5 s at 50 paths in node. MC golden regenerated
      (390 rows), the Optimizer golden recaptured (122 / 154 / 174 / 142 rows), browser-verified, badge
      "All 1020 tests passed".
- [x] `P126e` **DONE.** How to Use, README, ExperimentalFeatures, ARCHITECTURE section 3a and the
      changelog (11.1823), revised 2026-09-14 for the new sweep, My Plan Only and the savings wording
      (`P126g`, `P126h`). Not yet committed.
- [ ] `P126f` **OPEN, known, and shipped as is (user, 2026-09-13: "Ship as it is").** The stability floor
      was tuned when the rule could only draw Proportional 0%. Measured over 17 viable households x 5
      draws: under Fill Bracket 24% and Ordered CBIR it rejects the plan's OWN spend in 2 households each
      (Proportional 0%: none) - the rule cut real spending three times, to 72.9% of year 1 - so those
      Guardrails rows get no Optimize Spend suggestion. In `ira-heavy-couple` under Fill Bracket 24% it also
      rejects converting nothing, so `optimizeConversionAmount` picks $25,000/yr, which ends $96,275 poorer
      and spends $7,445 less than $0. The fix, if taken: keep $0 admissible and floor only the added
      conversions. Detail under findings.md "P126 - the stability floor across draws".
- [x] `P126g` **DONE 2026-09-14 (user): My Plan Only runs the plan both ways** - "TWO runs: one with
      guardrails on, one with guardrails off", shown as a two-row table like Compare All.
      `planScopeVariations()` is the plan as configured, named with its own setting, plus
      `ruleTwinVariation()`; the stress pass and the teaching demo still run the plan alone. The twin
      shares the plan's family color, so the chart gives it the first unused one (`_mcTwinIdx`, which
      also covers a checked twin in Compare All). Browser, default plan: 79.0% off / 100.0% on, and the
      two rows swap exactly when the switch flips. In-page test `myPlanOnlyRunsThePlanBothWays`.
- [x] `P126h` **DONE 2026-09-14 (user): Guardrails described by savings, never a withdrawal rate** - "the
      user doesn't manage or configure the withdrawal rate". Switch tooltip, the sentence under it, the
      band and step tooltips, How to Use, the Optimizer legend, README and the changelog: the first year
      sets the safe level (what you spend per dollar saved), and spending is cut when it is more than the
      band above the safe level for the savings you have. That is the engine's
      `spend / portfolio > IWR x (1 + g)` multiplied through by the portfolio. The Compare All parity
      line left the changelog: nobody expected the two tabs to differ, so it is not news.

## P127: the spending-shape ceiling on the Guardrails rule  *(2026-09-15, user-raised. a-g BUILT v11.1854; MERGED in PRs #227 and #229)*

Recorded here because the ID is already in shipped code comments (`optimizer_core.js`, the
`gkShapeCeiling` block in `resolveSpendTarget` and the `sameStrategySelection` note) and in
`research/RISK_BASED_GUARDRAILS.md` section 7. An ID that lives in the code and nowhere in this file
is the drift this file exists to prevent.

**What it is.** `gkShapeCeiling`, an engine input, default **off**: hold the rule's goal at the plan's
own spending shape - the year-0 goal carried forward by Spend Delta and CPI - so the rule can undo its
own cuts but never spend above what the household asked for. Only a prosperity raise can breach the
shape, so it is a ceiling and not a band. Three tests pin the contract.

**Measured** (report section 7b): where it binds it is expensive - `bracket-filler-texas` gives up
16.4% of lifetime real spending for 15.0% more ending wealth, 18 of 33 years clamped;
`long-widowhood` 9.3% for 12.7%. On the shock path it takes at most 2.3%, and a household the rule
never raises is identical to the cent.

### User decisions, 2026-09-16 (asked in session: "ask me which changes to make for P127")

- **Adopt three published rules**: the inflation-freeze test reads the PORTFOLIO's return, the
  capital-preservation cut is suspended in the plan's **last 8 years** (the user's number - the
  paper says 15), and the inflation raise is capped at **6%**.
- **Do NOT switch the rate the rule tests** to portfolio withdrawals (it would fire on the hatchet).
- **The ceiling reaches the page as a nerdknob switch, default off.**
- **Fix both search-filter faults**: judge against the planned path (`P127b`), and keep $0 conversion
  admissible (`P126f`).

- [x] `P127a` the ceiling as a nerdknob switch (default off) beside Guard % / Adj %, in the share URL
      and the saved plan (it changes numbers). **Prerequisite:** `P127b`. DONE: `#gkShapeCeiling`
      "Never above plan", URL key `gsc`, `applyScenario` defaults an absent key to off, the Optimizer
      row load restores it, the Guardrails sentence names it when on (a link can switch it on for a
      reader without the knob). Browser-verified: drawn 44 x 24, label click toggles it.
- [x] `P127b` `gkSpendStable` (`optimizer_core.js:5261`) compares the run's minimum real spend against
      its **year-0** value, and `spendGoal` carries Spend Delta - so the filter cannot tell a planned
      decline from a rule-driven slash. A -1%/year shape breaches the floor by year 23 unaided, and on
      `mixed-portfolio-couple` at -1% `optimizeSpend` returns NO viable spend where the same plan
      without Guardrails returns $271,705. The fix is one line - compare against the shape,
      `spend0 x (1 + spendChange)^y` - but it moves what the Optimizer's spend and conversion searches
      return, so it is a decision about search behavior, not a repair. **User: do it.**
- [x] `P127c` the inflation freeze reads the portfolio's total return (balance-weighted account
      returns at the start of the year, dividends and cash yield included), not the equity return.
- [x] `P127d` no capital-preservation cut in the plan's last 8 years (`GK_NO_CUT_FINAL_YEARS`),
      labelled `no-cut`. **Moves Optimize Spend**: the suite's GK fixture went $64,829 -> $78,687 (its
      late cuts had been what the floor rejected); that test now asserts the ceiling spend is
      floor-rejected instead of a 90% margin.
- [x] `P127e` the inflation raise capped at 6% (`GK_CPI_RAISE_CAP`), labelled `CPI≤6%`; the shape
      keeps full CPI.
- [x] `P127f` (= `P126f`) $0 is always an admissible conversion amount; the floor applies to the
      positive amounts only (`optimizeConversionAmount`, `_conversionHelpsAtRate`).
- [x] `P127g` README's caveat (now "two places"), the switch tooltip, the sentence under it, the
      gkAdj column help, the research report (sections 6-7 and the re-run note) and the changelog.

## P128: risk-based guardrails drawn on the live charts  *(2026-09-16, user-raised. a-g BUILT v11.1854; MERGED in PR #229)*

**The user's case, in substance:** compute the risk-based (probability-of-success) guardrails against
the live plan, plot them on the charts, and **report what the computation cost** - "to help me
determine how slow / fast the change can be made". Nerdknob-gated: a calibration instrument first, a
product feature second. Planned 2026-09-16; the build is a later session's work.

### Why it is worth building

`research/RISK_BASED_GUARDRAILS.md` section 1 priced ONE point in time at ~9,200 engine runs, 9-20
seconds, and showed the four-step recipe runs on this engine unchanged. What nobody has measured is
the thing a user would actually look at: rails move as the horizon shortens, so a PICTURE of them
costs a solve per plan year. This phase is that measurement, shaped as a usable instrument.

### The three presets - published parameter sets, not tuning choices

Each is target probability of success / raise at / cut at. A triggered adjustment resets spending to
the target.

| preset | target | raise | cut | source |
|---|---|---|---|---|
| **Tight** | 95% | 99% | 80% | Tharp, *Using Probability-Of-Success-Driven Guardrails To Manage Safe Retirement Spending*, Kitces.com. Worked example: $1M portfolio, $6,800/month; cut to $6,500 at ~$800k, raise to $7,100 at ~$1.1M |
| **Normal** | 90% | 99% | 70% | Tharp & Fitzpatrick, *The Retirement Distribution "Hatchet"*, Kitces.com, 2021-11-24 - its implementation paragraph |
| **Loose** | 80% | 100% | 40% | The same article's income-risk framing - target risk 20%, raise at 0%, cut at 60% - read as probability of success |

`Normal` and `Loose` are already `RAIL_SETS` in `.test_harnesses/rbg_harness.js`. **Define the table
once in `optimizer_core.js`, export it, and have the harness read it.** A second copy is the defect
"One engine, two shells" was written about.

Loose's 100% rail is only reachable as "every sampled path survived", so it is a function of the path
count. That belongs in the panel copy, not only in a comment.

### What a solve does

At each solved year, re-plan from that year's realized balances - the `stateAfterYear` pattern in
`.test_harnesses/rbg_harness.js`: move `startInYear`/`startYear` forward, take balances from the log
row (`IRA1`, `IRA2`, `Roth1`, `Roth2`, `Brokerage`, `Basis`, `Cash`), carry spending forward in
NOMINAL dollars; ages and horizon follow from the birth years. Then, per preset: (1) bisect spending
to the target PoS, (2) bisect a scale factor across all accounts up to the raise threshold, (3) the
same down to the cut threshold, (4) the spending that returns the plan to target AT each rail.

    runs ~= solvedYears x presets x 4 solves x 9 estimates x paths

7 solved years (cadence 5 on a 33-year plan) x 1 preset x 200 paths ~= **50,400 runs**, roughly
50-110 seconds at the 1.0-2.2 ms/run the report measured. Hence the worker, progress, cancel, and an
on-demand default.

### User decisions, 2026-09-16 (do not re-litigate these without asking)

- **Both charts.** Balance rails on the balances chart, spending rails on the spending chart.
- **Cadence 5 by default**, adjustable; interpolate between solved years but make it visible WHICH
  years were actually computed.
- **Timing readout = elapsed + breakdown + projection**, so settings that were not run can be judged.
- **Its own paths control and its own Run button**, plus an auto-run / on-demand mode.
- **Auto-run is debounced and fires only on plan-material changes** - balances, spend goal, ages,
  growth, inflation, strategy, and the rail settings. Cosmetic toggles never trigger it.
- **Stale rails stay drawn**, marked as stale, with a separate control to hide them.
  SUPERSEDED by the second round below: the control is for the PREVIOUS solve.
- **Annual Details carries the rails**: upper and lower rail, and the calculated spend for each.
- Nerdknob-gated, on the LIVE chart - not a separate view.

### User decisions, second round, 2026-09-16 (after seeing the first build)

- **No rails on the Income & Expenses view** ("too busy there"). The spending rails stay on Income vs
  Net.
- **Rails use their own symbols**, never the circle: raise ▲, cut ▼, target spend ■, in the legend
  too. **The band between the cut and raise rails is shaded light green** - on Income vs Net as well
  (user, a third request the same day; pinned by the in-page `railsBandOnBothViews`).
- **"Portfolio (Jan 1)" confused the user** ("Why isn't it the same thing as TotalNetWealth?"). It was
  the raw pre-tax start-of-year total the rails were scaled from. Dropped: the wealth rails are now
  stated in TotalNetWealth terms (exact, because scaling every balance and the basis scales TNW by the
  same factor) and sit on the year-END row the solve starts from, beside that row's own TNW. The
  spending answers sit on the solved year's own row.
- **The first solve is the first full year** (plan year 1, resumed from the end of year 0), then
  every cadence.
- **The previous solve persists** after a new one lands, drawn faded, "so that the difference is
  visual". The checkbox became *Show previous rails*; a stale current solve stays drawn and says so.
- The user asked where the `file://` copy is, to test locally.

### Where the code goes

- **`montecarlo/rails_engine.js`** (new): the solver, in the shape `mc_engine.js` established - dual-mode
  export, no DOM, same hooks contract (`onProgress`, `shouldCancel`, `yieldIfDue`) so the worker and
  the `file://` main-thread fallback share one implementation. Calls `buildBanks` / `buildPathInputs`
  (`montecarlo/mc_engine.js:198`, `:45`) and `simulate()`.
- **`montecarlo/worker.js` / `mc_controller.js`**: a `kind: 'rails'` job beside the sweep.
  `runMCWorker(cfg, onProgress, onComplete)` (`mc_controller.js:10`) already terminates what is in
  flight and already has the fallback - extend it, do not fork it.
- **`optimizer_ui.js`**: panel wiring, run button, auto/on-demand, timing readout, chart datasets, and
  the merge. The merge point exists: `lastSimulationLog` is retained (`:1071`) and
  `updateCurrentDollarsView()` (`:1100`) re-renders table and charts from it, so a finished job writes
  rail fields onto those rows and calls `updateTable` + `updateCharts`.
- **`retirement_optimizer.html`**: the panel, hidden unless the knob is on.

### Charts and table

- Datasets follow `updateCharts()` (`optimizer_ui.js:4757`) and the dashed *Spend Goal* line
  (`:4552`): `mkLine(...)`, `borderDash`, `spanGaps: true`. Rails are balances, so they follow the
  Current $ / Future $ toggle like every other balance series.
- **Solved vs interpolated**: per-point `pointRadius` array - markers only at solved years, straight
  segments between, and the tooltip says which. Series show/hide uses the existing legend pattern.
- **Annual Details**: `railUpper`, `railLower`, `railSpendUp`, `railSpendDn` in `columnCategories`
  (`:2712`) under `Spending`, plus `railBasis` carrying `solved`/`interp` - the string-flag shape
  `acaBreach` (`:2760`) and `betrFlag` (`:2816`) already use. `analyzeColumnContent()` hides all-empty
  columns, so the columns appear only once a solve has run; no extra gating needed.

### Gating, and what must NOT happen

SUPERSEDED by `P128o`: the panel is for everyone, and the plain `?nerdknob` shows only its cadence, path
count and timing readout (a dedicated knob value was the first design, and is gone). The rail
settings **do not enter the share URL, the saved plan, or `selectionOf`/`sameStrategySelection`** -
they change no projected number, only what is drawn. Add the assertion the suite already makes for
goal-first (`optimizer_tests.js:2643`): not visible without the knob.

### Design refinements found while building, 2026-09-16

- **The harness's re-plan counts inflation twice.** `spendGoal: spend0 * inflationFactor` is then
  inflated AGAIN by the engine's gap-year pre-compounding (`simulate()`, `gapYears`). Exact at k=1,
  +10.4% real at year 5, +24.9% at year 10 (`bracket-filler-texas`). Report section 3's second table
  re-plans at years 4-6, so its probabilities were taken at ~10-15% more real spending than stated.
- **A re-plan is not a continuation.** Measured deterministic drift from the plan's own later rows:
  0.001% (bracket), 0.7-2.1% (propwd), 3.2-5.6% (fixed + cyclic). Causes: `nYears - y`, the cyclic
  counter, the IRMAA MAGI lookback, the year-0 tax-rate seeds, the plan-year index `y` itself (GK
  anchor, schedule arrays, extra-conversion arrays), the inflation clocks under a replayed path.
  FIX: `inputs.resume` - a snapshot of every cross-year field, captured per row on request
  (`captureResume`), which makes a later run CONTINUE the plan. Sequences stay indexed from the
  resume point. Exact continuity is a test.
- **Survival = the Monte Carlo tab's rule** (year-end portfolio below that year's required draw),
  shared through one helper. `totals.success` agreed on 100% of paths on 5 plans x 200 paths.
- **Rails are measured at the plan's OWN spending.** Guardrails is OFF inside every solve: the rails
  are the spending rule being evaluated. (The first build compared them with a start-of-year raw
  portfolio line; the second round replaced that with TotalNetWealth, above.)
- Extra columns beyond the five planned: `railSpend` (target-probability spend) and `railPoS%` (the
  plan's probability from that year-end on).
- **Two worker slots.** `runMCWorker` terminates what is in flight, so a rails auto-run would have
  killed a Monte Carlo run. The controller now keeps one worker per job kind; verified side by side.

### Checklist

- [x] `P128a` move `RAIL_PRESETS` into `optimizer_core.js`, export it, repoint `rbg_harness.js` at it,
      and confirm the harness reproduces its published numbers unchanged. DONE: the repointed harness
      against the UNCHANGED engine (scratch copy + shim) diffed identical apart from timings.
- [x] `P128b` `montecarlo/rails_engine.js`: `runRailsJob()` and the cadence loop, with the hooks
      contract and a returned cost record (runs, estimates, simulated years, elapsed per phase).
- [x] `P128c` worker job type + controller passthrough, with the `file://` fallback exercised (called
      directly from the http page: the preview pane shows `file://` as a static `data:` snapshot).
- [x] `P128d` the panel: preset, cadence, paths, Run (labelled with its projected time), Cancel,
      auto-run, show-previous, status line, timing readout with the projection grid and the
      previous-run check.
- [x] `P128e` chart datasets on the Balances chart and Income vs Net, solved-year markers, legend
      show/hide, the green band.
- [x] `P128f` Annual Details columns (a "Rails" band under Spending) and the log merge.
- [x] `P128g` tests: 7 node (presets, resume continuity over the bank, resume sequencing and scaling,
      the TNW scaling identity, one survival helper, the solver, cancel, the two-row interpolation)
      + 3 in-page blocks (knob gate / no plan input, tooltip note, the ceiling switch). Counts
      reconciled: 468 / 32 / 61 / 26, slow 3.

### Verification results, 2026-09-16

1. Harness identity after `a`: identical (above). After P127 and the re-plan fix it was re-run and
   `research/RISK_BASED_GUARDRAILS.md` updated; see findings "P127/P128 - resume, and a re-plan that
   counted inflation twice".
2. Suites 468 / 32 / 61 / 26.
3. Knob off at runtime: panel hidden, rail columns and datasets gone; back on, restored.
4. Default plan, 60 paths: solves 2027/2032/2037/2042/2047; ▲/▼ with the band on Balances, ■/▲/▼ on
   Income vs Net, none on Income & Expenses; Rails columns under Spending.
5. Cadence 5 then cadence 1: the Run button read "about 18 s", the run took 16 s ("9% shorter").
6. Auto-run: two quick balance edits -> ONE solve; Current $ toggled twice -> none. A plan edit marks
   the rails stale; the next solve keeps them, faded, as the previous rails.

### Verification (the plan, kept for the record; results above)

1. `node .test_harnesses/rbg_harness.js --plans bracket-filler-texas` reproduces its numbers after `a`.
2. All four suites at their pinned counts.
3. Knob off: nothing in the panel area, charts, Annual Details, share URL or a saved plan.
4. Knob on: Run draws on both charts; solved years carry markers and interpolated years do not; the
   new columns fill only where expected; hide/show behaves like the neighbouring series.
5. **The point of the feature:** run cadence 5, then cadence 1 on the same plan, and check the first
   run's PROJECTION against the second run's measured elapsed.
6. Auto-run: change a balance - exactly one debounced re-solve; toggle Current $ - none; then confirm
   stale marking and the hide control.

### Round 3, 2026-09-16 afternoon (committed work is `2e6fea4`, PR #227)

User: "The RBG information on the chart tab should be moved to the BOTTOM (below all charts) and
should be able to be folded. It should also let me select which of the MC methods to use." And: "I
want to do more testing with it set to 'autorun' ... are those tasks in contention with one another?"

- [x] `P128h` the panel is a `<details class="mc-fold">` below both charts, open by default, fold
      remembered through `FOLD_IDS`; the summary line carries `railsHeadline()` (solving %, stale,
      or preset + method + where year 1 sits).
- [x] `P128i` `#rails-method`: Same as the Monte Carlo tab (default, labelled with the tab's current
      mode) / Historical / Synthetic GBM / Synthetic AAM. `railsMethod()` resolves it; the fingerprint
      carries the RESOLVED mode, so "tab" and the mode it points at are the same solve.
      `railsBindModelInputs()` listens to `#mc-sim-mode` and every `MC_PARAMS` box, because those
      never re-run the plan and so would never have marked the rails stale.
- [x] `P128j` contention, measured with auto-run on: see findings "P128 round 3 - what runs beside
      what". Found on the way, and on `main` since 11.16a5: **P91 drained a displaced Stress Test
      refresh only after a FAILED pass**; after a successful one the request stayed pending forever
      (reproduced: three quick edits left `_mcStressPending` true with nothing in flight). Fixed in
      `refreshMCStressOnly`'s success path; unsafe in-page test `stressRefreshDisplacedBySuccessIsRun`.
      User-visible, so a changelog line.
- [x] `P128k` heavy precision test: `.test_harnesses/rails_precision_harness.js` ->
      `research/RISK_BASED_RAILS_PRECISION.md` (run 2026-09-16 on 11.1857, 51 min, 16 processes;
      findings "P128 round 3"). Every rail reachable in every method; "99%"/"100%" drift with the
      path count (98%/99% at 100 paths; the 100% rail +37-44% at 1,000); everything <= 95% and the
      start solve move 2-8% at 100 paths, the raise rails 7-27%; every 3 years within ~1%; 12-26 s
      per household here, 45-162 s on the audience's machines; start solve +3-5%. **Decisions it
      informs are the user's and are open** (below, and in `P129`).
- Decisions open after `P128k` (asked 2026-09-16, not yet answered):
  - defaults 100 paths / every 3 years (supported except for the raise rails);
  - the raise thresholds: keep and label, correct the count (noisier at 100 paths), solve the raise
    rail alone with more paths, or lower it (95% moves 7-8% at 100 paths);
  - Loose's 100%: undefined for a finite sample - 99%, or 99.5% with >= 200 paths;
  - a per-path solve (same cost, every preset at once) - not measured beyond arithmetic;
  - which market method the rails default to; auto-run default and whether it is remembered.
- [x] `P128l` (user, same day, via the side-task chip) the Stress Test refresh skips when nothing it
      reads has changed. `_lastStressHash` = the `_buildMCHash()` of the pass ON SCREEN, recorded
      with its render (a full run records its own on success); `refreshMCStressOnly` compares after
      both P91 guards, so an in-flight duplicate is decided when its pass lands (skip on success,
      retry on error). `mcInputsChanged` lost its `_lastMCHash` early return, which was wrong both
      ways: before any full run every blur spawned a worker (~1.5 s each, measured), and after one,
      UNDOING an edit started no pass and left the Stress Test on the undone plan (reproduced: plan
      back at $140k, tile "36 of 36 fail" from the edit). Two unsafe in-page tests (dedupe/retry, and
      the real blur path with the undo case). Browser: 12 fields tabbed through, 0 workers; an edit
      and its undo, 1 each, tile correct both times, before and after a full run.

### Round 4, 2026-09-16 evening: the user's decisions after `P128k`, and the build

User, answering the fourteen open decisions and the five after the heavy test:
"The default MC method should be GBM. Historical is good, but not pessimistic enough. The default for
Market Paths in RBG should remain 'Same as MC'. 3. Yes: build the after-tax spend suggestion.
4. no higher precision for now ... 5. ... we have TWO guardrails: GK-Style, and Risk Based. The RBG
should be shown independent of the GK-style. 6. [round to $100] 7. Yes. 8. end the line 9. GBM
10. For non-nerdknob users, leave it off and expose it. 'Clicking it on' should cause the build to
run. 11. Explain. Whatever goes back into Brokerage should NOT be counted as income. 12. clear it.
13. my plan is in the age-gap-ira-heavy (close enough, anyway). Use 99.5% instead of 100% ...
After Tax spend answer is worth calculating on the first year at 400 paths. Round to 100s ...
Please calculate every rail (and spend threshold?) at the same time."

- [x] `P128m` Monte Carlo tab default method -> Synthetic GBM (was Historical). User-visible:
      changelog. The rails' "Same as the Monte Carlo tab" stays their default, so they follow.
- [x] `P128n` per-path solver: each path's wealth threshold at the plan's spending and spending
      threshold at the plan's wealth, found once; every preset's rails, target spends and chance of
      success read off them; the spend at every distinct rail found the same way at that rail. A
      preset switch redraws without solving. Loose raises at 99.5% (the article's 100% cannot be
      stated by a sample). Defaults 100 paths, every 3 years. Clamped answers end their line.
      Built with selective refinement (`refine()`): 20-23 runs a path a solved year for all three
      presets on eight bank households, against 46 for one preset before; 7-14 s a household
      (findings "P128 round 4"). Search ceiling 16x for wealth and spending.
- [x] `P128o` the rails panel for everyone (its own knob value goes), auto-run off by
      default; ticking auto-run solves at once. Cadence, paths and the timing readout stay behind
      the plain knob. Shown whatever the Guardrails (GK-style) switch says.
- [x] `P129` build (below): from the plan's start, 400 paths, every preset's target, rounded to $100;
      a panel line with Use it / Restore; an entry in the After-Tax Spend ⓘ, which becomes a small
      menu when a risk-based answer exists. No higher-precision button.
- [x] `P130` build (below): the income charts count what the year SAVED - reinvested in Brokerage
      or banked to Cash after spending and taxes - as neither income nor spendable. The Inflows vs
      Outflows view already nets it out (`netOut`).
- [x] `P128p` the Monte Carlo "out of date" banner clears when an edit is undone.
- [x] `P128q` (user, mid-build) bands: "the band between the cut and raise rail is green, but it
      should be light gray. The band below cut should be light pink/red, above the raise should be
      green." Then: "Remove the gray band. It's not very noticable because it's narrow." So green
      above the raise line and light red below the cut line, on both views, and nothing between.
- [x] `P128r` (user, same message) "the Risk-based rails area is too wordy, and doesn't mention that
      Income vs Net contains the spending RBG info": status, start line and note cut to a few
      short lines, the detail moved to tooltips, and the note links to the Income vs Net view.
- [x] `P128s` (user) "Turn of[f] 'Show Prior Rails' by default."
- Not changed: the solver's count rule (no path-count correction) - 99.5% cannot be corrected at
  100 paths, and the user did not ask for it. `age-gap-ira-heavy-ca` stands in for the user's plan.

### Round 5, 2026-09-18: reading the rails (v11.1880 - v11.1881, branch `worktrees/retirement-optimizer-rbg-charts-aba35a`)

User: why does the first year of Balances carry rails when the first year of spending does not; can the
rails reach the last year ("one way might be to artificially extend the life of both people by 3
years"); a hint on each chart on how to read them, including whether the spending is gross or net; a
shorter Balances tooltip ("CoS", no solved/interpolated) with the rails rounded to $1K, raise up and
cut down.

- **Why (answered, no defect):** one solve per solved year k starts from the END of year k-1. Its
  wealth rails are stated in that year-end's TotalNetWealth, so they sit on row k-1 - the Balances
  chart plots year-end values, and its first point IS the start of the first full year. The same
  solve's spending is for year k. So Balances year 0 and Income vs Net year 1 are one solve.
- [x] `P128t` the target-spend line starts in year 0 at the After-Tax Spend answer (`start`, 400
      paths), which is that question asked from the balances as entered; `start.answers[k].spendTarget`
      carries it nominal. No rails at year 0: nothing is solved from before the plan.
- [x] `P128u` the plan's last year is always solved (`railsSolvedYears` appends n-1), so wealth rails
      reach the year-end before the last year and spending the last year. Extending lifespans was
      rejected: it changes the plan the rails describe. The added solve runs 1 to c-1 simulated years
      a path. **Side effect for the user to judge:** the final-year target spend is large (the default
      plan: $278k in today's dollars against a $140k goal; at a $130k goal, $430k), which stretches the
      Income vs Net axis.
- [x] `P128v` `railsHints()`: a visible line above each chart that draws rails (Balances; Income vs Net
      only), with the preset's own chances; detail in its title.
- [x] `P128w` tooltip: CoS only on the wealth rails, no note on the spending rails; `railsTooltipValue`
      rounds the raise rail up and the cut rail down to $1,000, and the panel's status line matches.
      Annual Details keeps exact values.
- Tests: 2 node (the last year always solved; row 0's answer and nothing else) plus asserts in the
  solver and P129 tests; 2 in-page blocks. Counts 474 / 32 / 61 / 26 / 46.

Same day, second message (v11.1880a): the target spend "rises to as much as 10x the planned spend and
squashes the chart ... At more than 2x spend, it should not plot any points"; Run styled as a green
action button; Auto-run and Show previous on their own line; "When the preset or market path controls
are used, the focus is lost and the entire window moves"; a link to a new README section "How to Read
Risk Based Rails". Mid-turn: "It's not clear what 'CoS' means ... it shows both the Raise and Cut rail
with the same percentage", and a tip for the README: the tooltip is sorted by size, so TotalNetWealth
listed above the Raise rail means a raise is possible.

- [x] `P128x` `RAILS_SPEND_PLOT_MAX` = 2: no spending rail point above twice the row's own `spendGoal`,
      nominal on both sides. Chart only; Annual Details keeps the value. Default plan: ■ now ends 2048,
      axis 280k -> 190k (today's dollars). This supersedes the side effect `P128u` flagged.
- [x] `P128y` the jump: MEASURED -253 px on a Preset change, exactly the income canvas's 403 px minus
      the 150 px default a destroyed chart leaves until the new one is sized; the page was at its end,
      so the scroll position was clamped and never came back. Every chart rebuild did it, not only the
      rails menus. `updateCharts` now holds `#tab-chart` at its height across `drawCharts`: 0 px, focus
      kept, at the page end and above it. Focus was never actually taken; the control left the screen.
- [x] `P128z` panel: `go-btn` (the mode presets' green) for Run, `stop-btn` (the Monte Carlo Cancel's red)
      for Cancel; the two switches on their own line with the README link; README section
      `How to Read Risk-Based Rails` (TOC, Key Features, Recent Fixes point at it).
- [x] `P128aa` the chance of success moves off both rails onto the TotalNetWealth line, written out
      (`railsWealthNote`, ", stale" when it is). The rails carry no note.
- Tests: doclinks +1 (every README anchor linked from the page or README itself names a heading - all
  103 did; a renamed heading is caught); in-page: the 2x cut, the panel layout and link, the height
  hold, the wealth note. Counts 474 / 32 / 61 / 27 / 46.

Third message, same day (v11.1881): "change 'Chance of Success' to 'CoS' and be sure to show that
abbreviation in the help"; "'Use It' is also a button"; a plan (ordered CBIR, $90k at -1.5%, $75k
extra conversions, guaranteed income $87k) that "stops charting the Raise and Cut Rails in balance".
Mid-turn: "Rather than search to the floor, you can clamp the raise rail to 0 once spending exceeds
some specific multiple, and the cut rail to -0 also." And: what does the rails panel still hide behind
a knob? Only Solve every, Paths and the timing readout, behind the plain `?nerdknob`; then (user) the
dedicated knob value was removed from the docs as well, no changelog.

- [x] `P128ab` the rails stopped because they fell under the wealth search's floor (5% of TNW): the
      plan's wealth reached ~38x its spending, and every answer past a bracket edge ends its line.
      MEASURED on ten households at cadence 3 / 100 paths: the floor clamped rails in 4 of 10 (this
      plan 4 solved years, bracket-filler-texas 2, single-filer-long-horizon 2, long-widowhood 1);
      a 0.1% floor found them all at +8.8% solve runs (+28% on this plan), 0.01% at +10.5%, answers
      solved under both within 0.69%. Taken instead: the user's clamp, triggered by the floor rather
      than by a spending multiple - a 2x trigger would have zeroed this plan's rails at 13% of TNW
      (2036) and the default plan's final-year rails at ~30%, each a visible cliff. A wealth rail
      clamped low is $0 (`wealthDollars`), drawn and interpolated; its pass-2 spending stays
      unsolved; `railBasis` says "under 5% of wealth, shown as $0" and no longer calls it ended. The
      high clamp still ends its line. Measurement script kept out of the repo (scratch).
- [x] `P128ac` CoS: the TotalNetWealth note reads "CoS 62.7%"; the Balances hint spells it out
      ("chance of success (CoS)") and so does the README. `Use it` is a `go-btn` (with a disabled
      style); Restore keeps `.tog`.
- Tests: node +1 (a plan whose pension covers everything: every rail $0 and 'low', no rail spending,
  the basis wording); the solver test's clamp assertion allows the $0 case; in-page: CoS wording,
  the hint's "(CoS)", Use it's class. Counts 475 / 32 / 61 / 27 / 46.

## P129: set After-Tax Spend from the rails solve  *(2026-09-16, user-raised. BUILT in round 4, v11.1859: 400 paths, $100 rounding, ⓘ entry, shown whatever GK says)*

**User, 2026-09-16 afternoon:** "Running 100 paths every 3 years is sufficient - including one extra
pass for the After-Tax spend calculation that would start in the current year. The RBG logic can
offer a 'higher precision' button. But before doing any of that, it will be useful to run some heavy
testing to see whether it's worth the effort. For example, one issue I worry about is if the MC
synthetic testing invariably produces a number below 100% the 99% and 100% success rates may need
adjustment." So: defaults 100 paths / every 3 years, the start solve from the current year as planned
below, a higher-precision button, and nothing built until the heavy test (`P128k`) says whether it is
worth it and whether the 99% / 100% raise thresholds survive a finite sample.

**The ask:** "create a plan to calculate the 'After-Tax Spend' goal based on the outcome of the
risk-based guard rail run. It should be able to calculate that with a single run." Asked in the same
message: "Spend at Target is mysterious. I assume that's what the spending COULD be if the assets are
above Raise Rail" - it is not; see P129d.

### What it computes

The After-Tax Spend - the `spendGoal` input, in today's dollars - at which the plan, **from its own
start**, has exactly the preset's target chance of funding every year (95% Tight, 90% Normal, 80%
Loose). One bisection on a multiplier `m` of the whole spending path, inside the same rails job and
on the same market paths as the rails. The answer is `m x` the current After-Tax Spend.

### Why from the plan's start, when the rails start at the first full year

The drawn rails start in the first full year (user, 2026-09-16) because a check at the start of a year
already under way is not something anyone can act on. After-Tax Spend is different: it IS the plan's
year-0 input, and the typed balances are the balances as of that year (the Assets heading says so,
P93). Solving from the first full year instead would mean converting a year-1 answer back through
year 0's own spending - which moves the year-end wealth that answer was measured from. That is a
fixed point, several runs to settle. From the start it is one bisection.

### Why one run is enough, and exact

- `simulate({ captureResume: true })` already returns `resumeStart`, and a run resumed from it is
  the plan itself (the continuity test).
- Scaling that record's year-0 goal by `m` IS setting the input to `m x spendGoal`: the gap-year
  pre-inflation, Spend Delta and CPI all multiply, and nothing else in the starting state depends on
  the goal. So the answer needs no conversion, and a test can demand that a fresh run at the answer
  and the resumed run at `m` are bit-identical.
- Cost: 1 probability estimate + 9 bisection steps = 10 estimates, full-horizon runs. At 200 paths,
  2,000 plan runs - about a second on a 25-year plan at the page's measured 20 microseconds per
  simulated year, plus the worker's start. On top of a cadence-5 rails job it adds 6-8% (its runs are
  the longest, but there are only 10 estimates against the job's 46 per solved year).

### Checklist

- [ ] `P129a` engine: `runRailsJob` adds `start: { pos, spendMult, spendGoal, clamped, ms }`, solved
      from `spine.resumeStart` with Guardrails off like every rails solve; the cost record and
      `railsProjectMs` count it (10 x paths x n simulated years). A **start-only** mode (a cadence
      choice, or a flag) runs just this solve, for a user who only wants the number.
- [ ] `P129b` panel: "After-Tax Spend for a 90% chance from 2026: $X (you have $Y)" and a **Use it**
      button - sets `#spendGoal` through `DisplayHelpers.setDollarValue`, rounded, remembers the
      prior value for **Restore** the way the After-Tax Spend ⓘ icon does, re-runs the plan. The
      answer does not depend on the current goal, so its staleness is judged with `spendGoal` left out
      of the fingerprint: using it does not make it stale, any other plan change does.
- [ ] `P129c` OPTIONAL: the same number as a "Risk-based" entry in the After-Tax Spend ⓘ menu while a
      current solve exists. **Decision for the user.**
- [ ] `P129d` make the spending rails readable:
      - legend names carry the preset: "Spend for a 90% chance", "Spend if wealth reaches the raise
        rail", "Spend if wealth falls to the cut rail";
      - say in the panel note that the raise-rail line can sit BELOW the 90% line when the plan is
        already past the raise rail. The user's plan, first full year: 99.5% chance, and the 90%
        spend 1.19x the plan's own with the raise-rail spend at 1.12x (the raise rail is below
        today's wealth);
      - a clamped answer (the user's plan, 4 years before it ends: 4x the plan's spend, the search's
        limit) is marked "at least" and stops the line rather than stretching the axis.
        **Decision for the user:** stop the line, or keep it with a hollow marker.
- [ ] `P129e` tests. Node: the answer reaches the target and 1% more does not (same seed); a fresh run
      at the answer equals the resumed run at `m`, bit for bit; the answer does not move with the
      current goal beyond one bisection step; the clamp flag; the projection counts the start solve.
      In-page: Use / Restore round trip; Use disabled while stale for a non-spend change.
- [ ] `P129f` docs: ExperimentalFeatures rails row, the panel note, ARCHITECTURE 5a.

### Verification

1. On the user's 2026-09-16 plan (shared in chat and deliberately not recorded: this repository is
   public, and a real private plan never enters it - see the `*.local.json` rule), or on a bank
   household, apply the answer and solve again: the start
   solve reports at least the target, and a new answer within one bisection step of the first.
2. Start-only mode on a 25-year plan at 200 paths: 2,000 plan runs, and the Run label projects it.
3. Knob off: nothing new anywhere.

### Questions for the user before building

- Guardrails-on plans: the number is for spending that holds its planned path (Guardrails off, like
  every rails solve). With the rule on, a higher start survives because the rule cuts. Offer it
  anyway, labelled, or hide it?
- Rounding: nearest $100 or $1,000.
- ~~Precision~~ ANSWERED 2026-09-16: 100 paths by default, with a "higher precision" button - once
  `P128k` has priced both.

## P130: the income charts count a harvest's reinvested proceeds as spendable  *(2026-09-16, user observation. BUILT in round 4, v11.1859 - user: "Whatever goes back into Brokerage should NOT be counted as income")*

User, on the plan above: "Income is WAY above the Spend at Target during Brokerage years." Measured:
it is the Cycle Brokerage harvest, not the rails. In each of the plan's three harvest years it sells
2.2x-2.7x that year's spending of Brokerage, and **53%, 68% and 78% of the sale goes straight back
into Brokerage** (`SurplusBrok`) - a gain harvest that steps the basis up. Spending stays at the goal.
But *Income vs Net* shows Total Income at about 3x the goal and Net (Spendable) at 2.5x-2.7x, and
*Income & Expenses* stacks the same sale into its bars and Net Income line, because both count the
whole sale. (Ratios, not dollars: the plan is the user's own, and this repository is public.)

Candidate fix: subtract what went back into savings (`SurplusBrok`, and surplus banked to Cash) from
the spendable lines and bars, so a harvest year reads as the spending it funded. User-visible, so a
changelog entry. Not a rails change.

**DONE 2026-09-10 (user: "let's do P116"), v11.17c1.** 28 harnesses and 16 reports deleted, every
reference scrubbed, `HARNESSES.md` rebuilt as one row per survivor with a **last-run-on** column.
23 harnesses and 9 reports remain.

**Three user exceptions to the `a` list, all applied:**

1. `phased_harness.js` and `endgame_harness.js` are KEPT ("they will be used again relatively
   soon"). Their reports `STRATEGY_FAMILY_RANKING` and `ENDGAME_DRAW_ORDER` were deleted as planned:
   the harness is the tool, the report was the stale conclusion. Their `HARNESSES.md` rows say the
   report is to be rewritten on the re-run.
2. `betr_harness.js` is KEPT and was **re-run across a real mix of households**, which is the third
   ask. New report `research/BETR_RELIABILITY.md`.
3. Everything else on the `a` list went.

**`P116d`'s premise was WRONG and only half of it shipped.** It said the `harvestCeilSSBasis` and
`ltcgRoomBasis` knobs "exist only for" the deleted harnesses. `ltcgRoomBasis` did, and is gone.
`harvestCeilSSBasis` is the **control arm of two live tests** (`optimizer_core.tests.js`, the two
`P87c4` cases): it is what makes "the corrected basis realizes more" a comparison rather than an
assertion. Deleting it would have forced both tests to be rewritten weaker, so it STAYS. Removing
`ltcgRoomBasis` is behavior-neutral by construction (the default branch was the only live one) and
all four suites are unchanged at 435 / 27 / 61 / 24.

**What `BETR_RELIABILITY` found**, since it changes a published claim: on the 8 plan-bank households
where the measure is even defined, the displayed Break-Even Tax Rate is **too high in all 8** - it
names a hurdle of 10.1% to 34.8% while converting already wins at a 0% heirs rate. The horizon
explains at most 3.1 points. Two corrections came out of writing it: `t*` means "exceed" ONLY while
converting shrank the terminal IRA, and on `age-gap-ira-heavy-ca` it does not, which inverts that
household's reading if taken at face value; and the cash-drag control could only RUN on 3 of the 8,
because the 5 Cyclic households already reinvest their surplus, so counting them as "the verdict
held" would report a control that never executed. The README's "unreliable in both directions" is
not what this bank shows - the error here is one-sided.

**`P116b` REMAINS OPEN and is the larger half**: re-run the 20 kept harnesses and 8 kept reports on
the current engine and replace their numbers. Only 6 harnesses have been executed on `b3cafa3`
(marked in `HARNESSES.md`); every other row says **not re-run**, and no number from those should be
quoted until it is.

---

### The original plan, for reference

**The user's rule, 2026-09-09:** "old records and conclusions from them are a problem not a help."
This phase applies it. Inventory taken the same day (read-only, every file in `.test_harnesses/`
and `research/`): 51 harnesses, 24 reports, 1.5 MB tracked. **Every report predates at least one
of six engine changes** - the Split timing default, the ACA-MAGI measurement, the LTCG floor and
both-path ceiling, in-year conversion compounding (`P28jg`), the prior-December RMD basis (`P84l`),
and the cash-interest true-up (`P115a`) - so none of their numbers reproduces today, and they get
cited anyway: the PR #217 body's "Split ahead 7, behind 1" came from a pre-fix run and is 10 and 5
now. 16 of the 24 document a decision that has shipped and is pinned by a test or the changelog.
Eight harnesses are silently wrong: four still set the retired `forceWithdrawTiming`
(`timingtrigger`, `timinggrid`, `tax_timing`, `unifiedconv`) and four parse the `timing` column with
`startsWith('Early')`, which now reads the conversion label rather than the withdrawal
(`convtiming`, `rmdbasis`, `tax_timing`, `timingtrigger`). Ten feed no report; four are not in
`HARNESSES.md` at all, whose status column stops at the 08-30 changes.

**The rule for each file:** a study whose decision has SHIPPED is deleted with its harness; a study
for an OPEN phase is kept, re-run on the current engine, and its numbers replaced. Nothing is kept
as a historical record - the commit messages are the record.

**`P116a` - delete, 28 harnesses and 16 reports.**

| why | harnesses | reports |
|---|---|---|
| subject retired | `timingtrigger`, `timinggrid`, `tax_timing`, `unifiedconv` | `WITHDRAWAL_TIMING_TRIGGER`, `CONVERSION_ROUTING` |
| decision shipped, invariant pinned | `rmdbasis`, `bracketbasis`, `ceilded`, `ssbasis`, `ssbasis_arms`, `underfill`, `irmaa_cpi_risk`, `irmaa_default`, `irmaa_margin`, `irmaa_margin_paths`, `gapfill`, `gapfill_objectives`, `brokerage`, `extraconv_magi`, `convopt_ceiling`, `cpi_index` | `RMD_BASIS`, `BRACKET_CEILING_BASIS`, `IRMAA_FORECAST_ERROR`, `IRMAA_MARGIN_DEFAULT`, `IRMAA_MARGIN_FIXED_CPI`, `IRMAA_MARGIN_MONTE_CARLO`, `GAPFILL_SPLIT`, `GAPFILL_CASCADE_VS_BLEND`, `BROKERAGE_DRAW`, `EXTRA_CONVERSION_MAGI`, `CONVERSION_SEARCH_CEILINGS`, `BRACKET_INDEXATION` |
| a planned re-measure replaces it | `phased` (`P36b`), `endgame` (re-run from the bank if `P35n` is still open) | `STRATEGY_FAMILY_RANKING`, `ENDGAME_DRAW_ORDER` |
| no report, question answered or pinned | `stopyear`, `convtiming_mc`, `growthcredit_check`, `betr`, `ordered_fill`, `mix_steering` | |

Per deletion: the file, its rows in `research/README.md` and `research/HARNESSES.md`, and EVERY
reference - grep first. Measured 2026-09-09: engine and UI comments cite `IRMAA_MARGIN_DEFAULT`
eight times and `BRACKET_CEILING_BASIS` three, `BROKERAGE_DRAW` and `CONVERSION_ROUTING` twice each;
`CLAUDE.md`'s research-conventions section names three as examples; old changelog entries link to
reports and would 404 on the site, so those links become plain text or a commit hash.

**`P116b` - keep and re-run, 20 harnesses and 8 reports**, all for open phases, all re-run on the
current engine in one commit with the numbers replaced and a "measured on `<commit>`" line at the
top of each report: the ten oracle harnesses (`oracle`, `oracle_crosscheck`, `schedule_replay`,
`schedule_oracle`, `gk_drawrule`, `gk_drawrule_mc`, `spend_objective`, `split_expressiveness`,
`family_equivalence`, `magi_edge_gate`) with `PERFECT_FORESIGHT_ORACLE` (`P103`, the oracle alone
is six minutes); `split_fine` and `split_mc` with `CONSTANT_SPLIT` (`P104`); `conversion_value`,
`conversion_value_general`, `conversion_frontier`, `stopyear_stability` and the `p106_canonical`
fixture with the four `P106` reports; `convtiming` with `CONVERSION_TIMING` (the `P85`
carry-over); `timingmode` (write its report, or fold its table into `HARNESSES.md`); `taxattrib`
(`P115`); `which_plan` (a tool); and `OPTIMIZER_RANK_STABILITY` (`P100`, a browser reproduction).

**`P116c` - `HARNESSES.md` rewritten** to the survivors, one row each, with a new column: the engine
commit each was last run on. The 08-30 verdict table (F1-F5) goes; it describes files that no
longer exist.

**`P116d` - after PR #217 merges:** delete `acamagi`, `harvestceil` and `ltcgroom`, together with the
`harvestCeilSSBasis` and `ltcgRoomBasis` research knobs in `optimizer_core.js` that exist only for
them. `P87` is closed and its tests pin the fixes.

**Not in this phase:** `P112c`, the `COMMON` refit (24 files, at least four households under one
name). Deleting 28 harnesses shrinks that job; do it after, not inside.

## P115: tax-payment attribution  *(NEW 2026-09-09, user-raised. `a` SHIPPED v11.17b1, `b` CLOSED v11.17f4, `c` open)*

**The user's concern, verbatim in substance:** Early versus Late must get the growth in Cash and
Brokerage right AND taxed - an early withdrawal to cash forgoes untaxed IRA growth and earns taxable
interest instead; the same for money that lands in Brokerage. The tax settlement date (with the
withdrawal versus December) is a second lever. It was not clear the simulator attributes the assets
used to pay taxes at all. Measured the same day; three findings, one shipped.

**`P115a` SHIPPED.** Interest was taxed once a year on the pre-withdrawal Cash balance times the
full-year yield (`computeIncome`, the line its own comment called "APPROXIMATE worst case"). Cash
that left mid-year was taxed on interest it never earned; cash that arrived after that point - a
banked surplus, the distribution Split takes in January - earned yield that was never taxed.
On the bank: up to **0.34% of lifetime tax over-charged** (single-filer-long-horizon, the ACA gap-years
households, about $1,000 a year) and up to **1.8% under-charged** (ira-heavy-couple, $1,983 a year, 33
converting years, $37,228 over the plan, 0.46% of ending net worth compounded), which was **39% of that
household's Split-versus-Late margin**. No verdict flipped. Fix: `growAndSettle` records what the
cash actually earned (`-cashInterestEarned`) and carries the difference (`-cashInterestCarry`) into
next year's taxable interest, floored at zero with the remainder rolling forward. Over a plan, taxed
equals earned to within the final year's residual. Same-year exactness would need the post-withdrawal
balance before the withdrawals exist; the one-year carry is the honest shape. Two tests, one critical.
Instrument: `.test_harnesses/taxattrib_harness.js`, every bank household, every mode.

**`P115b` CLOSED 2026-09-11, v11.17f4.** The basis half SHIPPED: the December credit no longer adds to
`BrokerageBasis`. The tax-share half was DECLINED - sharing the credit by tax paid per source instead of by
draw mix is one defensible reading, the draw mix is another (the dollars that stayed invested are the ones the
household would otherwise have liquidated), nothing measured separates them, and the choice is documented in
the code. The original text follows.
**`P115b` (as opened) - the December settlement credit** (`growAndSettle`, the `taxSettlement === 'december'`
block). Two attribution defects, both in the direction of flattering the option:
- The credit is shared by each account's **net withdrawal**, not by the **tax each source paid**. An
  IRA-heavy tax bill on a brokerage-heavy draw credits the growth to the wrong account.
  `calculateWithdrawals` already reports `IRATax` / `BrokerageTax` per source; share by those.
- Its Brokerage share is added to **basis**, with a comment calling it "not a gain". It is growth on
  the deferred tax dollars, so it becomes permanently untaxed. Per year: tax x rate x months/12 x
  brokerage share x the capital-gains rate. The bank households drain their brokerage before the
  end, so the harness could not size it; a fixture that keeps its brokerage is needed.

**`P115c` OPEN - Brokerage under Early.** Money that lands in Brokerage after the withdrawal point
earns appreciation (unrealized, taxed on sale or stepped up at death - right) and dividends that the
year's `taxableDividends` line, computed from the pre-withdrawal balance, never sees - the same shape
as `a`, one account over. Apply the same true-up to dividends, and measure it first: the bank's
dividend rates are small and it may not be worth a column.

What is NOT in scope: the IRA side is right (withdrawn dollars stop earning in the IRA at the month
they leave; conversion tax is attributed to Cash or to the gross-up), and the Split timing default
itself, which stands on `timingmode_harness.js` re-run after this fix.

## P114: the Optimizer table and the Saved Scenarios list  *(NEW 2026-09-07, user-raised, SHIPPED v11.1779)*

Seven changes, all user-reported, all shipped in one pass.

**Δ columns REMOVED.** `ΔEnd Wealth` and `ΔTax` are gone from the column list, `OPT_COLUMN_KEYS`,
the keep-set special case, the filter and the baseline row's zero case. **"Show as Differences"
already turns every comparable column into a difference from the same reference row**, so a pair of
columns named for a delta was a narrower second copy of it that only ever covered two metrics.
Pinning a row with ⚖ now steers what Show as Differences measures against. `_dNW`/`_dTax` still
compute and are commented as console/harness conveniences rather than left looking live.

**`extraConv` column ADDED**, reading `_optConvAmt` - already on every ⇌ row and the current-plan
row, and previously read only when LOADING one. The ⇌ marker said a row converted more without ever
saying how much, so the only way to find out was to load it, which replaces the plan you were
comparing against. On `maxroth`/`conveffect`/`earliestbe` and All Columns, with the amount and any
stop year on the Strategy cell's hover regardless.

**The pinned compare row survives an objective change and is hoisted** to a third sticky row under
the ⚓ baseline and 📍 current plan, at a MEASURED offset (30 / 60 / 87px), because a plan missing
either row above would otherwise gap or overlap. It stays in the ranked body too, like the
current-plan row and unlike the baseline, so its Rank is still readable.
**The reported unpin was never reproduced** - across programmatic `setOptObjective`, the real
`<select>` change, and with and without a pin, the row survived in state, in `deltaReferenceRow()`
and in the banner. `resolveCompareRow` now keeps the pinned row by IDENTITY when it is still in
`results`, which is a real improvement regardless: the selection match is NOT unique, since a ⇌ row
and the plain row it was built from share a `_selection` and only `_isCurrentPlan` separates them,
so `find()` could return a different row than the one pinned.

**Selecting the ⚓ baseline now stops comparing.** `toggleCompareRow` only cleared when the clicked
row was the CURRENT reference, so pinning the baseline explicitly produced a banner claiming every
column was measured "from this row instead of from the ⚓ baseline" while being the baseline.

**`?tab=optimizer` now runs the sweep.** The tab button is `{runOptimizer(); showTab('tab-opt')}` but
`applyTabFromUrl` called only `showTab` plus a Monte Carlo hook, so a URL arrival opened an empty
table and the only way to fill it was to click the tab you were already on. That function's own
comment said Monte Carlo "needs its own activation hook, the same one its tab button calls".

**Saved Scenarios list fits its modal.** Four buttons plus a full timestamp plus a release stamp made
the table wider than the modal. Info folded into an **ⓘ** beside the name - it is the only one of the
four that does not DO anything to the plan - with the handler on the `<td>` so any part of the Name
or Saved cell opens it. Seconds dropped from the timestamp; Actions cells and header both
right-aligned. Measured 585px inside a 625px modal, no sideways scroll.

### Items

- [ ] **P114a - `_dNW`/`_dTax` are now unread by any display path.** Kept as console conveniences and
      commented as such. Decide whether they earn their computation in `recomputeDeltasAgainst` at all,
      or whether `deltaCellHtml` should be the single source. Not urgent; it is four assignments.
- [x] **P114b DONE 2026-09-09 - closed by seeing it work, no code.** `ira-heavy-couple` from the plan
      bank produces **nine** ⇌ rows, and on Maximize Roth the column renders 50,000 / 50,000 / 25,000 /
      75,000 / 25,000 / 50,000 / 50,000 across seven of them. The column was correct all along; it had
      never been given data, which is the exact failure the bank exists to stop.
- [x] ~~the ⇌ row set was EMPTY in every household tried~~, so `extraConv` was verified by
      injecting `_optConvAmt` rather than by seeing a real one. `convOptRowsAdded: 0` on both the page
      defaults and the canonical household. A household that actually produces ⇌ rows is wanted -
      which is `P112`'s bank - before the column's real-world formatting is trusted.
- **Related:** `P109b` (the summary bar's moving reference is a DIFFERENT comparison from this one and
  is still unpinned), `P112` (the bank that would give `P114b` a household).


## P113: saved plans carry their notes and their numbers  *(NEW 2026-09-06, user-raised, SHIPPED v11.1769)*

*(user: "what I think is missing from the Export content are some useful metrics... a Notes field to
the Save, the copied summary information from the plan (so that when it's later loaded and run the
differences will be known)... 'Save & Export' can be combined into one step... remember the name of
the last file/summary loaded... there are two names: the Name of the plan, and the name of the file
it came from." Then: "Loading and Importing should work the same way." Then: "An additional captured
datum should be the changelog version that was in effect when a plan is saved or exported.")*

A saved entry was `{ version, data, savedAt }` and nothing else, so a plan could not say what it was
for or that it had gone stale - the 11.1769 changelog had to warn in prose that saved plans would
report different numbers, because the tool had no way to notice. Four measurements failed this
session for the same reason: `P112`.

**SHIPPED.** Entry gains `appVersion`, `notes`, `summary` and `sourceFile`, all optional metadata on
the ENTRY, never inside `data`.

**TWO VERSIONS, and keeping them apart is the design.** `SCENARIO_VERSION` guards the payload FORMAT
and decides whether a plan loads at all; **it stays 4**, because `isCompatibleScenario` is strict
equality with no migration layer and the only remedy offered is bulk deletion - bumping it would have
made every plan a user had already saved unloadable, while the user is building a bank of them.
`appVersion` (the changelog release, from `document.title`) records which engine produced the
numbers, and is what makes a later difference interpretable rather than merely puzzling.

**Pure in core, DOM in ui**, per the no-DOM contract: `summarizeRun`, `diffSummaries`,
`safeExportFilename`, `stripFileExtension`, `planNameDefaults`, and the `SUMMARY_FIELDS` /
`SUMMARY_TERMINAL_FIELDS` tables that are the single definition of what is recorded, compared and
labelled. `summarizeRun` did not exist in any form - `updateStats` computed the tile values as
locals and wrote them straight to `innerText` - and `updateStats` now consumes it, so the tiles and a
saved snapshot are provably the same numbers.

**Load and Import are one path now,** which fixed a real defect rather than an inconsistency:
Import's check was `if (raw.version && ...)`, so an unversioned file **skipped validation, was
applied, and was stored unversioned** - after which the list rendered it incompatible and Load
refused it forever. Import could manufacture entries Load would not open. Both now normalise, then
preview, then commit. Verified in the browser: an unversioned payload imports and is loadable.

**The drift banner separates two causes that mean opposite things.** Different release: expected, and
it names the release. **Same release, different numbers: a fidelity problem**, because
`applyScenario` leaves a field alone when the saved data omits its key, so a plan loaded on top of
another can inherit a stray input. Nothing detected that before. All three cases verified.

Also fixed on the way: the export filename was interpolated unsanitised and the blank-name fallback
is a timestamp containing colons, which Windows will not accept; `.replace('.json','')` stripped the
first match anywhere; and the scenario name went into `innerHTML` through `escapeQuotes`, which
escapes quotes but not `<` or `&` - notes are free user text on the same path, so a real
`escapeHtml` was required rather than optional.

**The Info BUTTON no longer exists** - `P114` folded it into an **ⓘ** beside the saved name, with
the whole Name cell and the whole Saved cell as the click target, because four action buttons plus a
timestamp plus a release stamp made the list wider than its own modal. The panel it opens is
unchanged. Anything here that says "the Info button" means that ⓘ.

- [ ] **P113a - the Info panel is per-plan; a compare-two-plans view is not built.** The `P112` bank
      will want it once there are enough entries to choose between.
- [ ] **P113b - `summary` is captured at SAVE only.** A plan whose inputs are edited after loading
      keeps the old snapshot until it is saved again, which is correct but unsignalled.
- **Related:** `P112` (the bank this exists to serve), `P101` (serving the same JSON to users by
  name), `P109b` (the summary bar's moving reference is a different comparison from this one),
  `P114` (the ⓘ that replaced the Info button).


## P112: a bank of plans to measure against  *(NEW 2026-09-06, user-raised)*

*(user: "While it has been convenient to use the built-in defaults for analysis, that appears to be
handicapping your ability to measure a more 'reasonable' scenario. The default scenario was
originally built to show the tradeoffs that a user may want to make to arrive at a viable plan...
A bank of plans to test against might prevent some of the incomplete conclusions, and can be grown
over time as needed.")*

**The diagnosis is specific, not general. The page defaults are a TEACHING scenario** - built to
show a user the tradeoffs needed to reach a viable plan - and using it as a measurement fixture
produced four dead measurements in one day:

| what happened | why the defaults caused it |
|---|---|
| `P28jk` measured the conversion-month feature at **$0** | the household converts nothing in its three pre-RMD years, which is the only window the feature is legal in |
| ending-IRA and peak-IRA said nothing in `P28jn` | the IRA drains to $0 and peaks in year 0, so both measures are floored |
| the household ends **100% Roth** | no bucket spread survives, so `P106f`'s objective cannot be read on it |
| **189 of 270** households skipped in `P111a` | the crossed grid's 8% spend rate fails, and a strained base makes that worse |

**ONE BANK, TWO CONSUMERS, and that is the argument for doing it properly.** `P101` wants worked
examples served from the site and loadable by name; harnesses want fixtures. They are the same JSON.
`P101` also records why they must be synthetic: the scenario that reproduced `P100` arrived under a
real surname and could not be committed to a public repo. A curated bank is publishable by
construction and arrives with the tool.

**The capture convention already exists and must be kept** (`.test_harnesses/fixtures/README.md`):
each fixture is the **verbatim output of the page's own `getInputs()`**, captured in a browser
against a share URL, with `__meta` carrying the source URL, page version, UTC timestamp and
`undefinedKeys`. Node harnesses read these rather than re-implementing the share decoder, which is
the drift that kept `stopyear_harness.js` in a browser console. **Hand-written fixture JSON is not
acceptable** - it is how the decoder and the fixtures diverge.

### What each entry must carry, beyond the inputs

- **What it EXERCISES**, in one line. A harness author picks deliberately instead of inheriting.
- **What it CANNOT test.** The defaults household cannot answer any ending-IRA question; saying so in
  the table is what would have saved `P28jn`.
- **Whether it is VIABLE** - funds every year - because a strained plan is skipped by every scorer
  and silently shrinks the sample.
- `iraBaseGoal` explicitly, like every other field. The capture convention gives this for free, and
  `P85` is what happens without it.

### Items

- [x] **P112a DONE v11.1791 - and the user redirected HOW.** The phase said fixtures must be verbatim browser `getInputs()` captures and that hand-written JSON is unacceptable. The user asked instead for the plans the HARNESSES already build to be emitted as standalone `.js`, which is a third thing: extracted, not captured and not hand-written, and it inventories what the studies have actually been running on. Both gaps this item named are filled - `aca-gap-years-texas-early-ss` is the gap-years converter, and 13 of the 19 end with a live IRA so the floored measures have somewhere to go. See `plans/README.md`.
- [ ] ~~seed the bank against the gaps that are open RIGHT NOW~~, not a general survey.
      `P28jn` needs a **gap-years converter** (retire early sixties, large IRA, modest spend,
      converting hard until 75) and `P28jn`/`P28jo` need a household whose **IRA survives to the
      end** so the reduction measures are not floored. Those two unblock live work; the rest can
      grow as the user says.
- [ ] **P112b - candidate shapes beyond the two**, for the user to choose from rather than for me to
      invent: a single filer (no survivor transition), a long widowhood (`P106c` measured 24 years
      saving $3,227,336, the shape where the widow penalty dominates), a household that converts
      nothing as a control, a short horizon, and a brokerage-heavy household. **The user knows what
      "reasonable" means for this audience better than a crossed grid does** - that is the whole
      point of the bank, so the list is a proposal, not a plan.
- [ ] **P112c - retire the copy-pasted `COMMON` block.** **Scoped by the 2026-09-08 refit, which
      deliberately stopped at its edge.** The ten harnesses carrying a WHOLE base plan were converted
      and are done; these thirteen are different in kind, because `COMMON` is never run as a plan - it
      is crossed with a five-entry balance ladder, three spend rates, two states, two reserve settings
      and a family list. So the work here is not a swap, it is deciding what the LADDER becomes: five
      named plans already exist for its rungs (`ira-heavy-couple` and siblings), but each was
      materialised at one spend rate and one strategy, and the harnesses vary both.
      `schedule_replay_harness.js` is the smallest case to start on - its base is exactly one rung at
      6%, differing from `ira-heavy-couple` only by the strategy the plan adds. Every harness this session carried the same
      verbatim `COMMON` and `MIXES` ladder, which fixes ages, state, Social Security, growth and a
      20-year horizon across all of them - `P111a2` exists only because of it. Harnesses should name
      the plans they used. Keep the crossed grid for breadth where breadth is the point; use named
      plans where representativeness is.
- [ ] **P112d - each report names its plans and says why.** The `research/` convention already
      requires defining every code before use; the same applies to the households a verdict rests on.
- **Related:** `P101` (serve them to users by name), `P111a2` (what `COMMON` holds fixed),
  `P28jn`/`P28jo` (once blocked on two of these; `P112a` supplied both), `P85` (the fixture inherited unread).


## P111: cue the best withdrawal-month / tax-date pair, as the Insights panel's first card  *(NEW 2026-09-06, user-raised)*

*(user: "Before we expose this to normal users, I think it would be useful to run the plan with
different withdrawal timing and tax paid timing and cue the user which ones are likely to be the most
beneficial. The insight gained might be the first thing noted in the proposed Insights panel.")*

The surface already exists and is claimed twice: `#tab-insight` with an empty `#insights-table`.
**`P33`** (parked) wants it for a statistics section, **`P45`** (parked) for narrative cards with
`computeInsights(totals, log, inputs) -> Insight[]` and `{id, severity, title, body, suggestion}`.
This is a `P45` card. The standing recommendation - one surface, two sections - is unchanged.

### The grid is 6 cells and 5 of them are extra sims

`forceWithdrawTiming` {auto, early, late} x `taxSettlement` {with the draw, december}. One cell is
the plan already on screen, so the cost is **5 extra `simulate()` calls**.

**Run on the page defaults 2026-09-06** (Proportional +%, $1M IRA, $140k spend, conversions on,
25 years), sorted by real after-tax net worth:

| rank | month | tax paid | net worth (real) | lifetime tax |
|---|---|---|---|---|
| 1 | Always November | December | **$534,255** | $492,275 |
| 2 | Always November | with the draw | $531,587 | $491,153 |
| 3 | Automatic | December | $450,362 | $456,704 |
| 4 | Always January | December | $425,007 | $453,718 |
| 5 | **Automatic / with the draw - THE SHIPPED DEFAULT** | | $422,231 | $450,600 |
| 6 | Always January | with the draw | $394,453 | $447,131 |

Spend identical in all six (verified, under $2). **The shipped default ranks 5th of 6**, $112,024
behind the best.

**THE FIRST WRITE-UP OVER-GENERALIZED FROM THIS ONE HOUSEHOLD. Corrected 2026-09-06 after the
user stopped it**: *"the rank here may only apply to households with this asset mix, and spending.
E.g. assuming 'always January' will be worst or 'Always November' is best is not likely to be true
universally."* Measured across a crossed grid instead - `.test_harnesses/timinggrid_harness.js`,
5 mixes x 3 wealth x 3 spend x 6 strategies x 6 cells, 81 households scored at the shipped IRA Goal
and 80 at 0.

**Q1. The direction holds better than the caution implied, but the RANKING does not.**
| cell | wins (of 81) |
|---|---|
| `late/december` | **74 (91.4%)** |
| `auto/december` | **7 (8.6%)** |
| everything else | 0 |
**"Always November is best" is FALSE in 7 of 81 households** - beaten there by the shipped Automatic
rule with December settlement, not by January. "Always January is best" was true in **0 of 81**, and
`late/draw` won 1 of 80 in the robustness pass.
**The design consequence is the important part: a card cannot hard-code a recommendation.** A static
"switch to Always November" would be wrong about 9% of the time. The grid has to be RUN per
household, which is what `P111` proposed anyway - but now for a measured reason rather than caution.

**Q2. There is always something to cue.** Median spread best-to-worst is **8.27% of net worth**
(7.30% at goal 0), and **no household was flat**. Median gain over the shipped default:
`late/december` **+$117,073**, `late/draw` +$96,005, `auto/december` +$34,546; `early/draw` is
**-$149,227**, so the January end of the range is where the money is lost.

**Q3. THE FRAMING I PROPOSED WAS WRONG, and this is the real correction.** On the defaults household
tax and wealth ranked identically, so the card was going to say "expect the tax bill to rise; it is
the price of holding more money". Across the grid:
- the wealth-best cell is also the highest-tax cell in **72 of 81** - they disagree in 9;
- and **20 of 81 households contain a DOMINANT cell: more wealth AND less tax.**
So **"it is always a trade" is false in about a quarter of households.** The card must report both
quantities and let dominance be discovered per household - and when a dominant cell exists it should
say so plainly, because "more money and a smaller tax bill" is a far stronger cue than a trade.

**Coverage limit, stated rather than buried:** 189 of 270 households were skipped - most fail at the
8% spend rate, and **the six cells disagreed about SURVIVAL in 18 of them**. Timing alone can decide
whether a plan lasts, which is a stronger result than any wealth delta here and is its own item.


### Items

- [x] **P111a - DONE 2026-09-06, and it broke the framing rather than the ranking.**
      `.test_harnesses/timinggrid_harness.js`. Results above. The two things a card must inherit
      from it: **the recommendation cannot be static** (Always November loses in 7 of 81), and
      **tax does not always rise with wealth** (20 of 81 households hold a dominant cell).
      **Still NOT established, so do not let the card imply it:** every household here shares
      `COMMON`'s ages, state, Social Security, growth and 20-year horizon. "Always January never
      wins" is 0 of 81 ON THIS GRID, not a fact about the world - a household with a very short
      horizon or a very large Roth relative to spending was not tested and is exactly where it could
      flip. `P111a2` is the follow-up if the card's copy ever wants to lean on it.
- [ ] **P111a2 - vary what `COMMON` holds fixed** before any wording asserts a universal. Ages and
      horizon first (a 5-year plan cannot lose ten months of growth the way a 30-year one can), then
      filing status and state. Cheap: the harness already takes a household, only the fixture list
      changes.
- [ ] **P111e - timing decides SURVIVAL in 18 of 270 households, and that outranks the wealth cue.**
      The six cells disagreed about whether the plan lasts. A cue that says "you could have $117,073
      more" is worth less than one that says "this choice is the difference between the plan working
      and not". Measure which cells fail and why - the suspicion is the January draw removing money
      before a bad early year - and if it holds, that becomes the card's headline for those
      households and the wealth delta becomes the footnote.

- [ ] **P111b - the card.** Compare against the user's CURRENT setting, never the previous run - the
      summary bar's moving reference (`P109b`) is exactly the confusion this card must not inherit.
      Report wealth AND tax together with the "already after-tax" sentence, because reporting wealth
      alone hides a rising tax bill and reporting tax alone recommends the worst cell. Name the pair
      to switch to and what it is worth. Say "dominates" only when a cell wins on every reported
      metric; otherwise present it as a trade and let the user choose (`P106` groundrule 4).
- [ ] **P111c - decide against `P45`'s stated architecture.** `P45` says "Projection formulas (no
      extra simulate() calls)" and this card needs five. **Compute it when the Insights tab is
      opened, not inside `runSimulation()`** - the audience runs machines 3.5-6x slower than the dev
      box, and five extra sims on every debounced recalc is not free. Measure the cost on the slow-
      machine assumption before wiring it anywhere.
- [ ] **P111d - the exposure decision the user actually opened with.** A card recommending these
      settings makes them user-facing, so `forceWithdrawTiming` and `taxSettlement` come out from
      behind the nerdknob. Both are currently gated diagnostics. Un-gating means a changelog entry
      and user-facing copy, and the December option carries a real-world precondition - it works
      because withholding is deemed paid ratably, so the user must actually withhold from a December
      distribution. The card must not recommend it without that sentence.
- **Related:** `P28jf` measured the automatic rule as dominated by a pinned Late across 79 cells,
  which is the same direction this grid shows, and `P28jk` may yet change what "auto" should do -
  so the card's wording must not hard-code today's three options.


## P110: Fixed tax indexing sits on the main sidebar and does nothing there  *(NEW 2026-09-06, user-raised. `a` and `b` DONE v11.17ae, `c` open)*

*(user: "Seems the 'Fixed tax indexing' selector belongs on the Monte Carlo tab.")*

**It is worse than misplaced - where it sits it is a strict NO-OP.** `optimizer_core.js`:
`const i_t = inputs.fixedTaxIndexing ? inputs.inflation : yr.yearInflation`. On a deterministic run
`yr.yearInflation` IS `inputs.inflation`, so the two branches are the same number. **Measured
2026-09-06** on the page defaults with `mc=1`: total tax, final net worth, lifetime RMDs and spend
all identical to the cent, `dTax $0 / dNW $0`. It changes something only when paths carry their own
inflation - Monte Carlo or Stress.

The control already documents itself as Monte-Carlo-only: its tooltip ends *"Run a Monte Carlo with
it on and off to see what variable inflation costs in tax alone"*, and the HTML comment distinguishes
it from the MC tab's own **Fixed Inflation** preset, which pins the generated paths rather than what
the tax code does with them. So the intent was always MC; only the placement is wrong.

### Items

- [x] **P110a - DONE in `a5d8aa9` (v11.17ae): moved to the Monte Carlo tab's Advanced Parameters, and `fti`
      still round-trips.** As planned: move it to the Monte Carlo tab, beside the Fixed Inflation preset it is explicitly
      contrasted with. The two are a natural pair and the contrast only reads if they are adjacent:
      one pins the paths, the other pins what the tax code does with whatever the paths produced.
      Keep `fti` as the share key so existing links round-trip, and keep the nerdknob gate.
- [x] **P110b - RESOLVED by the move in `a5d8aa9`, the option this item preferred: the control now exists
      only where it works.** As opened: decide what a checked box means on the deterministic run. Today it silently does
      nothing, which is the same failure shape as `P107e`'s greyed IRA Goal: a live-looking control
      that cannot affect the result. Options are to grey it outside MC the way
      `IRA_GOAL_BLIND_STRATEGIES` does, or to let the move to the MC tab make the scope self-evident.
      Prefer the second if the move lands - a control that only exists where it works needs no note.
- [ ] **P110c - sweep the sidebar for the same species.** `fti` was found by a user toggling controls
      and seeing nothing happen. Any other nerdknob-gated control whose effect is conditional on a
      mode should be checked the same way: set it, run deterministically, assert the result MOVES.
      A control that cannot change the number it sits next to is a defect regardless of its label.
- **Related:** `P109b`'s pinned baseline makes this class of thing findable - with the reference
  moving, "I changed it and nothing happened" is hard to distinguish from "I changed it and the
  reference moved with it".


## P109: the sweep stops at its own grid, and the reference point moves  *(NEW 2026-09-04, user-raised)*

Two usability items from one session. The user went looking for a strategy oddity, found it was not
one, and surfaced these instead.

### A. The Optimizer cannot see past its own grid, and the user's pick sat ON the boundary

Their loaded plan: `str=fixedpct`, `iwp=13`, `obj=earliestbe`. **`OPTIMIZER_GRIDS.fixedpct` is
`[5, 7, 9, 11, 13]`** - odd integers, and **13 is the maximum**. So "13% is best" meant "13% is the
best of the five we tried, and we stopped there". An argmax sitting on a grid edge is the classic
sign the optimum is past it, and nothing in the UI says so.

Swept at 0.5% on their own scenario (reproduces their figures exactly at 13.0% and 13.5%):

| IRA Draw | End Wealth (current $) | BE | vs 13% |
|---|---|---|---|
| 12.0% | $4,482,260 | null | **+$9,877** |
| 12.5% | $4,469,748 | null | -$2,635 |
| **13.0%** | $4,472,383 | 2045 | grid max, their pick |
| 13.5% | $4,478,283 | 2044 | **+$5,900** (what they found) |
| 14.0% | $4,463,018 | 2044 | -$9,365 |
| **14.5%** | **$4,486,591** | **2043** | **+$14,208** |
| 15.0%+ | declining | 2043 | negative |

**Three things the table says, and the third is the design constraint:**
1. **14.5% DOMINATES their pick** - more wealth AND two years earlier Break Even. Not a trade.
2. **This is not only a boundary problem.** 12.0% also beats 13% and sits BETWEEN existing grid
   points 11 and 13, so the 2-point spacing misses interior optima too.
3. **The surface is JAGGED, so a refinement must SCAN, not hill-climb.** Climbing from 13.0 goes
   13.5 up, 14.0 down, and stops - missing 14.5 entirely. Any gradient method fails here.

Magnitudes are small, about 0.3% of net worth, but they are free: no trade to weigh, and the sweep
simply could not see them.

### B. The summary-bar reference moves, by design, and a pinned one would serve better

The stats bar shows deltas against the **immediately previous run** (`_prevStatsTotals`, reset
nowhere). **That is the original intent and is not a defect** - the user confirmed it. But it misleads
during exploration: they turned Use Cash off, lost ~$100k, and every subsequent change reported
against that new worse reference, so adding conversions *looked* like an improvement when it was not.

Wanted: a reference that behaves like the Optimizer's comparison - **pin a plan, then show deltas
against the pin** while parameters and strategies change. Keep the existing behavior as a mode.

### Items

- [ ] **P109a - local refinement around the chosen row.** After a row is loaded or selected, scan its
      swept parameter at finer granularity and report anything that dominates. **Must extend BEYOND
      the grid when the pick is on an edge** - that is the case that found 14.5% - and must scan
      rather than climb. Cost is roughly 10-20 sims, trivial against a full sweep.
      Present as an offer, never an automatic change: *"tried 9 nearby values; 14.5% is better on
      both End Wealth and Break Even"*, with one click to apply.
- [ ] **P109b - pinned comparison baseline.** A pin control on the summary bar and from an Optimizer
      row. Pinned: deltas read against the pin. Unpinned: today's behavior. The pinned plan should be
      named in the bar so the reference is never ambiguous.
- [ ] **P109c - say when the argmax is on a grid edge.** The cheapest half of (a) and useful without
      it: when the winning row's parameter is the first or last value swept, the table should say so.
      "Best of what was tried, and it is at the edge" is a different claim from "best".
- **Related:** `P100` is the other half of this - that ranking defect is about rows that are never
  scored at all, this is about values that are never tried.

## P108: WHEN the tax is paid  *(NEW 2026-09-04, user-raised, plan reviewed and approved same day)*

*(user: "pay taxes at the end of the year always - easy to do when drawing from IRA because end of
year spending withdrawals can also be when tax withholding occurs. Indeed, I will bet that doing
this will INCREASE net worth when lesser earning cash is used to displace higher earning IRA/Roth
accounts.")*

**Today the Optimizer has no concept of a tax DATE.** `calculateWithdrawals` grosses the draw up for
tax (`netAmount = totalWithdrawals - result.totalTax`), so the tax leaves the portfolio at the same
instant as the spending money - month 1 or month 11, whichever the timing flag picked. Total tax is
accounted correctly; when it is paid is not modelled at all.

**The mechanism is legitimate, not a modelling cheat: withholding is deemed paid RATABLY across the
year no matter when it is actually withheld.** That is exactly why a December IRA withholding
satisfies the whole year's obligation, and it is why option (b) below needs no safe-harbor machinery.

**`taxPaymentPlanner.js` already prices this** - a shared module with its own 61-test suite, not
locked inside `RetirementTaxPlanner.html`. Its model, worth reusing rather than reinventing:
`carry = m => max(0, 16 - m) / 12` runs to **April 15 of the FOLLOWING year**, not December 31;
`withholdOC = w * r * carry(...)` is growth given up when tax leaves early; `estimateOC` charges only
the `r - hysaNet` SPREAD, because cash held for an estimate earns something meanwhile; and
`rmdDeferral` prices pushing an RMD toward December.

### Items

- [x] **P108a - STAGE 1 DONE 2026-09-04.** `.test_harnesses/tax_timing_harness.js`. Price the prize with the Tax Planner's carry
      model rather than an invented one, across the `P106` household set. Two settlement points, both
      reported: **(b)** move the tax to December, worth `T * r * (12-m)/12` per year, and **(c)** move
      it to April 15 next year, worth `T * r * (16-m)/12`. Compound forward, report real dollars and
      share of terminal net worth. This decides whether Stage 2 earns its way.
      *(An earlier naive floor of ~$104k on the reference household used 10 months and December as
      the reference. The correct reference for (c) is up to ~15 months, so the prize is LARGER than
      that figure - which is why the model is borrowed rather than guessed.)*
      **RESULT, on the shipped automatic rule:**
      | household | (b) December | % NW | (c) April 15 | % NW |
      |---|---|---|---|---|
      | CANON | $61,090 | **1.32%** | $111,752 | 2.41% |
      | H1-single | $41,061 | **1.77%** | $69,686 | 3.01% |
      | H2-longwidow | $64,419 | 0.88% | $108,087 | 1.48% |
      | H3-IRAlight | $6,736 | 0.10% | $33,681 | 0.52% |
      | H4-tight | $8,512 | 0.56% | $18,384 | 1.21% |
      **This is 15-25x `P28ji`'s 0.057% median**, which settles the prioritization: the restructure
      was declined and this was not, and the numbers say that was right.
      **The nuance that decides how P108b should be pitched: MOST OF (b) IS ALREADY REACHABLE with
      the withdrawal-month control shipped in v11.1735.** On CANON, (b) over `auto` is $61,090 but (b)
      over `late` is only $12,938 - so simply setting Late captures about 79% of it with no new
      feature. **P108b is therefore worth building mainly for users who leave the automatic rule on**,
      and its marginal value on top of Late is 0.15%-0.31% of net worth across the five households.
      (c) adds roughly another 1% of NW on top of (b), consistently.
- [x] **P108b - SHIPPED v11.1739. December tax settlement, gated, default off.** `taxSettlement`
      select beside the withdrawal-month control, share key `txs`.
      **Implemented as a GROWTH CREDIT rather than a second cash flow, and the two are equivalent:**
      holding the tax until December and then paying it leaves the SAME December 31 balance as
      paying at month m and crediting the growth those dollars would have earned - and the Dec 31
      balance is what every downstream reader uses, next year's RMD basis included. The credit form
      avoids re-sequencing the withdrawal cascade for a result identical to the cent.
      **INCOME TAX ONLY.** `yr.tax.totalTax` excludes IRMAA, which `yr.totalTax` adds. Medicare
      premiums are billed monthly and are not withheld from a distribution, so they cannot be
      deferred and are left out. The test pins that the credit is strictly less than a totalTax-based
      one would be.
      Credited to the accounts the draw came from, in proportion, each at its own rate; brokerage
      basis rises with it, because this is money never withdrawn rather than a gain.
      **Measured. FIGURES CORRECTED BY `P108e` 2026-09-06** - the ones below are the current ones;
      the originals were inflated by a credit applied before the growth call:
      early $4,429,643 -> **$4,562,713** (+**$133,070**, was +$143,047; `P108a` estimated $135,242)
      and late $4,775,070 -> **$4,788,725** (+**$13,655**, was +$13,738; estimated $12,938).
      **The correction moved both TOWARD `P108a`'s independent estimate** - the early arm from 5.8%
      above it to 1.6% away - so the cross-validation is stronger after the fix, not weaker.
      Suites 419/61/22, badge 833. Browser-verified: `txs=december` round-trips, gated with the
      withdrawal-month control, `-taxCarryCredit` surfaces. No changelog entry - gated, default off,
      goldens untouched, same scope test as `P28jh`.
- [x] **P108e - the December credit was applied BEFORE the post-withdrawal growth. FIXED and
      re-measured 2026-09-06, v11.1763.** Found while checking whether the trick carried to `P28jk`.
      `balance[k] += add` ran above `applyGrowth(balance, rates, postMonths)`, so the credited
      dollars earned that growth on top of BEING it. The arithmetic it is meant to reproduce - hold
      `T` through the growth, pay on December 31 - is
      `bal*(1+r*post/12) + T*r*post/12`, so the exact credit is `T*r*post/12` added to the
      ALREADY-GROWN balance. **Over-credit was `T*r^2*(post/12)^2`.**
      **Fixed** by moving the block below `applyGrowth`, and the credit is now added into `yr.gains`
      explicitly - sitting under that call it is no longer swept up by it, and leaving it out would
      under-report `brokerageG`/`cashG`/`rothG` by exactly the credit.
      **P108b RE-MEASURED, canonical household, old engine against new** (the pre-fix engine was
      taken straight from HEAD, which reproduced `P108b`'s recorded figures to the dollar - that is
      the check that the A/B was set up right):
      | arm | reported | corrected | overstated by |
      |---|---|---|---|
      | early | +$143,047 | **+$133,070** | $9,977 = **6.97%** |
      | late | +$13,738 | **+$13,655** | $83 = 0.60% |
      **Settlement OFF is unchanged to the cent in both arms**, so nothing outside the gated feature
      moved and goldens were never at risk.
      **The correction CORROBORATES the fix rather than merely shrinking a number.** `P108a` estimated
      the early prize independently, from the Tax Planner's carry model, at $135,242. The buggy
      engine sat 5.8% above that; the fixed engine sits **1.6%** away. An independent estimate and
      the engine agreeing more closely after a change is the outcome a correct fix should produce.
      One test added (420 total), **verified to FAIL against a pre-fix copy** - 7.33% off in an Early
      year, 0.67% in a Late one, against a $0.01 tolerance. Suites 420/61/22, badge green at 834,
      17 critical guards. No changelog entry: gated, default off, and nothing a user can see moved.
- [ ] **P108c - option (c), April 15 of the FOLLOWING year. DEFERRED, decide after `P108a`.**
      The accurate one and the invasive one: it creates a **cross-year liability the engine has never
      had**, so every log row would carry tax owed from last year, and it touches the death year, the
      widow transition and every terminal balance. Do not start it before `P108a` says what it is
      worth over (b).
- [ ] **P108d - precedence against `fundConversionWithCash`.** That is already a tax-FUNDING choice;
      this is a tax-TIMING one. Two overlapping controls need a stated precedence before either can
      be trusted, and the interaction is not obvious.
- **Expect goldens to move a third time.** P106g and P28jg both moved them; a tax-date change will
  too, and for the same reason - the money is in the portfolio for a different length of time.

## P107: the IRA Goal is not the lever it is documented to be  *(NEW 2026-09-04, user-raised)*

*("Some strategies are sensitive to the IRA Goal... some appear to drive to the IRA Goal and then
ignore it. And some appear to ignore the IRA Goal altogether. The IRA Goal is meant to be the
dividing line between more ideal and less ideal asset mixes - and a lever the user can use to force
more Roth/Brokerage outcome and less IRA.")*

**The inventory is DONE and it confirms the observation more strongly than it was put.** Measured on
the canonical household, sweeping `iraBaseGoal` over $0 / $0.5M / $1M / $2M / $4M and reading real
after-tax net worth at a 24% heirs rate:

| strategy | spread across the sweep | ending IRA, goal $0 -> $4M | verdict |
|---|---:|---|---|
| **Reduce IRA in 11 Years** (`fixed`) | **$1,516k** | $1,796k -> $6,270k | the ONLY materially sensitive one |
| Fill Bracket 22% (`bracket`) | $69k | $6,340k -> $6,894k | moves only at a $4M goal |
| Fixed % (`fixedpct`) | $23k | $6,042k -> $6,762k | moves only at a $4M goal |
| Proportional +% (`propwd`) | **$0** | $5,473k -> $5,473k | ignores it |
| Ordered CIBR (`ordered`) | **$0** | $6,163k -> $6,163k | ignores it |
| Fixed Split (`split`) | **$0** | $7,373k -> $7,373k | ignores it |
| IRMAA Tier 1 (`irmaaTiers`) | **$0** | $6,240k -> $6,240k | ignores it |

**The mechanism, and why the intent does not survive it.** `yr.curIRA = max(0, IRA - iraGoalNominal)`
(`optimizer_core.js:1752`) is a **floor on the balance**, used only as a CAP on the voluntary draw in
the `bracket`, `fixedpct` and `schedule` branches. A floor far below the balance never binds, so on a
$3.44M IRA growing past $6M a $1M goal is inert - the bracket room binds instead. It only starts to
clip at a $4M goal. `propwd`, `ordered` and `split` never reference it at all.
Only `fixed`/Reduce treats it as a TARGET: `calculateAmortizedWithdrawal(IRA, goalNominal, ...)`
(`optimizer_core.js:1383`) sizes every year's draw from it, which is why it is the one sensitive arm.

**CORRECTED 2026-09-05, by the user: Reduce is not backward, it is the REFERENCE behavior.** The
IRA Goal is **the level to reduce TO, not an amount to obtain.** Raising it $0 -> $4M asks for LESS
reduction, so the higher ending IRA ($1,796k -> $6,270k) is the control doing exactly what it says,
and the higher net worth ($8,922k -> $10,438k) is the PRICE of reduction rather than evidence
against the lever. Forcing more Roth/Brokerage and less IRA means setting the goal LOW; on this
household that costs $1.5M of net worth, and that trade is the whole point of the control.

**CORRECTED A THIRD TIME 2026-09-05, and this is the one to build against.** The first pass called
it a reduce-to target, the second called it a level to HOLD. Both wrong on the same half. The user:
*"Once the goal is met, the point is not to hold the IRA level - the point is to treat it like any
other asset."*

**The target governs the SURPLUS ONLY** - the draw taken beyond what spending needs, in order to
shrink the IRA or fill a limit. At or below the target that surplus goes to zero and **the IRA
reverts to being an ordinary source in the strategy's normal spending draw.** Not frozen, not
preserved, not held at a level.

| family | the surplus the target must switch off | at or below target |
|---|---|---|
| `bracket` / IRMAA / ACA | draws IRA up to the income ceiling whether spending needs it or not | stop filling the limit; keep drawing the IRA for SPENDING like any other account |
| `fixedpct` (IRA Draw) | X% of the original IRA balance | same |
| `fixed` (Reduce) | the amortization payment | same |
| `propwd` (Proportional +X%) | **`boost = spendGoal x pct`, IRA-only, added AFTER the proportional spending draw** (`optimizer_core.js`, propwd branch). A real surplus, and it never consults the target | drop the boost, keep the proportional draw |
| `ordered`, `split`, `gk`, `propwd` at +0% | none - they draw only what spending needs | nothing to switch off |

**Two things this corrects in items already written here.**
1. **`P107e`'s greying is mostly RIGHT, not a wholesale stopgap.** `ordered`, `split` and `gk` take
   no surplus draw, so no value of the target can change them and the field greying out is honest.
   The one wrong entry is **`propwd` with a boost**, which does take a surplus and ignores the
   target. Narrow the list, do not empty it.
2. **The at-target defect is sharper than "a hold rather than an optimization".** It is that the IRA
   LEAVES THE SPENDING CASCADE: `fillSpendingGap` funds the year Cash -> Brokerage -> Roth, and the
   IRA appears only as the last-resort spill inside `calculateWithdrawals`. Treating it like any
   other asset means it belongs in the normal draw, not at the back of the queue.

**And a third mode, which is not "stop" and not "fill":** once a threshold has been crossed
involuntarily, running to just under the NEXT one can beat both. The user's example - IRMAA Tier 1
crossed, the selected limit is Tier 3, and the better move may be to draw to just below Tier 2. The
Tier 1 premium is already paid, so the marginal cost up to the next cliff is tax alone.
**The codebase already does exactly this elsewhere**: the cyclic brokerage-harvest branch tops off
"whichever LTCG bracket the forced amount actually lands in (capture the room in the bracket you're
already paying for)". So it is a known-good shape here, not a new invention. See `P107h`.
This is also the companion the standing "a selected limit is a contract to FILL" rule needs: the
contract holds until the target is met, and after that the binding ceiling is the nearest cliff above
realized income rather than the one the user picked.

**Why the CHOICE of target matters** (`P107c`): it is where the plan stops managing tax brackets and
starts behaving like an ordinary portfolio. It is not a safety floor. The name follows the meaning -
`P107g`, decided as `IRA Target`. The two-mode structure with re-entry is what `P35`/`P104c`
"Phased" was always meant to be, and that is where it gets measured.


### Prerequisites - what has to be true before any of this is BUILT

*(user, 2026-09-05: "what defects should we fix before we make changes to the strategies?" This is
the answer, sequenced. `P104c` carries the shorter MODEL list - a harness can equalize around more of
this than a shipped change can.)*

| # | blocker | blocks | why it corrupts THIS work specifically |
|---|---|---|---|
| 1 | **`P28jf` / `P28jb`** - the withdrawal-timing trigger | `P107f` | `_useEarly = (_prevConv > 1000)` moves the whole SPENDING draw from month 11 to month 1 for the year after any conversion over $1,000. A target-tracking plan converts in its aggressive years and not in its passive ones, so **the flip fires exactly on the mode boundary** and the measured difference between modes carries a timing change nobody asked for |
| 2 | **`P100`** - the selection defect | `P107c` | `_convSavings` is null on every non-`⇌` row and `conveffect` ranks on `?? -Infinity`, so untwinned rows are dumped below every twinned one, and only 12 rows get a twin. Any "which target is best" read off the table inherits it |
| 3 | **`P87d`** - ACA overage reads low | `P107h` only | `tax.MAGI` carries no non-taxable-SS add-back. `P107h` is entirely cliff arithmetic - which cliff is next, and have we crossed it - and at the ACA cliff that arithmetic is on the wrong basis |

**On (1), state it precisely, because half of `P28j` IS fixed.** `P28jg` corrected the CONVERSION
leg - a converted dollar earned no growth in its conversion year - and the conversion month is now
growth-neutral deterministically and under GBM (`P28ji`: bootstrap median +$5,364, 0.057% of NW, not
building). `P28jh` shipped the control. **What remains is the trigger, and it drives the SPENDING
leg.** `P28jg` also removed that trigger's own justification: it existed so a conversion year would
get money out early for the Roth to compound, which is now a no-op, leaving only the cost - and the
spending leg wants to stay invested (late still +$345,427 NW on the canonical household post-`jg`).
So `P28jf` may close as "drop the trigger, default late" rather than the redesign it was scoped as.
**It needs one confirmation run on the post-`jg` engine before that is claimed:** `P28ja`'s 39-cell
evidence is pre-`jg`, and three research tables in this repo have stopped reproducing after an
engine change.

**Two data hazards. Neither is code, and neither will announce itself.**
- **Every figure in `research/CONVERSION_*.md` predates `P28jg`** and was measured on an engine that
  undervalued conversions, so they are CONSERVATIVE, not overstated. Same for pre-2026-09-02
  Proportional and Guyton-Klinger numbers, which `P104b1x` moved by +$241,868 and +$103,349 mean.
  Quote them as a floor or re-run them; do not carry them forward as current.
- **The `P85` fixture trap is aimed straight at this phase.** Its 124 counterexamples were never an
  engine defect: `iraBaseGoal: 0` was copied wholesale from another harness against a shipped default
  of $750,000. Under the new rule **the target CHOOSES THE MODE**, so a copied fixture value does not
  shift a number, it measures a different policy. Every fixture sets the target explicitly and prints
  it.

**Explicitly NOT blockers**, listed so nobody re-derives them: `P95a` (share-link load path),
`P73` (the strategy sort reads the label), `P91d` (MC controls in neither saved scenario nor share
URL), `P109a`/`P109c` (the sweep's grid edge - that is parameter search, not the rules), `P72` (the
first-year stub - a uniform approximation, so it moves levels rather than the comparison between
strategies).

**One process guard, not a defect:** `P104d` is not optional before anything here ships. `P103e`
caught a single-path winner reaching **0% bootstrap survival**, and a phased policy selected on a
median is that same shape of arm.


### Items

- [x] **P107a - the inventory. CORRECTED 2026-09-04 after the user caught an error.** The first
      sweep used `OPTIMIZER_GRIDS` keys as `inputs.strategy` values. `irmaaTiers` and `acaMultiples`
      are NOT strategies - they are sub-modes of `bracket` carried on `stratIRMAATier` /
      `stratACAMultiple` - so those runs fell through to the default branch and reported a false $0.
      The grid was also ABSOLUTE dollars, which tests whether the floor happens to bind rather than
      whether the strategy reads it, and it reported `bracket` as insensitive when it is not.
      **Re-run with the real dropdown values and the goal at 0.1x-2x of the STARTING IRA:**
      | tier | strategies | ending-IRA spread |
      |---|---|---|
      | reads it, reaches it | `fixed` | $3,057k |
      | reads it, rarely reaches it | `bracket` (Fed/IRMAA/ACA), `fixedpct` | $990k-$1,314k, only above 1x |
      | never reads it | `propwd`, `ordered`, `split`, `gk` | **$0 at every goal value** |
      `gk` was missing from the first sweep entirely.
- [x] **P107e - grey out the IRA Goal for the strategies that ignore it. SHIPPED v11.1732**
      *(user, 2026-09-04)*. `IRA_GOAL_BLIND_STRATEGIES` lives in `optimizer_core.js` next to the
      behavior and is exported, so the UI cannot drift from the engine. `toggleStrategyUI()` greys
      the label (`knob-na`), disables the input, shows a visible note, and hides the ⓘ suggestion.
      **The value is NOT cleared** - same reasoning as `rothGapFill`. Tooltip rewritten: it claimed
      "for all other strategies: a floor the optimizer will not draw below", which was false for all
      four. Pinned by one node test asserting BOTH directions, so deleting the goal logic from
      `bracket` fails rather than silently leaving the field enabled on a dead control.
      Browser-verified: all 7 strategies, the load path (`?str=ordered` arrives greyed with `ibg`
      preserved), badge green at 830.
      **RE-SCOPED TWICE 2026-09-05, and it survives mostly intact.** Under the final rule the target
      caps a SURPLUS draw, and `ordered`, `split` and `gk` take none - so greying the field for those
      three is honest and stays. The list loses exactly one entry: **`propwd`**, whose `+X%` boost is
      a surplus that ignores the target. When `P107f` lands, `IRA_GOAL_BLIND_STRATEGIES` drops
      `propwd` (or keeps it only at `propWithdraw === 0`, which is the same statement) and the
      pinning test gains that case.
- [ ] **P107b - promote the probe to a harness and a `research/` report**, with the sweep run across
      the P106 household set rather than the canonical one alone, and with the goal swept RELATIVE to
      the starting IRA (0.25x, 0.5x, 1x, 2x) rather than in absolute dollars - an absolute grid tests
      "does the floor bind" far more than it tests "does the goal help".
- [ ] **P107c - is a different goal better?** The optimization question. Needs a metric decision
      FIRST: by net worth the answer is trivially "set it high"; by `P106f`'s Roth+Brokerage+Cash it
      will not be. **Do not run this before that choice is made**, or it measures the metric rather
      than the goal.
- [x] **P107d - what the target MEANS. DECIDED 2026-09-05 by the user**, closing the three options
      this item was opened to weigh, and corrected twice inside the same session before it settled.
      **It caps the SURPLUS draw, not the balance.** Above it, draw hard toward it; at or below it,
      the surplus stops and the IRA is treated like any other asset in the normal spending draw.
      It binds every strategy that takes a surplus, not the three that happen to read it. Retiring it
      for the `P106f` bucket objective is OFF the table; leaving it a mostly-inert floor is off the
      table too. `P104c` measures the policy, `P107f` builds it, `P107g` renames it.
- [ ] **P107f - the surplus stops at the target; the IRA stays an ordinary asset** *(user,
      2026-09-05; the build item, and it should not start before `P104c` has measured the policy)*.
      Above target, take the surplus as hard as the strategy's own limit allows. At or below, the
      surplus is zero and the IRA draws for SPENDING like every other account. Re-enter the
      aggressive mode if the balance climbs back above.
      **Three pieces of work, in increasing size:**
      - **`propwd`**: gate `boost = spendGoal x pct` on the target. Smallest change in the phase, and
        the only one of the four greyed strategies that is greyed wrongly.
      - **`bracket` / `fixedpct` / `fixed` / `schedule`**: they already stop the surplus, via
        `IRAwd = min(yr.curIRA, room)` and Reduce's amortization. What they do NOT do is put the IRA
        back in the spending draw - `fillSpendingGap` funds the year Cash -> Brokerage -> Roth and
        the IRA is only the last-resort spill inside `calculateWithdrawals`. That is the real change
        and it moves money in every at-target year.
      - **`ordered` / `split` / `gk`**: nothing to do. They take no surplus, so the target has
        nothing to switch off, and `P107e`'s greying stays correct for them.
      **PRECEDENCE:** a selected limit is otherwise a contract to FILL (`findings.md`). The target
      ends that contract - and `P107h` is what replaces it, rather than a bare stop.
      Expect goldens to move on any household where the target actually binds.

- [ ] **P107h - the crossed-cliff top-off** *(user, 2026-09-05, and it may be worth more than
      `P107f` itself)*. Below the target the plan does not need to fill the SELECTED limit, but
      stopping dead is not obviously right either: if realized income has already crossed a lower
      threshold, drawing to just under the NEXT one captures room that is already paid for. The
      user's case: IRMAA Tier 1 crossed, limit set at Tier 3, and the better move may be to stop just
      below Tier 2.
      **Precedent, so this is a known shape rather than a new idea:** the cyclic brokerage-harvest
      branch already tops off "whichever LTCG bracket the forced amount actually lands in (capture the
      room in the bracket you're already paying for)". Same rule, different tax.
      Measure before building: the arms are STOP (surplus zero), FILL (today's selected limit) and
      TOP-OFF (nearest cliff above realized income), and the cliff set is federal brackets plus IRMAA
      tiers plus the ACA cliff. Whether the top-off should also apply ABOVE the target - i.e. as a
      cheaper ceiling than the one the user picked - is a separate question and is NOT in this item;
      `P100`'s selection defect is the reason to keep them apart.

- [ ] **P107g - rename it, and rewrite three pieces of copy that state the OLD meaning**
      *(user, 2026-09-05: "if it confused you, it may confuse a user")*. **NAME DECIDED BY THE USER
      2026-09-05: `IRA Target`**, over `Max IRA`, because the control is two-sided - the balance can
      be above it or below it and converges either way, and "Max" states only the ceiling half. It
      is user-facing, so it carries the label, the greyed note and the ⓘ suggestion. `ibg` stays as
      the URL key - saved links must round-trip.
      Three places say FLOOR or MINIMUM, all of them the meaning the user has now rejected: the field
      tooltip (`retirement_optimizer.html:315`, *"Minimum IRA balance to preserve ... a floor the
      withdrawal will not cross"*), the help section (`:1175`, *"sets a floor ... the minimum balance
      the optimizer will not draw below"*), and the `P107e` greying note (`:1013`). A changelog `<li>`
      for a shipped release is history and is NOT rewritten.
      Also re-examine the Extra Annual Roth Conversion tooltip (`:254` and `:1199`), which explains at
      length that conversions do NOT stop at the goal. Under a two-sided target that carve-out needs
      re-justifying, not copy-editing.
      **Copy half DONE 2026-09-14** (user: "The IRA Goal tooltip is wrong. I thought it had been
      reworded"): the field tooltip and the How to Use sentence now call it the balance to bring the IRA
      down TO, name what can still take it below (RMDs, an Extra Conversion, spending the other accounts
      cannot cover) and say Reduce reaches it in N years. The Reduce help line said "over the remaining
      simulation years"; `amortYears = nYears - y`, so it now says N years. The `P107e` changelog `<li>`
      stays as history. **Still open: the rename to `IRA Target`, and the Extra Conversion carve-out.**
- **Related:** `P85`'s broken RMD claim has 124 counterexamples, **all bracket strategies at a live
  IRA Goal** - so the goal is already implicated in a finding that broke. `P104c`'s phased-strategy
  question ("switch once the IRA Goal is reached and held") presumes a goal that binds; on six of
  seven strategies it does not.

## P105: a survivor's RMD basis - DONE, v11.1718  *(NEW 2026-09-03, user-reported)*

User, from a share link: *"In 2049 it looks like it does not calculate the correct IRA RMD. It
appears it's only calculating the RMD for 'Spouse' not 'You' because it's the year 'You' dies."*

- [x] **P105 DONE 2026-09-03, v11.1718.** `computeIncome` moves the decedent's IRA to the survivor
      at the top of the year while `P84l`'s basis reads the prior December 31 SPLIT, so for exactly
      one year per death the inherited balance was in nobody's basis - `yr.rmd1` is zeroed by its
      own `alive1` guard. Fixed by adding the decedent's prior year-end balance to the SURVIVOR's
      basis at the survivor's own percentage (the treat-as-own election, so a survivor under their
      RMD age still takes nothing). The term self-extinguishes once the decedent's account has been
      empty a full year, so no double count. Evidence, arms and the A/B table: findings.md, "One
      year of RMD went missing at every first death" (2026-09-03).
      **Measured:** user's plan 2049 RMD $10,148 -> $283,315; spend IDENTICAL in every arm, tax and
      ending wealth move. Single filers show zero differing years. Two pins re-derived with their
      direction argued (`GK` tax +$49,329; `P38` forced-IRA 30,943 -> 20,309 - DOWN is right, the
      backstop reaches less far), two tests added, one `test.critical` **verified to fail against a
      pre-fix copy** ($3,151 charged where $73,834 is required). Suites 411/61/22, 17 critical
      guards. The user's framing was one year off: `alive1 = age1 <= die1` is inclusive, so the
      DEATH year's RMD was always taken and the first SURVIVOR year was the broken one.
      **Open:** nothing. `P72` (start month) still owns the year-0 basis limitation `P84o` pins,
      which is a different approximation in the same neighborhood.

## P104: how much per-year freedom does the draw split need?  *(NEW 2026-09-02, user-raised)*

**The user's question:** *"the real question is whether Proportional itself should be improved (or
replaced). I suspect a winning draw strategy will require strategic choice of assets to draw from on
a per-annum basis - not an 'IRA then fill' or ordered strategy."*

Opened because the first half was already answered and the second half was not. `P51c/e` had shown
the **withdrawal split** is the oracle's dominant lever and that Proportional is not default-optimal.
What nobody had measured is the thing that decides what to BUILD: per-year freedom, or a few phases?

- [x] **P104a DONE 2026-09-02** - harness `.test_harnesses/split_expressiveness_harness.js`, 38,721
      sims, 10 cells. Expressiveness ladder over the oracle's own archetype menu: `k=1` (one
      archetype, exhaustive), `k=2` (one switch, exhaustive over pairs and switch year), `k=free`
      (the oracle's per-year descent). Base is Proportional +0%, which fixes spend by construction
      and is also GK's draw. Full table in `research/PERFECT_FORESIGHT_ORACLE.md` under `P104`.
      **`X-P3` RIGHT 10/10 and it is the cheapest result: one better CONSTANT beats Proportional in
      every cell, $139,928 to $1,155,056.** The shipped default is the wrong constant, not wrong for
      being constant.
      **`X-P1` RIGHT 7/10: one switch captures 85-100% of the entire per-year optimum.** So the
      answer to the question is "mostly phases, not per-annum".
      **RE-BASELINED 2026-09-02 on the corrected engine (v11.1701, after `P104b1x`):** `X-P3` is
      RIGHT in **8 of 10**, $112,096 to $642,131; Proportional is itself the best constant in both
      brokerage-heavy cells. `X-P1` unchanged at 7/10, and one switch now BEATS the per-year descent
      in five cells. Winners moved from `Cash` x5 to `I5C5` x3 / `B4C6` x3 / `I4B3C3` / `Cash` /
      `family` x2 - blends 7 of 10, so the SPLIT field is needed more. The numbers in the lines
      above are the old engine's; the report's "P104 on the corrected engine" subsection supersedes
      them.
      **The three exceptions are all brokerage-heavy and they are large** - `brokheavy @6%` gets
      $938,307 from two phases against $1,603,960 per-year, a $665,653 increment (42%).
      **The blend surprise:** the best CONSTANT is a blend in 4 of 10 cells (`B4C6` x3, `prop` x1),
      and no shipped family can express a blend. Cash-dominant wins 8 of 10, agreeing independently
      with `GAPFILL_SPLIT.md`'s `w=0` winning 65 of 82. **The account SPLIT field is needed even for
      a constant.**
      `X-P2` WRONG (median 5 distinct / 7 switches vs 4 / 6). `X-P4`'s blip-collapse operator is bad
      - negative in two cells - and nothing rests on it; `k=2` measures the same thing soundly.
      **Trust boundary:** every rung has perfect foresight, and the k=2-to-k=free increment is by
      construction the MOST hindsight-fitted number in the table. `P103e` is the standing proof that
      fitted complexity dies out of sample (ordered sequences: 0% survival under bootstrap).

- [ ] **P104b** - let a family state a fixed account-weight vector (the constant split). Smallest
      possible version of the `P103b2` SPLIT field: one vector, not 33. Worth $140k-$1.16M on this
      grid. Needs a sweep-grid decision (which vectors) and a UI label.
      **PLANNED 2026-09-02** in three PRs with a review point after `b2`, on the `P35` convention.
      Evidence and file:line for everything below: findings.md, "The constant split is a plug, not a
      solver" (2026-09-02). Codes: *vector* = `[IRA, Brokerage, Cash, Roth]` relative weights;
      *replay identity* = two runs agree to the dollar on every column (the `P103b2` bar).

      **Design, settled from the code, not open:**
      - The field is `inputs.splitWeights`, a 4-vector of non-negative finite numbers with a
        positive sum, normalized by `calculateWithdrawals` (`optimizer_core.js:464`). Relative
        weights, never dollars, for the reason the `oracleWithdrawalPlan` comment gives: a dollar
        draw is chosen against last iteration's tax and desyncs.
      - The family is `strategy: 'split'`: a branch in `planPrimaryWithdrawals` beside `propwd`
        that sets `order/weight/taxrate` exactly as the oracle hook does (`:2192-2196`), and the
        same weights at the oracle's mirror in `fillSpendingGap` (`:2587`). It binds where the
        oracle bound and nowhere else, because `P104a` was measured on that path and its numbers
        transfer only if the family reproduces it.
      - Everything else is the baseline's: `isBracketStrategy` false (so the forced-IRA fallback
        stays on and the `[40,60]` branch is never reached), IRA Goal ignored, no `+%` boost.
        Cyclic composes as with `propwd` (harvest years preempt). `'split'` joins
        `ROTH_GAP_EXCLUDED`: Roth is in the vector, so a Roth-gap clone would be a twin.
      - A malformed vector (share link, hand edit) falls back to balance weights AND raises a
        warning the page shows - the `gapFillWeights` convention plus a visible flag. A research
        input may throw; a family reachable from a URL may not.
      - `STRATEGY_SELECTION_FIELDS` gains `splitWeights` with an element-wise compare, not the
        scalar compare that silently matched every Ordered row once already (`:4875-4878`).

      **Acceptance, before any row exists:** `strategy: 'split'` with vector `V` replays
      `propwd 0 + oracleWithdrawalPlan.fill(V)` to the dollar, pinned over at least three vectors
      (one single-account, two blends) and two mixes, with cyclic off; a test that strips the field
      re-breaks the replay (the `rateBasis` pattern); the malformed-vector fallback is pinned.

      - [x] **P104b1 DONE 2026-09-02** *(PR 1, engine only, nothing user-visible - no version, no
            changelog; committed 2026-09-02 on `worktrees/planning-with-files-a83df3`)* - `inputs.splitWeights`, `_splitWeightsFor`, the `'split'`
            branch, the gap mirror (harvest years excepted), `totals.splitWeightsInvalid`,
            `ROTH_GAP_EXCLUDED` (exported), `STRATEGY_SELECTION_FIELDS` with an element-wise compare.
            Eight tests; suites **405**/61/22; counts reconciled. **Replay identity holds to the
            dollar** over four vectors and two mixes: the family IS the oracle path.
      - [x] **P104b1x DONE 2026-09-02, v11.1701.** The acceptance test found a shipped defect
            (findings.md 2026-09-02, "The gap fill funds a Cash- or Roth-funded year twice"): pass 2
            sizes its gap from an income sum that omits pass 1's Cash and Roth draws, so those
            draws are made twice and the surplus is refunded, and with Max Conversion on it is
            CONVERTED - Proportional +0% converts $7.8k, $7.2k, $6.2k, $3.5k a year in
            `defaults3x @6%` and should convert nothing. Sized on a one-line scratch copy, ten
            cells, real after-tax wealth, spend identical: **Proportional +$241,868 mean (up 8 of
            10), Guyton-Klinger +$103,349**; Fill Bracket, IRA Draw, IRA-only split and Ordered
            exactly $0. `P104a`'s `Cash` winner LOSES in 7 of 10 on the corrected engine, and the
            `P51`/`P103a` gap tables were measured on the distorted path in both arms.
            **Path, revised 2026-09-02 after the user's policy** (*"anything that provably improves
            outcomes and/or run-time performance, or correctness is acceptable. Maintaining backward
            compatibility is nowhere on the list of objectives"*): the three-step staging behind a
            research flag was compatibility caution and is withdrawn. **Fix it directly** - the one
            line in `fillSpendingGap`, the `P104b1` pinned-defect test updated to the corrected
            numbers, golden fixtures regenerated, a changelog entry telling users their Proportional
            and Guyton-Klinger numbers moved and why, version bump - then re-run `P104a` and the
            `P103a` headline cells so the yardstick is measured on a correct engine. A harness in
            `.test_harnesses/` still ships with it, because the A/B is the proof, not because old
            plans need sparing.
            **DONE 2026-09-02 (user: "Go ahead with the fix"):** the one line, Ordered's comment
            rewritten as history, three pins re-derived (`P35n` sequence premise, GK triple, `P38`
            forced-IRA), two `test.critical` guards, suites **406**/61/22, changelog + page entry
            marked behavior change, v11.1701. Goldens untouched - they pin enumeration, not results.
            Findings: "The phantom-gap fix landed" (2026-09-02). **Re-baselines DONE 2026-09-02:**
            `P104a` (constants beat Proportional in 8 of 10, blends win 7, Proportional itself best
            in both brokheavy cells) and the `P103a` yardstick (controlled declining run: median gap
            1.94% -> 1.29%, basis extremes 2.23%, cells >=5% 17 -> 13, max conversions-only gain
            9.55% -> 2.34%, zero negative gaps), both in `PERFECT_FORESIGHT_ORACLE.md` with the old
            tables kept and an engine note at the top. **Still open:** the A/B harness in
            `.test_harnesses/` (the proof lived in the session scratchpad), and `P103d`/`P103e`
            re-runs on v11.1701 before their arm ships - GK's draw is the draw the defect distorted
            most.
      - [x] **P104b2 DONE 2026-09-03.** Report `research/CONSTANT_SPLIT.md`, harnesses
            `split_fine_harness.js` (8,640 sims) and `split_mc_harness.js` (21,600 sims), rows in
            `research/README.md` and `research/HARNESSES.md`. Ran on v11.1718, and the `P105`
            delta was MEASURED first, not assumed: 20 of 30 arm-cells move, all down, up to
            $110,611 and ARM-DEPENDENTLY, so within-cell gaps shift ~$32k. `k=1` numbers here
            supersede `P104a`'s; they must NOT be read against its `k=2`/`k=free`.
            **(i) DONE earlier.** **(ii) `F-P1` WRONG and that is the finding:** the menu leaves a
            median **76.4%** of the achievable constant-split gain unclaimed (up to 604%), and
            finds NOTHING in 3 of 30 cells where the fine grid finds $354,823-$636,049. So the grid
            could not have been read off `P104a`'s winners, which is exactly why (ii) existed.
            `F-P2` RIGHT 30/30 (every winner a blend), `F-P3` RIGHT (basis moves size not identity,
            so **no per-basis rows needed**), `F-P4` RIGHT (18 winners over 30 cells).
            **(iii) `V-P4` RIGHT 6 of 6 - the kill switch did NOT fire, `b3` may proceed.** `B9C1`
            (90% Brokerage, 10% Cash) beats Proportional +0% at the median in all three MC modes
            with survival held in every cell, median **$747,009**. `V-P3` RIGHT 18/18, `V-P1` RIGHT
            (Cash loses survival in 1 of 6 bootstrap cells, median-best in 0 of 6).
            **The one thing to carry into `b3`:** the single-path greedy cover's FIRST pick
            `B7C2R1` wins **1 of 6** out of sample for $55,047 against `B9C1`'s 6 of 6 - the
            in-sample ranking inverts, `P103e` repeating. And **no vector holds the p10 floor
            everywhere** (-$123,599 to -$516,573): a fixed split lifts the median and holds
            survival but can cost in the bad case, which belongs in the UI copy, not a footnote.
      - [ ] **P104b2 (superseded item text below, kept for the original scope)** *(PR 2, research, GATES b3; runs on the `P104b1x` engine or its winners
            inherit the confound)* - four measurements, predictions first.
            (i) Recover `P104a`'s per-cell `k=1`/`k=2` winners: the harness prints them and the
            report kept only aggregates (re-run 2026-09-02, results in progress.md).
            (ii) Fine `k=1`: the 3-simplex at 10% steps is 286 vectors; 286 x 10 cells is ~3.5 s.
            Add basis arms (b20/b80): `P104a` had none, and the split's whole cost is basis.
            (iii) Monte Carlo selection, new `.test_harnesses/split_mc_harness.js` on
            `gk_drawrule_mc_harness.js`'s structure: the archetype menu + the top fine-`k=1`
            candidates + Proportional `+0%` as incumbent, GBM / bootstrap / AAM, 100 paths, same
            seed and paths per arm, `CashReserve: 0` controlled. Median, 10th percentile, lifetime
            spend and survival - not an argmax. This DISCHARGES `P104d` for the constant split.
            (iv) Report `research/CONSTANT_SPLIT.md` + its `research/README.md` row, named for the
            subject; codes defined up top. Output: a recommended grid of 3-4 vectors with the
            survival that justifies each, and the row/run cost it adds.
            **Predictions, recorded before any of it runs:**
            `V-P1` `{Cash:1}` - single-path winner in 5 of 10 - fails survival under bootstrap in
            at least one cell where Ordered CIBR did, and is not median-best there. Its phase-2
            spill is Cash then IRA, Brokerage, Roth: CIBR's shape (`:593-600`).
            `V-P2` the fine simplex beats the 10-archetype menu in most cells, by under 10% of the
            `k=1` gain - the menu was close enough.
            `V-P3` the MC median-best vector is a blend (two or more non-zero accounts) in most
            cells, never a single account.
            `V-P4` at least one vector beats Proportional `+0%` at the median with no worse survival
            in every mode in 4 or more of 6 cells. **If `V-P4` is WRONG, `b3` does not proceed and
            `P104b` closes as "no robust constant".**
      - [ ] **REVIEW POINT (user) - LIVE 2026-09-03, the numbers are in hand.** Two decisions: the
            grid and the label. **Recommended grid, in evidence order:** `B9C1` (6/6 cells, median
            $747,009, survival never worse), `B7C1R2` (5/6, $784,269, smallest floor damage
            -$123,599), `B6C2R2` (5/6, $677,832), and `I5C4R1` (4/6, $261,694) as the one
            IRA-leaning row. **Do NOT ship** `B7C2R1`, `Cash`, `Brok` or `I5C5`. Full evidence:
            `research/CONSTANT_SPLIT.md`, "What this recommends".
            (original text) - two decisions, both with the `b2` numbers in hand: the grid
            (which vectors ship as rows) and the family label. Label candidates: **"Fixed Split"**
            (recommended: plain words, no acronym), "Set Split", "Custom Mix". The panel is four
            fields, IRA / Brokerage / Cash / Roth, relative, any scale.
      - **REMOVAL MANIFEST for Fixed Split**, moved here from the header of `optimizer_ui.js`
            on 2026-09-25 (P134): a checklist of file positions rots in source and belongs with the
            phase that would act on it. Every site is tagged `P104b3` (the sweep family, on probation)
            or `P104b1` (the engine input, which stays if only the family goes).
            - `optimizer_core.js` ENGINE (`P104b1`): `_splitWeightsFor()` (the vector validator and the
              order/weight shape), the `strategy === 'split'` branch of `planPrimaryWithdrawals`, the
              gap-fill mirror of the same weights in `fillSpendingGap`, `totals.splitWeightsInvalid`,
              `'splitWeights'` in `STRATEGY_SELECTION_FIELDS`, the element-wise `'split'` compare in
              `sameStrategySelection`, and `'split'` in `ROTH_GAP_EXCLUDED`.
            - `optimizer_core.js` SWEEP (`P104b3`): `SPLIT_VECTORS`, `SPLIT_ACCOUNT_LABELS`,
              `splitVectorLabel`, `splitVectorSortVal`, `OPTIMIZER_GRIDS.split`, the `splitFeature`
              flag to `splitFamily` in `sweepOptions`, `describeSelection`'s `case 'split'`, the
              `splitFamily` option and family loop and `addOffGrid` guard in `buildStrategyFamilies`,
              `offGridParamFor`'s `case 'split'`, and the three exports.
            - `optimizer_ui.js`: `SPLIT_FEATURE` and the flag it passes to `sweepOptions`, `getInputs`
              `splitWeights`, `toggleStrategyUI`'s `#ui-split` line, `applyNerdKnobVisibility`'s menu
              entry, the `loadOptimizerResult` adopt branch, the four `OPT_LONG_TO_SHORT` keys, the
              `applyScenario` array case, and `generateSplitPresetOptions` / `onSplitPresetChange` /
              `syncSplitPresetFromFields` / `onSplitFieldInput` / `updateSplitMixNote` /
              `SPLIT_FIELD_IDS`.
            - `retirement_optimizer.html`: the `#strategy-opt-split` option, the `#ui-split` panel, the
              DOMContentLoaded menu build.
            - `optimizer_core.tests.js`: the four `P104b3:` tests. `P104b1`'s engine tests stay.
            - `research/CONSTANT_SPLIT.md`, `.test_harnesses/split_fine_harness.js`,
              `.test_harnesses/split_mc_harness.js`.
      - **PROBATION CONTINUES, un-gating PARKED (user, 2026-09-26).** Their call, in their terms:
            *"Fixed Split is on probation. I'm not convinced it's better or will be clearer to a user
            and the real win will be to implement e-ORP style analysis rather than adding another
            opaque withdrawal strategy. Another problem with fixed split is its fixed nature. As asset
            balances change, it seems natural that the optimal draw will change."*
            So `P104c` is not scheduled: the feature stays behind `?nerdknob=split`, the removal
            manifest above stays current, and the case that would change this is not another bake-off
            but a per-year draw that follows the balances - which is `P103c`'s search, not a vector.
      - [x] **P104b3 SHIPPED 2026-09-03, v11.1719, NERDKNOB-GATED** (user: *"any new
            strategy/experimental feature should be guarded by nerdknob until it's been fully
            fleshed out"*). Four vectors in `SPLIT_VECTORS`; family emitted only on
            `splitFamily: true`, which the Optimizer passes behind `NERD_KNOBS`; **`MC_GRIDS` carries
            no `split` at all** because MC has no knob. Gate-off is the default, so **both sweep
            goldens pass untouched** and the browser capture this item budgeted for is not needed
            yet. Share keys are four scalars (`swi`/`swb`/`swc`/`swr`), not the packed `sw` below:
            the share pipeline is DOM-driven and a hand-written parse is `P95`'s defect shape.
            Suites 415/61/22, four tests added. Found and fixed a live defect while building -
            findings.md, "The row's strategy selection is a hand-kept list".
            **Un-gating is its own task:** add the vectors to `MC_GRIDS`, drop the `NERD_KNOBS`
            condition, regenerate both goldens, write the changelog entry and the README strategy
            paragraph (both deliberately skipped while gated).
      - [ ] **P104b3 (original scope, kept for the un-gating checklist)** *(PR 3, product)* - rows in `OPTIMIZER_GRIDS` and `MC_GRIDS` (`:5378`,
            `:5384`), labels and `paramSortVal`, `offGridParamFor` for the user's own vector, the
            `#ui-split` panel + `toggleStrategyUI`, `getInputs`, share key (`sw`), `applyScenario`,
            the row-click adopt path (`optimizer_ui.js:2509`), MC `_label`, golden regen (MC via
            `sweep_golden.gen.js`; Optimizer via the four-state browser capture in
            `sweep_golden.import.js`), README strategy paragraph, `ARCHITECTURE.md` section 3a, one
            changelog entry (~150 words), the four version sites, the three count sites.
            **Budget:** the Optimizer is at 1,711 runs against its 1,500 cap already; `G` vectors
            cost ~`4G` rows over the clone passes (3 vectors = ~12 rows, +7% on 179). Rule `C1`: if
            anything is trimmed to pay for it, the page says so; no arm is dropped on a predicted
            winner. Rule `C2`: deterministic truncation order.
      - **Out of scope here, named so it is not re-derived:** the `+%` boost on a split; a per-year
        vector (that is `P103b2`'s field, gated by `P104e`); the switch, which `P104c` owns and which
        is NOT a dated `splitAfter` - the user re-scoped it 2026-09-05 to a target-tracking mode with
        re-entry, so the switch year is neither known in advance nor unique.

- [ ] **P104c - RE-SCOPED 2026-09-05 by the user. Phased is TARGET-TRACKING, not one dated switch.**
      *("as effectively as possible reduce the IRA, thereafter use whatever spend strategy produces
      the best total outcome AND if the IRA rises above the target, go back into aggressive mode")*
      Two modes and a threshold, with re-entry. `splitAfter: { year, weights }` cannot express it:
      the crossing year is not known in advance and there can be several. This is the same policy
      `P107` just defined - `P104c` measures it, `P107f` builds it, and neither should start before
      this measurement exists. The user's ask is explicit: *"it would be great to model this proposed
      behavior without having to build it all."*

      **IT CAN BE MODELLED WITH ZERO ENGINE CHANGE.** Two per-year research inputs already exist,
      both preempt the strategy chain, and both fall through on a null entry
      (`_oracleWithdrawalPlanFor` returns null for a missing year, `_schedulePlanFor` likewise) - so
      they compose DISJOINTLY, one vehicle per year. Between them they cover the whole board:

      | mode's family | vehicle | note |
      |---|---|---|
      | Fill Bracket / IRMAA / ACA | `schedulePlan[y].ordTarget` | exact, and **path-INdependent** - an income ceiling stays valid whatever the balance does |
      | IRA Draw, Reduce | `schedulePlan[y].iraDraw` | exact, path-DEpendent (a compiled dollar amount) |
      | Guyton-Klinger | `schedulePlan[y].iraDraw` + `scheduleOptionsForRun`'s `spendRule:'gk'` | carries the RULE forward, not the realized numbers (`P103b5b`) |
      | Proportional | `oracleWithdrawalPlan[y] = {prop:true}` | exact |
      | Ordered | `oracleWithdrawalPlan[y] = {seq:[...]}` | exact |
      | Fixed Split | `oracleWithdrawalPlan[y] = {IRA:w, Brokerage:w, Cash:w, Roth:w}` | exact |

      `compileScheduleFromRun` + `scheduleOptionsForRun` already build the first three from a
      finished run, and `schedule_replay_harness.js` already pins the replay identity, so none of
      that is new code either.

      **Recipe.** (1) Run arm A (aggressive) and arm B (passive) separately. (2) Mode vector `m[y]`:
      A while `IRA > target`, B at or below, back to A on re-crossing; seed it from A's own path.
      (3) Splice - A-years from A's vehicle, B-years from B's. (4) Run the spliced plan, read the
      realized IRA path, recompute `m`, repeat **to a fixed point** (2-4 passes expected; report
      non-convergence, never cap it silently). (5) Score against A alone, B alone, and the `P103a`
      per-year oracle ceiling. (6) Inner loop over passive candidates picks the best-NW B per
      household - that is the "whatever produces the best total outcome" half.

      **Three constraints, all real, all from the engine:**
      - `cyclicEnabled` throws against both vehicles, so the model runs cyclic OFF. Equalize the arms
        against that, per the standing bake-off rule.
      - **Prefer a CEILING family for the aggressive mode.** Its entries never need recompiling as
        the path moves, so only `m` iterates. A quantity aggressive arm (Reduce) has its dollars
        recompiled every pass, which is where a fixed point can fail to exist.
      - The below-target arms are **STOP** (surplus zero, IRA back in the normal spending draw) and
        **TOP-OFF** (`P107h`: run to the nearest cliff above realized income). "Hold the balance at
        the target" was an earlier misreading of the user and is NOT an arm - the IRA is an ordinary
        asset down there. Today's engine is a third thing, and not a candidate: it stops the surplus
        AND leaves the IRA at the back of the gap-fill queue.

      **PREREQUISITES for the MODEL** - shorter than `P107`'s build list, because a harness can
      equalize around most of it. Full reasoning under `P107`, "Prerequisites".
      - **Pin `forceWithdrawTiming` on every arm and report the pin.** Shipped by `P28jh`, share key
        `fwt`, and it is a plain input so a node harness sets it directly. **Never run this on
        Automatic:** `_useEarly = (_prevConv > 1000)` flips the whole spending draw ten months on the
        year after a conversion, and a target-tracking plan converts in aggressive years and not in
        passive ones - so the flip lands on the mode boundary this phase exists to measure.
      - **Score on an explicit metric written into the harness, never the Optimizer's ranking**
        (`P100`: untwinned rows sort below every `⇌` row rather than on their merits).
      - **Set `iraBaseGoal` explicitly in every fixture and print it** (`P85`: `iraBaseGoal: 0`
        inherited from another harness against a $750,000 default broke a 186-of-186 claim). Here it
        is worse than a wrong number - the target picks the MODE, so a copied value measures a
        different policy.
      - `cyclicEnabled` off: both vehicles throw against it.
      - Do not cite `research/CONVERSION_*.md` as current - every figure in it predates `P28jg`.
      - `P87d` is NOT a blocker for the model unless an ACA arm is in the grid. If one is, say that
        the ACA overage reads low rather than quietly reporting it.

      **Policy or hindsight?** The mode rule is evaluated forward from the realized balance, so the
      SWITCHING is a policy someone could adopt. Choosing which passive family is best per household
      is the same hindsight the shipped sweep already has - no worse, but say so rather than claiming
      more. Cost is roughly 6 candidates x 4 passes x 5 households plus baselines, a few hundred
      sims, which is nothing next to a sweep.
      `P104a`'s 85-100%-of-ceiling result stands as the prior, but it measured ONE switch on the
      pre-v11.1701 engine; re-entry is untested and the engine has moved.

- [ ] **P104d** - Monte Carlo pass on whatever `P104b`/`P104c` pick, BEFORE anything ships. Not
      optional: this is the exact shape `P103e` caught, where the single-path winner reached 0%
      survival. Reuse `gk_drawrule_mc_harness.js`'s structure.

- [ ] **P104e** - only after the above, and only for brokerage-heavy mixes: is the per-year increment
      real out of sample, or is it hindsight? If hindsight, the per-year SPLIT field is not worth
      building and `P103b2`'s hole can be closed as "constant + one switch is enough".

## P103: the ceiling, then the rules  *(NEW 2026-09-01, user-raised, O0, MEASURE FIRST)*

**The user's question, 2026-09-01:** *"Ultimately what I think is best is to exhaustively solve for the
'ideal' solution - determine what that cost is and then decide how to change the UI/search/tool. The
problem is that I am not confident the engine has the right plumbing to begin with. It is imbued with
several specific withdrawal strategies, and I'm fairly convinced that no single strategy really is most
effective. Is there anything in the proposed steps ahead that will actually produce a better financial
plan as opposed to tweaking around the current architecture and UI?"*

**The answer, verified by seven independent readers and three adversarial passes (2026-09-01;
session-local transcripts, summarized in the six lines below):** the
study already exists and priced the gap; the plumbing mostly exists with two named holes; no single
strategy is optimal though one is often close; and as previously sequenced almost nothing planned
would move a computed number. This phase reorders around the result. `P75` and parked `P5` are merged
into it; `P51` is its origin.

### Reading guide - every term used below, defined once  *(added because "oracle" was never explained)*

| term | meaning |
|---|---|
| **oracle** | a search that is allowed to CHEAT: it is handed the entire future return path (the assumed 6% / 2.5% every year) before it chooses anything, then picks, year by year, how much to convert and which accounts to draw from, re-running the whole multi-decade simulation for every candidate. Because it knows the future, what it finds is a CEILING no honest strategy can beat on that path. It is not a strategy anyone can follow - real retirees do not know next year's returns - so it is research-only and default-off. Its one product is the GAP. The name is the computer-science sense: a hypothetical machine that answers a question you cannot otherwise answer, used to bound what is possible |
| **gap** | how far a shipped strategy's best row sits below the oracle, as a percentage of real after-tax wealth, and which lever the shortfall is made of (conversion timing vs draw mix) |
| **lower bound** | the oracle's search is coordinate descent over a fixed menu - local and coarse - so the TRUE ceiling is at least as high as what it reports. Every gap number is therefore conservative: the real gap is >= the printed one. Cyclic rows beating the oracle in one cell (`defaults @6%`) is the proof |
| **cell** | one complete scenario: one household, one account mix, one spend rate, simulated over its WHOLE horizon (33 years, 2026-2058, in the harness). A cell is a plan, not a year |
| **sim** | one full-horizon run of `simulate()`, ~1.2 ms on the dev box. Every oracle candidate is a full re-simulation, because year t's choice changes every later year's state |
| **regime** | a region of (mix, wealth, basis, spend, life-phase) where one fixed rule wins. `P35n` found the endgame regime; the tail rule flips at roughly $2M of endgame assets |
| **arm** | one row of the Optimizer sweep. A rule ships as an arm, marked, so the table can find it; it never ships as a silent default |
| **`to_brokerage`** | withdraw more than spending needs and DEPOSIT the excess into the taxable brokerage account. A year's surplus has three possible homes - Cash, Roth, Brokerage - and the engine reaches all three, but Brokerage only BY RULE: `convertExcessToRoth` sends IRA-sourced surplus to Roth, `surplusToBrokerage` reinvests Cash Reserve overflow, cyclic banks its harvest there, and anything left lands in Cash. **The hole is per-year CHOICE, not the destination**: no hook lets a schedule decide, year by year, to over-withdraw and bank the excess in Brokerage. e-ORP calls this `to_aTax` (its name for the after-tax account); renamed here 2026-09-01 (user) because "aTax" reads as a tax, not an account |

### What the evidence says, in six lines  *(sources: `research/PERFECT_FORESIGHT_ORACLE.md`, `research/ENDGAME_DRAW_ORDER.md`)*

1. **The gap is priced, and `P103a` re-priced it DOWN.** Best shipped row vs oracle on engine
   `1b7b366`: median **1.58%** at default basis (1.13% at 20% basis, 0.90% at 80%); 0-1.58% in non-GK
   cells, 0.35-20.9% under GK strain. Dollars: **+$856k** (brokheavy @6% b20, split) and +$331k
   (defaults3x @6% b20, conversions); the old **+$1.078M** headline cell is now +$122k. Mix-dependent:
   IRA-heavy is still conversion timing (96% at defaults3x @4%); **everywhere else the withdrawal
   split is now the larger lever**, which is the reverse of the first run.
2. **The yardstick is re-baselined** (`P103a`, 2026-09-01). Both halves re-run on engine `1b7b366`:
   418,289 sims, 373 s, 45 cells. `S3-P2` flipped WRONG -> RIGHT, `B-P4` RIGHT -> WRONG. `P51d` is
   closed in the same file: an equally-costed search of a different shape beats the descent by at most
   **0.013%**, so "lower bound" is near-tight on the conversion axis and the split axis is uncovered.
3. **The plumbing exists with two holes that matter.** `oracleWithdrawalPlan[y]` and per-year
   `extraConversionAmount[y]` are on `main`, default-off, node-only. Monte Carlo already spreads
   inputs into every path (`mc_engine.js:402`). Not expressible: `to_brokerage` (surplus to brokerage
   by per-year choice rather than by cyclic's rule) and converting LESS than the base family's own rule - the per-year amount is
   EXTRA on top. Against e-ORP's six decision families the engine covers two.
4. **No single strategy is optimal; one is often close.** Winners differ by cell; Ordered CBRI sits AT
   the ceiling in brokheavy @4% (gap 0.00%); a cyclic row still beats the oracle in defaults @6%.
   Re-measured 2026-09-01: across the six non-GK default-basis cells the best family is **Ordered in 3,
   IRA Draw in 2, Reduce in 1** - the old "IRA Draw wins 5 of 6" no longer holds.
5. **Three unconnected attacks on one problem.** `P51` (research, done, drifted), `P75` (planned; never
   references `P51`; a different control variable; proposes plumbing that already exists - `P75d`'s
   "withdrawals do not [accept per-year arrays]" is FALSE), and parked `P5` (the phase `P51`'s own
   record names as "the shipping phase if a schedule column is ever productized").
6. **This produced a better plan exactly once, and that is the template.** `P35n`: oracle as ceiling,
   four static rules as candidates, 108 cells, 27k sims, 11 s. Cash->Roth->Brokerage won 88 of 108,
   **+$222,745 median**; the oracle added only +$26-29k over it; the oracle's whole-life shape was the
   WRONG guess for that regime. It shipped as the 🅡 arm (v11.1642). **A fixed rule captured ~90% of
   the expressible ceiling. The exhaustive solve is the yardstick, not the product.**

### What the ideal costs, stated so it cannot be misread

One cell = one whole plan, all 33 years. The oracle optimizes that plan by running about **9,300
full-horizon simulations** (measured 2026-09-01: 418,289 sims / 45 cells; 373.4 s / 45 = 8.3 s per cell;
0.89 ms per sim). Why ~9,300: 33 years x ~25
conversion candidates per year x up to 6 passes x 3 seeds for the conversion axis, plus 10 draw
archetypes x 33 years x 4 rounds for the split. **So: ~8.3 s for a whole 33-year plan on the dev box
(Ryzen AI 9 HX 370), ~29-50 s at the 3.5x-6x slower single-core target. Per PLAN, not per year.** And
what comes out is not "the ideal plan": it is the best schedule IF the future is exactly the assumed
path, and a lower bound on even that. Sixty seconds buys the yardstick for one plan. Not interactive;
a research instrument and a ship-time check.

### Stages - gated, in order

- [x] **P103a DONE 2026-09-01** - the oracle re-run on engine `1b7b366` (418,289 sims, 373 s) and the
      "lower bound" sized. `PERFECT_FORESIGHT_ORACLE.md` is now the second run throughout, with a
      before/after table. **Three results that change what comes next:**
      **(a) the gap closed by itself** - median best-family gap 4.35% -> **1.58%** at default basis,
      and the +$1.078M headline cell is now +$122k. Three shipped fixes landed between the engines and
      all push the same way (`P84` RMD/fee basis, `P88` conversions into MAGI, `P87c` ceiling fill);
      attributing the collapse to any one of them is NOT measured and would need a bisect.
      **(b) the dominant lever flipped** from conversion timing to the **withdrawal split** in most
      cells; the four largest single gains in the run are all split.
      **(c) `P51d` is closed** by a new harness, `.test_harnesses/oracle_crosscheck.js`: Arm A re-runs
      the descent in-process, Arm B is a random-restart search with block/shift/scale/swap moves at $1k
      grain on the SAME measured sim count. Arm B never finds materially more - max **+0.013%** at 3x
      budget, and it is WORSE in one cell. `X-P1` RIGHT 5/5, `X-P2` and `X-P3` WRONG. One-directional:
      it shows an equally-costed different search cannot beat the descent, not that the descent is
      optimal, and it says nothing about the split axis.
- [x] **P103b COMPLETE 2026-09-01** - all of `b1`-`b5c` done; `strategy: 'schedule'` exists and
      carries every shipped family's spend and IRA draw. **One field never built: the account SPLIT**,
      which is what still stops Proportional and Ordered from being carried. `P103e` made that less
      urgent - the shippable result uses existing families and needs no schedule at all - so the split
      is now only needed if `P103c` proceeds. `P103b1x` below is a separate PRODUCT question.
      ORIGINAL SCOPE, kept for the record: **RESTRUCTURED 2026-09-01 (user).** Was "close the two plumbing holes". Two user
      corrections reshaped it, both right, both measured before being written down:
      **(i) surplus ROUTING to Brokerage is already shipped three ways** - `cyclicEnabled`,
      `CashReserve != null` (a buffer of 0 sends all of it), and an Ordered brokerage-first sequence
      (`optimizer_core.js:2774`). `P103a` armed none of them, so it compared Brokerage-banking arms
      against Cash-banking ones. Probe on `defaults @6%`: `CashReserve: 0` hands the best non-cyclic
      row **+$84,322** and collapses cyclic's edge from **$98,770 (2.98%) to $14,448 (0.42%)**.
      **(ii) over-withdrawal is already shipped too** - `IRA Draw x%`, any bracket fill whose limit
      sits above the spend need, and `Reduce N yrs` all draw more than the year needs. What is
      missing is not the ability but the FREEDOM: one `x`, one limit, one `N` for the whole plan,
      with the year-to-year shape imposed by the rule. Never an arbitrary per-year magnitude.
      **User, 2026-09-01:** *"if the goal is a strategy with ultimate flexibility perhaps that should
      be built (even if only used internally)."* Agreed, and scoped **measure-first** at the user's
      choice.
- [x] **P103b1 DONE 2026-09-01** - the measurement, and it CLOSED hole (i). `oracle_harness.js
      --full --reserve0` over all 45 cells (391,160 sims, 359.6 s; flag is opt-in so a bare run still
      reproduces the published report). **Negative gaps 1 -> 0**: hold surplus routing constant and no
      shipped row beats the ceiling, so "routing is outside the oracle's menu" was a harness confound,
      not an engine hole. **`surplusTo` therefore drops out of `P103b2`/`P103b3`.**
      **Three results that outrank the one it was run for:**
      **(a) the routing setting is worth more than the gaps this study measures.** Arming the reserve
      moves the base row +$100,653 / +$84,322 / +$120,124 / +$86,332 in four of the six headline
      cells, and **changes which strategy wins in four of six** (`defaults @4%` Reduce 17 -> IRA Draw
      11%; `thirds @4%` IRA Draw 5% -> Ordered CBRI).
      **(b) the gap gets WIDER, not narrower** - median 1.58% -> **2.03%** at default basis - because
      the oracle exploits Brokerage banking better than the rules do. Per cell it moves both ways:
      `defaults @4%` 0.64% -> 2.03%, but `defaults3x @4%` 1.58% -> **0.28%** and `thirds @4%` 0.49% ->
      **0.00%**.
      **(c) `P103a`'s attribution claim is retired.** `defaults3x @4%` was the one cell where
      conversions carried 96% of the gain; with routing equalized its conversions-only gain falls from
      +$14,297 (0.19%) to **$825 (0.01%)** and its decomposition flips to split-dominant. **With
      surplus free to compound in Brokerage the withdrawal split dominates in all six headline
      cells.** The b20 conversion prizes are untouched (`defaults3x @8% b20` still 13.49%).
      **Which run is the yardstick depends on the question, so both are kept.** The bare run is what a
      user actually gets (the reserve is unset by default); `--reserve0` is the only control that
      holds routing constant, so **`P103d`'s bake-offs use it** and anything phrased as "what a plan
      leaves on the table" uses the bare run and says so.
- [x] **P103b1x** - **DONE v11.1702.** Was: NEW, user-visible, NOT decided here. Leaving Cash Reserve blank costs
      **$84k-$120k** of real after-tax wealth in four of six headline cells and changes which strategy
      the tool would recommend. Whether the shipped default should change from blank (legacy
      all-to-cash) is a product question with a changelog entry attached, not a research one. Needs
      its own measurement across the wider Stage-1 grid before anyone proposes a new default.
      **MEASURED 2026-09-02 on v11.1701** (user asked for a default proposal): 12 cells (six mixes
      including a $790k `small` plan, 4%/6%) x 5 families x 8 reserve sizes, 480 sims, plus Monte
      Carlo (100 paths, GBM + bootstrap, six cells, Proportional and GK, 12,000 sims). **`0` is
      never worse than blank in any of the 60 family-cells (worst delta $0) and is best or tied in
      every family: mean +$243k (GK) to +$1.06M (Ordered) real after-tax; survival unchanged.**
      Every dollar of buffer costs: `$10k` gives up $8k (GK) to $135k (Ordered) of that gain on
      average with worst cases of -$29k to -$53k; `0.5x` and `1x spend` are the worst choices
      tested. **Proposal: default `0` - routing on, no floor - "Off" kept for the legacy behavior,
      the "Cash Reserve active" warning retired.** Not measured: DRIP off, cyclic, 8% spend, and
      any real-world liquidity preference the engine does not model. Findings 2026-09-02, "A Cash
      Reserve of 0 beats blank everywhere".
      **DONE 2026-09-02, v11.1702 (user: "setting the default to 0 is fine").** Default 0, the
      load-time warning retired, a `CashReserve` column in Annual Details (the field the user
      remembered was `-cashBreach`, a hidden flag; the held amount was never logged). The user's
      "larger unspent Brokerage" intuition checked before approval: composition yes, cost no - the
      step-up erases terminal gains and lifetime realized gains are identical. Stance recorded: Cash
      Reserve is one vehicle, Roth is the backup; no emergency-spending feature.
      **Follow-ups shipped same day:** `DRIP` + `SurplusBrok` + `SumBrokIn` columns and the
      BrokerageG tooltip (the reconciliation identity is now a test); Balances chart Scale
      linear / log10 / log2. **Open:** a gains-attributable-to-contributions column needs a
      shadow sub-balance (modeling choice: pro-rata draw attribution), not built.
- [x] **P103b2 DONE 2026-09-01** - `strategy: 'schedule'` is built, and the acceptance bar is met
      for the families it covers. Research input, default-off, node-only, on the
      `oracleWithdrawalPlan` discipline. Per-year entry `{ ordTarget, kind, rateBasis? }`; suites
      **389**/61/22 with every pre-existing test bit-identical. Harness:
      `.test_harnesses/schedule_replay_harness.js`. Report: `PERFECT_FORESIGHT_ORACLE.md`, `P103b2`.
      **Replay identity, measured:** Fill Bracket 12/22/24% and IRMAA tier 0/2 reproduce themselves
      **to the dollar, $0 on every column**. IRA Draw, Proportional, Ordered, Guyton-Klinger and
      Reduce compile to **nothing** - their per-year decision is a quantity, a sequence or the spend
      itself, not an income target.
      **`rateBasis` exists because the replay found a real asymmetry.** IRMAA and ACA ceilings derive
      marginal rates at the final limit; a federal bracket ceiling derives them at the STATUTORY top,
      before the `P92a` add-back and the state min. Deriving at the target made Fill Bracket 22%
      replay at the 24% rate: $0.34 adrift in year 8, **$121 over 33 years**. Now returned by
      `computeBracketCeiling`, logged as `RateBasis`, and pinned by a test that asserts stripping it
      re-breaks the replay.
      **Prediction `R-P1` WRONG, and the counterexample redraws the boundary.** ACA is partial, 3 of
      33 years: its cap lapses at Medicare eligibility and a lapsed year falls through to baseline
      Proportional. An absent entry currently means "draw nothing voluntarily", not "do what the
      family would have done". So the limit is not ceiling-versus-quantity - it is that **the schedule
      cannot state what happens when there is no ceiling.**
      **Three fields the evidence names for `P103b3`, in rank order:** a **quantity** lever (share of
      IRA / amortization / boost); a **fallback** for unscheduled years; an account **sequence**,
      which `oracleWithdrawalPlan` already expresses and the schedule has not absorbed.
      **Scope, stated plainly:** a representation, not a search. Nothing here optimizes anything.
- [x] **P103b3 DONE 2026-09-01** - four fields added, and **8 of 11 shipped arms now replay to the
      dollar** (was 5). Suites **394**/61/22. Report: `PERFECT_FORESIGHT_ORACLE.md`, `P103b3`.
      **The fields:** `iraDraw` (an explicit voluntary IRA draw in nominal dollars - the quantity
      lever, mutually exclusive with `ordTarget`); `gapFill` per year (`cascade`/`baseline`, because
      WHICH cascade fills the gap is the other thing a family decides); `scheduleFallback` (what an
      unscheduled year means); `convert` (a cap on the surplus routed to Roth).
      **Now exact:** ACA across its mid-plan lapse (was −$841,327), IRA Draw 5% (was −$1,182,054),
      Reduce 17 yrs (was −$1,469,870), plus the five ceiling arms already exact at `b2`.
      **"Total conversion control" was two levers and only one was missing.** The family conversion
      is a REALLOCATION of an already-taxed surplus, so converting less does not withdraw less.
      Converting less GROSS was already solved at `b2` by lowering `ordTarget`; what was absent is
      the destination, which `convert` caps. Both directions now exist.
      **Three wrong compilers before the right one.** Reconstructing the voluntary IRA draw from
      logged outcomes failed three times ($39,117 short, then $191,737 short, then $39,117 again),
      because downstream the decision is merged with the RMD, split across IRA1/IRA2, netted against
      conversions and adjusted by the shortfall cascade. Fixed by LOGGING the decision (`-volIRAwd`,
      captured at the one point where it is still a decision) - the same move that produced
      `rateBasis`. **A carrier compiles from recorded decisions, not reconstructed outcomes.**
      **And one boolean was worth a whole plan:** with every year correctly scheduled, IRA Draw was
      still $39,117 adrift because a year-0 entry was read as implying a conversion, which flips the
      withdrawal month Late -> Early for the entire plan. A ceiling implies one; a quantity draw does
      not. Pinned by a test comparing `timingReason`.
      **What remains is a coherent boundary, not leftovers:** the schedule says how much to take from
      the IRA, but not how to SPLIT a spending draw across accounts (Proportional, Ordered) and not
      what to SPEND (Guyton-Klinger). The split is `oracleWithdrawalPlan`'s, which already exists but
      PREEMPTS the strategy branch rather than composing - carrying Ordered means using that hook.
      **GK correction (user, 2026-09-01):** I wrote "outside the vocabulary by construction", and that
      is wrong. GK's per-year decision is the SPEND, and spend is a decision like any other - one a
      better draw strategy can improve, not a constant handed to the plan. The true statement is
      narrower and bigger: **this study PINS spend by choice**, so every ceiling in `P103a` is a
      ceiling at fixed spend, and that is why GK rows are excluded from the gap tables rather than
      compared in them. The oracle has never searched the spend axis. Opened as `P103b5`.
- [x] **P103b5a DONE 2026-09-01** - **the spend axis cannot be searched with a weight.** Harness
      `.test_harnesses/spend_objective_harness.js`; report `PERFECT_FORESIGHT_ORACLE.md` `P103b5a`.
      Sweeping the spend goal on a fixed base row, the model gives up **1.38 to 3.31** dollars of real
      terminal wealth per extra dollar of lifetime spending, against `SPENDABLE_WEIGHT = 1.10`. Below
      the technical rate everywhere measured, so the scalarized optimum sits at **minimum** spend in
      3/3 cells. `O-P1` WRONG and in the OPPOSITE direction from the prediction (I expected "spend
      everything"; it hoards). `O-P2`/`O-P3` RIGHT - and the rate varies 1.38-3.31 within one cell, so
      no single weight agrees with the model at both ends. **`P103b5` therefore needs a FRONTIER, not
      a weight**: report the (spend, wealth) pairs and let a human pick, the shape `P100` reached for
      row ranking.
      **`SPENDABLE_WEIGHT` is not wrong at its actual job** - ties between plans at equal spend (the
      term cancels) or equal wealth (it correctly prefers more spending). It just cannot price a real
      trade-off. Now documented in `optimizer_core.js` with both facts, at the user's request.
      **Side finding that constrains any spend search: feasibility is NOT monotone in the spend goal.**
      `round1 @4%` is feasible at 0.70, infeasible at 0.80, feasible again at 0.90-1.10.
      `totals.success` is a per-year `netIncome < targetSpend * 0.99` test, so a plan can dip under
      and recover. **No bisection for the maximum sustainable spend.**
- [x] **P103b4 DONE 2026-09-01** - **the representation is worth money, and this is the first item in
      `P103` to MOVE a computed number rather than describe one.** Harness:
      `.test_harnesses/schedule_oracle_harness.js`. Report: `PERFECT_FORESIGHT_ORACLE.md`, `P103b4`.
      No engine change; suites stay 394/61/22.
      **Arm A** = today's oracle (per-year `extraConversionAmount`, EXTRA on top of the base rule, so
      it can convert more and never less). **Arm S** = per-year `ordTarget`/`iraDraw` on the same base
      row, same objective, same spend pin, same MEASURED sim budget.
      **Arm S wins 6 of 6 cells: +$30,053 / +$11,259 / +$90,248 / +$22,195 / +$198,508 / +$197,877,
      i.e. +0.25% to +1.82%.** `S-P1` RIGHT. In the two cells where the conversion oracle finds
      NOTHING, the schedule finds ~$198k - those cells do not want more conversion, they want the base
      rule's draw moved year by year, which is exactly what the old axis could not say.
      **It also wins on an eighth of the compute** (1,021 sims vs 9,575 in `defaults @4%`), because a
      multiplicative candidate set is scale-free where a $25k grid over $0-400k is not. That is a
      direct input to `P34`'s slow-machine target and to the `P103c` search-cost question.
      **The first version of this harness was confidently wrong** and the shape is worth remembering:
      it chose the best non-cyclic base regardless of family, so five of seven cells handed Arm S an
      EMPTY plan (Ordered and GK compile to nothing per `b3`), which funds no spending, fails the pin
      and scores null after ONE simulation. It printed Arm S losing by the whole conversion gain and
      `S-P1` WRONG. **A null result that arrives after one simulation is a harness bug, not a
      finding.** The base is now the best row whose compiled schedule replays it exactly, verified per
      cell; `defaults3x @8% b20` is skipped honestly because no row there qualifies.
      **What it does NOT license:** these are perfect-foresight artifacts on one path, and the base
      rows differ from `P103a`'s champions because a carryable row is required. Whether a FIXED rule
      captures most of it - the `P35n` template - is `P103d`.
- [x] **P103b5 DONE 2026-09-01** - **spend is a schedule decision, and the schedule BEATS
      Guyton-Klinger.** Suites **397**/61/22. Report: `PERFECT_FORESIGHT_ORACLE.md` `P103b5`.
      **Two fields.** `spend` sets a year's goal in nominal dollars, applied where GK already adjusts
      spend and restored before the year-end carry-forward so it cannot compound. **`spendRule: 'gk'`
      runs the GK adjustment for ANY strategy**, which is the one that matters: a schedule owns the
      DRAW while GK keeps owning the SPEND.
      **The rule, never the recorded numbers** (user: *"the only rule it should follow is to use the
      GK spend goal adjustment strategy faithfully"*). Replaying GK's realized spend path under a
      different draw is a hindsight artifact - GK's own dynamics would have reacted to that draw.
      The rule, re-evaluated each year against the plan's own portfolio, is followable. My first pass
      did the former and the framing was corrected.
      **GK is DOMINATED in 10 of 12 cells: more lifetime spending AND more terminal wealth.** At the
      user's typical -1%/yr spend decline: +$26,285 spend / +$2,611 wealth at 4%, and +$91,655 /
      +$95,758 at 6%. Best case +$43,934 / +$198,581. **The two non-dominating cells are a RISING
      spend goal**, where it buys spending at the cost of wealth - a real trade, correctly not
      labelled dominance.
      **What it does NOT mean:** not $198k a user can have. It means **GK's account split is costing
      it this much at its own spending rule**, so the draw rule is what is worth replacing - `P103d`,
      now with a measured prize. Second thing in `P103` to move a number, and unlike `P103b4` it
      needs no perfect foresight.
      **One field left: the account SPLIT.** Proportional and Ordered still carry nothing.
- [x] **P103b5c DONE 2026-09-01, FIRST RESULT CORRECTED SAME DAY** - the spend path matters less
      than it first looked, and the correction is the finding. Report: `PERFECT_FORESIGHT_ORACLE.md`
      `P103b5c`.
      **What I published first, and withdrew hours later.** Running `--spendchange -1` ALONE, with
      routing left uncontrolled, the median gap went 1.58% -> 3.44% and I scored `D-P1` RIGHT "by six
      times the predicted margin". Crossing it with `--reserve0` for `P103d`'s map showed that was an
      INTERACTION with the routing confound, not a spend-path effect:
      | median gap, default basis | routing uncontrolled | routing CONTROLLED |
      | flat spend | 1.58% | **2.03%** |
      | -1%/yr | 3.44% | **1.94%** |
      **`D-P1` is WRONG.** Controlled, the gap does not widen at all. Negative gaps: 1 in each
      uncontrolled run, **0 in both controlled runs**.
      **Two claims withdrawn.** "The flat scalar's $0 in 45/45 is a flat-path artifact" - NO, under
      routing control it is **$0 in 44 of 44 on BOTH paths**; the 3 cells that appeared to break it
      were routing artifacts and **the original headline stands**. And "the gap roughly doubles" - no.
      **What survives, measured under control:** max conversions-only gain 0.57% -> **9.55%**;
      `S3-P4` flips WRONG (45/45 clean -> 44/45); and the basis arms CONVERGE on the declining path
      (all three medians 1.94%), so basis stops mattering to the median.
      **The lesson, and it is why the 2x2 was worth the extra run: these two fixtures INTERACT.**
      Correcting one fixture at a time moved the confound instead of removing it, and produced two
      false positives that survived a full write-up and a commit. A fixture nobody chose deliberately
      has to be crossed with the others, not fixed in isolation.
- [ ] **P103c1 GATE RUN 2026-09-01, verdict PROVISIONAL - NEEDS THE USER'S CALL.** Harness
      `.test_harnesses/magi_edge_gate_harness.js`. `P75a` asks whether the best rows' realized MAGI
      lands ON the MAGI menu, because `P103c`'s whole control variable is a search over that menu;
      "mostly interior" means stop and redesign.
      **Measured: 4.2% of 990 best-row plan-years sit within $1,000 of an edge** (1.3% at $250, 29.2%
      at $10,000). By family: ACA Cliff 9.1%, GK 4.9%, Fill Bracket 3.4%, Ordered 1.5%. In the fat
      8%-spend regimes, 4.2%. `U-P1` and `U-P2` WRONG, `U-P3` RIGHT.
      **WHY IT IS ONLY PROVISIONAL.** The first version of this measurement was WRONG: it rebuilt the
      statutory tables by hand and scaled them by the SPENDING inflation factor rather than the CPI
      indexation factor (the log carries both, and `P70` gives indexation a one-year lag), and it
      reported 1.1% for Fill Bracket - a family that fills a ceiling BY CONSTRUCTION. The
      impossibility of that is what exposed it. Edges now come off the log (`FedCap`, `StateCap`,
      `BracketTarget`, `-cpiFactor`), and a direct check confirms Fill Bracket 22% sits at **exactly
      $0** from its own `BracketTarget` in the years the ceiling binds - **6 of 33** in the cell
      tested.
      **So the low number now looks real, for a reason that is itself interesting:** a ceiling binds
      in a MINORITY of years even for the family built to fill it, and the best rows are mostly GK,
      which has no ceiling at all. **But this verdict would send `P103c` back to the drawing board,
      and it should not rest on a measurement whose first version was wrong.** Next step before
      acting: count binding years per family directly and confirm 6/33 generalizes.
- [ ] **P103c** - **the unified search** (was `P75a`-`P75c`; absorbs parked `P5`). **GATE: see
      `P103c1` above - PROVISIONALLY FAILING.** Do not build until that is confirmed. `P75`'s control
      variable - two per-year income targets, ordinary income realized and LTCG realized, searched
      over the ~12-edge MAGI menu - on the oracle's plumbing and in the oracle's role as ceiling.
      `P75a` stays the gate (edge residency of the best swept rows' realized MAGI; "mostly interior"
      means stop and redesign). `P75b`'s descent, `P75c`'s cliff-margin pricing, `P5`'s greedy
      forward pass as the cheap first seed. Build `magiEdgesForYear()` as its first artifact.
      **The search-cost question, and `P103b4` shrank it.** The worry this phase carried from the
      start: ~33 years x 4 schedule knobs is ~130 axes against today's ~33, which at ~25 candidates
      per axis per pass would be 10-30x the oracle's 8.3 s per plan - minutes per cell, and the
      reason e-ORP is an LP rather than a descent. **`P103b4` measured the opposite on the axes it
      actually searched:** the schedule descent converged on roughly an EIGHTH of the conversion
      oracle's compute (1,021 sims against 9,575), because multiplicative candidates are scale-free
      where a $25k absolute grid is not. So the cost has to be re-derived per axis rather than
      assumed from the axis COUNT, and whether an LP is needed at all is now an open measurement
      instead of a foregone conclusion.
- [x] **P103d DONE 2026-09-01** - **map derived AND bake-off run.** Report:
      `PERFECT_FORESIGHT_ORACLE.md` `P103d`. Harness `.test_harnesses/gk_drawrule_harness.js`.
      **The map**, from the only fully-controlled run (`--reserve0 --spendchange -1`, 409,277 sims,
      0 negative gaps): of the 17 cells with a gap >= 5%, **13 are at 8% spend** (4 at 6%, ZERO at
      4%) and **13 have Guyton-Klinger as the best family**. Fattest `round1 @8% b20` **22.78%**.
      The map RELOCATED rather than growing - `P103a`'s "6-8% and the b20 arm" is half right: the
      spend RATE is the axis and it is 8%; basis is not (all three basis medians 1.94%).
      **The bake-off.** Incumbent `strategy: 'gk'` (GK decides both) against each SHIPPED family run
      with `spendRule: 'gk'` (GK decides spend, the family decides the draw). A candidate wins only by
      delivering **no less lifetime spend AND more real terminal wealth**.
      **GK's draw is beaten in 24 of 30 cells (80%), including 15 of 15 at 6% spend.** Total left on
      the table **$6,564,797**, median gain per beaten cell **$231,345**, largest **$713,401**
      (`brokheavy @6% b20`, IRA Draw 5%). The 6 unbeaten cells are all at 8%.
      **`G-P1` WRONG, and how it fails is the point:** no single rule wins a majority (best is Ordered
      CIBR, dominating 14/30), but SOME rule wins 80% of cells. The replacement is regime-dependent,
      not absent. **`G-P2` RIGHT** - six distinct per-cell winners: Ordered CIBR 8, Fill Bracket 22%
      6, IRA Draw 5% 5, Ordered CBIR 2, IRA Draw 9% 2, Fill Bracket 24% 1. **`G-P3` WRONG** -
      IRA-first rules win 14 of the per-cell bests against 10 cash/brokerage-first, the OPPOSITE of
      `P35n`'s endgame result and worth understanding before anything ships.
      **What it licenses:** a regime-gated marked arm, "GK spend rule + a named draw rule", offered where the
      map says it wins and never as a silent default. Every candidate is a shipped family, so this is
      a sweep-table change rather than an engine one.
      **Caveat, stated in the report:** it measures the best rule PER CELL, and a user picks one up
      front. The shippable form is the sweep doing this search - which is what the Optimizer table
      already is. Still one deterministic path; `P103e` scores a survivor under many.
- [x] **P103e DONE 2026-09-01** - **uncertainty OVERTURNS `P103d`'s ranking, which is the whole
      reason this stage exists.** Harness `.test_harnesses/gk_drawrule_mc_harness.js`, 100 GBM paths
      x 33 years x 5 rules x 6 cells. Every rule sees the same banks, seed and path index. Built on
      `buildBanks`/`buildPathInputs` from `mc_engine.js` - the shipped machinery, not a fourth copy.
      **`E-P3` RIGHT 6/6, and it is the headline: the rule chosen on ONE path is NEVER the
      median-best rule under uncertainty.** Not a minority - every cell.
      **`P103d`'s crowned rule is the worst here.** Ordered CIBR won 8 of 30 single-path cells, more
      than any other, and survives **3% to 21%** of paths in four of the six MC cells (round1 @6%
      17%, thirds @6% 21%, brokheavy @6% 3%, thirds @8% 21%) against GK's 100%. A draw order that is
      best when every year returns exactly 6% is fatal when returns vary.
      **`E-P1` RIGHT 6/6** - some rule still beats GK's median everywhere, +$56,674 to +$620,781.
      **`E-P2` WRONG**, and it caught what it was for: in `defaults3x @6%` the median-best rule
      (Ordered CBIR) survives 57% of paths against GK's 100%. Wealth bought with survival.
      **The robust winner is Fill Bracket 22%** - median-best in **5 of 6 cells at 100% survival**,
      +$600,128 / +$211,074 / +$107,493 / +$99,743 / +$56,674, and it was ranked SECOND by the
      single-path bake-off.
      **P103's conclusion after five stages:** GK's spend rule is good, its DRAW is not, and pairing
      it with a bracket-filling draw is worth roughly $57k-$600k of median real terminal wealth at no
      cost to survival or spending. Shippable as a regime-gated marked arm from existing families -
      and **the selection must be made under Monte Carlo**, because the single-path ranking picked a
      rule that fails 80% of futures.
      **MODE SWEEP DONE same day** (`--mode bootstrap` / `--mode aam`), and it NARROWS the claim.
      **Both ordered sequences are disqualified outright on survival in every mode** - Ordered CIBR
      reaches **0% under bootstrap**, funding not one historical path in a cell, having been the
      single-path bake-off's most frequent winner. Fill Bracket 22% wins **12 of 18 mode-cells** at
      95-100% survival, but loses in `defaults3x @6%` in ALL THREE modes (GK's draw is right there)
      and flips +$107k -> **-$381k** in `thirds @6%` between GBM and bootstrap, which is the sequence
      risk GBM cannot show. `IRA Draw 5%` is the other safe candidate: **100% survival in every mode
      and every cell**, smaller gains.
      **So the recommendation is narrower:** pair GK's spend rule with a bracket-filling draw *in the
      regimes where it is measured to win*, never with an ordered sequence.
      **Every narrowing of the evidence flattered the answer** - one path picked a rule that fails
      most futures, one mode overstated how broadly the replacement wins. Remaining caveats: 100
      paths, 6 cells, one household profile.
### What merged in, and what this changes elsewhere

| phase | disposition |
|---|---|
| `P51` | ORIGIN. Research complete 2026-08-10, harness drifted; `P103a` re-baselines it |
| `P75` | MERGED: `a`-`c` -> `P103c`; `d` (product carrier) -> after `P103e`; `e` (LP certificate) stays a stretch item under `P103c`. **Its `P75d` claim that withdrawals do not accept per-year arrays is corrected**: `oracleWithdrawalPlan` does |
| `P5` | UN-PARKED into `P103c` as the greedy first seed. Its own text already records the per-year lever exists |
| `P35` | Phased = CARRIER for `P103d`'s rules. `P35i` waits on `P103d` evidence, which is what "cannot be ideal until P75/P36 land" meant |
| `P36` | round 2 measures against the `P103a` ceiling. Its "gap near 0 -> families are complete; fat gap -> names the missing family" certification is `P103d`'s trigger |
| `P100` | O0 -> O1. SELECTION: a better-chosen plan from the same set. The ranking defect (`P100b2`) is real and stays; the frontier is not a better plan |
| `P102` | Stages C/D (worker, search budget) DEFERRED behind `P103d` - until there are arms worth buying time for. Stage E's `e1`/`e2` (gap-fill and stop-year as swept arms) are `P103d` candidates |
| `P34` | unchanged at O1; NOT a `P103` prerequisite - `a`-`d` are node harnesses |

- **Status:** **`P103a` through `P103e` ALL COMPLETE 2026-09-01.** The phase has a shippable result:
  **GK spend rule + Fill Bracket 22% draw**, median-best in 5 of 6 MC cells at 100% survival,
  worth +$57k to +$600k. Remaining in this phase: `P103c` (the unified search) and the account
  SPLIT field from `P103b2`; `P103b1x` is a product question for the user, not research.
  **Old-engine caveat (2026-09-02):** `P103d`, `P103e` and this shippable result were measured
  before the `P104b1x` gap-fill fix. On v11.1701 the map's shape survives (GK champions 10 of the
  13 fat cells, 8% spend dominates) but every number is old-engine, and GK's draw is the draw the
  defect distorted most. Re-run `gk_drawrule_harness.js` and `gk_drawrule_mc_harness.js` before
  the arm ships. See the report's "What changed with v11.1701".
  PRIOR NOTE:  The schedule now carries every
  shipped family's spend and IRA draw; the one remaining field is the ACCOUNT SPLIT, which is what
  stops Proportional, Ordered and Guyton-Klinger reproducing. `P103c`-`e` behind it. `P103b1x` is a
  separate product question.
- **Depends on:** nothing. `P103e` needs `P103d`; `P103d` needs `P103a` and `P103b`.

---

## P102: a goal-first alternative UI, and a search budget that replaces three hidden ones  *(NEW 2026-09-01, user-raised, Stage B SHIPPED)*

**The user's reframe, which supersedes `P30i` and rewrites `P100` Stage F.** Twelve sidebar
controls shape the outcome; only a handful encode something the user actually knows. Four inputs
matter to them: what they want to spend, what their objective is, whether to do Roth conversions
at all, and whether to stop them. Everything else, the withdrawal strategy included, they would
rather have decided for them on evidence. `P34` supplies the missing mechanism: let the user buy
search TIME, the way Monte Carlo already does, instead of paying for search with knobs.

### The governing constraint (user, 2026-09-01)

**ADDITION, never replacement.** The goal-first orientation is an alternative UI gated behind
**`?nerdknob=goal`** - one notch deeper than the plain knob, which some users know (`P102b7`,
2026-09-01: "keep the current work, but make it not accidentally findable"); nothing in the
existing sidebar is removed, replaced, renamed or demoted. **The
worker-thread separation is NOT gated** - it changes when work happens, never what is computed,
which is the rule `applyNerdKnobVisibility` already states for the IRMAA forward projection.
**The fallback is to re-enable the existing UI**, and the Stage B design makes that free.

### The finding that makes the budget cheap: it already exists, three times, invisibly

| existing budget | site | what it silently drops |
|---|---|---|
| clone passes are **additive, never crossed** | `optimizer_core.js:5188`, whose own comment says *"crossing all three dimensions would balloon the row count"* | crossing the four policy dimensions already swept is 37 x 3 x 2 x 2 = **444 rows**. It ships 179 |
| 1,500-run budget, enforced as `.slice(0, 6)` | `optimizer_ui.js:1462-1467` | half the time-limited conversion candidates. `P34` calls this cap *"a silent quality reduction"* |
| `selectConversionCandidates(results, 12)` | `optimizer_ui.js:1438` | 124 of 136 rows never evaluated under `conveffect`. `P100e1`: *"the pool cap of 12 IS the instability"* |

### Monte Carlo is not an analogy, it is a port

`montecarlo/worker.js:9` already `importScripts`es `optimizer_core.js`. Reuse, do not rewrite: the
worker plus its `file://` chunked fallback (`mc_controller.js:10-51`, `:173-203`, already an anytime
loop yielding on a **16 ms** budget); the self-calibrating cost model (`:97-137`,
`wall = fixed + msPerSim x sims`, **both terms learned from real runs on this machine**, with the
one-equation-two-unknowns trap found and documented at `:110-125`); cancel, progress, and buttons
that state their cost before the click. That model is also the answer to the reference-box versus
old-laptop problem: `P34`'s "usable at 3.5x to 6x slower" stops being a profiling assumption and
becomes a runtime measurement.

### Two hard constraints on the budget, both from measurements already in this repo

**C1. A budget may reduce COVERAGE and must say so on screen. It may never apply a heuristic that
predicts a winner.** "We ran 179 of 444, here is what was skipped" is legal. "We skipped arms we
predicted would lose" is the failure mode that has hit this repo four times, silently
(findings.md, "Two traps this work fell into", plus the cutoff-axis and account-mix heuristics in `P34`
Tier 3). `P36`'s standard is unchanged: **only a zero test justifies dropping an arm.**

**C2. Truncation order must be deterministic and plan-independent.** Truncating in build order
re-creates `P100`'s H2 exactly - *"POSITION IN A 133-ROW TIE, which is input-array order"* - and the
`RS` acceptance test would then fail by construction.

**Sequencing consequence.** The budget's entire output is MORE ROWS and 66.2% of rows are already
dominated, so **`P100` Stage D must land before Stage D here**, or this ships a bigger table nobody
can read.

### Stages

- [ ] **P102a1** - classify every sidebar input FACT / GOAL / POLICY. Promotes `P100f1`; the list IS
      the deliverable and it will be argued over.
- [ ] **P102a2** - record the three budgets above as one list, so their replacement can be scored
      against what it replaced.

**Stage B - SHIPPED 2026-09-01. Goal-first mode: additive, nerdknob-gated, NO ENGINE CHANGE.**

The panel DRIVES the classic controls rather than reaching the engine. Nothing in it is read by
`getInputs()`, added to a share URL, or written into a saved scenario, and that is what makes the
fallback free: knob-off leaves the sidebar holding exactly the plan the panel built, populated and
editable, so "what did it decide?" is answered by looking down the page.

- [x] **P102b1** - the panel (`#goalfirst-panel`), a **SIBLING of `#strategy-container`, above it,
      never a child of it.** Nested (as it first shipped) it inherited that box's orange border and
      read as part of "5. Withdrawal Strategy", which is the one thing it is not: it asks what you
      want, where the box below asks how to get it. Being outside also keeps it clear of the
      `#strategy-container .input-group` override that strips borders and padding from anything
      nested there. Pinned by a structural test, since nothing else would catch a re-nesting.
      `display:none` in its own markup as well as in
      `applyNerdKnobVisibility()`, plus `goalFirstReset()`. **Reset does NOT hand the borrowed
      values back** - it drops the panel's own memory and leaves the classic controls holding what
      the panel wrote. Restoring would silently move a plan at the moment its UI disappeared, which
      is the one failure of the two a reader could not notice.
- [x] **P102b2** - the stop year, and **REDESIGNED 2026-09-01 after the first cut shipped wrong.**
      v1 put "Stop conversions when they stop paying" in the panel as its own toggle, which read as
      live even while the conversions question directly above it said "Never convert". It is now a
      THIRD POSITION of the existing scope menu - `all conversions` / `extra only` /
      **`when they stop paying`** - which is what it always was: the answer is still a stop year,
      the only difference is who works it out. The year box goes read-only, because the tool owns it.
      - The option is nerdknob-gated the way the ACA entries in the Limit menu are, and **the engine
        never sees it**: `getInputs()` already maps anything that is not `'extra'` to `'all'`
        (`optimizer_ui.js:605`), which is the scope this position implies anyway - `P24` measured
        extra-only stopping as much weaker.
      - It adopts `_beStopSuggestion` through `applyConvStopYear()`, the same object and the same
        function behind the Break Even icon's "Stop after YYYY" link, so the two agree by
        construction rather than by test.
      - The apply is DEFERRED out of the `updateStats()` call stack: applying inline lets the inner
        run paint the new numbers and then lets the outer run paint its stale totals back over them.
        It converges because `bestConversionStopYear()` strips any stop year the plan already
        carries. **Verified: 0 re-applies across three further runs.**
      - **BUG found by looking at a screenshot, not by a test.** `applyConvStopYear()` writes the
        SCOPE as well as the year, and the scope it carries is `'all'`, so adopting through it
        deselected the very position that asked for it: the menu snapped back to "all conversions"
        the instant it found an answer. Fixed by re-asserting `auto` after the apply. Sharing that
        function is still right - it is what makes this position and the icon agree - and the engine
        never saw the difference. **NOT covered by a test:** reproducing it needs a real
        `runSimulation()` plus the deferred timer, and the in-page suite runs at parse time before
        the page has a plan. The comment at the fix carries the failure mode instead.
      - **`Never convert` disables the whole stop-conversions row** (both controls, greyed), because
        a stop year is a question about conversions and stops being a live one when there are none.
- [x] **P102b3** - "Roth conversions: let the tool decide / never", driving the five controls
      through their own handlers. The resync in `onConvSubFlagChange()` is **ONE DIRECTION ONLY**:
      "never" is cleared when conversions reappear and is never SET automatically, because all
      flags off is also the shipped default of a plan whose Optimizer is still searching for a
      conversion - inferring "never" from it would answer a question the user was never asked.
- [x] **P102b6** - **"Optimize for" moved INTO the panel**, as a mirror rather than a second
      setting. Asking the goal on the Optimizer tab and the conversions question in the sidebar made
      a dance out of one decision. Both selects call `setOptObjective()`, which now writes the value
      back to whichever one did not raise it, so they cannot disagree; the mirror's options are
      BUILT from `OPT_OBJECTIVE_ORDER`/`OPT_OBJECTIVE_LABELS` rather than a second hand-kept
      `<option>` list that would drift the first time a goal is added, and the objective blurb
      renders into both places. The panel now holds two of the four goals and points at the third.
- [x] **P102b4** - the inconsistency, recorded rather than fixed: `buildStrategyFamilies` writes
      `convertExcessToRoth: convOn` with `convOn = true` onto every swept row, so the sweep never
      varies a switch the sidebar offers.
- [ ] **P102b5** - **DEFERRED, with the reason, because the plan's own acceptance test for it was
      wrong.** "Never convert" does not change what the Optimizer TABLE lists, so it still shows
      strategies that convert (stated in visible text under the control). Filtering to the
      `_isNoConv` rows was the planned test and is REJECTED on inspection: those rows also force
      `cyclicEnabled:false` and `qcdHHMax:0`, so filtering to them would silently remove Cycle
      Brokerage from anyone who declined conversions - a loss with nothing to do with their choice.
      The real fix is core-side (stop forcing `convOn` when the user opted out) and belongs with
      `P102b4`.

**Measured on the shipped Stage B** (reference box, Ryzen AI 9 HX 370; minima of three alternated
runs). "Never convert" is the cheapest budget lever there is:

| scenario | let the tool decide | never convert | saved | conversion-optimized rows lost |
|---|---|---|---|---|
| default | 2,395 ms, 193 rows | 732 ms, 193 rows | **70%** | **0** |
| $3M IRA, 32% heirs rate | 3,231 ms, 195 rows | 682 ms, 193 rows | **79%** | 2 |

At the 3.5x-6x slower single-core target `P34` names, that is **8.4-14.4 s down to 2.6-4.4 s** on
the default scenario. **And on that scenario the conversion-optimization pass spends 1.7 s
searching 12 candidates to add ZERO rows** - a budget argument in its own right, and a `P34` datum.

- [ ] **P102c1/c2 - the enabler, UNGATED.** Move the sweep into a worker reusing
      `montecarlo/worker.js`'s pattern; pin `startInYear` against the midnight problem; port
      `recordMCTiming`/`estimateMCMs`, fed by the wall time `setOptimizerBusy` already measures.
      Acceptance is a zero test: every displayed number identical before and after.
- [ ] **P102d1/d2/d3 - the declared budget.** Needs C and `P100` Stage D. A **Search depth**
      control (Quick / Standard / Exhaustive) labelled with its measured estimate on this machine,
      plus Cancel and progress. Ungated, because **Standard is today's sweep exactly**, so the
      control removes three hidden constants without moving anybody's numbers. Plus the on-screen
      statement of what was skipped (**C1**) and the plan-independent priority (**C2**).
- [ ] **P102e1** - `gapFillWeights` as a swept dimension: a `gapClones` pass mirroring `rothClones`
      (`optimizer_core.js:5210-5231`), cloning `unmodified` only, both endpoints `[0,100]` and
      `[100,0]`, `[40,60]` left as the un-cloned row. **+22 rows on ~179.** Gate it as the
      COMPLEMENT of bracket and ordered (computed, never a hardcoded family list -
      `ROTH_GAP_EXCLUDED`'s own comment records that lesson) so `P35`'s Phased family is covered
      automatically. Prerequisite zero test per `P36`: confirm the arms are bit-identical when
      `Brokerage === 0` or `Cash === 0`, then gate on it the way `cashClones` gates on `Cash > 0`.
      Carry it into `STRATEGY_SELECTION_FIELDS`/`sameStrategySelection` with a **pair-aware**
      comparison, not the string helper `rothGapFill` uses; add a `gfw` URL key; make the row-click
      adopt path write it. The `P30i` three-position sidebar control is its landing pad.
- [ ] **P102e2** - the stop year as a swept dimension, which is what makes `P102b2`
      objective-aware. Today it answers one question only, after-tax wealth, and its label says so.
- [ ] **P102e3** - cross the clone passes instead of adding them: the 179 to 444 step.
- [ ] **P102f1/f2** - `P100f2`'s flow inside goal-first mode, then graduate it out of the nerdknob
      following the documented pattern (`optimizer_ui.js:148-150`). **The classic sidebar is not
      removed even then** - the two become selectable surfaces over one engine.

### `conveffect` is no longer array-ordered, and a claim made here on 2026-09-01 was stale

`P100`'s write-up says only 3 of 136 rows are evaluated under `Roth Conversion Effectiveness` and
"the other 133 are scored `-Infinity` and displayed in input-array order". **That was fixed on this
branch and the phase text was not updated.** `optimizer_core.js:4699` is
`(sign * (metric(a) - metric(b))) || compareByTiebreakChain(a, b, rate, chain)`: two unevaluated rows
both return `-Infinity`, so the subtraction is `NaN`, `NaN` is falsy, and the chain runs. The 133
rows now sort `finalRoth -> breakEven -> netWealth -> remainIRA -> spread -> lifeTax -> spend`.

Consequence for `P102`: **auto-adopting the top-ranked row is not the hazard it was described as.**
Rank 1 under any goal is a measured winner. The residual concerns are `P100c1` (`_convSavings`
scores tax saved, not outcome) and `P100e1` (only 12 rows get a twin at all) - both real, neither
about array order.

- **Status:** Stage B COMPLETE and verified. Node suites **382 / 61 / 22 UNCHANGED** (no engine
  change, which was the design tripwire), in-page **525**, all **990 green under all four**
  combinations of `?nerdknob` and `?runtests`. **CACHE GOTCHA, hit once here:** the `?v=` token has
  to move on EVERY edit to a stamped file, not once per session. Editing `optimizer_tests.js`
  after it was already stamped `1116e9` meant the browser kept the old copy and the badge reported
  a green that was three assertions short - green on stale code reads exactly like green on fresh
  code. Caught only because the test COUNT did not move. Now `1116ed`.
  **What Stage B did NOT do, stated plainly: the
  withdrawal strategy is still the user's to pick, and the sweep still runs on the main thread.**
  Those are `P102e`/`P102c`, and the "tool decides the strategy" step is small, because the sweep
  already ranks every row by the chosen goal and `loadOptimizerResult()` already adopts one. **No changelog entry and no `<title>` bump**: the
  whole change is nerdknob-gated, so nothing shows in `git diff main...HEAD` that an ungated user
  can see or feel, and the `<title>` is pinned to the first changelog `<li>` by the maintenance note
  in the page. The `?v=` cache tokens moved anyway, because they follow the FILE, not the release.
- **Depends on:** Stage D needs `P34` and `P100` Stage D. Stages A, B and C depend on nothing.
  **2026-09-01: Stages C and D DEFERRED behind `P103d`** - a worker and a search budget buy time
  for arms, and the arms worth buying time for are the ones `P103d` has not found yet.

---

## P101: worked examples, served from the site and loadable by name  *(NEW 2026-08-31, user-raised, O2, not started)*

**The user's idea:** *"Maintaining a list of worked examples that can be loaded from the server via
Load. For that each example will also need a notes/description."*

**Where it came from, and it is the strongest argument for it.** The scenario that reproduced `P100`
was a worked example from a YouTuber's video, sent as a file. Two things followed: nothing in the
tool could load it except a manual import, and it could not be committed, because it arrived under a
real surname and this repository is public. A curated example set fixes both - the examples are
publishable by construction, and they arrive with the tool.

### What it is worth beyond the obvious

- **A test corpus that pays for itself.** Every worked example is a regression fixture. `P100`
  needed exactly this and had to fall back on a gitignored local file, so the reproduction cannot be
  re-run by anyone else or by CI.
- **Teaching surface.** "IRMAA tier plan for a $4M IRA couple" is a better on-ramp than an empty
  form, and the notes field is where the *why* lives.
- **Comparison against published advice.** A worked example from a video can be loaded and then
  argued with, which is a use the tool currently makes hard.

### Design notes - the parts that are not obvious

- **Directory must NOT start with an underscore.** This site is served by Jekyll (`_includes/`
  exists), which treats `_`-prefixed directories as source and does not publish them. `examples/`,
  not `_examples/`.
- **A manifest, not a directory listing.** GitHub Pages serves no index, so the page cannot discover
  files. `examples/index.json` carries one entry per example: id, title, one-line summary, the
  longer notes, and the scenario filename. The scenario files themselves stay PLAIN `saveScenario`
  output so an example can be produced by saving one, with nothing hand-edited.
- **Notes live in the MANIFEST, not in the scenario.** Keeping `data` byte-compatible with
  `saveScenario`/`applyScenario` means no new field to thread through `getInputs`, the URL, or the
  version check.
- **`SCENARIO_VERSION` is the rot risk, and it is not hypothetical.** It is 4 today and
  `loadScenario` filters on EXACT equality (`optimizer_ui.js:5598`), so every shipped example dies
  silently the next time the schema moves. **The mitigation is a test, not discipline:** a node
  suite that loads every file in `examples/` and asserts it parses, matches `SCENARIO_VERSION`, and
  round-trips through `applyScenario`. A stale example must fail the build, not the user.
- **One dialog, two sources.** Examples belong in the existing Load dialog under their own heading,
  beside the user's saved scenarios - not behind a second button. Loading one must not overwrite a
  saved scenario, and the user should be told the load replaced their current inputs.
- **Attribution, and it is a requirement rather than a courtesy.** An example reproducing published
  material names the source and links it. It does not use anyone's name as an identifier, does not
  imply endorsement, and carries a line saying the figures are a reconstruction for comparison.
- **NEVER a real private user's plan.** The `*.local.json` gitignore rule added 2026-08-31 exists for
  exactly this. An example is publishable only if its numbers are published already, or invented.

### Open questions to settle before building

- Does an example load into the inputs only, or also switch tab / auto-run the Optimizer?
- Should a loaded example be shareable? Its `?`-URL would carry the inputs anyway, so probably yes
  and nothing extra is needed - confirm rather than assume.
- Is there an "example" marker in the UI after loading, so a reader does not mistake it for their own
  plan? A saved scenario has a name; an example needs at least as much.

- [ ] **P101a** - `examples/index.json` schema plus two examples, one of them the `P100` scenario
      reconstructed from published figures with attribution. Schema first, because everything else
      keys off it.
- [ ] **P101b** - node test: every entry in the manifest resolves, parses, matches
      `SCENARIO_VERSION`, and round-trips. **This is the item that keeps the feature alive**; without
      it the set rots at the next schema bump.
- [ ] **P101c** - Load dialog: an Examples section listing title + summary, with the longer notes
      shown on selection. Reuses `applyScenario`; no engine change.
- [ ] **P101d** - after-load affordance: name the loaded example on screen so it is not mistaken for
      the user's own plan.
- [ ] **P101e** - `examples/README.md`: how to add one (save a scenario, drop the file in, add the
      manifest row), and the attribution and privacy rules stated where an author will see them.
- **Status:** NOT STARTED, O2. No dependency on any other phase; `P100` would have used it.
- **Depends on:** nothing.

---

## P100: the Optimizer recommends unstably, scores the wrong thing, and asks the user the wrong question  *(NEW 2026-08-31, user-raised, O0, MEASURE FIRST)*

**Origin.** Two user observations on 2026-08-31, and the second is a shipped defect:

1. *"A user may not KNOW what direction makes the most of their assets. They may want a compromise
   between End Net Worth, Roth value, Spendable, safety and conversion effectiveness."*
2. *"When I choose Roth Conversion Effectiveness, Conv Tax savings is less important than Net Worth,
   Roth Account Value and Break Even. My strategy may rank 105th; at 85th I see something with
   HIGHER net worth, HIGHER final Roth, a slightly later break even, so I select THAT. Then the
   optimizer runs again and the strategy that was 105th is now 24th. It's unstable!"*

### Reading guide - the codes this phase uses, defined before first use

| code | meaning |
|---|---|
| **row** | one line of the Optimizer table: a strategy plus its parameters, already simulated |
| **`⇌` row / twin** | a row added by the conversion-optimization pass, carrying `_isConvOptimized: true` and a `_convSavings` |
| **pool** | the <=12 rows `selectConversionCandidates()` picks to receive a `⇌` twin (`optimizer_ui.js:1438`) |
| **objective** | one of the nine `OPTIMIZER_OBJECTIVES` keys; today a VIEW control that ranks rows and picks columns and changes no number |
| **dominated** | row X is dominated by row Y when Y is at least as good on EVERY reported metric and strictly better on one. A dominated row is the right answer to no question |
| **frontier** | the non-dominated set. Usually a handful of rows out of ~126 |
| **RS** | rank stability: re-running the sweep after adopting one of its own recommendations must not reshuffle the table |

### The mechanism behind the instability, traced in code, not theorized

1. `_convSavings` is set ONLY on `⇌` rows (`optimizer_ui.js:1546`). Every other row has it `null`.
2. `conveffect` ranks on `r._convSavings ?? -Infinity` (`optimizer_core.js:4357`). A row with no twin
   is not ranked low - **it is dumped below every row that has one**.
3. Only 12 rows get a twin: `selectConversionCandidates(results, 12)`, one champion per family,
   chosen by `_baselineScore`.
4. `_baselineScore` is computed with `sharedFutureIRARate`, which is
   `base.futureIRATaxRate ?? results[0].totals.futureIRARate` (`optimizer_ui.js:1428`) - **the user's
   own plan, or, when the heirs rate is unset, whichever row happens to be FIRST.**

So changing the user's own plan changes the shared rate, which changes every `_baselineScore`, which
changes **which families win pool seats**, which changes **which rows get a twin at all** - and under
`conveffect` a twin is the whole difference between being ranked and being `-Infinity`. **105th to
24th is a pool-membership flip, not a scoring wobble.**

### Falsifiable predictions, stated before the harness runs, to be scored by `P100a2`

| id | prediction |
|---|---|
| **H1** | **REFUTED.** Re-running with only the user's selected strategy changed moves >=1 row into or out of the pool - measured, the pool is IDENTICAL (same 3 labels) |
| **H2** | **REFUTED.** Large jumps are explained by pool membership - they are not. They are explained by POSITION IN A 133-ROW TIE, which is input-array order |
| **H3** | **NOT FIRED.** The fallback was active (rate 0.12 from `results[0]`) but produced the same rate in both runs, so it cannot be the cause here. Still worth fixing as a fragility (`P100b2`); it is not this defect |
| **H4** | **CONFIRMED, and not marginally.** >50% dominated was the prediction; measured 61.8% on the loosest metric set and 86.8% on the tightest. 136 successful rows -> a 46-row frontier on the four core metrics |
| **H5** | **SPLIT: first clause CONFIRMED, second REFUTED.** The loaded plan IS non-dominated. But so is the nominal `conveffect` winner (`Ordered ✓ ⇌`) - it was never a bad plan, it just said nothing about the other 133 rows |

**H4 and H5 are the ones that decide whether the Pareto work is worth building.** If the frontier is
80 rows wide, it is not a simplification and this phase stops after Stage C.

### Order of work: dependency first, payoff second within each stage

Stages are gated. Nothing in a later stage is started before the earlier one reports.

#### Stage A - CHARACTERIZE. No code change. Everything else is unverifiable without it.

- [x] **P100a1** - **DONE 2026-08-31.** `.test_harnesses/fixtures_rankstability.local.json` (gitignored, not committed). Capture the user's actual scenario as a fixture (`.test_harnesses/fixtures/`), the
      one where their plan sits at 105th. **Ask the user for it; do not invent one.** A reproduction
      on a fabricated scenario proves nothing about the reported behavior.
- [x] **P100a2** - **DONE 2026-08-31, in the browser on v11.16d4; H1-H3 all REFUTED, and the real cause is simpler and worse. See `research/OPTIMIZER_RANK_STABILITY.md`.** Reproduced 103 -> 20 exactly. **Only 3 of 136 successful rows carry a `_convSavings`; 133 are tied at `-Infinity` and displayed in INPUT-ARRAY ORDER** (verified, not inferred). The pool was byte-identical across both runs and `sharedFutureIRARate` was 0.12 both times, so pool churn - the predicted mechanism - is not what the user saw. The plan moved 103 -> 20 with NOTHING about it re-measured: it had no `_convSavings` either time. Original text: `.test_harnesses/rankstability_harness.js`. Run the sweep, record the pool
      membership and the full ranking; adopt the row the user would adopt; re-run; diff. Score
      **H1-H3**. Instrument pool membership explicitly - the answer is a SET DIFFERENCE, not a rank
      correlation.
- [x] **P100a3** - **DONE 2026-08-31. `H4` CONFIRMED, `H5` split. `research/OPTIMIZER_RANK_STABILITY.md` Part 2.**
      66.2% of successful rows are dominated on the four core metrics (46-row frontier of 136);
      86.8% on net-worth-plus-Roth alone (18 rows). **The metric SET is the real knob** - 18 rows on
      two metrics, 52 on five - so "show the frontier" moves the choice from *which objective* to
      *which metrics count* rather than removing it. A weaker choice than the one it replaces
      (metrics are columns the table already prints, and widening the set is always safe, since a
      row on the frontier for a set stays on it for any superset), but the phase must say so.
      **Do not call a 46-row frontier "a handful".** Recommended default: the four core metrics.
      Break-even stays OUT of the default - 133 rows have no break-even year, so including it mostly
      measures whether a row was evaluated, which is Part 1's defect leaking into a second place.

#### Stage B - CHEAP CORRECTNESS. No engine change, no ranking redesign. Each shippable alone.

Ordered by payoff per line of code. All three are live defects today, independent of the redesign.

- [x] **P100b1** - **DONE and SHIPPED v11.16d5, 2026-08-31.** Four sites, the `propTax` precedent for a non-DOM field: seeded from `?obj=` at the `OptimizerState` declaration, emitted by `buildShareURL` only when non-default (so links made before this are byte-identical), saved as `optObjective` beside the engine inputs - NOT inside `getInputs()`, which feeds `simulate()` and the MC cache hash and has no business carrying a ranking preference - restored by `applyScenario`, and `setOptObjective` now writes the `<select>` back so the control cannot show one goal while the table is ranked by another. Four in-page assertions; badge 960 (502 in-page + 458 node). Original text: persist the objective. `OptimizerState.objective` is in neither
      `OPT_LONG_TO_SHORT` nor the scenario fields, so a share link silently loses it and two people
      on "the same plan" are shown different winners. URL short-key + scenario field + round-trip
      test. **Highest payoff per line in the phase.** Same class as `P91d`.
- [ ] **P100b2** - **the heirs rate comes from the USER'S OWN PLAN, and is then constant for the sweep.**
      **Specified by the user 2026-09-26**, which replaces this item's original plan (an "explicit,
      documented default"): *"A documented pinned number is useless because it will vary from state to
      state and household to household."*
      **The rule, in their words:** if the user specifies an heirs rate, that is used. If they do not,
      the rate calculated from the first run of the user's plan is used as a constant in all subsequent
      optimizer runs. If they change their plan and that rate changes, the optimizer uses the new
      number in subsequent runs.
      **What is wrong today.** `optimizer_ui.js` does
      `base.futureIRATaxRate ?? (results[0]?.totals.futureIRARate ?? 0)`. `results[0]` is whatever row
      the sweep emitted first - documented as the propwd 0% row - so every after-tax score depends on
      sweep ORDER, and the rate comes from a row that is NOT the user's plan. `P100a2` measured the
      fallback active at 0.12 and not the cause of that defect, but recorded it as a fragility.
      **Build:**
  - [ ] **P100b2a** - derive it once, from the current plan's own run. The page already has that run
        (`runSimulation`), and `totals.futureIRARate` is the year-0 resolved `marginalFedTaxRate +
        marginalStateTaxRate` - the SAME quantity the sidebar's "(auto: N%)" label prints, so the number
        the user reads is the number the sweep scores with. Hoist it into `OptimizerState` at the end of
        the plan run rather than inside `runOptimizer`, and have `runOptimizer` read it.
  - [ ] **P100b2b** - **re-derive on a plan change, never cache across edits.** The plan run already
        happens on every sidebar edit, so this falls out of P100b2a - but pin it: change the state, and
        the rate the sweep uses moves with it.
  - [ ] **P100b2c** - **order-independence test.** Shuffle the results array and assert the rate and
        every after-tax score are unchanged. That is the regression the original sketch asked for, and
        it survives the new design.
  - [ ] **P100b2d** - the one honest fallback left: a plan whose own run produced NO rate (no log, or a
        zero marginal rate in year 0). Today that lands on 0, which values every terminal IRA at par.
        Decide it explicitly rather than by `?? 0`, and say in the ⓘ which case is in force.
  - [ ] **P100b2e** - **FORMULA QUESTION, flagged not decided.** Year-0 marginal is what the auto label
        shows and what this spec therefore adopts, but an heir inherits at the END of the plan, and
        `terminalIRARateFromLog` already computes the trailing same-filing-status average (with `max`
        and a `basis` of 'status' or 'trailing3') for exactly that reason. Worth measuring the gap on
        the plan bank before proposing a switch, because it would move every after-tax score.
- [ ] **P100b3** - **NOW THE PRIMARY FIX OF THE WHOLE PHASE, promoted by `P100a2`, and RESHAPED
      2026-08-31 by the user: "wouldn't a better strategy be to evaluate all rows using perhaps a
      second generic system (e.g. Net Wealth) so that there is still some meaning to the ordering?"
      They are right, and the original "mark them and stop" is the weaker half of the answer.**
      Marking is honest but leaves 133 of 136 rows ungraded, which does not help anyone CHOOSE - and
      a table that refuses to order itself has traded one problem for another.
      **The measured breakdown of the 133 (`P100a2` run, same scenario):**
      **9 of them WERE evaluated** and the answer was "conversions do not pay here" - a real result,
      currently thrown away, because `optimizer_ui.js` does `continue` on `optConv === 0` and never
      records the zero. **124 were never evaluated at all.** Those are different facts and the table
      shows both as blank.
  - [ ] **P100b3a** - **record the zero.** A pool candidate that comes back with `optConv === 0` has
        been MEASURED: its conversion effectiveness is $0. Set it on the base row instead of
        skipping. Nearly free, and it takes the graded set from **3 to 12** on this scenario. "$0"
        and "not evaluated" must then render differently - `$0` vs `-`.
  - [x] **P100b3b** - **SHIPPED v11.16d6, 2026-08-31, EXACT-TIE form. Bands NOT built - see below.**
        BANDED LEXICOGRAPHIC ordering over all metrics, in a per-objective priority order. Superseded the two-key fallback on 2026-08-31 when the user generalized it:
        *"evaluate all rows by ALL known facts - what changes is the weight/priority. Roth Conversion
        Effectiveness might rank first by conversion tax savings, second by final Roth, third by
        break even, fourth by net wealth, fifth by remaining RMD, sixth by account spread, seventh by
        lifetime taxes, eighth by total spendable."* The two-key version was a 2-level case of this
        with a group label; this is the general form and it orders the whole table meaningfully.
        **Name it precisely: this is LEXICOGRAPHIC, not Pareto.** Pareto FILTERS (drops rows beaten
        on every metric, 136 -> 46); lexicographic ORDERS. They compose in that order and neither
        replaces the other.
        **BANDS ARE REQUIRED, not a refinement - measured.** A tie-break only fires when the higher
        key ties, and continuous dollar metrics essentially never do: net wealth has **118 distinct
        values in 133 rows**, so priorities 2-8 would decide 15 rows and an eight-level list would be
        seven levels of decoration. With a band of **1% of the metric's range**, priority 2 decides
        for **118 of 133** and the top group holds **10 plans** - which is precisely the shortlist
        the user was assembling by hand. Band is one number with a defensible default and no
        per-user tuning; it is a knob, and by far the smallest one in play.
        **`spend` is a poor leading key** (3 groups at every band - nearly every plan funds the goal)
        and a good late tie-break. Per-metric facts like that belong in the table, encoded once.
        **A single blended score stays rejected**: conversion savings top out at $2.28M here while
        net wealth runs ~$10M, so a blend sorts by scale and "rank 40" would silently mean "40th by
        net wealth" under a column headed effectiveness - a new lie replacing the old one.
  - [x] **P100b3c** - **SHIPPED v11.16d6 with `b3b`.** ONE shared default priority order, per-objective OVERRIDES only. Nine
        objectives x ~8 metrics is 72 ordering decisions to author and defend, which is exactly the
        kind of table that rots. Each objective overrides its leading metric or two and inherits the
        rest. Nine short overrides instead of seventy-two choices, and a new objective costs a line.
  - **This also fixes the instability**, which marking alone would not have: a row's net wealth does
        not depend on which plan is currently selected. **Caveat, and it is a real dependency:**
        `afterTaxNWCurrentDollars` is computed with `sharedFutureIRARate`, which falls back to
        `results[0]` when the heirs rate is unset - measured identical (0.12) across both runs, but
        not guaranteed by construction. **`P100b2` must therefore land with or before `P100b3`**, or
        the fallback ordering inherits the very instability it is there to remove.
  - **Why not simply evaluate everything - measured, not guessed.** Base sweep 1,535 ms; with the
        pool of 12, 6,238 ms; **392 ms per candidate**; so grading all 136 projects to **~55
        seconds**. That is the honest cost of the obviously-right answer, and it is why `P34` gates
        it. `P100b3` is what makes the table truthful at today's cost; `P100e1` is what eventually
        makes the question go away.
      Original text: Stop ranking unevaluated rows. `?? -Infinity` conflates "converting does not
      help this plan" with "this plan was never offered the chance". Rows outside the pool are NOT
      EVALUATED and must be shown as such - a distinct marker, sorted into their own group, never
      silently ordered as though measured. **This alone removes most of the reported confusion**,
      because **133 of 136 successful rows** are currently ranked on a value nobody computed for them - measured, not estimated. **Raising the pool cap alone does NOT fix this**: 9 of the 12 candidates returned `optConv === 0` and produced no row, so a bigger pool shrinks the tie without closing it - unless `P100b3a` also records those zeros, after which a bigger pool does convert directly into a bigger graded set.

  - **WHAT SHIPPED, and what did NOT.** `OPT_TIEBREAK_KEYS` + `OPT_TIEBREAK_DEFAULT` in
        `optimizer_core.js`, with an optional `tiebreak` array on any objective. Default order
        (user-approved 2026-08-31, option C): net wealth, final Roth, spend, lifetime tax, remaining
        IRA, break-even, then `_id` as a total-order backstop. **`conveffect` overrides it with the
        user's own order** - final Roth, break-even, net wealth, remaining IRA, account spread,
        lifetime tax, spend - because when two plans save the same tax by converting, more Roth is
        the better answer and net-wealth-first is a poor lead for a question about conversions.
        `taxflex` and `earliestbe` are untouched: they have custom rankers with their own tie
        handling and a blanket re-sort would undo what makes them custom.
        **EXACT ties only. Tolerance bands are NOT built** - that is the remaining half of `b3b`,
        and on the measured scenario it is not the urgent half, because `conveffect`'s 133 rows tie
        EXACTLY. Bands matter for objectives whose leading metric already discriminates.
  - **Verified on the reported scenario, not inferred.** 151 of 152 rows are common to a run
        before and after adopting `IRA Draw 9%`, and **their relative order is identical - zero
        positions differ.** Only the current-plan row itself changes, which it should. Under
        v11.16d4 the same action moved a row from 103rd to 20th. Badge 967 (502 in-page + 465 node).
  - **A test caught a real weakness in the backstop.** `_id` was inside the subtracting chain, so a
        non-numeric id produced NaN, which is falsy, and the total-order guarantee silently
        evaporated - re-introducing array-order ranking one level down. It is now compared with
        `<`/`>` outside the chain. The test that found it ranked rows keyed `'x'/'y'/'z'`.

#### Stage C - SCORE THE RIGHT THING. Depends on Stage A only.

- [ ] **P100c1** - **`conveffect` measures an input cost, not effectiveness.** `_convSavings` is
      `baseRow.totals.tax - beResult.totals.tax`: TAX SAVED. The user says plainly that tax saved
      matters less than net worth, final Roth and break-even, which is a statement that the metric
      does not match its own name. Rank on OUTCOME instead: the after-tax wealth delta between a
      strategy and the same strategy without conversions. **Both operands are already in scope at
      `optimizer_ui.js:1546`** (`baseRow` and `beResult`), so the metric change is small; the column
      rename and the changelog entry are the real work. **Behavior change - ranking moves.**
      Keep the tax figure as its own column; it is still worth seeing, just not worth ranking on.

#### Stage D - THE PAYOFF. Answers complication 1. Gated on `H4`/`H5` from `P100a3`.

- [ ] **P100d1** - `dominatedBy(rows, metrics)` in `optimizer_core.js`: pure, UMD-exported,
      node-testable, no DOM. Metric set is the reported ones - after-tax NW, final Roth, spend,
      lifetime tax, break-even year, plus a safety measure once Stage E has one.
- [ ] **P100d2** - **hide dominated rows by default**, with a count and a "show all" escape. A row
      beaten on every metric by some other row is the right answer to no question and should not be
      in a table the user is scrolling. Cheapest large reduction in what the user reads.
- [ ] **P100d3** - **the frontier as the primary surface.** Every row on it is the best answer for
      SOME direction; everything off it is the best answer for none. This answers "I do not know my
      direction" **without asking the user anything**, which is the whole objective of `P100`.
      A weighted blend is explicitly REJECTED: it replaces one choice with five and nobody can
      defend their weights.
- [ ] **P100d4** - **cost-of-choice line** under the winner: "Best for Minimum Lifetime Taxes. Costs
      $X against Maximum Net Wealth." `P30h`'s 3-3 objective disagreement becomes information rather
      than a knob.

#### Stage E - NEEDS `P34`. Do not start before it lands.

- [ ] **P100e1** - **the pool cap of 12 IS the instability.** Either raise it until it stops binding,
      or make membership deterministic and independent of the user's own plan. **Acceptance test
      (`RS`):** change only the user's selected strategy and assert the set of `⇌` rows is unchanged.
- [ ] **P100e2** - `gapFillWeights` as a sweep dimension. Now `P102e1`; see that phase for the
      design. **The 378 figure was WRONG and it was the whole objection** - it assumed the dimension
      crosses every row. Only 3 of 8 families can feel it (Proportional, Reduce, Guyton-Klinger),
      and the clone passes clone `unmodified` only, so both endpoints cost **+22 rows on ~179**, not
      378. ~~126 rows x 3 positions = 378 before `P75`/`P35` add an arm.~~
- [ ] **P100e3** - **re-score the frontier under Monte Carlo before calling anything best.** A winner
      on one deterministic projection is a point estimate. "The tool does all the work" must not
      become "the tool overfit to a point forecast, confidently." Report near-optimal bands, not the
      argmax alone: a plan 0.5% behind on the goal and ahead on three other metrics is the better
      recommendation, which is the user's own "almost as good may be better" instinct.

#### Stage F - DESIGN. No dependency, but worth nothing until B-D land.

- [ ] **P100f1** - classify every sidebar input as **FACT** (only the user knows it: ages, balances,
      basis, spend goal, state, SS, pension, assumptions) or **POLICY** (the tool should decide it:
      strategy, limit, conversion switches, extra conversion, stop year, ordered sequence,
      Roth-before-Brokerage, gap-fill weight, cycle brokerage). The list IS the deliverable and it
      will be argued over. Today they are one undifferentiated sidebar, which is the "12 values"
      complaint in its concrete form.
- [ ] **P100f2** - the reorganized flow: enter facts -> pick one goal -> read the answer. Policy
      fields become OUTPUTS shown as "the plan we found", editable only behind an explicit override.

### What was considered and rejected, so it is not re-derived

| rejected | why |
|---|---|
| **weighted blend of objectives** | replaces one choice with five; the weights are undefendable and the user asked for LESS fuss |
| **objective becomes a strategy** (the user's option B) | an objective is a SCORING rule, not a withdrawal rule. Crosses 9 objectives x 12 strategies and rebuilds this problem one level down with 108 menu entries |
| **pick one objective and fix it** (option C) | right for the DEFAULT - it is what `balanced` already is - but it discards the evidence and does not help the user who wants a compromise |
| **`P30i`'s three-position gap-fill control** | ~~superseded by `P100e2`~~. **HALF WRONG, corrected 2026-09-01 (`P102`).** `rothGapFill` shipped BOTH a sidebar control and the sweep clone, and needed both: the row-click adopt path writes into a real control, so a swept dimension with no input is not adoptable. The control is the LANDING PAD for the swept row; `P102f` demotes it |

- **Status:** NOT STARTED. Stage A is the gate and `P100a1` needs the user's scenario.
- **Depends on:** Stages A-D depend on nothing outside this phase. Stage E depends on `P34`.
- **Priority note:** if this phase is accepted, **`P34` moves to O0** - it gates Stage E, and Stage E
  is where "the tool does all the work" actually becomes affordable.

---

## P98: the Documentation tab reported a test failure that was not one  *(2026-08-31, user-reported, DONE v11.16cf)*
**COMPLETE.** v11.16cf, 2026-08-31. Full body in `.planning/task_completed.md`.

## P94: remove the `minlimit` strategy entirely  *(2026-08-29, user-decided, DONE v11.16aa)*
**COMPLETE.** v11.16aa, 2026-08-29. Full body in `.planning/task_completed.md`.

## P97: the limit warning blamed spending for RMDs  *(2026-08-30, user-reported, DONE v11.16b0)*
**COMPLETE.** v11.16b0, 2026-08-30. Full body in `.planning/task_completed.md`.

## P96: the ACA note told a household past 65 to change something that cannot help  *(2026-08-29, user-reported, DONE v11.16ab)*
**COMPLETE.** v11.16ab, 2026-08-29. Full body in `.planning/task_completed.md`.

## P95: an ACA cap that cannot be used is replaced silently  *(2026-08-29, found while verifying P94, DONE v11.177b 2026-09-07)*

**THE ORIGINAL DIAGNOSIS WAS WRONG, and the title above is the corrected one.** As written this
phase said `buildShareURL` emits `?str=bracket&sr=aca400`, that loading it lands the dropdown on
`10`, and that `refreshStratRateOptions()` was "the obvious suspect" for rebuilding the list out
from under `loadFromURL`. The observation was real. Every inference from it was not.

**The round trip is not broken and probably never was.** Measured at v11.1779 by loading every
value the menu offers in its own iframe and reading `stratRate` and `getInputs()` back: **15 of 15
selectable values survive**, ACA included. The two that move - `IRMAA5` and `37` - are the disabled
sentinel rows that name a floor rather than a ceiling, and clamping them down one entry is the
behavior `clampStratRateSelection` exists for. `refreshStratRateOptions` restores the selection
across its own rebuild correctly.

**What actually happened** is that the repro URL carried no ages, so it ran on the page defaults,
where both people are on Medicare when the plan starts. `updateACAWarning` disables the ACA rows in
that case - correctly, there is no premium subsidy for a cap to protect - and then moved the
selection to `[...sel.options].find(o => !o.disabled)`. **The list is sorted by dollars, so "first
enabled" is the SMALLEST limit in the menu**: an $84,049 cap was answered with a $24,800 one, three
times tighter, on taxable income where the request was MAGI, and a target to fill where the request
was a cap to stay under. `medicareAlready` makes the sidebar warning silent on purpose (`P96`), so
nothing on the page said any of it.

- [x] **P95a DONE** - the fallback is now the menu's own default, read off the option list's
      `selected` attribute rather than named in the gate, and the substitution is recorded in
      `ACA_GATE_SWAP` for the two paths that load a plan the user did not choose: `loadFromURL` and
      `commitScenario`. `reportACAGateSwap()` **appends** to the message box rather than calling
      `showMessage`, because `reportSummaryDrift` writes the scenario's own "loaded" line into the
      same single box immediately before it. A sidebar age edit still swaps quietly, per the user's
      call - the loaders are the only callers who read the record.
      The IRMAA values were checked the same way and are fine (see the 15 of 15 above).
- [x] **P95b DONE** - two in-page tests. `everyLimitSurvivesAShareLink` loops every ENABLED option
      through `buildShareURL` and asserts the emitted `sr` decodes back to an option that exists with
      exactly that value, with an omitted param accepted only for the default. It moves the ages off
      the page defaults first, or the ACA family is not in the sample at all - which is the mistake
      the original repro made. `anUnavailableCapFallsBackToTheDefaultAndSaysSo` pins the gate: the
      landing spot is the default, is not a federal bracket, names both limits, and clears on read.

- **The user's call, 2026-09-07:** the substitute is **Below IRMAA**, the menu default, over
  "nearest enabled limit" (12% Fed, $100,800) and over keeping today's `10% Fed`. Both people being
  on Medicare is exactly the case where the cap has lost its purpose rather than needing a near-miss
  replacement, and the default is a MAGI ceiling like the entry it replaces where a federal bracket
  is taxable income (`P87`). Announced on **load paths only**.
- **What this cost:** one line of fallback, and the evidence to know which line. The lesson is in
  `findings.md` - a repro URL that omits a parameter is not a smaller test case, it is a different
  household.

---

## P93: name the year the assets belong to  *(2026-08-29, user-decided, DONE v11.16a9)*
**COMPLETE.** v11.16a9, 2026-08-29. Full body in `.planning/task_completed.md`.

## P92: a chosen limit is the limit - no silent min, and say so when it cannot be met  *(NEW 2026-08-29, user-decided, O0)*
**COMPLETE.** v11.16aa + v11.16ab + v11.16af, 2026-08-29. Full body in `.planning/task_completed.md`.

## P91: the Stress Test's first result is computed on a stale plan horizon  *(NEW 2026-08-29, user-reported, O0, NOT a regression)*
**COMPLETE.** Shipped v11.16a5. Full body in `.planning/task_completed.md`. One item stays
live - a real gap, not a plan:

- [ ] **P91d** *(the one live item in this otherwise DONE phase; kept here rather than parked because it is a REAL gap, not a plan)* - **the Monte Carlo controls are in neither the saved scenario nor the
      share URL.** No `mc-*` key appears in `OPT_LONG_TO_SHORT` or the scenario field list, and
      `mc_tab.js` uses no `localStorage`. So paths, seed, stress count and stress window reset to
      their defaults on every load and cannot be shared. That is a separate gap and may be
      deliberate; it is recorded here because it is the first thing a reader will suspect when two
      runs of "the same plan" disagree, and it is NOT the cause of this one.

## P90b: the Cash Reserve warning named a value the field cannot hold  *(2026-08-29, user-reported, DONE)*
**COMPLETE.** 2026-08-29. Full body in `.planning/task_completed.md`.

## P90: two chart fixes  *(2026-08-29, user-reported, DONE v11.16a4)*
**COMPLETE.** v11.16a4, 2026-08-29. Full body in `.planning/task_completed.md`.

## P89: the ACA age gate read a year the plan does not start in  *(2026-08-29, user-reported, DONE v11.16a4)*
**COMPLETE.** v11.16a4, 2026-08-29. Full body in `.planning/task_completed.md`.

## P88: an Extra Roth Conversion never reaches MAGI, so IRMAA never charges it  *(NEW 2026-08-29, user-raised, O0)*
**COMPLETE.** v11.16a4, 2026-08-29. Full body in `.planning/task_completed.md`.

## P87: the "Limit" dropdown mixes THREE income bases  *(2026-08-29, user-raised, DONE v11.1790 2026-09-08)*

**The question, as asked:** the tax-bracket limits in the strategy "Limit" dropdown are income
thresholds, but the IRMAA limits should be MAGI thresholds - are they?

**Answer: the IRMAA half is right. The federal half is the one on the wrong basis.** Both come out
of the same dropdown (`generateStratRateOptions`, `optimizer_ui.js:5995`), both land in the same
variable, and both are then spent by the same line of engine code - which treats every one of them
as a MAGI ceiling.

### The three ceiling kinds, and what each one actually is

| dropdown entry | table it reads | that table's true basis | what the engine compares to it | verdict |
|---|---|---|---|---|
| `IRMAA Tier n` | `TAXData.IRMAA.*.brackets` | **MAGI** = AGI + tax-exempt interest | MAGI-shaped aggregate | **right** |
| `n% Fed` | `TAXData.FEDERAL.*.brackets` | **taxable income**, i.e. AFTER the standard deduction (`std: 32200` is a separate field on the same object) | MAGI-shaped aggregate | **wrong by one deduction** |
| `n% FPL` (ACA) | FPL multiple | **ACA MAGI** = AGI + tax-exempt interest + ALL Social Security, taxable or not | MAGI-shaped aggregate | ceiling right, the overage check is wrong (below) |

### Where each claim comes from

- The IRMAA branch (`optimizer_core.js:912-937`) reads the IRMAA table, forward-indexes it by the
  two-year lookback (`irmaaFwdFactor`, `:214`), subtracts the `irmaaMarginMode` margin and then 1,
  so the ceiling lands strictly inside the tier. The charge itself uses
  `yr.tax.MAGI = federalAGI + taxExemptInterest` (`taxengine.js:1516`), which is SSA's definition.
  Nothing to fix here; P66 and P83 already did this work.
- The federal branch (`:957-967`) takes `findLimitByRate(...).limit` - the raw bracket top,
  `211400` for the 22% MFJ ceiling. That is an after-deduction number. Nothing adds the deduction
  back anywhere on the path.
- Both then reach the same sizing line, `optimizer_core.js:1964`:
  `iRAbracketRoom = yr.limit - yr.taxableInc - yr.fixedInc - yr.taxableInterest - yr.taxableDividends`
  Gross components, no deduction subtracted. And `bracketOverage = max(0, yr.tax.MAGI - bracketTarget)`
  (`:2233`, `:2475`) judges the result against MAGI **for every mode**, federal included.
- The function's own header already states the intent: "MAGI ceiling for bracket/minlimit/aca
  strategies" (`:854`). The intent is coherent; the federal numbers poured into it are not MAGI
  numbers.

### What it costs

"Fill the 22% bracket" stops when **MAGI** reaches the 22% top, so taxable income stops one standard
deduction short of it - about $32,200 MFJ in 2026, more with the two $1,650 age-65 bumps and the
$6,000-per-filer senior deduction (`optimizer_core.js:1359`). That is conversion and withdrawal room
the strategy was asked for and never used, every year, silently. Direction is always the same: the
plan under-fills. No cliff is ever crossed, which is why this has never announced itself.

### Second, smaller basis gap, and it points opposite ways in the two modes

`yr.fixedInc = yr.s1 + yr.s2` (`:1586`) is the FULL Social Security benefit. Which is correct depends
on the ceiling:

- **IRMAA and federal** want the TAXABLE portion, at most 85%. Using the full benefit overstates
  income by up to 15% of SS, so sizing undershoots the tier it is aimed at - conservative, and in
  the same direction as the deduction gap above.
- **ACA** wants the full benefit; the statute adds non-taxable SS back. Here the current code is
  right by accident of sharing the line.
- The mirror image shows up on the measurement side: `yr.tax.MAGI` has no non-taxable-SS add-back,
  so ACA's `bracketOverage` understates how far over the FPL cap a year actually went.

Interest and dividends in the same aggregate are beginning-of-year estimates, flagged in-code as
"APPROXIMATE worst case" (`:1589`). Same direction again.

### Why this is `measure first` and not a one-line fix

Every candidate fix MOVES the ceiling, so every bracket / minlimit / ACA row changes: withdrawals,
conversions, lifetime tax, the Optimizer ranking, the Break Even verdict. Nothing here will be
byte-identical, and P85's lesson applies - a "this cannot affect that" claim does not survive the
withdrawal feedback loop. Budget for a re-run of the sweeps that quote bracket rows, and for a
changelog entry saying saved plans will not reproduce.

- [x] **P87a** - **DONE 2026-08-29, and it inverted the phase.** `bracketbasis_harness.js`,
      `research/BRACKET_CEILING_BASIS.md`, 240 cells x 2 arms.
      **The defect is confirmed exactly:** a Fill Bracket 22% plan aims at $211,400, lands MAGI on
      $211,400 and federal TAXABLE income on $179,200, against a $32,200 deduction. To the dollar,
      every year, growing with indexation and the age-65 bumps to $70,876 by 2054. **Neither operand
      is wrong** - the bracket top is the right edge of the right bracket, and the deduction
      reconciles to the cent including the OBBBA senior deduction and its phase-out (2027 = $33,005
      std + $1,691 age bump + $1,999 senior, sunsetting to $0 in 2029). The defect is a UNITS
      MISMATCH: `iRAbracketRoom` subtracts GROSS income from a POST-deduction threshold and
      `bracketOverage` measures MAGI against it, so a pre-deduction quantity is capped at a
      post-deduction number and nothing in between converts one to the other.
      **Correcting it costs money in 51 of 74 clean cells (49 of 71 when re-run 2026-09-08), median -$47,092 then, -$47,549 now** - but see the user
      correction below, because that is a fact about the STRATEGY and NOT a verdict on the fix.
      The sign is set by the BRACKET: 12%
      gains (median +$159,278, best +$1,201,973), 22% loses (-$173,437, worst -$2,523,647), 24%
      loses (-$14,583). The separator is OVER years and nothing else - a cell that gains was already
      breaching its ceiling every year, so the ceiling was not governing it and lifting it turns a
      forced draw into an ordinary one (lifetime tax -$53,590); a cell that loses had ZERO OVER
      years, and lifting a ceiling that genuinely governed just draws more, earlier, for $314 of tax.
      **`minlimit` is out of the phase entirely:** 0 of 40 cells move, because its ceiling is
      `yr.IRMAALimit` built from the bracket top containing the SPENDING GOAL ($211,399 where Fill
      Bracket 24% aims at $403,550), so the federal side of the min is never selected. That also
      makes the "24%" in `Min Limit 24%` close to decorative - a separate question, not P87's.

      **USER CORRECTION, same day, and it overturns the verdict this task first drew.** The first
      reading was "the fix loses money, so the premise is refuted, so do not build `P87b`". That
      judges a CORRECTNESS question with a WEALTH metric. When a user picks `22% Fed` or `IRMAA
      Tier 2` the contract is FILL TO THAT LIMIT: fund the spending, convert or bank the rest. They
      are not asking the tool to minimize tax - if they were they would not have named a ceiling.
      Stopping one deduction short fails that contract whether or not stopping short leaves them
      richer. The 51-of-74 result stays TRUE and stays REPORTABLE; what it measures is that filling
      the 22% and 24% brackets is often a worse strategy than under-filling them, which is the
      Optimizer ranking's job to surface, not a licence for the engine to under-deliver the strategy
      that was selected. An accidental hedge is not a design.

      **TARGETS AND CAPS ARE DIFFERENT CONTROLS and one `yr.limit` carries both.** `n% Fed` and
      `IRMAA Tier n` are TARGETS - reaching them is success, stopping short is the defect. `n% FPL`
      is a CAP - staying under is success and a breach is the risk. The engine already splits them
      on BREACH behavior (soft cap with third-pass forced draws vs strict ACA with `acaBreach`); it
      does not split them on FILL behavior, and the target case is the one being let down.

      **AND NOTHING SIZES A CONVERSION AGAINST THE CEILING - measured, and larger than the deduction
      gap.** Over the same 74 clean cells, total voluntary draw rose in only 18, and of the extra
      draw only **32% became conversion**; the other 68% became IRA-sourced spending displacing
      Brokerage and Cash draws (delivered spend is identical by the CLEAN filter, so it is not new
      spending). Conversions were UNCHANGED in 29 of 74 cells. The code says why: the only two
      claimants on the headroom are `iRAbracketRoom` (`:1964`), which sizes the IRA WITHDRAWAL with
      spending funded first, and `extraConversionAmount`, which the user types and which is not
      ceiling-derived. `convertExcessToRoth` (`:2636`) calls itself "a pure REALLOCATION" of
      whatever after-tax surplus remains, capped by `netWithdrawals.IRA`; `applyConversionGrossUp`
      (`:3016`) grosses up that existing surplus and never reads `yr.limit`; "Maximize Conversions"
      is just those two flags together (`optimizer_ui.js:4705`), not "convert up to the limit".
      **User model: limit minus needed spending = conversion headroom. Engine model: the limit sizes
      a WITHDRAWAL and conversion is a downstream by-product of surplus routing.** They agree 32% of
      the time by dollars.

      Priority verdict: **P87 stays O2**, `P87b` is reclassified from optional optimization to
      correctness fix, and a new `P87g` carries the conversion-sizing gap.
- [x] **P87b DONE - and it needed no work.** The federal deduction add-back SHIPPED under `P92a`
      (`limit += dedAddBack` in the federal branch, `yr._ceilDedAddBack` computed two-pass in
      resolveSpendTarget), and the research input `bracketCeilingAddDeduction` this phase's own
      "Left in the engine" note still lists was removed when it shipped. Nobody ticked the box.
      **A phase can be finished by another phase; check the code before scheduling the work.**
      The decision text is kept below for the record - form (i) is what shipped.
- [x] ~~DECIDE the federal fix.~~ **A CORRECTNESS fix, not an optimization** (see the user
      correction in `P87a`): a named ceiling is a contract to fill, and the engine fills one
      deduction short of it. The measured wealth cost is a CONSEQUENCE TO DISCLOSE, not a reason to
      decline - the changelog entry must say plainly that bracket rows will withdraw and convert
      more and that saved plans will not reproduce. The two forms, unchanged:
      **(i)** raise the federal ceiling to `bracket top + the year's deduction`, keeping the MAGI
      comparison. Must read the SAME deduction `calculateTaxes()` uses (std + age bumps + senior
      deduction with its phase-out), or the ceiling and the tax disagree - a second source of truth
      for the deduction is the failure mode to avoid.
      **(ii)** compare federal-mode ceilings against taxable income instead of MAGI. Narrower blast
      radius in the sizing line, but it forks `bracketOverage` by mode.
- [x] **P87c** - **DONE and SHIPPED v11.16d4, 2026-08-31.** The SS term in the sizing
      aggregate: taxable portion for IRMAA/federal, full benefit for ACA. Measured shape is in
      `research/BRACKET_CEILING_BASIS.md` section 9 - `short / SSincome` is `0.150000` exactly, min
      equal to max, in every affected year on every ceiling family, worth $168,500 of unused headroom
      on one $2.8M Fill Bracket 22% fixture. Harness `.test_harnesses/underfill_harness.js`, re-run
      2026-08-31 and reproduces to the dollar.
      **The circularity is real but may be inert in the binding regime.** `calculateTaxableSocialSecurity`
      (`taxengine.js:1290`) is monotone non-decreasing in provisional income and CAPPED at
      `0.85 * totalSS`. A plan filling a 22% bracket or an IRMAA tier is far above the second
      threshold ($44,000 MFJ, never indexed), so the cap binds and the taxable share does not move
      with the draw at all - which is exactly why the measured ratio is a constant. Whether that
      holds at the LOW ceilings (10%/12% Fed, low FPL multiples) is the open question, and it decides
      the fix.
  - [x] **P87c1** - DONE. MEASURE the regime split before building, `P87a` precedent. Across the grid, in
        years where a ceiling binds: is `taxableSS` pinned at `0.85 x SS`, in the 50% tier, or 0?
        Needs `-taxableSS` in the log (hidden field, same precedent as `-fedTaxableInc` /
        `-fedDeduction`). If the cap binds everywhere a ceiling does, a closed-form subtraction is
        enough; if the sloped tiers appear, `P87c2` must solve the fixed point.
  - [x] **P87c2** - DONE. BUILD behind a default-off research input, two-arm harness, cost measured on the
        same grid `P87a` used. MAGI is piecewise-linear in the draw with slope 1, 1.5, 1.85 or 1
        (capped), so the fixed point is exactly solvable and iteration is a fallback, not the design.
        **ACA keeps the full benefit** - the statute adds non-taxable SS back, so the fork is by
        ceiling KIND, not one global change. Read the SAME taxable-SS function `calculateTaxes()`
        uses; a second source of truth for the SS split is the failure mode `P92a` warned about for
        the deduction.
  - [x] **P87c3** - DONE. SHIP: default on, tests (`P87e` shape), `TestTiers.EXPECTED` reconciled across
        all three suites, changelog entry saying bracket and IRMAA rows draw and convert more and
        saved plans will not reproduce.
  - [x] **P87c4 DONE v11.1790.** Report section 12, harness `.test_harnesses/harvestceil_harness.js`.
        `_ceilRoomAbove` forks on the ceiling's KIND, so ACA keeps the full benefit in the harvest
        branch too. **The guard binds in 339 of 648 cyclic cells**, 116 with the shipped
        `cycleCoexist` default and all 116 clean: median lifetime tax +$608, median ending net worth
        -$5,259, down in 98 of 116, worst -$46,443. Same verdict as `P87a`, unchanged.
        **Still open, deliberately:** `getLTCGBracketRoom(ordFloor, ...)` reads the same aggregate and
        was NOT corrected. LTCG brackets are TAXABLE-income thresholds, so the right basis there
        involves the deduction as well as the benefit - two errors pointing the same way, needing
        their own measurement rather than a copied line.
        Found on the way: the `cycleCoexist` branch destructured `computeBracketCeiling` without
        `kind`, so `yr.ceilingKind` was undefined in exactly the years that branch decides a draw.
  - [x] ~~NEW, found while shipping `P87c`, NOT fixed.~~ The SAME full-benefit
        subtraction survives in the brokerage-harvest branch (`optimizer_core.js`, the
        `isBrokerageYear` arm): `_baseOrdinaryInc` includes `yr.fixedInc`, and it is compared against
        a MAGI ceiling in the LTCG top-off guard. That branch runs INSTEAD of the sizing line, so a
        harvest year still stops short. Left out of `P87c` on purpose - the same aggregate also
        feeds `getLTCGBracketRoom`, where the right basis is a different question, so correcting it
        needs its own measurement rather than a copied line. No fixture in the `P87c` grid enables a
        harvest cycle, so nothing in section 10 measures it either way.
  - **Cost is a consequence to disclose, not a reason to decline** - the `P87a` user correction
        applies unchanged. A named ceiling is a contract to fill.
- [x] **P87d DONE v11.1790 - the add-back, not the tooltip.** Report section 11, harness
      `.test_harnesses/acamagi_harness.js`. `ceilingMAGI(yr)` at all three sites that decide
      `bracketOverage`, logged hidden as `-acaMAGI`; `tax.MAGI` untouched, exactly as this item said.
      Gated on `yr.isACAStrategy`, so a lapsed cap gets no add-back and stays unbreachable.
      **The measurement is what settled it, and it is bigger than a tooltip could carry:** the cap was
      SIZED on the ACA definition all along (`_ssCeilRoom = yr.limit - yr.fixedInc`) and MEASURED
      against the SSA one, so two halves of one cap were in two units - one-directionally, since
      `acaMAGI >= MAGI` always. Over 2,880 live ACA plan-years: **342 flip clean to breached**, the
      breach rate goes 43.5% -> 55.4%, and **12 of 360 plans report zero breaches while breaching**.
      That last figure is not a column - `acaBreach` feeds `totals.acaBreachYears`, which the
      Optimizer reads to flag a row untenable.
- [x] **P87e DONE v11.1790.** Five tests, `optimizer_core.tests.js` (429 total). Three for `P87d`
      (the add-back identity and that it is SCOPED to an ACA cap; that the overage is decided on
      `acaMAGI`, so a year landed exactly on the cap reads zero rather than the whole untaxed benefit
      as spare room; that a breach visible only on the add-back is flagged and a lapsed cap still is
      not) and two for `P87c4` (a harvest year realizes at least as much and still respects its
      ceiling; an ACA harvest year is byte-identical under both bases). The first two items below were
      already covered by `P92a`/`P87c` and are still green.
- [x] ~~Tests: a fixed plan on `22% Fed` lands federal TAXABLE income on the bracket top,~~
      not MAGI; a plan on `IRMAA Tier 1` keeps `tax.MAGI` inside the tier (already covered, keep it
      green); an ACA plan with large SS is measured against the add-back definition.
- [x] **P87f DONE v11.1790.** The note under the menu now names the income for all three families:
      a federal bracket limits TAXABLE income (already did), an IRMAA tier limits MAGI "your total
      income before your deduction", and an ACA cap limits ACA MAGI, which "counts your whole Social
      Security benefit, including the part that is not taxed". README updated in two places, one of
      which was a caveat claiming the ACA/IRMAA MAGI difference was NOT modeled - false as of `P87d`.
- [x] ~~The dropdown prints `22% Fed  ·  $211,400` and never says WHICH income that is;~~
      the honest answer today is "MAGI, though the number came from a taxable-income table". Label
      it, and say the same in the README's strategy section. **Valuable but not the whole answer** -
      naming the basis helps a reader understand the ceiling; it does not deliver the headroom they
      asked for. If `P87b` ships, this label changes with it.
- [x] **P87g** - **CLOSED 2026-09-03 by `P106d`. Its premise was false, and this paragraph was the
      last place still carrying it.** It read "nothing in the engine converts INTO the ceiling on
      purpose", and on that basis called itself larger than the deduction gap. **Picking the limit IS
      the ceiling.** Fill sizes the withdrawal to it, and with Convert Excess to Roth on, the room
      above spending becomes the conversion by construction: measured at a binding year, ceiling
      $243,600, MAGI landing on $243,600 to the dollar, $238,179 drawn, $145,721 to spending,
      **$92,458 converted**. Extra Annual Roth Conversion is a second, blunter ceiling available to
      any plan. The user said so on 2026-08-30 and was right; the correction reached
      `research/BRACKET_CEILING_BASIS.md` section 7, its index row and the `P92` status block that
      same day, but not this item, which is why `P106d` existed.
      **What actually survives is narrow and is not a defect:** when the ceiling MOVES by one
      deduction, 32% of the extra draw comes out as extra conversion and the other 68% funds spending
      that would otherwise have come from Brokerage and Cash. The household still converts whatever
      the ceiling leaves after spending, at a higher ceiling. P92a's "median conversion change $0"
      is not counter-evidence either - AT years are the minority, so the ceiling was not binding in
      the median cell.
      **Both of its blockers are gone and so is its one open question.** `P88` is COMPLETE (v11.16a4)
      - that was the real defect behind the `fundConversionWithCash` flag, where neither
      additional-conversion path reached `yr.tax.MAGI`. The underfill that outlived the correction -
      the plan not REACHING its ceiling in later years - was `P87c`, DONE and SHIPPED v11.16d4.
      Nothing here is left to build.
- **Status:** `P87a` DONE 2026-08-29; its first verdict was overturned by the user the same day; `P87b` reframed from
  `P87b` reclassified as a correctness fix with a disclosable cost, `P87f` kept but demoted from
  "the whole answer", `minlimit` dropped from scope, and `P87g` opened for the conversion-sizing
  gap. `P87c`/`P87d` are untouched by the measurement - it armed the deduction leg only, not the
  Social Security basis and not the ACA add-back. `P87d` gains weight from the target/cap split:
  ACA is the one entry in the dropdown whose job is to stay UNDER, so its overage reading is the
  number that matters for it.
- **Depends on:** nothing. P66/P83 already settled the IRMAA indexing and margin.
- **THE PHASE'S OWN LESSON, and it is not the tax code.** Three separate ceiling families were
  compared against three different definitions of income by one line of code each, and every one of
  the three errors ran in the SAME direction - under-reporting or under-filling - so none of them
  ever announced itself. `P87a` (deduction), `P87c` (Social Security, sizing line), `P87c4` (Social
  Security, harvest branch), `P87d` (Social Security, ACA measurement). **When a quantity is
  compared against a threshold, the unit of both sides is a thing to check, not to assume**, and a
  fix applied to one branch does not reach the branch that runs INSTEAD of it.
- **Left in the engine by `P87a`:** the research-only input `bracketCeilingAddDeduction`, default
  off and set by no UI (`optimizer_core.js:980`), and two hidden log fields, `-fedTaxableInc` and
  `-fedDeduction`. All three are inert unless the harness arms them.

---

## P86: the Current-$ basis - a lifetime total is the SUM OF DEFLATED YEARS, not a deflated total  *(DONE 2026-08-28, user-raised; b-f shipped v11.1690, commits bd2c875..976452e)*
**COMPLETE.** v11.1690, 2026-08-28. Full body in `.planning/task_completed.md`.

## P74: Monte Carlo lost half the strategy identity in transit  *(fixed v11.1642 2026-08-25, user-reported)*
**COMPLETE.** v11.1642, 2026-08-25. Full body in `.planning/task_completed.md`.

## ID migration table

| Old | New | Note |
|---|---|---|
| `PA` | `P41` | |
| `PB` | `P42` | supersedes the old `P3`, which is archived |
| `PC` | `P43` | |
| `PD` | `P44` | supersedes the old `P7`, which is archived |
| `PE` | `P45` | |
| `TPP-1`, `TPP-2` | `P46a`, `P46b` | TPP-3/4/5 shipped and are archived |
| README Caveats Audit | `P48` | |
| P35 `PR 1`..`PR 8` | `P35a`..`P35m` | see the alias in each P35 task line |
| P35 `PR 3a`/`3b`/`3c`/`3d` | `P35c`/`P35d`/`P35e`/`P35f` | cited by these old names in merged PRs #147/#149/#150 |
| P35 `PR 4` (code) | `P35g` | the brokerage basis step-up |
| P35 `PR 4` (README) | `P35h` | was a **duplicate `PR 4`**; now its own ID |
| P36 `PR 1`.. | `P36a`.. | |
| P36 "run it twice" `P36a`/`P36b` | `P36 round 1` / `P36 round 2` | renamed to stop colliding with the new sub-item letters |
| `P20` + `Table of Contents` | — | duplicate pair, both complete, archived |
| `PF11` (two headings) | — | the DONE one and its SUPERSEDED original, both archived |

---

---

## P19: taxengine.js Architectural Cleanup
**Why:** A full review of taxengine.js (2026-07-02, see `~/.claude/plans/review-taxengine-js-for-1-groovy-balloon.md`) found the circular core.js↔taxengine.js dependency — **fixed same session**: `getRateBracket`, `findLimitByRate`, `findUpperLimitByAmount`, `calculateProgressive` moved from core.js into taxengine.js (new "Bracket utilities" section right after `RMD_TABLE`), so taxengine.js no longer depends on core.js while core.js still depends on taxengine.js (one-directional now). Also fixed as part of that pass: dead `Retirement_Projection.html` polyfill removed (it now transparently uses the real taxengine.js functions), 5 low-risk comment/dead-code fixes in taxengine.js, and a live CPI-inflation-drift bug in `Retirement_Projection.html` (AL/MT/ND/OH/SC brackets were incorrectly inflating). node 51/51 + browser 240/240 verified after each change. The items below are the findings from that review NOT yet addressed.

- [x] **P19a** — **Bracket-walk consolidation:** DONE (d52ffac, 2026-07-07). `findBracketIndex()` helper added; `calculateProgressive()` gained a `startPosition` param so the capital-gains split reuses it (verified byte-identical output).
- [x] **P19b** — **Return-object alias cleanup:** DONE (d52ffac). `calculateTaxes()` duplicate names (`state`/`stateTax`, `fedRate`/`federalMarginalRate`, `stRate`/`stateMarginalRate`, `irmaaMagi`/`MAGI`, `stagi`/`stateAGI`) unified onto one canonical name each; all consumers updated. Bonus: repo-wide IRMAA identifier casing normalized with backward-compatible `?stratRate=irmaa2` URL parsing.
- [x] **P19c** — **Unify `computeIrmaaInline()` with `calcIRMAA()`:** DONE (d52ffac). `computeIrmaaInline()` deleted; Retirement_Projection.html now calls `calcIRMAA()` directly with `onMedicareCount` (fixes missing per-spouse Medicare-age gate).
- [x] **P19d** — **`irmaa_and_rmds.html` duplicate bracket math:** DONE (d52ffac). Now reuses new `calculateTaxableSocialSecurity()` extracted into taxengine.js; also fixed its "Annual IRMAA Surcharge" column (was showing monthly value, understated 12x).
- [x] **P19e** — **Script load-order normalization:** DONE (d52ffac). taxengine.js now loads before core.js in retirement_optimizer.html.
- [ ] **P19f** — **State coverage (13 of 51 jurisdictions uncoded):** LA/UT (flat, easy). 11 graduated states (AR/DE/HI/KS/MO/NJ/NM/OK/RI/VT/WV) — MO/WV need year-keyed rate tables (active phase-downs, same pattern as GA/NE/KY); AR/DE/MO/NJ/NM/RI/VT/WV need per-state partial-SS-taxation thresholds; NJ needs a >$1M surtax bracket; VT needs a low-income exemption rule. RI/VT CPI-indexing is actually free (already the default). See the review plan file for the full per-state breakdown.
- [x] **P19g** — **Local (county / city / school-district) income-tax disclosure NOTES:** DONE 2026-08-15.
  The engine models **zero** sub-state income tax anywhere. Added or strengthened per-state `NOTE` flags for
  every supported state whose local income tax reaches the income this tool computes — retirement
  distributions **plus interest, dividends, and capital gains** (the key discriminator: earned-income-only
  local taxes miss retirees). Full income base, effectively unavoidable: **MD** (all 23 counties + Baltimore
  City, 2.25-3.3%; note strengthened), **IN** (all 92 counties, ~0.5-3%; note strengthened). Big-city or
  partial base, notes new: **NY** (NYC 3.08-3.88% + Yonkers, full base), **OH** (school-district income tax,
  "traditional"-base districts only — Ohio cities tax wages, not a retiree's investment/retirement income, so
  they are correctly out of scope), **MI** (city tax exempts pension/SS but taxes interest/dividends/cap-gains),
  **OR** (Portland-metro SHS + Multnomah PFA, threshold-gated; state had no NOTE at all before), **PA**
  (Philadelphia School Income Tax on dividends + certain non-bank interest only; PA's EIT/wage taxes miss
  retirees), **IA** (school-district + EMS surtax on the investment-income portion). **Deliberately NOT flagged**
  (verified no gap for this tool's income types, per the state-NOTE style rule): **KY** and **AL** local
  occupational taxes, and the **PA/OH** wage/municipal taxes, fall on **earned income only**; **CA** and **CO**
  have no personal local income tax (CO's is a flat head tax). Scope is income tax only — property, parcel, and
  business taxes are out of scope by design. `node optimizer_core.tests.js` 263/263; `taxengine.js` parses;
  Oregon NOTE render verified in-browser, console clean.
  **DECISION (user, 2026-08-15): NO version bump, NO changelog.** No taxation changed, only the information
  shown about states. The state-tax documentation gets folded into the changelog the next time a material
  (behavior-affecting) change ships, not on its own.
- [ ] **P19h** — **Optional local-income-tax modeling — thumbnail plan, prioritized by expected retirees affected.**
  Four mechanisms, each matched to how that state's local tax actually behaves. **Modeling ceiling to state up
  front:** ~4,000 US municipalities levy some income tax; the tool will never enumerate them, so the honest
  target is "cover the largest affected retiree populations with a preset or kicker, and disclose the rest via
  P19g," not completeness.
  - **A. Big city = its own jurisdiction.** When a city's rate is high, progressive, and hits the full income
    base, add a dropdown entry parallel to the state. **NYC first** — a huge resident/retiree population pays
    3.08-3.88% on IRA distributions and investment income; add NYC resident brackets, then **Yonkers** as a
    surcharge on NY tax.
  - **B. Tiered county "kicker" rate.** Where every/most counties tax the full base at similar magnitude, offer
    2-3 presets instead of dozens of counties. **MD**: low 2.25% / median ~3.0% / high 3.2%, defaulting to a
    population-weighted median (Montgomery, Prince George's, Baltimore County/City). **IN**: median ~1.5-2%.
    One optional "local rate %" input with presets serves both.
  - **C. School-district / city kicker for earned-base-exempt states.** **OH** school-district income tax
    (traditional-base districts) and **MI** city tax (investment income only) as an opt-in add-on rate — coverage
    is a minority of districts/cities and the base differs (OH full income; MI interest/dividends/cap-gains only).
  - **D. Threshold-gated metro surtax.** **OR** Portland-metro (Metro SHS 1% + Multnomah PFA 1.5-3% above
    $125k single / $200k joint) as an optional toggle; only bites higher-income Portland residents.
  - **Note-only (lowest priority):** **PA** Philadelphia SIT (dividends only, one city) and **IA** school-district
    surtax (small % of a shrinking base) — leave at the P19g NOTE level.
  - **Priority order (by retirees affected):** 1) NYC own-jurisdiction, 2) MD tiered kicker, 3) IN tiered kicker,
    4) OH SDIT kicker, 5) MI city kicker, 6) OR Portland toggle, 7) PA/IA note-only.
  - **Engine hook:** one per-year `localRate` (+ optional `localBase` = full vs investment-only) threaded into
    `calculateTaxes()` beside the existing state math; **UI:** a single "Local income tax" row, nerdknob-gated,
    default off. Sweep/URL pass-through same pattern as `taxRateCreep` (P4).
- **Status:** mostly complete. Round 1 (circular-dependency fix + 5 low-risk items): 324447f, PR #105. Round 2 (bracket-walk dedup, alias unification, IRMAA fixes, load order, plus Medicare growth now uses user CPI inputs instead of hardcoded 5.6%): d52ffac, 2026-07-07, node 51/51 + browser 240/240. Only state coverage (13 states) remains — verified 2026-07-10 (taxengine.js header still "38 of 51 jurisdictions included").
- **Independent:** no phase dependencies for the remaining items

---

## P23: MC Arithmetic-Mean Returns + AR(1) Variable Inflation (GBM mode)
**COMPLETE.** v11.160F, 2026-08-23. Full body in `.planning/task_completed.md`.

## P69: Replay - walk one Monte Carlo or Stress sequence through the main model
**COMPLETE.** v11.1657, 2026-08-26. Full body in `.planning/task_completed.md`.

## P82: replay and chart follow-ups  *(user-reported 2026-08-27, COMPLETE v11.1670)*
**COMPLETE.** v11.1670, 2026-08-27. Full body in `.planning/task_completed.md`.

## P78: Edit the plan against a pinned replay path  *(planned 2026-08-26, build later)*
**COMPLETE.** v11.1670, PR #194, 2026-08-26. Full body in `.planning/task_completed.md`.

## P79: Draw the 10 captured paths on the survival chart  *(planned 2026-08-26, build later)*
**COMPLETE.** v11.1670, 2026-08-26. Full body in `.planning/task_completed.md`.

## P80: Nerdknob - the historical years behind each bootstrap block  *(COMPLETE v11.1671)*
**COMPLETE.** v11.1671. Full body in `.planning/task_completed.md`.

## P81: the inflation floor guards the DRAW, not the derived index  *(user-raised 2026-08-26, O0)*
**COMPLETE.** v11.1662 + v11.1667, PR #195, 2026-08-26. Full body in `.planning/task_completed.md`.

## P70: Do high-inflation paths overstate tax?
**COMPLETE.** 2026-08-26. Full body in `.planning/task_completed.md`.

## P71: Dedup the Monte Carlo engine - one runPass instead of two hand-kept mirrors
**COMPLETE.** v11.161C + v11.161F, 2026-08-23. Full body in `.planning/task_completed.md`.

## P72: first-year stub - the model always runs a full year 1  *(NEW 2026-08-24, user-raised, full build spec approved, O2)*

**Why:** the first simulated year always accrues **twelve months** of everything, no matter what day
of the year it is when you open the page. `applyGrowth(balances, growthRates, months)`
(optimizer_core.js:626) is proportional and already takes a month count, but
`preMonths = early ? 1 : 11; postMonths = 12 - preMonths` (optimizer_core.js:1168) **always sums to
12**, in year 0 as in every other year - the 1/11 split only positions the withdrawal before or
after growth inside the year, it is not a calendar offset. There is no month input anywhere:
`currentYear = inputs.startInYear || new Date().getFullYear()` (optimizer_core.js:2904), and
`startInYear` is derived from `startAge` and clamped to `>= this calendar year`
(optimizer_ui.js:558).

So a plan opened in late August with $1M in Cash at 4% books a full year of interest instead of four
months - about $27k too much - and the same overstatement applies to portfolio growth, spending,
pension, dividends and Medicare premiums. It is not a one-year rounding error: it compounds forward
over the whole run and biases every conversion verdict that depends on terminal wealth.

The only calendar-partial thing modeled today is Social Security claim-year proration by birth
month, `ssFirstYearFraction(birthMonth)` (optimizer_core.js:693). That helper is the precedent this
phase generalizes.

### The load-bearing decision: auto-detection lives in the UI, never in the engine

`optimizer_core.js` must stay deterministic. `optimizer_core.tests.js` and `sweep_golden.js` call
`simulate()` directly with fixed inputs (`startInYear: 2026` in every golden fixture). If the engine
read `new Date()` the goldens would change value on the first of every month and the suites would
fail by calendar.

- **Engine contract:** new input `startMonth`, integer 1-12, **defaulting to 1**. `startMonth: 1` is
  a full 12-month first year, bit-identical to today. No golden regenerated, no fixture edited.
- **UI contract:** `gatherInputs()` resolves the month and passes an explicit number.
  - `startInYear === current calendar year` -> auto-detect, `startMonth = new Date().getMonth() + 1`.
    This is the already-retired case, and it is the case the user asked for: looking up January-1
    balances by hand is impractical, because the change since January mixes growth, taxable events,
    withdrawals and deposits.
  - `startInYear > current calendar year` -> `startMonth = 1` (January), overridable by the input.
    This is the future-retirement case.
- **Reproducibility:** the resolved `startMonth` is written to the URL (`sm`) on save or share, so a
  link opened three months later still reproduces its recorded numbers. Only a fresh load with no
  `sm` auto-detects.

Stub fraction: `stubMonths = 13 - startMonth`, `f = stubMonths / 12`. `startMonth = 1` gives `f = 1`
and every formula below collapses to today's arithmetic.

### What prorates and what does not

| Quantity | Year-1 treatment | Where |
|---|---|---|
| Portfolio growth, all accounts | **x f** | `preMonths`/`postMonths` scaled to sum to `stubMonths`, not 12 (optimizer_core.js:1168) |
| Cash interest | **x f** | `yr.taxableInterest = balance.Cash * inputs.cashYield` (optimizer_core.js:1429) - a separate full-year line, NOT covered by `applyGrowth` |
| Brokerage dividends | **x f** | `yr.taxableDividends` (optimizer_core.js:1430) - same, separate line |
| Spending goal | **x f** | `yr.targetSpend` (optimizer_core.js:1522) |
| Pension | **x f** | `yr.pension` (optimizer_core.js:1329) |
| Social Security | **combined fraction** | see below |
| Medicare base premium + IRMAA | **x f** | monthly charges: `yr.medicareBase` (optimizer_core.js:1266), `yr.IRMAA` (optimizer_core.js:1258) |
| **RMD** | **NOT prorated** | the whole year's RMD is due however late in the year the plan starts (optimizer_core.js:1436) |
| **Standard deduction, brackets, ACA FPL** | **NOT prorated** | annual by statute. A stub year genuinely faces full brackets against partial income - correct, not a bug |
| **Roth conversion room** | **NOT prorated**, but see the wage caveat | falls out of the two rows above |
| **Property tax / SALT** | **decision, recommend NOT prorated** | `propTaxFor` (optimizer_core.js:101). It is an annual bill and it feeds the SALT deduction, so halving it quietly shrinks itemization. Whichever way this lands, write the reason down |

**Social Security.** The claim-year fraction and the stub fraction overlap; the months actually paid
are the intersection of "on or after the claim month" and "on or after the start month". Generalize
the existing helper rather than adding a second one:
`monthsPaid = max(0, 12 - max(birthMonth, startMonth - 1))`, over 12. At `startMonth = 1` this is
identical to today's expression, which is what keeps the existing SS tests green.

**Inflation advance.** `endYear()` (optimizer_core.js:2861) compounds `spendGoal`, `cpiRate`,
`inflation` and `medicareRate` by a full year. After a stub year it must advance by `(1 + rate)^f`
only, or year 2's dollars sit a full year ahead of a four-month year 1. `f = 1` leaves the line
unchanged.

**Horizon.** Row count is unchanged and ages stay integers. A stub means the run covers e.g. 11.67
elapsed years instead of 12. Do not try to add a row.

### The wage caveat, which is a first-class item and not a footnote

A stub year exists precisely because the user is mid-year, and that year almost always carries
January-August W-2 or self-employment income plus tax already withheld. The model knows about
neither. Left alone, the stub year reports a near-empty tax return and therefore invents **a large
amount of Roth conversion room that does not exist** - the one number in this app people act on.
Proration without this makes the tool confidently wrong in a new way, so two inputs ship alongside
the month, both defaulting to 0:

- **Income already received this year** (ordinary, added to year-1 taxable income before brackets).
- **Federal and state tax already withheld this year** (credited against year-1 tax).

### Blast radius

- **Goldens and node suites: zero change, by construction.** Any drift in `sweep_golden` during
  implementation is a bug in the default path, not an expected update.
- **Monte Carlo** needs no special case - `returnSequence[0]` flows through the same proportional
  `applyGrowth` - but confirm `buildPathInputs` in `montecarlo/mc_engine.js` passes `startMonth`
  through to every path.
- **RetirementTaxPlanner handoff** receives a stub year-1 row; check the year-click handoff does not
  annualize it.
- **Changelog** must warn that a saved plan will not reproduce its old numbers once a start month is
  auto-detected, stated as consequence rather than history.

### Sub-items

- [ ] **P72a** - engine input `startMonth` (default 1) and the derived stub fraction, threaded into `sim`
- [ ] **P72b** - scale `preMonths`/`postMonths` to `stubMonths`; scale the standalone interest and dividend lines
- [ ] **P72c** - scale spending and pension; leave RMD, brackets and the standard deduction alone
- [ ] **P72d** - generalize `ssFirstYearFraction` to compose claim month with start month
- [ ] **P72e** - prorate Medicare base premium and IRMAA; settle the property-tax call and record the reason
- [ ] **P72f** - `endYear` advances inflation by the stub fraction
- [ ] **P72g** - income-already-received and tax-already-withheld inputs, and their effect on year-1 tax and conversion room
- [ ] **P72h** - UI: start-month input, auto-detect on fresh load when the plan starts this calendar year, `sm` URL param, save/share pins the resolved month
- [ ] **P72i** - Annual Details marks the first row as a partial year and names the months; tooltip says what is and is not prorated
- [ ] **P72j** - tests (`startMonth = 1` reproduces a known run exactly; `startMonth = 9` scales growth/spend/pension/dividends by 4/12; RMD and the standard deduction unchanged at `startMonth = 9`; SS claim-year and stub-year fractions compose; `endYear` advances by `f`), then `TestTiers.EXPECTED` across all three suites, the `.githooks/README.md` table, the changelog entry and the four version-bump sites
- [ ] **P72k** *(added 2026-08-28 from `P84`, user-raised)* - **the year-0 RMD BASIS, which is a
      different question from whether the RMD is prorated.** The table row above is right and stands:
      the RMD is a full-year obligation and owes nothing to the stub fraction. But `P84l` makes the
      RMD key off the prior December 31 balance, and in year 0 that balance is seeded from the typed
      IRA input - which is a December 31 figure only when `startMonth = 1`. A plan opened in September
      types a September balance and overstates year-0's RMD by roughly eight months of growth,
      reintroducing in year 0 the exact error `P84` exists to remove. `P84o` pins and declares the
      limitation; the fix is here, because only this phase has `startMonth`.
      **Recommended: a year-0-only "this year's RMD, as your custodian stated it" dollar input.**
      Better than asking for the December 31 balance - the custodian already computed it and puts it
      on the January statement, it is exact with no divisor or growth assumption, and it absorbs
      inherited-IRA schedules and aggregation shapes this tool cannot model. Blank falls back to
      `priorDec31 ~= typedBalance / (1 + growth x elapsedMonths/12)`, which is the identity at
      `startMonth = 1`, so nothing changes for a January plan.
      **Out of scope, named so it is a decision:** the first RMD year may be deferred to April 1 of
      the following year, taking two distributions in year two. Real lever, real tax consequence, not
      modeled anywhere. Its own phase if it is ever wanted.
- **Status:** pending
- **Independent:** no phase dependencies

---

## P73: sorting the Optimizer by Strategy sorts the LABEL, not the strategy  *(NEW 2026-08-24, user-raised, O2)*
**COMPLETE.** v11.1640, 2026-08-24. Full body in `.planning/task_completed.md`.

## P75: Year-by-year withdrawal mix - income-target optimization  *(2026-08-25, user-raised; **MERGED INTO `P103` 2026-09-01**)*

**MERGED.** `P75a`-`P75c` are now `P103c`; `P75d` follows `P103e`; `P75e` stays a stretch item under
`P103c`. Kept below as the design record. **One correction:** `P75d` says "withdrawals do not"
accept per-year arrays. They do - `inputs.oracleWithdrawalPlan[y]`, `optimizer_core.js:1860`,
shipped with `P51b` and on `main`. This phase never referenced `P51`; the two were unconnected
attacks on the same problem, which is the reason `P103` exists.

**Why:** every strategy family picks ONE rule and holds it for the whole horizon; the true optimum
is a per-year schedule. The engine's own evidence says analytic shortcuts fail here (BETR wrong in
both regimes, findings.md, "Surplus routing (Cash Reserve, P2) is upstream"; Break Even boundary year off by 12 years and $662k from the
searched optimum, findings.md, "1. The optimum is 2031, not 2043"), so this phase treats it as numerical optimal control over
full simulations, gated by a cheap measurement (P75a) before anything expensive is built.

**The reframe.** The control is not "which account each year" (4 accounts x horizon, intractable);
it is TWO numbers per year: ordinary income realized (IRA withdrawal + conversion) and LTCG
realized. Spending is funded by whatever mix hits those targets; Roth and Cash are tax-transparent
residuals. The engine already half-thinks this way: `computeBracketCeiling`
(optimizer_core.js:805) returns MAGI ceilings for its three modes (federal-bracket top, IRMAA tier
via `cpiRate * irmaaFwdFactor`, ACA FPL multiple - `FPL_2025` hardcoded at optimizer_core.js:842).
The per-year schedule generalizes one global ceiling to one ceiling per year.

**Time value of money:** final after-tax wealth from a full simulation embodies TVM endogenously -
each tax dollar's foregone compounded growth is charged by the sim itself. No explicit
discounting; adding one would double-count.

**Edge/vertex structure.** Within a tax regime, tax is piecewise-linear and convex in ordinary
income, so optima sit at vertices; cliffs are concave drops - never optimal to sit just above one.
Candidate menu per year (~12): std-deduction top, 10/12/22/24/32 bracket tops
(`TAXData.FEDERAL.*.brackets`, taxengine.js:36-58), IRMAA tier edges (taxengine.js:85-101, MAGI
basis, 2-year lookback), ACA cliff, RMD floor, spend-need floor, zero-extra; for LTCG the 0%-stack
top (`getLTCGBracketRoom`, optimizer_core.js:775). **No unified edge list exists today** - each
mode inflates its own threshold at its own call site with its own factor (IRMAA uses
`cpiRate * irmaaFwdFactor`, federal plain `cpiRate`). First engine artifact:
`magiEdgesForYear(inputs, year)`.

**State collapse (DP rung only):** a dollar in Roth or Cash never touches future taxes - its
marginal value is a year-indexed constant, so both factor out of DP state. Remaining state is
roughly (year, IRA, Brokerage, basis ratio, IRMAA lookback tier, filing/widow flag). Note: no
one-year step API exists; the yearly loop is inlined in `simulate()` (optimizer_core.js:3053-3073)
over 15 non-exported phase functions - the DP rung would need either an extracted step or
memoized-prefix full sims. Coordinate descent (P75b) needs neither.

**Stochastic layer:** optimize the deterministic path, re-solve annually (receding horizon) - not
a feedback policy. Robustness via P69 path replay when it lands, plus cliff-margin pricing (P75c).

**Certification payoff:** descent/DP optimum minus best family row = the gap P36 exists to
measure. Gap near 0 across the scenario battery -> families are effectively complete. Fat gap in
some regime (likely candidate: big IRA + ACA years + widow transition) -> names the missing
family.

**Prior art:** findings.md, "P75 prior art: i-ORP, e-ORP" - i-ORP (Welch) ran this as LP in production for two decades; the
archived ModelDescriptionK.pdf describes the model (read 2026-08-25: equations NOT included -
e-ORP's solver.py and Ragsdale/Seila/Little 1994 carry explicit formulations). e-ORP
(github.com/dcurrie/e-ORP,
findings.md, "e-ORP - the successor") is the living MILP re-implementation. DiLellio & Ostrov the academic line;
wscott/fplan and mdlacasse/Owl adjacent open-source MILP planners. None carry this engine's
state-tax/ACA/widow fidelity - the expensive part is already built here. **LP, MILP, SCIP, DP and
PWL are defined at findings.md, "Method glossary"**, with the cliff-as-binary encoding and why this phase needs
no solver.

**Falsifiable questions:**
- **Q1.** Do the best swept rows' realized MAGIs already sit on edge-menu points? If mostly
  interior, the vertex argument misses an engine coupling (IRMAA lookback, SS-torpedo interior
  kinks) and the phase stops for redesign before any optimizer is built.
- **Q2.** Does per-year freedom beat the best one-rule family by more than noise? Gap in $ and %,
  per scenario.
- **Q3.** Is the knife-edge plan fragile? Price the safety margin below each binding cliff; does
  the margin-hardened plan still win?

**Tasks:**
- [ ] **P75a** - measure first, log side only: dump realized MAGI + CapGains per year for top-N
      sweep rows (MAGI is on the log row, optimizer_core.js:1009; ordinary income is NOT logged,
      and MAGI is the edge-relevant variable anyway - IRMAA and ACA key on it). Build
      `magiEdgesForYear()` in a `.test_harnesses/` harness; classify each year-row as on-edge /
      interior / just-above-cliff; report residency rates. **GATE for the rest of the phase.**
- [ ] **P75b** - coordinate-descent harness: seed with the best family row's realized MAGI path;
      loop years x edge menu, one full `simulate()` per trial (~12 x horizon x passes, 1-2k sims
      per scenario - same order as one optimizer sweep), score `afterTaxWealthOfLogRow` of the
      last row (optimizer_core.js:3271), multi-seed from the top-5 rows. Non-unimodality
      precedent: `bestConversionStopYear` header (optimizer_core.js:3278-3304) - exhaustive scan
      only, no bisection.
- [ ] **P75c** - fragility pricing: re-run the optimum with $1-5k margins below each binding
      cliff; report the cost-of-margin curve.
- [ ] **P75d** *(contingent on a material P75b gap)* - product surface: the per-year plan needs a
      carrier. Extra conversions already accept per-year arrays (`_extraConvAmountFor`,
      optimizer_core.js:2371); withdrawals do not. Worker via the `montecarlo/worker.js`
      importScripts pattern; P34 shares that groundwork.
- [ ] **P75e** *(stretch)* - LP-relaxation upper bound (convexify the cliffs) -> "best family is
      within X% of the ceiling" certificate; feeds P36 directly.
- **Status:** MERGED INTO `P103` (2026-09-01). Was: pending; P75a is the gate
- **Independent:** no phase dependencies; results feed P36 (the gap) and use P69 (replay) when it
      lands

---

## P24: Conversion END YEAR — a searched stop-year, NOT the diagnostic's boundary year
**COMPLETE.** v11.1330. Full body in `.planning/task_completed.md`.

## P26: README/FAQ cross-references from tooltips (pending, deferred 2026-07-28)

**Why:** several tooltips and banners restate material that already exists under `## Frequently Asked Questions` in `README.md` (anchored headings such as "Is It a Fool's Errand to Make Multi-Decade Projections?", "Is the Break-Even Tax Rate Trustworthy?", "Why does the Optimizer say converting never helps?"). Pointing at those anchors keeps one source of truth and shortens the in-app text.

**Needs:** a pass to decide which existing text has a matching FAQ entry, which needs one written, and where the link should land. The "where does the reader land" question is settled by P25: link at `README.md#<anchor>` and `doclinks.js` maps it to `/#<anchor>` on the live site while leaving the file link intact locally. Note kramdown's generated ids, not GitHub's: check the rendered `/` for the exact id before hardcoding one.

---

## P28: "Every voluntary IRA withdrawal is a Roth conversion" (2026-07-30) — RESEARCH DONE, feature decision open
**COMPLETE.** 2026-07-30. Full body in `.planning/task_completed.md`.

## P28j: withdrawal timing keys off conversion, and nobody chose the $1,000  *(spun off from P28, scoped 2026-08-27)*

**Why, AS RE-MEASURED 2026-08-27 (`P28ja`).** The phase was opened because `convertExcessToRoth` is a
DEFAULT-FACING checkbox that P28 round 3 measured losing over $1M. **That is no longer the finding.**
On today's engine the conversion's own worst case is **-$8,658**, and 15 of 17 losing cells stop
losing once withdrawal timing is held still. What is left is bigger than a stale number: converting
flips the FOLLOWING year's withdrawal to Early, the flip **never once pays** in 39 live cells, and
**late beats early 35 of 39**. The phase is now about the timing rule, not the checkbox.

*Original framing, kept because it is why the phase exists: round 3 measured `convertExcessToRoth`
losing in 13 of 25 cells at -$1,095,454 (the phase's own round-3 grid; `CONVERSION_ROUTING.md` section 9
carries the round-4 75-cell version at 28 of 75 / -$1,411,488). Both are pre-P32 numbers.*

**The rule, verbatim** (`optimizer_core.js:1274-1275`):
```js
const _prevConv = y > 0 ? (log[y - 1].rothConv ?? 0) : 0;
yr._useEarly    = y === 0 ? _stratImpliesConversion : (_prevConv > 1000);
```
Early means `preMonths = 1` - the withdrawal exits in January and the rest compounds for 11 months.
Late means `preMonths = 11`. One dollar of conversion either side of **$1,000** moves a whole year's
withdrawal by ten months, and keeps moving it for every year the flag stays flipped.

**Three separate defects. Do not merge them:**
1. **The trigger.** Should timing key off *whether a conversion happened* at all? A conversion year
   wants the money out early so the Roth compounds. A year that converted $1,001 to top up a bracket
   is not obviously that year.
2. **The constant.** `1000` is a bare literal, the same species as P30's `[40,60]` and
   `resolveOrderedSeq`'s three-entry map. Nobody chose it. P30 made the weight a research input
   before sweeping it; this needs the same.
3. **The control.** `forceWithdrawTiming` (`optimizer_core.js:1280-1281`) exists but has no UI, no URL
   key and is absent from `getInputs()`. A user who can SEE the timing cannot set it.

**Correction to `P28j` as originally written: it is NOT invisible.** The `timing` column ships in
Annual Details as `Early(Conv)` / `Late(Spend)` (`optimizer_core.js:1168`) with a tooltip that
explains both legs (`optimizer_ui.js:2862`). Visible-and-uncontrollable is a different product problem
from invisible, and the fix for it is different too.

**WARNING - CONFIRMED 2026-08-27, the 2026-07-30 numbers do not carry.** They were re-run and they
moved: worst-with-timing-pinned went from -$297,195 to -$8,658. Quote **section 16**, never section 9.
That is now the third time in this repo a research table stopped reproducing after an engine change
(P28 round 2, P30's ladder, and this).

**Falsifiable questions:**
- **Q1. ANSWERED by `P28ja`:** essentially all of it is timing. 15 of 17 losing cells stop losing when
  timing is pinned; the timing leg is never positive in 39 live cells. Remaining work is confirmation
  in the harness proper (`P28jc`), not discovery.
- **Q2. ANSWERED by `P28ja`:** no. Late beats early **35 of 39** live cells (90-cell: 44 of 54), zero
  ties. The shipped rule is on the wrong side about nine times in ten.
- **Q3.** Is $1,000 load-bearing? Sweep the threshold. A flat curve ends part 2 and is a real result -
  `P30b` found the opposite for its constant, so neither answer is the expected one.
- **Q4.** How many years does one flip touch? Count the run length of `_useEarly` after a single
  conversion year. A one-year effect and a twenty-year effect are different products.
- **Q5. SCORED BROKEN by `P28ja`.** Predicted a zero-return arm collapses the timing leg to ~$0. It
  shrinks ~15x (median -$250,887 -> -$16,480) but stays negative in **all 49** live cells and never
  reaches $0. A non-compounding residual exists. New sub-question, not yet asked of the engine: is it
  the dividend accrual on the PRE-withdrawal balance (`optimizer_core.js:1152`, comment calls itself
  an approximate worst case)? Unproven - do not assert it without a run.

**Already ruled out - do not re-derive:**
- Whether `rothConv` is a display field. It is engine state (`optimizer_core.js:1075-1080`, `2581`); a
  reframed value written there flipped IRA Draw 6% from late to early and moved 780 money fields.
- Whether `convertExcessToRoth` can lose. P28i answered yes. The open question is the SPLIT, not the sign.
- The gap-fill ordering. P30 is complete and both `[40,60]`-family constants were deliberately left alone.

**Tasks:**
- [x] **P28ja** - **DONE 2026-08-27, and it reframed the phase.** `CONVERSION_ROUTING.md` section 16, new
      section, section 9 left intact with a SUPERSEDED pointer. 75 cells / 450 sims on the v11.1671
      engine. **The >$1M framing this phase opened with is gone: the conversion's own worst case is
      -$8,658.** 15 of 17 losing cells stop losing the moment `forceWithdrawTiming: 'late'` is held
      on both sides, and the 2 survivors are Ordered CBIR at -$8,658 and -$221. Section 9's 28-of-75
      / -$1,411,488 / 7-surviving is now 17 / -$616,067 / **2**.
      **Q1 is therefore answered by the re-baseline itself:** the split is roughly all timing. The
      timing leg, `Δfree - Δpinned`, is **never positive in any of 39 live cells** - median
      -$341,771, min -$919,444 - and in 29 of 54 cells it is larger than the conversion leg it rides
      on. **Q2 fell out with it: late beats early 35 of 39** (90-cell: 44 of 54), so the shipped
      Early-on-conversion rule is on the wrong side about nine times in ten.
      **Q5 scored BROKEN**, informatively: the zero-growth arm shrinks the timing leg ~15x
      (median -$250,887 -> -$16,480) but does NOT collapse it - still negative in all 49 live cells,
      never $0. Something beyond compounding charges for a month-1 withdrawal; the dividend accrual
      on the PRE-withdrawal balance (`optimizer_core.js:1152`) is the suspect and is unproven.
- [x] **P28jb - ALREADY IN THE ENGINE, box was never ticked.** `timingConvThreshold` research input
      unset is bit-identical; shape-validated (finite, `>= 0`) the way `gapFillWeights` is
      Found 2026-09-06 while writing `P28jf`'s harness: `optimizer_core.js:1455-1457` reads `_tct`,
      shape-validates it (finite, `>= 0`, so a malformed value means today's behavior rather than
      something else silently), and carries a measured note dated 2026-09-04. Only the checkbox was
      outstanding. **The sweep of it, `P28je`, is a different item and is now probably moot** - see
      `P28jf`.
- [x] **P28jg - A CONVERTED DOLLAR EARNED NO GROWTH IN ITS CONVERSION YEAR. SHIPPED v11.1734.**
      *(user, 2026-09-04: "I fail to see where early conversions vs late can harm any plan... It
      might be worse HERE because of the mechanics of how its being done, not because the
      mathematics says so." They were right, and this is what it was.)*
      `balance.Roth1 += yr.surplus.Roth1` ran at the END of `growAndSettle`, AFTER its `applyGrowth`.
      Surplus routed to Cash/Brokerage is credited well before that and DID earn `postMonths` of
      growth, so **the same surplus grew or did not purely by destination** - an inconsistency, not
      an approximation, and one that biased every conversion-versus-banking comparison against the
      Roth. Fixed by crediting the conversion immediately above the growth call, so it compounds for
      `postMonths` exactly as every other destination does. NOT a full year: the money already grew
      inside the IRA for `preMonths`, and preMonths + postMonths = 12.
      **Consequence, and it is the phase's answer:** IRA and Roth carry the same rate, so within a
      year the conversion month is now **growth-neutral** - which is the correct answer and was not
      obtainable before. Verified to the cent on a conversion-only fixture: early and late both total
      $1,696,440 of IRA+Roth where they used to differ.
      **`P28ja`'s headline partly REVERSES on the canonical household.** late-minus-early was
      +$506,752 NW / +$125,065 Roth; it is now +$345,427 NW / **-$36,260 Roth**. Early conversion now
      produces MORE Roth, as the user's arithmetic said it must, while late still produces more net
      worth because the SPENDING leg genuinely wants to stay invested. Late no longer dominates; it
      is a real trade between the two legs, which is exactly what splitting them was meant to expose.
      **`P28ja`'s numbers are now stale and so are `P106`'s** - every conversion result in
      `research/CONVERSION_*.md` was measured on an engine that undervalued conversions, so those
      findings are CONSERVATIVE, not overstated. Re-running them is follow-on work.
      Test fallout, 7 failures, **every one in the pro-conversion direction**, which is the coherence
      check: break-even heirs rate 0.65 -> 0.55 (twice), GK sweep argmax 100k -> 150k (a genuine
      interior peak - 175k falls back), the boundary fixture's lump 600k -> 800k, and **the T6
      divergence CLOSED** - `finalNW` and `baselineScore` now agree at $75,000 where finalNW used to
      report $0. That test is now an agreement guard with its history kept; a reopened gap is a
      finding, not a re-derive. One fixture-shaped test was replaced by a logic test: the
      "blip then never recovers" shape could not be reproduced by 225 knob combinations because it
      was partly an artifact, so `sustainedBreakEvenYear` was lifted out of `simulate()` and is now
      driven as a series. Suites 418/61/22, badge 832.
- [x] **P28jh - withdrawal month exposed as a gated control. SHIPPED v11.1735.** *(user 2026-09-04,
      option (a) of two: ship the cheap two modes first and let the measurement decide whether the
      third is worth a restructure.)* `forceWithdrawTiming` had no UI, no URL key and was absent from
      `getInputs()` - defect 3 of the three this phase opened with. Now a nerdknob-gated select
      (Automatic / Always January / Always November), share key `fwt`, hidden-not-disabled so a link
      carrying `fwt=late` still runs late for a reader without the knob. Round-trip verified in the
      browser, which is where `P95` found the equivalent defect for the ceiling dropdown.
      **No changelog entry, deliberately:** gated diagnostics are not something a user can see or
      feel, which is the repo's own scope test.
- [x] **P28ji - MEASURED 2026-09-04. RECOMMEND NOT BUILDING. The mode is an ALLOCATION lever
      wearing a timing costume.** It needs the year restructured into two withdrawal
      events with growth staged between them, because the conversion is the RESIDUAL of one draw
      after spending rather than a separate event.
      **Deterministically it should be a no-op.** Post-`P28jg` the conversion month is growth-neutral
      (`computeYearGrowthRates` gives IRA and Roth the same rate, and preMonths + postMonths = 12);
      verified to the cent, 1,696,440 either way on a conversion-only fixture.
      **But `montecarlo/mc_engine.js` builds `returnSequencePerAccount`, which overrides EVERY
      account with its own per-year sequence.** Under Monte Carlo the IRA and the Roth can draw
      different returns in the same year, so moving a conversion between them stops being neutral.
      **MEASURED**, `.test_harnesses/convtiming_mc_harness.js`, 200 paths on the reference household.
      | mode | estimated mode3 - mode2 |
      |---|---|
      | deterministic | **exactly $0**, by construction |
      | GBM | **exactly $0** - no per-account bank, both accounts read one rate |
      | bootstrap | median **+$5,364** (0.057% of terminal NW), p10 **-$157,608**, p90 **+$399,582**, helps in **53.5%** of paths |
      **A coin flip with a near-zero median and a six-figure spread either way.** It adds variance,
      not value, and a restructure of the year pipeline cannot be justified by 0.057% at the median.
      **TWO COMPARISONS, both run, both legitimate** - added after the user pointed out that the
      first version measured one and interpreted it as if it were the other:
      | arm | what it isolates | result |
      |---|---|---|
      | **EQUALIZED** (Roth forced to the IRA's 65/8) | conversion TIMING alone | rate gap 0.00% at every percentile, helps **0.0%** of paths, **exactly $0** |
      | **ACTUAL** (the household's real 65 vs 90) | what the mode would really do here | median **+$5,364**, helps **53.5%** |
      The equalized arm is the fair comparison and confirms the analytic claim by measurement. The
      actual arm is the real one, and the allocation gap in it is **not a confound to equalize away -
      it is a fact about the household.** Calling it "a costume" was wrong.
      **The mechanism.** `buildPathInputs` blends each account from the SAME equity/intl/bond draws,
      weighted by that account's own composition, so accounts diverge ONLY as allocations do. Roth
      minus IRA in converting years: median +1.95%, p10 -7.49%, p90 +7.62% - the 25-point equity gap
      being sampled. So the mode's entire effect is that converted dollars ride the Roth's mix for
      ten extra months. **That is a real effect, just a small and two-sided one.** It is NOT
      obtainable by changing the allocation instead: that would be a permanent tilt, where this is a
      temporary one on the converted amount only. The two are not substitutes, and saying so was
      sloppy.
      **First-order estimate, stated as such:** it prices the growth difference and compounds it
      forward, and does NOT model the feedback of a larger Roth on later withdrawals. That is the
      right shape for build/no-build - a negligible first-order effect cannot be rescued by feedback
      on it - and the wrong shape for a headline number.
      **If it is ever built anyway**, the honest label is not "early conversion" but "convert into
      the Roth's asset mix sooner", and it should carry the p10.
- [ ] **P28jc** - harness arms: pinned-early / pinned-late / auto, crossed with `convertExcessToRoth`
      on/off, on the re-baselined 5-mix x 3-rate ladder
- [ ] **P28jd** - answer Q1 as a PAIRED split. Timing moves delivered spend, so wealth alone is
      meaningless here - same rule P29 carries. `P28ja` scored 59 of 90 cells clean (delivered spend
      equal in both arms at both timings), so a third of the grid needs the paired report before its
      dollar figures mean anything
- [x] **P28jk - BUILT AND MEASURED 2026-09-06, v11.1766. The unbundled early conversion is real,
      and it is DOMINANT.** *(user: "But this was just fixed with separate controls for Withdrawal and
      Tax Paid. If not, let's fix that." It was not - `P108b` separated the TAX leg; the conversion
      was still welded to the spending withdrawal.)*
      A plan year has three legs and only two were separable. `conversionTiming` (share key `cvt`,
      select beside the other two, same nerdknob gate) makes the third independent.
      **Implemented as a growth TRANSFER, applied after `applyGrowth`** - the `P108e` lesson taken
      first time rather than after the fact, since the shift IS growth and adding it before the
      growth call would grow it twice. `shift = X * rate * (preMonths - m_c) / 12`, credited to the
      Roth at the Roth's rate and debited from the IRA at the IRA's, per matched pair. Equal rates
      deterministically, so the household total cannot move - but the split does, and the December 31
      IRA balance is next year's RMD basis, which is the whole mechanism. Per-account rates mean it is
      also correct under Monte Carlo, where `P28ji` found the rates diverge.
      **THE FIRST MEASUREMENT WAS VOID AND IS RETRACTED. THE RMD IS FIRST MONEY OUT** (user,
      2026-09-06): in a year an RMD is due the first dollars distributed satisfy it, and an RMD may
      not be converted or rolled over, so **a conversion cannot precede the RMD.** The engine takes
      the RMD at `preMonths`, so the conversion month is now FLOORED there in any year an RMD is
      actually distributed. Shipped without that floor for about an hour, which made
      "January conversion, November RMD" reachable - a prohibited transaction, not a plan.
      **It measured as dominant (+$7,436 net worth, -$8,845 tax), and with the law enforced the same
      comparison returns $0.00 on both, with zero years carrying a shift.** The whole reported gain
      was the missing constraint. That is how an absent legal rule presents: as free money.
      **What survives.** Deferring a conversion until AFTER the RMD is legal and still moves the plan.
      Moving one EARLIER is legal only before RMD age - the classic gap years between retiring and
      75 - and the page-defaults household converts nothing in its three pre-RMD years, so the
      feature is worth exactly zero there. Whether it is worth anything on a household that converts
      hard in the gap years is unmeasured and is `P28jn`.
      **The user's menu was right for a reason I had argued against.** Their mode 2 groups the RMD
      WITH the January conversion because the law requires the RMD first; I objected to the pairing
      on growth grounds while missing the rule that forces it.
      **The honest limit, in the code comment too:** only the conversion's GROWTH is relocated; the
      AMOUNT is still what the strategy decided at the withdrawal point. Exact for `bracket`, which
      sizes from income; an approximation for the balance-sized families. Residual against a true
      three-segment year is `(10g^2/144)*(X - a*B)`, about 2 bp of balance at 6%.
      One test (421 total) pinning both halves: the total cannot move, the split must, unset is
      bit-identical, and asking for the month the withdrawal already uses is a no-op. Suites
      421/61/22. No changelog entry - gated, default off, goldens untouched.

- [ ] **P28jo - the timing MENU, as the user specified it** *(user, 2026-09-06)*. **Modes 1-3 SHIPPED in
      `a5d8aa9` (v11.17ae, 2026-09-09)** as the nerdknob "Money moves" control: Split (default), Early,
      Late. Only mode 4, Automatic, remains, and it has to name its objective first (`P111`). One control,
      "Timing of Voluntary Withdrawals & Conversions", replacing two of the three selects with four
      named modes. *RMDs* is italicised with a "when required" footnote - it tells the reader what
      moves, and a household before RMD age simply has none.
      | # | mode | conversion | *RMD* | spending withdrawal |
      |---|---|---|---|---|
      | 1 | early | January | January | January |
      | 2 | **split** | January | January | November |
      | 3 | late | November | November | November |
      | 4 | Automatic | resolved by running 1-3, see below |
      **Mode 2 needs the RMD leg** - RMDs currently ride the spending-withdrawal month, so "January
      *RMD*, November spending" is not expressible. It is also the ONLY way to get a January
      conversion in an RMD year, because `P28jk`'s floor requires the *RMD* first.
      **AUTOMATIC IS NOT FORESIGHT, and my objection to it was wrong** *(user: "Hybrid/Automatic
      doesn't require foresight... calculate each of the options under the given assumptions and
      pick the one that results in higher net wealth")*. Running each fixed mode under the user's own
      stated assumptions and picking the best is a search over POLICIES, each followable - the same
      thing the Optimizer already does across strategies. The narrower caveat that does survive:
      **under Monte Carlo a per-year selection that reads the path IS foresight**, so Automatic must
      resolve once from the assumptions rather than re-picking per path.
      **AND THE MODES RANK OPPOSITELY BY OBJECTIVE - measured, user predicted it exactly.** On the
      page defaults, mode 3 (all late) vs mode 1 (all early): net wealth **+$137,134 for LATE**,
      lifetime *RMDs* **-$85,692 for EARLY**, tax -$44,022 for early. The user's own statement:
      *"it's almost certainly better (for net wealth) to take that RMD and do the conversion late...
      it is also almost certain that early RMD + conversion will reduce the IRA more effectively."*
      Both halves hold. **So Automatic cannot be defined on net wealth alone** - it has to name its
      objective, and a user optimising the IRA Target wants the opposite mode from one optimising
      wealth. That is `P111`'s card content, not a winner to pick.

- [ ] **P28jn - is an early conversion worth anything in the GAP YEARS?** `P28jk`'s floor confines
      a forward conversion move to years before an RMD is due, and the page-defaults household
      converts nothing in its three pre-RMD years, so the feature measured exactly $0 there. The
      case that could pay is the classic conversion window - retire in the early sixties, convert
      hard until 75 - which is a household this grid does not contain. Measure that before deciding
      whether the control earns its place, and note the answer decays to zero as RMD age approaches
      no matter what, because the legal room does.

      **PICK A MEASURE THAT CAN DISCRIMINATE.** On the page defaults both arms end with a $0 IRA and
      both peak in year 0 at the starting balance, so ending IRA and peak IRA say nothing; only
      lifetime *RMDs* moved. A household whose IRA SURVIVES to the end is required, or the
      "reduces the IRA more effectively" half is measured against a floor.
- [ ] **P28je - NO LONGER "moot".** The 2026-09-06 re-score reopened it: the trigger is a poor trade,
      not a pure cost, so where it fires may be worth tuning after `P28jk` says what the two legs are worth apart.
- [ ] **P28jf - MEASURED 2026-09-06, and the first verdict was WRONG. The measurement does NOT
      support removing the trigger.** `research/WITHDRAWAL_TIMING_TRIGGER.md`, harness
      `.test_harnesses/timingtrigger_harness.js`. Three arms - AUTO (shipped), pinned EARLY, pinned
      LATE - across 6 strategies x 45 households, at the shipped IRA Goal and at 0.
      **What holds.** On net worth AUTO is dominated: it beats LATE in **1 cell of 79**, median
      -$115,103 (-2.963% of NW). `T2` held 79 of 79 for a pinned Late; `T3` plumbing held, 30 inert
      cells identical to the cent. EARLY fails where LATE survives 17 times to 1 the other way.
      **THE ERROR, caught by the user 2026-09-06.** The first pass scored a CONVERSION-motivated rule
      on wealth alone - it captured no Roth balance and no conversion volume, so it never tested the
      trigger's own claim. Same species as the scorer defects `findings.md` catalogues.
      **Re-scored with Roth and conversion gross (`T5`), the picture changes:** AUTO holds MORE Roth
      in **32 of 79** cells, and in **31 of 79 it buys more Roth at less net worth** - a real trade,
      erased entirely by wealth-only scoring. Priced on `P106`'s yardstick the trade is poor - median
      **0.24:1**, best 2.05:1, only **3 of 31** at or above the 1:1 bad-trade line, against the
      **50.08:1** `P106` measured for a real conversion decision - and **47 of 79** are dominated on
      both axes. Poor trade, but not "no upside", which is what the first write-up claimed.
      **THE LIMITATION THAT DECIDES THIS ITEM, and the user's point.** The engine has ONE flag and ONE
      `preMonths` per year, so **"early conversion with a LATE spending withdrawal" is a state it
      cannot enter.** Every cell bundles the two legs. The grid therefore cannot test the trigger's
      intent, and removing a conversion-beneficial rule on evidence that could not measure the
      conversion benefit is not supportable.
      **THE "$0 DETERMINISTICALLY" CLAIM WAS WRONG, corrected by the user 2026-09-06**, and the
      error is a species worth keeping: a one-year BALANCE IDENTITY promoted to a plan-level
      neutrality. With `a = 1 + g/12`, `b = 1 + 11g/12`, conversion `X`, and `applyGrowth` simple
      proportional (`optimizer_core.js:701`), the COMBINED IRA+Roth is identical and `X` cancels -
      `(B·a - X)·b + X·b = B·a·b` either way. **The SPLIT does not**: Early leaves the Roth larger by
      `X·(10g/12)` and the IRA smaller by the same, and **the December 31 IRA balance is next year's
      RMD basis** (`P84l`). So the plan diverges from the following year on, through forced income
      and tax, **deterministically and at perfectly flat growth**. Escalation amplifies that channel
      through bracket and IRMAA nonlinearity rather than creating it.
      **The scaling result, which decides how to design `P28jk`:** per conversion year the unbundled
      benefit is about `τ·X·10g/12` (the shift is free pre-tax, so its worth is the tax never paid,
      plus the RMD knock-on) against a spending cost of `W·10g/12` in full pre-tax dollars. **Sign is
      decided by roughly `τ·X` versus `W`.** This grid sampled mostly `W >> τ·X` and never controlled
      the ratio, which explains its result without the trigger being worthless.
      **DECIDED DIRECTION (user, 2026-09-06): plug the hole, do not discard the feature.** The defect
      was the COUPLING - one flag serving two legs, which foreclosed the question instead of
      answering it.
      **`P28jk` LANDED THE SAME DAY, AND ITS FIRST ANSWER WAS VOID.** "Convert in January, spend in
      November" measured as dominant only because the build was missing the rule that **an RMD is
      first money out** - a conversion cannot precede it. With the floor added the same comparison
      returns $0.00. So this grid still cannot be read as evidence against early conversion, but
      neither is there yet evidence FOR it: the legal room is confined to pre-RMD years, and the
      defaults household converts nothing in its three. `P28jn` measures a gap-years household.
      **What is still true and still unaddressed:** the AUTOMATIC rule keys the SPENDING month off
      last year's conversion, which is a different thing from converting early, and it wins only 7
      of 81 households in `P111a`'s grid. The open question is no longer "remove or keep" but
      **"what should Automatic do now that the legs are separable"** - plausibly late spending plus
      early conversion, which is the dominant cell, rather than a flag that moves both. Measure that
      before changing any default; `P111a`'s grid must be re-run over the wider cell set first.
## P83: which IRMAA safety margin is best against Monte Carlo inflation?  *(user-raised 2026-08-27, RESEARCH COMPLETE same day)*

**Ask, as raised:** now that Monte Carlo varies inflation in all three modes, re-run the IRMAA margin
analysis against those paths and find which safety margin produces the best results.

**The premise checked out, and the existing documents were wrong about it.**
`IRMAA_MARGIN_FIXED_CPI.md` section 5, "The limit no sweep can lift", says the analysis is impossible
and quotes `sim.cpiRate *= (1 + inputs.cpi)` as proof. That line no longer exists - P70 replaced it
with `cpi_t = yr.yearInflation + (inputs.cpi - inputs.inflation)`, so the IRMAA threshold follows each
path while `irmaaFwdFactor()` deliberately stays on the scalar `inputs.cpi`. Realized and assumed CPI
diverge. That is the exact "engine change, not a harness one" the old section 7 listed as a
follow-up, and it shipped in P70 without the margin documents being revisited.

**Answer: `halfcpi` - the shipped default - and it is not close.** Identical five-way ordering in all
four path sources: `halfcpi`, `cpiminus1`, `flat2000`, `halfstep`, `none`.

| path source | halfcpi breach drop | surcharge vs none | wealth vs none |
|---|---|---|---|
| Historical (block bootstrap) | **-17.5%** | -0.51% | +0.39% |
| Synthetic-GBM | **-20.1%** | -0.61% | +0.36% |
| Synthetic-AAM | **-20.3%** | -0.66% | +0.38% |
| Stress (P70e continuity) | **-21.4%** | -0.12% | +0.47% |

**The default does not change. What changes is why it is defensible.** P70e confirmed it on the
conversion-sizing side effect and explicitly not on breach protection. It now wins on the thing it is
named for: the `fixedTaxIndexing` control - where the forward projection is exact by construction and
no benefit can be forecast absorption - shows roughly HALF the effect, 2.4-2.5x smaller in every one
of the four sources.

**Why halfcpi wins is a size argument, not a shape one.** The error to absorb is the threshold times
the CPI miss, about $9,200 at the p10 and ~$5,700 typically. Setbacks: halfcpi **$5,518**, halfstep
$2,435, cpiminus1 $2,180, flat2000 $2,000. Only halfcpi is sized to the error. `halfstep` is the
exception that kills a pure size ranking - second largest setback, smallest benefit, a third of what
`flat2000` buys for $435 less. **Unexplained, and recorded as unexplained.**

**Full write-up:** `research/IRMAA_MARGIN_MONTE_CARLO.md`. Old document's sections 5 and 7
marked SUPERSEDED in place, the P28/P30 pattern.

- [x] **P83a** - `.test_harnesses/irmaa_margin_paths_harness.js`. Banks from
      `mc_engine.buildBanks()` and paths from `buildPathInputs()` - the REAL builders, so a change to
      how the product draws inflation surfaces here instead of being reproduced wrong in a copy.
      CRN: banks built once per (MC mode, CPI) and every margin scored on the same paths.
      **GOTCHA:** `mc_engine.js` reads the bank builders as bare globals the way `importScripts`
      supplies them, so `Object.assign(globalThis, prng)` is required before the require or bootstrap
      mode throws `bootstrapMultiAssetBank is not defined`.
- [x] **P83b** - the size-of-the-prize section, reported BEFORE any margin number so a null result
      would have been readable. Only an undershoot can breach, so the undershoot distribution is the
      ceiling on what any margin can buy.
      **Two properties worth keeping:** GBM and AAM produce IDENTICAL inflation, correctly - the AR(1)
      correlates with `z1`, and `drawSyntheticBank` turns the same `z1` into different returns without
      touching `z1`. If they ever diverge, the inflation stream has been made mode-dependent and GBM's
      bit-identity guarantee is gone. And the -7.62% worst case shared by all four sources is
      `0.99^2 / 1.03^2 - 1` exactly, the `CPI_INDEX_FLOOR` against a 3% assumption; nothing can go below it.
- [x] **P83c** - predictions scored. P2, P4, P5 HELD; **P1 and P3 BROKEN**.
      **P1 broke backwards and it is the finding.** Bootstrap leads the undershoot RATE (47.2% vs
      46.4%) but the synthetic modes show the LARGER benefit. Depth beats frequency: bootstrap's p10
      undershoot is -3.66% against the AR(1)'s -4.99%, because the 1970-2025 record runs hot against a
      2-3% assumption (mean error +1.85%, usually an OVERshoot) so its undershoots are shallow.
      **P3 broke narrowly, 0.66% against a 0.5% line, but the SIGN is the result:** path-following, every
      margin REDUCES surcharge dollars; fixed-indexation, every margin INCREASES them. The margin flips
      from cost to saving when the threshold becomes uncertain - the reversal
      `irmaa_cpi_risk_harness.js` predicted from hand-built CPI worlds, now seen on generated paths.
- [ ] **P83d** - **OPEN, UNPRIORITIZED. Is the menu truncated below its own optimum?** The curve has
      not turned: `cpiminus1` -> `halfcpi` more than doubles the breach reduction, and halfcpi's
      $5,518 setback is still BELOW the $9,200 p10 error. Same shape as P30's `[40,60]` - the constant
      that wins is the biggest one on offer, which is not the same as the right one. Needs a
      continuous forward-factor knob (`irmaaFwdFactor` switches on a fixed list), so it is an engine
      change, plus a decision on whether breaches or dollars are the thing being optimized. They do
      not disagree today and nothing guarantees that further out.
- [ ] **P83e** - **OPEN, and it is a product call, not research.** `halfstep` buys the least of any
      margin in every source measured, for a setback larger than `flat2000`'s. It is the deletion
      candidate the old document nominated `halfcpi` and `cpiminus1` for. Deleting a mode is only
      worth doing if the knob leaves the nerdknob.
- [x] **P83f** - **DONE 2026-08-27, user question: how does the plan forecast the threshold two years
      out under variable inflation, and what margin is right if that forecast is as good as it can be?**
      **Answer to the first half:** the TYPED `inputs.cpi`, a constant, at all three call sites. No sim
      state reaches `irmaaFwdFactor` - not the current year, not a trailing average, not the realized
      history. A path running 9% inflation for six years still projects forward at 2.8%.
      **Answer to the second half, and it inverts the question:** the constant is already the best
      practical forecast. Five rules compared analytically on the FORWARD window - typed, lastyear,
      lastyear-lag, trailing3, trailing5, oracle. **Every adaptive rule is WORSE on the downside tail
      in all four path sources**; the p10 undershoot roughly doubles under `lastyear` on bootstrap
      (-3.60% -> -7.42%) and on stress (-2.91% -> -9.16%).
      **Mechanism:** the constant is biased in the SAFE direction (mean error +1.86% bootstrap, +3.70%
      stress - realized growth usually EXCEEDS the projection, so the plan aims low and the ceiling
      turns out conservative). Every adaptive rule is conditionally unbiased (+0.12% to +0.32%), and
      removing that bias necessarily fattens the downside tail. **An unbiased forecast is the wrong
      objective when the loss function is one-sided.** AR(1) persistence 0.67 also helps less than it
      looks: the forecast is of a TWO-year compounded value against a 3.1% shock SD, so fresh shocks
      dominate the carried signal, and a block bootstrap resets the regime at every block boundary.
      **Recommended setting under a reasonable forecast: `halfcpi`, and the menu is still short.** The
      p10 undershoot needs a $6,338-$10,890 setback; halfcpi supplies $5,518. Under-sized everywhere.
      **A forecast hook was scoped and NOT built** - research input, default off, bit-identical when
      unset - because the three rules it would have tested all lose to the constant already shipping.
      Cheap analytic pass making an engine change unnecessary.
      **Correction folded in:** section 1's window was described as ending at year y; the forecast is
      FORWARD (y+1, y+2). Verified the pooled distributions agree to within noise rather than assuming
      it, so section 1's numbers stand and only the wording moved.
- **Status:** research COMPLETE 2026-08-27. No engine change, no version bump, no changelog - nothing
  a user can see. **`IRMAA_MARGIN_DEFAULT = 'halfcpi'` re-confirmed, on better evidence than before**,
  and re-confirmed a second way by `P83f`: no better forecast exists to shrink the need for it.
  **Harness:** `.test_harnesses/irmaa_margin_paths_harness.js` (node, ~31s), results in
  `IRMAA_MARGIN_MONTE_CARLO.md`.
- **Related:** supersedes parts of `IRMAA_MARGIN_FIXED_CPI.md` (P66b round 2); extends P70e, whose
  stress-bank figure reproduces here at 21.4% against its recorded 21.1%.

---

## P84: annual advisor / AUM fee, and RMDs off the prior December 31 balance  *(COMPLETE, SHIPPED v11.168c + v11.168d, 2026-08-28)*
**COMPLETE.** v11.168c + v11.168d, 2026-08-28. Full body in `.planning/task_completed.md`.

# Batch added 2026-08-01: P29-P34

Six phases from a user punch-list. **Four of them touch questions this repo has already partly
answered, and two were answered NO.** Each carries an explicit "Already ruled out" block; that block
is as much the deliverable as the task list, and it exists to stop a re-derivation of P24 and P28.
Recommended run order is P33, P34, P30, P32, P31, P29 (P33, P31 and P29 are now in task_parked.md),
not phase-number order.

---

## P30: Withdrawal policy — the constants nobody chose, and whether strategy should imply order at all
**COMPLETE.** v11.163F, 2026-08-24. Full body in `.planning/task_completed.md`.

## P32: Brokerage is barely drawn — why, and is the third-pass exclusion still right?
**COMPLETE.** v11.15e3, PR #185, PR #155. Full body in `.planning/task_completed.md`.

## P34: The cost of finding a profitable conversion — where the time actually goes

**Why — the honest answer up front:** the search itself probably cannot be shortened safely. Every
heuristic tried in this repo has failed, several of them *silently*. But the search is also not where
most of the wall clock goes. The two largest structural costs are not algorithmic: the optimizer sweep
runs **entirely on the main thread** and blocks it for 0.8-2.5s (only Monte Carlo uses a worker), and
the cache is a **single all-or-nothing hash** (`optimizer_ui.js:692-701`, key state
`_lastOptimizerHash` at `:541`) — one character in any sidebar field re-runs all ~177 rows. There is no
per-row memo, no `simulate()` memo, no shared-prefix reuse across cutoffs, no incremental
re-simulation. Those two are worth more than any heuristic and **neither can produce a wrong answer**.

**Tier 1 — zero risk of a wrong answer. These change WHEN work happens, not WHAT is computed:**
1. **Move the sweep to a Web Worker.** `optimizer_core.js` is DOM-free by contract (`:4-9`), so it is
   portable in principle. **CORRECTED 2026-09-01 (`P102`): it is not portable in principle, it is
   ALREADY PORTED.** `montecarlo/worker.js:9` does `importScripts('../optimizer_core.js')`, so the
   engine runs inside a worker on every Monte Carlo run. This item is smaller than priced below.
   **One real blocker, named:** `simulate()` mutates two module globals —
   `simulationCount` (`:2306`) and `STATEname` (`:2307`). `STATEname` is a genuine hidden dependency;
   two workers on two states would race — but the sweep is one worker at a time, exactly like MC, so
   this bites only if two sweeps are ever allowed to run concurrently. Also `new Date().getFullYear()` is read when `startInYear` is
   unset (`:1715`, `:2309`, `:2322`), so a worker must be pinned to the same year or results differ
   across midnight. Payoff: the UI stops freezing. Total CPU unchanged.
2. **Split the cache in two.** The hash is *already* computed in two pieces — `base` is hashed AFTER
   the conversion fields are stripped, with a `;cur=` tail re-adding them. That is one step from a
   two-level cache: the 44-arm no-conversion sweep does not depend on conversion fields at all, so
   typing in Extra Conversion should not re-run it. **Risk to control:** cache-key omission — a field
   not in the key but read by `simulate()` yields a stale row, the silent-wrongness class. Mitigation
   is mechanical and is a required task: assert the key covers every field `getInputs()` produces, with
   a test that fails when a new input is added. This exact mechanism already caused a near-miss
   (findings_archive.md, "Two strategy-matching gaps", verified live $564,869 → $983,705).
3. **Stop calling `bestConversionStopYear` eagerly.** It runs on every `updateStats()` whenever
   conversions occurred (`optimizer_ui.js:2509-2513`) — a per-keystroke-debounce path — at n+2 sims
   (~46ms for a 26-year plan), to fill a tooltip the user may never hover. Make it lazy on
   hover/expand, or reuse the last result when the input hash is unchanged. Zero risk.
   **REVERSED 2026-09-01 by `P102b2`, which shipped.** The result is no longer discarded: goal-first's
   "Stop conversions when they stop paying" adopts that exact object, so the call is load-bearing
   whenever that toggle is on. Keep it eager while the toggle is on; laziness may still be right when
   it is off, but the two cases now differ and this item can no longer be done blind.
4. **Memoize `simulate()` on an input hash.** None exists anywhere. Within one sweep the same inputs
   recur (no-conv baseline arm, OC re-runs, counterfactuals). **Measure the hit rate before building**
   — it may be near zero, and that measurement is the deliverable.

**Tier 2 — bounded risk, must be diffed against the sweep it replaces:**
5. **Coarse-to-fine on `optimizeConversionAmount`** (`optimizer_core.js:3016-3049`). This is the **one
   pre-authorized** optimization already on record in this file (PF11: "$5M+ IRAs cross the run budget
   (~2624 runs) → open a coarse-to-fine ($100k coarse then $25k refine) phase if a user hits it").
   Cost today is `ceil(totalIRA/25000)+1`, measured exactly 17 / 81 / 201 sims at $400k / $2M / $5M.
   **The risk is real and already documented:** findings.md, "Two traps this work fell into" is exactly this failure — a coarse
   8-point evenly-spaced amount grid **silently invented wrong answers**, reporting "never pays up to
   75%" when the true answer was 48%, and 25% against a true 15%, because paying amounts are only ~16%
   of the IRA and an even grid steps straight over them. $100k coarse on a $5M IRA is a 50-point grid,
   not an 8-point one, and the refine window must be wide enough to recover the *neighbors* of the
   coarse winner, not merely bracket it. Acceptance is not "it is faster" — it is a **diff against the
   full sweep on several scenarios** (findings.md, "Two traps this work fell into"), including both known traps.
6. **Early exit on a declining score in `optimizeConversionAmount`.** There is none today. Tempting,
   and dangerous for the same reason P24 §7 recorded on the cutoff axis (findings.md, "7. The search must stay a linear scan": 1-7
   first-difference sign flips, 7 at growth 10%). **Whether the AMOUNT axis is unimodal has never been
   measured.** That measurement is a legitimate task and a hard prerequisite: no early exit ships
   without it, and if the axis is not unimodal the answer is no.

**Tier 3 — ruled out, do not propose:**
- Binary or ternary search on the **cutoff** axis (findings.md, "7. The search must stay a linear scan") — not unimodal, converges on
  the wrong answer **undetectably**. Cost was never the argument for the linear scan; it is 46ms.
- Any stop-year heuristic (P24 §6, findings.md, "6. No heuristic substitutes for the search"): marginal-rate crossing **pins at 33.3% in
  every year and cannot discriminate at all**; IRA share ranges 4-78%; age/RMD offsets run -15 to +14;
  terminal-mix target failed.
- "No IRA left at the end" as a skip filter (findings.md, "Two traps this work fell into") — "looked obviously safe and lost the
  right answer on a $3.3M scenario (reported 25% against a true 5%)."
- Any account-mix ranking heuristic (findings_archive.md, "The account mix decides").
- BETR as a screen (findings.md, "Surplus routing (Cash Reserve, P2) is upstream") — wrong in both regimes in opposite directions; the column and
  tile were already removed.

**The bar any Tier-2 item must clear, stated as a template.** `breakEvenHeirsRate()`
(`optimizer_core.js:3093-3126`) uses binary search **legally**, and only because monotonicity in the
rate axis was *measured* across five scenarios (findings.md, "Rate-axis monotonicity") and is *pinned by a test*
(`optimizer_core.test.js:1856-1868`). Measure the axis property, then pin it with a test that fails if
the property stops holding. Nothing else qualifies.

**Two costs nobody has on a list, worth pricing here.** `bestTimeLimitedConversion`
(`optimizer_core.js:3141-3209`) at ~148 sims per candidate is **already capped at 6 candidates**
(`optimizer_ui.js:1047-1049`) because all 12 pushed one run to 2,216 sims past the 1,500-run budget —
that cap is a silent quality reduction, and Tier-1 wins may buy the budget back to restore it. And the
Break Even dual-sim (`optimizer_core.js:2455-2498`) is +1 sim per converting row (measured 1.96x /
+74ms on a 144-row sweep) whose second counterfactual `cfExcess` (`:2494`) fired on **0 of 144 rows**
- a candidate for removal or a cheap guard.

**Falsifiable questions:**
- **Q1.** Where does the time actually go? Predict the split from the inventory (~177 sweep sims, +12
  candidates x `ceil(IRA/25k)`, +6 x ~148 time-limited, +1 per converting row for BE), then
  instrument, then score the prediction.
- **Q2.** Is the conversion **amount** axis unimodal? (gate for Tier-2 item 6)
- **Q3.** What is the `simulate()` memo hit rate within one sweep? (gate for Tier-1 item 4)
- **Q4.** Does a two-level cache change any displayed number? The answer must be zero.

**Tasks:**
### The target, set 2026-08-31 after a user correction, and it is what this phase was missing

**The user's point:** *"the user running this tool may have a much slower system than what is being
tested on, so efficiency does matter."* Every timing in this repo was taken on an **AMD Ryzen AI 9
HX 370** - a 2025 flagship - and none of them said so. Scaled by single-core speed, because the sweep
is single-threaded, which is exactly what the worker item here is for:

| device | x | full sweep | conversion search / candidate |
|---|---:|---:|---:|
| reference, 2025 flagship | 1 | 6.2 s | 392 ms |
| mid laptop ~2020 | 2 | 12.5 s | 784 ms |
| older laptop ~2016 | 3.5 | **21.8 s** | 1.4 s |
| budget Chromebook / tablet | 6 | **37.4 s** | 2.4 s |
| very old or throttled | 10 | **62.4 s** | 3.9 s |

**The audience is people planning retirement, so a ten-year-old laptop is an ordinary machine, not an
edge case.** At 22 to 62 seconds a user concludes the page has hung.

**Measured decomposition:** base sweep 1,535 ms, with the pool of 12 candidates 6,238 ms. **The
conversion search is 75.4% of the sweep**, at every device tier, because a ratio does not change with
clock speed. Everything else is noise by comparison - `nonSSIncomeForMAGI`, the phase's most recently
questioned inner loop, is 0.021% and stays 13 ms even at 10x.

**SO THE TARGET IS NOT "make it faster".** It is: **the sweep stays usable at 3.5x to 6x slower
single-core speed**, which means the conversion search has to stop being three quarters of it. Pick
a number before building - a sweep under ~10 s at 3.5x implies under ~3 s at reference, a 2x cut -
and profile against it rather than against a stopwatch on a fast machine.

**And state the reference machine on every timing this phase records.** A relative figure is
machine-invariant and stays true everywhere, but it is only a verdict once the ABSOLUTE is shown
acceptable on the slowest machine that matters.

- [ ] **P34a** — **Baseline profile FIRST**, before P29/P31/P32 add sweep arms, so later phases have a comparison
- [ ] **P34b** — Q1 instrumentation with scored predictions
- [ ] **P34c** — Tier-1 #3 (lazy stop-year) — smallest, zero-risk, ship it standalone
- [ ] **P34d** — Tier-1 #2 two-level cache + the key-coverage test that fails when a new input is added
- [ ] **P34e** — Q3 memo hit-rate measurement; build the memo only if the rate justifies it
- [ ] **P34f** — Tier-1 #1 worker: resolve the `STATEname` / `simulationCount` module-global mutation and pin the
      current year, or record why it is deferred
- [ ] **P34g** — Q2 unimodality measurement on the amount axis; pin with a test if it holds
- [ ] **P34h** — Tier-2 #5 coarse-to-fine, **only** with a full-sweep diff on several scenarios including the
      findings.md, "Two traps this work fell into"
- [ ] **P34i** — Re-check the 6-candidate cap on `bestTimeLimitedConversion` after Tier-1 lands
- **Status:** not started. **Research-first** on Q1-Q3 (harness `.test_harnesses/searchcost_harness.js`,
  node), **build-first** on Tier-1 items 1-3, which need no research
- **Depends on:** its measurement half should run **before** P29/P31/P32 add sweep arms; its build half
  last.

---

# Batch added 2026-08-03: P35-P37

A user design proposal for a **"Phased"** withdrawal strategy, its study, and one deferred phase.
Full design in the session plan file `%USERPROFILE%\.claude\plans\composed-marinating-garden.md`;
the engine evidence is in `findings.md` under **"P35 engine survey"** (2026-08-03).

**Read the survey first.** It contains ten verified facts, several of which are traps where the
natural implementation lands on the wrong side and produces a plausible wrong answer rather than an
error. The sharpest one is item 1, restated here because it will otherwise be rediscovered the hard
way: **the engine's `isDeathYear` (`optimizer_core.js:1103`) is the FIRST SINGLE year, not the last
MFJ year.** `alive = age <= die`, so `age === die` is the last year both spouses live and the last
`'MFJ'` year; `age === die + 1` is what `isDeathYear` tests. A feature wanting the married window
needs the earlier year and a differently-named flag.

**Work is staged.** Each PR below is a review point. Nothing that moves numbers lands before the
harness that can measure it.

---

## P35: "Phased" withdrawal strategy — one strategy that switches by life phase

**Why:** P13 (Multi-Strategy Segment Optimizer, row 15, pending since before the current batch)
proposes sweeping strategy-per-segment: 3 segments x ~42 strategies ~= 74k combos filtered to ~10k.
P35 answers the same need from the other direction — **one strategy that switches internally**, so the
search space grows by ~4 rows instead of ~10,000. If P35 ships and ranks well, P13 should be
explicitly retired rather than left pending.

**The user's design, and the refinement that makes it cheap.** Phases: 0 ACA (to 65), 1 IRA_CONTROL,
2 BALANCED, 3 FIRST_DEATH, 4 SURVIVOR, 5 LEGACY. The user then merged 1 and 2: *"for the portion of
the IRA above the target, do IRA control; if any shortfall still exists, use BALANCED."* That removes
the state machine, the two-way switch and the hysteresis question entirely — and it maps onto
machinery that **already exists**:

- `yr.curIRA = Math.max(0, IRA1 + IRA2 - yr.iraGoalNominal)` (`optimizer_core.js:1181`), computed every
  year after RMDs, before `planPrimaryWithdrawals`. This *is* "the portion above the target."
- `yr.iraGoalNominal = inputs.iraBaseGoal * sim.cpiRate` (`:920-921`) — the IRA Goal input already
  exists (`#iraBaseGoal`, `retirement_optimizer.html:189-192`, default $750,000, today's dollars,
  ungated, round-trips as `ibg`). **No new target input is to be invented.**
- `yr.additionalSpendNeeded` (`:1232`) is the BALANCED budget.

**IRA_CONTROL rules A and B collapse to one expression:**
`iraControlTarget = Math.abs(sim.prevIRAGain) * (1 + inputs.phasedControlPct)`.
The `Math.abs()` is load-bearing: a naive `prevIRAGain * (1+pct)` goes negative in a down year and
clamps to zero, the exact opposite of rule B. With the absolute value, a -$200k year and a +$200k year
both target $220k at 10%, so the IRA is drawn hardest precisely when conversion is cheapest. One knob
satisfies both rules and is the smallest thing that can be swept. **`sim.prevIRAGain` is new** —
`sim.gkPriorReturn` is assigned only inside the GK branch (`:2276-2277`) and is unreachable; but
`'-iraG'` (`:856`) already logs the quantity.

### Settled decisions (user, 2026-08-03)

| Decision | Value |
|---|---|
| Bundling | Phased **+ basis step-up together**; LEGACY split out as P37 |
| IRA target | Use the existing `#iraBaseGoal`; how it is *suggested* may change later, deferred |
| Phase 1/2 | **Merged** — per-year split on `yr.curIRA`, no hysteresis |
| ACA ceiling after 65 | ~~**None.** The constraint lifts outright~~ **REVERSED 2026-08-04** — it falls back to Proportional 0%. See the PR 3a-3d replan above |
| FIRST_DEATH ceiling | **None** — convert everything above the IRA Goal. No `phasedDeathBracket` input |
| `deathBasisStepUp` default | ~~`'half'`~~ ~~`'auto'`~~ **THE INPUT DOES NOT EXIST, 2026-08-07.** No enum, no URL key, no `'none'`: step-up follows state law, so it is derived from a per-state `BasisStepUp` field, not chosen. See `P35g` |
| `survivorSpendPct` default | Ships at `100`; real default decided by P36 (80% flagged reasonable) |
| Sweep arm count | Decided by P36's evidence, not up front |
| Enumeration | **Extract** to `optimizer_core.js`, shared with `buildVariations()` |

### PR sequence

| PR | What | Byte-identical? |
|---|---|---|
| 1 | Characterization tests for both enumerations | Yes (tests only) |
| 2 | Extract `buildStrategyFamilies` + `OPTIMIZER_GRIDS`/`MC_GRIDS` to core | Yes — proven by PR 1 |
| 3 | ~~ACA post-65 cap release~~ **SPLIT into 3a/3b/3c/3d 2026-08-04**, see the replan above. 3a DONE | **No** — see the replan |
| 4 | `deathBasisStepUp` (default `'half'`), `survivorSpendPct`, `yr.isLastMFJYear`, `sim.prevIRAGain` | **No** — step-up default |
| 5 | Phased engine | Yes for every existing strategy |
| 6 | Phased UI + identity/matcher sites | Yes — nothing selects Phased yet |
| 7 | **= P36**, the efficiency study | Yes — no shipped code |
| 8 | Phased sweep arms, scoped by P36's evidence | Per-row yes; table gains rows |

**PR 1-2 rationale.** The optimizer's 44-family enumeration is inline in `_runOptimizerNow()`
(`optimizer_ui.js:797-896`) — not exported, not tested, unreachable from node — while
`buildVariations()` is exported but sweeps a **different, smaller space** (36 families, no IRMAA arm,
no ACA arm, IRA Draw capped at 10% vs 20%). Goldens must be captured before the extraction or the
extraction cannot be proven behavior-preserving. Ship `OPTIMIZER_GRIDS`/`MC_GRIDS` as pinned
constants so the divergence is declared rather than accidental.

**PR 3 is a bug fix that stands alone.** The ACA branch has no age test at all. Release the ceiling
outright rather than falling through — every ACA sweep row sets `stratRate: 0` (`optimizer_ui.js:832`),
so a fall-through lands on the 10% bracket, *tighter* than the cap it replaced. **State the
consequence in the changelog:** for the standalone `aca` strategy, unbounded room collapses
`IRAwd = Math.min(yr.curIRA, iRAbracketRoom)` (`:1366`) to `IRAwd = yr.curIRA`, draining the whole
above-goal IRA in the year the younger spouse turns 65. Real consequence, not a bug. **Phased does not
have this problem** — its IRA_CONTROL target stays in the `Math.min`.

**PR 4 is not byte-identical, by decision.** `deathBasisStepUp` is a three-value enum
(`'none'`/`'half'`/`'full'`, unrecognized means `'none'`, the `rothGapFill` convention) defaulting to
`'half'`. Fires in `resolveHousehold` after `yr.status` (`:986`), on the **first Single year** — which
is deliberately *not* Phase 3's year. `'half'` over `'full'` because 41 states are common-law;
community-property handling is explicitly not modelled (`STATEname` is knowable at `:2307` but no
table exists). `survivorSpendPct` multiplies **`yr.targetSpend`, never `sim.spendGoal`** (GK reads
`spendGoal` as its own state at `:1205`, so scaling it would rebase the guardrails permanently), and
**`routeSurplusAndConvert:1755` must see the factor too** or the freed dollars vanish from surplus.
Guard on `birthyear2 > 0` or single filers get the reduction for their whole plan.

**PR 5 dispatch: additive disjunction, not a `yr.effectiveStrategy`.** `inputs.strategy` stays scalar.
Resolve `yr.phase` above `:1198`, then extend the three existing flags with `|| 'phased'`, add one new
`else if` in `planPrimaryWithdrawals` before the bracket branch, and two `|| 'phased'` guards at `:945`
and `:1314`. Five additive sites; every existing strategy is bit-identical **by construction**. A
re-pointed `effectiveStrategy` was rejected: 15 edits is 15 chances to change a shipped strategy
silently, and it would lie at `:2276` (GK spend advance) and `:694` (`minlimit` IRMAA clamp).

**PR 5 gap fill: one new arm, do not flip `isBracketStrategy` off.** Phase 5 emits only the IRA draw;
a second `calculateWithdrawals` there would be sized against a stale tax number and *is* the
double-draw risk. Add an `else if (yr.phasedBalancedFill)` arm to `fillSpendingGap` between the
bracket and ordered arms, ordering `['Brokerage','Cash','Roth']` weighted by current balance. **IRA is
deliberately excluded** — its share is already handled by IRA_CONTROL, and including it is the
double-draw. Flipping `isBracketStrategy` off instead would hand the plan the hardcoded `[40,60]`
(`:1543`) *and* disable the forced-IRA fallback (`:1649`), so a Phased plan would starve rather than
break its own ceiling for mandatory spending.

**PR 6: 12 identity/matcher sites, every one a silent failure if missed.** The sharpest is
`sameStrategySelection` (`optimizer_core.js:2914-2938`) whose `default: return false` would make the
📍 current-plan pin, the ⚖ compare and MC's stress-vs-your-plan all fail quietly. Full table in the
plan file. Also pin with a test that `getInputs`'s `bracket`+ACA rewrite (`optimizer_ui.js:300-306`)
does not catch Phased.

**PR 8 budget reality.** The sweep **already exceeds its own budget**: 1,711 runs measured against a
1,500 cap, absorbed by silently halving `bestTimeLimitedConversion`'s candidate pool from 12 to 6
(`optimizer_ui.js:1043-1049`). 4 Phased families add ~16 rows / ~150 runs. Whatever ships, **make the
cut visible** in the `#opt-perf` readout. This is the concrete argument for doing P34's worker and
per-row memo next.

### Tail-policy question (user, 2026-08-10) — settle BEFORE or WITH `P35i`, evidence exists

The PR-5 spec's BALANCED fill (`['Brokerage','Cash','Roth']` weighted by balance) is
**proportional over the non-IRA accounts, and the 2026-08-10 program produced evidence against
that shape**: (a) P28 (settled, 630 sims) — Roth pays only when it displaces a BROKERAGE draw
and LOSES when it displaces Cash, while a balance-proportional fill draws Roth alongside Cash
every year; (b) the P51 oracle's recurring end-game is a Roth-spending TAIL with appreciated
Brokerage ridden to the §1014 step-up — i.e. the best ordering is PHASE-DEPENDENT
(Cash→Brokerage→Roth mid-plan, Roth-before-Brokerage late when the gain fraction is high);
(c) proportional-as-strategy was refuted twice (never top-3 in 135 cells; gap-to-oracle >2% at
every basis). Candidate tail policies for a bake-off: specced balance-proportional /
Cash→Brok(spend-only)→Roth sequenced / gain-aware late flip (flip condition = measurable state,
gain fraction x heirs rate — a LEGAL rule if the axis property is measured then test-pinned,
unlike oracle foresight). An "endgame grid" (scenarios STARTING at IRA=goal, RMD age, varying
Brok/Roth/Cash mix x basis 20/50/80 x spend) can measure this TODAY without `P35i`, using the
existing ordered arms + the oracle for the ceiling. → new sub-item `P35n`.

- [x] **P35n** — DONE 2026-08-10 (`research/ENDGAME_DRAW_ORDER.md`, endgame_harness.js,
      144 cells). **The PR-5 BALANCED fill spec is refuted: balance-proportional is the WORST
      arm (median −$223k, wins 1/108). Winner: the SEQUENCE Cash → Roth → Brokerage with IRA as
      last-resort backstop (88/108 cells; conversions-insensitive 36/36).** Mechanism: §1014
      makes held Brokerage nearly free to heirs while drawing it realizes taxed gains — P28's
      "Roth pays when it displaces a Brokerage draw", live from endgame year 0. Below ~$1.3M
      totals the 0% LTCG bracket erases the CRB-vs-CBR difference (16/15 tie) but proportional
      still wins zero. **`P35i`'s PR-5 gap-fill arm should ship the sequence, not the
      balance-weighted order** — with the taxflex caveat (CRB empties Roth; a flexibility
      objective may disagree with the wealth verdict) and the no-SECURE-heirs ceiling stated.

### Already ruled out — do not re-derive

- **Gain harvesting.** It already exists as the Cyclic modifier, which maxes the LTCG bracket on
  purpose even when spend does not need it (`optimizer_core.js:1301-1303`) with `cycleLTCGTarget`
  nerdknob-gated (`optimizer_ui.js:86`). Whether it is worth selecting is **P32's Q3**, already scoped
  as a scan of existing sweep output. Phased gets 🗘/🔄 twins like every family and adds nothing here.
- **"Use the weightier assets more heavily."** That is `calculateWithdrawals` with
  `order: ['IRA','Brokerage','Cash']`, i.e. exactly what `propwd` (`:1379-1391`) and the baseline
  branch (`:1398-1406`) already do. BALANCED ~= propwd plus the IRA_CONTROL term. Do not rebuild it.
- **A new IRA-target input.** `#iraBaseGoal` exists and `yr.curIRA` is already computed.
- **Terminal-mix-as-target** (P24 §6, findings.md, "6. No heuristic substitutes for the search") — the optimal mix is an output of the
  search. Do not add a mix-based phase trigger.
- **Frequency-based pruning of sweep arms.** See P36's framing block; the bar is `task_plan.md`'s
  measure-then-pin rule, and four heuristics have already failed here.

### Tasks

Sub-item IDs are `P35a`..`P35m`. The old `PR n` labels are kept in parentheses because merged PR
bodies, `findings.md` and `progress.md` cite them; see the ID migration table at the top of this file.

- [x] **P35a** *(PR 1)* — characterization goldens for both enumerations. **DONE 2026-08-03**,
      node 148 -> 167. Full write-up archived in `.planning/task_completed.md`.
- [x] **P35b** *(PR 2)* — extract `buildStrategyFamilies` + `OPTIMIZER_GRIDS`/`MC_GRIDS` to
      `optimizer_core.js`. **DONE 2026-08-03**, node 167 -> 173, v11.1437, byte-identical over all
      four `OPT_GOLDEN` captures. Full write-up archived in `.planning/task_completed.md`.
- [x] **P35c** *(PR 3a)* — bracket-lookup floor. **DONE**, v11.1447, merged
      [PR #147](https://github.com/nightskyguy/retirement_assets/pull/147)
- [x] **P35d** *(PR 3b)* — Medicare age becomes `TAXData.IRMAA.ELIGIBILITY_AGE`. **DONE**, merged
      [PR #149](https://github.com/nightskyguy/retirement_assets/pull/149), byte-identical over a
      144-scenario A/B
- [x] **P35e** *(PR 3c)* — ACA age gate falling back to Proportional 0%. **DONE**, v11.1462, merged
      [PR #150](https://github.com/nightskyguy/retirement_assets/pull/150); only `aca` rows move.
      Two of the three predictions were wrong; both corrections are in `findings.md`
- [x] **P35f** *(PR 3d)* — `Basis <= Brokerage` invariant. **DONE 2026-08-07, v11.1499.** Spec
      written at last: basis may never exceed the account, at input and in every simulated year.
      New `clampBrokerageBasis()` called after both `applyGrowth` points. Byte-identical for
      non-negative brokerage returns (every ordinary path moves value and basis together); a real
      correction under MC, where a down year shrinks value while basis stands still. The input-side
      half was a **dead line**: `optimizer_ui.js:288` read `if (Brokerage <= 0.01) basis = 0;` and
      assigned an undeclared global named `basis`, never `BrokerageBasis`, so it had never once
      fired. Deleted rather than repaired - the clamp below it already handles a zero balance and
      warns, which the silent version did not. **Limitation recorded, not fixed:** the clamp writes
      the unrealized loss down immediately; there is no capital-loss carryforward, so a dip-then-
      recover plan is taxed on the recovery. That can only overstate tax, never understate it
- [x] **P35g** *(PR 4, code)* — **THE BROKERAGE BASIS STEP-UP. DONE 2026-08-07, v11.1499.** Four
      decisions from the user reshaped the recorded spec before it was built:
      1. **No enum, no knob, no `'none'`.** Step-up is a function of state and federal law, not a
         preference, so `deathBasisStepUp` was dropped entirely. Modeling correct behavior outranks
         preserving past numbers; goldens were rebaselined rather than kept green behind a switch.
      2. **Not a `COMMUNITY_PROPERTY` list** either - that is a second place to forget when P19 adds
         a jurisdiction. Every one of the 38 modelled jurisdictions carries its own numeric
         `BasisStepUp` (0.50 / 1.00) in `taxengine.js`, with a test asserting all 38 declare one.
         `NO_TAX_SHELL` holds 0.50 and `NV`/`TX`/`WA` override AFTER the spread (the `NH` `NOTE`
         precedent); `AK` needs no special case, opt-in CP falls out of the shell default.
      3. **Terminal row only**, not every year: wealth at death is not wealth now. The chart kink
         is explained by a milestone rather than smoothed away.
      4. **Scope cut to the step-up.** `survivorSpendPct` deferred (new input + UI + URL key,
         orthogonal); `sim.prevIRAGain` deferred with it. Both belong to `P35i`.
      **Two plan steps dissolved.** Writing the terminal fix as `Basis := Brokerage` on the log row
      rather than "drop the haircut" made `max(0, Brokerage - Basis)` zero for every downstream
      consumer, so `bestConversionStopYear` needed no `atDeath` flag and `afterTaxNetWorth` /
      `_afterTaxBuckets` needed no arithmetic change. Removing their term anyway would have broken
      a legitimate test of the general helper. Both are documented as inert instead.
      **The trap.** A counterfactual run completes fully, so without a guard its last row reaches
      the Break Even block already stepped up while the main log's has not, and the final year's
      `convOC` differences two valuations. Needs BOTH the post-pass sitting after the BE block and
      an `inputs._cfRun` skip. Proved by isolation, not argument: a build with the terminal step-up
      disabled produces a bit-identical `convOC` series
- [x] **P35h** *(PR 4, docs half)* — README caveat, shipped **ahead of the code** 2026-08-07,
      doc-only, no version bump. Landed in `### Limitations and Restrictions` (README:294) plus a
      cross-reference from the brokerage FAQ's DRIP "Gotcha" (README:723). Both deaths covered, each
      with its direction of error named. There is no "uncovered-tax-situations section"; the item as
      originally written named one that does not exist
- [ ] **P35i** *(PR 5)* — `yr.phase` resolver; additive flags; `planPrimaryWithdrawals` branch;
      `fillSpendingGap` arm
- [ ] **P35j** *(PR 5, test)* — Phased never draws more than `Fill Bracket` at the same ceiling
- [ ] **P35k** *(PR 6)* — all 12 identity sites; URL keys `pcp`/`pam`/`dsu`/`ssp`
- [ ] **P35l** *(PR 7)* — = **P36 round 2**, the efficiency study with the full factor set
- [ ] **P35m** *(PR 8)* — Phased sweep arms scoped by P36; surface the stop-year cap reduction
- **Status:** **2026-09-01: Phased is the CARRIER for whatever rules `P103d`'s regime bake-offs pick;
  `P35i` waits on that evidence rather than on a hand-designed state machine.** IN PROGRESS. `P35a`/`P35b` merged as
  [PR #146](https://github.com/nightskyguy/retirement_assets/pull/146); `P35c` as
  [PR #147](https://github.com/nightskyguy/retirement_assets/pull/147), which **already moves
  numbers**, superseding the old "PR 3 is the first one that moves numbers" note; `P35d` as
  [PR #149](https://github.com/nightskyguy/retirement_assets/pull/149) (byte-identical); `P35e` as
  [PR #150](https://github.com/nightskyguy/retirement_assets/pull/150). `P35h` shipped 2026-08-07
  ahead of its code half; `P35f`+`P35g` landed together as v11.1499, closing the gap `P35h` had
  documented. **Next: `P35i`.** **Depends on:** nothing hard. `P35b` unblocked P36 and helps
  P29/P30/P31/P32. `P35m`'s budget problem is P34's argument. P36 round 2 now waits on `P35i`
  alone, `P35g` having landed.
- **Touches the same gap-fill code as:** P28's open ship decision (`rothGapFill`) and P30's `[40,60]`
  question. Settling P28 and P30 first would mean `P35i`'s new arm is written against a settled
  ordering rather than one about to change.

---
## P67 — "Optimize for" drives the columns, plus a relative (delta) view
**COMPLETE.** v11.15fa + v11.15fd, refined through v11.1601, PR #186. Full body in `.planning/task_completed.md`.

## P35 PR 3 replan (2026-08-04) — kept as the record behind P35c/P35d
**COMPLETE.** The per-PR write-ups for `P35c`/`P35d`/`P35e` live in `.planning/task_completed.md`
under this same heading. The duplicate that stood here disagreed with `P35`’s own settled-decisions
table about `deathBasisStepUp`, so it was removed rather than archived a second time.

## P36: Phased efficiency study — do any strategies never win?

**Why:** the user asked two things the repo cannot currently answer. (A) Across a dozen or more wealth
and asset-mix points, are any shipped strategies *inefficient* — never appearing in the top ranks under
any objective? (B) How many swept variations never produce a top result, and could more variations be
worth adding? Neither is answerable today: the enumeration is unreachable from node (see the P35 PR 2
extraction), and **there is no "top 10" in the code** — the Best table is 7 fixed slots keyed on
`colWinners` (`optimizer_ui.js:1655-1662`), and the Rank column is 1..N.

**Framing, which is as much the deliverable as the numbers.** This produces **evidence for DEFAULT
ORDERING and for P35's shipped defaults — not for deleting arms.** The repo's rule
(`task_plan.md`, P34 Tier 3) is that a search shortcut is legal only if the axis property is *measured*
then *pinned by a test*. "IRA Draw 5% seldom wins" is a frequency observation, not an axis property,
and frequency shortcuts are exactly what has failed here four times — including the "no IRA left" skip
filter that "looked obviously safe and lost the right answer on a $3.3M scenario, reported 25% against
a true 5%" (findings.md, "Two traps this work fell into"). **The only result justifying deletion is a zero test:** an arm
bit-identical to another in *every* cell, the standard that already justifies skipping 💵 clones when
`Cash === 0` (`optimizer_core.js:3336-3341`).

**Grid — crossed, not hand-picked.** P28 round 2 confounded mix with strain by setting spend per
scenario (`unifiedconv_harness.js:72-78`); round 4 overturned three conclusions once spend rate became
a controlled axis. Control everything from the start:

- **Mix (5)** — copy P28's ladder verbatim (`unifiedconv_harness.js:84-106`). Copy, do not import.
- **Wealth (3)** — x0.5, x1, x3 on every mix.
- **Spend rate (3)** — 4/6/8% of total assets.
- **Death timing (2)** — `die1=88/die2=98` (10 survivor years) and `die1=96/die2=98` (2 survivor
  years). **Mandatory:** without it, P35's phases 3 and 4 never execute and the study reports
  Phased ≈ Fill Bracket *by construction*.

= **90 cells** x ~12 arms ≈ 1,080 sims, ~2s in node.

**Arms:** incumbents at best-known parameters (`Fill Bracket 22%`, `Fill Bracket 24%`,
`IRMAA Ceil Tier 1`, `IRA Draw 6%`, `Reduce 20 yrs`, `Proportional 10%`, `GK`, `Ordered CBIR`) plus
Phased at 4 control percentages. Cross `deathBasisStepUp ∈ {none, half, full}` over **every** arm —
that is why P35 PR 4 made it strategy-agnostic. Run `survivorSpendPct ∈ {100, 80}` as a separate
declared factor; **its result decides the shipped default.**

**Scoring.** Use the exported `rankRowsByObjective` (`optimizer_core.js:2984-2996`), the same ranker
the UI uses, so findings transfer. Two of the nine objectives are degenerate and must be handled
openly, not dropped: `conveffect` reads `_convSavings`, which is UI-computed and absent from a bare
`simulate()` result — **declare it out of scope with the reason**; `earliestbe` reads `_convBEYear`,
which *can* be populated from `res.totals.convBEYear` under `computeOC: true` — populate it and report
the no-break-even count alongside so the 9999 sentinel is visible rather than laundered. So **7 core
objectives + `earliestbe` with a coverage count.**

**Three tables, never one** — PF11's failure was top-K on a single metric returning five rows from one
family (findings.md, "PF11 + PF13 Findings"):
1. Per-objective x per-family **mean rank**. A monopolist is low in every column; a niche winner is low
   in one. This is what answers "what should the default ordering be."
2. Per-cell winner counts, **one vote per cell per objective**, so no family takes two seats from one cell.
3. Per-arm **zero test** — count of cells where an arm's money fields are byte-identical to another's.
   Only 100% is a deletion candidate.

**Non-negotiable:** rank on `baselineScoreOf` / `afterTaxNetWorth` with a **shared** rate, never
`finalNW` (findings.md, "PF11 + PF13 Findings" — "a per-run rate belongs inside a run, never in a cross-run
comparison"). And **score predictions before running**, P28's discipline: Phased vs Fill Bracket at
equal ceiling; step-up `half` vs `none`; survivor spend 80 vs 100; and rule B — does drawing harder on
down years actually pay?

**Two questions here are not about Phased at all** and would otherwise be settled by taste: whether
P35's FIRST_DEATH full-drain bet pays (a one-year MFJ spike, possibly at 37% + IRMAA Tier 4, against
the survivor's permanent Single-bracket penalty — the 2-survivor-year arm should show it losing; if it
does not lose even there, suspect the measurement), and whether `survivorSpendPct: 80` is defensible
as a default.

**Artifact of the design to call out, not misread:** `totals.spend` accumulates `yr.targetSpend`
(`:2149`), so a `survivorSpendPct: 80` run scores lower on `maxspend` **by construction**.

- [x] **P36a** — Harness `.test_harnesses/phased_harness.js` (node) BUILT 2026-08-10, calling
  `buildStrategyFamilies` — round 1 runs the sweep's own 192-arm enumeration, not the hand-picked
  incumbent list, so question B is answered against the real table.
- [ ] **P36b** — Round 1 DONE on a 45-cell grid (mix x wealth x spend; predictions scored, S1-P1a
  WRONG — propwd never top-3 anywhere). The FULL 90-cell grid with the death-timing axis,
  `deathBasisStepUp` cross and `survivorSpendPct` factor is ROUND 2 and waits on `P35i`.
- [x] **P36c** — The three reporting tables produced; `conveffect` exclusion stated with its reason.
  GK caveat mandatory when reading them: survivorship (eligible arms 160→37 across spend rates) +
  spend drift (+38%/−12%) inflate every GK number.
- [x] **P36d** — `research/STRATEGY_FAMILY_RANKING.md` + a row in `research/HARNESSES.md`
- [ ] **P36e** — Decide P35's shipped arm count and `survivorSpendPct` default from the output
  (needs round 2)
- **Status:** round 1 DONE (2026-08-10); round 2 waits on `P35i`. Runs as P35's PR 7. **2026-09-01:**
  round 2's yardstick is the `P103a` ceiling, not rank-among-arms; its certification ("gap near
  0 -> families complete; fat gap -> names the missing family") is what triggers each `P103d` bake-off.

---

## P37: LEGACY / heir 10-year drawdown — DEFERRED by the user

Recorded so P35's phase resolver having no phase-5 branch reads as a decision rather than an oversight.

**What it would be.** The user's original Phase 5: a post-death drawdown for heirs that must reach zero
within 10 years, modelled against heir withdrawal rates. Today none of that exists — see `findings.md`
"P35 engine survey" item 5. The simulation **ends at the last death year, inclusive**
(`maxYears`, `optimizer_core.js:2316`); terminal value is one line, `afterTaxWealthOfLogRow`
(`:2595-2600`), haircutting the IRA by a flat `futureIRATaxRate`. No SECURE Act 10-year rule exists
anywhere in the repo, no heir age, no bracket stacking, no time-value discount.

**Why it was split out.** It is not a phase of a withdrawal strategy at all — it is a **replacement for
the terminal scoring function**, so it re-scores every row, every objective, and every measured finding
in `findings.md`. Largest blast radius of anything in the backlog. It is also better modelling: the
flat haircut is exactly the assumption the BETR work found unreliable, and a real 10-year drawdown
against heir brackets would change what terminal IRA is worth, hence the value of every conversion the
tool recommends.

**If it is picked up:** it must land alone, with the 8-scenario harness re-derived deliberately and a
declared list of which prior findings its numbers invalidate.

- **Status:** deferred, not started. **Independent:** no dependencies, but should not share a release
  with anything else.

## P40: Test-file layout — naming convention and a `tests/` subfolder (2026-08-06) — rename DONE, `tests/` move UNBLOCKED and undecided

Raised by the user as two proposals before continuing P39: enforce a test naming convention
(`XXXX.tests.js`), and move tests into `tests/` or `.tests/`. Costed against a reference inventory of
**189 occurrences across 25 files** and against this repo's own last rename, `d0f4a00` (5 files:
**11 files changed, 20 insertions, 18 deletions**).

| option | edits outside `.planning/` | files | judgment lines | silent-failure sites |
|---|---|---|---|---|
| rename 3 node suites `.test.js` -> `.tests.js` | ~29 | ~10 | 0 | 0 |
| also rename `optimizer_tests.js` | +10 | +2 | 0 | **2** |
| move all 7 files to `tests/` | ~55 | ~13 | ~18 | **2** |
| both at once | ~75 | ~15 | ~20 | **2** |

### `.tests/` is REJECTED PERMANENTLY — do not re-propose it

Not because it 404s, but because **the 404 is invisible to every check runnable before merge.**

- Jekyll excludes dot-directories. This repo deliberately has **no `_config.yml`**
  (`_includes/head-custom.html:6`), so no `include:` directive can exist to re-add one. Already
  proven empirically for `.planning/` (`progress.md:1208`, both `.md` and `.html` return 404).
- The one escape hatch is forbidden three times over: **never add `.nojekyll`**
  (`ARCHITECTURE.md:376`) — it would 404 every rendered docs URL on the site.
- **`python -m http.server` (`.claude/launch.json`) and `file://` both serve dot-directories.** So
  `.tests/` is green in 100% of local checks and red only on `main`, in production, on the flagship
  page.
- What then breaks is silent: `retirement_optimizer.html:1136` is `runTests?.();`, and optional-call
  does **not** guard an *undeclared* identifier — a 404 throws `ReferenceError`, aborting the inline
  block so `runSimulation?.()` at `:1138` never runs.

`tests/` (no dot) is fine on all of the above; `montecarlo/` is the working precedent in this repo.

### `optimizer_tests.js` is NOT renamed, and must stay out of any filename glob

Verified 2026-08-06: 2197 lines, a lone `function runTests()` at `:3`, **no top-level call, no
`module.exports`**. So **`node optimizer_tests.js` exits 0 having run nothing.** The pre-commit hook
prints `ok` for anything that exits 0 (`.githooks/pre-commit:49-52`), so pulling the release gate
into a `*test*` glob manufactures a permanent false green on the one file that cannot afford one.
The `*.tests.js` suffix is safe precisely because `_tests.js` does not match it.

### Decisions

- **DONE (PR 3 of this batch):** rename the three node suites `.test.js` -> `.tests.js` (`db363ba`).
- **UNBLOCKED as of 2026-08-07, still undecided:** the `tests/` move. It was deferred until after
  P39 items 2-6, because item 3 dual-modes `optimizer_core.tests.js` into the browser and moving
  first would commit to served paths for files about to gain browser exposure — two new-path risks
  stacked in one window — and would rewrite `require()` headers that item 3 then restructures
  anyway. **Those items are now merged**, so that reason has expired. The move is now a plain
  cost/benefit call: ~55 edits, ~13 files, ~18 judgment lines, 2 silent-failure sites. One new
  consideration the deferral did not have: the three suites are now `<script>`-loaded by
  `retirement_optimizer.html`, so the move must carry their `?v=` cache tokens as well as their
  paths, and a stale warm tab will keep requesting the old path (see the P39 GOTCHA in
  `progress.md`).
- **REJECTED:** `.tests/`, and renaming `optimizer_tests.js`.

### If the `tests/` move is later taken up

- Move **all seven** files together (the three suites + `sweep_golden.js` + its two generators +
  nothing else). A split along "node-only vs browser-loaded" is defined by a property P39 is about
  to invert.
- `sweep_golden.gen.js:24-25` are the only `path.join(here, ...)` calls that reach out to repo root;
  `:26`/`:56` and `import.js:95` keep working because `sweep_golden.js` moves alongside.
- The GENERATED/IMPORTED marker strings (`gen.js:53` vs `sweep_golden.js:118`, `import.js:74` vs
  `:792`) are a **rename** hazard only — a move preserves filenames.
- `ARCHITECTURE.md:305-318` and `research/HARNESSES.md` ("What does not belong here") both state a "where a test file
  belongs" rule that the move would repeal. Budget those ~18 lines as design work, not `sed`.
- Manual browser pass is irreducible: three pages, over both `http://localhost:8767` and `file://`,
  and specifically re-test Escape-closes-modal (`standalone/IncomeTaxPlanner.html:1194`) and the
  click handler (`:1276`), which die silently.

---

## P41: Pension Start Age  *(was PA)*
**COMPLETE.** v11.14bf. Full body in `.planning/task_completed.md`.

## P46: Tax Payment Planner backlog  *(was TPP-1..5; TPP-3/4/5 shipped and are archived)*

**Sequencing decided 2026-07-29** (plan file `%USERPROFILE%\.claude\plans\calm-snacking-newt.md`):
three PRs, cheap and independent first. PR 1 = TPP-3 + TPP-4 + TPP-5, **MERGED as PR #138**
at v1.13be. PR 2 = TPP-1 (not started). PR 3 = TPP-2 (not started).
User decisions: TPP-2 output is a **priced menu with no winner named** (keeps the tool clear of
personalized tax advice); TPP-4 is a **single sticky footer button**, not a duplicate at the top.


Requested by the user after testing `RetirementTaxPlanner.html` v1.13b9 on branch
`worktrees/roth-conversion-withhold-replace-a9c195` (PR #136). That branch corrected the
Roth rollover rules, the replacement economics, business-day scheduling, IRC 7503 due-date
shifting, the 497%-over-withholding bug, and the two displayed plans that were not paying
the full liability. Everything below is new work on top of it.

Engine is `taxPaymentPlanner.js`; the HTML is a thin shell. Tests are `taxPaymentPlanner.test.js`
(**30 passing** as of v1.13c0, and runnable from the browser via `?runtests`).

**Sequencing and status.** An earlier session on `worktrees/planning-with-files-453213` proposed a
four-PR split (PR-T1..T4) and re-verified the specs against `e1ddb71`. The user then chose a
**three-PR** split, which is what shipped; that table is superseded by this one. The line counts and
the 27-test baseline from that session are also now stale.

| Item | Status | Ships as |
|------|--------|----------|
| TPP-3 run tests from browser | **DONE** v1.13be | PR 1 (#138) |
| TPP-4 compute button reachable | **DONE** v1.13be | PR 1 (#138) |
| TPP-5 dedupe note text | **DONE** v1.13be | PR 1 (#138) |
| Plan C legibility (found in testing) | **DONE** v1.13c0 | PR 1 (#138) |
| `T.NOTE` sub-notes never render (found in testing) | pending | PR 2 prep |
| `shFed`/`shState` miss the 6654(d)(1)(B) lesser-of | pending | PR 2 commit 1 |
| TPP-1 IRC 6654 penalty estimate | pending | PR 2 |
| TPP-2 priced remedies | pending | PR 3 |

Order rationale: TPP-2 prices remedies against "penalty avoided", so it cannot be built before
TPP-1 computes a penalty. TPP-3 landed first on purpose — a browser-runnable suite is the
verification surface for everything after it. The two items found while testing PR 1 are sequenced
ahead of the penalty engine because TPP-1's arithmetic depends on the safe-harbor rule being right,
and because the `T.NOTE` fix is what makes some of TPP-5's shortened notes visible at all.

Current plan file: `%USERPROFILE%\.claude\plans\calm-snacking-newt.md`.

### TPP-1 — Estimate the penalty when the user is already late

`detectMissed()` already flags past-due installments and the UI says "PAST DUE", but never
says what it will cost. Quantify it.

IRC 6654 is interest-like, not a flat fee: per installment period, on the amount by which
that period's required installment exceeded what was credited by its due date, running from
the due date to the earlier of the date paid or the following April 15. Simple, not
compounded. Rate is the §6621(a)(2) federal short-term rate plus 3 points, redetermined
quarterly.

Pieces the engine already has: `dueDateFor` (IRC 7503 shifted dates), `shFed`/`shState`
(required annual payment via safe harbor), `FED_Q` weights, and the IRC 6654(g)(1) ratable
withholding credit, which must be applied here or the estimate will be far too high for
anyone using year-end withholding.

Missing, and the main design decision: **the rate table.** Rates are announced quarterly, so
hardcode the announced ones with an explicit documented fallback for quarters not yet
announced, cite the IRS quarterly-interest-rate page in `RULE_CITES`, and label the output an
estimate. Do not silently extrapolate.

Also implement the §6654(e) exceptions or the tool will invent penalties that do not exist:
no penalty where tax minus withholding is under $1,000, or where the prior year showed no
liability over a full 12-month year.

Scope: federal only in the first pass. State penalty regimes differ per state and the
`STATE_DB` has no rate data; say plainly that the state figure is not modeled rather than
implying the federal number covers it.

### TPP-2 — Remedies that actually reduce the penalty

Given the same facts, rank what the user can still do. The important asymmetry, which the
engine already understands but does not exploit for this purpose:

- **Extra withholding retroactively cures elapsed quarters** (IRC 6654(g)(1) credits it
  ratably across all four due dates). This is the strong remedy.
- **A larger quarterly payment does not.** Estimates are credited when paid, so front-loading
  helps future periods only and cannot repair Q1 in November.
- **Form 2210 Schedule AI** re-cuts each period against income actually received by then,
  which can erase the early-quarter underpayment outright when the income was genuinely
  late-year. Already narrated by the tool; here it becomes a scored option.
- **Reaching safe harbor** caps exposure regardless of the shape of the year.

For "take an extra IRA withdrawal and withhold it": model the self-defeat. Withdrawing `W`
and withholding all of it pays `W` toward the liability but adds `m·W` of new tax at the
marginal rate, so net progress is `W(1-m)` and closing a gap `G` needs `G/(1-m)` gross. That
is the same gross-up shape as `applyConversionGrossUp()` in `optimizer_core.js:1930`; reuse
the approach rather than deriving it again. Compare the grossed-up cost against the penalty
avoided and only recommend it when it actually wins.

### TPP-3 — Run the tests from the browser — DONE (v1.13be, merged PR #138)

`taxPaymentPlanner.test.js` is node-only: bare `require` at the top, `process.exitCode` at the
bottom. Make it dual-mode so `RetirementTaxPlanner.html?runtests` runs it.

Follow the existing pattern rather than inventing one: `optimizer_tests.js` defines a global
`runTests()` that logs to console and writes a pass/fail glyph into a `#testsFailed` element,
called from `retirement_optimizer.html:1129`. Differences to handle here: guard the `require`
for the browser, replace `process.exitCode` with a return value, and gate on the `?runtests`
param instead of running unconditionally. Render results on the page as well as the console,
since the request was to see them directly.

### TPP-4 — Compute button reachable without scrolling — DONE (v1.13be, merged PR #138)

`#compute` sits at `RetirementTaxPlanner.html:446`, at the bottom of a long input panel.
Duplicate it at the top. IDs must stay unique, so use a shared class or `compute-top` /
`compute-bottom` bound to one handler. Note the panel is collapsible (`.inputs.collapsed`
hides `.inputs-body` entirely), so check both states; a sticky button may serve better than
two copies.

### TPP-5 — Deduplicate the long-form note text — DONE (v1.13be, merged PR #138)

Measured on a dual-IRA dual-conversion scenario: **174 notes across the three plans, 69 of
them over 200 characters, 26,184 characters total.** Each boilerplate block repeats six times
(once per IRA per plan), and "Sooner is better" twelve times, since it rides both the
conversion and the restore action.

Move the long form into `RULE_CITES` entries and leave a short inline pointer. Candidates,
all in `taxPaymentPlanner.js`: the "IF YOU MISS THE 60 DAYS" block, "Relief is narrow", "This
completes a traditional-to-Roth conversion rollover", "The exclusion covers the CONVERSION
only", and "Sooner is better".

Constraint: the plain-text tab has no clickable anchors, so the pointer must name the tag in
a form that is findable by eye, e.g. `[see IRC 4973 in Rules and sources]`. Both `buildText`
and `buildHtml` need the treatment. Keep whatever is genuinely per-scenario (dollar amounts,
dates, the capped-withholding explanation) inline, since that is not boilerplate.

---

## P48: README caveats backlog  *(deferred by the user 2026-07-30, corrections already done)*

A separate read-only session audited what belongs in **What the Tool IGNORES** and **Limitations and
Restrictions**. Its full evidence, with file:line citations, is preserved at
`.planning/retirement-optimizer/readme_caveats_findings.md` (that session never wrote it into this
worktree). Five citations were spot-checked here before accepting it.

User decision: **corrections only now, caveats deferred.** All 5 of its factual corrections are done
(3 landed in Round 3; Account Composition and the duplicate Roth sentence landed with v11.13d0).

Deferred, in three clusters:

1. **16 limitations** for the two caveat sections - no capital losses, no basis step-up at death, ACA
   models the MAGI cap but never subsidy dollars, no healthcare or LTC costs, state fixed for the
   whole plan, MC never varies mortality, dividends assumed 100% qualified, abridged
   Uniform-Lifetime-only RMD table, no QSS window, flat national Medicare premiums, and more.
2. **State coverage** - 38 of 51 modeled; missing AR, DE, HI, KS, LA, MO, NJ, NM, OK, RI, UT, VT, WV.
   Sharpest point: README's own Tax Torpedo table names NM, RI, UT and VT as SS-taxing states the
   tool cannot model. Also no local or city income tax anywhere in the engine (NYC ~3.1-3.9% is the
   largest unacknowledged understatement), and each person's entered SS gets no actuarial reduction
   or delayed-retirement credit for claim age - changing the claim age moves only WHEN, never HOW MUCH.
3. **~10 features** still absent from the feature list - QCD modeling, Future $ / Current $ toggle,
   nerdknob gating and how to reveal it, Marginal Heirs Tax Rate, the full milestones overlay, MC
   input-distribution charts, the Tax Planner handoff mechanics, share URLs omitting defaults.

---

---

## P49: Horizon-aware suggested spend  *(SHIPPED v11.14c6, 2026-08-09)*
**COMPLETE.** v11.14c6, 2026-08-09. Full body in `.planning/task_completed.md`.

## P57: Tax Payment Planner - stop describing one plan while recommending another, and stop implying free money  *(NEW 2026-08-18, user-approved, all four groups, follows P56)*
**COMPLETE.** v1.1599 + v11.1599, 2026-08-18. Full body in `.planning/task_completed.md`.

## P58: the withholding a taken draw is ASSUMED to have carried  *(PROPOSED 2026-08-18, found while reviewing P57, NOT approved, no code written)*
**COMPLETE.** 2026-08-18. Full body in `.planning/task_completed.md`.

## P64: SALT deductibility — the Optimizer never passes `propTax`  *(NEW 2026-08-19, user-approved, O0, STUDY FIRST)*
**COMPLETE.** v11.15b6 + v11.15b7 + v11.15c8, PR #184, 2026-08-19. Full body in `.planning/task_completed.md`.

## P66: IRMAA - the tier ceiling aimed two years of inflation too low  *(COMPLETE 2026-08-20, v11.15cf, PR #182/#183)*
**COMPLETE.** v11.15cf, PR #182, 2026-08-20. Full body in `.planning/task_completed.md`.

## Decisions Made

| Decision | Rationale |
|----------|-----------|
| ~~Phase 8 (Variable Growth grid) superseded~~ **REVERSED 2026-07-30, see P27** | The original rationale ("Bootstrap MC + Stress mode cover the use case") does not hold. MC randomizes returns AROUND an assumed mean and Stress varies the historical SEQUENCE; neither varies the mean itself, and neither varies lifespan or inflation at all. The use case was never covered. P27 rebuilds it as a current-plan tornado rather than the original grid |
| Phase 10 (Multi-Strategy) deprioritized | Phase 23 conversion optimizer covers conversion dimension; Phase P13 for spending segments later |
| Phase 12 (Timing) auto-implementation | Auto early/late beat manual toggle; shipped without updating individual status block |
| Baseline = best no-conv no-cyclic row | Avoids IRA-hoarding strategies winning on raw NW; spendable-weighted score in Phase 37 |
| GK uses raw portfolio balance for IWR/WR | Avoids CA-tax apples-vs-oranges mismatch that caused spurious CP triggers |
| Cash Reserve = portion of Cash (not addl) | Reserve already inside Cash balance; breakable last-resort floor; refill from surplus |
| Annual-table presets: redesign pending | Current checkbox method kept until navigable design decided |
| TCJA is now permanent | Pre-TCJA scenario in P4 is hypothetical stress test, not expected event; default off |

## P52: Monte Carlo run scope, plan-of-record vs compare-all  *(DONE 2026-08-12, shipped in v11.150b)*
**COMPLETE.** v11.150b, 2026-08-12. Full body in `.planning/task_completed.md`.

## P53: Monte Carlo Stress Test suite  *(DONE 2026-08-13, shipped v11.1521-v11.152f, PR #170)*
**COMPLETE.** v11.1521 + v11.152f, PR #170, 2026-08-13. Full body in `.planning/task_completed.md`.

## P54: `?montecarlo` teaching demo + mode-aware paths floor  *(DONE 2026-08-15, shipped v11.1553, PR #173)*
**COMPLETE.** v11.1553, PR #173, 2026-08-15. Full body in `.planning/task_completed.md`.

## P56: Tax Payment Planner — five-plan matrix (A/B/C/D/Q) + one unified cost table  *(NEW 2026-08-17, plan APPROVED by user, O0, no code written)*
**COMPLETE.** v1.1598 + v11.1598, 2026-08-17. Full body in `.planning/task_completed.md`.
