# WIREFRAME MÀN HÌNH CHỌN GHẾ RẠP CHIẾU PHIM

## 1. Bố cục & quy cách (1440px, 8pt, thang xám)
- **Lưới 12 cột:** Lề `80px`, rãnh `24px` (nội dung `1280px`). Trái `8 cột` (thông tin phim + sơ đồ ghế), phải `4 cột` (bảng tóm tắt). Mọi khoảng cách/kích thước cố định là bội số của `8`.
- **Màu & tương phản:** Nền `#FFFFFF`, chữ chính `#212121` (`16,10:1`), chữ phụ `#595959` (`7,00:1`), viền ghế trống `#757575` (`4,61:1`).
- **Cỡ chữ & điểm nhấn chính:** Tên phim `32px`, **Tổng tiền `24px` đậm**, nội dung `16px`, ghi chú `12px`. Nút `Tiếp tục thanh toán` cao `48px` (nổi bật cùng **Tổng tiền**).
- **Thông tin phim:** Tên phim, nhãn (`T18`/`T13`/`P`), suất chiếu; khối cảnh báo `T18` + checkbox xác nhận đủ 18 tuổi đặt ngay dưới tên phim (`padding: 16px`). Chưa tích thì khóa nút. Phim `T13`/`P` không cần checkbox.
- **Sơ đồ ghế:** Màn hình chiếu; 3 hàng `D, E, F` (mỗi hàng 8 ghế, `32px x 32px`, cách nhau `8px`); `F08` là ghế VIP có chữ `V`. Phân biệt cả khi in đen trắng: trống (`#FFFFFF`, viền `#757575`), đang chọn (`#212121`, chữ `#FFFFFF`), đã bán (`#E0E0E0`, dấu `X`, không chạm được).
- **Bảng tóm tắt:** Rộng `4 cột`, `padding: 24px`, khoảng cách dòng `16px`. Gồm danh sách ghế, bộ chọn đối tượng, từng dòng giá tách riêng (không gộp), giải thích ngắn ưu đãi HSSV & phụ thu VIP, **Tổng tiền (`24px` đậm)**, nút `Tiếp tục thanh toán` (`48px`).

## 2. Microcopy C.R.A.F.T
- **Prompt C.R.A.F.T:** Sinh 3 phương án ngắn gọn cho (1) nhãn nút hành động (tối đa 32 ký tự) và (2) cảnh báo phim T18 đặt dưới tên phim (tối đa 120 ký tự), tiếng Việt rõ ràng cho màn hình chọn ghế rạp chiếu phim giả định.
- **Kết quả & đếm ký tự:**
  - Nút hành động: `Tiếp tục thanh toán` (19 ký tự — **chọn**); `Sang bước thanh toán vé` (24 ký tự — đạt); `Xác nhận ghế và tiếp tục thanh toán` (35 ký tự — loại).
  - Cảnh báo T18: `Phim T18: Chỉ dành cho khán giả từ 18 tuổi. Vui lòng mang giấy tờ tùy thân và xác nhận độ tuổi trước khi thanh toán.` (113 ký tự — **chọn**); `Cảnh báo T18: Khán giả dưới 18 tuổi không được vào phòng chiếu, rạp sẽ từ chối khi kiểm soát vé tại cửa.` (106 ký tự — đạt); `Lưu ý quan trọng: Đây là phim phân loại T18 dành cho người từ đủ 18 tuổi trở lên, vui lòng kiểm tra kỹ độ tuổi và tích xác nhận để tiếp tục.` (137 ký tự — loại).
- **Giải thích tự viết:**
  - HSSV: `Giảm 20% giá vé cơ bản (Thứ 2–Thứ 6); không áp dụng cuối tuần và ghế VIP.`
  - VIP: `Phụ thu +15.000đ/ghế VIP, tính sau khi áp dụng giảm giá.`

## 3. Heuristic & 3 kịch bản kiểm thử
- **Heuristic #1:** Chọn ghế/đổi đối tượng cập nhật ngay trạng thái ghế và từng dòng giá, **Tổng tiền** (`24px` đậm).
- **Heuristic #5:** Phim `T18` chưa tích hộp kiểm đủ 18 tuổi thì khóa nút `Tiếp tục thanh toán`.
- **Heuristic #9:** Ghế đang chọn vừa bị người khác đặt trước -> báo rõ lý do, tự bỏ chọn ghế đó và hướng dẫn chọn ghế trống khác.
- **Kịch bản 1 (Thứ Ba, T18, người lớn, VIP `F08`, đã tích):** `Giá vé 90.000đ`; `Phụ thu VIP +15.000đ` -> **105.000đ**, nút **mở**.
- **Kịch bản 2 (Thứ Tư, T13, HSSV, thường `D05`):** `Giá vé 90.000đ`; `Ưu đãi HSSV -18.000đ` -> **72.000đ**.
- **Kịch bản 3 (Thứ Bảy, P, HSSV, thường `E05`):** `Giá vé 110.000đ`; `Ưu đãi HSSV: không áp dụng cuối tuần` -> **110.000đ**.