# Học Lí cùng thầy Thành - cô Việt Anh

**[Mở website ôn tập](https://actack91.github.io/hoc-li-cung-thay-thanh-co-viet-anh/)**

Bản ôn tập cấp tốc Dao động điều hoà lớp 11. Web tĩnh HTML/CSS/JavaScript, không cần cài thư viện hoặc có máy chủ ứng dụng.

## Học sinh sử dụng

1. Mở website và chọn một trong ba trạm hoặc Thử thách tổng hợp.
2. Tính ra giấy, chọn đáp án hoặc nhập số. Dấu phẩy và dấu chấm thập phân đều được chấp nhận. Nhập số không kèm đơn vị.
3. Bấm Kiểm tra đáp án và đọc lời giải; chuyển câu tiếp theo.
4. Xem kết quả, tải phiếu kết quả nếu muốn; luyện lại câu sai.
5. Tải lại trang có thể tiếp tục lượt đang dở. Tiến độ chỉ lưu trong trình duyệt của thiết bị này, chưa đồng bộ hoặc gửi cho giáo viên.

## Dành cho giáo viên

40 câu gồm 16 nền tảng, 10 đồ thị và 14 năng lượng; tổng hợp chọn 4 câu mỗi nhóm. Có chọn đáp án, đúng–sai, nhập số, gợi ý, lời giải, lịch sử 30 lượt. Điểm thưởng không phải điểm thi chính thức. Phiếu kết quả tự luyện chưa được xác thực. Các chức năng tài khoản, lớp học, cuối kì/cả năm hiển thị Sắp ra mắt.

Trước khi giao cả lớp: đọc CONTENT_REVIEW.md, tự thử một lượt và cho vài học sinh thử. T12 chỉ hoàn thành sau phản hồi thực tế.

## Chạy và cập nhật

Phục vụ thư mục bằng một máy chủ tệp tĩnh (ví dụ `python3 -m http.server 8765`), rồi mở localhost:8765. Không mở index.html bằng file:// vì sử dụng JavaScript module.

Chạy kiểm thử bằng `node --test tests.mjs` (Node hiện đại). Sửa nội dung tại questions.js; sửa giao diện tại app.js/style.css. Kiểm tra rồi commit lên main. GitHub Pages cấu hình main / root sẽ tự xuất bản thay đổi.

Tệp phát hành chính: index.html, style.css, questions.js, app.js, .nojekyll. Không phụ thuộc API AI hoặc dịch vụ trả phí.

## Theo dõi

- [Checklist nghiệm thu](TASKS.md)
- [Rà soát nội dung](CONTENT_REVIEW.md)
- [Kiểm thử và giới hạn](TEST_REPORT.md)

Không đưa mật khẩu, khoá bí mật hoặc dữ liệu học sinh vào kho. Đề Word/Excel gốc không nằm trong kho công khai.

## Lớp 10

Chọn Lớp 10 trên thanh chọn lớp hoặc dùng [đường dẫn lớp 10](https://actack91.github.io/hoc-li-cung-thay-thanh-co-viet-anh/?grade=10).

- La bàn dịch chuyển: 12 câu.
- Chặng đua tốc độ: 8 câu.
- Thám tử chuyển động: 12 câu.
- Tổng hợp: 12 câu, lấy 4 câu mỗi trạm.

25 câu theo mã đề 1101 và 7 câu nhập số bổ trợ; có hình vectơ, sơ đồ hành trình, bảng, đồ thị d–t. Tiến độ lưu riêng theo lớp. Lớp 11 vẫn giữ 40 câu và tiến độ cũ.

Nội dung lớp 10 nằm trong questions10.js; hình vẽ tại graphics10.js. Hai tệp này cần được xuất bản cùng app.js khi cập nhật website.

## Lớp 12 — Nhiệt học

Mục lớp 12: https://actack91.github.io/hoc-li-cung-thay-thanh-co-viet-anh/?grade=12

37 câu/ý theo đề 7101: 20 lựa chọn, 12 đúng–sai, 5 nhập số; ba trạm và tổng hợp 12 câu. Dữ kiện từng ý đầy đủ, có gợi ý và lời giải. Tiến độ dùng khoá `quang-physics-12-v1`, độc lập hai lớp cũ. Ngân hàng ở `questions12.js`. Không tải đề Word gốc lên kho công khai.

## Đề tham khảo 01 và 02 lớp 10

Hai thẻ trong mục lớp 10, biên soạn từ đề lẻ/chẵn 2025 với số liệu tính toán mới, giữ nguyên lý thuyết. Mỗi đề chấm 24 câu/ý của phần I–III. Phần IV chỉ có đáp án tham khảo, không yêu cầu nhập hoặc tính điểm; mở qua nút Xem tự luận hoặc sau khi hoàn thành đề. Tệp `references10.js` cần xuất bản cùng `app.js` và `graphics10.js`. Tổng hợp 12 câu giữ phạm vi ba trạm cũ; mã câu và tiến độ cũ được giữ.

## Ôn tập cuối học kì I lớp 12

Chọn **Lớp 12 → Ôn tập cuối học kì I → Vào trạm**. Đề gồm đủ 36 câu phần I theo tài liệu của thầy Quang, giữ thứ tự câu và phương án, chấm theo bảng đáp án thầy cung cấp. Có giải thích ngắn, lưu tiến độ và luyện lại câu sai. Ngân hàng mới ở `final12.js`, cần xuất bản cùng `app.js`. Lượt tổng hợp vẫn chọn từ ba trạm nhiệt học ban đầu. Không công khai tệp Word gốc hay phần II.

## Phần II cuối học kì I — đúng–sai

Chọn **Lớp 12 → Ôn tập cuối học kì I**. Gồm 8 câu, mỗi câu 4 ý; luyện từng ý với dữ kiện chung và hình đi kèm. Chấm theo đáp án giáo viên ngày 01/12/2026. Tệp mới: `truefalse12.js` và `hk1-tf-1.png`, `hk1-tf-3.png`, `hk1-tf-6.png`, `hk1-tf-8.png`. Phần I vẫn đủ 36 câu. Phần II được công khai theo yêu cầu bổ sung; tệp Word nguồn vẫn không tải lên.

Hai phần cuối học kì I đã gộp thành một lượt: 36 câu trắc nghiệm nối tiếp 32 ý đúng–sai, dùng semester12.js.
