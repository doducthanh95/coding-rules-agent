# FIGMA UI DESIGN SYSTEM

> Template chuẩn cho **Gate 4 (`idea-to-app`)** khi khởi tạo Design System mới từ North Star Reference (Dribbble / Mobbin / Figma). Mọi thành phần phải gắn nhãn `[Extracted]` *(có trong ảnh mẫu)* hoặc `[Extrapolated]` *(suy diễn đồng bộ theo cùng Visual DNA)*.

## 1. Objective
Xây dựng Design System hoàn chỉnh, nhất quán, có khả năng tái sử dụng, mở rộng và chuyển đổi 1:1 sang code. Tuân thủ Apple HIG, Material Design hoặc chuẩn Web tùy nền tảng sản phẩm.

## 2. Design Foundations
- **Color:** Brand, Primary, Secondary, Neutral, Semantic (`Success`, `Warning`, `Danger`, `Info`) — đo hex bằng pixel-sampling từ ảnh mẫu.
- **Typography:** Font family (Text + Numeric `tabular-nums`), Size, Weight, Line Height, Tracking.
- **Spacing & Sizing:** Padding, Margin, Gap theo hệ `4pt/8pt`; Component Size; Touch Target (`>= 44pt` iOS / `>= 48dp` Android).
- **Shape, Border & Divider:** Corner Radii, Border Colors (`Hairline`, `Rim`, `Focus`, `Error`) & Stroke widths, Dividers (`Full`, `Inset`, `Dashed`).
- **Effects (Shadow & Elevation):** Shadow 3 cấp (`L1 Card`, `L2 Glow/CTA`, `L3 Modal`), Blur, Gradient, Opacity (zero harsh black/neon halos).
- **Layout & Theme:** Grid, Alignment, Safe Area, Responsive breakpoints, Light Mode & Dark Mode.
- **Icon & Image Rules:**
  - *Icon:* 1 thư viện thống nhất (`SF Symbols` / `Material Symbols` / `Lucide`), nét đồng đều (`1.5–2pt`), lưới `20/24pt`, cấm emoji thay icon, chỉ dùng màu ngữ nghĩa.
  - *Image:* Bo góc chuẩn (`12–16pt`), tỉ lệ (`16:9 / 1:1`), downsample trước khi decode, có Skeleton placeholder + fallback khi lỗi.

## 3. Design Tokens
Xây dựng hệ thống token 4 tầng (kèm file `design-tokens.json`):
- **Primitive Tokens** · **Semantic Tokens** · **Component Tokens** · **Brand Tokens**
- Dùng Figma Variables, Styles, Modes (Light/Dark) và Aliases. Không hardcode giá trị trong component.

## 4. Component Library *(Bắt buộc đủ 9/9 nhóm + States)*
Mỗi component phải nêu rõ: `[Extracted]` hoặc `[Extrapolated]`, Anatomy, Variants, Sizes, States (`Default`, `Pressed`, `Focused`, `Selected`, `Disabled`, `Loading`, `Error`, `Success`), Auto Layout, Accessibility.

1. **Actions:** Button (kèm `Loading` state), Icon Button, Link Button.
2. **Inputs:** Text Field (Default/Focus/Error), Search, Form, OTP.
3. **Selection:** Checkbox, Radio, Switch, Dropdown, Slider, Segmented Control.
4. **Navigation:** App Bar / Collapsible Header, Tab Bar, Bottom Navigation, Stepper.
5. **Data Display:** Card, List Row, Table, Badge, Chart / Radial Dial / Sparkline.
6. **Feedback & Loading *(Bắt buộc đủ 4 dạng Loading)*:**
   - `Spinner / Activity Indicator`
   - `Linear & Circular Progress`
   - `Skeleton Shimmer` (Card / List / Image)
   - `Full-Screen Blocking Loading` (backdrop + glow spinner + status text)
   - `Toast`, `Inline Alert` (Error / Warning / Success), `Empty State`, `Error + Retry`.
7. **Overlay:** `Popup` (đủ 3 trạng thái **Error / Success / Warning**), `Confirm Modal` (backdrop + Cancel/Confirm), `Bottom Sheet` (drag handle), `Tooltip`.
8. **Media:** Avatar, Image Thumbnail, Video/Audio Player, Carousel.
9. **Layout:** Container, Section Header, Divider (`Full` / `Inset` / `Dashed`), Sticky Footer CTA.

## 5. UI/UX Patterns
Authentication & Onboarding · Home & Dashboard · Navigation & User Flow · List/Grid/Detail · Search/Filter/Form · Settings & Profile · Permission & Confirmation · Loading/Empty/Error/Offline/Success · Payment, Subscription & Paywall.

## 6. Animation & Motion System
- **Animation Tokens:** Instant (`0ms`), Fast (`100–150ms`), Normal (`200–300ms`), Slow (`400–500ms`); Easing (`Linear`, `Ease In/Out`); Spring (`Damping`, `Stiffness`, `Bounce`).
- **Animation Patterns:** Micro-interaction (Tap/Press/Toggle) · Navigation (Push/Pop/Shared Element) · Overlay (Modal/Bottom Sheet/Popup) · Content (Fade/Slide/Expand) · Feedback (Spinner 900ms/rev, Skeleton Shimmer 1300ms, Success/Error) · Gesture (Swipe/Drag/Pull-to-Refresh) · Data (Animated Chart/Counter/Progress) · Decorative (Lottie/Rive/Particle).
- **Requirements:** Ghi rõ Trigger, Duration, Delay, Easing, Start/End State, Interrupt Behavior, Haptic Feedback, Reduce Motion, ưu tiên 60+ FPS, chỉ rõ phần cần code native.

## 7. Responsive & Accessibility
Multi-screen · Auto Layout (Fill/Hug/Constraints) · Light/Dark & Dynamic Type · WCAG 2.2 AA & Contrast · Touch Target (`44pt`/`48dp`) · Localization & LTR/RTL · Keyboard & Safe Area.

## 8. Figma File Structure
`00. Overview` · `01. Foundations` · `02. Design Tokens` · `03. Icons & Assets` · `04. Components` · `05. UI Patterns` · `06. Screen Templates` · `07. Animation & Motion` · `08. Screens & User Flows` · `09. Interactive Prototypes` · `10. Documentation & Developer Handoff` · `11. Changelog`.

## 9. Deliverables
- File `DESIGN_SYSTEM.md` (theo đủ 10 mục trên) + `design-tokens.json`.
- **1 ảnh `Design System Overview`** (HTML/CSS/SVG render hoặc Figma) tổng hợp đủ: màu sắc, typography, **9/9 nhóm component**, **4 dạng Loading**, **Popups (Error/Success/Warning) & Modal**, **Shadow/Border/Divider**, **Icon/Image rules**, **Animation**, và màn hình **Light + Dark Mode**.
- Nếu có Figma MCP + file đích: tạo Variables, Component Library, Prototypes; nếu thiếu quyền/file Figma thì báo rõ giới hạn.

## 10. Execution Rules & Coverage Gate
- Phân tích đặc thù sản phẩm trước khi thiết kế; tái sử dụng Design System hiện có ở Mode B.
- **Coverage Gate 9/9:** Cấm xác nhận hoàn thành nếu thiếu bất kỳ nhóm nào trong 9 nhóm Component, thiếu 4 dạng Loading, thiếu Popups (Error/Success/Warning), Modal, Shadow/Border/Divider, hoặc thiếu Icon/Image rules.
- Kiểm tra responsive, accessibility, Light/Dark & mọi UI state trên ảnh render thật (`read_file`).
