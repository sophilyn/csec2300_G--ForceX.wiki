# G-ForceX: Private AI Document Assistant

A CSEC 2300 capstone project by **Sophia Gomez** and **Karlie Garcia** (University of the Incarnate Word).

You ask questions about **approved** documents, and an AI model that runs **only on your own computer** answers them. Nothing is sent to an outside AI service. We secured the system with controls across all five Security+ (SY0-701) domains and tested each one.

## Start here
- 📄 **[Final Report](Final-Report)**: use case, threat model, architecture, every control with its test and evidence, risk acceptances, limitations, and how to run it.
- 🧪 [Security Testing Results – Milestone 4](Security-Testing-Results-%E2%80%93-Milestone-4): the team's manual tests on Windows.
- 🚨 [Incident Response Plan](G-FORCE-X-%E2%80%93-Incident-Response-Plan): the team's plan. The runbook with commands is in `docs/incident-response.md`.
- 🛡️ [Control 1 Documentation](Control-1-Documentation) · [Control 2 Documentation](Control-2-Documentation)
- 💻 [Repository README](https://github.com/sophilyn/csec2300_G--ForceX#readme): quickstart, architecture diagram, contribution table.

## Status at a glance
| Control | Result |
|---|---|
| 1. Firewall (network segmentation) | 13/13 network checks |
| 2. Monitoring and audit logs | 14/14 live checks, with alerts |
| 3. Backup and recovery | 16/16 disaster drill |
| 4. Access control (agent allowlist) | All unapproved-file attempts refused |
| 5. Vulnerability scanning (CI) | 6 required gates; 0 ignored vulnerabilities |
| 6. Encryption (HTTPS, keys, backups) | 11/11 TLS checks |
| 7. Incident response | 16/16 drill, 62 s from attack to recovery |
| Prompt injection | 3 of 4 attacks blocked. **Not complete.** |
