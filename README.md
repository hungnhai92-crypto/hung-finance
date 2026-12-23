# HUNG FINANCE – MVP 1.0

## Tính năng
- Ghi khoản thu và khoản chi.
- Danh mục thu/chi cơ bản.
- Tổng thu, tổng chi và chênh lệch trong tháng hiện tại.
- Thiết lập ngân sách tháng và theo dõi mức sử dụng.
- Lịch sử giao dịch, lọc theo tháng/loại, xóa giao dịch.
- Xuất/nhập bản sao lưu JSON.
- Lưu dữ liệu cục bộ bằng localStorage trên trình duyệt.

## Chạy thử
Mở `index.html` bằng trình duyệt để thử giao diện và các chức năng cơ bản.

## Cài lên iPhone như ứng dụng
Để có nút “Thêm vào Màn hình chính” và chế độ PWA/offline, cần đưa cả thư mục này lên một hosting HTTPS (ví dụ GitHub Pages hoặc Vercel):
1. Tải toàn bộ nội dung ZIP và giải nén.
2. Đưa `index.html`, `manifest.webmanifest`, `sw.js` lên cùng một thư mục trên hosting HTTPS.
3. Mở URL đó bằng Safari trên iPhone.
4. Chọn Chia sẻ → Thêm vào Màn hình chính.

## Lưu trữ và quyền riêng tư
- Giao dịch được lưu trong localStorage của Safari trên thiết bị, không gửi lên máy chủ bởi mã ứng dụng.
- Dữ liệu không tự đồng bộ giữa iPhone và máy tính.
- Xóa dữ liệu website/Safari hoặc đổi thiết bị có thể làm mất dữ liệu. Hãy dùng chức năng “Xuất bản sao lưu” thường xuyên.
- Không nhập mật khẩu ngân hàng, số thẻ hoặc thông tin xác thực vào ứng dụng.
- Đây là MVP, chưa kết nối ngân hàng, chưa có mã PIN/Face ID hoặc mã hóa dữ liệu riêng.

## Quy tắc tính
Số dư tháng = Tổng thu trong tháng - Tổng chi trong tháng.
Đây là dòng tiền ròng trong tháng, không phải tổng tài sản ròng của người dùng.


## Phiên bản 1.1
- Thêm mục Tài khoản & tài sản.
- Nhập số dư ban đầu cho tiền mặt, ngân hàng, tiết kiệm, ví điện tử, đầu tư và tài sản khác.
- Tổng số dư được tính từ số dư ban đầu cộng/trừ các giao dịch mới gắn với tài khoản.
- Dữ liệu cũ được giữ nguyên khi cập nhật cùng website/origin và cùng khóa localStorage.
