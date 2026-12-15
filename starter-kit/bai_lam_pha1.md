# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:**Duong Gia hung
- **Lớp:**CNTT7
- **Link repository:**
- **Hệ điều hành (Windows/macOS):**
- **Phiên bản Python (gõ `python --version`):**

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_o_to | | |
| loc_trung | | |
| goi_het | | |

## 4.2. Hàng ô tô chờ sửa

> Chấm trực tiếp trên file autofix/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x ] enqueue
- [x ] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x ] size

## 4.3. Lịch sửa chữa có nút Hoàn tác

> Chấm trực tiếp trên file autofix/lich_sua.py.

- [x ] huy_sua
- [ x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file autofix/lich_sua.py.

- [ x] hoan_tac đẩy thao tác vào _lam_lai
- [ x] lam_lai
- [ x] dat_sua, huy_sua xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file autofix/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
if len(ma) == 1:
    return True
if ma[0] != ma[-1]:
    return False
return la_doi_xung(ma[1:-1])
# Gọi với chuỗi rỗng: la_doi_xung("")

### b) Tên lỗi Python báo

IndexError: string index out of range

### b) Nguyên nhân

Hàm thiếu trường hợp cơ sở cho chuỗi rỗng (len(ma) == 0), nên khi gọi la_doi_xung("") (hoặc cắt chuỗi chẵn đến khi còn ""), biểu thức ma[0] gây ra IndexError
```