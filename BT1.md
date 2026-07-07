# Bài 1: Phân tích & Lựa chọn (Kỹ thuật Prompt suy luận theo các bước - Chain-of-thought)

## 1. Đáp án Lựa chọn
**Đáp án chính xác là: Phương án B.**

---

## 2. Phân tích chi tiết tại sao Phương án B là tối ưu nhất

Phương án B là minh chứng xuất sắc cho một Prompt chuẩn mực, kết hợp được cả bộ khung 5 thành phần (Role - Goal - Context - Constraint - Format) và kỹ thuật suy luận theo các bước (Chain-of-thought - CoT). 

**Áp dụng cấu trúc 5 thành phần:**
- **Vai trò (Role):** Java Developer chuyên nghiệp kiêm chuyên gia tài chính.
- **Mục tiêu (Goal):** Viết class Java tính thuế TNCN lũy tiến.
- **Ngữ cảnh (Context):** Định nghĩa cụ thể các bậc thuế lũy tiến giả định từ Bậc 1 đến Bậc 7, cùng các khoản giảm trừ.
- **Ràng buộc (Constraint):** Sử dụng Java 17, bắt buộc dùng đối tượng `BigDecimal` thay cho các kiểu nguyên thủy để tránh sai số làm tròn tiền tệ.
- **Định dạng (Format):** Đừng viết code ngay. Phải xuất ra màn hình phần phân tích từng bước, dry-run, rồi mới xuất mã nguồn Java.

**Áp dụng kỹ thuật Chain-of-Thought (CoT):**
- Việc yêu cầu AI *"Đừng viết code ngay. Hãy phân tích và suy luận từng bước..."* buộc AI phải trải qua quá trình tư duy logic (Think before you code), giúp bẻ gãy một bài toán lớn (tính thuế) thành các bước nhỏ để AI không bị loạn.
- Bước "Dry-run bằng tay" giúp AI tự kiểm chứng chéo thuật toán của mình với bộ số liệu thực tế (Tổng thu nhập 30 triệu, 1 người phụ thuộc). Quá trình này giúp AI phát hiện và tự sửa các lỗi logic ranh giới (ví dụ: nhầm lẫn giữa > 5 triệu và >= 5 triệu) trước khi thực sự đổ mã nguồn (code) ra màn hình. Nhờ đó mã nguồn sinh ra đạt độ chính xác tuyệt đối.

---

## 3. Phân tích lý do loại trừ các phương án còn lại

### Phương án A:
> *"Hãy viết hàm Java tính thuế thu nhập cá nhân lũy tiến theo biểu thuế Việt Nam hiện hành. Hãy tối ưu nhất."*
- **Nhược điểm:** Đây là dạng Zero-shot Prompt cực kỳ ngắn và hời hợt (Garbage In). 
- **Nguy cơ:** AI có thể sử dụng dữ liệu huấn luyện lỗi thời (sai biểu thuế) vì không được cung cấp ngữ cảnh cụ thể. Hơn nữa, vì AI thường chọn giải pháp dễ nhất, nó rất dễ sử dụng kiểu dữ liệu `double` hoặc `float` thay vì `BigDecimal`, gây ra sai số làm tròn nguy hiểm trong hệ thống tài chính. Cuối cùng, việc thiếu bước CoT khiến code dễ gặp lỗi logic ở các đoạn `if-else` của từng bậc thuế.

### Phương án C:
> *"Hãy đóng vai trò Senior Developer. Hãy viết một class Java tính thuế TNCN lũy tiến sử dụng Java Stream API song song để tính toán cực nhanh các bậc thuế lũy tiến nhằm tối ưu hiệu năng."*
- **Nhược điểm:** Mắc sai lầm nghiêm trọng về kiến trúc công nghệ và lạm dụng kỹ thuật (Over-engineering).
- **Nguy cơ:** Logic tính thuế lũy tiến là một chuỗi phép toán có tính tuần tự, chồng chéo (phải lấy thu nhập trừ đi bậc 1 mới biết còn bao nhiêu để tính cho bậc 2). Việc ép AI dùng công nghệ `Stream API song song (parallel stream)` không những là bắt ép vô lý mà còn gây phát sinh đa luồng, làm hỏng hoàn toàn logic tính thuế, lãng phí tài nguyên khởi tạo Thread và thực tế làm chương trình chạy chậm đi rất nhiều.

---

## 4. Kết quả thực thi từ AI (Mã nguồn Java hoàn chỉnh)

Dựa trên quá trình suy luận (Chain-of-thought) và thông số kỹ thuật của Phương án B, dưới đây là mã nguồn Java chuẩn chỉnh, bảo đảm an toàn với `BigDecimal` do AI sinh ra:

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class PersonalIncomeTaxCalculator {

    // Các hằng số giảm trừ (Đơn vị: VND)
    private static final BigDecimal PERSONAL_DEDUCTION = new BigDecimal("11000000");
    private static final BigDecimal DEPENDENT_DEDUCTION = new BigDecimal("4400000");
    private static final BigDecimal INSURANCE_RATE = new BigDecimal("0.105");

    // Các mốc ngưỡng bậc thuế (Đơn vị: VND)
    private static final BigDecimal LEVEL_1_MAX = new BigDecimal("5000000");
    private static final BigDecimal LEVEL_2_MAX = new BigDecimal("10000000");
    private static final BigDecimal LEVEL_3_MAX = new BigDecimal("18000000");
    private static final BigDecimal LEVEL_4_MAX = new BigDecimal("32000000");
    private static final BigDecimal LEVEL_5_MAX = new BigDecimal("52000000");
    private static final BigDecimal LEVEL_6_MAX = new BigDecimal("80000000");

    // Các mức thuế suất ứng với từng bậc
    private static final BigDecimal RATE_1 = new BigDecimal("0.05");
    private static final BigDecimal RATE_2 = new BigDecimal("0.10");
    private static final BigDecimal RATE_3 = new BigDecimal("0.15");
    private static final BigDecimal RATE_4 = new BigDecimal("0.20");
    private static final BigDecimal RATE_5 = new BigDecimal("0.25");
    private static final BigDecimal RATE_6 = new BigDecimal("0.30");
    private static final BigDecimal RATE_7 = new BigDecimal("0.35");

    /**
     * Hàm tính thuế Thu nhập cá nhân (TNCN) lũy tiến
     * 
     * @param totalIncome        Tổng thu nhập
     * @param dependents         Số người phụ thuộc
     * @param isInsuranceApplied Có đóng bảo hiểm bắt buộc (10.5%) hay không
     * @return Số tiền thuế TNCN phải nộp
     */
    public static BigDecimal calculateTax(BigDecimal totalIncome, int dependents, boolean isInsuranceApplied) {
        // Thu nhập âm hoặc bằng 0 thì không nộp thuế
        if (totalIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO;
        }

        // Bước 1: Tính các khoản giảm trừ
        BigDecimal totalDeduction = PERSONAL_DEDUCTION
                .add(DEPENDENT_DEDUCTION.multiply(new BigDecimal(dependents)));
        
        if (isInsuranceApplied) {
            BigDecimal insuranceDeduction = totalIncome.multiply(INSURANCE_RATE);
            totalDeduction = totalDeduction.add(insuranceDeduction);
        }

        // Bước 2: Xác định thu nhập tính thuế
        BigDecimal taxableIncome = totalIncome.subtract(totalDeduction);
        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO; 
        }

        // Bước 3: Tính toán thuế lũy tiến từng phần
        BigDecimal totalTax = BigDecimal.ZERO;
        BigDecimal remainingIncome = taxableIncome;

        // Bậc 1: Đến 5 triệu VND (5%)
        BigDecimal taxLevel1 = remainingIncome.min(LEVEL_1_MAX);
        totalTax = totalTax.add(taxLevel1.multiply(RATE_1));
        remainingIncome = remainingIncome.subtract(taxLevel1);
        if (remainingIncome.compareTo(BigDecimal.ZERO) <= 0) return totalTax.setScale(0, RoundingMode.HALF_UP);

        // Bậc 2: Trên 5 triệu đến 10 triệu VND (10%)
        BigDecimal level2Range = LEVEL_2_MAX.subtract(LEVEL_1_MAX);
        BigDecimal taxLevel2 = remainingIncome.min(level2Range);
        totalTax = totalTax.add(taxLevel2.multiply(RATE_2));
        remainingIncome = remainingIncome.subtract(taxLevel2);
        if (remainingIncome.compareTo(BigDecimal.ZERO) <= 0) return totalTax.setScale(0, RoundingMode.HALF_UP);

        // Bậc 3: Trên 10 đến 18 triệu VND (15%)
        BigDecimal level3Range = LEVEL_3_MAX.subtract(LEVEL_2_MAX);
        BigDecimal taxLevel3 = remainingIncome.min(level3Range);
        totalTax = totalTax.add(taxLevel3.multiply(RATE_3));
        remainingIncome = remainingIncome.subtract(taxLevel3);
        if (remainingIncome.compareTo(BigDecimal.ZERO) <= 0) return totalTax.setScale(0, RoundingMode.HALF_UP);

        // Bậc 4: Trên 18 đến 32 triệu VND (20%)
        BigDecimal level4Range = LEVEL_4_MAX.subtract(LEVEL_3_MAX);
        BigDecimal taxLevel4 = remainingIncome.min(level4Range);
        totalTax = totalTax.add(taxLevel4.multiply(RATE_4));
        remainingIncome = remainingIncome.subtract(taxLevel4);
        if (remainingIncome.compareTo(BigDecimal.ZERO) <= 0) return totalTax.setScale(0, RoundingMode.HALF_UP);

        // Bậc 5: Trên 32 đến 52 triệu VND (25%)
        BigDecimal level5Range = LEVEL_5_MAX.subtract(LEVEL_4_MAX);
        BigDecimal taxLevel5 = remainingIncome.min(level5Range);
        totalTax = totalTax.add(taxLevel5.multiply(RATE_5));
        remainingIncome = remainingIncome.subtract(taxLevel5);
        if (remainingIncome.compareTo(BigDecimal.ZERO) <= 0) return totalTax.setScale(0, RoundingMode.HALF_UP);

        // Bậc 6: Trên 52 đến 80 triệu VND (30%)
        BigDecimal level6Range = LEVEL_6_MAX.subtract(LEVEL_5_MAX);
        BigDecimal taxLevel6 = remainingIncome.min(level6Range);
        totalTax = totalTax.add(taxLevel6.multiply(RATE_6));
        remainingIncome = remainingIncome.subtract(taxLevel6);
        if (remainingIncome.compareTo(BigDecimal.ZERO) <= 0) return totalTax.setScale(0, RoundingMode.HALF_UP);

        // Bậc 7: Phần trên 80 triệu VND (35%)
        totalTax = totalTax.add(remainingIncome.multiply(RATE_7));

        // Trả về kết quả, làm tròn số nguyên (VND)
        return totalTax.setScale(0, RoundingMode.HALF_UP);
    }
}
```
