# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:**Duong Gia Hung
- **Lớp:**CNTT7
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.6. Ô tô rời hàng chờ

> Chấm trực tiếp trên file autofix/hang_doi.py (phương thức roi_hang).

- [ ] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file autofix/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
2 passed in 0.01s

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
(Dán toàn bộ kết quả vào đây – xoá dòng này)

```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | | | đúng
| TH2. Hàng chỉ có 1 ô tô, ô tô đó rời hàng | | | đúng
| TH3. Ô tô cuối rời hàng, sau đó thêm 1 ô tô mới | | |đúng
| TH4. Mã phiếu sửa không có trong hàng | | | đúng

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value |O(n) | Trường hợp xấu nhất (không tìm thấy hoặc node nằm ở cuối) phải duyệt qua toàn bộ $n$ node từ head|
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) |O(1) | Chỉ cần cập nhật lại vài con trỏ liên kết (head, prev.next, tail) và giảm _size trong thời gian hằng số.|

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

không giảm vì danh sách liên kết đôi chỉ giúp gỡ node tại vị trí đã biết trong $O(1)$, nhưng bước tìm node có giá trị value vẫn phải duyệt tuần tự tối đa $n$ phần tử do hàng đợi chưa được đánh chỉ mục hay sắp xếp theo mã phiếu
