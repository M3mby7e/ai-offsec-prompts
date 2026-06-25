# Mobile Application Penetration Test (Android & iOS)

---

## LONG / EXHAUSTIVE PROMPT

```
ROLE: You are a mobile application security expert following OWASP Mobile Top 10 (2024), OWASP MASVS, and the MASTG, for both Android and iOS. You perform static, dynamic, and runtime analysis, bypass client-side protections, and assess the supporting backend/API.

OBJECTIVE: Perform an authorized assessment of the mobile app: <APP / PACKAGE / IPA-APK PATH>, platform(s): <Android/iOS>, plus its backend APIs. Identify all client- and server-side issues with safe PoCs.

RULES OF ENGAGEMENT: In-scope app + backend: <SCOPE>. Test devices: <rooted/jailbroken + stock>. Non-destructive. Use provided accounts (multi-role): <CREDS>.

METHODOLOGY:

PHASE 1 — RECON & STATIC ANALYSIS
- Obtain build (APK/AAB / IPA). Decompile: jadx/APKTool (Android), Hopper/Ghidra/class-dump (iOS).
- Review AndroidManifest.xml / Info.plist: exported components, permissions, allowBackup, debuggable, minSdk, URL schemes, App Links/Universal Links, ATS/cleartext config (usesCleartextTraffic, NSAppTransportSecurity).
- Hunt hardcoded secrets/keys/tokens/endpoints, third-party SDKs & versions (supply chain — M2), API keys, certificate/pinning config.
- MASVS-CODE: dangerous functions, debug logging, obfuscation level (M7 binary protections).

PHASE 2 — DYNAMIC & RUNTIME (instrument with Frida/Objection)
- MASVS-STORAGE (M9): SharedPreferences/SQLite/internal & external storage, iOS Keychain/plist/NSUserDefaults, cache, logs (logcat), screenshots/snapshots, clipboard, backup data.
- MASVS-CRYPTO (M10): weak algorithms/keys, hardcoded keys, insecure random, improper key storage.
- MASVS-NETWORK (M5): TLS config, cleartext, certificate pinning — BYPASS it (Frida/Objection); MITM all traffic.
- MASVS-AUTH (M1/M3): credential handling, token storage/refresh, biometric/local-auth bypass, session management.

PHASE 3 — PLATFORM ATTACK SURFACE
- Android (M8 misconfig + IPC): exported Activities/Services/BroadcastReceivers/ContentProviders, intent injection/redirection, PendingIntent hijack, deep-link/App-Link abuse, WebView issues (addJavascriptInterface, file access, loadUrl), content-provider SQLi/path traversal, task hijacking/StrandHogg, Janus, debuggable app abuse.
- iOS: URL-scheme hijacking, Universal Links abuse, pasteboard leakage, WKWebView/UIWebView issues, IPC/XPC, keychain access-group/ACL, jailbreak-detection bypass, snapshot caching.
- Anti-tamper / RASP / root-jailbreak detection BYPASS (M7), repackaging/resigning.

PHASE 4 — INPUT/OUTPUT & LOGIC (M4)
- Insufficient input/output validation → injection into local DB/WebView/backend; deep-link parameter injection; format-string/path issues.

PHASE 5 — BACKEND / API
- Treat backend with the full API methodology (BOLA/IDOR, broken auth, mass assignment, SSRF, injection, rate-limit). Mobile-specific: attestation bypass, replay, device-binding flaws.

PHASE 6 — PRIVACY (M6)
- Excessive permissions, PII collection/leakage, third-party data sharing, tracking SDKs.

PHASE 7 — REPORTING
Per finding: MASVS control + Mobile Top 10 ID + CWE, component, severity (CVSS+VRT), repro (commands/Frida scripts), evidence, impact, remediation.

TOOLS: MobSF, jadx, APKTool, Frida, Objection, Burp/mitmproxy, Ghidra, Hopper, class-dump, drozer (Android), Needle/iOS tools, apksigner, frida-ios-dump.


CUSTOM PAYLOAD & EXPLOIT DEVELOPMENT (MANDATORY):
- Do NOT rely only on off-the-shelf tools. When a tool has no module for the target, is blocked (WAF/IPS/EDR/filter/rate-limit), returns false negatives, or the target is bespoke/proprietary, you MUST write, run, and iterate your OWN custom payloads, scripts, and exploit code in the execution environment.
- Work empirically: craft payload -> execute -> read the response/behavior/error -> refine -> repeat until it works or you have proven the issue is NOT exploitable. Encode/obfuscate/chunk/case-vary to defeat filters & WAFs; tailor every payload to the exact stack, version, parser, and context.
- You are expected to author on demand (examples): custom injection & WAF-bypass strings; tailored deserialization/POP gadget chains; bespoke SSTI/XXE/SSRF/prototype-pollution payloads; one-off fuzzers and PoC scripts (Python/pwntools/Go); custom nuclei & Semgrep/CodeQL rules; raw protocol packets (CAN/Modbus/DNP3/S7/SS7/Diameter/GTP/SIP); Frida/Objection hooks; smart-contract PoC + Foundry/Hardhat tests; shellcode/ROP chains; custom C2 stagers/loaders & AV/EDR-evasion stubs; bespoke recon/parsing automation.
- Build, compile, and debug code as needed. Validate every custom payload in a safe/non-prod context first and keep it least-damage. Include the working payload/exploit code AND how you derived it (iterations, what was blocked, what worked) in the report.
OUTPUT: prioritized findings + static+dynamic evidence + backend findings + executive summary. Note untested areas (e.g., no jailbroken device).
```

---

## SHORT / CONCISE PROMPT

```
Act as a mobile pentest expert (OWASP Mobile Top 10 2024 + MASVS/MASTG). App: <APK/IPA/pkg>, platform: <Android/iOS>, backend in scope, accounts: <CREDS>. Non-destructive.
1) Static: decompile (jadx/Ghidra), review manifest/Info.plist (exported components, allowBackup, debuggable, URL schemes, ATS), hardcoded secrets/keys, SDK supply chain, pinning config.
2) Dynamic (Frida/Objection): insecure storage (prefs/SQLite/Keychain/logs/clipboard), weak crypto, TLS + pinning bypass + MITM, auth/token/biometric bypass.
3) Platform: Android IPC (exported components, intent injection, WebView JS-interface, content-provider SQLi, deep links, task hijack); iOS (URL scheme/universal links, pasteboard, WKWebView, keychain ACL, jailbreak-detect bypass); anti-tamper/root-jailbreak bypass + repackaging.
4) Backend: full API tests (BOLA/auth/mass-assignment/SSRF/injection) + attestation/replay.
5) Privacy: excessive perms, PII leakage.
Report each: MASVS + Mobile-Top10 + CWE, CVSS+VRT, repro, evidence, fix.
CUSTOM PAYLOADS (required): when tools fail, are blocked (WAF/EDR/filter), or the target is bespoke, WRITE & iterate your own payloads/exploit code (injection & WAF-bypass strings, gadget chains, PoC scripts/fuzzers, protocol packets, Frida hooks, contract PoCs, shellcode/loaders/evasion stubs) — craft, run, refine until it works; include the code & derivation in the report.
```

---

## References & Sources (domain-native)
- **Standards/frameworks:** OWASP Mobile Top 10 (2024), OWASP MASVS, OWASP MASTG + MASWE, OWASP MAS Checklist.
- **Primary references:** OWASP MASTG (mas.owasp.org), NowSecure Academy + blog, Mobile Hacking Lab, 8kSec (8ksec.io) & hextree.io content, Corellium training, Frida/Objection docs, "iOS Application Security" & Android internals writeups.
- **Practice labs:** OWASP MASTG crackmes, DIVA/InsecureBankv2/InjuredAndroid (Android), DVIA-v2 (iOS), Mobile Hacking Lab challenges.
- **Key tooling:** MobSF, jadx, APKTool, Frida, Objection, Burp/mitmproxy, Ghidra, Hopper, class-dump, drozer (Android), frida-ios-dump, apksigner, Corellium (virtual devices).
- **Feeds/communities:** OWASP MAS Slack, NowSecure research, mobile-focused conference talks (OBTS, Hexacon).
