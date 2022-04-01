## Frontend

RP Profiles is a Dalamud plugin that implements a subset of TRP's functionality. For the first release, it will contain:

- Title
- Birthplace, residence, likes, hates, etc.
- Appearance
- Background
- Currently

Like TRP, the basic information will be in a tooltip window, and the advanced information will be visible in a dialog opened via a button.

- When the user clicks a character with the RP flag, we display profile information if cached and recent, otherwise query the server for it via API GET (see below).
- Profile details for Chaos Archives characters are pulled from CA even if they don't use the plugin.
- Queried RP profiles are cached for 30 minutes. Also, the server can push updates via a WebSocket connection (see below).

The user can edit their character's own RP profile.

- If the character is not on Chaos Archives, the profile data is stored locally.
- If the character is on Chaos Archives, the user MUST provide their CA login and password on first use before the server agrees to accept their RP profile changes. Furthermore, profile changes are server-synced and stored in the CA database.

Local profile data (not synced with CA) is sent to the server via API PUT every 5 minutes, as well as on save. CA-synced profiles are only sent to the server on save.

**Open question:** I couldn't find how to access RP flag state in the documented Dalamud API. I'll ask the developers if it's possible.

## Backend

A new NestJS service developed in the Chaos Archives monorepo.

### WebSocket connection

Just before querying its first RP profile, the Dalamud plugin opens a WebSocket connection to the server to listen for changes to previously queried RP profiles.
- The server sends a session token via this connection when it is opened.
- Whenever an RP profile is requested with this session token via API GET (see below), the server considers the client subscribed to changes to this profile, and will changes over the WebSocket connection if it changes.
- Subscription is removed after 30 minutes of no changes to the profile, since the client will requery the profile on its own after this period.

### API Login

```
POST /api/rpp/login
```

Request body (JSON):

```json
{
    "email": "<Chaos Archives user email>",
    "password": "<Chaos Archives user password>"
}
```

Response body (JSON):

```json
{
    "accessToken": "<Limited scope token to access API PUT for Chaos Archives characters>"
}
```

Response statuses:

- 200 — OK
- 400 — Invalid email or password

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
- 404 — Character not found (not on Chaos Archives, and didn't send profile to the server for 30 minutes)

### API PUT

```
PUT /api/rpp/profiles/[server name]/[character name]
```

Request headers:

- `Authorization`: **required** `Bearer` token for Chaos Archives characters. Ignored otherwise.

Request body:

- Character RP profile (JSON)

Response body: none

Response statuses:

- 204 — OK
- 401 — Attempted to edit Chaos Archives character profile with no access token
- 403 — Attempted to edit Chaos Archives character profile the user has no access to

If the character is on Chaos Archives, the data is saved in the CA database. Otherwise it is cached for 30 minutes.

**Security concerns:** Anyone can send a profile for an unverified (non-CA) character, by design. If we want the plugin to be usable without the need to register on a website and verify the character via Lodestone, we'll probably have to live with this.