# Bài 1: Tìm phần còn thiếu trong một yêu cầu

Họ tên: Trần Thị Thu Trang
Lớp: HN_KS24_CNTT2

Đọc `YEU_CAU_nhap.md` rồi điền vào hai phần dưới. Bài này chủ yếu là đọc và viết.

**Trong thư mục này:** `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác, xem trước khi viết), `todo.js` và `HOP_DONG.md` (app Todo hiện tại, để bạn chạy thử cho biết app in ra gì), `kiem_khung.js` (công cụ kiểm hình thức khung).

**Chạy thử app (không bắt buộc, giúp bạn viết đúng định dạng):** mở terminal trong thư mục này và gõ:
```
node todo.js add "Đặt phòng họp"
node todo.js list
node todo.js done 1
node todo.js list
```

## Phần A. Chấm bốn phần của bản nháp

Với mỗi phần, đánh dấu Đạt hoặc Chưa đạt, và viết **một câu** giải thích: nếu giao đúng bản nháp này cho agent thì agent sẽ phải đoán điều gì?

| Phần | Đạt / Chưa đạt | Agent sẽ phải đoán điều gì? |
|---|---|---|
| Mục tiêu | Chưa đạt | Agent phải đoán xem lệnh `count` cần đếm tổng số việc, số việc chưa xong hay số việc đã xong, và in kết quả ra màn hình theo định dạng chuỗi nào. |
| Bối cảnh | Chưa đạt | Agent phải đoán phiên bản Node, tên tệp mã nguồn chính, các lệnh đã có sẵn, nơi và cấu trúc lưu trữ dữ liệu cũng như ký hiệu phân biệt việc chưa xong với việc đã xong. |
| Ràng buộc | Chưa đạt | Agent phải đoán những tệp và lệnh cũ nào không được sửa đổi, có được cài thêm gói npm ngoài hay không, và lệnh `count` có được phép ghi đè hoặc thay đổi cấu trúc tệp dữ liệu hay không. |
| Tiêu chí hoàn thành | Chưa đạt | Agent phải đoán phải chạy chính xác lệnh nào để kiểm tra, đầu ra từng ký tự mong đợi khi còn việc chưa xong hoặc còn 0 việc là gì, cũng như cách kiểm chứng dữ liệu và các lệnh cũ không bị ảnh hưởng. |

## Phần B. Viết lại thành bản đủ bốn phần

Dùng mục "Thông tin thêm" trong `YEU_CAU_nhap.md`. Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành viết từ 3 đến 5 gạch đầu dòng, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `count` vào tệp `todo.js` của app Todo để đếm và in ra số lượng việc chưa xong theo đúng mẫu `Còn <số> việc chưa xong.`.

Bối cảnh: App Todo dòng lệnh chạy bằng Node 22 (JavaScript) trong terminal qua cú pháp `node todo.js <lệnh> [tham số]`. Tệp chạy chính là `todo.js` nằm ở thư mục gốc, hiện có sẵn ba lệnh `add`, `list`, `done`. Dữ liệu được lưu trong tệp `todos.json` nằm cùng thư mục với `todo.js` (chạy từ thư mục nào cũng đọc đúng tệp này) với cấu trúc JSON gồm `nextId` và mảng `tasks` chứa các công việc `{ id, title, done }` (`done: false` là chưa xong, `done: true` là đã xong); nếu `todos.json` chưa tồn tại thì xem như chưa có việc nào. Theo hợp đồng `HOP_DONG.md`, khi chạy `list`, mỗi việc hiển thị dạng `#<số> [ ] <tên việc>` (`[ ]` là chưa xong) hoặc `#<số> [x] <tên việc>` (`[x]` là đã xong), và chưa có việc nào thì in `Chưa có việc nào.`.

Ràng buộc: Chỉ sửa tệp `todo.js`, không sửa `HOP_DONG.md` hay các tệp khác. Chỉ dùng Node.js thuần với các mô-đun có sẵn (`node:fs`, `node:path`), tuyệt đối không cài thêm gói npm ngoài. Không đổi tên, vị trí hay cấu trúc lưu của `todos.json`. Lệnh `count` chỉ đọc dữ liệu, tuyệt đối không được tạo mới, ghi đè hoặc sửa đổi nội dung `todos.json`. Giữ nguyên hoàn toàn hành vi, định dạng đầu ra và mã thoát của ba lệnh cũ (`add`, `list`, `done`) cũng như quy tắc khi lệnh không hợp lệ (in một dòng nêu lý do, thoát mã 1 và giữ nguyên dữ liệu).

Tiêu chí hoàn thành:
- Trong `todos.json` có 4 việc gồm 3 việc chưa xong (`[ ]`) và 1 việc đã xong (`[x]`): chạy `node todo.js count` in ra chính xác một dòng `Còn 3 việc chưa xong.` và thoát với mã `0`.
- Chưa có tệp `todos.json` hoặc mảng `tasks` rỗng: chạy `node todo.js count` in ra chính xác một dòng `Còn 0 việc chưa xong.`, thoát với mã `0` và không tạo tệp `todos.json`.
- Mọi việc trong `todos.json` đều đã xong (ví dụ có 2 việc và cả 2 đều `[x]`): chạy `node todo.js count` in ra chính xác một dòng `Còn 0 việc chưa xong.` và thoát với mã `0`.
- Trên tệp `todos.json` đã có sẵn dữ liệu, sau khi chạy `node todo.js count`, nội dung tệp `todos.json` giữ nguyên giống hệt từng byte so với trước khi chạy.
- Chạy trên dữ liệu ban đầu chưa có `todos.json`: `node todo.js add "Đặt phòng họp"` in `Đã thêm #1: Đặt phòng họp`; `node todo.js list` in `#1 [ ] Đặt phòng họp`; `node todo.js done 1` in `Đã xong #1: Đặt phòng họp`; `node todo.js list` in `#1 [x] Đặt phòng họp`.
```

## Tự kiểm trước khi nộp

- [ ] Chạy `node kiem_khung.js bai1.md 3 5`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Có đủ bốn nhãn, đúng thứ tự.
- [ ] Mục tiêu chỉ nói một việc.
- [ ] Ràng buộc nói rõ cái gì không được đụng tới.
- [ ] Mỗi gạch ở Tiêu chí hoàn thành đọc xong biết ngay gõ lệnh gì, thấy gì thì đạt.
