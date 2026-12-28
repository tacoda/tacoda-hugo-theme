# tacoda-hugo-theme

Shared house-style theme for tacoda.dev sites. A Hugo module implementing the
letterpress, podium, and controlroom style profiles used across the site.

## Use

In a site's `hugo.toml`:

```toml
[module]
  [[module.imports]]
    path = "github.com/tacoda/tacoda-hugo-theme"
```

Then pin a version:

```sh
hugo mod init github.com/tacoda/<site>
hugo mod get github.com/tacoda/tacoda-hugo-theme@v1.0.0
```

## Layouts

- `layouts/_default/baseof.html` — document shell
- `layouts/_default/single.html` — renders raw HTML content unchanged
- `layouts/partials/head.html` — title, meta, canonical, Open Graph/Twitter,
  voice metadata, fonts, and per-page stylesheet links

CSS profiles live under `assets/css/` and are referenced from page front matter:

```yaml
fonts: "mono"            # or omit for no font link
styles:
  - "letterpress/core.css"
  - "letterpress/links.css"
```

## Profiles

- `letterpress/` — essay typography: core, core-diagrams, core-parts,
  core-toggle, factory, guardrails, migrating, course, worksheet, plus small
  link/parts/tools extension files
- `podium/` — full-screen talk decks (one profile per deck)
- `controlroom/` — dashboard pages
- `plexus/` — dark sidebar docs/product site (`landing.css`, `guide.css`, `docs.css`)
- `daylight/` — warm light landing page (`landing.css`)
- `seafoam/` — dark mono CLI page (`landing.css`)

## License

MIT
