# Nhóm 14 – Điện toán đám mây

## Đề tài
**Phát hiện bông lúa mì trên ảnh đồng ruộng bằng mô hình YOLO11n.**

## Thành viên
- Đoàn Thị Song
- Ma Văn Hùng
- Nguyễn Văn Yên
- Đàm Tuấn Đạt

**Giảng viên hướng dẫn:** TS. Nguyễn Đức Bình  
**Đơn vị:** Trường Đại học Công nghệ Thông tin và Truyền thông – Đại học Thái Nguyên.

## Website xem trước
- Mã nguồn giao diện: [thư mục docs](./docs/)
- Địa chỉ GitHub Pages dự kiến: https://mavanhung123dhtn-rgb.github.io/nhom14-dien-toan-dam-may/

> Trang GitHub Pages chỉ phục vụ giao diện tĩnh. Để tự động xuất bản, vào **Settings → Pages → Build and deployment → Source → GitHub Actions**. Workflow đã được thêm trong `.github/workflows/pages.yml`. Sau khi bật nguồn và workflow chạy thành công, GitHub sẽ cung cấp địa chỉ website. Địa chỉ dự kiến chưa được xác nhận hoạt động.

## Kiến trúc Cloud dự kiến
Trình duyệt → API Gateway → S3 → SQS → AWS Lambda (YOLO11n ONNX) → DynamoDB/S3 → trả kết quả.

## Trạng thái trung thực của dự án
- Giao diện web tiếng Việt có thể xem trên GitHub Pages sau khi bật xuất bản.
- Mã nguồn localhost, API, mã AWS SAM và hướng dẫn triển khai nằm trong gói dự án ZIP bàn giao.
- AWS **chưa được triển khai trên tài khoản thật**; chưa có URL API Gateway hoặc SiteUrl do CloudFormation cấp.
- Gói hiện tại **chưa có trọng số `best.pt` hoặc `best.onnx` đã huấn luyện riêng cho bông lúa mì**. Vì vậy chưa thể xác nhận nhận diện bông lúa mì thật.
- Khi chưa kết nối API AWS, website chỉ hiển thị giao diện và thông báo chưa kết nối; không tự tạo khung hoặc số đếm giả.

## Huấn luyện mô hình
Dùng notebook `notebooks/Colab_Huan_Luyen_YOLO11n_GWHD.ipynb` trong gói ZIP để huấn luyện YOLO11n trên GWHD bằng Google Colab GPU. Sau khi huấn luyện, đặt `best.pt` vào `models/best.pt` để chạy localhost; dùng `best.onnx` cho AWS. Chỉ dùng trọng số đã huấn luyện đúng lớp `wheat_head`, không thay bằng trọng số YOLO mặc định COCO.

## Chạy thử tại máy
Giải nén gói ZIP, mở `run_web.bat`, sau đó truy cập `http://127.0.0.1:8000`. Chi tiết nằm trong `README.md` của gói dự án và `HUONG_DAN_CHAY_LOCALHOST.txt`.

## Kiểm thử
Bộ kiểm thử cục bộ đã chạy: **30/30 bài kiểm thử đạt**. Kết quả này xác nhận các ca kiểm thử phần mềm, không phải bằng chứng mô hình đã nhận diện chính xác trên ảnh thực tế hay hệ thống đã chạy trên AWS.

## Lưu ý triển khai
AWS có thể phát sinh phí. Trước khi triển khai, cấu hình AWS Budgets, kiểm tra quyền IAM, vùng dịch vụ và giới hạn tài nguyên. Không đưa khóa truy cập AWS, mã truy cập demo hoặc trọng số riêng tư lên kho GitHub.
