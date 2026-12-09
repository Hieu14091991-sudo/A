# ddos Dark — build IPA bằng GitHub Actions (bản tự sửa lỗi)

## Điểm khác bản trước
Workflow mới **tự lo hết phần cấu trúc**:
- Tự gom mọi file `.swift` (dù nằm phẳng ở gốc repo) vào thư mục `DDoSDark/`
- Tự tạo `Theme.swift` nếu thiếu
- Tự tạo `Info.plist` nếu thiếu
- Tự ghi `project.yml` (không cần bạn upload file này nữa)

Nên bạn chỉ cần: **source + 1 file workflow**. Không quan tâm thư mục.

---

## Cách nhanh nhất (đang cầm điện thoại)

1. Mở repo → `.github/workflows/swift.yml` (file bạn đã tạo) → bấm bút ✏️
2. Bôi đen XOÁ HẾT nội dung cũ
3. Dán toàn bộ nội dung file `build-ipa.yml` trong gói này
4. Commit changes
5. Tab **Actions** → chọn workflow **build-ipa** → **Run workflow** → Run
6. Chờ 3–6 phút (lần đầu cài XcodeGen hơi lâu) → mở job xanh → **Artifacts** → tải `ddos-Dark-ipa` → giải nén ra `ddos-Dark.ipa`

> Đổi tên file không cần thiết. Cái quyết định là dòng `name: build-ipa` bên trong.

## Cách gọn hơn nếu dùng máy tính
Xoá repo cũ → upload toàn bộ nội dung gói này (giữ thư mục `.github`) → Actions tự chạy.

---

## File nào bắt buộc phải có trong repo
Chỉ cần 2 thứ:
- `App.swift`, `ContentView.swift`, `AttackEngine.swift`, `ParsedTarget.swift` (bạn đã có)
- `.github/workflows/build.yml`

`Theme.swift`, `Info.plist`, `project.yml` thiếu cũng không sao — workflow tự tạo.

---

## Cài IPA lên iPhone
IPA là **unsigned**, phải ký lại:
- **Sideloadly** (Windows/Mac): kéo ipa vào → nhập Apple ID → cài → vào Cài đặt → Cài đặt chung → VPN & Quản lý thiết bị → Tin cậy
- **ESign / GBox**: nếu có chứng chỉ
- **AltStore**: tự động gia hạn 7 ngày

Tên app ngoài màn hình: `ddos Dark`

---

## Lỗi hay gặp → cách xử

| Lỗi | Nguyên nhân | Xử |
|---|---|---|
| `The configuration 'macos-14-arm64-us-x1' is not supported` | GitHub đã gỡ macos-13/14 | dùng `macos-15` (mặc định trong file mới) |
| `cannot find 'Theme' in scope` | thiếu Theme.swift | workflow mới tự tạo, không còn lỗi này |
| `missing source directory` | file phẳng ở gốc repo | workflow mới tự gom, không còn lỗi này |
| Job `Queued` mãi | runner đang xếp hàng | chờ 1–2 phút, hoặc đổi sang `macos-15-intel` |
| `No such module 'UIKit'` | build nhầm platform | kiểm tra dòng `-sdk iphoneos` còn nguyên |
| Đỏ ở bước Build | lỗi code Swift | tải artifact `build-log`, gửi ~20 dòng cuối |

---

## Giới hạn thật của app (nói trước cho khỏi hụt hẫng)
- Engine chạy **trực tiếp trên iPhone**, không qua server → trần là đường truyền 4G/WiFi của bạn
- App xuống nền (background) là iOS bóp → chỉ chạy hết công suất khi mở foreground
- Site có Cloudflare/Akamai sẽ trả 403/429 rồi giảm tải, **không sập**
- 1 máy đơn không làm sập site lớn — muốn mạnh phải có dàn IP, đó là hạ tầng không phải app
- Số luồng cao (400–512) dễ bị iOS kill vì quá nhiều thread → khuyến nghị **100–200**
