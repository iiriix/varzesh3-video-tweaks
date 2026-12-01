# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Firefox add-on (Manifest V3, desktop and Android) that changes the default behaviour of the Video.js
player on video.varzesh3.ir / video.varzesh3.com: unmute, turn off "auto play next", pick a quality,
set a playback speed. Plain hand-written JS, no build step, no dependencies at runtime (AMO reviewers
rely on that; keep it so).

## Commands

```sh
npm install
npm run check        # web-ext lint + unit tests; fast and offline, run before every commit
npm test             # unit tests only (node --test, Node >= 20)
node --test test/unit/player-tweaks.test.js                          # one file
node --test --test-name-pattern="fkplayer" test/unit/*.test.js       # tests matching a name
npm run test:e2e     # headless Firefox + geckodriver against the live site (needs network)
npm run build        # web-ext build -> a .zip in web-ext-artifacts/
```

e2e setup and env vars (e.g. `V3_TEST_URL` for the video page): see `test/README.md`.

## Architecture

Two content scripts on the same pages, in different JS worlds, talking through `window` CustomEvents
named `varzesh3-tweaks:*` (all JSON strings in `detail`):

- `settings-bridge.js` (isolated world, with `defaults.js`) owns `browser.storage.local`. It answers
  `request` with `settings`, re-sends `settings` on storage changes, and stores `rates` / `qualities`
  reported by the page as `playerRates` / `playerQualities`. Page events are untrusted, so it
  validates them before storing.
- `player-tweaks.js` (`"world": "MAIN"`) drives the site's own player objects, which the isolated
  world can't reach: `window.videojs`, the main player (class `fkplayer`; others such as ad players
  are skipped), the `farakavQualitySelector` plugin and the `AutoplayToggleButton` control. The site
  is a Next.js SPA that creates a new player per video, so it polls (`tick`) and runs
  each feature step until it returns true. Done-state is kept per player and per video (`videoKey`),
  and a `generation` counter per feature makes a step re-run when its setting changes.
- `options.js` builds its speed/quality dropdowns from the `playerRates` / `playerQualities` the
  content script has seen, falling back to the lists in `defaults.js`.

The quality plugin has two modes, and both paths must keep working: desktop toggles `qualityLevels()`;
"native" mode (`usesNativeQualitySwitch()`: Android, iOS, desktop Safari) swaps the source to a
variant playlist, which reloads the video, so speed has to be re-applied and playback resumed.
The e2e suite's Android run uses an Android user agent to exercise this mode.

Unmuting depends on Firefox's autoplay policy: without prior user activation it waits for the first
click/tap/key instead (`unmuteOnUserGesture`).

## Tests

- Unit tests run the real content scripts in a Node `vm` against `test/unit/fake-site.js`
  (`FakePlayer`, a fake page and a fake bridge). When the site's player changes, update
  `FakePlayer` to match it first, then the add-on.
- e2e tests are what catch changes on the live site. Results depend on the test video: some videos
  don't offer 480p/720p, which makes the "chosen quality" tests fail, and old videos may lose their
  player. If the default `VIDEO_URL` in `test/e2e/firefox.js` stops working, find a current video on
  the site's home page that offers several qualities, and update that URL and the reviewer test page
  in `AMO_LISTING.md`.

## Packaging

- Supported sites are listed in both `content_scripts[].matches` in `manifest.json`. When adding or
  removing one, also update the manifest description, `README.md`, `package.json` and
  `AMO_LISTING.md` (AMO summary max 250 chars).
- `web-ext-config.mjs` controls what goes into the package (docs, tests, config and `CLAUDE.md` are
  excluded; dotfiles such as `.github/` are excluded by web-ext itself).

## Commits

- Use Conventional Commits for commit messages and PR titles (`<type>: <lowercase description>`, e.g.
  `fix: re-apply speed after quality switch`). PRs are squash-merged with the title as the message,
  and semantic-release picks the next version from it (`feat` minor, `fix` patch, `!` major).
