# GrabNGo Squarespace Rebuild — Clean-Slate Prompt

Copy everything below the line into a fresh session.

---

Build me a complete, paste-ready Squarespace website kit for GrabNGo. This is a clean-slate build — produce ONE way of doing everything. Do not produce alternative versions, optional approaches, or parallel file sets. One file per page, one paste per page, one guide. If you're unsure between two ways, pick one and commit.

## 1. The business (context)

GrabNGo is a free, fully managed, cashless micro-market amenity for properties in the Chicago suburbs. We install a smart self-checkout cooler/pantry (Micromart GEN4 Smart Store hardware) in high-traffic spots — apartment lobbies, office break rooms, gyms, warehouses, schools — stock it, service it, insure it, and handle every customer issue. The property pays nothing and does nothing; we earn margin on what sells, priced like nearby convenience stores.

Owner/operator: Joshua Haynes — also a full-time firefighter/paramedic. Runs every install, restock, and service call personally. No call center, no investors. Based in Aurora, IL; serving the Fox Valley corridor and Kane, DuPage, Kendall, and Will counties. Contact: josh@getgrabngo.com · (630) 864-5679 · getgrabngo.com. Site is on Squarespace and stays on Squarespace.

Brand rules: never call GrabNGo "a vending company" in body copy — we're a premium micro-market amenity. EXCEPTION: SEO titles, meta descriptions, and H1s deliberately use "vending machine" language to capture search volume, then body copy repositions. Always say plainly: free to the property, no purchase/lease/install fee/monthly charge. Owner-operated is a selling point — "you reach the owner, not a call center" appears more than once. Voice: direct, confident, a little blunt; short sentences; specific numbers; no corporate filler; willing to concede where vending still makes sense. NEVER invent statistics, claims, or credentials — use only the facts in Section 6.

## 2. Non-negotiable format

Everything must paste into Squarespace: Custom CSS panel, Header Code Injection, per-page Header Code Injection, Code Blocks, native blocks. No build steps, no npm, no external hosting.

**Deliverable structure (exactly this, nothing more):**

- `README.md` — numbered paste order, start to finish
- `site/home.html`, `site/about.html`, `site/contact.html`, `site/faq.html`, `site/service-areas.html`, `site/industries.html`, `site/how-it-works.html`, `site/naperville.html` — **each page is ONE self-contained Code Block file**: full page HTML with its own `<style>` inside, full-bleed dark sections (100vw breakout), working on paste with zero dependencies beyond the font loaded in the header injection. Each file starts with a comment stating: the page's URL slug, the exact SEO Title and Meta Description to paste into Page Settings → SEO, any [IMAGE-URL] placeholders, and which injection snippet to pair with it.
- `injections/header.html` — site-wide Header Code Injection: Montserrat font load, `<meta name="twitter:card" content="summary_large_image">`, LocalBusiness JSON-LD ([LOGO-URL] placeholder)
- `injections/` — per-page snippets: FAQPage schema for /faq, Service schema for /industries, /how-it-works, /naperville, BlogPosting schema for the article (+ a reusable template), and a per-page `og:description` meta line for every page
- `custom-css.css` — minimal: Montserrat on everything + orange pill styling on native Squarespace buttons. Nothing else.
- `redirects.txt` — URL Mappings lines
- `blog/article-1.md` — full launch article + its SEO fields
- `blog/pipeline.md` — briefs for the next 5 posts
- `checklist.md` — post-paste in-browser verification

Exceptions that stay native Squarespace (document them in the page file comments): the Contact form (Form Block; fields: Name*, Property name*, Property type* dropdown [Apartment/Condo, Office/Medical, Gym/Fitness, Warehouse/Industrial, School/College, Hotel, Other], Email*, Phone*, Best time to contact [Morning/Afternoon/Evening], Anything we should know?; submit "Request My Walkthrough"; storage → josh@getgrabngo.com) and the Blog feature at `/resources`.

## 3. Design (match this exactly — do not redesign)

The current site's look, which we like: dark near-black sections (#0e0e0e alternating #161616), white bold text, **Montserrat for everything** (400–800), orange accent **#FF7A1A**, fully-rounded orange pill buttons with uppercase bold labels, small uppercase letter-spaced "chip" kickers with a thin white border (border-radius 999px), soft 14px-radius cards with subtle white borders on dark, big orange stat numerals, orange ✓ checklists, numbered orange circle steps, mobile-first responsive. Photography: dark machine/product shots as hero backgrounds with a dark overlay.

The H1 trick (required on Home): the big visual headline is "Convenient. Cashless. Always Stocked." (with "Always Stocked." in orange) as an H2/display element; the page's single H1 is the small chip above it, styled identically to a kicker chip, reading "Free Smart Vending & Micro-Markets — Naperville & the Chicago Suburbs". Every page: exactly one H1.

## 4. Sitemap and SEO values (use these verbatim — they're validated: titles <60 chars, metas 150–160)

| Page | Slug | SEO Title | Meta Description |
|---|---|---|---|
| Home | `/` | Vending Machine Company \| Naperville IL \| GrabNGo | GrabNGo installs free, cashless micro-markets — the modern vending upgrade — for Naperville and Chicago suburb properties. Fully managed, $0 cost to you. |
| About | `/about` | About GrabNGo \| Owner-Operated Micro-Markets \| Aurora IL | Meet Joshua Haynes — the firefighter-paramedic who owns GrabNGo and runs every install, restock, and service call himself. No call center, no investors. |
| Contact | `/contact` | Book a Free Site Evaluation \| GrabNGo \| Aurora IL | Book a free 15-minute site evaluation for your Aurora or Chicago-suburb property. You'll talk directly to the owner: (630) 864-5679 or josh@getgrabngo.com. |
| FAQ | `/faq` | Micro-Market & Vending FAQ \| GrabNGo \| Aurora IL | Straight answers on cost, space, theft, contracts, and service for GrabNGo micro-markets — the smarter vending alternative for Chicago-suburb properties. |
| Service Areas | `/service-areas` | Vending & Micro-Market Service \| Chicago Suburbs \| GrabNGo | GrabNGo installs and services free micro-markets across the Fox Valley — Aurora, Naperville, St. Charles, Geneva, Batavia — and the greater Chicago suburbs. |
| Industries | `/industries` | Office & Apartment Vending Service \| Illinois \| GrabNGo | Free micro-markets tailored to apartments, offices, gyms, warehouses, and schools across Chicagoland. Each product mix is built for the people in your building. |
| How It Works | `/how-it-works` | How Smart Vending Micro-Markets Work \| GrabNGo | Tap a card, grab what you want, walk away. See how GrabNGo's smart micro-markets work — the technology, security, and 2–8 week install process explained. |
| Naperville | `/naperville-micro-markets` | Vending Machine Company Naperville IL \| GrabNGo | Free, fully managed micro-markets for Naperville offices, hotels, gyms & apartments — the modern vending machine alternative, installed & serviced by the owner. |
| Blog | `/resources` | Micro-Market & Vending Resources \| GrabNGo | Plain-spoken guides on micro-markets, vending alternatives, and property amenities from GrabNGo — written for Chicago-area property and facility managers. |
| Article 1 | `/resources/micro-market-vs-vending-machine-chicago` | Micro-Markets vs. Vending Machines \| Chicago 2026 Guide | Micro-markets vs. vending machines, compared honestly: selection, reliability, cost, and where each fits — a 2026 guide for Chicago-area property managers. |

Redirects (old Squarespace slugs): `/about-2 -> /about 301` and `/contact-1 -> /contact 301`.

Location logic: Home + the dedicated Naperville landing page target Naperville; NAP, LocalBusiness schema, and About stay **Aurora, IL** (must match the Google Business Profile: GrabNGo · Aurora, IL · (630) 864-5679 · josh@getgrabngo.com — put this in the footer too, and note the existing broken empty footer image must be deleted). Every page: internal links to ≥2 other pages; a closing orange CTA button to /contact.

## 5. Page content requirements

- **Home:** hero (H1 chip trick above) → problem ("your people leave the building") → stats band ($0, 99.9% uptime, 99.9% transaction payout, 99.5% product recognition, 24/7 support, 2–8 week install) → "everything handled" checklist → Tap/Grab/Close 3 steps → who-we-serve card grid (5 verticals + link card to /industries) → Traditional Vending vs. GrabNGo two-column comparison (no coils vs jams; tailored mix vs same old snacks; monitored 24/7 vs sits broken; we handle complaints vs your front desk; premium amenity vs vending machine) → certifications strip → service-area paragraph → owner paragraph → CTA.
- **About:** origin story (girlfriend's workplace had zero food options; route-vending industry has a low bar), owner-operated ("every install, every restock, every service call — me"), firefighter/paramedic work ethic, Accountability/Reliability/Simplicity cards, "no investors, no hype" section, CTA with direct phone/email.
- **Contact:** H1 "Book a Free 15-Minute Site Evaluation", 3-step what-happens-next, native form (Section 2), direct contact, gated Property Partner Packet download (small form → post-submit redirect to hidden noindexed /packet-download page holding the PDF).
- **FAQ:** CSS-only `<details>` accordions, grouped: Basics / Money & Commitment / Space & Installation / Products & Pricing / Service & Maintenance / Technology & Security / Exclusivity & Paperwork / Trust & the Company. Include exact-match question headers: "Are micro-markets better than vending machines?", "How much space does a micro-market need?", "Who stocks and maintains a micro-market?". Answers from Section 6 facts only. FAQPage schema must mirror on-page wording exactly.
- **Service Areas:** genuinely distinct sections (not city-swaps): Aurora (home base, IL's 2nd-largest city, industrial corridors + multifamily), Naperville (I-88 corporate corridor — link to the Naperville page), Tri-Cities St. Charles/Geneva/Batavia (riverfront downtowns, mid-size offices), Kendall-area growth towns (Oswego, Yorkville, Montgomery, Plano, North Aurora, Sugar Grove), Elgin (industrial/healthcare), then DuPage (Wheaton, Glen Ellyn, Downers Grove, Lisle, Warrenville) and Will/I-55 logistics corridor (Bolingbrook, Romeoville, Plainfield, Joliet). Include: "we evaluate every site for fit before committing."
- **Industries:** per vertical, problem → why GrabNGo here, with the real product mixes: gyms = protein/water/sports drinks/bars; offices & medical = coffee drinks, snacks, healthier meals; apartments = wider drinks, candy, chips, late-night; industrial = sports/energy drinks, filling food, 2nd/3rd-shift access; schools = staff lounges/supervised commons, cashless, better-for-you options.
- **How It Works:** Tap/Grab/Close experience (receipt by text seconds later; put-back never charged; phone number once), the machine (GEN4; 79"H×30"W×38"D, ~340 lbs, 120V; fridge 35°F/freezer −20°F/pantry 66°F mix-and-match; free wood enclosures/wraps), monitoring (real-time inventory, demand-based restock 1–2×/wk after month one, per-location sales data), security (integrated door lock, sealed payment terminal, own multi-carrier cellular — never touches building network, no cash inside), certifications (NSF/ANSI 7, NAMA listed, ETL Intertek verified, US/Canada safety listed), install timeline (2–8 weeks; before-delivery / install day with owner on-site / first month 2–3 visits weekly).
- **Naperville landing page:** Naperville-specific (amenity competition on the I-88 corridor, hotels, medical, apartments/fitness), "based one town over in Aurora — service in minutes," mini stats, fit criteria, CTA. Not a copy of any other page.
- **Article 1** (write in full, ~1,300 words): "Micro-Markets vs. Vending Machines: What Chicago-Area Property Managers Need to Know in 2026." Honest — includes where vending still wins (very low traffic, outdoor/unsupervised, cash-dependent). Outbound links to NAMA (namanow.org), Automatic Merchandiser (vendingmarketwatch.com), Cantaloupe (cantaloupe.com) described generally — NO invented statistics. Two+ internal links, closing CTA. **Blog pipeline briefs (5):** space requirements; 2nd/3rd-shift food access for warehouses; apartment amenities that cost nothing; what happens when a micro-market underperforms; replacing a broken vending machine. Cadence: one every 2–3 weeks.

## 6. Facts (the ONLY claims allowed)

Stats: 99.9% transaction payout · 99.9% uptime · 99.5% product recognition · 24/7/365 support · $0 to property · 2–8 week install · major repairs within 72 hrs once parts in hand · restock 1–2×/wk after month one (2–3×/wk during month one). Machine: Micromart GEN4; 79"×30"×37.75", 340 lbs; full setup ≈90"×38"; standard 120V outlet; own multi-carrier cellular SIM (Verizon/T-Mobile/AT&T), optional Wi-Fi with cellular failover; fridge 35°F, pantry 66°F, freezer −20°F; NSF/ANSI 7, NAMA listed, ETL Intertek verified, QPS/TÜV SÜD safety listed US/Canada; free wood enclosures/custom wraps. Terms: free to property; 3-year agreement; exit after year 1 with 90 days' notice, no fee; removal fee only for early exit in year 1; no revenue share standard (negotiable to 5%); exclusivity with grandfather clause for pre-existing vendors; ordinary theft/shrinkage absorbed by GrabNGo; fully insured (COI, additional insured available); food handler certified + county health permit; W-9 available. Fit: ~500+ people passing daily, visible spot, secure monitored area, clear delivery path (30" unit), ADA/egress respected. Payments: tap card/phone, cashless only, receipt by text, put-backs never charged. Micromart photography requires the caption: "Image courtesy of Micromart Inc. © 2026 Micromart Inc. Micromart™ and Micromart Smart Store™ are trademarks of Micromart Inc."

## 7. Before you deliver

Validate programmatically and state that you did: every title <60 chars; every meta 150–160; exactly one `<h1>` per page file; all JSON-LD parses as valid JSON; FAQ schema questions match page wording; every page has ≥2 internal links; balanced HTML tags. Then deliver everything in one pass with a numbered paste order in README.md. Do not build: quizzes, calculators, embedded scheduling, testimonials (flag as Phase 2 in the README and stop there).
