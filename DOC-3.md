📘 PART 3 — STRATEGIC DECISION AREAS

(Deep, Clear, Conversational, Detailed)

Migration from EBS → Fusion Cloud is not just a technical upgrade; it is a series of strategic decisions that impact:
	•	Finance
	•	GSM
	•	Tax
	•	Markets
	•	Technology
	•	Data Governance
	•	Future analytics (Lumi/OAC)

There are five strategic decision areas that define the entire data management landscape:
	1.	Master Data SOR (Fusion vs EBS)
	2.	Transactional Data Migration (Full vs Open vs Fresh Start)
	3.	Reporting & Analytics Strategy (EBS vs Fusion vs Lumi/OAC)
	4.	Integration Strategy (Single-OU vs Consolidated vs Hybrid)
	5.	Coexistence Strategy (What stays where, for how long)

Each one affects architecture, operations, governance, and long-term stability.

Let’s break them down.

⸻

3.1 MASTER DATA SOR (SYSTEM OF RECORD)

This is the most important foundational decision.

⸻

Meaning

We decide where master data should originate:
	•	Supplier
	•	Employee
	•	Locations
	•	Chart of Accounts (CoA)
	•	Codes (Payment terms, lookup values, etc.)

Should the master live in:
	•	Fusion?
	•	EBS (temporarily)?
	•	Or a mix (but mixing leads to chaos)?

⸻

Why it matters
	•	Defines direction of integration flow
	•	Impacts data quality across systems
	•	Controls duplication and mismatch
	•	Decides where users will create/maintain records
	•	Impacts reporting consistency
	•	Determines long-term maintenance cost

If SOR is not clear:
	•	You get duplicate suppliers
	•	Approvals fail in Fusion due to missing employee data
	•	Reporting becomes inconsistent
	•	Markets raise endless tickets

⸻

Options

Option 1 — Fusion as SOR (Recommended long-term)

Meaning
All master data originates in Fusion Cloud and is synced downstream to EBS and other systems.

Examples
	•	Market creates supplier in Fusion → flows to EBS → flows to OAS → flows to Lumi
	•	Employee hired in Fusion HCM → flows to ERP → flows to EBS (during coexistence)

Pros
	•	Clean, global standardization
	•	Less technical debt
	•	Easier onboarding of new markets
	•	Modern data model
	•	Best for Lumi/OAC future-state
	•	Reduces duplication risk

Cons
	•	Requires upfront change management
	•	Some markets may find Fusion screens unfamiliar
	•	Upstream systems must integrate with Fusion early

Color
Fusion becomes the main kitchen in the house.
All meals (data) are cooked there and distributed to other dining rooms.

⸻

Option 2 — EBS as Interim SOR (Temporary comfort, long-term pain)

Meaning
Keep EBS as the place where master data continues to be created, and sync it to Fusion in initial waves.

Examples
	•	Supplier created in EBS → flows to Fusion
	•	Employee changes in EBS → flows to Fusion

Pros
	•	Minimum disruption initially
	•	No change for markets in early waves
	•	Faster early deployment

Cons
	•	EBS and Fusion metadata model mismatch
	•	Future rework (big bang cutover later)
	•	Dirty data enters Fusion
	•	Very high technical debt

Color
Using EBS as SOR during migration is like keeping an old engine in a brand-new car.

⸻

Final Recommendation

✔ Fusion must become the global SOR
✔ EBS SOR only for very early waves if required
✔ Eventually, teams must shift to creating data in Fusion

⸻

3.2 TRANSACTIONAL DATA MIGRATION

⸻

Meaning

Deciding how much transactional history (POs, invoices, receipts, payments, FA assets, projects) should be moved from EBS to Fusion.

Three approaches exist:
	1.	Full Migration (all history)
	2.	Open-Only Migration (only active/open items)
	3.	Fresh Start (no transactions)

⸻

Why it matters
	•	Impacts size of the migration
	•	Impacts data cleansing effort
	•	Shapes cutover strategy
	•	Affects reconciliation
	•	Determines how many old defects move into new system
	•	Impacts performance of Fusion in early days

If we move everything blindly, Fusion gets polluted.
If we move nothing, markets lose history.

⸻

Options

Option 1 — Full Migration (History + Open)

Meaning
Move all historical transactions from EBS to Fusion (5–10 years).

Pros
	•	All history in Cloud
	•	Single place for inquiry
	•	Easier for auditors

Cons
	•	Very heavy migration
	•	Massive DQ issues
	•	High cost
	•	Slower go-live

Color
This is like shifting to a new house and carrying all your furniture, old magazines, broken chairs, everything.

⸻

Option 2 — Open-Only Migration (Recommended)

Meaning
Move only open transactions:
	•	Open POs
	•	Open invoices
	•	Open receipts
	•	Open assets under construction
	•	Unpaid payments
	•	In-progress projects

Pros
	•	Fastest and cleanest
	•	Keeps Fusion light
	•	Minimizes historical junk
	•	Reduces DQ effort
	•	Markets can still look up history in EBS (read-only)

Cons
	•	Users must check old history in EBS
	•	Reporting must merge old EBS data with Fusion data

Color
It’s like moving houses and taking only the essentials: your bed, clothes, documents—NOT the junk drawer.

⸻

Option 3 — Fresh Start (Extreme)

Meaning
No transactions are migrated; only master data is created fresh; all work begins new in Fusion.

Pros
	•	Least complexity
	•	Very fast

Cons
	•	NOT acceptable for most markets
	•	Huge audit/compliance gaps
	•	Markets lose visibility
	•	Finance loses historical continuity

Color
It’s like moving to a new country and leaving your entire past behind—not practical for a business.

⸻

Final Recommendation

✔ Open-only migration is the ideal approach.
✔ It balances speed, cleanliness, cost, compliance, and user trust.

⸻

3.3 REPORTING & ANALYTICS STRATEGY

This is the second-most important decision after SOR.

⸻

Meaning

Where will global and local reporting be generated during AND after migration?

The three options are:
	1.	Global reporting continues in EBS (recommended short-term)
	2.	Fusion becomes global reporting hub (future)
	3.	Lumi/OAC becomes final global analytics platform

⸻

Why it matters
	•	Reporting impacts Finance more than any other function
	•	Even one broken KPI can mislead leadership
	•	Month-end close stability depends on this
	•	Tax filings depend on correct numbers
	•	Markets need both global and local views

Bad reporting → escalations → project delays.

⸻

Options

Option 1 — EBS as Global Reporting Hub (Recommended Phase-1)

Meaning
Fusion sends T-Data extracts back to EBS, and EBS continues to run global reports.

Pros
	•	Zero disruption for MEC
	•	Existing OAS dashboards continue
	•	Auditors comfortable with continuity
	•	Lowest risk

Cons
	•	Dual pipeline (Fusion → EBS)
	•	Long-term scalability limited

Example
	•	EU markets go live in Fusion → all their transactions flow to EBS → global reports still show all markets in one place.

Color
EBS remains the old control room until the new control room (Lumi/OAC) is ready.

⸻

Option 2 — Fusion as Global Reporting Hub

Meaning
EBS sends data to Fusion, and Fusion becomes the master reporting system.

Pros
	•	Modern, clean reporting
	•	Better for future-state
	•	OTBI + OAC strong combo

Cons
	•	Heavy build
	•	Risky early waves
	•	Markets not ready

Color
It’s like upgrading to a brand new cockpit while the plane is still mid-flight.

⸻

Option 3 — Lumi/OAC as Global Analytics Hub (Final Target)

Meaning
Both Fusion and EBS feed Lumi/OAC as the central data platform.

Pros
	•	One analytical plane
	•	ML & predictive insights possible
	•	Cross-system data modeling

Cons
	•	Requires careful planning
	•	Not a Day-1 solution

Color
Lumi is the airport hub of all finance data.
Everything will eventually land there.

⸻

Final Recommendation

✔ Short-term: EBS as global reporting hub
✔ Long-term: Lumi/OAC
✔ Local markets: OTBI for real-time ops

⸻

3.4 INTEGRATION STRATEGY (Deep Decision)

(This was already explained in sample format but here is deeper strategic framing.)

⸻

Meaning

We must decide how EBS, Fusion, and downstream systems exchange data:
	•	File-based
	•	API-based
	•	Single-OU files
	•	Consolidated files
	•	Cluster-based files
	•	Hybrid model (recommended)

⸻

Why it matters
	•	Impacts scalability
	•	Affects number of integrations
	•	Sets operational workload
	•	Controls how fast markets can onboard
	•	Drives complexity of middleware

⸻

Strategic Options

Option 1 — Single File Per OU

Good for early waves, bad for long-term.

Option 2 — Multi-OU Consolidated Feed

Good for long-term scalability.

Option 3 — Hybrid Feed Strategy (Recommended)

Start with cluster feeds → move towards consolidated feeds.

⸻

Final Recommendation

✔ Hybrid for Phase-1
✔ Consolidated in steady state
✔ Regulatory markets may remain partially OU-specific

⸻

3.5 COEXISTENCE STRATEGY

⸻

Meaning

We must clearly define:
	•	Which process stays in EBS?
	•	Which moves to Fusion?
	•	For how long do both systems run together?
	•	Which markets shift first, second, third?
	•	Where does reporting live?

⸻

Why it matters
	•	If coexistence is unclear → chaos
	•	Finance will raise escalations
	•	Markets will not know which system to use
	•	Integration breaks will multiply
	•	DQ will fail without clarity
	•	Reconciliations will be painful

⸻

Options

Option 1 — Structured Coexistence (Recommended)

Meaning
Clear assignment:
	•	Fusion handles new P2P transactions
	•	EBS holds historical data
	•	EBS runs global reports
	•	Fusion runs local operational reports
	•	Standard feeds maintain alignment

Option 2 — Loose Coexistence (Risky)

No clear lines → total confusion.

⸻

Final Recommendation

✔ Structured coexistence with firm boundaries
✔ Clear SOP for markets: “This lives in Fusion, this lives in EBS”
✔ Hybrid integrations to support dual life

⸻

END OF PART 3

(~7 pages of content)