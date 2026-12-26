# Phân tích và thiết kế: soát vé Lotte Cinema

## 1. Input / Output

| Chức năng | Input | Output khi thành công | Trường hợp lỗi / biên |
|---|---|---|---|
| `scan(tickets, scanned, code_text)` | Dict mã vé → ghế, set vé đã quét, mã nhập dạng chuỗi | Trả ghế, thêm mã chuẩn hóa vào `scanned` | Mã không thuộc suất (kể cả vé đã hoàn): `Vé không thuộc suất chiếu này: <MÃ>`; quét trùng: `Vé <MÃ> đã quét, ghế <ghế>`, không đổi set |
| `refund(tickets, scanned, code_text)` | Cùng dữ liệu trên | Trả ghế và xóa vé khỏi dict `tickets` | Mã không thuộc suất: cùng thông báo trên; vé đã quét: `Vé đã quét, không hoàn được`, không xóa vé |
| `arrived_line(tickets, scanned)` | Dict vé hiện thuộc suất và set đã quét | Chuỗi `Đã vào k/n khách` | Sau hoàn vé, `n` giảm; vé đã quét không được hoàn nên vẫn tính là khách đã vào |
| `not_arrived(tickets, scanned)` | Dict vé hiện thuộc suất và set đã quét | List chuỗi `MÃ (ghế)` theo thứ tự bán | Không còn vé chưa vào: list rỗng; CLI in `Chưa vào: không có` |
| Menu | Lựa chọn và mã vé nhập từ bàn phím | In kết quả tương ứng; thoát in số đã vào | Lựa chọn sai in thông báo không hợp lệ; lỗi quét/hoàn in `Lỗi: ...` rồi tiếp tục menu |

Mã vé được chuẩn hóa bằng cách bỏ khoảng trắng đầu/cuối và đổi thành chữ hoa; ví dụ ` lt1001 ` được xem là `LT1001`.

## 2. Luồng chương trình

```text
Khởi tạo tickets = make_show(), scanned = set()
Lặp menu:
  Quét: chuẩn hóa mã -> kiểm tra vé có trong dict -> kiểm tra set đã quét
        -> trả ghế và thêm mã vào set.
  Hoàn: chuẩn hóa mã -> kiểm tra vé thuộc suất -> từ chối nếu đã quét
        -> xóa vé khỏi dict để ghế được mở bán lại.
  Thống kê: in số đã vào/tổng vé hoặc danh sách vé chưa vào.
  Thoát: in số đã vào và kết thúc.
Lỗi thao tác được báo, không làm dừng menu.
```

## 3. Sau từng thao tác trong màn hình mẫu

Ký hiệu `D0` là dict 8 vé ban đầu theo thứ tự bán:
`LT1001:F07, LT1002:F08, LT1003:G01, LT1004:G02, LT1005:H10, LT1006:H11, LT1007:A01, LT1008:A02`.

| Thao tác | `scanned` sau thao tác | Số vé trong `tickets` | Kết quả |
|---|---|---:|---|
| Bắt đầu | `{}` | 8 | — |
| Quét `LT1001` | `{"LT1001"}` | 8 | Mời vào ghế F07 |
| Quét lại `lt1001` | `{"LT1001"}` | 8 | Báo đã quét, ghế F07 |
| Quét vé lạ `LT2001` | `{"LT1001"}` | 8 | Báo vé không thuộc suất |
| Quét `lt1003` | `{"LT1001", "LT1003"}` | 8 | Mời vào ghế G01 |
| Hoàn `LT1005` | `{"LT1001", "LT1003"}` | 7 | Xóa LT1005 khỏi dict; ghế H10 mở bán lại |
| Hoàn `LT1003` | `{"LT1001", "LT1003"}` | 7 | Báo không thể hoàn vé đã quét; dict không đổi |

Sau các thao tác trên, dòng số khách là `Đã vào 2/7 khách`. Danh sách chưa vào giữ thứ tự dict: `LT1002 (F08), LT1004 (G02), LT1006 (H11), LT1007 (A01), LT1008 (A02)`.

## 4. Dict, set và Big-O

- `tickets` là dict vì cần tra mã vé và lấy ghế nhanh; dict cũng giữ thứ tự thêm vé để liệt kê theo thứ tự bán.
- `scanned` là set vì chỉ cần ghi nhận vé đã quét và kiểm tra một mã đã quét chưa, không cần lưu ghế trong cấu trúc này. Không dùng list vì kiểm tra `in` trên list phải tìm tuần tự.
- `scan`: trung bình `O(1)` cho tra dict, tra set và thêm vào set; không duyệt danh sách vé.
- `refund`: trung bình `O(1)` để kiểm tra và xóa vé khỏi dict, kiểm tra trạng thái trong set.
- `not_arrived`: `O(n)` vì cần xét từng vé để dựng danh sách theo thứ tự; `arrived_line`: `O(1)` lấy hai độ dài.
