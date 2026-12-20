# Lab 03 — External Identity Governance: B2B Guest Onboarding and Application Access

## Overview

In this lab, I practised onboarding an external business partner into Microsoft Entra ID as a B2B guest and controlling which enterprise application the guest could access. My test scenario uses a fictional partner account, **David Consultant**, and the **External-Partners** security group.

The business requirement was that an external guest must not receive broad access to company applications simply because the guest account exists in the directory. Access should be granted only to the specific enterprise applications designated for that guest or their approved partner group.

I also configured conditional SAML NameID mapping so that internal members and external guests could use different identity attributes when authenticating to the same sample service provider.

**Current milestone:** Guest invitation, group membership, application assignment, conditional NameID mapping and successful guest SAML sign-in were validated. Guest lifecycle controls such as access reviews, expiry and offboarding are still outstanding, so this lab remains **In progress**.

## Lab environment

| Item | Configuration |
|---|---|
| Identity platform | Microsoft Entra ID P2 test tenant |
| Tenant relationship | Same P2 tenant used for the preceding application-assignment and SAML exercise |
| External identity type | B2B collaboration guest |
| Guest test account | David Consultant (fictional) |
| Partner group | External-Partners |
| Group type | Security |
| Membership type | Assigned |
| Enterprise application | DeepNode IT Support Portal - Lab (SAML Toolkit sample) |
| Application assignment | Required |
| Federation protocol validated | SAML 2.0 |

The SAML Toolkit is a sample application used for practice, not a production service.

## 1. I restricted default guest directory access

I opened **External Identities → External collaboration settings** and selected the most restrictive guest directory-access option: guest access is restricted to properties and memberships of the guest's own directory objects.

I also limited guest invitations to users assigned to specific administrator roles and disabled guest self-service sign-up through user flows. I left the setting that allows external users to remove themselves from the organisation enabled.

![External collaboration settings](screenshots/01-external-collaboration-controls-redacted.jpg)

*Figure 1. I applied restrictive guest directory visibility and limited who can invite new guests. Personal administrator details are redacted.*

**Why I took this step:** Guest directory visibility and application permissions are separate controls. Restricting what a guest can browse in the directory reduces unnecessary exposure, but it does not by itself decide which enterprise applications the guest can use. I manage application entitlement separately in each enterprise application's assignment settings.

**Policy note:** The collaboration-domain option in this test tenant was left at “Allow invitations to be sent to any domain”. For a production deployment, I would review the organisation's partner-domain policy and use an allowlist or denylist where appropriate. Cross-tenant access settings must also be considered.

## 2. I created a dedicated External-Partners security group

I created **External-Partners** as a Security group with **Assigned** membership. I used the description “COMPANY PARTNERS LIVE HERE” to make the group's purpose clear to administrators.

![External-Partners security group creation](screenshots/02-external-partners-group-created-redacted.jpg)

*Figure 2. I created a dedicated assigned-membership security group for approved external partners.*

**Why I took this step:** A dedicated partner group gives administrators one place to manage which external identities qualify for partner resources. Assigned membership keeps membership changes explicit rather than relying on dynamic or nested-group behaviour.

## 3. I invited the external partner

I used the Entra **Invite external user** workflow to invite the fictional partner account as **David Consultant**. I reviewed the invitation details before submitting the invitation. Email addresses, copied recipients and tenant-specific redirect details are hidden in the public screenshot.

![B2B guest invitation submitted](screenshots/03-b2b-guest-invitation-submitted-redacted.jpg)

*Figure 3. I reviewed and submitted the B2B guest invitation. Invitee and recipient addresses are redacted.*

After the invitation was redeemed, I checked David's profile. Entra identified the account as a **Guest**, and the B2B invitation state showed **Accepted**.

![B2B guest invitation accepted](screenshots/04-b2b-guest-invitation-accepted-redacted.jpg)

*Figure 4. I verified that the guest invitation had been accepted and that the directory account was classified as Guest.*

**Why I took this step:** Creating the guest object and redeeming the invitation are distinct stages. The invitation acceptance confirms that the external user completed the redemption process; it does not automatically grant access to every application in the tenant.

## 4. I added David to External-Partners

I opened **External-Partners → Members** and added David as a direct member. I checked the membership list to confirm the account appeared as a Guest user.

![External-Partners direct membership](screenshots/05-external-partners-direct-membership-redacted.jpg)

*Figure 5. I verified David's direct membership in External-Partners while retaining the Guest user type.*

**Why I took this step:** Group membership becomes the basis for the application's group-based assignment. It also makes later reviews and removal easier: administrators can review the partner group rather than relying on scattered individual assignments.

## 5. I checked the guest's My Apps view before assigning the application

Before assigning the target application, I signed in to the My Apps portal as the guest and checked the Apps dashboard. It showed no applications available to the guest.

![Guest My Apps before application assignment](screenshots/06-guest-my-apps-before-assignment-redacted.jpg)

*Figure 6. Before the application assignment, the guest's My Apps dashboard showed no assigned application tiles.*

**Why I took this step:** This gave me a baseline. A guest account being present in the directory is not the same as having an application entitlement.

## 6. I assigned the partner group to the designated enterprise application

In **DeepNode IT Support Portal - Lab → Users and groups**, I assigned the **External-Partners** group. The application was also assigned to **IT-Support** for the internal-user scenario. Both group assignments used the application's default access role.

![External-Partners and IT-Support assigned to the enterprise application](screenshots/07-external-partners-application-assignment-redacted.jpg)

*Figure 7. I assigned the approved partner group to the designated enterprise application alongside the internal IT-Support group.*

I confirmed that the enterprise application's **Assignment required** property was enabled in the preceding application-configuration work. This means users must have an individual assignment or qualify through an assigned group before they can access this application.

After the group assignment, I signed in to My Apps as David again. The DeepNode IT Support Portal tile was now visible.

![DeepNode application visible in the guest's My Apps dashboard](screenshots/08-guest-my-apps-after-assignment-redacted.jpg)

*Figure 8. After assigning External-Partners, the designated application appeared in the guest's My Apps dashboard.*

**Important distinction:** This is an application-specific access boundary, not a tenant-wide switch that automatically protects every application. Each enterprise application that should be restricted to designated guests must have its own assignment requirement and approved user/group assignments. The My Apps tile demonstrates visibility after assignment; the sign-in logs later in this lab provide the authentication evidence.

## 7. I reviewed the default NameID mapping for internal members

The existing SAML NameID claim used the **Email address** format and the internal user's `user.userprincipalname` attribute as its source.

![Default member NameID mapping](screenshots/09-default-member-nameid-mapping-redacted.jpg)

*Figure 9. I retained the UPN-based NameID source for internal member accounts.*

**Why I retained this mapping:** An internal member's user principal name is the sign-in identifier used for the test account in this tenant. Changing the default mapping to accommodate a guest could disrupt the working internal-user sign-in.

## 8. I added conditional NameID mapping for external guests

The guest account's Entra UPN contains the external-identity `#EXT#` format. That value is not the same as the external email address David used to register in the SAML Toolkit. The Toolkit matches its local user by the email-style NameID, so I needed a guest-specific source attribute.

I added a claim condition for:
- **User type:** External guests
- **Scoped group:** External-Partners
- **Source:** Attribute
- **Value:** `user.mail`
- **NameID format:** Email address

![Conditional NameID mapping for external guests](screenshots/10-guest-conditional-nameid-mapping-redacted.jpg)

*Figure 10. I scoped the guest-specific NameID mapping to external guests in External-Partners and used the guest's mail attribute.*

**Why this matters:** The internal mapping remains `user.userprincipalname`, while guests in the approved partner group use `user.mail`. This allows one enterprise application to issue the appropriate NameID for each identity type without changing the working member mapping. It also means the guest's mail attribute must be populated accurately; a missing or incorrect mail value can cause the service provider's account match to fail.

## 9. I created the guest's SAML Toolkit connection

I registered the matching guest identity in the SAML Toolkit and created a separate SAML configuration for that Toolkit account. The Toolkit generated a guest-specific SP-initiated sign-on endpoint and Assertion Consumer Service (ACS) endpoint. The account name and connection number are redacted.

![Guest SAML Toolkit connection](screenshots/11-guest-saml-toolkit-connection-redacted.jpg)

*Figure 11. I created a separate Toolkit SAML connection for the external guest and noted its generated sign-on and ACS endpoints.*

I then added the guest connection's ACS Reply URL and Sign-on URL to the Microsoft Entra enterprise application's Basic SAML Configuration. The service-provider Entity ID remained the Toolkit's identifier; the additional reply URL allowed Entra to return the guest connection's SAML response to the correct endpoint.

![Guest ACS and sign-on URL registered in Entra](screenshots/12-guest-acs-reply-url-registered-redacted.jpg)

*Figure 12. I registered the guest connection's Reply (ACS) URL and SP-initiated sign-on URL in Entra. Connection identifiers are redacted.*

**Why these values matter:** The Entity ID identifies the service provider. The ACS URL is the endpoint that receives the SAML response. The Sign-on URL is the starting point for a service-provider-initiated sign-in. The reply URL must match an endpoint registered in Entra or the SAML response may be rejected.

## 10. I revalidated the internal member path

I performed a fresh sign-in as Amina Yusuf after applying the conditional NameID mapping. Her directory profile identified her as a **Member**, and the SAML Toolkit home page loaded under her internal identity.

![Internal member profile and fresh Toolkit session](screenshots/13-internal-member-saml-session-redacted.jpg)

*Figure 13. I confirmed the internal account remained a Member and could reach the Toolkit after a fresh sign-in. User identifiers are redacted.*

The detailed Entra sign-in log for Amina's successful DeepNode SAML sign-in was captured in Lab 02. The Azure Portal events visible in some later troubleshooting screenshots are not treated as the target application's SAML sign-in evidence.

## 11. I validated David's guest sign-in in Entra sign-in logs

I filtered **Entra ID → Monitoring & health → Sign-in logs** for the DeepNode IT Support Portal application. The guest sign-in event list showed successful interactive sign-ins for the application.

![Successful DeepNode guest sign-in events](screenshots/14-guest-successful-signin-list-redacted.jpg)

*Figure 14. I filtered for the DeepNode application and confirmed successful guest sign-in events. Usernames, request identifiers and IP addresses are redacted.*

I opened the event details and confirmed the sign-in status was **Success**.

![Guest sign-in event showing Success](screenshots/15-guest-signin-success-details-redacted.jpg)

*Figure 15. I inspected the event details and confirmed that Entra recorded the target application sign-in as successful.*

The event details also showed:
- **User type:** Guest
- **Cross-tenant access type:** B2B collaboration
- **Application:** DeepNode IT Support Portal - Lab

![Guest and B2B collaboration details](screenshots/16-guest-b2b-collaboration-details-redacted.jpg)

*Figure 16. I verified that the successful sign-in belonged to a Guest account using B2B collaboration for the DeepNode application.*

Finally, I checked the authentication protocol field and confirmed **SAML 2.0**.

![Guest sign-in protocol showing SAML 2.0](screenshots/17-guest-saml20-protocol-details-redacted.jpg)

*Figure 17. I confirmed that the target application's successful guest sign-in used the SAML 2.0 protocol.*

**Why I checked all these fields:** A visible My Apps tile is evidence of assignment and app discovery, not proof of a completed authentication. The target application's sign-in event ties together the user type, B2B context, application, successful status and SAML protocol.

## Results and validation

| Validation | Result |
|---|---|
| Guest directory access restricted to own directory objects | Configured |
| Guest invitations limited to designated administrator roles | Configured |
| Guest self-service sign-up disabled | Configured |
| External-Partners security group created | Completed |
| David invited and invitation accepted | Completed |
| David added as a direct partner-group member | Completed |
| DeepNode assigned to External-Partners | Completed |
| Guest My Apps tile visible after assignment | Verified |
| Member NameID source retained as `user.userprincipalname` | Verified |
| Guest NameID condition uses `user.mail` for External-Partners | Configured |
| David's target-app sign-in status | Success |
| David's user type and cross-tenant context | Guest / B2B collaboration |
| David's target-app authentication protocol | SAML 2.0 |
| Fresh internal member sign-in revalidated | Successful |

## Lessons learned and security considerations

- Guest directory visibility and enterprise application entitlement are separate controls.
- A B2B guest object and an accepted invitation do not automatically grant access to enterprise applications.
- Assigned security groups provide a manageable way to grant application access to a defined partner population.
- The `#EXT#` suffix in a guest UPN can make it unsuitable as the NameID when the service provider expects the guest's original email address.
- Conditional NameID mapping can preserve the internal member's UPN mapping while sending `user.mail` for approved external guests.
- An application tile in My Apps proves visibility after assignment, while the target application's sign-in log is the stronger evidence of authentication.
- The collaboration-domain setting in this lab still allows invitations from any domain. A production design should align domain restrictions and cross-tenant access settings with the organisation's partner policy.
- This sample Toolkit exercise does not replace production design reviews, Conditional Access policy testing or a full guest-lifecycle process.

## Remaining work before Lab 03 can be marked complete

The onboarding and sign-in milestone is validated. I still need to practise and document the lifecycle controls:

1. Configure and run an access review for the external partner group or guest access, where licensing and tenant configuration permit.
2. Review guest account expiry and sponsor/owner accountability.
3. Remove the guest from the partner group or designated application, revoke sessions where appropriate, and verify that the guest can no longer access the application.
4. Complete the guest offboarding test and record the resulting audit/sign-in evidence.
5. Revisit the invitation-domain policy and document the intended production allowlist/denylist approach.

## Next lab

**Lab 04 — Authentication and Conditional Access.** I will keep this as a separate exercise after completing the guest lifecycle and offboarding validation in Lab 03.

---

**Author:** Emmanuel Chukwuemeka  
**Certification:** Microsoft Certified: Identity and Access Administrator Associate (SC-300)  
**Environment:** Dedicated Microsoft Entra ID P2 trial tenant