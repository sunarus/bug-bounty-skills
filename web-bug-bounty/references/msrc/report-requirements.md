# MSRC report requirements

Sources: https://www.microsoft.com/en-us/msrc/faqs-report-an-issue and https://www.microsoft.com/en-us/msrc/bounty (fetched 4 Dec 2026). The Complete and Not Complete change was announced 20 Oct 2026.

## Where to submit

- Submit through the MSRC Researcher Portal at https://msrc.microsoft.com/create-report. An account is required.
- Email secure@microsoft.com as an alternative, with optional PGP encryption using the MSRC PGP key.
- Never use public GitHub issues for security vulnerability reports.
- Microsoft commits to an initial response within 24 hours. All security-related communications are in English.

## What a report must contain

Provide as much of the following as you can:

- Type of issue (buffer overflow, SQL injection, cross-site scripting, path traversal, and so on)
- Product and version that contains the bug, or the URL for an online service
- Service packs, security updates or other updates installed on the product
- Any special configuration required to reproduce the issue
- Step-by-step instructions to reproduce the issue on a fresh install
- Proof-of-concept or exploit code
- Impact of the issue, including how an attacker could exploit it

More complete reports help triage run faster and can contribute to a higher bounty award.

## Complete and Not Complete

From 20 Oct 2026 at 8 AM Pacific Time, reports receive one of two completeness assessments. This replaced the earlier multi-level report-quality approach.

- A Complete report includes the information and supporting evidence Microsoft engineers need to understand, reproduce and assess the vulnerability with little or no additional follow-up.
- A Not Complete report is missing at least one applicable requirement.

Completeness is assessed using only the evidence present in the initial report. It is separate from the vulnerability's security severity and exploit impact. A Complete assessment does not guarantee payment.

The award gap is large. An eligible Azure critical RCE earns $40,000 with a Complete report and $4,000 with a Not Complete report. Core evidence is reproduction steps, a reliable proof of concept, vulnerability analysis, the affected environment, exploit conditions and demonstrated impact.

## AI-assisted research

Microsoft permits AI use in research, but the report still needs accurate technical explanations and reproducible evidence.

## What earns the highest recognition

Focus on new and unique vulnerabilities with direct and demonstrable impact on Microsoft online services. Show the affected service, domain or endpoint, the vulnerable component and its version or deployment context, a reproducible attack path that crosses a security boundary, and the exposed assets, identities, data or privileges. Use the least intrusive proof of concept possible and avoid customer information. Check originality so the finding is not a duplicate of a known issue.
