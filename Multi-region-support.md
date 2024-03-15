# Summary

Expand the Chaos Archives infrastructure from just the Europe region to handling multiple regions.

# Motivation

The Chaos Archives website, `chaosarchives.org`, is intentionally locked to the Europe region and disallows character registrations from other regions, even though nothing in the architecture forbids this. This was done for the benefit of the Chaos RPC community, as seeing character registrations from Balmung and other NA servers on what was originally a Chaos-specific community would be confusing and unwelcome to European users.

However, there have been requests to open the RPP plugin to other regions. The first step will be setting up a region-global Roleplay Profiles website (referred to in this proposal as `rpp.tld`) whose functionality will be limited to registering and editing character profiles.

There are also plans in the plugin community to make a region-global character authentication API with the working name XIVAuth. Opening access to other regions would allow us to implement this API on top of the existing Chaos Archives infrastructure, reducing community fragmentation.

# Description

## Phase 1: Roleplay Profiles

### Backend

* Add a `region` column to the `server` and `character` tables. It is an `enum('eu', 'na', 'jp', 'oc')`.
* Add region awareness to the internal authentication API. Based on the domain in the `Host` HTTP header, `/user/signup`, `/user/login` and `/user/session` should return only characters for the region requested. API operations that send emails (confirm email, forgot password, change email) should use the domain for which the request was made, but user accounts will otherwise be region-global.
* Add region awareness to the internal character API. All operations that return character data should take the domain into consideration and limit their responses to the corresponding region.
* Make the RPP API explicitly region-global.

### Websites

* Change the UI to correctly handle the situation when the user has no characters in the website's region. This will be possible if the user registered their first character in a different region.
* Change the signup UI to detect if the user has already signed up via a different website, and offer to log in with existing credentials.
* Set up `rpp.tld`, a limited, region-global clone of the `chaosarchives.org` frontend with functionality limited to account management and character profiles.

### Plugin

* Region awareness

## Phase 2: Crystal Archives

### Backend

* Make all remaining internal APIs region-aware.
* (Optional) If possible with Linode, make `files.chaosarchives.org` multi-domain aware by changing its `certbot` command to request multi-domain certificates. Though internally the Linode object storage bucket will continue to be known as `files.chaosarchives.org`, externally Crystal Archives will return links to the same bucket as `files.crystalarchives.tld`.

### Websites

* Set up `crystalarchives.tld`, a clone of the Chaos Archives frontend configured to service the NA region rather than EU. Could Acrona help with the graphics?

### Plugin

* Crystal Archives links for NA characters

# Non-Goals

* Currently, the `server` database table is updated manually. Ideally, Chaos Archives should query XIVAPI and automatically update the table when it encounters an unknown world server during character registration. This will be done in a separate task.
* It is not a goal to set up more news websites for regions other than EU.
* It is not a goal of this feature proposal to change the current authentication APIs in any way. A future XIVAuth API implementation backed by the Chaos Archives/Roleplay Profiles database might be developed as a separate task. Access tokens will be region-agnostic, since editing the user's own data in a region other than the one that issued the token is not a security violation.

# Risks

* Traffic from NA users, especially persistent WebSocket connections for [REDACTED], might increase server load, eventually forcing us to upgrade to a more expensive VPS plan.
* If we enable image uploads for Crystal Archives users, upload space might be exhausted faster, eventually forcing us to upgrade to a more expensive object storage plan.

# Alternatives

We could set up multiple independent instances of the Chaos Archives backend, as did the creators of https://elpisgarten.de/, who set up their own customized website for the German Light community. However, that would increase hosting costs and require automation to update all deployed instances of client and server code in sync (and run database migrations on all instances in sync). It would also require either having separate user accounts per region (which would require RPP users to log in to each region separately), or require moving user accounts to a separate authentication server, which would needlessly complicate backend architecture.