# NEXUS — Personal Planning System (v0.1)

Ứng dụng web cá nhân để quản lý công việc, lịch trình, thời gian tập trung và theo dõi tiến độ.

## Chạy ứng dụng

- Cách nhanh nhất: mở `index.html` bằng trình duyệt hiện đại.
- Không cần cài thư viện, máy chủ hay tài khoản.

## Đưa lên GitHub Pages

1. Tạo một repository mới trên GitHub.
2. Tải `index.html` và `README.md` lên thư mục gốc của repository.
3. Mở **Settings → Pages**.
4. Ở phần **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn nhánh `main`, thư mục `/(root)`, rồi nhấn **Save**.
6. Đợi GitHub Pages triển khai và mở đường dẫn được hiển thị trong phần Pages.

## Chức năng v0.1

- Tổng quan công việc và tiến độ trong ngày.
- Quản lý công việc: danh mục, ưu tiên, hạn hoàn thành, thời lượng, mức năng lượng và ngày dự kiến.
- Đề xuất công việc tiếp theo dựa trên ưu tiên, thời hạn và lịch dự kiến.
- Lịch tuần với lịch cố định lặp theo thứ và công việc đã xếp ngày.
- Đồng hồ tập trung 25 / 45 / 60 phút, ghi nhận phiên hoàn thành.
- Thống kê công việc, thời gian tập trung, danh mục và hoạt động gần đây.
- Xuất và nhập bản sao dữ liệu JSON.
- Giao diện tương thích màn hình máy tính và điện thoại.

## Lưu trữ và quyền riêng tư

Dữ liệu được lưu trong `localStorage` của trình duyệt trên thiết bị hiện tại. Phiên bản này chưa có đăng nhập, đồng bộ giữa các thiết bị hoặc máy chủ cơ sở dữ liệu. Khi đổi trình duyệt/thiết bị hoặc xóa dữ liệu trang web, dữ liệu không tự đi theo; hãy dùng **Cài đặt & dữ liệu → Xuất** để sao lưu.

## Ghi chú

NEXUS v0.1 là bản MVP đầu tiên. Thuật toán đề xuất là bộ chấm điểm quy tắc đơn giản, có thể giải thích được; nó chưa phải AI và không thay thế quyết định của người dùng.
