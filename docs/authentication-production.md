# Production Authentication

Production authentication uses the OAuth 2.0 client credentials grant, but its token endpoint, client secret format, and scope differ from the non-production configuration described in [Authentication](./authentication.md).

## Production configuration changes

| Setting | Production configuration |
|---|---|
| Grant type | `client_credentials` |
| Token endpoint | Amrod will provide the production token endpoint directly closer to go-live. The actual URL will not be published in documentation. |
| Client ID | Use the production client ID provided by Amrod. |
| Client secret | Use the single production client secret provided by Amrod, exactly as supplied. Do not Base64-encode it or combine it with a username. |
| Scope | Use the single production scope provided by Amrod. It will follow the resource `/.default` pattern shown below. |

### Token endpoint

The production endpoint will use a Microsoft Entra External ID (CIAM) tenant-specific URL. Its general form is:

```text
https://<tenant-subdomain>.ciamlogin.com/<tenant-id>/oauth2/v2.0/token
```

This is a format example, not the production URL. The actual endpoint will be shared directly by Amrod closer to go-live and must not be copied into published documentation.

The hostname component is the CIAM tenant subdomain; it is not necessarily an application ID. Use the exact endpoint Amrod provides rather than constructing one from an application ID or tenant ID.

### Client secret

Production uses one client-secret value. Supply it directly as the OAuth `client_secret` parameter:

```text
client_secret=<production-client-secret>
```

Unlike the non-production configuration, do not build a `username:secret` string, Base64-encode it, or configure a separate username for this credential.

### Scope

Production uses one scope identifying the resource application's Application ID URI, with the `/.default` suffix. Its general form is:

```text
api://<resource-application-id>/.default
```

This is a placeholder example only. The exact scope will be supplied by Amrod. In Microsoft Entra terminology, this is a scope using the resource's Application ID URI and `.default`; it is not the client application's client ID unless Amrod explicitly configures those identifiers to be the same.

## Requesting a production token

Configure the production values supplied by Amrod in your secret store or production environment. For example:

```text
IDP_TOKEN_URL=<production-token-endpoint-provided-by-Amrod>
IDP_CLIENT_ID=<production-client-id>
IDP_CLIENT_SECRET=<production-client-secret>
IDP_SCOPES=<production-scope-provided-by-Amrod>
```

Request a token using `application/x-www-form-urlencoded`:

```http
POST <production-token-endpoint>
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_id=<production-client-id>
&client_secret=<production-client-secret>
&scope=<production-scope>
```

Use the returned access token as a bearer token in API requests, as described in [Authentication](./authentication.md). Keep production credentials separate from non-production credentials, store them securely, and never commit them to source control or include them in logs.

## Before go-live

- Obtain the production token endpoint, client ID, client secret, and exact scope directly from Amrod.
- Do not use the example endpoint or scope as production values.
- Remove any non-production username/Base64 secret-generation logic from the production token configuration.
- Verify that the token request succeeds and that the resulting token is accepted by the production API.
- Continue to follow the general authentication guide for bearer-token usage and impersonation unless Amrod provides different production instructions.
