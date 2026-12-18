# Cumuli Studio documentation

Source for the Cumuli Studio docs, published with [Documentation.AI](https://documentation.ai).

- `documentation.json`: site settings and the sidebar. A page is published only if its path is listed here.
- `*.mdx`: the pages (`introduction`, `installation/`, `tutorial/`, `troubleshooting`).
- `images/`: the screenshots used by the pages.
- `AGENTS.md`: instructions for AI coding agents working on this repo (Documentation.AI's starter-kit file).

## Images

Documentation.AI publishes pages from this repository but **not** image files committed to it. Images have to be in the
project's media library. For now the pages load each screenshot from its raw GitHub address:

```
https://raw.githubusercontent.com/solipsist-studios/cumuli-docs/main/images/<file>
```

That works while this repository is public. To move the images into the media library, upload `images/` in the web
editor's **Media** tab (or use the REST API's `POST /media/import` with the raw addresses above, Standard plan), then
replace each raw address in the `.mdx` files with the address the library gives it.

## Editing

Push to `main` to deploy. Other branches get their own preview site. Keep `documentation.json` in step with any page you
add, move or remove.

Licence: the docs describe Cumuli Studio, which is licensed PolyForm Noncommercial 1.0.0. Commercial licences:
https://solipsist.studio
