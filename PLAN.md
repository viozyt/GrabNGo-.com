# GrabNGo Website Rebuild + SEO Overhaul — Phase A Plan

## Context

GrabNGo (getgrabngo.com) is a free, owner-operated micro-market amenity serving the Fox Valley corridor and greater Chicagoland. The live Squarespace site is three pages with strong copy but broken technical SEO: empty meta descriptions, bare title tags, junk URLs (`/about-2`, `/contact-1`), no schema, no blog, keyword-free H1s. The goal is not a flashy rebuild — it's a site that makes a property manager think "established, professional, low-risk, easy to say yes to" and books a site evaluation, while owning branded search and building Fox Valley local relevance.

**Constraints that shape everything below:**
- Site stays on Squarespace. Every deliverable is paste-ready and labeled with its exact destination (Custom CSS / Header Code Injection / per-page injection / Code Block / native editor). No build steps.
- Brand voice never says "vending company" — except in SEO metadata/H1s, which deliberately use "vending machine" language to capture search volume, then reposition to "micro-market amenity" in body copy.
- No invented facts. All claims trace to the Property Partner Packet, the one-pager, or cited industry sources.
- This repo (`viozyt/grabngo-.com`) is **empty** — it will become the source-of-truth deliverable: per-page copy docs + labeled code snippets, organized for pasting.

**Source material — located via connected Google Drive:**
- ✅ **GrabNGo Property Packet** (Doc `1o1tHeCPEWu6KxnfXoGGyFisRHkaqJG-AMYWTpMuf_dQ`) — read in full. All sections present: Foreword, 01–11, Appendix A (Plain-English Agreement Guide), B (Machine Specs), C (Sample Products).
- ✅ **One Pager GrabNGo** (Doc `1ozym-Vn1pc91Oje01Jm6E8gS7OnI9T_Il1eSdzAELPI`) — read in full; contains the sharper Traditional Vending vs. GrabNGo comparison to use on Home.
- ✅ **FAQ Simple GrabNGo** (Doc `1v0uezCJYn5T7AMQdtshsT20HiFzJtAa9vjxTPiBlwsc`) — available as secondary FAQ source.
- ✍️ **Article 1** ("Micro-Markets vs. Vending Machines: What Chicago-Area Property Managers Need to Know in 2026") — not found in Drive; **user confirmed: write it in full during Phase B**, with its own title tag, meta description, keyword targets, internal links (How It Works, FAQ), Article schema, and cited industry sources (NAMA, Cantaloupe, Automatic Merchandiser).
- ⚠️ **Micromart imagery attribution:** all machine photos are Micromart Inc.'s, and the packet carries required trademark/courtesy lines. Website image captions/credits must carry the same attribution where Micromart imagery is used.

**Other notes:**
- Live-site crawl was blocked by this environment's network proxy (403 on getgrabngo.com); Section 5 defect list is treated as verified ground truth. The "also verify" items (image sizes, alt text, heading hierarchy, sitemap, canonicals) get an audit checklist the user can run in-browser.
- This git repo/remote is empty (zero commits) — Phase B builds it from scratch as the paste-ready deliverable.

**Key verified facts from the packet (the only claims Phase B copy may use):**
- Stats: 99.9% transaction payout, 99.9% uptime, 99.5% product recognition accuracy, 24/7/365 support, $0 cost to property, 2–8 week install, 72-hr major repairs once parts in hand, restock 1–2×/week after month one (2–3×/week during month one)
- Machine: Micromart GEN4 Smart Cabinet; 79"H × 30"W × 37.75"D, 340 lbs, standard 120V outlet, own cellular connection (multi-carrier SIM), no property network access needed; fridge/freezer/pantry mix-and-match; full setup ≈ 90" × 38" floor space
- Certifications: NSF/ANSI 7, NAMA listed, ETL Intertek energy verified, safety listed US/Canada (QPS/TÜV SÜD)
- Terms: free to property; 3-year agreement, exit after year 1 with 90 days' notice at no fee; removal fee only for early exit in year 1; no revenue share standard (negotiable up to 5%); ordinary theft/shrinkage absorbed by GrabNGo; fully insured, COI + additional insured available; food handler certified + county health permit; exclusivity with grandfather clause for existing vendors
- Fit criteria: 500+ daily foot traffic, visible spot, secure monitored area, standard outlet, clear delivery path
- Product-mix by vertical (Section 05): gyms → protein/water/sports drinks/bars; medical offices & workplaces → coffee drinks, snacks, healthier meals; apartments → wider drinks, candy, chips, late-night snacks; industrial → sports/energy drinks, filling snacks
- Voice anchors: "invisible presence," "no investors, no hype," "That's the pitch. Everything from here is just proof."

---

## 1. Confirmed Sitemap

| # | Page | URL slug | Status | Purpose |
|---|------|----------|--------|---------|
| 1 | Home | `/` | Redesign | Convert: problem → what it is → how it works → objections → CTA |
| 2 | About | `/about` | Redesign + re-slug from `/about-2` | Trust: Joshua's story, owner-operated, "no investors, no hype" |
| 3 | Contact | `/contact` | Redesign + re-slug from `/contact-1` | Book a site evaluation (native form: name, property name, property type, email, phone, best time) |
| 4 | FAQ | `/faq` | **New** | Objection-killing + Keyword Layer 2 capture + FAQPage schema |
| 5 | Service Areas | `/service-areas` | **New** | Local SEO: genuinely distinct sections per Fox Valley town |
| 6 | Industries We Serve | `/industries` | **New** | Vertical-specific pitch: Apartments/Hotels, Offices, Gyms, Warehouses, Schools & Colleges |
| 7 | How It Works / Technology | `/how-it-works` | **New** | Self-checkout UX, security build, install timeline, certifications |
| 8 | Resources (Blog) | `/resources` | **New** (Squarespace Blog) | Article 1 at launch + 5-post pipeline |
| — | Packet download (gated) | section on `/contact` or `/resources` (recommend: dedicated section on Contact + CTA links site-wide) | **New** | Lead magnet: short form → PDF |

**301 redirects (Settings → Developer Tools → URL Mappings):**
```
/about-2 -> /about 301
/contact-1 -> /contact 301
```

**Internal-link mesh (every page links to ≥2 others):**
- Home → How It Works, Industries, FAQ, Contact
- About → Home, Contact, FAQ ("Trust & the Company" answers)
- FAQ → How It Works, Service Areas, Contact
- Service Areas → Industries, Contact
- Industries → How It Works, Service Areas, Contact
- How It Works → FAQ, Industries, Contact
- Resources posts → 2+ money pages each (per-post mapping in §2)
- Contact ← linked from every page's closing CTA

---

## 2. Keyword-to-Page Mapping

### Layer 1 — direct commercial intent

| Page | Primary keyword (title/H1) | Secondary keywords (body/H2s) |
|------|---------------------------|-------------------------------|
| Home | vending machine company Aurora IL | micro market Aurora IL; smart vending Chicagoland; free vending machine for business Illinois |
| Service Areas | vending machine service Chicago suburbs | office vending machines Naperville / St. Charles / Geneva / Batavia; vending machine service near me; town names woven per-section |
| Industries | office & apartment vending machine service | apartment vending machine service [town]; no cost vending machine apartment complex; warehouse vending alternatives |
| How It Works | modern vending service / smart micro-market technology | upgraded vending machine; self-checkout market; cashless micro-market |
| FAQ | free vending machine / micro-market questions | free vending machine for business Illinois; no cost vending machine apartment complex |
| About | Aurora IL vending & micro-market company (brand + trust) | owner-operated, Fox Valley — light keyword load; this page's job is trust |
| Contact | book a vending machine site evaluation Aurora IL | contact + NAP reinforcement |

Example title pattern (all <60 chars, `Primary Keyword | Location | Brand`):
- Home: `Vending Machine Company | Aurora IL | GrabNGo` (45)
- Service Areas: `Vending & Micro-Market Service | Chicago Suburbs | GrabNGo` — trim to fit 60
- FAQ: `Micro-Market & Vending FAQ | GrabNGo Aurora IL`

### Layer 2 — problem-based, pre-terminology (FAQ headers + blog)

| Query | Where it lives |
|-------|----------------|
| "are micro-markets better than vending machines" | FAQ header (exact match) + Article 1 |
| "how much space does a micro-market require" | FAQ header (exact match) + Blog post 2 |
| "alternatives to old vending machines" | FAQ + Blog post 6 ("Vending Machine Broken Again?") |
| "how to add food service without hiring employees" | FAQ + Industries (Offices) |
| "apartment amenities that cost management nothing" | Blog post 4 + Industries (Apartments) |
| "food access for overnight/second-shift employees" | Blog post 3 + Industries (Warehouses) |
| "who stocks and maintains a micro-market" | FAQ (Service & Maintenance group) |
| "how to replace unreliable vending machines" | Blog post 6 + How It Works comparison section |

### Blog pipeline (in priority order, one post every 2–3 weeks)

1. **Launch:** "Micro-Markets vs. Vending Machines…" → `/resources/micro-market-vs-vending-machine-chicago` (already written; implement its publishing notes) — links: How It Works, FAQ
2. "How Much Space Does a Micro-Market Actually Need?" — links: How It Works, Contact
3. "Food Access for Second and Third Shift Employees…" — links: Industries, Contact
4. "Apartment Amenities That Cost Management Nothing" — links: Industries, FAQ
5. "What Happens When a Micro-Market Underperforms?" — links: FAQ, About
6. "Vending Machine Broken Again? What Chicago-Area Properties Should Know…" — links: Service Areas, Contact

Each post: unique title/meta, one H1, Article schema, ≥2 internal links, alt text, closing "book a walkthrough" CTA, outbound citations (NAMA, Cantaloupe, Automatic Merchandiser).

### Anti-templating commitments (genuine differentiation)

- **Service Areas:** Aurora = industrial corridors + dense multifamily + downtown redevelopment; Naperville = corporate campuses + Class A offices; St. Charles/Geneva/Batavia = Tri-Cities riverfront downtowns, mixed office/retail, smaller multifamily; secondary towns get one honest grouped paragraph, not fake depth. Includes the "we evaluate every site for fit" line so it doesn't read as "we'll go anywhere."
- **Industries:** each vertical answers "why here specifically" — gyms: protein/hydration mix; offices: coffee + healthier snacks, no-hire food service; apartments: late-night convenience, retention, wider drink mix; warehouses: 2nd/3rd-shift access, energy drinks, filling food; schools: supervised-space fit. Product-mix specifics come from Packet Section 05.

---

## 3. Visual Direction

**Keep:** the orange-to-pink gradient bag/arrow logo (brand equity, non-negotiable).

**Direction — "quiet premium," dark-anchored:**
- **Palette:** near-black charcoal primary surfaces + warm off-white; the gradient demoted from background wash to *accent only* (CTAs, link hovers, small rules). Introduce a restrained gold as a secondary accent to echo the black-and-gold machine collateral — used sparingly (stat numerals, dividers), so site and physical unit read as one brand. Verdict on the collateral question: yes, pull it in, but as an accent system, not a theme swap.
- **Typography:** premium feel via a high-contrast pairing — a refined serif or high-grade grotesque for display headings, clean neutral sans for body. Delivered as Google Fonts via Header Code Injection + Custom CSS (Squarespace-safe). Generous scale contrast; tight, confident headlines.
- **Layout:** more whitespace, fewer boxes. Replace the checkmark/✕ SaaS comparison table with a typographic two-column "Traditional Vending / GrabNGo" treatment (styled via Custom CSS on a Code Block). Stat blocks become large numerals with small-caps labels, not template cards.
- **Photography:** real machine/product photography over mismatched stock; consistent treatment (slight dark overlay for text legibility, uniform corner radius). All images compressed and correctly sized; alt text everywhere.
- **Hero pattern:** brand line "Convenient. Cashless. Always Stocked." stays as the visual hero element (large display text), with the true H1 rendered as the keyword-bearing line beneath/above it — H1 status set via a Code Block or heading assignment so SEO and branding both get their job (resolves Section 5, defect 7).
- **Mobile-first:** every custom CSS block written mobile-first with min-width breakpoints; comparison layout stacks vertically on small screens.
- Everything ships as: Custom CSS (site-wide) + labeled Code Blocks; no theme hacks that break in Squarespace's editor.

---

## 4. Section 5 Defect Checklist — fix approach per item

| # | Defect | Fix | Destination |
|---|--------|-----|-------------|
| 1 | Empty meta descriptions (Home, About) | Write unique 150–160-char keyword-informed meta description for **every** page | Native: each page's Settings → SEO → SEO Description |
| 2 | Bare title tags ("GrabNGo", "About — GrabNGo") | Rewrite all titles: `Primary Keyword \| Location \| Brand`, <60 chars (table in §2) | Native: page Settings → SEO → SEO Title |
| 3 | Junk URLs `/about-2`, `/contact-1` | Change slugs to `/about`, `/contact`; add 301s (exact syntax in §1) | Page Settings → General → URL Slug + Settings → Developer Tools → URL Mappings |
| 4 | Broken footer image `![](<>)` | Delete the empty image block; replace with NAP text block (Name / Aurora, IL / (630) 864-5679 / josh@getgrabngo.com) matching Google Business Profile exactly | Native footer editor |
| 5 | No schema | LocalBusiness/Organization JSON-LD site-wide; FAQPage on /faq; Service on /industries + /how-it-works; Article on each post. Complete valid JSON-LD delivered per block | Header Code Injection (site-wide) + per-page Page Header Code Injection |
| 6 | Twitter card `summary`, missing og:description/og:image | Set `summary_large_image`, per-page og:description + og:image meta tags | Header Code Injection + per-page injection; og:image via page Social Image settings where native |
| 7 | H1 has no keywords ("Convenient. Cashless. Always Stocked.") | Keep brand line as visual hero display text; true H1 becomes keyword-bearing line (e.g. "Aurora's Free Smart Vending & Micro-Market Amenity") — one H1 per page, verified | Home hero section (Code Block or heading reassignment) |
| 8 | Only 3 pages — too thin | Add FAQ, Service Areas, Industries, How It Works, Resources (§1) | Native pages + Blog feature |
| 9 | No blog | Enable Squarespace Blog at `/resources`; publish Article 1; document 2–3-week cadence | Native Blog feature |

**"Also verify" audit (deliverable: a checklist the user runs in-browser, since crawl is proxy-blocked):**
- Image compression/dimensions: target ≤2500px wide, <500KB, export guidance per hero
- Heading hierarchy: one H1 per page, no skipped levels — per-page outline supplied with copy
- Alt text: written for every image alongside body copy (subject + location/product keyword)
- XML sitemap: Squarespace auto-generates `/sitemap.xml` — verify accessible + submit in Google Search Console
- Canonicals: Squarespace sets self-canonicals automatically — verify no conflicts after slug changes
- Mobile responsiveness: all custom CSS mobile-first; check comparison + stat sections at 375px

---

## 5. Phase B Execution Outline (after approval — Ultracode handoff)

Repo structure to build (this repo is the deliverable; user pastes from it into Squarespace):

```
/README.md                  — paste order, page-by-page checklist
/pages/home.md              — slug, title, meta, H1, full body copy, alt text, internal links
/pages/about.md             /pages/contact.md   /pages/faq.md
/pages/service-areas.md     /pages/industries.md /pages/how-it-works.md
/blog/01-micro-market-vs-vending.md  (+ pipeline briefs 02–06)
/code/custom-css.css        — "Paste into Design → Custom CSS"
/code/header-injection.html — fonts, OG/Twitter defaults, LocalBusiness JSON-LD
/code/footer-injection.html — if needed (analytics placeholder)
/code/page-injections/      — faq.html (FAQPage schema), industries.html, how-it-works.html (Service schema), per-post article schema template
/code/url-mappings.txt      — 301 syntax
/audit/manual-checklist.md  — the in-browser verification list
```

Every code file headed with a comment naming its exact Squarespace paste destination. Phase 2 items (quiz, calculator, Calendly, case studies) flagged in README as future — not built.

## 6. Verification

- All title tags counted <60 chars; all metas 150–160 chars (scripted length check before delivery)
- All JSON-LD validated (schema.org validator syntax; well-formed JSON checked locally)
- NAP identical in footer, schema, and Contact page
- Internal-link mesh audited: every page links to ≥2 others
- Post-paste (user-side): Google Rich Results test on /faq and a blog post; Search Console sitemap submission; live check of 301s
