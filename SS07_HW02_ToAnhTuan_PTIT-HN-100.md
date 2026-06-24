# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

---

# 1. Nội dung Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một Java Debugger chuyên nghiệp có kinh nghiệm phát triển ứng dụng Spring Boot.

Tôi đang gặp lỗi NullPointerException trong class PaymentProcessor.

Mục tiêu:
Phân tích nguyên nhân gốc rễ (Root Cause) của lỗi và đề xuất cách sửa an toàn theo chuẩn OOP.

Thông tin lỗi:

Mã nguồn hiện tại:

import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates;

    public double processPayment(String currency, double amount) {

        double rate = exchangeRates.get(currency);

        return amount * rate;

    }

}


Stack Trace:

Exception in thread "main"
java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)"
because "this.exchangeRates" is null

at PaymentProcessor.processPayment(PaymentProcessor.java:7)
at Main.main(Main.java:8)


Yêu cầu:

1. Giải thích nguyên nhân gây ra NullPointerException.

2. Chỉ ra dòng code gây lỗi.

3. Phân tích vì sao prompt sửa lỗi đơn giản có thể gây ra giải pháp không an toàn.

4. Refactor class PaymentProcessor.

Ràng buộc:

- Không expose trực tiếp biến exchangeRates ra ngoài.
- Giữ nguyên tính đóng gói Encapsulation.
- Khởi tạo Map bằng ConcurrentHashMap để đảm bảo an toàn khi chạy đa luồng.
- Có constructor hoặc phương thức phù hợp để khởi tạo dữ liệu.
- Code Java hoàn chỉnh.
- Có chú thích giải thích từng phần.
```

---

# 2. Minh chứng AI sinh mã nguồn

## Phân tích lỗi

```text
Nguyên nhân:

Biến exchangeRates được khai báo:

private Map<String, Double> exchangeRates;


Tuy nhiên chưa được khởi tạo.

Mặc định Java gán giá trị null.


Khi thực thi:

exchangeRates.get(currency)


Java cố gọi phương thức get() trên đối tượng null.


Do đó phát sinh:

NullPointerException


Stack Trace chỉ ra:

PaymentProcessor.java:7


Đây chính là dòng:

double rate = exchangeRates.get(currency);
```

---

# 3. Mã nguồn Java sau khi sửa

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {
    private final Map<String, Double> exchangeRates;

    /**
     * Constructor khởi tạo Map bằng ConcurrentHashMap
     * Đảm bảo an toàn khi nhiều thread cùng truy cập
     */
    public PaymentProcessor() {
       this.exchangeRates = new ConcurrentHashMap<>();
       exchangeRates.put("USD", 25000.0);
       exchangeRates.put("EUR", 27000.0);
    }

    /**
     * Xử lý thanh toán
     * @param currency loại tiền
     * @param amount số tiền
     */
    public double processPayment(String currency, double amount){
       Double rate = exchangeRates.get(currency);
       if(rate == null){
           throw new IllegalArgumentException("Không tồn tại tỷ giá cho " + currency);
       }
       return amount * rate;
    }

    /**
     * Cho phép cập nhật tỷ giá thông qua phương thức an toàn
     */
    public void updateExchangeRate(String currency, Double rate){
       if(currency == null || rate == null){
           throw new IllegalArgumentException("Dữ liệu không hợp lệ");
       }
       exchangeRates.put(currency, rate);
    }
}
```

---

# 4. Giải thích sau khi sửa

## Trước khi sửa

Luồng lỗi:

```
PaymentProcessor

exchangeRates = null

        |
        |
exchangeRates.get()

        |
        |
NullPointerException
```


---

## Sau khi sửa

Luồng hoạt động:

```
PaymentProcessor

        |
        |
ConcurrentHashMap được tạo

        |
        |
processPayment()

        |
        |
Lấy tỷ giá an toàn

        |
        |
Tính tiền
```

---

# 5. Lý do sử dụng ConcurrentHashMap

ConcurrentHashMap phù hợp vì:

- Hỗ trợ truy cập đồng thời.
- Giảm nguy cơ lỗi khi nhiều request xử lý cùng lúc.
- Phù hợp môi trường Spring Boot có nhiều thread.

So với HashMap:

HashMap:

```
Thread A
Thread B
cùng sửa dữ liệu
=> dễ xảy ra lỗi
```


ConcurrentHashMap:

```
Thread A
Thread B

được quản lý an toàn
```

---

# Kết luận

Prompt tối ưu giúp AI:

- Hiểu đầy đủ context.
- Dựa trên Stack Trace thật.
- Tìm đúng Root Cause.
- Không sửa lỗi tạm thời.
- Đưa ra giải pháp phù hợp Production.

Việc cung cấp Role + Context + Constraint + Format giúp giảm việc AI suy đoán sai.