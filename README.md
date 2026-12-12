# Microsoft Entra ID Lab
This repository covers basic user and group management, as well as the creation of a conditional access policy for the sake of Multi Factor Authentication in Microsoft Entra ID. Microsoft Entra ID is a cloud based Active Directory solution that allows an administrator to manage different aspects of an organization, mainly users, groups, and permissions.
This was built using a free trial of Microsoft Entra ID, with the main purpose of gaining hands on experience with cloud based active directory. While Entra ID is very widely used, there's a lot of businesses which have not adopted it, and could benefit from doing so.

# User and Group Creation
## Users
Three users have been created for the sake of testing. They are as follows:
- Daniel Mitchell (dmitchell)
- Sophia Bennett (sbennett)
- Ethan Carter (ecarter)

During creation of these users, I set it so that they would require a password change on first login, and to generate a secure password to ensure nobody but the desired user has access during initial setup.
<img src="screenshots/user-password-change.png">

When a user first logs in they will be prompted with this screen. The password they create will also have basic security requirements that Microsoft includes by default. You can't make the password something like "password123"
<img src="screenshots/user-password-prompt.png">

After creating all users, the users screen is now populated with our 3 test users.
<img src="screenshots/users-active.png">

## Groups and Roles
Groups in Entra exist to group users to allow for changes to effect multiple users at once, this is different from Roles. Roles are built-in groups that set permissions for users inside them. 

For this lab I have created a group called 'IT Department' which consists of myself as an Owner, and Daniel and Sophia as Members. Ethan has been excluded for something we'll be testing later. 

In Roles, myself, Daniel, and Sophia have been assigned the Global Administrator Role, allowing global access to nearly all settings in this domain. Ethan has been assigned the Helpdesk Administrator role, giving him the ability to reset passwords, monitor service health, and other Helpdesk tasks without giving him too much access.


This is the members page of the IT Department Group.
<img src="screenshots/group-it-department.png">

# Multi Factor Authentication Enforcement
The goal of this step is enforce Multi Factor Authentication for users in the IT Department group. When logging into Daniel or Sophia's accounts I should be prompted to set up MFA, while logging into Ethan's account should prompt this.

To accomplish this we'll create a conditional access policy. A conditional access policy targets users or a group of users and only allow access to certain resources if conditions are met. Among those condition is Requiring MFA.

It should be noted that Microsoft has security defaults which have to be disabled to create a policy which manages MFA. By default all accounts should require MFA, but didn't during initial setup with Daniel's account.

This is a screenshot of the policy settings before putting them into effect.
<img src="screenshots/mfa-require.png">

After applying this policy, Daniel is required to set up MFA.

<img src="screenshots/mfa-setup.png">

As Ethan is not part of the IT Department group, when logging into his account we were not prompted for MFA and sent straight to the homepage.
