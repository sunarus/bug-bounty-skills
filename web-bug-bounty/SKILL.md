# Web Bug Bounty

## Read the program

- Open the program page with `browser.open` and read the scope, the rewards, the rules, and the out of scope list.

- Record the maximum reward, the proof of concept requirement, the KYC rule, and the payout method.

- Note the testing limits, since heavy automated traffic, denial of service, and social engineering break program rules.

- Read the audit reports and the known issues when the program links them, since a reported finding earns no reward.

## Map the scope passively

- Get the ASN and the IP ranges of the target with asnmap and whois, and collect live hosts from urlscan.io and VirusTotal.

- Scrape subdomains passively with subfinder, amass, findomain, and certificate data from crt.sh.

- Merge every source, remove duplicates, and keep one list of candidate subdomains.

- Stay passive in this phase and send no requests to the target beyond public sources.

## Resolve DNS and find hidden assets

- Resolve the candidate list with puredns and keep only the names that resolve.

- Brute force subdomains with puredns and a wordlist when the program scope allows it.

- Build permutations with alterx and resolve the new names with dnsx.

## Map infrastructure and ports

- Scan the resolved hosts for open ports with naabu or rustscan, excluding standard web ports on the first pass for speed.

- Detect the services on the open ports with nmap service detection.

- Fuzz virtual hosts with ffuf when the target uses name based routing.

## Probe the web and scan for vulnerabilities

- Probe the live hosts with httpx and record the status code, the title, the server, and the technologies for each one.

- Scan the live hosts with nuclei for known CVEs, exposures, and misconfigurations at critical, high, and medium severity.

- Check subdomain takeover with subzy and verify the SSL state of each candidate.

## Mine JavaScript and archived content

- Collect URLs and archived pages with waymore and katana, including robots.txt and sitemap.xml.

- Pull the JavaScript files from the live hosts and extract the endpoints from them.

- Search the collected files for sensitive data such as documents, databases, backups, and configuration files.

## Fuzz inputs and parameters

- Discover hidden parameters with arjun on the live hosts.

- Test the parameters for local file inclusion with gf patterns and ffuf, and for cross site scripting with dalfox.

- Fuzz directories and file extensions with ffuf and keep only the responses that matter.

## Hunt with playbooks

- When testing a specific vulnerability class, read its playbook first in the src-hunter playbooks at https://github.com/MyuriKanao/src-hunter-skill/tree/main/references/playbooks before sending any payload.

- Start with the highest priority playbooks (unauth-access, rce, file-upload, and path-traversal), then info-disclosure, logic-flaws, arbitrary-x-authz, oauth-saml-jwt, sqli, and ssrf-cache-host.

- Take payloads only from the src-hunter payloader at https://github.com/MyuriKanao/src-hunter-skill/tree/main/references/payloader (by-category and waf-bypass.md), never from memory.

- Cite HackerOne cases only from the src-hunter case files at https://github.com/MyuriKanao/src-hunter-skill/tree/main/references/h1-reports/by-weakness, with the file path, never from memory.

- Use the report template in the src-hunter templates at https://github.com/MyuriKanao/src-hunter-skill/tree/main/references/templates when drafting the report.

- Follow the red lines at the end of each playbook (sample control, own accounts only, no real side effects, no leftover artifacts).

- The skill's MCP server and Claude Code plugin parts do not apply in Muse, so use only the playbooks, the payloads, the cases, and the templates.

## Prove it and report

- Build the proof of concept from real requests against the live target, with screenshots and the exact steps to reproduce.

- Show the impact in the proof of concept, not only the existence of a flaw.

- Classify the severity under the program severity system and the platform rules.

- Ask the user before submitting, unless the user already approved submitting confirmed bugs.

- Submit the report through `browser.browse` on the platform submission page and verify the submission id there.

- Record the submission id, the date, and the severity claimed in the work directory and in memory.

## Status

- The method in this skill comes from `https://github.com/Maniesh-Neupane/Bug-Bounty-Methodology`, cloned on 2 December 2026.

- The playbooks and payloads in this skill come from `https://github.com/MyuriKanao/src-hunter-skill`, cloned on 2 December 2026.

- None of the recon tools named here (subfinder, amass, nuclei, ffuf, katana, httpx, naabu, nmap, rustscan, arjun, dalfox, subzy, waymore, puredns, alterx, dnsx, asnmap, mapcidr) were installed on this machine when the skill was written, so check and install the ones a review needs before relying on them.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Immunefi](https://immunefi.com/) for finding bug bounty programs and reading their rules, rewards, and scope.

- [HackerOne](https://www.hackerone.com/) for finding bug bounty programs and reading their rules, rewards, and scope.

- [Bugcrowd](https://bugcrowd.com/) for finding bug bounty programs and reading their rules, rewards, and scope.

- [crt.sh](https://crt.sh/) for certificate data that reveals subdomains passively.

- [urlscan.io](https://urlscan.io/) for public scan data that reveals hosts and IP addresses passively.

## Alternatives for better results

- Start passive and go active only when the passive map is complete, since active scans miss assets the passive map finds.

- When a program also covers smart contracts, use the bug bounty skill for that part and this skill for the web part.

- When no bug is confirmed, report what was covered and what was not covered, so the user can decide whether a deeper review is worth it.
