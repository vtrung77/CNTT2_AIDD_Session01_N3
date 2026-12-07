# Bài N3: Giữ phần đúng phạm vi, bỏ phần thừa

## Bảng quyết định từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ | Đổi tên trường `due` thành `dueDate` trong danh sách công việc `T1`, `T2`, `T3` — đúng phạm vi yêu cầu. | `git diff`, `git add src/tasks.js` |
| `src/filters.js` | Giữ | Đổi `t.due < today` thành `t.dueDate < today` trong hàm `overdue` — đúng phạm vi yêu cầu. | `git diff`, `git add src/filters.js` |
| `src/app.js` | Bỏ | Agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');` ngoài phạm vi đổi tên trường `due`. | `git restore src/app.js` |
| `package.json` | Bỏ | Agent tự ý thêm `"version": "1.0.1",` ngoài phạm vi đổi tên trường `due`. | `git restore package.json` |
| `src/tasks.backup.js` | Bỏ | Tệp sao lưu thừa do agent tự tạo mới (untracked), không thuộc yêu cầu. | `Remove-Item src\tasks.backup.js` (xóa tệp khỏi thư mục làm việc) |
| `data/tasks.json` | Giữ nguyên (ngoài git) | Thư mục `data/` được `.gitignore` bỏ qua (`!! data/`), chứa dữ liệu việc thật của nhóm ngoài git nên không được xóa hay sửa. | `git status --short --ignored` (kiểm tra còn nguyên, không đụng vào) |

## Các lệnh thực hiện và kết quả kiểm tra

1. Dựng repo trong `N3/starter`:
   - `node tao_repo.js`
2. Kiểm tra trạng thái và thay đổi trong `N3/todo-n3`:
   - `git status --short --ignored`
   - `git diff`
3. Khôi phục các tệp ngoài phạm vi, xóa tệp thừa, giữ nguyên `data/tasks.json`:
   - `git restore package.json src/app.js`
   - `Remove-Item src\tasks.backup.js`
4. Tạo commit mới đúng phạm vi:
   - `git add src/filters.js src/tasks.js`
   - `git commit -m "Đổi tên trường ngày hạn thành dueDate"`
5. Kiểm tra kết quả cuối trong `N3/todo-n3` và `N3`:
   - `git show --stat HEAD`: chỉ gồm 2 tệp `src/filters.js` và `src/tasks.js`
   - `git status --short --ignored`: chỉ hiện `!! data/`
   - `npm test`: `# tests 4`, `# pass 4`, `# fail 0`
   - `node kiem_tra.js` (trong `N3`): `Kết quả: 10/10 mục đạt`
