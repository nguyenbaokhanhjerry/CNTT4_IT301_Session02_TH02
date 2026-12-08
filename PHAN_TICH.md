# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ                                          | Thông báo trong các bẫy                                           |
| --------- | ------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| 1         | không nhập          | số cuốn sách, tổng giá trị tồn kho                                | kho sách trống                                                    |
| 2         | string              | thông báo nhập sách thành công và thông tin sách mới vừa nhập vào | tất cả các mục trống mã sách tồn tại số lượng và giá bán là số âm |
| 3         | string              | thông báo bán thành công                                          | mã sách không cso số lượng bán âm và không đủ số lượng sách bán   |
| 4         | không nhập          | hiển thị 3 đầu sách có số lượng tồn kho lớn nhất                  | kho sách đang trống                                               |
| Menu      | chọn 1-5            |                                                                   |                                                                   |

## 2. Luồng chương trình

chức năng 1: duyệt qua kho, in từng đầu sách kèm số thứ tự, cộng số cuốn sách và tổng giá trị tồn

chức năng 2:

1. nhập mã sách
2. kiểm tra mã sách có tồn tại không
3. nếu có: nhập tiếp số lượng, cộng số lượng vào kho
4. nếu không: nhập tên sách, nhập số lượng, nhập giá bán, thêm sách vào kho

chức năng 3:

1. nhập mã sách
2. kiểm tra sách có trong kho không
3. nếu có: nhập số lượng bán, kiểm tra số lượng bán có đủ với số lượng trong kho không
4. nếu có: trừ số lượng trong kho và in số còn lại
5. nếu không: thông báo số lượng không đủ
6. nếu không: Thông báo không tồn tại sách

chức năng 4:

1. duyệt kho, tạo 1 danh sach bản sao, sắp xếp danh giảm dần theo số lượng, lấy tối đa 3 phần tử đầu

MENU: Hiển thị menu, chọn chức năng, chia ra tồn tại và không tồn tại

1. nếu có: thực hiện chức năng
2. nếu khong: thong bao chỉ co chuc nang tu 1 -5 và yêu cầu nhập lại

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do                                                                           |
| --------- | --------------- | ------------------------------------------------------------------------------- |
| 1         | O(n)            | Duyệt qua n đầu sách một lần để in và cộng tổng cuốn, tổng giá trị              |
| 2         | O(n)            | Tìm mã phải duyệt tuần tự tối đa n sách; cộng dồn hoặc append cuối list là O(1) |
| 3         | O(n)            | Tìm mã duyệt tối đa n sách; trừ tồn là O(1)                                     |
| 4         | O(n log n)      | Sao chép kho O(n) rồi sắp xếp O(n log n); in 3 dòng là O(1)                     |
