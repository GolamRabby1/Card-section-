# LUXE — Premium eCommerce UI

A modern, high-end, ThemeForest-quality eCommerce template inspired by WooCommerce design standards. Crafted with precision, smooth animations, and exceptional user experience.

---
---

## 🚀 Live Demo:
- 
https://moderncardssection.netlify.app/
---

## 🚀 Live Features
- Report Bug · Request Feature

---

## 🌙 LUXE Overview

**LUXE** is not just another HTML template. It is a portfolio-grade eCommerce UI built with a Figma-level design mindset, combining futuristic minimal aesthetics with real-world WooCommerce-style UX patterns.

It is a fully interactive **Single Page Application (SPA)** featuring:

- Advanced cart & wishlist system
- Smooth GSAP animations
- Dark / Light mode
- Persistent localStorage state
- Fully responsive UI
- Zero build setup (CDN-based)

---

## 📸 Demo Screenshots

> Replace these with real images or GIFs

| Home Page (Light) | Shop Page (Dark) |
|------------------|------------------|
| ![Home Light](#) | ![Shop Dark](#) |

| Product Detail | Cart / Checkout |
|---------------|-----------------|
| ![Product](#) | ![Checkout](#) |

---

## 🌟 Key Highlights

- ⚡ **SPA Architecture** — Smooth navigation without page reloads
- 🛒 **WooCommerce-style UI** — Ratings, badges, variations, cart system
- 💾 **State Persistence** — Cart & wishlist saved using localStorage
- ✨ **Premium Animations** — GSAP transitions, hover effects, parallax
- 🌗 **Dark/Light Mode** — System-aware theme switching
- 🚀 **Performance First** — No build tools, CDN optimized

---

## 🛒 Pages Included

- **Home** — Hero, featured products, categories, testimonials, CTA
- **Shop** — Product grid, filters, sorting
- **Product Detail** — Gallery, size/color selector, related items
- **Cart** — Dynamic cart with totals & quantity control
- **Checkout** — Multi-step checkout with payment UI
- **About** — Brand story & timeline
- **Contact** — Form + info section

---

## 🧱 Tech Stack

| Technology | Purpose |
|------------|--------|
| HTML5 / CSS3 / ES6+ | Core structure |
| Tailwind CSS (CDN) | Styling system |
| GSAP + ScrollTrigger | Animations |
| Iconify (Lucide) | Icons |
| Google Fonts | Typography |

---

## 🚀 Getting Started

### Prerequisites
- Any modern web browser

### Installation

```bash
# Clone repository
git clone https://github.com/your-username/luxe-ecommerce.git

# Navigate into folder
cd luxe-ecommerce

# Open in browser
open index.html   # macOS
start index.html  # Windows


🎨 Customization
🎨 Change Theme Colors

Edit Tailwind config inside index.html:

tailwind.config = {
  theme: {
    extend: {
      colors: {
        lux: { ... },
        gold: {
          500: '#C9A96E' // Primary accent color
        }
      }
    }
  }
}
🛍 Update Product Data

All products are stored in a single JS array:

const products = [
  {
    id: 1,
    name: 'Artisan Leather Tote',
    price: 289,
    category: 'accessories',
    badge: 'new',
    rating: 5,
    reviews: 24,
    image: 'leather-tote',
    description: 'Hand-stitched Italian leather...'
  }
];
📂 File Structure
luxe-ecommerce/
├── index.html        # Main application (UI + logic)
│   ├── <style>       # Tailwind + custom styles
│   └── <script>      # App logic, router, state
├── README.md
└── assets/ (optional)
✨ Animations & UX Details
🎬 Page transitions (GSAP fade + slide)
👀 Scroll reveal animations (Intersection Observer)
🖱️ Hover micro-interactions on product cards
🌊 Parallax hero effects
🔔 Toast notifications (cart/wishlist actions)
✨ Button shine animation effects
📜 License

This project is licensed under the MIT License.

🤝 Acknowledgments
Tailwind CSS
GSAP (GreenSock)
Iconify
Unsplash / Picsum (images)
