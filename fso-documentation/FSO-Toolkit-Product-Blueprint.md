# FSO Toolkit — Product Blueprint
**Zentari Systems | Internal Planning Document**
*Last updated: 2026-04-01*

---

## 1. THE PROBLEM

FSOs at small/mid-size government contractors face:
- Confusing, scattered NISPOM requirements with no clear path to compliance
- Manual spreadsheets for training, visits, incidents — no central system
- DCSA audits with little warning; scramble to produce documentation
- High turnover of FSOs who take institutional knowledge with them
- No affordable, all-in-one compliance platform for sub-100-employee contractors
- CDSE training is free but there's no tooling built on top of it

**Market gap:** Enterprise GRC tools (RSA Archer, ServiceNow) are $100K+/year. Nothing exists between "spreadsheets and Word docs" and "enterprise GRC." That's the gap.

---

## 2. PRODUCT VISION

**"FSO Toolkit by Zentari Systems"** — The all-in-one compliance platform for government contractors who take security seriously.

Tagline candidates:
- *"Stay audit-ready, every day."*
- *"Your FSO command center."*
- *"Compliance without chaos."*

### Target Customer
- **Primary:** Small to mid-size cleared government contractors (5–200 employees)
- **Possessing facilities** (they store/handle classified material — higher compliance bar)
- **Non-possessing FCLs** (simpler but still need training, visits, insider threat)
- **Companies pursuing first classified contract** — FSO onboarding tool
- **MSPs/MSSPs** — white-label for serving multiple contractor clients

---

## 3. THE THREE-LAYER ARCHITECTURE

```
┌─────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                    │
│  Notion (MVP) → Web App (Phase 2) → GovCloud (Phase 3)  │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                    WORKFLOW ENGINE                       │
│  Automations · Alerts · NISPOM Checklists · DCSA Forms  │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                    SECURE DATA LAYER                     │
│  Notion API / PostgreSQL → FedRAMP Cloud → Audit Trail  │
└─────────────────────────────────────────────────────────┘
```

---

## 4. PRODUCT MODULES

### 🧭 Module 1: FSO Compass (Document & Compliance Management)
*The core product — everything in one place*

**Features:**
- Centralized SPP builder (guided, not just a template)
- Auto-validate SPP against NISPOM checklist before submission
- Version control for every SPP revision (NISPOM changes, new contracts)
- DCSA document repository — all filed reports, letters, visit packets organized by year
- Compliance calendar — DCSA reporting deadlines, annual training due dates, FCL renewal
- Role-based access — FSO, HR, Management, Auditor (read-only) views
- "Last reviewed" timestamps on every section — prevents stale procedures
- Export to PDF/Word for filing and signatures

**Security:**
- All documents classified (even if unclassified) — access-controlled
- Immutable audit log of who viewed/edited/exported what
- MFA enforced; SSO via Entra ID (Phase 2)
- Data encrypted at rest and in transit

---

### 🔬 Module 2: FSO Guard (Incident & Insider Threat Management)
*From incident to filed DCSA report in one flow*

**Features:**
- Incident intake form — employee submits tip → FSO reviews → DCSA report generated
- Pre-built DCSA report templates with auto-populated facility data
- Workflow: Incident → FSO Assessment → DCSA Verbal Notification → Written Report → Close
- Insider Threat case file builder — structured, legally defensible documentation
- Suspicious contact tracking with foreign entity flags
- Automated DCSA timeline alerts (24h, 5-day deadlines with reminders)
- Anonymous reporting option (Phase 2 — rotated TOR-based tip line)
- Incident trend analytics — spot patterns before they become audits

**Integrations (Phase 2):**
- DCSA eFMSS API (if/when available)
- HR system webhooks (terminations trigger debriefing workflow)
- DLP system alerts (classfied data leaving the network)

---

### 🎓 Module 3: FSO Academy (Training & Compliance Tracking)
*Nobody falls off the training compliance cliff*

**Features:**
- Employee self-service portal: view my clearances, complete my training, request a visit
- CDSE course tracking with automatic pass/fail logging
- Annual refresher training scheduler with automated reminders (30/14/7 days out)
- Training waiver tracker (when an employee takes a course late)
- FSO training roadmap per employee — what's due, what's overdue
- Compliance score dashboard: "Company is 87% current on annual training"
- New employee onboarding wizard — FSO guided checklist from Day 1
- Visit request workflow: cleared employee → FSO approval → visitor cleared → briefing delivered
- Debriefing workflow with automated DD-254 checklist on termination

**CDSE Integration:**
- CDSE transcript scraping (with employee authorization) — auto-populate training records
- CDSE course enrollment links embedded in platform
- Certificates auto-attached to employee records

---

### 🏛️ Module 4: FSO Vault (Records & Audit-Ready Filing)
*The "show me everything" button for DCSA inspections*

**Features:**
- Pre-staged DCSA inspection file — everything organized, ready to hand over
- Automatic annual self-inspection builder — runs through NISPOM checklist, scores facility
- Evidence attachment: photos of storage areas, logs, screenshots of eFMSS records
- Finding tracker: open findings → corrective actions → evidence of closure
- Auditor read-only access — give DCSA inspector a time-boxed view without exposing everything
- Records retention scheduler with auto-archive (NISPOM requires records for contract duration + 5 years)
- Export entire compliance package as a .zip with audit trail

---

### 📊 Module 5: Compliance Command Dashboard
*Real-time picture of program health*

**Metrics to track:**
- % of employees current on annual training (red/yellow/green)
- Days until next DCSA report deadline
- Open incident count and age
- Pending visitor requests
- Clearance expirations in next 30/60/90 days
- Last self-inspection date and open findings
- FCL status and next renewal
- Insider Threat training completion %

**Views:**
- FSO dashboard (operational)
- CEO/Management view (high-level compliance health)
- Auditor read-only view (pre-staged, time-boxed)

---

## 5. TECH STACK RECOMMENDATION

### MVP (Notion-based — build now, ship fast)
| Component | Tool | Notes |
|-----------|------|-------|
| Frontend/DB | Notion | Already set up, API connected |
| Workflow automations | Notion + n8n | Mike's n8n is already running |
| Document generation | Word/PDF templates | FSO templates already built |
| Email alerts | n8n + SMTP | Automated reminders |
| File storage | Supabase Storage | Already running (zentari-files bucket) |
| Monitoring | OpenClaw cron + health checks | Already operational |

**MVP limitations:**
- Notion is not FedRAMP — usable for commercial contractors, not DISA/FBI/DoD direct
- No immutable audit trail (Notion has edit history but not WORM-style)
- Rate limited at 3 req/sec on API

### Phase 2 (Web app for paying customers)
| Component | Tool | FedRAMP |
|-----------|------|---------|
| Frontend | Next.js + Tailwind | N/A |
| Backend | Supabase (existing) | SOC 2, pursue FedRAMP Moderate |
| Auth | Clerk or Auth0 + Entra ID | FedRAMP compatible |
| Database | Supabase PostgreSQL + RLS | SOC 2 |
| File storage | Supabase Storage + S3 GovCloud | FedRAMP (with GovCloud) |
| Monitoring | Datadog | FedRAMP Moderate |

### Phase 3 (GovCloud, for DoD/DISA customers)
| Component | Tool | FedRAMP |
|-----------|------|---------|
| Hosting | AWS GovCloud or Azure Government | Required |
| IAM | AWS IAM or Azure AD Gov | Required |
| Database | Aurora GovCloud | Required |
| Logging | AWS CloudTrail + CloudWatch | Required |
| SIEM | Splunk GovCloud or Elastic GovCloud | Required |
| Certification | FedRAMP Moderate Authorization | Target: Month 18 |

---

## 6. SECURITY & COMPLIANCE CERTIFICATIONS (Roadmap)

| Certification | Required For | Target |
|-------------|-------------|--------|
| SOC 2 Type II | Commercial SaaS, enterprise buyers | Month 6 |
| ITAR Compliance | Defense contractors handling ITAR | Month 6 |
| EAR Compliance | Export-controlled technology | Month 6 |
| FedRAMP Ready | Federal agencies, DoD subs | Month 12 |
| FedRAMP Moderate | Direct federal contracts | Month 18–24 |
| CMMC Level 2 | DoD contracts (rising requirement) | Month 18 |

---

## 7. ACCESS CONTROL MODEL

| Role | Access |
|------|--------|
| FSO | Full read/write — all modules |
| Alternate FSO | Full read/write — delegated sections |
| HR Manager | Employee records, training — no incident details |
| CEO/Management | Dashboard (read-only) — compliance score, no detail |
| Cleared Employee | My profile, my training, my visits — no one else's |
| External Auditor | Time-boxed read-only access — selected documents only |
| MSP/Partner FSO | Multi-client view — own clients only |

**MFA required for all roles. FSO and Alternate require PIV/CAC card (Phase 2).**

---

## 8. PRICING MODEL

### Tier 1 — FSO Starter (Free / $0–$49/mo)
- 1 FSO, up to 10 employees
- Basic SPP template
- Training tracker (manual)
- DCSA report templates (downloadable)
- Email support

### Tier 2 — FSO Professional ($149–$299/mo)
- 1 FSO, up to 50 employees
- All FSO Compass modules
- FSO Guard (incident management)
- FSO Academy (automated reminders)
- Notion workspace (dedicated)
- n8n automation included
- Chat support

### Tier 3 — FSO Enterprise ($499–$999/mo)
- Multiple FSOs, up to 200 employees
- All modules including FSO Vault
- Multi-role access control
- Dedicated audit-ready filing
- Quarterly FSO health check call
- Priority support

### Tier 4 — Managed FSO (Custom / market rate)
- Zentari acts as virtual FSO
- Full program management
- DCSA liaison
- Annual self-inspection execution
- On-site as needed
- For companies too small to hire a full-time FSO

---

## 9. Go-to-Market Sequence

### Now (This Week)
- [ ] Mike fills in FSO Toolkit templates for his own facility (personal use)
- [ ] Validate all templates against real NISPOM requirements
- [ ] Set up Notion workspace structure for FSO operations

### Month 1 — MVP
- [ ] Notion-based FSO Toolkit deployed for 1 real beta user (Mike's facility or a friend)
- [ ] Test FSO Compass + training tracking with real employees
- [ ] Collect feedback — what hurts most?

### Month 2–3 — Beta
- [ ] Sign 3–5 beta customers (free or deep discount) in exchange for feedback
- [ ] Build automated reminder workflow in n8n
- [ ] Add DCSA report auto-fill from Notion data
- [ ] Produce case study from first beta customer

### Month 4–6 — Launch
- [ ] Tier 1/Tier 2 pricing live
- [ ] Landing page: fsotoolkit.com or zentaritoolkit.com
- [ ] SEO content: "What is an FSO?", "NISPOM compliance checklist"
- [ ] LinkedIn content from Mike's profile (government contractor network)
- [ ] Outreach to DCSA ISRs (they sometimes recommend tools to facilities)

### Month 7–12 — Scale
- [ ] Tier 3 enterprise and Managed FSO offerings
- [ ] CMMC 2.0 module (becoming mandatory for DoD contracts — major selling point)
- [ ] Partner program for MSPs and cybersecurity VARs
- [ ] Begin FedRAMP readiness process

---

## 10. COMPETITIVE LANDSCAPE

| Competitor | Strength | Weakness |
|-----------|---------|---------|
| Spreadsheets + Word (status quo) | Free, familiar | No audit trail, easy to miss deadlines, single point of failure |
| RSA Archer | Enterprise grade | $150K+/year, requires 3-month implementation |
| ServiceNow Security Operations | Full GRC | $200K+/year, overkill for 50-person contractors |
| Crowdstrike / KnowBe4 | Training + awareness | No FSO-specific workflows, not compliance-focused |
| Manual compliance consultants | Expert guidance | $15K–$50K per engagement, no tooling between engagements |

**Our unfair advantage:** Built specifically for small-to-midsize DIB contractors. Not enterprise GRC, not generic training — purpose-built FSO tooling at a price that makes sense for 10–200 person companies.

---

## 11. RISKS & MITIGATIONS

| Risk | Likelihood | Mitigation |
|------|-----------|-----------|
| Notion violates ITAR/EAR | Medium | Phase 2: move to FedRAMP cloud; don't store ITAR-controlled data in MVP |
| DCSA doesn't approve tooling | Low | We're a tool, not a substitute for FSO judgment; don't market as "DCSA certified" |
| FedRAMP authorization too expensive | High | Start commercial/SOC2, pursue FedRAMP only when revenue justifies |
| Competitor builds it first | Medium | Move fast on beta customers; lock in early adopters |
| FSO customers don't trust the cloud | High | Offer on-prem option in Tier 3; emphasize data sovereignty |

---

## 12. BRAND & POSITIONING

**Name:** FSO Toolkit by Zentari Systems
**Website:** fsotoolkit.com (or zentaritoolkit.com)
**Tagline:** *Stay audit-ready, every day.*
**Positioning:** The affordable, all-in-one FSO compliance platform built for the mid-market DIB contractor. Not enterprise GRC. Not spreadsheets. Purpose-built for the FSO who needs to sleep at night.

**Colors / Identity:** Consistent with Zentari brand (Mike's logo already exists at `/workspace/zentari-dashboard/public/logo.jpg`)

---

## 13. IMMEDIATE NEXT STEPS

1. **This week:** Build the Notion FSO workspace — databases for employee clearance, training, visits, incidents
2. **This week:** Wire n8n automations — 30/14/7 day training reminders, DCSA deadline alerts
3. **This week:** Populate FSO Toolkit templates with Mike's real facility data
4. **Week 2:** Notion dashboard with compliance % tracker live
5. **Month 1:** Find 1 beta customer
6. **Month 2:** Add DCSA report auto-fill from Notion data

---

*This document is INTERNAL — Zentari Systems. Not for external distribution.*
