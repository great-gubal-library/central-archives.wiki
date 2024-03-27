## Frontend

RP Profiles is a Dalamud plugin that implements a subset of TRP's functionality. It contains:

- Title
- Occupation
- Birthplace, residence, likes, hates, etc.
- Appearance (read only)
- Background (read only)
- Currently
- OOC info
- Pronouns

Like TRP, the basic information is in a tooltip window, and the advanced information is visible in a dialog opened via a button.

- When the user clicks a character with the RP flag, we display profile information if cached, otherwise query the server for it via API GET (see below).
- Profile details for Central Archives characters are pulled from CA even if they don't use the plugin.

The user can edit their character's own RP profile. For this, the client MUST provide the user's CA login and password on first use before the server agrees to accept their RP profile changes. Furthermore, profile changes are server-synced and stored in the CA database.

## Backend

The backend is implemented as a REST endpoint and a WebSocket endpoint in the Central Archives monorepo.

[Live RPP API documentation](https://centralarchives.org/api/rpp/swagger/)

### WebSocket connection

Just before querying its first RP profile, the Dalamud plugin opens a WebSocket connection to the server to listen for changes to previously queried RP profiles.
- The server sends a session token via this connection when it is opened.
- Whenever an RP profile is requested with this session token via API GET (see below), the server considers the client subscribed to changes to this profile, and notifies the client over the WebSocket connection if it changes. The client is then unsubscribed and must query the API again to get the updated version of the character profile (and to resubscribe for updates).

The live [Socket.io](https://socket.io) endpoint is `wss://centralarchives.org/updates`.

When a client first connects, the Socket.io server sends a JSON message:

```json
{
    "sessionToken": "<session token string>"
}
```

The client SHOULD pass this session token to the API GET method (see below) to subscribe for updates for the queried character profile.

When a character profile that the client is subscribed to is updated, either in-game (via RPP API PUT, see below) or via the Central Archives website, the Socket.io server sends the following JSON message:

```json
{
    "name": "<character name>",
    "server": "<character server>"
}
```

This notification is only issued once; no further updates will be sent until the client resubscribes for character update notifications by querying API GET again.

### API Login

```
POST /api/rpp/login
```

Request body (JSON):

```json
{
    "email": "<Central Archives user email>",
    "password": "<Central Archives user password>",
    "otp": "<one-time password if 2FA is enabled, otherwise can be omitted>"
}
```

Response body (JSON):

```json
{
    "accessToken": "<Limited scope token to access API PUT for Central Archives characters>"
}
```

Response statuses:

- 200 — OK
- 400 — One-time password required
- 401 — Invalid email or password

### API GET

```
GET /api/rpp/profiles/[server name]/[character name]
```

Query parameters:

- `sessionToken` (optional): Session token previously passed by the server via the WebSocket connection. Passing an invalid session token is not an error and is treated like passing no session token.

Response body:

- Character RP profile (JSON)

Response statuses:

- 200 — OK
- 404 — Character not found on Central Archives

### API PUT

```
PUT /api/rpp/profiles/[server name]/[character name]
```

Request headers:

- `Authorization: Bearer <accessToken>`, where the **required** access token is obtained via `/login`.

Request body:

- Character RP profile (JSON)

Response body: none

Response statuses:

- 204 — OK
- 401 — Attempted to edit Central Archives character profile with no access token
- 403 — Attempted to edit Central Archives character profile the user has no access to
- 404 — Attempted to edit nonexistent Central Archives character profile

The data is then saved in the CA database.