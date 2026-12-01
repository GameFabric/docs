# Editing Permissions

## Overview

GameFabric uses RBAC (Role-Based Access Control) to manage who can access specific features and resources within your GameFabric installation.
This is achieved by defining a role — a set of **permissions** — and assigning it to groups of users.
To edit permissions, navigate to the **Access Management** section in the GameFabric UI and select the **Users**, **Groups**, or **Roles** page.

::: tip New users
For information on how users sign in and how to add new team members, see [Getting Access](/multiplayer-servers/authentication/getting-access).
:::

## Group

A group is a collection of users that can be assigned to roles.
Existing groups are listed on the **Groups** page of the GameFabric UI.
From here, you can view all groups, create new ones with **Add Group**, or edit existing groups.
System groups, such as those starting with `default:`, can be edited and cloned, but not deleted. Roles that a system group gets from the installation itself can't be removed.
![groups-overview.png](images/permissions/groups-overview.png)

### Assign roles to a group

To add roles to a group, open the ⋮ menu next to the group and select **Edit**.
This opens the **Edit group** drawer.
Select the roles you want to assign in the **Roles** field, then click **Save Changes**.
![add-role-to-group.png](images/permissions/add-role-to-group.png)

### Assign user to a group

In the **Edit group** drawer, enter the email address the user signs in with in the **Members** field.
Press Enter or click the **+** button to add the user, then click **Save Changes**.
![add-user-to-group.png](images/permissions/add-user-to-group.png)

#### Unassign user from a group

To remove a user, click the **X** icon on their email address in the **Members** field. Then click **Save Changes**.
![remove-user-from-group.png](images/permissions/remove-user-from-group.png)

## User

A user is an individual account that can be assigned to groups.
Users are managed on the **Users** page of the GameFabric UI.
To edit a user, open the ⋮ menu next to their email address and select **Edit groups**.
In the **Edit user** drawer, select the groups to which the user should belong in the **Groups** field.
Click **Save changes** to apply your changes.

::: warning User access requirements

Keep the following requirements in mind when managing Users:

- A User must be assigned to at least one Group to sign in to GameFabric.
- Users not in any Group receive a **403 Forbidden** error when attempting to log in.
- You cannot add Users directly — add them by assigning them to at least one Group.
- Only Users assigned to a Group are shown in the Users list.
- For proper offboarding, remove the User from all Groups.

:::

![add-groups-to-user.png](images/permissions/add-groups-to-user.png)

::: info
To set up a Third-Party OIDC Provider, refer to the [Setup Third-Party OAuth Integration](setup-third-party-oauth) section.
:::

## Role

A role is a collection of permissions that can be assigned to groups.
To edit roles, navigate to the **Access Management** section in the GameFabric UI and select the **Roles** page.
To open a role, use the ⋮ menu next to it. Custom roles offer **Edit**, **Duplicate** and **Delete Role**. System roles, such as those starting with `default:`, are read-only: they offer **View** and **Duplicate**, and can't be deleted. To change a system role's permissions, duplicate it and edit the copy.
![roles-overview.png](images/permissions/roles-overview.png)

Each role has a set of permissions that define the actions available to users or groups assigned to that role.
The resources listed under **Permissions** correspond to the REST API and are organized in groups. Use **Search resource...** to find a resource.
To grant a role permission to a resource, select an access level: **No access**, **Read**, **Manage**, or **Full**.
**Read** allows `GET` requests, **Manage** adds `POST`, `PUT`, and `PATCH`, and **Full** adds `DELETE`, `PUSH`, and `PULL`.
To set individual HTTP methods instead, turn on the **HTTP methods** switch and tick the method checkboxes.
Click **Save changes** to apply your changes.
![edit-role.png](images/permissions/edit-role.png)

Resources can be environment-specific, meaning that a role only has access in the specified environment.
To edit environment-based permissions, click **Advanced** next to the resource.
This shows the access per environment, where **Select all** sets all methods for an environment at once.
![edit-role-env-based.png](images/permissions/edit-role-env-based.png)

## Help Center

Access to the [GameFabric Help Center](/multiplayer-servers/getting-started/glossary#gamefabric-help-center) is controlled through RBAC. Users must have the `helpcenter` permission to access the Help Center link in the GameFabric UI.

By default, this permission is included in the `default:help-center` role, and the `default:help-center` group is bound to that role. A user has access to the Help Center if one of the following is true:

- Is a member of the `default:help-center` group.
- Is in a group that is bound to the `default:help-center` role.
- Is in a group bound to any role that includes the `helpcenter` permission.

## Service Account

For the management of Service Accounts, refer to the [Service Accounts](/multiplayer-servers/authentication/service-accounts) section.
