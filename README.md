# tms-requirements
Quản lý yêu cầu cho dự án Hệ thống Quản lý Đào tạo (TMS) — ICTU
# TMS - Hệ thống Quản lý Đào tạo (ICTU)

## 1. Thông tin dự án
- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian:** 12 tháng
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (Upfront Planning + Agile/Scrum)

## 2. Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu
- **NEED:** Nhu cầu của stakeholder.
- **FEAT:** Tính năng của hệ thống.
- **UC:** Ca sử dụng.
- **SUPL:** Yêu cầu phi chức năng.

### Trạng thái yêu cầu

| Trạng thái | Ý nghĩa |
|---|---|
| Backlog | Chưa được ưu tiên cho sprint hiện tại |
| In Analysis | BA đang phân tích |
| Specified | Đã có Acceptance Criteria |
| In Development | Developer đang lập trình |
| In Review | QA đang kiểm thử |
| Done | Đã hoàn thành và merge |

## 3. Traceability
- Mỗi UC liên kết đến FEAT và NEED tương ứng.
- Mỗi FEAT liên kết đến NEED mà nó phục vụ.
- Mỗi Pull Request phải tham chiếu ít nhất một Issue.

## 4. Công cụ sử dụng
- GitHub Issues: Quản lý yêu cầu.
- GitHub Projects: Theo dõi tiến độ.
- GitHub Labels: Phân loại và ưu tiên yêu cầu.
