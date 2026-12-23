# The Imagery Visual Control Plane site

One page: what VCP is, what works today, and how to get a licence. Plain files, served by GitHub Pages; nothing to build.

| | |
|---|---|
| `index.html` | the page |
| `css/themes.css` | the colours of each theme: Base (follows the computer), Light, Dark, Colorful. The same file as on the LogicBank Studio site |
| `css/site.css` | layout and type; uses the themes' tokens, holds no colours |
| `vendor/bootstrap/` | Bootstrap 5.3.3 (MIT) |
| `fonts/` | Space Grotesk, Inter, JetBrains Mono (SIL Open Font License) |

Look at it locally: `python3 -m http.server` in this folder, then http://localhost:8000.

"What works today" follows the release table in the VCP repository's `README.md`: change both together.
The section "Three tools from Imagery" (`#family`, and the family block in `css/site.css`) is made to be copied to the App Builder and LogicBank Studio sites.

If the site moves to another address, change the `og:url` and `og:image` lines in `index.html`.
