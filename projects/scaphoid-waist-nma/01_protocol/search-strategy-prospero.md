---
title: "Search strategy"
subtitle: "Cast types and screw fixation for acute non-displaced or minimally displaced scaphoid fractures in adults: a systematic review and network meta-analysis"
date: "Version 1.0 — 19 December 2026"
---

## Sources and limits

| Source | Interface | Limits |
|---|---|---|
| MEDLINE | PubMed | inception to search date; no language limit |
| Scopus | Elsevier | inception to search date; no language limit |
| Cochrane CENTRAL | Cochrane Library | inception to search date |
| ClinicalTrials.gov | clinicaltrials.gov | all records |
| WHO ICTRP | trialsearch.who.int | all records |

Other methods: reference lists of included trials and of previous systematic reviews; forward citation tracking
of key trials. Searches will be re-run before the final analysis.

## MEDLINE (PubMed)

Piloted 19 December 2026: 316 records; retrieves all 14 known eligible or potentially eligible trials.

```
("Scaphoid Bone"[Mesh] OR scaphoid*[tiab] OR "carpal navicular"[tiab] OR "navicular bone of the hand"[tiab])
AND ("Fractures, Bone"[Mesh] OR fractur*[tiab])
AND ("Casts, Surgical"[Mesh] OR "Immobilization"[Mesh] OR "Splints"[Mesh] OR "Fracture Fixation, Internal"[Mesh] OR "Bone Screws"[Mesh] OR cast[tiab] OR casts[tiab] OR casting[tiab] OR plaster*[tiab] OR immobili*[tiab] OR spica[tiab] OR splint*[tiab] OR brace*[tiab] OR orthos*[tiab] OR conservative*[tiab] OR nonoperative*[tiab] OR "non-operative"[tiab] OR nonsurgical[tiab] OR "non-surgical"[tiab] OR screw*[tiab] OR fixation[tiab] OR osteosynthes*[tiab] OR percutaneous[tiab] OR operative*[tiab] OR surgical*[tiab] OR surgery[tiab])
AND ("Randomized Controlled Trial"[pt] OR "Controlled Clinical Trial"[pt] OR randomi*[tiab] OR randomly[tiab] OR "quasi-random*"[tiab] OR alternat*[tiab] OR allocat*[tiab] OR trial[ti] OR "prospective comparative"[tiab])
NOT (animals[mh] NOT humans[mh])
```

## Scopus

```
TITLE-ABS-KEY ( scaphoid* OR "carpal navicular" )
AND TITLE-ABS-KEY ( fractur* )
AND TITLE-ABS-KEY ( cast OR casts OR casting OR plaster* OR immobili* OR spica
  OR splint* OR brace* OR orthos* OR conservative* OR nonoperative*
  OR "non-operative" OR nonsurgical OR "non-surgical" OR screw* OR fixation
  OR osteosynthes* OR percutaneous OR operative* OR surgical* OR surgery )
AND TITLE-ABS-KEY ( randomi* OR randomly OR "quasi-random*" OR alternat*
  OR allocat* OR trial OR "prospective comparative" )
```

## Cochrane CENTRAL (Cochrane Library, Trials tab)

```
#1  MeSH descriptor: [Scaphoid Bone] explode all trees
#2  (scaphoid* OR "carpal navicular"):ti,ab,kw
#3  #1 OR #2
#4  MeSH descriptor: [Fractures, Bone] explode all trees
#5  fractur*:ti,ab,kw
#6  #4 OR #5
#7  #3 AND #6
```

## Trial registries

- ClinicalTrials.gov: Condition "scaphoid fracture"; all studies, all statuses.
- WHO ICTRP: "scaphoid" (basic search), all recruitment statuses.

## Search record

For each source: date run, number of records, export file. Records from all sources are merged and deduplicated
before screening; the PRISMA 2020 flow diagram reports the numbers from each source.
