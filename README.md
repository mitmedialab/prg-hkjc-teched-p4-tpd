# Tech Ed P4 TPD Workshop

A fully self-contained static site for the one-day Teacher Professional Development workshop for Tech Ed P4 teachers (August 2026, Hong Kong), designed around the Kaufman Teaching Certificate Program and Tech Ed P4 Lessons 7–12 (the GenAI arc).

Five colour teams each own one lesson unit (L7, L8, L9–10, L11, L12) and compete on a Leaderboard across four sessions: **Go Play!** (hooks, teams, norms) · **Go Think!** (the Move Hunt + Pattern Wall) · **Go Make!** (the Worksheet Upgrade Hackathon) · **Go Reflect!** (red-blue critique, commitments, winners).

## What's on the site

| Section | Contents |
|---|---|
| Workshop documents | Overview and Run of Show, readable online |
| Session pages (1–4) | Digital worksheets, slide viewers, handouts, worked examples, reading lists |
| Table Arcade | Four offline vibe-coded games used in Session 1's hook (`arcade/`) |
| Digital worksheets | One offline form per session (`worksheets.html`) — answers save to the participant's own device via localStorage; nothing is uploaded |

Everything is embedded: slides are rendered as images, documents as HTML pages. No downloads are required and the whole site works offline once loaded.

## Deploying on GitHub Pages

1. Push this folder's contents to the root of a public repository.
2. Repository **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)`.
3. The site will be served at `https://<username>.github.io/<repo>/`.

No build step, no dependencies — plain HTML, CSS, and vanilla JavaScript.

## Structure

```
index.html          Home – workshop docs + morning / afternoon session cards
session1–4.html     One page per session
worksheets.html     All digital worksheets (offline, localStorage)
arcade/             Session 1 Table Arcade games
slides/             Slide images + per-session viewer pages
docs/               Workshop documents & handouts as HTML
examples/           Filled worked-example worksheets
```

## Editing content

Source files (`.docx` / `.pptx`) live outside this folder and are converted into the site by a build script. Edit the source documents, then rebuild — don't hand-edit the generated pages in `docs/`, `slides/`, or `examples/`.

## License & attribution

© The Hong Kong Jockey Club Charities Trust, Massachusetts Institute of Technology, and The Chinese University of Hong Kong 2026. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Readings referencing a "Kaufman folder" are from the Kaufman Teaching Certificate Program reference set used to design the workshop; those PDFs are not republished here.
