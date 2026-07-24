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

1. Go to **Design → Custom CSS** (newer UI: Website → hover the site preview → Design → Custom CSS).
2. Paste the entire contents of `code/custom-css.css` → Save.
3. Optional but recommended: open your logo in any image tool, sample the orange and pink hex values, and replace `--gng-grad-a` (orange) and `--gng-grad-b` (pink) at the top of the CSS if they differ from `#ff7a29` / `#ff3d77`.

Nothing will look different yet — the classes activate as you add the Code Blocks in Step 5.

## Step 4 — SEO titles and descriptions, every page (15 min)

For each page file in `/pages` (and later, the blog post):

1. **Pages** → hover the page → ⚙️ gear → **SEO** tab.
2. Copy the **Title tag** from the file's top table into **SEO Title**.
3. Copy the **Meta description** into **SEO Description**.
4. Save.

Do Home, About, and Contact now. You'll do the same for each new page as you create it in Step 5.

Note for Home: the SEO Title goes in the *page's* SEO tab. Also check **Settings → SEO** (site-wide) — if a "Site Title Format" appends "— GrabNGo" automatically, that's fine as long as the final title stays under ~60 characters; our titles already include the brand, so set the format to just `%p` (page title only) if the option exists.

## Step 5 — Rebuild the pages (the big one)

Work one file at a time from `/pages`. Each file maps every section to either a **native block** (Text, Heading, Image, Form, Button — use the normal editor) or a **Code Block** (Add Block → Code → paste the HTML snippet from the file).

**Order:** Home → About → Contact → then create the four new pages.

**Creating a new page:** Pages → **+** → Blank Page → name it → ⚙️ gear → General → set the URL Slug from the file (e.g. `faq`) → SEO tab → paste title/meta.

**Rules that apply to every page:**
- Exactly **one H1**. On Home it lives inside the hero Code Block — make sure no other heading on the page is set to Heading 1. On other pages, the first heading block is H1, everything else H2/H3 as marked.
- Every image: click the image → set the **alt text** given in the file. Micromart photos also get the attribution caption from the file.
- Buttons link where the file says (mostly `/contact`).
- Internal links: type them as written (e.g. link "the FAQ answers them straight" to `/faq`).

**Home specifics** (from `pages/home.md`):
- Delete the current hero heading; add a Code Block with the `gng-hero` HTML.
- Replace the stat blocks with the `gng-stats` Code Block.
- Delete the checkmark/✕ table; add the `gng-compare` Code Block.
- Also delete the broken footer image while you're in the editor (see Step 8).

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
