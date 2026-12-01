# WIREFRAME MÀN HÌNH HỒ SƠ HỘI VIÊN & XÁC THỰC HSSV

## 1. Bố cục & quy cách (1440px, 8pt, thang xám, F-Pattern)
- **Lưới 12 cột:** Lề `80px`, rãnh `24px` (nội dung `1280px`). Trái `4 cột` (tóm tắt hồ sơ), phải `8 cột` (khối xác thực trên, khối quyền lợi dưới).
- **Khoảng cách & kích thước (8pt):** Đệm thẻ `24px`, giữa trường nhập `16px`, giữa khối lớn `48px`, ô nhập & nút cao `48px`.
- **Màu & cỡ chữ:** Chỉ thang xám; chữ phụ `#595959` (`7,00:1`), viền ô nhập & nút `#757575` (`4,61:1`). Cỡ chữ: tiêu đề màn hình `32px`, tiêu đề khối `24px` đậm, nội dung `16px`, ghi chú `12px`. Tiêu đề màn hình & nút gửi là 2 điểm nổi bật nhất theo F-Pattern.

## 2. Ba khối & bốn trạng thái xác thực
- **Tóm tắt hồ sơ (4 cột trái):** Ảnh đại diện, họ tên, mã hội viên, nhãn đối tượng.
- **Khối quyền lợi (8 cột phải — dưới):** 3 dòng gồm giảm 20% giá vé cơ bản Thứ Hai–Thứ Sáu (cuối tuần không giảm), phụ thu VIP `15.000đ` không giảm, quy định kiểm giấy tờ phim T18.
- **Khối xác thực (8 cột phải — trên, luôn có chữ + ký hiệu, khác nhãn/nút/thông báo):**
  - **Chưa gửi (màn chính):** `[○] Chưa gửi` — ô ngày sinh + giải thích, vùng tải ảnh trống kèm hướng dẫn (`JPG`/`PNG`, `< 5MB`, rõ ảnh & họ tên, không mất góc), nút gửi mở (`48px`), nút xem điều khoản (`48px`).
  - **Chờ duyệt:** `[◷] Chờ duyệt` — báo đã nhận hồ sơ & đang chờ duyệt, nút gửi khóa/chờ duyệt.
  - **Đã xác thực:** `[✓] Đã xác thực` — báo đã xác thực HSSV & kích hoạt ưu đãi, nút cập nhật/gửi lại mở.
  - **Cần bổ sung:** `[!] Cần bổ sung` — nêu rõ lý do từ chối & hướng dẫn tải lại, nút gửi lại mở.

## 3. Kiểm bản nháp AI, C.R.A.F.T & ngày sinh
- **Lỗi bản nháp:**
  - `"Sinh viên được giảm 25% giá vé mọi ngày trong tuần."` $\rightarrow$ Sai số liệu (`25%` thay vì `20%`, áp dụng mọi ngày thay vì chỉ T2–T6, bỏ qua cuối tuần & VIP `15.000đ` không giảm); vi phạm **Heuristic #1** & **#5**.
  - `"Lỗi 403: dữ liệu ảnh không hợp lệ."` $\rightarrow$ Sai giọng văn (mã lỗi kỹ thuật), thiếu lý do cụ thể & cách sửa; vi phạm **Heuristic #9**.
- **Prompt C.R.A.F.T:** Yêu cầu UX Writer viết lại nhãn quyền lợi ($\le 70$ ký tự) theo đúng quy tắc T2–T6 giảm 20% (không giảm cuối tuần & VIP `15.000đ`) và thông báo từ chối ($\le 100$ ký tự) nêu lý do + cách sửa ảnh `JPG`/`PNG` `< 5MB`, rõ ảnh & họ tên, đủ 4 góc.
- **Bản đã kiểm (đưa vào wireframe):**
  - Quyền lợi (67 ký tự): `HSSV giảm 20% giá vé T2–T6 (không giảm cuối tuần và phụ thu VIP).`
  - Từ chối (77 ký tự): `Ảnh mất góc hoặc mờ tên; gửi lại ảnh JPG/PNG dưới 5MB, đủ 4 góc, rõ tên.`
- **Kết quả ngày sinh (mốc 20/11/2026):**
  - Hội viên A (`15/03/2008`, 18 tuổi 8 tháng): `Đủ điều kiện xem phim T18 (18 tuổi 8 tháng tính đến 20/11/2026).`
  - Hội viên B (`02/12/2008`, 17 tuổi 11 tháng): `Chưa đủ điều kiện xem phim T18 — đủ 18 tuổi vào ngày 02/12/2026.`

## 4. Ba ghi chú Heuristic
- **#1:** Nhãn trạng thái kèm chữ & ký hiệu rõ ràng ở cả 4 bản (`Chưa gửi`, `Chờ duyệt`, `Đã xác thực`, `Cần bổ sung`).
- **#5:** Ghi định dạng ảnh (`JPG`/`PNG`, `< 5MB`, rõ ảnh & họ tên, không mất góc) ngay cạnh vùng tải để chặn lỗi trước khi gửi.
- **#9:** Thông báo từ chối nêu rõ lý do cụ thể và cách sửa để người dùng tự khắc phục.