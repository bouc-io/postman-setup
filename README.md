# Postman Setup

Postman Setup documentation for the Bouc.io project


## Getting started

### Creating the new environment...

First, Postman will need the variables required to run the various endpoints provided within the Bouc.io collection.  To do so, create a new environment by clicking on "Environments" and then on '+'.  Provide a name for your environment, for example one per cluster.  Within your new environment, create the following variables along their respective values (shown here for a cluster whose domain is `pik8s.internal`):

- authn.uri: https://sso.pik8s.internal
- test.api.uri: https://api.pik8s.internal
- jwtClient: agent-cli
- redirect: http://localhost:8899/callback
- oauth_state: any random string, used only by the manual "01." request
- pkce_code_verifier: a random string of 43 to 128 characters, used only by the manual requests
- pkce_code_challenge: the BASE64URL-encoded SHA-256 of `pkce_code_verifier` (RFC 7636, section 4.2)
- access_token: <value will be automatically assigned by the "02." and "Refresh" requests>
- refresh_token: <value will be automatically assigned by the "02." and "Refresh" requests>

There is no client secret and no password to store.  `agent-cli` is a public client (RFC 8252, OAuth 2.0 for Native Apps) that requires PKCE, and the password grant is disabled on every client of the realm (RFC 9700, section 2.4, says it must not be used).

### Creating the collection...

Second, you will need the Bouc.io collection, containing all requests currently available.  To do so, import the collection provided in JSON format by uploading it within Postman.

Within your workspace, click on "import", then "upload files" and selecting the "Bouc.io.postman_collection.json" file provided, click "open".


## Obtaining a token

Every request inherits the collection's authorization, an OAuth 2.0 Authorization Code grant with PKCE against Keycloak, signing in as the `agent-cli` client.  Postman borrows that client: in the Keycloak console, its sessions appear under `agent-cli`.

1. Select your environment, open the collection and its "Authorization" tab.
2. Check the settings: Grant type "Authorization Code (With PKCE)", Code challenge method "SHA-256", Callback URL `{{redirect}}`, "Authorize using browser" unchecked, Client ID `{{jwtClient}}`, Client Secret empty, Scope `openid profile`, Client Authentication "Send client credentials in body".
3. Click on "Get New Access Token", sign in, then "Use Token".

"Authorize using browser" must stay unchecked: when checked, Postman forces its own `https://oauth.pstmn.io/v1/callback`, which the `agent-cli` client does not accept, and Keycloak answers "Invalid parameter: redirect_uri".  Unchecked, Postman's sign-in window catches the redirect to `localhost:8899` itself, so nothing needs to listen on that port.

The token lasts 8 hours on the development clusters.  Its claims should show `azp: agent-cli` and an `aud` containing `boucio-api`.

Alternatively, a token obtained with `agent-cli login` can be pasted as a Bearer token: it is the `access_token` value of `~/.config/agent-cli/tokens.json`.

### Doing it by hand

The "Auth" folder also walks through the same flow one step at a time, which is useful to learn it:

1. "01. Authorize Endpoint..." builds the authorization URL.  Open it in a browser and sign in.  The browser then fails to load `http://localhost:8899/callback?...` (nothing listens there), which is expected: copy the `code` parameter from the address bar.
2. "02. Authorize Endpoint for Access Token..." exchanges that code, together with `pkce_code_verifier`, for the tokens and stores them in the environment.  A code is valid for one use and a short time only.
3. "Refresh Access Token" obtains a new access token from the stored refresh token.


## Executing Test

Once a token is in use, open "Agent API", then "Get Tools", and click "Send".  You should receive the list of tools available to the agent.

Two requests in the "Auth" folder need no token at all: "Ping" and "Ready" answer `OK` from oauth2-proxy on the API host.


## Sequence Diagrams for Reference

Sequence diagram for the Bouc.io solution:
![Reference: https://medium.com/@senthilrch/api-authentication-using-istio-ingress-gateway-oauth2-proxy-and-keycloak-a980c996c259](./Oauth2.0-sequence-diagram-Istio-OAuth2-proxy-Keycloak.png)

Sequence diagram for Oauth2 Authorization Code:
![Reference: ](./Oauth2.0-Authorization-Code.png)


## References

- https://www.baeldung.com/postman-keycloak-endpoints
- https://medium.com/@senthilrch/api-authentication-using-istio-ingress-gateway-oauth2-proxy-and-keycloak-a980c996c259
- https://datatracker.ietf.org/doc/html/rfc7636 (PKCE)
- https://datatracker.ietf.org/doc/html/rfc8252 (OAuth 2.0 for Native Apps)

## License

[Elastic License 2.0](./LICENSE) — source-available; not OSI open source.
