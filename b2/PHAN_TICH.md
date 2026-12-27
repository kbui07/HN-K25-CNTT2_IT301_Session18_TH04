
# PHÂN TÍCH VÀ THIẾT KẾ: BẢNG KÊ BƯU PHẨM VIETTEL POST

## 1. Input / Output

| Chức năng | Input | Output |
|---|---|---|
| Xem các bưu cục | Không có | Tên bưu cục và số bưu phẩm |
| Nhận bưu phẩm | Số bưu cục, mã bưu phẩm, giờ nhận | Thông báo nhận thành công hoặc lỗi |
| Xem bảng kê chung | Danh sách các bưu cục | Danh sách bưu phẩm theo giờ và tổng số phép so sánh |
| Xem theo khung giờ | Giờ bắt đầu, giờ kết thúc | Danh sách bưu phẩm trong khoảng thời gian |
| Thoát | Lựa chọn 5 | In thông báo tạm biệt và kết thúc |

### Các trường hợp đặc biệt

- Bưu cục không hợp lệ: báo lỗi số bưu cục.
- Mã không đúng định dạng: báo lỗi mã bưu phẩm.
- Mã đã tồn tại ở bất kỳ bưu cục nào: báo mã đã có.
- Giờ không đúng định dạng hoặc ngoài khoảng cho phép: báo lỗi giờ.
- Giờ nhận nhỏ hơn giờ cuối của bưu cục: từ chối nhận.
- Khung giờ bắt đầu lớn hơn giờ kết thúc: báo lỗi.
- Không có bưu phẩm trong khung giờ: in thông báo không có bưu phẩm.
- Không có bưu cục hoặc tất cả bưu cục rỗng: bảng kê rỗng, 0 phép so sánh.
- Chỉ có một bưu cục: trả về danh sách mới, không làm thay đổi dữ liệu ban đầu.

## 2. Luồng chương trình

### Chức năng nhận bưu phẩm

1. Nhập số thứ tự bưu cục.
2. Kiểm tra số bưu cục có hợp lệ không.
3. Nhập mã bưu phẩm và chuẩn hóa thành chữ in hoa.
4. Kiểm tra định dạng mã.
5. Kiểm tra mã có bị trùng trong tất cả bưu cục không.
6. Nhập giờ nhận và kiểm tra định dạng.
7. Kiểm tra giờ nhận không sớm hơn bưu phẩm cuối.
8. Nếu hợp lệ, thêm bưu phẩm vào cuối danh sách.
9. In thông báo thành công.

### Chức năng xem bảng kê chung

1. Khởi tạo danh sách kết quả rỗng.
2. Khởi tạo bộ đếm phép so sánh bằng 0.
3. Lấy danh sách bưu phẩm của từng bưu cục theo thứ tự.
4. Sử dụng merge_two để trộn danh sách hiện tại với danh sách tiếp theo.
5. Cộng số phép so sánh vào tổng.
6. Trả về bảng kê chung và tổng số phép so sánh.

### Chức năng xem theo khung giờ

1. Nhập giờ bắt đầu và giờ kết thúc.
2. Kiểm tra định dạng hai mốc giờ.
3. Kiểm tra giờ bắt đầu không muộn hơn giờ kết thúc.
4. Gọi merge_all để tạo bảng kê chung.
5. Duyệt bảng kê và lấy các bưu phẩm thỏa mãn điều kiện.
6. In kết quả hoặc thông báo không có bưu phẩm.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

### 3.1. Giải thuật merge_two

- Tạo danh sách kết quả rỗng.
- Sử dụng hai biến i và j để duyệt hai danh sách.
- Khi cả hai danh sách còn phần tử:
  - Tăng bộ đếm phép so sánh.
  - So sánh giờ nhận tại hai vị trí.
  - Nếu giờ bên trái nhỏ hơn hoặc bằng bên phải, lấy phần tử bên trái.
  - Ngược lại, lấy phần tử bên phải.
- Sao chép các phần tử còn lại.
- Trả về danh sách mới và số phép so sánh.

### 3.2. Giải thuật merge_all

- Khởi tạo kết quả bằng danh sách rỗng.
- Duyệt lần lượt từng bưu cục.
- Trộn kết quả hiện tại với danh sách bưu phẩm của bưu cục đang xét.
- Cộng số phép so sánh sau mỗi lần trộn.
- Trả về kết quả cuối cùng và tổng phép so sánh.

### 3.3. Lưu đồ

```text
          BẮT ĐẦU
              |
              v
    Khởi tạo result = []
    comparisons = 0
              |
              v
     Còn bưu cục tiếp theo?
          /       \
        Có         Không
        |             |
        v             v
    Lấy danh sách   Trả về result
    bưu phẩm        và comparisons
        |             |
        v             v
    merge_two       KẾT THÚC
        |
        v
    Cộng số phép
    so sánh
        |
        +--------> Quay lại
```

### 3.4. Chạy tay trên dữ liệu mẫu

**Lần 1: Bưu cục Cầu Giấy**

Danh sách:

- 07:10 | VP1001
- 08:40 | VP1004
- 10:05 | VP1007

Trộn với danh sách rỗng.

Số phép so sánh: 0.

**Lần 2: Bưu cục Hà Đông**

Danh sách Hà Đông:

- 07:10 | VP1002
- 09:00 | VP1005

Trộn với kết quả Cầu Giấy.

Kết quả:

- 07:10 | VP1001
- 07:10 | VP1002
- 08:40 | VP1004
- 09:00 | VP1005
- 10:05 | VP1007

Số phép so sánh lần này: 4.

Tổng cộng: 4.

**Lần 3: Bưu cục Long Biên**

Danh sách Long Biên:

- 06:55 | VP1003
- 08:40 | VP1006
- 11:30 | VP1008

Trộn với kết quả hiện tại.

Kết quả cuối cùng:

1. 06:55 | VP1003
2. 07:10 | VP1001
3. 07:10 | VP1002
4. 08:40 | VP1004
5. 08:40 | VP1006
6. 09:00 | VP1005
7. 10:05 | VP1007
8. 11:30 | VP1008

Số phép so sánh lần này: 7.

Tổng số phép so sánh: 4 + 7 = 11.

### Bảng tổng hợp

| Bưu cục | Số phép so sánh lần trộn | Tổng tích lũy |
|---|---:|---:|
| Cầu Giấy | 0 | 0 |
| Hà Đông | 4 | 4 |
| Long Biên | 7 | 11 |

## 4. Quy định cùng giờ

Trong hàm merge_two sử dụng điều kiện:

```python
if left[i][0] <= right[j][0]:
```

Khi hai bưu phẩm có cùng giờ nhận, phần tử bên trái được đưa vào kết quả trước.

Hàm merge_all trộn các bưu cục theo đúng thứ tự ban đầu. Kết quả của các bưu cục trước luôn nằm ở bên trái khi trộn với bưu cục tiếp theo.

Vì vậy, khi hai bưu phẩm cùng giờ, bưu phẩm thuộc bưu cục đứng trước sẽ được giữ thứ tự ưu tiên.

Cách làm này đảm bảo tính ổn định của thuật toán trộn và không làm thay đổi dữ liệu ban đầu.

## 5. Chi phí khi có k bưu cục

Giả sử có k bưu cục, mỗi bưu cục có m bưu phẩm.

Khi trộn lần lượt:

- Lần 1: chép khoảng m phần tử.
- Lần 2: chép khoảng 2m phần tử.
- Lần 3: chép khoảng 3m phần tử.
- Lần k: chép khoảng km phần tử.

Tổng số phần tử được chép xấp xỉ:

m + 2m + 3m + ... + km

= m × k(k + 1) / 2

Xấp xỉ O(k² × m).

Để giảm chi phí, có thể sử dụng phương pháp trộn theo cặp hoặc hàng đợi ưu tiên (Min Heap).

Với Min Heap, mỗi lần lấy bưu phẩm có giờ nhỏ nhất trong các bưu cục, sau đó đưa phần tử tiếp theo của bưu cục đó vào heap. Cách này giúp giảm chi phí trộn khi có nhiều bưu cục.
```
