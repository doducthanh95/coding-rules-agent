---
name: idea-to-app
description: >-
  End-to-end orchestrator skill taking a product idea to a running mobile/desktop app on device
  (Market Validation -> Adversarial Spec Kit -> Architecture Decision Gate -> Dribbble & DESIGN.md Lock ->
  Clean Architecture Implementation -> Scoped Verification & Live Device Run). Enforces 5 Hard Gates to
  prevent yes-man specs, silent tech decisions, UI drift, lag/memory issues, and wasteful full-repo testing.
---

# Idea to App (End-to-End Product & Engineering Pipeline)

Orchestrates your existing skills (`agent-reach`, `speckit-*`, `app-design-pipeline`, `clean-arch-coding`, `opus-coding-workflow`) into a single gated pipeline from raw idea to a running, verified app on Simulator/device.

**Do NOT duplicate internal rules of sub-skills.** Invoke and follow each referenced skill at its stage while enforcing the **5 Hard Gates** below.

> **Interactive One-by-One Questioning Rule:** Whenever clarifying requirements or waiting for a decision (Gates 2–3), **never** dump a wall of multiple text questions at once. Ask **1 question per turn** using the interactive multiple-choice tool (`ask_question`) with the `(Recommended)` option first and built-in `Other` free-text input, so each answer shapes or skips the next question (fall back to plain text only if the host lacks interactive UI).

---

## Stage 0: Route by Entry Mode

- **Mode A — New App from Scratch:** Run Gates 1 → 2 → 3 → 4 → 5.
- **Mode B — New Feature on Existing App:** Audit existing codebase first (via `codebase-memory-mcp` or search) to reuse existing logic and avoid conflicts. Skip Gate 1 (unless validating a new market pivot). Run **Gate 2** (Adversarial Spec) → **Gate 3** (if new infra/package needed) → **Gate 4 Mode B** (`DESIGN.md` inheritance) → **Gate 5** (Scoped Build & Run).
- **Mode C — Bugfix / Small Change:** Skip Gates 1–4. Keep context minimal (inspect only affected symbols/files; do not load full spec/design docs). Go straight to `opus-coding-workflow` + **Gate 5 (Blast-Radius Scoped Testing)**.

---

## Gate 1: Market & Store Validation *(Optional for internal/Mode B)*

- If `agent-reach` is available, run quick social + App Store / Google Play checks to validate real user pain points and existing competitors.
- Summarize the **1–2 concrete competitive gaps** (pricing, platform gap like Android-missing, UX friction) before scoping features.

---

## Gate 2: Adversarial Spec Review (`Spec Kit`)

Draft `spec.md` (via `speckit-specify` / `speckit-clarify` if used), then **STOP and switch hats to Senior Mobile Architect + QA/Security Reviewer**. Stress-test the spec and **require** these 5 non-functional sections in `spec.md` before asking for approval:

1. **UX & Edge Cases:** Empty states, loading skeletons, retry/error states, offline fallback, one-handed reach, keyboard avoidance.
2. **Security & Privacy:** Secret/API key placement (NEVER hardcode client-side secrets), App Check / rate limiting, encrypted local storage (`Keychain` / `EncryptedSharedPreferences`), minimal permissions.
3. **UI Performance, Memory & Anti-Lag:**
   - Image resizing/compression before upload or decode (`memCacheWidth` / downsampling).
   - Lazy list rendering (`ListView.builder` / `LazyVStack`), no heavy work on UI thread.
   - Explicit lifecycle cleanup (`dispose()` for controllers, streams, camera/AR sessions).
   - Scoped state rebuilds (avoid top-level `setState` / full-screen rebuilds).
4. **Cost & Scale Guardrails:** Per-user API/storage cost estimate, hard daily/tier usage caps, and what breaks at 10x–100x users.
5. **Store Policy & Release Readiness:** Check platform guidelines upfront (no review gating, age/content rating aligned with ads/IAP, no dead/"Coming Soon" UI in release builds) and list any required external console setup separately.

---

## Gate 3: Architecture Decision Matrix *(No Silent Decisions)*

**HARD RULE:** Never silently pick foundational architecture on behalf of the user.

Whenever a feature requires choosing or changing any of:
- State Management, Local Database, Backend/Proxy, Auth, Media Storage, Offline Sync Strategy, Core 3rd-party SDKs, or Module/Package Boundaries

You MUST:
1. Present **2–3 viable options** in a compact comparison table (**Pros / Cons / Cost / Scalability**).
2. Recommend one, then **STOP and wait for the user's choice** (use `ask_question` when appropriate).
3. Record the approved choice in `spec.md` under `## Architecture Decisions (ADR)` before writing code.

---

## Gate 4: UI & Design System Lock (`app-design-pipeline` + Dribbble)

**HARD RULE:** Zero production UI code before visual direction is locked.

- **Reference Precedence & Theme Parity:** Anti-slop/craft rules lock accessibility, contrast, and UI states, but **never override** the signature geometry of the chosen North Star Reference. Verify every surface (including hero banners) across both Light and Dark modes.
- **If `DESIGN.md` does NOT exist (New App):**
  1. Run `app-design-pipeline` Steps 1–4: search `site:dribbble.com` (or accept user reference), present **3–5 distinct visual directions**, wait for user to pick **1 North Star Reference**.
  2. Sample tokens quantitatively (`PIL`) and author a complete Design System doc (`DESIGN_SYSTEM.md` + `design-tokens.json`) following `references/figma-design-system-template.md`. **Mandatory Extrapolation & 9/9 Coverage Gate:** tag every component `[Extracted]` or `[Extrapolated]`, cover all 9 component groups (including `Popups` Error/Success/Warning, `Confirm Modal`, `Bottom Sheet`, `4 Loading forms` including `Full-Screen Loading`, `Shadow L1–L3`, `Border Colors`, `Dividers`, `Icon & Image Rules`, and `Animation & Motion System`).
  3. Render and inspect **1 `Design System Overview` image** (all 9 groups + Light/Dark screens) before production implementation.
- **If `DESIGN.md` ALREADY exists (New Feature):**
  1. Read `DESIGN.md` & `PRODUCT.md` first and reuse **100% of existing tokens, typography, radii, and component primitives** (never invent ad-hoc card/button styles).
  2. If the new feature introduces a novel screen archetype not covered by `DESIGN.md` (e.g., AR Camera, Charts, Onboarding), **ask the user** to pick an additional Dribbble reference for that screen and update `DESIGN.md` before coding.

---

## Gate 5: Clean Implementation, Scoped Verification & Live Run

Follow `opus-coding-workflow` and `clean-arch-coding` (3-layer `Presentation` / `Domain` / `Data`, explicit `Result/Outcome`, constants in `Util/`).

- **Cohesion & UseCase Boundary:** Keep each UseCase/module single-responsibility; if it grows beyond ~150–200 lines or handles multiple independent concerns (e.g., preflight, deduplication, sync, cleanup), split it into smaller composable units.

### Blast-Radius Scoped Testing *(Anti-Token-Waste Protocol)*
**HARD RULE:** Never run the entire repo's test suite or read unrelated test files during routine feature/bug work.

1. **Scope First:** Identify affected files via `git diff --name-only` (or `codebase-memory-mcp` `trace_path` / `detect_changes` when indexed).
2. **Declare Blast Radius:** State in 1 line which feature/package files changed and which exact test paths cover them.
3. **Run Scoped Tests Only:**
   - **Feature/Package edit:** Run ONLY that feature/package's tests with compact output:
     - Flutter/Dart: `flutter test <feature_or_package_test_path> --reporter compact`
     - iOS/Xcode: `xcodebuild test ... -only-testing:<TestTarget>/<TestClass>`
   - **Shared/Core edit:** Run tests ONLY for features/packages that directly depend on the modified symbol.
   - **Full Regression Suite:** Run ONLY once right before final release/PR merge, or when explicitly requested by the user.

### Completion Gate (Must Run on Device/Simulator)
Do NOT mark the task complete until you have directly observed:
1. **Static Analysis & Runtime-Config Parity:** Static analysis passes cleanly (`dart analyze` / `xcodebuild build`). Any runtime permission, SDK, or monetization change is cross-checked against manifest/plist/entitlements/env configs.
2. **Scoped Tests & Spec/State Sync:** Scoped unit tests (especially UseCases) pass after the final edit. `git diff` matches `spec.md` acceptance criteria, and shared state updates are verified across dependent screens/tabs.
3. **Device Priority & Verification Honesty:** If a physical device is connected, build and run on it first (never silently fall back to a simulator). Distinguish **Build/Unit Test Pass** from **UI Interaction Verification** — never claim a UI flow is verified unless UI automation (`XCUITest` / `Maestro`) actually ran it, or explicitly provide a concise manual test checklist for the user.
4. **External & Git Hand-off:** List any required external console actions separately. If `git push` is blocked by sandbox/network restrictions, leave a clean local commit/rebase and hand off the exact push command.
