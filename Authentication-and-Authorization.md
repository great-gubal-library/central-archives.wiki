This page explains *implementation details*. It is not contractual.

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
* validates that the `Origin` header is one of the allowed values: `chaosarchives.org`, `crystalarchives.org`, `centralarchives.org`, or `theharborwatch.org`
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