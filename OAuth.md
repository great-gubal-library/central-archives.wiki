This is a spec for OAuth 2.0 support in Central Archives. It is inspired by, but not identical to, the [XIVAuth draft API spec](https://kazwolfe.notion.site/API-Version-1-d762c7318fc74d349437382b8e255e38). In particular, all user and character management functionality is not part of the public API and is only available via the Archives website itself.

This spec is **not yet implemented**.


## Supported flows

PKCE is required for all flows.

* Authorization code flow: for SPAs, server apps, and plugins willing to spin up a local web server
* Device flow (only `verification_uri_complete` is supported, not `verification_uri`)


## OAuth endpoints

* `https://centralarchives.org/oauth/authorize`
* `https://centralarchives.org/oauth/token`
* `https://centralarchives.org/oauth/device/code`


## Requestable scopes


### Core OAuth

* `refresh`: refresh token


### Identity API

* `character:?.read`: read access to one character of the user's choice (chosen on consent screen)
* `character:<lodestone_id>.read`: read access to the character with the given Lodestone ID
* `character:all.read`: read access to *all* characters on the user account
* `user.read`: read access to basic user information
* `user:email.read`: read access to user email


### Archives API

* `rpp`: write access to roleplay profiles by character name + world

The consent screen allows the user to grant only some requested scopes. App permissions are stored server-side, and the user is free to revoke any of them at any point, so an access token with the right scopes is not by itself a guarantee that the request will succeed, as the app's access to the scope may have been revoked by the user since the token was issued.

The *actual* permissions granted to an access token at API request time are an *intersection* of:
* the scopes assigned to the token itself
* the user's ACL for the app
* the user's own permissions (i.e. a token cannot be used to access resources the user can't access)


## Wildcard scopes

Wildcard scopes like `character:?.read` can be requested, but will never be returned as granted scopes. If a wildcard scope is requested and the request is granted, the grant will include a specific scope.

Example:
* An app requests the `character:?.read` scope to get access to data for *one* of the user's characters of their choice
* The user is shown a consent screen and chooses [Vielle Janlenoux (Omega)](https://eu.finalfantasyxiv.com/lodestone/character/37681922/)
* The returned access token has the `character:37681922.read` scope instead


## App types

When configuring an app, the app owner must select one of these types:

* Server-side app
  * A client secret is generated
  * Redirect URI is *required* and must be `https://<domain>/<path>`; the domain must exist, and the web server must be set up with a valid TLS certificate, at the time the app is configured
* Website
  * No client secret
  * Redirect URI is *required* and must be `https://<domain>/<path>`; the domain must exist, and the web server must be set up with a valid TLS certificate, at the time the app is configured
* Desktop or mobile app
  * No client secret
  * Redirect URI is *optional* and can have any scheme; if the URL is of the form `http://localhost/path` at configuration time, any port will be accepted at authorization request time


## Authorization code flow

1. The relying party navigates to `https://centralarchives.org/oauth/authorize` with the following query parameters, all required:
  * `request_type`: `code`
  * `client_id`: app client ID
  * `scope`: requested token scopes, separated by space
  * `state`: client-generated string, opaque to the OAuth server
  * `code_challenge`: PKCE code challenge
  * `code_challenge_method`: PKCE code challenge method; must be `S256` or `plain`
  * `redirect_uri`: valid redirect URI, must match app settings
2. If user consent is required, the Central Archives SPA presents the consent screen, which uses the undocumented internal API and the browser access token to grant consent. This is a *non-contractual implementation detail*. The user can grant all requested scopes, some, or none.
* If user consent is not required, the OAuth authorization request is processed immediately.
* If the authorization request is granted for at least one scope, the OAuth server redirects to `redirect_uri` with the following query parameters:
  * `code`: intermediate authorization code, which must then be redeemed for the access token
  * `state`: the `state` request parameter as provided by the relying party
3. The relying party redeems the authorization code for an access token by making a POST request *in background* (not in browser navigation) to `https://centralarchives.org/oauth/token`, with the following form parameters. If the app is configured as server-side, this request must additionally be authenticated with HTTP Basic authentication with its client ID as the username and its client secret as the password.
  * `grant_type`: `authorization_code`
  * `code`: authorization code received from the authorization endpoint
  * `redirect_uri`: redirect URI (must be identical to the redirect URI in the authorization request)
  * `code_verifier`: PKCE proof of code challenge
4. The token endpoint responds with the following JSON response:

```json
{
  "access_token": "<access token>",
  "refresh_token": "<refresh token (if requested, otherwise absent)>",
  "expires_in": "<seconds>",
  "scope": "<scopes actually granted, separated by space>"
}
```

Depending on user consent, not all requested scopes might be granted, but at least one (other than `refresh`) will be if the request succeeds. The user cannot refuse the `refresh` scope without denying the entire authorization request.


## Device flow

The device flow is intended for desktop apps, including Dalamud plugins, that want to poll the server for an access token instead of spinning up their own local web server to listen to redirects.

1. The relying party makes a *background* POST request to `https://centralarchives.org/oauth/device/code` with the following query parameters, all required:
  * `client_id`: app client ID
  * `scope`: requested token scopes, separated by space
  * `code_challenge`: PKCE code challenge
  * `code_challenge_method`: PKCE code challenge method; must be `S256` or `plain`
2. The device code endpoint returns a JSON response with the following properties:
```json
{
  "device_code": "<device code>",
  "user_code": "<user code>",
  "verification_uri_complete": "https://centralarchives.org/<implementation_defined>",
  "interval": "<polling interval, in seconds>",
  "expires_in": "<code expiry, in seconds>"
}
```
4. The relying party opens a browser page at the provided `verification_uri_complete`. While waiting for authorization, it displays `user_code`, asking the user to authorize the request in the browser.
5. If user consent is required, the Central Archives SPA presents the consent screen, which uses the undocumented internal API and the browser access token to grant consent. This is a *non-contractual implementation detail*. The user can grant all requested scopes, some, or none.
* If user consent is not required, the OAuth authorization request is processed immediately.
* If the authorization request is granted for at least one scope, the OAuth server redirects to `redirect_uri` with the following query parameters:
  * `code`: intermediate authorization code, which must then be redeemed for the access token
  * `state`: the `state` request parameter as provided by the relying party
6. While waiting for user authorization, the relying party polls `https://centralarchives.org/oauth/token` in background (it SHOULD do so with the server-provided `interval`), with the following form parameters:
  * `grant_type`: `urn:ietf:params:oauth:grant-type:device_code`
  * `client_id`: app client ID
  * `device_code`: server-provided device code
  * `code_verifier`: PKCE proof of code challenge
7. The token endpoint responds with the following JSON response:

```json
{
  "access_token": "<access token>",
  "refresh_token": "<refresh token (if requested, otherwise absent)>",
  "expires_in": "<seconds>",
  "scope": "<scopes actually granted, separated by space>"
}
```

Depending on user consent, not all requested scopes might be granted, but at least one (other than `refresh`) will be if the request succeeds. The user cannot refuse the `refresh` scope without denying the entire authorization request.


## Refreshing the access token

Access tokens are short-lived and soon expire. When that happens, if you have a refresh token, you can issue a new access token.

To do so, make a *background* POST request to `https://centralarchives.org/oauth/token` with the following form parameters:

* `grant_type`: `refresh_token`
* `refresh_token`: `<refresh token>`

If the app is configured as server-side, this request must additionally be authenticated with HTTP Basic authentication with its client ID as the username and its client secret as the password.

Response: `200 OK`

```json
{
  "access_token": "<access token>",
  "expires_in": "<seconds>",
  "scope": "<scopes actually granted, based on current user ACL>"
}
```

The refresh token itself never expires. However, it can be effectively invalidated by the user revoking all permissions from the app, and *all* of the user's access and refresh tokens, including browser tokens, are invalidated when the user presses "Log out on all devices".


## Token format

Both access tokens and refresh tokens are JWTs. This is a *non-contractual implementation detail*, as are the values of the JWT claims.

* `sub`: User ID
* `iat`: Issue timestamp
* `exp`: Expiration timestamp
* `aud`: App client ID
* `scope`: For access tokens, the list of scopes, separated by space; for refresh tokens, always `refresh`
* `refresh`: For refresh tokens only, the list of scopes granted to the access token, separated by space

**TODO:** Should the OAuth tokens be revocable? Currently, browser access tokens and RPP access tokens, both obtained via password authentication, have no server state and cannot be revoked except via the "Log out on all devices" button, which revokes *all* access tokens issued before now.


## API authentication

After obtaining an access token, pass it in an `Authorization: Bearer` HTTP header to API requests requiring authentication:

```
Authorization: Bearer access_token
```


## Identity API

There is no public API for character verification and deletion, as it's intended to be the sole responsibility of the Archives themselves via their web UI. If needed, the app can direct the user to the character verification web page: `https://centralarchives.org/verify?lodestoneId=<lodestone_id>`


### Retrieve all accessible characters

`GET https://centralarchives.org/api/v1/characters`

Required scopes: `character:<lodestone_id>.read` or `character:all.read`

Optional query parameters:

* `name`: Filter by character name (exact)
* `world`: Filter by world (exact)

These are intended to allow clients to look up a user's character by name alone, without knowing the Lodestone ID.

Response: `200 OK`

```json
[
  {
    "persistentKey": "IdyMga_n-FQe_9Rp_B2zQX3auhQ",
    "lodestoneId": "12345678",
    "name": "John Finalfantasy",
    "world": "Midgardsormr",
    "datacenter": "Aether",
    "region": "na",
    "avatarUrl": "https://img2.finalfantasyxiv.com/f/...",
    "portraitUrl": "https://img2.finalfantasyxiv.com/f/...",
    "createdAt": "2023-06-18T06:21:39.574Z",
    "verifiedAt": "2023-06-18T06:26:09.287Z",
    "updatedAt": "2023-06-18T06:26:09.293Z"
  }
]
```

For unverified characters, the value of `verifiedAt` is `null`.

The `persistentKey` field is used to uniquely identify a character bound to a certain user. It is calculated through `HMAC(userId + lodestoneId, backend_secret)` and is guaranteed to remain consistent for any specific user. When using character-only authentication flows (rather than just verification), it is recommended to identify through persistent_key to avoid leaking account information in the event that a character is moved to a different XIVAuth user.


### Retrieve character by Lodestone ID

`GET https://centralarchives.org/api/v1/characters/<lodestone ID>`

Required scopes: `character:<lodestone_id>.read` or `character:all.read`

Response: `200 OK`

```json
{
  "persistentKey": "IdyMga_n-FQe_9Rp_B2zQX3auhQ",
  "lodestoneId": "12345678",
  "name": "John Finalfantasy",
  "world": "Midgardsormr",
  "datacenter": "Aether",
  "region": "na",
  "avatarUrl": "https://img2.finalfantasyxiv.com/f/...",
  "portraitUrl": "https://img2.finalfantasyxiv.com/f/...",
  "createdAt": "2023-06-18T06:21:39.574Z",
  "verifiedAt": "2023-06-18T06:26:09.287Z",
  "updatedAt": "2023-06-18T06:26:09.293Z"
}
```


### Retrieve user information

`GET https://centralarchives.org/api/v1/user`

Required scope: `user.read`

This is "poor man's OpenID Connect", and at some point we should implement actual OpenID Connect.

Response: `200 OK`

```json
{
  "id": "5a0a2bdf-83ed-49f5-8671-8fa4834c3bf2",
  "email": "user@example.com",
  "emailVerified": true,
  "mfaEnabled": true,
  "verifiedCharacters": true
}
```

`email` is only present if the token has the `user.email` scope.


## Archives API


### Retrieve roleplay profile by name and world

`GET https://centralarchives.org/api/v1/rpp/<world>/<name>`

Required scopes: none (unauthenticated)

Response: `200 OK`

```json
{
  "appearance": "A statuesque stunner with amber-colored luminous orbs.",
  "background": "Born in Ishgard in a downtrodden peasant family...",
  "occupation": "Red mage",
  "race": "Elezen",
  "nationality": "Ishgardian",
  "age": "Middle-aged",
  "birthplace": "Ishgard",
  "residence": "Revenant's Toll",
  "title": "Lady",
  "nickname": "Inkie",
  "motto": "Tomorrow is another day.",
  "loves": "Her paramour, Lambert",
  "hates": "Hot chocolate",
  "friends": "Margaux",
  "relatives": "Mother: Arluelle, father: Silgryn",
  "enemies": "Elisande",
  "motivation": "Helping the helpless",
  "currently": "Tired, restless.",
  "oocInfo": "My Discord is: Example#1234",
  "pronouns": "She/her"
}
```


### Update roleplay profile by name and world

`PUT https://centralarchives.org/api/v1/rpp/<world>/<name>`

Required scopes: `rpp`

Request:

```json
{
  "appearance": "A statuesque stunner with amber-colored luminous orbs.",
  "background": "Born in Ishgard in a downtrodden peasant family...",
  "occupation": "Red mage",
  "race": "Elezen",
  "nationality": "Ishgardian",
  "age": "Middle-aged",
  "birthplace": "Ishgard",
  "residence": "Revenant's Toll",
  "title": "Lady",
  "nickname": "Inkie",
  "motto": "Tomorrow is another day.",
  "loves": "Her paramour, Lambert",
  "hates": "Hot chocolate",
  "friends": "Margaux",
  "relatives": "Mother: Arluelle, father: Silgryn",
  "enemies": "Elisande",
  "motivation": "Helping the helpless",
  "currently": "Tired, restless.",
  "oocInfo": "My Discord is: Example#1234",
  "pronouns": "She/her"
}
```

Response: `200 OK`, with full roleplay profile in the same format