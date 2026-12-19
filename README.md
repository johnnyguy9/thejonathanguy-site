# TheJonathanGuy.com

Source for [thejonathanguy.com](https://thejonathanguy.com), the personal site of Jonathan Guy. Hand-written HTML and CSS with about 1 KB of JavaScript, no framework and no build step, deployed on Cloudflare Pages straight from this repository.

## Why static

The site is a handful of pages that change rarely. Shipping plain files keeps it fast on any connection, removes the dependency and build surface entirely, and makes the content easy for search engines and AI assistants to read.

## Structure

| Path | Purpose |
| --- | --- |
| `index.html` | Home: bio, origin story, companies, principles |
| `family.html`, `lake-life.html` | Photo pages |
| `contact.html` | Contact and company links |
| `404.html` | Not-found page |
| `style.css`, `main.js` | One stylesheet. Script handles the mobile menu, scroll reveal, and footer year. |
| `images/` | Photos in WebP and JPEG |
| `credentials/` | Certificate files linked from the bio |
| `llms.txt`, `llms-full.txt` | Short and long machine-readable summaries for AI assistants |
| `robots.txt`, `sitemap.xml` | Crawl rules, including content signals for search and AI use, and the page index |
| `_headers` | Cloudflare Pages security and cache headers |
| `_redirects` | Legacy routes and short aliases such as `/hire` |
| `.assetsignore` | Keeps scripts, partials, and staging folders out of the deployment |

## Search and AI visibility

- JSON-LD on every page. The home page describes the person, the business, education credentials, and service area with schema.org types (`Person`, `ProfessionalService`, `EducationalOccupationalCredential`, `WebSite`).
- `llms.txt` gives assistants a compact, factual index of the site, with `llms-full.txt` as the long form.
- Canonical URLs, a sitemap, and explicit crawl rules.

## Delivery

`_headers` sets HSTS with preload, `X-Content-Type-Options`, `X-Frame-Options`, a strict referrer policy, and a permissions policy that disables camera, microphone, and geolocation. The stylesheet is cached as immutable for a year, HTML for five minutes with revalidation.

## Edit and deploy

Edit the HTML, commit, and push to `main`. Cloudflare Pages publishes the repository root with no build command. To preview locally:

```bash
python3 -m http.server 8080
```
