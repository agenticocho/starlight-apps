# Starlight Apps

Four self-contained, browser-native apps, each a single HTML file.

Live suite: https://agenticocho.github.io/starlight-apps/

| App | Folder |
| --- | --- |
| Rainbow Paint Lab v7 — Starlight Color Studio | `paint-lab/` |
| Rainbow Note Lab v5.0.1 — Duet, Mood Skies & Keepsakes | `note-lab/` |
| PitchLab Studio v2.0 — Voice Production & Micro-Intonation Lab | `pitchlab/` |
| Rainbow Word Lab v2.0 — Starlight Spelling Studio | `word-lab/` |

No build step, no backend, no account. GitHub Pages serves this repo from the
`main` branch root; each app is reachable at `<folder>/`.

## Running locally

Any static server works — some browsers restrict `file://` for audio and WebGL:

```
python3 -m http.server 8000
# then open http://localhost:8000/
```

Audio requires a user gesture (click or key press) before a page may produce
sound. That's a browser policy, not a bug.

## Dependencies

Each app loads from public CDNs: Tailwind CSS 3.4.17 and Google Fonts
(interoperable families per app). Nothing else is fetched. To make a copy
fully offline, vendor those and rewrite the `<link>` / `<script>` tags.

## Licence

MIT. Each app is a standalone artifact; take what's useful.
