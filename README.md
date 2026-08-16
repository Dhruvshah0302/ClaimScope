# Healthcare Claims Scope Dashboard

A Power BI report analyzing a synthetic healthcare claims dataset across **Patients**, **Providers**, and **Claims** built to demonstrate end-to-end BI development: data modeling, DAX measure design, and dashboard/UX design for non-technical stakeholders.


---

## 📊 Project Overview

This project simulates a healthcare payer/provider network's claims operations and presents it across three purpose-built dashboards, each scoped to a distinct stakeholder question:

| Dashboard | Answers |
|---|---|
| **Patient Analysis** | Who are our patients demographics, risk, insurance mix, geography? |
| **Provider Analysis** | Who are our providers, how are they distributed, and how much are they utilized? |
| **Claims Analysis** | What's happening with the claims themselves — cost, outcome, network status, AR aging, processing speed? |

Each page was deliberately scoped to avoid metric overlap e.g., claim-level financial and outcome metrics (Denial Rate, AR Aging, Payment Ratio) live only on the Claims page, not duplicated onto the Provider page, even though both pull from the same underlying claims fact table.

---

## 🗂️ Data Sources

Three CSV files, structured as a star schema (`Patient_Data` / `Provider_Data` as dimensions, `Claims_Data` as the fact table, joined via `Patient_ID` and `Provider_ID`):

| File | Rows | Key Columns |
|---|---|---|
| `Patient_Data.csv` | 40,000 | Age, Age_Group, Gender, State, City, ZIP_Code, Insurance_Type, Insurance_Plan, Income_Group, Chronic_Patient, Risk_Level, Enrollment_Year |
| `Provider_Data.csv` | 5,000 | Provider_ID, Provider_Type, Provider_Specialty, Provider_City, Provider_State |
| `Claims_Data.csv` | 100,000 | Claim_ID, Patient_ID, Provider_ID, Service_Date, Claim_Date, Claim_Status, Service_Type, Diagnosis_Code, Procedure_Code, Claim_Amount, Allowed_Amount, Paid_Amount, Patient_Responsibility, Processing_Days, Network_Status, and more |

**Referential integrity:** 100% of `Provider_ID` and `Patient_ID` values in `Claims_Data` match their respective dimension tables no orphaned foreign keys.

---

## 🧪 How the Data Was Generated

This is a **synthetic dataset**, but its structure and field selection were deliberately modeled on how real-world healthcare claims data is actually structured and reported, rather than invented arbitrarily.

### Design basis: real-world claims data structure
Real healthcare claims data (medical, pharmacy, and dental) is generated from billing/administrative transactions and generally follows the standardized **X12 837/835** claim formats. It typically includes:

- **Demographics** — de-identified patient ID, age/birth year, gender, geographic region (state/ZIP)
- **Enrollment/eligibility** — insurance type (Commercial, Medicare, Medicaid, etc.), plan details, payer
- **Diagnosis information** — ICD-10 diagnosis codes (primary + secondary)
- **Procedure/service information** — CPT/HCPCS procedure codes, place of service, provider type/specialty
- **Encounter/visit details** — service date, admission/discharge dates, length of stay, claim type
- **Cost/utilization data** — billed amount, allowed amount, paid amount, patient responsibility (copay/coinsurance/deductible)
- **Provider/facility identifiers** — NPI-style ID, facility type

This project's schema (`Patient_Data`, `Provider_Data`, `Claims_Data`) mirrors that same field structure, which is why the dataset supports realistic revenue-cycle KPIs (denial rate, AR aging, network status, billing lag) rather than just generic dummy fields.

### Realism verified in the final data
- **Referential integrity** — every claim maps to a valid, pre-existing patient and provider (no orphaned keys)
- **Logical date sequencing** — `Claim_Date` is always on or after `Service_Date` (billing lag averages ~15 days, 0–30 day range, never negative)
- **Realistic claim outcome mix** — Paid 82.1% / Pending 9.9% / Denied 5.0% / Rejected 3.0%, broadly in line with industry-reported clean-claim and denial benchmarks
- **Realistic provider network composition** — Hospital (1,737), Clinic (971), Specialist (801), Pharmacy (753), Lab (492), Ambulance (246), across 13 specialties and 30 states
- **Plausible clinical coding** — real CPT procedure codes (e.g. 27447 total knee arthroplasty, 45378 diagnostic colonoscopy, 90792 psychiatric evaluation) and real ICD-10-style diagnosis codes, rather than placeholder text
- **Date range** — claims span Jan 2023 – Jan 2026 (~3 years), allowing for meaningful monthly/yearly trending

### Industry trends that informed which KPIs were prioritized
A review of current (2026) healthcare claims/RCM trends shaped which metrics this project focused on building:
- **Denial management is a major cost driver** — an estimated $262B in U.S. medical claims are initially denied each year, with the majority considered avoidable and a significant share never resubmitted. This is why Denial Rate, AR Aging, and Network Status became core KPIs here rather than an afterthought.
- **AI/analytics in claims operations is moving from pilot to production**, particularly for denial prediction and coding accuracy — reflected in this project's emphasis on Processing_Days as an analytical field.
- **Multi-source data integration** (claims + demographics + provider network) is increasingly standard in real-world healthcare analytics — mirrored here by the three-table Patient/Provider/Claims join rather than a single flat file.

---

## 📈 Key KPIs & DAX Measures

A sample of the measures built across the three dashboards:

**Provider Dashboard**
- `Total Providers`, `Total Patients Served`, `Avg Patients per Provider`
- `Total Encounters` (monthly trend), `Active Providers` (monthly trend)
- `Total Procedures`, `Avg Length of Stay`

**Claims Dashboard**
- `Total Claim Amount`, `Denial Rate`, `OON` / `INN` (network status split)
- `Outstanding AR`, `Days_Outstanding`, `Aging_Bucket` (0–30 / 31–60 / 61–90 / 91–120 / >120 days)
- `Claim_Processed_Date` (derived: `Claim_Date + Processing_Days`, used as a proxy resolution date)
- `Outstanding AR (Trend)` — a monthly snapshot-fact-table measure showing reconstructed AR balance over time

**Patient Dashboard**
- Patient counts by Age_Group, Insurance_Type, Risk_Level, Chronic_Patient status
- Geographic distribution by State/City/ZIP hierarchy

---

## 🛠️ Tools & Tech Stack

- **Power BI Desktop** — data modeling, DAX, report design
- **Power Query** — data shaping/cleanup
- **DAX** — calculated columns, measures, time-intelligence patterns (snapshot fact table for AR trend)
- Star schema data model (3 tables, single-direction relationships)

---

## 🚧 Problems Faced During the Project

A few real issues hit during development, kept here as honest documentation rather than a polished afterthought:

1. **Terminology confusion — "Age Group" vs. "AR Aging."** Patient `Age_Group` (a demographic band like `18-34`) and AR Aging buckets (days-outstanding bands like `0-30`) sound similar but measure completely different things. Caught and corrected before building the wrong chart.
2. **Misleading column name.** The provider ID field was originally sourced as `Hospital_ID`, despite covering Labs, Clinics, Pharmacies, and Ambulances too — renamed to `Provider_ID` to avoid misleading anyone building relationships off it later.
3. **Silent DAX failures from typos.** Filter conditions like `Claims_Data[Service_Type] = "InPatient"` (wrong casing) or `"Out of Newtwork"` (typo) don't error in DAX — they just silently return 0. Caught by cross-checking actual distinct values in the data before trusting any measure.
4. **`TODAY()` breaks on static/historical data.** Using `TODAY()` for AR aging made every claim look 200+ days old, since the dataset doesn't update. Replaced with a data-driven `MAX(Claim_Date)` snapshot reference instead.
5. **No explicit "claim resolved" date field.** AR aging and processing-time analysis needed a resolution date, which didn't exist in the raw data. Approximated as `Claim_Date + Processing_Days`, documented explicitly as an assumption rather than presented as verified fact.
6. **Power BI's Map visuals are disabled by default** in some installs (File → Options → Security → "Use Map and Filled Map visuals") — blocked geographic charts until manually enabled.
7. **Dual-axis scale mismatch.** Plotting `Claim_Amount` (billions) and `Claim_count` (thousands) on the same axis made the count bar visually disappear. Fixed by splitting them across Column y-axis and Line y-axis.
8. **Reading View was removed** from recent Power BI Desktop versions — button/bookmark testing now uses `Ctrl+Click` directly in the edit canvas instead.

---

## 📸 Screenshots

_Add exported images of each dashboard page here, e.g.:_
```
Snapshots/
├── Claims_Dashboard.png
├── Provider_Dashboard.png
└── Patient_Dashboard.png
```

---

## ⚠️ Disclaimer

All data in this project is **synthetic** and generated for demonstration purposes only. No real patient, provider, or claims records were used.
