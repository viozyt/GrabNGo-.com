# Page: Home

| Field | Value |
|---|---|
| **URL slug** | `/` (Squarespace: this is the homepage — no slug change) |
| **Title tag** | `Vending Machine Company \| Aurora IL \| GrabNGo` — *paste into Page Settings → SEO → SEO Title* |
| **Meta description** | `GrabNGo installs free, cashless micro-markets — the modern vending machine upgrade — for Aurora and Chicago suburb properties. Fully managed, $0 cost to you.` — *paste into Page Settings → SEO → SEO Description* |
| **H1** | `Free Smart Vending & Micro-Markets for Aurora and the Chicago Suburbs` (rendered inside the hero Code Block below — do NOT add a second H1 anywhere on this page) |
| **Internal links on this page** | /how-it-works, /industries, /service-areas, /about, /faq, /contact |

**Note on the brand rule:** the title tag and H1 deliberately use "vending" to capture search volume. Everything below the hero repositions to "micro-market amenity." Keep it that way.

---

## Section 1 — Hero (KEEP your existing hero design)

**Build note:** the hero stays exactly as it is — background video/photo, "Convenient. Cashless. Always Stocked." headline, orange button. Only two changes:

1. Replace the small chip ("MODERN MICRO-MARKET SOLUTIONS") with the Code Block in `code/blocks/kicker-h1.html` — it looks identical to the current chip but is the page's keyword-bearing H1.
2. Make sure the big "Convenient. Cashless. Always Stocked." headline is set to **Heading 2** (not Heading 1) in its text block, so the page has exactly one H1.

The hero sub-paragraph and button can stay as-is, or use the sharper version: *"GrabNGo installs, stocks, and services a premium self-checkout market inside your building. It costs your property nothing — no lease, no fees, no staff time. We handle everything."*

**Hero image:** the strongest photo you have of a stocked Smart Store in a real setting.
- **Alt text:** `GrabNGo smart micro-market cooler stocked with drinks and snacks in an apartment lobby near Aurora IL`
- **Caption (required if it's Micromart photography):** `Image courtesy of Micromart Inc. © 2026 Micromart Inc. Micromart™ and Micromart Smart Store™ are trademarks of Micromart Inc.`

---

## Section 2 — The problem (native Text Block)

**H2:** `Your people leave the building every day to buy things you could offer on-site`

Every lunch run, gas-station stop, and midnight DoorDash order is the same story: your building didn't have what someone needed, so they went somewhere that did. A micro-market fixes that. It's a small, modern convenience store inside your property — drinks, snacks, protein, energy, and fresh grab-and-go items, available 24/7, without anyone on your staff lifting a finger.

We're not a vending company. GrabNGo is a fully managed micro-market amenity: we own the equipment, stock it, clean it, repair it, insure it, and handle every customer issue. [Here's exactly how it works.](/how-it-works)

---

## Section 3 — Stats band

**Build note:** replace the template stat blocks with the **Code Block** in `code/blocks/stats.html` (self-contained, matches your current style — orange numbers, Montserrat).

---

## Section 4 — What we provide (native Text Block)

**H2:** `Everything handled. Nothing on your plate.`

Your property does not own, stock, service, repair, or manage anything. GrabNGo covers:

- Machine delivery and installation
- Product stocking and selection, tailored to your building
- Remote inventory monitoring — we know what's low before your people do
- Restocking and service visits, including cleaning every time
- All maintenance and repairs, at our expense
- Insurance, refunds, and every customer support issue

Your people get 24/7 access. Your property gets a better amenity. Your team gets zero added workload.

---

## Section 5 — How it works (native Text Block or 3-column layout)

**H2:** `Tap. Grab. Gone.`

1. **Tap a card or phone.** The door unlocks. No app required, no account setup — first-time users enter a phone number once for text receipts.
2. **Grab what you want.** No buttons, no coils, no scanning. Put something back before the door closes? You're never charged for it.
3. **Close the door.** That's the entire transaction. The receipt lands by text within seconds.

If someone's used a self-checkout line, they already know how this works — just faster. [See the technology behind it →](/how-it-works)

---

## Section 6 — Who we serve (native Text Block or column layout)

**H2:** `Built around your building, not a generic lineup`

A GrabNGo market in a gym looks nothing like one in a leasing office — because it shouldn't.

- **Apartments & hotels** — late-night snacks, a wide drink selection, an amenity residents actually use
- **Offices & medical buildings** — coffee drinks, healthier options, food service without hiring anyone
- **Gyms & fitness** — protein, hydration, and the pre-workout someone forgot at home
- **Warehouses & industrial** — energy drinks and filling food for second and third shifts, when everything nearby is closed
- **Schools & colleges** — cashless, monitored, and stocked for staff lounges and student commons

[See what we stock for each property type →](/industries)

---

## Section 7 — Traditional vending vs. GrabNGo

**Build note:** delete the checkmark/✕ comparison table. Drop in the **Code Block** in `code/blocks/compare.html` (self-contained, styled to your current look).

Follow with one native text line: *The difference isn't just the machine. It's the service behind it.*

**Other ready-made blocks for this page** (all in `code/blocks/`, all self-contained):
- Section 4 (what we provide) → `checklist.html`
- Section 5 (how it works) → `steps.html`
- Section 6 (who we serve) → `industries-cards.html`
- Section 8 (technology) → add `certs.html` under the text
- Section 11 (final CTA) → `cta.html`

---

## Section 8 — Technology & trust (native Text Block)

**H2:** `Commercial-grade equipment, independently certified`

Every unit is NSF/ANSI 7 certified, NAMA listed, and ETL Intertek verified — the same standards as commercial food equipment. It runs on its own cellular connection and never touches your building's network. There's no cash inside to steal, the lock is integrated into the door frame, and the payment terminal is sealed in. GrabNGo carries full insurance on the machines and inventory at no cost to you.

Questions about theft, contracts, or what happens if something breaks? [The FAQ answers them straight.](/faq)

**Image:** close-up of the payment terminal / door lock.
- **Alt text:** `Sealed cashless payment terminal on a GrabNGo micro-market smart cooler`

---

## Section 9 — Service area (native Text Block)

**H2:** `Serving the Fox Valley and the greater Chicago suburbs`

GrabNGo is based in Aurora and installs micro-markets across the Fox Valley corridor — Aurora, Naperville, St. Charles, Geneva, Batavia, Oswego, Yorkville, Elgin — and the broader Kane, DuPage, Kendall, and Will County suburbs. We evaluate every site for fit before committing, so your market is set up to succeed from day one. [See our full service area →](/service-areas)

---

## Section 10 — Owner-operated (native Text Block)

**H2:** `When you call, you reach the owner`

No call center. No regional manager who's never seen your building. Joshua Haynes runs every install, restock, and service call personally — and answers his own phone. [Meet the owner →](/about)

---

## Section 11 — Final CTA (native section with button)

**H2:** `The hardest part is a 15-minute walkthrough`

We visit your property, look at the space, and confirm it's a fit. No pressure, no obligation, and nothing for your team to manage afterward.

**Button:** `Book a Free Site Evaluation` → `/contact`
