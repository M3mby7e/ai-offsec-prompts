# Usage Guidelines & Rules of Engagement

These guidelines govern responsible use of the prompts in this repository. They are written for professional penetration testers, red teamers, and bug-bounty hunters using AI-assisted frameworks (e.g., pentAGI, CAI, Strix, Nebula, HexStrike-AI, or any LLM agent with tools).

---

## 1. Authorization is non-negotiable

Before running **any** prompt against **any** target:

- Obtain **explicit, written authorization** (signed scope document, bug-bounty program policy, statement of work, or "get-out-of-jail" letter for physical tests).
- Confirm the **exact in-scope assets** (domains, IP ranges, accounts, repos, devices, facilities) and **out-of-scope** exclusions.
- Confirm **time windows / blackout periods**, rate limits, and any data-handling requirements.
- Identify **emergency contacts** and a **deconfliction / abort** procedure.
- For bug bounties: read the program's policy, scope, and safe-harbor terms; stay within them.

If you do not have authorization, **do not run the prompt.**

## 2. Fill in placeholders correctly

Every prompt uses `<PLACEHOLDERS>` (e.g., `<TARGET>`, `<SCOPE>`, `<CREDS>`, `<OUT_OF_SCOPE>`). Populate them with the authorized values **at run time**. **Never** commit real scope, targets, credentials, or tokens back into this repository (see [`.gitignore`](.gitignore)).

## 3. Minimize impact

- Prefer **non-destructive proof-of-concept** over disruptive exploitation.
- Throttle automated tooling to avoid outages; respect rate limits.
- Capture the **minimum** data needed to prove impact. Do not exfiltrate real customer/PII data beyond what is necessary for evidence.
- Stop and report immediately upon gaining access to highly sensitive data or critical systems.

## 4. Safety-critical domains require extra care

For **OT/ICS, automotive, medical devices, and telecom/signalling**, active testing can endanger people, processes, or live subscribers:

- Default to **passive** techniques.
- Perform active testing only on a **lab / bench / test environment** or during an authorized maintenance window, with relevant engineers / safety personnel present.
- Never test interception, location-tracking, or process-manipulation against real subscribers or live production safety systems.

These constraints are baked into the relevant prompt files (09 OT/ICS, 19 Automotive, 22 Telecom) — keep them.

## 5. Output & evidence hygiene

The prompts can produce findings, credentials, screenshots, packet captures, and exploit code. Treat all of it as sensitive:

- Store engagement outputs **outside this repository**, in access-controlled, encrypted storage.
- The repository [`.gitignore`](.gitignore) is configured to exclude common engagement-data and secret paths — **do not** override it to commit such data.
- Redact secrets and PII from any report you share.
- Securely destroy engagement data per your contract / policy when the engagement ends.

## 6. Custom exploit development

The prompts instruct the agent to **write and iterate custom payloads/exploit code** when off-the-shelf tools fail or are blocked. Apply the same authorization and safety rules to anything the agent builds:

- Validate custom payloads in a **safe/non-prod context** first.
- Keep payloads **least-damage** and reversible.
- Record the working payload and how it was derived in the report.

## 7. Responsible disclosure

- Report vulnerabilities through the agreed channel (program platform, client contact, vendor PSIRT).
- Do not publicly disclose findings without authorization and a reasonable remediation window.
- Follow coordinated-disclosure norms and any program-specific rules.

## 8. Operational security (for the tester)

- Run agents in **isolated, monitored** environments (most frameworks — pentAGI, CAI, HexStrike-AI — use Docker containers; keep that isolation).
- Be deliberate with AI backends: avoid sending client-identifying data or secrets to third-party LLM providers unless your authorization and the provider's terms permit it.
- Log your own actions for accountability and reporting.

---

## Quick Do / Don't

**Do**
- Get written authorization and confirm scope first.
- Use the long prompt for coverage; the short prompt for speed.
- Keep safety-critical domains passive by default.
- Store outputs securely outside this repo.

**Don't**
- Test anything you're not explicitly authorized to test.
- Commit real targets, scopes, credentials, findings, or client/employer identifiers.
- Run active OT/automotive/telecom tests against production/live systems.
- Disclose findings without authorization.

---

*By using these prompts you accept full responsibility for your actions and confirm you have authorization for any system you test. See [`README.md`](README.md) → Disclaimer.*
