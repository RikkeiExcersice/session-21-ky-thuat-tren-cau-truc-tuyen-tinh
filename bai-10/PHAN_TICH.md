# Phân tích và thiết kế: ghép hai phòng vừa đúng ngân sách cho đoàn

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `sort_rooms` | `rooms`: `list[tuple[str, int]]` (danh sách `(mã phòng, giá)` chưa xếp) | `list[tuple[str, int]]` mới xếp tăng dần theo giá, cùng giá thì theo mã phòng; giữ nguyên `rooms` gốc | - Rỗng `[]` → `[]`<br>- 1 phòng → list mới 1 phần tử<br>- 2 phòng cùng giá → xếp mã nhỏ trước, ví dụ `[("A", 500), ("B", 500)]`<br>- List gốc `rooms` không bị thay đổi thứ tự |
| `find_pair` | `sorted_rooms`: `list[tuple[str, int]]` (đã xếp theo giá); `budget`: `int` | `((lo, hi), steps)` (`tuple[tuple[int, int], int]`) với `lo < hi` và tổng giá bằng `budget` | - Rỗng hoặc 1 phòng → `(None, 0)` (vì `lo < hi` sai ngay)<br>- Không có cặp khớp → `(None, steps)` với `steps <= max(0, n - 1)`<br>- 2 phòng cùng giá khớp `budget` → `((0, 1), 1)`<br>- Nếu truyền list chưa xếp: có thể bỏ sót cặp |
| `pair_rooms` | `rooms`: `list[tuple[str, int]]`; `budget`: `int` | `str` dạng `"Ngân sách {budget}: {mã_lo} ({giá_lo}) + {mã_hi} ({giá_hi}), {steps} bước"` (phòng rẻ/mã nhỏ đứng trước) | - Rỗng hoặc 1 phòng → `"Ngân sách {budget}: không ghép được, 0 bước"`<br>- Không có cặp → `"Ngân sách {budget}: không ghép được, {steps} bước"`<br>- 2 phòng cùng giá → in mã nhỏ trước, 1 bước<br>- List `rooms` gốc giữ nguyên |
| `pair_many` | `rooms`: `list[tuple[str, int]]`; `budgets`: `list[int]` | `list[str]` gồm dòng kết quả tương ứng theo đúng thứ tự `budgets`; chỉ gọi `sort_rooms` đúng 1 lần | - `budgets` rỗng → `[]` (vẫn xếp 1 lần)<br>- `rooms` rỗng hoặc 1 phòng → mọi dòng đều `"không ghép được, 0 bước"`<br>- 20.000 phòng, 100 ngân sách → hoàn thành trong 2 giây, list `rooms` gốc giữ nguyên |

## 2. Giải thuật find_pair và lưu đồ

**Giải thuật từng bước:**

- **B1:** Khởi tạo `lo = 0`, `hi = len(sorted_rooms) - 1`, `steps = 0`.
- **B2:** Khi `lo < hi`, thực hiện:
  - **B2.1:** Tăng `steps += 1`.
  - **B2.2:** Tính `total = sorted_rooms[lo][1] + sorted_rooms[hi][1]`.
  - **B2.3:** Nếu `total == budget`, trả về `((lo, hi), steps)`.
  - **B2.4:** Nếu `total > budget`, giảm `hi -= 1` (loại phòng đắt nhất còn lại).
  - **B2.5:** Ngược lại (`total < budget`), tăng `lo += 1` (loại phòng rẻ nhất còn lại).
- **B3:** Khi vòng lặp kết thúc (`lo >= hi`) mà chưa tìm thấy, trả về `(None, steps)`.

**Lưu đồ:**

```mermaid
flowchart TD
    A["Bắt đầu: lo = 0, hi = n - 1, steps = 0"] --> B{"lo < hi?"}
    B -- "Sai" --> C["Trả về (None, steps)"]
    B -- "Đúng" --> D["steps += 1; total = giá[lo] + giá[hi]"]
    D --> E{"total == budget?"}
    E -- "Đúng" --> F["Trả về ((lo, hi), steps)"]
    E -- "Sai" --> G{"total > budget?"}
    G -- "Đúng" --> H["hi -= 1"]
    G -- "Sai" --> I["lo += 1"]
    H --> B
    I --> B
```

## 3. Chạy tay ngân sách 1310

Danh sách phòng sau khi xếp bằng `sort_rooms`:

`0: ("P102", 450)`, `1: ("P305", 520)`, `2: ("P204", 610)`, `3: ("P101", 700)`, `4: ("P407", 780)`, `5: ("P306", 890)`, `6: ("P203", 950)`

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
|---|---|---|---|---|---|
| 1 | 0 (P102, 450) | 6 (P203, 950) | 1400 | 1400 > 1310 | `hi` → 5 |
| 2 | 0 (P102, 450) | 5 (P306, 890) | 1340 | 1340 > 1310 | `hi` → 4 |
| 3 | 0 (P102, 450) | 4 (P407, 780) | 1230 | 1230 < 1310 | `lo` → 1 |
| 4 | 1 (P305, 520) | 4 (P407, 780) | 1300 | 1300 < 1310 | `lo` → 2 |
| 5 | 2 (P204, 610) | 4 (P407, 780) | 1390 | 1390 > 1310 | `hi` → 3 |
| 6 | 2 (P204, 610) | 3 (P101, 700) | 1310 | 1310 == 1310 | Dừng, trả `((2, 3), 6)` |

Kết quả: `Ngân sách 1310: P204 (610) + P101 (700), 6 bước`.

## 4. Vì sao bỏ được một đầu; ví dụ chưa xếp cho kết quả sai

- **Vì sao khi tổng lớn hơn ngân sách thì bỏ được phòng đắt nhất còn lại (`hi`):**
  Trong đoạn đang xét `[lo..hi]`, mọi phòng `k` nằm giữa `lo` và `hi` đều có giá **lớn hơn hoặc bằng** giá của phòng `lo` (phòng rẻ nhất còn lại). Nếu ghép phòng `hi` với phòng rẻ nhất `lo` mà tổng đã lớn hơn `budget`, thì ghép phòng `hi` với bất kỳ phòng `k` nào khác trong `[lo..hi - 1]` đều cho tổng lớn hơn hoặc bằng `giá[lo] + giá[hi] > budget`. Do đó phòng `hi` chắc chắn không thể thuộc bất kỳ cặp hợp lệ nào và có thể loại bỏ an toàn bằng cách giảm `hi -= 1`.
- **Câu trong lập luận cần dữ liệu đã xếp tăng dần:**
  Câu *"mọi phòng `k` trong `[lo..hi - 1]` đều có giá lớn hơn hoặc bằng giá của phòng `lo`"* chỉ đúng khi danh sách đã được xếp tăng dần theo giá.
- **Ví dụ 3 phòng chưa xếp cho kết quả sai:**
  Cho `rooms = [("P1", 800), ("P2", 500), ("P3", 600)]` và `budget = 1100`. Cặp đúng là `P2 (500) + P3 (600) = 1100`.
  Nếu chạy `find_pair` trực tiếp khi chưa xếp:
  - Bước 1: `lo = 0 (800)`, `hi = 2 (600)`, tổng `1400 > 1100` → giảm `hi` xuống `1` (loại nhầm `P3 (600)`).
  - Bước 2: `lo = 0 (800)`, `hi = 1 (500)`, tổng `1300 > 1100` → giảm `hi` xuống `0`.
  - Vòng lặp kết thúc (`lo == hi`) và trả `(None, 2)`, bỏ sót cặp hợp lệ.

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `ROOMS` chưa xếp theo giá, `budget = 1310` (Bẫy 1 & 2) | `"Ngân sách 1310: P204 (610) + P101 (700), 6 bước"`, `ROOMS[0]` vẫn là `('P101', 700)` | `"Ngân sách 1310: P204 (610) + P101 (700), 6 bước"`, `ROOMS[0] == ('P101', 700)` |
| `[("P501", 700)]`, `budget = 1400` (Bẫy 3 — 1 phòng) | `"Ngân sách 1400: không ghép được, 0 bước"` | `"Ngân sách 1400: không ghép được, 0 bước"` |
| `[("P502", 700), ("P501", 700)]`, `budget = 1400` (Bẫy 3 — 2 phòng cùng giá) | `"Ngân sách 1400: P501 (700) + P502 (700), 1 bước"` | `"Ngân sách 1400: P501 (700) + P502 (700), 1 bước"` |
| `[]`, `budget = 1400` (Bẫy 4 — rỗng) | `"Ngân sách 1400: không ghép được, 0 bước"` | `"Ngân sách 1400: không ghép được, 0 bước"` |
| `ROOMS`, `budget = 1040` (Bẫy 4 — không có cặp) | `"Ngân sách 1040: không ghép được, 6 bước"` | `"Ngân sách 1040: không ghép được, 6 bước"` |
| 20.000 phòng, 100 ngân sách (99 ngân sách không khớp + 1 khớp) (Bẫy 5 — dữ liệu lớn) | 100 dòng, 99 dòng đầu kết thúc bằng `"không ghép được, 19999 bước"`, dòng cuối tìm thấy cặp, xong < 2 giây và chỉ gọi `sort_rooms` 1 lần | Đạt (toàn bộ 6 test `pytest -q` xanh trong ~0,75 giây) |

## 6. Độ phức tạp

Gọi $n$ là số phòng và $q$ là số ngân sách trong `pair_many(rooms, budgets)`:

- **Giải pháp xếp 1 lần + hai con trỏ (`pair_many`):**
  - Thời gian: sắp xếp `rooms` 1 lần tốn $O(n \log n)$; mỗi ngân sách dùng hai con trỏ đi tối đa $n - 1$ bước tốn $O(n)$. Tổng thời gian là $O(n \log n + q \cdot n)$.
  - Bộ nhớ phụ: $O(n)$ cho bản sao danh sách phòng đã xếp (và $O(q)$ cho danh sách chuỗi kết quả); `find_pair` chỉ dùng $O(1)$ bộ nhớ phụ.
- **So với cách xếp lại trong từng yêu cầu:**
  - Nếu gọi `sort_rooms` cho từng ngân sách, thời gian là $O(q \cdot n \log n)$. Với $n = 20\,000, q = 100$, phải sắp xếp lại danh sách 20.000 phòng tới 100 lần thay vì 1 lần, lãng phí lớn thời gian CPU.
- **So với vét cạn (duyệt mọi cặp phòng cho từng ngân sách):**
  - Mỗi ngân sách tốn $O(n^2)$, nên $q$ ngân sách tốn $O(q \cdot n^2)$. Với $n = 20\,000, q = 100$, số phép tính lên tới khoảng $2 \times 10^{10}$, vượt xa giới hạn 2 giây.
