# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Versions carry the LearnHouse version plus our revision slot (`2.0.1-r0`,
`2.0.1-r1`, ...). Earlier `1.4.5` releases dropped the leading `1.` and shipped
as `4.5.N`.

Each entry also names the pinned upstream commit on its own line under the
heading.

## Unreleased

LearnHouse 2.0.1 at learnhouse/learnhouse@ef160e5

### Changed

- Updated upstream LearnHouse from `1.4.5` dev (`57abad4`) to stable `2.0.1`
  (`ef160e5`, including the `2.0.0` and `2.0.1` releases and their database
  migrations).
- Restacked the Kinescope and OIDC SSO patch series onto `2.0.1`, keeping
  upstream's `OSS_BLOCKED_FEATURES` additions (`analytics`, `custom_domains`)
  and regenerating the SDK OpenAPI schemas.
- Switched our release tags from `4.5.N` to `<upstream>-rN` (`2.0.1-r0`, plus
  moving `2.0.1`, `2.0`, `2`, `rolling` container tags).
- Matched upstream `2.0.1`'s toolchain pins (`bun 1.4.5`, `node 26.15.0`).

## 4.5.5 - 2026-11-28

LearnHouse 1.4.5 at learnhouse/learnhouse@57abad4 (dev)

### Changed

- An SSO sign-in lands on the page that asked for it (the login page's
  `?next`, such as the MCP consent screen), through a two-factor challenge too.

### Security

- The SSO state is bound to the browser that started the sign-in (httpOnly
  `LH_sso_state` cookie): a callback link carrying someone else's code no longer
  signs the reader in as that person.

## 4.5.4 - 2026-11-28

LearnHouse 1.4.5 at learnhouse/learnhouse@57abad4 (dev)

### Changed

- With "exempt users who sign in via Google or SSO" on, an SSO sign-in no
  longer asks for a LearnHouse two-factor code: the identity provider's second
  factor counts. Password sign-in still asks.

### Fixed

- An SSO sign-in that does ask for a code went to `/auth/login`, a 404 from
  outside; it now opens `/login`.

## 4.5.3 - 2026-11-28

LearnHouse 1.4.5 at learnhouse/learnhouse@57abad4 (dev)

### Fixed

- SSO refused the instance's first admin with `platform_sign_in_required`: the
  installer makes that account backoffice staff, and the backoffice rule now
  applies only on multi-organization instances.

## 4.5.2 - 2026-11-28

LearnHouse 1.4.5 at learnhouse/learnhouse@57abad4 (dev)

### Added

- Single sign-on with OpenID Connect (and WorkOS, untested) in the community
  build: the API side LearnHouse moved into its Enterprise Edition, restored
  from its last public version and moved onto today's sign-in path (two-factor,
  session provenance, custom domains). The web app's SSO settings, button and
  callback page are no longer hidden.
- An existing account signs in through SSO when SSO created it, or when it
  belongs to this organization alone, its email is in an allowed domain and
  the identity provider marks it verified. Backoffice accounts never do.

## 4.5.1 - 2026-11-28

LearnHouse 1.4.5 at learnhouse/learnhouse@57abad4 (dev)

### Changed

- Rebased on upstream dev, which adds a video provider extension point
  (learnhouse/learnhouse#1352): Vimeo and Loom links, resume, trim and
  transcripts for every external video.
- The Kinescope series is cut on that extension point. The API side is
  upstream's own Kinescope support from #1352, which upstream dropped again in
  ec9ebed5a; the web side registers a Kinescope provider in the open-source
  provider list instead of patching the player and dialogs.
- Kinescope ids follow upstream's rule, so UUID ids (with dashes) are accepted.

### Added

- Kinescope playback gets resume, playback rate and the seek/getTime controls
  through the provider's player.
- Kinescope links in LMS course import (HTML iframes and video tags).
- The migration docs list every external video type, Loom included.

## 4.5.0 - 2026-11-22

LearnHouse 1.4.5 at learnhouse/learnhouse@dde7c8e (dev)

### Added

- Kinescope as an external video type in the API (`type: "kinescope"`), with
  the docs and SDK schema.
- Kinescope embeds in the editor's Embed block, the Embed activity and the AI
  tools' `embed` fence, in both provider tables (web and API).
- Kinescope as a video activity source, played through Kinescope's IFrame
  Player API with progress, completion, the notes clock and the activity's
  start/end, autoplay and mute settings; strings in every locale.
- `kind: "kinescope"` for `create_media_activity` and `build_course`, so agents
  over MCP create Kinescope video activities.
