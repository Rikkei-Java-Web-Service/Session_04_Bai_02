# Giải Quyết Tranh Luận: Tạo Đơn Hàng Mới

**Người đúng:** Đồng nghiệp B (Dùng `POST`).

**Lý do chính:**
1. **POST** dùng để tạo tài nguyên mới khi Server là người quyết định ID (`orderId` được sinh tự động).
2. **PUT** dùng để cập nhật hoặc tạo mới tài nguyên khi Client đã biết trước ID cụ thể (Client quyết định ID).
3. **Tính Idempotent:** `POST` không an toàn lặp lại (gửi 2 lần tạo ra 2 đơn hàng khác nhau - đúng với logic mua hàng). `PUT` thì an toàn lặp lại (gửi nhiều lần vẫn chỉ cho ra 1 kết quả duy nhất).

**Kết luận:** Đặt hàng sinh ID tự động phải dùng **`POST /api/v1/orders`**.
