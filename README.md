# X-y-D-ng-H-Th-ng-Ph-t-Ngu-i
Phạt Nguội AI

Hệ thống hỗ trợ phát hiện người đi xe máy không đội mũ bảo hiểm và nhận dạng biển số xe từ ảnh camera, tạo hồ sơ vi phạm chờ cán bộ xác minh. Đồ án CDIO, môn CS297S, Trường Đại học Duy Tân. Nhóm 2, giảng viên hướng dẫn: cô Nguyễn Phúc Minh Tú.

Hệ thống chỉ đề xuất. Cán bộ xác minh là người quyết định cuối cùng. Dữ liệu chủ xe trong sản phẩm là dữ liệu giả lập.

Chức năng
Tải ảnh, phát hiện helmet / without-helmet và vùng License-plate bằng YOLOv8.
Đọc ký tự biển số (PaddleOCR, nếu chưa cài thì dùng EasyOCR).
Làm mờ vùng biển số trong ảnh kết quả.
Tạo hồ sơ chờ duyệt, cán bộ bấm Duyệt hoặc Từ chối. Hồ sơ lưu trong SQLite.
Luồng xử lý
Ảnh camera -> YOLOv8n (mũ bảo hiểm) -> YOLOv8n (biển số) -> cắt biển + tiền xử lý -> OCR -> hồ sơ chờ duyệt -> cán bộ xác minh
Kết quả thực nghiệm (tập test, Colab Tesla T4)
Mô-đun	Chỉ số	Giá trị
Mũ bảo hiểm (YOLOv8n, 401 ảnh)	mAP@0.5	0,815 (lớp without-helmet 0,764)
Biển số (YOLOv8n, VN-Road-LP v4)	mAP@0.5 / Recall	0,995 / 0,993
OCR, 35 biển đọc được	CER	EasyOCR 97,14%, PaddleOCR 54,29%

Hạn chế: ảnh bị thu về 640×640 nên biển rất nhỏ, OCR còn yếu. Xem chi tiết trong báo cáo.

Cài đặt và chạy

Yêu cầu Python 3.10 trở lên.

bash
git clone <đường-dẫn-repo>
cd phat-nguoi-ai
pip install -r requirements.txt

Tạo thư mục models/ và đặt vào hai file trọng số:

models/helmet_best.pt   # mô hình mũ bảo hiểm
models/plate_best.pt    # mô hình biển số

Trọng số: 

Chạy:

bash
uvicorn app:app --reload

Mở http://127.0.0.1:8000, tải ảnh và bấm Phân tích. Không cần tài khoản đăng nhập.

Cấu trúc thư mục
app.py            # backend FastAPI: /api/analyze, /api/violations
static/index.html # giao diện web
models/           # trọng số YOLO (không đưa lên git nếu nặng)
violations.db     # CSDL SQLite, tự tạo khi chạy
API
Phương thức	Đường dẫn	Mô tả
POST	/api/analyze	 trả khung phát hiện, biển số, ảnh đã làm mờ
POST	/api/violations	Tạo hồ sơ chờ duyệt
GET	/api/violations	Danh sách hồ sơ
PATCH	/api/violations/{id}	Trạng thái done hoặc rej
Dữ liệu và công cụ
Bộ dữ liệu trên Roboflow Universe: helmet-without-helmet (401 ảnh), VN-Road-LP v4 (884 ảnh, CC BY 4.0).
Thư viện: Ultralytics (YOLOv8), EasyOCR, PaddleOCR, OpenCV, FastAPI.
Trợ lý AI hỗ trợ viết mã và báo cáo: Claude, Antigravity (Gemini). Lịch sử câu lệnh: 
Bảo mật
Không lưu API key trong mã nguồn. Dùng biến môi trường (ví dụ ROBOFLOW_API_KEY).
Ảnh kết quả đã làm mờ biển số. Thông tin chủ xe là giả lập.
Giới hạn và hướng phát triển

Dữ liệu mũ bảo hiểm còn ít, OCR còn yếu với ảnh nhỏ, chưa có theo vết SORT. Hướng tới: cắt biển từ ảnh gốc độ phân giải cao, thêm SORT, nâng lên YOLO11, triển khai trực tuyến.

Thành viên
Phạm Huyền Thư (đội trưởng)
Nguyễn Trần Bảo Yến
Giấy phép
Dữ liệu huấn luyện theo giấy phép của từng bộ trên Roboflow Universe.
