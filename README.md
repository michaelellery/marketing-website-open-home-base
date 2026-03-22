# Open Home Base — Marketing Website

Public-facing marketing website for [Open Home Base](https://dev.openhomebase.com), an AI-powered home management platform.

## Live Site

- **Production URL**: https://info.dev.openhomebase.com (pending DNS configuration)
- **GitHub Pages URL**: https://michaelellery.github.io/marketing-website-open-home-base/

## Tech Stack

- **Pure HTML/CSS/JS** — no build tools, no frameworks, no server-side dependencies
- **GitHub Pages** compatible — fully static output
- **Fonts**: Cabinet Grotesk (display) + General Sans (body) from [Fontshare](https://www.fontshare.com/)
- **Icons**: Inline SVG (Lucide-style)
- **Images**: AI-generated illustrations + product screenshots

## Project Structure

```
├── index.html          # Single-page marketing site
├── base.css            # Design tokens, type scale, spacing, colors
├── style.css           # Component styles, responsive breakpoints
├── app.js              # Dark mode, mobile menu, scroll animations
├── sitemap.xml         # XML sitemap for SEO
├── robots.txt          # Robots directives
├── README.md           # This file
└── assets/
    └── images/
        ├── hero-image.png           # Hero section — kitchen with tablet dashboard
        ├── feature-maintenance.png  # AI maintenance scheduling illustration
        ├── feature-photo-scan.png   # Add System from Photo illustration
        ├── feature-manual-finder.png # Smart Manual Finder illustration
        └── feature-multi-property.png # Multi-property dashboard illustration
```

## Running Locally

Any static file server works:

```bash
# Using npx serve (recommended)
npx serve . -l 3000

# Using Python
python3 -m http.server 3000

# Using PHP
php -S localhost:3000
```

Then open http://localhost:3000

## Deployment

### GitHub Pages

1. Go to repo **Settings → Pages**
2. Under "Source", select **Deploy from a branch**
3. Select `main` branch and `/ (root)` folder
4. Click Save
5. Site will be available at `https://michaelellery.github.io/marketing-website-open-home-base/`

### Custom Domain (info.dev.openhomebase.com)

#### DNS Configuration (AWS Route 53 — ohb-dev account 905921697141)

Create the following records in Route 53 for the `dev.openhomebase.com` hosted zone:

**Option A — CNAME record:**
```
Type: CNAME
Name: info.dev.openhomebase.com
Value: michaelellery.github.io
TTL: 300
```

**Option B — A records (alternative):**
```
Type: A
Name: info.dev.openhomebase.com
Values:
  185.199.108.153
  185.199.109.153
  185.199.110.153
  185.199.111.153
TTL: 300
```

**GitHub domain verification TXT record:**
```
Type: TXT
Name: _github-pages-challenge-michaelellery.dev.openhomebase.com
Value: <verification-code-from-github>
TTL: 300
```

#### GitHub Pages Custom Domain Setup

1. In repo **Settings → Pages → Custom domain**, enter `info.dev.openhomebase.com`
2. GitHub will provide a verification TXT record value — add it to Route 53
3. Check "Enforce HTTPS" once DNS propagates (usually within 24h)
4. GitHub Pages provides free SSL/TLS for custom domains

## Features

- **Responsive**: Mobile-first design, tested at 375px, 390px, 768px, and 1440px
- **Dark Mode**: System preference detection + manual toggle
- **SEO**: Title, meta description, Open Graph, Twitter cards, JSON-LD, sitemap, robots.txt
- **Performance**: Lazy-loaded images, preconnected fonts, deferred JS
- **Accessibility**: Semantic HTML, keyboard navigation, WCAG AA contrast, alt text
- **Animations**: Scroll-reveal with IntersectionObserver, respects `prefers-reduced-motion`

## Page Sections

1. **Hero** — "Your home, finally under control" + CTA + hero image
2. **Social Proof** — Placeholder stats (500+ systems, 1,200+ manuals, 99.9% uptime)
3. **Feature: AI Maintenance** — Auto-generated maintenance schedules from manuals
4. **Feature: Photo Scan** — Snap a photo to add any system
5. **Feature: Manual Finder** — AI-powered manual search and natural language Q&A
6. **Feature: Multi-Property** — Manage every home and system in one place
7. **How It Works** — 3-step visual flow
8. **Additional Features** — Activity timeline, cost tracking, warranty tracker, parts, AI chat, dark mode
9. **Testimonials** — Placeholder testimonials (to be replaced with real ones)
10. **Pricing** — Free tier + Coming Soon pro tier
11. **Final CTA** — "Take control of your home today"
12. **Footer** — Links, copyright, attribution

## CTA Links

All call-to-action buttons link to:
- **Sign up / Get Started**: https://dev.openhomebase.com/signup
- **Log In**: https://dev.openhomebase.com
