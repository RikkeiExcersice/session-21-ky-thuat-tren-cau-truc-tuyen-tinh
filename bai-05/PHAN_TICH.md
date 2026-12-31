# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

Với `amounts = [900, 350, 1250, 600, 350, 800]` và `transfer = 700`:

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---|---|---|---|
| 0 | 900 | `[900]` | -200 | Không |
| 1 | 350 | `[900, 350]` | 350 | Có (`seen.index(350) == 1`) → trả `((1, 1), 2)` và dừng |

## 2. Lỗi ghép một đơn với chính nó

- **Dòng gây lỗi:** `seen.append(amounts[j])` đặt trước dòng tính `need = transfer - amounts[j]` và câu lệnh kiểm tra `if need in seen:`.
- **Trái với bước nào của giải thuật:** Trái với thứ tự **B4 → B5** (nguyên tắc *tra trước, ghi sau*). Ở B4, `seen` chỉ được chứa các khoản đứng trước chỉ số `j`; chỉ sau khi tra không thấy thì B5 mới ghi khoản đang xét vào `seen`. Do ghi trước khi tra, phần tử `amounts[j]` tự nhìn thấy chính nó trong `seen` khi `need == amounts[j]` (tức `transfer == 2 * amounts[j]`).
- **Vì sao khoản 1500 và 1600 không lộ ra lỗi này:**
  - Với khoản chuyển `1500`, không có đơn nào trong sổ bằng `1500 / 2 = 750`, nên không bao giờ xảy ra `need == amounts[j]`.
  - Với khoản chuyển `1600`, đơn có giá trị `1600 / 2 = 800` nằm ở cuối sổ (`j = 5`), trong khi cặp hợp lệ `(1, 2)` (`350 + 1250`) đã được tìm thấy sớm ở `j = 2` và hàm dừng trước khi chạm tới `j = 5`.

## 3. Vì sao một vòng lặp mà vẫn O(n²)

- Với sổ `n = 60.000` đơn không có cặp nào khớp, ở vòng lặp thứ `j` (`j` từ `0` đến `59.999`), sau khi `seen.append(amounts[j])`, danh sách `seen` có `j + 1` phần tử. Phép kiểm tra `need in seen` trên `list` phải dò tuần tự toàn bộ `j + 1` phần tử để kết luận không thấy.
- Tổng số phép so sánh trong các lần `need in seen` là:
  $$1 + 2 + \dots + 60\,000 = \frac{60\,000 \times 60\,001}{2} = 1\,800\,030\,000 \text{ (khoảng 1,8 tỷ phép so sánh)}$$
  *(Ngay cả khi sửa đúng thứ tự tra trước ghi sau mà vẫn giữ `seen` là `list`, tổng vẫn là $0 + 1 + \dots + 59\,999 = 1\,799\,970\,000$, vẫn xấp xỉ 1,8 tỷ phép so sánh.)*
- Dù hàm chỉ có một vòng `for`, bên trong vòng lặp lại gọi thao tác `need in seen` có chi phí tuyến tính $O(j)$ trên `list` (và `seen.index(need)` cũng tốn $O(n)$). Cộng dồn qua $n$ vòng lặp cho tổng thời gian $O(n^2)$.

## 4. Ghi gì vào từ điển

- Sau khi đổi `seen` sang `dict`, phải ghi `seen[amounts[j]] = j` (ánh xạ **số tiền → vị trí trong sổ**) thay vì chỉ lưu số tiền (như `set`), vì đặc tả yêu cầu trả về **đúng cặp chỉ số gốc `(i, j)`** để kế toán đánh dấu hai đơn đã thu.
- Khi `need in seen` đúng, ta lấy ngay vị trí `i = seen[need]` trong thời gian trung bình $O(1)$ mà không phải quét lại sổ.

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

Với `amounts = [900, 350, 1250, 600, 350, 800]` và `transfer = 700`:

| j | amounts[j] | seen lúc tra | need | Có trong seen? | Hành động |
|---|---|---|---|---|---|
| 0 | 900 | `{}` | -200 | Không | Ghi `seen[900] = 0` |
| 1 | 350 | `{900: 0}` | 350 | Không | Ghi `seen[350] = 1` |
| 2 | 1250 | `{900: 0, 350: 1}` | -550 | Không | Ghi `seen[1250] = 2` |
| 3 | 600 | `{900: 0, 350: 1, 1250: 2}` | 100 | Không | Ghi `seen[600] = 3` |
| 4 | 350 | `{900: 0, 350: 1, 1250: 2, 600: 3}` | 350 | Có (`seen[350] == 1`) | Trả `((1, 4), 5)` |

- Hàm dừng ở `j = 4`, trả về `((1, 4), 5)` (tương ứng đơn 1 và đơn 4, đã xét 5 khoản).

## 6. Sổ có nhiều đơn cùng số tiền

- Với sổ có hai đơn cùng `350` ở vị trí `1` và `4`: khi vòng lặp tới `j = 4`, `seen[350]` đang có giá trị là `1` (vị trí của đơn `350` đầu tiên được ghi ở vòng `j = 1`).
- Nếu sổ có ba đơn cùng `350` (giả sử ở các vị trí $i_1 < i_2 < i_3$) và khoản chuyển là `700`: khi duyệt tới `j = i_2`, hàm tra `need = 350`, thấy ngay `seen[350] == i_1` nên dừng và trả về cặp `(i_1, i_2)` (hai đơn `350` đầu tiên), không cần duyệt tới đơn thứ ba.

## 7. Độ phức tạp, so với hai con trỏ

- **Độ phức tạp sau khi sửa:**
  - Thời gian: trung bình $O(n)$ vì duyệt sổ tối đa một lượt, mỗi lần tra `need in seen`, đọc `seen[need]` và gán `seen[amounts[j]] = j` trên `dict` đều trung bình $O(1)$.
  - Bộ nhớ phụ: $O(n)$ để lưu tối đa $n$ cặp `(số tiền: vị trí)` trong từ điển `seen`.
- **Vì sao không xếp sổ rồi dùng hai con trỏ:**
  - Xếp lại `amounts` sẽ làm **mất thứ tự ghi sổ ban đầu** (vị trí `i, j` kế toán cần đánh dấu bị xáo trộn).
  - Nếu muốn giữ vị trí gốc bằng cách tạo bản sao kèm chỉ số `(số tiền, vị trí)` rồi xếp thì vẫn tốn $O(n)$ bộ nhớ phụ nhưng mất $O(n \log n)$ thời gian, chậm hơn bảng băm $O(n)$ khi đối soát một lần.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `amounts = []`, `transfer = 1500` (sổ rỗng) | `(None, 0)` | `(None, 0)` |
| `amounts = [900]`, `transfer = 1800` (một đơn) | `(None, 1)` | `(None, 1)` |
| `amounts = [900, 900]`, `transfer = 1800` (hai đơn cùng số tiền) | `((0, 1), 2)` | `((0, 1), 2)` |
| `amounts = [900, 350, 1250, 600, 350, 800]`, `transfer = 1800` (bằng hai lần một đơn duy nhất) | `(None, 6)` | `(None, 6)` |
| `amounts = [100, 200, 400]`, `transfer = 900` (không có cặp) | `(None, 3)` | `(None, 3)` |
