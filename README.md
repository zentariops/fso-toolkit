# FSO Toolkit — Notion Database Template

**Version:** 1.0 — Clean Template (No Sample Data)  
**Standards:** NISPOM (32 CFR Part 117) · DCSA requirements  
**Notion Required:** Yes — any Notion workspace

---

## What's Included

12 pre-built Notion databases covering the complete FSO compliance lifecycle:

| # | Database | Purpose |
|---|----------|---------|
| 1 | **FSO Training Tracker** | Track all CDSE courses (IS011–SYS401) per employee |
| 2 | **Employee Clearance Records** | PCLs, investigation types, training dates, expiry tracking |
| 3 | **Classified Material Log** | Receipts, transfers, reproductions, destructions |
| 4 | **Classified Visitor Control** | Incoming/outgoing classified visits, briefings, approvals |
| 5 | **Insider Threat Reports** | Cases, suspicious contacts, adverse info, DCSA referrals |
| 6 | **Security Incidents** | Violations, deviations, losses, cyber events |
| 7 | **DCSA Reports** | All required DCSA submissions with due dates & tracking #s |
| 8 | **SPP Document Sections** | Progress tracker for all 17 SPP sections |
| 9 | **Self-Inspection** | Findings, severity, corrective actions, closure dates |
| 10 | **DCSA Liaison** | ISR meetings, inspections, communications log |
| 11 | **Physical Security** | Storage areas, alarms, access controls, inspections |
| 12 | **KMP & Facility Info** | Key management personnel, DUNS, CAGE, contracts, programs |

---

## Setup Instructions

### Option A: Import JSON (Recommended)
1. In Notion, create a new page
2. Search for **"Import"** → select **JSON**
3. Import each `.json` file from this package
4. Move each imported database under your FSO workspace page

### Option B: Manual Creation
Each `.json` file contains the full schema (`schema` key) and sample data (`rows` key). Recreate each database manually using the schema as a blueprint.

### Option C: API Restore
Use the Notion API with the database IDs listed in `manifest.json` to recreate pages programmatically.

---

## Database IDs (Live — Your Workspace)

| Database | Notion ID |
|----------|-----------|
| FSO Training Tracker | `33d640db-eada-81bb-9e58-f06580d93ea6` |
| Employee Clearance Records | `33d640db-eada-8164-b9ff-c47ba826cc57` |
| Classified Material Log | `33d640db-eada-81f6-b8b3-e788b6cabd35` |
| Classified Visitor Control | `33d640db-eada-81f7-9fa2-c69586630bde` |
| Insider Threat Reports | `33d640db-eada-81fe-8ca3-fb57c8fddf16` |
| Security Incidents | `33d640db-eada-81fc-aea0-dbde882e58c7` |
| DCSA Reports | `33d640db-eada-81ae-bf59-d547ca224fdf` |
| SPP Document Sections | `33d640db-eada-81ff-a8ac-f9c9aca2f186` |
| Self-Inspection | `33d640db-eada-81bc-a44f-d13a1c2c2973` |
| DCSA Liaison | `33d640db-eada-8132-a89d-e1812aa1ddf7` |
| Physical Security | `33d640db-eada-813b-89f6-eba58d6416cb` |
| KMP & Facility Info | `33d640db-eada-8193-902e-fb5993814327` |

> **Note:** IDs above are for the live workspace. For redistribution as a template, use the JSON schema files to import fresh databases.

---

## Companion Documents (workspace/fso/)

| File | Description |
|------|-------------|
| `fso-deliverables.md` | Full master list of every required document |
| `fso-operational-checklist.md` | Day 1–90 FSO operational checklist |
| `fso-90-day-learning-plan.md` | 4-phase 90-day training roadmap |
| `SPP-Template.md` | All 17 SPP section templates with prompts |

---

## Sample Data

This template has NO sample data — clean import only. (names, dates, tracking numbers) so you can see how data flows. Replace all test data with your facility's actual information before going live.

---

## For Resale / Redistribution

- Strip all sample data rows before packaging
- Use the `schema` field in each JSON file to recreate clean databases
- Update database IDs in `manifest.json` after import
- Bundle with the companion markdown documents in `workspace/fso/`

---

*Exported: 2026-04-09 | Product: FSO Toolkit by Zentari Systems*
