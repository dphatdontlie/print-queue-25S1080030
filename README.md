# Hàng đợi in phòng máy

Bài thực hành Công nghệ phần mềm - Đề số 5.

- Họ tên: Nguyễn Đăng Phát
- MSSV: 25S1080030
- Lớp: Tin 2H

## Chạy chương trình

Yêu cầu Python 3. Không cần cài thêm thư viện.

```cmd
python app.py
```

## Thông số

- Giá mỗi trang: `200 × (0 + 1) = 200` đồng theo chữ số cuối MSSV.
- Số trang tối đa mỗi lệnh: 20.
- Số tờ giấy ban đầu: 30.

## Các tính năng cần phát triển

1. `gui_lenh_in(ma_sv, so_trang)`: thêm lệnh hợp lệ vào cuối hàng đợi; từ chối số trang ngoài giới hạn hoặc sinh viên đã có lệnh chờ.
2. `xem_hang_doi()`: hiển thị các lệnh theo thứ tự và trả về tổng số trang chờ in.
3. `in_tiep()`: xử lý lệnh đầu tiên, cập nhật giấy và trả về tiền in; trả về -1 và giữ nguyên trạng thái khi hàng đợi trống hoặc thiếu giấy.

Phiên bản khởi đầu giữ ba hàm ở dạng `pass` theo đề bài.
