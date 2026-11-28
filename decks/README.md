# Decks

Slides for the **Artificial Intelligence/Machine Learning Journey** course. The course decks sit side by
side in this folder and share one runtime (`support.js`, `deck-stage.js`) and one set of media folders.
The "AI 2040 Plan A" film deck is separate, in its own folder.

## Course decks

Start at `Course Presentation.dc.html`, the course hub: introduction, learning objectives, syllabus, one
slide per module with a link to its lecture, and the labs.

| Module | Deck | Slides | Speaker notes | Labs |
|---|---|---|---|---|
| Hub | `Course Presentation.dc.html` | 14 | no | all |
| M1 | `Intro & Motivation.dc.html` | 36 | 20 of 36 slides | none (discussion-led) |
| M2 | `Neural Network Implementation.dc.html` | 26 | yes | L0.1, L1.1, L1.2, L2.1 |
| M3 | `Activation Functions.dc.html` | 23 | yes | L3.1 |
| M4 | `Regularization, Bias and Variance.dc.html` | 37 | no | L4.1, L4.2 |
| M5 | `Advanced Neural Networks.dc.html` | 21 | yes | L5.1, L5.2 |
| M6 | `Building an AI Agent.dc.html` | 22 | yes | none (in-class exercises) |

The labs are in [`../labs/`](../labs/). Speaker notes are stored in the page source, in each slide's
`data-speaker-notes` attribute; the slide viewer does not show them on screen when served locally.

## What else is here

| Path | Contents |
|---|---|
| `support.js`, `deck-stage.js` | Runtime and slide viewer used by every course deck |
| `media/` | Images for `Activation Functions`, `Advanced Neural Networks` and `Neural Network Implementation`, one subfolder each |
| `pptx_media/` | Images for `Intro & Motivation` |
| `vendor/` | MathJax, used by `Activation Functions` |
| `▶ The Film — AI 2040 Plan A-html/` | The film deck; entry point `Main.dc.html`, see its own `README.md` |

The decks load their files by relative path, so keep the pages, scripts and media folders together. To copy
a single deck elsewhere, take its `.dc.html` page, `support.js`, `deck-stage.js` and the media or `vendor/`
folders it uses.

## Viewing

The `.dc.html` pages need a local web server (a page opened straight from disk may not run) and an internet
connection (React and the fonts load from public CDNs, as does KaTeX in `Intro & Motivation`). Serve this
folder and open the hub:

```bash
cd decks
python3 -m http.server      # then open http://localhost:8000/Course%20Presentation.dc.html
```

| Action | Control |
|---|---|
| Next / previous slide | → / ← , Page Down / Page Up, Space (next) |
| First / last slide | Home / End |
| Jump to a slide | 1 to 9 (0 for slide 10), or click its thumbnail; add `#12` to the address for slide 12 |
| Back to the first slide | R |
| Full screen | F |
| Export to PDF | the browser's Print, then Save as PDF (one page per slide) |

To edit or replace the decks, keep the file names: the hub links to the lectures by name.
