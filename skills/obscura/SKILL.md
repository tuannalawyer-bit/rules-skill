---
name: obscura
description: Vận hành Obscura portable (Rust/V8 headless browser, không cần Chromium) để cào dữ liệu tốc độ cao, chạy JS, chụp ảnh PNG, xuất PDF, hoặc mở endpoint CDP nhẹ cho Playwright trên Windows.
---

# Obscura (Portable Windows Headless Browser)

Kỹ năng này hướng dẫn sử dụng bản portable **`D:\Tool\AI\obscura\obscura.exe`** (không cần quyền Admin, không cần Chromium/Node.js) để thu thập dữ liệu tốc độ cao, tiết kiệm RAM và tự động hóa trình duyệt qua CDP/MCP.

> **Lưu ý cấu trúc portable:** Luôn giữ `obscura.exe`, `obscura-worker.exe` và toàn bộ các tệp `.dll` đi kèm nằm chung trong thư mục `"D:\Tool\AI\obscura\"`.

---

## 1. Quy tắc Phân tuyến Công cụ (Chọn đúng công cụ)

| Nhu cầu | Công cụ ưu tiên |
| :--- | :--- |
| Duyệt web tương tác trực quan, đăng nhập, debug UI/DOM | Subagent `browser` hoặc MCP `chrome-devtools` |
| Web app SPA phức tạp chỉ tương thích đầy đủ với Chromium thật | `web-scraping-headless` (Playwright + Chrome hệ thống) |
| **Cào dữ liệu hàng loạt (hàng chục–nghìn URL), nhẹ RAM, nhanh** | **`obscura`** (`scrape` / `fetch`) |
| **Chạy JS nhẹ, lấy text/HTML/screenshot nhanh hoặc endpoint CDP nhẹ** | **`obscura`** (`fetch` / `serve`) |

---

## 2. Các Lệnh PowerShell Thường Dùng

### A. Tải trang, chạy JavaScript & chụp ảnh màn hình
```powershell
$obscura = "D:\Tool\AI\obscura\obscura.exe"

# Lấy nội dung văn bản đã render JS
& $obscura fetch "https://example.com" --dump text

# Đánh giá biểu thức JavaScript
& $obscura fetch "https://example.com" --eval "document.title"

# Chụp ảnh màn hình PNG (tự chờ ổn định tối đa 5s nếu bỏ --wait)
& $obscura fetch "https://example.com" --screenshot "output\page.png"

# Cuộn xuống cuối trang rồi chụp ảnh
& $obscura fetch "https://example.com" --eval "window.scrollTo(0, document.documentElement.scrollHeight)" --screenshot "output\bottom.png"

# Chỉ định thời gian chờ cố định (--wait giây) và giới hạn điều hướng (--timeout giây)
& $obscura fetch "https://example.com" --wait 3 --timeout 20 --dump text

# Lấy phản hồi gốc (raw/binary, bỏ qua DOM/JS)
& $obscura fetch "https://example.com/file.json" --dump original
```

> **Kiểm thử localhost:** Obscura mặc định chặn IP nội bộ để chống SSRF. Khi cần truy cập `http://127.0.0.1:N`, bắt buộc truyền tường minh cờ `--allow-private-network`.

### B. Cào song song nhiều URL (`scrape`)
Dùng `scrape` khi thu thập nhiều trang cùng lúc mà không cần xuất ảnh PNG riêng cho từng URL (`obscura-worker.exe` phải nằm cùng thư mục).

### C. Mở Endpoint CDP cho Playwright (`.venv`)
```powershell
# Bắt buộc đặt token xác thực và chỉ bind về loopback 127.0.0.1
$env:OBSCURA_CDP_TOKEN = [guid]::NewGuid().ToString("N")
& "D:\Tool\AI\obscura\obscura.exe" serve --host 127.0.0.1 --port 9222
```

Kết nối từ Playwright Python trong `.venv`:
```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.connect_over_cdp("http://127.0.0.1:9222")
    page = browser.contexts[0].new_page()
    page.goto("https://example.com")
    print(page.title())
    browser.close()
```

### D. Chế độ MCP Server
- Chạy qua stdio: `"D:\Tool\AI\obscura\obscura.exe" mcp`
- Bản có rendering hỗ trợ công cụ `browser_screenshot` (PNG) và `browser_pdf` (PDF raster). Không hỗ trợ stream screencast qua MCP (hãy dùng CDP nếu cần `Page.startScreencast`).

---

## 3. Lưu ý An toàn & Giới hạn Kỹ thuật

- **Bảo mật CDP:** Luôn bind `127.0.0.1` và cấu hình `OBSCURA_CDP_TOKEN` khi chạy `serve`.
- **Tuân thủ chính sách:** Chỉ sử dụng cho thu thập dữ liệu và kiểm thử hợp pháp. Không sử dụng để vượt CAPTCHA, cơ chế xác thực/anti-bot trái phép, và không gửi dữ liệu nội bộ doanh nghiệp (đặc biệt SAP GUI) ra ngoài khi chưa có xác nhận.
- **Giới hạn so với Chromium thật:** Một số CSS hiếm, Service Worker, Web API mới, WebGL, media native hoặc PDF có thể khác biệt so với Chrome. PDF xuất ra hiện là dạng raster (chưa hỗ trợ chọn text/outline).
