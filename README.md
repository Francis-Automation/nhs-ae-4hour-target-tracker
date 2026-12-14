# NHS A&E 4-Hour Operational Standard & Breach Analysis

## 1. Executive Summary & NHS Operational Context
Across UK NHS Emergency Departments (A&E), Trusts are monitored daily against the **NHS Constitutional 4-Hour Operational Standard**, which requires patients to be admitted, transferred, or discharged within **4 hours (240 minutes)** of arrival, alongside strict escalation tracking for **12-hour trolley waits (>720 minutes)**.

This project simulates an end-to-end NHS Urgent & Emergency Care BI reporting workflow across four East London hospital sites (**Royal London, Newham, Whipps Cross, and Mile End**) using **Python (`pandas`)**, **SQL**, and **Excel**.

---

## 2. Tech Stack & Workflow
* **Python (`pandas`) — `ae_breach_analysis.py`:** Ingests raw A&E attendance logs (`ae_attendances.csv`), deduplicates accidental repeat entries, standardizes site naming conventions, imputes missing wait times, and flags 4-hour (`>240m`) and 12-hour (`>720m`) operational breaches into `cleaned_ae_data.csv`.
* **SQL — `ae_queries.sql`:** Queries cleaned attendance records to evaluate site-level average waits, 4-hour compliance splits, 12-hour trolley wait escalations, and peak evening arrival surges (`18:00–23:00`).
* **Excel BI Dashboard — `ae_dashboard.png`:** Interactive PivotTable, `triage_category` Slicer (`Major`, `Minor`, `Resus`), and Clustered Bar Chart comparing breach vs. compliant pathways by hospital site.

---

## 3. Key Analytical Findings (n = 30 Unique Attendances)
* **Trust-Wide 4-Hour Compliance:** **50.0% (15 of 30)** of patients were seen within 240 minutes, while **15 pathways** breached the 4-hour threshold.
* **Acuity & Site Variation:**
  * **Royal London (Major Trauma Centre):** Recorded the highest average wait (**364.6 mins**) and **7 of 8** breaches, driven by high-acuity `Resus` and `Major` admissions.
  * **Whipps Cross:** Averaged **256.4 mins** across 7 attendances (**4 breaches**).
  * **Newham:** Averaged **199.1 mins** across 8 attendances (**4 breaches**).
  * **Mile End (Urgent Treatment Centre):** Averaged **100.7 mins** across 7 `Minor` attendances with **100% 4-hour compliance (0 breaches)**.
* **12-Hour Trolley Wait Escalations:** Identified **3 critical >720-minute breaches** requiring inpatient bed escalation (2 at Royal London, 1 at Whipps Cross), all occurring during evening peak hours (`20:00–21:00`).

---

## 4. Dashboard Preview
![NHS A&E 4-Hour Target Dashboard](ae_dashboard.png)

---

## 5. Information Governance & Data Privacy Notice
*All records in this repository (`ae_attendances.csv` and `cleaned_ae_data.csv`) are **100% synthetic** and created strictly for portfolio demonstration. No real patient identifiable information (PII) or live NHS Trust data is used, in full compliance with UK GDPR and NHS Data Security and Protection Toolkit (DSPT) standards.*
