# Aspen 10 — Puzzle Grove

A small static site that gathers playable puzzles for the Aspen 10 under one roof.
No build step, no server code — just files.

## Folder structure

```
aspen-puzzles/
├── index.html          The hub page (the "engine" — rarely needs editing)
├── puzzles.json        The list of puzzles  ← this is the only file you edit to add one
└── puzzles/
    ├── slide-puzzle.html
    └── find-the-aspen.webp
```

## Adding a new puzzle

1. Put the puzzle's file in the `puzzles/` folder (an `.html` file, an image, etc.).
   A crossword or other already-online puzzle needs no file — you'll use its web link instead.
2. Add one entry to the `puzzles` list in **puzzles.json**.
3. Save. On the live site it appears automatically. (The cards pick their accent
   color on their own, and no thumbnail is required.)

Each entry looks like this:

```json
{
  "title": "Find the Aspen 10",
  "tag": "Search",
  "blurb": "It's hidden in the crowd. Zoom in and track it down.",
  "kind": "image",
  "src": "puzzles/find-the-aspen.webp"
}
```

- **title** — shown on the card and at the top of the puzzle.
- **tag** — the little label on the card (e.g. Slide, Search, Crossword).
- **blurb** — one line describing it.
- **kind** — `"image"` for a search/find picture (opens a zoom-and-pan viewer),
  or `"iframe"` for an HTML puzzle file or an embedded web puzzle.
- **src** — the file path (e.g. `puzzles/my-puzzle.html`) or a full web link
  (e.g. `https://crosswordlabs.com/embed/...`).
- **frameHeight** *(iframe only, optional)* — how tall the puzzle area should be, in pixels.
- **thumb** *(optional)* — path to a cover image for the card. Leave it out to use the
  default leaf motif.

## Previewing locally

Because the page loads `puzzles.json`, opening `index.html` straight off your
disk (double-click) won't load the puzzles — browsers block that for local files.
To preview, serve the folder with a tiny local server:

```
npx serve .
```

(or `python3 -m http.server`) and open the address it prints. On the live host
this is automatic — nothing to configure.
