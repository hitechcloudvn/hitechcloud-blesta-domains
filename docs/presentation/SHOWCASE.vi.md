<p align="center"><img src="images/banner-vi.png" alt="HiTechCloud Tên miền cho Blesta"></p>

# Showcase: HiTechCloud Tên miền cho Blesta

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Module registrar Blesta cho tên miền .vn và quốc tế.

Tải về: [PowerPoint](hitechcloud-blesta-domains-vi.pptx) · [PDF](hitechcloud-blesta-domains-vi.pdf)

## Bán tên miền mà không rời Blesta

| Trước đây | Với dự án này |
| --- | --- |
| Blesta thu tiền xong vẫn phải đăng ký tên miền bằng tay | addService đăng ký hoặc chuyển tên miền về và trả tiền |
| Khách phải viết cho hỗ trợ để đổi nameserver | Tab tên miền cho khách tự đổi nameserver và khoá |
| Thao tác không hỗ trợ vẫn hiện như thành công | Module báo lỗi rõ ràng |

## Module registrar làm được gì

<img src="images/features-vi.png" alt="Tra cứu tên; Đăng ký hoặc chuyển về; Gia hạn; Tab tên miền; Liên hệ; Huỷ">

## addService làm gì với một tên miền

<img src="images/flow-vi.png" alt="Liên hệ → Tra cứu → Đặt đơn → Trả tiền">

## Bên trong hitechcloud_domains

| Thành phần | Nhiệm vụ |
| --- | --- |
| hitechcloud_domains.php | Lớp registrar, dựa trên BaseRegistrar của lõi |
| config.json | Tên và phiên bản module cho Blesta |
| views/default/ | Form tài khoản, trang quản lý và tab tên miền |
| vendor/ (release zip) | hitechcloud-blesta-core và SDK PHP HiTechCloud |

## Cài lên Blesta

1. Giải nén zip phát hành vào components/modules/
2. Cài module và thêm tài khoản với OTE sandbox
3. Tạo gói tên miền hoặc dùng plugin Domains
4. Đặt giá cho từng đuôi tên miền

```bash
cd /path/to/blesta
unzip hitechcloud-blesta-domains-vX.Y.Z.zip \
  -d components/modules/

# Settings > Company > Modules > Available
#   install HiTechCloud Domains
# add account: OTE sandbox, token hbuat_...
```

## Tình trạng và giới hạn

- **Chưa chạy trên Blesta thật.** Chưa có giấy phép. Lời gọi API đã chạy trên OTE, phần nối Blesta mới kiểm bằng stub. Hãy thử staging trước
- **User API không có.** Tạm ngưng tên miền và đổi mã EPP sẽ báo lỗi
- **Yêu cầu.** Blesta 5.x hoặc 6.x, PHP 8.2+, token cá nhân và số dư tài khoản

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-blesta-domains-vi.pdf)
