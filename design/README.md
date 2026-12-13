# Design page (paused draft)

A one-page design spec for the Stablecoin Invoice app: the Streamlit screens and payment states drawn as live HTML, built with [taste-skill](https://github.com/leonxlnx/taste-skill).

Status: first draft, paused on 13 December 2026. The browser checks still list six open items, to fix next weekend.

## Open it

The page loads its scripts as modules, so serve the folder over http instead of opening the file directly:

```
cd design
py -3.14 -m http.server 8000
```

Then open http://localhost:8000.

## What is in here

- `index.html`: the page, with the client's palette, type and sections.
- `favicon.svg`: the dots mark.
- `assets/`: the taste-skill kit (MIT licence, see `assets/LICENSE-taste-skill.txt`). Interface icons in `assets/icons` come from Lucide (ISC licence).
