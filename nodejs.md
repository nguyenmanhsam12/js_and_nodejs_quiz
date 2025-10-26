---

## 🧠 **I. Kiến Thức Chung (JavaScript, HTTP, Backend cơ bản)**

### 1. Cơ Bản – 30 Câu
1. JavaScript là gì? Tại sao Node.js lại sử dụng JavaScript?
2. Các kiểu dữ liệu trong JavaScript là gì?
3. Sự khác nhau giữa `var`, `let`, và `const`?
4. Thế nào là hoisting trong JavaScript?
5. Arrow function là gì? Ưu điểm của nó?
6. Callback là gì?
7. Promise là gì? Ví dụ?
8. async/await là gì? So sánh với Promise.
9. Event loop hoạt động như thế nào?
10. Sự khác nhau giữa `==` và `===` trong JavaScript?
11. `null` và `undefined` khác nhau thế nào?
12. Closures là gì? Ứng dụng thực tế?
13. Thế nào là scope? Có mấy loại?
14. JSON là gì? Cách parse và stringify?
15. Các kiểu lỗi phổ biến trong JavaScript?
16. Array methods phổ biến: `map`, `filter`, `reduce`?
17. Destructuring là gì?
18. Template literals là gì?
19. Spread và Rest operators khác nhau thế nào?
20. Thế nào là currying function?
21. Strict mode là gì?
22. Thế nào là debounce và throttle?
23. HTTP là gì? Giao thức hoạt động ra sao?
24. HTTP methods (GET, POST, PUT, DELETE)?
25. Status codes phổ biến (200, 404, 500...)?
26. Thế nào là API? REST API là gì?
27. Cookie là gì? So sánh với localStorage.
28. JSON Web Token (JWT) là gì?
29. CORS là gì? Làm sao để xử lý?
30. So sánh frontend và backend?

---

## 🔧 **II. Kiến Thức Riêng Về Node.js**

### 2. Cơ Bản – 30 Câu
1. Node.js là gì?
2. Node.js sử dụng engine nào?
3. Ưu điểm của Node.js?
4. Tại sao Node.js không phù hợp với các tác vụ CPU-bound?
5. Event-driven architecture trong Node.js là gì?
6. Sự khác biệt giữa synchronous và asynchronous?
7. Các module core trong Node.js là gì?
8. Cách tạo một HTTP server trong Node.js?
9. `require()` hoạt động như thế nào?
10. `fs` module dùng làm gì?
11. `path` module hoạt động ra sao?
12. Thế nào là middleware?
13. So sánh `process.nextTick()` và `setImmediate()`
14. Thế nào là REPL?
15. Global objects trong Node.js?
16. Cách đọc và ghi file trong Node.js?
17. Làm sao để xử lý exception trong Node.js?
18. `process.env` dùng làm gì?
19. Làm sao để log ra console?
20. npm là gì? Khác gì với npx?
21. package.json là gì?
22. Cách cài đặt và sử dụng module bên ngoài?
23. Express là gì? Tại sao dùng Express?
24. Làm sao để xử lý routing trong Express?
25. Body-parser dùng để làm gì?
26. Sự khác nhau giữa `app.use()` và `app.get()`?
27. Làm sao để tạo REST API với Express?
28. Làm sao để kết nối MongoDB với Node.js?
29. Cách triển khai một cron job trong Node.js?
30. Debug Node.js như thế nào?

---

### 3. Trung Cấp – 30 Câu
1. Cách viết custom middleware?
2. Cách xử lý lỗi toàn cục trong Express?
3. JWT hoạt động như thế nào?
4. Xây dựng cơ chế login cơ bản với JWT?
5. So sánh session và token?
6. Cách tạo một logger tùy chỉnh?
7. Xử lý upload file bằng multer?
8. Cách tổ chức cấu trúc dự án Node.js?
9. Cách viết unit test cho API?
10. Dùng `dotenv` như thế nào?
11. Mongoose là gì? So sánh với native MongoDB driver?
12. Validation trong Mongoose?
13. Cách sử dụng populate trong Mongoose?
14. Soft delete và hard delete là gì?
15. Rate limiting là gì?
16. Thế nào là caching? Dùng Redis ra sao?
17. Làm sao để phân trang dữ liệu?
18. So sánh callback hell và promise chain.
19. Cách xử lý bất đồng bộ trong vòng lặp?
20. Cách sử dụng middleware để kiểm tra token?
21. `asyncHandler` pattern là gì?
22. Làm sao để tạo một scheduler với node-cron?
23. So sánh monolithic và microservices?
24. Cách deploy ứng dụng Node.js lên Heroku?
25. Làm sao để restart server khi có thay đổi file (nodemon)?
26. Express validator dùng thế nào?
27. Helmet và CORS middleware hoạt động ra sao?
28. WebSocket là gì? Khác gì với HTTP?
29. Khi nào cần dùng child_process?
30. Cách theo dõi memory usage?

---

### 4. Nâng Cao – 30 Câu
1. Cluster mode trong Node.js là gì?
2. Tại sao nên dùng PM2?
3. Cách scale ứng dụng Node.js?
4. Thế nào là load balancing trong Node.js?
5. Zero downtime deployment là gì?
6. Xử lý hàng đợi (queue) với Bull hoặc RabbitMQ?
7. Cách tổ chức service layer, repository layer?
8. Implement CQRS pattern?
9. Tối ưu hóa hiệu suất API Node.js?
10. Làm sao để đo performance với benchmark?
11. Giải thích memory leak? Cách phát hiện?
12. Cách triển khai websocket server với Socket.IO?
13. So sánh REST và GraphQL?
14. Làm sao để bảo vệ API khỏi DDoS?
15. Làm sao để phân quyền theo role?
16. Làm sao để dùng TypeScript trong Node.js?
17. NestJS là gì? Ưu điểm?
18. Dependency injection trong NestJS?
19. Viết unit test với Jest cho controller/service?
20. Viết integration test với Supertest?
21. Cách tổ chức config trong Node.js app?
22. Cách publish package lên npm?
23. Streaming API là gì? Khi nào dùng?
24. EventEmitter hoạt động như thế nào?
25. Làm sao để kiểm tra SQL injection/XSS?
26. Lý do dùng reverse proxy (Nginx) với Node.js?
27. Cách xử lý file lớn (streaming)?
28. Làm sao để phân tích logs với ELK stack?
29. Làm sao để tích hợp CI/CD (GitLab, GitHub Actions)?
30. Cách triển khai môi trường staging và production?

---


---

## 🧠 **Câu hỏi kiểm tra TƯ DUY LẬP TRÌNH & GIẢI QUYẾT VẤN ĐỀ (Problem-solving Skills)**

### 📌 **Phần 1: Câu hỏi tư duy logic và cách tiếp cận vấn đề (10 câu)**

1. **Khi gặp một lỗi mà bạn chưa từng thấy bao giờ, bạn sẽ làm gì?**
2. **Nếu một chức năng chạy không đúng nhưng không báo lỗi, bạn sẽ xử lý ra sao?**
3. **Nếu bạn được giao một task lớn và chưa biết bắt đầu từ đâu, bạn sẽ làm gì trước tiên?**
4. **Hãy mô tả quy trình bạn debug khi một API trả về kết quả sai.**
5. **Làm thế nào bạn kiểm tra xem một đoạn code có hoạt động đúng hay không?**
6. **Khi bạn nhận task và deadline gấp, nhưng không chắc hoàn thành kịp, bạn sẽ làm gì?**
7. **Làm sao để bạn biết một đoạn code đã được tối ưu hay chưa?**
8. **Khi bạn đọc code của người khác và không hiểu ngay, bạn làm gì để nắm được?**
9. **Kể về lần bạn phải học một công nghệ mới trong thời gian ngắn. Bạn đã học như thế nào?**
10. **Khi bạn làm việc nhóm, có người viết code không rõ ràng, bạn sẽ góp ý như thế nào?**

---

### 📌 **Phần 2: Câu hỏi tư duy thuật toán cơ bản (10 câu)**

*Những câu này không yêu cầu thuật toán phức tạp, mà để xem cách bạn hiểu bài toán và triển khai giải pháp logic:*

1. Viết hàm kiểm tra xem một chuỗi có phải palindrome không? (ví dụ: "madam")
2. Viết hàm đảo ngược một chuỗi.
3. Viết hàm kiểm tra một số có phải số nguyên tố không.
4. Viết hàm đếm số lần xuất hiện của các phần tử trong một mảng.
5. Viết hàm trả về phần tử xuất hiện nhiều nhất trong mảng.
6. Viết hàm loại bỏ các phần tử trùng nhau trong mảng.
7. Cho một chuỗi chứa các ký tự lặp lại, hãy đếm số ký tự khác nhau.
8. Viết hàm kiểm tra xem 2 chuỗi có là anagram của nhau không (ví dụ: "listen" và "silent").
9. Cho mảng số, tìm 2 phần tử có tổng bằng một giá trị `target`.
10. Viết hàm trả về phần tử lớn thứ 2 trong một mảng.

> 📌 *Mục tiêu không phải là kết quả đúng, mà là cách ứng viên diễn giải, phân tích và thử tiếp cận từng bước.*

---

### 📌 **Phần 3: Câu hỏi giả lập tình huống thực tế (10 câu)**

1. **Giả sử bạn được giao sửa một bug mà bạn không biết code nằm ở đâu, bạn sẽ bắt đầu như thế nào?**
2. **Một tính năng đang chạy tốt, bỗng sau khi merge code mới thì bị lỗi. Bạn sẽ kiểm tra phần nào?**
3. **Bạn đang làm việc với một API, nhưng phía backend chưa hoàn thành. Bạn sẽ làm gì để tiếp tục công việc frontend của mình?**
4. **Khi review code bạn thấy đoạn code đó “chạy được” nhưng viết rất khó đọc, bạn có comment không?**
5. **Nếu bạn dùng Google search mà vẫn không tìm ra cách giải, bạn sẽ làm gì tiếp theo?**
6. **Một bạn trong nhóm push code không viết unit test và gây lỗi sau khi deploy, bạn xử lý tình huống như thế nào?**
7. **Bạn làm việc trong dự án mới, chưa biết gì về codebase. Bạn sẽ làm gì trong 1-2 ngày đầu?**
8. **Team leader đưa bạn task mà bạn thấy sai hướng kỹ thuật, bạn có phản hồi không?**
9. **Khi chạy code gặp lỗi, bạn sẽ đọc lỗi từ đâu? Và làm gì để xác định nguyên nhân?**
10. **Nếu bạn phải chọn giữa code chạy được nhưng khó bảo trì và code sạch nhưng tốn thời gian hơn, bạn chọn gì?**

---

### 📌 **Phần 4: Câu hỏi phát hiện tố chất tiềm năng (10 câu)**

1. **Bạn học lập trình như thế nào? Có kỹ thuật nào bạn thấy hiệu quả nhất?**
2. **Bạn đã từng làm side project hoặc cá nhân chưa? Dự án đó như thế nào?**
3. **Bạn cảm thấy điểm mạnh lớn nhất của bạn là gì khi học hoặc làm việc với code?**
4. **Gần đây bạn học được điều gì mới trong lập trình mà bạn thấy hứng thú nhất?**
5. **Bạn có từng refactor lại code của chính mình không? Lý do?**
6. **Bạn cảm thấy thế nào khi người khác góp ý hoặc chỉ ra lỗi trong code của bạn?**
7. **Bạn làm gì khi cảm thấy mất động lực hoặc “bí” trong lúc code?**
8. **Bạn đã từng giúp đỡ ai đó trong việc học lập trình chưa? Họ gặp khó khăn gì?**
9. **Bạn thích học theo cách nào: đọc tài liệu, xem video, làm thử, hay giải thích lại cho người khác?**
10. **Bạn muốn học những công nghệ nào trong thời gian tới? Vì sao?**

---