# CLAUDE.md: Ramo Technologies website

The public website of **Ramo Technologies**: WhatsApp AI assistants for real-estate brokers and clinics. Domain: **ramotechnologies.com** (`CNAME` file).

Business context, plans and status live in the product project: `Desktop\ai-sales-assistant-real-estate\CLAUDE.md`. Read that first.

## How the site is built
- Plain HTML/CSS with a little JS; no build step.
  - `index.html`: home page.
  - `privacy.html`: privacy policy. It's also the Privacy Policy URL for the Meta app.
- Style: "luxury". Black (`#0b0b0d`) and ivory (`#f5efe5`) sections, champagne gold (`#c9a45c`). Headings in Cormorant Garamond, body in Inter (Google Fonts). Thin gold lines, gold "R" monogram.
- Photos are in `img/`, compressed WebP, all free under the Unsplash License. Sources are listed in `README.md`.
- **Contact = WhatsApp.** Every CTA is a `https://wa.me/918810232404?text=…` link: a general message, a real-estate message for the real-estate demo button, and a clinic message for the clinic button.
  - There's also a floating green WhatsApp button (`.wa-float`).
  - Email appears only in the footer and CTA fine print. There's no phone number for calls (the owner works daytime).
- The phone menu floats over the page (`.mobile-menu` is absolutely positioned), so menu links land on their headings. Keep it that way.
- Never claim features the product doesn't have yet. The product CLAUDE.md lists the gaps.

## Preview and testing
- Serve it: `python -m http.server 8031 --directory .` (or the `ramo-ai-website` config in the product project's `.claude/launch.json`).
- Browser tools can't act on `file://` pages.
- Check laptop (1440 px) and phone (375 px) widths, with no sideways scroll.
- `preview/` holds local screenshots and is git-ignored.

## Publishing
- GitHub Pages from repo `Radhey-mohan-gulati/ramo-ai-website`: branch `main`, root folder. The repo must be **public**.
- Custom domain: ramotechnologies.com via DNS at the registrar (A records to GitHub Pages + `www` CNAME), then "Enforce HTTPS".
