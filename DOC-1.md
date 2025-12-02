📘 PART 1 — GUIDING PRINCIPLES (6–7 Pages Equivalent)

(Simple English, Deep Explanation, Meaning + Why + Examples + Color)

⸻

PART 1 — GUIDING PRINCIPLES FOR EBS → FUSION CLOUD MIGRATION

This section sets the foundation for how we should think about data, systems, processes, and architecture while moving from Oracle E-Business Suite (EBS) to Oracle Fusion Cloud ERP.
These guiding principles ensure that the migration is smooth, predictable, low-risk, and future-proof.

I will describe each principle in a 4-part structured way:
	•	Meaning — Plain English, what the principle actually means
	•	Why it matters — The real reason behind the principle
	•	Examples — Clear examples to make it relatable
	•	Color — A simple analogy to make it memorable

Let’s start.

⸻

1. One Source of Truth (SOR)

Meaning

There should be only one primary system where key master data (Supplier, Employee, Chart of Accounts, Locations, Codes) is created, updated, and owned.
Other systems should only receive data, not create their own local copies.

Why it matters
	•	Avoids duplicate suppliers with slightly different names
	•	Prevents mismatched employee records causing approval failures
	•	Simplifies global reporting
	•	Makes audits easier because data lineage is clear
	•	Avoids confusion: “Is the correct supplier record in EBS or Fusion?”

Examples
	•	Supplier should be created only in Fusion. EBS, Ariba, Concur, Tax systems receive the updated record.
	•	Employee information should start in Fusion HCM, then flow to Fusion ERP and EBS (during coexistence).
	•	Chart of Accounts (CoA) and segment values should be defined once in Fusion → all markets use the same structure.

Color

Think of the SOR as the official government record book.
People may keep photocopies at home, but if the original is wrong or duplicated, everything else breaks.

⸻

2. Move Only What Is Necessary

Meaning

Don’t migrate everything from EBS to Fusion.
Just migrate what is currently open, active, and required.
Old history can safely stay in EBS as read-only.

Why it matters
	•	Migration becomes faster
	•	Cloud environment remains clean and easier to maintain
	•	Ensures better performance
	•	Reduces mapping and data cleansing effort
	•	Avoids moving broken, stale, unused data

Examples
	•	A PO from 2017 that is fully closed will stay in EBS.
	•	A PO from 2025 with open receipts or invoices will move to Fusion.
	•	Open AP invoices, open AR items, active suppliers → they move.
	•	Old “zombie suppliers” (never used) → do not move.

Color

If you move to a new house, you don’t take 10 years of old newspapers with you.
You take important documents, not junk.

⸻

3. Coexistence Without Disruption

Meaning

For at least 12–24 months, Fusion and EBS will run side-by-side.
Some markets will be on Fusion, some will stay on EBS.
The design must support both systems working together smoothly.

Why it matters
	•	Markets still on EBS should not suffer
	•	Fusion markets should run smoothly too
	•	Reporting should combine both data sources
	•	Integrations must support dual flow
	•	Finance and GSM teams must not struggle during month-end

Examples
	•	Europe goes live on Fusion; US stays on EBS → global reporting still comes from EBS.
	•	Fusion sends transactional data back to EBS “T-Data” tables to support consolidated reporting.
	•	Local EU users use OTBI for daily views; global MEC team uses OAS reports.

Color

It’s like renovating your home while still living in it.
You cannot shut down the kitchen and bathroom at the same time.

⸻

4. Global Standards First, Local Variations Only When Mandatory

Meaning

Across countries, we will try to use the same structures for master data (Supplier types, CoA segments, Employee attributes).
Local variations only when required by law.

Why it matters
	•	Reduces customization and complexity
	•	Ensures consistent reporting
	•	Makes integration and analytics easier
	•	Creates a unified global operating model
	•	Supports Lumi/OAC analytics (future state)

Examples
	•	Global CoA template used everywhere; India adds GST segments only because it’s legally required.
	•	Supplier categories standardized globally; only tax registration fields differ by market.

Color

It’s like a school uniform.
Everyone wears the same shirt and trousers.
Some students wear jackets only if the weather demands it.

⸻

5. Continuity First, Modernization Later

Meaning

We do NOT break existing reporting or approval flows on Day-1 of Fusion go-live.
Modern reporting (Lumi, OAC, advanced analytics) comes only after Fusion stabilizes.

Why it matters
	•	Protects business operations
	•	Prevents disruption to MEC/Tax reporting
	•	Reduces risk for early waves
	•	Keeps leadership confident
	•	Avoids “change overload”

Examples
	•	EBS remains the global reporting hub during Phase-1.
	•	Fusion → EBS T-Data feed supports existing MEC and PDR reports.
	•	Local OTBI used only for local operational views.

Color

You first ensure the car runs smoothly.
Then you upgrade the interiors, dashboard, and music system.

⸻

6. Data Quality Gates Before Go-Live

Meaning

Before each market is allowed to go-live on Fusion, its data must pass certain quality checks.
No market should go live with incomplete or bad data.

Why it matters
	•	Prevents post-go-live failures
	•	Avoids rework
	•	Ensures confidence in financial data
	•	Avoids supplier payment issues
	•	Protects compliance

Examples
	•	Suppliers must have complete tax and bank details.
	•	Employee assignments must be valid and active.
	•	Open POs cannot have invalid statuses.
	•	All mandatory CoA segments must be filled.

Color

Think of this like airport security.
Everyone must pass scanners and checks.
If baggage is suspicious, it cannot board the plane.

⸻

7. Architect for Day-2 Operations (Not Just Go-Live)

Meaning

Go-live is just the beginning.
We must design how things will run every day:
	•	Who monitors data sync?
	•	Who fixes mapping errors?
	•	Who owns reconciliation between EBS & Fusion?
	•	Who updates master data?
	•	Who approves changes?

Why it matters
	•	Ensures steady-state stability
	•	Reduces production incidents
	•	Avoids confusion among teams
	•	Maintains system health long-term

Examples
	•	A central operations team monitors daily supplier and CoA sync between Fusion and EBS.
	•	A reconciliation dashboard highlights mismatches between both systems.
	•	SOPs define who handles failures in integration.

Color

A wedding lasts one day.
Marriage lasts years.
You must design for the marriage, not just the wedding.

⸻

8. Security, Compliance & Lineage by Design

Meaning

All data flows must be secure, encrypted, audit-friendly, and compliant with Amex policies (AEMP08, Data Privacy, PII controls).
We should always know:
	•	Where the data came from
	•	How it was transformed
	•	Where it went
	•	Who touched it

Why it matters
	•	Prevents security breaches
	•	Ensures audit readiness
	•	Protects customer/vendor/employee data
	•	Builds trust with regulators and markets

Examples
	•	Supplier bank account data encrypted at rest and in transit.
	•	Middleware logs every file: timestamp, OU code, record count.
	•	Data lineage tracked from Fusion → EBS → Lumi.

Color

It’s like having CCTV cameras + secure locks in all critical rooms of your house.

⸻

END OF PART 1
