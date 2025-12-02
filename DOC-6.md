📘 PART 6 — AMEX DATA GOVERNANCE ALIGNMENT (4–5 Pages)

(Pillar-by-pillar explanation, simple English, deep detail)

Oracle EBS → Fusion migration cannot exist in isolation.
It must fit perfectly into Amex’s Data Governance Framework, which is built around:
	1.	Data Ownership & Stewardship
	2.	Data Quality Management
	3.	Data Security & Privacy
	4.	Data Lifecycle & Retention
	5.	Metadata & Lineage Management
	6.	Controls, Auditability & Compliance
	7.	Change Management & Governance Operating Model

Har pillar ka meaning, relevance, migration impact aur examples neeche diye hain.

⸻

——————————————

6.1 DATA OWNERSHIP & STEWARDSHIP

——————————————

Meaning

Data Governance ka first rule: “Who owns what?”
	•	Who owns supplier data?
	•	Who owns employee master?
	•	Who owns CoA?
	•	Who approves changes?
	•	Who validates data during migration?

Amex framework ke hisaab se:
	•	There must be Business Data Owners
	•	And Data Stewards who manage daily quality
	•	And Tech Custodians who manage system pipelines

Why It Matters For Migration

Fusion migration mein sabse bada confusion tab hota hai jab koi nahi janta:
	•	Supplier changes kahan karne hain?
	•	Mismatch ka root-cause kaun dekh raha hai?
	•	CoA segment kisne update kiya?
	•	GST code missing kiski responsibility hai?

Agar ownership clear nahi → data drift + escalations + audit findings.

Examples
	•	Finance becomes Owner of CoA
	•	GSM becomes Owner of Supplier Master
	•	HR becomes Owner of Employee hierarchy
	•	Tech becomes Custodian for Cloud→EBS data flows
	•	Data Governance team becomes Steward for cleansing rules

Color

Agar data governance cricket team hoti:
	•	Owner = Team Captain
	•	Steward = Coach
	•	Tech Custodian = Umpire (rules implement karta hai)

Migration Alignment

✔ Fusion becomes official SOR for master data → clear ownership
✔ EBS becomes read-only in later phases → ownership lines clean
✔ Every dataset gets Owner + Steward mapping
✔ Governance RACI (Responsible, Accountable, Consulted, Informed) mandatory

⸻

——————————————

6.2 DATA QUALITY MANAGEMENT (DQ Framework)

——————————————

Meaning

Data Quality means:
	•	Data is accurate
	•	Complete
	•	Consistent
	•	Valid
	•	Usable
	•	Timely

Migration mein DQ is not optional, it is survival.

Why It Matters

Fusion is stricter than EBS.
If DQ low hai:
	•	Supplier fails creation
	•	Invoice fails posting
	•	Payments stuck
	•	PO approvals break
	•	Tax compliance fails
	•	Reporting mismatches hotay hain

DQ issues = project delays + escalations.

Examples
	•	Duplicate suppliers in EBS → Fusion rejects
	•	Missing tax registration numbers → legal compliance issue
	•	Invalid bank accounts → payments fail
	•	Wrong OU codes → reporting mismatch

Color

DQ is like clean water.
Agar paani hi ganda ho, chai coffee ka taste bigad jayega (downstream systems fail).

Migration Alignment

✔ Pre-migration cleansing mandatory
✔ Data profiling (duplicate, missing, invalid)
✔ DQ rules documented per field
✔ Validation gates in integration
✔ Error-handling dashboards
✔ Fusion feedback loop for correction
✔ DQ KPIs monitored weekly

⸻

——————————————

6.3 DATA SECURITY & PRIVACY (Sensitive Data Protection)

——————————————

Meaning

Amex has strict security rules:
	•	PII data protection
	•	Payment data protection
	•	Role-based access control
	•	Encryption (at rest + in transit)
	•	Least-privilege principle
	•	Zero-trust model
	•	Data masking for non-production

Why It Matters For Migration

Fusion touches sensitive datasets:
	•	Employee addresses, emails
	•	Bank details
	•	Supplier TIN/VAT/GST
	•	Payment details
	•	Tax IDs

If these leak or are accessed wrongly → high-risk regulatory violations.

Examples
	•	Supplier bank accounts encrypted
	•	Employee SSN masked in test environment
	•	Payment approvals role-based
	•	EBS→Fusion extracts encrypted via SFTP

Color

Security is like locks in a bank vault—sirf authorized log hi locker khol sakte hain.

Migration Alignment

✔ All integrations encrypted
✔ Fusion role-based access matrix
✔ Sensitive fields masked in lower environments
✔ Audit logs for every data change
✔ MFA + SSO alignment for users
✔ GDPR rules for EU market data
✔ No raw data sharing outside secure zones

⸻

——————————————

6.4 DATA LIFECYCLE & RETENTION (7–10 Years Requirement)

——————————————

Meaning

Data lifecycle means:
	•	How long data stays in the system
	•	When it gets archived
	•	When it gets purged
	•	Where it gets stored after migration
	•	Which system retains history

Amex requires retention for 7+ years depending on market.

Why It Matters
	•	Fusion starts fresh with open items
	•	EBS contains historical data
	•	Lumi/OAC may store long-term data
	•	Compliance requires full visibility

Examples
	•	2015–2023 invoices → stay in EBS archive
	•	2024 onwards → live in Fusion
	•	All years → stitched together in Lumi
	•	Tax data → long retention (India 8 years)

Color

Retention is like keeping old documents in a safe cupboard.
Naye ghar mein sirf new documents lane hote hain, but old ones must still be preserved.

Migration Alignment

✔ EBS becomes historical archive
✔ Fusion stores current + future data
✔ Lumi stores combined long-term history
✔ Retention matrices per market required
✔ No mass history migration into Fusion

⸻

——————————————

6.5 METADATA & DATA LINEAGE (Where Data Came From & Why)

——————————————

Meaning

Lineage = data kahaan se aaya? kaise transform hua? kahan jaa raha hai?

This is crucial for:
	•	Audit
	•	Troubleshooting
	•	Reporting consistency
	•	Regulatory compliance
	•	Data reconciliation

Why It Matters

Without lineage:
	•	GL mismatches
	•	Supplier duplicates
	•	Invoice failures
	•	Wrong reporting
	•	Broken reconciliations

Examples
	•	Supplier created in Fusion → goes to EBS → goes to Lumi
	•	PO created in Fusion → posted → extracted to T-Data → loaded into EBS reporting
	•	Employee created in HCM → synced to Fusion → then to EBS

Lineage tells the full story.

Color

Lineage is the Google Maps history of your data—kis route se guzra, kis turn par rukha, sab pata hota hai.

Migration Alignment

✔ All integrations mapped end-to-end
✔ Field-level mapping documents
✔ Sequence diagrams
✔ Lineage maintained in Confluence/Jira
✔ Lumi-ready lineage metadata
✔ Standard naming conventions

⸻

——————————————

6.6 CONTROLS, AUDITABILITY & COMPLIANCE

——————————————

Meaning

Controls ensure data is:
	•	Valid
	•	Approved
	•	Authorized
	•	Reconciled
	•	Logged
	•	Auditable

This includes:
	•	SoD controls
	•	Approvals
	•	Validations
	•	Error-handling
	•	Reconciliation processes

Why It Matters

Controllers, auditors, and CFO office cannot sign off if:
	•	Data cannot be traced
	•	Approvals missing
	•	Exceptions not logged
	•	Invoices missing required fields

Fusion and EBS coexistence adds even more need for strong controls.

Examples
	•	3-way-match rules
	•	Supplier probation checks
	•	Payment block workflows
	•	Fusion audit logs
	•	Daily Cloud→EBS reconciliation reports
	•	Monthly archival and review logs

Color

Controls are like airport security — you check passport, bags, and boarding pass.
Without these checks, safety nahi hoti.

Migration Alignment

✔ EBS→Fusion reconciliation mandatory
✔ Fusion→EBS T-Data audit trails
✔ Role-based access and approvals
✔ Control logs stored securely
✔ Exception queues monitored daily

⸻

——————————————

6.7 CHANGE MANAGEMENT & GOVERNANCE OPERATING MODEL

——————————————

Meaning

Governance Operating Model decides:
	•	How decisions are taken
	•	Who approves architecture changes
	•	How markets request changes
	•	Who updates data definitions
	•	How integration or reporting changes are reviewed
	•	How new markets onboard

Why It Matters

Migration cannot run like a wild-west project.
It needs:
	•	Structure
	•	Discipline
	•	Approvals
	•	Central oversight
	•	Consistency across markets

Examples
	•	Master Data Governance Council
	•	Architecture Review Board (ARB)
	•	Data Steward weekly reviews
	•	Global Process Owner approvals
	•	Change Advisory Board (CAB) for go-lives

Color

It’s like a traffic control center — sab gaadiyan ek hi signal regime follow karte hain.

Migration Alignment

✔ Every change request reviewed centrally
✔ EBS→Fusion mapping approvals
✔ DQ exceptions monitored
✔ Weekly governance meetings
✔ Standard templates for onboarding
✔ Communication plan per wave

⸻

⭐ FINAL SUMMARY – AMEX DATA GOVERNANCE MAPPING

Fusion migration fully aligns with Amex Data Governance when:
	•	Fusion becomes SOR (ownership clarity)
	•	DQ gates enforce completeness & accuracy
	•	Integrations are encrypted & role-based
	•	EBS retains history for compliance
	•	Lumi stores cross-year consolidated data
	•	Metadata lineage clarifies data flow
	•	Controls ensure audit-ready posture
	•	Governance model drives decision-making

This proves that the EBS → Fusion strategy is:

✔ Compliant
✔ Secure
✔ Auditable
✔ Standardized
✔ Scalable
✔ Future-ready
