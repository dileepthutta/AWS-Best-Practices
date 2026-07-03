# AWS IAM Secure Company Setup

## Overview

This project demonstrates how to configure AWS Identity and Access Management (IAM) following AWS security best practices. The objective is to simulate a company's IAM structure by organizing users into groups, assigning permissions using AWS managed policies, implementing a custom policy, and enabling Multi-Factor Authentication (MFA) for administrative access.

The setup follows the principle of least privilege, ensuring each user receives only the permissions required for their role.

---

## Project Architecture

```
Root User
│
├── Admins
│   ├── Policy: AdministratorAccess
│   └── MFA Enabled
│
├── Developers
│   └── Policy: AmazonEC2FullAccess
│
└── Testers
    └── Policy: AmazonEC2ReadOnlyAccess
```

---

## Objectives

- Create IAM groups for different teams.
- Create IAM users.
- Assign users to appropriate groups.
- Attach AWS managed policies.
- Create and attach a custom IAM policy.
- Enable MFA for administrative users.
- Verify permissions by testing access for each role.

---

## IAM Groups

| Group | Permission |
|--------|------------|
| Admins | AdministratorAccess |
| Developers | AmazonEC2FullAccess |
| Testers | AmazonEC2ReadOnlyAccess |

See the group creation screenshots:

- [Groups Created](./screenshots/groups-created.png)
- [Admins](./screenshots/admin-policy.png)
- [Developers](./screenshots/developer-policy.png)
- [Testers](./screenshots/testers-policy.png/)

---

## IAM Users

Users were created for each department and added to their respective IAM groups.

The group memberships ensure that permissions are inherited through the assigned policies rather than being attached directly to individual users.

---

## Policies Used

### AWS Managed Policies

| Group | Policy |
|--------|--------|
| Admins | AdministratorAccess |
| Developers | AmazonEC2FullAccess |
| Testers | AmazonEC2ReadOnlyAccess |


---

## Custom IAM Policy

A custom IAM policy was also created to demonstrate how organizations can provide permissions  to specific business requirements instead of relying solely on AWS managed policies.

Documentation:

- [Custom Policy](./policies/custom-policy.json/)

---

## Multi-Factor Authentication (MFA)

To improve account security, MFA was enabled for the administrator account.

---


### Admin

- Full administrative access
- Can create and manage AWS resources
- Can manage IAM users, groups, and policies

### Developer

- Full access to Amazon EC2
- Cannot manage IAM resources
- Cannot access services outside the granted permissions

### Tester

- Read-only access to Amazon EC2
- Can view EC2 resources
- Cannot create, modify, or delete resources

---

## AWS Best Practices Followed

- Used IAM groups to simplify permission management.
- Followed the Principle of Least Privilege.
- Attached permissions through groups instead of directly to users.
- Used AWS managed policies where appropriate.
- Created a custom policy for specific access requirements.
- Enabled MFA for privileged accounts.
- Avoided using the root account for daily administrative tasks.

---

## Learning Outcomes

By completing this project, I gained practical experience with:

- AWS IAM user management
- IAM groups and permission inheritance
- AWS managed policies
- Creating custom IAM policies
- Implementing MFA
- Testing and validating IAM permissions
- Applying AWS security best practices

---

## Author

**Dileep**

This project was completed as part of hands-on AWS IAM practice to strengthen cloud security and identity management skills.