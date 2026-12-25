# bwatacookie.github.io

Studio site for Bwatacookie Studio, served by GitHub Pages at
<https://bwatacookie.github.io/>.

## Why the repo is named this

A repo named `<username>.github.io` is published at the **root** of the
domain. Any other name publishes under `/<repo-name>/`, a subpath — and
`app-ads.txt` only counts when it sits at the domain root, because that is
where AdMob's crawler looks. So the name is load-bearing; don't rename it.

## Contents

| File | Purpose |
| --- | --- |
| `index.html` | Studio page: the three mobile games |
| `cv.html` | Concept artist CV and gallery (images served by ArtStation) |
| `premium.html` | Premium games, placeholder |
| `site.css` | The only stylesheet, shared by every page |
| `privacy.html` | Privacy policy — covers every app the studio publishes |
| `terms.html` | Terms of use — same scope |
| `app-ads.txt` | AdMob publisher authorisation (must stay at the root) |
| `sitemap.xml`, `robots.txt` | Page list for search engines; add new pages to the sitemap |
| `.nojekyll` | Skips GitHub's Jekyll build; these are plain static files |

Keep `privacy.html` and `terms.html` in sync with the copies bundled in each
game (for Ball Journey: `lib/ui/legal_screen.dart`; Wordlike opens these two
pages from its Options screen, see `LegalLinks.cs`) and with
`store/publisher-pages/` in the game repo.

## Publishing

GitHub Pages serves whatever is on the default branch:

```bash
git add -A && git commit -m "Update site" && git push
```

First-time setup, once the repo exists on GitHub:

```bash
git init -b main
git remote add origin https://github.com/bwatacookie/bwatacookie.github.io.git
git add -A
git commit -m "Studio site: games, legal pages, app-ads.txt"
git push -u origin main
```

Then in the repo's **Settings → Pages**, set the source to `main` / `/ (root)`.
The site is live a minute or two later.

## Images

Nothing is stored in this repo. Game icons and screenshots are served by Google
Play, artwork by ArtStation. A new artwork does not appear by itself: copy a
`<figure>` block in `cv.html` and change the link, the image URLs, the size and
`--r` (width / height).
