# PROSPERO Registration Draft — scaphoid-waist-nma

Copy each section into the PROSPERO form (https://www.crd.york.ac.uk/prospero/). Fields marked **[you]** need
your own details. Register **before** the Stage 02 search starts, then put the CRD number into
`01_protocol/pico.yaml` → `registration`.

## Review title
Cast types and screw fixation for acute non-displaced or minimally displaced scaphoid fractures in adults:
a systematic review and network meta-analysis of randomised controlled trials

(中文：成人急性無移位或輕微移位舟狀骨骨折之石膏固定方式與螺釘固定比較：隨機對照試驗之系統性回顧與網狀統合分析)

## Anticipated start / completion
- Start: [date you submit]
- Completion: about 6 months after start **[you: adjust]**

## Stage of review at registration
Preliminary searches done; formal searching, screening, extraction and analysis not started.

## Named contact, team, affiliation, funding, conflicts of interest
**[you]** — name, email, institution, country, ORCID of each reviewer (at least two screeners), funding source
(or "none"), conflicts of interest (or "none known").

## Review question
In adults with an acute non-displaced or minimally displaced (≤2 mm) scaphoid fracture, what are the comparative
effects of below-elbow thumb spica cast, below-elbow thumb-free cast, above-elbow cast and screw fixation on
nonunion, function, time to union, return to work, grip strength and complications?

## Searches
PubMed/MEDLINE and Scopus from inception, Cochrane CENTRAL, ClinicalTrials.gov and WHO ICTRP; reference lists of
included trials and of previous systematic reviews; forward citation tracking of key trials. No language or date
restrictions. Searches will be re-run before the final analysis.

## URL to search strategy
Full PubMed and Scopus strings will be uploaded as a PDF (from `01_protocol/search-plan.md`).

## Condition or domain being studied
Acute scaphoid fracture, non-displaced or displaced ≤2 mm, any location within the scaphoid.

## Participants / population
Inclusion: adults (≥16 years) with an acute scaphoid fracture (treatment started within 3 weeks of injury)
confirmed on radiographs, CT or MRI, non-displaced or displaced ≤2 mm.
Exclusion: suspected fractures without confirmation; displacement >2 mm; established nonunion; perilunate
fracture-dislocations or multiple carpal fractures; trials in children only.

## Intervention(s), exposure(s)
Network nodes:
(A) below-elbow cast including the thumb (thumb spica / scaphoid cast);
(B) below-elbow cast leaving the thumb free (Colles-type / forearm gauntlet);
(C) above-elbow cast (long-arm or Munster), with or without the thumb;
(D) screw fixation (percutaneous, minimally invasive, arthroscopic-assisted or open headless compression screw).
Wrist position and cast material are variants within a node.

## Comparator(s) / control
Any other node. Reference treatment: (A) below-elbow thumb spica cast.

## Types of study to be included
Parallel-group randomised controlled trials. Quasi-randomised trials (alternation, date of birth, record number)
are included in a sensitivity analysis only. Non-randomised studies are excluded.

## Context
Any clinical setting (emergency department, fracture clinic, hand surgery service), any country.

## Main outcome(s)
Nonunion at the trial's final radiographic assessment (CT or radiographs as defined by the trial); fractures
fixed because of delayed or confirmed nonunion count as nonunion in the arm they were randomised to
(treatment-policy estimand). Measure: odds ratio from an arm-level binomial model; also risk ratio and risk
difference per 1,000.

## Additional outcome(s)
Patient-reported wrist function (PRWE preferred; else DASH, PEM, Mayo) at 52 weeks (also 12 and 26 weeks and
long-term ≥79 weeks), as SMD (MD on PRWE where possible; minimal important difference 6 PRWE points / SMD 0.5);
time to radiographic union (MD, weeks); return to work (MD, weeks); grip strength (MD, % of uninjured side);
delayed union or change of treatment; complications (any, serious, cast-related).

## Data extraction (selection and coding)
Two reviewers independently screen titles/abstracts and full texts; disagreements resolved by discussion or a
third reviewer; agreement reported as Cohen's kappa. Two reviewers independently extract trial characteristics,
cast type and duration, fixation technique, fracture location and displacement, union imaging method, and outcome
data, using a piloted form. Authors are contacted for missing cast type or outcome data. Large language model
tools may assist screening and extraction; every AI-assisted decision is checked by a human reviewer and its use
is reported.

## Risk of bias (quality) assessment
Cochrane RoB 2 for each outcome, by two reviewers independently. Risk of bias due to missing evidence in the
network assessed with ROB-MEN.

## Strategy for data synthesis
Bayesian random-effects network meta-analysis (R, gemtc/JAGS) with an arm-level binomial-logit model for nonunion
(handles zero-event arms) and normal-identity models for continuous outcomes; vague priors with a sensitivity
analysis on the heterogeneity prior; frequentist NMA (netmeta) as sensitivity analysis. Consistency checked by
node-splitting and design-by-treatment interaction; transitivity assessed by comparing effect modifiers across
comparisons. Results reported as effects versus the reference node with 95% credible intervals and absolute
effects per 1,000; conclusions use the GRADE minimally contextualised approach rather than rankings alone.
Certainty of evidence rated with CINeMA. If the network is disconnected or transitivity is implausible, pairwise
random-effects meta-analyses will be reported instead.

## Analysis of subgroups or subsets
Fracture location (waist only vs mixed); displacement (non-displaced vs including 1–2 mm). Sensitivity analyses:
excluding quasi-randomised trials; excluding high risk of bias; waist fractures only; node D restricted to
percutaneous/minimally invasive fixation; excluding trials with inferred cast type; CT-confirmed union only;
fixed- vs random-effects.

## Type and method of review
Network meta-analysis; systematic review; intervention.

## Language
English.

## Country
**[you]**

## Dissemination plans
Peer-reviewed journal publication; data and analysis code shared openly.

## Keywords
scaphoid fracture; cast immobilisation; thumb spica; screw fixation; network meta-analysis
