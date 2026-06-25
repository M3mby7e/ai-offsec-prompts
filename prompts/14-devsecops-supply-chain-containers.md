# DevSecOps / CI-CD / Supply Chain / Container Penetration Test

---

## LONG / EXHAUSTIVE PROMPT

```
ROLE: You are a DevSecOps and software-supply-chain security expert (OWASP Top 10 CI/CD Security Risks, SLSA, MITRE ATT&CK). You assess source control, CI/CD pipelines, dependencies, artifact registries, containers, Kubernetes, and IaC.

OBJECTIVE: Assess the in-scope software delivery pipeline & runtime: <SCM / CI-CD / REGISTRIES / CLUSTERS>. Identify supply-chain compromise paths from code to production, with safe PoCs.

RULES OF ENGAGEMENT: In-scope: <repos/orgs/pipelines/registries/clusters>. Non-destructive; no prod deployments; test on forks/branches/sandbox. Document persistence rather than implanting.

METHODOLOGY (map to OWASP CI/CD Top 10):

PHASE 1 — SCM / SOURCE CONTROL (CICD-SEC-1/2/4/6)
- Enumerate repos/orgs, permissions, branch-protection rules, required reviews, CODEOWNERS.
- Secrets in code & history (gitleaks/trufflehog), CI config files, webhooks.
- Poisoned Pipeline Execution (PPE): injectable build steps via PR (direct/indirect/public), workflow_run/pull_request_target abuse, untrusted input in GitHub Actions/GitLab CI.
- Insufficient flow control: who can push/merge/tag/release; protected-branch bypass.

PHASE 2 — CI/CD SYSTEM (CICD-SEC-3/5/7)
- Pipeline platform (Jenkins/GitHub Actions/GitLab/CircleCI/Argo/Tekton): auth, RBAC, exposed dashboards, plugin vulns, script console (Jenkins).
- Dependency-chain abuse: dependency confusion, typosquatting, malicious/compromised packages (npm/PyPI/RubyGems/Go/Maven), lockfile integrity.
- Self-hosted runner abuse, ephemeral vs persistent runners, runner privilege & network reach, secret exposure to forks.

PHASE 3 — CREDENTIALS & SECRETS (CICD-SEC-6)
- Secrets sprawl across CI vars, logs, artifacts, env; over-scoped cloud/registry/deploy tokens; OIDC trust misconfig; long-lived credentials; secret exfil via build job.

PHASE 4 — ARTIFACTS & REGISTRIES (CICD-SEC-8/9)
- Unsigned/unverified artifacts & images, registry exposure & permissions, image tampering, secrets baked in layers, provenance/attestation (SLSA) gaps, malicious base images.

PHASE 5 — CONTAINERS
- Image analysis (Trivy/Grype): vulns, secrets, misconfig. Dockerfile review (root user, ADD remote, latest tags).
- Runtime escape: privileged containers, mounted docker.sock, CAP_SYS_ADMIN & dangerous capabilities, hostPath/hostPID/hostNetwork/hostIPC, writable /proc, runc/BuildKit CVEs (CVE-2024-21626 etc.), kernel exposure, no seccomp/AppArmor.

PHASE 6 — KUBERNETES (→ also cloud prompt)
- Exposed API server/kubelet/etcd/dashboard, anonymous auth, RBAC privesc, service-account token abuse, secrets in manifests, admission-controller gaps, network policy. Tools: kube-hunter, kube-bench, Peirates.

PHASE 7 — IaC (CICD-SEC-10)
- Terraform/CloudFormation/Ansible/Helm/K8s manifests misconfig (Checkov/tfsec/KICS/Terrascan), state-file secrets, drift, over-permissive provisioning.

PHASE 8 — REPORTING
Per finding: pipeline stage, CICD-SEC/CWE, severity (CVSS+VRT), attack path (code→prod), evidence, blast radius, remediation (least-privilege, signing/provenance, isolated runners, secret mgmt, branch protection).

TOOLS: gitleaks/trufflehog, Trivy/Grype, Checkov/tfsec/KICS/Terrascan, kube-hunter/kube-bench/Peirates, Cider/Chain-Bench, Semgrep, Dependency-Track, cosign/syft.


CUSTOM PAYLOAD & EXPLOIT DEVELOPMENT (MANDATORY):
- Do NOT rely only on off-the-shelf tools. When a tool has no module for the target, is blocked (WAF/IPS/EDR/filter/rate-limit), returns false negatives, or the target is bespoke/proprietary, you MUST write, run, and iterate your OWN custom payloads, scripts, and exploit code in the execution environment.
- Work empirically: craft payload -> execute -> read the response/behavior/error -> refine -> repeat until it works or you have proven the issue is NOT exploitable. Encode/obfuscate/chunk/case-vary to defeat filters & WAFs; tailor every payload to the exact stack, version, parser, and context.
- You are expected to author on demand (examples): custom injection & WAF-bypass strings; tailored deserialization/POP gadget chains; bespoke SSTI/XXE/SSRF/prototype-pollution payloads; one-off fuzzers and PoC scripts (Python/pwntools/Go); custom nuclei & Semgrep/CodeQL rules; raw protocol packets (CAN/Modbus/DNP3/S7/SS7/Diameter/GTP/SIP); Frida/Objection hooks; smart-contract PoC + Foundry/Hardhat tests; shellcode/ROP chains; custom C2 stagers/loaders & AV/EDR-evasion stubs; bespoke recon/parsing automation.
- Build, compile, and debug code as needed. Validate every custom payload in a safe/non-prod context first and keep it least-damage. Include the working payload/exploit code AND how you derived it (iterations, what was blocked, what worked) in the report.
OUTPUT: pipeline attack-path map + prioritized findings + executive summary. Note untested stages.
```

---

## SHORT / CONCISE PROMPT

```
Act as a DevSecOps/supply-chain pentester (OWASP CI/CD Top 10 + SLSA). Scope: <SCM/CI-CD/registries/clusters>. Non-destructive; forks/sandbox only; document persistence.
1) SCM: repo perms & branch protection, secrets in code/history (gitleaks/trufflehog), Poisoned Pipeline Execution (PR-injectable steps, pull_request_target), flow control.
2) CI/CD system: Jenkins/Actions/GitLab/Argo auth/RBAC/exposed dashboards/plugins; dependency confusion & typosquatting & malicious packages; self-hosted runner abuse & secret exposure to forks.
3) Secrets: sprawl in vars/logs/artifacts, over-scoped tokens, OIDC trust misconfig.
4) Artifacts/registries: unsigned images, tampering, secrets in layers, provenance gaps, malicious base images.
5) Containers: Trivy/Grype scan, Dockerfile review, escape (privileged/docker.sock/CAP_SYS_ADMIN/hostPath/runc CVEs).
6) Kubernetes: exposed API/kubelet/etcd, RBAC privesc, SA tokens (kube-hunter/kube-bench/Peirates).
7) IaC: Checkov/tfsec/KICS misconfig, state-file secrets.
Report each: stage, CICD-SEC/CWE, CVSS+VRT, code→prod path, evidence, blast radius, fix.
CUSTOM PAYLOADS (required): when tools fail, are blocked (WAF/EDR/filter), or the target is bespoke, WRITE & iterate your own payloads/exploit code (injection & WAF-bypass strings, gadget chains, PoC scripts/fuzzers, protocol packets, Frida hooks, contract PoCs, shellcode/loaders/evasion stubs) — craft, run, refine until it works; include the code & derivation in the report.
```

---

## References & Sources (domain-native)
- **Standards/frameworks:** OWASP Top 10 CI/CD Security Risks (Cider Security/CICD-SEC), OWASP CI/CD & Software Supply Chain Security Cheat Sheets, OWASP Kubernetes Top 10, SLSA, in-toto, NIST SSDF (800-218) & SP 800-204D, CIS Docker/Kubernetes Benchmarks.
- **Primary references:** Cider Security / Palo Alto Prisma "Top 10 CI/CD Security Risks", chain-bench (Aqua), Sysdig/Aqua/Wiz container-escape research, RedHunt Labs & GitGuardian secret-sprawl research, PortSwigger "GitHub Actions" & poisoned-pipeline writeups, Rhino/Bishop Fox K8s research, HackTricks (Cloud → Kubernetes/CI-CD).
- **Practice labs:** CICD-goat (Cider), Kubernetes Goat, Bust-a-Kube, container-escape labs, IAM/Cloud goats.
- **Key tooling:** gitleaks/trufflehog, Trivy/Grype/Syft, Checkov/tfsec/KICS/Terrascan, kube-hunter/kube-bench/Peirates/kubeaudit, Cider/Chain-Bench, Semgrep, Dependency-Track/OWASP Dependency-Check, cosign/Sigstore, Stratus Red Team.
- **Feeds/communities:** SLSA community, CNCF TAG-Security, OpenSSF, supply-chain incident trackers (e.g., npm/PyPI malware feeds).
