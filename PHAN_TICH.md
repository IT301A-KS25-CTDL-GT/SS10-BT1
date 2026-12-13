# Phân tích và thiết kế: soạn tin Zalo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Khởi tạo ban đầu | Không có | Tin nhắn khởi tạo: `Chào anh Hùng` | Không có |
| 1. Xem tin nhắn | Lựa chọn `1` (`str`) | `Tin nhắn: <nội dung hoặc (trống)>` | Không có |
| 2. Gõ một từ | Lựa chọn `2` (`str`), sau đó chuỗi từ (`str`) | `Tin nhắn: <nội dung mới>` | `Lỗi: Mỗi lần gõ một từ, 1 đến 20 ký tự` (từ rỗng/toàn khoảng trắng, có khoảng trắng ở giữa, hoặc dài > 20 ký tự sau `strip()`) |
| 3. Xóa từ cuối | Lựa chọn `3` (`str`) | `Đã xóa "<từ>". Tin nhắn: <nội dung mới>` | `Lỗi: Tin nhắn đang trống` (khi `draft.words` rỗng) |
| 4. Hoàn tác | Lựa chọn `4` (`str`) | `Đã hoàn tác (<gõ/xóa> "<từ>"). Tin nhắn: <nội dung mới>` | `Lỗi: Không có thao tác để hoàn tác` (khi `undo_stack` rỗng) |
| 5. Làm lại | Lựa chọn `5` (`str`) | `Đã làm lại (<gõ/xóa> "<từ>"). Tin nhắn: <nội dung mới>` | `Lỗi: Không có thao tác để làm lại` (khi `redo_stack` rỗng; bao gồm cả trường hợp vừa thực hiện thao tác mới sau khi hoàn tác) |
| 6. Thoát | Lựa chọn `6` (`str`) | `Đã lưu bản nháp. Tạm biệt!` | Không có |
| Menu không hợp lệ | Chuỗi khác `"1"`..`"6"` (`str`) | — | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

1. Khởi tạo `draft` với 3 từ `"Chào"`, `"anh"`, `"Hùng"` (`undo_stack` có 3 thao tác `"gõ"`, `redo_stack` rỗng).
2. Vào vòng lặp chính:
   - Gọi `show_menu()` để in menu.
   - Đọc `choice = input("Chọn chức năng (1-6): ").strip()`.
   - Nếu `choice == "1"`: in `Tin nhắn: {draft.text()}`.
   - Nếu `choice == "2"`: đọc `raw_word = input("Từ: ")`, gọi `type_word(draft, raw_word)` trong khối `try/except ValueError`; thành công thì in `Tin nhắn: {draft.text()}`, lỗi thì in `Lỗi: {error}`.
   - Nếu `choice == "3"`: gọi `delete_word(draft)` trong khối `try/except ValueError`; thành công thì in `Đã xóa "<từ>". Tin nhắn: {draft.text()}`, lỗi thì in `Lỗi: {error}`.
   - Nếu `choice == "4"`: gọi `undo(draft)` trong khối `try/except ValueError`; thành công thì in `Đã hoàn tác (<thao tác> "<từ>"). Tin nhắn: {draft.text()}`, lỗi thì in `Lỗi: {error}`.
   - Nếu `choice == "5"`: gọi `redo(draft)` trong khối `try/except ValueError`; thành công thì in `Đã làm lại (<thao tác> "<từ>"). Tin nhắn: {draft.text()}`, lỗi thì in `Lỗi: {error}`.
   - Nếu `choice == "6"`: in `Đã lưu bản nháp. Tạm biệt!` và thoát vòng lặp.
   - Các trường hợp khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.`.

## 3. Hai ngăn xếp sau từng thao tác

Giả sử trước lượt đầu tiên của màn hình mẫu, tin nhắn bắt đầu với `"Chào anh Hùng"` (đã thêm lần lượt `"Chào"`, `"anh"`, `"Hùng"`):

| Thao tác | Tin nhắn | Ngăn xếp hoàn tác (đáy -> đỉnh) | Ngăn xếp làm lại (đáy -> đỉnh) |
|---|---|---|---|
| Khởi tạo ban đầu | `Chào anh Hùng` | `[("gõ", "Chào"), ("gõ", "anh"), ("gõ", "Hùng")]` | `[]` |
| 1. Xem tin nhắn | `Chào anh Hùng` | `[("gõ", "Chào"), ("gõ", "anh"), ("gõ", "Hùng")]` | `[]` |
| 3. Xóa từ cuối (`"Hùng"`) | `Chào anh` | `[("gõ", "Chào"), ("gõ", "anh"), ("xóa", "Hùng")]` | `[]` |
| 2. Gõ một từ (`"Lan"`) | `Chào anh Lan` | `[("gõ", "Chào"), ("gõ", "anh"), ("xóa", "Hùng"), ("gõ", "Lan")]` | `[]` |
| 4. Hoàn tác (hoàn tác gõ `"Lan"`) | `Chào anh` | `[("gõ", "Chào"), ("gõ", "anh"), ("xóa", "Hùng")]` | `[("gõ", "Lan")]` |

## 4. Đỉnh ở cuối hay ở đầu list

- **Nên đặt đỉnh ngăn xếp ở cuối `list`** (`append()` khi `push`, `pop()` khi `pop`).
- **Độ phức tạp thời gian (Big-O)**:
  - **Đỉnh ở cuối list (`append` / `pop`)**:
    - `push`: **$O(1)$** thời gian khấu hao (amortized) — chỉ ghi vào cuối mảng; chỉ khi cấp phát lại bộ nhớ mở rộng mảng mới tốn $O(n)$.
    - `pop`: **$O(1)$** — lấy và xóa trực tiếp phần tử cuối mà không cần dịch chuyển các phần tử khác.
  - **Đỉnh ở đầu list (`insert(0, x)` / `pop(0)`)**:
    - `push` (`insert(0, x)`): **$O(n)$** — phải dịch chuyển toàn bộ $n$ phần tử hiện có sang phải một vị trí.
    - `pop` (`pop(0)`): **$O(n)$** — phải dịch chuyển toàn bộ $n - 1$ phần tử còn lại sang trái một vị trí.
- Do đó, đặt đỉnh ở cuối `list` tối ưu hơn hẳn cho thao tác LIFO (vào sau ra trước).