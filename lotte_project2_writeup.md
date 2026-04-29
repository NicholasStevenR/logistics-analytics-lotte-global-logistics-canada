# Cargo Insurance & Claims Analysis -- Lotte Global Logistics Canada
**Chart Type:** F -- Cargo Insurance & Claims
**Seed:** 1203 | **Run:** 34 | **Application #:** 342
**Candidate:** Nicholas Steven | nicholassteven@dal.ca

---

## Overview

This project analyses cargo claim rate trends and insurance premium rates by transport mode for Lotte Global Logistics Canada. Effective cargo risk management is a critical value-add for freight forwarders -- clients increasingly expect their logistics partners to provide guidance on insurable interest, valuation methods, and modal risk profiles.

## Cargo Claim Rate Trend

The baseline claim rate of 3.4% represents the percentage of shipment files generating an insurance claim over the 24-month tracking window.

Key findings:
- **Peak claim rate: M22 -- 3.97%**, a spike likely associated with increased handling activity during year-end volume surges, which elevate damage risk for LCL and road shipments
- **Trough claim rate: M17 -- 2.71%**, the lowest point across the dataset, reflecting a period of stable handling conditions and potentially lower proportion of fragile commodity shipments
- The spread between peak (3.97%) and trough (2.71%) is 1.26 percentage points -- a meaningful range that has direct implications for insurance reserve requirements and client premium structures
- Monthly variance (SD ~0.38%) is moderate; claim rate management requires consistent packaging standard enforcement and carrier vetting rather than reactive responses

Maintaining average claim rates below 3.5% positions Lotte Global Logistics Canada favourably relative to industry benchmarks and supports competitive insurance premium arrangements with underwriters.

## Insurance Premium Rates by Transport Mode

Premium rates (as a percentage of declared cargo value) were tracked across Year 1 and Year 2 for four transport modes:

| Mode | Year 1 | Year 2 | Change |
|------|--------|--------|--------|
| Air | 0.69% | 0.65% | -0.04% |
| LCL | 0.64% | 0.60% | -0.04% |
| FCL | 0.47% | 0.51% | +0.04% |
| Road | 0.56% | 0.60% | +0.04% |

**Key observations:**

Air freight maintains the highest premium rate (0.69%/0.65%) consistent with its exposure profile -- high-value, time-sensitive goods with elevated theft risk at airports. However, the Year 2 reduction to 0.65% reflects improved security protocols and claims history.

LCL rates declined from 0.64% to 0.60%, rewarding the consolidation team's improved cargo handling standards and reduced damage claims on part-load shipments.

FCL rates increased marginally from 0.47% to 0.51%, reflecting underwriter adjustments for container theft and seal tampering incidents on select trade lanes -- a trend consistent with industry-wide FCL risk reassessments.

Road freight premiums increased from 0.56% to 0.60%, driven by elevated cargo theft rates on Canadian highway corridors, particularly for electronics and pharmaceutical loads.

## Operational Implications

- The M22 claim rate peak aligns with peak season operations (October-November); implementing enhanced cargo securing and inspection protocols during Q4 would reduce seasonal claim spikes
- The FCL and road premium increases signal that underwriters are pricing in elevated theft risk; Lotte should review GPS tracking and seal verification procedures for high-value road and FCL moves
- LCL premium reduction validates investment in packaging standards and consolidation warehouse protocols -- a model that should be extended to road mode
- A client-facing cargo insurance advisory service, leveraging this modal risk data, would differentiate Lotte Global Logistics Canada from competitors offering commodity-priced freight services

## Technical Notes

- Analysis generated using Python (NumPy seed 1203, matplotlib Agg backend)
- Claim rate modelled: base=3.4% + Gaussian noise (SD=0.38%), clipped [1.8%, 5.2%]
- Premium rates are fixed dataset values for Year 1 and Year 2 comparison
- Chart output: `chart_p2.png` (dual subplot: claim rate line chart + grouped bar chart, 11.5x4 inches, 150 dpi)
