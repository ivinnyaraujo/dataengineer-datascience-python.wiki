This guide explains how to provide internal and external users with access to reports and applications in Microsoft Fabric.

Access should be managed through Microsoft Entra ID security groups wherever possible.

> **Important:** The options available may vary depending on your organisation's security policies, tenant settings and administrator permissions.


## Before You Begin

Confirm that:

- You have permission to invite guest users or manage users in Microsoft Entra ID.
- You can manage membership of the relevant security groups.
- The appropriate Microsoft Fabric or Power BI tenant settings allow guest access.
- You know which reports, applications or data the user requires.
- Any required row-level security or application audience has been configured.

---

# 1. Add an Internal User

Internal users normally already have an account in the organisation's Microsoft Entra tenant.

1. Open the security group management page used by your organisation.
2. Find the security group associated with the required application, report or access level.
3. Review the group description to confirm that it provides the correct access.
4. Add the user to the security group.
5. Save the membership change.
6. Verify that any additional application audience or row-level security assignment has been completed.
7. Ask the user to test their access.

---

# 2. Add an External User

External users should normally be onboarded as guest users in the organisation's Microsoft Entra tenant.

The external user can sign in using their existing identity. A guest user record is created in the host tenant and can then be added to security groups or assigned access to applications.

## Step 1: Open Microsoft Entra ID

1. Sign in to the [Microsoft Entra admin centre](https://entra.microsoft.com).
2. Select **Entra ID**.
3. Under **Identity**, select **Users**.
4. Select **All users**.

## Image Placeholder

> **Image 2: Open the Users page**

---

## Step 2: Check Whether the User Already Exists

1. Search using the external user's full email address.
2. Review the search results to avoid creating a duplicate guest account.
3. If a matching user is found, check the **User type** and account status.

Follow the appropriate path:

- **User found:** Continue to #step-4-assign-access.
- **User not found:** Continue to #step-3-invite-the-external-user.

## Image Placeholder

> **Image 3: Search for an existing user**
>
> Show the search field containing a fictional email address, such as:
>
> `external.user@example.com`
>
> Do not include a real person's information.

---

## Step 3: Invite the External User

1. On the **All users** page, select **New user**.
2. Select **Invite external user**.
3. Enter the user's email address.
4. Enter the user's display name, if required.
5. Add an invitation message if appropriate.
6. Review the details.
7. Select **Invite**.

The external user should receive an invitation and sign in using their existing identity.

A separate internal organisation account is not normally required for a Microsoft Entra B2B guest user.

## Image Placeholder

> **Image 4: Invite an external user**
>
> Show a generic invitation form using fictional details:
>
> - **Email:** `external.user@example.com`
> - **Display name:** `External User`
> - **Invitation message:** `You have been invited to access a shared reporting application.`

---

## Step 4: Assign Access

After the guest account has been created or confirmed:

1. Open the appropriate Microsoft Entra security group.
2. Select **Members**.
3. Select **Add members**.
4. Search for the guest user.
5. Select the user.
6. Confirm the membership change.
7. If required, add the group or user to the relevant:
   - Microsoft Fabric workspace
   - Power BI application audience
   - Report permissions
   - Semantic model permissions
   - Row-level security role

## Image Placeholder

> **Image 5: Add the guest user to a security group**
>
> Show a generic group membership page with **Add members** highlighted.
>
> Use fictional group names such as:
>
> - `APP-Reporting-External-Viewers`
> - `APP-Reporting-Regional-Access`
> - `APP-Reporting-Administrators`

---

## Step 5: Verify the Invitation and Access

Before troubleshooting application access, confirm that:

- The guest account appears under **All users**.
- The external user has accepted the guest invitation.
- The account is enabled.
- The user belongs to the correct security group.
- The security group has access to the required Fabric or Power BI content.
- The user has been added to the appropriate application audience, if required.
- The user has been assigned to the correct row-level security role, if required.

---

## Step 6: Ask the User to Test Access

Provide the user with:

- The application or report link
- Basic sign-in instructions
- Information about possible terms-of-use prompts
- Information about possible multifactor authentication prompts
- A support contact
- A brief explanation of the access granted

---

# Access Confirmation Template

**Subject: Access to the reporting application**

Hi [User name],

Your access to the reporting application has now been approved and configured.

You can access the application using the link below:

[Insert application link]

When signing in for the first time, you may be asked to accept an invitation, review the organisation's terms of use or complete an identity verification step.

Once signed in, refer to the application's landing page or information section for guidance on using the available reports.

For access or data-related enquiries, please contact:

[Insert support team or email address]

Kind regards,  
[Application or Support Team]

---

# Troubleshooting

## User Cannot Find the Invitation

- Ask the user to check their junk or spam folder.
- Confirm that the invitation was sent to the correct email address.
- Check the guest account's invitation or redemption status.
- Resend the invitation if your organisation's process permits it.

---

## User Can Sign In but Cannot Open the Content

Verify that:

- Guest access is enabled in the Microsoft Fabric tenant settings.
- The user belongs to any security group associated with the relevant tenant setting.
- The user belongs to the correct application security group.
- The security group or user has access to the application, report or workspace.
- Required semantic model permissions have been assigned.
- The user belongs to the appropriate row-level security role.
- The content's capacity and licensing configuration supports the intended external access scenario.

---

## User Can Open the Report but Cannot See Data

Check:

- Row-level security membership
- Application audience membership
- Permissions on the underlying semantic model
- Whether the user is accessing the correct tenant
- Whether the user is opening the correct report or application
- Whether the intended data is available for that user's access level

---

## Changes Are Not Visible Immediately

- Ask the user to sign out and sign in again.
- Confirm that the user selected the correct account.
- Recheck the user's security group membership.
- Review the application, report and semantic model permissions.
- Follow your organisation's standard escalation process if access remains unavailable.

---

# Security and Governance Guidelines

- Apply least-privilege access.
- Add users only to the security groups required for their role.
- Avoid granting workspace access when application or report access is sufficient.
- Use separate groups for different applications, customers, regions or access levels where appropriate.
- Never include real user information in publicly shared screenshots.
- Review external access regularly.
- Remove access when it is no longer required.
- Follow your organisation's identity, security, privacy, data-sharing and offboarding policies.
- Use fictional names, email addresses and identifiers in training material.

---

# Creating Generic Images and Screenshots

To ensure screenshots do not contain an identifiable company footprint:

- Use a fictional tenant name, such as **Example Organisation**.
- Use fictional names, such as **Alex Taylor**.
- Use example email addresses, such as `external.user@example.com`.
- Use neutral security group names beginning with `APP-Reporting`.
- Crop out browser profiles, favourites and bookmarks.
- Remove tenant IDs, directory IDs and subscription IDs.
- Remove company logos and branded navigation.
- Blur or replace real names and email addresses.
- Use numbered callouts rather than organisation-specific annotations.
- Add the following note below each image:

> **Example only. Your environment may differ.**