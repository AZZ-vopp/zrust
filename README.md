# ZRust

ZRust là runtime Agent viết bằng Rust cho panel **ZBoard**, dựa trên
[v2node-rust](https://github.com/Mcloud136/v2node-rust) (MPL-2.0) và đã sửa để
dùng hợp đồng ZNode Agent của ZBoard.

- Chỉ phục vụ **VLESS + WebSocket** (TLS tuỳ chọn, mã hoá ML-KEM). Không có
  REALITY, flow hay route; ZBoard từ chối gán các node đó cho Agent ZRust.
- RAM khi rảnh khoảng 8 MB.
- Danh sách node lấy từ manifest của panel: thêm hoặc bớt node trên ZBoard không
  cần cài lại VPS.
- Traffic gửi theo giao thức 2 của ZBoard (report ID cố định, chỉ xoá khi panel
  xác nhận), có spool riêng cho từng node.

## Cài đặt

Trên ZBoard: **Agent / VPS → Thêm VPS → Runtime Agent: ZRust**, rồi chạy lệnh cài
một dòng mà panel tạo ra trên VPS (quyền root). Token được truyền qua stdin, không
nằm trong danh sách tiến trình.

Installer tải `v2node-rust-linux-<amd64|arm64>.tar.gz` từ release mới nhất, kiểm
tra SHA-256 với file `.sha256` đi kèm, rồi cài service `v2node-rust`
(systemd hoặc OpenRC).

| Mục | Giá trị |
|---|---|
| Binary | `/usr/local/v2node/v2node-rust` |
| Cấu hình | `/etc/v2node-rust/config.json` (quyền 600) |
| Service | `v2node-rust` |
| Lệnh quản lý | `v2node-rust` (start, stop, restart, status, log, update, uninstall) |

Cập nhật: chạy `v2node-rust update` trên VPS. ZRust chưa hỗ trợ cập nhật hoặc
restart từ xa trong panel.

## Release

Mỗi release có:

- `v2node-rust-linux-amd64.tar.gz`, `v2node-rust-linux-arm64.tar.gz`: binary
  musl tĩnh `v2node-rust`, `gen_x25519`, `vless_probe`.
- File `.sha256` tương ứng (installer bắt buộc kiểm tra).
- `zrust-src-<phiên bản>.tar.gz`: mã nguồn đầy đủ của bản build (yêu cầu của
  MPL-2.0).

## Giấy phép

MPL-2.0, xem `LICENSE`. Mã nguồn của từng bản phát hành nằm trong file
`zrust-src-*.tar.gz` của release đó.
