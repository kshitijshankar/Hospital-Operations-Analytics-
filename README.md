# 🏥 Hospital Operations Analytics Dashboard | Power BI

> An interactive business intelligence project concept for monitoring hospital operations through patient flow, bed utilization, department performance, ward capacity, and operational KPIs.

<p align="center">
  <img src="screenshots/dashboard_overview.webp" alt="Hospital Operations Analytics overview dashboard" width="100%">
</p>

<p align="center">
  <b>Microsoft Power BI</b> · <b>Healthcare Analytics</b> · <b>Operations Management</b> · <b>Data Visualization</b>
</p>

---

## 📌 Project Overview

**Hospital Operations Analytics** is designed to bring key hospital activity and resource-utilization indicators into a single reporting experience. The dashboard concept helps hospital administrators and operations teams review patient movement, monitor bed availability, compare department-level activity, understand ward capacity, and track operational performance.

The report is organized into six pages:

1. **Overview** – a high-level snapshot of hospital activity and performance.
2. **Patient Flow** – admissions, discharges, patient status, and movement trends.
3. **Bed Utilization** – occupied and available beds, occupancy trends, and utilization by ward.
4. **Department Analysis** – patient volume, department contribution, and average length of stay.
5. **Ward Management** – ward-level capacity, occupancy, and bed availability.
6. **Operational KPIs** – key performance indicators, target comparisons, and monthly trends.

## 🎯 Project Objectives

- Monitor patient admissions, discharges, and treatment status.
- Track total beds, occupied beds, available beds, and occupancy rates.
- Compare patient volumes and operational performance across departments.
- Identify wards with high occupancy and limited bed availability.
- Monitor hospital KPIs such as average length of stay, readmission rate, patient turnover, and discharge rate.
- Present operational information in a clear, decision-support dashboard layout.

## 🧰 Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard design and data visualization |
| Power BI Project (`.pbip`) | Project-based report format |
| GitHub | Version control and project portfolio hosting |

> Add SQL, Excel, Power Query, DAX, or other technologies to this list only if they were actually used in your implementation.

---

## 📊 Dashboard Pages & Screenshots

### 1. Overview Dashboard

The landing page provides a consolidated view of hospital operations. It brings together headline metrics and high-level visuals so users can quickly understand overall patient activity and resource utilization.

**Key elements illustrated:**
- Total patients
- Bed occupancy rate
- Average length of stay
- Admissions and discharges
- Monthly admissions-versus-discharges trend
- Patient status distribution
- Department-wise patient volume
- Ward capacity and availability

<p align="center">
  <img src="screenshots/dashboard_overview.webp" alt="Overview dashboard showing hospital-wide KPIs and operational summaries" width="100%">
</p>

### 2. Patient Flow

This page focuses on the movement of patients through the hospital and provides a view of admissions, discharges, and patients currently receiving treatment.

**Key elements illustrated:**
- Total patients
- Admissions and discharges
- Average length of stay
- Patients in treatment
- Monthly patient-flow trend
- Admissions by patient type
- Average daily patient flow
- Admission-versus-discharge comparison
- Key patient-flow insights

<p align="center">
  <img src="screenshots/patient_flow.webp" alt="Patient Flow dashboard showing admissions, discharges, and patient movement" width="100%">
</p>

### 3. Bed Utilization

This page is intended to help monitor hospital bed resources and identify utilization patterns across wards and departments.

**Key elements illustrated:**
- Total beds
- Occupied beds
- Available beds
- Bed occupancy rate
- Average length of stay
- Monthly bed occupancy trend
- Occupied-versus-available bed status
- Occupancy by ward
- Bed utilization by department
- Ward-wise comparison of total, occupied, and available beds

<p align="center">
  <img src="screenshots/bed_utilization.webp" alt="Bed Utilization dashboard showing occupancy trends and available beds" width="100%">
</p>

### 4. Department Analysis

This page compares patient activity and selected performance measures across hospital departments.

**Key elements illustrated:**
- Total patients and number of departments
- Average length of stay
- Bed occupancy and readmission rate
- Patient volume by department
- Department share of total patients
- Average length of stay by department
- Department-wise patient, admission, and discharge summary
- Department-level occupancy comparison
- Key department insights

<p align="center">
  <img src="screenshots/department_analysis.webp" alt="Department Analysis dashboard comparing patient volume and department performance" width="100%">
</p>

### 5. Ward Management

This page focuses on ward-level capacity planning and bed distribution. It can help operations teams identify wards that are approaching capacity and review available resources.

**Key elements illustrated:**
- Total wards and total beds
- Occupied and available beds
- Overall occupancy rate
- Ward-wise bed utilization
- Bed distribution by ward
- Ward capacity and availability table
- Monthly ward occupancy trends
- Key ward-level insights

<p align="center">
  <img src="screenshots/ward_management.webp" alt="Ward Management dashboard showing ward capacity and occupancy" width="100%">
</p>

### 6. Operational KPIs

This page provides a performance-monitoring view of important hospital operational indicators and compares current values with previous periods or targets.

**Key elements illustrated:**
- Bed occupancy
- Average length of stay
- Readmission rate
- Patient turnover
- Discharge rate
- Monthly KPI trends
- Current-period versus previous-period summary
- KPI performance against targets
- Key operational insights

<p align="center">
  <img src="screenshots/operational_kpis.webp" alt="Operational KPIs dashboard showing hospital performance indicators and targets" width="100%">
</p>

---

## 🔎 Business Questions This Dashboard Can Help Explore

- How many patients were treated during the selected period?
- Are admissions increasing or decreasing over time?
- How do admissions compare with discharges?
- What proportion of beds is currently occupied?
- Which wards have the highest occupancy?
- How many beds are available across the hospital?
- Which departments handle the highest patient volumes?
- Which departments have longer average stays?
- How are readmission and discharge rates performing against targets?
- Which operational indicators may require further investigation?

## 🗂️ Repository Structure

```text
Hospital-Operations-Analytics/
│
├── README.md
├── HospitalOps.pbip
│
└── screenshots/
    ├── dashboard_overview.webp
    ├── patient_flow.webp
    ├── bed_utilization.webp
    ├── department_analysis.webp
    ├── ward_management.webp
    └── operational_kpis.webp
```

**Power BI project note:** Keep the `.pbip` file together with the companion report and semantic-model folders generated by Power BI. If your complete project contains folders such as `HospitalOps.Report` and `HospitalOps.SemanticModel`, add those folders to the repository as well. Do not upload only the `.pbip` descriptor and expect the complete report to open.

## ▶️ How to Open the Power BI Project

1. Install Microsoft Power BI Desktop.
2. Clone or download this repository.
3. Ensure the `.pbip` file and all companion Power BI project folders are present in the same project directory.
4. Open `HospitalOps.pbip` in Power BI Desktop.
5. Configure any required data-source paths and credentials.
6. Refresh the model and confirm that all visuals and report pages load.
7. Test slicers, filters, cross-highlighting, and other report interactions.

## 📌 Data & Screenshot Disclaimer

The screenshots in this repository are **illustrative Power BI-style dashboard mockups** supplied as visual references for the project documentation. The numbers, charts, trends, and insights shown in the images are sample content and have not been verified against a live hospital dataset or a functioning Power BI semantic model.

The `.pbip` descriptor supplied for this README references `HospitalOps.Report`; however, the companion report definition, semantic model, and source data were not included in the available project files when this package was prepared. Therefore:

- Do not present the sample values as real hospital results.
- Do not describe the mockup screenshots as live captures from Power BI Desktop.
- Add the complete Power BI project folders before claiming the report is fully runnable.
- Replace the illustrative screenshots with exported screenshots from the finished report when available.
- Document the real dataset, data dictionary, measures, and refresh process once confirmed.

## ✅ Final Checklist Before Publishing to GitHub

- [ ] Add the complete `.pbip` project, including report and semantic-model folders.
- [ ] Confirm the report opens successfully in Power BI Desktop.
- [ ] Connect or include an appropriately licensed and shareable dataset.
- [ ] Validate all DAX measures and KPI calculations.
- [ ] Test date, department, and ward slicers.
- [ ] Verify chart labels, totals, percentages, and target thresholds.
- [ ] Replace mockup images with actual report screenshots if the report has been implemented.
- [ ] Remove confidential, personal, or patient-identifiable information.
- [ ] Add dataset attribution, licensing, and source details.
- [ ] Update the author and portfolio links below.

## 👤 Author

**Kshitij Shankar****  
Aspiring Data Analyst | Power BI | SQL | Excel | Python

---

<p align="center">
  ⭐ If you find this project useful, feel free to star the repository!
</p>
