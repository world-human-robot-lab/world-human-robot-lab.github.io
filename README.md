# Who Lab website

Website for the **Who Lab (World, Human & Robot Laboratory)** at William & Mary Computer Science.
Live at <https://world-human-robot-lab.github.io>.

It's a plain static site with no build step. Edit the HTML files, then commit and push. GitHub Pages redeploys in about a minute.

| File | What it contains |
|---|---|
| `index.html` | Home page: hero, research overview, **News** |
| `people.html` | Lab members |
| `publications.html` | Publication list (grouped by year) |
| `join.html` | Recruiting info for PhD students and undergrads |
| `assets/css/style.css` | All styling (colors are at the top) |
| `assets/img/` | Logo, robot art, and people photos (`assets/img/people/`) |

## Common edits

- **Add a news item:** in `index.html`, copy one `<li>` inside `<ul class="news">`.
- **Add a lab member:** in `people.html`, add a section modeled on the Director block. Put a square photo in `assets/img/people/`.
- **Add a paper:** in `publications.html`, copy an `<li>` under the right year and set `data-type` to `conference`, `journal`, or `short`.
- **Header/footer:** these are repeated in every page. If you change the nav or footer, update all four HTML files.

## Preview locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Brand

Typography follows the [W&M typography guidelines](https://www.wm.edu/brand/visual-brand/typography/) for sites outside wm.edu: **Aleo** for headings and **Roboto** for body text (both from Google Fonts), with Georgia and Arial as fallbacks. Adelle is licensed for wm.edu only, so it isn't used here. Colors use W&M River Blue, Silver, and Gold alongside the lab green; all are defined at the top of `assets/css/style.css`.
