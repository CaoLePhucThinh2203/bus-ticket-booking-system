# Quy tắc làm việc chung

## Quy trình

1. Lấy bản mới nhất: `git switch main`, rồi `git pull`.
2. Tạo nhánh theo thẻ Jira: `git switch -c feature/SCRUM-20-tim-chuyen`.
3. Làm xong thì chạy test, rồi commit và push nhánh.
4. Mở pull request vào `main`, chọn milestone đúng với sprint trên Jira. Lộc review, phần của Lộc thì Thịnh review.
5. Merge xong thì chuyển thẻ Jira sang Done.

Không push thẳng vào `main`, trừ lần đầu tạo khung thư mục.

## Tên nhánh

| Loại | Ví dụ |
|---|---|
| Chức năng | `feature/SCRUM-20-tim-chuyen` |
| Sửa lỗi | `fix/SCRUM-29-loi-dong-ho` |
| Tài liệu | `docs/SCRUM-53-user-story` |

## Commit

Bắt đầu bằng mã thẻ: `SCRUM-20 Thêm API tìm chuyến`. Mỗi commit một việc.

Ghi đúng việc đã làm. Phần ghép từ bản của người khác thì ghi rõ, ví dụ `SCRUM-20 Ghép bản của Thịnh, đã đọc và chạy test`.

## Không đưa lên

Repo này công khai, ai cũng xem được:

- Mật khẩu, khóa API, file `.env`
- Số điện thoại và email cá nhân
- File cài đặt, file nén, thư mục `target/`
