# Drawing Checker

A browser-only tool that checks construction shop drawings (PDF) and marks them up like a hand-checked set.

- Yellow highlight = item read and checked
- Red circle / X with a comment = problem found
- Manual tools: highlight, circle, cloud, pen, X, note, undo
- Print button -> "Save as PDF" to keep the marked sheets

The PDF is read in the browser with pdf.js and is never uploaded anywhere.

## Run it on GitHub Pages

1. Create a new repository on GitHub.
2. Upload `index.html` (and this README) to the repository root.
3. Go to Settings -> Pages, set Source to "Deploy from a branch", pick `main` and `/ (root)`, then Save.
4. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

You can also open `index.html` directly in a browser. An internet connection is needed to load pdf.js (cdnjs) and the handwriting font (Google Fonts).

## Current checks (version 2)

- Bar schedule: Nr x length = total length, unit weights, per-diameter and grand totals, missing bar marks
- Plan callouts: lengths not in the schedule, callouts without a quantity, schedule bars with no callout (heuristic)
- Title block and notes: conflicting dates or status, blank cover values, typos, levels with 3 decimals

Not yet checked: dimension chains, cross-sheet consistency, scanned PDFs (no text layer).
Not a substitute for engineer review.
