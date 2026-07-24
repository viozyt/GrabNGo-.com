# Squarespace Setup Guide — Click-by-Click

Follow top to bottom. Each step names the exact Squarespace screen. Depending on your Squarespace version, "Settings → Advanced" may appear as "Settings → Developer Tools" — same features, slightly different menu names.

**Before you start:**
- [ ] You need the **Business plan or higher** for code injection and Custom CSS. Check under Settings → Billing.
- [ ] Have the logo file and your best machine photos exported (JPEG, ≤2500px wide, under ~500KB each).
- [ ] Open this repo's files side-by-side as you go.

**Suggested pacing:** Steps 1–4 in one sitting (~30 min, the technical fixes). Step 5 is the long one — one page per sitting is fine. Steps 6–9 to finish.

---

## Step 1 — Fix the URLs (5 min)

1. In Squarespace: **Pages** (left sidebar).
2. Hover the **About** page → click the ⚙️ gear.
3. **General** tab → find **URL Slug** → change `about-2` to `about` → Save.
4. Repeat for **Contact**: change `contact-1` to `contact` → Save.
5. Go to **Settings → Developer Tools → URL Mappings** (older UI: Settings → Advanced → URL Mappings).
6. Paste these two lines exactly (from `code/url-mappings.txt`) → Save:
   ```
   /about-2 -> /about 301
   /contact-1 -> /contact 301
   ```
7. Test: visit `getgrabngo.com/about-2` in a private window — it should land on `/about`.

## Step 2 — Header code injection (10 min)

1. Open `code/header-injection.html` from this repo.
2. First, get your logo URL: in Squarespace, go to any page → add a temporary Image Block → upload the logo → right-click the placed image → "Copy Image Address" → delete the temporary block. (Or use an existing uploaded copy of the logo.)
3. In the file, replace both `[LOGO-URL]` placeholders with that URL.
4. Go to **Settings → Developer Tools → Code Injection** → paste the whole file into the **HEADER** box → Save.

This one paste fixes the fonts, the tiny-thumbnail Twitter card, and adds the LocalBusiness schema site-wide.

## Step 3 — Custom CSS (5 min)

**Design direction: the site's existing look stays.** The CSS only enforces Montserrat everywhere and your orange pill buttons — it does not restyle the site.

1. Go to **Design → Custom CSS** (newer UI: Website → hover the site preview → Design → Custom CSS). If old CSS from a previous attempt is in there, clear it first.
2. Paste the entire contents of `code/custom-css.css` → Save.
3. If your exact brand orange isn't `#FF7A1A`, sample the real hex from your hero button and find-replace `#FF7A1A` in the CSS (and in any `code/blocks/` file you use).

## Step 4 — SEO titles and descriptions, every page (15 min)

For each page file in `/pages` (and later, the blog post):

1. **Pages** → hover the page → ⚙️ gear → **SEO** tab.
2. Copy the **Title tag** from the file's top table into **SEO Title**.
3. Copy the **Meta description** into **SEO Description**.
4. Save.

Do Home, About, and Contact now. You'll do the same for each new page as you create it in Step 5.

Note for Home: the SEO Title goes in the *page's* SEO tab. Also check **Settings → SEO** (site-wide) — if a "Site Title Format" appends "— GrabNGo" automatically, that's fine as long as the final title stays under ~60 characters; our titles already include the brand, so set the format to just `%p` (page title only) if the option exists.

## Step 5 — Build every page: one Code Block per page (the big one)

**Full rebuild, one paste per page.** Every page of the site lives in `code/full-pages/` as a single, complete, self-contained HTML file — dark style, Montserrat, orange, matching the hero look. Styling is inside each file; nothing else is needed for it to render.

**For each page:**
1. Existing page (Home, About, Contact): delete its current sections. New page (FAQ, Service Areas, Industries, How It Works): Pages → **+** → Blank Page, set the URL Slug per the file.
2. Add Section → Blank → Add Block → **Code** → paste the entire file.
3. Follow the instructions in the comment at the top of the file — each one lists its exact SEO Title/Description to paste, any `[IMAGE-URL]` placeholders to fill (or delete), and which per-page injection to add.

| File | Page | Notes |
|---|---|---|
| `full-pages/home.html` | `/` | Replace `[HERO-IMAGE-URL]`; the chip above the headline is the keyword H1 |
| `full-pages/about.html` | `/about` | Optional `[PHOTO-URL]` of Joshua |
| `full-pages/contact.html` | `/contact` | **Add the native Form Block after the code block** — field list is in the file's header comment |
| `full-pages/faq.html` | `/faq` | Accordions built in, no JS; pair with `page-injections/faq.html` |
| `full-pages/service-areas.html` | `/service-areas` | — |
| `full-pages/industries.html` | `/industries` | Pair with `page-injections/industries.html` |
| `full-pages/how-it-works.html` | `/how-it-works` | Optional `[MACHINE-IMAGE-URL]`; pair with `page-injections/how-it-works.html` |
| `full-pages/naperville.html` | `/naperville-micro-markets` | Local landing page — can live in Not Linked; pair with `page-injections/naperville.html` |

**Section backgrounds:** the code inside each file draws its own full-width dark sections. If your Squarespace section adds big vertical padding around the block, set that section's height/padding to the minimum so the page reads as one continuous dark surface.

**Orange:** every file uses `#FF7A1A`. If your exact brand orange differs, find-replace it in each file before pasting.

(`code/blocks/` still exists — same components as standalone pieces — if you ever want to drop one section into a page without the full-page approach.)

**Contact specifics** (from `pages/contact.md`):
- Keep the native Form Block; set the fields exactly as the table specifies.
- The gated packet download needs the hidden `/packet-download` page — instructions are in the file, Section 4.

## Step 6 — Per-page code injection (10 min)

For each of these pages: **Pages** → ⚙️ gear → **Advanced** tab → **Page Header Code Injection**:

| Page | Paste |
|---|---|
| `/faq` | all of `code/page-injections/faq.html` |
| `/industries` | all of `code/page-injections/industries.html` |
| `/how-it-works` | all of `code/page-injections/how-it-works.html` |
| `/` (Home) | the single HOME `<meta>` line from `code/page-injections/og-descriptions.html` |
| `/about` | the ABOUT line from the same file |
| `/contact` | the CONTACT line |
| `/service-areas` | the SERVICE AREAS line |
| `/resources` (after Step 7) | the RESOURCES line |

Then, on **every** page: ⚙️ gear → **Social Image** → upload a strong photo (the hero shot is fine). That's what fills the large share card.

## Step 7 — The blog (30 min)

1. **Pages** → **+** → **Blog** → name it "Resources".
2. ⚙️ gear on the blog page → General → URL Slug: `resources`. SEO tab → title/meta from the top of `blog/01-micro-market-vs-vending-machine-chicago.md` (the "Blog setup" row).
3. Create a new post. Title: `Micro-Markets vs. Vending Machines: What Chicago-Area Property Managers Need to Know in 2026`.
4. Post settings → **Options** → Post URL: `micro-market-vs-vending-machine-chicago`.
5. Paste the body from the file, applying the H2/H3 headings as marked and the three outbound links (NAMA, VendingMarketWatch, Cantaloupe).
6. Set the featured image + its alt text; add categories `Micro-Markets`, `Property Management`.
7. Post settings → SEO → title/meta from the file.
8. Post settings → **Advanced** → Page Header Code Injection → paste `code/page-injections/article-01.html` **after** replacing `[PUBLISH-DATE]` (today, as YYYY-MM-DD), `[FEATURED-IMAGE-URL]`, and `[LOGO-URL]`.
9. Publish.

Future posts: follow `blog/pipeline-briefs.md`, one every 2–3 weeks, using `code/page-injections/article-template.html` for each post's schema.

## Step 8 — Footer (5 min)

1. Edit any page → scroll to the footer → click Edit.
2. **Delete the empty/broken image block** (it renders as a blank image on every page).
3. Add a Text Block with exactly:
   ```
   GrabNGo
   Aurora, IL
   (630) 864-5679
   josh@getgrabngo.com
   ```
   This must match your Google Business Profile character-for-character.
4. While in footer editing, make sure footer nav links point at the new `/about` and `/contact` slugs (Squarespace updates internal links automatically, but check).

## Step 9 — Verify (30 min)

Run `audit/manual-checklist.md` top to bottom on the live site. The critical five:
1. `/about-2` and `/contact-1` redirect (301) to the new slugs.
2. Every page shows exactly one H1 (console: `document.querySelectorAll('h1').length`).
3. Rich results test passes for Home, /faq, /industries, /how-it-works, and the blog post.
4. `getgrabngo.com/sitemap.xml` lists all pages → submit it in Google Search Console.
5. Share a page URL in iMessage/Slack — you should get a large image card with a real description.
