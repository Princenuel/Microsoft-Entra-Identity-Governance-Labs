# Evidence redaction manifest

I prepared public-share copies of the screenshots. Where present, I covered tenant GUIDs, full UPNs, the administrator's personal identity, object/application identifiers, service-principal identifiers, token identifiers, request/correlation IDs and browser authentication request URLs. I did not place password-bearing CSVs, passwords, private keys or SAML request/response payloads in the package.

The Lab 01 screenshots were taken from the previously prepared redacted evidence pack. Lab 02 screenshot redactions are listed below by filename:

- `01-p2-test-users-created-redacted.png` — UPN column and administrator display name covered.
- `02-p2-licences-assigned-redacted.png` — partial sign-in identifiers behind the licence pane covered.
- `06-pim-global-administrator-assignments-redacted.png` — user principal names and administrator identity covered.
- `07-amina-group-and-no-admin-role-redacted.png` — Amina's UPN and background account identifiers covered.
- `08-enterprise-app-assignment-required-redacted.png` — user access URL, application ID and object ID covered.
- `11-saml-basic-configuration-redacted.png` — Toolkit connection identifier covered.
- `12-saml-nameid-claim-redacted.png` — signed-in administrator identity covered.
- `13-saml-raw-certificate-registered-redacted.png` — tenant GUIDs and Toolkit user identity covered.
- `14-amina-saml-toolkit-session-redacted.png` — Toolkit session UPN covered.
- `15-successful-saml20-signin-log-redacted.png` — tenant, service-principal and token identifiers covered.
- `16-unassigned-user-denied-aadsts50105-redacted.png` — browser request URL, user UPN, application GUID, request ID and correlation ID covered.

The remaining screenshots in the Lab 02 folder show only synthetic display names, group names, configuration labels and non-secret control states. I still recommend a final visual review before making the repository public.

- `18-grace-sign-in-blocked-after-negative-test-redacted.png` — covered all visible UPN/email values in the background user list and the selected account's username in the details pane; retained the display name, Finance-Users membership, absence of administrator access and the **Sign-in blocked** status as the evidence relevant to this step.

## Lab 03 — External identity governance

The Lab 03 screenshots were prepared as public-share JPEG copies. Redactions include the following:

- 01-external-collaboration-controls-redacted.jpg — signed-in administrator identity covered; guest-access, invitation and external-user leave settings retained.
- 02-external-partners-group-created-redacted.jpg — signed-in administrator identity covered; group type, name and assigned membership retained.
- 03-b2b-guest-invitation-submitted-redacted.jpg — invitee email, CC recipient, tenant-specific redirect URL and administrator identity covered.
- 04-b2b-guest-invitation-accepted-redacted.jpg — guest UPN, object ID and administrator identity covered; Guest type and Accepted invitation state retained.
- 05-external-partners-direct-membership-redacted.jpg — guest email, object ID and administrator identity covered; group membership and Guest type retained.
- 06-guest-my-apps-before-assignment-redacted.jpg — guest email covered; empty application dashboard retained.
- 07-external-partners-application-assignment-redacted.jpg — group names and application roles retained; no personal identifiers requiring masking were visible.
- 08-guest-my-apps-after-assignment-redacted.jpg — guest email covered; designated application tile retained.
- 09-default-member-nameid-mapping-redacted.jpg — signed-in administrator identity covered; internal member UPN mapping retained.
- 10-guest-conditional-nameid-mapping-redacted.jpg — signed-in administrator identity covered; External guests condition, scoped partner group and user.mail source retained.
- 11-guest-saml-toolkit-connection-redacted.jpg — Toolkit guest email and connection identifier in the generated endpoints covered.
- 12-guest-acs-reply-url-registered-redacted.jpg — administrator identity and generated connection identifiers/index values covered.
- 13-internal-member-saml-session-redacted.jpg — Amina's UPN, object ID, signed-in administrator identity and Toolkit greeting identity covered; Member type and Toolkit page retained.
- 14-guest-successful-signin-list-redacted.jpg — guest UPN, request IDs, IP addresses and administrator identity covered; target application and Success status retained.
- 15-guest-signin-success-details-redacted.jpg — request/correlation IDs, guest UPN, user ID and background request IDs covered; Success status retained.
- 16-guest-b2b-collaboration-details-redacted.jpg — guest UPN, user/session IDs, tenant IDs, application/resource IDs and background request IDs covered; Guest, B2B collaboration and application name retained.
- 17-guest-saml20-protocol-details-redacted.jpg — service-principal IDs, token identifier and background request IDs covered; SAML 2.0 protocol retained.

The display names David Consultant and Amina Yusuf are synthetic lab identities. The screenshots do not contain credentials, private keys or raw SAML request/response payloads. A final visual review is still recommended before any public release.