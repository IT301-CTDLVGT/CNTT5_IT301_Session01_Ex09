# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | `text: str` (chuỗi thời điểm đặt đơn dạng `"HH:MM"`) | `int` trong khoảng `0..23` (ví dụ `"20:15"` trả về `20`, `"00:00"` trả về `0`) | **Bẫy 1** (thừa khoảng trắng 2 đầu, ví dụ `" 09:05 "`): vẫn trả về `9`.<br>**Bẫy 2** (sai định dạng hoặc ngoài khoảng như `"24:10"`, `"07:60"`, `"9:05"`, `"ab:cd"`, `""`, `"12-30"`, `"123:4"`): trả về `None`, không gây lỗi dừng chương trình. |
| `count_by_hour(times)` | `times: list[str]` (danh sách chuỗi thời điểm đặt đơn trong ngày) | `tuple[list[int], int]` gồm list đúng 24 phần tử (`counts[h]` là số đơn của khung giờ `h`, từ `0` đến `23`) và số dòng lỗi (`0` nếu không có dòng sai) | **Bẫy 1**: dòng thừa khoảng trắng vẫn được cộng vào đúng ô giờ.<br>**Bẫy 2**: mỗi dòng không hợp lệ bị bỏ qua và tăng biến đếm lỗi thêm `1`.<br>**Bẫy 5** (danh sách rỗng `[]` hoặc toàn dòng lỗi): trả về `([0]*24, 0)` hoặc `([0]*24, len(times))`. |
| `peak_hour_message(times)` | `times: list[str]` (danh sách chuỗi thời điểm đặt đơn trong ngày) | `str` theo dạng `"Giờ cao điểm: HH:00 - HH:59 (k đơn). Bỏ qua m dòng lỗi."` | **Bẫy 1 & 2**: vẫn đếm đúng dòng thừa khoảng trắng, bỏ qua dòng sai và hiển thị đúng số dòng lỗi `m`.<br>**Bẫy 3** (hai khung giờ nhiều đơn bằng nhau): chọn khung giờ sớm hơn (ví dụ `08:00 - 08:59` thay vì `13:00 - 13:59`).<br>**Bẫy 4** (giờ có 1 chữ số như `0`, `8`): hiển thị đủ 2 chữ số (`00:00 - 00:59`, `08:00 - 08:59`).<br>**Bẫy 5** (không có đơn hợp lệ): trả về `"Chưa có đơn hàng hợp lệ. Bỏ qua m dòng lỗi."`. |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

Một ngày chỉ có đúng 24 khung giờ tròn cố định từ `0` (`00:00 - 00:59`) đến `23` (`23:00 - 23:59`). Để xác định khung giờ nhiều đơn nhất, ta chỉ cần biết tổng số đơn rơi vào từng giờ, không cần lưu phút đặt cụ thể hay danh sách từng đơn hàng.

Vì tập giá trị của giờ cố định và nhỏ (24 giá trị), ta tạo một list `counts` gồm đúng 24 số nguyên khởi tạo bằng `0`, trong đó chỉ số `h` tương ứng trực tiếp với khung giờ `h`. Mỗi lần đọc một dòng hợp lệ ở giờ `h`, chỉ cần tăng `counts[h]` lên `1` rồi bỏ qua chuỗi ban đầu. Khi duyệt xong danh sách, chỉ cần quét qua 24 ô này là tìm được giờ cao điểm.

Với danh sách chạy thử `["20:15", " 09:05 ", "20:47", "13:30", "24:10", "21:02", "07:60", "20:59", "9:05", "13:01", "21:40"]` (có 3 dòng lỗi bị bỏ qua là `"24:10"`, `"07:60"`, `"9:05"`), các ô khác 0 trong 24 ô đếm là:

| Giờ | Số đơn |
|---|---|
| 9 (`09:00 - 09:59`) | 1 |
| 13 (`13:00 - 13:59`) | 2 |
| 20 (`20:00 - 20:59`) | 3 |
| 21 (`21:00 - 21:59`) | 2 |

(20 ô còn lại đều bằng `0`.)

## 3. Các bước kiểm tra trong parse_hour

Thứ tự kiểm tra một chuỗi `text` trong `parse_hour(text)`:

1. Kiểm tra kiểu dữ liệu: nếu `text` không phải `str` thì trả về `None`.
2. Xóa khoảng trắng hai đầu bằng `cleaned = text.strip()`.
3. Kiểm tra độ dài: nếu `len(cleaned) != 5` thì trả về `None`.
4. Kiểm tra dấu ngăn cách: nếu `cleaned[2] != ":"` thì trả về `None`.
5. Tách phần giờ `cleaned[:2]` và phần phút `cleaned[3:]`; kiểm tra cả chuỗi là ký tự ASCII và hai phần đều là chữ số (`cleaned.isascii()`, `isdigit()`), nếu không trả về `None`.
6. Chuyển hai phần sang số nguyên: `hour = int(cleaned[:2])`, `minute = int(cleaned[3:])`.
7. Kiểm tra miền giá trị: nếu `0 <= hour <= 23` và `0 <= minute <= 59` thì trả về `hour`, ngược lại trả về `None`.

**Vì sao phải kiểm tra độ dài và dấu `:` trước khi gọi `int()`?**

- Nếu không kiểm tra độ dài bằng 5 trước: chuỗi rỗng `""` hoặc quá ngắn khi truy cập `cleaned[2]` sẽ văng lỗi `IndexError`, cắt chuỗi ra chuỗi rỗng làm `int("")` văng `ValueError`. Ngoài ra, các chuỗi thiếu số 0 ở đầu như `"9:05"` hoặc thừa ký tự như `"20:150"` sẽ bị cắt lệch hoặc nhận nhầm nếu tách theo dấu `:`.
- Nếu không kiểm tra `cleaned[2] == ":"` trước: chuỗi 5 ký tự nhưng sai dấu ngăn cách như `"12-30"` vẫn có `cleaned[:2] == "12"` và `cleaned[3:] == "30"`, nếu gọi `int()` luôn sẽ nhận nhầm là giờ `12` hợp lệ; còn chuỗi như `"123:4"` cắt ra `":4"` sẽ làm `int()` ném `ValueError`.
- Kiểm tra chữ số ASCII trước khi gọi `int()` cũng giúp không bị văng lỗi ở chuỗi như `"ab:cd"`, đồng thời loại các chuỗi có dấu hoặc khoảng trắng bên trong mà `int()` vẫn chuyển được (như `"+9:05"` hay `"1 :05"`).

## 4. Mã giả của peak_hour_message

```text
Hàm peak_hour_message(times):
    counts, invalid_count = count_by_hour(times)

    best_hour = -1
    max_orders = 0

    Với hour chạy từ 0 đến 23:
        Nếu counts[hour] > max_orders:
            max_orders = counts[hour]
            best_hour = hour

    Nếu max_orders == 0:
        Trả về "Chưa có đơn hàng hợp lệ. Bỏ qua {invalid_count} dòng lỗi."

    hh = định dạng best_hour đủ 2 chữ số (thêm 0 ở đầu nếu nhỏ hơn 10)
    Trả về "Giờ cao điểm: {hh}:00 - {hh}:59 ({max_orders} đơn). Bỏ qua {invalid_count} dòng lỗi."
```

**Chỗ bảo đảm chọn khung giờ sớm hơn khi bằng nhau:** vòng lặp duyệt `hour` tăng dần từ `0` đến `23` kết hợp điều kiện so sánh **lớn hơn hẳn** (`counts[hour] > max_orders`, không dùng `>=`). Khi gặp một khung giờ phía sau có số đơn bằng `max_orders`, điều kiện không thỏa nên `best_hour` không bị cập nhật lại, giữ nguyên khung giờ sớm hơn tìm thấy trước đó.

## 5. Độ phức tạp

Gọi `n` là số dòng trong danh sách `times`.

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1) | O(1) |
| `count_by_hour` | O(n) | O(1) |
| `peak_hour_message` | O(n) | O(1) |

- `parse_hour` xử lý một chuỗi thời điểm ngắn cố định nên mỗi lần gọi là O(1) theo `n` về cả thời gian lẫn bộ nhớ phụ.
- `count_by_hour` duyệt qua `n` dòng đúng 1 lần nên thời gian là O(n); luôn chỉ dùng 1 list cố định 24 ô và 1 biến đếm lỗi nên bộ nhớ phụ là O(1).
- `peak_hour_message` gọi `count_by_hour` tốn O(n), rồi duyệt cố định 24 ô tốn O(24) = O(1), nên tổng thời gian là O(n) và bộ nhớ phụ là O(1).

So với cách lưu tất cả các giờ rồi sắp xếp:

- **Về thời gian:** Lưu giờ hợp lệ vào một list rồi sắp xếp mất O(n log n) (chưa kể một lượt duyệt O(n) sau đó để đếm tần suất), trong khi cách 24 ô đếm chỉ duyệt một lần hết O(n). Khi gian hàng có hàng trăm nghìn đơn và chạy báo cáo đồng thời cho nhiều shop, O(n) nhanh hơn đáng kể.
- **Về bộ nhớ phụ:** Cách lưu tất cả các giờ phải tạo list chứa tối đa `n` phần tử nên tốn O(n) bộ nhớ phụ. Cách 24 ô đếm chỉ giữ cố định 24 ô nguyên bất kể `n` lớn đến đâu, nên bộ nhớ phụ là O(1).

## 6. Thêm khung giờ vắng nhất

- **Cần thêm vào thiết kế:** Không phải thay đổi `parse_hour` hay `count_by_hour`, vì list 24 ô `counts` đã giữ đầy đủ số đơn của mọi khung giờ. Trong phần tìm kết quả (ở `peak_hour_message`), ngay trong vòng lặp duyệt `hour` từ `0` đến `23`, ta thêm hai biến `quiet_hour = -1` và `min_orders = None`. Với những khung giờ có ít nhất 1 đơn (`counts[hour] > 0`), nếu `min_orders is None` hoặc `counts[hour] < min_orders` thì cập nhật `min_orders = counts[hour]` và `quiet_hour = hour`. Dùng dấu `<` khi duyệt từ `0` đến `23` giúp xử lý đồng nhất trường hợp hai giờ vắng bằng nhau (chọn giờ sớm hơn). Khi `max_orders > 0`, ghép thêm khung giờ vắng nhất (định dạng `quiet_hour:02d`) vào thông báo trả về; nếu không có đơn hợp lệ thì vẫn trả về thông báo chưa có đơn.
- **Độ phức tạp có thay đổi không?** Không đổi. Vòng lặp tìm min/max vẫn chỉ chạy cố định 24 lần (O(1)) nên tổng thời gian vẫn là **O(n)**; chỉ thêm 2 biến nguyên nên bộ nhớ phụ vẫn là **O(1)**.
