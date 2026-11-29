# Five Games

Static site: the hub (`index.html`) plus games 1–3 (`game-1/`, `game-2/`, `game-3/`).
No build step and no dependencies. Every page is a single self-contained HTML file.

Games 4 and 5 are deliberately not in this repo. The hub shows them as "Coming Soon" after game 3.

Settings at the top of the `<script>` in `index.html`:
- `NOTIFY_ENDPOINT`: form URL (e.g. Formspree) that receives "notify me" emails.
- `VAULT_ENABLED`: keep `false` until games 4 and 5 are released.
