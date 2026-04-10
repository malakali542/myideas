# Lean Canvas: NutriTrace

**Phase:** 4 — Strategy
**Project:** nutritrace
**Date:** 2026-04-09

---

## Problem

**Top 3 problems:**

1. **Peak runoff blindness.** Ontario's provincial water monitoring (PWQMN) collects ~4 grab samples per year. Storm events deliver 30% of annual phosphorus load in just 5% of time — these events are systematically missed. CAs have no field-level data when it matters most.

2. **Supply chain ESG black box.** 86% of food brand sustainability teams cannot accurately measure Scope 3 agricultural emissions. Supply chain visibility stops at Tier 1; what leaves individual supplier farms is unknown. Annual $5K-$20K audits are point-in-time snapshots — they don't prove continuous compliance.

3. **No pre-regulation data infrastructure.** Ontario has no numeric field-level runoff limits today. When they arrive (est. 2027-2030), CAs will need historical baseline data. Food brands need continuous, verifiable records to meet tightening retailer and investor ESG requirements. Neither group is building this infrastructure now.

**Existing alternatives (status quo):**
- PWQMN seasonal sampling (free, 30yr history, trusted — but downstream only, 4x/year, no field attribution)
- Manual supply chain audits ($5K-$20K/visit, annual, snapshot-only)
- Ontario NMP consultants (practice-based, no outcome measurement)

---

## Customer Segments

**Primary Segment 1: Ontario Conservation Authorities**
- 36 CAs (consolidating to 9 by early 2027)
- Entry targets: Thames Valley CA, Grand River CA, Upper Thames River CA (Southwest Ontario)
- Decision maker: Water Resources Manager + Executive Director
- Budget: MECP grants + municipal levies; $50K-$500K per contract range

**Primary Segment 2: Food Brand Supply Chain Sustainability Teams**
- Canadian food brands with Ontario supplier networks: McCain Foods, Maple Leaf Foods, Loblaw suppliers
- Decision maker: VP Sustainability / ESG Director + CPO + CFO
- Budget: $100K-$500K+/year; ESG and capex budgets
- Entry trigger: Annual ESG report cycle, investor pressure, retailer sustainability requirements

**Anti-segment:** Farmers directly. Wrong price point, distrust of compliance tools, high CAC. Reach via CA mandate or food brand supply chain programs.

---

## Unique Value Proposition

**One-sentence:**
*The only platform that predicts field-level N, P, K runoff in real-time — turning academically validated models into compliance-grade reports that conservation authorities and food brands can actually use.*

**Headline:** Continuous, verified nutrient compliance monitoring — from the field to the report.

**For CAs:** "Capture the storm events PWQMN misses. Build the historical baseline Ontario regulators will require. No new hardware required."

**For food brands:** "Replace your $15K annual farm audit with continuous, supplier-verified Scope 3 attribution data. Auditable. Continuous. Third-party independent."

---

## Solution

**Phase 1 MVP:**
1. **Predictive runoff model** — University of Guelph peer-reviewed ML model (calibrated at Elora OCRC); takes existing farm management data (NMP, soil type, cropping data, weather) and outputs field-level daily N, P, K runoff estimates
2. **Event capture layer** — Storm/peak event alerts and automated data capture when runoff risk is highest; fills the systematic gap in seasonal grab sampling
3. **Compliance-grade reporting** — CA-ready outputs formatted to MECP data standards; food brand-ready Scope 3 attribution reports ready for ESG disclosure
4. **Dashboard** — CA watershed overview + food brand supplier scorecard; no raw data dumps

**What it is NOT (Phase 1):** Hardware sensors, farm agronomy advice, carbon market platform, farmer-facing app.

---

## Channels

**CA Channel (Beachhead):**
1. WEAO Technical Symposium (April 12-14, 2026) — URGENT, immediate action
2. Conservation Ontario member directory — direct outreach, Water Resources Managers
3. MERX e-procurement — register and monitor Ontario water quality monitoring RFPs
4. Environmental consulting firm partnerships (ECOH, Blue Heron, Terrastory) — warm referrals into CA procurement

**Food Brand Channel (Year 1+):**
1. LinkedIn direct outreach — VP Sustainability at McCain, Maple Leaf, Loblaw
2. Guelph University ecosystem — warm introductions via research partnerships
3. CANZA (Canadian Agribusiness Alliance for Net-Zero Ag) — Year 2
4. BSR / Ceres sustainability networks — Year 2

---

## Revenue Streams

| Tier | Segment | Model | ACV |
|------|---------|-------|-----|
| CA Annual Contract | Conservation Authority | Annual SaaS + setup fee | $50K-$200K |
| Food Brand Program | Food brand supply chain | Annual program fee (per supplier network) | $100K-$500K |
| Phase 3: Data Layer | Agronomists + consultants | Per-seat access to compliance data layer | $5K-$20K/seat |

**Year 1 Revenue Target:** CAD $300K-$500K (2-3 CA pilots + 1 food brand pilot)

---

## Cost Structure

**Fixed (Year 1):**
- Founder salaries (if any): $0-$80K (bootstrapped)
- Cloud infrastructure (model hosting, data pipeline): $1.5K-$3K/month
- Legal (IP assignment, data sharing agreements, CA contract review): $10K-$25K
- Accounting + incorporation: $5K

**Variable (per contract):**
- Model calibration / onboarding per CA: $5K-$10K
- Data integration per food brand supplier network: $8K-$15K
- Ongoing support: $1K-$2K/month per contract

**Key cost driver:** Model calibration at new watershed sites is the highest marginal cost. Reduces with replication.

**Target gross margin:** 60-70% at Year 2 scale (see `financial/`)

---

## Key Metrics

| Metric | Year 1 Target | Why It Matters |
|--------|--------------|----------------|
| CA pilots signed | 2-3 | Validates beachhead; generates proof case for food brands |
| Food brand pilots signed | 1 | Validates second channel; anchors higher ACV trajectory |
| Farms covered (via CAs) | 50-100 | Model calibration scale; data moat begins |
| NPS from first CA contracts | >40 | Indicates renewal and referral potential |
| Model accuracy vs. lab samples | Within 10-15% | Regulatory credibility threshold |
| ARR at end of Year 1 | $300K-$500K | Capital efficiency milestone before external fundraise |

---

## Unfair Advantage

1. **Peer-reviewed academic model (Guelph).** Not off-the-shelf ML. A specific, published, validated model calibrated at Elora OCRC. Cannot be replicated by a competitor without equal academic investment. This is the core moat.

2. **Ontario-regulatory fluency.** Built by researchers who understand MECP data formats, CA procurement language, and Ontario-specific nutrient dynamics. Output is compliance-grade from day one — no gap between what the model produces and what regulators will accept.

3. **Founder structure.** Malak (commercial) + sister (technical/PhD researcher) = aligned IP + deep domain. No licensing gap, no science-translation gap, no arm's-length partnership risk. This is rare.

4. **First-mover in an uncontested channel.** No competitor currently sells to Ontario CA Water Resources Managers. Corvian is moving toward this space but is not there yet. Every CA relationship built now is a switching cost for when they arrive.

5. **Data network effect.** Every watershed modeled improves calibration accuracy for adjacent watersheds. More data = more accurate = more defensible. This compounds; a late entrant can't buy its way to equivalent data history.

---

*Cross-references: See `target-audience.md` for full persona detail, `competitor-landscape.md` for unfair advantage vs. each competitor, `market-analysis.md` for market size validation.*
