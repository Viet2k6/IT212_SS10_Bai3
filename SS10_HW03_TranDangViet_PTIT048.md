# Bài 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống

## 1. Prompt thiết kế cho Antigravity

```text
# Vai trò (Role)
Act as a Senior System Analyst có kinh nghiệm phân tích mã nguồn Java Spring Boot và xây dựng tài liệu SRS theo chuẩn IEEE.

# Mục tiêu (Objective)
Phân tích module Cart của dự án Guai-api từ mã nguồn đã được Antigravity index. Xác định các lỗ hổng logic trong chức năng thêm sản phẩm vào giỏ hàng và xây dựng danh sách Business Rules để cập nhật tài liệu SRS, giúp đội ngũ phát triển triển khai bản vá.

# Ngữ cảnh (Context)
Hệ thống đã index toàn bộ mã nguồn của dự án. Chức năng cần phân tích là phương thức addToCart() trong CartService.java. Chức năng này cho phép người dùng thêm sản phẩm vào giỏ hàng và cập nhật số lượng nếu sản phẩm đã tồn tại.

# Ràng buộc (Constraints)
- Phân tích logic hiện tại của phương thức addToCart().
- Chỉ rõ các lỗ hổng trong xử lý dữ liệu.
- Đặc biệt kiểm tra các trường hợp:
  - quantity nhỏ hơn hoặc bằng 0.
  - quantity có giá trị âm.
  - quantity vượt quá số lượng tồn kho (Inventory).
  - Tổng số lượng sau khi cộng vào giỏ vượt quá tồn kho.
  - Sản phẩm không tồn tại.
- Đề xuất các quy tắc nghiệp vụ để khắc phục các lỗ hổng trên.
- Các Business Rules phải rõ ràng, có thể sử dụng trực tiếp trong tài liệu SRS và làm căn cứ cho lập trình viên triển khai.

# Định dạng (Format)
Xuất kết quả bằng Markdown gồm:
1. Logic Issues Found
2. Business Rules
3. Expected Validation Flow
```

---

## 2. Business Rules do AI trả về

# Tài Liệu Đặc Tả & Phân Tích Logic: Module Cart (Guai-api)

**Vai trò thực hiện:** Senior System Analyst
**Đối tượng phân tích:** Phương thức `addToCart()` trong `CartService.java`

---

## 1. Logic Issues Found (Các Lỗ Hổng Logic Phát Hiện)

Dựa trên quá trình phân tích mã nguồn hàm `addToCart()`, hệ thống đang thiếu hụt nghiêm trọng các khâu kiểm duyệt (validation) dữ liệu trước khi thay đổi trạng thái giỏ hàng. Cụ thể:

1. **Thiếu kiểm tra tính hợp lệ của số lượng đầu vào (Quantity Validation):**
   - Mã nguồn hiện tại chấp nhận các giá trị `quantity <= 0` hoặc giá trị âm.
   - **Hậu quả:** Kẻ gian có thể truyền `quantity = -5` để giảm số lượng sản phẩm trái phép, phá vỡ tính toàn vẹn dữ liệu đơn hàng hoặc làm âm tổng tiền giỏ hàng (Bug gian lận thanh toán).
2. **Bỏ qua xác thực trạng thái sản phẩm (Product Status/Existence Check):**
   - Không kiểm tra xem `productId` truyền lên có thực sự tồn tại trong Database hay không, hoặc sản phẩm có đang ở trạng thái ngừng kinh doanh (`Inactive`/`Out of Stock`) hay không.
   - **Hậu quả:** Người dùng có thể mua được các sản phẩm đã bị xóa hoặc ngưng bán.
3. **Không kiểm tra số lượng tồn kho (Inventory Constraint):**
   - Không so sánh `quantity` yêu cầu với số lượng tồn kho (stock) hiện tại của sản phẩm.
   - **Hậu quả:** Hệ thống cho phép khách hàng đặt số lượng vượt xa khả năng cung ứng của kho hàng.
4. **Lỗ hổng cộng dồn số lượng vượt tồn kho (Cumulative Quantity Overflow):**
   - Khi sản phẩm đã tồn tại trong giỏ, thuật toán cộng dồn (ví dụ: `item.getQuantity() + quantity`) được thực thi mà không có sự đối chiếu lại với kho.
   - **Hậu quả:** Kho chỉ còn 5 sản phẩm. Khách đã thêm 3 cái vào giỏ trước đó, sau đó tiếp tục gọi API thêm 4 cái nữa. Tổng trong giỏ là 7 > 5 (tồn kho) nhưng hệ thống vẫn chấp nhận ghi nhận.

---

## 2. Business Rules (Quy Tắc Nghiệp Vụ)

Bảng quy tắc dưới đây được thiết kế theo chuẩn SRS để đội ngũ phát triển (Dev) làm căn cứ triển khai bản vá lỗi cho `CartService.java`:

| Mã Quy Tắc      | Điều kiện kiểm tra (Conditions)                                                                                         | Hành động của hệ thống (System Actions)                     | Thông báo lỗi trả về (Error Message)                                                            |
| :-------------- | :---------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------- | :---------------------------------------------------------------------------------------------- |
| **BR-CART-001** | Số lượng truyền vào (`quantity`) bắt buộc phải là số nguyên dương (`> 0`).                                              | Bắn ngoại lệ `IllegalArgumentException` / Hủy thao tác ghi. | _"Số lượng sản phẩm yêu cầu không hợp lệ. Vui lòng chọn số lượng lớn hơn 0."_                   |
| **BR-CART-002** | Sản phẩm truy vấn được từ `productId` phải tồn tại trong DB và có trạng thái hoạt động (`status == ACTIVE`).            | Bắn ngoại lệ `ResourceNotFoundException` / Hủy thao tác.    | _"Sản phẩm không tồn tại hoặc đã ngừng kinh doanh."_                                            |
| **BR-CART-003** | Số lượng thêm mới (`quantity`) phải nhỏ hơn hoặc bằng số tồn kho hiện tại (`product.getStock()`).                       | Bắn ngoại lệ `OutOfStockException`.                         | _"Không đủ hàng. Sản phẩm này chỉ còn tối đa {stock} cái trong kho."_                           |
| **BR-CART-004** | Tổng số lượng cộng dồn: `(Số lượng đang có trong giỏ + quantity)` **<=** `product.getStock()`.                          | Bắn ngoại lệ `OutOfStockException` chặn lưu thay đổi.       | _"Giỏ hàng của bạn đã có {current_qty} sản phẩm. Kho chỉ còn {stock} cái, không thể thêm nữa."_ |
| **BR-CART-005** | _(Quy tắc bổ sung)_ Giới hạn số lượng mua tối đa cho mỗi mã sản phẩm trên một user là `MAX_ITEMS_PER_PRODUCT` (vd: 50). | Bắn ngoại lệ giới hạn mua hàng chống gian lận/đầu cơ.       | _"Bạn chỉ được phép mua tối đa 50 sản phẩm loại này trong một đơn hàng."_                       |

---

## 3. Expected Validation Flow (Luồng Kiểm Tra Hợp Lệ Đề Xuất)

Để giải quyết triệt để các lỗ hổng trên, cấu trúc logic của phương thức `addToCart()` cần được refactor lại theo luồng các bước tuần tự (Fail-fast validation) như sau:

**Bước 1: Kiểm tra tính hợp lệ của Request**

- Kiểm tra `quantity > 0` (Áp dụng **BR-CART-001**).
- Nếu sai: Return Error 400 Bad Request.

**Bước 2: Lấy và xác thực thông tin Sản phẩm (Product)**

- Query DB lấy `Product` theo `productId`.
- Kiểm tra `Product` có tồn tại và trạng thái là `ACTIVE` (Áp dụng **BR-CART-002**).
- Nếu sai: Return Error 404/400.

**Bước 3: Xác định số lượng hiện tại trong giỏ**

- Khởi tạo biến `currentCartQty = 0`.
- Query DB lấy thông tin `Cart` của User hiện tại.
- Tìm `CartItem` tương ứng với `productId` trong `Cart`. Nếu tồn tại, cập nhật `currentCartQty = cartItem.getQuantity()`.

**Bước 4: Kiểm tra ràng buộc Tồn kho (Inventory Validation)**

- Tính toán tổng số lượng dự kiến: `totalRequestedQty = currentCartQty + quantity`.
- So sánh `totalRequestedQty` với `product.getStock()` (Áp dụng **BR-CART-003** & **BR-CART-004**).
- Nếu `totalRequestedQty > product.getStock()`: Return Error 409 Conflict hoặc 400 Bad Request kèm thông báo số lượng tồn kho còn lại.

**Bước 5: Xử lý lưu trữ (Persist Data)**

- Nếu `CartItem` đã tồn tại: Gọi `cartItem.setQuantity(totalRequestedQty)`.
- Nếu `CartItem` chưa tồn tại: Tạo mới `CartItem` với `quantity`.
- Lưu `CartItem` (và cập nhật tổng tiền `Cart` nếu cần) xuống Database.
- Trả về HTTP 200 OK cùng dữ liệu giỏ hàng mới nhất cho Client.
