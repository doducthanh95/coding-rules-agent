---
name: app-design-pipeline
description: >-
  End-to-end 7-step universal App UI/UX Design Pipeline (Spec -> Visual Reference ->
  Pixel-Sampled Visual Analysis & 5-Axis Component Anatomy -> Project UI Design System ->
  3-Tier Quality Precedence -> Multi-Screen Prototype & 6-Point Visual Parity Gate ->
  Production Handoff & Live Verification). Works across Mobile (iOS, Android, Flutter) and Web/SaaS.
---

# App Design Pipeline (Spec → Reference Analysis → Project UI Design System → Prototype + Parity Gate → Production Code)

A universal, domain- and platform-agnostic workflow that turns functional specifications and any visual North Star reference into a **reusable Project UI Design System**, pixel-faithful prototypes, and production UI without losing signature geometry, material depth, or accessibility craft.

## Execution Modes (Check Project Root First!)
Before starting, check whether `DESIGN.md` and a Project UI Design System already exist in the repository:
- **Mode A — New Visual Identity (Full 7 Steps):** `DESIGN.md` does **not** exist yet. Run Steps 1 → 2 → 3 → 4 → 5 → 6 → 7 to establish the visual identity, build the Project UI Design System, and ship approved screens.
- **Mode B — Incremental Feature Fast Path (Skip Steps 2, 3 & 4):** `DESIGN.md` and the Project UI Design System **already exist**. **NEVER ask the user to pick a new reference or re-invent the style** (unless explicitly asked to redesign). Go straight from **Step 1 (Screen Budget)** → **Step 5 (3-Tier Quality Precedence)** → **Step 6 (Prototype using locked Design System + Parity Gate)** → **Step 7 (Handoff)**. Only extend Step 4 if a genuinely new UI primitive is required.
- **Mode C — Existing Design System / Figma Handoff:** The project already provides a Figma file or internal component library. Import its tokens and component specs into `DESIGN.md` + `PRODUCT.md` (Step 3), verify/audit tokens against the Project UI Design System (Step 4–5), and proceed to prototype/handoff (Steps 6–7).

---

## Step 1: Distill Functional Spec (`Spec → Screen Budget`)
- **Input:** Functional spec (`spec.md`, `UI_SPEC_REQUIREMENTS.md`, or user feature description).
- **Actions:**
  1. **Classify by App Archetype & Form Factor:**
     - *Navigation Pattern:* Mobile Bottom Tab / Floating Dock, Tablet Navigation Rail / Split View, Web/Desktop Sidebar / Top Nav, or Full-Screen Immersive Room (Onboarding, Camera, Map, Media Review).
     - *Layout Archetype:* Overview/Dashboard (1 primary focal block + Progressive Disclosure), Catalog/Feed/List (filters + scannable items), Workspace/Chat/Editor (central canvas), or Linear Form/Checkout (low-distraction flow).
  2. Apply **Progressive Disclosure**: move secondary breakdowns, dense metadata, and advanced settings out of primary cards into compact summary chips, expandable rows, or sheets/drawers.
  3. Replace technical placeholders with **short, realistic sample data** before prototyping.
- **Output:** `Screen Budget Sheet`.

---

## Step 2: Visual Reference Discovery & Selection *(Human-in-the-loop)*
- **Actions:**
  1. Accept a user-provided North Star Reference (Dribbble shot/video, Mobbin, Behance, Figma frame, screenshot, or Brand Deck), **or** search `site:dribbble.com` / curated inspirations matching the domain (`search_web`, resolving redirect URLs with `curl -sI`) and present **3–5 distinct visual directions**. If no external reference is used, propose **2–3 aesthetic directions** grounded in `PRODUCT.md`.
  2. **Wait for the user** to approve 1 *North Star Reference*.
- **Output:** 1 approved visual reference (image, `.mp4` clip, or brand spec).

---

## Step 3: Quantitative Reference Analysis & 5-Axis Component Anatomy → `DESIGN.md` & `PRODUCT.md`
> [!IMPORTANT]
> Never describe a visual reference solely with vague adjectives or a color-only list. When translating Image → Text, hex colors survive while **geometry, stroke weight, surface rims, density, and custom primitives** are lost unless measured and specified quantitatively.

- **Actions:**
  1. **Inspect & Measure Quantitatively:**
     - Read the reference image (`read_file`), or for `.mp4` clips extract 6 keyframes via `ffmpeg` (`fps=6/$DUR`) and inspect each frame.
     - Run a quick Python `PIL` pixel-sampling script on the local image to measure **exact hex stops** (canvas gradients, surface fills, borders/rims, ink hierarchy, semantic/chart accents) and verify contrast ratios — never guess colors by eye alone.
  2. **Ensure `PRODUCT.md` exists** at the project root (`impeccable/reference/init.md`) capturing `## Platform` (`ios` | `android` | `adaptive` | `web`), `## Surface Mode` (`Operate` | `Persuade` | `Read`), target audience, and product/copy constraints.
  3. **Author `DESIGN.md` around the 5 Universal Component Anatomy Axes:**
     1. **Color & Surface Physics:** Canvas base/gradients, surface elevation tiers (flat / elevated / frosted glass / dark), ink hierarchy, and a **Semantic Color Role Palette** (`brand_primary`, `success`, `warning`, `danger`, `neutral_chrome`) across Light and/or Dark themes as first-class appearances (no lazy color inversion, no rainbow icon palettes or raw un-themed OS colors).
     2. **Typography & Density:** Primary + numeric font families (with platform-native mappings such as Web/Google Fonts → `SF Pro`/`SF Mono` on iOS or `Roboto`/variable sans on Android), type scale (Display, Page Title, Section/Card Title, Body, Caption, `tabular-nums` reserved for data/metrics), line-height, tracking, and visual density (`compact` / `balanced` / `airy`).
     3. **Shape, Border & Elevation:** Corner radius system (sharp / subtle / soft / pill across outer containers, inner tiles, controls, badges), border/rim style (borderless / hairline / specular highlight), directional shadow model (soft blur + offset, zero neon/zero-offset halos), and any signature geometric silhouettes.
     4. **Core Interactive & Data Primitives:** Exact anatomy for every primitive present in the reference (Buttons/CTAs & states, Inputs/Search/Filters, Cards/List Rows, Navigation Chrome, Charts/Progress/Gauges/Media, unified Icon stroke weight via a single icon library, and Illustration style).
     5. **Negative Constraints (Anti-Hallucination List):** Explicitly list default framework or AI-generated chrome that does **not** belong in this product (e.g., extra top nav bars, search bars, decorative kickers, unrequested sidebars, or generic card-in-card nesting).
  4. **Motion Identity (`motion-design`):** Define 1 Motion Personality scaled to `PRODUCT.md`'s **Surface Mode** (`Operate` / `Read` favor precision and restraint; `Persuade` / `Experience` allow bolder expression), signature easing/spring curves, 3-tier duration scale (micro / transition / reveal), and OS reduce-motion handling.
- **Output:** `DESIGN.md` & `PRODUCT.md`.

---

## Step 4: Construct Project UI Design System *(Reference Analysis → Reusable UI Kit)*
> [!IMPORTANT]
> Never jump straight from `DESIGN.md` to coding ad-hoc feature screens with inline colors, fonts, and raw shapes. First distill Step 3's analysis into a single source-of-truth **Project UI Design System** so every screen and developer reuses identical tokens and components.

- **Actions:**
  1. **Design Tokens Layer (`Theme/` / `Util/`):**
     - Create centralized token containers (`<Project>Theme`, `<Project>Constants` / `design-tokens`) covering colors, semantic surfaces, typography scale, spacing scale, corner radii, borders/shadows, and motion durations — **zero hardcoded hexes or magic numbers** in feature screens.
     - Document units and rationale on key geometry/threshold constants.
  2. **Reusable Component Library (`Shared/UI/` / `design_system/components/`):**
     - Build the project's core UI kit matching Step 3's Anatomy Spec:
       - *Surface & Card Primitives* (primary cards, tiles, grouped rows, sheets/modals)
       - *Action & Input Primitives* (primary/secondary/icon/toggle buttons with pressed/disabled/loading states, text fields, segmented filters, chips, badges)
       - *Navigation Chrome* (tab bar / dock / sidebar / app bar adapted to platform)
       - *Data & Media Primitives* (progress indicators, charts/gauges, media thumbnails/overlays as required by the product)
       - *Standard Feedback States* (loading skeletons, empty state view, error banner/view with accessible retry CTA)
  3. **Design System Catalog / Styleguide Gate:**
     - Render a visual **Design System Styleguide** (self-contained HTML catalog, Storybook, SwiftUI Preview / Compose Preview / Flutter Widgetbook) displaying all color swatches, typography steps, and component states together.
     - Inspect the rendered catalog side-by-side against the North Star Reference (`read_file`) and get user approval **once** before assembling full feature screens.
- **Output:** Centralized Design Tokens + Reusable UI Kit + Approved Styleguide Preview.

---

## Step 5: Enforce 3-Tier Quality Precedence & No-Slop Guardrails
Combine `ui-ux-pro-max`, `mobile-design`, `stitch-ui-design`, and `impeccable` (`craft-floor.md` + platform guide, reading `craft-floor.md` immediately before editing UI) using strict **3-tier precedence** so accessibility, native discipline, and anti-slop craft never break while brand identity stays intact:

1. **Tier 1 — Hard Floor & No-Slop Guardrails (Non-Negotiable Across Every App):**
   - **Accessibility & Touch:** Platform hit targets (`>= 44×44pt` iOS / `>= 48×48dp` Android / accessible web targets), `>= 4.5:1` body contrast (Light & Dark), `>= 11pt` mobile font floor, Dynamic Type / zoom support, `accessibilityLabel` / `accessibilityValue` on icon-only controls & charts, OS Reduce Motion (`accessibilityReduceMotion` / `prefers-reduced-motion`), and single-line zero-truncation CTAs.
   - **Surface Anti-Slop (`craft-floor` Refuse List):** Zero unjustified nested cards, zero one-sided accent bars on rounded boxes, zero gradient text, zero zero-offset colored halos, zero emoji standing in for an icon library (use SF Symbols / Material Symbols / authored SVG uniformly), zero decorative placeholder sparklines/rings, and reserve monospace for code or `tabular-nums` data.
   - **Color & Copy Discipline:** Enforce the 4-role semantic icon/badge palette + neutral chrome (no rainbow lists or raw `.blue`/`.red`/`.green`); keep UX copy 100% consumer-friendly (zero internal tech jargon like model names, codecs, crypto, or DB terms) and render real Empty/Error states instead of lazy `"— / —"` nil placeholders or uppercase eyebrow kicker pills.
   - **Native Platform Conformance & Surface Mode:** Never ship "ported from a website" native screens (preserve system edge-swipe / predictive Back gestures, use virtualized lists `LazyVStack`/`LazyColumn`, decode thumbnails off main thread, handle keyboard/IME insets and tablet/landscape adaptivity), and scale visual restraint to `PRODUCT.md`'s **Surface Mode** (`Operate` / `Read` prioritize clarity over flashy effects).
2. **Tier 2 — Committed Visual World (North Star & Design System Precedence):**
   - Every visual decision locked in `DESIGN.md` and the Project UI Design System (radii, card silhouettes, glass/pastel/brutalist surfaces, custom chart geometry, button speculars) takes precedence over generic defaults. **Never** overwrite committed design geometry with arbitrary rules (e.g., generic `12pt` radius caps or flattening layered surfaces).
3. **Tier 3 — Default Craft Heuristics:**
   - Apply platform HIG / `impeccable` defaults only to axes that the North Star Reference or Brand Spec left unspecified.

---

## Step 6: Multi-Screen Prototype & Mandatory 6-Point Visual Parity Gate
Build prototypes **strictly from the Step 4 Design System tokens and primitives** using the tool best suited to the project:

- **Path 6A — HTML/CSS/SVG + Headless Browser *(Recommended for custom geometry, charts, or rapid interactive review)*:**
  - Author a self-contained HTML/CSS/SVG prototype backed by CSS custom properties from Step 4 (keeping inline SVG selectors scoped by class so small icon SVGs never inherit background chart rules).
  - Render screenshots via headless browser (`--headless=new --screenshot=...`) across target viewports.
- **Path 6B — AI UI Generator *(Google Stitch Web / Stitch MCP)*:**
  - *Best Fidelity:* Seed the first screen and Design System by dropping the reference image on `stitch.withgoogle.com` (Image-to-UI), then extend via Stitch MCP.
  - *When Calling Stitch MCP Directly (text-only):* **Never hardcode `roundness: "ROUND_TWELVE"`** — select `ROUND_EIGHT` / `ROUND_TWELVE` / `ROUND_FULL` to match Step 3; use `modelId: "GEMINI_3_8_FLASH"` (avoid `GEMINI_3_5_FLASH_LITE` for custom geometry); upload the **full `DESIGN.md` with 5-Axis Anatomy & Negative Constraints** via `upload_design_md` + `create_design_system_from_design_md` (or full `designMd` in `create_design_system`) and generate sequentially.
- **Path 6C — Native / Figma Prototype:**
  - Assemble screens directly in Figma or a lightweight isolated native preview target (keeping build outputs outside the main app target/git working tree) when validating touch feel early.

### Step 6.5: Mandatory 6-Point Visual Parity Gate *(Before Sign-Off)*
Inspect every rendered prototype screenshot side-by-side with the North Star Reference (`read_file`) and verify all 6 points:
1. **Color & Surface Fidelity:** Canvas gradients, surface tiers, borders/rims, and accents match sampled tokens.
2. **Layout, Proportions & Negative Constraints:** Spatial hierarchy matches; zero hallucinated bars or extraneous chrome.
3. **Controls, Icons & Illustrations:** Button surfaces, icon stroke weights, and spot artwork match the Design System.
4. **Data Viz & Custom Primitives:** Progress tracks, rings, arcs, bars, and custom geometry match exact angles, caps, and layering.
5. **Typography Scale & Zero Defects:** Type hierarchy matches; zero clipped text, `...` truncation, or overlapping SVG/layers.
6. **Viewport, Safe Area & Responsive Fit:** Fits target viewports cleanly (Web responsive breakpoints, Android system bars, iOS Notch / Dynamic Island / Home Indicator).

*Any failed point blocks approval until fixed and re-verified on a fresh render.*

---

## Step 7: Production Code Handoff & Live Verification
1. **Compose from Design System:** Implement feature UI views strictly using the tokens and components from **Step 4**, keeping `Domain/`, `Data/`, and `ViewModel/`/`Coordinator` business logic untouched.
2. **Apply Motion (`motion-design`):** Wire transitions and micro-interactions from `DESIGN.md`, gated by OS reduce-motion settings.
3. **Live Visual & Craft Verification:**
   - **Native (`ios` / `android` / `flutter`):** Build, install, and launch on Simulator/Emulator or physical device (`xcrun simctl`, `xcrun devicectl`, `adb`). Wait for cold launch settle, capture screenshots for **every screen** across **both Light & Dark Mode** (e.g., `xcrun simctl ui <udid> appearance dark`) and **Large Dynamic Type / Font Scale** (`AX1+`), and inspect via `read_file` (checking system bar/notch clearance, chart orientation, zero clipping, and VoiceOver/TalkBack labels). Then run `/impeccable audit`, `/impeccable harden`, and `/impeccable polish` (**respecting Tier 2: Committed Visual World**).
   - **Web:** Run `impeccable detect` / `/impeccable audit` + `/impeccable polish` and verify rendered screenshots across desktop, tablet, and mobile breakpoints (plus Light/Dark & `prefers-reduced-motion`).

---

## Universal Anti-Drift Checklist (Hard Prohibitions)
- **DO NOT** build feature screens before extracting `DESIGN.md` and locking the **Project UI Design System (Step 4)**.
- **DO NOT** guess hex colors by eye or summarize a visual reference with colors alone — measure tokens and specify all 5 Anatomy Axes.
- **DO NOT** hardcode `roundness: "ROUND_TWELVE"` or weak/lite generator models when using text-only AI UI tools on custom designs.
- **DO NOT** let generic craft caps or framework defaults silently strip away the committed visual world's radii, silhouettes, or depth.
- **DO NOT** ship AI UI slop: nested card clutter, one-sided accent bars, rainbow/raw system colors, emoji icons, tech jargon in UX copy, `"— / —"` nil placeholders, or web-ported controls on native screens.
- **DO NOT** sign off any Design System catalog, prototype, or native build without inspecting real Light/Dark & scaled-font screenshots via `read_file`.

---

## Integration with Spec-Driven Development (`speckit`)
- **Placement:** Insert `app-design-pipeline` right between `review-spec` and `plan`:
  `specify → review-spec → [app-design-pipeline: DESIGN.md + Project UI Design System + Approved Prototypes] → plan → tasks → implement`
- **Why:** `plan` and `tasks` then reference `spec.md` (business contract), `DESIGN.md`, and the Project UI Design System (visual contract), eliminating UI rework during implementation.
- **Bundled Safety:** Do not mutate bundled `Spec/.specify/workflows/speckit/workflow.yml`; invoke this skill or add a separate custom `speckit.design` command.
