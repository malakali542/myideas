# Feature Prioritization: NutriTrace

**Phase:** 6 — Product
**Project:** nutritrace
**Date:** 2026-04-09
**Framework:** MoSCoW + RICE scoring

---

## MoSCoW Prioritization

### Must Have (MVP — contract-blocking if absent)

| Feature | Why it's must-have |
|---------|-------------------|
| Guelph predictive model deployed on cloud | The product IS the model; nothing else matters without this |
| Daily N, P, K runoff estimates at field level | Core differentiator from PWQMN; what CAs are paying for |
| Storm event detection + automatic capture | The primary value claim; if this doesn't work, the pitch fails |
| MECP-formatted compliance report (CA) | If the report is rejected by MECP, the contract fails |
| ESG Scope 3 attribution report (food brand) | Required for food brand pilots |
| Data ingestion: Ontario NMP format + OMAFRA AgriSuite export | Without input data, model can't run |
| Weather data pull (ECCC API) | Model input; must be automated |
| Client portal: report download + watershed status | Minimum viable touchpoint for CA Water Resources Manager |
| Data governance: farmer consent protocol + anonymization | Without this, farmers won't participate; both use cases break |
| IP formalization (legal) | Pre-commercial requirement; can't sign CA contract without this |

### Should Have (v1.1 — first 3 months post-launch)

| Feature | Rationale |
|---------|-----------|
| PWQMN data overlay | Contextualizes model outputs against 30-year historical baseline; strengthens MECP credibility |
| Farmer-facing field report | Builds farmer trust; increases data sharing willingness; reduces "surveillance" objection |
| Predictive storm alert (pre-event) | Higher value than post-event capture; CAs can issue preparedness advisories |
| Multi-watershed dashboard | Needed as soon as first CA manages more than one sub-watershed |
| Monthly automated report delivery | Reduces manual touchpoints; improves perceived reliability |

### Could Have (Year 2)

| Feature | Rationale |
|---------|-----------|
| Agronomist API / white-label data layer | Consulting firm channel; significant revenue; but requires first CA contracts to justify |
| OFCAF grant outcome measurement module | Distribution channel via OFCAF delivery partners; requires regulatory familiarity with new OFCAF framework |
| Ohio NPDES compliance output layer | US expansion; same model, different compliance format |
| GHG / carbon output (Phase 2) | Expands to Regrow territory; major scope expansion; defer until water quality channel is proven |
| Farmer peer benchmarking | "How does my runoff compare to farms in this watershed" — builds farmer engagement but increases data sensitivity |

### Won't Have (this phase)

| Feature | Why excluded |
|---------|-------------|
| Mobile app | Wrong interface for CA procurement staff |
| Hardware sensors / IoT | Business model is software; avoid hardware capex |
| Consumer-facing public dashboard | Data governance risk before commercial relationships established |
| Carbon credit generation | Different regulatory system; distracts from water quality compliance |
| Farmer direct sales | Anti-persona |
| Real-time (sub-daily) monitoring | Model is daily; "real-time" is inaccurate and unnecessary |

---

## RICE Scoring (Feature Backlog)

*RICE = (Reach × Impact × Confidence) / Effort*

Reach: number of contracts affected (out of ~5 target Year 1 accounts)
Impact: 1=minimal, 2=moderate, 3=high, 4=massive
Confidence: % confidence in impact estimate
Effort: person-weeks of technical co-founder time

| Feature | Reach | Impact | Confidence | Effort | RICE Score | Priority |
|---------|-------|--------|------------|--------|------------|----------|
| Guelph model cloud deployment | 5 | 4 | 90% | 6 | 300 | P0 |
| Storm event detection | 5 | 4 | 85% | 3 | 567 | P0 |
| MECP compliance report template | 5 | 4 | 85% | 2 | 850 | P0 |
| Data governance framework | 5 | 3 | 90% | 2 | 675 | P0 |
| ECCC weather data pipeline | 5 | 3 | 95% | 2 | 713 | P0 |
| Client portal (minimal) | 5 | 2 | 80% | 4 | 200 | P1 |
| PWQMN data overlay | 4 | 3 | 70% | 3 | 280 | P1 |
| Farmer-facing field report | 4 | 3 | 65% | 3 | 260 | P1 |
| Predictive storm alert | 3 | 4 | 60% | 5 | 144 | P2 |
| Agronomist API | 2 | 3 | 60% | 8 | 45 | P3 |
| GHG output layer | 2 | 2 | 50% | 12 | 17 | Defer |
| Mobile app | 1 | 1 | 40% | 16 | 3 | Won't do |

**P0 features are the MVP.** P1 features target the 3-month post-launch window. P2+ are Year 2.

---

## Feature-Pain Mapping

Each MVP feature addresses a specific, documented customer pain:

| Customer pain (from research) | Feature that addresses it |
|------------------------------|--------------------------|
| Storm events deliver 30% of P load; seasonal sampling misses them | Storm event detection + capture |
| "Mistrust of watershed planning models" | Guelph peer review docs in every report; confidence intervals on all outputs |
| No field-level attribution — can't trace runoff to specific farms | Field-level N/P/K prediction output |
| MECP data format compliance burden | Pre-formatted compliance report templates |
| Farmers won't share data if it can be used against them | Data governance framework + anonymization by default |
| Food brands can't measure Scope 3 ag emissions | ESG Scope 3 attribution report |
| Point-in-time audit doesn't prove continuous compliance | Daily model outputs; 365 data points per year vs. 4 |
| Resource constraints — manual monitoring is too expensive | Automated daily model run; no field staff required per-event |

---

## Build Sequence (Technical Co-founder 16-week plan)

| Weeks | Work |
|-------|------|
| 1-2 | Cloud infrastructure setup; model containerization; ECCC weather API integration |
| 3-4 | Data ingestion pipeline: Ontario NMP format + OMAFRA AgriSuite export + Ontario GIS watershed layers |
| 5-6 | Model deployment: Thames River watershed (first target CA); calibration validation against Elora data |
| 7-8 | Storm event detection logic; event logging; 24-hour report trigger |
| 9-10 | MECP report template design + generation; ESG Scope 3 report template |
| 11-12 | Client portal: login, report download, watershed status screen |
| 13-14 | Data governance: consent protocol, anonymization layer, data portability export |
| 15-16 | Internal testing against PWQMN data; QA; pilot deployment preparation |

**Target:** First CA pilot deployment ready by Month 4; first live storm event capture by Month 5-6.

---

*Cross-references: Core hypothesis this build tests → `mvp-definition.md`; User experience at each stage → `user-journey.md`; Build cost estimates → `financial/cost-structure.md`*
