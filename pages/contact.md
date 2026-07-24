# Page: Contact

| Field | Value |
|---|---|
| **URL slug** | `/contact` — *change in Page Settings → General → URL Slug (currently `/contact-1`); the 301 redirect is in `code/url-mappings.txt`* |
| **Title tag** | `Book a Free Site Evaluation \| GrabNGo \| Aurora IL` — *Page Settings → SEO → SEO Title* |
| **Meta description** | `Book a free 15-minute site evaluation for your Aurora or Chicago-suburb property. You'll talk directly to the owner: (630) 864-5679 or josh@getgrabngo.com.` — *Page Settings → SEO → SEO Description* |
| **H1** | `Book a Free 15-Minute Site Evaluation` |
| **Internal links on this page** | /service-areas, /faq |

---

## H1: Book a Free 15-Minute Site Evaluation

## Section 1 — Intro (native Text Block)

Tell us about your property and we'll set up a short walkthrough. We look at the space, the foot traffic, and the best spot for a market — then tell you honestly whether it's a fit. No pressure, no obligation, and you'll be talking to the owner, not a sales rep.

**What happens after you reach out:**

1. **We talk.** A quick call to confirm the basics about your building.
2. **We walk through.** 15 minutes on-site — you show us 2–3 possible spots, we handle the measuring and planning.
3. **You're live in 2–8 weeks.** Sign off and we handle everything else: ordering, delivery, install, stocking, and service.

We serve Aurora, Naperville, St. Charles, Geneva, Batavia, and the greater Chicago suburbs — [full service area here](/service-areas). Questions first? [The FAQ answers the common ones straight.](/faq)

## Section 2 — The form (native Squarespace Form Block)

**Build note:** keep the native Form Block. Configure these fields (Squarespace form editor):

| Field | Type | Required |
|---|---|---|
| Name | Name | Yes |
| Property name | Text | Yes |
| Property type | Dropdown: Apartment / Condo · Office / Medical · Gym / Fitness · Warehouse / Industrial · School / College · Hotel · Other | Yes |
| Email | Email | Yes |
| Phone | Phone | Yes |
| Best time to contact | Dropdown: Morning · Afternoon · Evening | No |
| Anything we should know? | Text Area | No |

- **Submit button text:** `Request My Walkthrough`
- **Post-submit message:** `Got it. You'll hear directly from Joshua within one business day.`
- **Storage:** connect the form to josh@getgrabngo.com (Form Block → Storage → Email).

## Section 3 — Direct contact (native Text Block)

**H2:** `Prefer to skip the form?`

- **Call or text:** (630) 864-5679
- **Email:** josh@getgrabngo.com

Either way, you reach Joshua Haynes — the owner — not a queue.

## Section 4 — Gated packet download (native Form Block + hidden page)

**H2:** `Want the full details first? Get the Property Partner Packet`

Everything in writing: how the market works, what it costs (nothing), the machine specs, the service commitments, and a plain-English guide to the agreement.

**Build note (two steps):**
1. Create a **hidden page** at `/packet-download` (Not Linked section). On it: a short thank-you line and a button linking to the packet PDF (upload the PDF via the button's link editor → Files). In that page's **Page Settings → Advanced → Page Header Code Injection**, paste: `<meta name="robots" content="noindex, nofollow">`
2. Add a second small **Form Block** here with fields: Name (required), Email (required), Property name (required). Set the form's **post-submit redirect** to `/packet-download`. Submit button text: `Send Me the Packet`.

## Section 5 — NAP footer note

The site footer (see `README.md`, footer setup) must show, exactly matching the Google Business Profile:

```
GrabNGo
Aurora, IL
(630) 864-5679
josh@getgrabngo.com
```
