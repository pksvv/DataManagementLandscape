📘 PART 2 — PROBLEM STATEMENT (BUSINESS + TECHNOLOGY)

(6–7 Pages Equivalent — Very Detailed)

This section explains WHY we even need a Data Management Landscape and WHY leadership should care.
It covers all the current state problems that make the EBS → Fusion journey necessary and urgent.

These problems are broken into:
	•	Business Problems
	•	Technology Problems
	•	Process & Operating Model Problems
	•	Reporting Problems
	•	Data Governance Problems

Each problem is explained in Simple English, with:
	•	Meaning
	•	Why it matters
	•	Examples
	•	Color (analogy)

⸻

2.1 BUSINESS PROBLEMS

These are the pain points that Finance, GSM, Markets, Suppliers, Employees, Controllers, and Auditors face today in the EBS world.

⸻

1. Inconsistent and Duplicate Master Data

Meaning

Supplier, Employee, Location, and CoA values are not consistent across markets.
Same supplier exists with different names or codes.
Employee records differ between HCM, EBS, and downstream systems.

Why it matters
	•	Payments may go to wrong accounts
	•	Reporting becomes unreliable
	•	Duplicate supplier cleanup consumes Finance/GSM bandwidth
	•	Audit issues arise during Month-End Close
	•	Global rollups do not match local values

Examples
	•	“IBM India Pvt Ltd” exists differently in two OUs:
	•	IBM India P Ltd
	•	IBM Pvt India
	•	Same Employee in EBS and HCM has different supervisor → approvals break
	•	Two markets tag the same GL account differently → consolidations mismatch

Color

It’s like having two different passports with your name spelled differently.
Every airport (system) will treat you differently and cause trouble.

⸻

2. Fragmented Reporting (Local vs Global)

Meaning

Local teams use OTBI / Excel / local systems, while global teams use EBS-based reporting.
Both see different numbers at the same time.

Why it matters
	•	MEC becomes slow and high-risk
	•	Controllers need manual checks
	•	Local spend visibility is missing
	•	Global leadership questions data reliability

Examples
	•	Local EU team sees PO accrual values in OTBI.
	•	GLOBAL PDR/MEC team sees EBS accrual values.
These values differ because sync timing differs.

Color

It’s like two different thermometers in your house showing different temperatures.
Nobody knows which one to trust.

⸻

3. Manual Reconciliations (Finance + GSM)

Meaning

Teams manually match EBS values with local system outputs or Excel reports.

Why it matters
	•	Wastes man-hours
	•	Creates human error
	•	Slows down close
	•	Reduces trust in data

Examples
	•	GSM compares EBS PO values with Ariba manually.
	•	AP compares supplier balances between multiple extracts.
	•	Tax compares invoice and payment values manually for GST/VAT.

Color

It’s like checking 100 receipts by hand every month instead of having a digital statement.

⸻

4. Lack of Real-Time Insights

Meaning

Business cannot see PO, invoice, payment, and expense data in real-time across markets.
They wait for batch cycles or manual pulls.

Why it matters
	•	Decision making slows down
	•	Spend leakage cannot be detected early
	•	CFO dashboards lag behind reality

Examples
	•	PO approval queue status is not visible to managers until next morning’s batch.
	•	Spend by supplier is not visible until EBS reloads next day.
	•	Payment forecast depends on stale data.

Color

It’s like driving a car with a one-day old Google Maps screenshot instead of live traffic.

⸻

5. Difficulty Adopting New Markets (Scalability Issue)

Meaning

EBS architecture makes onboarding new markets slow and painful.

Why it matters
	•	Markets like Philippines, Mexico, UAE—onboarding takes months
	•	Hard to add new OUs and new reporting needs
	•	Integrations need heavy rework

Examples
	•	Adding a new supplier type needs code change in EBS.
	•	Expanding to new regions means creating 50+ new integrations manually.

Color

It’s like adding a new room to an old house where every wall needs to be broken.

⸻

2.2 TECHNOLOGY PROBLEMS

These problems exist in the current EBS tech stack, integrations, extracts, and architecture.

⸻

6. EBS and Fusion Have Different Data Models

Meaning

Supplier model, CoA structure, BU/OU concepts, invoice models are different between EBS and Fusion.

Why it matters
	•	Direct mapping is not straightforward
	•	Transformations become complex
	•	Data mismatches become common
	•	Hard to sync the two systems bi-directionally

Examples
	•	Fusion has Business Units; EBS has Operating Units.
	•	Fusion requires additional supplier attributes like tax registration types.
	•	Fusion has separate distributions for invoice lines.

Color

It’s like converting a recipe written in Hindi to French—direct one-to-one translation rarely works.

⸻

7. Legacy Integrations Are Hard to Maintain

Meaning

Old EBS interfaces/scripts are customized heavily and often poorly documented.

Why it matters
	•	New team members struggle to understand
	•	Fixing issues takes long
	•	Job failures cause big business impact
	•	Technology becomes unstable during high load (MEC, year-end)

Examples
	•	Custom scripts built in 2014 have unclear logic
	•	File structures have been changed multiple times
	•	Developers are unsure which system is driving which data

Color

It’s like repairing a 15-year-old machine without the instruction manual.

⸻

8. No Central Analytical Plane

Meaning

EBS does not naturally combine data from all systems (Ariba, Concur, PRISM, etc.).

Why it matters
	•	Cross-system reporting impossible
	•	Predictive analytics impossible
	•	Spend analysis fragmented
	•	Leadership lacks unified insights

Examples
	•	Supplier performance combines PO, invoice, payment, tax → currently split across systems
	•	Aging reports require manual consolidation from multiple systems

Color

It’s like trying to assemble a puzzle with pieces scattered across different rooms.

⸻

9. Slow File-Based Architecture

Meaning

Many EBS processes rely on nightly batch files.

Why it matters
	•	No real-time visibility
	•	File failures create long delays
	•	Not suitable for high-volume markets

Examples
	•	Supplier updates in HCM reach EBS next day
	•	PO status changes take 24 hours to reflect in downstream systems

Color

It’s like sending letters by post when everyone else is using WhatsApp.

⸻

10. Limited Middleware Flexibility (Routing, Splitting)

Meaning

EBS-era integrations were built for simpler times; they struggle with modern routing, transformations, and error management.

Why it matters
	•	Difficult to handle 40+ markets
	•	Increased operational burden
	•	High dependency on tech teams

Examples
	•	File splitting by OU is manual
	•	Retry logic is missing
	•	Error logs inconsistent

Color

It’s like using a basic phone in a smartphone world.

⸻

2.3 PROCESS & OPERATING MODEL PROBLEMS

⸻

11. No Clear Ownership for Data Issues

Meaning

Data issues (supplier mismatch, missing CoA, invalid tax fields) fall into gaps between teams.

Why it matters
	•	No one knows who should fix it
	•	Issues remain open for months
	•	Markets lose confidence in central governance

Examples
	•	Supplier with missing TIN: GSM blames Finance; Finance blames IT.
	•	CoA segment missing for India market; IT says “raise ticket”; Finance says “not my team.”

Color

It’s like a cricket ball dropped between two fielders—both assume the other will catch it.

⸻

12. Inconsistent Approvals & Workflows Across Markets

Meaning

Each market has its own approval chains, rules, routing conditions.

Why it matters
	•	Hard to maintain
	•	Hard to move markets to Fusion if rules differ
	•	Slows down global standardization

Examples
	•	India requires three levels for PO approvals (GST compliance).
	•	Germany requires 4-eye principle.
	•	US needs compliance checks for SOX.

Color

It’s like 20 countries having 20 different road rules.

⸻

13. Lack of Centralized Support Structure

Meaning

Support teams are scattered. No single team owns end-to-end data flows.

Why it matters
	•	Confusion during outages
	•	Longer resolution time
	•	No unified monitoring

Examples
	•	Fusion integration fails → Is it Cloud team? EBS team? Middleware? GSM Ops? Nobody knows.
	•	Markets escalate issues to multiple teams simultaneously.

Color

It’s like having 6 doctors but no primary physician.

⸻

2.4 REPORTING & ANALYTICS PROBLEMS

⸻

14. Dual Reporting Systems (EBS + Local Tools)

Meaning

Different systems show different numbers at different times.

Why it matters
	•	Leads to incorrect decision making
	•	Global vs Local mismatch
	•	Market escalations increase

Examples
	•	OTBI shows invoice count X
	•	EBS shows invoice count Y
	•	Markets challenge Finance controllers

Color

It’s like wearing spectacles with two different lenses.

⸻

15. No Unified Data Model for Analytics

Meaning

Financial data, supplier data, project data, tax data—everything is modeled differently.

Why it matters
	•	Hard to build predictive models
	•	Hard to compare markets
	•	Hard to prepare cross-system dashboards

Examples
	•	India GST-level details not comparable with US TIN-level details
	•	PO accruals differ in logic between systems

Color

It’s like trying to compare cricket stats with football stats.

⸻

2.5 DATA GOVERNANCE PROBLEMS

⸻

16. No Central Data Ownership

Meaning

Master data ownership and governance are fragmented.

Why it matters
	•	Data quality becomes nobody’s priority
	•	Markets follow inconsistent rules
	•	Audit findings become frequent

Examples
	•	Supplier creation rules differ between markets
	•	CoA segment maintenance is scattered
	•	Tax codes not standardized

Color

It’s like running a school with no principal.

⸻

17. Poor Lineage and Traceability

Meaning

We cannot easily trace where the data came from, how it got transformed, or where it went next.

Why it matters
	•	Audit issues
	•	Difficult to debug
	•	Slows down compliance checks

Examples
	•	“Where did this supplier bank account value come from?” nobody knows.
	•	Which system updated the tax rate? Not traceable.

Color

It’s like receiving a parcel with no sender name.

⸻

18. Sensitive Data Not Uniformly Protected

Meaning

PII, bank details, employee data not consistently encrypted or masked across all flows.

Why it matters
	•	Risk of breach
	•	Risk of audit failure
	•	Risk of fines

Examples
	•	Supplier bank account visible in plain text in some EBS extracts
	•	Employee info exposed in logs

Color

It’s like leaving your ATM PIN written on a sticky note.

⸻

END OF PART 2