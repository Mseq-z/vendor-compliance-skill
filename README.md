# 🛡️ Vendor Compliance Assessor — Claude Skill

A Claude skill that automates third-party vendor compliance assessments using publicly available information. No more chasing vendors for half-filled RFI questionnaires — point it at a vendor's website and get a structured risk report in minutes.

---

## What it does

Given a vendor URL, the skill automatically:

- **Discovers and scans** all relevant security/compliance pages — Trust Center, Privacy Policy, Security page, Terms of Service, DPA, Subprocessors list, AI/Data use policy, and more
- **Assesses 12 SIG Lite domains** — certifications, access controls, encryption, incident response, data retention, subprocessors, and others
- **Runs regulatory checks** dynamically based on the data types the vendor will access (GDPR, HIPAA, PCI DSS)
- **Checks AI usage** — detects whether the vendor uses AI/ML, whether they train on your customer data, and whether an opt-out is available
- **Flags liability risks** — liability caps, IP ownership clauses, indemnification, confidentiality, and data portability
- **Produces a scored report** with an overall risk rating, critical gaps, and a recommended action

---

## Example prompts

Once installed, just talk to Claude naturally:

> "Assess this vendor for me: https://vendor.com — they'll be handling EU customer data"

> "Check if Notion is GDPR compliant and whether they train on my data"

> "We're onboarding a new payroll tool, can you do a quick compliance check?"

> "Does this vendor use AI? Do they train models on customer data?"

---

## What you get

**Pages Scanned checklist** — shows exactly which pages were found and fetched (✅ found / ⚠️ not found / ❌ missing)

**SIG domain table** — one row per domain with status, finding, gap, and risk level

**Regulatory compliance cards** — GDPR, HIPAA, or PCI DSS checks triggered automatically based on your data types

**AI & Data Training panel** — always included, covering:
- Is AI/ML used?
- Which third-party AI providers (OpenAI, AWS Bedrock, etc.)?
- Does the vendor train on customer data?
- Is opt-out available, and how?
- AI risk rating + red flags

**Liability flags** — specific contractual concerns surfaced from public ToS/DPA

**Overall score + recommendation** — one of: Approve / Approve with conditions / Request evidence / Escalate to full RFI / Do not proceed without legal review

**Follow-up actions** — drafts vendor emails, risk acceptance memos, SIG question lists, contract negotiation advice, and AI opt-out guides

---

## Inputs required

The skill will ask for these before starting:

| Input | Description |
|-------|-------------|
| Vendor URL | Any page on the vendor's site — the skill will discover the rest |
| Vendor category | e.g. SaaS productivity, AI/ML service, HR/payroll, Cloud infra… |
| Data types | What data the vendor will access — EU PII, health, financial, company IP, etc. |
| Contract size | POC / Small / Medium / Large |

---

## Installation

1. Download `vendor-compliance-assessor.skill` from this repo
2. In Claude, go to **Settings → Skills → Install from URL**
3. Paste the raw file URL:

```
https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_REPO/main/vendor-compliance-assessor.skill
```

Or install directly from the file you downloaded.

---

## Important notes

- This assessment is based on **publicly available information only** and does not replace a full RFI/SIG questionnaire for high-risk or large contracts.
- For EU PII and health data, always require a signed DPA/BAA before go-live, regardless of what the trust page says.
- For company IP or confidential data, always involve legal before signing ToS with unfavourable liability caps.
- SOC 2 Type II is weighted higher than Type I — Type I alone is flagged as `partial`.

---

## Version history

| Version | Date | Notes |
|---------|------|-------|
| 1.0 | 2025-05 | Initial release — SIG domains, GDPR, HIPAA, PCI, liability checks |
| 1.1 | 2025-05 | Input collection made a hard gate before assessment begins |
| 1.2 | 2025-05 | Added multi-page auto-discovery; added full AI Usage & Data Training checks (8 sub-checks, opt-out detection, red flags) |

---

## Contributing

Found a gap or want to add a new regulatory framework (CCPA, SOC 2 benchmarks, ISO 27701)? Open a PR — contributions welcome.
