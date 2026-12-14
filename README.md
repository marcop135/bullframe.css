<div align="center">

<a href="https://bullframecss.marcopontili.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/marcop135/bullframe.css/main/.github/brand/readme-dark.png" />
    <img src="https://raw.githubusercontent.com/marcop135/bullframe.css/main/.github/brand/readme.png" alt="Bullframe CSS: semantic by default, any stack. The bull mascot inside nested body, main and article frames" />
  </picture>
</a>

# Bullframe CSS

Semantic by default. Any stack.

</div>

<p align="center">
  <a href="https://www.npmjs.com/package/bullframe.css"><img src="https://img.shields.io/npm/v/bullframe.css.svg?style=flat-square" alt="Latest version on npm"></a>
  <a href="https://github.com/marcop135/bullframe.css/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/marcop135/bullframe.css/ci.yml?branch=main&style=flat-square" alt="CI build status on main"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/marcop135/bullframe.css.svg?style=flat-square" alt="License: MIT"></a>
  <a href="https://www.jsdelivr.com/package/npm/bullframe.css"><img src="https://img.shields.io/jsdelivr/npm/hm/bullframe.css?style=flat-square" alt="Monthly requests on jsDelivr"></a>
  <a href="https://bullframecss.marcopontili.com"><img src="https://img.shields.io/badge/docs-bullframecss.marcopontili.com-blue?style=flat-square" alt="Documentation site"></a>
</p>

---

Bullframe gives plain HTML a consistent look in light and dark mode. One stylesheet covers typography, forms, tables, buttons and layout, with no build step or JavaScript.

To try it on a simple booking page, add the stylesheet to your `<head>`:

<!-- sri:cdn:start -->
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bullframe.css">
```
<!-- sri:cdn:end -->

Then add this to the `<body>`. Bullframe styles the heading, label and date field directly, so you don't need to add any classes.

```html
<main>
  <h1>Book a visit</h1>
  <label for="visit">Visit date</label>
  <input id="visit" type="date">
</main>
```

All seven builds target [Browserslist defaults](docs/browser-support.md), with visual tests in Chromium, Firefox and WebKit. The [changelog](CHANGELOG.md) lists recent updates.

[Check the docs →](https://bullframecss.marcopontili.com/)

## Features

- Plain HTML looks finished before you write a class
- Classless when you want clean markup; classes when you need layout control
- Light and dark out of the box, no theme script
- One stylesheet, about 8 kB gzipped: type, forms, tables, buttons, layout
- Restyle the whole page by changing a few colour tokens
- Accessibility built in: clear focus, reduced motion respect, WCAG AA defaults
- Works with any stack: drop it on a landing, docs site, or help center
- npm or CDN; nothing to compile to use it
- Agent skills for coding agents

## Examples

Ready to copy: landings, blogs, forms, docs. Plain HTML, one stylesheet.

<table>
  <tr>
    <td><a href="https://bullframecss.marcopontili.com/examples/typography/"><img src="src/docs/examples/screenshots/typography.png" alt="Typography" style="border: 1px solid #999; border-radius: 10px;" /></a></td>
    <td><a href="https://bullframecss.marcopontili.com/examples/album/"><img src="src/docs/examples/screenshots/album.png" alt="Album" style="border: 1px solid #999; border-radius: 10px;" /></a></td>
  </tr>
  <tr>
    <td><a href="https://bullframecss.marcopontili.com/examples/pricing/"><img src="src/docs/examples/screenshots/pricing.png" alt="Pricing" style="border: 1px solid #999; border-radius: 10px;" /></a></td>
    <td><a href="https://bullframecss.marcopontili.com/examples/branded/"><img src="src/docs/examples/screenshots/branded.png" alt="Branded" style="border: 1px solid #999; border-radius: 10px;" /></a></td>
  </tr>
  <tr>
    <td><a href="https://bullframecss.marcopontili.com/examples/blog/"><img src="src/docs/examples/screenshots/blog.png" alt="Blog" style="border: 1px solid #999; border-radius: 10px;" /></a></td>
    <td><a href="https://bullframecss.marcopontili.com/examples/cover/"><img src="src/docs/examples/screenshots/cover.png" alt="Cover" style="border: 1px solid #999; border-radius: 10px;" /></a></td>
  </tr>
</table>

[Browse all examples →](https://bullframecss.marcopontili.com/examples)

## Install

```bash
npm install bullframe.css
```

```js
import 'bullframe.css';
```

[Install docs →](https://bullframecss.marcopontili.com/getting-started)

### CDN

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bullframe.css">
```

[CDN docs →](https://bullframecss.marcopontili.com/getting-started)

## Agent skills

Claude Code, Codex, Grok Build, and Cursor read the skills as local Markdown files.

```bash
npx bullframe.css skills install
```

[Agent skills docs →](https://bullframecss.marcopontili.com/agent-skills)

## Builds

<details>
<summary>See all 7 variants</summary>

Seven files in `dist/css/`, each with a minified twin and a source map. Pick one; do not combine them, except utilities on top of another build.

| Build                                    | npm subpath                      | Use when                             |
| ---------------------------------------- | -------------------------------- | ------------------------------------ |
| `bullframe.css`                          | `bullframe.css`                  | Class-based, light                   |
| `bullframe-dark.css`                     | `bullframe.css/dark`             | Class-based, always dark             |
| `bullframe-system-default.css`           | `bullframe.css/system`           | Class-based, `prefers-color-scheme`  |
| `bullframe-classless.css`                | `bullframe.css/classless`        | Classless, light                     |
| `bullframe-classless-dark.css`           | `bullframe.css/classless/dark`   | Classless, always dark               |
| `bullframe-classless-system-default.css` | `bullframe.css/classless/system` | Classless, `prefers-color-scheme`    |
| `bullframe-utilities.css`                | `bullframe.css/utilities`        | `.bf-*` helpers only, no base styles |

**Classless** styles HTML tags only (no `.bf-*` classes). **Class-based** adds `.bf-*` grid, spacing, and helpers on top.

</details>

## Documentation

| Topic | |
| ----- | --- |
| [Docs](https://bullframecss.marcopontili.com/) | Home |
| [Getting started](https://bullframecss.marcopontili.com/getting-started) | Install and pick a build |
| [Examples](https://bullframecss.marcopontili.com/examples) | Page templates |
| [Kitchen sink](https://bullframecss.marcopontili.com/kitchen-sink/) | Every element in one place |
| [Variables](https://bullframecss.marcopontili.com/variables) | `--bf-*` tokens |
| [Components](https://bullframecss.marcopontili.com/components/) | Cards, modals, navigation, buttons |
| [Theming](https://bullframecss.marcopontili.com/theming) | Colours and dark mode |
| [API reference](https://bullframecss.marcopontili.com/api-reference) | Full token and class list |
| [Agent skills](https://bullframecss.marcopontili.com/agent-skills) | Skills for coding agents |
| [Changelog](./CHANGELOG.md) | Release notes |

## Contributing

See [CONTRIBUTING.md](./.github/CONTRIBUTING.md).

Bugs → [issues](https://github.com/marcop135/bullframe.css/issues).

## Author

[Marco Pontili](https://marcopontili.com)

## License

[MIT](./LICENSE)
