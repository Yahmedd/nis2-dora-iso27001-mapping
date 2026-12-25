# NIS2, DORA & SOC 2 → ISO/IEC 27001:2022 mapping

A practical crosswalk showing how an organisation that already runs (or is building) an ISO/IEC 27001:2022 ISMS can reuse it to meet two EU regulations and the US SOC 2 attestation:

- **NIS2**: Directive (EU) 2022/2555, Article 20 (governance), Article 21 (cybersecurity risk-management measures) and Article 23 (incident reporting).
- **DORA**: Regulation (EU) 2022/2554, the five pillars for financial entities: ICT risk management, ICT incident management and reporting, resilience testing, ICT third-party risk, and information sharing.
- **SOC 2**: AICPA Trust Services Criteria (Security CC1–CC9, plus Availability, Confidentiality, Processing Integrity and Privacy).

For each requirement the mapping gives the ISO 27001 clauses and Annex A controls that cover it, how well they cover it, and **what ISO 27001 does not give you**: the extra work each framework demands on top of a certified ISMS.

## Files

| File | Content |
|---|---|
| [`mapping/nis2_to_iso27001.csv`](mapping/nis2_to_iso27001.csv) | NIS2 Art. 20, 21(2)(a)–(j) and 23 → ISO 27001 clauses / Annex A controls, coverage level, gaps |
| [`mapping/dora_to_iso27001.csv`](mapping/dora_to_iso27001.csv) | DORA pillars and key articles → ISO 27001, coverage level, gaps |
| [`gap_summary.md`](gap_summary.md) | The regulation-specific items an ISO 27001 ISMS does **not** cover by itself |
| [`mapping/soc2_to_iso27001.csv`](mapping/soc2_to_iso27001.csv) | SOC 2 Trust Services Criteria (CC1–CC9, A1, C1, PI1, P) → ISO 27001:2022, coverage level, gaps |
| [`soc2_vs_iso27001.md`](soc2_vs_iso27001.md) | SOC 2 vs ISO 27001: how they differ and what to add to an ISMS to pass SOC 2 |

## Coverage scale

| Level | Meaning |
|---|---|
| **Full** | The ISO 27001 clause/control covers the requirement if implemented as intended |
| **Partial** | ISO 27001 covers the topic, but the regulation adds specific obligations (deadlines, scope, formats, frequency) |
| **Gap** | Not addressed by ISO 27001; needs a separate process or document |

The NIS2 ratings compare ISO 27001 with the text of the directive. Implementing Regulation (EU) 2024/2690 sets more detailed requirements for some digital providers, such as cloud, data centre and managed service providers. Those are not rated here.

## How to use it

1. Start from your Statement of Applicability (SoA): each mapped control you have already implemented is reusable evidence.
2. Work through every **Partial** and **Gap** row: these are the additions to plan (reporting timelines, register of ICT providers, resilience testing programme…).
3. Record the regulation reference next to the control in your SoA, so one set of evidence serves both the ISO audit and the regulator.

## Disclaimer

This is an indicative crosswalk written for learning and portfolio purposes. It is not legal advice. Always check the official texts (EUR-Lex), national transposition laws for NIS2, and the DORA regulatory technical standards (RTS/ITS) before relying on it.

Author: Ahmed Mejbri, Security Engineer (ISO 27001 GRC + infrastructure security).
