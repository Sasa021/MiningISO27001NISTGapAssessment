# Amberkloof Fact Sheet

**Fictional company. Invented example answers.** Amberkloof Mining Systems (Pty) Ltd does not exist. Every answer in this fact sheet is made up practice scenario input for a portfolio gap assessment. It is not evidence about any real company, employer, client, or supplier. Nothing here has been checked against a real system.

## How to read this sheet

The answers follow the fictional company profile in [company-profile/README.md](company-profile/README.md) and use the roles named there. Any answer that adds a fact the profile does not state is practice input invented for this exercise.

The sheet records what exists today. It does not rate anything. The ISO 27001 Annex A sheet, the NIST CSF 2.0 sheet, the risk register, the OT tables, and the report are unchanged and still wait for the rating step.

Record names such as "EV-003 draft" are suggested fictional record names for the later evidence index. No evidence files have been created yet. "none" means no record exists.

Control ids are taken from [assessment/iso27001-annexA-gap.csv](assessment/iso27001-annexA-gap.csv) and [assessment/nist-csf-2-gap.csv](assessment/nist-csf-2-gap.csv).

## Part 1. Managing Director topics

| # | Topic | What exists today | Record that proves it |
| --- | --- | --- | --- |
| 1 | Systems that would stop the business if down | PitView and the pump PLCs at Red Dune, because the client contract depends on the water and dust circuit running. In Centurion, Ledgerpit, the file share with the drawings, Microsoft 365 email, and Active Directory. At Lepelle the stores PC matters for spares issue but the depot could work on paper for a day. | none |
| 2 | Who staff call when something looks wrong | Office staff call the IT Administrator in Centurion, and DeskOrchard after hours. At Red Dune a plant problem goes to the control room artisan first, then the Operations Superintendent. Staff are not sure whether a strange email counts as an IT problem or a plant problem. | EV-001 draft helpdesk contact card |
| 3 | Who is accountable for cyber risk | The Managing Director says cyber risk sits with the company, and in practice the IT Administrator handles it for office systems while the Operations Superintendent handles the Red Dune plant. No role is named in writing, and there is no security manager. | none |
| 4 | Information security policy, who approved it, when staff last read it | A two page IT acceptable use note was drafted by the IT Administrator in 2024. It was never approved by the Managing Director. Staff have not been asked to read it. There is no OT section. | EV-002 draft IT acceptable use note |
| 5 | Risks the company has accepted | No risk has been formally accepted. The Managing Director accepts in practice that supplier remote access is handled by phone, and that PLC projects have no formal backup. Nothing is written down. | none |
| 6 | How cyber risk is weighed against safety and money risk | The monthly management meeting reviews a safety risk register kept by the Operations Superintendent and a finance risk list kept by the Finance Manager. Cyber risk is not on either list and is raised only after something goes wrong. | EV-003 draft safety risk register extract |
| 7 | What clients and vendors may not do on our systems | The Managing Director would not allow a client or vendor to connect their own laptop to a PLC, or to take copies of drawings off site. There is no written rule, and supplier laptops have been connected to panels on site. | none |
| 8 | Security budget or named person this year | There is no separate security budget. Security spend comes out of the general IT budget held by the IT Administrator, and covers Microsoft 365 licences, Shieldline, and Highveld Cloud Backup. No person is named for security work. | EV-004 draft IT budget summary |
| 9 | Who asks security questions when a new project starts | Nobody is assigned. The Design Engineering Lead asks about drawings and cost on a new pump skid, and the IT Administrator is told once equipment is ordered. The new depot LTE link was installed by Bushlink without an IT review. | none |
| 10 | Personal information held, and who owns each set | Employee files are owned by the HR Manager. Payroll is owned by the Finance Manager and processed by PayMica. Occupational health records sit with Stonehealth, and Amberkloof keeps fitness certificates. Workshop CCTV is owned by the Workshop Manager. TrackOre holds driver identity and location, and the Operations Superintendent can pull history. Email holds mixed data. Visitor records at Red Dune are kept by Red Dune Iron. No privacy officer is named. | EV-005 draft personal information list |
| 11 | Who notifies the Information Regulator and affected people after a breach | Nobody is named. The Managing Director says the company would take legal advice, but there is no procedure and no contact details for the Information Regulator on file. | none |
| 12 | Whether incidents get reported to SAPS | There is no rule. A laptop theft at Lepelle was reported to SAPS for the insurance claim. A suspicious email in finance last year was not reported. | EV-006 draft Lepelle theft insurance report |
| 13 | Who phones Red Dune Iron if the water circuit has to stop | The Operations Superintendent phones the Red Dune Iron site manager. The number is on the superintendent's phone and on the control room notice board. There is no written escalation list and no backup contact if the superintendent is off rotation. | EV-007 draft control room notice board photo |
| 14 | The one failure that must not be ignored | The Operations Superintendent names a wrong set point or a stopped spray that lets dust rise or overflows the settling dam. The IT Administrator names ransomware on the file share that encrypts the drawings and exported PLC projects. | none |
| 15 | Next document to read, and who holds it | The DeskOrchard managed service contract, held by the IT Administrator, and the Red Dune operations contract with Red Dune Iron, held by the Managing Director. Neither has been read for security clauses. | EV-008 draft contract index |

## Part 2. Domain sections

### 2.1 Governance and risk

| Ref | Related ISO 27001:2022 Annex A control id(s) | Related NIST CSF 2.0 subcategory id(s) | What exists today | Record |
| --- | --- | --- | --- | --- |
| GOV-01 | A.5.1 | GV.PO-01, GV.PO-02 | The only written security document is the unapproved 2024 IT acceptable use note. It has not been reviewed since it was drafted and does not cover OT. | EV-002 draft IT acceptable use note |
| GOV-02 | A.5.2, A.5.4 | GV.RR-01, GV.RR-02 | Security duties are split informally between the IT Administrator and the Operations Superintendent. Managers are not told that security is part of their job, and nothing is written in job descriptions. | none |
| GOV-03 | A.5.31 | GV.OC-03 | The Finance Manager knows POPIA applies to employee and payroll data, but no list of legal, regulatory, or contract security duties is kept. The Red Dune contract security clauses have not been checked. | none |
| GOV-04 | A.5.8 | GV.OC-04 | Security is not part of project planning. A new pump skid or depot link goes ahead on cost and delivery dates, and IT is told after the order. | none |

### 2.2 Access control

| Ref | Related ISO 27001:2022 Annex A control id(s) | Related NIST CSF 2.0 subcategory id(s) | What exists today | Record |
| --- | --- | --- | --- | --- |
| ACC-01 | A.5.16 | PR.AA-01 | Each office employee gets a named Active Directory and Microsoft 365 account, requested by the HR Manager on an email to the IT Administrator. Contractors at Red Dune sometimes use a shared office account for time sheets. | EV-009 draft joiner request emails |
| ACC-02 | A.5.18, A.6.5 | PR.AA-05 | When someone leaves, the HR Manager emails the IT Administrator, and the account is disabled within about a week. Contractor accounts at the end of a rotation are not tracked. No access review has been done. | EV-010 draft leaver list |
| ACC-03 | A.8.5 | PR.AA-03 | Multifactor authentication is turned on for Microsoft 365 email and Teams for all staff. | EV-011 draft Microsoft 365 MFA settings screenshot |
| ACC-04 | A.8.5, A.6.7 | PR.AA-03 | Remote access to the Centurion network uses a VPN with a username and password only. The control room artisan uses the same VPN from home when asked to look at a fault. | none |
| ACC-05 | A.8.2 | PR.AA-05 | The IT Administrator and two DeskOrchard engineers hold domain administrator rights. DeskOrchard uses one shared administrator account. Administrator rights are not reviewed. | EV-012 draft administrator rights list |
| ACC-06 | A.5.17 | PR.AA-01 | Passwords must be at least eight characters. The engineering workstation and the PitView server share one local administrator password, which is written on a label inside the control room cabinet. | none |
| ACC-07 | A.5.15, A.8.3 | PR.AA-05 | There is no written access control policy. File share permissions on the drawings folder allow every design and workshop user to edit, and nobody has checked them in two years. | none |

### 2.3 Asset management

| Ref | Related ISO 27001:2022 Annex A control id(s) | Related NIST CSF 2.0 subcategory id(s) | What exists today | Record |
| --- | --- | --- | --- | --- |
| AST-01 | A.5.9 | ID.AM-01 | The IT Administrator keeps a laptop and server spreadsheet for Centurion and the workshop. It was last updated about fourteen months ago. Lepelle and Red Dune devices are partly listed. | EV-013 draft IT asset spreadsheet |
| AST-02 | A.5.9 | ID.AM-01, ID.AM-02 | There is no OT asset list. The control room artisan knows the PLCs, HMIs, PitView server, and engineering workstation but keeps no inventory with firmware versions. | none |
| AST-03 | A.5.12, A.5.13 | ID.AM-05, ID.AM-07 | Information is not classified or labelled. The Design Engineering Lead treats drawings as confidential by habit, but documents carry no marking. | none |
| AST-04 | A.5.11, A.7.9 | ID.AM-08 | Laptops are returned when staff leave and signed off on an HR checklist. USB drives and site radios are not always collected, especially at Lepelle. | EV-014 draft HR exit checklist |
| AST-05 | A.7.10, A.7.14 | PR.PS-03 | Old laptops and hard drives are stored in a cupboard in Centurion. Some are wiped by reinstall before reuse, and none are recorded as destroyed. | none |

### 2.4 Incident response

| Ref | Related ISO 27001:2022 Annex A control id(s) | Related NIST CSF 2.0 subcategory id(s) | What exists today | Record |
| --- | --- | --- | --- | --- |
| INC-01 | A.5.24 | ID.IM-04 | There is no written incident response plan. DeskOrchard tickets are the only process, and they cover IT faults only. | none |
| INC-02 | A.6.8 | RS.MA-02 | Staff know to call the IT Administrator or DeskOrchard, and the artisan for plant faults. There is no single reporting channel, and security events are not separated from faults. | EV-001 draft helpdesk contact card |
| INC-03 | A.5.25 | DE.AE-08 | There are no written criteria for deciding when an event is a security incident. A plant trip is logged as a fault even if its cause is unknown. | none |
| INC-04 | A.5.26 | RS.MA-01, RS.MI-01 | Last year a finance mailbox was used to send fake payment requests. The IT Administrator reset the password and turned on MFA. No incident record was kept and nobody checked other mailboxes. | EV-016 draft finance mailbox ticket |
| INC-05 | A.5.28 | RS.AN-06, RS.AN-07 | No procedure exists for preserving logs or disk images. Logs from the finance incident were not saved. | none |
| INC-06 | A.5.5, A.5.6 | RS.CO-02 | There is no contact list for SAPS, the Information Regulator, or any incident response specialist. DeskOrchard has no incident response duty in its contract. | none |

### 2.5 Backup and recovery

| Ref | Related ISO 27001:2022 Annex A control id(s) | Related NIST CSF 2.0 subcategory id(s) | What exists today | Record |
| --- | --- | --- | --- | --- |
| BAK-01 | A.8.13 | PR.DS-11 | The Centurion file share and Ledgerpit are backed up every night to Highveld Cloud Backup in South Africa. The IT Administrator checks the job email each morning. | EV-017 draft backup job report |
| BAK-02 | A.8.13 | PR.DS-11, RC.RP-03 | A full restore has never been tested. Single files have been restored from the file share when a user deleted one by mistake. | none |
| BAK-03 | A.8.13 | PR.DS-11 | The PitView historian, the engineering workstation, and PLC projects are not in any backup job. PLC projects are copied to the file share only when the artisan remembers. | none |
| BAK-04 | A.8.14 | PR.IR-03 | Red Dune uses Bushlink VSAT as the main link and LTE as backup. The LTE failover worked during a VSAT outage last winter. | EV-018 draft Bushlink outage ticket |
| BAK-05 | A.5.30 | RC.RP-02 | There is no written recovery order that says what to restore first at Red Dune or in Centurion. | none |

### 2.6 Network security and segmentation

| Ref | Related ISO 27001:2022 Annex A control id(s) | Related NIST CSF 2.0 subcategory id(s) | What exists today | Record |
| --- | --- | --- | --- | --- |
| NET-01 | A.8.20, A.8.21 | PR.IR-01 | Each site has a firewall managed by the IT Administrator, with DeskOrchard helping after hours. Firewall rules are changed when something breaks and are not reviewed on a schedule. | none |
| NET-02 | A.8.22 | PR.IR-01, ID.AM-03 | The Red Dune office LAN and the plant network are separated by a firewall, and the jump host sits between them. The engineering workstation can also be reached by remote desktop straight from the office LAN, which bypasses the jump host. | EV-019 draft network sketch with artisan notes |
| NET-03 | A.8.22 | ID.AM-03 | The Centurion, workshop, depot, and Red Dune office networks are joined by site to site VPNs on one flat address plan. A laptop on the workshop LAN can reach the Centurion file share and the Red Dune office LAN. | none |
| NET-04 | A.8.22 | ID.AM-03 | The panel test bench in the eMalahleni electrical bay is plugged into the workshop LAN so panel programs can be loaded from the job pack share. | none |
| NET-05 | A.8.23 | PR.IR-01 | Web filtering runs on corporate laptops through Shieldline. The workshop cutter PC, the stores PC, and the engineering workstation have no web filtering. | none |

### 2.7 Supplier relationships

| Ref | Related ISO 27001:2022 Annex A control id(s) | Related NIST CSF 2.0 subcategory id(s) | What exists today | Record |
| --- | --- | --- | --- | --- |
| SUP-01 | A.5.19 | GV.SC-04, ID.AM-04 | There is no supplier list for security. The Finance Manager keeps a purchasing supplier list that does not say which suppliers can see data or connect to systems. | none |
| SUP-02 | A.5.20 | GV.SC-05 | The DeskOrchard contract covers helpdesk hours and response times. It has no security clause and no duty to report a compromise. | EV-008 draft contract index |
| SUP-03 | A.5.19, A.5.22 | DE.CM-06 | Suppliers, including DeskOrchard and panel vendors, connect with TeamViewer when asked by phone. There is no approval log, and sessions are not closed or checked afterwards. | none |
| SUP-04 | A.5.23 | GV.SC-05 | The IT Administrator does not know which country hosts the Microsoft 365 tenant. TrackOre and Highveld Cloud Backup hosting locations are known only for Highveld, which is in South Africa. | none |
| SUP-05 | A.5.20 | GV.SC-05, GV.OC-03 | The PayMica and Stonehealth agreements have not been checked for operator duties or breach notice. Nobody knows whether they must tell Amberkloof if data is exposed. | none |

### 2.8 Physical security

| Ref | Related ISO 27001:2022 Annex A control id(s) | Related NIST CSF 2.0 subcategory id(s) | What exists today | Record |
| --- | --- | --- | --- | --- |
| PHY-01 | A.7.1, A.7.2 | PR.AA-06 | The Centurion office floor uses access cards, and visitors sign a book at reception and are escorted. Cards of leavers are collected on the HR exit checklist. | EV-014 draft HR exit checklist |
| PHY-02 | A.7.3 | PR.AA-06 | The Centurion server corner is a locked room. The IT Administrator holds the key, and a spare key is kept in the Finance Manager's drawer. Access is not logged. | none |
| PHY-03 | A.7.2, A.7.3 | PR.AA-06 | The Red Dune control room is inside the client site gate, which uses Red Dune Iron induction cards. The control room door is often propped open on day shift. | none |
| PHY-04 | A.7.4 | DE.CM-02 | Workshop CCTV records to a local recorder and keeps about fourteen days. Nobody reviews footage unless there is a theft or damage. The Red Dune control room has no camera of its own. | none |
| PHY-05 | A.7.7 | PR.DS-01 | Printed job packs and drawings are left on workshop benches overnight. Control room screens are not locked when the artisan walks to a pump house. | none |

### 2.9 OT and ICS at Red Dune

| Ref | Related ISO 27001:2022 Annex A control id(s) | Related NIST CSF 2.0 subcategory id(s) | What exists today | Record |
| --- | --- | --- | --- | --- |
| OTS-01 | A.8.5, A.5.16 | PR.AA-03, PR.AA-01 | The control room artisan and the shift operators sign in to PitView with one shared operator account. PitView keeps no record of which person made a change. | none |
| OTS-02 | A.8.2 | PR.AA-05 | The engineering workstation uses one shared local login known to the artisan, the Operations Superintendent, and visiting panel technicians. | none |
| OTS-03 | A.8.32 | ID.RA-07 | The artisan changes set points and PLC logic when the plant needs it and tells the Operations Superintendent if production is affected. There is no change record and no second person check before a PLC project is loaded. | none |
| OTS-04 | A.8.9 | PR.PS-01 | Copies of PLC projects sit on the engineering workstation and sometimes on a USB drive. There is no record of which version is the approved one running on each PLC. | none |
| OTS-05 | A.8.8 | PR.PS-02, ID.RA-01 | PitView, the HMIs, and the PLCs are patched only when a vendor visits or a fault forces it. The PitView server runs an operating system version that the vendor no longer supports. | none |
| OTS-06 | A.8.19, A.5.19 | PR.PS-05 | A Mothlight technician connected a laptop to a pump panel on site earlier this year to update firmware. There is no rule for supplier laptops or USB drives on the plant. | none |
| OTS-07 | A.8.22 | ID.AM-03 | The water trucks and graders send GPS and engine data to TrackOre over LTE. The artisan believes this path cannot reach a PLC, but no drawing confirms it. | none |
| OTS-08 | A.5.30 | PR.IR-03 | If PitView stops, the pumps and sprays keep running in their last state, and operators can switch to local control at the pump house HMIs. This has been used during a PitView fault but never written down. | none |

### 2.10 Logging and monitoring

| Ref | Related ISO 27001:2022 Annex A control id(s) | Related NIST CSF 2.0 subcategory id(s) | What exists today | Record |
| --- | --- | --- | --- | --- |
| LOG-01 | A.8.15 | PR.PS-04 | Microsoft 365 audit logging is on with the default retention. Nobody exports or reviews the logs unless there is a problem. | none |
| LOG-02 | A.8.16 | DE.CM-09, DE.AE-02 | Shieldline alerts go to the IT Administrator's mailbox. DeskOrchard looks at them after hours only if a ticket is opened. There is no record showing that each alert was checked. | none |
| LOG-03 | A.8.16 | DE.CM-01 | Firewall and VPN logs are kept on the devices for a short time and are read only when a connection fails. Nobody monitors network traffic for adverse events. | none |
| LOG-04 | A.8.16 | DE.CM-01 | PitView raises process alarms for levels, flows, and faults. Nobody treats these alarms as possible security events, and after hours the control room operator on shift is the only person who sees them. | none |

### 2.11 People and awareness

| Ref | Related ISO 27001:2022 Annex A control id(s) | Related NIST CSF 2.0 subcategory id(s) | What exists today | Record |
| --- | --- | --- | --- | --- |
| PPL-01 | A.6.3 | PR.AT-01 | Office staff watched a phishing awareness video at induction about two years ago. Control room, workshop, and depot staff were not included, and there has been no refresher. | EV-020 draft induction attendance list |
| PPL-02 | A.6.3 | PR.AT-02 | The IT Administrator and the control room artisan have had no OT security training. | none |
| PPL-03 | A.6.1 | GV.RR-04 | Criminal record checks are done before hiring for payroll and control room roles. Contractors on the operations contract are checked by their own agencies, and Amberkloof does not see the results. | none |
| PPL-04 | A.6.6 | GV.RR-04 | Employment contracts include a confidentiality clause. Contractors sign the Red Dune Iron site induction, not an Amberkloof confidentiality agreement. | EV-015 draft employment contract clause |
