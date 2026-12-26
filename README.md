# Random recommendation

A page that shows one random recommendation at a time from Morgan's handwritten recommendation notebooks. Each card shows the writer's initials and the year of the entry, and the background colour changes with the kind of recommendation.

## Files

- `index.html`: the whole page (layout, styles and script).
- `recommendations.json`: the public data. Each card has `id`, `text` (Markdown links allowed), `tag`, `by` (initials) and `year`.
- `.nojekyll`: tells GitHub Pages to serve the files as they are.

## Updating

New notebooks are transcribed, reviewed and tagged with Claude, then appended to `recommendations.json`. Card IDs never change, so shared links (`#id`) keep working. GitHub Pages republishes about a minute after each push.

Private material (full names, flagged cards, notebook scans) is never committed here.
