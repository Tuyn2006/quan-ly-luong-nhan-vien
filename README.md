# Quản lý lương nhân viên

Bài tập môn điện toán đám mây: một trang web chạy trên GitHub Pages, lưu dữ liệu lên GitHub qua GitHub REST API.

Trang web: https://tuyn2006.github.io/quan-ly-luong-nhan-vien/

## Cách dùng

- Ai mở trang cũng xem được bảng lương.
- Muốn thêm, sửa, xóa: dán fine-grained token ở cuối trang rồi bấm Kết nối.
- Tạo token: Settings, Developer settings, Personal access tokens, Fine-grained tokens.
  Chọn Only select repositories, chọn repository này, cấp quyền Contents: Read and write.

Dữ liệu nằm trong `data/nhan-vien.json`. Mỗi lần thêm, sửa, xóa tạo một commit.

## Lưu ý

- Dữ liệu và lịch sử dữ liệu là công khai, chỉ dùng tên và lương giả.
- Không ghi token vào code và không gửi token cho người khác.
