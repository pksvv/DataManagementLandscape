📘 PART 7 — RECOMMENDED ARCHITECTURE (HIGH-LEVEL + DETAILED)

(4–5 Page Equivalent, Clear, Conversational, Structured)

This section brings everything together — strategy, integrations, SOR, coexistence, reporting — into one coherent architecture that Amex can adopt with confidence.

The goal is to create a design that is:
	•	Simple
	•	Stable
	•	Scalable
	•	Compliant
	•	Future-ready

Architecture will be explained in 4 layers:
	1.	High-Level Target Architecture (Fusion as Core)
	2.	Detailed Layered Architecture (Process → Data → Integration → Analytics)
	3.	Coexistence Phase Architecture (Fusion + EBS + Lumi)
	4.	Data Flow ASCII Diagram (simple + leadership-friendly)

⸻

———————————————————––

7.1 HIGH-LEVEL TARGET ARCHITECTURE (Conceptual)

———————————————————––

This is the “one-slide story” — a clean, simplified view of how the future ecosystem looks.

⭐ Conceptual View (Simple Words)
	•	Fusion Cloud ERP becomes the center of all transaction processing (P2P, AP, Payments, Projects, FA).
	•	Fusion (and HCM) becomes the master data SOR (Supplier, Employee, CoA, Codes).
	•	EBS becomes a read-only global reporting system during coexistence.
	•	Lumi/OAC becomes the final analytical hub for all markets.
	•	Downstream systems (Tax systems, Treasury, Banking, Risk systems, Local ERPs) integrate via a hybrid cluster-based approach.
	•	A strong DQ & reconciliation layer sits between Fusion ↔ EBS ↔ Lumi.

⭐ One-line Description

Fusion → (Processes + Master Data) → T-Data → EBS → Lumi/OAC → Global Insights

⭐ High-Level Diagram (ASCII)

(Clean, leadership-friendly)

                ┌───────────────────────────┐
                │     Fusion Cloud ERP      │
                │  (P2P, AP, FA, Projects)  │
                └────────────┬──────────────┘
                             │
         Master Data (Supplier, Employee, CoA, Codes)
                             │
                             ▼
                 ┌────────────────────────┐
                 │    Downstream Systems  │
                 │ (Tax, Banks, Treasury) │
                 └────────────┬───────────┘
                             │
               Transaction Extracts (T-Data)
                             │
                             ▼
              ┌──────────────────────────────┐
              │      Oracle EBS (Read-Only)  │
              │ Global Reporting (Interim)   │
              └───────────────┬─────────────┘
                              │
                              ▼
             ┌────────────────────────────────┐
             │     Lumi / OAC (Final State)   │
             │   Global Analytics + ML + BI   │
             └────────────────────────────────┘


⸻

———————————————————––

7.2 DETAILED LAYERED ARCHITECTURE (Process → Data → Integration → Analytics)

———————————————————––

The detailed architecture breaks the system into 5 clear layers:
	1.	Business Process Layer
	2.	Master Data Layer
	3.	Transactional Layer
	4.	Integration Layer
	5.	Reporting & Analytics Layer

Let’s explain each in simple but deep detail.

⸻

⭐ 1. BUSINESS PROCESS LAYER (P2P + FA + Projects)

Description

Fusion becomes the global system for:
	•	Requisitions
	•	Purchase Orders
	•	Receiving
	•	AP Invoices
	•	Payments
	•	Fixed Assets
	•	Project Accounting

Why Fusion?
	•	Unified process templates
	•	Built-in automation
	•	Native integrations
	•	Cleaner approvals
	•	Future-ready workflows

Example

France creates PO → Approves → Receives goods → Invoice matched → Payment run → All real-time in Fusion.

⸻

⭐ 2. MASTER DATA LAYER (Fusion as SOR)

Description

All master data is created in Fusion:
	•	Supplier
	•	Employee
	•	CoA
	•	Locations
	•	Lookups
	•	Payment terms

Fusion → EBS sync during coexistence.

Why Fusion?
	•	Prevents duplicate suppliers
	•	Ensures standard global CoA
	•	Reduces mapping issues
	•	Future Lumi/OAC compatibility

Example

Supplier created in Fusion auto-updates EBS and Tax systems.

⸻

⭐ 3. TRANSACTIONAL DATA LAYER

Description

Fusion handles all new transactions.

EBS stores:
	•	History (7–10 years)
	•	Closed transactions
	•	Legacy audits

Why Needed?
	•	Ensures MEC stability
	•	Reduces Fusion load
	•	No history migration headaches

Example

2021 invoice lives in EBS;
2024 invoice lives in Fusion.

⸻

⭐ 4. INTEGRATION LAYER (Hybrid Cluster Model)

This layer moves:
	•	Master data
	•	Transaction data
	•	Reporting T-Data
	•	Bank files
	•	Tax files
	•	Treasury updates

Recommended Model

✔ Hybrid cluster-based integrations
✔ Consolidated regional feeds (EU, NA, APAC)
✔ OU-specific feeds for regulated markets (India, Italy, Brazil)

Why?
	•	Balances complexity
	•	Ensures scalability
	•	Respects regulatory needs

⸻

⭐ 5. REPORTING & ANALYTICS LAYER

Description

A smart 3-stage architecture:
	•	Stage 1: Local OTBI (operational, real-time)
	•	Stage 2: EBS Global Reporting (interim)
	•	Stage 3: Lumi/OAC Global Analytics (end-state)

Why Needed?
	•	Ensures stable MEC
	•	Supports global dashboards
	•	Future-proofs analytics

Example

EU spends appear in EBS global reports during coexistence →
Later everything flows into Lumi.

⸻

———————————————————––

7.3 COEXISTENCE ARCHITECTURE (Fusion + EBS + Lumi)

———————————————————––

Coexistence lasts 12–24 months.

⭐ Coexistence Rules (Simple & Clear)

1. Fusion = New Transactions
	•	All new POs, receipts, invoices, payments
	•	All new suppliers
	•	All new employee updates

2. EBS = History + Global Reporting
	•	Keep historical data for 7–10 years
	•	Consolidate Fusion + non-migrated markets
	•	Run global dashboards

3. Lumi = End-state Consolidation
	•	Fusion + EBS → Lumi
	•	Historical + current
	•	Analytics for CFO office
	•	AI/ML scenarios

⸻

⭐ Coexistence Data Flow Diagram (ASCII)

                  FUSION ERP (Live Transactions)
                         │          │
                         │          │
       Suppliers/Employees         T-Data Extracts
                         │          │
                         ▼          ▼
          Downstream Systems     Oracle EBS (History + Reporting)
                         │          │
                         │          ▼
                         │      Lumi / OAC (Analytics)
                         │
                         ▼
                Local Market Apps (Tax, Banks)


⸻

⭐ Why this works

✔ Fusion handles all real-time processing
✔ EBS continues to supply global reporting
✔ Lumi becomes the final analytical landing zone
✔ No disruption to MEC
✔ No need to migrate history
✔ Ensures audit continuity
✔ Easy for markets to understand
✔ Scalable across 40+ countries

⸻

———————————————————––

7.4 FUTURE-STATE ARCHITECTURE (Lumi / OAC as Final Hub)

———————————————————––

Once all markets move to Fusion and coexistence ends:

⭐ End-State View

             ┌─────────────────────────────┐
             │     Fusion ERP (Full SOR)   │
             └──────────────┬──────────────┘
                            │
                 Real-Time + Batch Feeds
                            │
                            ▼
         ┌─────────────────────────────────────┐
         │      Lumi / OAC (Global Analytics)  │
         │  Single Source for All Finance Data │
         └─────────────────────────────────────┘

End-State Benefits
	•	One unified global data model
	•	Full ML/AI possibilities
	•	Consolidated supplier risk analytics
	•	Predictive cashflow forecasting
	•	Unified P2P + O2C + R2R insights
	•	Zero dependency on legacy systems
	•	Cloud-native data lineage

⸻

———————————————————––

7.5 ARCHITECTURE SUMMARY (One Page, Leadership Voice)

———————————————————––
	1.	Fusion becomes the central nervous system of global P2P, AP, FA, and Projects.
	2.	Fusion becomes the SOR for all master data (supplier, employee, CoA).
	3.	EBS transitions to read-only global reporting during coexistence.
	4.	Hybrid cluster-based integrations ensure stability and scalability.
	5.	Open-only migration ensures a clean data load into Fusion.
	6.	OTBI handles local operational reporting; EBS maintains global dashboards.
	7.	Lumi becomes the final analytics hub, consolidating Fusion + EBS for enterprise-wide insights.

This architecture is:

✔ Clean
✔ Scalable
✔ Audit-friendly
✔ Future-proof
✔ Easy for markets
✔ Easy for Finance
✔ Fully aligned with Amex governance

⸻

⭐ END OF PART 7

(4–5 pages completed)