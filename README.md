<div align="center">

  <img src="./src/assets/images/santora_readme_banner_1798609792887.jpg" alt="SANTORA – The Christmas Market storefront glowing at blue-hour twilight" width="100%" />

  <h1>SANTORA — The Christmas Market</h1>
  <p><em>"Where Christmas Dreams Come to Life."</em></p>

  <p>
    <strong>TECH XMAS 2026</strong> &nbsp;·&nbsp; <strong>PS 01 — Santa's Catalogue</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/React-19.0-10291F?style=for-the-badge&logo=react&logoColor=D6B46A" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-7.0-10291F?style=for-the-badge&logo=typescript&logoColor=D6B46A" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-v4-10291F?style=for-the-badge&logo=tailwindcss&logoColor=D6B46A" alt="Tailwind CSS v4" />
    <img src="https://img.shields.io/badge/Vite-8.3-10291F?style=for-the-badge&logo=vite&logoColor=D6B46A" alt="Vite 8" />
  </p>

  <p>
    A cinematic, five-stage luxury Christmas e-commerce experience that carries visitors from a snowy twilight village, physically through swinging glass boutique doors, into an illuminated five-niche product gallery, a complete INR shopping catalogue with demo checkout, and an interactive Christmas Tree Customizer whose lighting mood transforms the entire website in real time.
  </p>

</div>

---

## Visual Tour

| Winter Wonderland Landing | Exterior Storefront & 3D Entrance |
| :---: | :---: |
| <img src="./src/assets/images/hero_winter_wonderland_1798095455060.jpg" alt="Santora Winter Wonderland" width="100%" /> | <img src="./src/assets/images/storefront_santora_exterior_1798095795583.jpg" alt="Santora Exterior Storefront" width="100%" /> |
| **Grand Boutique Interior** | **Tree Customizer Studio Base** |
| <img src="./src/assets/images/showroom_santora_interior_1798095794581.jpg" alt="Santora Showroom Interior" width="100%" /> | <img src="./src/assets/images/customizer_bare_fir_tree_1798098736494.jpg" alt="Customizable Nordmann Fir Tree" width="100%" /> |

---

## The Five-Stage Experience

### 1. Cinematic Winter Wonderland Landing (`wonderland`)
- Full-viewport twilight winter square featuring Ken Burns breathing motion, pointer parallax, and DPR-aware HTML5 `<canvas>` snowfall (`SnowCanvas.tsx`).
- Optional zero-dependency **Web Audio API** ambient winter soundscape with gentle wind and pentatonic celesta chimes (`src/utils/ambientSound.ts`).
- Editorial **Approach** section with interlocking hairline circles, alternating 50/50 **Market Preview** category cards with slide-over detail drawers, and a **Story & Marquee Footer**.

### 2. Cinematic Storefront & 3D Door Entrance (`entrance`)
- Symmetrical luxury glass storefront with illuminated **SANTORA — The Christmas Market** fascia signage.
- Continuous CSS 3D camera push-through animation with swinging double glass doors (`rotateY(±80deg)`) triggered by scroll wheel or button click.

### 3. Interactive Five-Niche Illuminated Showroom (`niche`)
- Dark forest-green architectural stone wall housing **five illuminated walnut and antique-gold portrait niches** above a glossy reflective stone floor (5-column row on desktop; responsive 2-over-3 layout on mobile/tablet).
- Smooth `1.4s cubic-bezier(0.55, 0, 0.22, 1)` camera dolly zoom with blur-streak dimming on surrounding niches.
- Staggered editorial **Product Detail Panel** displaying collection number, name, description, specs, INR price, **Add to Bag**, **Wishlist** heart pop, **Previous / Next** wrapping (`01 / 05`), and keyboard navigation (`←`, `→`, `Escape`).
- **Parabolic flying Add-to-Bag animation** sending a curved product thumbnail directly into the top floating pill bag counter with squish, bubble bump, and toast confirmation.
- Companion link inside the *Noel Gift Hamper* niche directing visitors to the standalone *Santa's Little Surprise* collectible in the catalogue.
- Includes access to the panoramic **Grand Showroom** (`showroom`) featuring interactive hotspots and lighting mood controls.

### 4. Christmas Shopping Catalogue, Shared Bag & Demo Checkout (`catalogue`)
- Header with promotional banner (*"The Magic of Christmas Starts Here"*), *"Make This Christmas Magical"* heading, and prominent **Design Your Own Christmas Tree** feature banner.
- **14 curated products priced uniformly in INR (`₹`)**, led by the 6 signature showcase items.
- Working **category filter tabs** (*All Products*, *Christmas Trees*, *Decorations*, *Gifts & Hampers*, *Ornaments & Lights*), **live search input**, and **sorting** (*Featured*, *Price: Low to High*, *Price: High to Low*).
- Reusable `ProductCard` component with consistent square framing, wishlist toggle, Quick View modal with finish swatches & specs, and instant **Add to Bag** feedback.
- **Shared Shopping Bag & Wishlist Drawers** persisted via `localStorage`:
  - Items added from the 5-niche showroom, grand showroom, catalogue, and tree customizer share **one single cart state** (`santora_cart_v1`) and automatically deduplicate matching configurations by incrementing quantity.
  - Distinct customized Christmas trees remain separate line items with full configuration breakdowns.
  - Live `−` / `+` quantity steppers, remove item controls, item subtotals, total item quantity, and dynamic INR grand total.
- **3-Step Demo Checkout Flow** (`Bag → Checkout → Confirmation`):
  - Validated customer form (Full Name, Email Address, Mobile Number, Delivery Address) and order summary.
  - Generates a local confirmation number (`SNT-2026-XXXX`) and displays *"Your Christmas Surprise is on its Way!"* with a clear simulated prototype notice (no real payments or shipments).

### 5. Interactive Christmas Tree Customizer & Dynamic Lighting Studio (`customizer`)
- Dedicated two-column studio with a **sticky live layered tree preview** on the left and a **6-section customization panel** on the right (plus a sticky total/Add bar on mobile).
- **Front-facing Nordmann fir** studio image layered with precision SVG/CSS overlays:
  - **Tree Size**: Small (`4 ft` — ₹2,999), Medium (`6 ft` — ₹4,999), Large (`7 ft` — ₹6,499) with live preview scaling.
  - **Ornament Colours**: Classic Red, Champagne Gold, Silver Frost, Emerald Green, Rose Gold, and Mixed Christmas Colours.
  - **Decorations** (stackable add-ons): Decorative Baubles (+₹299), Ribbons & Bows (+₹199), Garlands (+₹249), Snowflake Ornaments (+₹149), Hanging Bells (+₹199).
  - **Tree Topper**: Golden Star (Included), Silver Star (Included), Angel (+₹199), Illuminated Snowflake (+₹199).
  - **Tree Base**: Classic Red Tree Skirt, Natural Woven Basket, Premium Gold Base.
- **Dynamic Lighting Studio (Website-Wide Ambient Theme Engine)**:
  - 6 selectable lighting moods update **54 twinkling fairy lights**, tree halo glow, **and the entire website's ambient CSS custom properties** (`--theme-accent`, `--theme-highlight`, `--theme-glow`, `--theme-glow-strong`, `--theme-background`, `--theme-surface`, `--theme-on-accent`) in real time:
    - **Warm White** — Champagne gold & amber warmth
    - **Cool White** — Icy winter blue & silver frost
    - **Festive Red** — Rich burgundy & crimson glow
    - **Emerald Glow** — Forest green & luminous mint
    - **Purple Magic** — Twilight violet & lavender shimmer
    - **Rainbow Lights** — Refined multicolour festive sparkle
  - Includes **Lights ON / OFF** toggle, **Intensity Slider** (`20%–100%`), **Surprise Me** curated randomizer, and **Reset Design**.
  - Respects `prefers-reduced-motion` across all animations.

---

## Featured Product Catalogue (INR)

| # | Product | Category | Price | Highlight |
| :-: | :--- | :--- | ---: | :--- |
| 01 | **Alpine Fir Tree** | Christmas Trees | ₹4,999 | 150 cm Showroom Niche Favourite |
| 02 | **Golden Glow** | Ornaments & Lights | ₹899 | 12 Gold & Burgundy Ornaments |
| 03 | **Winter Wreath** | Decorations | ₹1,499 | 45 cm Evergreen Foliage & Berries |
| 04 | **Starlight Globe** | Decorations | ₹1,299 | Illuminated Miniature Winter Village |
| 05 | **Noel Gift Hamper** | Gifts & Hampers | ₹2,499 | Curated Burgundy, Forest & Gold Hamper |
| 06 | **Santa's Little Surprise** | Gifts & Hampers | ₹1,799 | 38 cm Velvet Santa Collectible Figure |

Plus **8 additional curated pieces** (*Heritage Nordmann Fir*, *Frosted Alpine Spruce*, *Velvet Noble Wreath*, *Hearth Garland & Tapers*, *Winter Sanctuary Hamper*, *Signature Gift Box Trio*, *Fluted Brass Lantern Duo*, and *Heirloom Glass Bauble Set*) and unlimited **Custom Christmas Tree** configurations.

---

## Design System

| Token | Hex / Value | Usage |
| :--- | :--- | :--- |
| **Forest Green** | `#10291F` | Primary architectural & showroom surface |
| **Deep Charcoal** | `#141713` | High-contrast dark ink & overlay glass |
| **Warm Cream** | `#F7F0E5` | Catalogue canvas & editorial typography |
| **Champagne Gold** | `#D6B46A` | Default accent, borders, & CTA highlights |
| **Burgundy** | `#851F32` | Fluted header walls, wishlist hearts & ribbons |
| **Editorial Serifs** | `Cormorant Garamond` / `Newsreader` | Headings, product titles, and pricing |
| **Clean Sans** | `Plus Jakarta Sans` / `DM Sans` | UI controls, navigation, and body copy |

---

## Project Structure

```text
├── index.html                        # Google Fonts, SEO & OpenGraph metadata
├── metadata.json                     # App name & capability manifest
├── package.json                      # Scripts & dependencies
├── vite.config.ts                    # Vite 8 + Tailwind v4 configuration
└── src/
    ├── App.tsx                       # Scene orchestrator, CSS theme sync & shared cart/wishlist state
    ├── index.css                     # Tailwind v4 theme tokens, lighting CSS variables & keyframes
    ├── main.tsx                      # React 19 root mount
    ├── assets/images/                # 21 high-resolution bespoke Christmas assets
    ├── data/
    │   ├── catalogPreview.ts         # Unified INR catalogue, 5 niches, categories & formatter
    │   └── treeCustomizerData.ts     # Tree options, 6 lighting themes, pricing & presets
    ├── utils/
    │   └── ambientSound.ts           # Web Audio API winter breeze & celesta synthesizer
    └── components/
        ├── Navbar.tsx                # Scene-aware theme-responsive navigation bar
        ├── CinematicHero.tsx         # Part 1 full-screen winter wonderland hero
        ├── ApproachSection.tsx       # Interlocking-ring philosophy section
        ├── MarketPreview.tsx         # Alternating 50/50 editorial category showcase
        ├── StoryAndFooter.tsx        # Story split & charcoal marquee footer
        ├── SnowCanvas.tsx            # DPR-aware canvas snowfall with pointer drift
        ├── StoreEntranceScene.tsx    # Part 2 exterior storefront & 3D door walk-through
        ├── NicheShowroom.tsx         # Part 3 five-niche showroom, zoom & flying bag animation
        ├── NicheDetailPanel.tsx      # Staggered niche detail & navigation panel
        ├── ShowroomScene.tsx         # Panoramic grand showroom with hotspots
        ├── CatalogueScene.tsx        # Part 4 catalogue, filters, search, sort & quick view
        ├── ProductCard.tsx           # Reusable product card component
        ├── CartWishlistDrawers.tsx   # Shared Shopping Bag, Wishlist & 3-step demo checkout
        ├── TreeCustomizerScene.tsx   # Part 5 two-column customization & lighting studio
        ├── TreePreviewCanvas.tsx     # Layered tree image + SVG ornaments, toppers, bases & lights
        ├── TransitionOverlay.tsx     # Snow-sweep transition helper
        └── ResilientImage.tsx        # Image wrapper with styled SVG fallback
```

---

## Getting Started

### Prerequisites
- **Node.js** `18+`
- **npm** (or `bun`)

### Installation & Local Development

```bash
# 1. Install dependencies
npm install

# 2. Start the development server (port 3000)
npm run dev
```

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts Vite dev server at `http://localhost:3000` |
| `npm run build` | Builds production bundle into `dist/` |
| `npm run preview` | Previews the production build locally |
| `npm run lint` | Runs TypeScript type-checking (`tsc --noEmit`) |
| `npm run clean` | Removes `dist/` build artifacts |

---

## Prototype Note

- This is a **client-side e-commerce prototype** built for **TECH XMAS 2026 (PS 01 — Santa's Catalogue)**.
- Shopping bag and wishlist state are persisted locally in the browser via `localStorage` (`santora_cart_v1`, `santora_wishlist_v1`).
- No real payment gateways, external checkout APIs, or real shipments are connected—the checkout screen provides a simulated order confirmation preview.
