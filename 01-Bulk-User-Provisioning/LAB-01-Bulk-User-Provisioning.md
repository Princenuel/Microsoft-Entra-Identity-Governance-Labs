# Lab 01 — Bulk User Provisioning in Microsoft Entra ID Using CSV

## Overview

I used a dedicated Microsoft Entra ID Free test tenant to practise bulk creation of internal identities with the tenant-provided CSV template. I used the fictional organisation **DeepNode Technologies** and five synthetic employee records so that no production employee data was involved.

**Observed outcome:** I submitted five new user records successfully. The All users page showed eight accounts after the operation: the three accounts that existed before the exercise plus the five test identities.

## Objectives

In this lab, I practised how to:

- Locate the Microsoft Entra bulk user creation workflow.
- Download and preserve the tenant-provided CSV structure.
- Populate identity, job-title, department and location attributes.
- Set the `accountEnabled` field to `false` in the import file.
- Submit the bulk operation and review its result.
- Verify that the new identities appeared in the tenant.

## Lab environment

| Item | Configuration |
|---|---|
| Identity platform | Microsoft Entra ID |
| Tenant plan | Microsoft Entra ID Free |
| Administrator role | Global Administrator |
| Provisioning method | Users → Bulk operations → Bulk create |
| User type | Member |
| Test identities imported | 5 |
| `accountEnabled` supplied in CSV | `false` for all five records |

> **Tenant boundary:** This first lab was completed in my original Entra Free test tenant. Lab 02 was later built in a separate Entra ID P2 trial tenant. The two tenants are independent; the P2 licence does not transfer between them.

## Synthetic test identities

| Display name | Job title | Department |
|---|---|---|
| Amina Yusuf | IT Support Analyst | IT |
| Daniel Okafor | HR Coordinator | HR |
| Grace Bello | Finance Officer | Finance |
| Tunde Adeyemi | Project Manager | Project |
| Chika Nwosu | SharePoint Engineer | Project |

These names, job titles and departments are fictional scenario data. They do not, by themselves, confer directory roles or application permissions.

## Implementation

### 1. I reviewed the existing user inventory

I opened **Entra ID → Users → All users** and reviewed the three accounts already present. I retained those accounts and excluded them from the new-user CSV to avoid duplicate identities.

### 2. I downloaded the tenant CSV template

I opened **Users → Bulk operations → Bulk create** and downloaded the CSV template supplied by the tenant. I preserved its column headings and required structure rather than creating a custom import schema.

### 3. I populated the five test records

I completed the required display-name, UPN, password, first-name, last-name, job-title and department fields. I also populated the optional location and contact fields with clearly fictional lab values.

I set **Account enabled** to `false` on all five CSV records. This was the initial provisioning state supplied to the bulk-import workflow; the CSV setting is distinct from a later, independent verification of each account's sign-in status.

**Credential handling:** The import file contained initial passwords. I kept that file out of the repository and did not include passwords or credential-bearing CSVs in the evidence pack.

### 4. I uploaded and submitted the CSV

I returned to **Users → Bulk operations → Bulk create** and uploaded the completed CSV. I reviewed the upload confirmation before submitting the bulk operation.

![Bulk-create CSV uploaded successfully](screenshots/01-csv-upload-stage-redacted.png)

*Figure 1. I uploaded the completed CSV through the Microsoft Entra bulk-create workflow. The password-bearing CSV is not included in this repository.*

I then submitted the bulk operation and checked the operation result before refreshing the All users view.

![Bulk user creation submission succeeded](screenshots/02-bulk-create-submission-success-redacted.png)

*Figure 2. I verified that Microsoft Entra accepted the bulk-create submission before checking the resulting user inventory.*

### 5. I verified the resulting user inventory

After refreshing **All users**, I observed eight accounts in total: three pre-existing accounts and five newly created test users. The evidence also shows the new users as Member accounts.

![All users after the bulk import](screenshots/03-users-after-import-redacted.png)

*Figure 3. I checked the All users inventory after the import and confirmed that the five test identities had been added to the three accounts that were already present.*

## Results and validation

| Validation | Result |
|---|---|
| CSV upload accepted | Passed |
| Bulk-create submission accepted | Passed |
| Five test identities visible after import | Passed |
| All users total increased from 3 to 8 | Passed |
| New identities displayed as Member users | Passed |
| `accountEnabled=false` supplied for all five CSV rows | Configured in the import file |
| Each account's post-import sign-in state independently verified | Not claimed by this evidence set |

The post-import user-list screenshot verifies that the accounts exist. It does not, by itself, prove that every account remained disabled after provisioning. I keep that distinction explicit in the lab record.

## Security controls and lessons learned

- I used a dedicated test tenant and synthetic employee records.
- I supplied `accountEnabled=false` during initial provisioning so the accounts were not intended to be immediately usable.
- I kept the password-bearing CSV out of Git and public documentation.
- I treated user creation, group membership, directory-role assignment and resource access as separate administrative tasks.
- I redacted screenshots to avoid revealing tenant identifiers, UPNs, administrator details and other sign-in information.
- I verified the resulting user count rather than treating the upload-success notification as proof that all records were visible.

## Evidence

The `screenshots/` directory contains redacted evidence for the CSV upload stage, successful bulk-create submission and post-import user inventory.

## Next lab

**Lab 02 — Security Groups and Least Privilege.** I use a separate Entra ID P2 trial tenant to organise users into departmental security groups and demonstrate application-level assignment and federated sign-in.

---

**Author:** Emmanuel Chukwuemeka  
**Certification:** Microsoft Certified: Identity and Access Administrator Associate (SC-300)  
**Environment:** Dedicated Microsoft Entra ID Free test tenant
