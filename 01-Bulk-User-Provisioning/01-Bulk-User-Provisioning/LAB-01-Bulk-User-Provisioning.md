# Lab 01 — Bulk User Provisioning in Microsoft Entra ID Using CSV

## Overview

This lab demonstrates bulk creation of internal user identities in Microsoft Entra ID using the tenant-provided CSV template. The exercise uses a fictional organisation, *DeepNode Technologies*, to practise a repeatable onboarding task without using production employee records.

*Observed outcome:* Five test user accounts were imported. The subsequent Microsoft Entra *All users* view displayed eight accounts in total: three accounts that existed before the exercise plus the five newly created test users.

## Objectives

- Locate the Microsoft Entra bulk user creation workflow.
- Download and work with the tenant-provided CSV template.
- Populate identity, job and organisational attributes.
- Set the account-enabled field to `false` during initial provisioning.
- Upload the CSV and review the bulk operation submission.
- Verify that the new identities appear in the tenant.

## Lab environment

| Item | Lab configuration |
|---|---|
| Identity platform | Microsoft Entra ID |
| Tenant plan observed | Microsoft Entra Free |
| Administrator role used | Global Administrator |
| Provisioning method | Users → Bulk operations → Bulk create |
| User type | Member |
| Test users imported | 5 |
| Account-enabled value supplied in CSV | `false` for all five test users |

> *Privacy:* Screenshots in this repository have been redacted to hide sign-in identifiers, signed-in account details and existing account records. It is a secure practice to never publish tenant IDs, full tenant domains, administrator UPNs, initial passwords, access tokens, or unredacted administrative screenshots.

## Test identities

| Display name | Job title | Department |
|---|---|---|
| Amina Yusuf | IT Support Analyst | IT |
| Daniel Okafor | HR Coordinator | HR |
| Grace Bello | Finance Officer | Finance |
| Tunde Adeyemi | Project Manager | Project |
| Chika Nwosu | SharePoint Engineer | Project |

These job titles and departments are scenario data. They do not grant Microsoft Entra directory roles or application permissions.

## Procedure



### 1. Download and populate the tenant CSV template

1. Open **Users → Bulk operations → Bulk create**.
2. Download the CSV template offered by the tenant.
3. Preserve the template's version information, column headings and required structure.
4. Populate the template with the five test identities.
5. I used the tenant's verified `onmicrosoft.com` domain to construct each test user's user principal name (UPN).
6. Set **Account enabled** to `false` for each of the five records.
7. I used fictional placeholder values for contact and office fields.
8. I used unique temporary passwords for the lab accounts.
9. Save the completed file in the CSV format expected by the tenant template.

The tenant template included fields for display name, user principal name, initial password, account-enabled state, first and last name, job title, department, usage location and contact/location attributes.

**Security control:** The completed CSV contained initial passwords. It was not be committed to Git. The CSV is intentionally excluded from the git version control.

### 2. Upload the CSV

1. Return to **Users → Bulk operations → Bulk create**.
2. Upload the completed tenant-template CSV.
3. Confirm that the portal reports that the file uploaded successfully.

![Microsoft Entra bulk-create CSV file uploaded successfully; account details redacted](screenshots/01-csv-file-uploaded-redacted.png)

### 3. Submit the bulk operation

1. After the file upload succeeds, I submited the bulk-create operation.
2. Observed the success notification confirming that the bulk-create submission was successful.
3. Monitor the bulk operation result.

![Microsoft Entra bulk-create submission success notification; account details redacted](screenshots/02-bulk-create-submission-success-redacted.png)

### 4. Verify user creation

1. Navigate to **Users → All users**.
2. Refresh the list.
3. Confirm that the five test identities appear.
4. Compare the resulting user count with the pre-import count.

**Observed result:** The All users page displayed eight accounts after the import: three pre-existing accounts plus five newly created test users. The five newly created test identities were visible as **Member** users.

![Microsoft Entra All users page after import; UPNs and pre-existing account details redacted](screenshots/03-users-after-import-redacted.png)


## Security considerations

- I Kept initial passwords out of Git history and public documentation.
- I did not commit the completed import CSV.
- I kept the administrator account separate from ordinary test-user accounts.
- I Provisioned accounts disabled since accounts were created in bulk, hence further configuration is required before first sign-in.
- I Redacted tenant identifiers, full domains, email addresses, phone numbers and other sensitive details from screenshots.

## Lessons learned

- Bulk provisioning is a repeatable way to create multiple large number identities consistently.
- The tenant-provided CSV template should be treated as the source of truth for column names and formatting.
- A successful import and a secure account configuration are separate validation tasks.
- Initial passwords and sensitive identity data must be protected from source control.

## Next lab

**Lab 02 — Security Groups and Least Privilege**

The next exercise will create assigned security groups, add the appropriate test users, and distinguish group membership, directory roles and resource permissions.

---

**Author:** Emmanuel Chukwuemeka  
**Certification:** Microsoft Certified: Identity and Access Administrator Associate (SC-300)  
**Environment:** Dedicated Microsoft Entra ID test tenant
