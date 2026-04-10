# Cost Structure: NutriTrace

**Phase:** 7 — Financial
**Project:** nutritrace
**Date:** 2026-04-09

---

## Cost Philosophy

NutriTrace is a bootstrapped, capital-efficient business targeting $300K-$500K ARR before seeking external capital. Cost structure is designed to minimize burn while preserving the ability to serve 2-5 institutional clients simultaneously.

The model already exists. This is NOT a research-and-development startup. It is a commercialization and deployment challenge. Cost structure reflects that reality.

---

## Fixed Costs (Year 1)

### Personnel

| Role | Year 1 Cost | Notes |
|------|-------------|-------|
| Malak (Commercial lead) | $0-$40K | Bootstrapped; deferred if possible; draw increases as ARR grows |
| Sister (Technical lead) | $0-$40K | Bootstrapped; deferred if possible; equity-compensated for IP |
| Part-time legal / contract counsel | $10K-$25K | Contract review, IP formalization, data sharing agreements |
| Part-time bookkeeping | $3K-$6K | Monthly; GST/HST registration + accounting |

**Total personnel (Year 1):** $13K-$111K depending on salary decisions

**Recommendation:** Both founders defer salary to $0 until first $100K ARR. At $100K ARR, each draws $30K/year. At $300K ARR, each draws $60K/year. At $500K ARR, raise to market-rate compensation and begin hiring.

### Infrastructure

| Item | Monthly | Annual |
|------|---------|--------|
| Cloud compute (model hosting, AWS/GCP) | $500-$1,000 | $6K-$12K |
| Data storage (watershed datasets, historical records) | $100-$300 | $1.2K-$3.6K |
| ECCC weather data API | Free (government data) | $0 |
| Ontario GeoHub GIS data | Free (government data) | $0 |
| Client portal hosting (lightweight) | $50-$200 | $600-$2.4K |
| Monitoring / alerting (uptime) | $50-$100 | $600-$1.2K |

**Total infrastructure (Year 1):** $8.4K-$19.2K/year

### Other Fixed

| Item | Annual |
|------|--------|
| Business incorporation + annual filings | $2K-$3K |
| Insurance (professional liability, tech E&O) | $5K-$10K |
| Software tools (GitHub, Notion, email, CRM) | $2K-$4K |
| Domain, website, basic marketing assets | $1K-$3K |

**Total other fixed:** $10K-$20K/year

---

## Variable Costs (Per Contract)

### CA Contract

| Item | Per CA | Notes |
|------|--------|-------|
| Watershed calibration (technical co-founder time) | $5K-$10K | 2-4 weeks at opportunity cost |
| GIS data preparation | $500-$1K | One-time; mostly automated |
| Farmer data collection (outreach, NMP integration) | $1K-$3K | CA facilitates; NutriTrace provides protocol |
| Legal (contract review, data sharing agreement) | $2K-$5K | Per contract |
| Report template customization | $500-$1K | Minimal per CA after first template built |
| **Total onboarding cost per CA** | **$9K-$20K** | Amortized over contract term |

**Year 2 improvement:** After first 3 CAs, calibration playbook reduces per-CA onboarding to $4K-$8K. Template reuse further reduces cost.

### Food Brand Contract

| Item | Per brand | Notes |
|------|-----------|-------|
| Supplier data integration | $3K-$8K | Depends on supplier data quality |
| Farmer consent protocol + data collection | $2K-$5K | Per watershed covered |
| ESG report template customization | $1K-$3K | First brand; reduces with template reuse |
| Legal (supply chain data sharing agreements) | $3K-$8K | More complex than CA agreements |
| **Total onboarding cost per food brand** | **$9K-$24K** | |

---

## Year 1 Budget Scenarios

### Scenario A: Minimal burn (both founders deferred salary)

| Category | Annual Cost |
|----------|------------|
| Personnel (legal, accounting only) | $13K-$31K |
| Infrastructure | $8.4K-$19.2K |
| Other fixed | $10K-$20K |
| Conference / sales (WEAO + follow-up) | $8K-$15K |
| Variable (2 CA onboardings + 1 food brand) | $27K-$64K |
| **Total Year 1 burn** | **$66K-$149K** |
| Revenue (base case: $350K) | $350K |
| **Net Year 1 operating result** | **+$200K-$284K (pre-salary)** |

### Scenario B: Partial salary ($30K each founder)

| Category | Annual Cost |
|----------|------------|
| Personnel (founders + legal + accounting) | $73K-$91K |
| Infrastructure + other fixed | $18.4K-$39.2K |
| Conference / sales | $8K-$15K |
| Variable (2 CA + 1 food brand) | $27K-$64K |
| **Total Year 1 burn** | **$126K-$209K** |
| Revenue (base case: $350K) | $350K |
| **Net Year 1 operating result** | **+$141K-$224K** |

**Target:** Scenario B is achievable with 2 CA contracts ($100K-$150K combined) + 1 food brand pilot ($150K). Reach $300K ARR and the business is cash-flow positive with partial founder salaries.

---

## Capital Requirements

**Current state:** Bootstrapped. No external capital.

**Year 1 capital need:** $0 if founders defer salary; $50K-$80K if partial salary from month 1 before first contracts close.

**If capital needed before first contracts:** Consider:
- NSERC Engage Grant (university-industry collaboration; $25K; aligned with Guelph partnership)
- Ontario Centres of Innovation (OCI) — market readiness grants for university spinouts
- NRC IRAP (Industrial Research Assistance Program) — $50K-$500K for tech commercialization
- FCC (Farm Credit Canada) — agtech grants; not a fit for pre-revenue but worth monitoring

**Seed raise target:** CAD $750K-$1.5M at $300K-$500K ARR (18-24 months from now)

**Use of seed capital:**
- Hire first technical employee (to reduce sister's bottleneck)
- Ontario sales acceleration (10-15 CA targets vs. 3-5 in Year 1)
- US market entry preparation (Ohio NPDES compliance output layer)
- Legal: US entity formation, patent filing on model application methodology

---

## Unit Economics Summary

| Metric | CA Channel | Food Brand Channel |
|--------|-----------|-------------------|
| Average ACV | $75K | $200K |
| Onboarding cost | $9K-$20K | $9K-$24K |
| Annual infrastructure cost per client | $2K-$4K | $3K-$6K |
| Gross margin (Year 1) | ~55-65% | ~60-70% |
| CAC | $5K-$8K | $1.5K-$3K |
| LTV (3yr, 90% retention) | $200K | $540K |
| LTV:CAC | 25-40x | 100-180x |
| Payback period | 2-3 months post-contract | 1-2 months post-contract |

**Note:** All unit economics are LOW confidence estimates. Validate ACV with first 3 contracts; validate gross margin with first 12 months of operating actuals.

---

*Cross-references: Revenue model detail → `revenue-model.md`; Financial projections across scenarios → `projections.md`; Build cost inputs → `product/feature-prioritization.md`*
