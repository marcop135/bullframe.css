# Changelog

- **Format:** Based on [Keep a Changelog](https://keepachangelog.com).
- **Voice:** Use the imperative, like a commit message. Write add, fix, increase, force, not added, fixed, increased, forced.
- **Length:** Keep each bullet on one line, max 120 characters (link URLs do not count toward the cap, only the visible text does).
- **Links:** Add inline markdown links for related PRs, docs, and external references when they help the reader.

## [Unreleased]

### Changed

- Update Playwright to 1.66.1 and setup-node to 7.2.0 ([#160](https://github.com/marcop135/bullframe.css/issues/160)).

### Security

- Update glob, minimatch, domutils, css-select and css-what in the CSS build tools to clear audit advisories ([#160](https://github.com/marcop135/bullframe.css/issues/160)).
- Build the docs with Vite 6.4.6 to clear the Vite and esbuild advisories ([#160](https://github.com/marcop135/bullframe.css/issues/160)).

## [7.1.0] - 2026-12-14

### Security

- Update glob to 14.0.9 and minimatch to 11.0.13 in the CSS build tools ([#152](https://github.com/marcop135/bullframe.css/pull/152)).

### Fixed

- Stop HTML validation from loading a parent checkout's configuration in nested worktrees ([#151](https://github.com/marcop135/bullframe.css/pull/151), [#149](https://github.com/marcop135/bullframe.css/issues/149)).

### Changed

- Show how to style a booking form without classes and link to browser support in the README ([#147](https://github.com/marcop135/bullframe.css/pull/147), [#152](https://github.com/marcop135/bullframe.css/pull/152)).
- Update Vite to 7.3.8, PostCSS to 8.5.35 and Playwright to 1.66.0 ([#152](https://github.com/marcop135/bullframe.css/pull/152)).
- Install skills for Grok Build with `--target grok` or a `.grok` directory. Keep `--target cursor` available ([#150](https://github.com/marcop135/bullframe.css/pull/150), [#148](https://github.com/marcop135/bullframe.css/issues/148)).

## [7.0.3] - 2026-11-26

### Changed

- Docs: drop bold CDN labels, the skills triad, and the llms.txt fragment line ([#136](https://github.com/marcop135/bullframe.css/pull/136)) ([#135](https://github.com/marcop135/bullframe.css/issues/135)).

## [7.0.2] - 2026-11-09

### Changed

- Improve the docs: correct breakpoints, form states, print scope and ARIA patterns, and document missing classes ([#132](https://github.com/marcop135/bullframe.css/pull/132)).

### Fixed

- Keep `.bf-disabled` text fields dark and readable when utilities load after a dark build ([#132](https://github.com/marcop135/bullframe.css/pull/132)) ([#131](https://github.com/marcop135/bullframe.css/issues/131)).
- Keep kitchen sink build notes readable in dark mode ([#132](https://github.com/marcop135/bullframe.css/pull/132)) ([#131](https://github.com/marcop135/bullframe.css/issues/131)).

## [7.0.1] - 2026-11-07

### Security

- Update dev dependencies (Playwright, sharp, Vite, glob) and clear 12 of 19 npm audit advisories ([#128](https://github.com/marcop135/bullframe.css/pull/128)).

## [7.0.0] - 2026-11-06 - BREAKING CHANGES

### Added

- Docs: [Migration v6 to v7](docs/migration-v7.md) with the full old-to-new token table ([#118](https://github.com/marcop135/bullframe.css/pull/118)).

### Changed

- BREAKING: name colours by role (`--bf-color-primary`), not hue, in light and dark builds. See [Migration v6 to v7](docs/migration-v7.md) ([#118](https://github.com/marcop135/bullframe.css/pull/118)).
- Declare light tokens on `:where(:root)`: `:root` overrides win even when `bullframe-utilities.css` loads later ([#118](https://github.com/marcop135/bullframe.css/pull/118)).
- Docs: rewrite [CSS Variables](docs/variables.md) as role tables and list dark hooks in the API reference ([#118](https://github.com/marcop135/bullframe.css/pull/118)).
- Skills: load in Claude, Cursor, and Codex from one copy and move extra frontmatter under `metadata` ([#111](https://github.com/marcop135/bullframe.css/issues/111)).

### Removed

- BREAKING: hue tokens (`--bf-blue`, `--bf-gray-light`, ...), the `--bf-dark-*` set, `--bf-focus-ring-color` ([#118](https://github.com/marcop135/bullframe.css/pull/118)).

### Fixed

- Restore the keyboard focus ring on buttons, radios, checkboxes and `.bf-btn` ([#118](https://github.com/marcop135/bullframe.css/pull/118)).
- Keep a focus ring on `aria-disabled="true"` controls ([#118](https://github.com/marcop135/bullframe.css/pull/118)).
- Forced-colours mode: outline focused text fields in `Highlight`, since forced colours drop their border and shadow ([#118](https://github.com/marcop135/bullframe.css/pull/118)).
- Classless dark: drive the ring colour from `--bf-color-focus-ring` so `prefers-contrast: more` applies ([#118](https://github.com/marcop135/bullframe.css/pull/118)).
- Contrast: darken muted text and captions to 4.5:1 and field, control and table borders to 3:1 on white ([#118](https://github.com/marcop135/bullframe.css/pull/118)).
- Docs: keep Safari's Adaptive Dark Mode from darkening the docs when the light theme is chosen ([#116](https://github.com/marcop135/bullframe.css/pull/116)) ([#115](https://github.com/marcop135/bullframe.css/issues/115)).

## [6.4.2] - 2026-10-22

### Added

- Add npm keywords matching the GitHub topics ([#97](https://github.com/marcop135/bullframe.css/pull/97)).

### Fixed

- Docs: let search engines crawl `/kitchen-sink/` so its `noindex` applies ([#98](https://github.com/marcop135/bullframe.css/pull/98)) ([#110](https://github.com/marcop135/bullframe.css/issues/110)).

## [6.4.1] - 2026-10-16

### Fixed

- Docs: report self-hosted Matomo page views to the docs site's own property ([#94](https://github.com/marcop135/bullframe.css/pull/94), [#109](https://github.com/marcop135/bullframe.css/issues/109)).

## [6.4.0] - 2026-10-16

### Added

- Docs: cookieless, self-hosted Matomo as `/matomo.js`, counting client-side navigations too ([#91](https://github.com/marcop135/bullframe.css/pull/91), [#109](https://github.com/marcop135/bullframe.css/issues/109)).
- Docs: [`/privacy`](https://bullframecss.marcopontili.com/privacy) notice, linked from the footer, every doc page, and `llms.txt` ([#91](https://github.com/marcop135/bullframe.css/pull/91), [#109](https://github.com/marcop135/bullframe.css/issues/109)).
- Docs: per-page `canonical` and `og:url`, and `/.well-known/security.txt` ([#91](https://github.com/marcop135/bullframe.css/pull/91)).

### Security

- Docs CSP allows self-hosted Matomo in `script-src`, `connect-src`, and `img-src` ([#91](https://github.com/marcop135/bullframe.css/pull/91), [#109](https://github.com/marcop135/bullframe.css/issues/109)).

## [6.3.1] - 2026-10-13

### Fixed

- Keep the pack-time README stash out of the npm tarball ([#87](https://github.com/marcop135/bullframe.css/pull/87)).

## [6.3.0] - 2026-10-13

### Added

- Agent skills: [`bullframe-theming`](docs/agent-skills.md), [`bullframe-media`](docs/agent-skills.md), [`bullframe-components`](docs/agent-skills.md) ([#84](https://github.com/marcop135/bullframe.css/pull/84), [#107](https://github.com/marcop135/bullframe.css/issues/107)).

### Fixed

- npm README ships the light hero only; GitHub keeps light/dark theme images ([#85](https://github.com/marcop135/bullframe.css/pull/85)).

## [6.2.2] - 2026-10-02

### Changed

- README, OG, and social images use the shared repo-brand kit ([#74](https://github.com/marcop135/bullframe.css/pull/74)).

### Removed

- HTML-scene brand image generator ([#74](https://github.com/marcop135/bullframe.css/pull/74)).

### Fixed

- Built CSS banners, the skills index, and docs CDN + SRI snippets report 6.2.2 ([#76](https://github.com/marcop135/bullframe.css/pull/76)).

### Security

- Docs site: CSP, HSTS, X-Frame-Options, nosniff, Referrer-Policy, COOP ([#73](https://github.com/marcop135/bullframe.css/pull/73), [#108](https://github.com/marcop135/bullframe.css/issues/108)).

## [6.2.1] - 2026-09-29

### Changed

- Shorter README install, CDN, and agent skills sections ([#70](https://github.com/marcop135/bullframe.css/pull/70)).
- Renamed docs "AI skills" to "agent skills" (`/agent-skills`; `/ai-skills` redirects) ([#70](https://github.com/marcop135/bullframe.css/pull/70)).
- Docs `color-scheme` (meta + CSS pins on `html` / `html.dark`, synced with the appearance toggle) and light/dark `theme-color` ([#70](https://github.com/marcop135/bullframe.css/pull/70)).

### Fixed

- Docs deploys reach returning visitors without a hard refresh ([#70](https://github.com/marcop135/bullframe.css/pull/70), [#106](https://github.com/marcop135/bullframe.css/issues/106)).
- Docs edit links and API source links pointed at a deleted `v6` branch ([#70](https://github.com/marcop135/bullframe.css/pull/70), [#106](https://github.com/marcop135/bullframe.css/issues/106)).
- Leftover legacy CSS files no longer linger in the docs public tree ([#70](https://github.com/marcop135/bullframe.css/pull/70)).

## [6.2.0] - 2026-09-29

### Added

- AI agent skills: `bullframe-core`, `bullframe-landing-page`, `bullframe-forms`, `bullframe-docs-page`, `bullframe-convert`; `npx bullframe.css skills install` (Claude, Cursor, Codex) ([#65](https://github.com/marcop135/bullframe.css/pull/65), [#107](https://github.com/marcop135/bullframe.css/issues/107)).
- Generated `api.json` (`.bf-*` classes, `--bf-*` tokens) in the package and at `/api.json` ([#65](https://github.com/marcop135/bullframe.css/pull/65), [#107](https://github.com/marcop135/bullframe.css/issues/107)).
- AI skills docs page; docs site 404 page ([#65](https://github.com/marcop135/bullframe.css/pull/65), [#107](https://github.com/marcop135/bullframe.css/issues/107)).
- `npm run test:e2e:sync-from-ci` to copy Playwright linux baselines from a CI run artifact ([#65](https://github.com/marcop135/bullframe.css/pull/65)).

### Changed

- npm publish is manual from the release tag; **Publish to npm** is `workflow_dispatch` only (no `release: published` trigger) ([#65](https://github.com/marcop135/bullframe.css/pull/65)).

### Fixed

- Non-existent classes in Grid, Cards, Spacing, and Text docs ([#65](https://github.com/marcop135/bullframe.css/pull/65), [#107](https://github.com/marcop135/bullframe.css/issues/107)).
- Wrong v6 token names in the migration guide ([#65](https://github.com/marcop135/bullframe.css/pull/65), [#107](https://github.com/marcop135/bullframe.css/issues/107)).

### Security

- Explicit `permissions: contents: read` on CI, Deploy docs, and Skills eval workflows ([#65](https://github.com/marcop135/bullframe.css/pull/65), [#107](https://github.com/marcop135/bullframe.css/issues/107)).

## [6.1.0] - 2026-09-14

### Added

- CSS variables `--bf-focus-ring-color`, `--bf-focus-ring-width`, `--bf-focus-ring-offset` ([#61](https://github.com/marcop135/bullframe.css/pull/61), [#104](https://github.com/marcop135/bullframe.css/issues/104)).
- `.bf-skip-link`, `.bf-focusable`, `.bf-scheme-*`, `.bf-target-size`, `.bf-accent-native` ([#61](https://github.com/marcop135/bullframe.css/pull/61), [#104](https://github.com/marcop135/bullframe.css/issues/104)).
- `@supports` for `text-wrap: balance` and `scrollbar-gutter: stable` ([#61](https://github.com/marcop135/bullframe.css/pull/61)).

### Changed

- README: install, CDN, examples; unversioned CDN (docs stay pinned + SRI) ([#61](https://github.com/marcop135/bullframe.css/pull/61)).
- README, hero, OG, and social preview images regenerated from one source (`npm run brand:images`) ([#62](https://github.com/marcop135/bullframe.css/pull/62)).

### Removed

- Dead UA+ rules that never applied inside `@layer` ([#61](https://github.com/marcop135/bullframe.css/pull/61)).

### Fixed

- `caption` and `progress` in classless always-dark ([#61](https://github.com/marcop135/bullframe.css/pull/61)).
- Accessibility markup in the kitchen sink and examples ([#61](https://github.com/marcop135/bullframe.css/pull/61)).
- Docs site cache headers, so a new release reaches returning visitors ([#63](https://github.com/marcop135/bullframe.css/pull/63), [#106](https://github.com/marcop135/bullframe.css/issues/106)).

## [6.0.0] - 2026-07-31 - BREAKING CHANGES

### Added

- Brand identity for docs and README: mascot, logo, favicons, hero illustrations and OG/social imagery ([#58](https://github.com/marcop135/bullframe.css/pull/58)).
- Opt-in font-smoothing, reduced-motion utilities, stronger focus / ARIA defaults ([#58](https://github.com/marcop135/bullframe.css/pull/58)).
- Progressive `@supports` gates for range, `:has()` label layout, and dialog enter ([#56](https://github.com/marcop135/bullframe.css/pull/56), [#105](https://github.com/marcop135/bullframe.css/issues/105)).

### Changed

- Replaced Sass with native CSS and PostCSS (`--bf-*` tokens). See [Migration](docs/migration.md) ([#58](https://github.com/marcop135/bullframe.css/pull/58), [#103](https://github.com/marcop135/bullframe.css/issues/103)).
- Unified class-based, classless, dark, and system-default builds on one token set ([#58](https://github.com/marcop135/bullframe.css/pull/58), [#103](https://github.com/marcop135/bullframe.css/issues/103)).
- Darkened link and button blues for WCAG AA contrast ([#58](https://github.com/marcop135/bullframe.css/pull/58), [#103](https://github.com/marcop135/bullframe.css/issues/103)).
- Replaced the [docs site](https://bullframecss.marcopontili.com/) with VitePress; kitchen sink at `/kitchen-sink/` ([#58](https://github.com/marcop135/bullframe.css/pull/58)).
- Documented browser support against Browserslist `defaults` ([#58](https://github.com/marcop135/bullframe.css/pull/58)).

### Removed

- Sass sources and the Sass build path ([#58](https://github.com/marcop135/bullframe.css/pull/58), [#103](https://github.com/marcop135/bullframe.css/issues/103)).
- Standalone `*-dark-prefers` and helper dist entries (`variables*`, `utility-global-dark*`); dark/system behavior lives in the seven builds ([#58](https://github.com/marcop135/bullframe.css/pull/58), [#103](https://github.com/marcop135/bullframe.css/issues/103)).
- `bullframe-modern.css` and the `bullframe.css/modern` export ([#58](https://github.com/marcop135/bullframe.css/pull/58)).
- Legacy IE / Edge hacks ([#58](https://github.com/marcop135/bullframe.css/pull/58)).

### Fixed

- Dialog min-width on narrow viewports, reduced-motion fades, backdrop color, gated transition APIs ([#58](https://github.com/marcop135/bullframe.css/pull/58)).

## 5.1.0 - (July 08, 2025)

- Applied the `:where` pseudo-class to normalize form element specificity to `0`
- Resolved issues with Sass source map generation
- Documented one-page demo and CodePen collection in [`README.md`](https://github.com/marcop135/bullframe.css/blob/develop/README.md)

## 5.0.1 - (July 07, 2025)

- Added missing LICENSE file and [`.github/`](https://github.com/marcop135/bullframe.css/blob/develop/.github/) folder

## 5.0.0 (July 07, 2025) - BREAKING CHANGES

- Dropped IE support ([#45](https://github.com/marcop135/bullframe.css/issues/45))
- Removed Sass 1.45+ deprecated features ([details](https://sass-lang.com/documentation/breaking-changes/import/)) ([#44](https://github.com/marcop135/bullframe.css/issues/44))
- Switched build tool from Gulp to [Vite](https://vite.dev) ([#39](https://github.com/marcop135/bullframe.css/issues/39))
- Reorganized Sass architecture for better clarity
- Added `<dialog>` normalization with basic styling
- Refreshed HTML demo page with new examples
- Streamlined [`README.md`](https://github.com/marcop135/bullframe.css/blob/develop/README.md) copy and layout
- Updated all npm dependencies
- Updated stylelint, html-validate, and prettier configs
- Ensured HTML demo page passed W3C validation

## 4.2.2 (May 28, 2025)

- Removed text indentation from table contents
- Corrected table border color inheritance
- Updated stylelint configuration and removed deprecated package
- Clearly defined browser support in [`README.md`](https://github.com/marcop135/bullframe.css/blob/develop/README.md)
- Removed attempted support for GitHub Packages
- Added maps to npm package
- Ignored more common files in npm package

## 4.2.1 (April 26, 2025)

- Fixed and simplified `/docs` directory structure
- Removed screenshots and screencasts from repository to speed npm installation ([#43](https://github.com/marcop135/bullframe.css/issues/43))
- Started support for GitHub Packages registry

## 4.2.0 (April 14, 2025)

- Added support for Netlify deploy

## 4.1.2 (February 23, 2024)

- Updated all npm dependencies
- Fixed typos in README.md

## 4.1.1 (August 31, 2023)

- Updated all npm dependencies
- Improved documentation

## 4.1.0 (August 30, 2023)

- Moved from `dark-prefers` to `system-default` (no breaking changes)
- Updated `.browserlistrc`
- Cleaned up and improved [`README.md`](https://github.com/marcop135/bullframe.css/blob/develop/README.md)

## 4.0.1 (August 12, 2022)

- Updated `.browserlistrc`
- Updated [`package.json`](https://github.com/marcop135/bullframe.css/blob/develop/package.json) description and tags

## 4.0.0 (August 11, 2022) - BREAKING CHANGES

- Dropped support for IE8, IE9, and IE10
- Upgraded all npm packages to latest minor and major versions (e.g. gulp-sass v5)
- Cleaned up [`README.md`](https://github.com/marcop135/bullframe.css/blob/develop/README.md)

## 3.8.2 (June 26, 2021)

- Upgraded cssnano, autoprefixer, and postcss plugins to major versions [(a6a9ecc)](https://github.com/marcop135/bullframe.css/commit/a6a9ecc3b52a30e1a5c4408967268d22f46a8e2c)
- Cleaned up [`README.md`](https://github.com/marcop135/bullframe.css/blob/develop/README.md)

## 3.8.1 (June 22, 2021)

- Fixed missing compiled CSS files

## 3.8.0 (June 22, 2021) - BREAKING CHANGES

- Reverted html/body `height` and `body` `min-height` to `auto` to avoid scrollbar issues
- Added support for Skypack CDN
- Added Synk vuln badge in [`README.md`](https://github.com/marcop135/bullframe.css/blob/develop/README.md)

## 3.7.0 (April 24, 2021) - BREAKING CHANGES

- Set html/body `height` and `body` `min-height` to `100%` for backgrounds and centering [(8239677)](https://github.com/marcop135/bullframe.css/)
- Added missing margin/padding spacing utilities to `utility-spacing.scss` [(e1cdf4c)](https://github.com/marcop135/bullframe.css/commit/e1cdf4ccfd70662a3d1babe2d5d0457b8ef6e569)
- Removed W3C-invalid CSS properties/values from SCSS files [(2791b83)](https://github.com/marcop135/bullframe.css/commit/2791b83eab872abe92a2fd6cc3b3bc8d684fcc36)
- Added Sass [@debug](https://sass-lang.com/documentation/at-rules/debug) rule to debugging utility [(969fcf3c)](https://github.com/marcop135/bullframe.css/commit/969fcf3ccb474f5bc5888841d479216b3e54de0a)

## 3.6.0 (March 16, 2021)

- Added new flexbox utilities to `_utility-layout.scss` (IE10+)
- Added new `filter` utility module (not IE/Opera Mini)
- Added new `bf-position-sticky` utility class (not IE)
- Improved ARIA roles in `_misc-accessibility.scss`
- Removed touch action manipulation defaults in IE10
- Purged `white-space` declarations from multiline text truncate utilities

## 3.5.0 (February 09, 2021)

- Added flexbox grid system mixins (IE10+)
- Added flexbox align utility (IE10+)
- Added multiline text truncate mixin and utility using `line-clamp` (not IE)
- Added new `z-index` utility
- Added extra debugging utility test for performance (thanks @tkadlec)

## 3.4.5 (February 08, 2021)

- Moved SCSS and `Gulpfile.js` from double to single quotes
- Added Prettify formatting support

## 3.4.4 (February 04, 2021)

- Added missing classless/classless-ie10+ dark/dark-prefers builds

## 3.4.3 (January 28, 2021)

- Added missing center alignment for `.bf-display-block-center` utility

## 3.4.2 (January 27, 2021)

- Added missing ie10+ builds for dark and dark-prefers

## 3.4.1 (January 24, 2021)

- Added missing v3.4.0 [`CHANGELOG.md`](https://github.com/marcop135/bullframe.css/blob/develop/CHANGELOG.md)

## 3.4.0 (January 24, 2021)

- Added `input range` styling in modern browsers only
- Updated video source paths per MDN [#22](https://github.com/marcop135/bullframe.css/issues/22)

## 3.3.9 (November 29, 2020)

- Fixed broken anchors and URLs in [`README.md`](https://github.com/marcop135/bullframe.css/blob/develop/README.md)

## 3.3.8 (November 29, 2020)

- Improved [`README.md`](https://github.com/marcop135/bullframe.css/blob/develop/README.md) fixes
- Reinforced mixins declarations

## 3.3.7 (November 27, 2020)

- Removed IE8-9 hacks, created IE10+ builds
- Fixed missing `!important` in `.bf-sr-only.focusable`

## 3.3.6 (November 20, 2020)

- Added new anchors normalization styles
- Improved focus outline contrast in dark mode

## 3.3.5 (September 27, 2020)

- Reverted latest grid system column fixes
- Added more table normalization styles
- Added more webkit form normalization styles

## 3.3.4 (September 03, 2020)

- Added utilities reference in [`README.md`](https://github.com/marcop135/bullframe.css/blob/develop/README.md)
- Fixed grid system bug related to `.bf-col-3` and `.bf-col-4`
- Added GitHub Packages support
- Added UNPKG CDN in [`README.md`](https://github.com/marcop135/bullframe.css/blob/develop/README.md)

## 3.3.3 (July 22, 2020)

- Bumped version to fix npm registry

## 3.3.2 (July 22, 2020)

- Deprecated version to fix npm publish error

## 3.3.1 (July 22, 2020)

- Fixed "What's included" and "Gulp.js" sections in [`README.md`](https://github.com/marcop135/bullframe.css/blob/develop/README.md)
- Fixed JSDelivr [`package.json`](https://github.com/marcop135/bullframe.css/blob/develop/package.json) settings
- Minor code improvements

## 3.3.0 (July 09, 2020)

- Changed grid container max-width to 1140px + gutters ([#18](https://github.com/marcop135/bullframe.css/pull/18))
- Changed margin/padding utilities naming ([#18](https://github.com/marcop135/bullframe.css/pull/18))
- Added refinements to `.bf-table` and `.bf-table-responsive` utilities ([#18](https://github.com/marcop135/bullframe.css/pull/18))
  - Added zebra striping utility
- Added more `font-weight` utilities ([#18](https://github.com/marcop135/bullframe.css/pull/18))
- Added more width-related utilities ([#18](https://github.com/marcop135/bullframe.css/pull/18))
- Changed JSDelivr CDN paths from GitHub to npm ([#18](https://github.com/marcop135/bullframe.css/pull/18))
- Updated screenshots and screencasts files ([#18](https://github.com/marcop135/bullframe.css/pull/18))
- Added GitHub, Gulp, npm and Sass minor improvements ([#18](https://github.com/marcop135/bullframe.css/pull/18))

## 3.2.0 (June 16, 2020)

- Changed grid gutter width to match Bootstrap Grid
- Added support for RTL [#12](https://github.com/marcop135/bullframe.css/issues/12)
- Added `datalist` normalization [#13](https://github.com/marcop135/bullframe.css/issues/13)
- Added `progress` normalization
- Added dark theme scrollbars normalization
- Added webkit/blink/gecko/trident screenshots/screencasts
- Added quick overview of the utilities in [`README.md`](https://github.com/marcop135/bullframe.css/blob/develop/README.md)
- Added more examples in `index.html`
- Added SCSS file structure improvements
- Added responsive typography improvements
- Added form states (e.g. `:invalid`) improvements [#14](https://github.com/marcop135/bullframe.css/issues/14)

## 3.1.0 (May 06, 2020)

- Added proper `<input type=range>` styling
- Added `<kbd>` element normalization
- Added `<hr>` element normalization
- Added `<summary>` element normalization
- Added `<details>` element normalization
- Added `abbr` element normalization
- Added webkit dark scrollbars normalization
- Added support for `.dark` and `.dark-prefers`
- Updated README with utility list and examples

## 3.0.2 (March 20, 2020)

- Fixed wrong CSS for webkit scrollbars in `.dark` theme
- Updated README

## 3.0.1 (March 06, 2020)

- Fixed README typo
- Added `.bf-dark` class

## 3.0.0 (18 May 2020)

- Converted CSS to SCSS (Sass architecture refactoring)
- Added `gulp.js` file processing
- Added CSS BEM syntax
- Added npm and CDN support
- Added dark mode
- Added new test page, HTML snippets, screenshots
- Extended browser compatibility list
- Added proxy browser support
- Added logo, Travis CI, utility class isolation
- Added reduced motion support and responsive typography
- Added custom selects, radios, checkboxes
- Added much more info in README, CONTRIBUTING.md, CODE_OF_CONDUCT.md

## 2.9.0 (13 April 2020)

- Added Linux OS support to native font stack

## 2.8.2 (09 April 2020)

- Added `label` normalization
- Updated HTML demo content

## 2.8.1 (03 April 2020)

- Added [`README.md`](https://github.com/marcop135/bullframe.css/blob/develop/README.md) info
- Updated browser compatibility list

## 2.8.0 (22 March 2020)

- Prettified HTML demo and CSS
- Removed unsupported `datetime` input
- Added CSS map
- Updated browser compatibility list
- Added more comments

## 2.7.0 (17 March 2020)

- Disabled form elements pointer-events
- Removed previous `progress` normalization
- Refactored `:focus` state

## 2.6.3 (13 March 2020)

- Fixed IE table-responsive scrollbar bug
- Removed buttons' `:active` styles
- Added GitHub sponsor info
- Added YouTube no-cookie iframe

## 2.6.2 (11 March 2020)

- Added support for `font-variant` ligatures

## 2.6.1 (04 March 2020)

- Added `meta` tag for web app

## 2.6.0 (29 February 2020)

- Added support for `:focus-visible` styles

## 2.5.0 (22 February 2020)

- Refactored `::placeholder` support for better cross-browser compatibility

## 2.4.0 (19 February 2020)

- Removed custom radio buttons and checkboxes
- Added `:checked` form input normalization

## 2.3.0 (14 February 2020)

- Refactored HTML input styles
- Improved default button appearance

## 2.2.0 (09 February 2020)

- Added full table component normalization
- Added `:focus-visible` support

## 2.1.0 (04 February 2020)

- Added table component normalization
- Fixed horizontal scrollbar bug in forms

## 2.0.0 (28 January 2020)

- Changed project name from `bulldog.css` to `bullframe.css`
- Refactored for modularity, moved all SCSS components to separate files
- Improved performance
- Improved documentation

## 1.6.3 (31 January 2014)

- Added `vertical-align` normalization on multiple elements
- Fixed `pre` overflow bug in all browsers
- Added `progress` element normalization
- Added focused input support

## 1.6.2 (29 December 2013)

- Updated JS Bin demo URL
- Improved HTML demo structure
- Enhanced `inline-block` class
- Added Google Maps `embed` `box-sizing` fix

## 1.6.1 (27 December 2013)

- Updated monospaced font stack
- Added WebKit date, month, and week input normalization

## 1.6.0 (05 December 2013)

- Added Bootstrap v3 success button styles
- Introduced new `display` utility classes
- Updated CSS hacks reference
- Added browser compatibility list
- Emulated `box-shadow` on IE8

## 1.5.2 (21 October 2013)

- Recompiled `select` element data URI images
- Added new base font stack
- Fixed IE8+ grid system bugs
- Fixed IE10 `table-responsive` overflow issue

## 1.5.1 (07 October 2013)

- Added support for `rem` units
- Moved `line-height` normalization from `body` to `html`
- Added IE8 button fixes
- Set vertical rhythm base number to 1.5

## 1.5.0 (13 September 2013)

- Normalized `label` element
- Fixed button display in Firefox
- Renamed helper classes
- Minor bug fixes and test file improvements

## 1.4.3 (01 August 2013)

- Added iOS4+ compatibility (iPhone/iPod 3GS)
- Fixed IE10 active link background color
- Normalized `canvas` vertical alignment
- Updated high-res screen media query placeholder
- Clarified framework scope as a boilerplate

## 1.4.2 (04 July 2013)

- Normalized native `audio` and `video` elements

## 1.4.1 (07 June 2013)

- Added `button` line-height normalization
- Improved button appearance
- Fixed headings styles
- Full IE7 responsive grid system support

## 1.4.0 (30 May 2013)

- Updated vertical rhythm composition
- Styled `readonly` and `disabled` form elements
- Fixed IE7 and IE8 grid system bugs
- Fixed `select` element bugs
- Fixed IE7 `pre` formatting
- Improved form element `:focus` styles

## 1.3.2 (17 May 2013)

- Added WebKit CSS hack for `select`
- Added flexible video class

## 1.3.1 (14 May 2013)

- Added IE9+ CSS hacks
- Normalized `blockquote`
- Added `super-clearfix` class to fix IE7 float issues

## 1.3.0 (07 May 2013)

- Changed grid system `display` from `inline-block` to `block`
- Added grid system `float` to fix YUI3 bugs

## 1.2.0 (26 April 2013)

- Added custom responsive table classes

## 1.1.2 (21 March 2013)

- Merged grid system fixes from YUI3 v3.9.0

## 1.1.1 (20 March 2013)

- Fixed `optgroup` display bug

## 1.1.0 (19 March 2013)

- Added normalization for `address` and headings
- Extended grid system styles
- Enhanced styled list classes
- Added more CSS hacks reference
- Added WordPress core styles normalization
- Added `button` normalization
- Updated JS Bin demo URL

## 1.0.2 (12 March 2013)

- Fixed accessibility bugs related to form layout display

## 1.0.1 (12 March 2013)

- Added IE7, IE8, IE9+ CSS hacks
- Normalized `optgroup` font-family
- Set `html` word-wrap to `break-word`
- Fixed legend line wrapping for IE7+ and Firefox 4+
- Removed `width: 100%` from `audio`
- Removed bottom margin from `audio` and `video`

## 1.0.0 (19 February 2013)

- First public release
- Initial commit on 19 November 2012
- Framework aimed to kickstart cross-browser responsive HTML/CSS development

[Unreleased]: https://github.com/marcop135/bullframe.css/compare/v7.0.1...HEAD
[7.0.1]: https://github.com/marcop135/bullframe.css/compare/v7.0.0...v7.0.1
[7.0.0]: https://github.com/marcop135/bullframe.css/compare/v6.4.2...v7.0.0
[6.4.2]: https://github.com/marcop135/bullframe.css/compare/v6.4.1...v6.4.2
[6.4.1]: https://github.com/marcop135/bullframe.css/compare/v6.4.0...v6.4.1
[6.4.0]: https://github.com/marcop135/bullframe.css/compare/v6.3.1...v6.4.0
[6.3.1]: https://github.com/marcop135/bullframe.css/compare/v6.3.0...v6.3.1
[6.3.0]: https://github.com/marcop135/bullframe.css/compare/v6.2.2...v6.3.0
[6.2.2]: https://github.com/marcop135/bullframe.css/compare/v6.2.1...v6.2.2
[6.2.1]: https://github.com/marcop135/bullframe.css/compare/v6.2.0...v6.2.1
[6.2.0]: https://github.com/marcop135/bullframe.css/compare/v6.1.0...v6.2.0
[6.1.0]: https://github.com/marcop135/bullframe.css/compare/v6.0.0...v6.1.0
[6.0.0]: https://github.com/marcop135/bullframe.css/compare/v5.1.0...v6.0.0
