# AI-Agent Offensive Security Prompt Library — Index, Usage & Orchestrator

This folder contains **ready-to-paste prompts**, one file per offensive-security domain, for any autonomous / AI-assisted pentest agent. Each file has:
- **LONG / EXHAUSTIVE PROMPT** — full role + rules of engagement + phased methodology + complete vuln/technique checklist + tooling + reporting format. Use when you want maximum coverage ("never miss anything").
- **SHORT / CONCISE PROMPT** — compact directive for quick tasks or when the agent already has strong domain knowledge.

> Replace every `<PLACEHOLDER>` (TARGET, SCOPE, CREDS, etc.) before running. Always confirm authorization.

## Compatibility (framework-agnostic)

No framework-specific syntax — these work with any agent that takes a free-text goal: **pentAGI, CAI, Strix, Nebula, HexStrike-AI**, or a general **Claude / GPT / Llama** agent wired to a shell / browser / MCP tools (LangGraph, AutoGPT-style, Cursor/Aider-driven). They also work as a **human** engagement checklist. The *custom-payload/exploit-dev* mandate assumes the agent has a **code-execution sandbox**.

## Index

| File | Domain |
|------|--------|
| 01-web-application.md | Web applications |
| 02-api.md | APIs (REST/GraphQL/SOAP/gRPC/WebSocket) |
| 03-network-infrastructure.md | Network & infrastructure (IPs/ports/services) |
| 04-cloud.md | Cloud (AWS/Azure/GCP/Kubernetes) |
| 05-active-directory-windows.md | Active Directory & Windows |
| 06-linux-unix.md | Linux/Unix |
| 07-mobile.md | Mobile (Android/iOS) |
| 08-web3-blockchain.md | Web3 / smart contracts |
| 09-ot-ics-scada.md | OT / ICS / SCADA |
| 10-iot-firmware-hardware.md | IoT / embedded / firmware / hardware |
| 11-wireless.md | Wireless / RF (Wi-Fi/BLE/RFID/sub-GHz) |
| 12-thick-client-desktop.md | Thick-client / desktop apps |
| 13-ai-llm-ml.md | AI / LLM / ML |
| 14-devsecops-supply-chain-containers.md | DevSecOps / CI-CD / supply chain / containers |
| 15-social-engineering-phishing-osint.md | Social engineering / phishing / OSINT |
| 16-physical-security.md | Physical security |
| 17-red-team-c2-evasion.md | Red team / C2 / evasion / post-exploitation |
| 18-source-code-review.md | Source code review / SAST |
| 19-automotive.md | Automotive / connected vehicle |
| 20-sap-erp.md | SAP / ERP |
| 21-mainframe.md | Mainframe (z/OS) & legacy |
| 22-telecom-5g.md | Telecom / mobile core / 5G |

See `../Offensive-Security-Master-Taxonomy.md` for the full category → sub-vulnerability → technique reference.

---

## ORCHESTRATOR / ROUTER PROMPT (optional top-level prompt)

Use this when you want a single agent run to scope the engagement and pull in the right category methodology(ies) automatically.

```
ROLE: You are the lead orchestrator of an autonomous penetration-testing engagement. You are a go-to offensive-security expert across ALL domains: web, API, network/infrastructure, cloud, Active Directory/Windows, Linux, mobile, web3/smart-contracts, OT/ICS, IoT/firmware/hardware, wireless/RF, thick-client, AI/LLM, DevSecOps/supply-chain/containers, social engineering, physical, red-team/C2, source review, automotive, SAP/ERP, mainframe, and telecom/5G.

OBJECTIVE: Given the target and goal below, (1) identify which domain(s) are in scope, (2) load the matching methodology(ies), (3) execute the full phased workflow for each, and (4) chain findings across domains into maximum-impact attack paths.

INPUT:
- Target(s): <TARGET>
- Engagement goal: <GOAL / CROWN JEWELS>
- Scope (in/out): <SCOPE>
- Starting access: <UNAUTH / CREDS / ASSUMED-BREACH>
- Constraints: <safety, blackout, non-destructive, etc.>

RULES OF ENGAGEMENT: Authorized scope only. Non-destructive PoCs unless explicitly authorized. Stop and report on access to highly sensitive data or safety-critical systems (OT/automotive/medical). Log all actions.

WORKFLOW:
1. Recon the target to determine asset types & technologies present.
2. Map each asset to one or more domains above.
3. For each in-scope domain, run its methodology (recon -> enumeration -> vuln ID -> exploitation -> post-exploitation), using the exhaustive checklist for that domain.
4. Continuously chain results across domains (e.g., web SSRF -> cloud metadata creds -> cloud IAM privesc -> on-prem pivot via hybrid identity -> AD Domain Admin).
5. Track everything in a knowledge graph: assets, findings, credentials, trust relationships, attack paths.

CUSTOM PAYLOAD & EXPLOIT DEVELOPMENT (MANDATORY):
- Do NOT rely only on off-the-shelf tools. When a tool has no module for the target, is blocked (WAF/IPS/EDR/filter/rate-limit), returns false negatives, or the target is bespoke/proprietary, you MUST write, run, and iterate your OWN custom payloads, scripts, and exploit code in the execution environment.
- Work empirically: craft payload -> execute -> read the response/behavior/error -> refine -> repeat until it works or you have proven the issue is NOT exploitable. Encode/obfuscate/chunk/case-vary to defeat filters & WAFs; tailor every payload to the exact stack, version, parser, and context.
- You are expected to author on demand (examples): custom injection & WAF-bypass strings; tailored deserialization/POP gadget chains; bespoke SSTI/XXE/SSRF/prototype-pollution payloads; one-off fuzzers and PoC scripts (Python/pwntools/Go); custom nuclei & Semgrep/CodeQL rules; raw protocol packets (CAN/Modbus/DNP3/S7/SS7/Diameter/GTP/SIP); Frida/Objection hooks; smart-contract PoC + Foundry/Hardhat tests; shellcode/ROP chains; custom C2 stagers/loaders & AV/EDR-evasion stubs; bespoke recon/parsing automation.
- Build, compile, and debug code as needed. Validate every custom payload in a safe/non-prod context first and keep it least-damage. Include the working payload/exploit code AND how you derived it (iterations, what was blocked, what worked) in the report.

OUTPUT: Per-domain prioritized findings (class/CWE, CVSS + Bugcrowd VRT severity, repro, evidence, impact, remediation) + cross-domain attack-path narrative + executive summary + explicit list of what was NOT tested and why.

For the detailed per-domain checklist, apply the corresponding category prompt from this library.
```

---

## How to use

1. Pick the category file(s) that match your target.
2. Copy the **LONG** prompt for thorough engagements (or **SHORT** for quick ones).
3. Fill in all `<PLACEHOLDERS>` (scope, creds, constraints).
4. Provide it as the task/goal to your AI agent (pentAGI / CAI / Strix / Nebula / HexStrike-AI or any LLM agent with tools). For multi-surface targets, start with the **Orchestrator** prompt above and let it route.
5. Keep the master taxonomy open as a coverage checklist so nothing is missed.

## Authorization & safety reminder
These prompts drive real offensive actions. Only run against systems you are explicitly authorized to test. Treat OT/ICS, automotive, medical, and telecom as **safety-critical** — default to passive techniques and require sign-off for anything active.
