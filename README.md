# Nipuna Sachintha Portfolio

Personal portfolio website built with Astro, TypeScript, and plain CSS.

## Live Website

<https://www.sachinthax.live/>

## Tech Stack

- **Framework:** Astro (`7.5.3`, static output)
- **Language:** TypeScript (`5.9.3`)
- **Styling:** Plain CSS with light-first and dark design tokens (`tokens.css`, `global.css`)
- **Fonts:** Self-hosted variable `Bricolage Grotesque`, `Source Sans 3`, and `Geist Mono` via Fontsource
- **Assets:** Astro `astro:assets` (`sharp` for responsive AVIF/WebP image optimization)

## Requirements

- **Node.js:** `22.23.4` or higher (see `.nvmrc` and `package.json` `engines`)
- **npm:** `9.6.5` or higher

## Commands

```bash
git clone https://github.com/SachinthaX/sachinthax-portfolio.git
cd sachinthax-portfolio
npm install
npm run dev          # Start local dev server
npm run check        # Run Astro & TypeScript diagnostics
npm run lint         # Run ESLint
npm run format:check # Check Prettier formatting
npm run format       # Format codebase with Prettier
npm run build        # Build static site to dist/
npm run preview      # Preview dist/ locally
```

## Project Structure

```text
public/
  .well-known/
    security.txt              # RFC 9116 security contact metadata
  apple-touch-icon.png        # 180x180 iOS touch icon
  favicon.svg                 # Custom "NS" monogram favicon
  og-image.png                # 1200x630 Open Graph / Twitter share card
  robots.txt                  # Crawler directives and sitemap location
  site.webmanifest            # Web app manifest metadata
  sitemap.xml                 # Static XML sitemap
src/
  assets/
    profile-photo.jpeg        # Source portrait optimized at build time
  components/
    About.astro               # Bio and languages specification
    Contact.astro             # Contact links, copy-email action, and location
    Credentials.astro         # Certifications and education register
    Experience.astro          # Split-column engineering experience ledger
    Footer.astro              # Site footer with back-to-top anchor
    Hero.astro                # Asymmetric hero intro, portrait plate, and spec strip
    Icon.astro                # Inline SVG icons
    Navbar.astro              # Sticky header, active section indicator, theme toggle, mobile menu
    Projects.astro            # Structured engineering project dossiers
    Skills.astro              # Four-group technical stack matrix
  data/
    content.ts                # Single source of truth for all site copy
  layouts/
    BaseLayout.astro          # Head SEO/meta, JSON-LD graph, font preloads, theme script, landmarks
  pages/
    index.astro               # Main portfolio page
    404.astro                 # Not-found page
  styles/
    fonts.css                 # Latin-only self-hosted variable font declarations
    tokens.css                # Design tokens (light-first and dark themes)
    global.css                # Base styles, utilities, reduced-motion, and print rules
vercel.json                   # Production HTTP security headers, asset caching, preview noindex
```

## Editing Content

All copy, links, experience entries, projects, skills, certifications,
education, and SEO metadata live in `src/data/content.ts`.

## Contact

- Email: <nipunasachintha77@gmail.com>
- GitHub: <https://github.com/SachinthaX>
- LinkedIn: <https://www.linkedin.com/in/h-n-sachintha/>
