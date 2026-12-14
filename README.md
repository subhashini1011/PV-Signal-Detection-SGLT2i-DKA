# Pharmacovigilance Signal Detection: SGLT2 Inhibitors and Diabetic Ketoacidosis (FAERS)

A disproportionality analysis of the FDA Adverse Event Reporting System (FAERS) testing whether diabetic ketoacidosis (DKA) is reported more often with empagliflozin, an SGLT2 inhibitor, than expected, whether the signal survives adjustment for confounding by indication, and whether it is shared by dapagliflozin and canagliflozin.

**Author:** Subhashini Singh, Pharm.D.
**Data cut:** openFDA, accessed 9 December 2026

---

## Key findings

| Comparison | PRR | ROR (95% CI) | Signal? |
|---|---|---|---|
| Empagliflozin vs all other FAERS drugs | 59.85 | 63.38 (61.26–65.57) | Yes |
| Empagliflozin vs sitagliptin (active comparator) | 6.61 | 6.95 (6.44–7.49) | Yes |
| Empagliflozin only vs sitagliptin only (overlap excluded) | 8.62 | 9.08 (8.33–9.90) | Yes |

- A strong DKA signal is detected for empagliflozin, consistent with the 2015 FDA safety communication and label update for SGLT2 inhibitors.
- The ratio falls from **63 to 7** when the comparator is another diabetes drug, showing how much **confounding by indication** inflates results against an all-drug background.
- The signal **strengthens (ROR 9.08)** when reports listing both drugs are excluded, because those combination reports had a DKA rate close to empagliflozin's.
- **69% of sitagliptin's DKA reports also involved an SGLT2 inhibitor.** Against a clean comparator (sitagliptin with no SGLT2 inhibitor), the empagliflozin ROR is **20.46 (18.02–23.25)**.
- **Class effect:** dapagliflozin and canagliflozin also show a signal in every analysis. Differences in size reflect indications, market timing and reporting, not differences in risk.

### Class comparison (ROR, 95% CI)

| Drug | vs sitagliptin | Overlap excluded | Clean comparator |
|---|---|---|---|
| Canagliflozin | 14.78 (13.68–15.97) | 20.82 (19.02–22.79) | 43.34 (38.11–49.29) |
| Empagliflozin | 6.95 (6.44–7.49) | 9.08 (8.33–9.90) | 20.46 (18.02–23.25) |
| Dapagliflozin | 3.38 (3.11–3.67) | 3.69 (3.38–4.03) | 9.81 (8.59–11.20) |

![Forest plot](Forest_Plot_SGLT2i_DKA.png)

---

## Repository contents

| File | What it is |
|---|---|
| `Signal_Assessment_Report_Empagliflozin_DKA.pdf` | Full signal assessment report: background, methods, results, discussion, limitations |
| `PV_Signal_Empagliflozin_DKA.xlsx` | Calculator workbook. Sheet 1: 2×2 table vs all drugs. Sheet 2: active comparator and sensitivity analysis. Sheet 3: class comparison, clean comparator and forest plot. All results are live formulas from the raw counts (yellow cells). |
| `Forest_Plot_SGLT2i_DKA.png` | Forest plot of the three sitagliptin-based comparisons for all three drugs |
| `README.md` | This file |

---

## Methods

**Data source.** Public [openFDA drug adverse event API](https://open.fda.gov/apis/drug/event/) (FAERS). Counts are numbers of reports (`meta.results.total`).

**Case definition.**
- Drug: `patient.drug.openfda.generic_name` (suspect or concomitant)
- Event: MedDRA Preferred Term *Diabetic ketoacidosis* (`patient.reaction.reactionmeddrapt.exact`)

**2×2 table**

|  | DKA | Other events |
|---|---|---|
| Drug of interest | a | b |
| Comparator | c | d |

**Measures**
- PRR = [a/(a+b)] ÷ [c/(c+d)]
- ROR = (a×d) ÷ (b×c); 95% CI = exp(ln ROR ± 1.96 × √(1/a + 1/b + 1/c + 1/d))
- χ² = N(ad − bc)² ÷ [(a+b)(c+d)(a+c)(b+d)]

**Signal criteria.** Evans criteria (PRR ≥ 2, χ² ≥ 4, a ≥ 3) or lower 95% CI of ROR > 1 with a ≥ 3.

---

## Raw counts (9 Dec 2026)

| Query | Reports |
|---|---|
| Empagliflozin + DKA | 4,231 |
| All empagliflozin | 74,862 |
| DKA, any drug | 24,042 |
| All FAERS reports | 21,054,159 |
| Sitagliptin + DKA | 816 |
| All sitagliptin | 95,424 |
| Empagliflozin AND sitagliptin | 4,073 |
| Empagliflozin AND sitagliptin + DKA | 215 |
| Dapagliflozin + DKA / all dapagliflozin | 1,807 / 63,809 |
| Dapagliflozin AND sitagliptin (+ DKA) | 2,812 (98) |
| Canagliflozin + DKA / all canagliflozin | 3,526 / 31,178 |
| Canagliflozin AND sitagliptin (+ DKA) | 2,173 (249) |
| Sitagliptin AND any SGLT2 inhibitor (+ DKA) | 9,088 (563) |

---

## How to reproduce

Paste each URL into a browser and read `meta.results.total`. Enter the numbers in the yellow cells of the workbook; every result recalculates.

```
# Empagliflozin + DKA
https://api.fda.gov/drug/event.json?search=patient.drug.openfda.generic_name:"empagliflozin"+AND+patient.reaction.reactionmeddrapt.exact:"DIABETIC+KETOACIDOSIS"&limit=1

# All empagliflozin
https://api.fda.gov/drug/event.json?search=patient.drug.openfda.generic_name:"empagliflozin"&limit=1

# DKA, any drug
https://api.fda.gov/drug/event.json?search=patient.reaction.reactionmeddrapt.exact:"DIABETIC+KETOACIDOSIS"&limit=1

# All FAERS reports
https://api.fda.gov/drug/event.json?limit=1

# Sitagliptin + DKA
https://api.fda.gov/drug/event.json?search=patient.drug.openfda.generic_name:"sitagliptin"+AND+patient.reaction.reactionmeddrapt.exact:"DIABETIC+KETOACIDOSIS"&limit=1

# All sitagliptin
https://api.fda.gov/drug/event.json?search=patient.drug.openfda.generic_name:"sitagliptin"&limit=1

# Both drugs
https://api.fda.gov/drug/event.json?search=patient.drug.openfda.generic_name:"empagliflozin"+AND+patient.drug.openfda.generic_name:"sitagliptin"&limit=1

# Both drugs + DKA
https://api.fda.gov/drug/event.json?search=patient.drug.openfda.generic_name:"empagliflozin"+AND+patient.drug.openfda.generic_name:"sitagliptin"+AND+patient.reaction.reactionmeddrapt.exact:"DIABETIC+KETOACIDOSIS"&limit=1
```

For dapagliflozin and canagliflozin, swap the drug name in the empagliflozin queries. The clean-comparator query groups SGLT2 inhibitors with OR (a space between terms):

```
https://api.fda.gov/drug/event.json?search=patient.drug.openfda.generic_name:"sitagliptin"+AND+(patient.drug.openfda.generic_name:"empagliflozin"+patient.drug.openfda.generic_name:"dapagliflozin"+patient.drug.openfda.generic_name:"canagliflozin"+patient.drug.openfda.generic_name:"ertugliflozin"+patient.drug.openfda.generic_name:"bexagliflozin")&limit=1
```

Add `+AND+patient.reaction.reactionmeddrapt.exact:"DIABETIC+KETOACIDOSIS"` before `&limit=1` for the DKA count.

FAERS is updated quarterly, so counts pulled on a later date will differ slightly.

---

## Limitations

- Disproportionality measures reporting patterns, not risk; it cannot prove causation.
- Under-reporting, and stimulated (notoriety) reporting after the 2015 FDA warnings.
- Duplicate reports not removed; drug matching includes concomitant use.
- Only one MedDRA Preferred Term searched; related ketoacidosis terms not included.
- Channelling bias: sitagliptin users without an SGLT2 inhibitor may have milder diabetes.
- Disproportionality cannot rank drugs by risk.
- No adjustment for age, sex, insulin use or reporting year.

## Possible extensions

- Restrict to suspect-drug reports (`drugcharacterization:1`)
- Add related MedDRA terms (Ketoacidosis, Euglycaemic diabetic ketoacidosis)
- Time-trend analysis of reports before and after 2015 (notoriety bias)
- Case-level analysis of raw FAERS quarterly files in R or Python, with de-duplication

---

## References

1. US FDA. [FDA revises labels of SGLT2 inhibitors for diabetes to include warnings about too much acid in the blood and serious urinary tract infections](https://www.fda.gov/drugs/drug-safety-and-availability/fda-revises-labels-sglt2-inhibitors-diabetes-include-warnings-about-too-much-acid-blood-and-serious). Drug Safety Communication, 4 Dec 2015.
2. US FDA. [openFDA drug adverse event API](https://open.fda.gov/apis/drug/event/).
3. Evans SJW, Waller PC, Davis S. Use of proportional reporting ratios (PRRs) for signal generation from spontaneous adverse drug reaction reports. *Pharmacoepidemiol Drug Saf.* 2001;10(6):483–486.

---

*This is an educational portfolio project using public data. It is not a regulatory assessment and not medical advice.*
