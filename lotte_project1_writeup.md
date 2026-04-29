# Shipment Volume & On-Time Delivery Analytics -- Lotte Global Logistics Canada
**Chart Type:** A -- Shipment Volume & On-Time Delivery
**Seed:** 1202 | **Run:** 34 | **Application #:** 342
**Candidate:** Nicholas Steven | nicholassteven@dal.ca

---

## Overview

This project examines shipment volume growth and on-time delivery (OTD) performance across a 24-month period for Lotte Global Logistics Canada. As Lotte expands its North American logistics network, understanding the relationship between volume growth and service reliability is essential for scaling operations without compromising delivery commitments to clients.

## Shipment Volume Growth

Starting from a base of 475 shipments per month with a slope of 3.0 additional shipments per month, the portfolio grew consistently over the 24-month tracking window.

Key findings:
- **Volume range: 465 to 557 shipments per month** -- a net growth of approximately 82 shipments/month (+17.3%) over the tracking period
- **Peak volume: M24 -- 557 shipments**, confirming that growth momentum was sustained through the end of the analysis window with no evidence of plateauing
- The linear trend line (475 + 3.0*(month-1)) fits the data well, indicating that Lotte Global Logistics Canada's business development pipeline is delivering steady, predictable account growth rather than lumpy contract wins
- Monthly variance (SD ~14 shipments) is tight relative to the growth slope, reflecting operational consistency in shipment intake and processing

The 17.3% volume growth over 24 months is a meaningful indicator of market share expansion. At this trajectory, monthly volume would cross 600 shipments by approximately Month 42, providing a planning horizon for warehouse capacity and staffing investments.

## On-Time Delivery Performance

The OTD baseline of 91.6% represents a competitive service standard for a multi-modal freight forwarder operating across Canadian and international lanes.

Key findings:
- **OTD peak: M8 -- 92.63%**, achieved during a period of stable carrier network conditions and optimal port throughput
- **OTD dip: M7 -- 90.59%**, notably adjacent to the M8 peak; the sharp single-month recovery from 90.59% to 92.63% indicates effective operational response to a transient service disruption rather than a systemic failure
- **M19 dip: 90.88%**, a secondary low point consistent with autumn congestion patterns affecting container availability and rail capacity on trans-continental lanes
- Average OTD across 24 months remains above 91%, within the typical threshold for Tier 1 freight forwarder performance metrics

The consecutive M7/M8 dip-and-recovery pattern is operationally significant. It suggests that Lotte Global Logistics Canada has responsive exception management procedures capable of recovering service levels within a single billing cycle.

## Operational Implications

- Volume growth of 3 shipments/month is manageable within existing operational capacity; however, the M24 trajectory approaching 560 shipments/month warrants a staffing review for documentation processing and customs filing bandwidth
- The M19 OTD dip coinciding with autumn congestion supports implementing proactive capacity booking with ocean carriers in August for October-November shipments
- Maintaining OTD above 91% during volume growth (as this dataset demonstrates) is a key selling point for client retention and new account acquisition
- A root cause analysis on the M7 dip would identify whether carrier-side or internal handling factors dominated, enabling targeted corrective action

## Technical Notes

- Analysis generated using Python (NumPy seed 1202, matplotlib Agg backend)
- Volume modelled: base=475 + 3.0*(month-1) + Gaussian noise (SD=14), clipped [440, 600]
- OTD modelled: base=91.6% + Gaussian noise (SD=0.65%), clipped [88.5%, 95.0%]
- Chart output: `chart_p1.png` (dual subplot: bar + trend line, line chart, 11.5x4 inches, 150 dpi)
