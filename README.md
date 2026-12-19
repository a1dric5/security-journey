# Security journey

My 52-week plan for going from zero to job-ready in cybersecurity, plus a write-up for every week's deliverable.

The living version of this checklist is the Claude Doc **[Cybersecurity from scratch: 52-week checklist](https://claude.ai/artifact/694WYxUWdUff4snecueunZ)**. This README is a copy of it from December 18, 2026, so I can tick boxes in Git as I go.

## Repo layout

- `weeks/phase-N-.../week-NN-.../README.md` holds one write-up per week, using [the template](weeks/TEMPLATE.md). Put screenshots, diagrams and scripts for that week in the same folder.
- `capstone/` is for the Phase 4 capstone project (weeks 47 and 48).

## How to use this

This plan takes someone from zero to job-ready in 52 weeks at about 10 hours a week, using only free resources except for two optional certifications. Tick each box as you finish it. Every week ends with a small deliverable, and those deliverables become your portfolio in Phase 5.

| Phase | Weeks | Goal |
|---|---|---|
| 1. Foundations | 1 to 13 | Networking, Linux and Python basics |
| 2. Security fundamentals | 14 to 26 | Core concepts, TryHackMe paths, optional Security+ |
| 3. Hands-on practice | 27 to 39 | CTFs, web hacking labs, a home lab |
| 4. Pick a lane | 40 to 48 | Go deep in blue team, red team, AppSec/cloud or GRC |
| 5. Get hired | 49 to 52 | Portfolio, community, applications |

- **Make a GitHub repo on day one** called something like `security-journey`. Every deliverable goes there as a short Markdown write-up.
- **Fall behind without guilt.** If a week runs long, push the next week back. Finishing matters more than the calendar.
- **Stay legal.** Only attack machines you own or platforms that invite it (TryHackMe, Hack The Box, PortSwigger, picoCTF).
- **Cert timing:** CompTIA launched Security+ SY0-801 on November 17, 2026 ([CompTIA](https://www.comptia.org/en/certifications/security/v8/)). If you sit the exam, study for the version you will actually take.

## Phase 1: Foundations (weeks 1 to 13)

By week 13 you can explain how a web request travels across a network, move around Linux from the terminal, and write small Python tools. Main resources: [Professor Messer Network+ N10-009](https://www.professormesser.com/network-plus/n10-009/n10-009-video/n10-009-training-course/), [OverTheWire Bandit](https://overthewire.org/wargames/bandit/), [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/).

### Week 1: Set up and get oriented

- [ ] Create a GitHub account and a `security-journey` repo with a README
- [ ] Install VS Code and Python 3
- [ ] Watch the first Messer Network+ videos on the OSI model
- [ ] Deliverable: a README listing your goals for the year

### Week 2: How networks are built

- [ ] Messer videos on networking devices, topologies and cabling
- [ ] Draw your home network: router, devices, ISP
- [ ] Deliverable: a diagram of your home network in the repo

### Week 3: IP addressing

- [ ] Messer videos on IPv4, IPv6 and subnetting
- [ ] Do 20 subnetting practice problems by hand
- [ ] Deliverable: a one-page subnetting cheat sheet

### Week 4: Ports, protocols and DNS

- [ ] Messer videos on TCP vs UDP, common ports and DNS
- [ ] Use `nslookup` or `dig` to look up five websites
- [ ] Deliverable: a table of 15 common ports and what runs on them

### Week 5: See traffic with Wireshark

- [ ] Install [Wireshark](https://www.wireshark.org/)
- [ ] Capture your own traffic loading a website and find the DNS query, TCP handshake and HTTP request
- [ ] Deliverable: annotated screenshots of a TCP handshake

### Week 6: Linux basics

- [ ] Install a Linux VM in [VirtualBox](https://www.virtualbox.org/wiki/Downloads) (Ubuntu is fine)
- [ ] Bandit levels 0 to 5
- [ ] Deliverable: notes on every command you used and what it does

### Week 7: Linux files and permissions

- [ ] Bandit levels 6 to 12
- [ ] Learn `chmod`, `chown`, users and groups
- [ ] Deliverable: a short write-up explaining Linux permissions in your own words

### Week 8: Linux processes and networking tools

- [ ] Bandit levels 13 to 20
- [ ] Practice `ps`, `grep`, `find`, `ssh`, `nc` and `curl`
- [ ] Deliverable: your own Linux command cheat sheet

### Week 9: Python basics

- [ ] Automate the Boring Stuff, chapters 1 to 6
- [ ] Write a script that reads a text file and counts word frequencies
- [ ] Deliverable: the script pushed to GitHub

### Week 10: Python with files and regex

- [ ] Automate the Boring Stuff chapters on regular expressions and reading files
- [ ] Write a log parser that pulls IP addresses out of a sample Apache log
- [ ] Deliverable: `log_parser.py` with a README

### Week 11: Python for networking

- [ ] Learn the `socket` module
- [ ] Build a simple port scanner and run it only against your own VM
- [ ] Deliverable: `port_scanner.py`

### Week 12: HTTP and the web

- [ ] Learn HTTP methods, status codes, headers and cookies
- [ ] Use browser DevTools to inspect requests on a site you use
- [ ] Use Python `requests` to call a public API
- [ ] Deliverable: a write-up explaining what happens when you type a URL

### Week 13: Review and catch up

- [ ] Finish any Bandit levels up to 20 you skipped
- [ ] Rewatch Messer videos on topics that still feel shaky
- [ ] Deliverable: a Phase 1 recap post in your repo: what clicked, what didn’t

## Phase 2: Security fundamentals (weeks 14 to 26)

By week 26 you know the core vocabulary of security and have finished two structured TryHackMe paths. Main resources: [TryHackMe learning paths](https://tryhackme.com/paths) (Pre Security and Cyber Security 101), [TryHackMe free path guide](https://tryhackme.com/resources/blog/free_path), [Professor Messer Security+](https://www.professormesser.com/category/security-plus/). Some TryHackMe rooms need a subscription; the free guide lists the free ones.

### Week 14: Security mindset

- [ ] Learn the CIA triad, threats vs vulnerabilities vs risk, and defense in depth
- [ ] Start the TryHackMe Pre Security path
- [ ] Deliverable: a one-page glossary of 20 security terms

### Week 15: Pre Security, networking and web

- [ ] Pre Security networking and “How the Web Works” modules (good review of Phase 1)
- [ ] Deliverable: notes on anything Pre Security taught that Phase 1 missed

### Week 16: Pre Security, Linux and Windows

- [ ] Finish the Pre Security path
- [ ] Note the Windows basics, since most companies run Windows
- [ ] Deliverable: a Windows vs Linux comparison table (files, users, logs)

### Week 17: Authentication and access control

- [ ] Learn passwords and hashing, MFA, least privilege, and how OAuth and SSO work at a high level
- [ ] Start the TryHackMe Cyber Security 101 path
- [ ] Deliverable: a write-up on why passwords are hashed, not encrypted

### Week 18: Cryptography basics

- [ ] Learn symmetric vs asymmetric encryption, hashing, digital signatures and TLS
- [ ] Cyber Security 101 cryptography rooms
- [ ] Deliverable: a diagram of a TLS handshake in your own words

### Week 19: Common attacks

- [ ] Learn phishing, malware types, brute force, man-in-the-middle and denial of service
- [ ] Analyze a real phishing email from your spam folder (headers, links, sender)
- [ ] Deliverable: a phishing analysis write-up

### Week 20: Command line for security

- [ ] Cyber Security 101 rooms on Linux, Windows and PowerShell
- [ ] Bandit levels 21 to 26
- [ ] Deliverable: updated cheat sheet with PowerShell commands

### Week 21: Security tools tour

- [ ] Cyber Security 101 rooms on Nmap, Wireshark and Burp Suite basics
- [ ] Nmap scan your own VM and explain every open port
- [ ] Deliverable: an Nmap scan report with explanations

### Week 22: Defensive security

- [ ] Cyber Security 101 rooms on SOC, SIEM, firewalls and IDS
- [ ] Learn what a security analyst does in a typical day
- [ ] Deliverable: a short note on which side (offense or defense) interests you so far

### Week 23: Offensive security

- [ ] Cyber Security 101 rooms on the attack lifecycle and Metasploit basics
- [ ] Read about the MITRE ATT&CK framework
- [ ] Deliverable: map one walkthrough room to ATT&CK techniques

### Week 24: Finish Cyber Security 101

- [ ] Complete the remaining Cyber Security 101 rooms
- [ ] Deliverable: a Phase 2 progress post with your TryHackMe profile link

### Week 25: Security+ prep (optional)

- [ ] Decide whether to sit Security+ now or later
- [ ] If yes, watch Messer videos for weak domains and do practice questions
- [ ] If no, spend the week on extra TryHackMe rooms you enjoyed
- [ ] Deliverable: a list of your weakest topics and a plan to fix them

### Week 26: Security+ exam or review

- [ ] If you’re sitting the exam, take it this week or schedule it
- [ ] Otherwise, review all Phase 2 notes and fill gaps
- [ ] Deliverable: a Phase 2 recap post

## Phase 3: Hands-on practice (weeks 27 to 39)

By week 39 you have solved real CTF challenges, worked through the main web vulnerability classes, and run attacks inside your own lab. Main resources: [picoCTF practice](https://play.picoctf.org/practice) and its [primer](https://primer.picoctf.org/), [PortSwigger Web Security Academy learning path](https://portswigger.net/web-security/learning-path), [OWASP Top 10](https://owasp.org/www-project-top-ten/), [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/), [Kali Linux](https://www.kali.org/get-kali/).

### Week 27: First CTF steps

- [ ] Make a picoCTF account and skim the primer
- [ ] Solve five “General Skills” challenges
- [ ] Deliverable: a write-up of your favorite solve

### Week 28: CTF categories

- [ ] Solve two challenges each in Cryptography, Forensics and Web Exploitation
- [ ] Deliverable: write-ups for three solves, one per category

### Week 29: Web security intro

- [ ] Read the OWASP Top 10 overview
- [ ] Install Burp Suite Community and set up the PortSwigger browser proxy
- [ ] Deliverable: a one-line summary of each OWASP Top 10 category

### Week 30: SQL injection

- [ ] PortSwigger SQL injection topic: read it and do the Apprentice labs
- [ ] Deliverable: a write-up explaining SQLi and how parameterized queries prevent it

### Week 31: Cross-site scripting

- [ ] PortSwigger XSS topic: Apprentice labs
- [ ] Deliverable: a write-up comparing reflected, stored and DOM XSS

### Week 32: Access control and authentication flaws

- [ ] PortSwigger access control and authentication topics: Apprentice labs
- [ ] Deliverable: a write-up on IDOR with a real-world example from news

### Week 33: Server-side attacks

- [ ] PortSwigger path traversal, command injection and SSRF: Apprentice labs
- [ ] Deliverable: a cheat sheet of payloads and how to fix each bug

### Week 34: Build your home lab

- [ ] Install Kali Linux in VirtualBox
- [ ] Set up an isolated host-only network
- [ ] Download a deliberately vulnerable VM such as Metasploitable 2 and put it on that network
- [ ] Deliverable: a lab diagram and setup guide in your repo

### Week 35: Attack your lab

- [ ] Nmap the vulnerable VM and list every service
- [ ] Exploit two services (Metasploit is fine)
- [ ] Deliverable: a mini pentest report: findings, risk, fix

### Week 36: Defend your lab

- [ ] Turn on logging on the target and watch your own attacks in the logs
- [ ] Patch or disable one service you exploited and confirm the attack fails
- [ ] Deliverable: a before and after write-up

### Week 37: OWASP Juice Shop

- [ ] Run Juice Shop locally (Docker or Node)
- [ ] Solve ten challenges of one or two stars
- [ ] Deliverable: write-ups for your three favorite

### Week 38: Live CTF

- [ ] Find a beginner-friendly CTF on [CTFtime](https://ctftime.org/) or picoCTF’s next event and play it, solo or with a team
- [ ] Deliverable: a post-event write-up of what you solved and what you learned

### Week 39: Review and reflect

- [ ] Clean up your repo so the write-ups are easy to browse
- [ ] Rank the work you enjoyed most: CTFs, web hacking, lab attacks, log watching
- [ ] Deliverable: a Phase 3 recap and a first guess at your lane

## Phase 4: Pick a lane (weeks 40 to 48)

By week 48 you have one area of real depth and a project in it. Spend weeks 40 to 42 trying all four lanes, then from week 43 tick only the line for the lane you chose.

| Lane | Typical first job | Main free resources |
|---|---|---|
| Blue team (defense) | SOC analyst | [Splunk free courses](https://www.splunk.com/en_us/training/free-courses/overview), [CyberDefenders labs](https://cyberdefenders.org/blue-team-labs), TryHackMe SOC Level 1 path |
| Red team (offense) | Junior penetration tester | [Hack The Box Academy](https://academy.hackthebox.com/), [TCM Practical Ethical Hacking](https://tcm-sec.com/academy/practical-ethical-hacking/), TryHackMe Jr Penetration Tester path |
| Building (AppSec or cloud) | Application or cloud security engineer | [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/), [flAWS cloud challenge](http://flaws.cloud/), PortSwigger Practitioner labs |
| Policy (GRC) | GRC or compliance analyst | [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework), [CIS Controls](https://www.cisecurity.org/controls), ISO 27001 overviews |

### Week 40: Try blue and red

- [ ] Blue: do one CyberDefenders lab and the first Splunk free course
- [ ] Red: do one easy Hack The Box or TryHackMe machine end to end
- [ ] Deliverable: a note on which felt more fun

### Week 41: Try building and policy

- [ ] Building: do the first three levels of flAWS, and review a small app of your own against the OWASP Top 10
- [ ] Policy: read the NIST CSF core functions and score your home setup against them
- [ ] Deliverable: a note on which felt more fun

### Week 42: Choose

- [ ] Pick one lane and write down why
- [ ] Look up five real job postings in that lane and list the repeated skills
- [ ] Deliverable: a lane decision doc with a skills gap list

### Week 43: Core skills, part 1

- [ ] Blue: Splunk search basics, then a CyberDefenders log analysis lab
- [ ] Red: Nmap and enumeration in depth, then two easy boxes
- [ ] Building: secure code review, with the OWASP cheat sheets on input validation and auth
- [ ] Policy: NIST CSF 2.0 in depth, with each function and category explained
- [ ] Deliverable: notes on this week’s topic

### Week 44: Core skills, part 2

- [ ] Blue: Windows event logs and Sysmon
- [ ] Red: privilege escalation on Linux, then one box
- [ ] Building: PortSwigger Practitioner labs in one topic
- [ ] Policy: risk assessment basics, with a likelihood times impact matrix
- [ ] Deliverable: one lab or exercise write-up

### Week 45: Core skills, part 3

- [ ] Blue: phishing and malware triage labs
- [ ] Red: privilege escalation on Windows, then one box
- [ ] Building: cloud IAM, with the rest of flAWS or IAM labs in AWS or GCP free tier
- [ ] Policy: the ISO 27001 structure and how it maps to NIST CSF
- [ ] Deliverable: one lab or exercise write-up

### Week 46: Core skills, part 4

- [ ] Blue: incident response process (NIST incident handling lifecycle)
- [ ] Red: Active Directory basics and attacks
- [ ] Building: threat model one app with STRIDE
- [ ] Policy: write a sample security policy (for example acceptable use or passwords)
- [ ] Deliverable: one lab or exercise write-up

### Week 47: Capstone project

- [ ] Blue: investigate a full CyberDefenders or Blue Team Labs case and write an incident report
- [ ] Red: root a medium box and write a full pentest report
- [ ] Building: secure an app you built: fix its findings, add security headers, set up a dependency scanner
- [ ] Policy: run a mock gap assessment for a fictional small company against NIST CSF
- [ ] Deliverable: capstone draft

### Week 48: Finish and polish the capstone

- [ ] Finish the capstone and get feedback from one person (a Discord, Reddit or classmate)
- [ ] Decide on a cert for later in your lane: CySA+ or BTL1 (blue), [PNPT](https://certifications.tcm-sec.com/pnpt/) or OSCP (red), a cloud security cert (building), or ISO 27001 Foundation (policy)
- [ ] Deliverable: the polished capstone in your repo

## Phase 5: Get hired (weeks 49 to 52)

By week 52 your portfolio is public, you have met people in the field, and your first applications are out. Local groups: [OWASP Seattle](https://owasp.org/www-chapter-seattle/) (events on [Meetup](https://meetup.com/owasp-seattle-chapter)) and BSides Seattle, whose 2027 call for speakers is on [Sessionize](https://sessionize.com/bsides-seattle-2027).

### Week 49: Portfolio

- [ ] Pick your best six write-ups, including the capstone, and link them from the repo README
- [ ] Optionally publish them on a simple blog (GitHub Pages works)
- [ ] Deliverable: a portfolio README a recruiter can skim in two minutes

### Week 50: Resume and LinkedIn

- [ ] Rewrite your resume around projects: tool, what you did, result
- [ ] Add your certs, TryHackMe or Hack The Box rank, and the portfolio link
- [ ] Update LinkedIn to match
- [ ] Deliverable: a security-focused resume

### Week 51: Community

- [ ] Attend one OWASP Seattle meetup or another local security event
- [ ] Introduce yourself to two people and follow up on LinkedIn
- [ ] Join one security Discord or online community and answer a beginner question
- [ ] Deliverable: notes on who you met and what they recommended

### Week 52: Apply

- [ ] Apply to ten roles: SOC analyst, security intern, junior pentester, AppSec intern or GRC analyst, depending on your lane
- [ ] Set up a tracker for applications and follow-ups
- [ ] Plan the next 90 days: next cert, next project, next CTF
- [ ] Deliverable: a one-year retrospective post

## Certifications by pathway

Certs for each security pathway, from entry level to senior, as of December 2026. A star (★) marks the ones that come up most in job postings. For internships, projects count for more than any cert past Security+.

**Works for any pathway:** ISC2 CC (a cheap first step), then **CompTIA Security+ ★** (V8, SY0-801), then **CISSP ★** later (it needs 5 years of experience). Security+ is the one that gets you through HR filters.

| Pathway | Entry | Mid | Advanced |
|---|---|---|---|
| GRC | Security+ | ISO 27001 Lead Auditor or Lead Implementer, **CISA ★**, CRISC, ISC2 CGRC | **CISM ★**, CISSP |
| SOC analyst | Security+, **CySA+ ★** | BTL1, HTB CDSA, Microsoft SC-200, Splunk certs | GIAC GCIH |
| Security awareness and UX | Security+ | SANS SSAP | Portfolio matters more than certs |
| Cloud security | CCSK | **AWS Security Specialty (SCS-C03) ★**, Google Professional Cloud Security Engineer, Azure AZ-500 | CCSP, CKS (Kubernetes) |
| AppSec | PortSwigger **BSCP**, Practical DevSecOps CDP | GIAC GWAPT or GWEB | **OSWE**, CSSLP |
| Privacy engineering | IAPP **CIPT** | CIPP/US, CIPM | ISACA CDPSE, FIP |
| Incident response and forensics | CySA+, HTB CDSA | **GCIH ★** | GCFA, GCFE, GNFA |
| Pentesting | eJPT, PenTest+ | PNPT, HTB CPTS, **OSCP+ ★** | OSEP, CRTO, GPEN |
| Detection engineering and threat hunting | CySA+, SC-200, Splunk | OffSec OSDA | GIAC GCIA, GCTI |
| AI and LLM security | IAPP **AIGP** | ISACA AAISM (needs CISM or CISSP), AAIA | SANS GOAA, Practical DevSecOps CAISP |
| Malware analysis and reverse engineering | None | Zero2Automated | GREM |
| Exploit development and vulnerability research | None | OSED | OSEE, GXPN |
| Cryptography | None | None | A degree and published papers, not certs |
| Leadership | None | CISSP | CISM, CCISO |

Notes:

- CEH still passes HR filters, but practitioners don't respect it much.
- AI security certs are new and still settling. CompTIA has announced SecAI+, but its details aren't confirmed yet. Published research and red-teaming writeups count for more than certs in this field.

### My picks (privacy, AppSec and AI security, aiming at Spring 2027 internships)

- [ ] **Security+**, the baseline filter for internships
- [ ] **BSCP** for AppSec. It's cheap and hands-on, and it pairs with full-stack work.
- [ ] **CIPT** for privacy engineering. It fits the privacy architecture I built for minors.
- [ ] **AIGP** later, if AI security grabs me. NLP research plus prompt-injection writeups will count for more than the cert.

Skip for now: CEH and the senior certs (CISSP, CISM, CCSP), because they need years of experience.

## Sources

Links checked on December 18, 2026.

- Networking: [Professor Messer Network+ N10-009](https://www.professormesser.com/network-plus/n10-009/n10-009-video/n10-009-training-course/), [Wireshark](https://www.wireshark.org/)
- Linux: [OverTheWire Bandit](https://overthewire.org/wargames/bandit/), [VirtualBox](https://www.virtualbox.org/wiki/Downloads), [Kali Linux](https://www.kali.org/get-kali/)
- Python: [Automate the Boring Stuff](https://automatetheboringstuff.com/)
- Fundamentals: [TryHackMe paths](https://tryhackme.com/paths), [TryHackMe free path guide](https://tryhackme.com/resources/blog/free_path), [Professor Messer Security+](https://www.professormesser.com/category/security-plus/), [CompTIA Security+ V8 (SY0-801)](https://www.comptia.org/en/certifications/security/v8/)
- Practice: [picoCTF](https://play.picoctf.org/practice), [picoCTF primer](https://primer.picoctf.org/), [CTFtime](https://ctftime.org/), [PortSwigger Web Security Academy](https://portswigger.net/web-security/learning-path), [OWASP Top 10](https://owasp.org/www-project-top-ten/), [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- Blue team: [Splunk free courses](https://www.splunk.com/en_us/training/free-courses/overview), [CyberDefenders labs](https://cyberdefenders.org/blue-team-labs)
- Red team: [Hack The Box Academy](https://academy.hackthebox.com/), [TCM Practical Ethical Hacking](https://tcm-sec.com/academy/practical-ethical-hacking/), [PNPT](https://certifications.tcm-sec.com/pnpt/)
- Building: [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/), [flAWS](http://flaws.cloud/)
- Policy: [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework), [CIS Controls](https://www.cisecurity.org/controls)
- Certifications: [CSO Online, in-demand security certs](https://www.csoonline.com/article/4194130/13-in-demand-it-security-certifications-for-higher-pay.html), [AWS Security Specialty SCS-C03](https://docs.aws.amazon.com/aws-certification/latest/examguides/security-specialty-03.html), [AI security certifications 2026](https://www.practical-devsecops.com/best-ai-security-certifications-2026/)
- Community: [OWASP Seattle](https://owasp.org/www-chapter-seattle/), [OWASP Seattle Meetup](https://meetup.com/owasp-seattle-chapter), [BSides Seattle 2027 call for speakers](https://sessionize.com/bsides-seattle-2027)
