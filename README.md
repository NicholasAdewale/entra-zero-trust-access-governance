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

## Implementation Roadmap & Evidence (`assets/`)
* **Phase 1 — Tenant Baseline:** Tenant overview, licensing validation (Microsoft Entra ID P2), and Security Defaults posture (`assets/01-tenant-overview.png`).
* **Phases 2–7 — Identity Foundation & Delegation:** Persona provisioning (`Amos Admin`, `Sarah Admin`, `Maria Lead`, `John Lawyer`, `David Lawyer`, `Emily Paralegal`, `James Finance`), Dynamic Department Groups (`DG-*`), Administrative Units (`AU-*`), scoped role delegation, and Break-Glass emergency exclusion accounts (`BreakGlass01`, `BreakGlass02`).
* **Phases 8–10 — Authentication & Recovery:** Microsoft Authenticator (number matching), Combined Registration, and Self-Service Password Reset (SSPR).
* **Phases 11–21 — Adaptive Conditional Access (`CA01`–`CA05`):** Phased deployment via What If simulations and Report-only sign-in log analysis covering baseline MFA, phishing-resistant admin authentication strength, legacy authentication blocking, unmanaged device session controls, and named location travel restrictions.
* **Phases 22–25 — Identity Protection (`CA06`–`CA07`):** Automated high user-risk remediation and medium/high sign-in-risk verification.
* **Phases 26–30 — Continuous Monitoring & Shared Device Governance:** Sign-in/Audit log auditing, Kusto Query Language (KQL) threat hunting in `LAW-Contoso-Security`, and shared conference room (`ConferenceRoom01` & `ConferenceRoom02`) risk mitigation.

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
