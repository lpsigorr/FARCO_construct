# FARCO construction & rénovation

Static website for FARCO, general construction and renovation contractor in Brussels. French and Dutch, plain HTML, CSS and JavaScript, ready for GitHub Pages. Same system as FARCO Toiture (lpsigorr/FARCO_toiture); roofing links to farcotoiture.be.

## Structure

- `index.html` (FR) and `nl/index.html` (NL) homepages.
- `fr/` and `nl/`: 11 service pages each, the projects page and the privacy policy.
- `assets/`: CSS, JS, self-hosted Archivo font, logos. Photos go in `assets/img` (see below).
- `sitemap.xml`, `robots.txt`, `404.html`.
- `_build/`: the generator. Texts in `_build/content.py`, settings at the top of `_build/build.py`.

## Changing something

1. Edit the settings in `_build/build.py` or the texts in `_build/content.py`.
2. Run `python3 _build/build.py` from the repo folder.
3. Commit and push. Never edit the generated HTML by hand.

## Photos

Every image spot is a "Photo à venir" placeholder until a real photo is added for it (names like `ph-cuisine`, `ph-terrasse`). Adding photos: put them in the FARCO/IMAGES folder and ask Claude, or add web versions to `assets/img`, an entry in `PHOTOS` and `imgmeta.json`, and use the name in `content.py`.

## Before going live

- `SITE` in `_build/build.py` is a placeholder (`farcoconstruct.be`): set the real domain and `WRITE_CNAME = True`, then rebuild.
- `EMAIL` and `WEB3FORMS_KEY` temporarily use info@farcotoiture.be: replace them with the construction e-mail and its own Web3Forms key.
