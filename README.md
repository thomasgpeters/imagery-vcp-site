# The Imagery Visual Control Plane site

Two pages: what VCP is, what works today and how to get a licence; and the guide to VCP Lite. Plain files, served by GitHub Pages; nothing to build.

| | |
|---|---|
| `index.html` | the page |
| `lite.html`, `images/guide/`, `downloads/` | the guide to VCP Lite and the Northwind sample. **Made** from the VCP repository, not edited here: `python3 tools/guide.py ../Visual-Control-Plane` (needs pandoc) |
| `js/deploy-demo.js` | "Press Deploy": the steps of a deployment, slowed down |
| `js/contact.js`, `css/contact.css` | "Get in touch": any link or button with `data-contact`. A copy: change it in `imagery-business-systems-site` and run `tools/copy_contact_form.py` there |
| `css/themes.css` | the colours of each theme: Base (follows the computer), Light, Dark, Colorful. The same file as on the LogicBank Studio site |
| `css/site.css` | layout and type; uses the themes' tokens, holds no colours |
| `vendor/bootstrap/` | Bootstrap 5.3.3 (MIT) |
| `fonts/` | Space Grotesk, Inter, JetBrains Mono (SIL Open Font License) |

Look at it locally: `python3 -m http.server` in this folder, then http://localhost:8000.

"What works today" follows the release table in the VCP repository's `README.md`: change both together.
The section "Three tools from Imagery" (`#family`, and the family block in `css/site.css`) is made to be copied to the App Builder and LogicBank Studio sites.

If the site moves to another address, change the `og:url` and `og:image` lines in `index.html`.
