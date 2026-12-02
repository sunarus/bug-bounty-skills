# Bug Bounty (Immunefi)

## Read the program

- Open the program page with `browser.open` and read the rewards, the scope, the impacts in scope, the known issues, and the rules.

- Record the maximum reward, the proof of concept requirement, the KYC rule, and the payout token and chain.

- Open the Scope tab and list every asset in scope with the date it was added.

- Read the audit reports linked on the program page and note every finding, since a reported finding is a known issue and earns no reward.

- Read the out of scope list and the known issues list, including findings in the audits of the project the code forked from and behavior the whitepaper describes.

## Map the code

- Clone the in-scope repository at the exact release or tag named in the program into `~/workspace/immunefi-<project>/`.

- List the in-scope contracts with one line each on what the contract does.

- Clone the upstream project the code forked from and diff it against the fork.

- Read the changed and added parts first, since audited code rarely hides fresh bugs in untouched parts.

- Check the project issue tracker and recent pull requests for hints about fragile areas.

## Review the code

- Check reentrancy, oracle manipulation and flash loan attacks, rounding that takes or freezes funds, access control and role limits, liquidation and bad debt handling, supply cap bypasses, interest accrual errors, and upgrade and proxy issues.

- Check each candidate against the known issues, the audits, the whitepaper, the documentation, and the issue trackers.

- Treat a bypass of a fix as a new issue, since it stays eligible.

- Rank each candidate with the file, the function, the impact, the funds at risk, a severity guess, and whether a proof of concept looks feasible.

- Stop a step at once when a system security check flags it and report what was flagged, since pushing through a flagged step is never allowed.

## Prove it with a proof of concept

- Install Foundry with the foundryup installer at https://foundry.paradigm.xyz when it is not installed, then run `foundryup` and check `forge --version`.

- Write a Foundry test that forks mainnet at a recent block and calls the deployed in-scope contracts only through transactions.

- Make the proof of concept prove the impact, use the deployed contracts rather than copies of them, and change state only through transactions.

- Test only on a local fork, never on mainnet and never on a public testnet.

- Record a candidate as unconfirmed when its proof of concept fails and move on to the next candidate.

## Report and submit

- Draft the report with the affected asset, one impact from the list, the funds at risk with the calculation, and the proof of concept steps.

- Classify the severity under the Immunefi Vulnerability Severity Classification System V2.3.

- Ask the user before submitting, unless the user already approved submitting confirmed bugs.

- Submit the report through `browser.browse` on the program Submit a Bug page at https://bugs.immunefi.com/ and verify the submission id there.

- Record the submission id, the date, and the severity claimed in the work directory and in memory.

## Web and app targets

- For web and app targets in scope, use the web bug bounty skill at `../web-bug-bounty/SKILL.md` instead of this one.

- That skill covers the recon methodology in `~/workspace/Bug-Bounty-Methodology/README.md`, from passive scope mapping through fuzzing.

- None of its recon tools were installed on this machine when it was written, so check and install the ones a review needs before relying on them.

## Status

- The Lido Lend program details in this skill were read from the live Immunefi pages on 2 December 2026.

- Foundry was not installed on this machine when the skill was written, so the install step is untested here and `forge --version` must be checked before building a proof of concept.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for reading repository files, issues, and pull requests when the code lives on GitHub.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Immunefi](https://immunefi.com/) for finding bug bounty programs and reading their rules, rewards, and scope.

- [Immunefi bug submission](https://bugs.immunefi.com/) for filing a report. Carry the drafted report and the proof of concept into the browser task and verify the submission id there.

## Alternatives for better results

- Start with the fork diff and the newest code, since that is where fresh bugs most often hide.

- When a program also covers web and app targets, review those separately, since they need a different proof of concept.

- When no bug is confirmed, report what was covered and what was not covered, so the user can decide whether a deeper review is worth it.
