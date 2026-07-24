# Post-Paste Audit Checklist

Run these in a browser after everything is pasted and published. They cover the "also verify" items that require the live site.

## 1. Images — compression and dimensions

- [ ] Every hero/section image exported at **≤2500px wide** and **under ~500KB** (JPEG for photos). Squarespace serves responsive sizes, but oversized uploads still slow first paint.
- [ ] No image is a screenshot-of-a-photo or a mismatched stock shot — real machine/product photography only, with a consistent treatment.
- [ ] Every Micromart photo carries the attribution caption: *"Image courtesy of Micromart Inc. © 2026 Micromart Inc. Micromart™ and Micromart Smart Store™ are trademarks of Micromart Inc."*

## 2. Alt text — every image

- [ ] In the editor, open each image block → check alt text is filled per the page files in `/pages` (subject + location/product keyword).
- [ ] Quick live check: on each page, open DevTools console and run
  `document.querySelectorAll('img:not([alt]), img[alt=""]').length` — should be `0` (Squarespace UI chrome images excepted).

## 3. Heading hierarchy — one H1 per page

- [ ] On every page, DevTools console: `document.querySelectorAll('h1').length` → must be exactly **1**.
- [ ] Especially on Home: the hero Code Block contains the only H1. If a Squarespace section heading was also set to H1, demote it.
- [ ] No skipped levels (H2 → H4). Spot-check with: `[...document.querySelectorAll('h1,h2,h3,h4')].map(h => h.tagName)`.

## 4. Titles and meta descriptions

- [ ] View source on every page: `<title>` matches the page file, one per page, under ~60 chars.
- [ ] `<meta name="description">` present and matching (Squarespace injects it from the SEO Description field).

## 5. Redirects

- [ ] Visit `getgrabngo.com/about-2` → lands on `/about`.
- [ ] Visit `getgrabngo.com/contact-1` → lands on `/contact`.
- [ ] Check with DevTools Network tab that the response is a **301**, not 302.

## 6. Broken footer image

- [ ] Footer on every page: the empty image element is gone; the NAP text block renders (GrabNGo / Aurora, IL / (630) 864-5679 / josh@getgrabngo.com).
- [ ] NAP matches the Google Business Profile character-for-character.

## 7. Schema

- [ ] Run https://search.google.com/test/rich-results on: the homepage (LocalBusiness), `/faq` (FAQPage), `/industries`, `/how-it-works`, and `/naperville-micro-markets` (Service), and the blog post (Article).
- [ ] Confirm the `[LOGO-URL]`, `[FEATURED-IMAGE-URL]`, and `[PUBLISH-DATE]` placeholders were replaced — search the page source for `[` to catch stragglers.

## 8. Social cards

- [ ] Every page has a Social Image set (Page Settings → Social Image).
- [ ] Test a page URL in https://developers.facebook.com/tools/debug/ — large image card, correct og:description.
- [ ] Share-preview a URL in a Slack/iMessage draft as a second check.

## 9. Sitemap and canonicals

- [ ] `getgrabngo.com/sitemap.xml` loads and lists all 9 pages + the blog post (Squarespace auto-generates this; includes `/naperville-micro-markets` even though it's in Not Linked).
- [ ] Submit the sitemap in Google Search Console; also confirm GSC ownership is set up.
- [ ] View source on 2–3 pages: `<link rel="canonical">` points at the page's own clean URL (Squarespace sets this automatically; just confirm the new slugs, not `/about-2`).

## 10. Mobile

- [ ] DevTools device mode at **375px**: hero, stats grid (2-up), and comparison rows (stacked) all render without horizontal scroll.
- [ ] Buttons full-width on small screens; tap targets comfortable.
- [ ] Real-device check on one iPhone and one Android if available.

## 11. Search ownership

- [ ] Google "GrabNGo Aurora" — confirm the site, GBP, and correct NAP surface together. This is the branded-search win the whole project protects.
