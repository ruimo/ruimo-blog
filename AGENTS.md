# Build and preview

- Use Zola **0.23.6** from the repo root. Run `zola check --skip-external-links` for a quick check without fetching external links, or `zola build` to render the site. `public/` is generated output, not a source directory.
- Run `./run.sh` for a preview with working search at `http://localhost:2000/`. It uses Node/npm (`npx`) to rebuild Pagefind after site changes; plain `zola serve` does not generate the search index. For LAN preview, set `BASE_URL=http://<LAN-IP>:2000` to match the URL opened on the other device; changing the bind address alone does not fix generated links.
- Pushes to `main` deploy to GitHub Pages. CI runs `zola build` before `npx --yes pagefind@1.5.2 --site public` and adds an explicit `--glob` allowlist in `.github/workflows/build.yml`. Update that list when adding a top-level section that should be searchable in production; local preview has no such filter.

# Site conventions

- `themes/kita/` is checked in, despite `.gitmodules`. Start with the site overrides in `templates/` and `static/`; a normal site build needs neither submodule initialization nor the theme's pnpm build. If changing the theme's Tailwind input (`themes/kita/static/app.css`), regenerate its checked-in `static/main.css` with `pnpm build` from `themes/kita/`.
- Articles use Tera components from `templates/components/`, not legacy shortcodes. See `README.md` for invocation examples; wrap literal Tera/Jinja examples in `{% raw %}` / `{% endraw %}`. For `r2_*` image components, relative `src` values resolve under the article's URL path on Cloudflare R2, not to files beside the Markdown.
