# Phân tích và thiết kế: ghép hai phòng vừa đúng ngân sách cho đoàn

## 1. Input / Output

| Hàm                               | Đầu vào (kiểu dữ liệu)                                   | Trả về khi hợp lệ                                                               | Trả về trong các bẫy                                                                                                                                  |
| --------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sort_rooms(rooms)`               | `rooms`: list các tuple `(mã_phòng: str, giá: int)`      | Trả về list mới được sắp xếp tăng dần theo giá, cùng giá thì theo mã phòng.     | List rỗng trả về `[]`. List chỉ có một phòng vẫn trả về list chứa phòng đó. Không làm thay đổi list gốc.                                              |
| `find_pair(sorted_rooms, budget)` | `sorted_rooms`: list phòng đã sắp xếp; `budget`: int     | Trả về `((lo, hi), steps)` với `lo < hi`, hai phòng có tổng giá bằng ngân sách. | Không tìm thấy trả về `(None, steps)`. List rỗng hoặc một phòng trả về `(None, 0)`. Hai phòng cùng giá vẫn ghép được nếu là hai phòng khác nhau.      |
| `pair_rooms(rooms, budget)`       | `rooms`: list tuple phòng chưa sắp xếp; `budget`: int    | Trả về chuỗi chứa ngân sách, mã phòng, giá phòng và số bước tìm kiếm.           | Không tìm được cặp trả về chuỗi `Ngân sách ...: không ghép được, ... bước`. List rỗng hoặc một phòng có số bước bằng 0. Không thay đổi list gốc.      |
| `pair_many(rooms, budgets)`       | `rooms`: list tuple phòng; `budgets`: list các số nguyên | Trả về list các chuỗi kết quả theo đúng thứ tự ngân sách đầu vào.               | Nếu không có phòng hoặc chỉ có một phòng, tất cả kết quả đều không ghép được với 0 bước. Nếu budgets rỗng, trả về `[]`. Chỉ gọi `sort_rooms` một lần. |

### Ví dụ

Đầu vào:

```python
rooms = [
    ("P101", 700),
    ("P102", 450),
    ("P203", 950),
    ("P204", 610)
]

budget = 1310
```

Kết quả:

```text
Ngân sách 1310: P204 (610) + P101 (700), 2 bước
```

Lưu ý: Kết quả này có 2 bước vì danh sách chỉ có 4 phòng, khác với kịch bản 7 phòng ở phần 3.

---

## 2. Giải thuật find_pair và lưu đồ

### 2.1. Ý tưởng thuật toán

Sử dụng thuật toán **Two Pointers (hai con trỏ)** để tìm hai phòng có tổng giá đúng bằng ngân sách.

Điều kiện bắt buộc: Danh sách phòng phải được sắp xếp tăng dần theo giá trước khi tìm kiếm.

Khởi tạo:

- `left = 0`: con trỏ trái, đứng tại phòng rẻ nhất.
- `right = len(sorted_rooms) - 1`: con trỏ phải, đứng tại phòng đắt nhất.
- `steps = 0`: biến đếm số lần tính tổng hai phòng.

### 2.2. Các bước thực hiện

**B1:** Khởi tạo hai con trỏ `left` và `right` ở hai đầu danh sách.

**B2:** Kiểm tra điều kiện `left < right`. Nếu sai, kết thúc vì không còn đủ hai phòng khác nhau để ghép.

**B3:** Tính tổng giá của hai phòng:

```python
total = sorted_rooms[left][1] + sorted_rooms[right][1]
```

Tăng biến đếm:

```python
steps += 1
```

**B4:** So sánh tổng giá với ngân sách:

- Nếu `total == budget`: tìm thấy cặp phòng, trả về `(left, right), steps`.
- Nếu `total < budget`: tăng `left` lên 1.
- Nếu `total > budget`: giảm `right` xuống 1.

**B5:** Quay lại B2 và tiếp tục cho đến khi tìm được cặp hoặc hai con trỏ gặp nhau.

**B6:** Nếu kết thúc vòng lặp mà không tìm được cặp, trả về `None, steps`.

### 2.3. Mã giả

```text
FUNCTION find_pair(sorted_rooms, budget):

    left = 0
    right = length(sorted_rooms) - 1
    steps = 0

    WHILE left < right:

        total = giá phòng left + giá phòng right
        steps = steps + 1

        IF total == budget:
            RETURN (left, right), steps

        ELSE IF total < budget:
            left = left + 1

        ELSE:
            right = right - 1

    RETURN None, steps
```

### 2.4. Lưu đồ thuật toán

```mermaid
flowchart TD
    A([Bắt đầu]) --> B["left = 0<br/>right = n - 1<br/>steps = 0"]
    B --> C{"left < right?"}
    C -- Không --> H["Trả về None, steps"]
    C -- Có --> D["total = giá[left] + giá[right]<br/>steps += 1"]
    D --> E{"total == budget?"}
    E -- Có --> I["Trả về (left, right), steps"]
    E -- Không --> F{"total < budget?"}
    F -- Có --> G["left += 1"]
    F -- Không --> J["right -= 1"]
    G --> C
    J --> C
    H --> K([Kết thúc])
    I --> K
```

---

## 3. Chạy tay ngân sách 1310

### 3.1. Danh sách phòng ban đầu

```python
rooms = [
    ("P101", 700),
    ("P102", 450),
    ("P203", 950),
    ("P204", 610),
    ("P305", 520),
    ("P306", 890),
    ("P407", 780)
]
```

### 3.2. Danh sách sau khi sắp xếp

Sắp xếp tăng dần theo giá bằng `sorted(rooms, key=by_price)`:

| Chỉ số | Mã phòng | Giá phòng |
| -----: | -------- | --------: |
|      0 | P102     |       450 |
|      1 | P305     |       520 |
|      2 | P204     |       610 |
|      3 | P101     |       700 |
|      4 | P407     |       780 |
|      5 | P306     |       890 |
|      6 | P203     |       950 |

Ngân sách cần tìm: **1310**.

### 3.3. Bảng chạy tay

| Bước |      lo |      hi | Tổng | So với ngân sách | Dịch      |
| ---: | ------: | ------: | ---: | ---------------- | --------- |
|    1 | 0 (450) | 6 (950) | 1400 | Lớn hơn 1310     | `hi -= 1` |
|    2 | 0 (450) | 5 (890) | 1340 | Lớn hơn 1310     | `hi -= 1` |
|    3 | 0 (450) | 4 (780) | 1230 | Nhỏ hơn 1310     | `lo += 1` |
|    4 | 1 (520) | 4 (780) | 1300 | Nhỏ hơn 1310     | `lo += 1` |
|    5 | 2 (610) | 4 (780) | 1390 | Lớn hơn 1310     | `hi -= 1` |
|    6 | 2 (610) | 3 (700) | 1310 | Bằng 1310        | Tìm thấy  |

Kết quả:

```text
Ngân sách 1310: P204 (610) + P101 (700), 6 bước
```

Giải thích:

- Bước 1 và 2: Tổng quá lớn nên bỏ phòng đắt nhất hiện tại.
- Bước 3 và 4: Tổng chưa đủ nên bỏ phòng rẻ nhất hiện tại.
- Bước 5: Tổng quá lớn nên tiếp tục bỏ phòng đắt nhất.
- Bước 6: Tổng đúng bằng ngân sách nên trả về kết quả.

---

## 4. Vì sao bỏ được một đầu; ví dụ chưa xếp cho kết quả sai

### 4.1. Khi tổng lớn hơn ngân sách

Giả sử danh sách đã sắp xếp tăng dần:

```text
450, 520, 610, 700, 780, 890, 950
```

Hai con trỏ đang xét:

```text
450 + 950 = 1400
```

Ngân sách là 1310.

Vì 1400 > 1310 nên phòng 950 không thể ghép với bất kỳ phòng nào còn lại.

Lý do:

- 450 là phòng rẻ nhất còn lại.
- Nếu ghép phòng 950 với phòng 450 đã vượt ngân sách.
- Những phòng còn lại đều có giá lớn hơn hoặc bằng 450.
- Do đó, ghép phòng 950 với bất kỳ phòng nào khác cũng sẽ vượt ngân sách.

Vì vậy, có thể loại phòng 950 bằng cách giảm `right` đi 1.

### 4.2. Khi tổng nhỏ hơn ngân sách

Giả sử:

```text
450 + 780 = 1230
```

Ngân sách là 1310.

Vì 1230 < 1310 nên phòng 450 không thể ghép với bất kỳ phòng nào còn lại.

Lý do:

- 780 là phòng đắt nhất còn lại.
- Ngay cả khi ghép 450 với 780, tổng vẫn nhỏ hơn ngân sách.
- Những phòng khác đều có giá nhỏ hơn hoặc bằng 780.
- Do đó, ghép 450 với bất kỳ phòng nào khác cũng không đủ ngân sách.

Vì vậy, có thể loại phòng 450 bằng cách tăng `left` lên 1.

### 4.3. Câu nào trong lập luận cần dữ liệu đã sắp xếp?

Cả hai lập luận đều phụ thuộc vào tính chất:

**Phòng bên phải luôn có giá lớn nhất còn lại và phòng bên trái luôn có giá nhỏ nhất còn lại.**

Nếu danh sách chưa sắp xếp, ta không thể khẳng định điều này. Khi đó, việc loại một phòng có thể làm mất đi cặp phòng hợp lệ.

### 4.4. Ví dụ ba phòng chưa sắp xếp cho kết quả sai

Dữ liệu:

```python
rooms = [
    ("A", 700),
    ("B", 450),
    ("C", 610)
]

budget = 1060
```

Cặp hợp lệ thực tế:

```text
B (450) + C (610) = 1060
```

Nếu gọi trực tiếp `find_pair(rooms, 1060)` mà không sắp xếp:

|     Bước | left    | right   | Tổng | Hành động                |
| -------: | ------- | ------- | ---: | ------------------------ |
|        1 | A (700) | C (610) | 1310 | Tổng lớn hơn, giảm right |
|        2 | A (700) | B (450) | 1150 | Tổng lớn hơn, giảm right |
| Kết thúc | 0       | 0       |    - | Không tìm thấy           |

Kết quả sai:

```python
(None, 2)
```

Trong khi cặp B và C có tổng đúng bằng 1060.

Nguyên nhân: Danh sách chưa được sắp xếp nên phòng A không phải phòng rẻ nhất. Việc loại phòng C không đảm bảo C không thể thuộc một cặp hợp lệ.

**Kết luận:** Phải gọi `sort_rooms()` trước khi sử dụng `find_pair()`.

---

## 5. Bộ dữ liệu thử

Các bộ dữ liệu dưới đây được thiết kế để kiểm tra đủ 5 bẫy của đề bài.

| STT | Đầu vào                                          | Kết quả mong đợi                                                             | Kết quả chạy thật     |
| --: | ------------------------------------------------ | ---------------------------------------------------------------------------- | --------------------- |
|   1 | 7 phòng ban đầu, ngân sách 1310                  | `Ngân sách 1310: P204 (610) + P101 (700), 6 bước`                            | Đối chiếu bằng pytest |
|   2 | Danh sách phòng chưa xếp, ngân sách 1310         | Tìm được P204 và P101; list gốc không thay đổi                               | Đối chiếu bằng pytest |
|   3 | `[("P501", 700)]`, ngân sách 1400                | `Ngân sách 1400: không ghép được, 0 bước`                                    | Đối chiếu bằng pytest |
|   4 | `[("P502", 700), ("P501", 700)]`, ngân sách 1400 | `Ngân sách 1400: P501 (700) + P502 (700), 1 bước`                            | Đối chiếu bằng pytest |
|   5 | `[]`, ngân sách 1400                             | `Ngân sách 1400: không ghép được, 0 bước`                                    | Đối chiếu bằng pytest |
|   6 | 7 phòng ban đầu, ngân sách 1040                  | `Ngân sách 1040: không ghép được, 6 bước`                                    | Đối chiếu bằng pytest |
|   7 | 20.000 phòng, 100 ngân sách                      | Trả về 100 dòng kết quả, ngân sách cuối tìm được cặp, hoàn thành dưới 2 giây | Đối chiếu bằng pytest |

### 5.1. Kiểm thử danh sách không bị thay đổi

```python
rooms = [
    ("P101", 700),
    ("P102", 450),
    ("P203", 950),
    ("P204", 610)
]

original = rooms.copy()

sort_rooms(rooms)
pair_rooms(rooms, 1310)
pair_many(rooms, [1310, 1400])

assert rooms == original
```

Kết quả mong đợi: `True`.

Giải thích: Hàm `sorted()` tạo danh sách mới, không thay đổi danh sách ban đầu.

### 5.2. Kiểm thử hai phòng cùng giá

```python
rooms = [
    ("P502", 700),
    ("P501", 700)
]

print(pair_rooms(rooms, 1400))
```

Kết quả:

```text
Ngân sách 1400: P501 (700) + P502 (700), 1 bước
```

Giải thích: Hai phòng có cùng giá nhưng khác mã phòng. Hai con trỏ nằm ở hai vị trí khác nhau nên vẫn ghép được.

### 5.3. Kiểm thử không có phòng

```python
print(pair_rooms([], 1400))
```

Kết quả:

```text
Ngân sách 1400: không ghép được, 0 bước
```

Giải thích: `left = 0`, `right = -1`, điều kiện `left < right` sai ngay từ đầu nên không thực hiện phép tính tổng nào.

### 5.4. Kiểm thử dữ liệu lớn

- 20.000 phòng.
- 100 ngân sách.
- 99 ngân sách đầu tiên bằng 1 tỷ.
- Ngân sách cuối bằng tổng giá của hai phòng đã chọn.

Kết quả mong đợi:

- Trả về đủ 100 dòng.
- 99 ngân sách đầu không tìm được cặp, mỗi ngân sách tối đa 19.999 bước.
- Ngân sách cuối tìm được cặp.
- Tổng thời gian dưới 2 giây.
- `sort_rooms()` chỉ được gọi một lần.

Chạy kiểm thử bằng:

```bash
pytest -q
```

Kết quả cần đạt:

```text
6 passed
```

---

## 6. Độ phức tạp

Gọi:

- `n`: số lượng phòng.
- `q`: số lượng ngân sách cần ghép.

### 6.1. Độ phức tạp từng hàm

| Hàm            | Độ phức tạp thời gian | Giải thích                                     |
| -------------- | --------------------- | ---------------------------------------------- |
| `sort_rooms()` | O(n log n)            | Sắp xếp n phòng bằng `sorted()`.               |
| `find_pair()`  | O(n)                  | Mỗi bước loại một phòng khỏi phạm vi tìm kiếm. |
| `pair_rooms()` | O(n log n)            | Sắp xếp một lần và tìm kiếm tối đa O(n).       |
| `pair_many()`  | O(n log n + qn)       | Sắp xếp một lần, sau đó tìm kiếm q ngân sách.  |

### 6.2. Phân tích pair_many

Quy trình:

1. Gọi `sort_rooms(rooms)` đúng một lần: O(n log n).
2. Duyệt danh sách `budgets`: O(q).
3. Với mỗi ngân sách, gọi `find_pair()`: O(n).
4. Tổng cộng q lần tìm kiếm: O(qn).

Vậy:

\[
T(n,q)=O(n\log n+qn)
\]

Đây là độ phức tạp cần đạt theo yêu cầu đề bài.

### 6.3. So sánh các phương pháp

| Phương pháp                    | Độ phức tạp     | Đặc điểm                                                         |
| ------------------------------ | --------------- | ---------------------------------------------------------------- |
| Sắp xếp một lần + Two Pointers | O(n log n + qn) | Phương pháp được chọn, tránh sắp xếp lặp lại.                    |
| Sắp xếp lại cho từng ngân sách | O(qn log n)     | Lãng phí thời gian vì cùng một danh sách phải sắp xếp nhiều lần. |
| Vét cạn hai vòng lặp           | O(qn²)          | Kiểm tra tất cả các cặp phòng cho từng ngân sách.                |

### 6.4. Độ phức tạp bộ nhớ

- `sorted()` tạo một danh sách mới nên cần thêm O(n) bộ nhớ.
- `find_pair()` chỉ sử dụng hai biến con trỏ và một biến đếm nên bộ nhớ phụ O(1).
- `pair_many()` lưu q chuỗi kết quả nên cần O(q) bộ nhớ.

Tổng bộ nhớ phụ:

\[
O(n+q)
\]

### 6.5. Kết luận

Giải pháp sử dụng `sorted()` kết hợp Two Pointers phù hợp với yêu cầu nghiệp vụ của iVIVU.

Ưu điểm:

1. Không làm thay đổi thứ tự phòng ban đầu của khách sạn.
2. Không cần sử dụng `dict` hoặc `set`.
3. Mỗi ngân sách chỉ cần tối đa n - 1 bước tìm kiếm.
4. Danh sách phòng chỉ được sắp xếp một lần trong `pair_many()`.
5. Hiệu quả hơn đáng kể so với vét cạn khi số lượng phòng lớn.

Với 20.000 phòng và 100 ngân sách, độ phức tạp đạt:

\[
O(20000\log 20000+100\times20000)
\]

Đây là giải pháp đáp ứng yêu cầu tối ưu của bài toán ghép phòng đoàn.
