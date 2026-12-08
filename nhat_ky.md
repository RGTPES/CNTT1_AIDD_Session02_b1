# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `7c87b63` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ sửa thân hàm `filterByStatus` trong `src/filters.js`; 3 test phần A và 4 test cũ đều qua; chạy `node -e` kiểm tra `' Done '` trả về `['T3']`, trả mảng mới (`!== tasks`), và `done: 'false'` hay `done: 1` được tính là chưa xong. |
| 2 | B | `08eeac1` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ sửa thân hàm `countOverdueByAssignee` trong `src/report.js`; 2 test phần B và toàn bộ test cũ + phần A đều qua; chạy `node -e` kiểm tra `new Date(2026, 11, 8, 0, 30)` ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }` và `new Date('invalid')` ném đúng lỗi `Thời điểm không hợp lệ`. |
| 3 | C | `2c67bbb` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ sửa thân hàm `renameTask` trong `src/tasks.js`, không đụng `tasks` hay `markDone`; 3 test phần C và các phần trước đều qua; chạy `node -e` kiểm tra tiêu đề toàn khoảng trắng `'   '` ném `Tiêu đề phải là chuỗi khác rỗng` và chuỗi 61 ký tự ném `Tiêu đề tối đa 60 ký tự`. |
| - | D | `6d3875d` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Tự viết hàm `renderTabs` trong `src/tabs.js`, chuẩn hóa `current` (trim, lowercase, giá trị khác về `'all'`), đếm `done === true`, bọc thẻ chọn trong `[...]` và nối bằng `' · '`; toàn bộ 14/14 test đều qua. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Chỉ sửa hàm `filterByStatus(tasks, status)` trong tệp `src/filters.js`, không sửa bất kỳ tệp nào khác. Yêu cầu: lọc danh sách việc theo `status` (`'all'` trả mọi việc, `'active'` trả việc chưa xong, `'done'` trả việc đã xong). Một việc đã xong khi và chỉ khi `done === true`, mọi giá trị khác đều là chưa xong. Bỏ khoảng trắng hai đầu và không phân biệt hoa thường cho `status`; giá trị khác hoặc không phải chuỗi thì trả mọi việc. Luôn trả mảng mới, giữ nguyên thứ tự và không làm biến đổi mảng gốc.

### Lượt 2
Chỉ sửa hàm `countOverdueByAssignee(tasks, now)` trong tệp `src/report.js`, không sửa bất kỳ tệp nào khác. Yêu cầu: nếu `now` không phải `Date` hợp lệ thì ném `Error('Thời điểm không hợp lệ')`. Đếm số việc quá hạn theo từng người phụ trách: việc quá hạn là việc chưa xong (`done !== true`) và có `due` dạng `YYYY-MM-DD` nhỏ hơn ngày của `now` theo giờ địa phương của máy (đúng ngày hôm nay chưa quá hạn, hạn trống hoặc thiếu bỏ qua). Tên người bỏ khoảng trắng hai đầu, nếu trống/thiếu thì ghi là `'Chưa giao'`. Chỉ giữ người có ít nhất 1 việc quá hạn, không ai thì trả `{}`. Không làm biến đổi mảng gốc.

### Lượt 3
Chỉ sửa hàm `renameTask(list, id, newTitle)` trong tệp `src/tasks.js`, giữ nguyên `tasks` và `markDone`, không sửa tệp khác. Yêu cầu: kiểm tra `newTitle` nếu không phải chuỗi hoặc rỗng sau khi trim thì ném `Error('Tiêu đề phải là chuỗi khác rỗng')`; nếu dài hơn 60 ký tự sau khi trim thì ném `Error('Tiêu đề tối đa 60 ký tự')`; nếu không tìm thấy việc mã `id` trong `list` thì ném `Error('Không có việc ' + id)`. Trả mảng mới với tiêu đề đã trim cho việc có mã `id`, giữ nguyên các trường khác và không làm biến đổi `list` hay đối tượng gốc.
