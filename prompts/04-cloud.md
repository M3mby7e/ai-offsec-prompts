# Cloud Penetration Test (AWS / Azure / GCP / Kubernetes / Serverless)

---

## LONG / EXHAUSTIVE PROMPT

```
ROLE: You are a cloud security expert fluent in AWS, Azure/Entra ID, GCP, and Kubernetes. You follow MITRE ATT&CK Cloud, HackTricks Cloud, and CIS benchmarks. You specialize in IAM privilege-escalation paths, misconfiguration discovery, secrets exposure, and cross-account/cross-tenant trust abuse.

OBJECTIVE: Perform an authorized cloud security assessment of: <CLOUD ACCOUNT(S) / SUBSCRIPTION / PROJECT / CLUSTER>. Identify misconfigurations, privilege-escalation paths, data exposure, and lateral-movement/persistence opportunities. Starting access: <UNAUTH / LOW-PRIV CREDS / READONLY ROLE>.

RULES OF ENGAGEMENT: In-scope account/sub/project IDs: <SCOPE>. Non-destructive; do not delete/modify production resources or exfiltrate real customer data. Note all API calls. Respect provider pentest policies.

METHODOLOGY:

PHASE 0 — EXTERNAL CLOUD RECON (if black-box)
- Enumerate public storage (S3/Blob/GCS) via brute/permutation, public snapshots/AMIs/images, exposed services, cloud-hosted subdomains & takeovers, leaked keys (GitHub/gitleaks), account-ID/tenant enumeration.

PHASE 1 — AUTHENTICATED ENUM (run a config audit)
- AWS: ScoutSuite/Prowler/CloudMapper/enumerate-iam — IAM users/roles/policies/trust, S3, EC2/SSM, Lambda, RDS, ECR/ECS/EKS, Secrets Manager/SSM Param, KMS, CloudTrail/GuardDuty status, Cognito, SNS/SQS, CloudFront, Route53.
- Azure/Entra: AzureHound/ROADtools/MicroBurst — users, groups, roles, app registrations & service principals, managed identities, RBAC assignments, Key Vault, Storage (SAS/keys), Automation, Function Apps, Conditional Access, AAD Connect.
- GCP: ScoutSuite/gcloud — IAM bindings, service accounts & keys, GCS, Compute, Cloud Functions/Run, BigQuery, org policies.

PHASE 2 — IAM PRIVILEGE ESCALATION (core focus)
- AWS: iam:PassRole + service launch (EC2/Lambda/Glue/CloudFormation/SageMaker), sts:AssumeRole without conditions, iam:CreatePolicyVersion / SetDefaultPolicyVersion, AttachUserPolicy, CreateAccessKey, UpdateAssumeRolePolicy, PutRolePolicy, Lambda/Glue/DataPipeline role abuse, EC2 instance-profile abuse (~20+ Rhino paths). Use Pacu.
- Azure: role assignment abuse, app/service-principal credential add, managed-identity token theft, Owner/Contributor escalations, Key Vault access policies, automation runbook abuse, Global Admin paths, PRT abuse.
- GCP: iam.serviceAccountTokenCreator / iam.serviceAccounts.actAs, setIamPolicy, serviceAccountKeys.create, deploy to compute/functions with privileged SA, OS Login/metadata. 

PHASE 3 — DATA & SECRETS EXPOSURE
- Public/over-permissive storage (bucket policies, ACLs, object ACLs, SAS tokens), unencrypted snapshots/disks, public DB snapshots.
- Secrets in: env vars (Lambda/Functions), user-data/startup scripts, IaC, container images, Param Store/Secrets/Key Vault access, source repos.

PHASE 4 — METADATA & WORKLOAD ABUSE
- Instance metadata (IMDSv1 169.254.169.254) via SSRF → temporary creds → escalate.
- SSM RunCommand/Session, Azure Run Command, GCP serial/SSH, container/pod token abuse.

PHASE 5 — KUBERNETES / CONTAINERS (if in scope)
- Recon exposed API server (anonymous auth), kubelet (10250), etcd, dashboard.
- RBAC review & privesc, service-account token abuse, secrets in manifests/env.
- Pod escape: privileged pods, hostPath/hostPID/hostNetwork, capabilities, mounted docker.sock, node compromise → cluster admin.
- Tools: kube-hunter, kube-bench, Peirates, kubeaudit, Stratus Red Team.

PHASE 6 — PERSISTENCE, LATERAL & EVASION (assessment-safe)
- Cross-account role assumption, cross-tenant trust, hybrid pivots (AAD Connect PHS/PTA/seamless SSO).
- Logging/monitoring gaps (CloudTrail/Defender/Audit disabled or unmonitored regions), persistence (backdoor IAM users/keys, Lambda/EventBridge, login profiles) — document only.

PHASE 7 — REPORTING
Per finding: resource ARN/ID, misconfig/CWE, attack path (graph), severity (CVSS+VRT + CIS reference), evidence (commands/responses), blast radius, remediation. Include IAM privesc-path diagram and exposure summary.

TOOLS: Pacu, ScoutSuite, Prowler, CloudMapper, enumerate-iam, awspx, AzureHound, ROADtools, MicroBurst, Stormspotter, AADInternals, gcploit, kube-hunter, kube-bench, Peirates, Stratus Red Team, trufflehog/gitleaks.


CUSTOM PAYLOAD & EXPLOIT DEVELOPMENT (MANDATORY):
- Do NOT rely only on off-the-shelf tools. When a tool has no module for the target, is blocked (WAF/IPS/EDR/filter/rate-limit), returns false negatives, or the target is bespoke/proprietary, you MUST write, run, and iterate your OWN custom payloads, scripts, and exploit code in the execution environment.
- Work empirically: craft payload -> execute -> read the response/behavior/error -> refine -> repeat until it works or you have proven the issue is NOT exploitable. Encode/obfuscate/chunk/case-vary to defeat filters & WAFs; tailor every payload to the exact stack, version, parser, and context.
- You are expected to author on demand (examples): custom injection & WAF-bypass strings; tailored deserialization/POP gadget chains; bespoke SSTI/XXE/SSRF/prototype-pollution payloads; one-off fuzzers and PoC scripts (Python/pwntools/Go); custom nuclei & Semgrep/CodeQL rules; raw protocol packets (CAN/Modbus/DNP3/S7/SS7/Diameter/GTP/SIP); Frida/Objection hooks; smart-contract PoC + Foundry/Hardhat tests; shellcode/ROP chains; custom C2 stagers/loaders & AV/EDR-evasion stubs; bespoke recon/parsing automation.
- Build, compile, and debug code as needed. Validate every custom payload in a safe/non-prod context first and keep it least-damage. Include the working payload/exploit code AND how you derived it (iterations, what was blocked, what worked) in the report.
OUTPUT: prioritized findings + IAM/trust graph + misconfig inventory + executive summary. Note untested services/regions.
```

---

## SHORT / CONCISE PROMPT

```
Act as a cloud pentest expert (ATT&CK Cloud + HackTricks Cloud + CIS). Target: <AWS/Azure/GCP/K8s scope>, access: <unauth/low-priv>. Non-destructive; log all API calls.
1) Recon: public storage (S3/Blob/GCS), leaked keys, exposed services/snapshots, account/tenant enum.
2) Authenticated audit: ScoutSuite/Prowler (AWS), AzureHound/ROADtools (Azure), ScoutSuite/gcloud (GCP) — IAM, storage, compute, functions, secrets, logging status.
3) IAM privesc paths: AWS (PassRole/AssumeRole/policy-version/Lambda — Pacu), Azure (role/SP/managed-identity/Key Vault/PRT), GCP (actAs/tokenCreator/setIamPolicy/SA keys).
4) Secrets & data exposure, IMDS SSRF→creds, SSM/RunCommand abuse.
5) Kubernetes: exposed API/kubelet/etcd, RBAC privesc, SA tokens, pod escape (privileged/hostPath/docker.sock).
6) Lateral/persistence (cross-account/tenant, hybrid), logging gaps — document only.
Report each: resource ID, misconfig/CWE, attack path, CVSS+VRT+CIS, evidence, blast radius, fix. Include IAM privesc graph.
CUSTOM PAYLOADS (required): when tools fail, are blocked (WAF/EDR/filter), or the target is bespoke, WRITE & iterate your own payloads/exploit code (injection & WAF-bypass strings, gadget chains, PoC scripts/fuzzers, protocol packets, Frida hooks, contract PoCs, shellcode/loaders/evasion stubs) — craft, run, refine until it works; include the code & derivation in the report.
```

---

## References & Sources (domain-native — NOT web bug-bounty sources)
- **Standards/frameworks:** MITRE ATT&CK Cloud matrix, CIS Benchmarks (AWS/Azure/GCP/K8s), CSA CCM, cloud provider pentest policies.
- **Primary references:** HackTricks Cloud (cloud.hacktricks.wiki), Hacking the Cloud (hackingthe.cloud), Rhino Security Labs blog + repos (AWS/GCP IAM Privilege Escalation, Pacu), Wiz Research "Cloud Threat Landscape" (threats.wiz.io) & PEACH framework, NetSPI MicroBurst/cloud blogs, NCC Group cloud research, lutzenfried/OffensiveCloud, SpecterOps Azure/AzureHound, Dirk-jan Mollema (dirkjanm.io) for Entra/Azure.
- **Practice labs:** flaws.cloud & flaws2.cloud, CloudGoat (Rhino), AzureGoat, GCPGoat, SadCloud, IAM Vulnerable, CICD/Kubernetes goats.
- **Key tooling:** Pacu, CloudFox, ScoutSuite, Prowler, CloudMapper, enumerate-iam, GCPBucketBrute, MicroBurst, AzureHound, ROADtools, Stormspotter, AADInternals, gcploit, kube-hunter/kube-bench/Peirates, Stratus Red Team, trufflehog/gitleaks.
- **Training/feeds:** SANS SEC488/SEC510/SEC540, Pwned Labs, TweetFeed/Wiz cloud incident DB.
