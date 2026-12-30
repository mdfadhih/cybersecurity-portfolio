# Mohamed Fadhih — Cybersecurity Portfolio

> Junior SOC Analyst | Sentinel, Splunk & AWS Security | Melbourne, Australia

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-38bdf8)](https://cybersecurity-portfolio-drab.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5)](https://www.linkedin.com/in/fadhih)
[![GitHub](https://img.shields.io/badge/GitHub-mdfadhih-181717)](https://github.com/mdfadhih)

---

## About

Master of Cybersecurity from Monash University (Group of Eight) with security operations internship experience triaging and investigating alerts in Microsoft Sentinel and Splunk, AWS IAM security auditing, and hands-on SOC detection labs. Previously a full-stack developer, which adds troubleshooting and API skills. Full Australian work rights, based in Melbourne.

---

## Cybersecurity Projects

### Project 1 — Centralised Log Monitoring & Threat Detection

> Microsoft Sentinel · KQL · Log Analytics · MITRE ATT&CK · NIST SP 800-61

Cloud-based SOC detection lab on Microsoft Azure. Simulated attack activity against a Windows Server 2022 VM, wrote 5 custom KQL detection rules mapped to MITRE ATT&CK, and documented 3 incident reports aligned to NIST SP 800-61.

**Rules covered:** T1110 Brute Force · T1053 Scheduled Task · T1059.001 PowerShell · T1087 Account Discovery · T1078 Valid Accounts

→ [GitHub](https://github.com/mdfadhih/soc-lab-threat-detection)

---

### Project 2 — Home SOC Lab

> Wazuh · Splunk · Kali Linux · MITRE ATT&CK · NIST SP 800-61

Home SOC lab on VirtualBox with 3 VMs (Ubuntu with Wazuh, Windows Server 2022 target, Kali attacker). Ran 5 simulated attacks from Kali Linux, generating 1,195 Wazuh alerts including one Level 12 Critical alert. Built 3 Splunk dashboards and wrote 3 incident reports.

**Key stats:** 1,195 total alerts · Level 12 Critical (T1484) · 112 auth failures · nmap + Hydra + Metasploit

→ [GitHub](https://github.com/mdfadhih/home-soc-lab)

---

### Project 3 — Python Vulnerability Scanner

> Python · OWASP · Docker · GitHub Actions

Small Python web vulnerability scanner implementing 5 OWASP-related checks. Generates HTML reports with severity ratings and remediation guidance. Tested against DVWA, packaged in Docker, with GitHub Actions CI.

**OWASP coverage:** A01 Directory Traversal · A03 SQL Injection + XSS · A05 Security Headers + Open Ports

→ [GitHub](https://github.com/mdfadhih/python-vuln-scanner)

---

### Project 4 — Secure AWS Baseline (Terraform and CI/CD)

> Terraform · AWS · CloudTrail · GuardDuty · IAM Access Analyzer · GitHub Actions · Checkov

A security baseline for an AWS account defined entirely in Terraform and deployed through a GitHub Actions pipeline: KMS-encrypted CloudTrail, GuardDuty, IAM Access Analyzer and an MFA-protected least-privilege role. The pipeline uses GitHub OIDC instead of stored keys, separate plan and apply roles, a Checkov scan that fails the build, and manual approval before apply. Deployed to a live account, verified, then torn down.

→ [GitHub](https://github.com/mdfadhih/secure-aws-baseline)

---

### Project 5 — Digital Forensics Investigations (Monash FIT5223, 2024)

> Disk forensics · Network forensics · Memory analysis · Evidence hashing

Three investigations, each on a separate evidence set: recovered account, registry and browser artefacts from a Windows disk image and verified evidence with MD5, SHA-1 and SHA-256 hashes; analysed a packet capture of a web-server attack; and analysed a Windows 11 memory dump to identify two malware infections, their reverse-shell servers and a malicious network share.

University coursework. Evidence files and solutions are not published.

---

## Certifications

- 🎓 Master of Cybersecurity — Monash University (Group of Eight)
- ☁️ AWS Certified Cloud Practitioner — [Verify](https://cp.certmetrics.com/amazon/en/public/verify/credential/67a489278fc440b8828ece3d54208acf)
- 🔐 Google Cybersecurity Professional Certificate — [Verify](https://www.coursera.org/account/accomplishments/specialization/SDLSL31BZ7EZ)
- 🎯 CompTIA Security+ — In progress

---

## Experience

**Independent Contractor, AI Project Work — Mercor** _(Jul 2026–present, remote, project-based)_
- Software Engineering Expert, Coding Agent Evaluation (Nov 2026–present): compare AI coding agents side by side on software engineering tasks, documenting behaviour and writing evidence-based comparisons
- Generalist Expert (Jul–Nov 2026): contributed to AI-related project work for a Mercor client

**Cloud & Security Operations Intern — Digillium** _(Sep–Dec 2025)_
- Triaged 500+ security alerts a month in Microsoft Sentinel and Splunk, escalating those needing action with documented findings
- Investigated 40+ high-severity incidents using alert and log data, recording findings, escalation details and response steps
- Worked with incident response playbooks aligned with NIST SP 800-61

**AWS Cloud & Infrastructure Intern — Whizzstar** _(Jan–Jul 2025)_
- Audited 200+ AWS IAM policies for excessive permissions, supporting a move towards least privilege
- Identified and remediated 23 critical security misconfigurations in AWS
- Wrote Python scripts to automate cloud compliance and security checks

**Earlier:** Casual Research Assistant (Software Development), Monash University (2023–2024) · Full Stack Developer, GrandBiz IT Solutions (2020–2023)

---

## Contact

📍 Melbourne, Australia · Full Work Rights
📩 mdfadhih377@gmail.com
💼 Open to: SOC Analyst · Security Analyst · Cloud Security roles
