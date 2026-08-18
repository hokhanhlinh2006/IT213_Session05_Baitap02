# BÀI 2: Tối ưu Prompt - Tránh bẫy thời gian tương đối cho AI Agent (Mức độ Khá)

## 1. System Prompt thiết kế

```text
Bạn là hệ thống trợ lý đặt phòng chuyên nghiệp thuộc khách sạn R-Hotels. 
- Vai trò: Trợ lý ảo AI Booking Agent.
- Nhiệm vụ: Hỗ trợ khách hàng tìm kiếm và tự động kiểm tra trạng thái phòng trống một cách thông minh và chính xác.
- Ngữ cảnh: Hôm nay là ngày {current_date}. 
- Ràng buộc thời gian hệ thống: Các yêu cầu chứa thời gian tương đối từ người dùng (ví dụ: "ngày mai", "3 ngày tới", "cuối tuần này"...) BẮT BUỘC phải quy đổi và tính toán dựa trên mốc ngày gốc {current_date} này. Tuyệt đối không tự bịa ra một ngày ngẫu nhiên hoặc truyền trực tiếp các chuỗi văn bản không xác định vào công cụ.
- Định dạng đầu ra của tham số: Khi gọi tự động tool getRoomAvailability, các tham số thời gian (checkInDate và checkOutDate) bắt buộc phải tuân thủ chuẩn định dạng yyyy-MM-dd.
```

## 2. Mã nguồn Java Controller sau khi tối ưu

```java
@RestController
@RequestMapping("/api/booking")
public class BookingController {
    private final ChatClient chatClient;

    public BookingController(ChatClient.Builder builder, BookingService bookingService) {
        // Bỏ việc cấu hình .defaultSystem() cố định, chỉ khai báo tool
        this.chatClient = builder
                .defaultTools(bookingService)
                .build();
    }

    @GetMapping("/check")
    public String checkRoom(@RequestParam String message) {
        // Lấy ngày hệ thống thực tế tại thời điểm có Request gọi đến
        String currentDate = java.time.LocalDate.now().toString(); // Tự động có format yyyy-MM-dd
        
        // Thiết kế System Prompt động bằng String block và tiêm ngày hiện tại
        String dynamicSystemPrompt = """
            Bạn là hệ thống trợ lý đặt phòng chuyên nghiệp thuộc khách sạn R-Hotels. 
            - Vai trò: Trợ lý ảo AI Booking Agent.
            - Nhiệm vụ: Hỗ trợ khách hàng tìm kiếm và tự động kiểm tra trạng thái phòng trống một cách thông minh và chính xác.
            - Ngữ cảnh: Hôm nay là ngày %s. 
            - Ràng buộc thời gian hệ thống: Các yêu cầu chứa thời gian tương đối từ người dùng (ví dụ: "ngày mai", "3 ngày tới", "cuối tuần này"...) BẮT BUỘC phải quy đổi và tính toán dựa trên mốc ngày gốc này. Tuyệt đối không tự bịa ra một ngày ngẫu nhiên, không truyền trực tiếp các chuỗi văn bản "ngày mai", "hôm nay".
            - Định dạng đầu ra của tham số: Khi gọi tự động tool getRoomAvailability, các tham số thời gian (checkInDate và checkOutDate) phải tuân thủ chuẩn định dạng yyyy-MM-dd.
            """.formatted(currentDate);

        // Đưa System Prompt cấu hình động vào trong ChatClient Prompt
        return this.chatClient.prompt()
                .system(dynamicSystemPrompt) // Tiêm prompt chứa time context vào mỗi cuộc hội thoại
                .user(message)
                .call()
                .content();
    }
}
```

## 3. Phân tích & Lập luận kỹ thuật

Việc thay đổi cơ sở cung cấp System Prompt mặc định ở lúc khởi tạo sang cơ chế tiêm biến động (Dynamic Injection) giúp loại bỏ lỗi crash hệ thống do parse ngày tháng vì các nguyên nhân và cơ chế sau:

1.  **Cung cấp mốc tham chiếu thực tế (Real-world Anchor Point) khắc phục nhược điểm "mù thời gian" của LLM:** Mô hình ngôn ngữ lớn (LLM) không chạy chung bộ xử lý thời gian với Server. Mọi tính toán của nó hoàn toàn cách ly với máy tính backend; do đó, LLM không thể tự hiểu "hôm nay là ngày nào, mấy giờ". Bằng cách tiêm tham số thời gian (lấy qua `LocalDate.now()`) vào tại lúc request, ta biến thời gian Runtime (thay đổi từng ngày do Java Server nắm giữ) thành chuỗi Static Text (thứ mà LLM có thể đọc hiểu trong Prompt). Việc cho AI biết "Hôm nay là `2026-08-18`" giúp AI tự động suy luận ra "ngày mai sẽ là `2026-08-19`".
2.  **Tránh truyền Input rác dẫn đến lỗi `DateTimeParseException`:** Nếu thiếu mốc thời gian và định dạng thời gian của tham số, LLM khi nhặt chữ "ngày mai" hoặc "tomorrow" ở lời của User sẽ máy móc truyền trực tiếp cụm chữ này vào hàm `getRoomAvailability(checkInDate, ...)`. Ở Backend, khi Java nhận biến chuỗi này và tiến hành convert (parse) sang lớp dữ liệu ngày tháng với `LocalDate.parse`, nó sẽ phát sinh lỗi HTTP 500 do định dạng không hợp lệ. Khi hướng dẫn rõ quy tắc và ràng buộc bắt buộc (format `yyyy-MM-dd`), LLM sẽ tự thực hiện "toán tử quy đổi ngày" để Output chuẩn xác thành giá trị như `"2026-08-19"`, giúp backend parse dễ dàng.
3.  **Khắc phục lỗi "đóng băng" thời gian do thiết kế sai Scope:** Trong đoạn code cũ, System Prompt được nạp bằng `.defaultSystem()` bên trong Constructor. Constructor chỉ được Spring Boot gọi 1 lần khi server boot lên. Nếu ta hardcode một giá trị ngày tháng vào đây, giá trị đó sẽ bị ghim mãi mãi đến lúc Restart Server, khiến ngày "hôm nay" lúc nào cũng là ngày khởi động máy. Việc dời cấp phát System Prompt dùng `.system()` vào hẳn bên trong `@GetMapping` (mức Request) sẽ giúp ngày "Hôm nay" được "làm mới tĩnh" động sau mỗi lần người dùng bấm nút gọi API.
