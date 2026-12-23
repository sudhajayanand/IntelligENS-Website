# Intellig'ENS website

The Student AI Society of ENS Ulm. Live at https://intelligens-ulm.com

## Editing the site (easiest way)
Go to https://app.pagescms.org, sign in with GitHub and open this repository.
You'll see: Journal articles, Home page, Divisions, About page, Partners page, Team page, Join page, Links & settings.
Edit in the forms and click **Save**. The live site updates in 1–2 minutes.

## Editing files directly on GitHub (also fine)
- **Articles:** `_journal/` folder, one Markdown file each, named `YYYY-MM-DD-short-title.md`.
  Start from `NEW-ARTICLE-TEMPLATE.md`. Images go in `assets/articles/`.
- **Page text, team, partners, divisions, links:** the `.yml` files in `_data/`.
  Edit with the pencil icon and keep the `name: value` layout.

Divisions (codes used by articles): `policy`, `techgov`, `alignment`, `speakers`, `workshops`, `society`
Article formats: `news`, `analysis`, `brief`, `member`, `recap`
If you add a new division, also add its code to the Division list in `.pages.yml`.

## Don't edit
`index.html` (design), `articles.json`, `content.json`, `_config.yml`, `_layouts/`, `CNAME`.
