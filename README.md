# Metro UI Complete Resource Collection

This repository integrates the latest Metro UI framework with the official documentation, examples, integrations, historical releases, and Microsoft Windows design guidance collected in this project.

## Start here

- Open `index.html` for a local Metro UI showcase.
- Read `resources/README.md` for the complete resource map.
- Use `UPSTREAM_README.md` for the original Metro UI project README.
- Browse `examples/` for the framework's official component examples.
- Browse `source/` and `lib/` for Metro UI source and prebuilt assets.

## Included collections

| Collection | Location | Official source |
|---|---|---|
| Metro UI 5 source | `.` | https://github.com/olton/metroui |
| Metro UI documentation | `resources/official/metroui-docs/` | https://github.com/olton/metroui-docs |
| Metro 4 examples | `resources/official/Metro4-Examples/` | https://github.com/olton/Metro4-Examples |
| Metro 4 for React | `resources/official/Metro4-React/` | https://github.com/olton/Metro4-React |
| Metro UI Astro integration | `resources/official/metroui.astro/` | https://github.com/olton/metroui.astro |
| Panda demo/templates | `resources/official/panda/` | https://github.com/olton/panda |
| Metro UI CSS v1-v4 | `resources/official/Metro-UI-CSS-{1,2,3,4}/` | https://github.com/olton/Metro-UI-CSS-4 |
| Windows design guides | `resources/windows-design-guides/` | Collected Microsoft design-library PDFs and HTML |

## Quick start

Metro UI can be used directly from the prebuilt assets.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="./lib/metro.css">
    <link rel="stylesheet" href="./lib/icons.css">
  </head>
  <body>
    <button class="button primary">Metro UI</button>
    <script src="./lib/metro.js"></script>
  </body>
</html>
```

For the full development workflow, install dependencies and build:

```powershell
npm install
npm run dev
```

## Snapshot

This collection was assembled from official upstream repositories on 2026-12-27. Commit snapshots are recorded in `resources/catalog.json`.

## License

The Metro UI framework is MIT licensed. Historical and third-party resources retain their own licenses and source metadata. See each included repository and `LICENSE` before redistribution.
