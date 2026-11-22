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
