# Walk Without Sugar

Website for Walk Without Sugar, a functional medicine centre in Bandar Sunway, Selangor, Malaysia.

Static site. No build step, no dependencies to install. Open `index.html` in a browser and it runs.

## Files

| File | What it is |
|---|---|
| `index.html` | The entire site. Markup, styles and scripts in one file. |
| `404.html` | Not found page. GitHub Pages serves this automatically. |
| `favicon.svg` | Tab icon, the sprout from the logo. |
| `robots.txt` | Lets search engines crawl everything. |
| `.nojekyll` | Tells GitHub Pages to skip Jekyll processing. Leave it in place. |

## Publishing on GitHub Pages

1. Create a new repository on GitHub. Public, no README, no `.gitignore`.
2. Upload every file in this folder to the root of the repository, including the hidden `.nojekyll` file. If you drag files into the browser upload box, hidden files are often skipped, so create `.nojekyll` manually with **Add file → Create new file**, name it `.nojekyll`, leave it empty, and commit.
3. Go to **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch**. Set branch to `main` and folder to `/ (root)`. Save.
5. Wait a minute or two. The site appears at `https://<your-username>.github.io/<repo-name>/`.
6. Tick **Enforce HTTPS** on the same Pages screen once it becomes available.

`index.html` must sit at the root of the repository, not inside a subfolder, or step 5 will show a 404.

## Connecting the GoDaddy domain later

Not done yet. When you are ready, the short version is:

- Decide whether `walkwithoutsugar.com` or `www.walkwithoutsugar.com` is the primary address.
- Add a file named `CNAME` to this repository containing only that address, on a single line, no `https://`.
- In GoDaddy DNS, point the domain at GitHub Pages. For the bare domain that means four `A` records to GitHub's Pages addresses plus a `CNAME` for `www`. For `www` as primary it is one `CNAME` to `<your-username>.github.io`.
- Back in **Settings → Pages**, enter the domain under **Custom domain** and wait for the DNS check to pass, then tick **Enforce HTTPS**.

Two cautions for that day:

- The domain currently serves the Wix site. The moment DNS changes, the old site stops resolving. Have this one live and checked on the `github.io` address first.
- Only change `A` and `CNAME` records. Leave `MX` and `TXT` records alone so nothing else attached to the domain breaks.

## Known things to finish

**Images are hotlinked from Wix.** Every photo loads from `static.wixstatic.com`, which is the Wix media library behind the old site. They work today, but they will break if that media is deleted or the Wix plan lapses, and they are larger than they need to be.

To fix: in the Wix dashboard open **Media → File Share**, download the originals, compress them (Squoosh or TinyPNG, aim for WebP under 200 KB each), put them in an `assets/` folder in this repository, and replace the `https://static.wixstatic.com/...` URLs in `index.html` with `assets/filename.webp`.

**Email address is a placeholder.** `index.html` contains `hello@walkwithoutsugar.com` in two places, marked with an HTML comment. Replace it with the real inbox before launch, or remove the email card and leave WhatsApp only.

**Stock photography.** The laboratory, jogging, diet and outdoor fitness images came from the old site's stock library. Real photographs of the centre, the EECP chair and a consultation would carry far more weight.

**Tailwind and fonts load from CDNs.** Fine for now, and it keeps the file editable by hand. For a faster site later, compile Tailwind to a static stylesheet and self-host the two fonts.

**Sitemap.** Worth adding once the domain is attached, since a sitemap needs absolute URLs.

## Editing the content

Everything is in `index.html`, in reading order, with commented section banners:

`NAV`, `DRAWER`, `HERO`, `WELCOME`, `FEATURED`, `FOUNDER`, `METHOD`, `PROGRAMS`, `FIRST VISIT`, `HABIT`, `VOICES`, `PARTNERS`, `VISIT`, `FOOTER`.

Search for the banner you want and edit the text between the tags. Colours live in the `tailwind.config` block and the `:root` variables near the top of the `<style>` block.

The phone number appears in several links as `wa.me/60163113133`. Search and replace all instances if it changes.

Opening hours appear in three places: the `VISIT` section, the footer, and the structured data block in `<head>`. Update all three so search results stay accurate.
