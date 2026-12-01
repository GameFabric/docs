# Service Accounts

Service Accounts are required to push images and interact with the GameFabric REST API.

## Managing Service Accounts

To manage Service Accounts, navigate to the **Access Management** section of the UI, and select the **Service Accounts** page.

![RBAC_Groups_Users.png](images/authentication/RBAC_Groups_Users.png)

Click the **Add Service Account** button at the top right of the page.

![RBAC_Service_Accounts_Name.png](images/authentication/RBAC_Service_Accounts_Name.png)

In the **Create service account** drawer, enter a **Name** and select one or more **Groups**. The name becomes the client ID and can't be changed later.
The Service Account gets its permissions from the roles of the selected groups. To use a Service Account for pushing container images, select the `default:image-providers` group.

Click **Create & show credentials**. The account is created and a password is generated.
Make sure to copy this password, as it is not shown again.

![RBAC_Service_Accounts_Password.png](images/authentication/RBAC_Service_Accounts_Password.png)

To change the groups of an existing Service Account, open the ⋮ menu in its row and select **Edit**. Update the **Groups** field, for example to add `default:image-providers`, then click **Save changes**.

![RBAC_Groups_Image_Providers.png](images/authentication/RBAC_Groups_Image_Providers.png)

If you lose the password for a Service Account, open the ⋮ menu in its row and select **Regenerate password…**. Confirm with **Regenerate password**, then copy the new password.

![RBAC_Service_Accounts_Regen_Password.png](images/authentication/RBAC_Service_Accounts_Regen_Password.png)

## Pushing Docker images to the registry

Note the username and password for your Service Account, and use them to log in as described in the [Pushing Container Images](/multiplayer-servers/getting-started/pushing-container-images) guide.

## Making API requests

To access the GameFabric REST API, create a Service Account and use it to generate an access token.
Replace your credentials and the host name in the following command:

```bash
curl --silent -L -X POST "https://${GAMEFABRIC_URL}/auth/token" \
      --location-trusted \
      -H 'Content-Type: application/x-www-form-urlencoded' \
      --data-urlencode 'client_id=api' \
      --data-urlencode 'grant_type=password' \
      --data-urlencode 'scope=openid email profile' \
      --data-urlencode 'username=${EMAIL}' \
      --data-urlencode 'password=${PASSWORD}'
```

Use the generated access token in the `Authorization` header of your API requests:

> **Note:** The access token is only **valid for 24 hours**. After it expires, generate a new token using your Service Account credentials, or use a refresh token (by including the `offline_access` scope).

```bash
curl -X 'GET' \
     "https://${GAMEFABRIC_URL}/api/armada/v1/armadagameserverstates" \
     -H 'accept: application/json' \
     -H "Authorization: Bearer ${TOKEN}"
```

::: tip API Documentation

For detailed API specifications and available endpoints, see:

- [GameFabric API Guide](/multiplayer-servers/api/guide)
- [API Server Documentation](/api/multiplayer-servers/apiserver)
- [Web API Documentation](/api/multiplayer-servers/webapi)

:::
