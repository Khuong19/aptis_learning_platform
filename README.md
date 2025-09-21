## APTIS Learning Platform – Tài liệu hướng dẫn

### Tổng quan
Ứng dụng gồm 2 phần: `backend` (Node.js/Express/TypeScript) và `frontend` (Next.js/TypeScript). Hệ thống hỗ trợ quản lý bài thi, ngân hàng câu hỏi, tạo nội dung bằng AI, xử lý âm thanh và dashboard cho học viên/giáo viên/quản trị.

### Kiến trúc thư mục
```
backend/        # API, xử lý nghiệp vụ, tích hợp Firebase, Gemini, ElevenLabs
frontend/       # Next.js App Router, UI/UX, gọi API
excel_templates/# Mẫu Excel nhập dữ liệu
uploads/        # Lưu trữ file âm thanh được tạo/upload (chỉ môi trường dev)
```

### Yêu cầu hệ thống
- Node.js 20.x trở lên
- npm 10.x trở lên
- FFmpeg (Windows có thể cài qua Winget)
- Tài khoản/khóa cho dịch vụ tích hợp khi cần: Google Gemini (GEMINI_API_KEY), ElevenLabs (ELEVENLABS_API_KEY), Firebase Admin SDK (GOOGLE_APPLICATION_CREDENTIALS)

### Biến môi trường
- Backend (xem thêm trong backend/.env.example):
  - `PORT` (mặc định 5000)
  - `FRONTEND_URL` (mặc định http://localhost:3000)
  - `JWT_SECRET` (bắt buộc)
  - `GEMINI_API_KEY` (nếu dùng AI text)
  - `ELEVENLABS_API_KEY` (nếu dùng AI voice)
  - `API_KEY_ENCRYPTION_KEY` (khóa 32 bytes để mã hóa)
  - `GOOGLE_APPLICATION_CREDENTIALS` (đường dẫn file JSON Firebase Admin)
  - `GCLOUD_PROJECT` (ID project nếu dùng Firebase)
  - `API_BASE_URL` (dùng khi build URL upload, mặc định http://localhost:5000)
  - Trên Windows: `LOCALAPPDATA` được dùng để tìm ffmpeg nếu cài qua Winget
- Frontend:
  - `NEXT_PUBLIC_API_URL` (ví dụ http://localhost:5000/api)

### Cài đặt và chạy dev
1) Backend
```
cd backend
npm install
cp .env.example .env   # tạo file .env và cập nhật giá trị
npm run dev            # chạy ở http://localhost:5000
```

2) Frontend
```
cd frontend
npm install
cp .env.local.example .env.local  # tạo file env và cập nhật NEXT_PUBLIC_API_URL
npm run dev                        # chạy ở http://localhost:3000
```

Lưu ý: Trước khi test lại, hãy dừng các server cũ và khởi động mới từ sạch theo quy tắc dự án.

### Build sản phẩm
1) Backend
```
cd backend
npm run build   # biên dịch TypeScript -> dist
npm run start   # chạy node dist/index.js
```

2) Frontend
```
cd frontend
npm run build
npm run start   # Next.js production server
```

### Kiểm thử nhanh
- Mở http://localhost:3000
- Đảm bảo `NEXT_PUBLIC_API_URL` trỏ tới backend `http://localhost:5000/api`
- Gọi thử endpoint root backend: `GET http://localhost:5000/` để kiểm tra status

### Ghi chú về bảo mật & dữ liệu
- Không commit file `.env`, khóa bí mật, hoặc file `GOOGLE_APPLICATION_CREDENTIALS` vào repo
- Thư mục `uploads/` chỉ nên dùng cho dev; production nên dùng object storage (S3/GCS)
- Thiết lập CORS bằng `FRONTEND_URL` phù hợp môi trường

### Tài liệu triển khai chi tiết
- `DEPLOYMENT.md` - Các kịch bản triển khai trên Windows Server, Linux (systemd), Docker, và cấu hình proxy (Nginx/Caddy)
- `FIREBASE_SETUP.md` - Hướng dẫn chi tiết cấu hình Google Firebase (Authentication, Firestore, Storage)


