# Bài làm Applied AI

Họ tên:
Mã sinh viên:
Lớp:
Repository:
Công cụ AI đã dùng (ví dụ ChatGPT, Gemini, Claude, Copilot): Antigravity (Gemini)

## 1. Nhật ký dùng AI (Mục 4.4 – tối thiểu 5 dòng, mỗi dòng đủ 4 cột)

| # | Bạn hỏi / giao việc gì cho AI | AI trả lời / sinh ra gì (tóm tắt) | Bạn giữ, sửa hay bỏ – vì sao | Bạn kiểm chứng bằng cách nào (lệnh, test, kết quả) |
|---|---|---|---|---|
| 1 | Đọc đề bài PDF và rà soát cấu trúc mã nguồn dự án `helpdesk` để nắm luồng API và các file liên quan. | Liệt kê cấu trúc gói `ticket`, `article`, `common`, `ai`, tóm tắt các yêu cầu 4.1, 4.2, 4.3 và chỉ ra file không được sửa (`TuKiemTraTest.java`). | Giữ nguyên bản tóm tắt cấu trúc vì khớp với cây thư mục thực tế và đặc tả đề bài. | Đối chiếu trực tiếp với các file trong `src/main/java` và chạy `.\gradlew.bat test` ban đầu (2/2 test xanh). |
| 2 | Phân tích và sửa 3 lỗi B1, B2, B3 trong `TicketService.java` theo đúng bảng API Mục 3.4. | Chỉ ra 3 nguyên nhân tại `TicketService.java`: B1 sort `ascending` (dòng 38), B2 cho `OPEN -> CLOSED` (dòng 22), B3 ghi `resolvedAt` khi `CLOSED` thay vì `RESOLVED` (dòng 65); đề xuất sửa tối thiểu 3 chỗ. | Giữ nguyên cả 3 bản sửa vì đúng đặc tả, giữ nguyên nhánh reset `resolvedAt = null` khi mở lại về `IN_PROGRESS`. | Viết và chạy 3 test `b1_danhSachYeuCauMoiNhatTruoc`, `b2_chanChuyenOpenSangClosedNhungVanChoBuocHopLe`, `b3_chuyenResolvedGhiResolvedAtVaMoLaiDatVeNull` trong `TicketApiTest` – đều xanh. |
| 3 | Thiết kế và cài đặt API phân công `POST /api/tickets/{id}/assign` kèm validate email và kiểm tra trạng thái. | Sinh `AssignTicketRequest` (`@NotBlank`, `@Email`), thêm `TicketService.assign` chuyển `OPEN -> IN_PROGRESS`, chuẩn hóa email chữ thường, ném `409 INVALID_STATE` khi `RESOLVED`/`CLOSED`, và thêm endpoint trong `TicketController`. | Giữ nguyên vì khớp đầy đủ mã lỗi `400 VALIDATION_FAILED`, `404 NOT_FOUND`, `409 INVALID_STATE` của `GlobalExceptionHandler`. | Chạy `assign_openChuyenInProgressVaLuuEmailChuThuong` và `assign_cacTruongHopLoi400_404_409` bằng `.\gradlew.bat test` – đều xanh. |
| 4 | Cài đặt 2 API `GET /api/tickets/sla-breaches` và `GET /api/tickets/stats` theo quy tắc SLA và thống kê đủ khóa. | Sinh `SlaBreachResponse`, `TicketStatsResponse`, dùng `findByStatusIn(OPEN, IN_PROGRESS)` tính `Duration.between(...).toHours() > slaHours`, sort theo `(hoursOpen - slaHours)` giảm dần rồi `id` tăng dần; dùng `LinkedHashMap` khởi tạo sẵn 4 khóa trạng thái và 4 khóa ưu tiên về 0. | Giữ nguyên vì không hardcode dữ liệu mẫu, đảm bảo đủ khóa kể cả khi số lượng bằng 0 và đúng quy tắc làm tròn xuống. | Chạy `slaBreaches_traDungTapVaThuTuMucTre` và `stats_traDuKhoaVaSoLuongChinhXac` trong `TicketApiTest` – đều xanh. |
| 5 | Viết bộ test tự động cho Mục 4.1 và 4.2 bằng `@SpringBootTest` + `MockMvc` trong file mới `TicketApiTest.java`. | Sinh 7 test case dùng `@Transactional` để tự rollback dữ liệu; ban đầu dùng `$.items` khi kiểm tra kết quả phân trang của `GET /api/tickets`. | Sửa `$.items` thành `$.content` sau khi kiểm tra `PageResponse.java` thấy tên trường thực tế là `content`, giữ nguyên các assertion còn lại. | Chạy `.\gradlew.bat test` và `.\gradlew.bat bootJar` – toàn bộ 9 test (`TuKiemTraTest` + `TicketApiTest`) đều xanh và build jar thành công. |

## 2. Lỗi đã sửa (Mục 4.1)

| Lỗi | Nguyên nhân (tệp, dòng) | Cách sửa | Test chứng minh |
|---|---|---|---|
| B1 | `src/main/java/vn/rikkei/helpdesk/ticket/TicketService.java`, dòng 38: `PageRequest` đang sắp xếp `Sort.by("createdAt").ascending().and(Sort.by("id").ascending())` làm yêu cầu cũ nhất lên đầu. | Đổi thành `Sort.by("createdAt").descending().and(Sort.by("id").descending())`. | `TicketApiTest.b1_danhSachYeuCauMoiNhatTruoc` (`.\gradlew.bat test`) |
| B2 | `src/main/java/vn/rikkei/helpdesk/ticket/TicketService.java`, dòng 22: bảng chuyển trạng thái `CHUYEN` cho phép `"OPEN"` chuyển sang `List.of("IN_PROGRESS", "CLOSED")`. | Đổi thành `"OPEN", List.of("IN_PROGRESS")` để chặn chuyển thẳng từ `OPEN` sang `CLOSED` (trả `409 INVALID_TRANSITION`). | `TicketApiTest.b2_chanChuyenOpenSangClosedNhungVanChoBuocHopLe` (`.\gradlew.bat test`) |
| B3 | `src/main/java/vn/rikkei/helpdesk/ticket/TicketService.java`, dòng 65: kiểm tra `if (moi.equals("CLOSED"))` mới gán `resolvedAt`, nên khi chuyển sang `RESOLVED` trường `resolvedAt` vẫn là `null`. | Đổi điều kiện thành `if (moi.equals("RESOLVED"))` để ghi `resolvedAt = LocalDateTime.now().withNano(0)` khi resolve (và giữ nguyên reset `null` khi chuyển về `IN_PROGRESS`). | `TicketApiTest.b3_chuyenResolvedGhiResolvedAtVaMoLaiDatVeNull` (`.\gradlew.bat test`) |

## 3. Tính năng AI POST /api/ai/triage (Mục 4.3)

### Prompt hệ thống bạn dùng (dán nguyên văn)

### Bạn xử lý thế nào khi mô hình trả sai định dạng, bịa dữ liệu, hoặc dịch vụ lỗi

### Một lần AI (trợ lý lập trình) gợi ý sai và bạn phát hiện ra
