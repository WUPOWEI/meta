# Search Plan

## Databases

| Database | Priority | Access in this pipeline |
|---|---|---|
| PubMed/MEDLINE | Mandatory | E-utilities (`PUBMED_API_KEY`) |
| Scopus | Mandatory | Elsevier API (`SCOPUS_API_KEY`) |
| Cochrane CENTRAL | Recommended | Manual search by the user, export RIS → `02_search/round-01/` |
| ClinicalTrials.gov, WHO ICTRP | Supplementary | Unpublished / ongoing trials |
| Embase | Optional | Only if an Embase API entitlement is available |

Chinese databases (CNKI, Wanfang) were considered and not added (user decision 2026-12-19); stated as a limitation.

## Filters
- **Date**: inception to search date (no limit)
- **Language**: none (non-English full texts translated)
- **Design**: RCT / quasi-RCT terms below; no publication-type limit in Scopus

## PubMed search string (tested 2026-12-19: 316 records; finds all 14 known trials)

```
("Scaphoid Bone"[Mesh] OR scaphoid*[tiab] OR "carpal navicular"[tiab] OR "navicular bone of the hand"[tiab])
AND ("Fractures, Bone"[Mesh] OR fractur*[tiab])
AND ("Casts, Surgical"[Mesh] OR "Immobilization"[Mesh] OR "Splints"[Mesh] OR "Fracture Fixation, Internal"[Mesh] OR "Bone Screws"[Mesh] OR cast[tiab] OR casts[tiab] OR casting[tiab] OR plaster*[tiab] OR immobili*[tiab] OR spica[tiab] OR splint*[tiab] OR brace*[tiab] OR orthos*[tiab] OR conservative*[tiab] OR nonoperative*[tiab] OR "non-operative"[tiab] OR nonsurgical[tiab] OR "non-surgical"[tiab] OR screw*[tiab] OR fixation[tiab] OR osteosynthes*[tiab] OR percutaneous[tiab] OR operative*[tiab] OR surgical*[tiab] OR surgery[tiab])
AND ("Randomized Controlled Trial"[pt] OR "Controlled Clinical Trial"[pt] OR randomi*[tiab] OR randomly[tiab] OR "quasi-random*"[tiab] OR alternat*[tiab] OR allocat*[tiab] OR trial[ti] OR "prospective comparative"[tiab])
NOT (animals[mh] NOT humans[mh])
```

## Scopus search string

```
TITLE-ABS-KEY ( scaphoid* OR "carpal navicular" )
AND TITLE-ABS-KEY ( fractur* )
AND TITLE-ABS-KEY ( cast OR casts OR casting OR plaster* OR immobili* OR spica OR splint* OR brace* OR orthos*
  OR conservative* OR nonoperative* OR "non-operative" OR nonsurgical OR "non-surgical" OR screw* OR fixation
  OR osteosynthes* OR percutaneous OR operative* OR surgical* OR surgery )
AND TITLE-ABS-KEY ( randomi* OR randomly OR "quasi-random*" OR alternat* OR allocat* OR trial OR "prospective comparative" )

```

## Known trials (recall check — every one must be in the merged result)

| PMID | Trial |
|---|---|
| 32771106 | SWIFFT 2020 (and 5-year reports 41475372, 41475366, 41916572) |
| 25913660 | Clementson 2015 |
| 24582846 | Buijze 2014 |
| 18519309 | Vinnars 2008 (cost report 17966028) |
| 18160502 | McQueen 2008 |
| 17004075 | Arora 2007 (allocation method to confirm) |
| 16203878 | Dias 2005 (follow-up 18591600) |
| 11315775 | Bond 2001 |
| 11386765 | Adolfsson 2001 |
| 11284571 | Saedén 2001 |
| 10068011 | Hambidge 1999 (within-node; expected exclusion) |
| 1894676 | Clay 1991 |
| 2925707 | Gellman 1989 |
| 1199711 | Alho 1975 (quasi-RCT) |

## Search rounds
- **Round 01**: PubMed + Scopus (+ CENTRAL export if supplied)
- **Round 02**: trial registries (ClinicalTrials.gov, ICTRP)
- **Round 03**: reference lists of included trials and of the pairwise reviews in `decision-log.md`
- **Round 04**: forward citation tracking of key trials (SWIFFT, Buijze, Clay)

## Expected yield
About 600–800 records before deduplication; 12–16 included trials.
