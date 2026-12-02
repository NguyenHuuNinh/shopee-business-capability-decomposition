# Phân rã Shopee theo Khả năng Kinh doanh (Business Capability)

## 1. Cách tiếp cận Top-down
Phân rã theo **Business Capability** (khả năng kinh doanh) bắt đầu từ bức tranh nghiệp vụ tổng thể của nền tảng thương mại điện tử, sau đó chia thành các nhóm năng lực độc lập. Mỗi module/service sở hữu một ranh giới nghiệp vụ rõ ràng, giảm chồng chéo chức năng và giúp từng nhóm phát triển, mở rộng độc lập.

---

## 2. Các Module (Service) chính theo Khả năng Kinh doanh

1. **Identity & Account Service (Quản lý Tài khoản & Xác thực):**
   * *Trách nhiệm:* Đăng ký, đăng nhập, xác thực/phân quyền người dùng (người mua, người bán, quản trị), quản lý hồ sơ cá nhân và sổ địa chỉ. Không xử lý giỏ hàng hay thanh toán.
2. **Catalog & Product Service (Quản lý Danh mục & Sản phẩm):**
   * *Trách nhiệm:* Quản lý thông tin sản phẩm, biến thể (màu sắc, kích thước), danh mục ngành hàng, thương hiệu và nội dung niêm yết của người bán. Không quản lý tồn kho biến động theo đơn hay giá khuyến mãi chiến dịch.
3. **Inventory Service (Quản lý Tồn kho):**
   * *Trách nhiệm:* Theo dõi số lượng hàng khả dụng, giữ chỗ (reserve) tồn kho khi đặt hàng, hoàn kho khi hủy đơn và đồng bộ số lượng tồn theo từng kho/điểm bán.
4. **Search & Discovery Service (Tìm kiếm & Khám phá sản phẩm):**
   * *Trách nhiệm:* Chỉ mục hóa dữ liệu sản phẩm để tìm kiếm từ khóa, lọc theo thuộc tính/ngành hàng, gợi ý sản phẩm liên quan và xếp hạng kết quả hiển thị.
5. **Cart & Promotion Service (Giỏ hàng & Khuyến mãi/Voucher):**
   * *Trách nhiệm:* Quản lý giỏ hàng của người mua, kiểm tra điều kiện áp dụng mã giảm giá/voucher/chương trình khuyến mãi và tính toán tạm tính trước khi chốt đơn.
6. **Order Management Service (Quản lý Đơn hàng):**
   * *Trách nhiệm:* Khởi tạo và quản lý vòng đời đơn hàng (chờ xác nhận, đang xử lý, hoàn tất, hủy/trả hàng), lưu trữ lịch sử trạng thái và điều phối luồng nghiệp vụ đơn hàng.
7. **Payment Service (Thanh toán & Đối soát):**
   * *Trách nhiệm:* Xử lý giao dịch thanh toán (ví điện tử, thẻ, COD, chuyển khoản), hoàn tiền, ghi nhận trạng thái giao dịch và đối soát dòng tiền. Không tự ý đổi trạng thái giao hàng hay tồn kho.
8. **Shipping & Logistics Service (Vận chuyển & Giao nhận):**
   * *Trách nhiệm:* Tạo vận đơn, kết nối đơn vị vận chuyển, tính phí/thời gian giao dự kiến và cập nhật hành trình giao nhận tới tay người mua.

---

## 3. Đảm bảo không chồng chéo chức năng
* **Tách biệt dữ liệu và trách nhiệm:** Ví dụ, *Catalog* định nghĩa sản phẩm, *Inventory* quản lý số lượng tồn kho, *Order* quản lý vòng đời đơn hàng, còn *Payment* chịu trách nhiệm tiền bạc và giao dịch thanh toán.
* **Giao tiếp qua ranh giới rõ ràng:** Các service phối hợp với nhau thông qua API hoặc sự kiện nghiệp vụ (domain events) thay vì đọc/ghi trực tiếp vào bảng cơ sở dữ liệu của nhau.
