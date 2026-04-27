<!--
  Org-level README for `hugo-tools` on GitHub.

  Deploy by placing this file at:
    https://github.com/hugo-tools/.github  →  profile/README.md
  (a public repo named `.github` in the org, with the README at
  profile/README.md is the convention GitHub picks up automatically).
-->

# hugo-tools

> Tools that make authoring [Hugo](https://gohugo.io/) sites nicer —
> for editors, theme authors, and the people who maintain both.

Hugo is a great static-site generator with a sharp edge for editors:
front-matter is YAML/TOML/JSON, content is Markdown with shortcodes,
data lives in CSV/JSON, themes pull params from any of three different
files. CMS layers usually solve one slice and lose the rest.
**hugo-tools** is the home of projects that try to fix that.

---

## Projects

### [hugo-studio](https://github.com/hugo-tools/hugo-studio) — desktop editor

A native desktop app (macOS / Windows / Linux) built with Tauri 2 + React
that covers the whole site — content, menus, data, theme files, media,
git, live preview — behind schema-driven forms. Format-preservation is
non-negotiable: edits keep your TOML / YAML / JSON byte-for-byte intact
when they don't need to change.

[![Latest release](https://img.shields.io/github/v/release/hugo-tools/hugo-studio?include_prereleases&display_name=tag&color=blue)](https://github.com/hugo-tools/hugo-studio/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/hugo-tools/hugo-studio/blob/main/LICENSE)

### [wp2static](https://github.com/hugo-tools/wp2static) — WordPress → Hugo / Jekyll migration

A Python tool that streams a `mysqldump` of a WordPress site and emits
a Hugo or Jekyll content tree on the other side: posts and pages with
proper front matter, `[caption]` / `[gallery]` / FinalTiles
shortcodes resolved to first-class gallery directives, Elementor
content rendered to plain HTML, optional theme scaffolding (PHP →
Liquid for Jekyll, PHP → `html/template` for Hugo). Distributed as a
GHCR container so you can run it without cloning or building.

[![Container](https://img.shields.io/badge/ghcr.io-hugo--tools%2Fwp2static-24c8db)](https://github.com/hugo-tools/wp2static/pkgs/container/wp2static)

### Coming soon

- **hugo-studio-plugins** — a Hugo-powered marketplace of community
  plugins for the editor (custom tabs, field renderers, data-format
  handlers, shortcode pickers). Each plugin is just an entry in a
  Hugo content tree; the editor browses the marketplace's JSON feed.
- **Individual plugins** — small repos under this org that demonstrate
  the plugin API and serve as scaffolds for new ones.

---

## Why an org

The editor and the marketplace each have their own surface area, their
own release cadence, and their own contributors. Splitting them across
repos under one org keeps the boundaries clean while making it easy to
find the whole stack from one place.

## Get involved

- **Use it.** Download Hugo Studio from the
  [latest release](https://github.com/hugo-tools/hugo-studio/releases/latest)
  and point it at one of your sites.
- **Author a theme schema.** Drop a
  [`.hugoeditor/theme-schema.json`](https://github.com/hugo-tools/hugo-studio/blob/main/README.md#for-theme-authors-hugoeditortheme-schemajson)
  into your theme so editors get a real form for your params instead
  of inferred fields.
- **File a bug or a feature request.** Issue templates live in each
  repo; for cross-cutting ideas the
  [Discussions](https://github.com/hugo-tools/hugo-studio/discussions)
  on the editor repo are the catch-all for now.
- **Build a plugin.** When the API lands (v1.11), watch this space —
  we'll publish the plugin SDK and a starter template here.

## License

Each project picks its own license; the editor is
[MIT](https://github.com/hugo-tools/hugo-studio/blob/main/LICENSE).
Hugo itself is a separate project under Apache-2.0.
