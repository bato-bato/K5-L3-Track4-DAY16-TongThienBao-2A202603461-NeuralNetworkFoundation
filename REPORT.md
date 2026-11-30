# Báo cáo Day 16 · Buổi 1 Track 4

**Mã số** 2A202603461 · **Seed** 1220791688

## Kết quả

Validation accuracy **91,50%**, macro-F1 **87,75%**. Bảng dưới ghi 15 lượt, gồm lượt final. Nhật ký có 30 dòng vì cùng chuỗi thí nghiệm được chạy lại trong JupyterLab. Tệp test có 12.630 dự đoán.

## Chẩn đoán A

Loss khởi tạo 3,76 khớp ln(43), cho thấy loss ban đầu có thang phù hợp với đầu ra gần đều. Trên cùng 16 ảnh, sau 200 bước loss còn 1,7903 với A và 0,0166 khi bật chuẩn hoá. Kết quả thứ hai cho thấy vòng lặp có thể cập nhật trọng số để học thuộc batch. Độ lệch chuẩn của các cột HOG nằm trong khoảng 0,047–0,205 và các cột màu trong khoảng 0,186–0,275. Chỉ bật chuẩn hoá ở B nâng val từ 44,63% lên 88,40%. Dự đoán A đã cao hơn thực tế 20,37 điểm, phù hợp với việc đánh giá thấp tác động của thang đo lên SGD.

## Bảng thí nghiệm

| Lượt | Mốc | Thay đổi | Dự đoán val (%) | Thực tế val (%) | Hiện tượng | Bằng chứng |
|---|---|---|---:|---:|---|---|
| A | Khởi điểm | SGD cơ bản | 65,00 | 44,63 | Underfit | Train 52,90% và cả hai loss vẫn giảm. |
| B | A | Bật chuẩn hoá | 88,00 | 88,40 | Ổn | Val tăng 43,77 điểm khi thay đổi thang đo. |
| C | B | Momentum 0,9 | 91,00 | 91,01 | Ổn | Val tăng 2,61 điểm. |
| D | C | LR 0,5 | 12,00 | 20,21 | Phân kỳ | Loss mất tính hữu hạn, gradient lớn nhất khoảng 3,86 × 10¹⁸. |
| E | C | Adam ở LR 0,01 | 89,00 | 86,98 | Overfit | Val loss tăng từ đáy 1,576 lên 12,093. |
| F | C | Batch 256 | 90,00 | 90,80 | Ổn | Val giảm 0,21 điểm với ít cập nhật hơn mỗi epoch. |
| F-lr | F | LR 0,02 | 91,00 | 91,03 | Ổn | Val tăng 0,23 điểm khi giữ batch 256. |
| G | C | Lớp ẩn 512 và 256 | 92,00 | 90,96 | Ổn | Train đạt 100%, val xấp xỉ C. |
| H | G | 25 epoch | 92,00 | 91,47 | Ổn | Val tăng 0,51 điểm, val loss cuối cao hơn đáy. |
| M | C | Sáu lớp ẩn 256 | 83,00 | 81,37 | Overfit | Train 98,10%, val 81,37%. |
| I | C | Dropout 0,2 | 90,00 | 91,50 | Ổn | Val tăng 0,49 điểm và val loss cuối giảm. |
| J | C | Weight decay 0,0005 | 91,00 | 90,88 | Ổn | Val giảm 0,13 điểm. |
| K | C | Cosine scheduler | 90,00 | 90,65 | Ổn | Val giảm 0,36 điểm trong 10 epoch. |
| L | C | Nhiễu đầu vào 0,05 | 91,00 | 90,85 | Ổn | Val giảm 0,16 điểm. |
| final | I | Chạy lại với seed gốc | 91,50 | 91,50 | Ổn | Lặp lại 91,50% val, cùng dấu vân tay khởi tạo. |

## Ba hình trình chiếu

- **A, đường cong train và val.** Hai loss còn giảm ở epoch 10 và train accuracy mới đạt 52,90%. B kiểm tra tác động của chuẩn hoá lên underfit.
- **E, đường cong loss.** Validation loss tăng từ 1,576 lên 12,093, trong khi train accuracy đạt 98,33%. Với Adam, một lần thử tiếp theo có thể chỉ giảm learning rate.
- **C và D, hình so sánh.** D chỉ hoàn thành một epoch với learning rate 0,5. Chẩn đoán ghi gradient lên khoảng 3,86 × 10¹⁸ trước khi loss mất tính hữu hạn. Learning rate 0,01 của C là mốc ổn định.

## Cấu hình cuối

I dùng một lớp ẩn 128 nơ-ron ReLU và dropout 0,2. Dropout là thay đổi duy nhất so với C và val tăng từ 91,01% lên 91,50%. SGD với learning rate 0,01, momentum 0,9, batch 128 và 10 epoch giữ điều kiện so sánh của C. Đầu vào HOG và màu được chuẩn hoá bằng thống kê train. Bản final lặp lại kết quả của I với seed_offset bằng 0.

Ba lượt thí nghiệm cao nhất là I (91,50%), H (91,47%) và F-lr (91,03%). Ba lượt thấp nhất là D (20,21%, phân kỳ), A (44,63%) và M (81,37%).

Lớp 40 (Roundabout mandatory) chỉ nhận đúng 2/30 ảnh val. Nhầm nhiều nhất sang lớp 1 (Speed limit 30), 5 ảnh. Cần xem từng ảnh lỗi để phân biệt ảnh mờ với nhầm hình dạng.

## Điều chưa chắc và thử nghiệm tiếp theo

I chỉ hơn H khoảng một ảnh trên validation. Cần thêm bằng chứng để biết chênh lệch có lặp lại trên dữ liệu khác hoặc khi seed thay đổi. Nếu có 30 phút, thử dropout 0,1 so với I và dự đoán val khoảng 91,3%, vì giảm dropout có thể giúp học nhanh hơn nhưng làm yếu hiệu ứng điều chuẩn.
