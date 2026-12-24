# CoolAik website

A static site: `index.html`, `privacy.html` and `style.css`. Nothing is loaded from other sites (no fonts, scripts
or analytics), which keeps the "no tracking" promise true for the website too.

**Generated, don't edit by hand:** `img/`, `icons.svg`, `icon.svg` and the policy text inside `privacy.html`
(it comes from `PRIVACY.md`). The app's own repository has the tool that makes them.

**Preview:** `cd website && python3 -m http.server`, then open http://localhost:8000. Opening the file directly
won't show the icons, because browsers block `icons.svg` on `file://` pages.

## Publishing

Live at **https://coolaik.com**. Every push to `main` that changes `website/` publishes it again through GitHub
Pages (`.github/workflows/website.yml`); Actions › Publish website › Run workflow does it by hand.

The domain is registered at Porkbun. Its DNS points at GitHub Pages: four `A` and four `AAAA` records on the bare
domain and a `CNAME` from `www` to `coolaik.github.io`. The custom domain is set in the repository's Settings › Pages
(`website/CNAME` only records it: with Actions deployments GitHub reads the setting, not the file).

The test is invite-only, so both "Ask for an invite" buttons open a Google Form. When CoolAik is public on Google Play, point them at the store page.
