# Quy trình Phát triển Phần mềm Đầu-Cuối (E2E Engineering Playbook)

Tài liệu tổng hợp quy trình phát triển chuẩn đang áp dụng xuyên suốt trên **Flutter, Android và iOS**: từ tiếp nhận **Yêu cầu → Phân tích → Design → Code → Test & Phát hành**, kết hợp **Spec Kit**, **Codebase Knowledge Graph**, **App Design Pipeline**, **Clean Architecture 3 lớp**, **Opus / HoH Workflow** và kiểm thử thực chứng trên **Simulator + Thiết bị thật**.

```mermaid
flowchart LR
    R["1. Yêu cầu & Hiến chương<br/>(constitution + spec.md)"] --> A["2. Phân tích & Lập kế hoạch<br/>(clarify + graph + plan + tasks)"]
    A --> D["3. Thiết kế UI/UX & Prototype<br/>(Dribbble + Anatomy + 6-Point Gate)"]
    D --> C["4. Lập trình & Kiến trúc<br/>(Clean Arch 3 lớp + HoH)"]
    C --> T["5. Kiểm thử, Audit & Phát hành<br/>(Unit Test + Device + Compliance)"]
    T -- "Lỗi / Lệch Parity" --> A
```

---

## Giai đoạn 1: Yêu cầu & Hiến chương (Requirements & Constitution)

- **Công cụ / Lệnh:** `/speckit-constitution`, `/speckit-specify`
- **Đầu ra chính:** `.specify/memory/constitution.md` và `specs/<id>/spec.md`
- **Hoạt động cốt lõi:**
  1. **Khóa Hiến chương dự án (`constitution.md`):** Chốt các nguyên tắc bất biến ngay từ đầu (ví dụ: *Local-First & Privacy-First*, *Clean Architecture 3 lớp*, *No Hardcoded Magic Constants*, *Headless Unit Test Floor*, ranh giới AI hỗ trợ vs quyết định người dùng).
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

## Giai đoạn 3: Thiết kế UI/UX & Prototype (`app-design-pipeline`)

> **Hai chế độ thực thi:** **Mode A** (dự án mới chưa có `DESIGN.md`: chạy đủ 6 bước) và **Mode B Fast Path** (đã có `DESIGN.md`: bỏ qua bước chọn Dribbble, dùng lại hệ thống thiết kế đã khóa).

1. **Screen Budget (`Spec → Screen Budget`):** Phân loại màn Tab chính (tối đa 4–5 tab) vs màn Modal/Immersive; mỗi màn chỉ giữ **1 Hero Focal Block** (35–45% khung nhìn), đẩy chi tiết phụ vào chip 1 dòng hoặc Bottom Sheet (*Progressive Disclosure*).
2. **Chọn North Star Reference:** Tìm/nhận 1 ảnh hoặc video Dribbble chuẩn để khóa phong cách thị giác.
3. **Lấy mẫu pixel định lượng & Component Anatomy (`DESIGN.md` + `PRODUCT.md`):**
   - Dùng script Python (`PIL`) lấy **chính xác mã hex & gradient stops** từ ảnh gốc (không đoán bằng mắt).
   - Viết **Component Anatomy Spec 5 phần** trong `DESIGN.md`:
     1. *Card Silhouette & Layering:* bán kính bo góc (`18–28pt`), notch/tai thư mục, lớp kính xếp chồng, viền trắng `1px–1.5px`, shadow.
     2. *Buttons & Controls:* hình dáng (`Capsule`/`Circle`/squircle), chiều cao (`38–54pt`), hướng gradient, viền specular, độ dày nét icon.
     3. *Progress Bars, Rings & Gauges:* độ dày track, đầu bo tròn, góc mở cung tròn (ví dụ `204°`), tách đoạn đa màu, nút `%` nổi, sọc chéo hatch.
     4. *Charts & Editorial Illustrations:* bo góc cột, scrim chuyển sắc sau chữ overlay, vị trí minh họa.
     5. *Anti-Hallucination Exclusions:* ghi rõ những thành phần **cấm tự bịa thêm** (ví dụ: không tự thêm Top App Bar kiểu web hay Search Bar nếu ảnh mẫu không có).
4. **8 Cổng Chất lượng & Quyền Ưu tiên Hình học (`North Star Geometry Precedence`):**
   - `impeccable` Craft Floor chỉ khóa **tính năng & khả năng tiếp cận** (`>= 44×44pt` touch target, `>= 11pt` font floor, contrast `>= 4.5:1`, Dynamic Type, Reduce Motion, đầy đủ Loading/Error/Empty, cấm eyebrow kicker pill).
   - **Cấm tuyệt đối** dùng rule tối giản (như ép `Max 12pt Cap`) để xóa bo góc lớn, tai thư mục hay chiều sâu kính/3D của North Star Reference.
5. **Dựng Prototype (2 luồng):**
   - **Path 5A — HTML/CSS/SVG + Headless Chrome:** Dùng khi ảnh mẫu có hình học tùy biến/biểu đồ đặc thù; xuất PNG kiểm tra trước khi duyệt.
   - **Path 5B — Google Stitch:** Seed ảnh trực tiếp trên `stitch.withgoogle.com` để giữ hình học `>90%`, hoặc khi gọi Stitch MCP thuần text thì **không hardcode `ROUND_TWELVE`**, dùng `GEMINI_3_8_FLASH` và upload full `DESIGN.md` kèm Component Anatomy.
6. **Bước 5.5 — Cổng Đối chiếu Thị giác 6 Điểm (6-Point Visual Parity Gate):** Đọc song song ảnh render và ảnh Dribbble gốc bằng `read_file` trên 6 tiêu chí (*Palette, Card Silhouette & Zero Hallucinated Chrome, Button/Icon Surface, Progress/Gauge Anatomy, Typography & Zero SVG Overlap, Safe Area/Viewport Fit*). Lệch bất kỳ điểm nào bắt buộc sửa và render lại.
7. **Prototype Native Độc lập (tùy chọn):** Khi cần trải nghiệm cảm giác chạm thực tế trước khi đưa vào app chính, dựng target SwiftUI/Compose độc lập (lưu build ở thư mục tạm, không làm bẩn repo chính) và chạy thử trên Simulator/thiết bị thật.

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
  2. **Static Analysis & Build thật:** Chạy `swiftlint` / `dart analyze` / `ktlint` và `xcodebuild` / `flutter build`.
  3. **Kiểm thử Giao diện Thực tế (Simulator & Thiết bị thật):**
     - Cài đặt & chạy trực tiếp trên Simulator (`xcrun simctl install` / `launch`) và thiết bị vật lý (`xcrun devicectl device install app` / `process launch`).
     - Chụp màn hình từng màn (`xcrun simctl io booted screenshot`) sau khi đợi cold launch ổn định, đọc ảnh bằng `read_file` để xác minh: không đè Dynamic Island / Notch / Home Indicator, cung tròn biểu đồ đúng chiều, không cắt chữ `...`, Light/Dark Mode, Dynamic Type (AX1+) và `accessibilityReduceMotion`.
  4. **Impeccable Polish & App Store Compliance:** Chạy `/impeccable audit`, `/impeccable harden`, `/impeccable polish` (tôn trọng *North Star Geometry Precedence*) và rà soát qua `app-store-compliance` (`PrivacyInfo.xcprivacy`, Entitlements, Accessibility, Export Compliance, Metadata).

---

## Bảng Tổng hợp Cổng Nghiệm thu (Exit Gates)

| Giai đoạn | Công cụ / Skill chính | Đầu ra bắt buộc | Cổng nghiệm thu (Exit Gate) |
|---|---|---|---|
| **1. Yêu cầu** | `/speckit-constitution`, `/speckit-specify` | `constitution.md`, `spec.md` | User Stories, Edge Cases & ràng buộc bất biến rõ ràng |
| **2. Phân tích** | `/speckit-clarify`, `codebase-memory-mcp`, `/speckit-plan`, `/speckit-tasks` | `plan.md`, `data-model.md`, `contracts/`, `tasks.md` | `/speckit-analyze` & checklist nhất quán, không còn mơ hồ |
| **3. Design** | `app-design-pipeline`, `impeccable`, `motion-design` | `DESIGN.md` (kèm Component Anatomy), `PRODUCT.md`, Prototype HTML/Stitch/SwiftUI | **6-Point Visual Parity Gate** đạt `read_file` side-by-side |
| **4. Code** | `clean-arch-coding`, `opus-coding-workflow`, `hoh-workflow` | `Domain` + `Data` + `Presentation` + `DI` + `Util/<Feature>Constants` | Đúng ranh giới 3 lớp, không hardcode magic constant, đạt lint |
| **5. Test & Release** | `XCTest`/`flutter test`, `xcodebuild`, `simctl`/`devicectl`, `app-store-compliance` | Log test exit code `0`, ảnh Simulator/Device, bản cài thiết bị thật | Pass Unit Test + Build + Visual/Device Check + Compliance |

---

## Anti-Drift Checklist (Các lỗi thực tế cần tránh lặp lại)

- **Không** gửi mô tả ngắn chỉ có mã màu cho Stitch MCP thuần text rồi kỳ vọng giữ được tai thư mục, nút `%` nổi hay viền 3D.
- **Không** hardcode `roundness: "ROUND_TWELVE"` hay `modelId: "GEMINI_3_5_FLASH_LITE"` khi sinh UI qua Stitch MCP.
- **Không** để bước polish `impeccable` ép `Max 12pt Cap` làm mất hình học đặc trưng của thiết kế Dribbble đã duyệt.
- **Không** gán nhầm selector CSS `<svg>` rộng (khiến icon nhỏ bên trong bị phóng đại đè lên số liệu biểu đồ) và luôn kiểm tra chiều xoay cung tròn (`clockwise` trong SwiftUI).
- **Không** bỏ qua ảnh chụp màn hình thật khi nghiệm thu UI — phải kiểm tra độ hở Dynamic Island / Status Bar / Tab Bar trên từng màn.
