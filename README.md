# tms-requirements
Quản lý yêu cầu cho dự án Hệ thống Quản lý Đào tạo (TMS) — ICTU
# TMS - Hệ thống Quản lý Đào tạo (ICTU)

## Thông tin dự án
- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian:** 12 tháng
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)

## Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu
- **NEED:** Milestone (vd: `Phase 1 - MVP`, gắn nhãn `NEED-01`, `NEED-02`, `NEED-03`)
- **FEAT:** Issue dùng template *Feature Request* + label `feature` (đóng vai trò Epic chứa task list liên kết các UC con)
- **UC:** Issue dùng template *User Story* + label `use-case`
- **SUPL:** Issue + label `non-functional` và nhãn `FURPS+` (`FURPS-F`, `FURPS-U`, `FURPS-R`, `FURPS-P`, `FURPS-S`)

### Trạng thái yêu cầu (GitHub Projects Kanban Board)
| Cột Projects | Ý nghĩa |
| :--- | :--- |
| **Backlog** | Yêu cầu đã ghi nhận nhưng chưa được ưu tiên cho sprint/phase hiện tại |
| **In Analysis** | BA đang phân tích, làm rõ, viết acceptance criteria |
| **Specified** | Đã có acceptance criteria, sẵn sàng cho developer |
| **In Development** | Developer đang code (có branch/PR liên kết) |
| **In Review** | QA đang test; PR đang được review |
| **Done** | Đã hoàn thành, đã merge, đã verify |

### Traceability & Quy ước làm việc
- Mỗi issue **UC** phải ghi rõ `FEAT ID` liên quan và được liệt kê trong Task List của issue **FEAT** cha.
- Mỗi issue **SUPL** gắn nhãn `non-functional` + `FURPS-*` và liên kết tới `FEAT` / `UC` tương ứng.
- Mỗi **Pull Request (PR)** phải mention ít nhất 1 issue (vd: `Closes #6` hoặc `Refs #6`).
- Thay đổi phạm vi sau khi chốt baseline phải mở issue theo template *Change Request* (label `change-request`).

### Liên kết nhanh
- [Kanban Board](https://github.com/OWNER/tms-requirements/projects/1)
- [Issue Templates](https://github.com/OWNER/tms-requirements/issues/new/choose)
- [Traceability Matrix (Wiki)](https://github.com/OWNER/tms-requirements/wiki/Traceability)

## Traceability Matrix
| NEED | FEAT | UC / CR liên quan | SUPL liên quan | Milestone |
| :--- | :--- | :--- | :--- | :--- |
| #7 NEED-01 | #4 FEAT-01 | #1 UC-DK-01, #2 UC-DK-02, #10 CR-01 | #9 SUPL-P-01 | Core Registration (P0) |
| #7 NEED-01 | #5 FEAT-02 | — | #9 SUPL-P-01 | Timetable & Academic Portal |
| #8 NEED-02 | #6 FEAT-03 | #3 UC-TC-01 | — | Timetable & Academic Portal |
