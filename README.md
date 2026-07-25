# Pasadena Plumbing Inc — demo site

Single-page marketing demo for **Pasadena Plumbing Inc**, St. Petersburg, FL.

- **Live (Pages) URL:** https://wilsonramstead.github.io/pasadena-plumbing/
- **Status:** DEMO — `noindex` is active. Remove the `<meta name="robots" content="noindex">` (marked with a `DEMO:` comment) when the site goes live.

## Business facts (as built)
- **Name:** Pasadena Plumbing Inc
- **Address:** 6961 1st Ave N, St. Petersburg, FL 33710
- **Service area:** St. Petersburg, South Pasadena & Pinellas County
- **Phone:** (727) 381-7969 → `tel:+17273817969` and `sms:+17273817969`
- **Google:** 4.5 stars, 24 reviews (honest stat — *do not* claim a perfect rating; a 1-star communication review exists, so claims are kept modest)
- **Services:** plumbing repairs; water heater repair & replacement; toilet repair; same-day/urgent response; **docks & waterfront plumbing** (featured — a condo association's 20-slip dock rebuild chose them); residential & commercial
- Tech "Jeff" appears in a testimonial only (no owner/personality "shrine" section, per design rules)

## Design (unique vs all prior builds + current wave)
- **Palette:** deep Gulf teal (`#0B3B44`) + bright aqua (`#16C4B2`) on warm paper (`#F5F2EA`), ink text. Distinct from every palette in AUTOMATION.md (incl. Bob Frank petrol-teal/copper, TaylorMade ink-indigo/brass, Sewer Squad near-black/yellow, Rick & Beth stone/gas-flame-blue) and the current wave (guns-and-hoses charcoal/fire-red, trevino cobalt/spark-yellow, beglad sand/jungle/coral, stewart-gas graphite/burnt-orange).
- **Fonts:** Familjen Grotesk (headings) + Figtree (body) — a pairing not used by any other build.
- Section flow and layout intentionally differ from the four existing plumbing demos (bob-frank, sewer-squad, taylormade, rick-and-beth), which share a hero/trust/services/std/divider/quotes/area/cta-band skeleton.
- Self-contained `index.html`, inline CSS + minimal JS, works from `file://` and with JS disabled. IntersectionObserver fade-ins respect `prefers-reduced-motion`. Semantic HTML, alt text, AA contrast, focus states, lazy-loaded below-fold images, LocalBusiness (`Plumber`) JSON-LD, OG/Twitter tags with an absolute `og:image`. Sticky header call button (no fixed bottom call bar). Brand name wraps in the mobile header.

## Imagery (Unsplash — all verified HTTP 200, viewed for fit, no reuse across demos)
- Hero / og:image — plumber repairing bathroom pipework: `photo-1749532125405-70950966b0e5`
- Featured marine card — wooden dock, FL Gulf coast: `photo-1581913044889-436b29a52cf2`
- Service-area band — boats at a FL marina: `photo-1685399906145-fe59868f8080`
- Work gallery — white ceramic sink + stainless faucet: `photo-1595428774862-a79ab68dbabb`
- Work gallery — supply pipes on a wall: `photo-1578697413954-043f88933241`
- Work gallery — chrome faucet with water droplets: `photo-1623111771733-d3ab4d26ce41`

"Our work" gallery is labeled as placeholder stock — swap for real job photos after the sale.

## Domains — VERIFY BEFORE PURCHASE
- **`pasadenaplumbing.com`** and **`pasadenaplumbingfl.com`** were **RDAP-inconclusive** at build time. Re-check availability/ownership (RDAP + WHOIS + a browser hit) before buying or pitching a specific domain. If the business already owns one, pitch "point your domain at the new site."

## Deploy
```
cd websites/pasadena-plumbing
git init && git add -A && git commit -m "Pasadena Plumbing demo site"
gh repo create wilsonramstead/pasadena-plumbing --public --source . --push
gh api -X POST repos/wilsonramstead/pasadena-plumbing/pages -f "source[branch]=master" -f "source[path]=/"
```
