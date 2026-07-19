# issamfathi-site

Personal entity page for **Issam Fathi** — a static site whose job is to rank #1 for his name and carry his photos with schema.org + name-optimized alt text, so Google clusters the images and profiles into one person entity.

## Local preview
```bash
cd ~/projects/issamfathi-site
python3 -m http.server 8791
# open http://localhost:8791
```
- Site: `index.html`
- About article (Blogger/Dev.to draft, preview): `content/about-article.html`
- Platform bios: `content/platform-bios.md`
- Pinterest kit: `content/pinterest-kit.md`
- Photos: `assets/img/` (web) + `assets/img/pins/` (Pinterest 2:3). All stripped of EXIF/GPS.

## Deploy (later, after Issam approves) — NO Composio
Push to the **ghostofpotato** account with direct git/gh or SSH:
```bash
gh auth login          # add ghostofpotato (gh is currently on Issam-Kali)
gh auth switch --user ghostofpotato
gh repo create ghostofpotato/issamfathi-site --public --source=. --remote=origin --push
# Settings → Pages → deploy from main /(root)
```
Or `ghostofpotato.github.io` repo for a root URL.

## Before publishing — TODO
- [ ] Add real **LinkedIn** URL (search `LINKEDIN_PLACEHOLDER` in index.html + footer)
- [ ] Decide domain: `issamfathi.com` (custom, add `CNAME`) vs `ghostofpotato.github.io/issamfathi-site`. Update `canonical` + `og:image` absolute URLs + JSON-LD `url`/`image` to the real host.
- [ ] Optional: add a `sitemap.xml` + submit to Google Search Console for fast indexing.
