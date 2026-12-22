# Microsoft Entra Identity Governance Labs

## Project overview

I am documenting hands-on Microsoft Entra ID administration, identity and access management (IAM), and identity-governance exercises in dedicated test tenants. The scenarios use fictional organisation and employee data.

## Lab roadmap

|Lab|Topic|Status|
|-|-|-|
|01|\[Bulk user provisioning using CSV](./01-Bulk-User-Provisioning/LAB-01-Bulk-User-Provisioning.md)|Completed|
|02|\[Security groups, least-privilege application assignment and SAML SSO](./02-Security-Groups-and-Least-Privilege/LAB-02-Security-Groups-and-Least-Privilege.md)|Completed|
|03|\[External identity governance: B2B guest onboarding and application access](./03-External-Identity-Governance/LAB-03-External-Identity-Governance.md)|In Progress|
|04|Authentication and Conditional Access|Planned|
|05|Identity governance and access reviews|Planned|

## Environments

* **Lab 01:** Microsoft Entra ID Free test tenant.
* **Lab 02:** Separate Microsoft Entra ID P2 tenant. The P2 license is tenant-scoped and was not shared with the Lab 01 tenant.

## Technologies and concepts

* Microsoft Entra ID and Microsoft 365 admin centre
* Bulk user provisioning with CSV
* Security groups and assigned membership
* Microsoft Entra ID P2 licensing
* Privileged Identity Management (PIM) role assignments
* Enterprise applications and assignment-required access
* SAML 2.0 single sign-on
* Sign-in log analysis and access-denial troubleshooting
* Git and GitHub

## Documentation format

Each lab contains the business scenario, objectives, environment, implementation steps, observed results, security considerations, lessons learned and redacted screenshots. I document what I actually configured.

## Security and privacy

I use random identities and dedicated lab tenants. I do not commit password-bearing CSVs, passwords, private keys, SAML request/response payloads, tenant GUIDs, UPNs, request/correlation IDs, token identifiers or unredacted sign-in logs. I redact screenshots before placing them in this repository.

## Author

Emmanuel Chukwuemeka  
Microsoft Certified: Identity and Access Administrator Associate (SC-300)  
GitHub: https://github.com/Princenuel
