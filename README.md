# AI File Manager

Ứng dụng desktop quản lý và tìm kiếm tài liệu bằng Python, PySide6 và SQLite. Ứng dụng lập chỉ mục nội dung tài liệu trên máy, hỗ trợ tìm kiếm theo tên file hoặc ngữ nghĩa nội dung.

![Ảnh chụp giao diện AI File Manager](ui/assets/screenshot.png)

## Tính năng

- Quét thư mục đã chọn và các thư mục con; hỗ trợ PDF, DOCX và TXT.
- Tìm kiếm theo tên file hoặc nội dung tài liệu.
- Lọc theo định dạng và thông tin công văn: số công văn, ngày ký, ngày hiệu lực và deadline.
- Xem trước nội dung tài liệu và mở file bằng ứng dụng mặc định.
- Lưu dữ liệu và embeddings trong SQLite; dữ liệu hiện có được đọc khi mở ứng dụng và không bị xóa khi chọn thư mục khác.
- Xóa dữ liệu đã lập chỉ mục từ bảng **Cài đặt**. Thao tác này không xóa file gốc.

## Yêu cầu

- Python tương thích với các phiên bản thư viện trong `requirements.txt`.
- Khóa Gemini API để dùng tính năng chuyển đổi câu tìm kiếm tự nhiên. Khóa được đọc từ biến môi trường `GEMINI_API_KEY` hoặc file `.env`.
- Kết nối Internet trong lần chạy đầu để tải model Sentence Transformers và khi gọi Gemini.

## Cài đặt và chạy

Mở PowerShell tại thư mục dự án:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Tạo file `.env` ở thư mục gốc dự án:

```dotenv
GEMINI_API_KEY=your_gemini_api_key
```

Sau đó chạy ứng dụng:

```powershell
python main.py
```

Không chia sẻ hoặc commit file `.env`, vì file này chứa khóa API cá nhân. File `.env` đã được liệt kê trong `.gitignore`.

## Sử dụng

1. Mở ứng dụng và chọn **Chọn thư mục** để lập chỉ mục tài liệu.
2. Chọn tìm theo **Tên file** hoặc **Nội dung**, nhập từ khóa và chọn định dạng nếu cần.
3. Với tài liệu công văn, dùng nhóm **Bộ lọc công văn** để lọc theo số và các mốc ngày.
4. Chọn một kết quả để xem trước nội dung; nhấp đúp để mở file.
5. Chọn biểu tượng bánh răng để mở **Cài đặt**. Nút **Xóa database** xóa dữ liệu đã lưu sau khi xác nhận.

## Dữ liệu và quyền riêng tư

- Database SQLite được lưu tại `database/database.db`. Database chứa thông tin file, nội dung đã trích xuất và các đoạn văn bản cùng embeddings phục vụ tìm kiếm.
- Embeddings được tạo cục bộ bằng model `intfloat/multilingual-e5-base`. Lần đầu chạy, model cần được tải xuống; quá trình lập chỉ mục có thể sử dụng nhiều CPU.
- Khi tìm kiếm theo nội dung, câu truy vấn được gửi đến Gemini để viết lại trước khi tìm kiếm. Nội dung tài liệu được xử lý và lập chỉ mục cục bộ.
- Xóa database chỉ xóa dữ liệu đã lập chỉ mục, không xóa các tài liệu gốc.

## Cấu trúc chính

```text
main.py                 Điểm khởi chạy ứng dụng
ui/                     Giao diện PySide6 và stylesheet
function/               Tìm kiếm, lập chỉ mục và thao tác file
process/                Trích xuất, chia đoạn và tạo embeddings
database/               SQLite và dữ liệu embeddings
```
