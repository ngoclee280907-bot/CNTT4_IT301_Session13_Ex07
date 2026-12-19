# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

Ban đầu, các quận đều có list rỗng nhưng thực tế lại dùng chung một list.

| Chuyến | groups sau chuyến |
|---|---|
| Ban đầu | Ba Đình: [], Cầu Giấy: [], Hai Bà Trưng: [] |
| CX101 | Các quận đều có [CX101] |
| CX102 | Các quận đều có [CX101, CX102] |
| CX103 | Các quận đều có [CX101, CX102, CX103] |
| CX104 | Các quận giữ list chung, Khác: [CX104] |
| CX105 | Các quận đều có [CX101, CX102, CX103, CX105], Khác: [CX104] |
| CX106 | Các quận đều có [CX101, CX102, CX103, CX105, CX106], Khác: [CX104] |
| CX107 | Các quận giữ list chung, Khác: [CX107] |

## 2. Vì sao các quận dùng chung list

Do `dict.fromkeys(districts, [])` chỉ tạo một list rồi gán cho tất cả các quận. Vì vậy, khi thêm chuyến vào một quận thì các quận khác cũng thay đổi.

Có thể dùng `id()` để kiểm tra. Nếu id của ba quận giống nhau thì chứng tỏ chúng đang dùng chung một list.

Em sửa bằng cách tạo list riêng cho từng quận:

```python
groups = {district: [] for district in districts}
```

## 3. Lỗi của khóa "Khác"

Dòng `groups["Khác"] = [code]` tạo list mới mỗi lần gặp chuyến ngoài danh sách. Vì vậy dữ liệu cũ bị ghi đè và chỉ còn chuyến cuối cùng.

Em sửa thành:

```python
groups.setdefault("Khác", []).append(code)
```

Cách này giúp thêm chuyến mới vào list cũ mà không làm mất dữ liệu trước đó.

## 4. max(groups, key=len) so sánh gì

Lệnh này so sánh độ dài tên quận chứ không so sánh số chuyến. Vì vậy có thể chọn quận có tên dài nhất dù quận đó không có chuyến nào.

Cần dùng `len(codes)` để so sánh số chuyến của từng quận.

## 5. Quy tắc khi bằng nhau

Nếu hai quận có số chuyến bằng nhau thì chọn quận đứng trước.

Em dùng dấu `>` để giữ lại quận được tìm thấy trước đó. Nếu dùng `>=` thì quận đứng sau sẽ được chọn khi bằng số chuyến.

## 6. Độ phức tạp

Gọi n là số chuyến và k là số quận.

- Tạo dict mất O(k).
- Duyệt các chuyến mất O(n).
- Kiểm tra khóa trong dict trung bình mất O(1).
- Tìm quận có nhiều chuyến nhất mất O(k).

Vậy tổng độ phức tạp trung bình là O(n + k).

## 7. Thứ tự khóa

Các quận vẫn giữ đúng thứ tự trong danh sách `districts`. Khóa `"Khác"` chỉ được thêm khi gặp chuyến ngoài danh sách đầu tiên.

Python giữ thứ tự thêm khóa nên `"Khác"` nằm sau các quận ban đầu.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Không có chuyến | Các quận có list rỗng | Đúng |
| Tất cả chuyến ngoài danh sách | Các chuyến được gom vào Khác | Đúng |
| Danh sách quận rỗng | Các chuyến được gom vào Khác | Đúng |
| Hai quận có số chuyến bằng nhau | Chọn quận đứng trước | Đúng |
| Quận có tên dài nhất nhưng ít chuyến nhất | Chọn quận có nhiều chuyến | Đúng |

Nếu `groups` rỗng thì hàm `busiest(groups)` trả về `None`.

