# Ticket 002: User account tasks in Microsoft Entra ID

**Type:** Simulated lab ticket
**User:** Sam Test (fictitious)
**Platform:** Microsoft Entra ID Free (personal test tenant)
**Date:** 31 December 2026

## Scenario

Repeat the account tasks from [Ticket 001](001-account-tasks.md) in the cloud.

## Actions

### 1. Create the user
![User created](../screenshots/002/01-user-created.png)

### 2. Create the IT Support group and add the user
![Group membership](../screenshots/002/02-group-membership.png)

### 3. Reset the password
![Password reset](../screenshots/002/03-password-reset.png)

The temporary password was exposed in a screenshot, so I reset it a second time and did not publish that image.

### 4. Disable the account
![Account disabled](../screenshots/002/04-account-disabled.png)

### 5. Re-enable the account
![Account enabled](../screenshots/002/05-account-enabled.png)

### 6. Check the audit log
![Audit log](../screenshots/002/06-audit-log.png)

## Compared with on-premises Active Directory

| Area | Active Directory (Ticket 001) | Entra ID (this ticket) |
|---|---|---|
| Runs on | My own domain controller | Microsoft's cloud |
| Managed in | Active Directory Users and Computers | Azure portal |
| Organisation | Staff organisational unit | No organisational units used |

## Result

All changes showed as successful in the audit log. Sign-in as the test user has not been tested.
