# pushtick.com: rules for this repository

Static site on GitHub Pages. A push to `main` is live within about a minute.

## Never change the colour scheme
The owner has fixed the site's colours and the logo's colours. Do not change them, whatever a design brief says,
unless the owner explicitly says in chat that this rule no longer applies. If a brief asks for other colours,
point to this rule and keep these.

| Token (`style.css`) | Dark (default) | Light (`prefers-color-scheme: light`) |
| --- | --- | --- |
| `--bg` | `#0d0f0c` | `#f6f7f2` |
| `--text` | `#e9ede4` | `#171a14` |
| `--dim` | `#9aa392` | `#5b6352` |
| `--accent` / `--on-accent` | `#c8f25a` / `#0d0f0c` | same |
| `--link` | `#c8f25a` | `#3f6b00` |
| `--surface` | `#151912` | `#ffffff` |
| `--surface-2` | `#20261b` | `#eef1e6` |
| `--line` | `#2a2f26` | `#d9ddd0` |

- Logo: `>✓` in `--on-accent` on a lime `--accent` square. Never recolour it.
- Keep both themes. Use the tokens, never new colour values. Text contrast is at least 4.5:1.

## Never break a URL
Existing URLs and the `#apps` and `#contact` anchors are used in Google Play Console and on external profiles.
Do not rename, remove or redirect them.

## Keep in sync
- These pairs are identical copies, so that the URL without a slash answers 200: `privacy.html` and `privacy/index.html`,
  `terms.html` and `terms/index.html`, `knitone/privacy.html` and `knitone/privacy/index.html`.
- After changing `style.css`, raise the number in `/style.css?v=N` on every page.

## Identity
The home and About pages speak as Pushtick, the studio: no personal name, CV or personal contacts.
The policy and KnitOne terms pages name who runs Pushtick; keep that.
