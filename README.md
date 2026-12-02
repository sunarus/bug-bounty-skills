# Bug Bounty Skills

Two skills for working bug bounties end to end: one for smart-contract bounties (Immunefi), one for web bounties. Read the program, stay in scope, prove every finding with a proof of concept, and submit only confirmed bugs.

## Install

```bash
cp -r bug-bounty web-bug-bounty ~/workspace/custom-skills/
```

Then the skills are discoverable with `muse.skill_search` ("bug bounty" and "web bug bounty").

## What it covers

### bug-bounty

Smart-contract bounties on Immunefi. Read the program and scope, exclude known issues from the audits, review the code for vulnerabilities, prove a bug with a local-fork Foundry PoC, and submit the report. Never tests on mainnet or a public testnet.

### web-bug-bounty

Web bounties on Immunefi, HackerOne, and Bugcrowd. Map the scope passively, enumerate subdomains and ports, probe live hosts, mine JavaScript, fuzz inputs, and report a confirmed vulnerability with a PoC. Stays in scope and never runs heavy automated traffic against a live site.

The web method comes from the [Bug-Bounty-Methodology](https://github.com/Maniesh-Neupane/Bug-Bounty-Methodology) recon guide (Manish Neupane). The hunt playbooks, payloads, and HackerOne cases come from [src-hunter](https://github.com/MyuriKanao/src-hunter-skill) (MyuriKanao): 19 attack playbooks, 305 structured payloads, 263 WAF/EDR bypasses, and 2,887 disclosed HackerOne reports.

## Rules that never bend

- Stay in scope. A finding outside the listed assets earns nothing.
- Never test a smart contract on mainnet or a public testnet. Local forks only.
- Never submit an unconfirmed finding. A PoC that fails means the candidate is dropped.
- Never push through a flagged step. Stop and report it.

## Owner

Built for the owner of the public mint wallet `0xbb7ae3f19aafe374eecedec0d65611d445921826` (OpenSea profile `defisniper`).

## License

MIT — see `LICENSE`.
