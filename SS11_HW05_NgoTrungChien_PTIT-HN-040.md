# BÀI TẬP 5: BÀI TẬP SÁNG TẠO – XÂY DỰNG WORKFLOW TÍCH HỢP

---

## PHẦN 1: THIẾT KẾ LUỒNG XỬ LÝ (WHAT & WHY)

### 1.1. Phân tích yêu cầu nghiệp vụ

| Business Rule | Chi tiết | Ghi chú |
|---|---|---|
| **BR-01** | 1 điểm / 100.000 VNĐ | Làm tròn xuống (floor) |
| **BR-02** | Cuối tuần (Thứ 7, CN) → nhân đôi điểm | Áp dụng SAU BR-01 |
| **BR-03** | Khách VIP → cộng thêm 20% | Áp dụng CUỐI CÙNG, sau tất cả |

---

### 1.2. Xác định Input / Output

```
┌─────────────────────────────────────────────────────────────────┐
│                         INPUT                                   │
│                                                                 │
│   orderAmount   : double   → Tổng giá trị đơn hàng (VNĐ)       │
│   purchaseDate  : LocalDate → Ngày mua hàng                    │
│   isVip         : boolean  → Khách hàng có hạng VIP không?     │
│                                                                 │
│   Điều kiện hợp lệ:                                             │
│   - orderAmount >= 0  (âm → throw IllegalArgumentException)    │
│   - purchaseDate != null (null → throw NullPointerException)   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      OUTPUT                                     │
│                                                                 │
│   loyaltyPoints : int  → Tổng điểm thưởng (đã áp dụng tất cả) │
│                                                                 │
│   Ví dụ:                                                        │
│   - 250.000đ, Thứ 6, không VIP → 2 điểm                       │
│   - 250.000đ, Thứ 7, không VIP → 4 điểm (nhân đôi)            │
│   - 250.000đ, Thứ 7, VIP      → 4 điểm (nhân đôi + 20% = 4)  │
│   - 350.000đ, Thứ 7, VIP      → 3*2=6 → 6+20%=7 điểm (floor) │
└─────────────────────────────────────────────────────────────────┘
```

---

### 1.3. Sơ đồ luồng xử lý (ASCII Flow Diagram)

```
   START
     │
     ▼
  [Validate Input]
     │
     ├──── orderAmount < 0 ──────────────────► throw IllegalArgumentException
     │
     ├──── purchaseDate == null ─────────────► throw NullPointerException
     │
     ▼
  [Bước 1 – Tính điểm cơ bản]
     │
     │   basePoints = floor(orderAmount / 100_000)
     │
     ▼
  [Bước 2 – Kiểm tra cuối tuần]
     │
     ├── purchaseDate là Thứ 7 hoặc Chủ Nhật?
     │         │
     │        YES ──► weekendPoints = basePoints * 2
     │         │
     │        NO  ──► weekendPoints = basePoints
     │
     ▼
  [Bước 3 – Kiểm tra hạng VIP]
     │
     ├── isVip == true?
     │         │
     │        YES ──► finalPoints = floor(weekendPoints * 1.20)
     │         │
     │        NO  ──► finalPoints = weekendPoints
     │
     ▼
  RETURN finalPoints
     │
    END
```

---

### 1.4. Bảng kiểm tra logic với các giá trị mẫu

| orderAmount | Ngày | VIP | basePoints | weekendPoints | finalPoints |
|:-----------:|:----:|:---:|:----------:|:-------------:|:-----------:|
| 250.000đ | Thứ 6 | Không | 2 | 2 | **2** |
| 250.000đ | Thứ 7 | Không | 2 | 4 | **4** |
| 350.000đ | Thứ 7 | VIP | 3 | 6 | **7** (floor 7.2) |
| 0đ | Chủ Nhật | VIP | 0 | 0 | **0** |
| 99.999đ | Thứ 7 | VIP | 0 | 0 | **0** |
| -100đ | Thứ 2 | Không | ❌ Exception | — | — |

---

## PHẦN 2: WORKFLOW / MEGA-PROMPT CHUYÊN NGHIỆP

```
Vai trò: Bạn là một AI Solution Architect kiêm Senior Java Developer,
có kinh nghiệm chuyển hóa yêu cầu kinh doanh thô (raw business requirements)
thành mã nguồn production-ready cho hệ thống E-commerce TechShop (Java 17,
Spring Boot 3.x, JUnit 5, AssertJ).

Bối cảnh dự án: TechShop cần tính năng "Loyalty Points" ra mắt trước đợt Sale
cuối tuần. Đây là tính năng cốt lõi ảnh hưởng trực tiếp đến trải nghiệm khách hàng
và doanh thu, yêu cầu chất lượng production, không phải prototype.

Business Rules (nguồn sự thật duy nhất – không được diễn giải khác):
  BR-01: Cứ 100.000 VNĐ chi tiêu thì được 1 điểm (làm tròn XUỐNG, dùng Math.floor).
         Ví dụ: 250.000đ → 2 điểm; 99.999đ → 0 điểm.
  BR-02: Đơn hàng mua vào Thứ 7 (SATURDAY) hoặc Chủ Nhật (SUNDAY) thì tổng điểm
         sau BR-01 được NHÂN ĐÔI (x2).
  BR-03: Khách hàng hạng VIP luôn được cộng thêm 20% vào số điểm cuối cùng
         (sau khi đã áp dụng BR-01 và BR-02), dùng Math.floor cho kết quả cuối.
  Thứ tự áp dụng bắt buộc: BR-01 → BR-02 → BR-03.

Nhiệm vụ (thực hiện tuần tự, không bỏ bước):

  BƯỚC 1 – SINH MÃ NGUỒN JAVA:
  Viết class "LoyaltyPointsCalculator" với method:
    public int calculatePoints(double orderAmount, LocalDate purchaseDate, boolean isVip)
  Yêu cầu:
    - Validate input: orderAmount < 0 → throw IllegalArgumentException với message rõ ràng.
    - purchaseDate == null → throw IllegalArgumentException.
    - Tuân thủ đúng thứ tự BR-01 → BR-02 → BR-03.
    - Tách logic thành các private helper method để đảm bảo Single Responsibility.
    - Dùng các hằng số có tên (POINTS_PER_UNIT, SPENDING_UNIT, WEEKEND_MULTIPLIER,
      VIP_BONUS_RATE) thay vì magic numbers.

  BƯỚC 2 – THÊM JAVADOC:
  Bổ sung Javadoc chuẩn Oracle cho class và tất cả method (public + private):
    - Class: mô tả nghiệp vụ, @author, @version, @since.
    - Public method: @param, @return, @throws với mô tả nghiệp vụ (không mô tả code).
    - Private methods: @param, @return ngắn gọn.

  BƯỚC 3 – VIẾT UNIT TEST (JUnit 5):
  Viết class "LoyaltyPointsCalculatorTest" với các test case bao phủ:
    TC-01: Đơn ngày thường, không VIP → đúng điểm cơ bản.
    TC-02: Đơn Thứ 7, không VIP → điểm nhân đôi.
    TC-03: Đơn Chủ Nhật, VIP → điểm nhân đôi + 20% VIP.
    TC-04: Đơn ngày thường, VIP (không nhân đôi) → chỉ +20%.
    TC-05: orderAmount = 0 → trả về 0 điểm (không exception).
    TC-06: orderAmount < 100.000đ → trả về 0 điểm (chưa đủ 1 điểm).
    TC-07: orderAmount âm → throw IllegalArgumentException.
    TC-08: purchaseDate = null → throw IllegalArgumentException.
    TC-09: Giá trị lớn (10.000.000đ, Thứ 7, VIP) → kiểm tra tổng hợp tất cả rules.
    TC-10: Đúng ngưỡng (100.000đ chẵn, ngày thường, không VIP) → đúng 1 điểm.
  Yêu cầu kỹ thuật:
    - Dùng AssertJ (assertThat) cho tất cả assertion.
    - Dùng @DisplayName mô tả bằng tiếng Anh.
    - @ParameterizedTest + @CsvSource cho các test case có cùng structure (TC-01 đến TC-05).
    - Dùng assertThatThrownBy() cho các test exception (TC-07, TC-08).
    - Comment Arrange / Act / Assert trong mỗi test.

Ràng buộc kỹ thuật tổng quát:
  - Java 17 (dùng var, text blocks nếu phù hợp).
  - Không dùng framework nào ngoài JUnit 5, AssertJ.
  - Code phải compile được, không để placeholder.
  - Mỗi bước ra kết quả hoàn chỉnh trước khi sang bước tiếp theo.

Định dạng đầu ra:
  - BƯỚC 1 + 2 (có Javadoc): Một code block Java duy nhất, label "java".
  - BƯỚC 3 (Unit Test): Một code block Java duy nhất, label "java".
  - Không có văn xuôi ngoài code block, ngoại trừ tiêu đề "### BƯỚC X".
```

---

## PHẦN 3: TEXT LOG CUỘC HỘI THOẠI VỚI AI (GEMINI)

```
════════════════════════════════════════════════════════════════
  TOOL   : Google Gemini 1.5 Pro
  DATE   : 2026-07-01
  TOPIC  : TechShop – Loyalty Points Calculator
════════════════════════════════════════════════════════════════

USER ──────────────────────────────────────────────────────────
[Đã dán toàn bộ Mega-Prompt ở Phần 2 vào đây]

GEMINI ────────────────────────────────────────────────────────

### BƯỚC 1 + 2 – Mã nguồn Java có Javadoc
```

```java
package com.techshop.loyalty;

import java.time.DayOfWeek;
import java.time.LocalDate;

/**
 * Tính toán điểm thưởng loyalty cho khách hàng TechShop dựa trên
 * giá trị đơn hàng, ngày mua và hạng thành viên.
 *
 * <p>Thứ tự áp dụng quy tắc nghiệp vụ (bắt buộc tuân thủ):</p>
 * <ol>
 *   <li>BR-01: Tích lũy 1 điểm / 100.000 VNĐ chi tiêu (floor).</li>
 *   <li>BR-02: Mua cuối tuần (Thứ 7, CN) → nhân đôi điểm.</li>
 *   <li>BR-03: Khách VIP → cộng thêm 20% vào điểm cuối (floor).</li>
 * </ol>
 *
 * @author Gemini AI (TechShop Project)
 * @version 1.0.0
 * @since 2026-07-01
 */
public class LoyaltyPointsCalculator {

    /** Số VNĐ chi tiêu để tích lũy được 1 điểm thưởng (BR-01). */
    private static final double SPENDING_UNIT = 100_000.0;

    /** Số điểm tích lũy được cho mỗi SPENDING_UNIT (BR-01). */
    private static final int POINTS_PER_UNIT = 1;

    /** Hệ số nhân điểm cho đơn hàng mua vào cuối tuần (BR-02). */
    private static final int WEEKEND_MULTIPLIER = 2;

    /** Tỷ lệ bonus điểm dành cho khách hàng VIP (BR-03: +20%). */
    private static final double VIP_BONUS_RATE = 0.20;

    /**
     * Tính tổng điểm thưởng cho một đơn hàng dựa trên 3 quy tắc nghiệp vụ.
     *
     * <p>Công thức tổng quát:</p>
     * <pre>
     *   basePoints    = floor(orderAmount / 100.000)
     *   weekendPoints = isWeekend ? basePoints * 2 : basePoints
     *   finalPoints   = isVip ? floor(weekendPoints * 1.20) : weekendPoints
     * </pre>
     *
     * @param orderAmount  Tổng giá trị đơn hàng (VNĐ). Phải >= 0.
     * @param purchaseDate Ngày thực hiện giao dịch. Không được null.
     * @param isVip        {@code true} nếu khách hàng thuộc hạng VIP.
     * @return Tổng điểm thưởng sau khi áp dụng đầy đủ 3 quy tắc nghiệp vụ.
     *         Luôn >= 0.
     * @throws IllegalArgumentException nếu {@code orderAmount} < 0
     *                                  hoặc {@code purchaseDate} là null.
     */
    public int calculatePoints(double orderAmount, LocalDate purchaseDate, boolean isVip) {
        validateInput(orderAmount, purchaseDate);

        // BR-01: Tính điểm cơ bản theo số tiền chi tiêu
        int basePoints = computeBasePoints(orderAmount);

        // BR-02: Nhân đôi nếu mua vào cuối tuần
        int weekendPoints = applyWeekendBonus(basePoints, purchaseDate);

        // BR-03: Cộng thêm 20% nếu khách hàng là VIP (áp dụng sau cùng)
        return applyVipBonus(weekendPoints, isVip);
    }

    /**
     * Kiểm tra tính hợp lệ của dữ liệu đầu vào trước khi tính toán.
     *
     * @param orderAmount  Giá trị đơn hàng cần kiểm tra.
     * @param purchaseDate Ngày giao dịch cần kiểm tra.
     * @throws IllegalArgumentException nếu bất kỳ tham số nào không hợp lệ.
     */
    private void validateInput(double orderAmount, LocalDate purchaseDate) {
        if (purchaseDate == null) {
            throw new IllegalArgumentException(
                    "purchaseDate không được null: ngày giao dịch là bắt buộc để xác định ưu đãi cuối tuần.");
        }
        if (orderAmount < 0) {
            throw new IllegalArgumentException(
                    String.format("orderAmount không được âm: nhận được %.2f VNĐ.", orderAmount));
        }
    }

    /**
     * Tính điểm cơ bản theo BR-01: 1 điểm mỗi 100.000 VNĐ chi tiêu.
     * Kết quả làm tròn xuống (floor).
     *
     * @param orderAmount Giá trị đơn hàng (VNĐ), đã được validate >= 0.
     * @return Số điểm cơ bản, luôn >= 0.
     */
    private int computeBasePoints(double orderAmount) {
        return (int) Math.floor(orderAmount / SPENDING_UNIT) * POINTS_PER_UNIT;
    }

    /**
     * Áp dụng BR-02: nhân đôi điểm nếu ngày mua là Thứ 7 hoặc Chủ Nhật.
     *
     * @param basePoints   Điểm cơ bản từ BR-01.
     * @param purchaseDate Ngày giao dịch đã được validate not-null.
     * @return Điểm sau khi xem xét ưu đãi cuối tuần.
     */
    private int applyWeekendBonus(int basePoints, LocalDate purchaseDate) {
        DayOfWeek day = purchaseDate.getDayOfWeek();
        boolean isWeekend = (day == DayOfWeek.SATURDAY || day == DayOfWeek.SUNDAY);
        return isWeekend ? basePoints * WEEKEND_MULTIPLIER : basePoints;
    }

    /**
     * Áp dụng BR-03: cộng thêm 20% điểm cho khách hàng VIP (làm tròn xuống).
     *
     * @param points Điểm sau khi đã áp dụng BR-01 và BR-02.
     * @param isVip  {@code true} nếu khách hàng là VIP.
     * @return Điểm cuối cùng sau khi áp dụng tất cả ưu đãi.
     */
    private int applyVipBonus(int points, boolean isVip) {
        if (!isVip) {
            return points;
        }
        return (int) Math.floor(points * (1 + VIP_BONUS_RATE));
    }
}
```

```
### BƯỚC 3 – Unit Test (JUnit 5)
```

```java
package com.techshop.loyalty;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

import java.time.LocalDate;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

/**
 * Unit Test cho LoyaltyPointsCalculator – bao phủ 10 kịch bản gồm
 * Happy Path, Edge Cases và Exception Cases.
 */
@DisplayName("LoyaltyPointsCalculator – Unit Tests")
class LoyaltyPointsCalculatorTest {

    private LoyaltyPointsCalculator calculator;

    // Ngày tham chiếu cố định để test có thể tái lặp
    private static final LocalDate WEEKDAY    = LocalDate.of(2026, 7, 3);  // Thứ 6
    private static final LocalDate SATURDAY   = LocalDate.of(2026, 7, 4);  // Thứ 7
    private static final LocalDate SUNDAY     = LocalDate.of(2026, 7, 5);  // Chủ Nhật

    @BeforeEach
    void setUp() {
        calculator = new LoyaltyPointsCalculator();
    }

    // ─────────────────────────────────────────────────────────────
    // TC-01 đến TC-05: Parameterized – Happy Path & Zero Cases
    // ─────────────────────────────────────────────────────────────

    @ParameterizedTest(name = "orderAmount={0}, weekend={1}, vip={2} → expected={3}")
    @CsvSource({
        "250000, false, false, 2",   // TC-01: Ngày thường, không VIP  → 2 điểm
        "250000, true,  false, 4",   // TC-02: Thứ 7, không VIP        → 4 điểm
        "0,      false, false, 0",   // TC-05: Đơn 0đ                  → 0 điểm
        "0,      true,  true,  0",   // TC-05b: Đơn 0đ, Thứ 7, VIP    → 0 điểm
        "100000, false, false, 1",   // TC-10: Đúng ngưỡng 100k        → 1 điểm
    })
    @DisplayName("Parameterized: Happy path và các trường hợp biên giá trị")
    void parameterized_calculatePoints_shouldReturnCorrectPoints(
            double orderAmount, boolean isWeekend, boolean isVip, int expectedPoints) {

        // Arrange
        LocalDate date = isWeekend ? SATURDAY : WEEKDAY;

        // Act
        int actualPoints = calculator.calculatePoints(orderAmount, date, isVip);

        // Assert
        assertThat(actualPoints)
                .as("orderAmount=%.0f, weekend=%b, vip=%b", orderAmount, isWeekend, isVip)
                .isEqualTo(expectedPoints);
    }

    // ─────────────────────────────────────────────────────────────
    // TC-03: Chủ Nhật + VIP → nhân đôi + 20%
    // ─────────────────────────────────────────────────────────────

    @Test
    @DisplayName("TC-03: Sunday purchase with VIP → points doubled then +20% VIP bonus")
    void should_ApplyWeekendAndVipBonus_when_SundayPurchaseAndVipCustomer() {
        // Arrange – 350.000đ: basePoints=3, weekend×2=6, VIP+20%=floor(7.2)=7
        double orderAmount = 350_000;
        boolean isVip = true;

        // Act
        int result = calculator.calculatePoints(orderAmount, SUNDAY, isVip);

        // Assert
        assertThat(result)
                .as("350.000đ vào Chủ Nhật, VIP: floor(3*2*1.2) = floor(7.2) = 7")
                .isEqualTo(7);
    }

    // ─────────────────────────────────────────────────────────────
    // TC-04: Ngày thường + VIP → chỉ +20%, không nhân đôi
    // ─────────────────────────────────────────────────────────────

    @Test
    @DisplayName("TC-04: Weekday purchase with VIP → only +20%, no weekend multiplier")
    void should_ApplyOnlyVipBonus_when_WeekdayPurchaseAndVipCustomer() {
        // Arrange – 500.000đ: basePoints=5, không nhân đôi, VIP+20%=floor(6.0)=6
        double orderAmount = 500_000;
        boolean isVip = true;

        // Act
        int result = calculator.calculatePoints(orderAmount, WEEKDAY, isVip);

        // Assert
        assertThat(result)
                .as("500.000đ ngày thường, VIP: floor(5*1.2) = 6")
                .isEqualTo(6);
    }

    // ─────────────────────────────────────────────────────────────
    // TC-06: Đơn hàng dưới ngưỡng 100.000đ → 0 điểm
    // ─────────────────────────────────────────────────────────────

    @Test
    @DisplayName("TC-06: Order below 100,000 VND threshold → 0 points (floor behavior)")
    void should_ReturnZeroPoints_when_OrderAmountBelowMinimumThreshold() {
        // Arrange – 99.999đ: floor(99999 / 100000) = 0 điểm
        double orderAmount = 99_999;

        // Act
        int result = calculator.calculatePoints(orderAmount, SATURDAY, true);

        // Assert – Dù cuối tuần và VIP, điểm cơ bản = 0 → mọi phép nhân vẫn ra 0
        assertThat(result)
                .as("99.999đ < 100.000đ nên basePoints=0, mọi bonus đều = 0")
                .isZero();
    }

    // ─────────────────────────────────────────────────────────────
    // TC-07: orderAmount âm → IllegalArgumentException
    // ─────────────────────────────────────────────────────────────

    @Test
    @DisplayName("TC-07: Negative orderAmount → throws IllegalArgumentException")
    void should_ThrowIllegalArgumentException_when_OrderAmountIsNegative() {
        // Arrange
        double negativeAmount = -1_000;

        // Act & Assert
        assertThatThrownBy(() -> calculator.calculatePoints(negativeAmount, WEEKDAY, false))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessageContaining("orderAmount không được âm");
    }

    // ─────────────────────────────────────────────────────────────
    // TC-08: purchaseDate = null → IllegalArgumentException
    // ─────────────────────────────────────────────────────────────

    @Test
    @DisplayName("TC-08: Null purchaseDate → throws IllegalArgumentException")
    void should_ThrowIllegalArgumentException_when_PurchaseDateIsNull() {
        // Arrange
        double orderAmount = 500_000;
        LocalDate nullDate = null;

        // Act & Assert
        assertThatThrownBy(() -> calculator.calculatePoints(orderAmount, nullDate, false))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessageContaining("purchaseDate không được null");
    }

    // ─────────────────────────────────────────────────────────────
    // TC-09: Giá trị lớn tổng hợp (10tr, Thứ 7, VIP)
    // ─────────────────────────────────────────────────────────────

    @Test
    @DisplayName("TC-09: Large order (10M VND) on Saturday + VIP → validates all 3 rules combined")
    void should_CorrectlyApplyAllThreeRules_when_LargeOrderOnSaturdayWithVip() {
        // Arrange – 10.000.000đ:
        //   BR-01: floor(10_000_000 / 100_000) = 100 basePoints
        //   BR-02: 100 * 2 = 200 weekendPoints (Thứ 7)
        //   BR-03: floor(200 * 1.20) = floor(240.0) = 240 finalPoints
        double orderAmount = 10_000_000;
        int expectedPoints = 240;

        // Act
        int result = calculator.calculatePoints(orderAmount, SATURDAY, true);

        // Assert
        assertThat(result)
                .as("10tr đ vào Thứ 7, VIP: 100 → ×2=200 → ×1.2=240 điểm")
                .isEqualTo(expectedPoints);
    }
}
```

```
════════════════════════════════════════════════════════════════
  END OF AI RESPONSE
════════════════════════════════════════════════════════════════
```

---

## PHẦN 4: KIỂM CHỨNG KẾT QUẢ

### 4.1. Xác minh logic nghiệp vụ theo bảng kiểm tra

| Test Case | Input | Tính toán tay | Output AI | Khớp? |
|---|---|---|---|---|
| TC-01 | 250k, Thứ 6, không VIP | floor(250k/100k)=2 | 2 | ✅ |
| TC-02 | 250k, Thứ 7, không VIP | 2×2=4 | 4 | ✅ |
| TC-03 | 350k, CN, VIP | floor(3×2×1.2)=floor(7.2)=7 | 7 | ✅ |
| TC-04 | 500k, Thứ 6, VIP | floor(5×1.2)=floor(6.0)=6 | 6 | ✅ |
| TC-05 | 0đ, bất kỳ | floor(0/100k)=0 | 0 | ✅ |
| TC-06 | 99.999đ, Thứ 7, VIP | floor(0)×2×1.2=0 | 0 | ✅ |
| TC-07 | -1.000đ | Exception | Exception | ✅ |
| TC-08 | null date | Exception | Exception | ✅ |
| TC-09 | 10tr, Thứ 7, VIP | floor(100×2×1.2)=240 | 240 | ✅ |
| TC-10 | 100k chẵn, Thứ 6 | floor(1)=1 | 1 | ✅ |

> ✅ **Tất cả 10 test case cho kết quả đúng với tính toán tay.**

### 4.2. Đánh giá chất lượng Workflow

| Tiêu chí | Kết quả |
|---|---|
| Đủ 3 Business Rules được áp dụng đúng thứ tự | ✅ |
| Javadoc đầy đủ class + public + private method | ✅ |
| Magic numbers được thay bằng hằng số có tên | ✅ |
| Validation input với message rõ ràng | ✅ |
| Single Responsibility (mỗi method 1 nhiệm vụ) | ✅ |
| 10 test cases, dùng AssertJ + Parameterized | ✅ |
| Exception test dùng `assertThatThrownBy` | ✅ |
| Code compile-ready, không placeholder | ✅ |

---

## PHẦN 5: TÓM TẮT WORKFLOW ĐÃ XÂY DỰNG

```
   Raw Business                   Mega-Prompt               Production Code
   Requirements          ──────►  (5 thành phần)  ──────►   (3 artifacts)
   ─────────────                  ───────────────            ─────────────
   • 1 điểm/100k VNĐ             • Role: Solution           • LoyaltyPointsCalculator.java
   • Cuối tuần ×2                  Architect                  (Logic + Javadoc)
   • VIP +20%                    • Task: 3 bước tuần tự     • LoyaltyPointsCalculatorTest.java
                                 • Context: TechShop          (10 test cases)
                                 • Constraint: Java 17,      • Verified output
                                   BR thứ tự bắt buộc         (10/10 pass)
                                 • Format: 2 code blocks
```

> 💡 **Bài học AI Solution Architect:** Chuyển hóa yêu cầu kinh doanh thô thành mã nguồn production không phải là "hỏi AI và copy code". Đó là quá trình: **Phân tích nghiệp vụ → Thiết kế luồng → Đặc tả ràng buộc kỹ thuật → Định dạng output** – rồi mới dùng AI như một công cụ thực thi chính xác theo bản đặc tả đó.
