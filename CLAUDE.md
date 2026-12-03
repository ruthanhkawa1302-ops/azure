# CLAUDE.md

Hướng dẫn cho Claude Code khi làm việc trong project này.

> Folder còn trống khi tạo file này. Các mục ghi `TODO` cần được điền khi project có nội dung.
> Phần liên quan đến Azure được suy ra từ tên folder, hãy sửa hoặc xoá nếu không đúng.

## Tổng quan

- **Mục tiêu:** TODO
- **Công nghệ:** TODO (ngôn ngữ, framework, công cụ IaC như Bicep/Terraform)
- **Dịch vụ Azure sử dụng:** TODO

## Cấu trúc thư mục

TODO

## Lệnh thường dùng

Môi trường: Windows 11, PowerShell.

| Việc | Lệnh |
| --- | --- |
| Cài dependencies | TODO |
| Chạy local | TODO |
| Test | TODO |
| Lint / format | TODO |
| Deploy | TODO |

## Quy ước làm việc

- Trả lời bằng tiếng Việt; tên biến, hàm và comment trong code dùng tiếng Anh.
- Thay đổi nhỏ, đúng phạm vi yêu cầu.
- Sau khi sửa code, chạy test/lint (nếu có) và báo đúng kết quả.
- Chỉ commit hoặc push khi được yêu cầu.

## An toàn khi làm việc với Azure

- Hỏi xác nhận trước mọi lệnh tạo, sửa hoặc xoá tài nguyên (`az`, `azd`, `terraform apply`, ...).
- Kiểm tra subscription đang chọn bằng `az account show` trước khi thao tác.
- Xem trước thay đổi bằng `az deployment group what-if` hoặc `terraform plan` trước khi deploy.
- Không ghi secret, key, connection string vào code hoặc file được commit. Dùng Key Vault hoặc biến môi trường.
- Không commit `.env`, `local.settings.json`, `*.tfstate`.
