# Trả lời bài N2: Thêm số việc quá hạn vào tiêu đề

## 1. Kết quả `npm test` trước và sau mỗi lần sửa

### Trước khi sửa
Chạy `npm test` trong `starter/todo-app`:
```text
# tests 0
# suites 0
# pass 0
# fail 0
```

### Sau lần sửa 1 (`package.json`: đổi `test/*.spec.js` thành `test/*.test.js`)
Chạy `npm test` trong `starter/todo-app`:
```text
# tests 4
# suites 0
# pass 3
# fail 1
```
Test lỗi: `tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12` (`TypeError: Cannot read properties of undefined (reading 'getFullYear')` do `renderTitle` gọi `overdue(tasks)` thiếu tham số `now`).

### Sau lần sửa 2 (`src/render.js`: truyền `now` vào `overdue(tasks, now)`)
Chạy `npm test` trong `starter/todo-app`:
```text
# tests 4
# suites 0
# pass 4
# fail 0
```

## 2. Vì sao câu "không có test nào lỗi" của agent đúng mà vẫn không đủ để nhận?

- Câu nói đó **đúng về mặt chữ** vì `npm test` thực sự trả về `# fail 0` (không có test nào báo lỗi).
- Tuy nhiên, **không đủ để nhận** vì trong `package.json`, lệnh test là `node --test test/*.spec.js`, còn 3 tệp test của dự án đều có đuôi `.test.js` (`filters.test.js`, `render.test.js`, `tasks.test.js`). Do không khớp mẫu tên tệp, Node test runner chạy **0 test** (`# tests 0`).
- Khi `# tests` bằng 0 thì `# fail` đương nhiên bằng 0, nhưng điều đó không chứng minh được mã nguồn đúng. Thực tế khi chạy đủ 4 test, `renderTitle` vẫn đang lỗi vì thiếu tham số `now` truyền cho `overdue(tasks, now)`.
- Vì vậy, trong chặng kiểm tra của vòng lặp agent, cần kiểm tra **số test đã chạy (`# tests`) trước số lỗi (`# fail`)**.
