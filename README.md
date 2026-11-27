# Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) — Hệ thống Quản lý Phòng khám Nha khoa (NCV-CMS)

> **Vai trò thực hiện:** Business Analyst (Dự án cá nhân — Phân tích & Thiết kế Hệ thống)  
> **Tác giả:** Đỗ Hoàng Anh

---

## Tổng quan dự án

**NCV-CMS (Nụ Cười Việt Clinic Management System)** là bộ tài liệu Đặc tả Yêu cầu Phần mềm (SRS) nhằm số hóa toàn bộ quy trình vận hành cho phòng khám nha khoa quy mô vừa (2 Nha sĩ, 1 Lễ tân, 1 Quản lý), giải quyết tình trạng trùng lịch hẹn, thất lạc hồ sơ điều trị và tổng hợp doanh thu thủ công bằng sổ tay/Excel.

**Đọc trực tiếp bản đầy đủ trên trình duyệt:**

- **[Xem tài liệu SRS đầy đủ (PDF)](./SRS_NCV-CMS_Quan_Ly_Phong_Kham.pdf)**
- [Tải bản chỉnh sửa (DOCX)](./SRS_NCV-CMS_Quan_Ly_Phong_Kham.docx)

---

## Phạm vi & Đầu ra BA (Deliverables)

| Hạng mục                  | Chi tiết đặc tả                                                                                                                                                                        |
| :------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Đặc tả chức năng**      | **10 Use Case (UC1–UC10)** cho 3 vai trò nội bộ (Lễ tân, Nha sĩ, Quản lý) & 1 hệ thống ngoài (`SMS Gateway`), kèm luồng chính, luồng ngoại lệ và hệ thống **Business Rules** (`BR-*`). |
| **Mô hình hóa hành vi**   | **5 Sequence Diagram** (UC3–UC7) & **State Diagram** vòng đời 6 trạng thái lịch hẹn kèm Ma trận chuyển trạng thái.                                                                     |
| **Mô hình dữ liệu & lớp** | **ERD 7 bảng chuẩn 3NF** ký hiệu Crow's Foot & **Domain Class Diagram** đầy đủ Multiplicity.                                                                                           |
| **Thiết kế giao diện**    | **3 bộ Wireframe (Low-fi)** & **3 màn hình Mockup Figma (High-fi)** cho Đặt lịch/Check-in, Ghi Phiếu khám và Dashboard Quản lý.                                                        |
| **Yêu cầu phi chức năng** | **11 tiêu chí NFR** có chỉ số đo lường (tải 200 lịch hẹn ≤ 3s, thanh toán ≤ 2s, uptime ≥ 99.5%, auto-logout 15 phút).                                                                  |

---

## Một số hình ảnh nổi bật trong tài liệu

### 1. Mockup Figma — Dashboard Quản lý & Lịch hẹn (UC3, UC5, UC9)

![Figma Dashboard Quản lý](./images/figma_manager_dashboard.png)

![Figma Đặt lịch và Check-in](./images/figma_booking_checkin.png)

### 2. Sơ đồ Cơ sở dữ liệu Logic (ERD 7 bảng chuẩn 3NF)

![ERD 7 bảng chuẩn 3NF](./images/erd_ncv_cms_3nf.png)

### 3. Biểu đồ Trạng thái Vòng đời Lịch hẹn (State Diagram — 6 trạng thái)

![State Diagram Lịch hẹn](./images/state_diagram_appointment.png)

### 4. Biểu đồ Lớp Miền (Domain Class Diagram)

![Class Diagram NCV-CMS](./images/class_diagram_domain.png)
