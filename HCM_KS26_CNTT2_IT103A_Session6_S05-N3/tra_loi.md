# Trả lời bài S05-N3

## Quy tắc 1: tiêu đề h1, h2

- **Bộ chọn:** `h1, h2`
- **Số phần tử khớp:** [điền số thẻ h1 và h2 trên trang]
- **Vì sao không rộng hơn:** Chỉ gom đúng hai thẻ tiêu đề chính để áp dụng cùng font và màu `#1b4f72`. Không dùng `*`, `body` hay thêm `h3`, `h4` vì sẽ làm đổi các phần văn bản và tiêu đề phụ không thuộc yêu cầu.

## Quy tắc 2: mốc giờ

- **Bộ chọn:** `.schedule > li`
- **Số phần tử khớp:** [điền số thẻ li nằm trực tiếp trong .schedule]
- **Vì sao không rộng hơn:** Dùng bộ chọn con trực tiếp `>` thay vì hậu duệ `.schedule li`. Nếu dùng `.schedule li`, bộ chọn sẽ khớp cả các thẻ li của trận, khiến chúng nhận `font-weight: 700` và màu `#1b4f72` trực tiếp. Khi đó chúng xung đột với quy tắc 3 và mất sự phân cấp giữa mốc giờ và trận.

## Quy tắc 3: các trận

- **Bộ chọn:** `.schedule ul`
- **Số phần tử khớp:** [điền số thẻ ul nằm bên trong .schedule]
- **Vì sao không rộng hơn:** Giới hạn trong `.schedule` để không ảnh hưởng các danh sách không thứ tự khác trên trang, như menu điều hướng hay danh sách ghi chú ở nơi khác. Chỉ viết `ul` thì quy tắc `font-weight: 400` và màu `#3d3d3d` sẽ lan ra toàn trang.