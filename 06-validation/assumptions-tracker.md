# Assumptions Tracker: NutriTrace

**Phase:** 8 — Validation
**Project:** nutritrace
**Date:** 2026-04-09

---

## How to Use This

Each assumption is ranked by criticality (how strategy-breaking if wrong) and assigned a validation method and deadline. Update "Status" column as validation occurs. If an assumption is invalidated, note what changed and which strategy documents need to be revised.

**Status codes:** UNVALIDATED | IN PROGRESS | VALIDATED | INVALIDATED | PIVOTED

---

## Tier 1: Strategy-Breaking Assumptions

*If any of these are wrong, major strategic pivot required.*

| # | Assumption | Criticality | Validation Method | Deadline | Status | Notes |
|---|-----------|------------|------------------|----------|--------|-------|
| A1 | Ontario CAs have discretionary budget for external nutrient monitoring post-April 2024 mandate refocus | CRITICAL | Interview 3-5 CA Water Resources Managers; ask directly about monitoring budget | Month 1-2 | UNVALIDATED | Most important unknown in the entire strategy |
| A2 | CA willingness to pay $25K-$100K for field-level runoff monitoring | CRITICAL | First CA pilot proposal negotiation | Month 3-6 | UNVALIDATED | LOW confidence; derived from budget analysis only |
| A3 | Farmers will share field-level data with CAs and food brands via NutriTrace | CRITICAL | Test with 3-5 Thames/Grand River farmers before product build | Month 2-3 | UNVALIDATED | If farmers refuse, both CA and food brand use cases collapse |
| A4 | Guelph model peer review is sufficient to clear CA "mistrust of models" objection | CRITICAL | First CA demonstration; ask explicitly "would you send this to MECP?" | Month 2-4 | UNVALIDATED | Primary adoption objection identified in research |
| A5 | IP is assignable to NutriTrace without Guelph University claim on commercialization | CRITICAL | Legal review of Guelph IP policy; sister's research agreement | Month 1 | UNVALIDATED | Must be resolved before any commercial contract |

---

## Tier 2: Business Model Assumptions

*If wrong, financial model needs revision but core strategy survives.*

| # | Assumption | Criticality | Validation Method | Deadline | Status | Notes |
|---|-----------|------------|------------------|----------|--------|-------|
| B1 | MECP will accept NutriTrace-format reports in provincial data submissions | HIGH | Contact MECP data standards team directly; verify format requirements | Month 1 | UNVALIDATED | If MECP rejects format, compliance value prop fails entirely |
| B2 | CA contract ACV range: $50K-$200K | HIGH | First contract negotiation | Month 4-8 | UNVALIDATED | Confidence: LOW |
| B3 | Food brand ACV range: $100K-$500K | HIGH | First food brand pilot proposal | Month 9-12 | UNVALIDATED | Confidence: LOW |
| B4 | CA procurement cycle: 6-9 months | MEDIUM | MERX RFP monitoring + first procurement experience | Month 6 | UNVALIDATED | Could be 12+ months for large CAs |
| B5 | Food brand procurement cycle: 2-4 months | MEDIUM | First food brand engagement | Month 10-14 | UNVALIDATED | Could be faster if CA proof case is strong |
| B6 | Gross margin achievable at 55-65% Year 1 | MEDIUM | 12 months of operating actuals | Month 12 | UNVALIDATED | Calibration cost per CA is the key variable |
| B7 | Net revenue retention >85% | MEDIUM | Year 2 renewal season | Month 18-24 | UNVALIDATED | No comparable benchmark available |

---

## Tier 3: Timing and Market Assumptions

*If wrong, timing of scale changes but opportunity still exists.*

| # | Assumption | Criticality | Validation Method | Deadline | Status | Notes |
|---|-----------|------------|------------------|----------|--------|-------|
| C1 | CA consolidation (36→9) completes by early 2027 as planned | MEDIUM | Monitor Ontario Government Conservation Authorities Act amendments | Ongoing | UNVALIDATED | Slippage extends sales window but doesn't eliminate it |
| C2 | Ontario numeric runoff limits arrive 2027-2030 | LOW | Monitor Ontario ERO monthly | Ongoing | UNVALIDATED | Cannot build business plan on this; confirmed in strategy |
| C3 | Corvian (Farmers Edge) does NOT launch CA-specific compliance tools in next 18 months | MEDIUM | Monitor Farmers Edge job postings + marketing materials quarterly | Quarterly | UNVALIDATED | Would compress competitive window significantly |
| C4 | John Deere does NOT add runoff monitoring for 18-24 months | LOW | Monitor Deere product roadmap announcements | Quarterly | UNVALIDATED | Analyst opinion only; no evidence either way |
| C5 | Canadian ESG Scope 3 mandatory disclosure timeline: 2028-2031 | LOW | Monitor CSA Group and federal ESG consultation | Ongoing | UNVALIDATED | Creates urgency for food brand channel |

---

## Tier 4: Operational Assumptions

*Assumptions about the execution of the plan itself.*

| # | Assumption | Criticality | Validation Method | Deadline | Status | Notes |
|---|-----------|------------|------------------|----------|--------|-------|
| D1 | Sister can dedicate sufficient time to MVP build alongside academic commitments | HIGH | Co-founder conversation about time allocation | Immediately | UNVALIDATED | Open intake assumption A2 |
| D2 | Model can be deployed on cloud infrastructure without major rearchitecture | MEDIUM | Technical co-founder assessment of cloud readiness | Month 1 | UNVALIDATED | |
| D3 | Model accuracy within 10-15% of lab samples in first Ontario watershed deployment | HIGH | Elora OCRC calibration validation before first CA pilot | Month 3-4 | UNVALIDATED | If accuracy is worse, must disclose before CA pitch |
| D4 | Malak has sufficient network to reach CA Water Resources Managers and food brand sustainability contacts | MEDIUM | WEAO conference + Conservation Ontario outreach results | Month 1-2 | UNVALIDATED | Open intake assumption A3 |

---

## Invalidation Response Protocol

When an assumption is marked INVALIDATED:

1. **Stop.** Don't proceed with dependent activities until the impact is assessed.
2. **Map dependents.** Which strategy documents, revenue projections, and GTM plans depend on this assumption?
3. **Assess severity.** Is this a Tier 1 break (pivot required) or Tier 2/3/4 adjustment?
4. **Decide:** Pivot the strategy, narrow the scope, or find an alternative path.
5. **Update.** Revise affected documents and update this tracker with what changed and why.

**Most likely Tier 1 invalidation scenario:** A1 is wrong — CAs have no discretionary budget post-mandate refocus.

**Response if A1 is invalidated:**
- Pivot primary beachhead to food brand supply chain (shorter cycle, less budget uncertainty)
- Approach CAs as a co-design partner / grant application co-author rather than paying customer
- Explore OFCAF as a funding mechanism that pays for CA monitoring programs (NutriTrace as delivery partner)
- Explore US entry earlier (Ohio NPDES is mandate-driven, not discretionary)

---

*Cross-references: Full confidence dashboard from research phase → `01-discovery/confidence-dashboard.md`; Experiments to validate assumptions → `experiment-design.md`; Kill criteria if assumptions fail → `kill-criteria.md`*
