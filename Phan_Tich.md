Phân tích lỗi: dải Giá tốt

1. Chạy tay k = 3
- Lượt 1 : 
min_index : 7
List sau lượt 1 : [75, 99, 149, 389, 129, 99, 459, 259, 199]

- Lượt 2 : 
min_index : 1
List sau lượt 2 : [75, 99, 149, 389, 129, 99, 459, 259, 199]

- Lượt 3 : 
min_index : 5
List sau lượt 3 : [75, 99, 99, 389, 129, 149, 459, 259, 199]

- Kết quả [75, 99, 99] đúng nhưng trang shop bị lỗi vì list gốc bị thay đổi thứ tự

2. Lỗi đổi list gốc
- Dòng prices[i], prices[min_index] = prices[min_index], prices[i] làm đổi list gốc
- Sửa bằng cách tạo bản sao arr = prices.copy() rồi Selection sort trên arr

3. Lỗi với k âm
- k = -2: vòng for chạy 0 lượt
- prices[:-2] trả về 7 phần tử đầu: [259, 99, 149, 389, 129, 99, 459] nếu list chưa bị thay đổi
- k = 0 tình cờ đúng vì prices[:0] trả về []
- Sửa bằng cách kiểm tra k <= 0 và trả về []

4. Lỗi khi k lớn hơn số món
- List 4 món, k = 10: lỗi ở lượt thứ 5 (i = 4)
- Dòng hoán đổi truy cập prices[4] gây IndexError vì chỉ có chỉ số 0 đến 3
- Sửa bằng k = min(k, len(prices))

5. Số phép so sánh của k lượt
- Công thức: k(2n - k - 1) / 2
- Với n = 2000, k = 5: 9.985 phép so sánh
- Xếp cả list: 2000 × 1999 / 2 = 1.999.000 phép
- Chạy 5 lượt ít hơn 1.989.015 phép so sánh

6. Khi nào chạy k lượt
- Khi k nhỏ hơn nhiều so với n, chỉ cần lấy vài giá thấp nhất
- Khi k = n hoặc k = n - 1, số phép so sánh bằng xếp cả list

7. Bộ nhớ phụ
- Sau khi sửa, bộ nhớ phụ là O(n) vì phải sao chép list
- Có thể dùng heap kích thước k để giữ k giá nhỏ nhất mà không cần chép cả list, tốn O(k) bộ nhớ

8. Bộ dữ liệu thử
- Dữ liệu : prices = [], k = 3
Kết quả mong đợi : []
Kết quả sau khi sửa : []

- Dữ liệu: prices = [3, 1, 2], k = 0
Kết quả mong đợi: []
Kết quả sau khi sửa: []

- Dữ liệu:  prices = [3, 1, 2], k = -2
Kết quả mong đợi: []
Kết quả sau khi sửa: []

- Dữ liệu: prices = [120, 80, 95, 60], k = 10
Kết quả mong đợi: [60, 80, 95, 120]
Kết quả sau khi sửa: [60, 80, 95, 120]

- Dữ liệu: prices = [99, 75, 99, 120], k = 3
Kết quả mong đợi: [75, 99, 99]
Kết quả sau khi sửa: [75, 99, 99]