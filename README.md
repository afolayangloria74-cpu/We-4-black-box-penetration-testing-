# Week 4 - BlackBox Web Application Penetration Testing | NETWORKWALKS

## Project Overview
Black-box security assessment of a hospital web application.
Focus: Reconnaissance, attack surface mapping, and risk assessment.

## Scope
- Target: Hospital Website (Public pages only)
- Method: Black-box - No prior credentials, no insider knowledge
- Rules: No unauthorized access to patient data. Recon & reporting only.

## What I Did
1. **Reconnaissance:** Mapped all public pages - Home, About, Doctors, Contact, Services
2. **Attack Surface Mapping:** Identified 2 restricted portals:
   - Patient Portal - /patient/login.php
   - Staff Login - Internal staff access only
3. **Information Exposure:** Documented public info - address, contact, doctor names, departments
4. **Risk Assessment:** Rated risks and wrote remediation

## Key Findings
| Finding | Risk |
| --- | --- |
| Patient Portal exposed to internet | High |
| Staff Login exposed to internet | High |
| Public information disclosure | Medium |
| Site instability / connection closed | Low |

## Recommendations
- Enforce MFA on Patient & Staff logins
- Account lockout after failed attempts
- Encrypt sensitive PDFs
- Test only in isolated lab with test accounts

## Tools / Concepts
Manual Recon, WHOIS, DNS, Burp Suite, Nmap, Gobuster (concepts)

## Lesson Learned
Professional pentesting = Observe, Document, Assess Risk, Report - not breaking live systems.
