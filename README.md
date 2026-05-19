# ☕ The Square — Coffee & Co.

A premium, single-page coffee shop website built with pure HTML, CSS, and vanilla JavaScript. Inspired by Bangalore's craft coffee culture, it showcases a visually rich, interactive landing page for a fictional café brand.

---

## 🌟 Live Preview

Open `coffee-shop_project.html` directly in any modern browser — no build step or server required.

---

## ✨ Features

### Design & UI
- **Custom cursor** — animated dot + ring that scales and changes colour on hover
- **Sticky navigation** — transparent on load, transitions to a blurred dark bar on scroll
- **Hero section** — full-viewport background photo with overlay, animated floating photo card, and stat counters
- **Scroll-reveal animations** — elements fade/slide in as they enter the viewport via `IntersectionObserver`
- **Infinite marquee** — scrolling ticker of drink names between sections
- **Responsive layout** — collapses gracefully at ≤ 900 px (mobile-friendly)

### Sections
| Section | Description |
|---|---|
| **Nav** | Logo + links + "Order Now" CTA button |
| **Hero** | Tagline, sub-copy, CTA buttons, stats (50+ blends, 12 locations, 4.9★), floating latte card with badges |
| **Marquee** | Infinite scrolling drink ticker |
| **Summer Menu** | Seasonal feature with image grid and drink pills |
| **About** | Brand story with image + text layout |
| **Menu** | Tabbed/filtered menu grid with "+ Add" button animation |
| **Coffee Guide** | Step-by-step "How We Brew" card grid |
| **Testimonials** | Three 5-star customer review cards |
| **CTA Band** | Full-bleed photo band with "Find a Café" call to action |
| **Footer** | Brand info, quick links, contact details, social icons |

### Interactivity (JavaScript)
- Custom cursor tracking with `mousemove`
- Navbar scroll class toggle
- Scroll-reveal via `IntersectionObserver`
- Menu category filter tabs
- "Add to cart" button animation (✓ confirmation flash)

---

## 🗂️ Project Structure

```
coffee-shop_project.html   # All HTML, CSS, and JS in a single self-contained file
README.md                  # This file
```

> All assets (fonts via Google Fonts CDN, images as base64 inline data URIs) are bundled inside the single HTML file — no external dependencies to install.

---

## 🎨 Design Tokens

| Token | Value | Usage |
|---|---|---|
| `--cream` | `#FAF6EE` | Page background |
| `--espresso` | `#1A0A00` | Primary dark text / nav |
| `--caramel` | `#C8722A` | Primary accent / CTAs |
| `--gold` | `#D4A843` | Hover states / highlights |
| `--latte` | `#C4956A` | Secondary accents |
| `--foam` | `#EDD9B8` | Light card backgrounds |

### Typography
- **Playfair Display** — headings (serif, italic accents)
- **DM Sans** — body copy (clean, modern)
- **Dancing Script** — decorative script accents on photo cards

---

## 🚀 Getting Started

No installation needed.

```bash
# Clone or download the file, then simply open it:
open coffee-shop_project.html
# or double-click the file in your file explorer
```

Works in all modern browsers: Chrome, Firefox, Safari, Edge.

---

## 📐 Responsive Breakpoints

| Breakpoint | Behaviour |
|---|---|
| `> 900px` | Full two-column hero, visible nav links, multi-column grids |
| `≤ 900px` | Single-column layout, hidden nav links, stacked sections |

---

## 🔧 Customisation Guide

| What to change | Where to find it |
|---|---|
| Brand name & logo | `<div class="nav-logo">` and `<footer>` |
| Hero tagline | `<h1>` inside `.hero-content` |
| Menu items | `.menu-card` elements inside the Menu section |
| Colour palette | `:root` CSS variables at the top of `<style>` |
| Fonts | `<link>` tag in `<head>` (Google Fonts URL) |
| Contact details | Footer `.footer-col` with "Contact" heading |
| Stats (hero) | `.stat-num` / `.stat-label` elements inside `.hero-stats` |

---

## 📦 Dependencies

| Resource | Source | Notes |
|---|---|---|
| Playfair Display | Google Fonts CDN | Serif heading font |
| DM Sans | Google Fonts CDN | Body font |
| Dancing Script | Google Fonts CDN | Script accent font |
| Background images | Inline base64 | No external image files needed |

---

## 📄 License

This project is for educational / portfolio purposes. Free to use and modify.

---

*Made with ☕ in Bangalore*
