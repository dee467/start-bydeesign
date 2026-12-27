# ByDeesign start site (start.bydeesign.com)

A small connected static site for ByDeesign's offers. Home page (`index.html`) already exists and is the design reference. Every other page must look and behave like it.

## Hosting
- Plain static HTML and CSS. No frameworks, no build step, no JavaScript unless a page genuinely needs it.
- Published with GitHub Pages at `start.bydeesign.com`. Keep a `CNAME` file in the repo root containing exactly `start.bydeesign.com`.
- Pages live in folders so URLs are clean: `/` (home), `/decode/`, `/debrand/`. Each folder holds an `index.html`.
- Use root-relative links (`/decode/`, `/style.css`, `/images/dee.webp`).

## File structure
```
index.html
decode/index.html
debrand/index.html
style.css          (one shared stylesheet, extracted from index.html)
images/            (dee.webp, any logos)
CNAME
CLAUDE.md
```
First job: extract the CSS from `index.html` into `style.css`, move the embedded photo into `images/dee.webp`, and link both. The page must look identical afterwards.

## Design system (do not change without being asked)
Dark, bold, edgy. Updated December 2026 by Dee's instruction: the whole site moved from the earlier cream/serif look to this system. The Decode page (`decode/`) uses this system with extras scoped to `body.dc` in `style.css` (serif italic accents, paper grain, torn edges, hand-drawn marks, scroll interactions), approved by Dee on 27 December 2026. `decode/mira/` (the always-open page for Mira users) uses the same design and copy; it has no waitlist script, keeps `noindex`, and its buttons go to `https://deia.bydeesign.com/buy/decode-mira`.

Colours: ink `#0C0C0C` (page background), ink-2 `#131313` and card `#171717` (alternate bands and panels), rule `#2C2C2C`, cream `#F8F3EF` (headlines, and the full-bleed light block), muted `#B9B2A7`, body text `#D8D3CB`, lime `#E3E8A9`, periwinkle `#B5C5EE`, orange `#D95E28`. Colour comes in as highlight words, hard-edged panels and full-bleed blocks (orange, cream, lime, periwinkle). Dark text on those blocks.

Fonts (Google Fonts): League Spartan 700/800, uppercase, for every headline, card title, FAQ question, button and the wordmark. Montserrat for body text and italic quotes. No serif. (Lovelo and Times New Roman MT Condensed from the Brand Quick Guide are not web fonts, so League Spartan stands in.)

Type scale:
- DeBrand hero h1: `clamp(32px, 4.8vw, 68px)`, line-height .96, full width above a two-column row. Header plus hero must fit above the fold at 1280x720 and 1440x900. Do not enlarge it.
- Section h2 (`.d`, `.dx-h`): League Spartan 800 uppercase, line-height .95, about `clamp(34px, 5.4vw, 80px)`
- Body paragraphs: Montserrat, about 15 to 17px, line-height 1.7 to 1.75. Keep body text small.
- Never lowercase the word "I" or a proper name. Headlines are uppercase through CSS, so write them in normal sentence case in the HTML.

Header: wordmark left, a few nav links, ghost rectangular button right, thin rule underneath. Footer: strip with wordmark left and "© 2026 ByDeesign" right. Both are identical on every page.

Layout: everything must work at 400px wide with no horizontal scroll. Buttons are rectangular, 2px border, hard offset shadow (orange, or lime on orange blocks). Quotes sit in boxed panels. No rounded corners. Keep visible focus states and respect `prefers-reduced-motion`. Preview checks: 1440px, 1280x720 for the fold, 400px.

## Copy rules
- Use only copy Dee supplies. Do not invent copy, prices, guarantees, testimonials or names.
- Apply copy exactly as given, with no added embellishments or extra labels.
- Where copy is missing, leave a clearly marked `TODO` comment and a visible placeholder, and list it in your summary.
- British English.
- Testimonials currently show "Name, with permission". Leave as is until Dee gives real names.

## Links
- Free workbook buttons: `https://letters.bydeesign.com/`
- "See what's inside": `/decode/`.
- "Ready now? DeBrand yourself today" on the home page: `https://start.bydeesign.com/debrand/`.
- "See Decode Your Brand" button in the Decode card on the DeBrand page: `https://start.bydeesign.com/decode/`.
- Every "Join DeBrand" button (and only those): `https://start.bydeesign.com/debrand/early-access/` (from 11 Dec 2026, after the founding round closed; the Stripe payment link was `https://buy.stripe.com/14A14g7nReaHbdbdjLfIs00`).
- Exception, `/debrand/join/` (added 17 Dec 2026): a hidden, always-open page for Decode members. It is not linked from any page, has `noindex`, and its buttons go to the Stripe payment link above, not the early-access page. Do not link it from public pages or add it to a sitemap.
- "Sign in" links: `https://deia.bydeesign.com`.
- "See how DeBrand works": `/debrand/`
- Deia and Mira links: `https://deia.bydeesign.com` and `https://mira.bydeesign.com`
- External links open normally. Do not add tracking scripts.

## Working rules
- One page per session. Finish it, show a preview, then stop.
- After each page, check it at 1440px and 400px wide and fix overflow, clipped text and contrast.
- Add alt text to every image and set `<title>` and meta description on every page.
- Keep the home page navigation and the new pages' navigation in sync.
