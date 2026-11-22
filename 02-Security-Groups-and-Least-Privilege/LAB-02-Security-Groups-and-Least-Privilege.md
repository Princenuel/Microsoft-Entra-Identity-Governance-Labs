# Lab 02 — Security Groups, Least-Privilege Application Access and SAML SSO

## Overview

In this lab, I built a departmental access model in a **separate Microsoft Entra ID P2 tenant**. I recreated five fictional employee identities, assigned P2 licences for the premium-capability exercises, created five assigned-membership security groups and connected the IT-Support group to a sample SAML enterprise application.

I then tested both sides of application assignment: Amina Yusuf, a member of IT-Support, completed a successful SAML 2.0 sign-in; Grace Bello, who was not assigned to the application or a group with application access, received `AADSTS50105`.

> **Tenant boundary:** Lab 01 was completed in my original Entra Free tenant. Lab 02 was built in a different tenant under my DeepTech AI & IT Solutions lab environment. I treated them as separate identity boundaries and recreated the five random users in the P2 tenant. I have not published tenant IDs, tenant domains or user principal names.

## Objectives

I used this lab to practise how to:

- Recreate test identities in a separate Entra tenant.
- Assign Microsoft Entra ID P2 licences to selected test users.
- Create security groups using assigned membership.
- Match group membership to business function.
- Review high-privilege directory-role assignments.
- Require explicit assignment before an enterprise application can be accessed.
- Assign a security group to an enterprise application.
- Configure SAML 2.0 federation and a NameID claim.
- Validate a successful sign-in and an expected assignment-denial response.

## Environment and scope

| Item | Observed configuration |
|---|---|
| Identity platform | Microsoft Entra ID P2  |
| Tenant | Separate DeepTech AI & IT Solutions test tenant |
| P2 entitlement | 25 total licences shown in the tenant |
| P2 assignments after test-user licensing | 6 assigned: administrator plus five test employees |
| P2 licences available at that point | 19 |
| Test employees | 5 synthetic Member accounts |
| Security groups | 5 Security groups, Assigned membership |
| Test application | DeepNode IT Support Portal - Lab (Microsoft Entra SAML Toolkit sample) |
| Application assignment | Required |
| Federation protocol verified in sign-in logs | SAML 2.0 |

The SAML Toolkit identifies itself as a sample application and describes its current stage as alpha. I used it to practise the federation configuration; this is not a production application deployment.

## 1. I recreated the five test identities

I downloaded the bulk-create CSV template from the new P2 tenant and populated it with the five synthetic employees. I used the new tenant's own sign-in domain, generated separate initial passwords and set `accountEnabled=false` in the CSV for all five records.

| Employee | Job title | Department | Assigned group |
|---|---|---|---|
| Amina Yusuf | IT Support Analyst | IT | IT-Support |
| Daniel Okafor | HR Coordinator | HR | HR-Users |
| Grace Bello | Finance Officer | Finance | Finance-Users |
| Tunde Adeyemi | Project Manager | Project | Project-Team |
| Chika Nwosu | SharePoint Engineer | Project | SharePoint-Editors |

I kept the password-bearing import CSV out of GitHub. The P2 user-list screenshot shows six accounts in the new tenant at that stage: the five synthetic employees plus the administrator account.

![Five test users created in the separate P2 tenant](screenshots/01-p2-test-users-created-redacted.png)

*Figure 1. I verified the five synthetic employees in the P2 tenant alongside the administrator account. Identifiers have been redacted from the evidence copy.*

## 2. I assigned P2 licences deliberately

I used the Microsoft 365 admin centre's **Manage product licences** workflow to assign Microsoft Entra ID P2 to the five test employees. Combined with the administrator's existing assignment, the tenant showed six assigned of 25, leaving 19 available.

I did not assign product licences to the two emergency-access identities.

![Microsoft Entra ID P2 licences assigned to the five test employees](screenshots/02-p2-licences-assigned-redacted.png)

*Figure 2. I assigned P2 to the five test employees while keeping the two emergency-access accounts unlicensed.*

## 3. I created five departmental security groups

I created the following groups as **Security** groups with **Assigned** membership:

| Group | Purpose | Direct test member |
|---|---|---|
| IT-Support | IT support resources | Amina Yusuf |
| HR-Users | HR resources | Daniel Okafor |
| Finance-Users | Finance resources | Grace Bello |
| Project-Team | Project collaboration | Tunde Adeyemi |
| SharePoint-Editors | Designated SharePoint editing | Chika Nwosu |

I added each user directly to the relevant group and checked the membership view. The group list showed five security groups. The evidence set includes direct-membership examples for IT-Support and Finance-Users, alongside the full group inventory.

![Five departmental security groups](screenshots/03-five-departmental-security-groups.png)

*Figure 3. I verified that all five departmental security groups had been created as Security groups.*

![IT-Support direct membership](screenshots/04-it-support-direct-membership.png)

*Figure 4. I checked the IT-Support group and verified Amina Yusuf as its direct member.*

![Finance-Users direct membership](screenshots/05-finance-direct-membership.png)

*Figure 5. I checked Finance-Users and verified Grace Bello as its direct member. I applied the same assigned-membership approach to the remaining groups.*

**Why assigned membership:** For this exercise, I wanted membership to be explicitly controlled by an administrator. A user is added to the group that matches the resource access they require. I did not use nested-group membership for the enterprise-application assignment; In Microsoft Entra assignment to a group does not cascade to nested groups.

## 4. I reviewed privileged directory-role assignments

I inspected the Global Administrator role and the PIM **Active assignments** view. The active assignment table showed three direct, assigned, permanent Global Administrator assignments: my administrator account and the two emergency-access accounts. The five ordinary test employees did not appear in that Global Administrator active-assignment list.

![PIM active Global Administrator assignments](screenshots/06-pim-global-administrator-assignments-redacted.png)

*Figure 6. I reviewed PIM Active assignments and confirmed the three direct, permanent Global Administrator assignments. Account identifiers have been redacted.*

Amina's user profile separately displayed **No administrator access**.

![Amina's profile showing IT-Support membership and no administrator access](screenshots/07-amina-group-and-no-admin-role-redacted.png)

*Figure 7. I verified that Amina retained her IT-Support membership without receiving directory administrator access.*

I created two cloud-only emergency-access accounts and assigned each a direct, permanent Global Administrator role. They were unlicensed. This lab evidence confirms the role assignments; independent phishing-resistant authentication registration and recovery-sign-in validation are separate hardening tasks and are not claimed as completed here.

## 5. I configured the enterprise application access boundary

I created **DeepNode IT Support Portal - Lab** using the Microsoft Entra SAML Toolkit sample. In the enterprise application's Properties page, I confirmed:

| Property | Setting |
|---|---|
| Activation status | Activated |
| Enabled for users to sign in | Yes |
| Assignment required | Yes |
| Visible to users | Yes |

I assigned the **IT-Support** security group to the application with its default access role (`msiam_access`).

![Enterprise application properties with assignment required](screenshots/08-enterprise-app-assignment-required-redacted.png)

*Figure 8. I enabled the application assignment requirement so that users must be directly assigned or belong to an assigned group.*

The IT-Support group's Applications view subsequently showed the DeepNode application as directly assigned.

![DeepNode application assigned to IT-Support](screenshots/09-it-support-group-assigned-to-app.png)

*Figure 9. I verified the DeepNode application under the IT-Support group's Applications view.*

I also removed Amina from the app registration's Owners list. The Owners page then reported that no owners were assigned. This kept Amina's business-user access separate from application-registration management.

![Application registration with no owners assigned](screenshots/10-application-owner-removed.png)

*Figure 10. I removed Amina from the application registration's Owners list, separating ordinary application use from application-management privileges.*

**Security distinction:** Being a valid tenant user does not automatically entitle someone to every enterprise application. With **Assignment required** set to Yes, the user must have an individual assignment or qualify through an assigned group.

## 6. I configured SAML 2.0 federation

I registered a matching Amina test identity in the SAML Toolkit and created a Toolkit SAML configuration. I copied the provider and service-provider values between the Toolkit and Microsoft Entra rather than inventing endpoint values.

![Basic SAML configuration in Microsoft Entra](screenshots/11-saml-basic-configuration-redacted.png)

*Figure 11. I configured the service-provider identifier, generated Reply (ACS) URL and SP-initiated sign-on URL. Tenant-specific values have been redacted.*

![NameID claim configuration](screenshots/12-saml-nameid-claim-redacted.png)

*Figure 12. I configured the NameID format as Email address and used the user's UPN as the source attribute so that the assertion could be mapped to the Toolkit user.*

![Microsoft Entra raw token-signing certificate registered in the Toolkit](screenshots/13-saml-raw-certificate-registered-redacted.png)

*Figure 13. I registered the Microsoft Entra public token-signing certificate in the Toolkit so that the service provider could validate signed SAML assertions.*

| SAML field | Configuration used |
|---|---|
| Service Provider Entity ID | `https://samltoolkit.azurewebsites.net` |
| Reply URL / ACS | Toolkit-generated `/SAML/Consume/{connection-id}` endpoint |
| Sign-on URL | Toolkit-generated `/SAML/Login/{connection-id}` endpoint |
| NameID format | Email address |
| NameID source | `user.userprincipalname` |
| Signing certificate | Microsoft Entra token-signing certificate (raw public certificate) |

I redacted tenant-specific GUIDs, the Toolkit connection number and user sign-in identifiers from the published screenshots. I did not publish private keys, passwords or SAML request/response payloads.

**What these fields do:** The Entity ID identifies the service provider; the ACS/Reply URL is where the service provider receives the SAML response; the Sign-on URL is where an SP-initiated login begins. The NameID maps the identity Entra sends to the matching account in the Toolkit. The Toolkit validates the signed assertion using the identity provider's public signing certificate.

## 7. I tested the authorised user — Amina Yusuf

I initiated the sign-in through the Toolkit's generated SP-initiated login URL and authenticated as Amina. The Microsoft Entra sign-in log for **DeepNode IT Support Portal - Lab** showed:

- Status: **Success**
- Authentication protocol: **SAML 2.0**
- Recorded event: 22 November 2026, 13:00:45 (local time shown in the portal)

![Amina's SAML Toolkit session](screenshots/14-amina-saml-toolkit-session-redacted.png)

*Figure 14. I captured the Toolkit session used during the Amina test. This is supporting application-side evidence; the Entra sign-in log below is the protocol evidence.*

![Microsoft Entra sign-in log showing SAML 2.0](screenshots/15-saml20-protocol-evidence-redacted.png)

*Figure 15. I inspected the sign-in event for the DeepNode application and verified that Microsoft Entra recorded the authentication protocol as SAML 2.0.*

![Successful DeepNode enterprise application sign-in](screenshots/16-successful-app-signin-status-redacted.png)

*Figure 16. I confirmed the successful sign-in status for the DeepNode enterprise application in Amina's sign-in logs.*

This is the strongest evidence in the lab that the SAML federation exchange completed for the assigned user. I kept the log's request IDs, tenant IDs, token identifiers and user principal name out of the repository screenshots.

## 8. I tested the unassigned user — Grace Bello

For the negative test, I temporarily unblocked Grace's sign-in so that she could reach the application-assignment check. Grace belonged to Finance-Users, which was not assigned to the DeepNode application, and she had no direct application assignment.

Microsoft Entra returned **`AADSTS50105`**. The message stated that the user was blocked because she was not a direct member of a group with access and did not have an individual assignment. This was the expected result for the least-privilege test.

![Grace denied application access with AADSTS50105](screenshots/17-unassigned-user-denied-aadsts50105-redacted.png)

*Figure 17. I tested the unassigned Finance user and captured the expected application-assignment denial. This demonstrated that tenant membership alone did not grant access to the DeepNode application.*

**Post-test cleanup completed:** After recording the expected `AADSTS50105` denial, I restored Grace's sign-in block in the Microsoft 365 admin centre. I reopened her account record and verified the status displayed **Sign-in blocked**. I redacted the email addresses shown in the user list and account details before adding the final confirmation screenshot as `18-grace-sign-in-blocked-after-negative-test-redacted.png`. This leaves the test identity unable to sign in after the negative-access test.

![Grace's sign-in block restored after the negative test](screenshots/18-grace-sign-in-blocked-after-negative-test-redacted.png)

*Figure 18. After recording the expected denial, I restored Grace's sign-in block and verified the account status. The screenshot is redacted before publication.*

## Results and validation

| Control or test | Result |
|---|---|
| Five P2-tenant test users created | Passed |
| P2 licences assigned to five employees | Passed |
| Five assigned-membership security groups created | Passed |
| Departmental group memberships configured | Passed; user confirmed all five matched the intended configuration |
| Global Administrator active assignments reviewed | Passed; three direct permanent assignments shown |
| Amina displayed no administrator access | Passed |
| IT-Support assigned to the enterprise application | Passed |
| Application assignment required | Passed; set to Yes |
| Amina SAML 2.0 sign-in | Passed; Entra log status Success and protocol SAML 2.0 |
| Grace unassigned-user test | Passed; Entra returned AADSTS50105 |
| Restore Grace to sign-in blocked after test | Passed; account overview confirmed **Sign-in blocked** after the test |
| Emergency-account phishing-resistant authentication and recovery test | Not part of this lab evidence |

## Lessons learned

- A directory account and an application entitlement are separate things.
- Group-based assignment is easier to manage than assigning every employee individually.
- Directory roles, application ownership, group membership and application assignment are different privilege surfaces.
- SAML authentication confirms the identity-provider/service-provider federation path; application assignment still determines whether the user is entitled to the application.
- A failed application attempt can be the expected result of a successful access-control policy. In this case, `AADSTS50105` was evidence that the assignment boundary worked.
- Sign-in logs should be read by application, status and authentication protocol. A successful **My Apps** event is not a substitute for the application's own SAML sign-in event.

## Evidence

The `screenshots/` directory contains redacted evidence for P2 user creation and licensing, group creation and membership, PIM role review, application assignment controls, SAML configuration, successful application sign-in, SAML 2.0 protocol identification, the AADSTS50105 denial and the restored sign-in block after testing.

I redacted tenant GUIDs, UPNs, administrator identifiers, application/object IDs, service-principal IDs, request/correlation IDs, unique token identifiers and browser authentication URLs before preparing the public evidence copies. In the final cleanup image, I also covered the test users' email addresses in the background list and the selected account's username.

## Next lab

**Lab 03 — External Identity Governance.** I will build on the group and application-assignment model by practising external collaboration, guest-user access and periodic access review. Conditional Access will remain a separate later lab in the repository roadmap.

---

**Author:** Emmanuel Chukwuemeka  
**Certification:** Microsoft Certified: Identity and Access Administrator Associate (SC-300)  
**Environment:** Dedicated Microsoft Entra ID P2 trial tenant, separate from the Lab 01 Free tenant
