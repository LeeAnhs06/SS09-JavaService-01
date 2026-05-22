Phân tích: Tại sao không dùng System.out.println() trên Production

- Không có mức độ (log level) và cấu trúc: System.out.println() chỉ in thô, không phân biệt INFO/ERROR/WARN/DEBUG; khiến việc lọc, tập trung hay phân tích log (ví dụ trong ELK, Splunk) trở nên rất khó khăn.
- Không có ngữ cảnh, metadata và tính bền vững: Các framework logging cho phép gắn thêm timestamp, thread, logger name, MDC/traceId; println mất hết thông tin này, và khi server crash/khởi động lại thì các dòng in có thể bị mất hoặc không đồng bộ.
- Không thể quản lý luồng ra và cấu hình: System.out không thể điều chỉnh cấp độ, định tuyến (file, remote, rolling), hoặc tắt bật theo môi trường; dùng println trên Production gây tiếng ồn, rò rỉ thông tin nhạy cảm và làm khó thao tác vận hành.

Tổng kết: Trên Production luôn dùng logging framework (SLF4J + implementation) để đảm bảo định dạng, cấu hình, hiệu suất và khả năng truy vết.

