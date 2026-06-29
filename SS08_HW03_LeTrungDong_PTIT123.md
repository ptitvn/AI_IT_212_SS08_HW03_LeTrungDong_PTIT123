# BÁO CÁO REFACTOR MÃ NGUỒN - REFINEMENT PROCESS
## BÀI 3: Thực hành Refactor Clean Code - LedgerBalanceCalculator

---

## 1. Phân tích các điểm vi phạm Clean Code của mã nguồn gốc

Đoạn mã ban đầu vi phạm nghiêm trọng các nguyên lý thiết kế phần mềm bền vững (Solid/Clean Code Principles), cụ thể:

* **Vi phạm cấu trúc lồng khối (Arrow Anti-pattern / Pyramid of Doom):** Đoạn mã có tới 6 tầng `if` lồng nhau. Điều này làm tăng độ phức tạp nhận thức (Cognitive Complexity), khiến mã nguồn cực kỳ khó đọc, khó bảo trì và dễ bỏ sót logic khi kiểm thử.
* **Đặt tên biến vô nghĩa (Bad Naming Conventions):** Hàm `calc`, danh sách `list`, biến chạy `a` đều là các tên viết tắt vô nghĩa, không thể hiện được nghiệp vụ của hệ thống Tài chính - Ngân hàng.
* **Lặp lại logic (Code Duplication):** Đoạn mã xử lý cộng dồn `total += a.getBalance();` bị lặp lại ở cả hai nhánh của điều kiện `activeOnly`.
* **Thiếu an toàn về mặt logic (Hardcoded Strings & Null Safety):** Chuỗi `"ACTIVE"` bị hardcode trực tiếp trong mã nguồn. Việc gọi `a.getBranch().equals(branch)` dễ gây ra lỗi `NullPointerException` nếu `a.getBranch()` trả về giá trị null.
* **Thiếu cơ chế Giám sát (Missing Observability):** Một logic tính toán số dư kế toán quan trọng nhưng hoàn toàn không có ghi vết (Logging), gây bất khả thi cho việc kiểm tra (Trace) lỗi trên môi trường Production.

---

## 2. Chuỗi Prompt Cải tiến đầu ra nâng cao (Refinement Chain)

Để hướng dẫn AI refactor đạt chuẩn doanh nghiệp một cách bài bản, chúng ta sử dụng chuỗi prompt 3 vòng nâng cấp liên tục:

### Vòng 1: Robustness & Clean Code
> **Prompt Lượt 1:**
> Bạn là một Senior Backend Engineer. Hãy refactor lại phương thức tính tổng số dư tài khoản của chi nhánh dưới đây. 
> Yêu cầu: 
> 1. Áp dụng kỹ thuật Guard Clauses (Return Early) để loại bỏ hoàn toàn các câu lệnh if lồng nhau sâu, giảm tối đa độ phức tạp nhận thức.
> 2. Đổi tên phương thức, tên biến sao cho rõ nghĩa, tuân thủ quy ước đặt tên của Clean Code trong ngành Tài chính - Ngân hàng (ví dụ: `list` -> `accounts`, `calc` -> `calculateTotalBalance`,...).
> 3. Đảm bảo an toàn Null-safe (ví dụ: tránh NullPointerException khi so sánh chuỗi branch).
> 
> [Chèn đoạn mã nguồn Java gốc vào đây]

### Vòng 2: Maintainability & OOP
> **Prompt Lượt 2:**
> Giữ nguyên tư duy sạch ở Lượt 1. Bây giờ, hãy hiện đại hóa đoạn code này bằng cách chuyển đổi toàn bộ logic duyệt vòng lặp sang Java 17 Stream API để mã nguồn ngắn gọn, mang tính khai báo (declarative) và dễ đọc hơn. 
> Đồng thời, giả định class này hoạt động trong tầng Service của dự án Spring Boot, hãy bổ sung annotation `@Transactional(readOnly = true)` của Spring Framework lên trên phương thức để tối ưu hóa hiệu năng truy vấn database.

### Vòng 3: Logging & Context Tuning
> **Prompt Lượt 3:**
> Đây là bước hoàn thiện cuối cùng để mã nguồn sẵn sàng đưa lên môi trường Production. Hãy tích hợp thư viện Lombok bằng cách thêm annotation `@Slf4j` lên cấp Class. 
> Thêm logic ghi log ở cấp độ `log.info` để ghi lại: Tên chi nhánh đang xử lý, tổng số lượng tài khoản hợp lệ được duyệt qua, và kết quả tổng số dư tiền tính được. Đảm bảo mã nguồn hoàn chỉnh, cấu trúc chuẩn chỉnh, không viết tắt.

---

## 3. Mã nguồn tối ưu hoàn chỉnh (Kết quả đầu ra từ Prompt Vòng 3)

Dưới đây là toàn bộ mã nguồn Java `LedgerBalanceCalculator` đã được tối ưu hóa toàn diện, đạt chuẩn **Production-ready** sau chuỗi tiến trình tinh chỉnh.

```java
package com.bank.ledger.service;

import com.bank.ledger.model.Account;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

/**
 * Dịch vụ tính toán và quản lý số dư sổ cái tài khoản thuộc hệ thống ngân hàng.
 */
@Slf4j
@Service
public class LedgerBalanceCalculator {

    private static final String ACCOUNT_STATUS_ACTIVE = "ACTIVE";

    /**
     * Tính tổng số dư khả dụng của các tài khoản thuộc một chi nhánh cụ thể.
     *
     * @param accounts       Danh sách tài khoản cần kiểm tra và tính toán
     * @param branchCode     Mã chi nhánh mục tiêu để lọc tài khoản
     * @param isActiveOnly   Cờ xác định chỉ tính toán trên các tài khoản đang hoạt động (ACTIVE)
     * @return Tổng số dư hợp lệ của chi nhánh, trả về 0.0 nếu danh sách rỗng hoặc không tìm thấy
     */
    @Transactional(readOnly = true)
    public double calculateTotalBalance(List<Account> accounts, String branchCode, boolean isActiveOnly) {
        log.info("Bắt đầu tính tổng số dư cho chi nhánh: [{}]. Tiêu chí lọc tài khoản hoạt động: [{}]", branchCode, isActiveOnly);

        if (accounts == null || accounts.isEmpty()) {
            log.warn("Danh sách tài khoản truyền vào bị rỗng hoặc null cho chi nhánh: [{}]", branchCode);
            return 0.0;
        }

        // Thực hiện lọc và tính tổng số dư bằng Java 17 Stream API
        List<Account> filteredAccounts = accounts.stream()
                .filter(Objects::nonNull)
                .filter(account -> branchCode != null && branchCode.equals(account.getBranch()))
                .filter(account -> !isActiveOnly || ACCOUNT_STATUS_ACTIVE.equals(account.getStatus()))
                .filter(account -> account.getBalance() > 0)
                .toList();

        double totalBalance = filteredAccounts.stream()
                .mapToDouble(Account::getBalance)
                .sum();

        log.info("Xử lý hoàn tất chi nhánh [{}]: Tìm thấy [{}] tài khoản hợp lệ. Tổng số dư tích lũy: [{}]", 
                branchCode, filteredAccounts.size(), totalBalance);

        return totalBalance;
    }
}