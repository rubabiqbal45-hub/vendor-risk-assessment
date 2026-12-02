# Vendor Risk Assessment

A risk assessment of 5 real-world SaaS vendors (GitHub, Google Workspace, Slack, Zoom, Dropbox, Notion) used by a fictional 50-person B2B SaaS company ("Brightloop" — same company as the rest of the GRC series), scoring each on data exposure, authentication support, certifications, data residency/retention, and breach notification commitments.

This is the 11th project in my security portfolio, and the fourth in the GRC series. It directly closes a gap flagged "Not Implemented" in the ISO 27001 Gap Assessment (Project 10) — no vendor risk review process existed before this project.

## Why this project matters

A company's own systems can be perfectly secure and still get breached through a vendor — the tools it depends on to run day to day. Vendor risk assessment is how a GRC analyst formally answers "what happens to our data once it leaves our own systems and lands in someone else's?" before (or after) adopting a tool, rather than finding out the hard way.

## Vendor risk summary (full detail and reasoning in [`REPORT.md`](REPORT.md))

| Vendor | Risk Rating | Why |
|---|---|---|
| Google Workspace | 🟢 Low | Broad data access, but enterprise-grade controls meaningfully reduce practical risk |
| GitHub | 🟡 Medium | High-value target (source code), offset by strong, enforceable vendor controls |
| Slack | 🟡 Medium | Solid certifications; residency control and enforced SSO depend on plan tier |
| Zoom | 🟡 Medium | Meeting recordings are a real exposure if retention isn't actively managed |
| Dropbox | 🟠 Medium-High | Risk depends heavily on whether employees follow the Data Classification Policy |
| Notion | 🟠 Medium-High | Smaller vendor, less mature security program than the larger platforms above |

**The key insight:** risk isn't just the vendor's own security maturity — it's that combined with how sensitive the data is that actually touches the tool, and how well employees follow existing policy when using it. Two vendors with nearly identical certifications can land at different real-world risk levels.

## Skills demonstrated

- Structured third-party risk evaluation across a standard, repeatable criteria set
- Recognizing that vendor certifications are necessary but not sufficient on their own
- Producing actionable recommendations tied back to an existing policy (Data Classification Policy) rather than inventing new controls
- Connecting this assessment directly to a gap identified in an earlier project, showing how real GRC programs build iteratively

## Running it yourself

List the SaaS tools an organization actually depends on, and for each one check: what data touches it, does it support MFA/SSO, what third-party certifications does it hold (SOC 2, ISO 27001), where is data stored and how long is it retained, and does the vendor commit to notifying you of a breach. Score each Low/Medium/High based on data sensitivity combined with the strength of the vendor's own controls — not the certifications alone.
