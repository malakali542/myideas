# MVP Definition: NutriTrace

**Phase:** 6 — Product
**Project:** nutritrace
**Date:** 2026-04-09

---

## Core Hypothesis

> Ontario conservation authorities will pay $25K-$100K/year for continuous, field-level nutrient runoff monitoring that captures storm events PWQMN misses — if the model is peer-reviewed, the output is formatted for MECP compliance, and the vendor is credibly backed by academic validation.

This hypothesis has three testable components:
1. **Willingness to pay** — CAs will allocate discretionary budget post-2024 mandate refocus
2. **Model credibility threshold** — Guelph peer review + Elora calibration is sufficient to clear the "mistrust of models" objection
3. **Output adequacy** — reports formatted to MECP standards satisfy the compliance reporting job without further manual work

All three must be true for the CA beachhead to work. The MVP tests all three simultaneously.

---

## MVP Scope

The MVP is a **deployable monitoring service** for 2-3 Ontario CA watersheds. It is not a self-serve platform, a mobile app, or a farmer-facing tool.

### Must-Have Features (MVP v1)

**1. Predictive runoff model — deployed**
- University of Guelph model running on cloud infrastructure
- Inputs: farm parcel boundaries, NMP data (soil type, crop, application history), historical weather, elevation/drainage
- Outputs: daily N, P, K runoff estimates at field level
- Calibrated to specific Ontario watershed (initial: Thames or Grand River)
- Confidence interval attached to every output

**2. Storm event detection and capture**
- Automated detection of runoff threshold exceedance events
- Storm event report generated automatically within 24 hours of event
- Event log with timestamped records for all storm-period outputs
- This is the core differentiator from PWQMN; it must work reliably

**3. Compliance-grade reporting**
- CA report template: formatted to MECP provincial data submission standards
- Monthly summary report + annual watershed summary
- Report includes: model methodology summary, calibration data reference, confidence intervals, comparison to PWQMN baseline where available
- Export: PDF (board-ready) + structured data file (MECP submission format)
- Food brand report template: Scope 3 attribution table by supplier, suitable for ESG disclosure (Phase 1 food brand pilots)

**4. Data ingestion pipeline**
- Accepts farm management data in standard formats (Ontario NMP forms, CSV, OMAFRA AgriSuite export)
- Weather data: automated pull from Environment Canada / ECCC API
- Watershed boundary data: GIS integration with Ontario watershed layers
- Data refresh: daily automatic

**5. Client portal (read-only, minimal)**
- CA Water Resources Manager can log in and view current watershed status
- Download monthly and annual reports
- View storm event log
- No complex dashboards — one screen, current P/N/K load estimate, storm event flag, last report download
- This is NOT a data exploration tool; it's a report access tool

**6. Data governance framework**
- Farmer data stored separately from CA-facing outputs by default
- Farmer consent protocol: what data is shared with whom and under what conditions
- Data portability: client data exportable in full at any time
- Anonymization: field-level data anonymized to watershed-zone level for CA reporting (individual farm not identified without consent)

---

### Nice-to-Have (v1.1 — post-first-contract)

- Farmer-facing portal: individual farm field reports (visible to farmer only by default)
- Predictive alerts: notify CA staff when high runoff risk is forecast before the event (vs. capturing after)
- Multi-watershed dashboard for CAs managing multiple sub-watersheds
- PWQMN data integration: overlay model outputs with existing PWQMN historical records
- Agronomist API: data access for consulting firm channel partners

---

### Explicitly Out of Scope (MVP)

| Out of scope | Rationale |
|-------------|-----------|
| Mobile app | Buyers are desktop; procurement decision requires PDF report, not mobile alert |
| Farmer-facing marketing or sales | Anti-persona; reach via CA mandate or food brand program |
| Carbon / GHG output | Regrow/Indigo territory; adds scope; distracts from water quality compliance use case |
| Hardware sensors | Business model is software + model; avoid hardware capex risk |
| Real-time (second-by-second) monitoring | Model produces daily estimates; "real-time" is technically wrong and overpromises |
| US market features | Ontario-first; NPDES compliance output for Ohio is Phase 2 |
| Self-serve onboarding | Each CA requires calibration; cannot be automated at MVP stage |
| Public-facing watershed data explorer | Premature; data governance implications before commercial relationships are established |

---

## Success Criteria

The MVP succeeds if, within 12 months of first deployment:

| Criterion | Threshold | Why |
|-----------|-----------|-----|
| CA pilot contracts signed | 2-3 | Validates willingness to pay; provides reference |
| Model accuracy vs. field samples | Within 10-15% of PWQMN lab results | Regulatory credibility threshold for MECP acceptance |
| Storm event capture rate | >90% of qualifying events captured within 24hrs | Core differentiator must work reliably |
| CA report acceptance by MECP | 0 rejections for data format compliance | If MECP rejects the format, the compliance value prop fails |
| CA renewal intention at month 9 | >75% indicating intent to renew | Revenue predictability threshold for seed fundraise |
| Food brand pilot inquiry | 1+ inbound from CA referral | Validates second channel is real |

---

## Build vs. Deploy Decision

**The model already exists.** This is not a typical startup where the technology must be invented. The University of Guelph model is peer-reviewed and calibrated. The MVP decision is a **deployment and packaging** decision:

| Component | Build from scratch? | Approach |
|-----------|-------------------|----------|
| Predictive model | No | Deploy existing Guelph model; package for cloud |
| Data ingestion pipeline | Partial build | Standard ETL on top of existing data formats |
| Compliance report templates | Build | MECP format spec is public; template is a design task |
| Client portal | Build (minimal) | Lightweight; avoid over-engineering |
| Storm event detection | Build (simple threshold logic) | Not complex; event detection on daily model outputs |
| Data governance framework | Design + legal | Not a technology build; legal and process design |

**Implication:** MVP is achievable in 3-4 months of focused work by the technical co-founder, with 1-2 months for cloud deployment and testing. No large engineering team required at this stage.

---

## Technical Dependencies

| Dependency | Risk | Mitigation |
|-----------|------|-----------|
| Guelph model IP formalization | HIGH — must be in a contract before first CA deployment | Legal IP assignment agreement between Malak, sister, and Guelph if applicable; must happen before any commercial contract |
| Farmer data sharing agreements | HIGH — without farm-level input data, model can't run at field level | Data governance framework + farmer consent protocol before any CA pilot begins |
| MECP data format specification | MEDIUM — format may have changed; must be verified | Contact MECP data standards team directly; confirm current submission requirements |
| ECCC weather API reliability | LOW | Fallback: Environment Canada bulk data download; model can run on day-lagged weather |
| Ontario GIS watershed data | LOW — publicly available | Download from Ontario GeoHub; already used in academic model |

---

*Cross-references: Feature prioritization rationale → `feature-prioritization.md`; User journey flow → `user-journey.md`; Financial build cost implications → `financial/cost-structure.md`*
