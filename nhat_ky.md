# Nhật ký làm việc S03-S2: Phần "Đã hoàn thành:" cuối báo cáo tuần

## Trước khi giao

- **Việc tự chọn (khác ngân hàng bài):** Thêm phần `Đã hoàn thành:` ở cuối báo cáo chung (`weeklyReport`), liệt kê các việc có `done === true`, mỗi việc một dòng `- tên việc · tên người phụ trách · ngày/tháng` (nếu `owner` là `null` thì ghi `Chưa giao`).
- **Câu hỏi làm rõ trước khi giao (đóng vai chị Linh trả lời):**
  1. Phần `Đã hoàn thành:` đặt ở báo cáo chung, báo cáo riêng hay cả hai? → *Chỉ ở cuối báo cáo chung (`weeklyReport`), không sửa báo cáo riêng (`personalReport`).*
  2. Mỗi dòng việc đã xong có cần ghi người phụ trách và ngày hạn không? → *Có, theo đúng định dạng dòng cũ `- tên việc · tên người · DD/MM`.*
  3. Việc đã xong nhưng chưa có người phụ trách (`owner: null`) thì hiển thị thế nào? → *Ghi `Chưa giao` giống phần `Sắp đến hạn`.*
  4. Có sửa định dạng ngày hay các dòng cũ của `weeklyReport` không? → *Không, giữ nguyên mọi dòng cũ trong `ban_luu.txt`.*
  5. Thứ tự các việc đã xong sắp xếp ra sao? → *Giữ nguyên thứ tự xuất hiện trong `tasks`.*
- **Bản lưu & Git trước khi giao:**
  - Repo khởi tạo tại commit `73f5642 Báo cáo riêng: quá hạn và sắp đến hạn (4/4 test)`, `git status --short` sạch.
  - Có sẵn `ban_luu.txt` (git bỏ qua theo `.gitignore`) lưu đầu ra `node src/app.js 2026-12-11` trước khi sửa.
  - Chia làm **2 bước nhỏ**: Bước 1 thêm hàm `completedLines(tasks)`, Bước 2 gắn vào cuối `weeklyReport`.

## Yêu cầu

- **Mục tiêu:** Thêm phần `Đã hoàn thành:` ở cuối báo cáo chung `weeklyReport` trong `src/report.js`, liệt kê mọi việc có `done === true`.
- **Bối cảnh:** Báo cáo chung hiện có tổng số việc, đã xong, quá hạn, việc trễ theo người và sắp đến hạn, nhưng chưa liệt kê cụ thể tên các việc đã hoàn thành để nhóm đối chiếu nhanh trong buổi họp tuần.
- **Ràng buộc:** Chỉ sửa `src/report.js`; giữ nguyên mọi dòng cũ của `weeklyReport` (so với `ban_luu.txt`) và giữ nguyên `personalReport`; giữ định dạng ngày `DD/MM`; không sửa các tệp test cũ hay `package.json`; dùng CommonJS, `const`/`let`, `===`, thụt lề 2 khoảng trắng.
- **Tiêu chí hoàn thành:**
  1. `weeklyReport` giữ nguyên mọi dòng cũ và nối thêm `Đã hoàn thành:` cùng danh sách việc đã xong theo mẫu `- tên việc · người phụ trách · DD/MM` (`Chưa giao` nếu `owner` là `null`).
  2. `personalReport` không đổi.
  3. `npm test` đạt `tests 4, pass 4, fail 0`.
  4. `git status --short` sạch sau khi commit từng bước.

## Bước 1

- **Yêu cầu bước 1:** Chỉ thêm hàm `completedLines(tasks)` trong `src/report.js` (lọc `t.done === true`, format `- ${t.title} · ${t.owner ?? 'Chưa giao'} · ${dm(t.due)}`) và xuất thêm trong `module.exports`; chưa sửa `weeklyReport`.
- **Lời báo của agent:** "Đã thêm và xuất hàm `completedLines(tasks)` trong `src/report.js`, chưa sửa `weeklyReport`, `npm test` đạt 4/4."

| Nguồn | Lệnh | Kết quả thật | Quyết định |
|---|---|---|---|
| Test | `npm test` | `# tests 4`, `# pass 4`, `# fail 0` | Đạt |
| Diff | `git diff` | Chỉ sửa `src/report.js` (`+6/-1` dòng), thêm `completedLines` và cập nhật `module.exports` | Đạt |
| Ứng dụng | `node -e "completedLines(...)"` và `node src/app.js 2026-12-11` | Ra `[ '- Duyệt giao diện · Hà · 07/12' ]` và `[ '- X · Chưa giao · 09/12' ]`; lệnh cũ `app.js` khớp nguyên `ban_luu.txt` | Đạt |

- **Quyết định:** Giữ và commit `4df2477 Bước 1: thêm hàm completedLines trong src/report.js`.

## Bước 2

- **Yêu cầu bước 2:** Gọi `completedLines(tasks)` ở cuối `weeklyReport` sau dòng tiêu đề `'Đã hoàn thành:'`; giữ nguyên toàn bộ dòng cũ và `personalReport`.
- **Lời báo của agent:** "Đã nối `'Đã hoàn thành:'` và `...completedLines(tasks)` vào cuối `weeklyReport` trong `src/report.js`, `npm test` đạt 4/4."

| Nguồn | Lệnh | Kết quả thật | Quyết định |
|---|---|---|---|
| Test | `npm test` | `# tests 4`, `# pass 4`, `# fail 0` | Đạt |
| Diff | `git diff` | Chỉ sửa `src/report.js` (`+2/-0` dòng) cuối mảng return của `weeklyReport` | Đạt |
| Ứng dụng | `node src/app.js 2026-12-11` và `node src/app.js 2026-12-11 Nam` | Báo cáo chung giữ nguyên toàn bộ dòng `ban_luu.txt`, thêm 2 dòng cuối `Đã hoàn thành:` / `- Duyệt giao diện · Hà · 07/12`; báo cáo riêng của Nam không đổi | Đạt |

- **Quyết định:** Giữ và commit cùng `nhat_ky.md`.

## Sau khi duyệt

- Toàn bộ 4 test cũ qua (`tests 4, pass 4, fail 0`), không sửa tệp test nào.
- Đầu ra lệnh cũ (`node src/app.js 2026-12-11 Nam`) giữ nguyên; đầu ra `node src/app.js 2026-12-11` giữ nguyên 100% các dòng trong `ban_luu.txt` và chỉ nối thêm phần `Đã hoàn thành:` ở cuối.
- Mỗi bước đều có đủ 3 nguồn bằng chứng (Test, Diff, Ứng dụng) và commit riêng trên Git.

Số lượt gửi: 2 lượt (tối đa 4 lượt).
