# MSRC Rules of Engagement

Source: https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement (fetched 4 Dec 2026). Read the live page before testing.

## Scope

The rules cover all Microsoft Online Assets: products, services and infrastructure owned or managed by Microsoft. LinkedIn, GitHub and Activision Blizzard have their own reporting processes and sit outside these rules. Microsoft may interrupt attacks in progress at its discretion, even when they are part of a valid test.

## Report privately

Report vulnerabilities privately and allow time for remediation before public disclosure. A vulnerability must be reported immediately through the Research Portal once identified. Any further action that leverages the discovered vulnerability beyond the initial proof of concept is strictly prohibited.

## If you touch data that is not yours

Stop immediately. Notify MSRC with the details, delete the data, and acknowledge this in any vulnerability report. Do not share the accessed information.

## Prohibited activities

- Accessing customer or Microsoft data, or testing customer systems, without explicit permission. This includes extracting training data, model architectures, model weights, training code, customer documents, metadata, names, configuration files and system logs.
- Using, accessing or retrieving credentials or other secrets that are not your own, even when they leaked publicly.
- Interacting with storage accounts that are not part of your subscription or that you do not own.
- Denial-of-service testing, including distributed denial-of-service attacks under all circumstances.
- Network-intensive fuzzing or automated testing that generates excessive traffic.
- Phishing or social engineering attacks against Microsoft employees, or using Microsoft services to phish others.
- Any post-compromise or post-exploit actions, such as enumerating internal networks or files, dumping secrets, executing additional code, lateral movement or pivoting.
- Moving beyond proof of concept reproduction steps for server-side execution issues. Proving sysadmin access with SQL injection is acceptable. Running xp_cmdshell is not.
- Attempting to access, scan or test the security of a Microsoft Azure tenant, system logs or databases that you do not own or have explicit permission to test.

## Encouraged activities

- Creating test accounts or trial tenants to evaluate cross-account or cross-tenant security scenarios. Use the string MSOBB in your account name or tenant name where possible to identify it as security testing.
- Fuzzing, port scanning or vulnerability assessment on your own Azure Virtual Machines.
- Generating traffic to test surge capacity within your own applications.
- Testing your tenant's security monitoring and detection systems, for example anomalous logs and EICAR files.
- Evaluating conditional access or mobile application management policies on Microsoft Intune.
- Attempting to break out of shared service containers like Azure Websites or Azure Functions, with responsible reporting and immediate stop on success.
- Attempting to break out of AI system boundaries, including bypassing restrictions in the system prompt.

All encouraged testing must happen within your own tenant or assets for which you have explicit authorization.

## Consequences and safe harbor

Violating these rules or the applicable service terms may result in suspension or termination of your account or services, or legal action under the Microsoft Product Terms. Microsoft offers a Bounty Legal Safe Harbor for individuals engaged in good faith security testing. When unsure if an action is safe, stop and contact bounty@microsoft.com.
