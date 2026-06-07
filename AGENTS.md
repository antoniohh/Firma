# AGENTS.md — Firma

Personal email signature project for **Antonio Horrillo Horrillo** (antoniohh).

## Files

| File | Purpose |
|---|---|
| `signature_gmail_2026.htm` | Gmail signature — uses jsdelivr CDN for simple-icons SVGs |
| `signature_outlook_2026.htm` | Outlook signature — uses self-hosted PNGs from `firma.antoniohorrillo.com` |
| `assets/img/` | Local PNG icons (deployed to `firma.antoniohorrillo.com` for Outlook) |

## Key facts

- **No build, test, lint, or CI.** Pure static HTML with inline CSS.
- **Both files must stay in sync** — same layout, font stack, and structure. Diffs: image hosts (CDN vs self-hosted), email address (`gmail.com` vs `outlook.com`), and file format (SVG vs PNG).
- **All CSS must be inline** — email clients strip `<style>` blocks. Use table-based layout.
- **No JS, no external CSS, no markdown** — email signature constraints.
- **Profile photo** URL differs: Gmail uses a static host (`s1.ppllstatics.com/...`), Outlook uses `firma.antoniohorrillo.com/antonio-horrillo.jpg`.
- **Icon update workflow**: replace PNG in `assets/img/` → deploy to `firma.antoniohorrillo.com` → update `<img src>` in Outlook file. For Gmail, only the CDN URL in the HTML changes (icons served as SVGs via `cdn.jsdelivr.net/npm/simple-icons@v16/icons/`).
- **Single commit on `main`** — remote at `github.com/antoniohh/Firma.git`.
- **Apache 2.0 license**.
