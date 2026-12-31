# Ghi chú phát hành bản fork cộng đồng tiếng Việt (`DeskDive_VI`)

Tài liệu này hướng dẫn cách xuất bản, xác minh và đóng góp ngược một cách an toàn cho bản fork cộng đồng tiếng Việt **không chính thức** dựa trên [`lymvista/DeskDive`](https://github.com/lymvista/DeskDive) phiên bản `v0.5.2` (nhánh `feat/vietnamese-ui`).

> **Tuyên bố rõ ràng:** Đây là bản fork cộng đồng **không chính thức**, không được bảo trợ hay xác nhận bởi `lymvista/DeskDive` hoặc `deskdive.dev`. Tệp thực thi chính thức của upstream chỉ nằm tại `https://github.com/lymvista/DeskDive/releases` và `https://deskdive.dev/`.

---

## 1. Đẩy mã nguồn lên bản fork GitHub

1. Đăng nhập GitHub và tạo bản fork từ `https://github.com/lymvista/DeskDive` về tài khoản của bạn (`https://github.com/<tai-khoan-github>/DeskDive`).
2. Cấu hình remote `origin` trỏ tới bản fork (giữ `upstream` trỏ tới kho gốc để tiện đồng bộ):

   ```sh
   git remote -v
   # Giữ nguyên upstream -> https://github.com/lymvista/DeskDive.git
   git remote add origin https://github.com/<tai-khoan-github>/DeskDive.git
   git push -u origin feat/vietnamese-ui
   ```

   Nếu `origin` đã tồn tại từ trước và cần đổi lại:

   ```sh
   git remote set-url origin https://github.com/<tai-khoan-github>/DeskDive.git
   git push -u origin feat/vietnamese-ui
   ```

3. Kiểm tra lại trạng thái nhánh trước khi gắn thẻ phát hành (tag):

   ```sh
   git status
   git log -n 5 --oneline
   ```

---

## 2. Đóng gói và tạo GitHub Release

Phát hành kèm đầy đủ 3 tệp sau trên trang Releases của bản fork (ví dụ tag `v0.5.2-vi.1`):

- `deskdive.exe`
- `deskdive-vi-v0.5.2-x86_64-pc-windows-msvc.zip`
- `SHA256SUMS`

### Tạo gói zip và tệp `SHA256SUMS` (Windows PowerShell)

```powershell
# Đảm bảo đang có bản build release sạch
cargo build --release

# Tạo thư mục tạm để đóng gói (nên kèm LICENSE-MIT, LICENSE-APACHE, NOTICE)
New-Item -ItemType Directory -Force -Path .\dist | Out-Null
Copy-Item .\target\release\deskdive.exe .\dist\deskdive.exe
Compress-Archive -Path .\target\release\deskdive.exe, .\LICENSE-MIT, .\LICENSE-APACHE, .\NOTICE `
  -DestinationPath .\dist\deskdive-vi-v0.5.2-x86_64-pc-windows-msvc.zip -Force

# Sinh mã băm SHA-256 chuẩn định dạng sha256sum
$files = @(
  ".\dist\deskdive.exe",
  ".\dist\deskdive-vi-v0.5.2-x86_64-pc-windows-msvc.zip"
)
$lines = foreach ($f in $files) {
  $h = (Get-FileHash -Path $f -Algorithm SHA256).Hash.ToLowerInvariant()
  $name = Split-Path -Path $f -Leaf
  "$h  $name"
}
$lines | Set-Content -Path .\dist\SHA256SUMS -Encoding ascii
```

### Lệnh xác minh cho người dùng cuối

```powershell
# Windows (PowerShell)
Get-FileHash .\deskdive.exe -Algorithm SHA256
Get-FileHash .\deskdive-vi-v0.5.2-x86_64-pc-windows-msvc.zip -Algorithm SHA256
Get-Content .\SHA256SUMS
```

```sh
# Linux / macOS / Git Bash
sha256sum -c SHA256SUMS
```

### Nội dung nên ghi rõ trong Release Notes

- Khẳng định đây là **bản fork cộng đồng tiếng Việt không chính thức** dựa trên `lymvista/DeskDive` `v0.5.2`.
- Nêu rõ `deskdive.exe` trên Windows **chưa có chữ ký số EV** (EV code-signing), khuyến khích kiểm tra `SHA256SUMS` hoặc tự biên dịch bằng `cargo build --release`.
- Nêu ngắn gọn phạm vi bản địa hóa (`Locale::Vi` cho HUD, Confirm, QuickPanel, Tray, TUI, Setup Wizard và thông điệp CLI/Doctor có khóa) và cam kết giữ nguyên tên công cụ MCP, cờ CLI, khóa cấu hình.
- Nêu cách kích hoạt: tự nhận diện `vi-*` / `LANG=vi_VN.UTF-8`, cờ `--locale vi`, hoặc `[ui] locale = "vi"`.
- Giữ liên kết ghi công tới `https://github.com/lymvista/DeskDive` và giấy phép kép `MIT OR Apache-2.0`.

---

## 3. Danh sách kiểm tra nếu gửi Pull Request ngược về `lymvista/DeskDive` (tùy chọn)

- [ ] Đồng bộ và rebase nhánh sạch trên `upstream/main` trước khi mở PR.
- [ ] Tách bạch rõ phạm vi thay đổi (hoặc mở riêng 1 PR cho `Locale::Vi` trong `src/` + `tests/` và 1 PR cho tài liệu `docs/i18n/README.vi.md` + dòng chuyển ngôn ngữ).
- [ ] Xác nhận không đổi tên các biến thể `MsgKey`, không thay đổi 9 ngôn ngữ gốc, không đụng chạm định danh giao thức/MCP/CLI/TOML.
- [ ] Không sửa lan man nội dung thân bài của `README.md` hay các bản dịch `README.*.md` khác ngoài dòng liên kết chuyển ngôn ngữ.
- [ ] Kiểm tra mọi chuỗi tiếng Việt không chứa ký tự cấm của bộ test và mọi placeholder `{...}` khớp 100% với bản tiếng Anh; bảng `lookup_ascii` chỉ dùng ký tự ASCII in được.
- [ ] Chạy đầy đủ bộ kiểm thử (`cargo test`) và ghi rõ kết quả kiểm thử trong mô tả PR.
- [ ] Loại bỏ các ghi chú chỉ dành riêng cho việc phát hành fork cá nhân (như liên kết tải ngoài upstream) nếu gửi `docs/i18n/README.vi.md` lên kho gốc.

---

## 4. Danh sách kiểm tra giấy phép và ghi công

- [ ] Giữ nguyên giấy phép kép **`MIT OR Apache-2.0`**.
- [ ] Giữ nguyên không chỉnh sửa các tệp: `LICENSE-MIT`, `LICENSE-APACHE`, `NOTICE`, và toàn bộ thư mục `THIRD_PARTY_LICENSES/`.
- [ ] Khi phát hành gói `.zip`, khuyến nghị đính kèm bản sao `LICENSE-MIT`, `LICENSE-APACHE` và `NOTICE` bên trong tệp nén.
- [ ] Ghi rõ nguồn gốc từ `lymvista/DeskDive` (`v0.5.2`) trong `README.vi.md`, `FORK_NOTES_VI.md` và mô tả GitHub Release.
- [ ] Ghi rõ bản fork là **không chính thức** và không mạo danh trang `deskdive.dev` hay kênh phát hành của `lymvista/DeskDive`.

---

## 5. Danh sách kiểm tra bảo mật & OPSEC

- [ ] Quét toàn bộ `git diff` trước khi push để đảm bảo **không** có: API key, token, mật khẩu, email cá nhân, tên riêng ngoài ý muốn hoặc đường dẫn tuyệt đối đến thư mục người dùng trên máy cục bộ.
- [ ] Không đưa tệp cấu hình cá nhân (`deskdive.toml`), nhật ký, ảnh chụp màn hình hay dữ liệu telemetry vào commit hoặc tệp nén Release.
- [ ] Minh bạch tình trạng tệp thực thi Windows **chưa ký EV** và hướng dẫn người dùng tự đối chiếu `SHA256SUMS`.
- [ ] Không hướng dẫn tải tệp từ `deskdive.org` (trang bên thứ ba không chính thức không liên kết với DeskDive).
- [ ] Nếu phát hiện lỗ hổng bảo mật trong mã nguồn gốc DeskDive, không đăng issue công khai mà báo riêng qua GitHub Security Advisories của `lymvista/DeskDive` theo [SECURITY.md](SECURITY.md).
