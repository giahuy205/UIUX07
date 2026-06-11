# MediConsult - Nền Tảng Tối Ưu Trải Nghiệm Khám Bệnh & Tư Vấn Y Tế AI 24/7

**MediConsult** là dự án Frontend nhằm giải quyết các rào cản về mặt trải nghiệm người dùng (UI/UX) tại các phòng khám và bệnh viện hiện nay. Dự án tích hợp công nghệ trợ lý ảo AI để phân loại bệnh nhân từ xa, hỗ trợ đặt lịch hẹn nhanh chóng, đồng bộ hồ sơ bệnh án điện tử, và cung cấp các kịch bản kiểm soát chất lượng chuyên sâu.

Ngoài việc khởi chạy cục bộ (local), hệ thống hiện đã được triển khai trực tuyến để trải nghiệm trực tiếp tại: [https://scarlett1712.github.io/UIUX07](https://scarlett1712.github.io/UIUX07)

Dự án được xây dựng dưới dạng **Single Page Application (SPA)** hoàn toàn ở phía Frontend, sử dụng dữ liệu giả lập (mock data) được lưu trữ và đồng bộ liên tục thông qua `localStorage` để mang lại trải nghiệm tương tác trực quan và chân thực nhất.

---

## 🌟 Mục Tiêu Dự Án (UI/UX Optimization)
- **Rút ngắn thời gian chờ đợi:** Người bệnh có thể tự khai báo triệu chứng từ trước thông qua Chatbot AI 24/7 để nhận gợi ý chuyên khoa và đặt lịch khám tức thì.
- **Minh bạch hóa thông tin:** Người bệnh dễ dàng xem lại chẩn đoán, đơn thuốc, chi phí và gửi phản hồi đánh giá trực tiếp sau ca khám.
- **Giảm tải nghiệp vụ:** Tự động hóa lịch trực của bác sĩ, cấu hình gửi tin nhắc hẹn tự động qua SMS/App.
- **Đảm bảo an toàn chuyên khoa:** Tích hợp công cụ trực quan hóa kịch bản chatbot và phân tích sai lệch y học (hallucinations/sai logic) dành cho chuyên gia đầu ngành kiểm duyệt.

---

## 🛠️ Công Nghệ Sử Dụng
- **Core:** React.js (phiên bản mới nhất) kết hợp với Vite.
- **CSS:** CSS Vanilla (thuần) được tùy biến tỉ mỉ, tối ưu hóa giao diện đa thiết bị, hỗ trợ hiệu ứng chuyển động mượt mà (Animations) và bảng màu hiện đại (Glassmorphism & Sleek Dark UI).
- **Icons:** `lucide-react`.
- **State Persistence:** `localStorage` đồng bộ hóa tự động dữ liệu phòng khám, đơn thuốc, lịch hẹn và kịch bản chatbot.

---

## 👥 4 Vai Trò Trong Hệ Thống (User Roles & Features)

Hệ thống được thiết kế phân quyền rõ rệt thành 4 vai trò chính:

### 1. 🧑‍🌾 Người Bệnh (Patient)
*Tối ưu hóa trải nghiệm tự phục vụ và tương tác từ xa:*
- **Giao diện Tổng quan (Dashboard):** Xem nhanh các chỉ số cơ thể gần nhất (chiều cao, cân nặng, nhóm máu), lịch hẹn khám sắp tới và nhắc nhở uống thuốc.
- **Trợ lý AI Chatbot 24/7:** Khai báo triệu chứng trực quan với AI để nhận gợi ý bệnh lý sơ bộ. Chatbot hỗ trợ chuyển tiếp cuộc trò chuyện sang Bác sĩ Chuyên khoa (ca tư vấn trực tiếp có đếm ngược thời gian).
- **Đặt lịch khám thông minh:** Chọn chuyên khoa, chọn bác sĩ phù hợp, thời gian khám cụ thể và nhập triệu chứng ban đầu.
- **Hồ sơ bệnh án điện tử cá nhân:** Xem lại lịch sử các lần khám bệnh trước đó, kết quả xét nghiệm, chi phí khám và đơn thuốc chi tiết.
- **Đánh giá dịch vụ:** Đánh giá số sao (rating) và để lại phản hồi cho bác sĩ sau mỗi lần thăm khám để phòng khám cải thiện chất lượng.

### 2. 🩺 Bác Sĩ (Doctor)
*Tối ưu hóa quy trình khám và quản lý bệnh án:*
- **Dashboard làm việc:** Theo dõi ca trực hiện tại, số lượng lịch hẹn trong ngày và danh sách bệnh nhân đang đợi tư vấn trực tuyến.
- **Quản lý lịch hẹn:** Xác nhận hoặc hủy yêu cầu khám bệnh từ phía bệnh nhân.
- **Tư vấn trực tuyến (Messages):** Nhận kết nối trực tiếp từ Chatbot AI để tư vấn trực tuyến cho người bệnh. Hỗ trợ khung chat có giới hạn thời gian (2 phút demo) để đảm bảo tối ưu hiệu suất.
- **Bệnh án điện tử:** Xem lịch sử bệnh lý của bệnh nhân, nhập chẩn đoán mới, kê đơn thuốc điện tử từ danh mục thuốc có sẵn.
- **Tra cứu thuốc:** Danh mục thuốc chi tiết với các trường thông tin về hoạt chất, chỉ định, chống chỉ định, liều dùng và tác dụng phụ.

### 3. 🛡️ Chuyên Gia Y Khoa (Medical Expert)
*Đảm bảo tính chính xác và an toàn y tế của hệ thống AI:*
- **Thiết kế kịch bản Chatbot (Drag & Drop UI):** Trực quan hóa luồng tư vấn của AI Chatbot dưới dạng sơ đồ cây quyết định (Node-based Graph) để chuyên gia dễ dàng cập nhật và tinh chỉnh kịch bản hỏi bệnh.
- **Đánh giá & Duyệt kết quả AI:** Kiểm tra lịch sử chat của chatbot với người bệnh để gắn cờ (flag) các lỗi y học, ảo giác thông tin (hallucination), sai lệch về giọng điệu hoặc logic y học.

### 4. 💼 Quản Lý Phòng Khám (Clinic Manager)
*Điều phối nhân sự và vận hành phòng khám trơn tru:*
- **Dashboard quản trị:** Biểu đồ trực quan hóa dữ liệu lượt khám, thống kê doanh thu, đánh giá trung bình của bệnh nhân đối với các bác sĩ.
- **Điều phối nhân sự:** Quản lý thông tin bác sĩ, phân chia ca trực của các bác sĩ theo ngày trong tuần.
- **Quản lý Bệnh nhân & Bệnh án:** Theo dõi toàn bộ danh sách bệnh nhân và lịch sử điều trị tại phòng khám.
- **Cấu hình thông báo tự động (Reminders):** Thiết lập kịch bản gửi tin nhắn nhắc nhở tự động trước 1 ngày, trước 2 giờ hoặc tin nhắn chúc mừng sinh nhật qua SMS/Email/App.

---

## 🔑 Tài Khoản Trải Nghiệm Nhanh (Demo Credentials)

Tại màn hình đăng nhập, bạn có thể nhấp chọn nút đăng nhập nhanh hoặc điền thông tin các tài khoản mẫu dưới đây (mật khẩu chung là `123456`):

| Vai trò | Email đăng nhập | Mật khẩu |
| :--- | :--- | :--- |
| **Người bệnh** | `patient@mediconsult.vn` | `123456` |
| **Bác sĩ** | `doctor@mediconsult.vn` | `123456` |
| **Quản lý** | `manager@mediconsult.vn` | `123456` |
| **Chuyên gia** | `expert@mediconsult.vn` | `123456` |

---

## 🚀 Hướng Dẫn Cài Đặt Và Chạy Thử

1. **Yêu cầu hệ thống:** Máy tính của bạn đã cài đặt sẵn [Node.js](https://nodejs.org/).
2. **Cài đặt thư viện phụ thuộc:**
   ```bash
   npm install
   ```
3. **Chạy dự án ở chế độ Phát triển (Development):**
   ```bash
   npm run dev
   ```
4. **Truy cập:** Mở trình duyệt và truy cập vào đường dẫn cục bộ hiển thị trên terminal 
