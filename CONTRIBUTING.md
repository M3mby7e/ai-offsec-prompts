# Contributing

Contributions that improve coverage, accuracy, or usability of the prompts are welcome. Please keep everything **generic and reusable**.

## Golden rule

**Never commit real engagement data.** No real targets, scopes, IPs, hostnames, credentials, tokens, findings, screenshots, or client/employer identifiers. Use `<PLACEHOLDERS>` only.

## How to add or extend a domain

1. **File naming:** `prompts/NN-domain-name.md` (zero-padded number, lowercase, hyphenated). Use the next free number, or insert and renumber if it belongs in a group.
2. **Required structure** (match the existing files):
   - `# <Domain> Penetration Test` title (plus a `> ⚠️` safety note for safety-critical domains).
   - `## LONG / EXHAUSTIVE PROMPT` in a fenced code block:
     `ROLE → OBJECTIVE → RULES OF ENGAGEMENT → phased METHODOLOGY → full technique checklist → CUSTOM PAYLOAD & EXPLOIT DEVELOPMENT (MANDATORY) → TOOLS → OUTPUT`.
   - `## SHORT / CONCISE PROMPT` in a fenced code block (same workflow, compact) ending with the `CUSTOM PAYLOADS (required)` line.
   - `## References & Sources (domain-native)` — standards/frameworks, primary references, practice labs, key tooling, communities **specific to that field**.
3. **Severity:** default to **CVSS + Bugcrowd VRT** (or the domain's standard, e.g., Immunefi for web3) so reports stay consistent.
4. **Index updates:** add the file to the tables in `README.md`, `prompts/00-README-and-orchestrator.md`, and (if a new domain) `Offensive-Security-Master-Taxonomy.md` Appendix B.

## Quality bar

- Prefer **domain-native** sources over generic ones (e.g., web3 → Trail of Bits/Immunefi/Code4rena, not web bug-bounty blogs).
- Keep technique lists **exhaustive but accurate**; avoid vendor marketing.
- Preserve safety constraints for OT/ICS, automotive, medical, and telecom.

## Style

- Markdown, prompts inside fenced code blocks so they paste cleanly into your AI agent.
- Keep placeholders in `<ANGLE_BRACKETS>`.
- Wrap lines reasonably; one technique group per bullet.

## Pull requests

- Describe what you added/changed and cite the source(s).
- Confirm no real engagement data is included.
- One domain (or one coherent improvement) per PR where practical.
