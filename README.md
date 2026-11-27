# Cybersecurity Technical Portfolio 

**Afiz (AJ) Jiwa** | GRC | ServiceNow SecOps & IRM

This is where my hands-on security work lives. Labs show I can do the technical analysis. The GRC investigations show what happens next: scoring the risk, finding which controls failed, and tracking the fix to closure.

For my GRC focus and roadmap, see [GRC-Governance-Risk-Compliance](https://github.com/atoz-guy/GRC-Governance-Risk-Compliance).

----

## What's here

| Folder | What's in it | Related certs |
|---|---|---|
| [SOC-Defensive-Labs](SOC-Defensive-Labs) | TCM Security PSAA labs: Wireshark, tcpdump, Snort, Splunk, endpoint triage, MITRE ATT&CK, YARA, plus my own log analysis guide and practice lab | Security+, Google Cybersecurity, ServiceNow CIS-SIR, TCM PSAA (in progress) |
| [Forward-Deployed-Identity-Security](Forward-Deployed-Identity-Security) | Work in progress: CyberArk PAM, Microsoft Entra, and connecting both to ServiceNow | SC-300, SC-100, ServiceNow SecOps, CyberArk (planned) |
| [Cloud-Security-Labs](Cloud-Security-Labs) | Azure and Microsoft 365 compliance and identity labs | AZ-104, SC-300, SC-401, SC-100 |
| [Service-Desk-Labs](Service-Desk-Labs) | Help desk case studies from TCM PHDA: lockouts, permissions, networking, ticket lifecycle | TCM PHDA, Google IT Support, ServiceNow CSA |
| [tools/Python-Automation-Lab](tools/Python-Automation-Lab) | Python scripts for IT automation and security: GRC audit logger with risk scoring, ticket logger, PCEP labs | PCEP |
| [tools/simulations](tools/simulations) | Simulation projects | |
| [Roadmaps/AI-Agentic-Security-Roadmap](Roadmaps/AI-Agentic-Security-Roadmap) | Road to remote PAM / Identity Security Engineer with AI agent security as my edge: notes on APIs, IAM, PAM and AI agents | |
| [Roadmaps/Cyber-Robotics-Blueprint](Roadmaps/Cyber-Robotics-Blueprint) | Cyber and robotic automation blueprint, plus a Virtual Turtle Maze Solver | |

**GRC work** (the [GRC-Labs](https://github.com/atoz-guy/GRC-Governance-Risk-Compliance/tree/main/GRC-Labs) investigations and policy-as-code labs, and the Excel GRC tools) lives in my [GRC hub](https://github.com/atoz-guy/GRC-Governance-Risk-Compliance).

---

## How the pieces connect

1. **Detect:** a SOC lab finds something (a phishing email, a strange login, bad traffic)
2. **Score:** rate it with Likelihood x Impact using my [risk matrix](https://github.com/atoz-guy/GRC-Governance-Risk-Compliance/blob/main/GRC-Labs/Analysis-After-It-Happens/risk-matrix.md)
3. **Map:** find the NIST 800-53 controls that should have stopped it
4. **Track:** open it in ServiceNow and follow it to closure

---

## Related repos

- [GRC-Governance-Risk-Compliance](https://github.com/atoz-guy/GRC-Governance-Risk-Compliance): GRC hub (labs, Excel tools, healthcare GRC)
- [ServiceNow](https://github.com/atoz-guy/ServiceNow): ServiceNow certs and builds
