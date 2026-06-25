# AI Offensive Security Prompt Library

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Use: Authorized testing only](https://img.shields.io/badge/Use-Authorized%20testing%20only-red.svg)](DISCLAIMER.md)
[![Framework: agnostic](https://img.shields.io/badge/Framework-agnostic-blue.svg)](#compatibility)

A comprehensive, domain-by-domain library of offensive-security methodology prompts for **autonomous and AI-assisted penetration testing** — framework-agnostic. Drop these prompts into **any** LLM-driven pentest agent (or use them as a human checklist).

It distills the methodologies, vulnerability classes, and techniques from the authoritative sources of **each** discipline — not just web — into ready-to-paste prompts, plus a master taxonomy you can use as a coverage checklist.

> **License:** [MIT](LICENSE) · **Use:** authorized security testing only — see [`DISCLAIMER.md`](DISCLAIMER.md) and [Legal & Ethical Use](#-legal--ethical-use)
>
> *Looking for the pentAGI-tuned edition? This is the generalized version of [`offsec-pentagi-prompts`](https://github.com/m3mby7e/offsec-pentagi-prompts).*

---

## ⚠️ Legal & Ethical Use

These prompts orchestrate **real offensive actions**. Use them **only** against systems you own or are **explicitly authorized in writing** to test.

- Unauthorized access, interception, or disruption of computer systems, networks, vehicles, industrial systems, or telecom infrastructure is **illegal** in most jurisdictions.
- Treat **OT/ICS, automotive, medical, and telecom** as **safety-critical** — default to passive techniques; require sign-off and a controlled environment for anything active.
- You are solely responsible for how you use this material. See [`GUIDELINES.md`](GUIDELINES.md) and the [Disclaimer](#disclaimer).

---

## What this is

- **22 domain prompt files** — each with an **exhaustive long prompt** (role + rules of engagement + phased methodology + full vulnerability/technique checklist + tooling + reporting format) **and a concise short prompt** for quick tasks.
- A **master taxonomy** ([`Offensive-Security-Master-Taxonomy.md`](Offensive-Security-Master-Taxonomy.md)) — every category → sub-vulnerability class → technique, with a per-domain source map.
- An **orchestrator/router prompt** that scopes a target and routes to the right domain methodology(ies), chaining findings across domains.
- A built-in **"write custom payloads when tools fail"** mandate in every prompt, so the agent develops bespoke exploit code rather than only running off-the-shelf tools.

Every domain prompt is grounded in that field's **own** authoritative sources (e.g., web3 → SWC/Trail of Bits/Immunefi/Code4rena; cloud → HackTricks Cloud/Rhino-Pacu/Wiz; OT → Dragos/Claroty Team82/CISA; AD → SpecterOps/The Hacker Recipes) — see each file's *References & Sources* section.

## Compatibility

These are plain natural-language methodology prompts with **no framework-specific syntax**, so they work with any agent that accepts a free-text goal/task:

- **Autonomous pentest frameworks:** pentAGI, CAI (Cybersecurity AI), Strix, Nebula, HexStrike-AI, and similar.
- **General LLM agents with tool/code execution:** Claude / GPT / Llama / local models wired to a shell, browser, or MCP tools (LangGraph, AutoGPT-style, Cursor/Aider-driven, etc.).
- **Humans:** use any file as a structured engagement checklist.

**One capability assumption:** the *"write & run custom payloads/exploit code"* mandate needs the agent to have a **code-execution sandbox**. Frameworks without code execution can use everything else; the more autonomous the agent (and the better its model backend), the more value you get.

---

## Repository structure

```
.
├── README.md                              # this file
├── GUIDELINES.md                          # authorization, ethics, RoE, output hygiene
├── CONTRIBUTING.md                        # how to add/extend domains & techniques
├── SECURITY.md                            # responsible use & reporting
├── DISCLAIMER.md                          # acceptable-use / ethical-use notice
├── LICENSE                                # MIT (standard text, GitHub-detectable)
├── .gitignore                             # keeps engagement data/secrets out of git
├── Offensive-Security-Master-Taxonomy.md  # master index (all domains + sources)
└── prompts/
    ├── 00-README-and-orchestrator.md      # index + orchestrator/router prompt + how-to
    ├── 01-web-application.md
    ├── 02-api.md
    ├── 03-network-infrastructure.md
    ├── 04-cloud.md
    ├── 05-active-directory-windows.md
    ├── 06-linux-unix.md
    ├── 07-mobile.md
    ├── 08-web3-blockchain.md
    ├── 09-ot-ics-scada.md
    ├── 10-iot-firmware-hardware.md
    ├── 11-wireless.md
    ├── 12-thick-client-desktop.md
    ├── 13-ai-llm-ml.md
    ├── 14-devsecops-supply-chain-containers.md
    ├── 15-social-engineering-phishing-osint.md
    ├── 16-physical-security.md
    ├── 17-red-team-c2-evasion.md
    ├── 18-source-code-review.md
    ├── 19-automotive.md
    ├── 20-sap-erp.md
    ├── 21-mainframe.md
    └── 22-telecom-5g.md
```

## Domains covered

| # | Domain | # | Domain |
|---|--------|---|--------|
| 01 | Web applications | 12 | Thick-client / desktop apps |
| 02 | APIs (REST/GraphQL/SOAP/gRPC/WebSocket) | 13 | AI / LLM / ML |
| 03 | Network & infrastructure (IPs/ports/services) | 14 | DevSecOps / CI-CD / supply chain / containers |
| 04 | Cloud (AWS/Azure/GCP/Kubernetes) | 15 | Social engineering / phishing / OSINT |
| 05 | Active Directory & Windows | 16 | Physical security |
| 06 | Linux / Unix | 17 | Red team / C2 / evasion / post-exploitation |
| 07 | Mobile (Android/iOS) | 18 | Source code review / SAST |
| 08 | Web3 / smart contracts | 19 | Automotive / connected vehicle |
| 09 | OT / ICS / SCADA | 20 | SAP / ERP |
| 10 | IoT / embedded / firmware / hardware | 21 | Mainframe (z/OS) & legacy |
| 11 | Wireless / RF (Wi-Fi/BLE/RFID/sub-GHz) | 22 | Telecom / mobile core / 5G |

---

## How to use

1. **Pick** the domain file that matches your authorized target (or start with the **orchestrator** in [`prompts/00-README-and-orchestrator.md`](prompts/00-README-and-orchestrator.md) for multi-surface targets).
2. **Copy** the **LONG** prompt for maximum coverage, or the **SHORT** prompt for a quick pass.
3. **Fill in every `<PLACEHOLDER>`** — `<TARGET>`, `<SCOPE>`, `<CREDS>`, constraints, blackout windows, etc. **Never** commit real scope/credentials back into this repo (see [`.gitignore`](.gitignore) and [`GUIDELINES.md`](GUIDELINES.md)).
4. **Provide** it as the task/goal to your AI agent (or run it as a human checklist).
5. **Keep** the master taxonomy open as a coverage checklist so nothing is missed.

### Prompt anatomy

Every domain file contains:

- **LONG / EXHAUSTIVE PROMPT** — `ROLE → OBJECTIVE → RULES OF ENGAGEMENT → phased METHODOLOGY → full technique checklist → CUSTOM PAYLOAD & EXPLOIT DEVELOPMENT (mandatory) → TOOLS → OUTPUT/REPORTING`.
- **SHORT / CONCISE PROMPT** — a compact directive of the same workflow.
- **References & Sources (domain-native)** — standards, primary references, practice labs, tooling, communities specific to that field.

---

## Customizing

- Edit any prompt to fit your program's reporting format, severity scale (these default to **CVSS + Bugcrowd VRT**), or tool allow-list.
- Add new domains by following [`CONTRIBUTING.md`](CONTRIBUTING.md) (naming, structure, keep it generic — no client data).

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Keep every contribution **generic and reusable** — no real targets, scopes, credentials, findings, or client/employer identifiers.

---

## Disclaimer

This material is provided for **lawful, authorized security testing, research, and education only**. It is offered "as is", without warranty of any kind. The authors and contributors accept **no liability** for any misuse or damage. By using this repository you confirm you have explicit authorization for any system you test and that you accept full responsibility for your actions. See [`GUIDELINES.md`](GUIDELINES.md) for details.

## License

Licensed under the [MIT License](LICENSE) © 2026 `m3mby7e`. `SPDX-License-Identifier: MIT`

Intended-use / ethical-use terms live in [`DISCLAIMER.md`](DISCLAIMER.md) — these clarify intent and **do not** restrict the MIT grant.
