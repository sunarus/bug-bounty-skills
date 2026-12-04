# MSRC bounty programs

Collected 4 Dec 2026 from the official Microsoft program pages. Check the live page before testing, because awards and scope change.

## Open Source Bounty Program

Awards from $300 to $15,000.

Scope covers Azure SDKs (azure-sdk, azure-sdk-for-net, azure-sdk-for-python, azure-sdk-for-js, azure-sdk-for-java, azure-sdk-for-go, azure-sdk-for-rust, azure-sdk-tools), FluentUI, PowerShell 7, TypeScript, Visual Studio Code, Microsoft Agent Framework, Monaco-editor and Msquic. The semantic-kernel and autogen projects are not included.

Out of scope are hackathon repositories, samples, tutorials and quickstart code (including files under samples directories), and vulnerabilities limited to the local machine except for the listed products. The vulnerability must be Critical or Important severity and reproducible on the most recent actively maintained branch.

## Dynamics 365 and Power Platform

Awards from $1,250 to $60,000.

Scope covers Dynamics 365 online applications (Sales, Customer Service, Finance, Supply Chain Management, Business Central, Commerce, Customer Insights), Power Apps, Power Automate, Power Pages, Power Admin, AI Builder, Dataverse, Microsoft Copilot Studio and selected on-premises Dynamics products.

High-impact scenarios include cross-tenant vulnerabilities, privilege escalation into Dataverse through another Power Platform entry point, and AI inference manipulation and inferential information disclosure (up to $30,000).

Out of scope are prompt injection without broader security impact, model hallucinations, attempts to obtain system prompts, denial-of-service attacks, cookie replay, subdomain takeovers, blind XSS, vulnerabilities in unpatched versions, customer-controlled misconfigurations and user-created applications or content.

## Microsoft Applications and On-Premises Servers

Awards from $300 to $30,000.

Scope covers the Microsoft Teams desktop client, Teams Android and iOS mobile applications, Exchange on-premises, SharePoint on-premises, Skype for Business on-premises and SQL Servers on-premises (limited to server-side vulnerabilities in SQL on-premises engines).

## Microsoft Identity (Entra ID)

Awards up to $100,000 for select critical findings, after the 30 Nov 2026 revamp. Entra ID now sits under the Identity umbrella. MFA bypass scenarios sit in a dedicated High Impact Scenario section. Older and unsupported domains left the scope.

## Microsoft Azure

Award tables are now organized by root cause classification: code injection, authentication issues, server-side request forgery and information disclosure. The 30 Nov 2026 revamp removed the High Impact Scenarios and the percentage-based bonus multipliers on the Azure side, so work from the general awards table. A service appearing in the Azure portal does not automatically make it eligible. The bounty terms decide eligibility, and a report must show security impact on the specific service named in the submission.

## Microsoft 365 Copilot

Awards from $250 to $30,000, but only for researchers in the Zero Day Quest Live Hacking Event. That event ran from 17 Feb 2026 to 18 Mar 2026 and is over.

## In Scope by Default

Announced 11 Dec 2025. Qualifying critical vulnerabilities affecting Microsoft online services can be eligible even when the vulnerable code belongs to Microsoft, a supplier or an open-source project. Newly released online services are in scope by default, with no need to wait for a separate scope announcement. In scope is not the same as guaranteed a bounty. Payment still needs severity, impact, originality, evidence, disclosure and program requirements. The Rules of Engagement, Legal Safe Harbor and coordinated disclosure rules still apply.
