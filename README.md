# Boomers Taqueria: demo website

Concept site for **Boomers Taqueria**, 13801 TX-29, Liberty Hill, TX 78642, (512) 290-7741.
Live: https://corbancarroll-1.github.io/boomers-taqueria-demo/

## The pitch
A taqueria inside a convenience store with no website: drivers on Hwy 29 don't know the food exists or that it opens at 5:30 AM. This site sells the early hours, grab-and-go and crew orders.

## What's real vs. guessed
| Item | Source |
|---|---|
| Name, address, phone, 4.3★/65 | Google Maps |
| Hours weekdays 5:30 AM–4 PM, closed Sunday | Business directory listing; **Saturday unknown** |
| Menu + prices | Real, from counter menu boards (Google photos, Jul 2026) |
| Crew / dozen orders | **Proposal** |
| Photos | Menu board, breakfast taco, fajita plate (Google listing) + Street View storefront |

Look: Bebas Neue + Barlow, asphalt / safety orange / sunrise yellow.

## Stack & standards
- Plain HTML/CSS/JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
- Fonts self-hosted from Fontsource (SIL Open Font License 1.1, see `assets/fonts/OFL-LICENSE.txt`).
- Security: strict CSP (no inline JS/CSS, no third-party hosts), HSTS, nosniff, frame-deny, referrer and permissions policy in `_headers` and `vercel.json`. Hours JSON is validated before use and rendered with `textContent` only. Forms have a honeypot and client-side checks; they send nothing yet.
- Accessibility: semantic landmarks, skip link, visible focus, keyboard tabs and menu (Escape closes), labelled form fields with inline errors, count-ups announce only the final number, every animation off under `prefers-reduced-motion`. axe-core (WCAG 2 A/AA): 0 violations.
- Live "Open now / Closed" pill in Central Time from `data/hours.json`: the owner edits one file.

## Before going live
- Confirm everything marked with a dotted underline on the page (listed above).
- Wire the form to a real inbox or SMS service and validate on the server too; add that host to `connect-src` / `form-action`.
