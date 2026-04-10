# Validation Playbook: NutriTrace

**Phase:** 8 — Validation
**Project:** nutritrace
**Date:** 2026-04-09

---

## Purpose

This playbook sequences NutriTrace's validation activities into a 90-day action plan. It translates the experiments from `experiment-design.md`, risks from `risk-analysis.md`, and kill criteria from `kill-criteria.md` into a concrete weekly schedule.

The goal of the next 90 days is NOT to build a product. It is to validate the 3 most critical assumptions before making any significant product investment.

---

## 90-Day Validation Sequence

### Week 1: Foundation (Before Anything Else)

**Goal:** Resolve the two pre-commercial blockers that can't wait.

| Action | Owner | Output |
|--------|-------|--------|
| Sister reviews Guelph research/employment agreement for IP clauses | Sister | List of IP-relevant clauses; yes/no on commercialization freedom |
| Contact Guelph Research Innovation Office for preliminary discussion | Both | Understanding of licensing expectations |
| Register on MERX; set keyword alerts | Malak | Active monitoring pipeline |
| Register for WEAO Technical Symposium (April 12-14) | Malak | Conference registration confirmed |
| Confirm MECP contact at Environmental Monitoring and Reporting Branch | Malak | Contact name + email/phone |

**Gate:** IP situation assessed; MECP contact identified; WEAO registered.

---

### Week 2: WEAO — First Contact with CA Buyers

**Goal:** Meet 10+ CA Water Resources Managers; book 5+ follow-up discovery calls.

**WEAO preparation:**
- Bring: 1-page storm event chart (PWQMN seasonal sampling vs. NutriTrace continuous — mock Elora data); business cards; brief
- Message at conference: "We've built a field-level runoff monitoring service on the Guelph watershed model — want to see what your watershed looks like during a storm event?"
- Do NOT: pitch pricing; pitch the platform; bring a laptop demo
- DO: Collect contact info; ask one question: "What does your monitoring program miss during storm events?"

**After each conversation, note:**
- CA name + watershed
- What monitoring pain they expressed (if any)
- Follow-up commitment (yes/no)
- Initial signal on budget (did they mention it proactively?)

**Target:** 5 follow-up calls booked before leaving the conference

---

### Week 3-4: CA Budget Authority Test (Experiment 1)

**Goal:** Validate or invalidate CA discretionary monitoring budget.

| Action | Owner | Output |
|--------|-------|--------|
| Call 5 CA Water Resources Managers from WEAO contacts (or Conservation Ontario directory) | Malak | Budget authority interview results |
| MECP format inquiry call (Experiment 5) | Malak | MECP format acceptance confirmation or rejection |
| IP legal review with independent counsel | Both | Legal memo on commercialization rights |

**Script for CA calls:**
"I'm following up from WEAO. I wanted to ask you a few questions about your current monitoring program before showing you anything. [3 questions from Experiment 1 design.] ... What budget do you have for external watershed monitoring services this year?"

**After 5 calls, assess:**
- Are 2+ CAs able to identify any discretionary monitoring budget?
- If YES: Proceed to Experiment 4 (model demonstrations)
- If NO from all 5: Pivot to Experiment 1B (OFCAF delivery partner) and food brand prioritization

**Kill gate:** If 0 of 5 CAs can identify any budget → Hard Pivot (see `kill-criteria.md` K2)

---

### Month 2: Farmer Data and Model Credibility Tests

| Action | Owner | Target |
|--------|-------|--------|
| 5 farmer conversations via CA introductions (Experiment 3) | Both | Farmer data sharing assessment |
| 3-5 model demonstrations to CA contacts (Experiment 4) | Both | Credibility test; "would you use this in MECP submission?" |
| Follow up with food brand contact at McCain or Maple Leaf (if CA contacts suggest food brand connection) | Malak | First food brand introduction |

**Model demonstration kit (prepare before Month 2):**
1. Storm event chart: Elora OCRC data; show April 2024 spring runoff; daily P export estimates
2. MECP-formatted mock report: 3-page; actual format; mock data for a watershed parcel
3. Guelph peer-review paper: first page only (methodology section); hand it over
4. Data governance one-pager: what farmers share, what goes to CA, what stays private

**After each demonstration, ask:**
"If this were calibrated to your watershed, would you be comfortable using this data alongside your PWQMN records in an MECP submission?" Note the answer verbatim.

---

### Month 3: First Pilot Proposal and Model Validation

| Action | Owner | Target |
|--------|-------|--------|
| Submit first pilot proposal to 1-2 CAs who passed demo stage (Experiment 6) | Malak | Pricing reaction; procurement process initiated |
| Model accuracy pre-validation: run model against existing PWQMN data for target watershed | Sister | Accuracy report: deviation % from PWQMN empirical samples |
| Second round of CA outreach: referrals from WEAO contacts + Conservation Ontario directory | Malak | 5 new CA contacts in pipeline |
| Initiate food brand outreach (if 1+ CA pilot proposal submitted) | Malak | First food brand discovery call |

**Model accuracy validation:**
- Download PWQMN historical records for Thames River or Grand River watershed (publicly available)
- Run Guelph model against same time periods using publicly available farm data (Ontario NMP aggregate, OMAFRA crop records)
- Compare model P load estimates to PWQMN empirical samples at same monitoring stations
- Target: <15% deviation. >25% deviation = delay all CA sales until recalibrated.

---

## 30-Day, 60-Day, 90-Day Milestones

### 30-Day Milestone

**Must have:**
- IP situation assessed (Guelph agreement reviewed; licensing terms known)
- MECP data format confirmed acceptable OR pivot to supplemental positioning
- 5 CA discovery calls completed; budget authority question answered
- WEAO contacts followed up

**Green light to continue:** IP clear + 2+ CAs confirm budget exists
**Red flag:** IP blocked OR 0 CAs confirm any budget

---

### 60-Day Milestone

**Must have:**
- 5+ CA model demonstrations completed
- Farmer data sharing results: 3+ willing to participate
- First pilot proposal submitted
- Model accuracy pre-validation complete

**Green light to continue:** 2+ CAs engaged in pilot conversation; farmer test positive; model accuracy <20%
**Red flag:** <2 CAs interested; farmer test negative; model accuracy >25%

---

### 90-Day Milestone

**Must have:**
- 1 pilot contract signed OR 1 formal procurement process initiated
- First food brand discovery call completed
- Legal: IP assignment agreement drafted

**Green light to build:** 1 signed contract = build the product for that specific CA
**Red flag:** No signed contract + no procurement process = sales motion problem; diagnose before proceeding

---

## What NOT to Do in the First 90 Days

| Action | Why to avoid |
|--------|-------------|
| Build the full product | You don't know if the CA budget assumption is true yet |
| Hire a developer | Premature; sister's capacity and IP must be resolved first |
| Spend on branding / website | Won't be what closes first contracts; CAs close on Guelph validation and WEAO relationship |
| Target food brands before first CA demo | Credibility gap is too large without CA case study |
| Attend farm shows or farmer conferences | Wrong channel; anti-persona |
| Apply for VC funding | Too early; no product, no contracts, no traction |

---

## Validation Scorecard (Updated Monthly)

| Question | Month 1 | Month 2 | Month 3 |
|----------|---------|---------|---------|
| IP cleared for commercialization? | | | |
| MECP format accepted (any form)? | | | |
| CAs with confirmed budget (out of 5 interviewed)? | /5 | | |
| CA demos completed? | | /5 | |
| Farmer data sharing willing (out of 5 tested)? | | /5 | |
| Model accuracy vs. PWQMN samples? | | | |
| Pilot proposals submitted? | | | |
| Pilot contracts signed? | | | |
| Food brand conversations initiated? | | | |
| **Overall validation status** | | | |

---

*Cross-references: Experiments detail → `experiment-design.md`; Kill criteria thresholds → `kill-criteria.md`; Full risk register → `risk-analysis.md`; GTM week-by-week plan (parallel) → `go-to-market.md`*
