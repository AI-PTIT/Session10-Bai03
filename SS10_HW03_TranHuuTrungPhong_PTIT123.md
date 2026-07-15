## BÀI 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống

### 1. Phân tích lỗ hổng logic nghiệp vụ của đoạn mã thô (CartService.java)
Đoạn mã xử lý luồng thêm sản phẩm vào giỏ hàng chứa 3 lỗ hổng nghiệp vụ nghiêm trọng có thể làm sai lệch dữ liệu kho và phá vỡ trải nghiệm người dùng:
*   **Thiếu kiểm tra số lượng tồn kho (Inventory Check Violation):** Hệ thống tăng số lượng sản phẩm `item.setQuantity(...)` mà hoàn toàn không đối chiếu với số lượng tồn kho thực tế của sản phẩm (`product.getAvailableStock()`). Lỗi này dẫn đến việc khách hàng có thể đặt mua số lượng vượt quá khả năng cung ứng của rạp/kho hàng.
*   **Thiếu kiểm tra giới hạn số lượng đầu vào (Negative/Zero Quantity Trap):** Hàm không kiểm tra giá trị của biến số lượng nhập vào `quantity`. Nếu Client cố tình truyền lên giá trị âm (`quantity <= 0`), hệ thống sẽ vô tình trừ bớt số lượng sản phẩm trong giỏ hàng hiện tại hoặc tạo ra một bản ghi giỏ hàng lỗi với số lượng âm.
*   **Rủi ro tranh chấp tài nguyên (Concurrency Race Condition):** Hàm không được bọc trong `@Transactional`. Khi có hàng trăm luồng đồng thời chọn mua sản phẩm, phép toán cộng dồn số lượng `item.getQuantity() + quantity` sẽ xảy ra tình trạng ghi đè dữ liệu cũ (Lost Update Exception).

---

### 2. Nội dung Prompt cải tiến tài liệu đặc tả SRS hệ thống
> **Prompt:** "Hãy đóng vai trò là một System Analyst kiêm Chuyên gia bảo mật mã nguồn. Tôi có đoạn code xử lý nghiệp vụ thêm vào giỏ hàng `CartService.java` gặp lỗi thiếu kiểm soát logic biên như sau:
> 
> ```java
> @Service
> public class CartService {
>     @Autowired
>     private CartRepository cartRepository;
>     @Autowired
>     private ProductRepository productRepository;
> 
>     public void addToCart(Long userId, Long productId, int quantity) {
>         Product product = productRepository.findById(productId)
>             .orElseThrow(() -> new ResourceNotFoundException("Product not found"));
>         
>         CartItem item = cartRepository.findByUserIdAndProductId(userId, productId);
>         if (item != null) {
>             item.setQuantity(item.getQuantity() + quantity);
>         } else {
>             item = new CartItem(userId, productId, quantity);
>         }
>         cartRepository.save(item);
>     }
> }
> ```
> 
> Hãy viết lại một bản đặc tả tài liệu yêu cầu chức năng hoàn chỉnh (SRS Format) cho tính năng `Add to Cart` này. Bản đặc tả phải bổ sung chặt chẽ phần **Business Rules** và **Exceptions handling** để xử lý triệt để: (1) Số lượng yêu cầu nhỏ hơn hoặc bằng 0, (2) Số lượng tổng trong giỏ vượt quá hàng tồn kho khả dụng."

---

### 3. Tài liệu đặc tả chức năng SRS do AI sinh ra dựa trên mã nguồn mới

```markdown
# ĐẶC TẢ YÊU CẦU CHỨC NĂNG (SRS FR SPECIFICATION)
## CHỨC NĂNG: THÊM SẢN PHẨM VÀO GIỎ HÀNG (ADD TO CART)

### 1. Mô tả chức năng
Cho phép người dùng hệ thống (Khách hàng) lưu vết các sản phẩm hoặc dịch vụ muốn mua vào giỏ hàng cá nhân trước khi tiến hành thanh toán đơn hàng.

### 2. Quy tắc nghiệp vụ bắt buộc (Business Rules)
*   **BR-1 (Định lượng đầu vào):** Số lượng thêm mới (`quantity`) tại mỗi thao tác bắt buộc phải là số nguyên dương lớn hơn 0 ($quantity > 0$).
*   **BR-2 (Giới hạn kho):** Tổng số lượng của sản phẩm đó sau khi được cộng dồn trong giỏ hàng (`current_cart_quantity + requested_quantity`) tuyệt đối không được vượt quá số lượng tồn kho khả dụng thực tế của hệ thống (`available_stock`).
*   **BR-3 (Tính nhất quán toàn vẹn):** Thao tác kiểm tra kho, tính toán số lượng và lưu trữ dữ liệu giỏ hàng phải được thực thi trong cùng một Transaction để tránh lỗi tranh chấp dữ liệu (Race Condition).

### 3. Luồng xử lý chính (Main Flow)
*   **Bước 1:** Khách hàng bấm chọn sản phẩm và số lượng từ giao diện, Client gửi Request tới API Endpoint `/api/v1/cart/add`.
*   **Bước 2:** Hệ thống kiểm tra thực thể sản phẩm trong kho. Nếu sản phẩm tồn tại, trích xuất thông tin tồn kho khả dụng.
*   **Bước 3:** Hệ thống kiểm tra xem sản phẩm này đã có trong giỏ hàng của người dùng chưa.
    *   *Trường hợp đã có:* Hệ thống lấy số lượng cũ cộng với số lượng mới yêu cầu.
    *   *Trường hợp chưa có:* Hệ thống coi số lượng cũ bằng 0 và lấy số lượng mới yêu cầu làm tổng số lượng.
*   **Bước 4:** Hệ thống đối chiếu tổng số lượng với số lượng kho. Nếu thỏa mãn, cập nhật/tạo mới bản ghi `CartItem` và lưu xuống Cơ sở dữ liệu. Trả về mã HTTP 200 OK.

### 4. Đặc tả xử lý ngoại lệ (Exceptions Handling)

| Mã ngoại lệ | Tình huống kích hoạt biên | Logic xử lý của hệ thống | Mã phản hồi & JSON đầu ra |
| :--- | :--- | :--- | :--- |
| **EX-01** | Số lượng truyền lên nhỏ hơn hoặc bằng 0 (`quantity <= 0`). | Hệ thống lập tức ngắt tiến trình xử lý, không truy vấn Database để giảm tải hệ thống. | **HTTP 400 Bad Request**<br><br>`{`<br>`  "error": "INVALID_QUANTITY",`<br>`  "message": "Số lượng sản phẩm thêm vào giỏ hàng phải lớn hơn 0."`<br>`}` |
| **EX-02** | Không tìm thấy mã sản phẩm trong hệ thống Database. | Hệ thống ném ra lỗi thực thể không tồn tại và ghi vết log cảnh báo hệ thống. | **HTTP 404 Not Found**<br><br>`{`<br>`  "error": "PRODUCT_NOT_FOUND",`<br>`  "message": "Sản phẩm yêu cầu không tồn tại trên hệ thống."`<br>`}` |
| **EX-03** | Tổng số lượng sản phẩm trong giỏ sau khi cộng dồn vượt quá số lượng tồn kho thực tế. | Hệ thống chặn thao tác ghi dữ liệu, giữ nguyên giỏ hàng cũ và thông báo số lượng tồn kho tối đa còn lại cho khách hàng. | **HTTP 409 Conflict**<br><br>`{`<br>`  "error": "INSUFFICIENT_STOCK",`<br>`  "message": "Không thể thêm. Số lượng trong giỏ đạt giới hạn tồn kho khả dụng.",`<br>`  "available_stock": 5`<br>`}` |


### PHẢN HỒI TỪ ANTIGRAVITY: PHÂN TÍCH CART_SERVICE & ĐẶC TẢ BUSINESS RULES

#### A. Các lỗ hổng logic & Rủi ro hệ thống phát hiện
Qua rà soát mã nguồn phương thức `addToCart` trong lớp `CartService`, hệ thống đang gặp phải 3 lỗ hổng logic chí mạng sau:
1. **Bẫy dữ liệu đầu vào (Negative/Zero Quantity Trap):** Hàm hoàn toàn bỏ qua việc kiểm tra giá trị tham số `quantity`. Nếu Client hoặc kẻ tấn công cố tình truyền lên giá trị âm hoặc bằng 0 (`quantity <= 0`), hệ thống vẫn thực hiện phép toán cộng dồn, dẫn đến việc giỏ hàng bị trừ bớt số lượng một cách vô lý hoặc tạo ra các dòng item lỗi.
2. **Vi phạm giới hạn tồn kho (Inventory Over-ordering):** Hệ thống tăng số lượng sản phẩm trong giỏ (`item.getQuantity() + quantity`) mà không hề đối chiếu với số lượng tồn kho thực tế hiện tại của sản phẩm từ `ProductRepository`. Điều này dẫn đến việc người dùng có thể đặt mua vô tội vạ vượt quá số lượng hàng khả dụng trong kho.
3. **Tranh chấp dữ liệu giao dịch (Concurrency Race Condition):** Phương thức không được chú thích dịch vụ transactional (`@Transactional`). Khi có nhiều luồng đồng thời từ một hoặc nhiều phiên làm việc cùng thêm một sản phẩm, việc đọc và ghi đè số lượng cũ sẽ gây ra hiện tượng mất dữ liệu cập nhật (Lost Update Exception).

---

#### B. Danh sách Quy tắc nghiệp vụ (Business Rules) theo chuẩn SRS

Để bộ phận Developer có căn cứ thực hiện bản vá logic triệt để, hệ thống áp đặt bộ quy tắc nghiệp vụ (Business Rules) bắt buộc sau đây:

*   **BR_CART_001 (Tính hợp lệ của số lượng đầu vào):** 
    *   *Nội dung:* Số lượng sản phẩm yêu cầu thêm mới (`quantity`) tại mỗi lượt thao tác bắt buộc phải là số nguyên dương lớn hơn số 0 ($quantity > 0$).
    *   *Xử lý lỗi:* Nếu dữ liệu đầu vào $\le 0$, hệ thống lập tức từ chối xử lý, ngắt tiến trình và trả về lỗi `HTTP 400 Bad Request` kèm thông báo `"Số lượng sản phẩm thêm vào giỏ hàng không hợp lệ"`.

*   **BR_CART_002 (Kiểm soát giới hạn tồn kho khả dụng):**
    *   *Nội dung:* Tổng số lượng tích lũy của một mặt hàng cụ thể trong giỏ hàng sau khi cộng dồn (`Current_In_Cart_Quantity + Requested_Quantity`) tuyệt đối không được vượt quá số lượng hàng tồn kho khả dụng hiện thực của sản phẩm đó tại thời điểm thực hiện (`Product.getAvailableStock()`).
    *   *Xử lý lỗi:* Nếu tổng số lượng vượt ngưỡng cho phép, hệ thống phải chặn đứng thao tác lưu xuống, bảo lưu giỏ hàng cũ và trả về lỗi `HTTP 409 Conflict` kèm thông báo `"Số lượng yêu cầu vượt quá giới hạn tồn kho khả dụng"`.

*   **BR_CART_003 (Đảm bảo an toàn luồng và cô lập giao dịch):**
    *   *Nội dung:* Toàn bộ chuỗi thao tác bao gồm: Kiểm tra sự tồn tại của sản phẩm -> Kiểm tra tính hợp lệ số lượng đầu vào -> Truy vấn số lượng giỏ hiện tại -> Đối chiếu số lượng kho -> Cập nhật/Lưu trữ dữ liệu giỏ hàng bắt buộc phải được bọc trong một Giao dịch cơ sở dữ liệu duy nhất (`@Transactional`).
    *   *Mục tiêu:* Đảm bảo tính nhất quán dữ liệu (ACID), ngăn chặn triệt để tình trạng Race Condition ghi đè dữ liệu sai lệch khi phát sinh các yêu cầu đồng thời (Concurrent Requests).