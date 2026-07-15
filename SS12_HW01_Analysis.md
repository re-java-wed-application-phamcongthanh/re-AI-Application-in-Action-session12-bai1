# TÀI LIỆU PHÂN TÍCH YÊU CẦU NGHIỆP VỤ (BUSINESS ANALYSIS DOCUMENT)
## HỆ THỐNG MỞ TÀI KHOẢN NGÂN HÀNG TRỰC TUYẾN (eKYC) - ABC BANK

**Thông tin sinh viên:**
- **Họ và tên:** Phạm Công Thanh
- **Mã sinh viên:** N24DTCN079
- **Lớp:** Đảm bảo chất lượng phần mềm - PTIT

---

### I. PHÂN TÍCH HỆ THỐNG (SYSTEM ANALYSIS)

#### 1. Các tác nhân tham gia hệ thống (Actors)
*   **Khách hàng (Customer / End User):** Đối tượng có nhu cầu mở tài khoản thanh toán tại ABC Bank trực tuyến thông qua ứng dụng Mobile App/Web App mà không cần ra quầy giao dịch.
*   **Hệ thống OCR (Optical Character Recognition System):** Dịch vụ tự động quét, nhận dạng ký tự và trích xuất thông tin văn bản từ ảnh chụp 2 mặt Căn cước công dân (CCCD) của khách hàng.
*   **Hệ thống kiểm tra thực thể sống (Liveness Check System):** Hệ thống nhận dạng sinh trắc học để xác định hình ảnh quét khuôn mặt là của người thật đang thao tác trực tiếp trước camera (chống giả mạo bằng ảnh tĩnh, video phát lại hoặc mặt nạ 3D).
*   **Hệ thống So khớp khuôn mặt (Face Matching System):** Thực hiện tính toán và so sánh mức độ tương đồng giữa khuôn mặt quét trực tiếp (Liveness) và ảnh chân dung trên CCCD.
*   **Cơ sở dữ liệu dân cư / Danh sách cấm (National DB / Internal Blacklist Registry):** Cổng kết nối dữ liệu quốc gia (nếu có) hoặc CSDL danh sách đen nội bộ của ngân hàng để lọc và kiểm tra tính hợp lệ của khách hàng.
*   **Hệ thống Core Banking:** Hệ thống ngân hàng lõi chịu trách nhiệm ghi nhận thông tin khách hàng mới (CIF), tạo số tài khoản và kích hoạt tài khoản thanh toán tự động.

#### 2. Luồng nghiệp vụ từng bước (Business Flow)

##### A. Luồng chính (Happy Path)
1. **Bước 1: Khởi động & Đăng ký thông tin**: Khách hàng tải App ABC Bank, chọn chức năng "Mở tài khoản trực tuyến". Nhập số điện thoại, email và nhận mã OTP xác thực qua SMS/Email. Khách hàng nhập đúng OTP để tiếp tục.
2. **Bước 2: Chụp ảnh CCCD**: Hệ thống yêu cầu chụp ảnh mặt trước và mặt sau của CCCD. Hệ thống tự động chuyển ảnh đến dịch vụ OCR. OCR trích xuất thông tin (Số CCCD, Họ tên, Ngày sinh, Ngày hết hạn, Địa chỉ thường trú) và hiển thị lại cho khách hàng xác nhận.
3. **Bước 3: Xác thực khuôn mặt (Liveness Check)**: Hệ thống yêu cầu khách hàng đưa khuôn mặt trước camera trước, thực hiện các thao tác ngẫu nhiên (chớp mắt, quay trái/phải, mỉm cười).
4. **Bước 4: Đối chiếu sinh trắc học & Kiểm tra dữ liệu**: Hệ thống thực hiện đối chiếu khuôn mặt vừa quét với ảnh trên CCCD. Đồng thời chạy kiểm tra thông tin số CCCD với CSDL Blacklist của ngân hàng để đảm bảo không vi phạm quy định pháp luật.
5. **Bước 5: Cấp tài khoản tự động**: Nếu kết quả đối chiếu sinh trắc học khớp $> 85\%$ (và tất cả kiểm tra đều thành công), hệ thống tự động gọi API của Core Banking để khởi tạo mã khách hàng (CIF), tạo số tài khoản thanh toán ngẫu nhiên (hoặc cho khách hàng chọn số tài khoản đẹp).
6. **Bước 6: Gửi thông báo thành công**: Hệ thống gửi SMS/Email chúc mừng kèm thông tin tài khoản và hướng dẫn đăng nhập lần đầu cho khách hàng. Quy trình kết thúc với tiêu chí "Zero manual operation".

##### B. Luồng ngoại lệ tự động (Exceptions & Auto-handling)
*   **Ảnh CCCD bị mờ/lóa/mất góc:** Hệ thống OCR trả về độ tin cậy thấp ($Confidence < 90\%$) $\rightarrow$ Hệ thống tự động hiển thị thông báo lỗi chi tiết (ví dụ: "Ảnh bị lóa sáng, vui lòng chụp lại") và quay lại màn hình chụp CCCD.
*   **CCCD hết hạn sử dụng:** OCR trích xuất ngày hết hạn và so sánh với ngày hiện tại thấy đã quá hạn $\rightarrow$ Hệ thống tự động báo lỗi: "Căn cước công dân của bạn đã hết hạn sử dụng, vui lòng sử dụng giấy tờ hợp lệ".
*   **Xác thực sinh trắc học thất bại (Liveness / Face Matching không khớp):** Độ tương đồng giữa khuôn mặt chụp và ảnh CCCD $< 85\%$ hoặc phát hiện giả mạo thực thể sống $\rightarrow$ Cho phép khách hàng thực hiện lại tối đa 3 lần. Nếu vẫn thất bại, hệ thống tự động khóa luồng eKYC của tài khoản này trong 24 giờ và hiển thị thông báo hướng dẫn ra quầy giao dịch nếu cần hỗ trợ gấp.
*   **Thông tin khách hàng bị trùng lặp:** Số điện thoại hoặc Số CCCD đã tồn tại trong Core Banking $\rightarrow$ Hệ thống báo lỗi: "Thông tin đăng ký đã tồn tại tại hệ thống ABC Bank. Vui lòng sử dụng tính năng Quên mật khẩu hoặc liên hệ Hotline".
*   **Nằm trong danh sách đen (Blacklist):** Số CCCD khớp với danh sách rửa tiền hoặc lừa đảo $\rightarrow$ Hệ thống từ chối mở tài khoản tự động ngay lập tức và ghi nhận cảnh báo bảo mật ngầm (không thông báo lý do cụ thể cho khách hàng để tránh lộ thông tin phòng chống tội phạm tài chính).

#### 3. Yêu cầu chức năng (Functional Requirements - FR)
*   **FR-01: Xác thực số điện thoại và email**: Hệ thống phải gửi được OTP qua SMS và Email, giới hạn thời gian hiệu lực OTP là 2 phút và giới hạn nhập sai OTP tối đa 3 lần.
*   **FR-02: Nhận diện ký tự CCCD (OCR)**: Hệ thống phải tự động nhận diện và điền các thông tin từ ảnh chụp CCCD mặt trước và mặt sau vào biểu mẫu đăng ký của khách hàng.
*   **FR-03: Kiểm tra thực thể sống (Liveness Check)**: Hệ thống phải sử dụng camera để kiểm tra chuyển động khuôn mặt theo thời gian thực nhằm đảm bảo là thực thể sống.
*   **FR-04: Đối chiếu khuôn mặt (Biometric Matching)**: Hệ thống phải so khớp ảnh chân dung từ CCCD và ảnh quét từ Liveness Check để đưa ra phần trăm độ tương đồng.
*   **FR-05: Kiểm tra điều kiện mở tài khoản**: Hệ thống phải tự động tra cứu CSDL Blacklist và tính toán độ tuổi khách hàng dựa trên ngày sinh.
*   **FR-06: Tự động khởi tạo CIF và Tài khoản**: Hệ thống tự động tích hợp API Core Banking để tạo thông tin định danh và tài khoản thanh toán cho khách hàng mà không cần sự can thiệp thủ công từ nhân viên ngân hàng.

#### 4. Yêu cầu phi chức năng (Non-Functional Requirements - NFR)
*   **NFR-01: Bảo mật thông tin (Security):** 
    *   Toàn bộ luồng dữ liệu (Data-in-transit) phải được mã hóa bằng HTTPS/TLS 1.3.
    *   Dữ liệu lưu trữ (Data-at-rest) bao gồm ảnh CCCD, thông tin cá nhân (PII) phải được mã hóa bằng thuật toán AES-256.
    *   Hệ thống eKYC không được lưu giữ ảnh sinh trắc khuôn mặt gốc mà chỉ được lưu trữ vector đặc trưng (biometric templates) đã được mã hóa một chiều.
*   **NFR-02: Hiệu năng & Khả năng chịu tải (Performance & Scalability):**
    *   Thời gian xử lý OCR trung bình $\le 2$ giây/ảnh.
    *   Thời gian đối chiếu so khớp sinh trắc học $\le 3$ giây/yêu cầu.
    *   Hệ thống phải hỗ trợ tối thiểu 1,000 giao dịch mở tài khoản eKYC đồng thời (Concurrent Users - CCU) mà không bị treo hoặc suy giảm hiệu năng.
*   **NFR-03: Độ chính xác (Accuracy):**
    *   Tỷ lệ nhận dạng sai khuôn mặt (False Acceptance Rate - FAR) phải $< 0.001\%$.
    *   Tỷ lệ từ chối sai khuôn mặt người thật (False Rejection Rate - FRR) phải $< 1\%$.
*   **NFR-04: Độ tin cậy và sẵn sàng (Availability):**
    *   Hệ thống phải duy trì thời gian hoạt động ổn định (Uptime) tối thiểu là $99.9\%$.

#### 5. Giả định & Quy tắc nghiệp vụ (Assumptions & Business Rules)
*   **AS-01:** Khách hàng sở hữu thiết bị di động có camera trước hoạt động bình thường, hỗ trợ độ phân giải tối thiểu 720p và có kết nối Internet ổn định.
*   **BR-01 (Độ tuổi):** Chỉ cho phép công dân Việt Nam từ đủ 18 tuổi trở lên (dựa theo ngày tháng năm sinh trên CCCD) đăng ký mở tài khoản trực tuyến.
*   **BR-02 (Tính duy nhất):** Một số điện thoại và một số CCCD chỉ được liên kết với duy nhất 1 mã định danh khách hàng (CIF) tại ABC Bank.
*   **BR-03 (Giới hạn hạn mức mặc định):** Tài khoản mở qua eKYC mặc định áp dụng hạn mức giao dịch tối đa 100 triệu VNĐ/tháng. Để nâng hạn mức, khách hàng phải thực hiện video call với tổng đài viên hoặc đến quầy giao dịch để xác minh trực tiếp.

---

### II. CHUYỂN ĐỔI ARTIFACTS NGHIỆP VỤ (USER STORIES & USE CASES)

#### 1. Danh sách User Story

##### **US-01: Đăng ký thông tin liên lạc và xác thực ban đầu**
- **Đặc tả**: *As a* khách hàng mới, *I want to* đăng ký số điện thoại và xác thực bằng OTP, *So that* tôi có thể xác minh thông tin liên lạc chính chủ trước khi tiến hành eKYC.
- **Tiêu chí nghiệm thu (Acceptance Criteria - AC)**:
  - **AC 1:** Số điện thoại phải đúng định dạng số điện thoại Việt Nam (10 chữ số).
  - **AC 2:** Mã OTP gồm 6 chữ số được gửi qua SMS trong vòng 15 giây kể từ khi bấm gửi.
  - **AC 3:** Mã OTP có hiệu lực trong vòng 120 giây. Hết hạn hệ thống báo lỗi không hợp lệ.
  - **AC 4:** Khách hàng nhập sai OTP quá 3 lần liên tiếp sẽ bị khóa chức năng gửi OTP trong 15 phút.

##### **US-02: Trích xuất thông tin CCCD tự động qua OCR**
- **Đặc tả**: *As a* khách hàng mới, *I want to* chụp ảnh 2 mặt của CCCD để hệ thống tự động nhận diện thông tin, *So that* tôi không phải nhập tay thủ công các trường dữ liệu cá nhân dài dòng.
- **Tiêu chí nghiệm thu (AC)**:
  - **AC 1:** Hệ thống hướng dẫn người dùng chụp rõ nét, không mất góc, không lóa sáng.
  - **AC 2:** Hệ thống tự động nhận diện và trích xuất đầy đủ 5 trường thông tin: Số CCCD, Họ tên, Ngày sinh, Ngày hết hạn, Địa chỉ thường trú.
  - **AC 3:** Cho phép người dùng chỉnh sửa thông tin trích xuất nếu có sai sót khách quan từ OCR (ngoại trừ Số CCCD và Ngày sinh - hai trường này không được sửa để tránh gian lận).

##### **US-03: Xác thực khuôn mặt sinh trắc học chống giả mạo**
- **Đặc tả**: *As a* khách hàng mới, *I want to* thực hiện quét khuôn mặt sinh trắc học (Liveness Check), *So that* ngân hàng xác nhận tôi là chủ sở hữu hợp pháp của chiếc CCCD đó và là thực thể sống đang thao tác trực tiếp.
- **Tiêu chí nghiệm thu (AC)**:
  - **AC 1:** Camera tự động hướng dẫn người dùng đưa mặt vào khung hình tròn nét đứt. Khung viền chuyển sang màu xanh lá khi khuôn mặt được nhận diện hợp lệ.
  - **AC 2:** Yêu cầu người dùng thực hiện ngẫu nhiên ít nhất 2 thao tác (chớp mắt, quay đầu, mỉm cười) trong 5 giây để kiểm tra liveness.
  - **AC 3:** Hệ thống tính toán và so khớp ảnh Liveness với ảnh trên CCCD. Chỉ cho phép đi tiếp nếu tỷ lệ khớp đạt $\ge 85\%$.

##### **US-04: Cấp tài khoản tự động (Zero Manual Operation)**
- **Đặc tả**: *As a* khách hàng đã hoàn thành eKYC hợp lệ, *I want to* được cấp số tài khoản thanh toán ngay lập tức, *So that* tôi có thể sử dụng dịch vụ ngân hàng mà không cần chờ đợi nhân viên phê duyệt thủ công.
- **Tiêu chí nghiệm thu (AC)**:
  - **AC 1:** Sau khi eKYC thành công, hệ thống tự động đồng bộ dữ liệu tạo CIF và số tài khoản thanh toán trên Core Banking trong vòng tối đa 5 giây.
  - **AC 2:** Gửi thông báo thông tin tài khoản (Số tài khoản, Tên đăng nhập app) qua SMS và Email của khách hàng ngay khi tạo thành công.

---

#### 2. Danh sách Use Case

| Mã Use Case | Tên Use Case | Actor chính | Mô tả ngắn gọn | Kết quả mong đợi (Pre & Post-conditions) |
| :--- | :--- | :--- | :--- | :--- |
| **UC-01** | Đăng ký & Xác thực OTP | Khách hàng | Khách hàng nhập số điện thoại và xác thực bằng mã OTP được gửi qua SMS. | - **Pre-condition:** Khách hàng chưa đăng nhập, sử dụng thiết bị có kết nối mạng.<br>- **Post-condition:** Số điện thoại được xác thực, khách hàng được chuyển sang màn hình chụp CCCD. |
| **UC-02** | Xác minh CCCD (OCR) | Khách hàng, Hệ thống OCR | Khách hàng chụp ảnh 2 mặt CCCD, hệ thống tự động quét và điền thông tin cá nhân. | - **Pre-condition:** UC-01 hoàn thành thành công.<br>- **Post-condition:** Thông tin CCCD được trích xuất hoàn chỉnh, ngày hết hạn được kiểm tra là còn hiệu lực. |
| **UC-03** | Xác thực khuôn mặt (eKYC) | Khách hàng, Hệ thống Liveness & Face Matching | Khách hàng quét khuôn mặt trực tiếp, hệ thống đối chiếu với ảnh CCCD đã chụp để xác minh chính chủ. | - **Pre-condition:** UC-02 hoàn thành thành công.<br>- **Post-condition:** Xác định là thực thể sống và độ trùng khớp khuôn mặt đạt $\ge 85\%$. |
| **UC-04** | Cấp tài khoản tự động | Hệ thống Core Banking, Khách hàng | Hệ thống kiểm tra điều kiện nghiệp vụ cuối cùng, tự tạo mã CIF, cấp số tài khoản và kích hoạt trên Core Banking. | - **Pre-condition:** UC-03 hoàn thành thành công và kiểm tra tuổi, blacklist hợp lệ.<br>- **Post-condition:** Tài khoản được tạo, SMS/Email thông báo được gửi thành công tới khách hàng. |
