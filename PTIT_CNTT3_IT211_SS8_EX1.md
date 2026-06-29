# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

---

### 1. Phân tích các trường hợp biên khi đọc chuỗi JSON từ hệ thống cũ

Khi thực hiện tích hợp và di dời dữ liệu (Data Migration) từ các hệ thống Core cũ (Legacy Systems), dữ liệu JSON thô thu được thường có độ nhiễu rất cao. Các kịch bản lỗi biên phổ biến bao gồm:
* **Lỗi cấu trúc tổng thể (Malformed JSON):** Chuỗi JSON bị thiếu dấu đóng ngoặc `}`, dấu phẩy `,` hoặc nháy kép `"`. Lỗi này thuộc tầng cú pháp và sẽ làm sập toàn bộ bộ quét `ObjectMapper` ngay khi nạp nếu không được bọc `try-catch` diện rộng.
* **Lỗi kiểu dữ liệu (Type Mismatch):** Thuộc tính `amount` đúng thiết kế là số nhưng hệ thống cũ lại trả về chuỗi văn bản (`"abc"`), chuỗi trống (`""`), hoặc chứa ký tự tiền tệ (`"1,000$"`). Trường `transactionDate` trả về sai định dạng ISO chuẩn.
* **Lỗi giá trị ranh giới (Value Constraints):** Số tiền `amount` mang giá trị âm hoặc bằng 0 (vi phạm logic kế toán tài chính). Trường định danh `id` bị `null`, trống hoặc chỉ chứa khoảng trắng.
* **Lỗi logic miền giá trị (Domain/Enum Validation):** Trường `status` chứa các trạng thái lạ nằm ngoài thiết kế của hệ thống mới (ví dụ: `"PENDING"`, `"PROCESSING"`, `"UNKNOWN"` hoặc chữ thường `"success"`).

---

### 2. Nội dung Prompt tối ưu thiết kế (Áp dụng 4 cấu phần kỹ thuật và CoT)

> **Role:** Hãy đóng vai trò là một Senior Java Developer kiêm Kiến trúc sư dữ liệu hệ thống ngân hàng Core Banking phân tán.
> **Context:** Hệ thống ngân hàng 'SecureBank' cần tích hợp và nhập danh sách giao dịch từ hệ thống Core cũ chuyển sang dưới dạng chuỗi JSON thô (Raw JSON String). Dự án phát triển trên nền tảng **Java 17** và **Spring Boot 3.x**.
> **Language:** Sử dụng Java 17 hiện đại, ứng dụng tính năng `record` để tối ưu hóa DTO.
> **Input (Đầu vào):** Một chuỗi JSON thô đại diện cho một mảng các giao dịch. Mỗi giao dịch gồm các thuộc tính: `id` (String), `amount` (chuỗi hoặc số), `status` (String), `transactionDate` (String định dạng ISO_LOCAL_DATE_TIME hoặc tương đương). Trong chuỗi đầu vào có cài cắm dữ liệu lỗi biên (thiếu id, amount là "abc", status không hợp lệ).
> **Output (Đầu ra):** Trả về đối tượng `List<TransactionDTO>`, với `TransactionDTO` là một Java record gồm các trường: `String id`, `double amount`, `String status`, `LocalDateTime transactionDate`.
> **Processing & Ràng buộc kỹ thuật:**
> 1. Sử dụng thư viện **Jackson ObjectMapper** (`com.fasterxml.jackson.databind.ObjectMapper`) tích hợp sẵn trong Spring Boot để parse JSON.
> 2. Phải kiểm duyệt dữ liệu biên nghiêm ngặt: số tiền `amount` phải $> 0$, `status` chỉ chấp nhận hai giá trị in hoa là `"SUCCESS"` hoặc `"FAILED"`, trường `id` không được null/rỗng.
> 3. **Cơ chế chịu lỗi (Fault Tolerance):** Nếu một dòng giao dịch cụ thể không hợp lệ hoặc lỗi định dạng, hệ thống phải **bỏ qua dòng đó (Skip bad line)**, ghi nhận log lỗi chi tiết bằng `@Slf4j` và tiếp tục xử lý các dòng khác bình thường, tuyệt đối không được phép làm sập toàn bộ tiến trình import chung.
>
> **Quy trình Dry-run CoT:** > Đừng viết code ngay lập tức. Hãy thực hiện theo các bước sau ra màn hình trước:
> 1. Phác thảo luồng thuật toán phân tích cú pháp JSON bằng mã giả (Pseudocode) thể hiện rõ tư duy chịu lỗi tầng dòng.
> 2. Chạy thử bằng tay (Dry-run) bằng văn bản với ca dữ liệu mẫu chứa một giao dịch bị lỗi `"amount": "abc"`. Giải thích cách code sẽ xử lý dòng này.
> 3. Cuối cùng, sinh ra mã nguồn Java hoàn chỉnh cho `TransactionDTO` và `TransactionParser`.

---

### 3. Minh chứng chạy thực tế: Toàn bộ phản hồi của AI

Chào bạn, là một Senior Java Developer của SecureBank, tôi xin gửi bản phác thảo luồng suy luận Chain-of-Thought và mã nguồn Java 17 hoàn chỉnh cho phân hệ import giao dịch JSON:

#### Tiến trình suy luận Chain-of-Thought (CoT)

##### Bước 1: Mã giả phác thảo thuật toán (Pseudocode)
```text
Hàm parseRawJson(String rawJson):
    Nếu rawJson null hoặc trống: Trả về danh sách rỗng
    Khởi tạo ObjectMapper và cấu hình JsonNode
    Khởi tạo List<TransactionDTO> resultList
    
    Thử (Try):
        Đọc rawJson thành một JsonNode dạng mảng (ArrayNode)
    Bắt lỗi (Catch JsonProcessingException):
        Log lỗi nghiêm trọng: "Cú pháp JSON thô bị hỏng"
        Trả về resultList rỗng (Ngắt tiến trình an toàn)
        
    Vòng lặp qua từng JsonNode "node" trong mảng:
        Thử (Try):
            1. Đọc trường "id", nếu null/rỗng -> Bỏ qua dòng, log lỗi
            2. Đọc trường "amount". Nếu là chuỗi chữ không ép được số -> Ném NumberFormatException
            3. Kiểm tra amount <= 0 -> Bỏ qua dòng, log lỗi
            4. Đọc trường "status". Nếu status không thuộc ["SUCCESS", "FAILED"] -> Bỏ qua dòng, log lỗi
            5. Đọc và parse "transactionDate" thành LocalDateTime
            6. Khởi tạo TransactionDTO record và thêm vào resultList
        Bắt lỗi (Catch Exception e) bên trong vòng lặp:
            Log lỗi WARN: "Lỗi dòng giao dịch dị dạng, tự động skip..."
            // Vòng lặp tiếp tục chạy sang node tiếp theo, tiến trình không bị sập
    Trả về resultList
```
Bước 2: Dry-run bằng tay với ca dữ liệu lỗi "amount": "abc"
Dữ liệu mẫu phần tử lỗi: {"id": "TX_999", "amount": "abc", "status": "SUCCESS", "transactionDate": "2026-06-25T14:00:00"}
Tiến trình xử lý: 1. ObjectMapper đọc toàn bộ chuỗi lớn thành cấu trúc cây JsonNode thành công (vì cú pháp JSON tổng thể vẫn đúng cấu trúc dấu ngoặc).
2. Vòng lặp duyệt đến phần tử trên. Đọc id ra giá trị "TX_999" (Hợp lệ).
3. Trích xuất giá trị "amount". Khi gọi mã chuyển đổi hoặc ép kiểu chuỗi "abc" sang kiểu số thực double, JVM sẽ lập tức ném ra ngoại lệ NumberFormatException.
4. Luồng xử lý lập tức nhảy vào khối catch (Exception e) nội bộ bên trong vòng lặp. Hệ thống sử dụng @Slf4j ghi lại vết log cảnh báo: "[PARSE_LINE_WARN] Giao dịch ID TX_999 bị bỏ qua do sai định dạng số tiền".
5. Do khối catch nằm gọn trong thân vòng lặp, vòng lặp for không bị phá vỡ. Hệ thống tiếp tục chuyển sang phần tử tiếp theo trong mảng một cách trơn tru.

Cấu trúc Mã nguồn Java 17 chuẩn Enterprise
```
1. Khai báo đối tượng DTO bằng Java Record
```Java
package com.securebank.importing.dto;

import java.time.LocalDateTime;

/**
 * 🛡️ TransactionDTO sử dụng Java Record (Tính năng chính thức từ Java 16+)
 * Đảm bảo tính bất biến dữ liệu, tự động sinh các thành phần cần thiết.
 */
public record TransactionDTO(
        String id, 
        double amount, 
        String status, 
        LocalDateTime transactionDate
) {}
```
2. Lớp core phân tích dữ liệu JSON chịu lỗi (TransactionParser)
```Java
package com.securebank.importing.util;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.node.ArrayNode;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import com.securebank.importing.dto.TransactionDTO;
import lombok.extern.slf4j.Slf4j;

import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class TransactionParser {

    private static final ObjectMapper objectMapper = new ObjectMapper();
    private static final String STATUS_SUCCESS = "SUCCESS";
    private static final String STATUS_FAILED = "FAILED";

    // Khởi tạo static block để cấu hình ObjectMapper của Jackson xử lý mượt mà Java 8+ Date Time
    static {
        objectMapper.registerModule(new JavaTimeModule());
    }

    /**
     * Phân tích chuỗi JSON thô và import danh sách giao dịch an toàn.
     * @param rawJsonChuoi Mảng dữ liệu JSON thô từ hệ thống Core cũ
     * @return Danh sách các TransactionDTO đã được chuẩn hóa hợp lệ
     */
    public static List<TransactionDTO> parseTransactions(String rawJsonChuoi) {
        // 🛡️ Kiểm duyệt điều kiện biên đầu vào cấp 1
        if (rawJsonChuoi == null || rawJsonChuoi.trim().isEmpty()) {
            log.warn("[JSON_PARSER] Dữ liệu chuỗi JSON đầu vào trống rỗng. Trả về danh sách rỗng.");
            return new ArrayList<>();
        }

        List<TransactionDTO> validatedTransactions = new ArrayList<>();
        JsonNode rootNode;

        // 🛡️ Tầng kiểm duyệt 1: Bọc kiểm tra cú pháp tổng thể của toàn bộ chuỗi JSON
        try {
            rootNode = objectMapper.readTree(rawJsonChuoi);
        } catch (JsonProcessingException e) {
            log.error("[JSON_CRITICAL_ERROR] Cú pháp chuỗi JSON thô bị Malformed/Hỏng cấu trúc nghiêm trọng. " +
                    "Hủy bỏ toàn bộ tiến trình để bảo vệ hệ thống. Chi tiết: {}", e.getMessage());
            return new ArrayList<>(); // Trả về danh sách rỗng, ngắt tiến trình tổng an toàn
        }

        // Đảm bảo nút gốc là một mảng JSON
        if (!rootNode.isArray()) {
            log.error("[JSON_TYPE_ERROR] Dữ liệu đầu vào không phải là một mảng JSON hợp chuẩn []");
            return new ArrayList<>();
        }

        ArrayNode arrayNode = (ArrayNode) rootNode;
        long recordIndex = 0;

        // 🛡️ Tầng kiểm duyệt 2: Duyệt từng dòng phần tử, áp dụng cơ chế Chịu lỗi tự động (Fault Tolerance)
        for (JsonNode node : arrayNode) {
            recordIndex++;
            try {
                // 1. Kiểm tra và trích xuất trường ID
                JsonNode idNode = node.get("id");
                if (idNode == null || idNode.asText().trim().isEmpty()) {
                    log.warn("[PARSE_LINE_WARN] Dòng số {} bị bỏ qua: Thuộc tính 'id' bị thiếu hoặc mang giá trị rỗng.", recordIndex);
                    continue; // Skip dòng lỗi nghiệp vụ, chuyển sang phần tử tiếp theo
                }
                String id = idNode.asText().trim();

                // 2. Kiểm tra và trích xuất trường Amount (Số tiền)
                JsonNode amountNode = node.get("amount");
                if (amountNode == null) {
                    log.warn("[PARSE_LINE_WARN] Giao dịch ID '{}' bị bỏ qua: Thiếu trường dữ liệu số tiền 'amount'.", id);
                    continue;
                }
                
                // Ép kiểu an toàn, nếu amount là chuỗi chữ "abc", hàm asDouble() mặc định trả về 0.0 hoặc ném lỗi định dạng
                // Để chặt chẽ, ta lấy giá trị văn bản thô rồi tự ép kiểu để bắt đúng NumberFormatException nếu là chữ
                double amount = Double.parseDouble(amountNode.asText().trim());
                if (amount <= 0) {
                    log.warn("[PARSE_LINE_WARN] Giao dịch ID '{}' bị bỏ qua: Số tiền 'amount' ({}) không được phép nhỏ hơn hoặc bằng 0.", id, amount);
                    continue;
                }

                // 3. Kiểm tra và trích xuất trường Status (Trạng thái)
                JsonNode statusNode = node.get("status");
                if (statusNode == null) {
                    log.warn("[PARSE_LINE_WARN] Giao dịch ID '{}' bị bỏ qua: Thiếu trường dữ liệu trạng thái 'status'.", id);
                    continue;
                }
                String status = statusNode.asText().trim().toUpperCase(); // Chuẩn hóa in hoa
                if (!STATUS_SUCCESS.equals(status) && !STATUS_FAILED.equals(status)) {
                    log.warn("[PARSE_LINE_WARN] Giao dịch ID '{}' bị bỏ qua: Trạng thái 'status' ('{}') không thuộc miền giá trị cho phép.", id, status);
                    continue;
                }

                // 4. Kiểm tra và trích xuất trường Ngày tháng (Transaction Date)
                JsonNode dateNode = node.get("transactionDate");
                if (dateNode == null || dateNode.asText().trim().isEmpty()) {
                    log.warn("[PARSE_LINE_WARN] Giao dịch ID '{}' bị bỏ qua: Thiếu trường dữ liệu ngày tháng 'transactionDate'.", id);
                    continue;
                }
                
                // Parse ngày tháng theo chuẩn ISO_LOCAL_DATE_TIME (Ví dụ: 2026-06-25T14:00:00)
                LocalDateTime transactionDate = LocalDateTime.parse(dateNode.asText().trim(), DateTimeFormatter.ISO_LOCAL_DATE_TIME);

                // 🛡️ Đóng gói thành công vào DTO Record sau khi vượt qua tất cả các lớp phòng vệ dữ liệu
                validatedTransactions.add(new TransactionDTO(id, amount, status, transactionDate));

            } catch (NumberFormatException nfe) {
                // Bắt lỗi What-if khi số tiền truyền vào là chuỗi ký tự chữ "abc"
                log.warn("[PARSE_LINE_WARN] Dòng số {} bị bỏ qua: Trường 'amount' chứa định dạng ký tự chữ không hợp lệ.", recordIndex);
            } catch (Exception lineException) {
                // Bắt các ngoại lệ runtime khác của riêng dòng đó (ví dụ sai định dạng ngày tháng DateTimeParseException)
                log.warn("[PARSE_LINE_WARN] Dòng số {} phát sinh sự cố dị dạng dữ liệu (Lỗi: {}). Tự động bỏ qua dòng.", 
                        recordIndex, lineException.getClass().getSimpleName());
            }
        }

        log.info("[JSON_PARSER_SUCCESS] Tiến trình hoàn tất. Đã chuẩn hóa thành công {}/{} giao dịch hợp lệ.", 
                validatedTransactions.size(), recordIndex);
                
        return validatedTransactions;
    }
}
```