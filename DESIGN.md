# Design System: 幸福帶路雞 (leaderhappy) — 台灣當代工藝・溫潤紙感雜誌風

## 1. Visual Theme & Atmosphere
A serene, gallery-airy Taiwanese contemporary craft editorial website ("台灣當代工藝・溫潤紙感雜誌風"). Inspired by high-end craft journals, Kyoto artisan select shops, and refined bridal gift ateliers. The atmosphere celebrates 25+ years of maternal hand-sewing with generous negative space (Density: 3/10), confident asymmetric editorial grids (Variance: 7/10), and subtle, tactile spring-like motion (Motion: 5/10). Warm paper tones, fine hairline dividers, and restrained traditional vermilion accents replace generic template boxes and clashing e-commerce colors.

## 2. Color Palette & Roles
- **Washi Paper Cream** (#F7F4EE) — Primary page canvas and breathing space, evoking unbleached handmade paper.
- **Raw Linen Surface** (#EFEAE0) — Secondary alternating section background, subtle editorial callouts, and craft story panels.
- **Soft Cotton White** (#FCFBF8) — Elevated card backgrounds, lightbox frames, and clean content containers.
- **Roasted Tea Ink** (#2A2622) — Primary headlines, display typography, and high-contrast body copy (strictly no pure black #000000).
- **Warm Stone Gray** (#6B655D) — Secondary descriptions, editorial captions, gallery metadata, and subtle navigation links.
- **Woven Hairline** (#DDD6C9) — 1px structural borders, editorial rules, and minimalist accordion dividers.
- **Muted Vermilion Blush** (#B85A4A) — Single brand accent (saturation < 80%) inspired by traditional Taiwanese wedding joy and floral fabric; used strictly for primary CTAs, active filter states, subtle seal badges, and focus rings.
- **Deep Persimmon** (#964436) — Hover and active tactile state for primary accent buttons.

## 3. Typography Rules
- **Display & Headlines:** `Noto Serif TC` paired with `Fraunces` for editorial numerals and Latin accents — controlled scale, refined letter-spacing (0.04em–0.08em), weight-driven hierarchy (500–700). Select vertical Chinese micro-labels (`writing-mode: vertical-rl`) act as poetic chapter stamps (e.g., 「廿五載・一針一線」).
- **Body Copy:** `Noto Sans TC` — relaxed line-height (1.85), max-width 65ch for effortless reading of craft stories and cultural guides.
- **Metadata & Indexing:** Tabular numerals (`01`, `02`, `No. 01`) in `Fraunces` or `Noto Serif TC` to give gallery works and cultural encyclopedia entries a museum-catalog elegance.
- **Banned:** `Inter`, generic system serifs (`Times New Roman`, `Georgia`), and loud gradient headline text.

## 4. Component Stylings
- **Roundness:** Refined craft corner radius (`8px` for cards and photo frames, `4px` for architectural buttons and tags) to preserve a crisp, paper-like editorial edge rather than bubbly software pills.
- **Buttons:** Flat, tactile buttons with zero neon glow. Primary CTA uses Muted Vermilion Blush (#B85A4A) with Soft Cotton White text and a subtle `-1px` translate on hover. Secondary actions use crisp 1px Roasted Tea Ink outlines or understated underlined editorial text links.
- **Navigation Header:** Sticky translucent Washi Paper Glassmorphism header (`rgba(247, 244, 238, 0.90)` with subtle blur) and a single `1px` Woven Hairline bottom border. Clean logo mark on the left, 4 restrained links on the right.
- **Hero Section:** Asymmetric split editorial layout (never centered). Left zone carries a vertical seal stamp, crisp serif headline, concise narrative, and one primary CTA; right zone showcases a large, full-bleed framed hero photograph with clean spatial separation (zero text overlapping the image, zero "scroll down" filler).
- **Gallery & Cards:** Asymmetric editorial masonry grid (2–3 varied columns on desktop, single column on mobile). Soft Cotton White framing with subtle warm-tinted diffused shadow (`0 12px 32px rgba(42, 38, 34, 0.06)`), crisp numbered captions (`No. 01`), and smooth lightbox zoom.
- **Cultural Accordion:** Minimalist hairline-divided rows (`1px solid #DDD6C9`) indexed with large serif numbers (`01`–`04`) and delicate `+` / `−` toggle indicators instead of heavy boxed panels.
- **Purchase & Social Directory:** Unified, serene editorial directory cards in Soft Cotton White and Raw Linen Surface. Strictly eliminates clashing neon Shopee orange, Ruten yellow, and LINE green blocks — using monochrome Roasted Tea Ink line icons and a single small Muted Vermilion Blush badge for the primary store.

## 5. Layout Principles
- **Max-Width Containment:** Centered `1280px` editorial container with generous side padding and rhythmic vertical section spacing (`clamp(4rem, 9vw, 7.5rem)`).
- **Grid-First Architecture:** CSS Grid for asymmetric splits (e.g., `1.15fr 0.85fr` or `5fr 7fr`), avoiding repetitive 3-equal-card rows.
- **Spatial Clarity:** Strict separation between imagery and typography — no text overlays on photos, no floating badges cluttering images.
- **Responsive Collapse:** Below `768px`, all multi-column grids gracefully collapse to a single balanced column with `44px` minimum tap targets and zero horizontal scroll.

## 6. Motion & Interaction
- **Tactile Restraint:** Smooth cubic-bezier easing (`cubic-bezier(0.22, 1, 0.36, 1)`) mimicking the gentle weight of linen fabric and paper.
- **Subtle Micro-Interactions:** Gentle image scale (`1.03`) inside overflow-hidden frames on hover, soft underline sweeps on navigation links, and smooth accordion height transitions.
- **Performance:** Exclusively GPU-accelerated `transform` and `opacity` animations; respects `prefers-reduced-motion`.

## 7. Anti-Patterns (Banned)
- No emojis anywhere in UI labels or headings.
- No pure black (`#000000`) or neon/AI purple-blue gradients.
- No clashing third-party brand color blocks (no bright Shopee orange `#EE4D2D`, Ruten yellow `#F39800`, or bright LINE green `#06C755` backgrounds).
- No generic 3-equal-column feature grids or centered template heroes.
- No filler text such as "往下認識我們 ↓" or "Scroll to explore".
- No text overlapping photographs.
