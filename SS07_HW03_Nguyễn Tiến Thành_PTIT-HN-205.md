## BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code)

### 1. Phân tích các lỗi vi phạm tiêu chuẩn Clean Code của mã nguồn ban đầu:

* **Vi phạm nghiêm trọng Nguyên lý đơn nhiệm (SRP - Single Responsibility Principle):** Lớp `ReportGenerator` và phương
  thức `gen` đang ôm đồm quá nhiều trách nhiệm hoàn toàn khác nhau: vừa quản lý luồng đọc file dữ liệu thô (I/O), vừa
  bóc tách xử lý logic tính toán doanh thu đơn hàng, lại vừa gánh vác cả việc định dạng và ghi file báo cáo ra ngoài.
  Khi có bất kỳ thay đổi nào về định dạng file đầu vào (ví dụ chuyển từ CSV sang JSON) hoặc thay đổi logic tính toán, ta
  đều phải can thiệp phá vỡ cấu trúc tệp tin này.
* **Đặt tên biến vô nghĩa (Bad Naming Convention):** Các biến được viết tắt một cách tối giản một ký tự (`f`, `out`,
  `r`, `l`, `t`, `w`, `p`). Điều này làm tăng độ phức tạp nhận thức (**Cognitive Complexity**), khiến các kỹ sư thế hệ
  sau đọc code như đọc "mật mã", cực kỳ tốn thời gian bảo trì và tra cứu.
* **Quản lý tài nguyên không an toàn:** Việc đóng luồng I/O bằng cách gọi `.close()` thủ công ở cuối hàm rất nguy hiểm.
  Nếu một dòng dữ liệu ở giữa file xảy ra lỗi và ném ra ngoại lệ, chương trình sẽ nhảy vọt qua lệnh `.close()`, dẫn đến
  hiện tượng rò rỉ tài nguyên hệ thống (**Resource Leak**).
* **Thiếu cơ chế tự vệ dữ liệu biên (No Robustness):** Hàm hoàn toàn bỏ qua việc validate các tham số đường dẫn đầu vào.
  Nếu tệp tin chứa một dòng dữ liệu bị lỗi định dạng số tiền hoặc bị rỗng cột, chương trình sẽ ném ngay lập tức ra lỗi
  `NumberFormatException` hoặc `ArrayIndexOutOfBoundsException` làm sập toàn bộ tiến trình xuất báo cáo giữa chừng.
* **Lạm dụng In log nguyên thủy:** Sử dụng `System.out.println()` để thông báo trạng thái. Đây là điều tối kỵ trong ứng
  dụng doanh nghiệp vì nó gây nghẽn luồng xử lý (Blocking I/O), không thể phân cấp mức độ cảnh báo (`INFO`, `WARN`,
  `ERROR`) và không thể cấu hình đẩy log tập trung.

---

### 2. Chi tiết nội dung chuỗi Prompt cải tiến đầu ra (Refinement Chain 3 Vòng):

* **Nội dung Prompt - Vòng 1 (Robustness):**

> "Hãy đóng vai trò là một Kỹ sư phần mềm Java Senior (Senior Java Engineer). Tôi cần bạn tái cấu trúc lớp
`ReportGenerator` cũ dưới đây để củng cố tính bền vững (Robustness) của hệ thống trước:
> 1. Bổ sung kiểm tra an toàn dữ liệu đầu vào: Chặn các trường hợp tham số đường dẫn file nhập vào bị null hoặc rỗng (
     blank).
> 2. Sử dụng cơ chế `try-with-resources` để tự động giải phóng và đóng các luồng đọc/ghi dữ liệu (`BufferedReader`,
     `PrintWriter`), tránh rò rỉ tài nguyên bộ nhớ (Resource Leak) ngay cả khi xảy ra lỗi.
> 3. Bao bọc khối lệnh parse dữ liệu trong `try-catch` để xử lý ngoại lệ an toàn cho `IOException` và
     `NumberFormatException`. Nếu một dòng CSV bị lỗi định dạng tiền hoặc thiếu cột, hãy in ra cảnh báo hệ thống (
     `System.err.println`) và bỏ qua dòng đó để tiếp tục đọc các dòng tiếp theo mà không được phép làm sập luồng chạy
     chính."

* **Nội dung Prompt - Vòng 2 (Clean Code & SRP):**

> "Giữ nguyên kết quả mã nguồn đã xử lý tốt ở Vòng 1. Bây giờ, với vai trò là một Java Code Architect, hãy nâng cấp chất
> lượng cấu trúc mã nguồn đạt chuẩn Clean Code và tuân thủ chặt chẽ nguyên lý đơn nhiệm (SRP):
> 1. Hãy đổi toàn bộ tên biến một ký tự viết tắt cũ (`f`, `out`, `r`, `l`, `t`, `w`, `p`) thành các tên gọi tiếng Anh rõ
     nghĩa, chuẩn quy ước đặt tên CamelCase của Java (Ví dụ: `inputFilePath`, `outputFilePath`, `totalAmount`,
     `completedOrderIds`,...).
> 2. Bẻ gãy phương thức monolithic `gen` lớn thành các phương thức private helper đảm nhận các trách nhiệm đơn nhất bên
     trong cùng một lớp: Phương thức đọc và phân tích dữ liệu tệp tin (`parseOrderFile`), phương thức xử lý kiểm duyệt
     logic số tiền (`processOrderLine`), và phương thức kết xuất ghi file báo cáo ra ngoài (`writeReport`).
> 3. Ràng buộc: Bắt buộc giữ nguyên chữ ký hàm public gốc:
     `public void gen(String inputFilePath, String outputFilePath) throws Exception` để đảm bảo tính tương thích ngược (
     Backward Compatibility) với các module khác đang liên kết."

* **Nội dung Prompt - Vòng 3 (Logging & Context Tuning):**

> "Giữ nguyên mã nguồn ở Vòng 2. Hãy tiến hành bước tinh chỉnh cuối cùng để đưa đoạn mã đạt chuẩn sẵn sàng chạy thực tế
> ở môi trường doanh nghiệp (Production-ready):
> 1. Loại bỏ hoàn toàn các dòng lệnh in log nguyên thủy `System.out.println` và `System.err.println`. Thay thế chúng
     bằng cách tích hợp thư viện Lombok thông qua chú thích `@Slf4j` để ghi nhận nhật ký hệ thống chuyên nghiệp ở các
     cấp độ `log.info` và `log.warn`.
> 2. Trích xuất các tham số đang bị gắn cứng (Hardcode) trong logic code ra thành các hằng số cấu hình tĩnh (
     `private static final`) ở đầu Class, bao gồm chuỗi điều kiện trạng thái `"COMPLETED"` và hạn mức số tiền lọc
     `"100"`, để sau này dễ dàng chỉnh sửa nghiệp vụ mà không cần sửa code lõi."

---

### 3. Minh chứng lịch sử trò chuyện chạy thực tế & Mã nguồn Java hoàn chỉnh sau tối ưu:

```text
[BẠN]:
(Đã gửi tuần tự chuỗi 3 vòng Prompt cải tiến nâng cao ở trên cho AI)

[AI]:
Chào bạn, tôi là Java Code Architect của dự án. Sau khi tiếp nhận mã nguồn thô và thực thi trọn vẹn quy trình Refinement Chain qua 3 vòng bồi đắp điều kiện, tôi xin xuất ra mã nguồn lớp `ReportGenerator` mới hoàn chỉnh, đạt chuẩn Clean Code, an toàn dữ liệu và tương thích ngược 100% như sau:

import lombok.extern.slf4j.Slf4j;
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;
import java.io.PrintWriter;
import java.util.ArrayList;
import java.util.List;

@Slf4j // VÒNG 3: Tích hợp ghi vết log chuyên nghiệp thay thế System.out
public class ReportGenerator {

    // VÒNG 3: Trích xuất các giá trị hardcode thành hằng số cấu hình nghiệp vụ dễ bảo trì
    private static final String TARGET_STATUS = "COMPLETED";
    private static final double MIN_AMOUNT_THRESHOLD = 100.0;

    /**
     * Phương thức xuất báo cáo đơn hàng (Giữ nguyên chữ ký hàm để tương thích ngược 100%)
     */
    public void gen(String inputFilePath, String outputFilePath) throws Exception {
        // VÒNG 1: Robustness - Kiểm tra an toàn dữ liệu biên đầu vào
        if (inputFilePath == null || inputFilePath.trim().isEmpty()) {
            throw new IllegalArgumentException("Đường dẫn tệp tin đầu vào không được để trống.");
        }
        if (outputFilePath == null || outputFilePath.trim().isEmpty()) {
            throw new IllegalArgumentException("Đường dẫn tệp tin xuất báo cáo không được để trống.");
        }

        log.info("Bắt đầu quy trình xử lý xuất báo cáo từ file: {}", inputFilePath);

        List<String> completedOrderIds = new ArrayList<>();
        
        // VÒNG 2: Đổi tên biến rõ nghĩa CamelCase và tách hàm đơn nhiệm (SRP)
        // BƯỚC 1: Đọc và phân tích logic tính toán dữ liệu
        double totalAmount = parseOrderFile(inputFilePath, completedOrderIds);

        // BƯỚC 2: Kết xuất dữ liệu ghi file báo cáo ra ngoài
        writeReport(outputFilePath, totalAmount, completedOrderIds);

        log.info("Hoàn tất xử lý xuất báo cáo thành công dữ liệu file: {}", inputFilePath);
    }

    /**
     * VÒNG 2 (SRP): Phương thức chuyên trách việc đọc file và phân tích luồng dữ liệu
     * VÒNG 1 (Robustness): Áp dụng try-with-resources để tự động giải phóng tài nguyên luồng đọc
     */
    private double parseOrderFile(String inputFilePath, List<String> completedOrderIds) throws IOException {
        double totalAmountSum = 0;

        try (BufferedReader fileReader = new BufferedReader(new FileReader(inputFilePath))) {
            String currentLine;
            int lineCount = 0;

            while ((currentLine = fileReader.readLine()) != null) {
                lineCount++;
                String trimmedLine = currentLine.trim();
                
                if (trimmedLine.isEmpty()) {
                    continue; // Bỏ qua các dòng trống vô hại trong file
                }

                try {
                    // Gọi hàm xử lý phân tích logic nghiệp vụ cho từng dòng
                    totalAmountSum = totalAmountSum + processOrderLine(trimmedLine, completedOrderIds);
                } catch (NumberFormatException e) {
                    // VÒNG 1 & VÒNG 3: Bắt lỗi định dạng số an toàn, log cảnh báo và bỏ qua dòng lỗi mà không làm sập app
                    log.warn("[LINE-ERROR] Dòng số {} bị bỏ qua do định dạng số tiền lỗi: '{}'", lineCount, trimmedLine);
                } catch (ArrayIndexOutOfBoundsException e) {
                    // Chặn lỗi cấu trúc dòng thiếu cột dữ liệu phân tách
                    log.warn("[LINE-ERROR] Dòng số {} bị bỏ qua do cấu trúc dữ liệu thiếu cột: '{}'", lineCount, trimmedLine);
                }
            }
        }
        return totalAmountSum;
    }

    /**
     * VÒNG 2 (SRP): Phương thức chuyên trách bóc tách và xác thực nghiệp vụ tài chính từng dòng
     */
    private double processOrderLine(String line, List<String> completedOrderIds) {
        String[] tokens = line.split(",");
        
        // Đảm bảo dòng có đủ tối thiểu 3 cột (id, amount, status)
        if (tokens.length < 3) {
            throw new java.util.ArrayIndexOutOfBoundsException("Thiếu cột dữ liệu.");
        }

        String orderId = tokens[0].trim();
        String amountStr = tokens[1].trim();
        String status = tokens[2].trim();

        // Kiểm tra trạng thái đơn hàng dựa trên hằng số cấu hình
        if (TARGET_STATUS.equals(status)) {
            double amount = Double.parseDouble(amountStr);
            
            // Áp dụng ranh giới lọc hạn mức số tiền lớn hơn hằng số cấu hình 100
            if (amount > MIN_AMOUNT_THRESHOLD) {
                completedOrderIds.add(orderId);
                return amount;
            }
        }
        return 0;
    }

    /**
     * VÒNG 2 (SRP): Phương thức chuyên trách cấu trúc giao diện và ghi tệp báo cáo đầu ra
     * VÒNG 1 (Robustness): Tự động giải phóng luồng ghi PrintWriter an toàn thông qua try-with-resources
     */
    private void writeReport(String outputFilePath, double totalAmount, List<String> completedOrderIds) throws IOException {
        try (PrintWriter fileWriter = new PrintWriter(new FileWriter(outputFilePath))) {
            // Định dạng trang in báo cáo chuẩn chỉnh
            fileWriter.println("Total: " + totalAmount);
            for (String orderId : completedOrderIds) {
                fileWriter.println("Order ID: " + orderId);
            }
        }
        log.info("Dữ liệu báo cáo tài chính đã được viết ghi cứng xuống đĩa: {}", outputFilePath);
    }
}