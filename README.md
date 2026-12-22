CNC QC
SQL quality control analysis of 10,000 CNC machining cycles to track defect rates, tool wear limits, and torque spikes.

 UK Mechanical & CNC Machining Quality Control (SQL Audit)

 Project Overview
A SQL-based Quality Control (QC) and Statistical Process Control (SPC) audit of **10,000 real CNC milling cycles** (UCI AI4I 2020 Dataset), structured around **ISO 9001** non-conformance and preventive maintenance workflows.

SQL Techniques Demonstrated
* **Aggregations & KPIs (`GROUP BY`, `ROUND`)**: Calculated First Pass Yield (FPY %) across product tolerance grades (`L`, `M`, `H`).
* **Conditional Disposition (`CASE WHEN`)**: Automated Quarantine vs. Rework routing based on failure root causes (Overstrain, Heat Dissipation, Tool Wear).
* **Common Table Expressions (`WITH` CTE)**: Bucketed continuous tool-wear minutes into lifecycle stages to identify critical failure thresholds.
* **Window Functions (`AVG() OVER`)**: Built a 5-part rolling average by product grade to detect real-time spindle torque spikes (>15 Nm).

 Key Findings & QC Recommendations
1. **First Pass Yield (FPY):** Low-grade (`L`) parts recorded the lowest FPY at **96.08%** (235 failures), compared to **97.91%** for High-grade (`H`) parts.
2. **Preventive Tool-Change Limit:** Failure rates remain stable (~2.2%–2.6%) up to 199 minutes of tool wear, then spike **6x to 15.36%** beyond **200 minutes** (45 direct tool-wear failures). **Action:** Mandate tool replacement at 200 minutes in the CNC Standard Operating Procedure.
3. **Real-Time Torque Alerts:** Rolling 5-part window functions isolated spindle torque jumps exceeding **30+ Nm** immediately preceding machine failures.

 Files in This Repository
* `qc_audit.sql` — Complete SQL script with all 4 QC audit queries.
