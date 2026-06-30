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

```text
# Business Rules

## BR-01: Kiểm tra sự tồn tại của sản phẩm
Hệ thống chỉ cho phép thêm sản phẩm vào giỏ hàng nếu sản phẩm tồn tại trong cơ sở dữ liệu. Nếu không tồn tại, hệ thống trả về lỗi "Product not found".

## BR-02: Kiểm tra số lượng hợp lệ
Giá trị quantity phải là số nguyên dương lớn hơn 0. Nếu quantity nhỏ hơn hoặc bằng 0 hoặc là số âm, hệ thống từ chối yêu cầu và trả về thông báo lỗi.

## BR-03: Kiểm tra tồn kho
Số lượng sản phẩm yêu cầu thêm không được vượt quá số lượng tồn kho hiện có. Nếu vượt quá, hệ thống từ chối thao tác và thông báo số lượng tồn kho khả dụng.

## BR-04: Kiểm tra tổng số lượng trong giỏ hàng
Nếu sản phẩm đã tồn tại trong giỏ hàng, tổng số lượng sau khi cộng thêm không được lớn hơn số lượng tồn kho. Nếu vượt quá giới hạn, hệ thống không cập nhật giỏ hàng và trả về thông báo phù hợp.

## BR-05: Không cho phép lưu dữ liệu không hợp lệ
Chỉ thực hiện lưu hoặc cập nhật CartItem khi tất cả các điều kiện kiểm tra đều hợp lệ. Nếu có bất kỳ lỗi nào, dữ liệu trong giỏ hàng phải được giữ nguyên.

## BR-06: Đảm bảo tính nhất quán dữ liệu
Mọi thao tác thêm sản phẩm vào giỏ hàng phải đảm bảo dữ liệu giữa giỏ hàng và tồn kho luôn nhất quán, tránh trường hợp người dùng đặt số lượng vượt quá khả năng cung cấp.

## BR-07: Ghi nhận lỗi xử lý
Các trường hợp thêm sản phẩm không hợp lệ cần được ghi log để hỗ trợ theo dõi, kiểm tra và xử lý các sự cố phát sinh trong hệ thống.
```
