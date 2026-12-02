# Vendor Risk Assessment — Brightloop (Fictional SaaS Company)

**Company:** Brightloop — 50-person B2B SaaS startup. Core vendors evaluated: Notion, Slack, Zoom, Dropbox, GitHub.
**Date:** 2026-12-02
**Context:** This assessment directly closes a gap flagged "Not Implemented" in the ISO 27001 Gap Assessment (Project 10, control #6 — Supplier/Vendor Risk Management).

## 1. Purpose

Every SaaS company relies on other companies' software to run — and every one of those vendors is a potential way into the company's data, even when the company's own systems are secure. A vendor risk assessment is the formal practice of reviewing each third-party tool before (or after) adoption: what data it touches, how strong its own security controls are, what it's independently certified for, and whether it will actually tell you if it gets breached.

## 2. Key concepts used throughout

- **Vendor / third party** — any external company whose product or service the business depends on and shares data with
- **Data exposure** — what kind of company or customer data the vendor can actually see or store, not just what it's used for
- **MFA / SSO support** — whether the vendor lets Brightloop enforce multi-factor authentication and single sign-on (tying back to the Access Control and Password Policies)
- **SOC 2** — an independent audit report (Type I or Type II) confirming a vendor's security controls are designed and actually operating effectively over time
- **ISO 27001 certification** — confirms the vendor runs a certified Information Security Management System
- **Data residency / retention** — where data is physically stored, and how long the vendor keeps it after it's deleted or the contract ends
- **Breach notification commitment** — whether the vendor's contract/terms obligate them to tell Brightloop promptly if their own systems are compromised
- **Vendor risk rating** — an overall Low / Medium / High score combining data sensitivity with the strength of the vendor's own security posture

## 3. Vendor risk assessment

| Vendor | What Brightloop Uses It For | Data Exposure | MFA/SSO Support | Certifications | Data Residency/Retention | Breach Notification Commitment | Risk Rating |
|---|---|---|---|---|---|---|---|
| **GitHub** | Source code hosting, CI/CD, secrets (if misused) | Proprietary source code; potentially secrets if not using a secrets manager | Yes — MFA enforceable org-wide, SSO on paid tiers | SOC 2 Type II, ISO 27001 | US/EU regions selectable on Enterprise; standard retention per account deletion terms | Yes — documented in GitHub's Terms of Service and Trust Center | **Medium** — high-value target (source code) but strong vendor controls |
| **Google Workspace** *(already in use — included for completeness)* | Email, documents, calendar, file storage | Broad — email content, documents, potentially customer data in shared files | Yes — MFA and SSO fully supported, enforceable centrally | SOC 2 Type II, ISO 27001, ISO 27018 | Regional data location controls available (paid tiers); clear retention/export policy | Yes — contractual breach notification under Google Cloud terms | **Low** — broad exposure offset by mature, enterprise-grade controls |
| **Slack** | Internal team communication | Internal conversations; files/links shared in-channel; no customer database access | Yes — MFA and SSO supported, enforceable on paid plans | SOC 2 Type II, ISO 27001 | Data residency controls on Enterprise plans only; standard plan stores in US by default | Yes — documented in Slack's security practices | **Medium** — free/standard tier (if used) lacks residency control and enforced SSO |
| **Zoom** | Video meetings, including sensitive internal discussions | Meeting content, recordings if enabled, chat transcripts | Yes — MFA and SSO supported | SOC 2 Type II, ISO 27001, ISO 27018 | Data routing/residency selectable on business tiers; recordings retained per account settings | Yes — documented breach notification in Zoom's Trust Center | **Medium** — recordings of sensitive meetings are a real exposure if retention isn't actively managed |
| **Dropbox** | File storage and sharing, including some customer-related documents | Potentially Confidential-tier files if used without enforcing Brightloop's Data Classification Policy | Yes — MFA and SSO supported on Business plans | SOC 2 Type II, ISO 27001 | Regional storage options on Business plans; configurable retention/deletion | Yes — documented in Dropbox's security practices | **Medium-High** — risk depends heavily on whether employees follow the Data Classification Policy when choosing what to upload here |
| **Notion** | Internal documentation, wikis, some planning data | Internal docs; risk if customer data or credentials are ever pasted into pages | Yes — MFA and SSO supported on Business/Enterprise plans | SOC 2 Type II; ISO 27001 in progress/varies by plan tier | Standard retention; limited regional data residency control compared to larger vendors | Yes — documented in Notion's security practices, though less mature program than larger competitors | **Medium-High** — newer/smaller vendor with a less mature security program than GitHub or Google |

## 4. What drove each rating

Risk rating here is **not just about the vendor's own security maturity** — it's the combination of *how sensitive the data is that touches this vendor* and *how strong the vendor's own controls are*. Two vendors can have nearly identical certifications (Slack and Zoom both have SOC 2 + ISO 27001) and still land at different practical risk if one handles more sensitive content by nature of its use case.

- **Dropbox and Notion** scored higher not because they're poorly secured in absolute terms, but because **how employees use them is harder to control** — a file-sharing tool and a wiki tool are exactly the kind of place Confidential-tier data ends up by accident, which is a people/process risk as much as a vendor risk.
- **GitHub and Google Workspace** scored lower despite broad access, because their enterprise-grade controls (enforceable MFA/SSO, strong certifications, clear data residency options) meaningfully reduce the practical risk even when the underlying data is sensitive.

## 5. Recommendations

1. Enforce MFA/SSO centrally on every vendor listed here that supports it — several currently allow it but it isn't automatically on by default.
2. For Dropbox and Notion specifically, reinforce the Data Classification Policy with employees: Confidential or Restricted data should default to approved, enterprise-tier storage (Google Workspace/GitHub), not general-purpose file-sharing or wiki tools.
3. Re-review all vendor certifications annually, since SOC 2 reports and ISO certifications expire and must be renewed — a vendor risk assessment is not a one-time exercise.
4. Add a vendor security review as a required step before any new SaaS tool is adopted company-wide, rather than reviewing tools retroactively as this project did.

## 6. What this demonstrates

- Structured third-party risk evaluation across a standard, repeatable set of criteria (data exposure, authentication support, certifications, residency/retention, breach notification)
- Recognizing that a vendor's own certifications are necessary but not sufficient — risk also depends on how the organization's own employees actually use the tool
- Producing actionable recommendations, not just a scorecard — tying findings back to an existing policy (Data Classification Policy) rather than inventing a new control from scratch
- Directly closing a gap identified in a prior assessment (ISO 27001 Gap Assessment, Project 10), showing how these GRC deliverables build on each other in a real security program
