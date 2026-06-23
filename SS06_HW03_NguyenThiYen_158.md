# BÀI 3: THỰC HÀNH REFACTOR & NÂNG CẤP GIAO DỊCH (REFINEMENT PROCESS - ROBUSTNESS & LOGGING)

---

# 1. Phân tích các lỗ hổng nghiêm trọng của đoạn code ban đầu

## Mã nguồn gốc

```java
public class OrderPlacementService {

    private InventoryRepository inventoryRepository;

    private PaymentGateway paymentGateway;

    private OrderRepository orderRepository;

    public void placeOrder(Order order) {

        // Trừ kho
        for (OrderItem item : order.getItems()) {

            Product product = inventoryRepository
                    .findById(item.getProductId())
                    .orElse(null);

            product.setStock(
                    product.getStock()
                    - item.getQuantity());

            inventoryRepository.save(product);
        }

        // Thanh toán
        paymentGateway.charge(
                order.getCustomerId(),
                order.getTotalAmount());

        // Lưu đơn hàng
        orderRepository.save(order);
    }
}
```

---

## Lỗ hổng 1: Không kiểm tra dữ liệu đầu vào

Ví dụ:

```java
placeOrder(null);
```

sẽ gây ra:

```java
NullPointerException
```

---

## Lỗ hổng 2: Không kiểm tra danh sách sản phẩm

```java
order.getItems()
```

có thể:

* null
* rỗng

vẫn cho phép tạo đơn hàng.

---

## Lỗ hổng 3: Không kiểm tra sản phẩm tồn tại

```java
.findById(...)
.orElse(null);
```

sau đó:

```java
product.setStock(...)
```

có thể gây:

```java
NullPointerException
```

---

## Lỗ hổng 4: Không kiểm tra tồn kho

Ví dụ:

```text
Tồn kho = 2
Khách mua = 10
```

Kết quả:

```text
Stock = -8
```

Làm sai dữ liệu kho.

---

## Lỗ hổng 5: Không xử lý lỗi thanh toán

```java
paymentGateway.charge(...)
```

Nếu gateway lỗi:

```java
Timeout
Network Error
Payment Rejected
```

hệ thống không có xử lý rõ ràng.

---

## Lỗ hổng 6: Không có Transaction

Ví dụ:

```text
Bước 1: Trừ kho thành công
Bước 2: Payment lỗi
```

Kết quả:

```text
Kho đã bị trừ
Đơn hàng không được tạo
```

Dữ liệu bị mất nhất quán.

---

## Lỗ hổng 7: Không có Logging

Không thể biết:

* ai đặt hàng
* thanh toán lỗi ở đâu
* tồn kho bị trừ bao nhiêu

---

## Lỗ hổng 8: Không có kết quả trả về

```java
void placeOrder(...)
```

Không trả trạng thái xử lý.

---

# 2. Chuỗi Prompt Refinement Chain

---

# Vòng 1 - Robustness

## Prompt 1

Bạn là Senior Java Backend Engineer.

Hãy refactor đoạn mã OrderPlacementService sau theo hướng tăng độ an toàn dữ liệu.

Yêu cầu:

1. Kiểm tra order không được null.
2. Kiểm tra danh sách items không được null hoặc rỗng.
3. Kiểm tra product tồn tại.
4. Kiểm tra tồn kho.

Nếu:

stock < quantity

thì ném:

```java
OutOfStockException
```

5. Bắt mọi lỗi từ Payment Gateway.

Nếu thanh toán thất bại thì ném:

```java
PaymentFailedException
```

6. Sử dụng custom exception rõ ràng.
7. Không sử dụng NullPointerException.
8. Giải thích từng thay đổi.

---

# Vòng 2 - Maintainability & Clean Code

## Prompt 2

Tiếp tục cải tiến phiên bản đã tạo ở vòng 1.

Yêu cầu:

1. Chuyển sang Spring Boot Service.
2. Sử dụng:

```java
@Service
```

3. Sử dụng:

```java
@Transactional
```

để đảm bảo ACID.

Nếu payment thất bại:

* rollback tồn kho
* rollback đơn hàng

4. Dùng Lombok:

```java
@RequiredArgsConstructor
```

5. Dùng:

```java
@Slf4j
```

6. Log INFO:

* bắt đầu đặt hàng
* kiểm tra tồn kho
* trừ kho
* gọi thanh toán
* lưu đơn hàng

7. Log ERROR:

* hết hàng
* thanh toán lỗi
* lỗi hệ thống

8. Tuân thủ Clean Code.

---

# Vòng 3 - Context-specific Tuning

## Prompt 3

Tiếp tục cải tiến phiên bản ở vòng 2.

Yêu cầu:

1. Không trả về void.

2. Trả về:

```java
OrderPlacementResult
```

gồm:

* orderId
* success
* message

3. Sinh đầy đủ:

```java
OrderPlacementService
```

4. Sinh đầy đủ:

```java
OrderPlacementResult
```

5. Sinh:

```java
OutOfStockException
```

6. Sinh:

```java
PaymentFailedException
```

7. Viết JUnit 5 + Mockito test.

8. Mock:

* InventoryRepository
* PaymentGateway
* OrderRepository

9. Viết test case:

Payment Gateway thất bại.

10. Kiểm tra:

* PaymentFailedException được ném.
* orderRepository.save() không được gọi.
* Transaction rollback được kích hoạt.

11. Trả về mã nguồn production-ready hoàn chỉnh.

---

# 3. Minh chứng phản hồi AI cuối cùng

## OrderPlacementResult.java

```java
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;

@Data
@Builder
@AllArgsConstructor
public class OrderPlacementResult {

    private Long orderId;

    private boolean success;

    private String message;
}
```

---

## OutOfStockException.java

```java
public class OutOfStockException extends RuntimeException {

    public OutOfStockException(String message) {
        super(message);
    }
}
```

---

## PaymentFailedException.java

```java
public class PaymentFailedException extends RuntimeException {

    public PaymentFailedException(String message) {
        super(message);
    }

    public PaymentFailedException(
            String message,
            Throwable cause) {
        super(message, cause);
    }
}
```

---

## OrderPlacementService.java

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
@Slf4j
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;

    private final PaymentGateway paymentGateway;

    private final OrderRepository orderRepository;

    @Transactional(
            rollbackFor = Exception.class)
    public OrderPlacementResult placeOrder(
            Order order) {

        validateOrder(order);

        log.info(
            "Start placing order for customer {}",
            order.getCustomerId());

        for (OrderItem item : order.getItems()) {

            Product product =
                    inventoryRepository
                    .findById(item.getProductId())
                    .orElseThrow(
                            () -> new OutOfStockException(
                                    "Product not found: "
                                    + item.getProductId()));

            if (product.getStock()
                    < item.getQuantity()) {

                log.error(
                    "Out of stock. Product={}, Stock={}, Requested={}",
                    product.getId(),
                    product.getStock(),
                    item.getQuantity());

                throw new OutOfStockException(
                        "Insufficient stock");
            }

            product.setStock(
                    product.getStock()
                            - item.getQuantity());

            inventoryRepository.save(product);

            log.info(
                    "Stock deducted for product {}",
                    product.getId());
        }

        try {

            log.info(
                "Calling payment gateway");

            paymentGateway.charge(
                    order.getCustomerId(),
                    order.getTotalAmount());

            log.info(
                "Payment successful");

        } catch (Exception ex) {

            log.error(
                    "Payment failed",
                    ex);

            throw new PaymentFailedException(
                    "Payment failed",
                    ex);
        }

        Order savedOrder =
                orderRepository.save(order);

        log.info(
                "Order saved successfully. Id={}",
                savedOrder.getId());

        return OrderPlacementResult
                .builder()
                .orderId(savedOrder.getId())
                .success(true)
                .message("Order placed successfully")
                .build();
    }

    private void validateOrder(
            Order order) {

        if (order == null) {
            throw new IllegalArgumentException(
                    "Order must not be null");
        }

        if (order.getItems() == null
                || order.getItems().isEmpty()) {

            throw new IllegalArgumentException(
                    "Order items must not be empty");
        }
    }
}
```

---

## OrderPlacementServiceTest.java

```java
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.*;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.MockitoAnnotations;

class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService service;

    @BeforeEach
    void setup() {
        MockitoAnnotations.openMocks(this);
    }

    @Test
    void shouldThrowExceptionWhenPaymentFails() {

        Product product = new Product();
        product.setId(1L);
        product.setStock(10);

        OrderItem item = new OrderItem();
        item.setProductId(1L);
        item.setQuantity(2);

        Order order = new Order();
        order.setCustomerId(100L);
        order.setTotalAmount(
                BigDecimal.valueOf(100000));
        order.setItems(List.of(item));

        when(inventoryRepository.findById(1L))
                .thenReturn(Optional.of(product));

        doThrow(
                new RuntimeException("Gateway Down"))
                .when(paymentGateway)
                .charge(anyLong(), any());

        assertThrows(
                PaymentFailedException.class,
                () -> service.placeOrder(order));

        verify(orderRepository, never())
                .save(any());

        verify(paymentGateway, times(1))
                .charge(anyLong(), any());
    }
}
```

---

# 4. Kết luận

Sau 3 vòng Refinement:

### Vòng 1

* Bổ sung kiểm tra dữ liệu đầu vào.
* Kiểm tra tồn kho.
* Xử lý lỗi thanh toán.

### Vòng 2

* Thêm @Transactional.
* Hỗ trợ rollback.
* Bổ sung Logging bằng @Slf4j.
* Áp dụng Lombok.

### Vòng 3

* Trả về OrderPlacementResult.
* Bổ sung Unit Test với Mockito.
* Kiểm thử kịch bản Payment Failure.
* Đạt tiêu chuẩn Production-ready.

Kết quả cuối cùng đáp ứng các yêu cầu về Robustness, Maintainability, Logging, Transaction Management và Testability của hệ thống doanh nghiệp.
