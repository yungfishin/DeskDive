---
name: deskdive
description: Công cụ điều khiển máy tính gốc (native) bằng Rust cho mọi mô hình AI hoặc coding agent trên Linux, macOS và Windows. Một tệp thực thi duy nhất dưới 25 MiB, tự tạm dừng khi có thao tác vật lý, hộp thoại Confirm cục bộ và hỗ trợ stdio MCP.
---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/deskdive-logo-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="../../assets/deskdive-logo-light.png">
  <img alt="DeskDive" src="../../assets/deskdive-logo-light.png" width="260">
</picture>

<p><strong>Trang bị mắt và tay điều khiển máy tính gốc cho mọi mô hình AI hoặc coding agent chỉ với một tệp thực thi Rust dưới 25 MiB.</strong></p>

<p><a href="../../README.md">English</a> | <a href="../../README.zh-CN.md">简体中文</a> | <a href="README.de.md">Deutsch</a> | <a href="README.ja.md">日本語</a> | <a href="README.ko.md">한국어</a> | <a href="README.es.md">Español</a> | <a href="README.pt-BR.md">Português</a> | <a href="README.ru.md">Русский</a> | <strong>Tiếng Việt</strong></p>

<p>
  <a href="https://github.com/lymvista/DeskDive/stargazers"><img alt="GitHub Stars" src="https://img.shields.io/github/stars/lymvista/DeskDive?style=flat-square&amp;color=D94E28"></a>
  <a href="https://github.com/lymvista/DeskDive/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/lymvista/DeskDive/actions/workflows/ci.yml/badge.svg"></a>
  <a href="../../LICENSE-MIT"><img alt="MIT / Apache-2.0" src="https://img.shields.io/badge/MIT%20%2F%20Apache--2.0-111214?style=flat-square"></a>
  <a href="https://deskdive.dev/"><img alt="Linux · macOS · Windows" src="https://img.shields.io/badge/Linux%20%C2%B7%20macOS%20%C2%B7%20Windows-262B36?style=flat-square"></a>
  <a href="https://deskdive.dev/"><img alt="deskdive.dev" src="https://img.shields.io/badge/deskdive.dev-D94E28?style=flat-square"></a>
</p>

<img alt="DeskDive điều khiển Google Chrome và Excalidraw với chế độ loại trừ HUD khỏi ảnh chụp, hộp thoại Confirm cục bộ và nút dừng tức thì" src="../../assets/deskdive-demo.gif" width="880">

<sub>Chạy thực tế trên desktop: lớp phủ HUD nổi được ẩn khỏi ảnh chụp màn hình, các thao tác rủi ro sẽ dừng chờ hộp thoại Confirm cục bộ và nút Dừng phản hồi trong khoảng ~11 ms.</sub>

</div>

> **Lưu ý về bản fork cộng đồng tiếng Việt không chính thức**
>
> Tài liệu này thuộc bản fork cộng đồng tiếng Việt **không chính thức** (nhánh `feat/vietnamese-ui`), được xây dựng dựa trên [`lymvista/DeskDive`](https://github.com/lymvista/DeskDive) phiên bản `v0.5.2` theo giấy phép kép `MIT OR Apache-2.0`. Đây **không** phải bản phát hành chính thức từ upstream `lymvista/DeskDive` hay `deskdive.dev`.
>
> - **Phạm vi Việt hóa (`Locale::Vi`):** Lớp phủ HUD, hộp thoại xác nhận `Confirm`, QuickPanel, biểu tượng khay hệ thống (Tray), giao diện TUI, trình hướng dẫn thiết lập (Setup Wizard) và các thông điệp CLI/Doctor có khóa bản địa hóa.
> - **Phạm vi giữ nguyên:** Tên và lược đồ công cụ MCP, cờ dòng lệnh (CLI flags), khóa cấu hình TOML, đầu ra máy đọc `--json` và các định danh giao thức đều giữ nguyên để bảo đảm tương thích ngược 100% với upstream.
> - Xem hướng dẫn phát hành fork, kiểm tra mã băm và gửi PR ngược về upstream tại [FORK_NOTES_VI.md](../../FORK_NOTES_VI.md).

- **Quyền kiểm soát luôn thuộc về bạn.** Di chuyển chuột hoặc nhấn phím vật lý sẽ tạm dừng tự động hóa và nhả các phím đang giữ. Thao tác rủi ro cao sẽ dừng lại ở hộp thoại `Confirm` cục bộ mà công cụ MCP không thể tự bấm hoặc bỏ qua.
- **Tốc độ native, không cồng kềnh trình duyệt.** Một tệp thực thi Rust được tinh gọn dưới `25 MiB` giao tiếp trực tiếp với hệ điều hành qua lớp phủ bấm xuyên, không cần Electron và không bắt buộc GPU.
- **Gắn thẳng vào quy trình sẵn có.** Kết nối 6 coding agent qua stdio MCP, mở các agent CLI đã cài từ DeskDive hoặc chạy ngoại tuyến hoàn toàn với `Ollama` cục bộ.

---

## Bắt đầu nhanh

### Sử dụng tiếng Việt trong bản fork này

Bạn có thể bật tiếng Việt theo một trong ba cách:

1. **Tự động nhận diện từ hệ điều hành:** DeskDive tự chọn `Locale::Vi` khi hệ thống dùng mã vùng tiếng Việt (ví dụ `vi-VN` trên Windows hoặc biến môi trường `LANG=vi_VN.UTF-8` trên Linux/macOS).
2. **Truyền cờ dòng lệnh cho từng lần chạy:**

   ```sh
   deskdive ui --locale vi
   deskdive run --locale vi
   ```

3. **Đặt cố định trong tệp cấu hình (`deskdive.toml`):**

   ```toml
   [ui]
   locale = "vi"
   ```

> **Lưu ý:** Trên Windows, các bản dựng của bản fork này **chưa có chữ ký số EV (EV code-signing)**. Hãy luôn tự kiểm tra mã băm `SHA256SUMS` hoặc tự biên dịch từ mã nguồn trước khi chạy.

### Biên dịch từ mã nguồn (khuyến nghị cho bản fork)

Yêu cầu Rust `1.89+` (trên Linux, thêm `--features wayland` nếu cần hỗ trợ Wayland):

```sh
git clone -b feat/vietnamese-ui https://github.com/<tai-khoan-github>/DeskDive.git
cd DeskDive
cargo build --release
```

Tệp thực thi sau khi biên dịch nằm tại `target/release/deskdive` (hoặc `target\release\deskdive.exe` trên Windows).

### Kiểm tra mã băm `SHA256SUMS`

Nếu bạn tải bản dựng cộng đồng từ trang GitHub Releases của fork (`deskdive.exe`, `deskdive-vi-v0.5.2-x86_64-pc-windows-msvc.zip` và `SHA256SUMS`), hãy đối chiếu SHA-256 trước khi chạy:

```powershell
# Windows (PowerShell)
Get-FileHash .\deskdive-vi-v0.5.2-x86_64-pc-windows-msvc.zip -Algorithm SHA256
Get-Content .\SHA256SUMS
```

```sh
# Linux / macOS / Git Bash
sha256sum -c SHA256SUMS
```

### Thiết lập cùng coding agent (khuyến nghị cho upstream)

Dán câu lệnh sau vào Claude Code, Codex, OpenCode, Cursor, Antigravity hoặc GitHub Copilot CLI (hoặc chạy `npx skills add lymvista/DeskDive` để dùng bản upstream chính thức):

```text
Read https://raw.githubusercontent.com/lymvista/DeskDive/main/skills/deskdive/SKILL.md and set up DeskDive for me. Install the binary, run `deskdive self-check` and `deskdive doctor --json`, and register it with `deskdive connect <claude-code|codex|opencode|cursor|antigravity|github-copilot>` without changing existing providers or environment variables.
```

#### Một số yêu cầu mẫu cho agent

- "Xem tab trình duyệt đang mở, kiểm tra vì sao thanh bên bị đè trên màn hình hẹp rồi sửa CSS."
- "Mở hộp thoại cài đặt của ứng dụng cục bộ, đi qua quy trình xuất dữ liệu và báo lại các nút bị lỗi."
- "Dùng chế độ Guide để đánh dấu vị trí cấu hình proxy mà không bấm bất kỳ thứ gì."
- "Theo dõi cửa sổ terminal đang chạy build và báo cho tôi ngay khi xong hoặc gặp lỗi."

### Cài đặt trực tiếp bản upstream và kiểm tra (không cần API key)

```sh
# Linux hoặc macOS (bản phát hành upstream cho Linux có sẵn hỗ trợ Wayland)
curl -fsSL https://deskdive.dev/install.sh | sh
# Từ mã nguồn upstream (v0.5.2, Rust 1.89+; trên Linux thêm --features wayland)
cargo install --locked --git https://github.com/lymvista/DeskDive
```

```powershell
# Windows (PowerShell) - bản upstream chính thức (chưa bao gồm nhánh fork tiếng Việt)
irm https://deskdive.dev/install.ps1 | iex
```

Kiểm tra độ sẵn sàng trước khi thêm bất kỳ API key nào (lưu ý `self-check` hoàn toàn ngoại tuyến; `doctor` sẽ thăm dò các endpoint đã cấu hình):

```sh
deskdive self-check
deskdive doctor --json
```

<details>
<summary>Các gói lưu trữ upstream v0.5.1, kiểm tra SHA256SUMS và lưu ý chạy lần đầu theo hệ điều hành</summary>

Các liên kết bên dưới là **gói phát hành chính thức của upstream `lymvista/DeskDive` `v0.5.1`** (không phải gói của bản fork tiếng Việt):

| Nền tảng | Gói lưu trữ (`SHA256SUMS` đi kèm) | Target triple |
| --- | --- | --- |
| Windows x64 | [`deskdive-x86_64-pc-windows-msvc.zip`](https://github.com/lymvista/DeskDive/releases/download/v0.5.1/deskdive-x86_64-pc-windows-msvc.zip) | `x86_64-pc-windows-msvc` |
| macOS Apple Silicon | [`deskdive-aarch64-apple-darwin.tar.gz`](https://github.com/lymvista/DeskDive/releases/download/v0.5.1/deskdive-aarch64-apple-darwin.tar.gz) | `aarch64-apple-darwin` |
| macOS Intel | [`deskdive-x86_64-apple-darwin.tar.gz`](https://github.com/lymvista/DeskDive/releases/download/v0.5.1/deskdive-x86_64-apple-darwin.tar.gz) | `x86_64-apple-darwin` |
| Linux x86_64 | [`deskdive-x86_64-unknown-linux-gnu.tar.gz`](https://github.com/lymvista/DeskDive/releases/download/v0.5.1/deskdive-x86_64-unknown-linux-gnu.tar.gz) | `x86_64-unknown-linux-gnu` |
| Linux ARM64 | [`deskdive-aarch64-unknown-linux-gnu.tar.gz`](https://github.com/lymvista/DeskDive/releases/download/v0.5.1/deskdive-aarch64-unknown-linux-gnu.tar.gz) | `aarch64-unknown-linux-gnu` |

- **Windows**: Bản dựng phát hành được đóng gói qua GitHub Actions trong khi quy trình ký số chính thức (EV) chưa hoàn tất; hãy kiểm tra mã băm với [`SHA256SUMS`](https://github.com/lymvista/DeskDive/releases/download/v0.5.1/SHA256SUMS).
- **macOS**: Chưa ký số và chưa notarize. Chạy `xattr -d com.apple.quarantine "$(command -v deskdive)"` sau khi đối chiếu mã băm, rồi cấp quyền Screen Recording và Accessibility. [docs/macos.md](../../docs/macos.md)
- **Linux X11 / Wayland**: Đã bật `--features wayland`, mục tiêu `GLIBC 2.39` (Ubuntu 24.04). Người dùng KDE Plasma cần chạy `deskdive register` một lần. [docs/wayland.md](../../docs/wayland.md)
- Tệp tải về chính thức của upstream chỉ có tại GitHub Releases của `lymvista/DeskDive` và `deskdive.dev`. Tình trạng ký số: [SECURITY.md](../../SECURITY.md#current-signing-and-audit-status)

</details>

<sub>Đang nâng cấp từ v0.4? Đọc <a href="https://deskdive.dev/notes/v0-5-architecture/">ghi chú nâng cấp và kiến trúc v0.5.0</a>.</sub>

### Bốn cách sử dụng DeskDive

![Hai cách kết nối coding agent với DeskDive: stdio MCP đầu vào so với CLI agent_shell chạy trực tiếp đầu ra](../../assets/deskdive-agent-flow.png)

1. **Cung cấp công cụ desktop cho coding agent qua MCP**: `deskdive connect claude-code` (cũng hỗ trợ `codex`, `opencode`, `cursor`, `antigravity`, `github-copilot`; gồm 6 công cụ stdio và `workflow_v1` tối đa 12 bước có xét duyệt từng bước).
2. **Mở một agent chạy trực tiếp từ DeskDive**: cấu hình `agent_shell` với 14 CLI có sẵn hoặc `custom` (mỗi CLI giữ nguyên cơ chế đăng nhập và quyền hạn riêng; xem ghi chú tương thích từng CLI tại [docs/host-protocol.md](../../docs/host-protocol.md#host-and-preset-compatibility-notes)).
3. **Chạy cục bộ với Ollama**: trỏ `brain` tới `http://127.0.0.1:11434`, đặt `max_session_micro_usd = 0` để chặn mọi lệnh gọi đám mây tính phí và giữ `motor`/`verify` cục bộ mặc định ([local-first](https://deskdive.dev/local-first/) · [giới hạn chi phí](https://deskdive.dev/skydive-cost-math/)).
4. **Giọng nói trực tiếp, chú thích hoặc chế độ Guide**: đánh dấu mục tiêu trên màn hình mà không bấm bất cứ thứ gì (`Guide` không bao giờ gửi thao tác chuột/phím cho đến khi bạn đổi chế độ).

| Chế độ / chính sách | Hành vi | Ranh giới an toàn |
| --- | --- | --- |
| `Standard` | Hỏi xác nhận các bước rủi ro qua `Confirm` trên HUD cục bộ | Mặc định; MCP không thể tự chấp thuận `Confirm` |
| `Reduced` | Bỏ qua hộp thoại xác nhận với thao tác chỉnh sửa thường lệ | Quy tắc tường minh, danh sách từ chối và ô nhập được bảo vệ vẫn có hiệu lực |
| `Unattended` | Bỏ qua thêm cả cảnh báo tác động cao tích hợp sẵn | Chỉ chọn được khi khởi động cục bộ; tạm dừng sẽ hạ về `Standard` |
| `Guide` | Chỉ quan sát và vẽ chú thích trực quan | Không tiêm thao tác đầu vào cho tới khi đổi chế độ |
| `Watch` | Theo dõi điều kiện thụ động (mặc định tắt) | Tạm dừng vẫn có thể giữ `Watch`/ghi hình chạy đến khi dừng hẳn |

---

## Số liệu đo trên 4 môi trường desktop

![Kích thước tệp thực thi phát hành chính thức của DeskDive và độ trễ gốc trên từng nền tảng](../../assets/deskdive-benchmarks.png)

Các tệp thực thi phát hành chính thức đã tinh gọn (stripped) có kích thước từ **`14.4-18.8 MiB`** trên Linux, macOS và Windows, đều nằm dưới trần `25 MiB`.

| Nền tảng | Kích thước | Điểm nổi bật đo được | Phạm vi hiện tại |
| --- | --- | --- | --- |
| **Linux X11** | `17.87 MiB` | Chụp 1080p `5.74 ms`, xác nhận Dừng `10.74 ms` | Đầy đủ chụp màn hình, điều khiển, HUD và Confirm cục bộ |
| **Linux Wayland** | `17.87 MiB` | KWin `ScreenShot2` `21.24 ms`, tỉ lệ Sway `1.0-1.5x` | Chỉ chụp màn hình; điều khiển gốc đang chờ kiểm thử phần cứng |
| **macOS Apple Silicon** | `14.36 MiB` | Chiếm lại quyền `5.6-10.6 ms p50`, Vision OCR `60.7 ms` | Chụp màn hình và tỉ lệ gốc; USB HID đang chờ |
| **Windows x64** | `18.76 MiB` | Nhả phím Esc `2.6 ms`, kiểm tra tiêu điểm UIA `69.1 ms` | Chụp màn hình và điều khiển gốc; chi tiết phần cứng trong tài liệu |

Ma trận biên dịch đầy đủ, bộ kiểm thử và giới hạn phụ thuộc phần cứng: [docs/benchmarks.md](../../docs/benchmarks.md) · [inside-deskdive](https://deskdive.dev/inside-deskdive/).

---

## Kiến trúc

![Kiến trúc bốn lớp của DeskDive](../../assets/deskdive-how-it-works.png)

DeskDive đặt lớp kiểm tra an toàn ở bên ngoài mô hình. Mọi yêu cầu từ giao diện, CLI, MCP host hoặc foreground agent đều đi qua một daemon cục bộ duy nhất để áp dụng quyền hạn và cổng xác nhận `Confirm` cục bộ trước khi chuyển đến các mô hình có thể hoán đổi và backend gốc của hệ điều hành. Xem [docs/architecture.md](../../docs/architecture.md).

---

## An toàn và ranh giới dữ liệu

| Lệnh / chế độ | Dữ liệu rời khỏi máy tính | Đích đến |
| --- | --- | --- |
| `deskdive self-check` | Không có gì (chỉ kiểm tra cục bộ ngoại tuyến) | Máy cục bộ |
| `doctor` / `doctor --auth` | Thăm dò không xác thực / danh mục HTTP xác thực + bắt tay WS (không kèm hình ảnh/âm thanh) | Endpoint đã cấu hình |
| `Ollama` cục bộ trên `127.0.0.1` | Không rời thiết bị (địa chỉ LAN CÓ rời thiết bị) | Loopback `127.0.0.1` |
| Cloud HTTP / Realtime API | Khung hình đã loại trừ HUD, prompt và âm thanh micro tùy chọn | URL nhà cung cấp đã cấu hình |

Không tích hợp sẵn telemetry theo dõi hay tự gửi báo cáo lỗi. Xem ma trận luồng dữ liệu đầy đủ, giới hạn `zeroize` và bảo đảm nhật ký vận hành tại [SECURITY.md](../../SECURITY.md) · [what-leaves-your-computer](https://deskdive.dev/what-leaves-your-computer/).

---

## DeskDive so với OpenAI Skydive

| Tiêu chí | DeskDive | OpenAI Skydive |
| --- | --- | --- |
| Giấy phép | `MIT OR Apache-2.0` | Mã nguồn đóng (độc quyền) |
| Mô hình | Bất kỳ mô hình cục bộ hoặc đám mây nào qua 5 vai trò | Chỉ hỗ trợ mô hình OpenAI |
| Nền tảng | Linux (X11 & Wayland), macOS, Windows | Ứng dụng ChatGPT trên macOS & Windows (không có Linux) |
| Giao diện | TUI 10 ngôn ngữ (bản fork thêm Tiếng Việt; upstream v0.5.2 có 9 mã ngôn ngữ trong mã nguồn), 18/19 lệnh CLI (`--json`), MCP, `agent_shell` | Giao diện ứng dụng desktop cho người dùng cuối |
| Phân phối | Một tệp thực thi duy nhất (`<= 25 MiB`), tự mang khóa API hoặc chạy cục bộ | Gói thuê bao (xem các trang có ghi ngày) |

Bảng giá theo ngày, quyền truy cập theo khu vực và ghi chú đánh đổi: [so sánh](https://deskdive.dev/openai-skydive-alternative/) · [tính toán chi phí](https://deskdive.dev/skydive-cost-math/) · [EEA/UK/CH](https://deskdive.dev/openai-skydive-alternative-eu-uk/).

---

## Câu hỏi thường gặp (FAQ)

- **Tôi có cần GPU hoặc API key trả phí không?** Không. `self-check`, `doctor` và `motor`/`verify` mặc định đều chạy không cần CUDA; `Ollama` cục bộ chạy ngoại tuyến qua loopback.
- **DeskDive có thay thế coding agent của tôi không?** Không. Host sẽ khởi chạy `deskdive mcp` và giữ nguyên nhà cung cấp sẵn có, hoặc DeskDive có thể gọi CLI đã cài. Xem độ tương thích từng CLI tại [docs/host-protocol.md](../../docs/host-protocol.md#host-and-preset-compatibility-notes).
- **Những gì hoạt động trên Wayland, macOS và Windows?** X11 đầy đủ tính năng; Wayland hiện chỉ chụp màn hình (chờ kiểm chứng phần cứng); macOS và Windows chạy gốc với các mục chờ phần cứng được ghi rõ trong [docs/benchmarks.md](../../docs/benchmarks.md).
- **Dữ liệu nào rời khỏi máy tính của tôi?** Chỉ `127.0.0.1`, `::1` và `localhost` ở lại trên thiết bị; máy chủ LAN và đám mây sẽ nhận dữ liệu đã cấu hình. Xem [what-leaves-your-computer](https://deskdive.dev/what-leaves-your-computer/).
- **MCP có thể tự chấp thuận Confirm hoặc ghi đè Unattended không?** Không. `Confirm` bắt buộc bấm trực tiếp trên HUD cục bộ. `Unattended` chỉ bỏ qua cảnh báo tác động cao tích hợp sẵn khi được chọn lúc khởi động cục bộ, còn danh sách từ chối và ô nhập được bảo vệ vẫn luôn bật.
- **Làm sao để xác minh tệp thực thi chính thức?** Với bản upstream, chỉ tải từ GitHub Releases của `lymvista/DeskDive` hoặc `deskdive.dev` và đối chiếu `SHA256SUMS`. Với bản fork tiếng Việt này, kiểm tra `SHA256SUMS` trên trang phát hành của fork hoặc tự biên dịch từ mã nguồn. Tình trạng ký số upstream: [SECURITY.md](../../SECURITY.md#current-signing-and-audit-status).

---

## Tài liệu, bản quyền và cộng đồng

- **Hướng dẫn kỹ thuật**: [Architecture](../../docs/architecture.md) · [Configuration](../../docs/configuration.md) · [CLI &amp; TUI](../../docs/cli-and-tui.md) · [Host Protocol](../../docs/host-protocol.md) · [Realtime](../../docs/realtime.md) · [Session Events](../../docs/session-events.md) · [Benchmarks](../../docs/benchmarks.md) · [macOS](../../docs/macos.md) · [Windows](../../docs/windows.md) · [Wayland &amp; X11](../../docs/wayland.md)
- **Bản fork tiếng Việt**: [FORK_NOTES_VI.md](../../FORK_NOTES_VI.md)
- **Web & AI (upstream)**: [deskdive.dev](https://deskdive.dev/) · [Ghi chú v0.5.0](https://deskdive.dev/notes/v0-5-architecture/) · [Quyền riêng tư](https://deskdive.dev/what-leaves-your-computer/) · [`latest.json`](https://deskdive.dev/latest.json) · [`llms.txt`](https://deskdive.dev/llms.txt) · [`SKILL.md`](../../skills/deskdive/SKILL.md)
- **Cộng đồng & giấy phép**: [Discussions](https://github.com/lymvista/DeskDive/discussions) · [CONTRIBUTING.md](../../CONTRIBUTING.md) · [GOVERNANCE.md](../../GOVERNANCE.md) · [CODE_OF_CONDUCT.md](../../CODE_OF_CONDUCT.md) · [ACCESSIBILITY.md](../../ACCESSIBILITY.md) · [SECURITY.md](../../SECURITY.md#current-signing-and-audit-status) · [NOTICE](../../NOTICE) · [`MIT`](../../LICENSE-MIT) OR [`Apache-2.0`](../../LICENSE-APACHE)

Bản gốc DeskDive thuộc về dự án [`lymvista/DeskDive`](https://github.com/lymvista/DeskDive) và được phát hành theo giấy phép kép `MIT OR Apache-2.0`. Mọi tệp ghi công và văn bản giấy phép của bên thứ ba được giữ nguyên trong [`LICENSE-MIT`](../../LICENSE-MIT), [`LICENSE-APACHE`](../../LICENSE-APACHE), [`NOTICE`](../../NOTICE) và thư mục [`THIRD_PARTY_LICENSES/`](../../THIRD_PARTY_LICENSES/).

<sub><strong>Trang web &amp; tải xuống chính thức của upstream DUY NHẤT:</strong> <a href="https://deskdive.dev/">deskdive.dev</a> và <a href="https://github.com/lymvista/DeskDive/releases">GitHub Releases của lymvista/DeskDive</a>. <code>deskdive.org</code> là trang bên thứ ba không chính thức và không liên kết với DeskDive.</sub>

---

## Lịch sử Star (upstream `lymvista/DeskDive`)

Nếu DeskDive giúp bạn tiết kiệm thời gian hoặc hỗ trợ agent làm việc hiệu quả hơn trên desktop, hãy cân nhắc tặng một Star cho kho mã gốc `lymvista/DeskDive`.

<a href="https://www.star-history.com/#lymvista/DeskDive&amp;Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=lymvista/DeskDive&amp;type=Date&amp;theme=dark">
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=lymvista/DeskDive&amp;type=Date">
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=lymvista/DeskDive&amp;type=Date">
  </picture>
</a>
