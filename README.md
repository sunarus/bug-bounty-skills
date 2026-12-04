# Bug Bounty Skills

Twelve skills for working bug bounties end to end: smart-contract bounties (Immunefi), web bounties, recon, validation, and reporting. Read the program, stay in scope, prove every finding with a proof of concept, and submit only confirmed bugs.

## Install

```bash
cp -r bug-bounty web-bug-bounty subdomain-enumeration port-service-discovery source-leak-hunt js-secrets-extraction bb-methodology triage-validation evidence-hygiene report-writing web3-audit bug-chaining ~/workspace/custom-skills/
```

Then the skills are discoverable with `muse.skill_search` ("bug bounty", "web bug bounty", "subdomain enumeration", "web3 audit", "bug chaining").

## Prerequisites

The skills work as soon as they are copied into `custom-skills`, but some parts need tools or data that are not in this repo:

- **web-bug-bounty playbooks** — clone [src-hunter](https://github.com/MyuriKanao/src-hunter-skill) to use the playbooks, payloads, and HackerOne cases locally; without it, those sections cannot be followed.
- **Recon tools** — subfinder, httpx, nuclei, katana, ffuf, nmap, and friends; install them yourself to use the active recon steps.
- **Foundry** — needed for the local-fork proof of concept in bug-bounty and web3-audit.
- **Claude Code users** — these SKILL.md files have no frontmatter (Muse format); add name and description metadata yourself.

## What it covers

### bug-bounty

Smart-contract bounties on Immunefi. Read the program and scope, exclude known issues from the audits, review the code for vulnerabilities, prove a bug with a local-fork Foundry PoC, and submit the report. Never tests on mainnet or a public testnet.

### web-bug-bounty

Web bounties on Immunefi, HackerOne, and Bugcrowd. Map the scope passively, enumerate subdomains and ports, probe live hosts, mine JavaScript, fuzz inputs, and report a confirmed vulnerability with a PoC. Stays in scope and never runs heavy automated traffic against a live site. Includes MSRC references (`web-bug-bounty/references/msrc/`) with the program list, rules of engagement, and report requirements for Microsoft targets.

The web method comes from the [Bug-Bounty-Methodology](https://github.com/Maniesh-Neupane/Bug-Bounty-Methodology) recon guide (Manish Neupane). The hunt playbooks, payloads, and HackerOne cases come from [src-hunter](https://github.com/MyuriKanao/src-hunter-skill) (MyuriKanao): 19 attack playbooks, 305 structured payloads, 263 WAF/EDR bypasses, and 2,887 disclosed HackerOne reports.

### Recon skills (from recon-skills)

Eight skills from [recon-skills](https://github.com/uphiago/recon-skills) (uphiago), taken selectively:

- **subdomain-enumeration** — map subdomains via crt.sh and subfinder at recon kickoff.
- **port-service-discovery** — Nmap service discovery and critical-exposure checks.
- **source-leak-hunt** — scan for sensitive files (.env, .git, backups).
- **js-secrets-extraction** — analyze JS bundles and source maps for secrets.
- **bb-methodology** — 5-phase hunt orchestrator with anti-false-positive discipline.
- **triage-validation** — validate a finding before writing any report: 7-Question Gate, pre-submission gates, CVSS 3.1.
- **evidence-hygiene** — redact cookies and PII, sanitize HAR files, screenshot hygiene.
- **report-writing** — submission-ready templates for HackerOne, Bugcrowd, Intigriti, and Immunefi, CVSS 3.1/4.0.

### web3-audit and bug-chaining (from Agentic-Bug-Hunter)

Two skills from [Agentic-Bug-Hunter](https://github.com/awarexone/Agentic-Bug-Hunter) (AwareXone), taken selectively:

- **web3-audit** — audit a DeFi smart contract against 10 bug classes with grep patterns and real paid Immunefi examples, score whether the target is worth hunting, and prove a bug with a Foundry PoC.
- **bug-chaining** — turn a low or medium finding into a Critical by chaining it with other bugs: 10-question chain filter, 15 proven chain patterns with payout data, escalation ladders, and CVSS chain multipliers.

## Rules that never bend

- Stay in scope. A finding outside the listed assets earns nothing.
- Never test a smart contract on mainnet or a public testnet. Local forks only.
- Never submit an unconfirmed finding. A PoC that fails means the candidate is dropped.
- Never push through a flagged step. Stop and report it.

## Owner

Built for the owner of the public mint wallet `0xbb7ae3f19aafe374eecedec0d65611d445921826` (OpenSea profile `defisniper`).

## License

MIT — see `LICENSE`.
