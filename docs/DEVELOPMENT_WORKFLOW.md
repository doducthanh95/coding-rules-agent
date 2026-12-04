# Quy trình Phát triển Phần mềm Đầu-Cuối (E2E Engineering Playbook)

Tài liệu tổng hợp quy trình phát triển chuẩn áp dụng chung cho **mọi loại sản phẩm** trên **Mobile (iOS, Android, Flutter) và Web/SaaS**: từ tiếp nhận **Yêu cầu → Phân tích → Design & Design System → Code → Test & Phát hành**.

```mermaid
flowchart LR
    R["1. Yêu cầu & Hiến chương<br/>(constitution + spec.md)"] --> A["2. Phân tích & Lập kế hoạch<br/>(clarify + graph + plan + tasks)"]
    A --> D["3. Design & UI Design System<br/>(Reference ➔ Anatomy ➔ UI Kit ➔ Parity Gate)"]
    D --> C["4. Lập trình & Kiến trúc<br/>(Clean Arch 3 lớp + HoH)"]
    C --> T["5. Kiểm thử, Audit & Phát hành<br/>(Unit Test + Real Device/Web + Compliance)"]
    T -- "Lỗi / Lệch Parity" --> A
```

---

## Giai đoạn 1: Yêu cầu & Hiến chương (Requirements & Constitution)

- **Công cụ / Lệnh:** `/speckit-constitution`, `/speckit-specify`
- **Đầu ra chính:** `.specify/memory/constitution.md` và `specs/<id>/spec.md`
- **Hoạt động cốt lõi:**
  1. **Khóa Hiến chương dự án (`constitution.md`):** Chốt các nguyên tắc bất biến ngay từ đầu (kiến trúc, bảo mật/quyền riêng tư, *No Hardcoded Magic Constants*, chuẩn kiểm thử và giới hạn tài nguyên theo nền tảng).
  2. **Đặc tả yêu cầu (`spec.md`):** Chuyển mô tả tự nhiên thành User Stories, tiêu chí nghiệm thu đo đếm được, luồng biên (edge cases) và phạm vi không làm (out-of-scope) để làm hợp đồng nghiệp vụ duy nhất.

---

## Giai đoạn 2: Phân tích & Lập kế hoạch (Analysis & Spec-First Planning)

- **Công cụ / Lệnh:** `/speckit-clarify`, `codebase-memory-mcp`, `opus-coding-workflow`, `/speckit-plan`, `/speckit-tasks`, `/speckit-analyze`, `/speckit-checklist`
- **Đầu ra chính:** `spec.md` (đã làm rõ), `plan.md`, `research.md`, `data-model.md`, `contracts/`, `tasks.md`
- **Hoạt động cốt lõi:**
  1. **Chốt điểm mơ hồ (`/speckit-clarify`):** Hỏi tối đa 5 câu hỏi trọng tâm và ghi trực tiếp câu trả lời vào `spec.md` trước khi thiết kế kỹ thuật.
  2. **Khảo sát mã nguồn bằng Đồ thị Tri thức (`codebase-memory-mcp`):** Luôn ưu tiên truy vấn đồ thị trước khi dùng grep/glob thô:
     - `search_graph` → tìm class, function, route theo pattern.
     - `trace_path` → truy vết caller/callee và phạm vi ảnh hưởng.
     - `get_code_snippet` / `get_architecture` → đọc đúng khối mã liên quan.
  3. **Spec-First Inventory (`opus-coding-workflow`):** Kiểm kê file, symbol, singleton và trạng thái toàn cục trước khi sửa; chốt contract trước khi viết logic; chia việc thành các phase độc lập có thể kiểm chứng.
  4. **Lập kế hoạch & Kiểm tra chéo:** Sinh `plan.md` → `tasks.md` theo thứ tự phụ thuộc, sau đó chạy `/speckit-analyze` và `/speckit-checklist` để phát hiện mâu thuẫn giữa Spec ↔ Plan ↔ Tasks.

---

## Giai đoạn 3: Thiết kế UI/UX, UI Design System & Prototype (`app-design-pipeline`)

> **3 Chế độ thực thi (Execution Modes):**
> - **Mode A — New Visual Identity:** Dự án mới chưa có `DESIGN.md` → chạy đủ 7 bước để tạo bản sắc hình ảnh và **Project UI Design System**.
> - **Mode B — Incremental Fast Path:** Đã có `DESIGN.md` & **Project UI Design System** → bỏ qua bước chọn mẫu, phân tích lại và dựng lại UI Kit (chỉ mở rộng Design System nếu phát sinh component hoàn toàn mới).
> - **Mode C — Existing Design System / Figma Handoff:** Đã có Figma hoặc thư viện UI nội bộ → nạp thẳng tokens/components vào `DESIGN.md` + `PRODUCT.md`, kiểm chứng rồi chuyển sang Prototype/Handoff.

1. **Bước 1 — Screen Budget (`Spec → Screen Budget`):**
   - Phân loại theo **App Archetype & Form Factor**: kiểu điều hướng (*Bottom Tab/Dock* trên Mobile, *Rail/Split View* trên Tablet, *Sidebar/Top Nav* trên Web/Desktop, *Full-Screen Immersive*) và bố cục màn (*Dashboard/Overview*, *Catalog/Feed/List*, *Workspace/Chat/Editor*, *Linear Form/Checkout*).
   - Áp dụng *Progressive Disclosure* cho chi tiết phụ và thay dữ liệu kỹ thuật bằng dữ liệu mẫu ngắn gọn.
2. **Bước 2 — Chọn Visual Reference *(Human-in-the-loop)*:**
   - Nhận mẫu chuẩn từ người dùng (Dribbble shot/video, Mobbin, Behance, Figma, screenshot, Brand Deck) hoặc tìm 3–5 hướng phù hợp; nếu chưa có mẫu ngoài, đề xuất 2–3 hướng thẩm mỹ dựa trên `PRODUCT.md`. Chờ user duyệt **1 North Star Reference**.
3. **Bước 3 — Phân tích định lượng & 5 Trục Component Anatomy (`DESIGN.md` + `PRODUCT.md`):**
   - Lấy mẫu pixel định lượng (script Python `PIL`) trên ảnh/keyframe để đo chính xác mã màu, gradient stops và độ tương phản — tuyệt đối không đoán màu bằng mắt.
   - Ghi vào `DESIGN.md` theo **5 Trục Trừu tượng Phổ quát** (áp dụng cho mọi domain/style):
     1. *Color & Surface Physics:* Nền, tầng bề mặt (flat / elevated / glass / dark), phân cấp ink, màu semantic (`info / success / warning / danger`).
     2. *Typography & Density:* Bộ font + mapping theo nền tảng, thang chữ + `tabular-nums`, mật độ hiển thị (`compact / balanced / airy`).
     3. *Shape, Border & Elevation:* Hệ thống bo góc, kiểu viền, bóng đổ và hình thái đặc thù *(nếu có)*.
     4. *Core Interactive & Data Primitives:* Giải phẫu các component thực sự có trong app (Buttons/CTAs & states, Inputs/Filters, Cards/Rows, Navigation, Charts/Progress/Media, Icon & Illustration style).
     5. *Negative Constraints (Anti-Hallucination):* Danh sách thành phần mặc định của framework/AI **cấm tự bịa thêm** nếu thiết kế mẫu không có.
   - Kèm **Motion Identity (`motion-design`)**: Personality, easing/spring curves, 3-tier duration và xử lý reduce-motion.
4. **Bước 4 — Xây dựng Project UI Design System *(Từ phân tích mẫu → UI Kit tái sử dụng)*:**
   - **Design Tokens (`Theme/` / `Util/`):** Tập trung toàn bộ tokens màu, font, spacing, radius, border/shadow, motion constants — không hardcode hex hay magic number trong màn hình tính năng.
   - **Reusable Component Library (`Shared/UI/` / `design_system/components/`):** Code trước bộ component lõi của dự án (Surface/Card, Button variants + states, Inputs/Chips/Badges, Navigation Chrome, Data Viz/Progress và Standard Feedback States: Skeleton, Empty, Error + Retry).
   - **Design System Catalog / Styleguide Gate:** Render bảng UI Kit tổng hợp (HTML Catalog, Storybook, SwiftUI/Compose/Flutter Widget Preview), đối chiếu bằng mắt với ảnh mẫu (`read_file`) và **duyệt 1 lần** trước khi ghép thành màn hình hoàn chỉnh.
5. **Bước 5 — Mô hình Phân tầng Chất lượng 3 Cấp & No-Slop Guardrails:**
   - **Tầng 1 — Hard Floor & No-Slop (Bất biến trên mọi app):**
     - *Accessibility & Touch:* Hit target chuẩn OS (`>= 44×44pt` iOS / `48×48dp` Android), tương phản `>= 4.5:1` cả Light & Dark, cỡ chữ `>= 11pt` (mobile), Dynamic Type/Zoom, `accessibilityLabel`/`Value` trên nút icon & biểu đồ, Reduce Motion, CTA 1 dòng không cắt `...`.
     - *Surface Anti-Slop (`craft-floor`):* Cấm nested cards vô lý, vạch màu 1 bên cạnh trái, gradient text, halo phát sáng không offset, dùng emoji thay bộ icon (phải thống nhất SF/Material Symbols/SVG), biểu đồ trang trí rỗng, hoặc monospace làm màu mè.
     - *Color & Copy Discipline:* Khóa bảng màu icon/badge theo **4 vai trò ngữ nghĩa** (Brand / Success / Warning / Danger + Ink trung tính, cấm cầu vồng & màu hệ thống thô); UX copy thuần người dùng (cấm lộ tên model/codec/crypto/DB); cấm placeholder `"— / —"` khi `nil` và cấm eyebrow kicker pill viết hoa trên heading.
     - *Native Conformance & Surface Mode:* Không "ported from a website" trên native (giữ edge-swipe/predictive Back, dùng `LazyVStack`/`LazyColumn`, decode thumbnail ngoài main thread, xử lý keyboard/tablet); điều tiết độ tiết chế theo `Surface Mode` (`Operate` / `Read` ưu tiên rõ ràng ổn định).
   - **Tầng 2 — Committed Visual World (Ưu tiên Reference & Design System):** Hình học, bán kính bo góc, bề mặt và cá tính thị giác đã chốt trong `DESIGN.md` / Design System **không bao giờ bị ghi đè** bởi thói quen tối giản hay giới hạn bo góc mặc định.
   - **Tầng 3 — Default Craft Heuristics:** Chỉ áp dụng để bổ sung các trục mà Reference/Brand chưa quy định.
6. **Bước 6 — Prototype đa màn hình & Cổng Đối chiếu 6 Điểm (Tool-Agnostic):**
   - Dựng prototype trực tiếp trên **Design System của Bước 4** theo công cụ phù hợp: **Path 6A** (*HTML/CSS/SVG + Headless Browser* cho hình học/biểu đồ tùy biến), **Path 6B** (*Stitch Web Image-to-UI Seed* hoặc *Stitch MCP* với `roundness` động, model mạnh và full `DESIGN.md`), hoặc **Path 6C** (*Figma / Native Isolated Preview*).
   - **Bước 6.5 — 6-Point Visual Parity Gate:** So song song ảnh render với North Star Reference bằng `read_file` trên 6 tiêu chí (*Color & Surface Fidelity; Layout, Proportions & Negative Constraints; Controls, Icons & Illustrations; Data Viz & Custom Primitives; Typography Scale & Zero Defects; Viewport, Safe Area & Responsive Fit*).
7. **Bước 7 — Handoff Production & Kiểm chứng Sống:** Lắp ghép màn hình từ **Design System Bước 4** (giữ nguyên `Domain/`, `Data/`, `ViewModel/`), chạy kiểm tra trực quan trên thiết bị/trình duyệt thật trước khi chạy polish (`impeccable`) tôn trọng **Tầng 2**.

---

## Giai đoạn 4: Lập trình & Kiến trúc (`clean-arch-coding` + `opus-coding-workflow` + `hoh-workflow`)

- **Công cụ / Lệnh:** `/speckit-implement`, `/speckit-converge`, nạp đúng 1 platform reference (`flutter.md`, `android.md`, hoặc `ios.md`).
- **Quy chuẩn kiến trúc bất biến (`Presentation ➔ Domain ⬅ Data` + `DI`):**
  1. **Hard Boundary (`UseCase` vs `Presentation`):** Mọi business rule, validation, điều phối và ánh xạ lỗi nằm trong `UseCase` / `ErrorUseCase` trả về `Outcome` / `Result` tường minh. `Coordinator` / `ViewModel` chỉ giữ UI state, gửi 1 intent tới 1 `UseCase` và `switch(Outcome)`.
  2. **Tách lớp thuần khiết:** `Domain` thuần ngôn ngữ (không import UI hay 3rd-party SDK); `Data` chỉ làm transport và mapping 1-1 (`Pragmatic Single Model`); SDK thiết bị/UI chỉ nằm ở `Presentation`.
  3. **Kiểm soát độ phức tạp:** Hàm public `execute()` ~25–35 dòng như mục lục (tối đa 2 cấp `Orchestrator -> Atomic`), lồng `if/else` tối đa **2 cấp** (ưu tiên guard clause & flat `switch`), Single-Class View chia 4 `// MARK:` sections.
  4. **No Hardcoded Magic Constants (`Util/`):** Mọi ngưỡng, timeout, giới hạn, token UI, thông số biểu đồ đưa vào `<Feature>Constants` trong `Util/` (`util/`) kèm doc comment giải thích ý nghĩa, đơn vị và lý do.
  5. **Phân quyền 3 vai trò HoH (khi kích hoạt `HoH`):**
     - **Project Planner (`read-only`):** Khảo sát graph, chia Micro-Sprints, chốt Contract/Acceptance Criteria.
     - **Developer (`write/edit`):** Chỉ sửa đúng phạm vi Micro-Sprint, cấm tự tuyên bố xong.
     - **QA Tester & Reviewer (`verify-only`):** Chạy lệnh kiểm thử thật, rà regression; không sửa code sản phẩm. Nếu lỗi nghiêm trọng/regression → **Rollback** về checkpoint ổn định và quay lại Planner tìm nguyên nhân gốc.

---

## Giai đoạn 5: Kiểm thử, Đánh bóng & Phát hành (Test, Audit & Release)

- **Nguyên tắc Evidence-Based Verification (Zero Trust):** Chỉ công nhận **PASSED** khi có log chạy lệnh thật trả về exit code `0`. Thiếu bằng chứng thực thi mặc định coi là chưa đạt.
- **Chuỗi kiểm chứng bắt buộc:**
  1. **Headless Unit Tests:** Test toàn bộ `UseCase` bằng Fake Repository (`XCTest` / `flutter test` / `JUnit`).
  2. **Static Analysis & Build thật:** Chạy `swiftlint` / `dart analyze` / `ktlint` và `xcodebuild` / `flutter build` / web build.
  3. **Kiểm thử Giao diện Thực tế (Mobile & Web):**
     - **Mobile:** Cài đặt & chạy trên Simulator/Emulator và thiết bị thật (`simctl`, `devicectl`, `adb`), chụp màn hình từng màn sau khi đợi cold launch ổn định, kiểm tra system bars / notch / Home Indicator, orientation biểu đồ, Light/Dark Mode, Dynamic Type và Reduce Motion.
     - **Web:** Kiểm tra render thực tế trên desktop, tablet, mobile breakpoints.
  4. **Impeccable Polish & Store/Release Compliance:** Chạy `/impeccable audit`, `/impeccable harden`, `/impeccable polish` (tôn trọng **Tầng 2: Committed Visual World**) và kiểm tra tuân thủ phát hành (`app-store-compliance` đối với mobile store).

---

## Bảng Tổng hợp Cổng Nghiệm thu (Exit Gates)

| Giai đoạn | Công cụ / Skill chính | Đầu ra bắt buộc | Cổng nghiệm thu (Exit Gate) |
|---|---|---|---|
| **1. Yêu cầu** | `/speckit-constitution`, `/speckit-specify` | `constitution.md`, `spec.md` | User Stories, Edge Cases & ràng buộc bất biến rõ ràng |
| **2. Phân tích** | `/speckit-clarify`, `codebase-memory-mcp`, `/speckit-plan`, `/speckit-tasks` | `plan.md`, `data-model.md`, `contracts/`, `tasks.md` | `/speckit-analyze` & checklist nhất quán, không còn mơ hồ |
| **3. Design & UI System** | `app-design-pipeline`, `impeccable`, `motion-design` | `DESIGN.md` (5-Axis Anatomy), `PRODUCT.md`, **Project UI Design System**, Prototype | Styleguide approved + **6-Point Visual Parity Gate** đạt `read_file` |
| **4. Code** | `clean-arch-coding`, `opus-coding-workflow`, `hoh-workflow` | `Domain` + `Data` + `Presentation` (dùng UI Kit Bước 4) + `DI` + `Util/` | Đúng ranh giới 3 lớp, không magic constant, pass lint |
| **5. Test & Release** | Unit Test, Static Lint, `simctl`/`devicectl`/Browser, Compliance | Log test exit code `0`, ảnh render thật, bản cài thiết bị | Pass Unit Test + Build + Visual/Device Check + Compliance |

---

## Anti-Drift & No-Slop Checklist (Nguyên tắc Chống Lệch Phổ quát)

- **Không** code màn hình tính năng rời rạc trước khi trích xuất `DESIGN.md` và khóa **Project UI Design System** (Tokens + Component Kit).
- **Không** đoán màu bằng mắt hoặc gửi mô tả ngắn chỉ có màu cho AI UI generator thuần text — phải đo pixel và đặc tả đủ 5 trục Component Anatomy.
- **Không** hardcode bán kính bo góc hay model generator yếu khi sinh UI bằng AI tool.
- **Không** để các rule tối giản/craft mặc định ghi đè lên hình học, bo góc hay vật liệu bề mặt đã cam kết của North Star Reference.
- **Không** sinh UI slop: nested card lồng nhau, vạch màu 1 cạnh trái, icon cầu vồng/màu hệ thống thô, emoji thay icon, lộ jargon kỹ thuật lên UX copy, placeholder `"— / —"` khi `nil`, hay UI kiểu web ép vào native.
- **Không** duyệt Design System, Prototype hay bản Build khi chưa soi ảnh render thực tế cả **Light/Dark Mode & cỡ chữ lớn** bằng `read_file`.
