# Pass 246 — ACE recognition and cost/error trade-off (E2)

2026-12-04; research only. Input HEAD 878719148a755271d5a418f992cbc4683ad1efec; branch ref and open draft PR70 agree. Read Pass2 and Pass245; main baseline 18f37bebca2f650aff8ab844ddb1ab9c8896158b: 269 ahead/0 behind, 273 added files; Pass2 baseline 4aba733951be153f56508b718c8eb88c1f23c47c: 261 ahead/0 behind, 265 added files; no deletions. Recursive input tree 589 entries, untruncated, target absent. Screened 273 PR diff blocks (2,333,389 characters) and 269 catalog records using title, 7rg2g8hw, Epstein1996a and IIS-0328743: only Pass245 matches publication locators; Pass239/240/245 match funding. Semantic overlap remains possible.

## Primary method review

Susan L. Epstein and Tiziana Ligorio, Hunter College and CUNY Graduate Center, 2004, Fast and Frugal Reasoning Enhances a Solver for Hard Problems, CogSci 26, pp351–356, [archive](https://escholarship.org/uc/item/7rg2g8hw), [full paper](https://escholarship.org/content/qt7rg2g8hw/qt7rg2g8hw.pdf). Pinned bibliography physical row1451 (Epstein1996a), already E1 in Pass245; archive cover misspells Ligorio. All 7 PDF images (cover + 6 printed pages), 518 extracted lines, 2 figures and Table 1 inspected. Public institutional access; no reuse license asserted; metadata and original analysis only.

Methods (pp353–354): 40 authored heuristics, 38 fallible; learned class-specific voting weights using solution traces and random comparison heuristics. Ten training repetitions, up to 600 training instances each, 200 held-out same-class instances reused across repetitions. Weight adjustment disabled during testing; recognition and three authored selection strategies compared with ACE alone. Backtracking and consistency checks supplied. Recognition caches individual choices within a single problem, not situations or sequences across tasks.

Results (p355 Table 1): on hardest class Take the Best reduced mean time 3.10 to 2.37 s (23.55%), tier-3 time 1.41 to 0.61 s (56.74%); errors rose 105.11 to 113.77 (8.24%). Medium class time 0.76 to 0.66 s (13.16%), no significant additional errors reported; easy class no detected effect. Authors report 95% significance; not independently recalculated. No raw traces, seeds, hardware or explicit statistical test acquired. Reusing the same test set limits independent sample interpretation. Printed p352 example has internally inconsistent variable count and exponent relative to its parameter tuple; preserve as source error, do not infer a different experimental class.

## Ora crosswalk and negative evidence

Useful memory need not maximize accuracy: a cheaper policy can win despite more errors when mistakes are reversible. In Ora, a paid action can permanently consume resources, so computation saved must be weighed against action costs and reproductive outcomes, not solver timing alone. This is an interpretation, not a measured Ora capability. Cached choices can repeat mistakes; no general situation recognition, online weight adaptation during testing, evolved memory machinery, novel executable functionality or heritable innovation established. Recognition-only ablation and counterfactual decision-sequence equivalence not established; authors identify the latter as future work. Distinguish independently acquired information from designer-provided storage, ranking and recovery.

Funding p356: NSF IIS-0328743 and PSC-CUNY, Cork centre support from Enterprise Ireland and Science Foundation Ireland corroborate Pass245; zero new numbered instruments. No award agreement, amount or acceptance verified.

## Counts and next frontier

1 new E2 review, 0 new bibliography rows, 0 new E1 identities, 0 new aliases, 0 new E0, 0 E3, 0 source retrieval failures, 0 new DARPA page coverage. Cumulative 1454/2983 (1170 primary, 91 aliases, 193 E0, 1529 untouched); E2 78, E3 0; architecture 84/84 initial dispositions; DARPA 16/17 partially sampled, 0/17 fully audited. Next consecutive physical row 1456; prioritize bibliography after this method upgrade. Closure not met. No Ora candidate execution, runtime, STOP/PARKED, grants, qualification, production, spending, outreach or merge.
