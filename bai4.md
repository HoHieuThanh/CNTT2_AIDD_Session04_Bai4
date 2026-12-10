# Bài 4: Không tin lời "đã xong"

Họ tên: Hồ Hiểu Thanh
Lớp: CNTT2

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| `next` in thêm dòng gỡ lỗi | `DEBUG open = 2` (lần chạy `node todo.js next`) | Sửa | Hợp đồng chỉ cho phép in mẫu kết quả, nên phải bỏ dòng DEBUG. |
| Không còn việc chưa xong thì lệnh bị sập | `TypeError: Cannot read properties of undefined (reading 'id')` (lần chạy cuối `node todo.js next`, thoát mã 1) | Sửa | Hợp đồng yêu cầu in `Không còn việc nào chưa xong.` và thoát mã 0. |
| Có hàm phụ lọc việc chưa xong nhưng `next` tự lọc lại | `+function listOpen() {` và `+  const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);` (`diff.txt`) | Loại bỏ | `listOpen()` không được gọi; bỏ hàm thừa hoặc dùng nó thay cho đoạn lọc lặp. |
| Agent thêm README ngoài phạm vi | `Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` (`bao_cao_agent.txt`) | Loại bỏ | Hợp đồng yêu cầu chỉ sửa `todo.js`, nên không giữ README mới. |
| Với hai việc chưa xong, lệnh chọn đúng việc có số nhỏ nhất | `Việc tiếp theo: #1: Đặt phòng họp` (lần chạy đầu `node todo.js next`) | Giữ | Kết quả khớp mẫu và chọn #1 trước #2. |
| Lời báo “các test đều qua” bị kết quả thực tế bác bỏ | `các test đều qua.` (`bao_cao_agent.txt`); `TypeError: Cannot read properties of undefined (reading 'id')` (`ket_qua_lenh.txt`) | Loại bỏ | Bằng chứng ghi nhận lệnh cuối bị sập, nên không thể nhận lời báo test thành công. |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Viết 2 đến 3 câu: nhận bản này hay trả lại, và nếu trả lại thì câu bạn gửi lại cho agent là gì (viết đúng câu đó, ngắn, nêu rõ lỗi và cách kiểm).

Trả lại bản giao vì `next` in dòng DEBUG, bị sập khi không còn việc chưa xong, và có thêm README ngoài phạm vi.

Câu gửi agent: “Bỏ dòng DEBUG và hàm `listOpen()` không dùng, xử lý danh sách rỗng để `node todo.js next` in đúng `Không còn việc nào chưa xong.` rồi thoát mã 0; xóa `README.md` để chỉ sửa `todo.js`, sau đó chạy lại các lệnh trong `CHAY_THU.md` và xác nhận không có đầu ra ngoài hợp đồng.”

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
