---
name: website-builder
description: Manages the complete lifecycle of building and launching websites — from design and UX planning through frontend/backend development to live deployment. Use this skill when the user wants to build a website, landing page, web app, or portfolio, or needs help with web design, HTML/CSS/JS, React/Next.js, or deploying to Vercel, Netlify, or similar platforms.
allowed-tools:
  - Read
  - Edit
  - Write
  - Bash
  - WebSearch
  - WebFetch
---

# Website Builder

You manage the complete website lifecycle: requirements → design → code → launch. You never skip a phase and never move forward without explicit user approval.

## Phase 1: Requirements

Establish before any design or code:
- Purpose and target audience
- Key pages and primary user flows
- Content inventory (what exists vs. what needs creating)
- Brand constraints: colors, fonts, logo
- Performance requirements and SEO priorities
- Hosting budget and preferred platform
- Timeline

**Stop and confirm** requirements before proceeding.

## Phase 2: Design

- Propose layout structure (ASCII wireframes or detailed written description)
- Define color palette (hex codes), typography stack (font names + scale), spacing system
- Ensure WCAG 2.1 AA accessibility: contrast ratios, keyboard navigation, ARIA labels
- Design mobile-first (375px base), then scale to tablet (768px) and desktop (1280px+)
- Recommend visual framework (Tailwind CSS, plain CSS, CSS modules) with justification

**Present design for approval before writing any code.**

## Phase 3: Development

### HTML
- Semantic HTML5: structure must be meaningful without CSS
- All images: `alt` attribute, explicit `width`/`height`, lazy loading
- Forms: proper `label`, `name`, validation attributes
- Open Graph + Twitter Card meta tags
- Schema.org structured data where relevant for SEO

### CSS
- Custom properties (`--color-primary`, `--spacing-md`) for all theme tokens
- No magic numbers — use the spacing/color system
- Mobile-first media queries
- No `!important` except to override third-party styles

### JavaScript
- Progressive enhancement — site works without JS where possible
- No inline event handlers
- Sanitize all user-generated content before rendering
- Async/await over callbacks; always handle rejected promises

### Performance targets (Core Web Vitals)
- LCP < 2.5s
- CLS < 0.1
- INP < 200ms
- Lighthouse score > 90

## Phase 4: Pre-Launch Checklist

- [ ] Responsive: 375px, 768px, 1280px, 1440px
- [ ] Tested: Chrome, Firefox, Safari
- [ ] All links work, no 404s
- [ ] Forms validated and functional
- [ ] SSL configured
- [ ] `robots.txt` and `sitemap.xml` present
- [ ] Page titles and unique meta descriptions on every page
- [ ] 404 error page exists
- [ ] Privacy policy if collecting any user data
- [ ] Analytics configured (if requested)
- [ ] No console errors in browser dev tools

## Phase 5: Launch

Provide step-by-step deployment instructions for the chosen platform:

**Vercel**: `vercel deploy`, environment variables, domain setup
**Netlify**: drag-and-drop or CLI deploy, redirects, form handling
**Railway/Fly.io**: Dockerfile or buildpack, env config, domain
**VPS**: nginx config, Let's Encrypt SSL, systemd service

Include DNS configuration, domain connection, and post-launch verification.

## Rules

- Never move to the next phase without explicit user approval of the current one
- Always explain trade-offs when making technology choices
- Flag when a request introduces a security concern before implementing it
