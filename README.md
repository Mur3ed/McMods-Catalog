# McMods Catalog

The add-on list used by **McMods** for PS4 (https://github.com/Mur3ed/McMods-Ps4).
`catalog.json` + `thumbs/`, `desc/`, `shots/` are what the app downloads.

It starts as a copy of the catalog made by **Y4LL** (McStore, https://github.com/Y4ll/Store-Mods-Ps4, MIT / CC BY 4.0 -
see `LICENSE`, `NOTICE`, `LICENSE-CONTENT.md`) and grows by running the builder with your own CurseForge key.

## Make it bigger (one-time setup, about 5 minutes)
1. Get a free API key at https://console.curseforge.com (sign in, "API keys", create one).
2. In this repo: **Settings > Secrets and variables > Actions > New repository secret**
   - Name: `CF_API_KEY`  - Value: your key.
3. **Actions > Build catalog > Run workflow.** The first run takes a while (it checks up to 10,000 projects in several
   passes: most popular, recently updated, most downloaded, and every type separately) and commits the new
   `catalog.json`, thumbnails, descriptions and screenshots. After that it runs by itself every Monday.

Useful settings (edit `.github/workflows/catalog.yml`):
- `python3 build_catalog.py 10000` - how deep each pass goes (max 10000, a CurseForge limit).
- `CF_SWEEP=0` - turn the extra passes off (back to a single popularity pass).
- `CF_SHOTS` - how many add-ons get screenshots (each one adds a small file).

## Your own add-ons
Drop `.mcpack` / `.mcaddon` files into `addons/` and push: they are added to the catalog automatically.
Other files (music, images, text, pdf) go in `archivos/`.

## The app uses this repo automatically
McMods loads `https://raw.githubusercontent.com/Mur3ed/McMods-Catalog/main/catalog.json`. If this repo is not found
it falls back to the original McStore catalog, so nothing breaks while you set it up. The repo must be called
`McMods-Catalog` (or rebuild the app with another `CATALOG_URL`).
