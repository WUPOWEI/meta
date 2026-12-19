# Decision log — scaphoid-waist-nma

## 2026-12-19 — Stage 00 competitor scan

**Original topic**: cast immobilisation vs percutaneous screw fixation for acute non-displaced scaphoid waist fractures.

**First scan**: `HOLD_OR_REJECT`. Surgery vs cast (casts pooled) is crowded:
4 ongoing overlapping PROSPERO protocols (CRD420261445169, CRD420261324973, CRD42025639484, CRD42024524604)
and 4 SR/MA on PubMed since 2023-12 (PMID 42226878, 41983461, 41267607, 40321365).
The only NMA on PubMed is from 2011 (PMID 22036276; surgery vs non-surgery only, before SWIFFT).

**Decision (user, 2026-12-19)**: re-scope to a network meta-analysis whose nodes separate cast types:
thumb spica (below-elbow) / thumb-free below-elbow (Colles-type) / above-elbow cast / percutaneous or
minimally invasive screw fixation. Novelty: no registered or published review models cast types as separate
treatments alongside surgery.

**Adjudications** (each full PROSPERO record read as a rendered page; PubMed abstracts read): all 11 PROSPERO
records and 4 PubMed reviews judged `different`. Every one pools casts into a single conservative arm, uses
pairwise or narrative synthesis, or has no cast arm. Reasons per ID are in `competitor-scan-candidates.yaml`.

**Second scan**: `PENDING_REVIEW`. Registry and review overlaps cleared; manual gates
`connected_rct_network` and `transitivity` are still open.

**Preliminary network check (abstracts only, not formal screening)**:
- screw vs cast RCTs: PMID 11315775, 11386765, 16203878, 18160502, 18519309, 11284571, 32771106 (SWIFFT)
- cast vs cast RCTs: 1894676 (thumb vs no thumb), 24582846 (thumb vs no thumb), 2925707 (short vs long
  thumb spica), 10068011 (wrist flexion vs extension), 11697692 (focused rigidity casting)
- Suspected (not confirmed) fractures, e.g. PMID 3361212, are out of scope.
- Likely sparse network; the cast nodes may rest on 1–2 trials each. Wrist position (flexion/extension) and
  cast material are probably not separate nodes; decide at protocol stage.
- Transitivity: populations look similar (adults, acute, non-displaced or ≤2 mm waist fractures). Effect
  modifiers to check: displacement definition, CT- vs radiograph-confirmed union, cast duration, era (1988–2020).
  To be confirmed after screening (Stage 03b analysis-type gate).

**Gates (user, 2026-12-19)**: `connected_rct_network: true`, `transitivity: true` (preliminary, abstract-level;
transitivity re-checked at Stage 03b). **Third scan: `GO`** — competitor scan clean and all manual gates passed.

## 2026-12-19 — Feasibility

Feasibility 10/16 (RECONSIDER). User chose **REVISE**: population widened to non-displaced or minimally displaced
scaphoid fractures of any location (waist = main subgroup), quasi-RCTs allowed (sensitivity analysis).
Competitor scan re-run with the wider title/population: **GO**. Mini re-assessment: 9/16 (population less
uniform; +Alho 1975 quasi-RCT, Arora 2007 to check). Decision on how to proceed pending.
