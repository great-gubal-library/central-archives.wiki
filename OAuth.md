This is a spec for OAuth 2.0 support in Central Archives. It is inspired by, but not identical, to the [XIVAuth draft API spec](https://kazwolfe.notion.site/API-Version-1-d762c7318fc74d349437382b8e255e38). In particular, all user and character management functionality is not part of the public API and is only available via the Archives website itself.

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

* `characters.read`: read access to characters at the user's choice (chosen on consent screen)
* `characters:<lodestone_id>.read`: read access to the character with the given Lodestone ID
* `characters:all.read`: read access to *all* characters on the user account
* `user.read`: read access to basic user information
* `user:email.read`: read access to user email
* `rpp`: write access to roleplay profiles by character name + server
* `refresh`: refresh token

The consent screen allows the user to grant only some requested scopes. App permissions are stored server-side, and the user is free to revoke any of them at any point, so an access token with the right scopes is not by itself a guarantee that the request will succeed, as the app's access to the scope may have been revoked by the user since the token was issued.


## App types

When configuring an app, the app owner must select one of these types:

* Server-side app
** A client secret is generated
** Redirect URI must be `https://<domain>/<path>`; the domain must exist, and the web server must be set up, at the time the app is configured
* 
** Intended for websites and server-side apps.
* `http://localhost/path`; no port must be specified at configuration time, any localhost port is accepted at request time
** Intended for 


## Authorization code flow

1. The relying party navigates to `https://centralarchives.org/oauth/authorize` with the following query parameters, all required:
  * `request_type`: `code`
  * `client_id`: app client ID
  * `scope`: requested token scopes, separated by space
  * `state`: client-generated string, opaque to the OAuth server
  * `code_challenge`: PKCE code challenge
  * `code_challenge_method`: PKCE code challenge method; must be `S256` or `plain`
  * `redirect_uri`: valid redirect URI, must match app settings
2. If user consent is required, the OAuth server then redirects to `https://centralarchives.org/consent` with the same query parameters. This is the consent screen, managed by the Central Archives SPA, which uses the undocumented internal API and the browser access token to grant consent. This is a *non-contractual implementation detail*. The user can grant all requested scopes, some, or none. The consent screen then redirects back to the OAuth server.
* If user consent is not required, the OAuth authorization request is processed immediately.
* If the authorization request is granted for at least one scope, the OAuth server redirects to `redirect_uri` with the following query parameters:
  * `code`: intermediate authorization code, which must then be redeemed for the access token
  * `state`: the `state` request parameter as provided by the relying party
3. The relying party redeems the authorization code for an access token by making a POST request *in background* (not in browser navigation) to `https://centralarchives.org/oauth/token`, with the following form parameters. If the app is configured as server-side, this request must additionally be authenticated with HTTP Basic authentication with its client ID as the username and its client secret as the password.
  * `grant_type`: `authorization_code`
  * `code`: authorization code received from the authorization endpoint
  * `redirect_uri`: redirect URI (must be identical to the redirect URI in the authorization request)
  * `code_verifier`: PKCE proof of code challenge


## Token format

Both access tokens and refresh tokens are JWTs.

* `sub`: User ID
* `iat`: Issue timestamp
* `exp`: Expiration timestamp
* `aud`: App client ID
* `scope`: For access tokens, the list of scopes, separated by space; for refresh tokens, always `refresh`
* `refresh`: For refresh tokens only, the list of scopes granted to the access token, separated by space

**TODO:** Should the OAuth tokens be revocable? Currently, browser access tokens and RPP access tokens, both obtained via password authentication, have no server state and cannot be revoked except via the "Log out on all devices" button, which revokes *all* access tokens issued before now.


## API

There is no public API for character verification and deletion, as it's intended to be the sole responsibility of the Archives themselves via their web UI. If needed, the app can direct the user to the character verification web page: `https://centralarchives.org/verify?lodestoneId=<lodestone_id>`


### Retrieve all accessible characters

`GET https://centralarchives.org/api/v1/characters`

Required scopes: `character:<lodestone_id>.read` or `character:all.read`

Optional query parameters:

* `name`: Filter by character name (exact)
* `world`: Filter by world (exact)

These are intended to allow clients to look up a user's character by name alone, without knowing the Lodestone ID.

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
  "avatar": "https://img2.finalfantasyxiv.com/f/...",
  "portrait": "https://img2.finalfantasyxiv.com/f/...",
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
  "id": "5a0a2bdf-83ed-49f5-8671-8fa4834c3bf2"
  "email": "user@example.com"
  "mfaEnabled": true
  "verifiedCharacters": true
}
```

`email` is only present if the token has the `user.email` scope.


### Retrieve roleplay profile by name and world

`GET https://centralarchives.org/api/v1/rpp/<world>/<name>`

Required scopes: none, unauthenticated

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