# Outcomes

## Primary
**Nonunion** — no bridging bone across the fracture at the trial's final radiographic assessment (CT or radiograph,
as defined by the trial), or a fracture that needed surgery for nonunion. Treatment-policy estimand: a fracture
fixed early because of delayed or confirmed nonunion in a cast arm counts as nonunion in that arm.
Effect: odds ratio (arm-level binomial NMA, handles zero-event arms); presented also as RR and risk difference per
1,000 against the reference arm (A, below-elbow thumb spica).

## Secondary
| Outcome | Measure | Time point | Notes |
|---|---|---|---|
| Function (PRWE > DASH > PEM > Mayo > other) | SMD (MD on PRWE where possible) | 52 weeks (windows: 12, 26, 52 weeks; long-term ≥79 weeks) | MID 6 PRWE points / SMD 0.5 |
| Time to radiographic union | MD, weeks | trial-defined | skewed data noted |
| Return to work | MD, weeks | — | manual vs non-manual noted |
| Grip strength | MD, % of uninjured side | 12 and 52 weeks | |
| Delayed union / change of treatment | OR | 12 weeks | |
| Complications: any; serious (reoperation, infection, CRPS, nerve injury, hardware); cast-related | OR | whole follow-up | harms |

## Data handling
- Medians and ranges/IQR converted to mean and SD (Wan 2014 / Luo 2018 methods); skewness flagged.
- Function scores: higher = worse for PRWE/DASH/PEM; Mayo reversed so all point the same way.
- Long-term follow-ups (e.g. SWIFFT 5 years, Vinnars 10 years, Saedén 12 years) analysed in the `long` window.
