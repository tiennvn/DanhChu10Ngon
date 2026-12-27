# Bé tập gõ 10 ngón

Trang web giúp trẻ em tập gõ bàn phím bằng 10 ngón, giao diện tiếng Việt.

**Mở trang:** https://tiennvn.github.io/DanhChu10Ngon/

## Có gì trong trang
- 25 bài học: hàng phím cơ sở, hàng trên, hàng dưới, từ và câu, tiếng Việt kiểu Telex.
- Bàn phím tô màu theo ngón, hai kiểu bàn tay chỉ ngón cần gõ cho bé chọn: ngón màu hoặc bàn tay vẽ có chấm xanh.
- Hướng dẫn ngắn dưới bàn phím: giải thích phím đang gõ và nội dung từng bài.
- Chấm 1–3 sao theo độ chính xác.
- Mỗi bài học và bài kiểm tra có 4 level: Dễ, Vừa, Khó, Thử thách. Từ level 2, hầu hết nội dung được trộn mới mỗi lần mở.
- Mỗi mục có một bài kiểm tra chấm trên thang 100: gõ đúng 80 điểm (từ khó nặng điểm hơn), tốc độ 20 điểm. Từ 50 điểm là đạt.
- Nhớ tiến độ theo tên từng bé, gợi ý bài tiếp theo, và trang xem lại mọi lần kiểm tra.
- Phần Tiếng Việt lớp 1: chữ cái, dấu thanh, chữ ghép, vần, từ và câu, kèm bảng gợi ý gõ dấu và hướng dẫn ngón. Sửa nội dung ở danh sách `L1_STAGES`.
- Tiếng Việt lớp 1 có 4 level (từ, cụm từ, câu, đoạn) và kiểu "Gõ cả chữ" với Unikey bật: thưởng phút chơi game, gõ lại chữ sai, bảng xem lại.
- Trò chơi bong bóng chữ trong 60 giây.

## Cách dùng
1. Chuyển bộ gõ tiếng Việt (Unikey hoặc EVKey) sang chế độ **E**. Trang tự tính phím Telex.
2. Mở trang bằng máy tính có bàn phím thật, bấm **Học tiếp**.

Sao, tiến độ, điểm kiểm tra và kỷ lục chỉ được lưu trong trình duyệt đang dùng, không gửi đi đâu.

## Thêm bài học
Đề kiểm tra nằm ở danh sách `TESTS` trong `index.html`, mỗi mục một bài.

Sửa danh sách `STAGES` trong `index.html`. Thêm bài mới vào cuối danh sách, vì sao được lưu theo thứ tự bài.

## Hệ Mặt Trời 3D
Trang con tại https://tiennvn.github.io/DanhChu10Ngon/he-mat-troi/ (mã nguồn: `he-mat-troi/index.html`, dùng three.js).

Trong trang này có nút **Ngày đêm & Trăng**: Trái Đất quay theo giờ Việt Nam, hình Mặt Trăng theo ngày, lịch trăng cả tháng và ngày âm lịch.

Trang còn có Đố vui (danh sách `QUIZ`) và mục Khám phá: chuyến tham quan, hộ chiếu và nhiệm vụ mỗi ngày, so sánh kích thước, nhảy thử trên các hành tinh, "Nếu… thì sao?", các vì sao. Hộ chiếu lưu trên trình duyệt. Ảnh Trái Đất và Mặt Trăng lấy từ bộ ảnh mẫu của three.js.

Phần Ngày đêm & Trăng tính nhật thực và nguyệt thực theo ngày thật (công thức Meeus, gần đúng), có danh sách các lần sắp tới.
