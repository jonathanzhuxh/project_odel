# OD/EL Data Modelling & Regulatory Report Automation

**Cutting regulatory month-end close from 6 days to 30 minutes with zero IT resources — by moving data cleaning from month-end to 5 minutes every working day.**

> **[▶ Launch Interactive Visual Case Study (EN / 中文)](https://jonathanzhuxh.github.io/Project_ODEL/)**  
> *Best for recruiters, hiring managers, and business leaders: includes a 22-day temporal calendar comparison, a clickable end-to-end flow map, a 5-layer data model explorer (with OD & EL sample rows), and the handover lesson that led to Project CRRA.*

> *Disclaimer: This repository contains no proprietary code or data. The institution is anonymised, and all diagrams and sample records are redrawn/synthetic.*

---

## 30-Second Executive Summary

| Dimension | Before (Inherited State) | After (OD/EL Daily Hygiene) |
|---|---|---|
| **Documentation & Model** | Zero SOP, zero data dictionary; OD & EL scattered across unrelated Excel files | **Unified 5-Layer Data Model** (Customer → Contract → Note → Movement → Guarantee) |
| **Monthly Close** | 6-day month-end scramble; errors discovered days before deadline | **30-minute automated close** (at a cost of ~5 min/day daily hygiene) |
| **Data Surprises** | Frequent late-stage reconciliation panic | **0 month-end surprises** across 13 consecutive months |
| **IT Dependency** | Blocked by COVID IT freeze | **0 IT resources required** (Alteryx + structured Excel SSOT) |

---

## System & Workflow Architecture

![OD/EL Data Flow](assets/odel_flow_light.svg)

- **Dual Feeds, One Structure:** High-frequency **OD** raw downloads run through a 5-minute daily Alteryx standardization workflow; low-volume **EL** deals (no system API) are entered manually straight into the exact same 5-layer model.
- **Single Modular Alteryx Engine:** Joins all 5 layers into one `Join Table`, runs a mandatory **Reasonableness Check** against raw source feeds and other teams' summaries, routes exceptions out, and branches into all **5 regulatory reports** (PBOC Daily / Monthly / Quarterly; NFRA Monthly / Quarterly).
- **Add a Report = Add a Branch:** Regulatory differences live only in downstream containers; the 5-layer data model never changes.

**Built with:** `Alteryx` `Excel`

→ **[Read Full Architecture & Design Decisions](ARCHITECTURE.md)**  
→ **[Read Philosophy: Daily Hygiene & What the Handover Revealed](PHILOSOPHY.md)**

---

## My Role

**Built in 2021.** I owned this project end to end, entirely solo. With no handover document, no SOP, and IT paralysed by COVID, I mapped the OD/EL data from scratch, designed the five-layer data model and daily/monthly/quarterly workflows, built all Alteryx automation and validation rules, wrote the documentation, and handed the system over.

---

## Outcomes

**Scope:** OD and EL reporting to two regulators (NFRA and PBOC), built on a single five-layer data model.

| Metric | Result |
|---|---|
| Month-end close time | **30 minutes** (down from 6 days)[^1] |
| Daily processing cost | **~5 minutes** per working day[^1] |
| Report types automated | **5** (PBOC daily / monthly / quarterly; NFRA monthly / quarterly) |
| IT resources required | **0**[^2] |
| Month-end data surprises | **0** over 13 months[^3] |

[^1]: Month-end close = time from the monthly trigger to the finished submission file and working paper. Before, this took six days of manual work; cleaning moved into the daily workflow at ~5 extra minutes per working day.
[^2]: No IT development or setup. I set up Alteryx and built all workflows myself.
[^3]: A month-end surprise is a data issue first discovered during the month-end close. Measured over 13 months during my tenure.

---

## What the Handover Revealed (Why This Is the Prequel to CRRA)

The handover on departure exposed a gap the automation hadn't addressed: colleagues who inherited the system could **run** it fluently, but couldn't **evolve** it when upstream formats changed. *Automation without capability transfer is not sustainable digitalisation — it is a dependency with a lower headcount.*

That gap became the central design constraint of my next project, **[Project CRRA](https://github.com/jonathanzhuxh/Project_CRRA)**, which scaled to 900+ reports, achieved zero handover disruption, and even outlived its software platform.

---

## Part of a Three-Project Trilogy

1. **Project ODEL (2021 — This Repo / Prequel)** — Real-world case study: Daily Hygiene & 5-layer data modelling (6 days → 30 min).
2. **[Project CRRA (2023–2024 — The Sequel)](https://github.com/jonathanzhuxh/Project_CRRA)** — Real-world case study: scaling Sustainable Digitalisation to 900+ reports across 20+ branches.
3. **[Project Applepie (Cross-Industry Blueprint)](https://github.com/jonathanzhuxh/Project_Apple_Pie)** — De-banked, cross-industry enterprise data operations blueprint distilling 10 methodologies into an AI + Python/SQL + White-Box Web Dashboard architecture.
