# Contenders & Pretenders

Source for <https://hullcjustin.github.io/fantasy-league-rules/>, built with [Zensical](https://zensical.org), which reads its settings from `mkdocs.yml`. The page banners are in `overrides/`, and the colors and styles are in `docs/assets/league.css`.

## Preview locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
zensical serve
```

Open the address it prints. Pages reload when you save.

## Make a change

1. Edit the Markdown files in `docs/`. For a new page, also add it under `nav:` in `mkdocs.yml`. The page banners are in `overrides/`, and the colors and styles are in `docs/assets/league.css`.
2. Run `zensical build --strict` to catch broken links.
3. Push to `main`. GitHub Actions publishes the site.

This repo is public. Don't add phone numbers, emails, or payment details.
