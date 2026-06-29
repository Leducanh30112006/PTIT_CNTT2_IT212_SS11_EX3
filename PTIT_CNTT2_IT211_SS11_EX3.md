# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

## 1. Giải thích

Prompt **"Tìm lỗi và sửa code giúp tôi"** không cung cấp luật nghiệp vụ nên AI không biết điều kiện đúng là **>= 500000**. Vì vậy AI chỉ tối ưu cú pháp (refactor if-else) mà có thể bỏ qua lỗi logic.

---

## 2. Prompt nâng cao

```text
[Role]
Đóng vai Senior Java Developer.

[Context]
Business Rule: Đơn hàng từ 500.000 VNĐ trở lên (>= 500000) sẽ được miễn phí vận chuyển.

[Task]
- Kiểm tra xem code có đúng Business Rule hay không.
- Chỉ ra lỗi nếu sử dụng sai toán tử.
- Refactor hàm theo chuẩn Clean Code.
- Loại bỏ if-else không cần thiết nhưng vẫn giữ đúng nghiệp vụ.

[Format]
Giải thích ngắn gọn lỗi và trả về mã Java sau khi Refactor.
```

---

## 3. Kết quả Refactor

```java
public boolean isFreeShip(Order order) {
    // Đơn hàng từ 500.000 VNĐ trở lên được miễn phí vận chuyển
    return order.getTotalAmount() >= 500000;
}
```