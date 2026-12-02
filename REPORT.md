# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603350
Link fork GitHub: https://github.com/YuSh1nafk/K5-L2B-Lab-Day18-HoangDuyVuong-2A202603350-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Kaggle, GPU

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

| Tập | Giữ | Chỉnh | Thêm | Xóa | car | person |
|---|---:|---:|---:|---:|---:|---:|
| test | 127 | 4 | 2 | 12 | 101 | 32 |
| train | 142 | 1 | 4 | 34 | 134 | 13 |

Lỗi lớn nhất của nhãn gán sẵn là coi phần nắp capo của chính xe gắn camera, nằm sát đáy ảnh, là `car`. Đối chiếu XML trước và sau khi rà, 28 khung kiểu này đã được xóa ở tập train, ví dụ hai khung ở `r047` và hai khung ở `r061`. Tập test cũng có lỗi này ở `r019` và `r030`. Nhãn gán sẵn còn bỏ sót vật: `r058` được thêm hai `person`, `r053` và `r056` mỗi ảnh được thêm một `car`.

Trường hợp khó là xe rất nhỏ ở xa. Ví dụ, ở `r046` có xe chỉ khoảng 9×7 pixel, dưới ngưỡng 12×12 của quy tắc nhãn, nên khó quyết định có giữ hay không. Một xe thêm trong XML có thể không xuất hiện trong nhãn train vì lệnh `labels` không giữ khung quá nhỏ. Sau khi rà, tập train chỉ có 13 `person` so với 134 `car`, nên model có ít mẫu người thật để học.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 60.0

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 53.4 | 65.5 | 41.3 | 77.0 |
| synth_only | 35.5 | 41.5 | 29.6 | 95.5 |

`synth_only` đạt 95.5 trên ảnh mô phỏng nhưng chỉ 35.5 trên ảnh thật, tức gap 60.0 điểm. Recall trên ảnh thật chỉ 26.3 trong khi precision là 83.3: model báo ít nhưng phần lớn là đúng, lỗi chính là bỏ sót. Trong `results/synth_only_misses.jpg`, ở ảnh `r028`, xe trắng lớn bên phải bị bỏ sót. Xe bị mép ảnh cắt và che khuất xe phía sau, có thể đây là lý do model khó nhận ra. Cùng ảnh này, `thu4` đã tìm được chiếc xe đó.

Khác biệt nhìn thấy: ảnh thật thường có nhiều xe nhỏ ở xa, bị che và có vùng nắng, bóng râm tương phản mạnh. Trong các ảnh mô phỏng ở `results/thu3_batch.jpg`, cảnh lặp lại một xe buýt lớn giữa đường với một người đứng phía trước và không có khung `car` nào.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

| Lượt | Ảnh mô phỏng | Augmentation | AP50 thật | car | person |
|---|---:|---|---:|---:|---:|
| thu1 | 200 | không | 60.3 | 71.6 | 49.1 |
| thu2 | 100 | không | 59.3 | 69.3 | 49.3 |
| thu3 | 150 | fliplr 0.5 | 60.2 | 72.2 | 48.3 |
| thu4 | 150 | fliplr 0.5 + mosaic 1.0 | 64.7 | 70.3 | 59.1 |

Ghi chú `note` của thu2, thu3 và thu4 được chép từ thu1 nên không đúng nội dung. Giả thuyết dưới đây được ghi lại sau khi chạy. Cả bốn lượt dùng seed 0, 400 bước, imgsz 480, freeze 10.

- **thu1**. Giả thuyết: thêm 200 ảnh mô phỏng vào 30 ảnh thật giúp model tốt hơn trên ảnh thật. Kết quả: 53.4 → 60.3 (+6.9), `person` 41.3 → 49.1. Quyết định: giữ cách trộn và thử ít ảnh mô phỏng hơn.
- **thu2**. Giả thuyết: 100 ảnh mô phỏng có thể đã đủ. Kết quả: 59.3, thấp hơn thu1 1.0 điểm, quá nhỏ để kết luận số nào tốt hơn. Quyết định: thử mức ở giữa là 150.
- **thu3**. Giả thuyết: lật ngang cho model thấy vật ở hai hướng. Kết quả: 60.2. Lượt này đổi hai yếu tố so với thu2 (100 → 150 ảnh và thêm `fliplr` 0.5), nên không tách được tác động của riêng lật ngang. Quyết định: giữ nguyên rồi thêm ghép ảnh.
- **thu4**. Giả thuyết: `mosaic` tạo bối cảnh và vị trí vật đa dạng hơn. Chỉ thêm `mosaic` 1.0 so với thu3. Kết quả: 60.2 → 64.7 (+4.5), `person` 48.3 → 59.1 nhưng `car` 72.2 → 70.3. Recall chung giảm 57.9 → 54.1, precision tăng 77.8 → 84.7. Quyết định: chọn thu4 vì AP50 cao nhất.

Ảnh mô phỏng được lấy theo seed, không đặt điều kiện lọc và không loại ảnh nào. Đây là thiếu sót: trong `results/thu3_batch.jpg`, cả sáu ảnh mô phỏng đều có cảnh xe buýt gần giống nhau. Bước tiếp theo nên thử `min_car`, `min_person` hoặc loại ảnh lặp.

Trong `results/thu3_batch.jpg`, ảnh `r069` đã lật ngang và khung vẫn đi theo xe. Trong `results/thu4_batch.jpg`, các mảnh ghép vẫn cho thấy rõ người và khung khớp với người. Ghép ảnh làm một số vật bị cắt, ví dụ khung `person` ở mép ô `train-s-02-0002` chỉ còn một phần rất nhỏ.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 53.4 | 65.5 | 41.3 | 52.6 | 75.3 | 77.0 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 35.5 | 41.5 | 29.6 | 26.3 | 83.3 | 95.5 |
| thu4 | 30+150+0 | 400 | 480 | 10 | 64.7 | 70.3 | 59.1 | 54.1 | 84.7 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 60.3 | 71.6 | 49.1 | 54.1 | 83.7 | 100.0 |
| thu3 | 30+150+0 | 400 | 480 | 10 | 60.2 | 72.2 | 48.3 | 57.9 | 77.8 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 59.3 | 69.3 | 49.3 | 56.4 | 81.5 | 100.0 |

Cấu hình đã chọn: thu4 (+11.3 điểm AP50 so với real_only: 64.7 − 53.4).

Chọn `thu4` vì AP50 trên ảnh thật cao nhất: 64.7, hơn `real_only` 11.3 điểm. Phần tăng lớn nhất đến từ `person` (41.3 → 59.1), còn `car` tăng 65.5 → 70.3. So riêng thu3 với thu4, `mosaic` đi cùng mức tăng 4.5 điểm. Đổi lại, số `car` tìm được ở ngưỡng 0,25 giảm từ 65 xuống 59 trên 101 vật. Trong `results/thu4_misses.jpg`, nhiều xe nhỏ và người ở xa vẫn bị bỏ sót, ví dụ ở `r028` và `r020`.

Giới hạn: 24 ảnh này vừa dùng để chọn cấu hình vừa dùng để báo kết quả, nên 64.7 có thể lạc quan hơn kết quả trên ảnh mới. Tập chỉ có 32 `person`; số người tìm được ở ngưỡng 0,25 chỉ tăng từ 12 (thu3) lên 13 (thu4), nên AP50 `person` rất nhạy với vài vật. Mỗi cấu hình chỉ chạy với một seed, vì vậy chênh lệch vài điểm giữa các lượt chưa chắc do thay đổi cấu hình. Cần chạy thêm seed và đo trên tập ảnh riêng để khẳng định.
