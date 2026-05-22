# Mega Standard Supermarket — Website Redesign Specification
> **For use by an AI coding agent (e.g. Impeccable / OpenCode)**  
> This document is the single source of truth for the redesign. Follow every section closely.

---

## 1. Project Overview

**Client:** Mega Standard Supermarket (megastandardug.com)  
**Tagline:** "Your One-Stop Shopping Centre"  
**Founded:** 2003 · Privately owned by Mr. and Mrs. Kaheesi  
**Branches:** Garden City Branch · Aponye Mall Branch · Old Park Branch (all in Kampala)  
**Contact:** (+256) 705 344 416  

**Goal:** Transform a basic, outdated WordPress/Elementor site into a modern, competitive supermarket web experience that addresses all five identified weaknesses — introducing online shopping, a product catalogue, business credibility content, food safety transparency, and digital engagement tools.

**Output:** A single-file `index.html` (HTML + CSS + vanilla JS, no build step required).

---

## 2. Identified Weaknesses to Fix

| # | Weakness | Solution to Implement |
|---|----------|-----------------------|
| 4.1 | Weak, outdated design | Full visual redesign — modern layout, high-quality imagery approach, interactive UI |
| 4.2 | No online shopping features | Product catalogue with categories, cart system, delivery request form |
| 4.3 | Limited business information | Expanded About section: history timeline, management, achievements, certifications |
| 4.4 | Reputation risk (hygiene/UNBS) | Dedicated **Quality & Safety** section addressing standards proactively |
| 4.5 | Weak digital marketing & engagement | WhatsApp CTA, promotions banner, loyalty programme teaser, social links, newsletter |

---

## 3. Aesthetic Direction

### 3.1 Theme
**Fresh Market Premium** — clean, bright, trustworthy, and energetic.  
Think the visual confidence of Woolworths or Carrefour: bold product photography spaces, clear pricing, a brand color that says "fresh and reliable." Kampala-relevant, not generic Western copy.

### 3.2 Color Palette (use as CSS variables)
```css
:root {
  --bg-primary:      #ffffff;   /* Clean white — main background */
  --bg-soft:         #f7faf4;   /* Very light green tint — alternate sections */
  --bg-dark:         #0d2118;   /* Deep forest green — footer, nav, CTAs */
  --accent-green:    #1e7c3a;   /* Primary brand green — buttons, badges */
  --accent-lime:     #5cb944;   /* Secondary lighter green — hover, highlights */
  --accent-yellow:   #f5c400;   /* Promo yellow — sale badges, banners */
  --accent-red:      #e03030;   /* Discount / urgent labels */
  --text-primary:    #1a1a1a;   /* Near-black body text */
  --text-muted:      #5a6a5f;   /* Muted green-grey for subtitles */
  --text-heading:    #0d2118;   /* Dark green for headings */
  --text-light:      #f0f5f1;   /* Light text on dark backgrounds */
  --border-subtle:   #dde8da;   /* Soft dividers */
  --card-shadow:     rgba(30, 124, 58, 0.10);
  --success:         #1e7c3a;
  --danger:          #e03030;
}
```

### 3.3 Typography
- **Display / Brand headings:** `DM Serif Display` (Google Fonts) — warm, authoritative serif
- **Body / UI:** `DM Sans` (Google Fonts) — modern, highly readable, pairs perfectly
- **Prices / Numbers / Badges:** `DM Sans`, bold

```html
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Sans:wght@300;400;500;700&display=swap" rel="stylesheet">
```

### 3.4 Visual Details
- **Hero banner:** Full-width with a deep green gradient overlay on a supermarket shelf background (CSS gradient fallback if no image)
- **Promotional ticker:** A horizontally scrolling text bar below the nav showing deals (CSS `@keyframes` marquee)
- **Product cards:** White cards with subtle green `box-shadow`, hover lifts with border in `--accent-lime`
- **Section headings:** Left-aligned with a short `--accent-green` 3px underline bar
- **Sale badges:** Bright yellow pill (`--accent-yellow`) overlaid top-left on product images
- **Buttons:** Rounded (`border-radius: 8px`), solid green primary, outlined secondary
- **WhatsApp floating button:** Fixed bottom-right, green circle, WhatsApp icon (SVG inline)

---

## 4. Page Structure & Sections

Single scrolling `index.html` with a **sticky top navigation bar**.

---

### 4.0 `<nav>` — Sticky Navigation

- **Left:** Logo text — **Mega Standard** (DM Serif Display, dark green) + "Supermarket" (DM Sans, muted, smaller)
- **Center links (smooth scroll):** `Home | Shop | About | Quality & Safety | Branches | Contact`
- **Right:** Cart icon with count badge + `WhatsApp Us` pill button (green, WhatsApp icon)
- **Mobile:** Hamburger collapse; full-width dropdown menu
- Background: white with bottom border `--border-subtle`, `box-shadow` on scroll

---

### 4.1 `#hero` — Hero Section

- Full-viewport height (`100vh`)
- Background: `linear-gradient(135deg, #0d2118 0%, #1e7c3a 60%, #5cb944 100%)` as fallback
- Content (left-aligned, max 55% width on desktop):
  - Small uppercase label: `"Kampala's Trusted Supermarket Since 2003"`
  - Headline (DM Serif Display, large, white): `"Fresh Products. Fair Prices. Every Day."`
  - Sub-line (DM Sans, light green): `"3 convenient branches across Kampala — Garden City, Aponye Mall & Old Park"`
  - Two CTA buttons:
    - `Browse Products` → primary green (smooth scroll to #shop)
    - `Order via WhatsApp →` → yellow (`--accent-yellow`), dark text
- Right side: A stylised graphic area — stack of 3 overlapping rounded-corner "product highlight" cards showing category names (Fresh Produce, Bakery, Household) with emoji icons, animating in on load

**Below hero — Promotional Ticker Bar:**
```
Background: --accent-yellow | Text: --text-primary | DM Sans bold
Scrolling text: "🛒 Fresh Bread Daily  ·  🥩 Weekend Meat Specials  ·  🚚 Delivery Available — Call (+256) 705 344 416  ·  ⭐ 3 Branches Across Kampala  ·"
```
Implemented as CSS `@keyframes` horizontal marquee, infinite loop.

---

### 4.2 `#shop` — Product Catalogue

> This is the primary fix for Weakness 4.2.

**Category filter tabs** (sticky below nav when in this section):
`All | Fresh Produce | Bakery | Dairy & Eggs | Beverages | Household | Personal Care | Snacks`

**Layout:** CSS Grid — 4 columns desktop, 3 tablet, 2 mobile.

**Each product card:**
```
┌───────────────────────────────┐
│  [SALE]        [ Img / Icon ] │  ← yellow badge if on promo
│                               │
│  Product Name    (DM Serif)   │
│  Brand / Detail  (muted, sm)  │
│  Weight/Size                  │
│  ─────────────────────────── │
│  UGX 12,500          [+ Add]  │  ← price left, green Add button right
└───────────────────────────────┘
```

**Sample product data (use exactly, minimum 16 products across categories):**

| Name | Category | Price (UGX) | Detail | Promo |
|------|----------|-------------|--------|-------|
| Fresh White Bread | Bakery | 5,500 | 600g loaf, baked daily | Yes |
| Whole Milk | Dairy & Eggs | 4,200 | 1 litre, Brookside | No |
| Fresh Tomatoes | Fresh Produce | 3,000 | Per kg, locally sourced | No |
| Coca-Cola | Beverages | 2,500 | 500ml bottle | No |
| Washing Powder | Household | 18,000 | Omo 2kg | Yes |
| Eggs (Tray) | Dairy & Eggs | 14,500 | 30 eggs, free-range | No |
| Beef Mince | Fresh Produce | 22,000 | Per 500g, fresh daily | No |
| Mineral Water | Beverages | 1,500 | 500ml, Rwenzori | No |
| Maize Flour | Household | 8,000 | 2kg, Rolex brand | Yes |
| Yoghurt | Dairy & Eggs | 3,800 | 500ml, plain | No |
| Pringles | Snacks | 12,000 | 165g, Original | No |
| Cooking Oil | Household | 16,500 | 2 litres, Mukwano | No |
| Bananas | Fresh Produce | 2,000 | Per bunch | No |
| Chapati (Pack) | Bakery | 4,000 | Pack of 5, fresh | No |
| Shampoo | Personal Care | 9,500 | Head & Shoulders 200ml | Yes |
| Sugar | Household | 6,000 | 1kg, Kakira | No |

**Product icons (no external image CDN needed):** Use large emoji characters (`🍞 🥛 🍅 🥤 🧺 🥚 🥩 💧 🌽 🧈 🥔 🫙 🍌 🫓 🧴 🍬`) centered in a soft colored `<div>` background per category:
- Fresh Produce: `#e8f5e9`
- Bakery: `#fff8e1`
- Dairy: `#e3f2fd`
- Beverages: `#fce4ec`
- Household: `#f3e5f5`
- Personal Care: `#e0f7fa`
- Snacks: `#fff3e0`

**Cart behavior:** Clicking `+ Add` adds to a JS cart array. Cart icon in nav updates count badge live.

---

### 4.3 `#cart` — Cart Drawer

Right-side slide-in drawer (same pattern as the restaurant spec):

**Drawer contents:**
- Item list: name, quantity `−` / `+` controls, line price, remove `×`
- Order subtotal
- **Delivery or Pickup radio** — if Delivery selected, show address field
- Name + Phone fields
- `Place Order via WhatsApp` button → builds a `wa.me/256705344416?text=...` URL pre-filled with the order summary and opens it (no backend needed)
- Alternative: `Call to Order` link (`tel:+256705344416`)

Success message: `"✓ Opening WhatsApp with your order. We'll confirm your delivery shortly!"`

---

### 4.4 `#about` — About / Company Profile

> Fixes Weakness 4.3 — expand thin "about" content into a credibility-building section.

**Layout:** Two-column on desktop (content left, visual timeline right).

**Left column content:**

**Our Story**  
"Founded in 2003 by Mr. and Mrs. Kaheesi, Mega Standard Supermarket began as a single store with a simple promise: to offer Kampala residents fresh, quality products at prices that make sense. Over two decades later, that promise has grown into three bustling branches serving thousands of families across the city."

**What We Offer**
- Fresh produce sourced daily from local farmers
- A full bakery producing fresh bread and pastries every morning
- Household goods, personal care, electronics accessories, and more
- A loyal team of trained staff committed to excellent service

**Management:**
- **Mr. & Mrs. Kaheesi** — Founders & Chief Executive Officers
- Dedicated branch managers at each of the three Kampala locations

**By the Numbers (highlight cards — 3 across):**
```
[ 20+ Years ]      [ 3 Branches ]      [ 10,000+ ]
  in business        in Kampala          customers served
```
Style as green-bordered stat cards with large number in DM Serif Display.

**Right column — Timeline (CSS vertical line + dots):**
```
2003 — Founded first branch in Kampala
2008 — Opened Old Taxi Park Branch
2015 — Expanded to Garden City Mall
2020 — Launched Aponye Mall Branch
2024 — Celebrated 20+ years of service
```

---

### 4.5 `#quality` — Quality & Safety

> This directly addresses Weakness 4.4 (reputation risk from external hygiene reports).

**Tone:** Confident, transparent, proactive. Do NOT be defensive. Frame it as commitment.

**Section heading:** `"Our Commitment to Quality & Safety"`

**Layout:** Icon + text feature blocks in a 2×2 grid on desktop, stacked on mobile.

**Four quality pillars:**

```
🏛️  UNBS Certified Operations
    Mega Standard operates in full compliance with Uganda National
    Bureau of Standards requirements. All our food handling,
    packaging, and storage processes are regularly audited to
    ensure the safety of every product on our shelves.

🥬  Daily Fresh Standards
    Our bakery and fresh produce sections follow strict
    daily freshness protocols. Items are restocked every
    morning and unsold perishables are removed by close of business.

👥  Staff Food Safety Training
    Every team member handling food products completes
    formal food safety and hygiene training before joining
    the floor. We believe safe food starts with informed people.

🔍  Open to Inspection
    We welcome health and standards authority inspections
    at any time. Transparency is how we earn and keep
    your trust — visit any of our branches and see for yourself.
```

**Bottom of section:** A green banner strip:
`"Questions about a product or our standards? Call us on (+256) 705 344 416 or WhatsApp us anytime."`

---

### 4.6 `#promotions` — Weekly Deals / Digital Marketing

> Fixes Weakness 4.5 — adds promotional content and engagement.

**Heading:** `"This Week's Best Deals"`

**Layout:** Horizontal scrollable row of 4 promo cards (CSS `overflow-x: auto`, `scroll-snap`):

Each promo card:
```
┌─────────────────────────────┐
│  [BIG yellow SALE banner]   │
│  Product emoji + Name       │
│  WAS UGX 20,000             │
│  NOW UGX 15,000   (-25%)    │
│  Valid until Sunday         │
└─────────────────────────────┘
```

Use 4 items from the product table above that have `Promo: Yes`.

**Below deals — Newsletter / Loyalty Teaser:**
```
Join Our Loyalty Programme
Be the first to know about deals, new products, and branch events.

[  Your phone number  ]  [ Subscribe via WhatsApp ]
```
The subscribe button opens `wa.me/256705344416?text=Subscribe me to Mega Standard deals` — no backend needed.

---

### 4.7 `#branches` — Our Branches

Three branch cards in a row (3-col desktop, 1-col mobile):

```
┌───────────────────────────────┐
│  📍  GARDEN CITY BRANCH       │
│  Garden City Shopping Mall    │
│  Kampala                      │
│                               │
│  Mon–Sun: 8:00 AM – 9:00 PM  │
│                               │
│  [ Get Directions ]           │
└───────────────────────────────┘
```

Repeat for:
- **Aponye Mall Branch** — Aponye Shopping Mall, Kampala
- **Old Park Branch** — Old Taxi Park area, Kampala

`Get Directions` buttons link to `https://maps.google.com/?q=Garden+City+Mall+Kampala` etc.

---

### 4.8 `#reviews` — Customer Reviews

**Three existing reviews from the real website (use exact names and content, reworded):**

1. **David O** — Resident of Bugolobi, Kampala — ★★★★★  
   "As a busy parent, finding fresh groceries conveniently is key. Standard Supermarket delivers every time — top-notch produce and incredibly friendly staff. My go-to spot."

2. **Clifford Ogutu** — Local Guide — ★★★★★  
   "Extremely great shopping area. Most commodities are pocket-friendly and well-stocked. The food court nearby is a bonus — great quality and very affordable prices."

3. **Mildred Javero** — Resident of Kololo, Kampala — ★★★★★  
   "My favourite in Kampala. Affordable prices, a huge range of products, and very well organised. Always a pleasant experience."

**Review submission form below:**
```
Your Name        [__________________]
Branch Visited   [select: Garden City | Aponye Mall | Old Park]
Your Rating      [★ ★ ★ ★ ★]  (clickable JS stars)
Your Review      [textarea]
[ Submit Review ]
```

On submit: validate, prepend new card to grid with fade-in. Show `"✓ Thank you! Your review has been added."`

---

### 4.9 `#contact` — Contact & Footer

**Pre-footer CTA strip (full-width, dark green bg):**
`"Ready to shop smarter? Visit us today or order via WhatsApp."` + two buttons: `Browse Products` + `WhatsApp Us`

**Footer — 4 columns:**
1. **Brand** — Logo text, tagline, social icons (Facebook, Instagram, WhatsApp SVGs)
2. **Quick Links** — Home, Shop, About, Quality & Safety, Branches, Contact
3. **Our Services** — Delivery, In-Store Shopping, Fresh Bakery, Packaging
4. **Contact Info** — Phone, each branch address, opening hours

**Copyright:** `© 2024 Mega Standard Supermarket. All rights reserved.`

---

### 4.10 WhatsApp Floating Button (Fixed)

Always visible, bottom-right corner:
```css
position: fixed;
bottom: 24px;
right: 24px;
z-index: 9999;
```
Green circle (`--accent-green`), white WhatsApp SVG icon, subtle pulse animation.  
Links to: `https://wa.me/256705344416?text=Hello%2C%20I%27d%20like%20to%20enquire%20about%20your%20products`

---

## 5. Responsive Breakpoints

| Breakpoint | Layout |
|------------|--------|
| `< 480px` (mobile) | 2-col product grid, stacked sections, hamburger nav |
| `480px – 768px` (tablet) | 3-col product grid, stacked about/branch cards |
| `> 768px` (desktop) | 4-col product grid, full multi-column layouts |

---

## 6. JavaScript Requirements

Vanilla JS only — no jQuery, no React, no libraries.

| Feature | JS Needed |
|---------|-----------|
| Product category filter | Toggle visibility of `.product-card` by `data-category` |
| Add to cart | Push to cart array, re-render drawer list, update nav badge |
| Cart drawer open/close | Toggle CSS class on drawer overlay |
| Cart quantity controls | `−` / `+` update quantity, 0 removes item |
| WhatsApp order builder | Compose order summary string → `wa.me` URL |
| Review star widget | Hover + click to select 1–5 stars |
| Review form submit | Validate, prepend new card, show success |
| Newsletter WhatsApp | Open `wa.me` with subscribe message |
| Smooth scroll | All `a[href^="#"]` links |
| Hamburger menu | Toggle mobile nav |
| Promo ticker | CSS-only `@keyframes` marquee (no JS needed) |
| Scroll shadow on nav | Add class on `window.scroll` to add nav shadow |

---

## 7. Code Quality Rules

1. **No external CSS frameworks** — no Bootstrap, no Tailwind; write all CSS using the design system above
2. **No external JS libraries** — pure vanilla JS only
3. All colors via **CSS custom properties** (`var(--accent-green)`) — never hardcoded hex in CSS rules
4. Every form input must have a matching `<label>` (accessibility)
5. Semantic HTML throughout: `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<form>`
6. Product images: emoji in styled `<div>` containers (consistent size, category-colored backgrounds)
7. Zero network requests except Google Fonts CDN link in `<head>`

---

## 8. File Output

Produce a **single file**: `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <!-- meta tags, title, Google Fonts link -->
  <style>
    /* ALL CSS — organized by: variables → reset → nav → hero → ticker →
       shop → cart → about → quality → promotions → branches → reviews → contact → footer → floating btn */
  </style>
</head>
<body>
  <!-- nav, hero, ticker, shop, about, quality, promotions, branches, reviews, contact/footer, floating WhatsApp -->
  <script>
    // ALL JS — cart state, filter, drawer, WhatsApp builder, reviews, smooth scroll
  </script>
</body>
</html>
```

---

## 9. Agent Instructions Summary

1. Read this entire document before writing any code.
2. Fix **all 5 weaknesses** — every section listed must be present.
3. Use **exactly** the color palette and fonts from Section 3 — no substitutions.
4. Product catalogue must use the **16 sample products** with correct UGX prices.
5. The WhatsApp order button must generate a real pre-filled `wa.me` link using the number `256705344416`.
6. The Quality & Safety section (4.5) must be present and use confident, transparent language — this is a brand reputation fix.
7. No CSS framework, no JS library — one clean, commented `index.html`.
8. All forms must validate and show success messages without page reload.
