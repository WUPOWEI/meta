# Feasibility Assessment Report — scaphoid-waist-nma

**Date**: 2026-12-19
**Research question**: In adults with acute non-displaced or minimally displaced (≤2 mm) scaphoid waist fractures,
how do cast types (below-elbow thumb spica, below-elbow thumb-free, above-elbow) and screw fixation compare for
union, time to union, function and complications? (NMA of RCTs)

**Basis**: PubMed searches and abstracts only. Full texts were read only where free in PMC (SWIFFT HTA abstract,
PMC4244556 review). This is a pre-protocol estimate, not formal screening.

## Hour 1 — Literature landscape

- Broad PubMed RCT search (scaphoid + fracture + cast/immobilisation/screw/surgery + RCT filter): **125 records**.
- After title triage: about **12 independent eligible RCTs** (plus follow-up and cost reports of the same trials).
- **Cochrane**: no Cochrane review on treating scaphoid fractures indexed in PubMed (only a 2015 diagnostic review).
- **Prior reviews**: many pairwise surgery-vs-cast MAs (2021–2026) and one thumb-vs-no-thumb narrative SR (2025).
  The only NMA (PMID 22036276, 2011) has no cast-type nodes and predates SWIFFT. See `decision-log.md`.
- **Incremental value**: first synthesis to model cast types as separate treatments in one network with surgery,
  including SWIFFT (n=439) and its 5-year follow-up (2026).

## Hour 2 — Pilot extraction (abstract level, 13 trials)

| Trial (PMID) | Year | n | Arms → proposed node | Union / nonunion | Time to union | Function |
|---|---|---|---|---|---|---|
| SWIFFT (32771106) | 2020 | 439 | screw vs below-elbow cast | yes (HTA) | – | PRWE (primary) |
| Clementson (25913660) | 2015 | 38 | arthroscopic-assisted screw vs BE thumb spica | yes (CT) | – | ROM, grip |
| Buijze (24582846) | 2014 | 62 | BE cast with vs without thumb | 98% overall; CT % bridging | – | DASH, Mayo |
| Vinnars (18519309) | 2008 | 83 | Herbert screw vs cast | yes | – | limb scores, 10-y |
| McQueen (18160502) | 2008 | 60 | percutaneous Acutrak vs cast (Colles, thumb free*) | trend only | 9.2 vs 13.9 wk | Green/O'Brien |
| Dias (16203878) | 2005 | 88 | Herbert screw vs BE thumb-free cast | 10/44 not healed at 12 wk | – | PEM |
| Bond (11315775) | 2001 | 25 | percutaneous Acutrak vs cast (long-arm*) | yes | 7 vs 12 wk | ROM, grip, RTW |
| Adolfsson (11386765) | 2001 | 53 | percutaneous Acutrak vs BE plaster | yes | yes | ROM, grip |
| Saedén (11284571) | 2001 | 61 | Herbert screw vs cast | yes | – | sick leave, 12-y |
| Hambidge (10068011) | 1999 | – | Colles cast, wrist flexion vs extension | 89% | – | ROM |
| Clay (1894676) | 1991 | 392 (292 FU) | Colles thumb-free vs scaphoid cast with thumb | yes | – | – |
| Gellman (2925707) | 1989 | 51 | long vs short thumb spica | 0 vs 2 nonunions | 9.5 vs 12.7 wk | – |
| Focused rigidity (11697692) | 2001 | 200 (mixed) | focused rigidity vs standard cast | – | – | Bradford index |

\* cast type from the 2014 review PMC4244556; to be confirmed in full text.

**Proposed nodes**: (A) below-elbow thumb spica · (B) below-elbow thumb-free (Colles-type) ·
(C) above-elbow / long-arm cast · (D) screw fixation (percutaneous, arthroscopic-assisted or open; sensitivity
analysis restricted to percutaneous).

**Network edges (provisional)**: A–B (Clay, Buijze), A–C (Gellman), A–D (Clementson, SWIFFT*), B–D (Dias,
McQueen), C–D (Bond), plus D–cast-unspecified (Adolfsson, Vinnars, Saedén: type to confirm). Connected, with
closed loops (A–B–D, A–C–D), so inconsistency can be checked.

**Likely exclusions from the network**: Hambidge (both arms Colles-type; wrist position, not a node), focused
rigidity casting (mixed fractures, scaphoid subgroup only, cast material).

## Hour 3 — Scoring (rubric 0–2 each)

| Criterion | Score | Evidence |
|---|---|---|
| 1. Study quantity (≥15 / 10–14 / <10) | 1 | about 12 independent RCTs |
| 2. Study quality | 2 | all RCTs |
| 3. Outcome reporting | 1 | nonunion counts in most; some report only "no difference"; function scales differ (PRWE, DASH, PEM, Mayo, Green/O'Brien) |
| 4. Clinical homogeneity | 1 | same condition; cast duration (6–12 wk) and screw type/approach vary |
| 5. Population similarity | 2 | adults, acute, non- or minimally displaced waist fractures (Clay includes all fresh scaphoid fractures) |
| 6. Data extractability | 1 | most full texts are paywalled; older papers report numbers in text |
| 7. Recent literature | 0 | most trials 1989–2015; SWIFFT 2020 and 5-y follow-up 2026 |
| 8. Precedent | 2 | several pairwise MAs exist |
| **Total** | **10/16** | rubric band 8–11: **RECONSIDER — major challenges expected** |

## Hour 4 — Decision

**Rubric result: 10/16 (RECONSIDER).** The rubric is tuned for drug trials (HR/RR, recent trials); two of the
lost points (recent literature, outcome reporting as ratios) are structural for this surgical field. The real risks:

1. **Sparse network**: thumb-free and above-elbow nodes rest on 1–3 trials each; wide CrIs expected.
2. **Low event rate**: nonunion is about 2–10% → zero-event arms; needs a binomial-logit (arm-level Bayesian) model.
3. **Cast type in surgery trials** must be confirmed from full texts; if unreported, those trials join a
   "cast, type unspecified" node or a sensitivity analysis.
4. **Full-text access**: 11 of 13 are not free in PMC; institutional access needed.

**Options for the user**:
- **GO with documented limitations**: primary outcome nonunion (binary, Bayesian arm-level NMA), secondary time
  to union and function (SMD); limitations stated up front.
- **REVISE**: widen population to all acute non-displaced scaphoid fractures (not only waist) and include
  quasi-randomised trials, to add trials and edges.
- **STOP**: fall back to a pairwise or narrative design.

**Decision (user, 2026-12-19)**: REVISE — widen population and design (see below).

## Revision 1 (2026-12-19) — wider PICO, 2-hour mini-assessment

**Changes**: population = acute non-displaced or minimally displaced (≤2 mm) scaphoid fractures, **any location**
(waist = main subgroup; sensitivity analysis restricted to waist). Design = RCTs **and quasi-RCTs**
(quasi-RCTs in a sensitivity analysis).

**Extra searches** (PubMed: quasi-random / alternate allocation / controlled trial; splint / brace / orthosis /
above- and below-elbow). New candidates:

| Study (PMID) | Year | n | Design | Arms → node | Status |
|---|---|---|---|---|---|
| Alho (1199711) | 1975 | 100 fractures | quasi-RCT (alternate allocation) | above-elbow (C) vs below-elbow cast | **add**; strengthens C node |
| Arora (17004075) | 2007 | 47 (44 analysed) | prospective controlled, allocation method unclear | screw (D) vs cast | **check full text** (RCT/quasi-RCT?) |
| Clay (1894676), Gellman (2925707) | 1991, 1989 | – | RCT | – | now fully in scope (any location) |
| Vinnars (17966028) | 2007 | 52 | RCT | – | companion cost report of Vinnars 2008, not a new trial |
| Lawton (17727015) | 2007 | – | volunteers | – | exclude |

**Re-score**

| Criterion | Before | After | Note |
|---|---|---|---|
| 1. Study quantity | 1 | 1 | about 13–14 trials (still 10–14) |
| 2. Study quality | 2 | 2 | RCTs plus 1–2 quasi-RCTs |
| 3. Outcome reporting | 1 | 1 | unchanged |
| 4. Clinical homogeneity | 1 | 1 | unchanged |
| 5. Population similarity | 2 | 1 | locations mixed (proximal pole heals worse); handled by subgroup/sensitivity |
| 6. Data extractability | 1 | 1 | unchanged |
| 7. Recent literature | 0 | 0 | Alho 1975 is older still |
| 8. Precedent | 2 | 2 | unchanged |
| **Total** | **10/16** | **9/16** | still band 8–11 (RECONSIDER) |

**Reading**: widening added 1–2 trials and a second A/B–C edge (Alho), so the network is a little sturdier,
but it does not lift the score; the rubric's rule (GO only if ≥14 after revision) is not met.
What would add trials: Chinese databases (CNKI, Wanfang), where percutaneous screw vs cast RCTs are often
published, and trial registries (ClinicalTrials.gov, WHO ICTRP) for unpublished trials.

**Decision**: _pending user_ — proceed as an explicitly exploratory NMA with stated limitations,
add CNKI/Wanfang + registries, or stop.
