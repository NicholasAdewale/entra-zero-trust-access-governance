# Zero Trust Identity & Access Governance: Contoso Legal

## Executive Summary
This repository documents an end-to-end Zero Trust identity and access governance architecture designed and implemented for **Contoso Legal** (a 50-employee legal practice) using **Microsoft Entra ID**. The architecture operationalizes continuous verification across every access request by answering: *"Who is accessing what, from where, using which authentication method, on what device, under what risk—and what should Entra do?"*

---

## Architecture Overview
![Contoso Legal Zero Trust Architecture](assets/architecture.png)

### Core Architectural Pillars
* **Identity Foundation & Least Privilege:** Attribute-driven Dynamic Groups (`DG-*`), Administrative Units (`AU-*`), delegated scoped administration, and isolated Break-Glass emergency accounts.
* **Modern Authentication & Credential Lifecycle:** Phishing-resistant authentication strength for privileged roles, Microsoft Authenticator with number matching, Combined Registration, and Self-Service Password Reset (SSPR).
* **Adaptive Conditional Access (`CA01`–`CA07`):** Phased rollout using Report-only mode and the What If evaluation tool across baseline MFA, legacy authentication blocking, unmanaged device session controls, named locations, and risk-based remediation.
* **Shared Endpoint Governance:** Architectural evaluation and mitigation controls for shared conference room systems (`ConferenceRoom01` & `ConferenceRoom02`).
* **Telemetry & Detection Engineering:** Sign-in and Audit log analysis integrated with Log Analytics (`LAW-Contoso-Security`) using Kusto Query Language (KQL).

---

## Implementation Walkthrough & Verification Evidence

### Sprint 1: Identity Foundation & Least Privilege (Phases 1–7)

#### Phase 1 — Tenant Baseline & Licensing Validation
Validated **Microsoft Entra ID P2** licensing and disabled legacy Security Defaults to prepare for granular Conditional Access enforcement.
![Tenant Overview and Entra ID P2 License](assets/01-tenant-overview.png)

#### Phases 2–4 — Personas & Attribute-Driven Dynamic Groups
Provisioned Contoso Legal departmental personas (`Amos Admin`, `Sarah Admin`, `Maria Lead`, `John Lawyer`, `David Lawyer`, `Emily Paralegal`, `James Finance`) and automated department membership using Dynamic Security Groups (`DG-Litigation`, `DG-Corporate`, `DG-Finance`, `DG-Lab-Users`).
![Dynamic Group Membership Verification](assets/02-dynamic-groups.png)

#### Phases 5–6 — Administrative Units & Scoped Role Delegation
Segmented departments into Administrative Units (`AU-Litigation`, `AU-Corporate`, `AU-Finance`) and delegated scoped **User Administrator** privileges to `Maria Lead` strictly within `AU-Litigation`.
![Delegated Administrative Unit Role Assignment](assets/03-delegated-au.png)

#### Phase 7 — Emergency Break-Glass Governance
Provisioned isolated cloud-only emergency accounts (`BreakGlass01`, `BreakGlass02`) with permanent **Global Administrator** rights and grouped them inside `GG-BreakGlass-Exclusion` to prevent Conditional Access lockouts.
![BreakGlass01 Role and Exclusion Group](assets/04a-breakglass01-role.png)
![BreakGlass02 Role and Exclusion Group](assets/04b-breakglass02-role.png)

---

### Sprint 2: Modern Authentication & Credential Recovery (Phases 8–10)
Configured **Microsoft Authenticator** with number matching, enabled **Self-Service Password Reset (SSPR)** for `DG-Lab-Users`, and verified the **Combined Registration** experience via `John Lawyer`.
![Combined Registration and Authenticator Verification](assets/05-combined-registration.png)

---

### Sprint 3: Adaptive Conditional Access & Identity Protection (Phases 11–25)

#### Baseline & Complete Policy Matrix (`CA01`–`CA07`)
Deployed seven Zero Trust policies in **Report-only** mode with `GG-BreakGlass-Exclusion` exempted across all rules:
* **`CA01 - Baseline MFA`:** Enforces multifactor authentication for all standard user sign-ins.
* **`CA02 - Admin Phishing-Resistant Authentication`:** Requires phishing-resistant authentication strength (FIDO2 / Windows Hello) for privileged directory roles.
* **`CA03 - Block Legacy Authentication`:** Blocks Exchange ActiveSync and legacy authentication clients.
* **`CA04 - Block Access Outside Approved Countries`:** Blocks sign-ins originating outside the `Approved Countries` (United States) Named Location.
* **`CA05 - Unmanaged Device Session Controls`:** Enforces a 1-hour sign-in frequency on endpoints that are neither Intune-compliant nor Hybrid Entra-joined.
* **`CA06 - High User Risk Remediation`:** Requires MFA and password reset when Identity Protection detects high user risk.
* **`CA07 - Medium/High Sign-In Risk MFA`:** Enforces MFA step-up verification for medium or high sign-in risk events.

![Baseline Conditional Access Policies CA01 to CA03](assets/06-ca-policies-baseline.png)
![Complete Zero Trust Policy Matrix CA01 to CA07](assets/07-ca-policies-complete.png)

#### Policy Simulation & Exclusion Validation (`What If` Tool)
Validated policy logic using the Entra **What If** evaluation engine across two test scenarios:
* **Scenario A (Standard User Outside Approved Location):** Simulated `John Lawyer` signing in from an unapproved UK IP (`81.2.69.142`) on an unmanaged Windows browser—confirming `CA01`, `CA04`, and `CA05` evaluate accurately.
* **Scenario B (Break-Glass Exclusion Check):** Simulated `BreakGlass01` under identical high-risk UK conditions—confirming `0 policies found` under policies that will apply.

![What If Evaluation Standard User](assets/08-what-if-evaluation.png)
![What If Evaluation BreakGlass Exclusion](assets/09-what-if-breakglass.png)

---

### Sprint 4: Telemetry, KQL Threat Hunting & Shared Device Governance (Phases 26–30)
Streamed Entra `SignInLogs`, `AuditLogs`, `NonInteractiveUserSignInLogs`, and `RiskyUsers` into Log Analytics (`LAW-Contoso-Security`) and validated interactive sign-in telemetry using Kusto Query Language (KQL).

#### KQL Hunting Queries
```kusto
// Interactive Sign-In & Conditional Access Telemetry
SigninLogs
| project TimeGenerated, UserPrincipalName, AppDisplayName, IPAddress, Location, ConditionalAccessStatus
| order by TimeGenerated desc

// Emergency Break-Glass Account Sign-In Monitoring
SigninLogs
| where UserPrincipalName startswith "breakglass"
| project TimeGenerated, UserPrincipalName, IPAddress, Location, ResultType, ConditionalAccessStatus
```

![Log Analytics KQL Sign-In Telemetry Verification](assets/10-kql-monitoring.png)

---

## Security Architecture & Control Mapping

| Project Component | IAM & Governance Capability |
| :--- | :--- |
| Tenant & Personas | Enterprise Identity Foundation & Lifecycle |
| Security & Dynamic Groups | Attribute-Based Access Control (ABAC) & Group Automation |
| Administrative Units | Delegated Scoped Administration (Least Privilege) |
| Auth Methods, Strength & SSPR | Phishing-Resistant Authentication & Self-Service Recovery |
| Conditional Access (`CA01`–`CA05`) | Adaptive Access Policy & Session Governance |
| Named Locations & What If Tool | Policy Simulation & Geolocation Risk Mitigation |
| Identity Protection (`CA06`–`CA07`) | Automated User & Sign-In Risk Remediation |
| Sign-In, Audit & Log Analytics | Identity Telemetry, Auditing & KQL Threat Hunting |
