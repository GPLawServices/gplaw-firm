# GPlaw Firm — Project Handoff

## Project path
`/home/user/workspace/gplaw-firm`

## Key files
- `index.html` — single-page site, semantic sections (`<header>`, `<main>`, sectioned content, `<footer>`), SEO title + meta + Open Graph + Twitter tags, JSON-LD `LegalService` schema.
- `style.css` — design tokens, fluid type scale, light + dark themes, base reset, full component styles. Mobile-first responsive at 880px / 760px / 560px / 480px.
- `script.js` — theme toggle (system-preference seeded), sticky-header shadow, mobile menu, client-side contact-form validation (no backend), footer year stamp. No `localStorage` (sandbox-safe).
- `favicon.svg` — monogram favicon (navy + brass).
- `og-image.svg` — 1200×630 social card.
- `HANDOFF.md` — this file.

## Deploy
`deploy_website(project_path="/home/user/workspace/gplaw-firm", site_name="GPlaw Firm", entry_point="index.html")` — re-run after any edits; same URL is reused.

## Design decisions
- **Art direction:** conservative trust-forward legal. Warm cream `#F6F2E9` background, deep ink navy `#0F1B2D` primary, brass `#B08537` accent. In dark mode, brass becomes the primary CTA for contrast.
- **Typography:** Fraunces (serif display, variable, optical-size + soft axes used for hero "that matter most" italic) + Inter (sans body). 3–4 sizes per page. Fraunces loaded from Google Fonts with `display=swap` and full variation axes.
- **Logo:** Inline SVG "GP" monogram inside a framed rectangle with hairline top/bottom lines — geometric, columns/balance association, works at 24–200px, uses `currentColor` so it adapts to dark mode.
- **Layout:** Editorial two-column hero with floating "At a glance" card; asymmetric two-column approach (sticky left column) and firm sections; 2×2 practice-area grid with hairline dividers and numeric markers; 4-step process row with hanging step numbers; navy CTA section pairing copy + inset form.
- **Restraint:** one accent color (brass), no decorative imagery — typography and spacing do the work. Avoids the AI aesthetic.

## Content decisions
- All five practice areas mapped to user-supplied groupings:
  1. General Practice
  2. Criminal Defense & Personal Injury
  3. Business & Real Estate
  4. Family & Civil
- Audiences called out explicitly: individuals, families, small/mid-size businesses, referring counsel.
- **No fabricated facts.** No attorney names, no awards, and no fake credentials. Firm-profile bio area carries an explicit `[Placeholder]` callout. Footer contact list now includes the provided address, phone number, and email address.
- **No legal advice / no guarantees.** Copy uses language like "outcomes our clients can live with" and "the best leverage is preparation" — no outcome promises.
- **Disclaimers included verbatim and prominently:**
  - Form: "Submitting this form does **not** create an attorney-client relationship. Please do not include confidential information until an engagement is established in writing."
  - Footer: full disclaimer block — "Information on this site is for general information only and does not create an attorney-client relationship…", prior-results language, attorney-advertising notice.

## QA performed
- Built and previewed at `http://localhost:5050` via local static server.
- Captured Playwright screenshots at desktop (1440×900) and mobile (390×844) widths in both light and dark themes (saved in `/home/user/workspace/gplaw-firm-qa/`).
- Caught and fixed a dark-mode contrast bug in the CTA section where heading text rendered the same color as the new background. Resolved by pinning CTA palette to fixed navy/cream values in both themes.
- Verified responsive collapse: hero card stacks under copy under 880px; practice grid stacks under 760px; process steps go 4→2→1.
- Verified deploy via `deploy_website` returned a working preview at the published URL.

## Accessibility
- `lang="en"` on `<html>`, semantic landmarks (`<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`), one `<h1>` and proper heading hierarchy.
- Skip-to-content link.
- All interactive controls have `aria-label` / `aria-expanded` / `aria-controls` where appropriate.
- Visible focus ring (2px brass outline, 3px offset).
- `prefers-reduced-motion` honored.
- Color contrast: body text and headings on cream / ink surfaces all clear WCAG AA. Eyebrow brass `#B08537` on cream is used only for ≥14px uppercase tracked labels (large-text rule applies).
- Form fields have associated `<label>` elements.

## SEO
- Unique `<title>` under 70 chars, meta description under 160 chars.
- Open Graph + Twitter card tags with custom 1200×630 SVG.
- JSON-LD `LegalService` structured data.
- Descriptive, non-keyword-stuffed link text throughout.

## Follow-up conventions / things to swap in
- Replace `[Placeholder]` blocks in firm profile and footer with real attorney bios, jurisdictions, and contact info.
- Wire the contact form to a backend or email service (currently shows a confirmation message but does not transmit). Suggested: a serverless endpoint or third-party form processor; preserve the form-disclaimer copy.
- If adding awards/recognitions, confirm verifiability and any jurisdictional advertising-rule disclosures required.
- If adding multiple attorney pages, keep the `--text-2xl` ceiling for interior pages (current hero `--text-hero` is reserved for the home page).
- Consider adding `robots.txt` and `sitemap.xml` once a domain is chosen.
- The site is a single-page static bundle — easy to host on any static service (Netlify, Vercel, S3, Cloudflare Pages) without modification.
