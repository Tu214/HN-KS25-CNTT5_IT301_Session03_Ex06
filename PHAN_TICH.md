## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | Lựa chọn `1`/`2` (`str`), số giao dịch `k` (`str`) nếu chọn `2` | `1`: `<mã> \| <THU/CHI> \| <tiền> \| số dư <tiền>` từng dòng<br>`2`: `<mã> \| <THU/CHI> \| <tiền>` (`k` giao dịch mới nhất trước) | `k` sai: `Lỗi: Số giao dịch phải là số nguyên dương`<br>Sổ rỗng: `Chưa có giao dịch nào.`<br>Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 2 | Loại (`str`), số tiền (`str`) | `Đã ghi <mã>. Số dư: <tiền>` | Loại sai: `Lỗi: Loại giao dịch phải là THU hoặc CHI`<br>Tiền sai: `Lỗi: Số tiền phải là số nguyên dương`<br>Chi vượt quỹ: `Lỗi: Không đủ tiền trong quỹ: số dư <tiền>` |
| 3 (2 báo cáo) | Lựa chọn `1`/`2` (`str`) | `1`: `Tổng thu: <tiền> \| Tổng chi: <tiền> \| Số dư: <tiền>`<br>`2`: danh sách đánh số `1..3` các khoản chi lớn nhất | Chưa có khoản chi: `Chưa có khoản chi nào.`<br>Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 4 | Không nhập thêm | Bảng `n \| tính số dư (ms) \| getsizeof list sổ (byte)` cho `20000, 40000, 80000` | Không có |
| Menu chính, menu phụ | Lựa chọn `1-5` ở menu chính; `1-2` ở menu phụ | Thực thi chức năng; chọn `5` in `Chốt ca với số dư <tiền>. Tạm biệt!` và thoát | Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`<br>Menu phụ sai: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. Khởi tạo `book = make_book()`, lặp in menu chính và đọc lựa chọn `1-5`.
2. Chọn `1`: nếu `1` duyệt một lượt tính số dư từng dòng và in; nếu `2` kiểm tra `k` nguyên dương (lỗi in `Lỗi: Số giao dịch phải là số nguyên dương`), lấy tối đa `k` phần tử cuối đảo ngược và in; khác in `Lựa chọn không hợp lệ.`.
3. Chọn `2`: chuẩn hóa loại `THU`/`CHI`, kiểm tra số tiền nguyên dương và kiểm tra `CHI <= số dư hiện tại`; hợp lệ thì ghi vào cuối `book` và in xác nhận, lỗi thì in `Lỗi: ...` và giữ nguyên `book`.
4. Chọn `3`: nếu `1` tính tổng thu, tổng chi, số dư cuối và in; nếu `2` lọc khoản `CHI`, sắp xếp giảm dần giữ thứ tự gốc khi bằng nhau, lấy tối đa 3 khoản và in (hoặc `Chưa có khoản chi nào.` nếu rỗng); khác in `Lựa chọn không hợp lệ.`.
5. Chọn `4`: gọi `benchmark((20000, 40000, 80000))` và in bảng thời gian + `sys.getsizeof(book)` + tỉ lệ thời gian so với mức `n` trước.
6. Chọn `5`: in `Chốt ca với số dư <tiền>. Tạm biệt!` và thoát; nhập sai ở menu chính in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Hai cách tính số dư từng dòng

| Cách | Số phép cộng với n giao dịch | Big-O | Ước tính với 40.000 |
|---|---|---|---|
| Cộng lại từ đầu cho mỗi dòng | $\frac{n(n + 1)}{2}$ | $O(n^2)$ | Khoảng `800.000.000` phép cộng (~vài chục giây, dễ đứng hình) |
| Một lượt duyệt | $n$ | $O(n)$ | `40.000` phép cộng (~vài mili-giây) |

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: *(điền phiên bản Python và cấu hình máy của bạn khi chạy thực tế)*

| n | Tính số dư (ms) | getsizeof list sổ (byte) |
|---|---|---|
| 20.000 | *(điền số đo)* | *(điền số đo)* |
| 40.000 | *(điền số đo)* | *(điền số đo)* |
| 80.000 | *(điền số đo)* | *(điền số đo)* |

Nhận xét: Khi `n` gấp đôi, thời gian tính số dư tăng khoảng `~2.0` lần (khớp độ phức tạp $O(n)$) và `sys.getsizeof` của list sổ cũng tăng xấp xỉ gấp đôi do mảng con trỏ mở rộng theo số phần tử. `sys.getsizeof(book)` **không** tính bộ nhớ của các list con `[mã, loại, tiền]` bên trong mà chỉ tính kích thước bản thân đối tượng `list` ngoài cùng và các tham chiếu con trỏ tới từng phần tử.
```[cite: 11, 12, 13, 14, 15]