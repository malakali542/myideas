# Business Model: NutriTrace

**Phase:** 4 — Strategy
**Project:** nutritrace
**Date:** 2026-04-09

---

## Revenue Model

NutriTrace is an annual contract SaaS + services business. Revenue is recurring, contract-based, and channel-differentiated. There is no freemium tier and no self-serve.

### Tier 1: CA Annual Contract

| Component | Description | Price |
|-----------|-------------|-------|
| Annual SaaS license | Dashboard + continuous model outputs + report generation | $30K-$100K/year |
| Setup / onboarding fee | Model calibration to watershed, data integration, onboarding | $15K-$50K (one-time) |
| Annual support | Ongoing calibration updates, model maintenance, data QA | Included in license |

**ACV range:** $50K-$200K depending on CA size and watershed coverage
**Contract length:** 1-3 year initial; renewal presumed
**Payment terms:** Annual, invoiced at contract start; grant-cycle aligned
**Billing trigger:** Signed contract; deliverable milestone for onboarding fee

**Pricing rationale:** TRCA and comparable large CAs have total annual budgets of $10M+; environmental monitoring programs are 15-25% of total. Environmental consulting comparables run $16K-$50K/project. NutriTrace is priced as an ongoing monitoring program, not a one-time study.

---

### Tier 2: Food Brand Supply Chain Program

| Component | Description | Price |
|-----------|-------------|-------|
| Annual program fee | Scope 3 field attribution data for supplier network; ESG-ready reporting | $100K-$500K/year |
| Supplier network setup | Integration with farm management data from supplier base | $15K-$30K (one-time) |
| Per-supplier unit | Data coverage per enrolled supplier farm | Included in program fee up to N suppliers |

**ACV range:** $100K-$500K depending on supplier network size
**Contract length:** 2-year initial (annual ESG reporting cycle alignment)
**Trigger for expansion:** Supplier network growth; geographic expansion; new ESG disclosure requirements

**Pricing rationale:** Manual third-party farm audits cost $5K-$20K per visit, annually. A food brand with 50 key suppliers spends $250K-$1M/year on audit programs. NutriTrace replaces or supplements this with continuous data at comparable or lower annual cost, with 365x the data density.

---

### Tier 3 (Phase 3, Year 2+): Consultant/Agronomist Data Layer

| Component | Description | Price |
|-----------|-------------|-------|
| Agronomist API access | Per-seat access to anonymized watershed compliance data | $5K-$20K/year per seat |
| White-label reporting | Environmental consulting firms generating NutriTrace-powered reports for CA clients | Revenue share: 20-30% |

**Rationale:** Environmental consulting firms (ECOH, Blue Heron, Terrastory) already serve CAs. Rather than competing with them, NutriTrace becomes their data infrastructure — expanding distribution without proportional sales cost.

---

## Unit Economics

### CA Channel

| Metric | Estimate | Confidence |
|--------|----------|------------|
| ACV | $50K-$200K | Low (unvalidated; derived from CA budget analysis) |
| CAC | $5K-$8K | Low (extrapolated from B2G benchmarks) |
| LTV (3yr contract) | $150K-$600K | Low |
| LTV:CAC ratio | 25-75x | Low |
| Onboarding cost | $5K-$10K/CA | Medium |
| Gross margin | 60-70% at Year 2 scale | Medium |
| Sales cycle | 6-12 months | High |

**Note:** All financial estimates in this tier are LOW confidence pending first 3 CA conversations. ACV and CAC will shift materially. Do not plan around these numbers — validate first.

### Food Brand Channel

| Metric | Estimate | Confidence |
|--------|----------|------------|
| ACV | $100K-$500K | Low |
| CAC | $1.5K-$3K | Low (shorter cycle, lower CAC) |
| LTV (2yr initial) | $200K-$1M | Low |
| LTV:CAC ratio | 100x+ | Low |
| Onboarding cost | $8K-$15K | Medium |
| Gross margin | 65-75% at Year 2 scale | Medium |
| Sales cycle | 2-4 months | High |

---

## Revenue Projections

| Year | Conservative | Base | Optimistic | Key Assumptions |
|------|-------------|------|------------|----------------|
| Year 1 | CAD $150K | CAD $350K | CAD $500K | 2-3 CA pilots; 1 food brand pilot; 6-9mo sales cycle |
| Year 2 | CAD $750K | CAD $1.15M | CAD $2M | Year 1 CAs renew; 2-3 new CAs; 2-3 food brands |
| Year 3 | CAD $2M | CAD $3M | CAD $6M | Ontario consolidation complete; Ohio/Great Lakes States entry |

**Milestone-based note:** $1.15M ARR (referenced in opportunity doc) is a Year 2 outcome, not Year 1. Year 1 goal is proof of value, not scale.

---

## Cost Structure

### Year 1 Cost Targets (Bootstrapped)

| Category | Annual Estimate | Notes |
|----------|----------------|-------|
| Founder compensation | $0-$80K | Dependent on runway; may be deferred |
| Cloud infrastructure | $18K-$36K | Model compute, data pipeline, hosting |
| Legal (IP, contracts, data agreements) | $10K-$25K | One-time + per-contract review |
| Accounting / incorporation | $5K | One-time |
| Sales / conference (WEAO, Conservation Ontario) | $8K-$15K | Conference fees, travel, outreach |
| Model calibration (per new CA) | $5K-$10K each | Variable cost |
| **Total Year 1 burn (excl. compensation)** | **$46K-$91K** | Bootstrappable if salary deferred |

### Path to Positive Unit Economics

- At 2 CA contracts ($100K combined ACV) + 1 food brand pilot ($100K): **$200K ARR covers all non-salary operating costs**
- At $300K ARR: **positive operating cash flow if founders take minimal salary**
- At $500K ARR: **target capital raise milestone (seed round, CAD $750K-$1.5M)**

---

## Scalability Analysis

**What scales without proportional cost increase:**
- The model itself — additional watersheds are additive calibration, not rebuilds
- Dashboard and reporting layer — code once, deploy across all clients
- Data pipeline — cloud infrastructure scales with usage, not with headcount

**What does NOT scale automatically:**
- CA onboarding — each new watershed requires calibration work (estimated 2-4 weeks per CA)
- Regulatory interpretation — Ontario-specific compliance output requires manual review of new MECP requirements
- Sales cycle — government procurement still requires relationship building; can't automate the RFP process

**Scaling constraint mitigation:**
- Environmental consulting firm channel extends reach without proportional sales headcount
- Playbook-ized onboarding (target 2-week CA onboarding by Year 2)
- US expansion (Ohio) reuses same model with NPDES compliance output layer (not a full rebuild)

---

## Key Partnerships

| Partner | Role | Strategic Value |
|---------|------|----------------|
| University of Guelph | Academic validation, model origin, co-founder institution | Credibility with CAs; peer-review trail; potential research grant eligibility |
| Conservation Ontario | Member directory access, professional network, policy advocacy | Distribution into all 36 CAs; early warning on regulatory changes |
| OMAFRA / Ontario Government | NMP data access, MECP format alignment | Data access for model inputs; regulatory alignment |
| Environmental consulting firms (ECOH, Blue Heron, Terrastory) | Channel partner; client referrals; joint proposals | Access to CA procurement without full sales cycle for each RFP |
| Farm Credit Canada / Naya Ventures | Future investor alignment | Capital pathway once ARR validation is complete |

---

## Dependency Analysis

| Dependency | Risk Level | Mitigation |
|-----------|-----------|------------|
| Ontario CA budget authority post-mandate refocus | HIGH — most important unknown | Validate with 3 CA interviews before building sales motion |
| Ontario numeric limits timeline | MEDIUM — can't be planned around | Build for voluntary + regulatory anticipation; don't pitch "when limits arrive" as near-term certainty |
| Sister's availability as technical co-founder | HIGH — IP and model are in her head | Formalize IP assignment and technical documentation before first contract |
| MERX RFP volume (CA procurement) | MEDIUM | Register on MERX today; 30 days of monitoring gives historical RFP volume signal |
| Farmer data sharing willingness | MEDIUM-HIGH — supply chain and CA use cases both depend on it | Test with 3-5 farmers before product build; data governance design is critical |

---

*Cross-references: Revenue projections → `financial/projections.md`; Dependency risks → `validation/risk-analysis.md`; CA procurement detail → `target-audience.md`*
