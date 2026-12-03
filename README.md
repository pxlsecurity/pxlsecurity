<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/pxlsec-dark.png"><img src="assets/pxlsec.png" width="88" alt="PXLSec"></picture></p>

<h1 align="center">PXLSec</h1>

<p align="center">
  <b>Independent penetration testing and offensive security.</b><br>
  Sofia, Bulgaria · since 2014 · clients across the EU and worldwide
</p>

<p align="center">
  <a href="https://pxlsec.com/">pxlsec.com</a> ·
  <a href="https://pxlsec.com/contact">Request a proposal</a> ·
  <a href="https://www.linkedin.com/company/pxlsecurity/">LinkedIn</a> ·
  <a href="https://clutch.co/profile/pxlsecurity">Reviews on Clutch</a>
</p>

---

We test systems the way an attacker would, then report what we found with the evidence and the fix.
A small senior team: the people who scope an engagement are the people who run it.

## Research

What we found and published. Everything is collected on [pxlsec.com/research](https://pxlsec.com/research).

**Latest**

- [Kylin: a new phishing kit behind a DHL text in Bulgaria](https://pxlsec.com/blog/kylin-phishing-kit-dhl-bulgaria): one text message traced to a fleet of 52 servers. [Technical appendix](https://pxlsec.com/blog/kylin-phishing-kit-technical-appendix) · [indicators and rules](https://github.com/pxlsecurity/threat-intelligence)
- [ARTEX at machine speed](https://pxlsec.com/blog/artex-in-the-open): cybercrime, espionage and 1,329 indexed control planes
- [Inside an iGaming platform](https://pxlsec.com/blog/igaming-platform-security-assessment): 41 security findings and where the money leaks. [22-point checklist](https://pxlsec.com/blog/igaming-platform-security-checklist) for operators and game providers
- [A penetration test report your enterprise customer will accept](https://pxlsec.com/blog/penetration-test-report-your-customer-will-accept): what a customer's security team checks before accepting a report
- [Disproving the CVE: when the version banner lies](https://pxlsec.com/blog/disproving-the-cve)
- [Remediation decay](https://pxlsec.com/blog/remediation-decay): what we found when we retested last year's findings
- [What we actually find](https://pxlsec.com/blog/what-we-actually-find): recurring patterns from our engagements

**Security advisories: 10 CVEs found by our researchers and disclosed to the vendors**

| CVE | Product | Issue |
| --- | --- | --- |
| [CVE-2025-50674](https://pxlsec.com/research/openmediavault-privilege-escalation-cve-2025-50674) | OpenMediaVault | Local privilege escalation |
| [CVE-2024-33911](https://pxlsec.com/research/school-management-pro-sql-injection-cve-2024-33911) | Weblizar School Management Pro | SQL injection |
| [CVE-2024-32136](https://pxlsec.com/research/bwl-advanced-faq-manager-sql-injection-cve-2024-32136) | BWL Advanced FAQ Manager | SQL injection |
| [CVE-2024-31370](https://pxlsec.com/research/aikit-sql-injection-cve-2024-31370) | AIKit for WordPress | SQL injection |
| [CVE-2024-30240](https://pxlsec.com/research/calendarista-sql-injection-cve-2024-30240) | Typps Calendarista | SQL injection |
| [CVE-2024-0566](https://pxlsec.com/research/smart-manager-sql-injection-cve-2024-0566) | Smart Manager for WordPress | SQL injection |
| [CVE-2024-0405](https://pxlsec.com/research/burst-statistics-sql-injection-cve-2024-0405) | Burst Statistics for WordPress | SQL injection |
| [CVE-2024-0399](https://pxlsec.com/research/woocommerce-customers-manager-sql-injection-cve-2024-0399) | WooCommerce Customers Manager | SQL injection |
| [CVE-2024-0365](https://pxlsec.com/research/fancy-product-designer-sql-injection-cve-2024-0365) | Fancy Product Designer | SQL injection |
| [CVE-2023-0830](https://pxlsec.com/research/easynas-command-injection-cve-2023-0830) | EasyNAS | OS command injection |

**Open-source tools for penetration testers**

Free under the MIT licence. Python 3.8 or newer, standard library only, each with a practice lab and tests.

| Tool | What it does |
| --- | --- |
| [authz-matrix](https://github.com/pxlsecurity/authz-matrix) | Finds broken access control: replays the same requests as several users and shows who received data they should not |
| [keycloak-external-check](https://github.com/pxlsecurity/keycloak-external-check) | A read-only outside review of a Keycloak server: redirect addresses, password grant, registration, administration exposure |
| [socketio-probe](https://github.com/pxlsecurity/socketio-probe) | Shows who can connect to which Socket.IO namespace and what each user receives |
| [spa-endpoint-map](https://github.com/pxlsecurity/spa-endpoint-map) | Lists the API endpoints hidden in a single-page application's JavaScript, without sending a request to the API |
| [hybrid-app-audit](https://github.com/pxlsecurity/hybrid-app-audit) | Reviews the settings and web code inside a Cordova, Capacitor or Ionic mobile app from its APK or IPA, without running it |
| [n1ql-injection](https://github.com/pxlsecurity/n1ql-injection) | Detects and proves N1QL (SQL++) injection in applications that use Couchbase |
| [k8s-readonly-audit](https://github.com/pxlsecurity/k8s-readonly-audit) | A Kubernetes security review that only reads, and never stores secret values |

**Data**

- [threat-intelligence](https://github.com/pxlsecurity/threat-intelligence): indicators, YARA and Suricata rules, fingerprints and hunting queries from our threat research. TLP:CLEAR
- [Findings research](https://pxlsec.com/findings-report): aggregate data from our own engagements, free and ungated
- [Case studies](https://pxlsec.com/case-studies): anonymised engagements, what we found and what changed

## What we test

[Penetration testing](https://pxlsec.com/services/penetration-testing) · [Mobile application security](https://pxlsec.com/services/mobile-application-security) · [Cloud penetration testing](https://pxlsec.com/services/cloud-penetration-testing) · [Internal network and Active Directory assessment](https://pxlsec.com/services/active-directory-assessment) · [AI / LLM penetration testing](https://pxlsec.com/services/ai-penetration-testing) · [Desktop application penetration testing](https://pxlsec.com/services/desktop-application-penetration-testing) · [Wi-Fi penetration testing](https://pxlsec.com/services/wireless-penetration-testing) · [Firmware and embedded penetration testing](https://pxlsec.com/services/firmware-embedded-penetration-testing) · [Red teaming](https://pxlsec.com/services/red-teaming) · [Threat-led testing (DORA, TIBER-EU)](https://pxlsec.com/services/threat-led-penetration-testing) · [Purple teaming](https://pxlsec.com/services/purple-teaming) · [Social engineering](https://pxlsec.com/services/social-engineering)

Not sure which one you need? [Six questions, then a recommendation](https://pxlsec.com/which-test).

## Testing for an audit or a regulation

[SOC 2](https://pxlsec.com/compliance/soc-2) · [ISO/IEC 27001](https://pxlsec.com/compliance/iso-27001) · [PCI DSS](https://pxlsec.com/compliance/pci-dss) · [DORA](https://pxlsec.com/compliance/dora-tlpt) · [NIS2](https://pxlsec.com/compliance/nis2) · [EU AI Act](https://pxlsec.com/compliance/eu-ai-act)

We deliver the testing and the evidence. We are not an auditor, assessor or certification body; your auditor decides what they accept.

## How we work

- **Manual, by senior testers.** We exploit and chain findings to prove real impact, not hand over scanner output.
- **Evidence and the fix for every finding**, then a retest of the fixes.
- **Confidential by default.** We work under NDA and do not publish client names. [How we protect your information](https://pxlsec.com/trust).

## Talk to a tester

Tell us what you want to protect. A senior tester will help you agree the scope and next steps; we usually reply within one business day.

**[Request a proposal](https://pxlsec.com/contact)** · hello@pxlsec.com

<sub>PXLSecurity LTD. · 12 Vasil Levski Blvd., 1142 Sofia, Bulgaria · VAT BG203239331</sub>
