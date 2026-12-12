# ISO 27001 and NIST CSF Gap Assessment: Amberkloof Mining Systems

A governance, risk, and compliance (GRC) gap assessment of a fictional mid sized South African mining equipment and operations company, measured against ISO/IEC 27001:2022 Annex A and NIST CSF 2.0, with an operational technology (OT) lens drawn from IEC 62443.

> **Fictional company.** Amberkloof Mining Systems (Pty) Ltd is invented for this portfolio project. It is not a real business and is not based on any real employer, client, mine, or supplier. Every answer, record, and observation in this repository is practice scenario material. No real company data is used.

**Status:** scenario fact sheet complete; control ratings and risk scoring in progress.

## What this project is

I built this project to practise a full GRC gap assessment end to end: scoping a company that runs both office IT and plant OT, gathering facts through structured interviews, mapping current practice to two recognised frameworks, and turning that into risk and a management roadmap. The South African legal setting, POPIA and the Cybercrimes Act, is part of the scope because the company holds employee, payroll, and occupational health information.

| Framework | How I use it here |
| --- | --- |
| ISO/IEC 27001:2022 Annex A | 93 controls, referenced by control number with short paraphrased titles. The standard text is not copied. |
| NIST CSF 2.0 | 106 subcategories across Govern, Identify, Protect, Detect, Respond, and Recover, rated with the CSF tiers. Wording follows NIST CSWP 29. |
| IEC 62443 | High level only: zones, conduits, and the seven foundational requirement themes for the Red Dune plant. |
| POPIA and the Cybercrimes Act | Legal context for privacy safeguards, breach notification, and reporting cyber offences. Not legal advice. |

## The Amberkloof context

Amberkloof builds surface mining equipment, such as conveyor modules, transfer chutes, dust suppression skids, and pump sets, and it runs the pit water circuit and dust suppression sprays under contract at Red Dune Pit for the client Red Dune Iron.

| Item | Fictional detail |
| --- | --- |
| Size | About 420 permanent employees and about 60 contractors |
| Sites | Head office in Centurion, a fabrication workshop in eMalahleni, the Red Dune Pit contract site in the Northern Cape, and Lepelle Depot in Limpopo |
| IT | One IT administrator in Centurion, with after hours cover from the managed service provider DeskOrchard. Microsoft 365, Active Directory, the Ledgerpit ERP, a file share, and Highveld Cloud Backup |
| OT at Red Dune | PitView SCADA, a historian, PLCs on pumps, dosing, and sprays, local HMIs, an engineering workstation, and a jump host with a historian replica in an industrial DMZ |
| Fleet | Water trucks and graders that send GPS and engine data to the TrackOre telematics cloud |
| Remote links | Bushlink VSAT as the main link at Red Dune, with LTE as backup |

A PLC failure or a bad set point can stop dust suppression or overflow a settling dam, so OT risk here is also a safety and environmental risk. The full profile is in [company-profile/README.md](company-profile/README.md).

## Methodology

1. **Scope and context.** I start from the company profile and its network sketch, and I keep the assessment inside Amberkloof systems and the plant it operates.
2. **Fact gathering.** I interview the fictional roles in the profile, from the Managing Director to the control room artisan and the DeskOrchard service lead, using the questionnaire in [docs/interview-questionnaire.md](docs/interview-questionnaire.md). I record what exists today and the record that would prove it, and I keep assumed facts labelled. The scenario answers are collected in [Amberkloof-Fact-Sheet.md](Amberkloof-Fact-Sheet.md).
3. **Annex A gap rating.** Each of the 93 controls gets a current state, a target state, and a gap rating on the scale in [docs/method.md](docs/method.md), with evidence, an owner, and a priority.
4. **NIST CSF 2.0 tiers.** Each subcategory gets a current tier and a target tier, from Tier 1 Partial to Tier 4 Adaptive. The gap is the target tier minus the current tier.
5. **Risk scoring.** Each risk is scored as likelihood (1 to 5) times impact (1 to 5), then given a treatment and one owner.
6. **OT zones and conduits.** The Red Dune plant is reviewed by Purdue level zones and conduits, and against the seven IEC 62443 requirement themes, without certifying any zone.
7. **Report.** The sheets feed an executive report with the South African legal context and a 30, 60, and 90 day roadmap.

## Fact sheet observations

The scenario fact sheet has 73 rows: 15 leadership topics answered from the Managing Director's perspective, and 58 control level rows. Together they reference 53 ISO 27001 Annex A controls and 48 NIST CSF 2.0 subcategories. Most rows describe practices that are only partly in place or missing, and only a few describe practices that are fully in place, such as multifactor authentication on Microsoft 365 and nightly backups of the file share and Ledgerpit. These are fact sheet observations, not rated findings.

Headline observations from [Amberkloof-Fact-Sheet.md](Amberkloof-Fact-Sheet.md):

1. **Governance is informal.** There is no named security owner or security budget, and the only written security document is an unapproved 2024 IT acceptable use note that does not cover OT (leadership topics 3, 4, and 8; GOV-01).
2. **Restores are untested and OT is not backed up.** The file share and Ledgerpit are backed up nightly, but a full restore has never been tested, and the PitView historian, engineering workstation, and PLC projects are in no backup job (BAK-01 to BAK-03).
3. **Segmentation is partial.** A firewall and jump host sit between the Red Dune office LAN and the plant, but the engineering workstation can be reached by remote desktop from the office LAN, bypassing the jump host. The four office networks share one flat address plan (NET-02, NET-03).
4. **Shared logins on OT systems.** PitView operators share one operator account, and the engineering workstation uses one shared login known to staff and visiting panel technicians (OTS-01, OTS-02).
5. **Supplier remote access is unmanaged.** Suppliers connect over TeamViewer when asked by phone, with no approval log, and supplier contracts such as the DeskOrchard agreement carry no security or breach notice clause (SUP-02, SUP-03, OTS-06).
6. **Incident readiness is thin.** There is no written incident response plan, no contact list for SAPS or the Information Regulator, and nobody is named to notify the Regulator or affected people after a breach (INC-01, INC-06; leadership topic 11).

## Repository structure

| Path | What it holds |
| --- | --- |
| [README.md](README.md) | This project page |
| [Amberkloof-Fact-Sheet.md](Amberkloof-Fact-Sheet.md) | Fictional scenario fact sheet: 15 leadership topics and 58 control level rows |
| [company-profile/README.md](company-profile/README.md) | The fictional Amberkloof profile: sites, roles, systems, vendors, and network sketch |
| [docs/method.md](docs/method.md) | Assessment method and rating scales |
| [docs/interview-questionnaire.md](docs/interview-questionnaire.md) | Interview questions by topic and role |
| [docs/report-template.md](docs/report-template.md) | Report structure, including the South African legal context |
| [docs/screenshot-checklist.md](docs/screenshot-checklist.md) | Screenshots planned for the portfolio write up |
| [assessment/README.md](assessment/README.md) | Guide to the assessment workbooks |
| [assessment/iso27001-annexA-gap.csv](assessment/iso27001-annexA-gap.csv) | ISO 27001:2022 Annex A sheet, 93 controls |
| [assessment/nist-csf-2-gap.csv](assessment/nist-csf-2-gap.csv) | NIST CSF 2.0 sheet, 106 subcategories |
| [assessment/risk-register.csv](assessment/risk-register.csv) | Risk register, 12 risk rows |
| [assessment/ot-iec62443.md](assessment/ot-iec62443.md) | OT zones, conduits, and IEC 62443 requirement themes |
| [evidence/README.md](evidence/README.md) | Evidence index and interview note format |
| [LICENSE](LICENSE) | MIT License |

## What this project demonstrates

1. Scoping a GRC assessment for a company with both corporate IT and plant OT, across four sites and a client boundary.
2. Mapping current practice to ISO/IEC 27001:2022 Annex A and NIST CSF 2.0, and linking each observation to control and subcategory ids.
3. Gathering and structuring evidence through role based interviews, and separating what is stated from what is assumed.
4. Thinking about OT risk in safety and environmental terms, using Purdue zones, conduits, and IEC 62443 themes.
5. Placing privacy and incident duties in South African law, including POPIA breach notification and reporting to SAPS.
6. Writing for management: clear observations, named owners, and a practical roadmap.

## About me

I am Mosa Mofokeng, a cybersecurity analyst based in Cape Town, South Africa. I hold ISC2 CC and Microsoft SC-200.

1. LinkedIn: [linkedin.com/in/mosa-m-159919264](https://www.linkedin.com/in/mosa-m-159919264)
2. GitHub: [github.com/Sasa021](https://github.com/Sasa021)

## License

This repository is released under the MIT License. See [LICENSE](LICENSE).
