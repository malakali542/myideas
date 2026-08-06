# NutriTrace — Technical & Business Report

**Document type:** Standalone decision-grade synthesis
**Compiled from:** `00-intake/` → `06-validation/`, `README.md`, `action-plan-30-days.md`, `PROGRESS.md`
**Source document dates:** 2026-04-07 to 2026-04-09
**Report compiled:** 2026-08-06
**Project status at last update:** Phase 8 of 8 complete (strategy/design phases). **Zero validation experiments have documented results** — every customer-facing, legal, and technical assumption below is still open as of the source documents.

---

## How to read this report

Every substantive claim is tagged:

- **[VERIFIED]** — corroborated by Tier 1 (primary/government/legal) or multiple independent Tier 2 sources cited in the underlying research documents.
- **[ESTIMATE]** — an analyst/founder estimate, extrapolation, or planning assumption. Explicitly *not* independently confirmed.
- **[UNRESOLVED]** — an open assumption, decision, or contradiction in the source material that must be settled before further investment. These are the load-bearing unknowns.

Where source documents disagree with each other, this report states both positions, applies the **more conservative reading**, and flags the discrepancy explicitly rather than silently picking one. No technical detail not present in the source repository has been invented; gaps are labeled as requirements or open decisions.

---

## 1. Executive Verdict

**Repository verdict:** GO, score 8.05/10, "proceed with discipline" — conditioned on two pre-conditions that are, as of the latest dated documents, **still unresolved** (`06-validation/scorecard.md`, `README.md`).

| Pre-condition | Status per source docs | Blocking? |
|---|---|---|
| IP is commercializable by NutriTrace on viable terms (Guelph University claim resolved) | **[UNRESOLVED]** — contradicted across documents (see §2 and §14.1) | Yes — legal foundation of the company |
| Ontario conservation authorities (CAs) have discretionary budget for external nutrient monitoring post-April 2024 mandate refocus | **[UNRESOLVED]** — zero customer interviews documented | Yes — beachhead go-to-market channel |

**This report's assessment:** The underlying science-commercialization thesis (peer-reviewed university model + credible founder-market fit + an evidenced, uncontested near-term competitive channel) is well-reasoned and internally consistent at the *strategy* layer. However, the venture rests on two unverified foundational facts (IP ownership, CA buyer budget) and one significant internal inconsistency (the scope of the validated model itself — see §3). No technical architecture has been built; the "MVP" is a deployment plan for an existing academic model, not existing software. **Treat the 8.05/10 score, all revenue figures, and the "validated N/P/K model" framing as provisional until the Tier-1 pre-conditions and the model-scope question in §3 are resolved with primary evidence.** The go/no-go decision should be re-run once those facts are established; this report should not be read as confirmation that the business is ready to scale.

---

## 2. Problem and System Concept

### 2.1 The problem [VERIFIED / ESTIMATE mix]

Agricultural nutrient (nitrogen, phosphorus, potassium) runoff from fields is a major contributor to freshwater degradation in Ontario, including harmful algal blooms in Lake Erie. The specific gap NutriTrace targets:

- Soil testing (~$100–150/sample) measures what is **in** the soil, not what is **leaving** the field. [ESTIMATE — brief.md]
- Ontario's provincial water quality monitoring network (PWQMN) samples waterways ~4 times/year and cannot attribute pollution back to individual fields. [ESTIMATE for frequency; general existence of PWQMN is treated as established fact in repo]
- Storm events deliver **~30% of annual phosphorus/nitrogen load in ~5% of the time** — precisely what infrequent grab sampling misses. [VERIFIED — cited to ScienceDirect and USDA/NRCS in `01-discovery/raw/customer-voice.md` and corroborated in `01-discovery/market-analysis.md`]
- Ontario regulation (Nutrient Management Act, 2002) is **practice-based, not outcome-based** — compliance means "did you follow prescribed steps" (e.g., 13m water-body setbacks), not "did you stay under a numeric runoff limit." **No numeric field-level runoff limits exist in Ontario today.** [VERIFIED — CanLII, Ontario Regulation 267/03, corroborated across `01-discovery/raw/regulatory.md`, `01-discovery/market-analysis.md`, `01-discovery/confidence-dashboard.md`]
- Food brands with public sustainability/ESG commitments lack third-party, field-level verification of their agricultural supply chains; annual audits ($5K–$20K/visit) are point-in-time snapshots. [ESTIMATE]

### 2.2 The system concept

NutriTrace is proposed as a **science-as-a-service** company: it takes existing farm management data (soil type, cropping/application history, weather, watershed/drainage geography), runs it through a predictive nutrient-runoff model, and delivers **compliance-grade, field-level, auditable runoff reports** to institutional buyers — not to farmers.

**Origin story [VERIFIED as founder-asserted, not independently corroborated in the repo]:** the founding technical partner ("sister") is a University of Guelph researcher who co-built the underlying predictive model, calibrated against the Elora Ontario Crops Research Centre (OCRC) dataset. The commercial partner ("Malak") holds 50% equity per `00-intake/brief.md`. No third-party verification of the model's existence, peer-review status, or performance appears anywhere in the repository — all claims about the model trace back to founder-provided intake material (`products/nutrient-opportunity.md`, referenced but not present in this repository, and prior session memory).

### 2.3 Category being created

The repository asserts no commercial product today connects field-level, multi-nutrient runoff prediction to compliance-grade reporting for conservation authorities or food-brand supply chains (`01-discovery/competitor-landscape.md`). This claim is rated **HIGH confidence** in `01-discovery/confidence-dashboard.md`, based on direct review of five named competitors (see §11).

---

## 3. Scientific / Model Basis and Limitations — including the nutrient-coverage contradiction

### 3.1 What is actually validated today

**This is the most consequential internal contradiction in the repository and must be resolved before any customer-facing claim is made.**

`00-intake/brief.md` (the founder intake document, Tier 1 per its own citation) states explicitly:

> "Predictive model run (validated Guelph model, **currently P → expanding to N, P, K**)"
> "**Existing work:** Validated predictive model (**phosphorus**), published academic output, Elora OCRC dataset."

This means the *only* nutrient with a stated validated, peer-reviewed, calibrated model is **phosphorus (P)**. Nitrogen (N) and potassium (K) coverage is described as a **future expansion**, not a current capability.

However, every downstream strategy, product, and positioning document — written in later phases without re-checking this fact — describes the model as **already** predicting all three nutrients simultaneously as a proven, current capability:
- `README.md`: "deploys a University of Guelph peer-reviewed predictive model to produce daily **N, P, K** runoff estimates"
- `02-strategy/lean-canvas.md` / `value-proposition.md` / `positioning.md`: "predicts N, P, K runoff... peer-reviewed... validated"
- `04-product/mvp-definition.md`: "Outputs: daily N, P, K runoff estimates at field level" listed as a Must-Have MVP feature, implying the model already does this
- `01-discovery/competitor-landscape.md`: asserts the whitespace is "field-level **multi-nutrient (N,P,K)** runoff prediction" as a rated HIGH-confidence capability of NutriTrace specifically

**Conservative resolution applied in this report:** treat the model as **validated for phosphorus only**. N and K coverage should be treated as an **unbuilt, unvalidated R&D expansion**, not a current product capability, until the source model documentation (not present in this repository) is reviewed directly. Any customer-facing claim of "multi-nutrient N, P, K compliance reporting" is presently **unsupported by the evidence in this repository** and constitutes overstatement risk (including potential misrepresentation risk to regulators and paying institutional customers). This is a **Requirement/Open Decision**: obtain and review the actual peer-reviewed publication(s) and confirm, per nutrient, what has been (a) developed, (b) peer-reviewed, and (c) field-calibrated at Elora OCRC, before finalizing MVP scope or sales materials.

### 3.2 What "peer-reviewed" and "validated" mean here

No citation, DOI, journal name, or publication title for the underlying model appears anywhere in the repository. All confidence in scientific credibility rests on the founder's assertion that the sister-researcher co-authored a Guelph-affiliated, peer-reviewed, Elora OCRC–calibrated model. This is treated in the repo as high-confidence because it is "founder-authored, Tier 1" (`00-intake/brief.md` sourcing note) — but founder assertion is not independent verification. **[UNRESOLVED — Requirement]:** obtain the publication reference and an independent model-validation report before using "peer-reviewed" as a sales claim to regulators (MECP) or in food-brand ESG disclosures, where misrepresentation carries reputational and possibly legal risk.

### 3.3 Model mechanics as described

- **Inputs:** farm parcel boundaries, Nutrient Management Plan (NMP) data (soil type, crop, fertilizer/manure application history), historical weather, elevation/drainage/watershed geography (`04-product/mvp-definition.md`).
- **Method:** described generically as a predictive/ML runoff model; industry-trends research separately notes that LSTM, Random Forest, and ANN approaches are now production-mature for N/P/K runoff prediction generally (`01-discovery/industry-trends.md`) — but the repo does not state which of these techniques, if any, underlies the actual Guelph model. **[UNRESOLVED — Requirement]:** document the actual model architecture/algorithm.
- **Output cadence:** daily estimates, not real-time/sub-daily (`04-product/mvp-definition.md` explicitly excludes "real-time (second-by-second) monitoring" as out of scope and inaccurate framing).
- **Accuracy target:** within 10–15% deviation from PWQMN/lab empirical samples is set as the MVP success threshold and regulatory credibility bar (`04-product/mvp-definition.md`); kill/pivot criteria trigger at >25% deviation (`06-validation/kill-criteria.md` K6). **No accuracy validation against any non-Elora Ontario watershed has been performed** — this is Experiment 4 / D3 in the validation tracker, marked UNVALIDATED.

### 3.4 Known limitations documented in the repository

| Limitation | Source |
|---|---|
| Model validated only at Elora OCRC; performance in Thames River / Grand River (target first watersheds) is unknown | `06-validation/risk-analysis.md` R6, `assumptions-tracker.md` D3 |
| Model is confidence-interval-bounded, not a ground-truth measurement — must never be presented as empirical data | `04-product/mvp-definition.md`, `02-strategy/value-proposition.md` |
| Whether MECP (Ontario's environment ministry) will accept model-predicted (vs. empirical) data in regulatory submissions at all is untested | `06-validation/risk-analysis.md` R5, `experiment-design.md` Experiment 5 |
| "Mistrust of watershed planning models" is documented as the #1 adoption objection among CA buyers in customer-voice research | `01-discovery/target-audience.md`, `02-strategy/positioning.md` |

---

## 4. End-to-End Technical Architecture and Data Flow

**No architecture has been built.** The repository contains a *deployment plan* for an existing academic model, not a system design document, infrastructure diagram, API spec, or codebase. The following is the fullest description of the intended architecture the source documents provide (`04-product/mvp-definition.md`, `04-product/feature-prioritization.md`, `05-financial/cost-structure.md`):

### 4.1 Intended data flow (as planned, not built)

```
[Farm data sources]                [External data]
 - Ontario NMP forms                - ECCC/Environment Canada weather API
 - OMAFRA AgriSuite export           - Ontario GeoHub GIS watershed layers
 - CSV / manual intake
        │                                  │
        └──────────────┬───────────────────┘
                        ▼
              [Data ingestion pipeline]  (planned ETL; not built)
                        ▼
        [Guelph predictive model — cloud-hosted]
     (existing model; "containerized" per build plan — no
      confirmation the model is currently in a deployable
      software artifact vs. research code/notebooks)
                        ▼
        Daily field-level P (validated) / N,K (unvalidated — §3)
                runoff estimates + confidence intervals
                        ▼
         ┌──────────────┴───────────────┐
         ▼                              ▼
 [Storm event detection]        [Compliance report generator]
 (threshold logic; not built)   - CA report: MECP-format PDF + structured data file
                                 - Food brand report: Scope 3 attribution table
         ▼                              ▼
 [Event log + alert]           [Client portal — read-only]
 (24-hr trigger target)         - Report download
                                 - Watershed/storm status view
                        ▼
         [Data governance layer]
    - Farmer consent protocol (design only — not built)
    - Anonymization to watershed-zone level for CA-facing output
    - Full data portability/export on request
```

### 4.2 Component-by-component status

| Component | Described as | Actual build status | Source |
|---|---|---|---|
| Predictive model | "Deploy, don't build" — the model itself already exists | **Unconfirmed.** No description of current code state, language, hosting readiness, or dependencies. "Containerization" is a stated 1–2 week task, implying the model is *not currently containerized/cloud-ready*. | `04-product/mvp-definition.md` ("Build vs. Deploy Decision") |
| Data ingestion / ETL | "Partial build" on top of "existing data formats" | Not started | `04-product/mvp-definition.md` |
| Compliance report templates | MECP format described as "public... a design task" | Not started; **actual current MECP format has not been verified/contacted** (Experiment 5, unresolved) | `04-product/mvp-definition.md`, `06-validation/experiment-design.md` |
| Client portal | "Lightweight... avoid over-engineering" | Not started | `04-product/mvp-definition.md` |
| Storm event detection | "Simple threshold logic... not complex" | Not started | `04-product/mvp-definition.md` |
| Data governance framework | "Design + legal, not a technology build" | Not started; no farmer consent protocol drafted | `04-product/mvp-definition.md` |
| Cloud infrastructure | AWS/GCP compute, estimated $500–$1,000/month | Not provisioned | `05-financial/cost-structure.md` |

### 4.3 Planned build sequence (16 weeks, technical co-founder solo effort)

| Weeks | Work | Source |
|---|---|---|
| 1–2 | Cloud infra setup, model containerization, ECCC weather API integration | `04-product/feature-prioritization.md` |
| 3–4 | Data ingestion: Ontario NMP format + AgriSuite export + Ontario GIS watershed layers | " |
| 5–6 | Model deployment to first target watershed (Thames River); calibration validation against Elora data | " |
| 7–8 | Storm event detection logic; event logging; 24-hour report trigger | " |
| 9–10 | MECP report template + ESG Scope 3 report template design | " |
| 11–12 | Client portal: login, report download, watershed status screen | " |
| 13–14 | Data governance: consent protocol, anonymization layer, data export | " |
| 15–16 | Internal QA against PWQMN data; pilot deployment prep | " |

**Requirement/Open Decision:** this 16-week estimate assumes one part-time technical co-founder with no prior software/cloud deployment experience confirmed, working alongside academic commitments (see §14, assumption D1/D2). No engineering resourcing plan exists beyond this. There is no disaster-recovery, uptime SLA, monitoring/alerting design beyond a line-item cost ($50–$100/month "monitoring/alerting (uptime)" in `05-financial/cost-structure.md`), and no described testing methodology beyond "internal testing against PWQMN data."

---

## 5. Inputs and Outputs

### 5.1 Inputs (as specified in `04-product/mvp-definition.md`)

| Input | Source | Format | Status |
|---|---|---|---|
| Farm parcel boundaries | CA-held GIS data or new collection | GIS | Not confirmed CAs hold this in usable form |
| NMP data (soil type, crop, application history) | Farmer-provided via CA relationships or OSCIA | Ontario NMP forms, CSV, OMAFRA AgriSuite export | Farmer willingness to share is **[UNRESOLVED]** — Tier-1 assumption A3 |
| Historical + live weather | ECCC/Environment Canada API | API pull, daily refresh | Free, low technical risk |
| Watershed/drainage/elevation | Ontario GeoHub | GIS | Free, publicly available |

### 5.2 Outputs

| Output | Audience | Format | Notes |
|---|---|---|---|
| Daily field-level nutrient runoff estimate (P validated; N/K unvalidated — §3) with confidence interval | Internal / model layer | Structured data | Core model output |
| Storm event report | CA | Auto-generated within 24 hours of threshold exceedance | Core differentiator vs. PWQMN; unbuilt |
| Monthly summary report | CA | PDF (board-ready) + structured data file in MECP submission format | MECP format not independently verified |
| Annual watershed compliance summary | CA | PDF + data file | " |
| Scope 3 attribution table | Food brand | Per-supplier (anonymized), ESG-disclosure-ready | Format acceptance by brand's ESG auditor untested |
| Client portal view | CA / food brand | Single-screen: current load estimate, storm flag, report download | No raw-data exploration by design |

---

## 6. MVP Scope and Implementation Phases

### 6.1 MVP hypothesis

`04-product/mvp-definition.md` frames the MVP as testing three simultaneous hypotheses: (1) CA willingness to pay $25K–$100K/year, (2) Guelph peer-review sufficiency to clear the "mistrust of models" objection, and (3) MECP format adequacy. All three must hold for the beachhead thesis to work, and **none has been tested** as of the latest documents.

### 6.2 Must-have (MVP v1) vs. explicitly out of scope

**Must-have:** deployed model (P validated; N/K scope per §3 unresolved), storm event detection/capture, MECP-format CA report + ESG Scope 3 food-brand report, NMP/AgriSuite data ingestion, ECCC weather pipeline, minimal read-only client portal, data governance/consent framework, IP formalization (legal, not technical).

**Explicitly out of scope for MVP** (`04-product/mvp-definition.md`): mobile app, farmer-facing sales/marketing, carbon/GHG output, hardware sensors, sub-daily "real-time" monitoring, US market features, self-serve onboarding, public-facing data explorer.

### 6.3 Phased roadmap

| Phase | Scope | Trigger |
|---|---|---|
| Phase 1 (Year 1) | Manual/service delivery; 2–3 CA pilots, calibration-inclusive $25K–$50K; 1 food brand pilot | Current focus |
| Phase 2 (Year 2) | Packaged repeatable service + software layer; playbook-ized onboarding (target 2-week CA onboarding) | Requires 2+ signed CA contracts |
| Phase 3 (Year 2+) | SaaS platform, $500–$3,000/month/org; consultant/agronomist white-label data layer | Requires proven Phase 1/2 revenue — repository explicitly warns against building this early |

Source: `00-intake/brief.md`, `02-strategy/business-model.md`, `04-product/feature-prioritization.md`.

### 6.4 MVP success criteria (12 months post-deployment)

| Criterion | Threshold |
|---|---|
| CA pilot contracts signed | 2–3 |
| Model accuracy vs. field samples | Within 10–15% of PWQMN lab results |
| Storm event capture rate | >90% of qualifying events within 24 hrs |
| CA report acceptance by MECP | Zero rejections for format non-compliance |
| CA renewal intention at month 9 | >75% |
| Food brand pilot inquiry | 1+ inbound from CA referral |

Source: `04-product/mvp-definition.md`.

---

## 7. Validation and Auditability

### 7.1 Reporting auditability design

Every CA report is designed to include: model methodology summary, calibration data reference, confidence intervals, and (where available) comparison to the PWQMN empirical baseline (`04-product/mvp-definition.md`). Data governance design specifies full client data portability/export at any time and anonymization to watershed-zone level by default (not built).

### 7.2 What auditability currently rests on

- A single technical co-founder's (unverified in this repo) peer-reviewed publication and Elora OCRC calibration dataset.
- No third-party audit, model validation report, or regulator sign-off exists yet.
- MECP's actual acceptance criteria for model-predicted (vs. measured) data have not been confirmed — this is Experiment 5 (`06-validation/experiment-design.md`), unresolved. If MECP will not accept model-predicted data in any submission pathway, this is a **hard kill criterion (K4)** for the "compliance-grade" claim (`06-validation/kill-criteria.md`).

### 7.3 Requirement / Open Decision

Before any CA-facing "compliance-grade" claim is made commercially, NutriTrace requires: (a) a written MECP confirmation of acceptable data-submission formats and whether model-predicted data has any submission pathway, and (b) an accuracy validation report for the specific first-deployment watershed (not just Elora), disclosed transparently to the customer per the risk mitigation in `06-validation/risk-analysis.md` R6.

---

## 8. Data Governance, Security, and Privacy

### 8.1 Design intent (not yet implemented)

| Principle | Design statement | Status |
|---|---|---|
| Farmer data ownership | Farmers see their own field-level report first; data shared upward is anonymized by default | Design only |
| Anonymization | Field-level data aggregated to watershed-zone level before reaching CA; individual farm not identified without consent | Design only |
| Data portability | Full client data export available at any time, including on contract non-renewal | Contractual commitment planned, not yet in any signed contract |
| Consent protocol | "What farmers share, what goes to CAs, what stays private" one-pager planned as a Week 3–4 deliverable in the 30-day action plan | **Not confirmed produced** — action plan itself is stale (see §17) |

Source: `04-product/mvp-definition.md`, `02-strategy/value-proposition.md`, `action-plan-30-days.md` item #20.

### 8.2 Security

No security architecture, threat model, encryption standard, access-control model, incident-response plan, or compliance framework (e.g., SOC 2, ISO 27001) is documented anywhere in the repository. The only security-adjacent line item is a cost-structure entry: "Insurance (professional liability, tech E&O): $5K–$10K/year" (`05-financial/cost-structure.md`). **This is a significant gap.** **Requirement/Open Decision:** a security and access-control design must be produced before any farm-level or regulator-facing data is ingested, given (a) the sensitivity of farm-level compliance data being usable in enforcement actions against farmers (explicitly flagged as a regulatory risk in `01-discovery/raw/regulatory.md` §6.2), and (b) the reputational/legal stakes of handling data destined for government regulatory submission.

### 8.3 Privacy / liability risk explicitly flagged in source material

`01-discovery/raw/regulatory.md` states: "Measured runoff data could be used against farmers in enforcement actions — farms may resist sharing granular data." The proposed mitigation (aggregation/anonymization for public reporting while protecting farm-level records) is a design principle, not an implemented or legally reviewed system. No data processing agreement, retention policy, or breach-notification plan is documented.

---

## 9. Regulatory Context

### 9.1 Current state [VERIFIED — Tier 1 sourced]

| Regulation | Status | Relevance |
|---|---|---|
| Ontario Nutrient Management Act, 2002 (O. Reg. 267/03) | Practice-based only; 13m water-body setbacks; no numeric runoff limit; max penalty **$10,000/contravention** | No regulatory mandate compels any customer to buy NutriTrace today |
| Great Lakes Protection Act, 2015 | 40% Lake Erie phosphorus reduction target for 2025 **missed**; extended to 2039 | Political pressure driver, not a legal purchase mandate |
| Federal Fisheries Act s.36(3) | Phosphorus/nitrogen can qualify as "deleterious substances"; implicit enforcement risk | Creates latent demand for defensible data, not an active requirement |
| CA mandate refocus (O. Reg. 41/24, April 1 2024) | CAs' statutory mandate narrowed to natural hazard protection; watershed nutrient monitoring is now voluntary/discretionary, not statutory | **Directly undermines the CA beachhead's budget case** — this is Tier-1 critical assumption A1, unresolved |
| On-Farm Climate Action Fund (OFCAF), 2021–2028 | $300M+ federal cost-share; practice-based currently | Potential future distribution/funding channel, not validated |

Source: `01-discovery/raw/regulatory.md`, `01-discovery/market-analysis.md`, `01-discovery/confidence-dashboard.md`.

### 9.2 Realistic timeline to numeric limits [ESTIMATE — analyst opinion, no formal proposal exists]

2027–2030 (optimistic, if Great Lakes 2025 failure drives provincial action) to 2035+ (if politics stall). No Environmental Registry of Ontario (ERO) proposal exists as of the source documents. **The business model must not be planned around a regulatory mandate arriving on any fixed schedule** — this is explicitly acknowledged in `01-discovery/industry-trends.md` and accepted as Risk R10 in `06-validation/risk-analysis.md`.

### 9.3 Implication

The entire near-term revenue case depends on **voluntary/anticipatory** buyer behavior (CAs preparing ahead of a mandate that does not yet exist; food brands building ESG infrastructure ahead of anticipated Canadian CSRD-equivalent rules expected 2028–2031 [ESTIMATE]), not on regulatory compulsion. This is a materially riskier demand profile than a mandated-compliance business and is honestly flagged as such in the source research (`01-discovery/market-analysis.md` Red Flags).

---

## 10. Market, Customers, and Competition

### 10.1 Market sizing [mostly ESTIMATE, low confidence]

| Level | Range | Confidence |
|---|---|---|
| TAM (global, overlapping precision-ag/water-quality/ESG segments) | $8–10B/year | LOW — "overlapping segments make precise calculation unreliable" (source's own words) |
| SAM (Ontario + Canada) | CAD $200–300M/year | LOW |
| SOM Year 1 / 2 / 3 (base case) | CAD $300–350K / $1.15–1.2M / $3–3.2M | LOW |

Source: `01-discovery/market-analysis.md`, `01-discovery/raw/market-size.md`.

### 10.2 Customers

Two primary institutional buyer personas, **explicitly not farmers**:

| Persona | Organization type | ACV | Sales cycle | Primary objection |
|---|---|---|---|---|
| CA Water Resources Manager ("Sandra M.," fictional) | 1 of 36 Ontario conservation authorities (consolidating to 9 by ~2027) | $50K–$200K/contract | 6–12 months, RFP-driven | Vendor viability; "mistrust of watershed models"; MECP format compliance |
| Food Brand Sustainability Manager ("James T.," fictional) | Ontario-supplied food brand (McCain, Maple Leaf, Loblaw suppliers named as targets) | $100K–$500K/program | 2–4 months | Farmer adoption; data credibility for investor/ESG scrutiny; scalability |

Farmers are explicitly named an **anti-persona**: too price-sensitive, high CAC, distrustful of agtech after Farmers Edge experiences (`01-discovery/target-audience.md`). All persona detail (names, quotes attributed to "Sandra"/"James") is **fictional/composite**, not real customer interviews — no primary customer discovery has been conducted per the repository.

### 10.3 Competition [VERIFIED existence of named competitors; gap-analysis is analyst assessment]

| Competitor | What they do | Gap vs. NutriTrace claim | Threat level |
|---|---|---|---|
| KETOS | Hardware + SaaS water-quality monitoring (reactive, N/ammonia only) | No predictive field-level modeling; no CA/compliance integration | Medium-High |
| Farmers Edge / Corvian (launched Dec 2025) | Precision ag; new "Corvian" division explicitly targets "compliance, verification, and reporting" | No Ontario CA channel yet; most direct emerging threat | Medium-High — **most important competitive signal in the repo** |
| Regrow Ag | Satellite + DNDC carbon/GHG modeling for food brands | Carbon focus, not water quality | Low-Medium |
| Indigo Ag | Carbon credits + regenerative ag procurement | Water quality is a marketing claim, not core product | Low-Medium |
| John Deere Ops Center | Equipment/application data layer | No runoff prediction today; deepest long-term platform risk (18–24 months to credible threat per analyst opinion) | Low-Medium, rising |
| AgriSuite (OMAFRA) | Free government NMP planning tool | NMP creation, not runoff monitoring/compliance reporting | Medium — existential if government adds this feature (low probability) |
| PWQMN (status quo) | Free, government, 30-year trusted seasonal sampling | Downstream only, ~4 samples/year, no field attribution | **HIGH (inertia)** — the real incumbent |

Source: `01-discovery/competitor-landscape.md`, `01-discovery/raw/direct-competitors.md`. **No competitor pricing is independently confirmed** — all figures are analyst estimates (Tier 3, per `01-discovery/confidence-dashboard.md`).

---

## 11. Business Model, Revenue, Unit Economics, and Projections

### 11.1 Revenue architecture

Three sequential tiers, all B2B, no freemium/self-serve:

| Tier | Description | ACV |
|---|---|---|
| Tier 1: CA annual contract | SaaS license + calibration onboarding + support | $50K–$200K/contract |
| Tier 2: Food brand supply-chain program | Scope 3 attribution + supplier network monitoring | $100K–$500K+/year |
| Tier 3 (Year 2+): Consultant/agronomist data license | White-label / API access for environmental consulting firms | $5K–$20K/seat/year or 20–30% revenue share |

Source: `02-strategy/business-model.md`, `05-financial/revenue-model.md`.

### 11.2 Unit economics [ALL LOW CONFIDENCE per source's own labeling]

| Metric | CA channel | Food brand channel |
|---|---|---|
| ACV | $75K (midpoint estimate) | $200K (midpoint estimate) |
| CAC | $5K–$8K | $1.5K–$3K |
| Onboarding cost | $9K–$20K | $9K–$24K |
| Gross margin (Year 1) | ~55–65% | ~60–70% |
| LTV:CAC | 25–40x | 100–180x |
| Sales cycle | 6–12 months | 2–4 months |

**Every figure in this table is explicitly labeled LOW confidence and unvalidated in the source documents** (`05-financial/cost-structure.md`, `06-validation/assumptions-tracker.md` B2/B3). No signed contract, LOI, or customer conversation underlies any number.

### 11.3 Financial targets — the resolved-but-worth-flagging contradiction

`00-intake/brief.md` (founder intake) states: **"Realistic 3-year SOM: ~$1.15M ARR (5 CA contracts + 2 brand programs)."** This framed $1.15M as a **3-year** cumulative target.

Subsequent research (Phase 3) explicitly revised this: `01-discovery/market-analysis.md` states "$1.15M ARR (referenced in opportunity doc) is a Year 1.5-2 milestone, not a strict Year 1 target," and the Phase 3.5 research gate (per `PROGRESS.md`) formally reset "Year 1 ARR to $300K-$500K" as a go/no-go condition. Later financial modeling (`05-financial/projections.md`) lands the Year 2 *base-case* ARR at $1.2M — close to, but not identical to, the original $1.15M figure, now recontextualized as roughly a Year-2 (not Year-3) outcome.

**Conservative resolution applied in this report:** the founder's original "$1.15M in 3 years" claim should be treated as **superseded** by the later, more rigorously reasoned Year 1/2/3 tables below, which are the authoritative internal figures. Readers should not cite the original brief's 3-year SOM figure — it is stale relative to the project's own subsequent analysis.

**Current authoritative revenue projections (base case, CAD):**

| Year | Conservative | Base | Optimistic |
|---|---|---|---|
| Year 1 | $150K | $350K | $500K |
| Year 2 | $750K | $1.2M | $2.1M |
| Year 3 | $2.0M | $3.2M | $5.5M |

Source: `05-financial/projections.md`. All scenarios are bottom-up contract assumptions built on **zero signed contracts** as of the latest documents (`06-validation/assumptions-tracker.md` B2, B3 — UNVALIDATED).

### 11.4 Cost structure and break-even

Year 1 bootstrapped burn (excl. founder salary): $46K–$149K depending on scenario (`05-financial/cost-structure.md`). Break-even on operating costs projected at Month 7–8; cash-flow positive at Month 9–10 assuming 2 CA contracts are signed by then (`05-financial/projections.md`). **These break-even dates assume the Tier-1 unresolved assumptions (IP, CA budget) resolve favorably and the sales cycle proceeds on the estimated 6–9 month timeline** — no evidence yet that the sales cycle has started or completed a single stage.

### 11.5 Fundraising plan

Seed round target: CAD $750K–$1.5M at $300K–$500K ARR milestone, pre-money $3M–$6M (4–8x ARR), targeted 18–24 months out (`05-financial/projections.md`). Repository explicitly flags agtech VC funding down 30–60% since 2021 peak and recommends reaching revenue before seeking external capital (`01-discovery/industry-trends.md`, `01-discovery/raw/market-size.md`).

---

## 12. Go-to-Market

**Sequence:** CA beachhead first (uncontested channel, government credibility) → food brand supply-chain scale play (higher ACV, requires CA proof case as credibility anchor) → Phase 3 agronomist/consultant platform (explicitly deferred).

**Do NOT** pursue food brands before 2+ signed CA contracts — the CA case study is treated as the primary sales credential for the food-brand channel (`02-strategy/go-to-market.md`).

**Key channels (Year 1):** WEAO Technical Symposium, Conservation Ontario member directory, MERX RFP monitoring, environmental consulting-firm partnerships (ECOH, Blue Heron, Terrastory), Guelph network warm intros.

**Milestone plan (as originally specified):**

| Milestone | Original timeline | Criteria |
|---|---|---|
| M1: First CA meeting | Month 1 | Post-WEAO follow-up booked |
| M2: First CA demo | Month 2 | Model demonstration + validation report delivered |
| M3: First paid pilot | Month 4–6 | $25K–$50K pilot signed |
| M4: Second CA signed | Month 6–9 | Referral-driven preferred |
| M5: First food-brand conversation | Month 7 | CA case study in hand |
| M6: Food-brand pilot | Month 9–12 | $75K–$150K pilot signed |
| M7: ARR target | Month 12 | $300K–$500K ARR; capital raise begins |

Source: `02-strategy/go-to-market.md`. **See §17 for why these dates are now stale relative to the current date.**

---

## 13. Assumptions and Confidence Levels

The repository's own `01-discovery/confidence-dashboard.md` and `06-validation/assumptions-tracker.md` are the authoritative sources; this section consolidates them.

### 13.1 Highest-confidence findings [VERIFIED, Tier 1, multiple corroborating sources]

1. Ontario has no numeric field-level runoff limits today (practice-based regulation only).
2. No direct competitor currently combines field-level multi-nutrient runoff prediction with CA/food-brand compliance reporting.
3. CA consolidation (36→9) is a confirmed, active government process (2026–2027).
4. Storm events deliver ~30% of annual P/N load in ~5% of time — current sampling misses this systematically.
5. Corvian (Farmers Edge) launched a compliance/verification/reporting division in December 2025.
6. Named food brands (Walmart, McCain) have public, third-party-verification-requiring sustainability commitments.

### 13.2 Lowest-confidence findings [ESTIMATE, low corroboration — must not be treated as facts]

1. CA contract ACV ($50K–$200K) — no direct CA quote exists.
2. Year 1 ARR target ($300K–$500K) — analyst estimate, no comparable company validated it.
3. Ontario numeric-limits timeline (2027–2030) — no formal ERO proposal exists; could be 5–10+ years.
4. Ontario-specific food-brand ESG spend — extrapolated from global data; no Canada-specific figures found.
5. CA software/monitoring budget as % of total CA budget (est. 20–30%) — unvalidated.

### 13.3 Tier-1 (strategy-breaking) assumptions — all UNVALIDATED as of source documents

| # | Assumption | Validation method specified | Status |
|---|---|---|---|
| A1 | CAs have discretionary budget for external nutrient monitoring post-2024 mandate refocus | Interview 3–5 CA Water Resources Managers | **UNVALIDATED** |
| A2 | CAs will pay $25K–$100K for the service | First pilot negotiation | **UNVALIDATED** |
| A3 | Farmers will share field-level data | Test with 3–5 farmers | **UNVALIDATED** |
| A4 | Guelph peer review clears the "mistrust of models" objection | First CA demo, explicit question | **UNVALIDATED** |
| A5 | IP is assignable to NutriTrace without a blocking Guelph claim | Legal review of research agreement + Guelph RIO contact | **UNVALIDATED — see §14.1** |

Source: `06-validation/assumptions-tracker.md`.

---

## 14. Risks and Mitigations

### 14.1 Critical risk / contradiction: IP ownership

This is the single most important internal inconsistency in the repository and is treated by this report as an **unresolved, open legal question** — not as a settled fact — despite one document asserting otherwise.

**Position A — "settled/owned" (unfair-advantage framing):**
- `00-intake/brief.md`: lists as an unfair advantage — "**IP is owned outright** — no licensing negotiation."
- `02-strategy/value-proposition.md`: lists as a CA pain-reliever — "Vendor viability risk: **IP owned jointly by Malak + sister** (not a third-party licensor)."
- `02-strategy/lean-canvas.md`: "Founder structure... aligned IP... **No licensing gap**."

**Position B — "unresolved, critical risk" (validation-phase framing, later and more rigorously reasoned):**
- `06-validation/risk-analysis.md` R2 (score 20/25, second-highest risk in the entire register): "Standard university IP policies may require Guelph to retain commercialization rights... **The Guelph Research Innovation Office typically takes 40–50% of commercialization proceeds** or requires a licensing arrangement... Probability: MEDIUM-HIGH."
- `06-validation/assumptions-tracker.md` A5: rated CRITICAL, status **UNVALIDATED**, "Must be resolved before any commercial contract."
- `06-validation/kill-criteria.md` K1 (hard kill): "Guelph... demands equity >30% or royalty terms that reduce gross margin below 35%... **stop commercial sales activity until resolved**."
- `README.md` explicitly lists "Is the Guelph IP assignable to NutriTrace?" as one of only two "Most critical unknowns... validate before building anything."
- `action-plan-30-days.md` Day 1 action item: "Sister reviews her Guelph employment/research agreement... Identify any IP assignment clauses."

**Conservative resolution applied in this report:** IP ownership is **unresolved**. Position A (asserted in the earliest intake document) should be treated as an unverified founder claim that was subsequently and correctly re-flagged as a critical open legal risk by the project's own later validation work. This report recommends: (1) treat the "IP owned outright" language in `00-intake/brief.md` and downstream strategy documents as **superseded and unreliable** until legal review is complete; (2) do not represent IP as "owned jointly, no licensing gap" to any investor, customer, or partner until the Guelph employment/research agreement has been reviewed by independent IP counsel and, if applicable, terms have been negotiated with the Guelph Research Innovation Office; (3) no commercial contract should be signed before this is resolved, consistent with the project's own kill criterion K1.

### 14.2 Full risk register (from `06-validation/risk-analysis.md`)

| Risk | Score (P×I) | Status |
|---|---|---|
| R1: CA budget authority collapse post-2024 mandate refocus | 25 (Critical) | ACTIVE |
| R2: Guelph IP assignment blocked | 20 (Critical) | ACTIVE — see §14.1 |
| R3: Farmer data-sharing refusal | 16 (High) | MONITOR |
| R4: Corvian launches CA-specific product | 12 (High) | MONITOR |
| R5: MECP rejects model-predicted data format | 12 (High) | ACTIVE |
| R6: Model accuracy insufficient for regulatory use outside Elora | 12 (High) | ACTIVE |
| R7: John Deere platform encroachment (18–24 months) | 8 (Medium) | MONITOR |
| R8: CA consolidation delayed/paused | 8 (Medium) | MONITOR |
| R9: Sister's academic-timeline conflict with MVP build | 9 (Medium) | ACTIVE |
| R10: Ontario numeric limits delayed beyond 2030 | 6 (Medium) | ACCEPTED — priced into base strategy |

---

## 15. Experiments and Kill Criteria

### 15.1 Experiment sequence (must run in order; product build gated on Experiments 1 and 2)

| # | Experiment | Tests | Gate |
|---|---|---|---|
| 2 | Guelph IP clarity | A5 | Blocks all commercial activity; run Week 1 |
| 5 | MECP format acceptance | B1 | Phone call only; run Weeks 2–3 |
| 1 | CA budget authority test (5 CA interviews) | A1 | Single most strategy-breaking test; run Month 1 |
| 1B | OFCAF delivery-partner viability (contingency) | Alt. path if Exp. 1 fails | Only if Exp. 1 fails |
| 3 | Farmer data-sharing willingness (5 farmers) | A3 | Month 2 |
| 4 | Model demonstration credibility (3–5 CAs) | A4 | Month 2–3 |
| 6 | First pilot pricing test | B2 | Month 4–6, after demos |

Source: `06-validation/experiment-design.md`.

### 15.2 Hard kill criteria (stop or pivot immediately)

| # | Condition | Consequence |
|---|---|---|
| K1 | Guelph demands equity >30% or royalty terms dropping gross margin below 35%, no negotiation flexibility | Stop commercial sales activity until resolved; explore re-implementation of methodology |
| K2 | Zero of 5+ CA interviews identify any discretionary monitoring budget | CA beachhead is dead — pivot to food-brand channel or OFCAF/MECP-direct routes |
| K3 | Fewer than 1 of 5+ farmers willing to share data under any governance conditions | Model cannot produce field-level output — test satellite/public-record substitution or stop |
| K4 | MECP formally rejects model-predicted data in all submission pathways | "Compliance-grade" claim is false; reposition as decision-support tool, reassess food-brand-only viability |

### 15.3 Soft kill criteria (major pivot required, not a stop)

| # | Condition | Response |
|---|---|---|
| K5 | Zero signed CA contracts and zero active procurement after 12 months | Shift primary channel to food brand immediately |
| K6 | Model accuracy exceeds 25% deviation from field samples in first deployment | Delay CA pilots 3–6 months for recalibration; disclose transparently |
| K7 | Corvian launches a CA-specific Ontario compliance tool within 12 months | Accelerate CA relationship-building; sharpen third-party-independence differentiation; consider US Great Lakes states pivot |

Source: `06-validation/kill-criteria.md`.

---

## 16. Milestones

### 16.1 Original 90-day validation milestones (as specified, dated April 2026)

| Milestone | Original target date | Must-have criteria |
|---|---|---|
| 30-day | ~May 9, 2026 | IP situation assessed; MECP format confirmed or pivoted; 5 CA discovery calls done |
| 60-day | ~June 8, 2026 | 5+ CA demos; farmer test (3+ willing); first pilot proposal submitted; model accuracy pre-validated |
| 90-day | ~July 8, 2026 | 1 pilot signed or 1 formal procurement initiated; first food-brand call; IP assignment agreement drafted |

Source: `06-validation/validation-playbook.md`.

### 16.2 Longer-horizon milestones (Year 1 GTM plan)

M1 (first CA meeting, Month 1) → M7 (ARR target $300K–$500K + capital raise begins, Month 12). See §12 for full table. Source: `02-strategy/go-to-market.md`.

---

## 17. Stale-Dated Actions — explicit flag

The repository's action-oriented documents are dated **April 7–9, 2026** and describe near-term, date-specific actions:

- `action-plan-30-days.md` opens: "This is what you do **tomorrow morning**," with a Day-1 checklist including "Register for WEAO Technical Symposium (**April 12-14**)... Conference is in **3 days**."
- The 90-day validation playbook's milestones (§16.1 above) span April 9 – July 8, 2026.
- `PROGRESS.md` records Phase 8 (Validation) as complete **at the strategy/design level**, but every validation *experiment* is still marked UNVALIDATED with no results logged anywhere in the repository.

**As of this report's compilation date (2026-08-06), roughly four months have elapsed since the action plan's window closed and the WEAO conference (its single highest-priority action) occurred.** The repository contains no evidence — no updated PROGRESS.md status, no experiment results, no revised assumptions-tracker status, no post-WEAO notes — of what actually happened: whether WEAO was attended, whether any CA discovery calls occurred, whether the Guelph IP review was completed, or whether any pilot proposal was submitted.

**Conservative resolution applied in this report:** treat every dated, time-sensitive instruction in `action-plan-30-days.md` and `06-validation/validation-playbook.md` as **expired and requiring a full refresh**, not as a current action list. Before any further work, the founders must: (1) confirm whether the WEAO conference and other April–July 2026 actions were executed, and with what outcome; (2) update `PROGRESS.md` and `06-validation/assumptions-tracker.md` with actual results (or explicitly document that no validation activity occurred); (3) re-baseline all "Month 1/2/3" milestone language against the current date rather than April 2026; (4) re-check whether competitive facts (e.g., Corvian's roadmap, CA consolidation timeline) have moved in the intervening four months, since `06-validation/risk-analysis.md` explicitly calls for quarterly monitoring of several of these signals (R4, R7, R8) that has apparently not been logged.

---

## 18. Source Document Map and References

All content in this report is synthesized from the following repository documents (paths relative to repository root). No external sources were consulted; citations to Tier 1/2/3 sources are as characterized within these documents, not independently re-verified by this report.

```
00-intake/brief.md                          — Founder intake; origin of "IP owned outright" and "$1.15M/3yr" claims (see §14.1, §11.3)
00-intake/brainstorm.md                     — 7 strategic variations; "Compliance Bureau" selected direction
01-discovery/market-analysis.md             — TAM/SAM/SOM; regulatory summary; timing
01-discovery/competitor-landscape.md        — Competitive matrix; positioning map; PWQMN as real incumbent
01-discovery/target-audience.md             — Personas (fictional/composite); buying behavior; language map
01-discovery/industry-trends.md             — Macro trends; regulatory trajectory; timing scorecard
01-discovery/confidence-dashboard.md        — Claim-level confidence ratings (authoritative for §13)
01-discovery/raw/regulatory.md              — Full Ontario/federal regulatory detail (source for §9)
01-discovery/raw/market-size.md             — TAM/SAM/SOM detailed derivation
01-discovery/raw/direct-competitors.md      — Named competitor profiles
01-discovery/raw/customer-voice.md          — Verbatim secondary-source quotes; storm-event statistic origin
01-discovery/raw/*.md (other)                — Channels, demand-signals, geographic, indirect-competitors, trends, target-audience, competitor-gtm
02-strategy/lean-canvas.md                  — 9-block canvas
02-strategy/value-proposition.md            — VPC for both personas; contains Position-A IP claim (§14.1)
02-strategy/positioning.md                  — April Dunford framework; category creation
02-strategy/business-model.md               — Revenue tiers; unit economics; dependency analysis
02-strategy/go-to-market.md                 — 90-day + Year-1 GTM plan; objection handling
03-brand/mission-vision-values.md           — Mission/vision/values (not load-bearing for technical verdict)
03-brand/tone-of-voice.md, brand-personality.md — Brand voice (not load-bearing for technical verdict)
04-product/mvp-definition.md                — Core hypothesis; MVP scope; build-vs-deploy; technical dependencies
04-product/feature-prioritization.md        — MoSCoW + RICE; 16-week build sequence
04-product/user-journey.md                  — Two persona journeys; moments of truth
05-financial/revenue-model.md               — Pricing tiers and rationale
05-financial/cost-structure.md              — Cost budget scenarios; capital plan
05-financial/projections.md                 — 3-scenario ARR, cash flow, fundraising milestones (authoritative for §11.3)
06-validation/assumptions-tracker.md        — 19 assumptions, all UNVALIDATED (authoritative for §13.3)
06-validation/risk-analysis.md              — 10 scored risks (authoritative for §14, esp. R2)
06-validation/experiment-design.md          — 6 sequenced experiments (authoritative for §15.1)
06-validation/kill-criteria.md              — Hard/soft kill conditions (authoritative for §15.2/15.3)
06-validation/validation-playbook.md        — 90-day schedule (source of stale dates, §17)
06-validation/scorecard.md                  — 8.05/10 GO verdict; two pre-conditions (authoritative for §1)
README.md                                   — Project index; key findings summary; pre-conditions
action-plan-30-days.md                      — Dated, time-sensitive action list (source of stale dates, §17)
PROGRESS.md                                 — Phase checklist; confirms all validation still UNVALIDATED
```

Note: `00-intake/brief.md` references a source document `products/nutrient-opportunity.md` which **does not exist in this repository** and could not be reviewed. All claims traced to it (the model's scientific basis, the founders' unfair advantages, IP status) rest on the intake summary only, one level removed from the original.

---

## 19. Consolidated Requirements / Open Decisions Register

This register collects every "must resolve before proceeding" item identified across the report, for direct operational use.

| # | Open item | Why it matters | Where flagged |
|---|---|---|---|
| 1 | Confirm actual model nutrient scope (P validated; is N/K validated, in development, or aspirational?) and obtain the underlying peer-reviewed publication | Current marketing/positioning materials overstate validated capability (§3) | §3.1, §3.2 |
| 2 | Resolve Guelph IP ownership/licensing with independent counsel and Guelph RIO | Hard kill criterion K1; contradicts "IP owned outright" claim used in sales positioning | §14.1 |
| 3 | Interview 5 CA Water Resources Managers on discretionary monitoring budget | Beachhead channel viability (A1); hard kill criterion K2 | §13.3, §15.2 |
| 4 | Contact MECP Environmental Monitoring and Reporting Branch on data-format acceptance | "Compliance-grade" claim validity; hard kill criterion K4 | §7.3, §15.2 |
| 5 | Test farmer data-sharing willingness (5 farmers minimum) | Model cannot run without field-level input data; hard kill criterion K3 | §13.3, §15.2 |
| 6 | Validate model accuracy in a non-Elora Ontario watershed (Thames/Grand River) before any CA pilot | Regulatory credibility threshold; soft kill criterion K6 | §3.3, §15.3 |
| 7 | Produce a data security architecture, access-control model, and data processing/retention policy | No security design exists; farm-level data has enforcement-action sensitivity | §8.2, §8.3 |
| 8 | Draft and legally review a farmer consent/data-governance protocol | Currently design intent only; no document produced or confirmed | §8.1 |
| 9 | Re-baseline all dated action items and milestones against the current date; log actual outcomes of April–August 2026 activity (WEAO, CA calls, IP review) | All dated plans are ~4 months stale with no logged outcomes | §17 |
| 10 | Confirm current MECP report format specification directly (not assumed from public documentation) | Format may have changed since document was drafted | §4.2, §7.3 |
| 11 | Formalize technical co-founder ("sister") time-commitment and compensation/equity terms | Single point of failure; competing academic obligations (D1/D9) | §4.3, Risk R9 |
| 12 | Document actual model architecture/algorithm and current code/deployment readiness | No description exists beyond generic ML framing; "containerization" implies not cloud-ready today | §3.3, §4.2 |
| 13 | Treat original "$1.15M ARR in 3 years" claim as superseded; use current Year 1/2/3 base-case table as authoritative | Avoid citing stale financial target in external communications | §11.3 |

---

*This report makes no claims beyond what is stated or directly inferable from the cited repository documents. Where the underlying repository is silent, ambiguous, or internally contradictory, this report says so explicitly rather than filling the gap. No other files in this repository were modified in the production of this report.*
