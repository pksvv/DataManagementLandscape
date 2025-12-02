📘 PART 8 — RISKS, MITIGATIONS & LEADERSHIP ASK (3–4 pages)

This section clearly lays out the known risks in EBS → Fusion transition, along with the practical mitigation that keeps the program stable and predictable.

The risks are grouped into:
	1.	Data Risks
	2.	Integration Risks
	3.	Process/Design Risks
	4.	Reporting/MEC Risks
	5.	Organizational/Market Risks

⸻

–––––––––––––––––––––––––

8.1 DATA RISKS

–––––––––––––––––––––––––

⭐ RISK 1 — Poor Master Data Quality Enters Fusion

Meaning

Duplicate suppliers, incomplete employee data, invalid CoA segments from EBS may pollute Fusion.

Why It Matters

Fusion enforces stricter validations → bad data breaks:
	•	PO creation
	•	Invoicing
	•	Payments
	•	Approvals
	•	Tax filings

Examples
	•	Supplier without tax registration is rejected by Fusion
	•	Approver missing in hierarchy causes PO blocking

Mitigation

✔ Pre-migration cleansing
✔ Mandatory DQ rules per field
✔ Fusion validation during mock cycles
✔ Business Steward sign-offs

⸻

⭐ RISK 2 — Transaction Data Mismatch (Fusion ↔ EBS)

Meaning

During coexistence both systems must stay aligned.

Why It Matters

Mismatch = audit issue + reporting issue.

Examples
	•	GR/IR mismatch
	•	Missing invoices in EBS global report
	•	Payments posted in Fusion but not reflected in EBS reporting

Mitigation

✔ Daily reconciliation reports
✔ T-Data reconciliation dashboard
✔ Exception queues with SLA
✔ Batch monitoring automation

⸻

–––––––––––––––––––––––––

8.2 INTEGRATION RISKS

–––––––––––––––––––––––––

⭐ RISK 3 — Integration Failure Impacts Month-End Close

Meaning

If T-Data fails or downstream files fail, MEC numbers break.

Why It Matters

Finance escalations come immediately.
CFO cannot sign off financials.

Examples
	•	AP invoices missing in global report
	•	PO accrual mismatch
	•	Payments not flowing to treasury

Mitigation

✔ Pre-MEC freeze window
✔ Integration runbook
✔ Real-time alerts
✔ Auto-retry logic
✔ Dedicated MEC monitoring team

⸻

⭐ RISK 4 — Middleware Not Handling High Volume

Meaning

High-volume markets (US, India) can overload middleware.

Why It Matters

Large files may fail → missing data → broken approvals.

Examples
	•	US invoice file (500k+) chokes OIC/MuleSoft
	•	GST files (India) too heavy

Mitigation

✔ Parallel threading
✔ File splitting
✔ Cluster-based design
✔ Volume tests in SIT/UAT

⸻

–––––––––––––––––––––––––

8.3 PROCESS / DESIGN RISKS

–––––––––––––––––––––––––

⭐ RISK 5 — SOR Confusion (Fusion vs EBS)

Meaning

Markets may not know where to create suppliers/employees.

Why It Matters

Wrong SOR → duplicate records → approval failures → reporting mismatch.

Examples
	•	Supplier created in EBS incorrectly
	•	Market enters employee in both systems

Mitigation

✔ Fusion as mandatory SOR after Wave-1
✔ SOR playbook for markets
✔ Access lock in EBS for certain roles

⸻

⭐ RISK 6 — Localization Gaps (GST, SDI, Nota Fiscal)

Meaning

Some countries need mandatory localization at go-live.

Why It Matters

Non-compliance → government penalties.

Examples
	•	Missing IRN in India → invoice rejected
	•	SDI XML missing in Italy

Mitigation

✔ Localization-first market plan
✔ Regulatory SME reviews
✔ Country-specific mocks
✔ Local tax authority integration testing

⸻

–––––––––––––––––––––––––

8.4 REPORTING RISKS

–––––––––––––––––––––––––

⭐ RISK 7 — Global Reporting Breaks During Coexistence

Meaning

If Fusion↔EBS T-data sync fails, global dashboards show wrong numbers.

Why It Matters

CFO escalations
Tax filings incorrect
Spend analytics incorrect

Examples
	•	EU data missing from consolidated report
	•	US accrual mismatch

Mitigation

✔ T-Data monitoring
✔ Fusion posting vs EBS loading audit
✔ EBS remains global reporting hub in Phase-1
✔ No major reporting redesign in Wave-1

⸻

⭐ RISK 8 — Local OTBI Reports Not Matching EBS Global Reports

Meaning

Different timing windows cause mismatch.

Why It Matters

Markets complain “Fusion number alag, EBS number alag”.

Examples
	•	Invoice count mismatch
	•	Payment amount mismatch

Mitigation

✔ Clear “cut timing”
✔ Near-real-time sync
✔ Reconciliation logic per report

⸻

–––––––––––––––––––––––––

8.5 ORGANIZATIONAL / MARKET RISKS

–––––––––––––––––––––––––

⭐ RISK 9 — Market Readiness (People & Process Gaps)

Meaning

Some markets are not ready for Fusion processes.

Why It Matters
	•	Delayed approvals
	•	Training gaps
	•	Process breakdowns
	•	Incorrect master data

Examples
	•	India team not ready for new tax workflows
	•	EU markets confused about Fusion approvals

Mitigation

✔ Training waves
✔ Train-the-trainer model
✔ Simulated day-in-life sessions
✔ Fusion sandbox access

⸻

⭐ RISK 10 — Ops Team Overload (Monitoring Failures)

Meaning

Ops team may be unable to handle high integration complexity.

Why It Matters

Small Ops team + high complexity = integration backlog.

Examples
	•	50 OU feeds
	•	Heavy exception queues
	•	Dual-system monitoring

Mitigation

✔ Hybrid integration model
✔ Automated alerts
✔ Ops dashboards
✔ Role-based access

⸻

⭐ RISK 11 — Change Saturation in Markets

Meaning

Markets are dealing with too many changes (Concur/Ariba/GST/Treasury/Tax).

Why It Matters

Low adoption → higher errors → slow stabilization.

Examples
	•	GST 2.0 in India parallel with Fusion rollout
	•	Ariba upgrades happening together

Mitigation

✔ Phased communication
✔ One-page SOPs per market
✔ Cutover rehearsals
✔ Staggered go-lives

⸻

⭐ RISK 12 — Leadership Alignment Gaps

Meaning

If senior leaders are not aligned on SOR, reporting, integration strategy → teams become confused.

Why It Matters
	•	Slow decision-making
	•	Rework
	•	Project delays

Examples
	•	One leader says Fusion SOR
	•	Another says EBS SOR “for now”

Mitigation

✔ Monthly Steering Committee
✔ Clear architectural principles
✔ One alignment deck (your data management document!)

⸻

–––––––––––––––––––––––––

⭐ 8.6 LEADERSHIP ASK (FINAL PAGE)

–––––––––––––––––––––––––

This section clearly states what leadership must do to ensure success.

⸻

⭐ ASK 1 — Endorse Fusion as the Master Data SOR

This is a foundational decision.

✔ Removes ambiguity
✔ Prevents duplicate suppliers
✔ Simplifies integration
✔ Supports long-term Lumi strategy

⸻

⭐ ASK 2 — Approve Open-Only Transaction Migration

This accelerates go-live by 4–6 months.

✔ Cleaner data
✔ Lower cost
✔ Lower risk
✔ Easier reconciliations

⸻

⭐ ASK 3 — Approve Hybrid Integration Strategy (Clusters)

This makes rollout scalable and manageable.

✔ EU cluster
✔ US cluster
✔ APAC cluster
✔ OU-specific for India, Brazil, Italy

⸻

⭐ ASK 4 — Maintain EBS as Interim Global Reporting Hub

This protects MEC and CFO confidence.

✔ Stable financial close
✔ Zero disruption
✔ No reporting redesign in Wave-1

⸻

⭐ ASK 5 — Fund Dedicated Data Quality & Ops Team

Migration cannot succeed without people.

✔ Ops must monitor dual systems
✔ DQ team must cleanse pre-migration
✔ Reconciliation team must ensure MEC accuracy

⸻

⭐ ASK 6 — Enforce Governance Model

Governance ensures discipline.

✔ Change Advisory Board
✔ Master Data Council
✔ Architecture Review Board

⸻

⭐ ASK 7 — Leadership Support for Market Training

Markets must be trained to operate Fusion confidently.

✔ Train-the-trainer model
✔ Local language sessions
✔ Day-in-life simulations

⸻

⭐ ASK 8 — Sponsor Lumi/OAC End-State Planning

Fusion migration should align with long-term analytics vision.

✔ Unified data
✔ Predictive analytics
✔ AI-driven insights
✔ Global spend visibility

⸻

⭐ One-paragraph Leadership Close

“To deliver a safe, clean, scalable, and future-proof ERP ecosystem, we request leadership endorsement for Fusion as the single system of record, open-only migration, hybrid integration architecture, and EBS global reporting continuity during coexistence. These decisions reduce risk, accelerate rollout, ensure regulatory compliance, and prepare us for Lumi/OAC-powered analytics in the next 18–24 months.”

⸻

⭐ END OF PART 8 — FINAL SECTION COMPLETE