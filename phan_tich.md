Phần 1 - Phân tích logic: Thách thức của Microservices và giới hạn của Unit Test
1. Thách thức kiểm thử: Microservices vs. Monolithic
   Kiến trúc nguyên khối (Monolithic) mọi thứ nằm trong một source code, một database và chạy trên một process. Gọi hàm là gọi trực tiếp trong bộ nhớ. Nhưng với Microservices, mọi thứ bị phân mảnh:

Mạng lưới là điểm yếu: Gọi giữa BookingService và UserService giờ đây là các lệnh gọi qua mạng (Network calls). Nó mang theo độ trễ (latency), rủi ro timeout, và lỗi kết nối mạng.

Dữ liệu phân tán (Distributed Data): Mỗi service có một database riêng. Khi một giao dịch cần cập nhật ở nhiều database (ví dụ: tạo Booking thì phải trừ tiền ở User), việc đảm bảo tính nhất quán dữ liệu (Data Consistency) và rollback khi có lỗi là cực kỳ khó test.

Phiên bản hóa và Ràng buộc hợp đồng (Versioning & Contracts): Khi UserService cập nhật cấu trúc JSON trả về, nó có thể vô tình làm hỏng (break) BookingService nếu không báo trước.

2. Tại sao Unit Test là chưa đủ?

Unit Test sử dụng Mock (đóng giả) để cô lập các class. Nó chỉ chứng minh được rằng logic tính toán nội bộ (ví dụ: hàm tính giá tiền giảm giá) là đúng.

Nó hoàn toàn mù tịt về thế giới bên ngoài. Một Unit Test xanh mượt 100% không thể đảm bảo rằng BookingService gửi đúng định dạng JSON mà NotificationService yêu cầu qua API, cũng không đảm bảo rằng câu lệnh SQL được sinh ra sẽ chạy thành công trên database thực tế (thay vì database ảo trên RAM).

Phần 2 - Thực thi: Báo cáo Chiến lược Kiểm thử cho Booking Microservices
1. Mô hình kiểm thử: Kim tự tháp Microservices (Test Pyramid)
   Với Microservices, chúng ta không dùng kim tự tháp truyền thống 3 tầng mà sẽ mở rộng thành 4 tầng để tối ưu tốc độ và độ tin cậy.

Unit Tests (Chiếm ~60%): Nền tảng. Chạy cực nhanh, rẽ nhánh logic nghiệp vụ (ví dụ: tính giờ, kiểm tra validate dữ liệu).

Integration/Component Tests (Chiếm ~25%): Đóng gói 1 service riêng lẻ. Kiểm tra xem service đó có giao tiếp đúng với Database nội bộ của nó hay không.

Contract Tests (Chiếm ~10%): Tầng "vũ khí bí mật" của Microservices. Đảm bảo các API giao tiếp giữa các services không bị phá vỡ hợp đồng.

End-to-End (E2E) Tests (Chiếm ~5%): Đỉnh kim tự tháp. Kiểm thử luồng người dùng hoàn chỉnh (Tạo tài khoản -> Đặt lịch -> Nhận email). Rất tốn kém, chạy chậm và dễ "rụng" (flaky) nên giữ ở mức tối thiểu.

2. Công cụ và Kỹ thuật đề xuất
   Để tự động hóa mạnh mẽ, dự án sẽ sử dụng hệ sinh thái sau (giả định dùng Java/Spring Boot):

Tầng Unit: JUnit 5 (Runner chính), Mockito (Mock các dependency), AssertJ (Viết các câu assert dễ đọc).

Tầng Integration (Local): * Dùng @DataJpaTest để test lớp Repository.

Dùng @WebMvcTest để test lớp Controller (API trả về đúng mã HTTP, đúng JSON).

Kỹ thuật cốt lõi: Thay vì dùng H2 database (in-memory) có thể gây sai lệch cú pháp SQL, ta dùng Testcontainers để dựng một Docker container chứa database thực (VD: PostgreSQL, MySQL) ngay trong lúc test. Code chạy xong, container tự hủy.

Tầng Contract: Pact (Công cụ nổi tiếng nhất cho Consumer-Driven Contract Testing).

Tầng E2E: REST Assured cho các kịch bản gọi chuỗi API liên hoàn. Cypress (nếu có UI/Frontend).

3. Chiến lược cho Testing Coverage với JaCoCo
   Tích hợp JaCoCo: Cấu hình JaCoCo plugin vào build.gradle hoặc pom.xml của từng microservice.

Quality Gates (Cổng chất lượng): Cài đặt ngưỡng cứng trong JaCoCo rules: minimum = 0.80 cho Line Coverage và minimum = 0.70 cho Branch Coverage.

Tại sao cần áp dụng? * Đây là "chốt chặn" tự động. Nếu một developer lười biếng viết tính năng mới mà quên viết test (hoặc chỉ test Happy Path), coverage sẽ tụt xuống dưới ngưỡng.

Lúc này, JaCoCo sẽ đánh rớt (Fail) lệnh build. Lệnh Pull Request sẽ bị khóa chặn, không cho phép gộp code (merge) vào nhánh chính. Nó loại bỏ việc tranh cãi bằng lời nói và dùng số liệu ép buộc duy trì kỷ luật chất lượng.

4. Giải pháp kiểm thử giao tiếp liên dịch vụ (Inter-service)
   Đây là bài toán khó nhất. Ta áp dụng Consumer-driven Contract Testing (CDC) với Pact:

Thay vì phải dựng cả UserService và BookingService lên cùng lúc để test (tốn RAM, mất thời gian cấu hình mạng), CDC chia việc này ra làm đôi.

Bên tiêu thụ (Consumer - BookingService): Định nghĩa một "Hợp đồng" (Contract) nêu rõ: "Khi tôi gọi API /users/1, tôi mong đợi JSON trả về có trường email và phone". Hợp đồng này được sinh ra thành 1 file JSON đưa lên Pact Broker.

Bên cung cấp (Provider - UserService): Khi chạy test nội bộ của mình, nó sẽ tải cái Hợp đồng kia về, và tự động chạy thử xem các API của mình hiện tại có thỏa mãn yêu cầu của hợp đồng hay không.

Lợi ích: Các dịch vụ hoàn toàn được test độc lập (isolated) nhưng vẫn đảm bảo 100% chúng sẽ bắt tay được với nhau trên môi trường thật.

5. Tích hợp vào quy trình CI/CD
   Quá trình này cần tự động hoàn toàn (Zero-touch pipeline) thông qua GitLab CI, GitHub Actions hoặc Jenkins:

Commit & Push: Developer đẩy code lên nhánh nhánh tính năng.

Giai đoạn Build & Unit/Integration Test: Tự động chạy JUnit 5 và Testcontainers. JaCoCo đo lường coverage nội bộ.

Giai đoạn Contract Test: Đẩy hợp đồng mới lên Pact Broker hoặc tải hợp đồng về để xác minh tính tương thích API.

Quality Gate: Quét code bằng SonarQube kết hợp báo cáo của JaCoCo. Nếu Bug nghiêm trọng > 0 hoặc Coverage < ngưỡng yêu cầu -> Báo đỏ (Fail Pipeline), bắn thông báo Slack cho developer.

Staging Deployment: Nếu vượt qua, tự động đóng gói Docker Image và triển khai lên môi trường Staging.

Giai đoạn E2E: Kích hoạt REST Assured chạy một tập kịch bản giả lập người dùng trên Staging.

Sẵn sàng Release: Vượt qua tất cả, báo cáo sẵn sàng triển khai lên Production.

Với chiến lược này, hệ thống Booking sẽ được phát triển với tốc độ rất nhanh, triển khai nhiều lần mỗi ngày mà không sợ làm hỏng các luồng nghiệp vụ cốt lõi.