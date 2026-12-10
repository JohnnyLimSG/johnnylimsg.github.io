# Johnny Lim — personal site

Plain HTML/CSS, no build step. GitHub Pages serves these files exactly as they are.

## What's in here

| File | What it does |
|---|---|
| `index.html` | Home page: hero, about, what I do, how I work, selected projects, career, skills, latest posts, contact |
| `blog/index.html` | List of all blog posts |
| `case-studies/` | Case studies list and one folder per case study (no company names) |
| `blog/seo-vs-geo/index.html` | First post: SEO vs GEO |
| `blog/post-template/index.html` | Copy this to start a new post (hidden from Google) |
| `assets/styles.css` | All styling |
| `assets/Johnny_Lim_Resume.pdf` | Resume download (phone number removed for the public version) |
| `resume/resume.html` | Source for the resume PDF (hidden from search engines) |
| `assets/img/` | SVG illustrations: hero, selected projects, blog diagrams |
| `assets/og-image.png` | Preview image shown when the link is shared on LinkedIn/WhatsApp |
| `sitemap.xml` | List of pages for Google (submit in Search Console) |
| `robots.txt` | Lets search engines and AI crawlers in; points to the sitemap |
| `llms.txt` | Plain-text summary of you and the site for AI tools |
| `404.html` | "Page not found" page |
| `.nojekyll` | Tells GitHub to serve the files as-is (keep this file) |

Every page has a title, a meta description, a canonical URL, Open Graph tags and JSON-LD schema
(Person, WebSite, ProfilePage, Blog, BlogPosting). Everything links by `@id`: posts point to the Person
(`/#person`) as author and to the Blog (`/blog/#blog`) via `isPartOf`.

---

## Images

Illustrations live in `assets/img/` as small SVG files (a few KB each), so the site stays fast.
Always give an `<img>` a `width`, a `height` and a descriptive `alt`, and add `loading="lazy"` to
any image below the first screen.

**Headshot:** `assets/img/johnny-lim.jpg` (plus a smaller `.webp` copy) is used in the About
section, the author box on posts and the Person schema `image`. To change it, replace both files
with a square photo of the same name.

**Brand colours:** use these for banners, share images, tables, charts and diagrams, so they
match the digital marketing guide's banner (the reference design):

| Colour | Hex | Use |
|---|---|---|
| Teal | `#0f6b5c` | Main brand colour: title panels, table headers, accents |
| Charcoal | `#16211f` | Dark panels and backgrounds, body text on light |
| Gold | `#d9a441` | Highlight: the key number or the one item to notice |
| Mint | `#5fc2ad` | Secondary accent on dark backgrounds |
| Pale mint | `#bfe9de` | Labels and small text on teal |
| Off-white | `#faf8f4` | Text on dark; never as a banner background (it matches the page) |
| Grey-green | `#b9cbc6` | Secondary text on charcoal |

Banners should not use the page background colour, so they stand out from the page. The same
colours are available in `assets/styles.css` as `--accent`, `--ink`, `--brand-gold`,
`--brand-mint` and `--paper`.

---

## Publishing on GitHub Pages (about 10 minutes, all in the browser)

1. **Create a GitHub account** at github.com if you don't have one. Your username becomes your
   web address: `https://username.github.io`.
2. **Create the repository.** Click **+ → New repository**. Name it **exactly**
   `username.github.io` (your username). Set it to **Public** and click **Create repository**.
   > Use this exact name. It puts the site at the root of the address, which the canonical URLs,
   > sitemap and 404 page all expect.
3. **Upload the files.** On the new repo page, click **uploading an existing file**. Unzip the site
   on your computer, open the folder, select everything *inside* it (including the `blog` and
   `assets` folders) and drag it into the browser. Click **Commit changes**.
   - `.nojekyll` is a hidden file. On a Mac, press **Cmd+Shift+.** in Finder to show it.
     If it doesn't upload, click **Add file → Create new file**, name it `.nojekyll`, leave it empty
     and commit.
4. **Turn on Pages.** Go to **Settings → Pages**. Under *Build and deployment*, set Source to
   **Deploy from a branch**, Branch to **main** and folder to **/ (root)**. Click **Save**.
5. Wait 1–2 minutes and visit `https://username.github.io`. The Actions tab shows build progress.

### Get it into Google

1. Go to Google Search Console → **Add property → URL prefix** → enter your site address.
2. Verify with the **HTML tag** method: copy the `<meta name="google-site-verification" ...>` tag
   and paste it into `index.html` on the line after `<meta charset="utf-8">`. Commit, then click Verify.
3. Go to **Sitemaps** and submit `sitemap.xml`.
4. Do the same in Bing Webmaster Tools. You can import straight from Search Console. Bing's index
   feeds several AI search tools, so this is worth the five minutes.

---

## Adding a blog post

1. In GitHub, open `blog/post-template/index.html` and copy its contents.
2. Click **Add file → Create new file** and name it `blog/your-post-slug/index.html`.
   Use a short slug with hyphens, e.g. `blog/geo-for-recruitment-firms/index.html`.
3. Paste the template and replace:
   - the `<title>`, `meta description`, `og:title`, `og:description`
   - `your-post-slug` in the canonical URL, `og:url` and `mainEntityOfPage`
   - the dates (`datePublished`, `dateModified`, the visible date). Schema dates use the full
     format with Singapore time, e.g. `2026-11-25T09:00:00+08:00`
   - the headline, the "Short answer" box and the body
   - **delete** the yellow note box and the `<meta name="robots" content="noindex">` line
4. Add the post to the top of the list in `blog/index.html` and in the "Latest writing" section of
   `index.html`. Copy an existing `<li>…</li>` block and edit it.
5. Add a `<url>` line to `sitemap.xml` and a line to `llms.txt`.
   (The template already includes the Google Analytics tag, `G-6NB24EQ7NC`. Keep it in every new page.)
6. Commit. The post is live in a minute or two.

When you update a post later, change its `dateModified` and the `<lastmod>` in `sitemap.xml`.

### Notifying Bing (IndexNow)

`ce5a1ce6fe5c9c8e30223be8e8eb6eee.txt` in the root is the site's IndexNow key; keep it there. After publishing or updating a
page, ping Bing (and other IndexNow engines) so it's crawled straight away:

```bash
curl -s -X POST https://api.indexnow.org/indexnow -H 'Content-Type: application/json' \
  -d '{"host":"johnnylimsg.github.io","key":"ce5a1ce6fe5c9c8e30223be8e8eb6eee","keyLocation":"https://johnnylimsg.github.io/ce5a1ce6fe5c9c8e30223be8e8eb6eee.txt","urlList":["https://johnnylimsg.github.io/blog/your-post-slug/","https://johnnylimsg.github.io/blog/","https://johnnylimsg.github.io/"]}'
```

A `200` or `202` response means it was accepted. Google doesn't use IndexNow; it relies on the sitemap.

**Tip for GEO:** put a direct 2–3 sentence answer in the "Short answer" box, use headings phrased
the way people ask questions, and include something original: your own data, examples or opinion.
That's the part AI answer engines tend to quote.

## Email links

The email address isn't written in the HTML, to keep it away from spam bots. Email buttons look like
`<a href="#" data-u="yuantenglim" data-d="gmail.com">Email me</a>`, and `assets/email.js` turns them
into normal email links when the page loads. New pages need the same script tag before `</body>`.

## Updating the resume

The PDF is generated from `resume/resume.html`. Edit that file, then print it to A4 PDF and save it
as `assets/Johnny_Lim_Resume.pdf` (Chrome: open the file, Ctrl+P, Destination "Save as PDF",
Paper A4, Margins "Default", tick "Background graphics"). Keep it to two pages and a single column
so applicant tracking systems can read it.

## Optional: your own domain

Buy a domain (e.g. johnnylim.com), then in **Settings → Pages → Custom domain** enter it and follow
GitHub's DNS instructions. After that, find-and-replace `https://username.github.io` with
`https://johnnylim.com` across all files, so the canonical URLs and sitemap match.
