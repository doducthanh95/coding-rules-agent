---
name: app-design-pipeline
description: >-
  End-to-end 6-step App UI/UX Design Pipeline (Spec -> Dribbble Reference Selection ->
  Pixel-Sampled DESIGN.md with Component Anatomy Spec -> 8 Quality Gates & North Star Geometry Precedence ->
  High-Fidelity HTML/Stitch Prototype & 6-Point Visual Parity Gate -> Native Code Handoff & Live Simulator Verification).
  Use when designing or redesigning mobile/web app UI from functional specs, extracting styles
  from Dribbble shots/videos, or generating consistent multi-screen designs in HTML/SwiftUI/Google Stitch.
---

# App Design Pipeline (Spec → Dribbble → Component Anatomy → Prototype + Parity Gate → Native Code)

A repeatable workflow that transforms functional specifications and visual North Star references into pixel-faithful, zero-clutter UI designs without losing custom card silhouettes, button lighting, progress/gauge geometry, or surface depth, reinforced by the **Impeccable** craft floor (`impeccable` skill).

## Execution Modes (Check Project Root First!)
Before starting, check whether `DESIGN.md` already exists in the project root:
- **Mode A — First-Time Project Setup (Full 6 Steps):** `DESIGN.md` does **not** exist yet. Run Steps 1 → 2 → 3 → 4 → 5 → 6 to lock the project's visual identity, Component Anatomy, and prototype screens.
- **Mode B — Incremental Feature Fast Path (Skip Steps 2 & 3):** `DESIGN.md` **already exists** (with locked tokens, Component Anatomy, and `stitch_project_id` / `stitch_design_system` if using Stitch). **NEVER ask the user to pick a Dribbble link or design style again** (unless they explicitly ask to redesign). Go straight from **Step 1 (Screen Budget)** → **Step 4 (Quality Gates + North Star Geometry Precedence)** → **Step 5 (Prototype + 6-Point Visual Parity Gate)** → **Step 6 (Code Handoff + Live Screenshot Check)**.

---

## Step 1: Distill Functional Spec (`Spec → Screen Budget`)
- **Input:** Functional spec (`spec.md`, `UI_SPEC_REQUIREMENTS.md`, or user feature description).
- **Actions:**
  1. Classify screens into **Primary Tab Screens** (max 4–5 tabs) vs **Immersive / Modal Rooms** (hide bottom tab bar).
  2. For each screen, define **1 Hero Focal Block** (35–45% viewport) and move secondary breakdowns (multi-part explanations, long lists, settings) into **1-line summary chips** that open a Bottom Sheet (*Progressive Disclosure*).
  3. Replace raw technical specs with **short, realistic sample data** before prompting any UI tool.
- **Output:** `Screen Budget Sheet`.

---

## Step 2: Dribbble Trend Discovery & User Selection *(Human-in-the-loop)*
- **Actions:**
  1. Search `site:dribbble.com` for current UI/UX trends matching the app domain (`search_web`), or accept a direct Dribbble image/video URL or screenshot dropped by the user.
  2. Resolve redirect links (`curl -sI`) when presenting search options (**3–5 direct Dribbble shot URLs** with brief style descriptions).
  3. **Wait for the user** to pick 1 *North Star Reference* (link, screenshot, or `.mp4` motion clip).
- **Output:** 1 approved reference shot/video.

---

## Step 3: Pixel-Sampled Visual DNA & Component Anatomy → `DESIGN.md` & `PRODUCT.md`
> [!IMPORTANT]
> Never describe a Dribbble reference solely with generic adjectives ("frosted", "modern", "rounded") or a short color-only bullet list. When translating Image → Text, color hexes survive, while **geometry, stroke weight, surface rims, and custom sub-elements get lost** unless specified quantitatively.

- **Actions:**
  1. **Inspect & Quantitatively Sample the Reference:**
     - Download/read the reference image directly (`read_file`), or for `.mp4` videos extract 6 key frames with `ffmpeg` (`fps=6/$DUR`) and read each frame.
     - Run a quick Python `PIL` pixel-sampling script on the local image to extract **exact hex stops** for outer showcase/canvas gradients, card backgrounds, rim/border highlights, ink hierarchy, and chart/progress accents — never guess hexes by eye alone.
  2. **Ensure `PRODUCT.md` exists** at the project root (following `impeccable/reference/init.md`) with `## Platform` (`ios` | `android` | `adaptive` | `web`), `## Surface Mode` (`Operate` | `Persuade` | `Read`), target users, and hard product/copy constraints.
  3. **Write `DESIGN.md` with BOTH Visual Tokens AND Component Anatomy Spec** (plus `stitch_project_id` / `stitch_design_system` once created if using Stitch):
     - **Visual Tokens (Exact Sampled Stops):** Canvas gradient stops, card top/bottom gradients, rim/border color + width (`1px`/`1.5px`), semantic category accents, shadow color/blur/offset, and `tabular-nums` rules.
     - **Typography Scale:** Exact font family (e.g., `Plus Jakarta Sans` / `BE_VIETNAM_PRO` on web/Stitch → `SF Pro Rounded` / `SF Pro Display` + `.monospacedDigit()` on iOS), per-role px/pt sizes, weights, line-height, and letter-spacing.
     - **Component Anatomy Spec (Mandatory 5-Part Geometry Contract):**
       1. *Card Silhouette & Layering:* exact corner radii (`18–28pt`), notch/folder-tab geometry (`notchWidth`, `notchHeight`), stacked back-layers (`count`, horizontal/vertical step), white rim highlight vs backdrop blur vs soft pastel gradient.
       2. *Buttons & Controls:* shape (`Capsule`/`Circle`/squircle), exact height (`38–54pt`), gradient direction, top specular highlight (`inset 1px`), icon style (thin stroke `1.35–1.6px` vs 3D clay/glossy orb).
       3. *Progress Bars, Rings & Gauges:* track height (`24–34px` thick capsule vs `9–18px` ring/arc), `stroke-linecap: round`, open arc sweep angle (e.g., `204°` horseshoe), multi-tone split ratios, floating `%` badge/knob placement, diagonal hatch stroke & spacing.
       4. *Charts & Editorial Illustrations:* bar track radius/width/colors vs inner fill radius/colors, scrim fades (`0% → 94% → 100%`) behind overlay titles, character/spot artwork placement.
       5. *Anti-Hallucination Exclusions:* explicitly list generic UI chrome that is **NOT** in the reference (e.g., *"no web top app bar, no search bar, no flat 10px progress line, no status bar in showcase preview"*).
     - **Motion Identity (`motion-design`):** 1 Motion Personality, signature easing, and 3-tier duration palette + `@Environment(\.accessibilityReduceMotion)` compliance.
- **Output:** Project `DESIGN.md` & `PRODUCT.md`.

---

## Step 4: Enforce 8 Design Quality Gates & North Star Geometry Precedence
Combine `ui-ux-pro-max` (`--domain style` / `--domain color`), `mobile-design`, `stitch-ui-design`, and `impeccable/reference/craft-floor.md` + platform reference (`ios.md` / `android.md`) with these **8 non-negotiable gates**:
1. **North Star Geometry Precedence (Anti-Overwrite Rule):** `impeccable` Craft Floor governs **accessibility, touch targets, contrast, font floor, UI states, and copy** — it MUST **NEVER** override the approved Dribbble reference's signature geometry (e.g., never silently force a generic `Max 12pt Cap`, flatten `20–24pt` pastel/glass cards, strip folder-tab notches, or erase multi-layer glass/3D button speculars that define the North Star reference).
2. **Layout Refactor Rule:** Refactor the entire spatial layout to match the Dribbble reference — NEVER keep legacy stacked boxes and only recolor them.
3. **1 Hero / 1 Screen + Progressive Disclosure:** Collapse dense details into compact chips/sheets.
4. **Text Budget:** Card titles `<= 4` words; secondary lines `<= 1` line (`<= 45` chars).
5. **Single-Line & Zero-Truncation Buttons:** Every button label MUST be `1–3` words on **1 single line** (`white-space: nowrap`, `lineLimit(1)`), zero `...`. If 3 actions share a `390pt` row, side buttons MUST be `44×44pt` icon-only circles.
6. **Native Tab Bar:** Max 4–5 single-line labels (or 4 + 1 Center-FAB/Orb split); hide inside immersive task rooms.
7. **Touch, Contrast & Typography Floor:** `>= 44×44pt` (iOS) / `48×48dp` (Android) hit area, `>= 4.5:1` text contrast, `>= 11pt` font floor, Dynamic Type (`relativeTo:`), zero uppercase eyebrow/kicker pills above headings.
8. **Complete UI States & Accessibility:** Loading (skeleton), Error (clear message + `>= 44pt` Retry CTA), Empty state, and `@Environment(\.accessibilityReduceMotion)`.

---

## Step 5: High-Fidelity Prototype & Mandatory 6-Point Visual Parity Gate

> [!WARNING]
> **Stitch MCP Technical Limitation:** `generate_screen_from_text` and `edit_screens` in Stitch MCP are **text-only** (no image attachment parameter). Sending a short color-only `designMd` with `ROUND_TWELVE` and `GEMINI_3_5_FLASH_LITE` causes Stitch to lose custom card silhouettes, thick/hatched/knob progress bars, multi-tone gauges, and 3D button lighting.

Choose the right prototyping path based on reference complexity:

### Path 5A — Direct HTML/CSS/SVG Visual-Parity Prototype *(Recommended for custom geometry & rapid user approval)*
Use when the Dribbble reference contains custom geometry/materials (folder-tab notches, thick hatched/knob progress bars, multi-tone horseshoe gauges, editorial illustrations, custom glass/pastel rims):
1. Author a self-contained HTML/CSS/SVG showcase matching the exact `DESIGN.md` pixel tokens and Component Anatomy Spec (using crisp inline SVG for custom gauges, arcs, and illustrations, keeping `svg` class selectors scoped so small icons inside labels never collide with background gauge SVGs).
2. Render to PNG via headless Chrome (`--headless=new --window-size=1600,1120 --screenshot=...`).
3. Run the **6-Point Visual Parity Gate (Step 5.5)** via `read_file` against the Dribbble reference, fix any deviation, and open/present the HTML to the user for approval.

### Path 5B — Google Stitch (`Web Image-to-UI Seed` or `Full-Anatomy Stitch MCP`)
1. **Best Practice for >90% Stitch Fidelity:** Seed the first screen and Design System by dropping the Dribbble image directly on `stitch.withgoogle.com` (Image-to-UI), then manage and extend screens via Stitch MCP.
2. **When Generating Directly via Stitch MCP:**
   - **Never hardcode `roundness: "ROUND_TWELVE"`.** Match the reference (`ROUND_FULL` for `>= 20px` pill/soft-UI systems, `ROUND_TWELVE` for mid-rounded, `ROUND_EIGHT` for crisp technical UI).
   - **Use `modelId: "GEMINI_3_8_FLASH"`** (never downgrade to `GEMINI_3_5_FLASH_LITE` for custom geometry/SVG gauges).
   - Upload the **full `DESIGN.md` including Component Anatomy Spec & Anti-Hallucination Exclusions** via `upload_design_md` + `create_design_system_from_design_md` (or full `designMd` in `create_design_system`), then generate **sequentially** (1 screen at a time) with `generate_screen_from_text`.
   - Download rendered PNGs via `download_file(name: screenshot.name)` and run **Step 5.5**. Fix drift via `edit_screens` (and re-apply `apply_design_system` without the `assets/` prefix if needed).

### Step 5.5: Mandatory 6-Point Visual Parity Gate *(Before Sign-Off)*
Read the rendered preview PNG and the original Dribbble reference side-by-side via `read_file` and verify **all 6 checks**:
1. **Palette & Gradients:** Outer/screen washes, card gradients, and accent hues match sampled hexes.
2. **Card Silhouette & Zero Hallucinated Chrome:** Radii, notches, white rims, glass/pastel layers match; zero unrequested web app bars or legacy card-in-card clutter.
3. **Button & Icon Surface:** Pill/circle shapes, lighting/specular rims, and icon stroke weights match.
4. **Progress, Donut, Gauge & Bar Anatomy:** Track thickness, round endcaps, open arc angles (`e.g., 204°`), multi-tone splits, floating `%` knobs, and diagonal hatches are faithfully drawn.
5. **Typography Scale & Zero SVG/Text Defects:** Hierarchy proportions match; zero clipped text, `...` truncation, or overlapping SVG icons.
6. **Safe Area & Viewport Fit:** All screens fit cleanly without overflow.

*Any failed item blocks approval until fixed and re-verified on a fresh screenshot.*

---

## Step 6: Native Code Handoff & Live Simulator/Device Verification
1. **Centralize Tokens (`Util/`):** Extract all sampled colors, radii, typography sizes, and chart geometry into `<Feature>ThemeConstants` (`Util/` / `util/`) with clear doc comments — zero hardcoded magic numbers in UI views.
2. **Preserve App Architecture:** Keep `Domain/`, `Data/`, and `ViewModel/` logic untouched during UI handoffs. For rapid visual prototyping on iOS before touching the main `.xcodeproj`, compile a standalone SwiftUI demo target in a dedicated docs folder (outputting `.app` to scratch so git stays clean) with `UILaunchScreen` enabled.
3. **Apply Motion (`motion-design`):** Implement smooth transitions and chart animations gated by `@Environment(\.accessibilityReduceMotion)`.
4. **Live Visual Verification (Mandatory):**
   - **Native (`ios` / `android`):** Build and launch on Simulator (`xcrun simctl install` / `launch`) or device; wait adequately for cold launch (`>= 2–3s`) before capturing `xcrun simctl io booted screenshot` for **every screen**; inspect every PNG via `read_file` to confirm Dynamic Island / status bar / Home Indicator clearance, right-side-up arc orientation, and zero text clipping. Then run `/impeccable audit`, `/impeccable harden`, and `/impeccable polish` (**strictly respecting Gate 1: North Star Geometry Precedence**).
   - **Web:** Run `impeccable detect` / `/impeccable audit` + `/impeccable polish` and verify rendered screenshots across viewports.

---

## Lessons Learned & Hard Prohibitions (Anti-Drift Checklist)
To avoid repeating past visual-drift failures (e.g., StorageCleaner Dribbble-to-Stitch mismatch):
- **DO NOT** send a brief color-only summary to text-only Stitch MCP and expect custom geometry (folder notches, thick hatched/knob progress bars, curved gauge labels, 3D specular buttons) to survive.
- **DO NOT** hardcode `roundness: "ROUND_TWELVE"` or `modelId: "GEMINI_3_5_FLASH_LITE"` in `create_design_system` / `generate_screen_from_text`.
- **DO NOT** apply a generic `Max 12pt Cap` or `impeccable` minimalism pass that erases the approved Dribbble reference's signature radii, glass depth, or card silhouettes.
- **DO NOT** skip `read_file` visual inspection of generated HTML, Stitch PNGs, or Simulator screenshots (and always check SVG CSS selectors, arc sweep directions, and Dynamic Island clearance).

---

## Integration with Spec-Driven Development (`speckit`)
- **Placement:** Insert `app-design-pipeline` right between `review-spec` and `plan`:
  `specify → review-spec → [app-design-pipeline: DESIGN.md + Approved Prototype Screens] → plan → tasks → implement`
- **Why:** `plan` and `tasks` then reference both `spec.md` (business contract) and `DESIGN.md` + approved visual contracts, preventing UI rework during implementation.
- **Bundled Safety:** Do not mutate bundled `Spec/.specify/workflows/speckit/workflow.yml`; invoke this skill or add a separate custom `speckit.design` command.
