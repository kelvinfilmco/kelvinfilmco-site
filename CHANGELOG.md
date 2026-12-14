# Changelog

## 2026-11-17
- sitemap.xml: `https://kelvinfilmco.com/weddings.html` → `https://kelvinfilmco.com/weddings`, `/business.html` → `/business`, `/contact.html` → `/contact`. Why: the site now uses short addresses; requested by Kelvin.
- weddings.html: canonical `https://kelvinfilmco.com/weddings.html` → `https://kelvinfilmco.com/weddings`; og:url same change. Why: match the sitemap and short addresses; requested by Kelvin.
- business.html: canonical `https://kelvinfilmco.com/business.html` → `https://kelvinfilmco.com/business`; og:url same change. Why: same.
- contact.html: canonical `https://kelvinfilmco.com/contact.html` → `https://kelvinfilmco.com/contact` (no og:url tag on this page). Why: same.

## 2026-11-20
- contact.html: inquiry form field `heard` — label "How did you find me?" → "How did you hear about us?"; options "Google, Instagram or TikTok, The Knot or WeddingWire, Venue or vendor referral, Friend or family, Other" → "Google, Instagram, Facebook, The Knot, WeddingWire, A friend or couple, A vendor (photographer, venue, planner), Bridal show, Other"; now required, with an empty "Choose one" placeholder so visitors must pick. Why: requested by Kelvin.

## 2026-12-02
- weddings.html (wedding collections): removed the "2700K" label above Highlight and the "4000K" label above Cinematic; Feature label "3200K · MOST POPULAR" → "MOST POPULAR". Why: next to prices, couples could misread them as "$2.7K"; requested by Kelvin.
- weddings.html: hero eyebrow "3200K · Wedding films" → "Wedding films". Why: Kelvin asked to remove all K values site-wide; they distract clients.
- business.html: hero eyebrow "6500K · Business video" → "Business video". Why: same.
- index.html: light-scale labels "2700K candlelight / 3200K golden hour / 4800K celebration / 5600K daylight / 6500K overcast" → "candlelight / golden hour / celebration / daylight / overcast"; service taglines "3200K · WEDDINGS / 4800K · EVENTS / 6500K · BUSINESS" → "WEDDINGS / EVENTS / BUSINESS". Why: same.
- weddings.html: Feature card label `<span class="tagline k-warm">MOST POPULAR</span>` → `<span class="badge">Most popular</span>`. styles.css: added `.price-card{position:relative}` and a `.price-card .badge` style (amber pill centered on the card's top border). Why: all three package names and prices now line up; requested by Kelvin.

## 2026-12-03
- index.html: added The Knot "As Seen on The Knot" badge (190px, links to Kelvin's Knot storefront) below the Kind words box. Why: requested by Kelvin.
- index.html, weddings.html, business.html, contact.html, thanks.html, 404.html: added The Knot square icon (75×75, same storefront link) in the footer, right after the @kelvinfilmco Instagram link. Why: requested by Kelvin.
- styles.css: added .footer .knot-icon and .knot-badge styles (alignment and spacing only).
- Both links use Kelvin's Knot snippet unchanged, plus rel="noopener" (standard safety for links that open a new tab).
- All 6 pages (footer): The Knot icon `height="75" width="75"` → `height="24" width="24"`. Why: matches the footer text height; requested by Kelvin.
- All 6 pages (footer): added a 24px Instagram icon (inline SVG, footer text color) linking to https://instagram.com/kelvinfilmco, between @kelvinfilmco and The Knot icon. styles.css: .footer .social-icon alignment. Why: requested by Kelvin.
- All 6 pages (footer): Instagram icon changed from a gray outline to Instagram's brand colors (gradient square with white camera glyph, inline SVG, still 24px). Why: match The Knot icon's brand-color style; requested by Kelvin.

## 2026-12-09 (requested by Kelvin)
- business.html: Half-day "From $950", Full-day "From $1,900", Monthly "From $1,200/mo" → "Custom quote" (hours and deliverables unchanged). Intro "Custom quotes are available for larger productions." → "every quote is built around your project." Why: playbook has no business starting prices.
- business.html: hero placeholder reel → Vimeo "3Bs Cafe Ad" (1253950302).
- business.html: "I'm based in Grand Rapids" → "I'm based in Grandville, just outside Grand Rapids". Why: match About and outreach.
- index.html: "Brand story / Coming soon" card → Vimeo "3Bs Cafe — Ad / Business film".
- index.html: Kind words "Reviews … coming soon" → excerpt of Val's 5-star review (The Knot, 12/3/2026), first name only.
- weddings.html: "Sneak peek within 7 days" moved from the Feature card into "Every collection includes …". Why: Kelvin confirmed all collections get it.
- contact.html: "We hop on a quick call or meet for coffee." → "We set up a call by phone or Zoom, whichever you prefer."; "A signed contract and retainer" → "A signed contract and a 30% non-refundable retainer"; added og:title, og:description, og:url.

## 2026-12-14
- _redirects (new): /film → https://vimeo.com/1244366195 (Val & Shaun Reveal), /call and /mv → https://calendar.app.google/e3T3dPVVXAW2qEud7 (booking page). All 302. Why: short links requested by Kelvin.
