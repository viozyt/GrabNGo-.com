# GrabNGo Website Rebuild + SEO Overhaul — Paste-Ready Kit

Everything in this repo is built to be **pasted into Squarespace** — no build steps, no hosting changes. Each file states its exact destination at the top.

- **Plan and rationale:** `PLAN.md`
- **Fact sources (do not invent claims beyond these):** `source/property-partner-packet.md`, `source/one-pager.md`

## What's edited vs. new

| Page | Status |
|---|---|
| Home, About, Contact | **Edited** — existing pages, new copy/SEO/slugs (`pages/home.md`, `pages/about.md`, `pages/contact.md`) |
| FAQ, Service Areas, Industries, How It Works | **New pages** (`pages/faq.md`, `pages/service-areas.md`, `pages/industries.md`, `pages/how-it-works.md`) |
| Resources (blog) + Article 1 | **New** — Squarespace Blog feature (`blog/01-micro-market-vs-vending-machine-chicago.md`) |

## Paste order

1. **Slugs + redirects.** Change `/about-2` → `/about` and `/contact-1` → `/contact` (each page's Page Settings → General → URL Slug), then paste `code/url-mappings.txt` into Settings → Developer Tools → URL Mappings.
2. **SEO titles + meta descriptions.** From the table at the top of each file in `/pages`: Page Settings → SEO → SEO Title / SEO Description. Every page gets both.
3. **Header injection.** Fill in `[LOGO-URL]`, then paste `code/header-injection.html` into Settings → Advanced → Code Injection → Header. (Fonts, `summary_large_image` Twitter card, LocalBusiness schema.)
4. **Custom CSS.** Paste `code/custom-css.css` into Design → Custom CSS. It keeps the site's existing look — Montserrat everywhere + orange pill buttons only. If your brand orange isn't `#FF7A1A`, find-replace it.
5. **Build the pages — one Code Block per page.** Every page is a single self-contained file in `code/full-pages/` (dark style, Montserrat, orange). Paste each into a blank section on its page; the header comment in each file carries its SEO fields, image placeholders, and injection pairing. The Contact form and the blog stay native. (`code/blocks/` holds the same components as standalone pieces; `/pages` remains the copy/SEO reference.)
6. **Per-page injections.** From `code/page-injections/`: `faq.html`, `industries.html`, `how-it-works.html` into their pages' Page Header Code Injection; the matching single `<meta>` line from `og-descriptions.html` into Home, About, Contact, Service Areas, and the blog landing. Set a Social Image on every page.
7. **Blog.** Enable the Blog feature at `/resources`, publish Article 1 from `blog/01-micro-market-vs-vending-machine-chicago.md`, paste `code/page-injections/article-01.html` (fill the placeholders) into the post's header injection.
8. **Footer.** Remove the broken empty image element; add the NAP text block (see `pages/contact.md`, Section 5). `code/footer-injection.html` is an analytics placeholder for later.
9. **Audit.** Run `audit/manual-checklist.md` top to bottom on the live site.

## Section 5 defects → where each fix lives

| Defect | Fix location |
|---|---|
| 1. Empty meta descriptions | Every `/pages` + `/blog` file, "Meta description" row |
| 2. Bare title tags | Every `/pages` + `/blog` file, "Title tag" row |
| 3. Junk URLs `/about-2`, `/contact-1` | Paste order step 1 + `code/url-mappings.txt` |
| 4. Broken footer image | Paste order step 8 + `pages/contact.md` §5 |
| 5. No schema | `code/header-injection.html` (LocalBusiness) + `code/page-injections/` (FAQPage, Service ×2, Article) |
| 6. Twitter `summary` card / missing og tags | `code/header-injection.html` + `code/page-injections/og-descriptions.html` + per-page Social Images |
| 7. Keyword-free H1 | Hero Code Block in `pages/home.md` §1 (brand line stays visual; H1 carries keywords); every page file specifies its single H1 |
| 8. Site too thin (3 pages) | Four new pages in `/pages` |
| 9. No blog | Paste order step 7 + `/blog` |

## Content cadence (recommendation)

Publish the five pipeline posts in `blog/pipeline-briefs.md` **one every 2–3 weeks**, in the order listed. Consistency beats bursts — do not publish several at once and then go quiet.

## Non-negotiables carried through this kit

- **Brand rule:** "vending" appears only in SEO metadata, H1s, and search-intent copy; body copy positions GrabNGo as a premium micro-market amenity, never "a vending company."
- **Facts:** every number and claim traces to `source/`. Do not add statistics without a source.
- **Micromart attribution:** every Micromart photo needs the caption in `audit/manual-checklist.md` §1.
- **NAP consistency:** GrabNGo · Aurora, IL · (630) 864-5679 · josh@getgrabngo.com — identical in footer, schema, Contact page, and the Google Business Profile.

## Phase 2 — flagged, not built

Do not let these delay launch:
- "Is Your Property a Fit?" quiz (Code Block + plain JS → pre-filled Contact form)
- Savings/convenience calculator (same approach)
- Embedded scheduling (Calendly-style) for site evaluations
- Case studies / testimonials once the first placements go live — eventually the strongest conversion asset on the site
