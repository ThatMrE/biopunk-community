# Biopunk Community

Landing page for **biopunk.community** — the hub for the Biopunk ecosystem.

## Ecosystem

- **Houses** — [Biopunk House](https://biopunk.house)
- **Labs** — [Biopunk Lab](https://biopunklab.com) and the [Global Biolab Atlas](https://global-biolab-atlas.netlify.app)
- **News** — [Biopunk News](https://biopunknews.netlify.app)
- **Grants** — [Primordia Grants](https://primordiagrants.com)
- **Capital** — [Biopunk VC](https://biopunkvc.com)

The page also walks the wider path. Polygenik, Cellsius, Crab Lab, the Biohackathon, Primordia Grants, Biopunk Lab, Biopunk House, Biopunk VC, Fathomm, Temple Lab, the Biological Frontier Foundation, and the Emergence Institute each have a short description and a link.

`index.html` is the whole page. `netlify.toml` publishes the repo root and sends the security headers. `CNAME` sets the domain. Host the folder on GitHub Pages, Netlify, Vercel, or any static host.

Inter and JetBrains Mono draw the type. Both are under the SIL Open Font License. The license files sit in `fonts/`.

## Biopunk News

The community-ranked biotech feed lives in its own repo: **[ThatMrE/Biopunk-News](https://github.com/ThatMrE/Biopunk-News)**.
It used to sit in `news/` here. It moved out because it is a Node server with its own database and
deploy, not part of this static page. Deployed at [biopunknews.netlify.app](https://biopunknews.netlify.app).

## Preview

Open `index.html` in a browser, or serve the repo root with any static file server.

## Checks

GitHub Actions checks local links and scores the prose. From the repo root:

```bash
python3 .github/checks/check_links.py
python3 .github/checks/ste_check.py --fail-over 0.5
```

## License

MIT License. Copyright 2026 Elliot Roth. See [LICENSE](LICENSE).
