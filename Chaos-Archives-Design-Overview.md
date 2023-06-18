Chaos Archives is a single-page application (SPA), and as far as SPAs go, it's a pretty standard one. The browser loads the website code as needed (code splitting courtesy of webpack) and accesses server data entirely via a RESTish API.

Limited server-side rendering via Rendora is used for Discord previews only [(see below)](#ssr).

## Frontend

The frontend is written in [Vue 3](https://v3.vuejs.org/) with the [Quasar v2](https://quasar.dev/) framework and the [vue-class-component](https://github.com/vuejs/vue-class-component) syntax, mostly because of my familiarity with these technologies.

### HTML layout notes

The website is responsive, using the same per-component CSS on both desktop and mobile, with media query overrides as necessary. Most of the heavy lifting for responsiveness is done by Quasar.

On desktop, the sidebars are actually Quasar drawers hacked with absolute positioning to appear exactly to the left and right of the content area. This gives us some flexibility: we can use built-in Quasar functionality to make the left sidebar fixed while the right one (events) scrolls with the content. The background, made by Diane, is implemented using two fixed-position divs of exactly the right width to cover the empty space of the window.

On mobile, both sidebars detach from the window and are revealed as drawers using toolbar buttons. This is standard Quasar functionality.

### Routing and data loading

Pages are navigated to using the global vue-router routing table, which is stored in `src/router/routes.ts`. Pages with a dynamic title set their own title by directly manipulating `document.title` on load, while pages with a static title have theirs listed in the route.

We should add navigation guards that check user permissions for each page — currently it isn't done on the client side, though server checks are of course present.

Every page is responsible for loading its own data, which typically happens in `beforeRouteEnter` in the page component. This means that when the user clicks a link, the data is loaded first with Ajax, and only then the page is displayed, so the user never sees the page in a loading state.

### State management

Global state is minimal, and is stored in the global Vuex store (`src/store/index.ts`). It contains only user data (ID, role, and characters), plus events for the event sidebar, and the latter only so the event sidebar can be reloaded when the user adds, edits or deletes events. If we add more dynamic data to the sidebars in the future, it will probably go to the Vuex store too.

All other state is local to the components themselves.

### Character switching

Character switching is entirely client-side — the server has no concept of an "active character". Therefore, all character-specific API operations either explicitly accept a character ID or infer it from other data in the request.

Later, we'll want to save the last selected character in user settings, so it can be applied at new logins.

## Backend

The backend is written in Node.js, using [NestJS](https://nestjs.com/) and [TypeORM](https://typeorm.io/#/).

### Authentication

Currently, the only supported authentication scheme is email + password. In the future, I'm planning to add the ability to sign up with Discord, but leave email + password for people (like me) who don't like authenticating exclusively via third-party services.

There are no server sessions. The server issues JWTs, which the client stores in local storage and uses to authenticate requests via the `Authorization: Bearer` header. If we ever want SSR, we'll probably have to switch to cookies instead and add appropriate CSRF protection.

Production is currently configured to expire logins in 30 days.

### Authorization

There are four roles: unverified, user, moderator and admin. The latter two are currently not used for anything, but eventually moderators will be able to edit and delete content posted by other users.

Unverified users cannot post any kind of content, nor can they post content on an unverified character.

### Redis

A Redis cache is not strictly necessary, and might actually be overkill for such a simple application.

Redis is only used as a cache (for news and user roles) and not as the ultimate source of truth for anything. The application is written in such a way that clearing Redis data will lead to no user-visible consequences other than a slight slowdown.

### Shared code

The `server/libs/shared` directory is special: it contains code shared between the client and the server, mostly DTO definitions.

### Configuration

Configuration defaults are specified in `server/config/default.yml`. To override any values for local development, create `server/config/local.yml` (it suffices to put only the overrides there). Production uses `production.yml` instead.

### Production

The production deployment is hosted on [Linode](https://linode.com/), using nginx for static files and as the reverse proxy, and the `chaosarchives` and `steward` Node applications, as well as their MariaDB and Redis dependencies, are deployed using docker-compose.

The reverse proxy needs to be configured to point every unknown URL to `index.html`, so that links like https://chaosarchives.org/stories work properly via client-side routing.

### SSR

Server-side rendering is enabled for Discord only, so it can display proper titles and image previews for Chaos Archives pages. When Nginx detects the Discord bot, it proxies the request to [Rendora](https://github.com/rendora/rendora), which renders the page in headless Chrome and returns the generated HTML. Image pages additionally have dynamic `<meta>` tags set in their Vue components so that Discord can display the image preview.

Under this model, regular users visiting the site pay no performance penalty and view the SPA as usual.

### The Discord bot (steward)

The Discord bot is implemented in the `steward` Nest app, separate from the main `chaosarchives` app. It uses [@discord-nestjs/common](https://www.npmjs.com/package/@discord-nestjs/common) and [discord.js](https://discord.js.org/#/).

Functionality supported by the Discord bot:
* posting event announcements at scheduled times
* posting noticeboard items when created

### API stability

The Chaos Archives *internal* API (`/api/internal`) is an implementation detail of the website. It is undocumented and not guaranteed to be stable. Endpoints can appear, disappear, and backward-incompatibly change at any time.

*External* APIs are documented and guaranteed to be stable. Currently, the only external API is [the RPP API](RP-Profiles-Plugin-Design-Overview).

## Third-party services

### Lodestone

When creating an account or adding a character, the client uses [XIVAPI](https://xivapi.com/) to search characters on Lodestone. When the request is sent to the server, it, too, uses XIVAPI to validate the character's existence and query character information from Lodestone. The "Refresh character from Lodestone" button also uses XIVAPI on the server side.

However, for the purposes of verifying character ownership, XIVAPI is not responsive enough, since it caches character information. To update verification status in real time, the verification page polls the server until both email and character are verified, and the server queries Lodestone directly, parsing the HTML page. Since the verification page is used rarely, only when signing up or adding a character, this shouldn't pose a problem.

### Carrd

Carrd integration is implemented via the [iframe-resizer](https://github.com/davidjbradshaw/iframe-resizer) script. The Carrd iframe points to the Chaos Archives server, which dynamically proxies the actual Carrd page, rewriting HTML and CSS on the fly as necessary.

### Crescent Moon Publishing and Chocobo Chronicle

Fetching news and events from Crescent Moon Publishing (including news by the Daily Moogle) and Chocobo Chronicle uses a combination of RSS, WordPress WP-JSON, and custom HTML parsers. News and events are cached in Redis, and a requery only happens at page load (in background, while the old results are displayed) and only if the results are over 5 minutes old.

## Database

The original database design is [here](https://dbdiagram.io/d/612bbe51825b5b0146e9af6e). There are some deviations from it, but overall it's followed pretty closely.

The database schema is code-first; entity definitions in `server/libs/entity/src` are its canonical definition.

The deployment uses MariaDB, which was Alrek's preference, but there's nothing DBMS-specific in the code.

Automatic schema sync is enabled in development only. Migrations in production are performed manually.

The database is backed up daily.

## Image storage

Chaos Archives uses the Amazon S3 API for image hosting and can work with any S3-compatible object storage. The URL template used for images is `/<character_id>/<hash>/<original_filename>`, and the hashing algorithm is SHA3-224, chosen as a compromise between robustness and URL length.

All image uploads are first converted to either JPEG or PNG on the client side, then the server sanitizes the uploaded files to remove metadata and any irrelevant data appended to the image.

The production bucket, `files.chaosarchives.org`, is hosted on Linode with the "250 GB for $5/month" plan. Users are limited to a maximum of 4 MB per image and 500 MB *per user* (not per character), which should be generous enough that most people won't have to worry about it in practice.

### Development mode

Development mode is preconfigured to use a local deployment of [Minio](https://hub.docker.com/r/minio/minio/) for image upload functionality. Minio is an S3 compatible implementation of an object storage server. To use it in development mode:
* Start Minio locally by executing `docker compose up -d minio` from the `server` directory.
* Open the Minio administration console at `http://localhost:9001` (username and password are `minioadmin`).
* Edit access policy for the pre-created `chaosarchives` bucket. On the *Anonymous* tab, click *Add Access Rule* and grant *readonly* access to prefix `/`. This is necessary for the uploaded images to display in the browser instead of returning an Access Denied error.