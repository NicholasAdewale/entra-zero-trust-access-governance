# Zero Trust Identity & Access Governance: Contoso Legal

## Executive Summary
This repository showcases a Zero Trust identity and access governance solution for **Contoso Legal**, a 50-person law firm built on **Microsoft Entra ID**. Every access attempt is verified continuously across identity, device posture, location, authentication strength, and real-time risk.

---

## Architecture Overview

![Contoso Legal Zero Trust Architecture](assets/architecture.png)

### Core Architectural Pillars
* **Identity Foundation & Least Privilege:** Attribute-driven Dynamic Groups (`DG-*`), Administrative Units (`AU-*`), delegated administration, and emergency Break-Glass accounts.
* **Modern Authentication & Recovery:** Phishing-resistant MFA for privileged roles, Microsoft Authenticator number matching, Combined Registration, and Self-Service Password Reset (SSPR).
* **Adaptive Conditional Access (`CA01`–`CA07`):** Phased rollout via Report-only mode and the What If engine covering baseline MFA, legacy protocol blocking, unmanaged device controls, named locations, and risk remediation.
* **Shared Endpoint Governance:** Risk evaluation and compensating controls for shared conference room endpoints (`ConferenceRoom01` & `ConferenceRoom02`).
* **Telemetry & Detection Engineering:** Entra log ingestion into Log Analytics (`LAW-Contoso-Security`) paired with Kusto Query Language (KQL) threat hunting.

---

## Implementation Walkthrough & Verification Evidence

### Sprint 1: Identity Foundation & Least Privilege (Phases 1–7)

#### Phase 1 — Tenant Baseline & Licensing Validation
Confirmed **Microsoft Entra ID P2** licensing and disabled Security Defaults to enable custom Conditional Access enforcement.

![Tenant Overview and Entra ID P2 License](assets/01-tenant-overview.png)

#### Phases 2–4 — Personas & Attribute-Driven Dynamic Groups
Created departmental personas (`Amos Admin`, `Sarah Admin`, `Maria Lead`, `John Lawyer`, `David Lawyer`, `Emily Paralegal`, `James Finance`) and automated membership with Dynamic Security Groups (`DG-Litigation`, `DG-Corporate`, `DG-Finance`, `DG-Lab-Users`).

![Dynamic Group Membership Verification](assets/02-dynamic-groups.png)

#### Phases 5–6 — Administrative Units & Scoped Role Delegation
Organized departments into Administrative Units (`AU-Litigation`, `AU-Corporate`, `AU-Finance`) and assigned scoped **User Administrator** permissions to `Maria Lead` exclusively inside `AU-Litigation`.

![Delegated Administrative Unit Role Assignment](assets/03-delegated-au.png)

#### Phase 7 — Emergency Break-Glass Governance
Deployed cloud-only emergency accounts (`BreakGlass01`, `BreakGlass02`) with permanent **Global Administrator** roles inside `GG-BreakGlass-Exclusion` to prevent policy lockouts.

![BreakGlass01 Role and Exclusion Group](assets/04a-breakglass01-role.png)

![BreakGlass02 Role and Exclusion Group](assets/04b-breakglass02-role.png)

---

### Sprint 2: Modern Authentication & Credential Recovery (Phases 8–10)
Enabled **Microsoft Authenticator** number matching and **SSPR** for `DG-Lab-Users`, validating Combined Registration with `John Lawyer`.

![Combined Registration and Authenticator Verification](assets/05-combined-registration.png)

---

### Sprint 3: Adaptive Conditional Access & Identity Protection (Phases 11–25)

#### Baseline & Complete Policy Matrix (`CA01`–`CA07`)
Configured seven Zero Trust policies in **Report-only** mode with `GG-BreakGlass-Exclusion` exempted across all rules:
* **`CA01 - Baseline MFA`:** Enforces multifactor authentication for standard user access.
* **`CA02 - Admin Phishing-Resistant Authentication`:** Mandates FIDO2 or Windows Hello authentication strength for privileged roles.
* **`CA03 - Block Legacy Authentication`:** Blocks Exchange ActiveSync and older authentication clients.
* **`CA04 - Block Access Outside Approved Countries`:** Denies sign-ins outside the `Approved Countries` (United States) Named Location.
* **`CA05 - Unmanaged Device Session Controls`:** Applies a 1-hour sign-in frequency to non-compliant, non-Hybrid joined endpoints.
* **`CA06 - High User Risk Remediation`:** Enforces MFA and password reset for high-risk user accounts.
* **`CA07 - Medium/High Sign-In Risk MFA`:** Triggers MFA step-up challenges for medium or high sign-in risk events.

![Baseline Conditional Access Policies CA01 to CA03](assets/06-ca-policies-baseline.png)

![Complete Zero Trust Policy Matrix CA01 to CA07](assets/07-ca-policies-complete.png)

#### Policy Simulation & Exclusion Validation (`What If` Tool)
Tested policy behavior with the Entra **What If** simulation tool across two scenarios:
* **Scenario A (Standard User Outside Approved Location):** Simulated `John Lawyer` authenticating from a UK IP (`81.2.69.142`) on an unmanaged Windows browser—confirming `CA01`, `CA04`, and `CA05` evaluate accurately.
* **Scenario B (Break-Glass Exclusion Check):** Simulated `BreakGlass01` under identical UK conditions—confirming `0 policies found` under applied policies.

![What If Evaluation Standard User](assets/08-what-if-evaluation.png)

![What If Evaluation BreakGlass Exclusion](assets/09-what-if-breakglass.png)

---

### Sprint 4: Telemetry, KQL Threat Hunting & Shared Device Governance (Phases 26–30)
Routed Entra `SignInLogs`, `AuditLogs`, `NonInteractiveUserSignInLogs`, and `RiskyUsers` into Log Analytics (`LAW-Contoso-Security`) and queried sign-in telemetry using KQL.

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

* **Tenant & Personas:** Enterprise Identity Foundation & Lifecycle
* **Security & Dynamic Groups:** Attribute-Based Access Control (ABAC) & Group Automation
* **Administrative Units:** Delegated Scoped Administration (Least Privilege)
* **Auth Methods, Strength & SSPR:** Phishing-Resistant Authentication & Self-Service Recovery
* **Conditional Access (`CA01`–`CA05`):** Adaptive Access Policy & Session Governance
* **Named Locations & What If Tool:** Policy Simulation & Geolocation Risk Mitigation
* **Identity Protection (`CA06`–`CA07`):** Automated User & Sign-In Risk Remediation
* **Sign-In, Audit & Log Analytics:** Identity Telemetry, Auditing & KQL Threat Hunting
