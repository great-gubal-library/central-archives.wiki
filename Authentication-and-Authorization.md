This page explains *implementation details*. It is not contractual. The internal API is *internal* and perpetually unstable. Endpoints can appear, disappear, and change their request and response formats without warning.


## Access tokens

Access tokens are JWTs with the following field values:

* `sub`: the user ID
* `exp`: in 30 days (for unscoped tokens) or in 365 days (for `rpp` scope tokens)
* `scope`: scope, if present; currently the only scope is `rpp`

The websites use *unscoped* access tokens, which have unrestricted access to all APIs, internal and external (though the websites only use the internal API). The RPP API issues tokens with the `rpp` scope, which only have access to the RPP API itself.

API endpoints that require authorization MUST be called with the `Authorization: Bearer <access token>` HTTP header.

The websites keep access tokens in local storage for their domain.

### Local storage? Why not cookies?

`HttpOnly` cookies better protect against XSS attacks, but local storage and `Authorization: Bearer` better protect against XSRF attacks. For CA, XSS protection is achieved with the CSP header, allowing only external-and-same-origin scripts, as well as by sanitizing all user-input HTML on both the client and server side. Storing tokens in local storage allows manipulating them programmatically and selectively passing them only to endpoints that need them. It also makes the backend architecture more uniform, as both the internal and external APIs are protected with `Authorization: Bearer` tokens.


## Authentication

There are currently two authentication endpoints:

* Internal API (unscoped): POST `/api/internal/user/login`
* RPP API (scoped): POST `/api/rpp/login`

They accept a JSON request with the user email, password, and optional OTP (required if 2FA is enabled for the user, ignored otherwise). They return a newly issued access token.

If the email and password are correct, but OTP is not supplied and 2FA is enabled for the user, the server responds with status code 400 and a JSON response with the `message` property set to `OTP_REQUIRED`. 2FA uses the standard [TOTP](https://en.wikipedia.org/wiki/Time-based_one-time_password) algorithm.

## Token renewal

On initial page load, the websites call GET `/api/internal/user/session`, which returns the user ID, role, and list of characters. It also MAY return a new access token, in which case the website SHOULD use it from that point on instead of the previous access token. When that happens, it means that the previous access token is halfway to expiry.

The RPP plugin calls GET `/api/rpp/extend-login` at startup. That call MAY return a new access token, in which the plugin SHOULD use it from that point on instead of the previous access token.


## Roles

There are five roles:

* `unverified`: All users are created with this role and are promoted to `user` once they verify their email and first character.
* `user`: Normal user permissions.
* `trusted`: Allows editing the wiki. Assigned manually.
* `moderator` and `admin`: Currently not used for anything and are treated the same as `trusted`, but will see use in the future once the moderation UI is added.


In addition, there are separate news roles, which can only be changed manually:

* `none`: Guest writer.
* `author`: Regular news writer.
* `editor`: Allows editing other people's news submissions, and allows publishing issues.


## Region Awareness

Most API calls work regardless of domain. For example, EU content can be edited via API calls to `crystalarchives.org`, and NA content via API calls to `chaosarchives.org`, since no security boundary is crossed. Access tokens work across all domains and regions.

However, API calls that return lists (characters, venues, events, search results, etc.) are *region-aware* and only return content from the region corresponding to the domain used for the request (which the server sees as the `Host` HTTP header). For example:

* GET `https://chaosarchives.org/api/internal/venues` returns EU venues.
* GET `https://crystalarchives.org/api/internal/venues` returns NA venues.
* GET `https://centralarchives.org/api/internal/venues` returns all venues (from EU, NA, and other regions).
* GET `https://chaosarchives.org/api/internal/venues/Balmung/My Awesome Tavern` succeeds, even though the request is made via the EU domain for a venue located on a NA server.

This extends to RSS feeds as well:

* GET `https://chaosarchives.org/api/feed/stories.rss` returns recent EU stories.
* GET `https://crystalarchives.org/api/feed/stories.rss` returns recent NA stories.
* GET `https://centralarchives.org/api/feed/stories.rss` returns all recent stories from all regions.

The RPP API has no region-aware endpoints and has exactly the same semantics regardless of which domain it's accessed from.


## Cross-domain token sharing via HSSP

When we switch characters across regions, or use single sign-on, we need to set the access token on a different domain that the request was made from. For example, if a user clicks "Switch character" on `chaosarchives.org` and selects a North America character, we need to redirect to `crystalarchives.org` and ensure the user is logged in there.

We could pass the access token in the redirect URL, but that's dangerous. Instead, we use a POST request, which requires a little cooperation from the server.

The server exposes an `/api/internal/hssp` POST endpoint, where HSSP stands for "Horrible Site Switching Protocol". It accepts POST requests for HTML forms with the `application/x-www-form-urlencoded` type, and returns an HTML page with inline JavaScript to set the access token and redirect to the target URL. Here, we take advantage of all domains sharing a single backend.

When the client wants to make a cross-domain redirect and share the access token, it programmatically generates and submits an HTML POST form to `https://target.tld/api/internal/hssp` with the following form parameters:

* `accessToken`: (required) the access token
* `redirectPath`: (required) the absolute URL path and query string on the target domain; must start with `/`
* `currentCharacterId`: (optional) the ID of the character to select on the target domain website

The browser thus navigates to that address with a POST request.

The server:

* authorizes the user via the provided `accessToken`, as if via an `Authorization: Bearer` header
* validates that the `Origin` header is `https://<domain>`, where `<domain>` is one of the allowed values: `chaosarchives.org`, `crystalarchives.org`, `centralarchives.org`, or `theharborwatch.org`
* validates that `redirectPath` matches the regular expression `/^\/[A-Za-z0-9'?=/-]*$/`
* if `currentCharacterId` is set, validates that the user owns that character
* returns a generated HTML page that sets the access token and character ID via JavaScript, then redirects to `redirectPath` via GET

### Example

The user is currently navigating Chaos Archives with the character Alice Alpha (Omega) selected. They open the Switch Character dialog and click on Bob Beta (Balmung). Since Balmung is a North American server, the client should switch to Crystal Archives and make sure the user is logged in, even if the user only logged in to Chaos Archives.

The Chaos Archives client generates a hidden HTML POST form with the following parameters:

* `accessToken`: the Chaos Archives access token
* `redirectPath`: `/` (main page)
* `currentCharacterId`: ID of Bob Beta

Then it submits the form to `https://crystalarchives.org/api/internal/hssp`.

The server validates the parameters and returns an HTML page with effectively the following JavaScript code:

```js
window.localStorage.setItem('accessToken', '<Quasar mangled access token>');
window.localStorage.setItem('currentCharacterId', '<Quasar mangled character ID for Bob Beta>');
window.location.replace('/');
```

HSSP is an *internal* protocol that's restricted to four website domains, all of which have the `/api/internal` URL prefix mapped to the exact same backend. Third-party apps and websites will use OAuth to sign in with Central Archives.


## SSO with Central Archives

When the user presses the login button on Chaos Archives, Crystal Archives or The Harborwatch, the site redirects them to the login form on Central Archives:

`https://centralarchives.org/login/?host=referer.tld&redirect=/referer/path`

If the user is logged in on Central Archives, the browser is immediately redirected back to the referer via HSSP, thus sharing the access token from Central Archives.

Otherwise, Central Archives presents the login form. After a successful Ajax login response, the Central Archives client sets its own access token, then redirects back to the referer via HSSP. Only known referer domains (`chaosarchives.org`, `crystalarchives.org`, and `theharborwatch.org`) are allowed with this scheme.


## Why implement your own authentication? Why not require the users to log in via Discord, or outsource to Auth0?

The short version is vendor lock-in.

The long version is that corporate service providers have a long history of disappearing, suddenly changing APIs or protocols, losing customer data, or changing the terms of use to something unacceptable. I prefer to be in control of all code *and* data the application stores.

This way, the entire project is deployable on any generic Linux VPS, with only Lodestone as its (unavoidable) external dependency for authoritative character information and verification.