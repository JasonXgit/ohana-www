# www.ohana.ky — Ohana Apps website

Static site for **Ohana Apps** (the studio behind Iron Keep). Plain HTML/CSS/JS, no build step, no outside requests (no fonts, analytics or cookies).

- **Live:** https://www.ohana.ky (GitHub Pages from `main`; the `CNAME` file holds the domain). Push to `main` and it updates in a minute or two.
- **Repo:** GitHub `JasonXgit/ohana-www` (public).
- **Contact address on the site:** dev@ohana.ky
- **Game link:** https://ironkeep.ohana.ky (Iron Keep; its privacy page `/privacy`, deletion page `/delete-account`)

## Pages
| File | What |
|---|---|
| `index.html` | Home: hero, what we do, Iron Keep feature panel, numbers, how we work, email CTA |
| `apps.html` | Iron Keep details (features, facts table, 2 phone screenshots) + 3 "on the workbench" filler ideas |
| `about.html` | Why "Ohana", values, timeline |
| `contact.html` | dev@ohana.ky, mailto form (opens the visitor's mail app, no backend), FAQ |
| `privacy.html` | Short site privacy policy, links to Iron Keep's own policy |

Shared: `css/style.css` (colours in `:root`; breakpoints 960px tablet, 760px phone with hamburger menu), `js/site.js` (menu, header shadow, fade-in, mailto form, year). Header/footer are copied into each page: change all five when editing them.

## Content notes
- **Do not say the studio is in the Cayman Islands.** It only uses the .ky domain (owner, 2026-12-03). Brand subtitle is "Apps & Games"; footer says "Made with aloha for players everywhere".
- Filler to review before relying on it: About timeline dates, the three workbench projects (Island Tides, Ohana Hub, Iron Keep: Seasons).
- Images in `img/`: `ironkeep-icon.png`, `ironkeep-castle.png` (castle cut from the store feature graphic), `ik-city.jpg` / `ik-heroes.jpg` (phone shots, 360x640 @2x).

## Screenshots
The Iron Keep phone shots are taken from a private test copy of the game, never the live server. Retake them when the game's look changes (owner notes: `NOTES.local.md`, not in git).
