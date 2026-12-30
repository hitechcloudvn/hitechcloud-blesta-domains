<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="HiTechCloud Tên miền cho Blesta: Module registrar Blesta cho tên miền .vn và quốc tế"></p>

# HiTechCloud Tên miền cho Blesta

[English](README.md) · **Tiếng Việt**

Module registrar Blesta `hitechcloud_domains`. Module đăng ký, chuyển về và gia hạn tên miền trên tài khoản đại lý [my.hitechcloud.vn](https://my.hitechcloud.vn) của bạn qua User API công khai, và có tab tên miền cho cả nhân viên lẫn khách. Mã dùng chung là [hitechcloud-blesta-core](https://github.com/hitechcloudvn/hitechcloud-blesta-core), đã đóng gói trong zip phát hành.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hitechcloud-blesta-domains-vi.pptx), [PDF](docs/presentation/hitechcloud-blesta-domains-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Module registrar làm được gì: Tra cứu tên; Đăng ký hoặc chuyển về; Gia hạn; Tab tên miền; Liên hệ; Huỷ"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Liên hệ → Tra cứu → Đặt đơn → Trả tiền"></p>

## Yêu cầu

Blesta 5.x / 6.x, PHP 8.2+, tài khoản my.hitechcloud.vn có token cá nhân (`hbuat_…`) và đủ số dư.

## Cài đặt

1. Tải `hitechcloud-blesta-domains-vX.Y.Z.zip` ở [Releases](https://github.com/hitechcloudvn/hitechcloud-blesta-domains/releases), giải nén vào `components/modules/` (được `components/modules/hitechcloud_domains/`, thư viện trong `vendor/`).
2. Settings → Company → Modules → Available → cài **HiTechCloud Domains**, thêm tài khoản: môi trường **OTE sandbox** trước, token, *trả hoá đơn gốc bằng số dư*.
3. Tạo gói tên miền (hoặc dùng plugin Domains) với module này và đặt giá các đuôi.

## Ánh xạ chức năng

| Blesta | HiTechCloud User API |
|---|---|
| `checkAvailability` / `checkTransferAvailability` | `POST /domain/lookup` |
| `addService` → `registerDomain` / `transferDomain` (EPP code given) | Tuỳ chọn tạo liên hệ chủ thể `POST /contact` (cài đặt tài khoản), `POST /domain/lookup` (TLD id), `POST /domain/order`, `POST /invoice/{id}/credit` |
| `renewService` / `renewDomain` | `POST /domain/{id}/renew` (số năm theo kỳ hạn) + trả số dư |
| `getDomainNameServers` / `setDomainNameservers` | `GET` / `PUT /domain/{id}/ns` |
| `getDomainIsLocked` / `lockDomain` / `unlockDomain` | `GET` / `PUT /domain/{id}/reglock` |
| `getDomainContacts` / `setDomainContacts` | `GET` / `PUT /domain/{id}/contact` |
| Tab Domain (admin + khách) | Nameserver, khoá/mở khoá, xem mã EPP (`GET /domain/{id}/epp`) |
| `cancelService` | Tắt tự gia hạn (`PUT /domain/{id}/autorenew`); API không cho xoá tên miền |
| `suspendService`, `updateEppCode` | User API không có → báo lỗi |

## Giới hạn

- Thao tác User API không có sẽ **báo lỗi rõ ràng**, không giả thành công.
- Dịch vụ gốc tính tiền vào tài khoản HiTechCloud của bạn từ lúc tạo.
- Trên OTE, thao tác ghi được mô phỏng và vài endpoint trả `501 ote_not_simulated`.

## Đã kiểm thử

Module này **chưa** chạy trong một bản Blesta thật: Blesta là phần mềm thương mại và không có giấy phép để thử. Đã kiểm: các lời gọi HiTechCloud mà module dùng, chạy trên OTE (27/12/2026, tài khoản sandbox): tra cứu, đăng ký .vn kèm liên hệ chủ thể + trả số dư, nameserver, khoá, ẩn thông tin, mã EPP, gia hạn + trả số dư; phần nối với Blesta (tài khoản module, meta gói, addService/gia hạn/tạm ngưng/huỷ/đổi gói, xử lý lỗi) được kiểm bằng kiểm thử đơn vị với Blesta giả lập và HTTP giả lập, chạy trong CI. Hãy thử trên Blesta staging với môi trường OTE trước và báo lỗi nếu có.

## Giấy phép

MIT

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.vi.md)
