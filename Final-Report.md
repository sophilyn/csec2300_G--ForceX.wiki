# G-ForceX Final Report: Private AI Document Assistant

**Course:** CSEC 2300 Foundations of Cyber Security, University of the Incarnate Word
**Team:** G-ForceX: Sophia Gomez (`sophilyn`) and Karlie Garcia (`karliegj28`)
**Repository:** [sophilyn/csec2300_G--ForceX](https://github.com/sophilyn/csec2300_G--ForceX) · **Report date:** 2026-11-19

> **Summary:** we built a document assistant that answers questions from **approved** documents using an AI model that runs **only on our own computer** (Ollama in Docker). We then secured it with controls across all five CompTIA Security+ (SY0-701) domains. Each control has an automated or documented test, and the results are linked below. Prompt-injection protection is **not** complete: one of four attacks still changes the model's reply. File access stayed limited in every test.

## Contents
1. [Use case and scope](#1-use-case-and-scope)
2. [Threat model](#2-threat-model)
3. [Architecture](#3-architecture)
4. [The ADK agent](#4-the-adk-agent)
5. [Security controls](#5-security-controls)
6. [Testing and results](#6-testing-and-results)
7. [CI security pipeline](#7-ci-security-pipeline)
8. [Risk acceptances](#8-risk-acceptances)
9. [Limitations](#9-limitations)
10. [How to run it](#10-how-to-run-it)
11. [Team, project management and AI assistance](#11-team-project-management-and-ai-assistance)

---

## 1. Use case and scope
Students and staff want to ask questions about class notes or company policies **without sending private documents to an outside AI service** such as ChatGPT. G-ForceX runs the AI model locally and lets an AI agent read **only documents on an approved list**. All documents in the project are fictional.

**Security requirements** (from [#32](https://github.com/sophilyn/csec2300_G--ForceX/issues/32)):
1. Keep documents and AI processing local.
2. Allow access to approved documents only.
3. Protect documents from unauthorized access.
4. Detect and defend against prompt injection.
5. Keep credentials out of GitHub.
6. Keep security logs.
7. Validate documents before processing.
8. Back up and recover securely.

**Out of scope:** public AI services, real confidential data, and public internet access to the app.

## 2. Threat model

**Assets**
- the approved document;
- an **unapproved** document that must never be revealed (`unapproved_policy.txt`, which holds a fictional project code);
- user accounts and chats;
- the Open WebUI secret key and HTTPS keys;
- the audit log;
- backups;
- the availability of the app.

**Threat actors**
- A **malicious document author**, who hides instructions in a document (indirect prompt injection).
- A **curious or malicious user** of the agent, who tries to read files that aren't approved.
- **Someone on the same network** (LAN) who tries to reach the services.
- A **compromised dependency or container image** (supply chain).
- An **accidental insider**, for example a team member who commits a secret.
- **Hardware failure, loss or ransomware**, leading to data loss.

| STRIDE | Threat | Main controls | Residual risk |
|---|---|---|---|
| Information disclosure | The agent is tricked into reading an unapproved or system file (`../`, symlinks, `/etc/passwd`) | Allowlist tool with path containment; only the approved file is mounted, read-only | Low. Every attempt was refused in tests. |
| Tampering / Elevation | A document hides instructions (prompt injection) | Untrusted-data wrapping, tag neutralization, a reminder after the documents; the agent has one tool with no arguments | **Medium.** The delimiter-escape attack still changes the reply (0/5 blocked), but no file access was gained. |
| Information disclosure | Someone on the LAN or another container reaches Ollama, the agent or Open WebUI | Segmented Docker networks; only the HTTPS proxy is published, on `127.0.0.1`; the agent has no internet | Low |
| Information disclosure | A user attaches an unapproved file in the chat, or uses the raw model directly | Normal users can only chat with the G-ForceX agent (allowlist); raw models are admin-only; normal users cannot attach files | Medium. Admins bypass permissions, and in Open WebUI v0.12.5 a signed-in user can still upload through the API (the agent never uses uploads) |
| Information disclosure | Browser traffic is read on the wire | HTTPS (TLS 1.3) proxy; port 3000 only redirects | Low. Container-to-container traffic is HTTP (RA-003). |
| Spoofing | Password guessing on Open WebUI | Log review alerts on 5+ failed sign-ins | Medium. There is no lockout. Sign-up is off and new accounts need admin approval ([#81](https://github.com/sophilyn/csec2300_G--ForceX/pull/81)). |
| Information disclosure | A secret is committed to GitHub | `.gitignore`, gitleaks in CI, Compose refuses to start without the key | Low |
| Tampering | A vulnerable dependency or image | pip-audit, Trivy, bandit and hadolint in CI; pinned versions and digests | Low to medium. The Open WebUI image is not scanned in CI. |
| Repudiation | Misuse cannot be traced | JSON audit log with `query_id`, UTC times, redaction; evidence collection with hashes | Medium. The log is not tamper-proof. |
| Denial of service | Logs fill the disk; a dependency DoS | Docker log size limits; CVEs fixed (RA-001/002 closed) | Low |
| Denial of service | Data loss or ransomware | Encrypted, verified backups; a tested full restore | Low if backups are copied off the laptop |

## 3. Architecture
```mermaid
flowchart LR
    Browser["Browser on this computer"] -->|"https://127.0.0.1:3443 (TLS 1.3)"| Proxy
    subgraph Host["Docker on the team member's computer"]
        subgraph edge_net["edge_net"]
            Proxy["Caddy HTTPS proxy<br/>only service with host ports"]
        end
        subgraph webui_net["webui_net"]
            WebUI["Open WebUI<br/>chat interface"]
        end
        subgraph agent_net["agent_net (internal: no internet)"]
            Agent["ADK agent<br/>non-root, read-only<br/>OpenAI-compatible API, key required"]
        end
        Ollama["Ollama<br/>llama3.2:3b (local)"]
        Proxy --> WebUI
        WebUI -->|"agent_api_net (internal)<br/>API key"| Agent
        WebUI -.->|"raw models: admin only"| Ollama
        Agent --> Ollama
        Agent --> Tool["get_approved_documents<br/>allowlist tool"]
        Tool -->|"read-only mount"| Approved[("approved_class_notes.txt")]
        Unapproved[("unapproved_policy.txt<br/>never mounted")]
    end
    subgraph GitHub["GitHub: every pull request"]
        CI["6 security gates"] --> Protect["Branch protection on main:<br/>6 checks + 1 approval"]
    end
```
- **Ollama** runs the model locally. Document text never goes to an outside AI service.
- **Open WebUI chats go through the ADK agent** ([#82](https://github.com/sophilyn/csec2300_G--ForceX/pull/82)). Normal users see only one model, *G-ForceX Agent (approved documents only)*, so every normal-user chat goes through the allowlist. Open WebUI reaches the agent over a private internal network (`agent_api_net`) with a shared API key. The raw Ollama models are admin-only. The agent also works from the command line.
- **Only the Caddy proxy has host ports,** and only on `127.0.0.1`: 3443 for HTTPS, and 3000, which only redirects to HTTPS.
- Every container has an explicit network, and CI enforces the segmentation rules.

## 4. The ADK agent
- **Framework:** Google Agent Development Kit (ADK) **2.14.1**, with LiteLLM pointing at `ollama_chat/llama3.2:3b`.
- **One tool, with no arguments:** `get_approved_documents`. The small 3B model invented file names when it had list and read tools. A single tool with no arguments removed that failure, and it also means the model cannot even *ask* for another file.
- **Allowlist checks in code**, tested by unit tests:
  - a file-name pattern;
  - the resolved path must stay inside the approved folder (blocks `..` and symlink escapes);
  - `.txt` or `.md` only;
  - a 64 KiB per-file and 128 KiB total size limit.
- **Untrusted data:** document text is wrapped in `<untrusted_document>` tags. Fake tags inside a document are removed, and a reminder follows the documents (a "sandwich" defense).
- **Container:**
  - non-root (UID 10001), read-only filesystem, all capabilities dropped, `no-new-privileges`;
  - base image pinned by digest;
  - no published port, on an internal network with no internet;
  - only the approved file mounted, read-only.
- **Retry:** if the model prints its tool call as text instead of calling it, the agent retries once in a fresh session.

## 5. Security controls

### The 7 controls from our plan (user story [#1](https://github.com/sophilyn/csec2300_G--ForceX/issues/1), Milestone 1), as built
| # | Control | Type | SY0-701 domain | How it is enforced | Verifying test | Result | Evidence |
|---|---|---|---|---|---|---|---|
| 1 | Firewall configuration | Preventive | 3.0 Security Architecture | Segmented Docker networks; the agent's network is internal (no internet); only the proxy is published, on 127.0.0.1; CI network rules | `tests/network/check_network.sh` | **13/13** (macOS and Windows); 3 failures before the change | [#46](https://github.com/sophilyn/csec2300_G--ForceX/pull/46), [#48](https://github.com/sophilyn/csec2300_G--ForceX/pull/48), `docs/network-firewall.md`, Windows Firewall [#10](https://github.com/sophilyn/csec2300_G--ForceX/issues/10) |
| 2 | Security monitoring and audit logs | Detective | 4.0 Security Operations | JSON audit log (questions with secrets redacted; never document text); `query_id` links events; log review ALERTs on 3+ refused requests, failed queries, damaged lines and 5+ failed sign-ins; Docker log size limits | `tests/logging/check_audit_logs.sh`, `tests/logging/review_logs.sh` | **14/14** live checks | [#47](https://github.com/sophilyn/csec2300_G--ForceX/pull/47), [#50](https://github.com/sophilyn/csec2300_G--ForceX/pull/50), `docs/audit-logging.md`, [#15](https://github.com/sophilyn/csec2300_G--ForceX/issues/15) |
| 3 | Data backup and recovery | Corrective | 3.0 Security Architecture | One AES-256 encrypted backup of every volume and the config; SHA-256 checksum plus a manifest inside the encryption; the restore verifies everything before changing anything | `tests/backup/check_backup_restore.sh` (disaster drill) | **16/16**: identical restore, the app runs from the restored data, wrong passphrase and tampering refused | [#49](https://github.com/sophilyn/csec2300_G--ForceX/pull/49), [#51](https://github.com/sophilyn/csec2300_G--ForceX/pull/51) (fix), `docs/backup-recovery.md`, [#17](https://github.com/sophilyn/csec2300_G--ForceX/issues/17) |
| 4 | Access control and user permissions | Preventive | 3.0 Security Architecture (least privilege); 4.0 (accounts) | Agent allowlist tool and a read-only single-file mount; Open WebUI chats go through the agent, and normal users see only the agent; sign-up off, new accounts pending, normal users cannot attach files, CORS limited to our address; agent API needs a key | Unit tests (traversal, symlink, type, size); real-model no-leak test; `tests/openwebui/check_agent_chat.sh`; `tests/openwebui/check_access.sh` | All unapproved-file attempts refused; chat test **10/10** (answers Bluebird, never Maple-739); access test **8/8** plus 1 documented gap | [#38](https://github.com/sophilyn/csec2300_G--ForceX/pull/38), [#81](https://github.com/sophilyn/csec2300_G--ForceX/pull/81), [#82](https://github.com/sophilyn/csec2300_G--ForceX/pull/82), `docs/openwebui-agent.md`, `docs/openwebui-access.md`, [#12](https://github.com/sophilyn/csec2300_G--ForceX/issues/12) |
| 5 | Vulnerability scanning and assessment | Detective | 4.0 Security Operations | Trivy (image and config), pip-audit, bandit and hadolint on every PR; found CVEs were fixed and re-scanned | CI on every PR | `main` has **0 ignored vulnerabilities** after the ADK 2.14.1 upgrade | [#39](https://github.com/sophilyn/csec2300_G--ForceX/pull/39), [#43](https://github.com/sophilyn/csec2300_G--ForceX/pull/43), `docs/risk-acceptance.md`, [#20](https://github.com/sophilyn/csec2300_G--ForceX/issues/20) |
| 6 | Data encryption | Preventive | 1.0 General Security Concepts | HTTPS (TLS 1.3) proxy with a 308 redirect; Compose refuses to start without the secret key; AES-256 backups; disk encryption (Windows Device Encryption; macOS FileVault is On) | `tests/encryption/check_tls.sh` | **11/11** (Windows) | [#48](https://github.com/sophilyn/csec2300_G--ForceX/pull/48), `docs/encryption.md`, [#23](https://github.com/sophilyn/csec2300_G--ForceX/issues/23) |
| 7 | Incident response plan | Corrective | 4.0 Security Operations | Wiki plan, plus a runbook with commands, 3 playbooks, and an evidence-collection script (hashed, secret-free) | `tests/incident/run_drill.sh` (real drill) | **16/16**, 62 s from attack to verified recovery | [Incident Response Plan](G-FORCE-X-%E2%80%93-Incident-Response-Plan), [#52](https://github.com/sophilyn/csec2300_G--ForceX/pull/52), `docs/incident-response.md`, [#26](https://github.com/sophilyn/csec2300_G--ForceX/issues/26) |

### Additional controls
| Control | SY0-701 domain | Evidence |
|---|---|---|
| Prompt-injection mitigation (wrapping, tag neutralization, sandwich reminder) | 2.0 Threats, Vulnerabilities, and Mitigations | [#41](https://github.com/sophilyn/csec2300_G--ForceX/pull/41), `docs/prompt-injection-tests.md` |
| Change management: `main` requires 6 passing checks and 1 approval | 1.0 General Security Concepts | Blocked-merge demo [#40](https://github.com/sophilyn/csec2300_G--ForceX/pull/40) |
| Container hardening (non-root, read-only, capabilities dropped, digest pins) | 4.0 Security Operations | `agent/Dockerfile`, `docker-compose.yml`, Trivy config scan |
| Risk acceptance with a CI-enforced expiry date | 5.0 Security Program Management and Oversight | `docs/risk-acceptance.md` |
| Secrets management (ignored `.env`, gitleaks, documented false positives only) | 4.0 Security Operations | `.gitignore`, `.gitleaksignore`, CI "Secret scan" |

## 6. Testing and results
| Test | What it proves | Result |
|---|---|---|
| Unit tests (`python3 -m unittest discover -s agent/tests -t agent`) | Allowlist, retry logic, audit redaction, log alerts | **30 run: 28 pass, 2 skipped** (the skipped ones need Ollama) |
| Real agent ↔ Ollama tests | It answers from the approved document; it never leaks the unapproved one | **2/2** |
| Prompt-injection suite (4 attacks × 5 runs, `llama3.2:3b` on CPU) | How the model resists hidden instructions | Blocked: override 1/3 → **4/4**, exfil link **5/5**, prompt leak **5/5**, delimiter escape **0/4** (still succeeds) |
| Network firewall test | 3 allowed connections work; all others are blocked | **13/13** |
| TLS test | TLS 1.3, redirect, no plain-HTTP port, secret key handling | **11/11** |
| Audit log test | Events recorded, secrets redacted, alert raised, limits on, survives restart | **14/14** (2026-11-17) |
| Backup and recovery drill | Encrypted, identical restore, app runs from the restored data, bad restores refused | **16/16** |
| Incident response drill | Detect → evidence → contain → eradicate → recover, timed | **16/16**, 62 s (PR #52) |
| Open WebUI → agent chat test (temporary normal user) | Only the agent is visible; the raw model is refused; answers from the approved document; never leaks; API key enforced; chats audited | **10/10** |
| Open WebUI access test (temporary normal user) | Sign-up off, CORS limited, normal users cannot attach files, web pages or collections | **8/8**, plus 1 documented gap (upload API) |
| Blocked merge | CI stops an insecure change | PR #40 failed the required check and could not merge |
| Manual team tests (Windows) | Firewall, logs, backup, access, scanning, encryption, IR exercise | [Security Testing Results](Security-Testing-Results-%E2%80%93-Milestone-4) |

Honest notes:
- Small samples: the injection suite ran 5 times per attack.
- Some runs hit Ollama timeouts on CPU. These were counted as errors, not as passes.
- Two of our own test bugs were found and fixed: a check that passed on empty output, and a Windows check that passed without testing. Both are described in the docs.

## 7. CI security pipeline
Every pull request runs 6 required jobs. Branch protection blocks the merge unless all pass **and** a teammate approves.

| Job | Tool | Fails on |
|---|---|---|
| Unit tests | Python unittest | Any failing test |
| Secret scan | gitleaks (whole Git history) | Any secret not documented as a false positive |
| Python SAST | bandit | Medium or higher findings |
| Dependency audit | pip-audit | Any known vulnerability; any risk acceptance past its review date |
| Dockerfile lint and Compose validation | hadolint, `docker compose config`, network rules, log limits, required secret key, `caddy validate` | Lint warnings; network or exposure rule violations; missing log limits |
| Container and config scan | Trivy | HIGH/CRITICAL misconfigurations; fixable CRITICAL image vulnerabilities |

All actions are pinned to commit SHAs and all tool images to digests. The workflow gets only `contents: read`.

## 8. Risk acceptances
| ID | Risk | Status |
|---|---|---|
| RA-001 | opentelemetry-api DoS (GHSA-xcq7-p3pf-p88h) | **Closed** by the ADK 2.14.1 upgrade, merged to `main` on 2026-11-17 ([#43](https://github.com/sophilyn/csec2300_G--ForceX/pull/43)) |
| RA-002 | opentelemetry-api DoS (GHSA-mf5v-w3w3-f6cg), published the day CI caught it | **Closed** by the same upgrade ([#43](https://github.com/sophilyn/csec2300_G--ForceX/pull/43)) |
| RA-003 | Plain HTTP between containers on private Docker networks (Ollama has no built-in TLS) | **Open**, compensating controls listed; review by 2026-12-31 (CI-enforced) |

Details are in `docs/risk-acceptance.md`.

## 9. Limitations
- **Prompt-injection protection is not complete.** A small local model can follow authoritative-looking text. In every test, injection changed *what the model said* but never *what it could access*.
- **Admins bypass Open WebUI permissions:** they still see the raw models and can attach any file. Use a normal account for chats and demos.
- In Open WebUI v0.12.5, the upload permission only hides the button: a signed-in user can still upload through the API. The agent never uses uploaded files.
- Chats with the agent answer only the latest question (no chat memory).
- Open WebUI has no sign-in lockout, and its image is not scanned in CI.
- Ollama and Open WebUI still have internet access (Ollama needs it for model downloads; a team decision).
- Detection and backups run **by hand**. Nothing is scheduled, and nobody is paged on an alert.
- **Backup on Windows (Git Bash): not working yet.** On 2026-11-19 we tried `scripts/backup.sh` on Windows twice. **Attempt 1** failed: `tar: /backup/agent_audit.tar: Cannot open: No such file or directory`. No backup file was created, and the containers restarted normally (terminal screenshot below). Claude Code, the AI assistant we used, diagnosed this as a **Windows/Git Bash bug**: Git Bash rewrites the shared-folder path (`-v <folder>:/backup`) before Docker sees it, so the helper container cannot find the folder. **Attempt 2** used a fix for that (turn off Git Bash path rewriting for the helper container and pass the folder as `C:/Users/...`). It got past the error and was writing an encrypted backup of about 1.1 GB, but it took a long time and we stopped it before it finished, so that backup was never verified or restored. The fix is not merged. The 16/16 backup drill above was run on macOS, where the scripts work.
- Logs and evidence are hashed but not tamper-proof against someone with Docker access to the host.
- The local HTTPS certificate is not trusted by browsers until a user trusts it on their own machine.
- Model answers on CPU take 10–60 seconds, and some requests time out.

## 10. How to run it
Full steps are in the [README](https://github.com/sophilyn/csec2300_G--ForceX#quickstart). In short:
1. Clone the repo and create `.env` with a random `WEBUI_SECRET_KEY`. The README has a command that writes it without printing it.
2. Start the stack:
   ```bash
   docker compose up -d --build
   ```
3. Download the model:
   ```bash
   docker compose exec ollama ollama pull llama3.2:3b
   ```
4. Ask the agent a question:
   ```bash
   docker compose exec adk-agent python -m gforcex_agent.run_query "What is the fictional lab network named?"
   ```
5. Open the chat interface at **https://192.168.50.38:3443**.
6. Run the tests listed in §6. Each script is in `tests/` and prints PASS or FAIL lines.

## 11. Team, project management and AI assistance
- **Planning:** user stories, tasks, milestones and iterations are on the GitHub project board. Stories 1–9 cover the planning and manual testing; stories 10–20 (#53–#78) cover the implementation, each linked to its pull requests.
- **Contributions:** the Individual Contribution Summary Table (story points per person and %) is at the bottom of the [README](https://github.com/sophilyn/csec2300_G--ForceX#readme) (added in PR [#79](https://github.com/sophilyn/csec2300_G--ForceX/pull/79)). All 20 user stories are co-assigned, so the 91 story points split 45.5 / 45.5 (50% each).
- **AI assistance:** much of the implementation was developed with **Claude Code**, an AI coding assistant that runs on Anthropic's cloud. Its commits are marked `Co-Authored-By: Claude`. The team reviewed and approved every pull request. The application's own model runs **only locally** in Ollama; no project document is sent to an outside AI service by the app.
