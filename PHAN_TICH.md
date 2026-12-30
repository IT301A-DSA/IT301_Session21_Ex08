# Phân tích lỗi doanh thu theo khoảng ngày

## 1. Mảng cộng dồn
Với dữ liệu mẫu, prefix = [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]. Mã cũ tính prefix[5] - prefix[3] = 266 - 131 = 135, tức doanh thu ngày 4 và 5.

## 2. Đổi chỉ số
Ngày 3 đến hết ngày 5 ứng với revenue[2:5]. Tổng quát lo = first_day - 1 và hi = last_day. Tổng là prefix[last_day] - prefix[first_day - 1].

| Trên lịch | Đoạn revenue | Phép trừ |
|---|---|---|
| Ngày 3 đến 5 | revenue[2:5] | prefix[5] - prefix[2] |
| Ngày first_day đến last_day | revenue[first_day - 1:last_day] | prefix[last_day] - prefix[first_day - 1] |

## 3. Khoảng một ngày
Mã cũ trừ cùng một phần tử khi first_day bằng last_day nên ra 0. Bản sửa với ngày 1 tính prefix[1] - prefix[0] = 42 - 0 = 42. Với ngày 7, phép trừ là prefix[7] - prefix[6] = 393 - 346 = 47.

## 4. Giới hạn
Với 1 <= first_day <= last_day <= n, cả first_day - 1 và last_day đều nằm trong [0, n]. Prefix dài n + 1, và khi first_day = 1 dùng prefix[0].

## 5. Vì sao chậm
Dòng build_prefix(revenue) nằm trong vòng lặp câu hỏi. Với 20.000 ngày và 20.000 câu hỏi, mã cũ thực hiện 20.000 × 20.000 = 400.000.000 phép cộng để dựng prefix. Bản sửa chỉ cần 20.000 phép cộng để dựng một lần, rồi dùng 20.000 phép trừ để trả lời.

## 6. Khi dữ liệu thay đổi
Nếu doanh thu thay đổi sau khi dựng prefix thì prefix cũ không phản ánh thay đổi. Cần dựng lại hoặc cập nhật các phần tử cộng dồn bị ảnh hưởng trước khi trả lời.

## 7. Độ phức tạp
Trước sửa O(nq) thời gian với q câu hỏi. Sau sửa O(n + q) thời gian. Mảng cộng dồn dùng O(n) bộ nhớ, danh sách kết quả dùng O(q).

## 8. Bộ dữ liệu thử
| Câu hỏi trên dữ liệu mẫu | Mong đợi | Kết quả chạy |
|---|---|---|
| Ngày 1 đến 1 | 42 | 42 |
| Ngày 10 đến 10 | 63 | 63 |
| Ngày 1 đến 10 | 550 | 550 |
| Ngày 3 đến 4 | 111 | 111 |
| Danh sách câu hỏi rỗng | [] | [] |
