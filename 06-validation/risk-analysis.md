# Risk Analysis: NutriTrace

**Phase:** 8 — Validation
**Project:** nutritrace
**Date:** 2026-04-09

---

## Risk Matrix Overview

Risks scored on: Probability (1-5) × Impact (1-5) = Risk Score (1-25)

**Thresholds:**
- 20-25: Critical — mitigate before launch
- 12-19: High — active mitigation plan required
- 6-11: Medium — monitor and contingency plan
- 1-5: Low — accept or note

---

## Critical Risks (Score 20-25)

### R1: CA Budget Authority Collapse Post-2024 Mandate Refocus
**Score:** 5 × 5 = 25

**Description:** The April 2024 Conservation Authorities Act amendments refocused CA mandates to natural hazard protection. CAs lost statutory authority for watershed monitoring. If CAs have no discretionary budget to allocate to external nutrient monitoring services — because the regulatory requirement was removed — the entire CA beachhead fails.

**Probability:** HIGH. This is the single most important validated unknown.

**Impact:** CRITICAL. Year 1 revenue plan depends on 2-3 CA contracts. If CA budget authority is absent, $0 revenue from primary channel.

**Mitigation:**
1. Validate in Month 1-2: Call 3 CA Water Resources Managers before any product investment. Ask directly: "What budget do you have for external watershed monitoring services after the 2024 mandate refocus?"
2. Pivot path prepared: If CAs can't pay, reposition as OFCAF delivery partner (federal government pays for monitoring outcomes; NutriTrace is the measurement infrastructure)
3. Pivot path 2: Accelerate food brand channel as primary (food brand ESG budget is not affected by CA mandate changes)

**Early warning signals:** CA contacts don't respond to WEAO outreach; first CA discovery calls surface "no budget" without engagement; first MERX search shows zero relevant active RFPs

---

### R2: Guelph IP Assignment Blocked
**Score:** 4 × 5 = 20

**Description:** The predictive model was developed during academic research at the University of Guelph. Standard university IP policies may require Guelph to retain commercialization rights, particularly if the model was developed using Guelph funding, facilities, or as part of funded research.

**Probability:** MEDIUM-HIGH. Most Canadian research universities (including Guelph) have IP policies that assign inventions developed using university resources to the university. The Guelph Research Innovation Office typically takes 40-50% of commercialization proceeds or requires a licensing arrangement.

**Impact:** CRITICAL. If Guelph retains commercialization rights and demands licensing terms NutriTrace can't sustain, the entire business model is disrupted. A licensing fee on top of service delivery cost may make the unit economics unviable.

**Mitigation:**
1. **Month 1, before anything else:** Review sister's Guelph research agreement; identify IP ownership provisions
2. Contact Guelph Research Innovation Office proactively; understand licensing expectations
3. Structure as a licensing partnership rather than an IP acquisition — Guelph gets royalty (5-15% of revenue); NutriTrace retains operational control
4. Alternative: Re-implement the model methodology (not the code) with sister as lead outside of Guelph employment — if sister is no longer a Guelph employee, new IP developed post-employment is hers
5. NSERC Engage Grant option: Formalizes the Guelph-NutriTrace collaboration with a grant structure that clarifies IP ownership in NutriTrace's favor

**Early warning signals:** Sister's Guelph agreement has broad IP assignment clause; Guelph RIO expresses interest in equity stake; licensing fee demands exceed 20% of projected revenue

---

## High Risks (Score 12-19)

### R3: Farmer Data Sharing Refusal
**Score:** 4 × 4 = 16

**Description:** Both CA and food brand use cases require field-level farm data (NMP records, soil type, application history) as model inputs. If farmers perceive NutriTrace as a compliance surveillance tool — particularly given existing distrust of agtech tools after Farmers Edge failures — data sharing rates will be too low to run the model at meaningful watershed coverage.

**Mitigation:**
- Design data governance before any farmer conversation: what data is shared, with whom, under what conditions
- Farmers must see their own data first and control what flows to CAs/brands
- Use CA and OSCIA relationships for farmer outreach rather than cold direct contact
- Test willingness to share with 5-10 farmers in Thames/Grand River before any commercial commitment
- Frame as "prove your stewardship" not "we're monitoring your field"

---

### R4: Corvian (Farmers Edge) Launches CA-Specific Product
**Score:** 3 × 4 = 12

**Description:** Corvian launched December 2025 targeting "compliance, verification, and reporting." If they pivot to CA Water Resources Managers within 12-18 months, NutriTrace's competitive window compresses significantly. Farmers Edge has deep Ontario agricultural relationships, existing dealer network, and late-stage VC funding.

**Mitigation:**
- Move fast on CA relationships at WEAO and immediately after
- First CA contract locks in a reference customer and switching cost
- NutriTrace's Ontario-specific MECP compliance output and Guelph validation are defensible differentiators Corvian cannot quickly replicate
- Monitor: Farmers Edge job postings (Environmental Compliance, Ontario Government Sales), Corvian marketing content, Corvian pricing announcements
- If Corvian goes CA-direct: differentiate on academic validation + independent third-party status (Corvian is farmer-owned data; conflict of interest for CA regulatory use)

---

### R5: MECP Data Format Rejection
**Score:** 3 × 4 = 12

**Description:** NutriTrace's core value proposition for CAs is "compliance-grade" output. If MECP's submission system rejects NutriTrace-formatted data — because the format doesn't match current requirements or because MECP doesn't accept model-predicted data in lieu of empirical samples — the compliance value prop fails.

**Mitigation:**
- Month 1: Contact MECP Environmental Monitoring and Reporting Branch directly; ask specifically about acceptable data formats for watershed nutrient monitoring submissions
- Understand whether MECP distinguishes between empirical measurement and model-predicted data in their submission requirements
- If MECP requires empirical samples: reposition as "supplemental monitoring layer" that informs but doesn't replace PWQMN; adjust pricing accordingly
- Guelph peer review trail is the strongest argument for MECP acceptance of model-predicted data

---

### R6: Model Accuracy Insufficient for Regulatory Use
**Score:** 3 × 4 = 12

**Description:** The Guelph model is validated at Elora OCRC. First deployment in a Thames River or Grand River watershed may produce accuracy outside the acceptable range (>15% deviation from field samples) due to watershed-specific soil, drainage, or land use characteristics not captured in the calibration dataset.

**Mitigation:**
- Run model against existing PWQMN historical data for target watershed before selling to any CA — use as pre-sales accuracy validation, not post-sales surprise
- Disclose confidence intervals in every output; never present model estimates as empirical measurements
- Pilot contract includes accuracy validation clause: if model accuracy exceeds 25% deviation from PWQMN baseline in first 90 days, pilot scope is renegotiated (not refunded — renegotiated)
- If accuracy is poor in first watershed: identify whether it's a calibration data issue (fixable) or a fundamental model limitation (harder to fix)

---

## Medium Risks (Score 6-11)

### R7: John Deere Platform Encroachment (18-24 months)
**Score:** 2 × 4 = 8

**Description:** John Deere has the deepest agricultural data layer in North America (equipment, application records, field boundaries). If they add edge-of-field runoff monitoring — which their existing data stack would support — they become a very credible competitor.

**Mitigation:** Build CA data integration and relationship lock-in before Deere enters. NutriTrace's independence from the farm equipment ecosystem is a feature for CA buyers who need third-party-verified data.

---

### R8: CA Consolidation Delayed or Paused
**Score:** 2 × 4 = 8

**Description:** 36→9 CA consolidation is the single largest demand trigger for Year 2 growth. If provincial politics stall the timeline, the procurement refresh cycle is delayed.

**Mitigation:** Don't build Year 2 financials on consolidation timing alone. Base case must show viable revenue from existing 36 CAs independent of consolidation. Consolidation is upside, not base case.

---

### R9: Sister Academic Timeline Conflict
**Score:** 3 × 3 = 9

**Description:** Technical co-founder has competing commitments (PhD/postdoctoral work). MVP build timeline requires sustained technical focus for 16 weeks. If academic commitments create delays, first CA pilot readiness slips.

**Mitigation:** Formalize technical co-founder commitment (time allocation, equity, compensation) before any commercial sales activity begins. If sister cannot commit to MVP build timeline, explore contract technical support for cloud deployment (the model is hers; cloud packaging can be outsourced).

---

### R10: Ontario Numeric Limits Delayed Beyond 2030
**Score:** 2 × 3 = 6

**Description:** Strategy is designed to NOT depend on numeric limits arriving on schedule. But the medium-term growth narrative benefits from regulatory urgency. If limits are delayed to 2035+, some CA buyers who were "preparing ahead" may reduce urgency.

**Mitigation:** This risk is explicitly acknowledged and priced into the base strategy. Revenue does not depend on numeric limits. Regulatory delay extends the voluntary adoption window — it does not eliminate demand.

---

## Risk Register Summary

| Risk | Score | Status | Owner | Review Date |
|------|-------|--------|-------|------------|
| R1: CA budget authority collapse | 25 | ACTIVE | Malak | Month 2 |
| R2: Guelph IP assignment blocked | 20 | ACTIVE | Both founders | Month 1 |
| R3: Farmer data sharing refusal | 16 | MONITOR | Both founders | Month 3 |
| R4: Corvian CA-specific launch | 12 | MONITOR | Malak | Quarterly |
| R5: MECP format rejection | 12 | ACTIVE | Malak | Month 1 |
| R6: Model accuracy insufficient | 12 | ACTIVE | Sister | Month 3-4 |
| R7: Deere platform encroachment | 8 | MONITOR | Malak | Quarterly |
| R8: CA consolidation delayed | 8 | MONITOR | Malak | Quarterly |
| R9: Sister academic conflict | 9 | ACTIVE | Both founders | Immediately |
| R10: Numeric limits delayed | 6 | ACCEPT | — | Annual |

---

*Cross-references: Assumptions underlying each risk → `assumptions-tracker.md`; Kill criteria thresholds → `kill-criteria.md`; Experiment designs to validate risks → `experiment-design.md`*
