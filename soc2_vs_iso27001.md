# SOC 2 and ISO 27001: one control set, two reports

Many SaaS companies need both: **ISO/IEC 27001** for European customers and **SOC 2** for US customers. They overlap heavily, so the efficient path is to build one control set and produce evidence for both. The mapping is in [`mapping/soc2_to_iso27001.csv`](mapping/soc2_to_iso27001.csv) (AICPA Trust Services Criteria → ISO 27001:2022 clauses and Annex A).

## How they differ

| | ISO/IEC 27001 | SOC 2 |
|---|---|---|
| What it is | Certification of a management system (ISMS) | Attestation report by a licensed CPA firm |
| Scope | The ISMS scope you define | The system (service) you describe, plus the criteria categories you choose |
| Mandatory content | Clauses 4–10 + Statement of Applicability against Annex A | **Security** (Common Criteria CC1–CC9); Availability, Confidentiality, Processing Integrity and Privacy are optional |
| Evidence | Audit at a point in time, then yearly surveillance | **Type I**: design at a date · **Type II**: operating effectiveness over a period (often 6–12 months) |
| Output | Certificate | Report with the auditor's opinion, the system description and the test results |

## Coverage (40 criteria groups mapped)

- **Full: 26**: a well-run ISMS already covers them (access, operations, change, availability, confidentiality).
- **Partial: 12**: same topic, but SOC 2 expects something more specific or looks beyond information security.
- **Gap: 2**: fraud risk assessment and processing integrity.

The ratings assume that the ISMS scope includes the whole system described in the SOC 2 report. They compare ISO 27001 with the wording of each criterion and use the AICPA points of focus to interpret it. The points of focus are guidance, so missing one does not lower a rating by itself.

## What to add to an ISO 27001 ISMS to pass SOC 2

| # | Item | Why |
|---|---|---|
| 1 | **System description** | SOC 2 reports describe the service, its boundaries, components and commitments to customers |
| 2 | **Evidence over a period** | Type II tests that controls ran all along (tickets, logs, access reviews every quarter), not only that they exist |
| 3 | **Fraud risk assessment** (CC3.3) | Not explicit in ISO 27001 |
| 4 | **Board or independent oversight** (CC1.2) | ISO asks for top management commitment, SOC 2 looks for oversight independent from management |
| 5 | **Code of conduct with acknowledgement** (CC1.1) | Expected evidence for integrity and ethical values |
| 6 | **Complementary user entity controls** | What customers must do themselves (e.g. manage their own users) |
| 7 | **Processing integrity / privacy controls** | Only if those categories are in scope; privacy is better served by ISO/IEC 27701 |
| 8 | **Wider objectives** (CC3.1) | ISO sets information security objectives. SOC 2 also needs the service commitments made to customers |
| 9 | **Structure, staffing and accountability** (CC1.3 to CC1.5) | Board oversight of the structure, staff retention and succession, and incentives tied to control duties |
| 10 | **Vendor and partner risk** (CC9.2) | Include business partners, and risks such as a vendor's financial failure |

## What ISO 27001 requires that SOC 2 does not

- The full **management-system clauses**: context, ISMS scope, Statement of Applicability, internal audit programme, management review, continual improvement.
- A **certification body** audit and a certificate that customers can verify.

## Takeaway

Build one control set mapped to both, collect evidence continuously (it serves the ISO surveillance audit and the SOC 2 Type II period at the same time), then add the few SOC 2-specific items above.

*Indicative mapping for learning and portfolio purposes. SOC 2 criteria come from the AICPA Trust Services Criteria; check the current official text before relying on it.*
