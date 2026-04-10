# Revenue Model: NutriTrace

**Phase:** 7 — Financial
**Project:** nutritrace
**Date:** 2026-04-09

---

## Revenue Architecture

NutriTrace generates revenue through three tiers, activated sequentially as the customer base grows. All revenue is B2B; no consumer or freemium components.

---

## Tier 1: CA Annual Service Contract

**Description:** Annual monitoring service for Ontario conservation authorities. Fee covers model calibration, data pipeline, continuous monitoring outputs, storm event capture, and compliance-grade reporting.

**Pricing structure:**

| Package | Scope | Annual Fee |
|---------|-------|-----------|
| Pilot (6-month) | Single sub-watershed; up to 20 farm parcels | $25K-$50K |
| Standard (annual) | Single watershed; up to 50 farm parcels; monthly + event reports | $50K-$100K/yr |
| Regional (annual) | Multi-watershed; up to 150 farm parcels; priority storm response | $100K-$200K/yr |

**Setup / onboarding fee (one-time):**
- Watershed calibration + data ingestion: $10K-$25K (charged at contract start)
- Included in pilot pricing; separate from annual fee in Standard/Regional

**Rationale:**
- Environmental consulting project comparables: $16K-$50K per government project
- CA environmental monitoring budgets: $150K-$500K/year total (TRCA public financials)
- MERX RFP analysis of comparable environmental monitoring contracts: $30K-$250K range
- Pricing positions NutriTrace as a program-level investment, not a line-item tool

**Payment terms:** Annual, invoice at contract start. Pilot payments may be milestone-based (50% at signing, 50% at 3-month report delivery).

**Revenue recognition:** Ratably over contract period (annual contracts). Onboarding fees recognized at delivery.

---

## Tier 2: Food Brand Supply Chain Program

**Description:** Annual supply chain monitoring program covering a food brand's Ontario supplier network. Fee covers Scope 3 attribution data, supplier field-level monitoring, ESG-ready reporting, and data governance framework.

**Pricing structure:**

| Package | Scope | Annual Fee |
|---------|-------|-----------|
| Pilot | 10-20 supplier farms; one watershed; annual Scope 3 report | $75K-$150K |
| Standard | 25-100 supplier farms; 1-2 watersheds; quarterly reports | $150K-$350K/yr |
| Enterprise | 100+ supplier farms; multi-watershed; real-time dashboard + quarterly board reports | $350K-$750K/yr |

**Network effect pricing note:** As the CA channel expands, food brand onboarding in the same watershed becomes lower-cost (CA data already collected). This should be reflected in Year 2+ pricing as a "watershed coverage" benefit.

**Rationale:**
- Annual third-party farm audit cost: $5K-$20K per farm × 50 farms = $250K-$1M/year
- NutriTrace Standard replaces this at $150K-$350K with 365x data density
- Food brand ESG software market: average ACV $50K-$500K for enterprise ESG platforms (EcoVadis, Sedex comparables)
- Canadian food brands (McCain, Maple Leaf) have ESG budgets of $500K-$5M/year based on public sustainability reports

---

## Tier 3: Consulting Firm Data License (Year 2+)

**Description:** Environmental consulting firms (ECOH, Blue Heron, Terrastory) license NutriTrace as their field-level data layer for CA client projects. White-label reporting available.

**Pricing structure:**

| Package | Scope | Fee |
|---------|-------|-----|
| Data access seat | Read access to NutriTrace-monitored watershed data | $5K-$15K/yr per seat |
| White-label reporting | NutriTrace reports with firm branding; firm adds services on top | 20% revenue share on CA contract value |
| Joint proposal | NutriTrace + consulting firm co-propose to CA; shared delivery | Split defined per project |

**Rationale:** This tier extends distribution without proportional sales cost. The consulting firm absorbs the CA procurement relationship management; NutriTrace provides the data infrastructure.

---

## Pricing Sensitivity Analysis

**CA price sensitivity:**
- Below $25K: Likely direct award; Executive Director can approve; faster cycle
- $25K-$100K: May trigger competitive RFP; standard Ontario government procurement threshold varies by CA
- Above $100K: Almost certain competitive procurement; 6-12 month cycle

**Recommendation:** Price pilots at $25K-$49K to stay below common RFP thresholds at smaller CAs. Use these as references to justify Standard/Regional contracts at larger CAs without competitive procurement delays.

**Food brand price sensitivity:**
- Decision makers (VP Sustainability + CFO) compare to existing audit spend
- If existing audit program costs $300K/year for 30-farm visits: NutriTrace Standard at $200K/year is an easy yes
- If food brand has no existing systematic measurement: harder sell; anchor on cost of future compliance gap

---

## Revenue Model Assumptions (Key)

| Assumption | Value | Confidence | Must validate by |
|-----------|-------|------------|-----------------|
| CA discretionary monitoring budget post-2024 refocus | $25K-$200K available | LOW | First 3 CA conversations |
| CA average ACV | $75K | LOW | First signed contract |
| Food brand average ACV | $200K | LOW | First food brand conversation |
| CA sales cycle | 6-9 months | MEDIUM | Month 9 |
| Food brand sales cycle | 2-4 months | MEDIUM | Month 12 |
| Gross margin (Year 1) | 55% | MEDIUM | Month 12 actuals |
| Net revenue retention (Year 2) | 90% | LOW | Year 2 renewal season |

---

## Competitive Pricing Benchmarks

| Competitor | Pricing | NutriTrace vs. |
|-----------|---------|---------------|
| Farmers Edge / Corvian | $1.50-$6.00/acre/year (farm-facing) | Not directly comparable; different buyer |
| KETOS | $800-$1,200/month hardware+SaaS bundle | NutriTrace higher ACV; different capability set |
| Manual farm audits | $5K-$20K/visit; annual | NutriTrace replaces at lower annual cost + more data |
| Environmental consulting projects | $16K-$50K/project | NutriTrace positions as ongoing program, not one-time project |
| PWQMN (status quo) | Free (government funded) | Position as complement, not replacement |

---

*Cross-references: ACV and CAC inputs → `business-model.md`; Revenue projections across scenarios → `projections.md`; GTM sequence that drives revenue → `go-to-market.md`*
