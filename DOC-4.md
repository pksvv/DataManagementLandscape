📘 PART 4 — DETAILED OPTION ANALYSIS (10–12 pages)

This section covers all options related to:
	1.	Master Data (Metadata)
	2.	Transactional Data Migration
	3.	Reporting & Analytics Landscape
	4.	Integration Strategy
	5.	Data Retention & Security

This will be the deepest and richest section of the entire doc, because future phases depend on these decisions.

⸻

——————————————

4.1 MASTER DATA SOR OPTIONS (Metadata Strategy)

——————————————

Master data is the foundation of an ERP.
Wrong foundation → system collapses.

Master Data includes:
	•	Supplier
	•	Employee
	•	CoA & Segment Values
	•	Locations
	•	Payment Terms
	•	Tax Codes
	•	Company Codes / Business Units / Operating Units
	•	Banks
	•	Reference Lookups

We compare two major options:
	1.	Fusion as Global SOR (recommended)
	2.	EBS as interim SOR (short-term comfort, long-term pain)

⸻

⭐ OPTION 1 — Fusion as Global SOR (Recommended)

⸻

Meaning

Fusion becomes the single system where all master data is created and updated.
EBS (during coexistence) becomes a downstream receiver of master data.

All master data flows outward from Fusion → EBS → downstream systems.

Why it matters
	•	Helps global standardization
	•	Reduces duplicate or mismatched suppliers
	•	Ensures one global CoA
	•	Prepares entire org for Lumi/OAC
	•	Minimizes long-term integration cost
	•	Reduces manual reconciliations

Fusion is designed as the future cloud-native SOR — EBS is not.

Pros (with Meaning)

✔ One Global Standard
Same structure for suppliers, employees, CoA across all markets.

✔ Fewer DQ issues
Fusion-HCM → Fusion-ERP → EBS mapping is stable.

✔ Easier new market onboarding
All new markets follow one supply chain of master data.

✔ Future-proof for analytics
Easier to build cross-market dashboards in Lumi.

✔ Reduced technical debt
We won’t need to strip EBS of SOR responsibilities later.

Cons (with Meaning)

✖ Initial change management
Markets must learn Fusion master data screens.

✖ Upstream system adjustments
Systems like Ariba/Concur/HCM may need to re-route to Fusion.

✖ Cloud→EBS sync required
Adds integration workload during coexistence.

Examples
	•	Supplier created in Fusion → auto-syncs to EBS → available for legacy reporting.
	•	Employee hired in HCM → flows into Fusion ERP → flows into EBS for approvals.
	•	New CoA segment added globally in Fusion → auto-pushed to EBS.

Color (Analogy)

Fusion becomes the Head Office for master data.
EBS and downstream systems are branch offices receiving certified data.

What problems it solves
	•	Duplicate suppliers
	•	Mismatched employees
	•	Unaligned CoA structures
	•	Integration failures due to inconsistent metadata
	•	Cross-market reporting mismatches
	•	Governance gaps

⸻

⭐ OPTION 2 — EBS as Interim SOR (Short-term Shortcut)

⸻

Meaning

EBS continues as the primary place where master data is created in early waves.
Fusion acts like a “consumer” of EBS master data until more markets migrate.

Why it matters
	•	Minimizes initial disruption
	•	Less change for markets not ready for Fusion
	•	Faster initial go-lives

But creates massive long-term issues.

Pros (with Meaning)

✔ Markets continue existing process
No change in how suppliers/employees are created.

✔ Lower upfront training load
Teams already know EBS screens.

✔ Faster Wave-1 deployment
No need to redesign upstream flows early.

Cons (with Meaning)

✖ Metadata mismatch risk
Fusion requires fields (BU, party type, tax details) that EBS doesn’t have.

✖ Long-term rework
Eventually Fusion MUST become SOR — this creates double transformation effort.

✖ Dirty data flows into Fusion
All EBS defects get pulled into Fusion → Cloud pollution.

✖ Global reporting becomes harder
Fusion & EBS master data structures diverge.

Examples
	•	EBS supplier without VAT ID gets pushed into Fusion → Fusion fails → ticket raised.
	•	EBS location missing required Fusion attributes.
	•	EBS chart of accounts has duplicates which must be resolved.

Color

It’s like moving into a new flat but keeping your old, broken furniture because you “don’t want to buy new stuff right now.”
Later you regret it.

What problems it creates
	•	Massive cleanup later
	•	Double migration cycles
	•	Inconsistent metadata
	•	More system crashes
	•	Reporting mismatches
	•	User frustration
	•	Audit findings

⸻

💡 Final Recommendation for Master Data

✔ Fusion must be the Global SOR
✔ EBS as interim SOR only for Wave-1 markets if absolutely necessary
✔ All markets eventually shift to Fusion-based master data governance
✔ Build a Master Data Governance Council aligned with Amex policies

⸻

——————————————

4.2 TRANSACTIONAL DATA MIGRATION OPTIONS

——————————————

Transactional data includes:
	•	Purchase Orders (POs)
	•	AP Invoices
	•	Payments
	•	Goods Receipts
	•	Journal entries
	•	Assets (FA)
	•	Project data
	•	Receipt accruals
	•	Tax transactions

We compare three options:
	1.	Full migration
	2.	Open-only migration (recommended)
	3.	Fresh start

⸻

⭐ OPTION 1 — Full Migration (History + Open)

⸻

Meaning

Move all old and new transactions from EBS to Fusion.

Why it matters
	•	Gives single place for inquiry
	•	Auditors love single-source view

But causes heavy migration headaches.

Pros

✔ All history in one place
✔ Easy audit trail
✔ Easy for users to search old POs/invoices

Cons

✖ Very expensive
✖ Very slow
✖ Lots of dirty data moved
✖ Mapping issues
✖ Huge test cycles
✖ Poor Fusion performance initially

Examples
	•	2013 PO still open in EBS → moved to Fusion
	•	All invoices from last 10 years moved → creates bloat
	•	Fusion Search slows due to large volume

Color

Imagine packing your entire old house including trash when moving.
Your new house becomes messy.

⸻

⭐ OPTION 2 — Open-Only Migration (Recommended)

⸻

Meaning

Only active items are migrated:
	•	Open POs
	•	Open invoices
	•	AP accruals
	•	Goods receipts
	•	Payments not yet cleared
	•	In-progress projects

Old history stays in EBS as read-only.

Why it matters
	•	Best balance of speed, cost, and cleanliness
	•	Keeps Fusion efficient and clean
	•	Reduces migration time
	•	Cleaner reconciliations
	•	Markets can still see history in EBS archive

Pros

✔ Fastest migration
✔ Cleanest Cloud system
✔ Less DQ pain
✔ EBS retains history → no compliance issues
✔ Avoids mapping junk
✔ Easiest for local markets

Cons

✖ Users need to check old details in EBS read-only
✖ Global reporting must consume both EBS (history) & Fusion (new)

Examples
	•	France open POs move
	•	US open AP invoices move
	•	India GR/IR balances (open) migrate
	•	Old closed ones remain untouched

Color

It’s like taking only essentials when moving houses — the rest stays in storage.

Problems it solves
	•	Reduces DQ effort
	•	Reduces timeline
	•	Reduces user disruption
	•	Reduces integration overhead
	•	Maintains compliance

⸻

⭐ OPTION 3 — Fresh Start (Hard Reset)

Meaning

No transactional data moves.
All new POs/invoices begin fresh in Fusion.

Why it matters

Works only for very small new markets.

Pros

✔ Minimum work
✔ Quickest go-live

Cons

✖ NOT acceptable for large Finance organizations
✖ No audit continuity
✖ No historical visibility
✖ Messy user transitions

Color

It’s like starting a new phone with zero contacts.
You will miss important calls.

⸻

💡 Final Recommendation for Transaction Data

✔ Open-only migration is ideal
✔ Full migration is only for specific compliance cases
✔ Fresh start only for new small markets

⸻

——————————————

4.3 REPORTING & ANALYTICS OPTIONS

——————————————

Reporting is the single most sensitive part of finance migration.

We compare:
	1.	EBS as Global Reporting Hub (recommended Phase-1)
	2.	Fusion as Reporting Hub
	3.	Lumi/OAC as Global Hub (final target)

⸻

⭐ OPTION 1 — EBS as Global Reporting Hub (Recommended Phase-1)

⸻

Meaning

Fusion sends key transactional data back to EBS (T-Data).
EBS/OAS remain the global reporting system until most markets migrate.

Why it matters
	•	Protects month-end close
	•	Zero disruption in reporting
	•	No change for Controllers/Tax/Finance
	•	Supports coexistence
	•	Keeps Finance confident in numbers

Pros

✔ No change in MEC
✔ All existing global dashboards continue
✔ Local teams learn Fusion without pressure
✔ Reduces risk for Wave-1 & Wave-2
✔ Reconciliation built into known tools

Cons

✖ Requires Fusion→EBS T-Data architecture
✖ Long-term scalability limited
✖ Dual systems for reporting

Examples
	•	EU markets in Fusion → All PO/Invoice/Payment data flows into EBS for consolidation.
	•	US still in EBS → global reporting remains consistent.

Color

EBS stays as the main control tower until the new control tower (Lumi) is fully built.

⸻

⭐ OPTION 2 — Fusion as Global Reporting Hub (Mid-term)

⸻

Meaning

EBS data is pushed into Fusion; Fusion becomes the global reporting engine.

Why it matters
	•	Modern architecture
	•	Easier integration with other Oracle products
	•	Local + global reports unified

Pros

✔ Real-time operational + global views
✔ Modern UI
✔ Better for future-state
✔ No need to maintain EBS long-term

Cons

✖ High initial build
✖ Requires stable Fusion metadata
✖ Markets may struggle initially
✖ Requires central redesign of reports

Examples
	•	Both EU and US feed into Fusion OTBI/OAC
	•	Fusion becomes central analytics engine

Color

Think of it like moving everyone to a brand-new office — better facilities, but takes effort.

⸻

⭐ OPTION 3 — Lumi/OAC as Global Analytics Hub (Final Future)

⸻

Meaning

All systems (Fusion, EBS, Ariba, Concur, Tax systems) feed Lumi/OAC.
A single, enterprise-wide analytics platform.

Why it matters
	•	Full cross-system visibility
	•	Machine learning models
	•	Predictive forecasting
	•	Supplier risk analytics
	•	Spend intelligence

Pros

✔ One pane of glass
✔ Advanced analytics possible
✔ Works beautifully with Fusion
✔ High scalability

Cons

✖ Requires foundational alignment
✖ Cannot be rushed
✖ Needs strong governance

Color

Lumi is the international airport terminal of finance.
Every system will land here eventually.

⸻

💡 Final Recommendation for Reporting

✔ Short-term: EBS remains global hub
✔ Mid-term: Fusion becomes unified reporting
✔ Long-term: Lumi/OAC is the end-state

⸻

——————————————

4.4 INTEGRATION STRATEGY OPTIONS (Deep Detailed)

——————————————

Integrations are the arteries of EBS ←→ Fusion coexistence.

Three options:
	1.	Single-OU Files
	2.	Consolidated Multi-OU Files
	3.	Hybrid Integration Model (Recommended)

You already liked deep consideration for 8 factors — here we add deeper options view.

⸻

⭐ OPTION 1 — Single-OU Files

⸻

Meaning

Each Operating Unit has its own dedicated inbound and outbound file.

Why it matters

Simple early on, painful later.

Pros

✔ Low complexity
✔ Easy debugging
✔ Each market isolated
✔ Ideal for early pilots

Cons

✖ File volume explosion
✖ Hard to maintain
✖ Expensive long-term
✖ Not scalable for 40+ markets

Examples
	•	France supplier file
	•	Germany supplier file
	•	India supplier file
= 3 separate integrations
Soon becomes 40–60 files.

Color

Like building one small road for every house — too many roads eventually.

⸻

⭐ OPTION 2 — Multi-OU Consolidated Feed

⸻

Meaning

One large file carries data for multiple OUs; middleware splits and routes internally.

Pros

✔ Scalable
✔ Easier long-term
✔ Cleaner architecture
✔ Good for Lumi/OAC alignment

Cons

✖ Requires strong middleware
✖ Big file failures impact more markets
✖ Higher initial testing needed

Examples
	•	One Europe supplier file
	•	One North America invoice file

Color

One highway serving many cities.

⸻

⭐ OPTION 3 — Hybrid Integration (Recommended)

⸻

Meaning

Cluster-based design:
	•	EU Cluster: France + Germany + NL → one feed
	•	US + Canada → one feed
	•	India + Brazil → separate OU feeds (regulatory)
	•	APAC small markets → one regional feed

Pros

✔ Best balance
✔ Supports phased rollout
✔ Regulatory flexibility
✔ Less rework later
✔ Scales towards consolidated feeds

Cons

✖ Temporary complexity
✖ Cluster governance required

Examples
	•	EU goes live first → EU cluster feed
	•	US/Canada Wave-2 → NA cluster feed
	•	India/Italy → their own due to regulatory needs

Color

It’s like having five major highways instead of 40 small roads.

⸻

——————————————

4.5 DATA RETENTION, SECURITY, CONTROLS OPTIONS

——————————————

This section defines how we handle:
	•	Sensitive data
	•	Retention periods per market
	•	Access rights
	•	Data masking
	•	Audit logs
	•	Data lineage
	•	Control failures

⸻

⭐ OPTION 1 — Split Retention (EBS History + Fusion Current)

Meaning

EBS stores old data for 7+ years.
Fusion stores new data.

Pros

✔ Easy compliance
✔ Lower load on Fusion
✔ No need to migrate historical data

Cons

✖ Users must navigate two systems

Color

Old archives in your old house; active files in your new home.

⸻

⭐ OPTION 2 — Centralized Data Lake Retention (Future Lumi)

Meaning

All data (EBS history + Fusion new) stored centrally.

Pros

✔ One-stop retrieval
✔ Future analytics enabled

Cons

✖ Needs strong governance
✖ Heavy initial build

⸻

——————————————

END OF PART 4

This completes 10–12 pages of detailed option analysis.