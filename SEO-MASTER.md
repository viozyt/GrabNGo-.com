# SEO Master Reference — Single Source of Truth

This is the definitive SEO layer for the final site (post-rebuild, Naperville-targeted). If any other file disagrees with this one, this one wins. All values below are validated: titles < 60 chars, metas 150–160 chars, one H1 per page, all JSON-LD parses, every page links to ≥ 2 others.

## Per-page SEO settings

Paste Title/Meta into each page's **Page Settings → SEO** tab. H1s are already inside the `code/full-pages/` files — never add a second H1.

| Page | Slug | SEO Title (len) | Meta (len) | H1 | Header injection |
|---|---|---|---|---|---|
| Home | `/` | `Vending Machine Company \| Naperville IL \| GrabNGo` (49) | 153 | Free Smart Vending & Micro-Markets — Naperville & the Chicago Suburbs *(the hero chip)* | HOME line from `page-injections/og-descriptions.html` |
| About | `/about` | `About GrabNGo \| Owner-Operated Micro-Markets \| Aurora IL` (56) | 152 | The Owner-Operated Micro-Market Company in Aurora, IL | ABOUT line, same file |
| Contact | `/contact` | `Book a Free Site Evaluation \| GrabNGo \| Aurora IL` (49) | 155 | Book a Free 15-Minute Site Evaluation | CONTACT line, same file |
| FAQ | `/faq` | `Micro-Market & Vending FAQ \| GrabNGo \| Aurora IL` (48) | 153 | Micro-Market Questions, Answered Straight | `page-injections/faq.html` (FAQPage schema, 29 Q&As) |
| Service Areas | `/service-areas` | `Vending & Micro-Market Service \| Chicago Suburbs \| GrabNGo` (58) | 156 | Vending & Micro-Market Service Across Aurora and the Chicago Suburbs | SERVICE AREAS line from `og-descriptions.html` |
| Industries | `/industries` | `Office & Apartment Vending Service \| Illinois \| GrabNGo` (55) | 160 | Vending & Micro-Market Service for Offices, Apartments, Gyms & More | `page-injections/industries.html` (Service schema) |
| How It Works | `/how-it-works` | `How Smart Vending Micro-Markets Work \| GrabNGo` (46) | 153 | How the GrabNGo Smart Market Works | `page-injections/how-it-works.html` (Service schema) |
| Naperville | `/naperville-micro-markets` | `Vending Machine Company Naperville IL \| GrabNGo` (47) | 160 | Free Micro-Markets & Smart Vending for Naperville Properties | `page-injections/naperville.html` (Service schema) |
| Resources (blog) | `/resources` | `Micro-Market & Vending Resources \| GrabNGo` (42) | 154 | *(blog landing — Squarespace renders the blog title)* | RESOURCES line from `og-descriptions.html` |
| Article 1 | `/resources/micro-market-vs-vending-machine-chicago` | `Micro-Markets vs. Vending Machines \| Chicago 2026 Guide` (55) | 155 | Micro-Markets vs. Vending Machines: What Chicago-Area Property Managers Need to Know in 2026 | `page-injections/article-01.html` (BlogPosting schema — fill placeholders) |

The exact meta description strings live in each `full-pages/` file's header comment (pages) and in `blog/01-...md` (blog) — copy from there, they are character-exact.

## Site-wide layer

- **Header Code Injection** (`code/header-injection.html`): Montserrat font, `twitter:card summary_large_image`, LocalBusiness JSON-LD (name, Aurora IL locality, phone, email, founder, 21-town areaServed). Fill `[LOGO-URL]` before pasting.
- **301 redirects** (`code/url-mappings.txt`): `/about-2 -> /about 301`, `/contact-1 -> /contact 301`.
- **Social Image**: set on every page (Page Settings → Social Image) — this supplies og:image for the large share card.
- **NAP** — identical everywhere (footer, schema, Contact, Google Business Profile): `GrabNGo · Aurora, IL · (630) 864-5679 · josh@getgrabngo.com`.

## Keyword targeting map (final)

| Query cluster | Owning page |
|---|---|
| vending machine company Naperville / Naperville IL | **/naperville-micro-markets** (primary) + Home (secondary) |
| vending machine company Chicago suburbs / smart vending Chicagoland | Home, Service Areas |
| office / apartment vending machine service [town] | Industries, Service Areas |
| free vending machine for business Illinois; no cost vending apartment | FAQ, Home |
| micro market Aurora IL; modern/upgraded vending service | Home, How It Works |
| are micro-markets better than vending machines | FAQ (exact-match header) + Article 1 |
| how much space does a micro-market need | FAQ (exact-match header) + blog post 2 |
| second/third-shift food access; who stocks a micro-market; replace unreliable vending | FAQ headers + blog pipeline posts 3–6 |

**Known trade-off (owner's call, 2026-07):** Home and the Naperville page both target Naperville. If, after a few months, Search Console shows them competing for the same queries, the clean fix is retitling Home to `Vending Machine Company | Chicago Suburbs | GrabNGo` and letting the landing page own Naperville outright.

## After pasting — Search Console sequence

1. Verify ownership of `getgrabngo.com` in Google Search Console.
2. Submit `https://getgrabngo.com/sitemap.xml` (Squarespace auto-generates it; it should list all 9 pages + the blog post).
3. Request indexing for the Home page and `/naperville-micro-markets` (URL Inspection → Request Indexing).
4. Run the Rich Results test on Home, `/faq`, `/industries`, `/how-it-works`, `/naperville-micro-markets`, and the article.
5. Confirm the Google Business Profile NAP matches the footer character-for-character.
6. Full checklist: `audit/manual-checklist.md`.
