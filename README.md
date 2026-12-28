# Quy tắc & Kỹ năng tùy chỉnh cho ChatGPT/Codex và Google Antigravity

Repository này lưu trữ các nguyên tắc hoạt động dùng chung và 22 kỹ năng tùy chỉnh cho ChatGPT/Codex và Google Antigravity/Gemini, phục vụ các công việc tự động hóa, cào dữ liệu, xử lý ảnh, dựng phim, QA và chẩn đoán lỗi dữ liệu trên Windows.

---

## 1. Cấu trúc Kho lưu trữ

*   **`rules/general_rules.md`**: Bản nguyên tắc hoạt động toàn cục (chỉ code khi xác nhận, tương thích Tiếng Việt Telex, tự động sao lưu, kiểm thử QA tự động sửa lỗi, không yêu cầu quyền Admin, chạy ứng dụng portable khởi động < 2s).
*   **`projects/Dự án AI/development_log.csv`**: Tệp nhật ký phát triển ghi nhận lịch sử thay đổi phiên bản.
*   **`skills/`**: Danh sách 36 kỹ năng tùy chỉnh:
    *   **Nhóm năng suất & QA:**
        *   `ai-bug-triage`: Phân loại, gom cụm lỗi, đánh giá mức độ nghiêm trọng (P0-P3) và lập báo cáo lỗi (Bug Report) chi tiết chuẩn công nghiệp.
        *   `code-review-and-qa`: Rà soát mã nguồn và kiểm định chất lượng sản phẩm đa trục (Tính đúng đắn, bảo mật, xử lý lỗi biên và chất lượng kiểm thử).
        *   `context-and-spec-engineering`: Kỹ thuật đặc tả ràng buộc (Spec-Driven), quản lý ngữ cảnh (Context Engineering) và bảo toàn kiến trúc (Hyrum's Law, Chesterton's Fence) chắt lọc từ Addy Osmani Agent Skills & Superpowers.
        *   `diagnose`: Chẩn đoán lỗi phần mềm từng bước khoa học.
        *   `exploratory-testing`: Kiểm thử thăm dò sản phẩm (Exploratory Testing), rà soát hành vi bất thường, kịch bản phá bĩnh và phát hiện lỗi tiềm ẩn.
        *   `git-commit-helper`: Tự động hóa phân tích git diff, sinh commit Semantic, quản lý phiên bản SemVer và ghi nhật ký phát triển development_log.csv.
        *   `grill-me`: Phỏng vấn sâu chất vấn giải pháp để đồng bộ lên GitHub.
        *   `handoff`: Bàn giao ngữ cảnh phiên làm việc giữa các máy tính.
        *   `prototype`: Xây dựng nhanh phiên bản thô chạy thử (MVP) của phần mềm.
        *   `reasoning-critic-qa`: Phản biện giải pháp, phân tích rủi ro, kiểm thử (QA) và tự động sửa lỗi trong các ứng dụng di động & portable.
        *   `safe-rollout-and-migration`: Chiến lược phát hành an toàn (Feature Flags, Rollback), di trú dữ liệu/schema (Migration) và loại bỏ tính năng cũ (Deprecation) chắt lọc từ Addy Osmani Agent Skills.
        *   `skill-documenter`: Tự động quét thư mục skills/, đọc YAML frontmatter của từng kỹ năng và đồng bộ bảng danh sách kỹ năng vào tệp README.md chính.
    *   **Nhóm cào dữ liệu & Tự động hóa:**
        *   `agent-desktop`: Điều khiển và tự động hóa ứng dụng desktop (Windows, macOS, Linux) thông qua Accessibility Trees bằng CLI agent-desktop hoặc MCP Server. Hỗ trợ chụp cấu trúc UI dạng snapshot JSON, tương tác semantic refs (@ref), điền form, click, gõ phím, cuộn và quản lý cửa sổ mà không phụ thuộc tọa độ pixel hay mô hình thị giác.
        *   `cli-anything`: Điều khiển và tự động hóa phần mềm desktop, ứng dụng đồ họa và sáng tạo (Blender, GIMP, Inkscape, LibreOffice, Kdenlive, OBS, FreeCAD, Zotero,...) dưới dạng Agent-Native CLI qua CLI-Anything & CLI-Hub. Tự động tìm kiếm, cài đặt công cụ CLI wrapper, thực thi lệnh dạng JSON và quản lý workflow không phụ thuộc GUI.
        *   `graphify`: Quét mã nguồn, tài liệu và cấu hình dự án thành bản đồ tri thức (Knowledge Graph) bằng AST Tree-sitter cục bộ để AI hiểu kiến trúc nhanh và tiết kiệm token.
        *   `obscura`: Vận hành Obscura portable (Rust/V8 headless browser, không cần Chromium) để cào dữ liệu tốc độ cao, chạy JS, chụp ảnh PNG, xuất PDF, hoặc mở endpoint CDP nhẹ cho Playwright trên Windows.
        *   `sap-automation-win32`: Tự động hóa phần mềm SAP GUI & SAP Analysis trong Excel bằng win32com.client và openpyxl.
        *   `web-scraping-headless`: Duyệt web động và cào dữ liệu dạng portable, không yêu cầu quyền Admin bằng Playwright (chromium) và BeautifulSoup.
    *   **Nhóm xử lý đa phương tiện:**
        *   `ai-video-filmmaking`: Làm phim AI bằng API và biên tập video tự động bằng MoviePy & FFmpeg portable.
        *   `canvas-design`: Create beautiful visual art in .png and .pdf documents using design philosophy. You should use this skill when the user asks to create a poster, piece of art, design, or other static piece. Create original visual designs, never copying existing artists' work to avoid copyright violations.
        *   `frontend-slides`: Create stunning, animation-rich HTML presentations from scratch or by converting PowerPoint files. Use when the user wants to build a presentation, convert a PPT/PPTX to web, or create slides for a talk/pitch. Helps non-designers discover their aesthetic through visual exploration rather than abstract choices.
        *   `image-computer-vision`: Xử lý hình ảnh và nhận diện ký tự (OCR) bằng OpenCV, Pillow và EasyOCR không đòi hỏi quyền Admin.
        *   `lucian-uxui`: Thư viện 480 thành phần giao diện tương tác không phụ thuộc thư viện (Lucian UX/UI Prompt) chạy chế độ Hybrid Offline-Ready cho Antigravity, hỗ trợ tìm kiếm cục bộ tức thì, port sang React/Next/Vue/Svelte/Astro/HTML và ánh xạ token sang WinCommerce/Vịnh Ngọc.
        *   `premium-ui-assets`: Cung cấp thư viện mã CSS/HTML mẫu chuẩn premium (gradient, glassmorphism, dark mode, micro-animations, màu HSL) để thiết kế giao diện cao cấp.
        *   `shadcn`: Manages shadcn components and projects — adding, searching, fixing, debugging, styling, and composing UI, including chat interfaces. Provides project context, component docs, and usage examples. Applies when working with shadcn/ui, component registries, presets, --preset codes, or any project with a components.json file. Also triggers for "shadcn init", "create an app with --preset", "switch to --preset", and for building a design system or applying a DESIGN.md or brand spec to shadcn/ui, including with UI SDK (`--base ui-sdk`).
        *   `ui-animation`: Builds, reviews, and measures UI motion, including springs, gestures, scroll effects, curve fitting from recordings, and sparse interface sound. Use when asked to "add animation", "match this easing", "reverse engineer this motion", "add a click sound", or find animation opportunities.
        *   `ui-ux-pro-max`: Công cụ tra cứu Design Intelligence cục bộ (BM25 search cho bảng màu, typography, layout, chart, accessibility) được tối ưu để bổ trợ và không xung đột với các design system nội bộ.
        *   `unslop-anything`: Find and fix AI-generated, vibe-coded, or template-looking UI and UX in mobile apps, web apps, and websites. Mobile - SwiftUI, UIKit, Jetpack Compose, React Native, Expo, Flutter, Ionic, Capacitor, Angular Native, NativeScript. Web - React, Next.js, Vue, Nuxt, Svelte, Astro, Angular, plain HTML and CSS, Tailwind. Use when an app or site looks generic or AI-made, a mobile app feels like a website in a phone, or when asked to review, audit, critique, polish, unslop, or make screens feel native or designed. Commands - review, treat, style, scan, chart, follow-up. Styles - material-you, ios-native, monochrome, editorial.
        *   `web-asset-generator`: Generate web assets including favicons, app icons (PWA), and social media meta images (Open Graph) for Facebook, Twitter, WhatsApp, and LinkedIn. Use when users need icons, favicons, social sharing images, or Open Graph images from logos or text slogans. Handles image resizing, text-to-image generation, and provides proper HTML meta tags.
        *   `wincommerce-luminous-liquid-glass`: >-
    *   **Nhóm xử lý dữ liệu nâng cao:**
        *   `data-cleaning-and-formatting`: Chuẩn hóa định dạng, làm sạch dữ liệu thô và xử lý giá trị trống (Null/NaN) sử dụng pandas.
        *   `excel-report-generator`: Tạo báo cáo Excel cao cấp, tô màu có điều kiện (Conditional Formatting) và tạo biểu đồ bằng openpyxl.
        *   `ml-anomaly-detector`: Phát hiện bất thường đa biến bằng thuật toán học máy Isolation Forest và LOF sử dụng scikit-learn.
        *   `pdf-data-extractor`: Trích xuất dữ liệu bảng biểu từ tệp PDF dạng văn bản hoặc dạng scan ảnh.
        *   `statistical-anomaly-detector`: Phân tích bất thường đơn biến bằng thống kê Z-Score và IQR sử dụng pandas và numpy.
        *   `time-series-anomaly-detector`: Phát hiện bất thường theo chuỗi thời gian sử dụng Rolling Statistics và thư viện ADTK.

---

## 2. Hướng dẫn Đồng bộ ngược về máy tính mới (Windows)

Để đồng bộ và sử dụng toàn bộ các kỹ năng và quy tắc này trên một máy tính khác của bạn:

### Bước 1: Clone kho lưu trữ này về máy
Mở Terminal/PowerShell trên máy tính mới và chạy lệnh:
```powershell
git clone https://github.com/tuannalawyer-bit/rules-skill.git
cd rules-skill
```

### Bước 2: Đồng bộ nguyên tắc cho nền tảng đang dùng

#### ChatGPT/Codex

Đặt `AGENTS.md` tại thư mục gốc của repository cần làm việc. Nếu dự án đã có `AGENTS.md`, hãy hợp nhất nội dung thay vì ghi đè để giữ các quy ước riêng của dự án.

#### Google Antigravity/Gemini

Sao chép tệp `general_rules.md` vào thư mục cấu hình ẩn của Antigravity trên máy mới:
```powershell
# Tạo thư mục đích nếu chưa có
New-Item -ItemType Directory -Path "$HOME\.gemini\antigravity\knowledge\global_directives" -Force

# Sao chép tệp nguyên tắc
Copy-Item -Path "rules\general_rules.md" -Destination "$HOME\.gemini\antigravity\knowledge\global_directives\" -Force
```

### Bước 3: Đồng bộ các kỹ năng tùy chỉnh

Với Codex, sao chép các thư mục kỹ năng vào thư mục kỹ năng cá nhân `$HOME\.codex\skills`. Với Antigravity, sử dụng `$HOME\.gemini\config\skills` như dưới đây. Hãy kiểm duyệt nội dung trước khi cài và không ghi đè kỹ năng đã tùy chỉnh nếu chưa sao lưu.

```powershell
# Codex
New-Item -ItemType Directory -Path "$HOME\.codex\skills" -Force
Copy-Item -Path "skills\*" -Destination "$HOME\.codex\skills\" -Recurse -Force

# Antigravity/Gemini
# Tạo thư mục đích nếu chưa có
New-Item -ItemType Directory -Path "$HOME\.gemini\config\skills" -Force

# Sao chép toàn bộ các kỹ năng con
Copy-Item -Path "skills\*" -Destination "$HOME\.gemini\config\skills\" -Recurse -Force
```

Khởi động một phiên làm việc mới trên nền tảng tương ứng để hệ thống nạp lại nguyên tắc và nhận diện các kỹ năng.
