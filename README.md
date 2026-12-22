# Delhi NCR Resale CRM Analysis — Case Study

An end-to-end **CRM funnel audit, Channel Partner (CP) segmentation, interactive 3x3 executive dashboard, and growth action plan** for a Delhi NCR resale real estate business. Built 100% natively in **Google Sheets** and exported for portfolio documentation, the analysis evaluates **2,710 scheduled site visits**, **240 onboarded Channel Partners**, **3 NCR cities**, **11 localities**, and **8 Relationship Managers (RMs)**.

> **Key Headline:** Just **37 high-efficiency CPs (15.4% of the network)** generated **59 of 71 final registries (83.1% of total sales)**, while **19 low-converting CPs** consumed **45.8% (1,240)** of all scheduled visits for only **5 registries (0.59% avg closing rate)**.

---

## Table of Contents

1. [Project Objective & Scope](#project-objective--scope)
2. [Dashboard Preview](#dashboard-preview)
3. [Tools & Tech Stack (Used vs. Not Used)](#tools--tech-stack-used-vs-not-used)
4. [Methodology — How It Was Built](#methodology--how-it-was-built)
5. [Workbook Architecture (11 Tabs)](#workbook-architecture-11-tabs)
6. [Key Metrics & Insights](#key-metrics--insights)
7. [Data Quality Issues & CRM Gaps](#data-quality-issues--crm-gaps)
8. [5-Point Quick Action Summary](#5-point-quick-action-summary)
9. [Detailed Action Plan & Projected Impact](#detailed-action-plan--projected-impact)
10. [Repository Structure & How to View](#repository-structure--how-to-view)
11. [Limitations & Future Scope](#limitations--future-scope)

---

## Project Objective & Scope

The goal of this analysis is to diagnose why only **2.62%** of scheduled site visits convert into registered property deals and to deliver concrete CRM, CP, and operations recommendations.

- **Core Questions Answered:**
  - Where exactly are visits dropping off across the CRM funnel (`Scheduled` → `Done` → `Revisit` → `Offer` → `Booked` → `Registered` / `Forfeited`)?
  - Which Channel Partners drive fast, clean closures versus which ones drain visit bandwidth?
  - Does CP type (`Individual`, `Firm`, `Aggregator`) or mobile app adoption affect conversion?
  - How do cities, localities, property configurations, and RMs compare on closing efficiency and cancellations?
  - What CRM fields and data-hygiene gaps are hurting follow-ups and reporting accuracy?

---

## Dashboard Preview

![Delhi NCR Resale CRM Dashboard](dashboard.png)

**Dashboard Layout (Single-Screen Executive View, Zero Gridlines):**
- **Top KPI Strip (5 Cards):** Total Visits Scheduled (`2,710`) | Visits Done % (`64.91%`) | Overall Conversion % (`2.62%`) | Booking Forfeited % (`24.81%`) | Inactive CPs with 0 Visits (`52`)
- **3x3 Visual Grid (9 Charts):**
  1. **Row 1:** `CRM Funnel Drop-Off` | `Total CP's per Segment` | `Top Performing CP's`
  2. **Row 2:** `Property Config Sales` | `RM-wise Deal Outcomes` | `City-wise Performance`
  3. **Row 3:** `Society Liked Most` | `Locality wise registration` | `Gate rejected`

---

## Tools & Tech Stack (Used vs. Not Used)

This project was intentionally built with a **no-code spreadsheet workflow** so stakeholders can open, audit, filter, and share it immediately with zero software setup or licensing cost.

### What Was Used
| Tool / Technique | Purpose in This Project |
| :--- | :--- |
| **Google Sheets** | Primary workspace for data cleaning, structuring, Pivot Tables, formulas, KPI cards, and dashboard design |
| **Pivot Tables & Calculated Fields** | Multi-dimensional breakdowns (`cp_type`, `city`, `app_user`, `CP_Segment`, locality, RM) and safe ratio calculations |
| **Spreadsheet Formulas** | Logical/error-handling formulas (e.g., `=IFERROR(AVERAGE(Avg_Days_to_Close), 0)` to resolve `#DIV/0!` for Dormant CPs), conversion %, no-show %, and dynamic KPI roll-ups |
| **Google Sheets Charting** | Column, bar, pie, and donut charts with a unified burgundy/plum executive palette and clean gridline-free canvas |
| **Google Docs & PDF Export** | Structured written case study, 5-point quick overview, and detailed action plan (`crm_analysis_report.pdf`) |
| **Excel Export (`.xlsx`)** | Portable offline backup preserving all 11 workbook tabs (`crm_analysis_workbook.xlsx`) |
| **Git & GitHub** | Documentation, asset versioning, and portfolio presentation |

### What Was NOT Used
| Tool / Technology | Reason |
| :--- | :--- |
| **Python / Pandas / Jupyter** | Dataset size (2,710 visits, 240 CPs) fits cleanly inside Google Sheets, making interactive spreadsheet audits faster for non-technical teams |
| **SQL / Databases** | Data was supplied as flat workbook sheets rather than a live relational database |
| **Power BI / Tableau / Looker Studio** | A native Google Sheets dashboard keeps data, formulas, pivots, and visuals in one shareable link with zero BI licensing overhead |
| **Machine Learning / Predictive Models** | Focus is descriptive & diagnostic analytics plus operational CRM rules rather than predictive scoring |

---

## Methodology — How It Was Built

1. **Data Audit & Cleaning (`Visits`, `CP_Master`, `Properties`)**
   - Standardized inconsistent casing and extra spaces in `locality` names and normalized mixed formatting in `visit_id`.
   - Flagged missing/blank values instead of dropping rows blindly — identifying **108 unassigned RM visits** and **461 missing post-visit feedbacks** as real operational findings.
   - Checked schema completeness, surfacing missing `registry_date` and missing structured drop-off reason fields.

2. **CP Segmentation Framework (`CP_Analysis` & `CP_Master`)**
   All **240 CPs** were grouped into 5 mutually exclusive segments using visit volume, closing rate, forfeitures, and average days to close:
   - **Fast Closers:** `<= 15` avg days to close, `>= 4%` closing rate
   - **Hidden High-Potential:** `3–19` visits, `>= 8%` closing rate, `0` forfeitures
   - **High Visits, Few Bookings:** `20+` visits, `< 3%` closing rate
   - **Standard Active:** Remaining active CPs with scheduled visits
   - **Dormant:** `0` scheduled visits

3. **Metric Engineering & Error Handling**
   - Built Pivot Tables across `cp_type`, `city`, `app_user`, `CP_Segment`, `locality`, property config (`2BHK`, `3BHK`, `3BHK+S`, `4BHK`), and `RM`.
   - Kept formula outputs error-free (`#DIV/0!` on Dormant `Avg_Days_to_Close` handled via `IFERROR(AVERAGE(Avg_Days_to_Close), 0)` with `Custom` summarization; `#VALUE!` / text-formula overwrites resolved in `Locality_Analysis`).
   - Verified denominator consistency — distinguishing **Overall Done-to-Registry Closing % (`4.04%` = 71/1,759)** from **Overall Scheduled-to-Registry Conversion % (`2.62%` = 71/2,710)** and **Per-CP Avg Closing % (`3.47%` in segment pivot)**.

4. **Dashboard Design & Visual Hierarchy**
   - Placed 5 top-level KPI summary cards above a balanced **3x3 chart grid**.
   - Turned off sheet gridlines (`View → Show → Gridlines`) and applied one cohesive color palette so funnel drop-offs, CP skew, locality demand, and RM outcomes are readable on one screen.

5. **Insight Synthesis & Reporting**
   - Translated analytical findings into two stakeholder layers inside the PDF report: a **5-Point Quick Action Summary** (20-second scan) and a **Detailed 4-Section Case Study** covering CP profiling, funnel diagnostics, data gaps, and CRM-level action items.

---

## Workbook Architecture (11 Tabs)

| Tab Name | Description |
| :--- | :--- |
| `Executive_Summary` | High-level snapshot of core KPIs, headline insights, and key takeaways |
| `Dashboard` | Single-screen executive dashboard (5 KPI cards + 3x3 chart grid) |
| `Funnel` | End-to-end conversion stages from Scheduled Visits to Registered & Forfeited |
| `CP_Analysis` | Pivot breakdowns by `cp_type`, `city`, `app_user`, and `CP_Segment` |
| `Property_Analysis` | Performance across property configurations (`2BHK`, `3BHK`, `3BHK+S`, `4BHK`) |
| `RM_Analysis` | Deal outcome tracking (`Registered`, `Agreement pending`, `Forfeited`) across RM-01 to RM-08 |
| `Locality_Analysis` | Locality-wise visits, registrations, conversion %, society likes, and gate rejections |
| `Buyer_&_Deal_Insights` | Revisit impact, buyer feedback themes, token amounts, and discount comparisons |
| `Visits` | Cleaned raw visit-level CRM log (`2,710` scheduled visits) |
| `CP_Master` | Channel Partner master table (`240` CPs) with segment tags and closing metrics |
| `Properties` | Cleaned resale property inventory data |

---

## Key Metrics & Insights

### 1. End-to-End CRM Funnel
| Funnel Stage | Count | % of Scheduled | % of Visits Done | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **Scheduled Visits** | 2,710 | 100.00% | — | 100% CP-driven visits |
| **No-Shows** | 726 | 26.79% | — | Peaks in Indirapuram (33.68%) |
| **Gate Rejections** | 127 | 4.69% | — | Peaks in New Gurgaon (8.33% rate) & Greater Noida (19 visits) |
| **Cancellations** | 98 | 3.62% | — | Pre-visit drop-off total: 951 (35.09%) |
| **Visits Done** | 1,759 | 64.91% | 100.00% | 461 (26.21%) have blank feedback |
| **Revisits (1+)** | 535 | 19.74% | 30.41% | 1–3 revisits significantly lift closing rate |
| **Offers Made** | 141 | 5.20% | 8.02% | Close to booking count |
| **Booked** | 133 | 4.91% | 7.56% | Includes Registered, Pending & Forfeited |
| **Registered** | **71** | **2.62%** | **4.04%** | Final closed deals |
| **Agreement Pending** | 29 | 1.07% | 1.65% | 21.80% of bookings still open |
| **Forfeited** | **33** | **1.22%** | **1.88%** | **24.81%** booking forfeiture rate |

### 2. Channel Partner (CP) Segmentation (240 CPs)
| CP Segment | CPs (% Network) | Scheduled Visits | Visits Done | Booked | Registered | Forfeited | Avg Closing % | Avg Days to Close |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Fast Closers** | 10 (4.2%) | 377 | 248 | 47 | 28 (39.4%) | 11 | 15.11% | 7.63 |
| **Hidden High-Potential** | 27 (11.3%) | 201 | 147 | 38 | 31 (43.7%) | 0 | 23.83% | 15.93 |
| **High Visits, Few Bookings** | 19 (7.9%) | 1,240 (45.8%) | 760 | 15 | 5 (7.0%) | 8 | 0.59% | 18.60 |
| **Standard Active** | 132 (55.0%) | 892 | 604 | 33 | 7 (9.9%) | 14 | 0.20% | 23.58 |
| **Dormant** | 52 (21.7%) | 0 | 0 | 0 | 0 | 0 | 0.00% | — *(fixed `#DIV/0!`)* |
| **Total / Overall** | **240 (100%)** | **2,710** | **1,759** | **133** | **71 (100%)** | **33** | **3.47% avg** | **15.08** |

*Note: `Avg Closing %` reflects the Pivot Table average across CPs in each segment, whereas overall `Registered / Visits Done` across the entire funnel is `4.04%` (71/1,759).*

### 3. Performance by CP Type & App Usage
| Dimension | Category | Scheduled | Done | No-Show % | Booked | Registered | Forfeited | Closing % (Done→Reg) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **CP Type** | Individual | 1,550 | 1,019 | 25.68% | 86 | 43 | 22 | 4.22% |
| **CP Type** | Firm | 1,078 | 689 | 28.29% | 43 | 25 | 10 | 3.63% |
| **CP Type** | Aggregator | 82 | 51 | 28.05% | 4 | 3 | 1 | 5.88% |
| **App User** | No (`N`) | 1,433 | 939 | 27.08% | 74 | 38 | 19 | 4.05% |
| **App User** | Yes (`Y`) | 1,277 | 820 | 26.47% | 59 | 33 | 14 | 4.02% |

- **Takeaway:** Individual CPs contribute **60.6% (43/71)** of all registries and outperform Firms (`4.22%` vs `3.63%`). Mobile app usage currently shows **no meaningful impact** on closing rates (`4.02%` vs `4.05%`).

### 4. City & Locality Breakdown
| City | Scheduled | Done | No-Show % | Booked | Registered | Forfeited | Closing % (Done→Reg) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Noida** | 1,116 | 748 | 25.81% | 54 | 30 | 12 | 4.01% |
| **Gurgaon** | 928 | 585 | 26.83% | 41 | 21 | 11 | 3.59% |
| **Ghaziabad** | 666 | 426 | 28.38% | 38 | 20 | 10 | 4.69% |
| **Total** | **2,710** | **1,759** | **26.79%** | **133** | **71** | **33** | **4.04%** |

- **Registries by Locality (71 Total):** Greater Noida (`11`), Indirapuram (`9`), Noida Extension (`8`), Sohna Road (`7`), Dwarka Expressway (`7`), Golf Course Ext (`6`), Crossings Republik (`6`), New Gurgaon (`5`), Raj Nagar Extension (`4`), Noida Expressway (`4`), Central Noida (`4`).
- **Gate Rejections by Locality (127 Total):** Greater Noida (`19`, 15.0%), New Gurgaon (`16`, 12.6%), Golf Course Ext (`13`, 10.2%), Crossings Republik (`12`, 9.4%), Central Noida (`11`, 8.7%), Indirapuram (`11`, 8.7%), Raj Nagar Extension (`11`, 8.7%), Dwarka Expressway (`9`, 7.1%), Noida Extension (`9`, 7.1%), Sohna Road (`9`, 7.1%), Noida Expressway (`7`, 5.5%).

### 5. RM-Wise Deal Outcomes (Assigned RMs)
| RM | Registered | Agreement Pending | Forfeited |
| :--- | :---: | :---: | :---: |
| **RM-01** | 3 | 5 | 1 |
| **RM-02** | 12 | 3 | 7 |
| **RM-03** | 10 | 4 | 4 |
| **RM-04** | 10 | 6 | 1 |
| **RM-05** | 8 | 0 | 7 |
| **RM-06** | 8 | 4 | 7 |
| **RM-07** | 9 | 0 | 1 |
| **RM-08** | 9 | 7 | 4 |

*Note: Remaining `2` Registered and `1` Forfeited deals belong to unassigned RM rows (`108` total scheduled visits had no RM assigned).*
- **Key Observation:** `RM-02`, `RM-05`, and `RM-06` account for **21 of 33 forfeitures (63.6%)**, while `RM-04` and `RM-07` recorded only `1` forfeiture each — highlighting inconsistent buyer qualification.

### 6. Behavioural & Micro-Market Drivers
- **Revisit Multiplier (4.5x):** First-time visits (`0` revisits) convert at just **2.70%** (`33/1,224`), rising to **5.92%** on 1 revisit, **7.38%** on 2 revisits, and **12.31%** on 3 revisits.
- **Token Size vs. Forfeiture:** Registered deals had an avg token of **₹1.04 Lakh** vs **₹84.8k** for forfeited deals (~18% lower), while negotiated discount % was nearly identical (**5.70%** vs **5.58%**). This indicates cancellations stem primarily from casual bookings and loan/readiness gaps rather than pricing.
- **Feedback Themes:** *"Price high"* leads Greater Noida and Noida Expressway, *"Layout issue"* concentrates in Crossings Republik (**22.5%** of layout complaints), and *"Loan issue"* peaks in Noida Extension and Sohna Road.

---

## Data Quality Issues & CRM Gaps

1. **Unassigned RM Leads:** `108` scheduled visits (`3.99%`) had no assigned `rm_id`, dragging conversion down to `2.94%` of completed visits.
2. **Missing Post-Visit Feedback:** `461` of `1,759` completed visits (`26.21%`) had blank feedback because the CRM lets users mark visits `Done` without logging buyer response.
3. **Missing `registry_date` Field:** The CRM tracks `visit_scheduled_on` and `booking_date`, making it impossible to measure exact booking-to-registry turnaround SLAs for the `29` pending deals.
4. **No Structured Drop-Off Reason Fields:** Absence of mandatory `no_show_reason`, `gate_rejection_reason`, and `forfeiture_reason` fields prevents separating loan rejections from owner denials or buyer backing out.
5. **Inconsistent Raw Text:** Raw `locality` strings had casing/spacing variations and `visit_id` contained mixed formatting prior to cleanup.

---

## 5-Point Quick Action Summary

1. **Maintain Strict RM & Feedback Consistency:** Assign an RM to every visit (fixing 108 unassigned leads) and block marking visits `Done` without logging buyer feedback (eliminating 461 blank entries).
2. **Remove Dormant CPs:** Deactivate the **52 dormant CPs** with `0` scheduled visits to clean up CRM clutter and focus support on active partners.
3. **Reward Top-Performing CPs with Higher Bonuses:** Offer higher commission slabs, faster payouts, and priority inventory to the **37 top CPs** generating **83.1%** of sales.
4. **Focus More Visits & Listings on High-Performing Localities:** Prioritize sourcing and visits in high-demand, higher-converting pockets like Noida and Ghaziabad.
5. **Prevent No-Shows & Gate Rejections with Pre-Visit Follow-Ups & Permissions:** Run mandatory pre-visit buyer confirmation follow-ups and obtain advance owner and society gate approvals before every visit.

---

## Detailed Action Plan & Projected Impact

| # | Initiative | Target Problem | Illustrative Registry Upside* | Owner | Key CRM Changes |
| :---: | :--- | :--- | :---: | :--- | :--- |
| **1** | 2-Step Pre-Visit Confirmation & Zero Gate-Rejection SOP | 726 No-Shows (26.79%) & 127 Gate Rejections (4.69%) | +10 to +14 | CRM Ops Lead & RMs | Mandatory `buyer_confirmed_2hr` & `society_gate_approval` fields + 24h/2h reminders |
| **2** | ₹1,00,000 Token Floor & Pre-Booking Loan Vetting | 24.81% forfeiture rate (₹84.8k vs ₹1.04L avg token) | +10 to +12 | Deal Desk & RM Leads | Block `Booked` if `token_amount < ₹1,00,000` (without override); add `loan_pre_approved` & `cibil_checked` + 15d/30d pending alerts |
| **3** | 7-Day Family Revisit SLA for Warm Leads | Low 0-revisit conversion (2.70% vs up to 12.31%); 272/304 `'Liked'` buyers unclosed | +8 to +12 | Relationship Managers | Auto-create 7-day `Schedule Family Revisit` task on `Liked` / `Thinking` feedback |
| **4** | Mandatory CRM Hygiene & Drop-Off Logging | 108 unassigned visits, 461 blank feedbacks, missing SLA dates | +5 to +8 | CRM Admin & Team Leads | Round-robin `rm_id` assignment; mandatory `feedback`, drop-off reasons & `registry_date` |
| **5** | CP Tiering, Lead Reallocation & Locality Alignment | 45.8% visit bandwidth stuck in 19 low-converting CPs (5 registries) | +20 to +24 | CP Growth & Inventory Head | Auto-tag `cp_tier`, audit alert at 20 visits if `<3%`, floor-plan & loan-desk checklist tags |

*\*Illustrative scenario estimates totalling **+53 to +70 incremental registries**, derived by applying historical conversion baselines to target leakage reductions.*

---

## Repository Structure & How to View

```text
delhi-ncr-resale-crm-analysis/
├── README.md                     # Project documentation, methodology & findings
├── crm_analysis_workbook.xlsx    # Exported Google Sheets workbook (all 11 tabs + pivots)
├── crm_analysis_report.pdf       # Full written case study report & recommendations
└── dashboard.png                 # High-resolution snapshot of the 3x3 Dashboard tab
```

### How to Explore
- **Live Interactive Workbook:** `[https://docs.google.com/spreadsheets/d/1nKs3wRP-6hCi5h92-dtMDVASCn3cP-MOo7GM0QIf6IY/edit?usp=sharing]` *(Set to Viewer access)*
- **Offline Workbook:** Download `crm_analysis_workbook.xlsx` and open in Excel or upload to Google Sheets to inspect formulas, Pivot Tables, and charts across all 11 tabs.
- **Written Report:** Open `crm_analysis_report.pdf` directly inside GitHub's PDF viewer.

---

## Limitations & Future Scope

- **Static Snapshot:** Numbers reflect a single dataset snapshot rather than a live CRM feed.
- **No Turnaround Duration:** Booking-to-registry cycle times cannot be precisely calculated until `registry_date` is logged.
- **Illustrative Upside:** Action plan impacts are directional estimates, not guaranteed forecasts.
- **Next Technical Iteration (When Volume Scales):**
  - Move raw tables into **SQL (PostgreSQL / BigQuery)** with automated ETL validation rules.
  - Build a live **Looker Studio / Power BI** dashboard with date, city, locality, and CP-tier filters.
  - Use **Python (`pandas`, `scikit-learn`)** for cohort retention analysis and buyer/CP propensity scoring once historical volume grows.

---

*Note: All metrics in this repository come from an anonymized CRM sample dataset prepared purely for analytics and portfolio demonstration. No personal contact information is included.*
