# Tài liệu Input & Output các MCP Tools (`simplefinance-mcp` v2.0.0)

Tài liệu này mô tả chi tiết **Input Schema** và **Cấu trúc Output** của toàn bộ **31 MCP tools** được định nghĩa trong [`src/McpServer.php`](../src/McpServer.php).

---

## 0. Quy ước chung (JSON-RPC 2.0 & MCP)

* **Endpoint:** `POST https://financemcp.oa.io.vn/mcp.php?key=<USER_API_KEY>`
* **Request `tools/call`:**
  ```json
  {
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "<tool_name>",
      "arguments": {}
    }
  }
  ```
* **Response bọc ngoài (MCP standard):**
  * Thành công (`isError: false`): dữ liệu JSON của từng tool nằm dạng chuỗi (pretty-printed JSON) trong `result.content[0].text`.
  * Lỗi (`isError: true`): `result.content[0].text` chứa chuỗi `"Lỗi thực thi tool '<tool_name>': <chi tiết lỗi>"`.
* **Quy tắc `group_id` mặc định:**
  * Các tool liệt kê (`product_list`, `transaction_list`, `debt_summary`, `settlement_history_list`, `group_buy_list`) nếu bỏ trống `group_id` sẽ lấy **nhóm đầu tiên** trong `group_list` của user (sắp xếp theo nhóm mới nhất).
  * Các tool thao tác theo ID (`transaction_get`, `transaction_update`, `transaction_item_update`, `transaction_date_update`, `update_transaction_date`, `transaction_delete`, `transaction_complete`, `payment_qr_get`, `group_buy_get`, `group_buy_update`) nếu bỏ trống `group_id` sẽ tự nhận diện `group_id` từ bản ghi và kiểm tra quyền thành viên nhóm; nếu truyền tường minh `group_id` thì phải khớp với nhóm của bản ghi.

---

## 1. Quản lý Nhóm (`Groups`)

### 1.1. `group_list`
Lấy danh sách các nhóm chi tiêu mà người dùng hiện tại tham gia.
* **Input:** `{}` (không có tham số).
* **Output (JSON Array):**
  ```json
  [
    {
      "id": 2,
      "name": "CĐ Tin 3,4 Bách Khoa",
      "description": null,
      "owner_id": 1,
      "created_at": "2026-10-08 13:29:00",
      "display_name": "Nam",
      "role": "owner",
      "joined_at": "2026-10-08 13:29:00",
      "total_members": 1
    }
  ]
  ```

### 1.2. `group_create`
Tạo một nhóm chi tiêu mới cho người dùng hiện tại (yêu cầu xác thực API key).
* **Input:**
  | Trường | Kiểu | Bắt buộc | Mô tả |
  | :--- | :--- | :---: | :--- |
  | `name` | `string` | ✅ | Tên nhóm (VD: `Du Lịch Đà Lạt`) |
  | `description` | `string` | ❌ | Mô tả chi tiết nhóm |
* **Output (JSON Object):** Object nhóm vừa tạo (`id`, `name`, `description`, `owner_id`, `created_at`, ...).

---

## 2. Quản lý Thành viên (`Members`)

### 2.1. `member_create`
Thêm thành viên mới vào hệ thống chi tiêu.
* **Input:**
  | Trường | Kiểu | Bắt buộc | Mô tả |
  | :--- | :--- | :---: | :--- |
  | `name` | `string` | ✅ | Tên thành viên |
  | `phone` | `string` | ❌ | Số điện thoại |
  | `email` | `string` | ❌ | Email |
* **Output:** Object thành viên vừa tạo (`id`, `user_id`, `name`, `phone`, `email`, `created_at`).

### 2.2. `member_list`
Lấy danh sách tất cả các thành viên.
* **Input:** `{}` (không có tham số).
* **Output (JSON Array):**
  ```json
  [
    {
      "id": 1,
      "user_id": null,
      "name": "Nam",
      "phone": null,
      "email": "namth.pass@gmail.com",
      "created_at": "2026-09-29 15:08:15"
    }
  ]
  ```

### 2.3. `member_get`
Xem chi tiết thông tin một thành viên bằng ID.
* **Input:** `id` (`integer`, ✅).
* **Output:** Object thành viên tương ứng (hoặc báo lỗi nếu không tìm thấy).

### 2.4. `member_update`
Cập nhật thông tin thành viên.
* **Input:** `id` (`integer`, ✅), `name` (`string`, ❌), `phone` (`string`, ❌), `email` (`string`, ❌).
* **Output:** Object thành viên sau khi cập nhật.

### 2.5. `member_delete`
Xóa một thành viên khỏi hệ thống.
* **Input:** `id` (`integer`, ✅).
* **Output:**
  ```json
  {
    "success": true,
    "message": "Đã xóa thành viên #2."
  }
  ```

---

## 3. Danh mục Sản phẩm / Dịch vụ (`Products`)

### 3.1. `product_create`
Thêm sản phẩm hoặc dịch vụ vào danh mục của nhóm.
* **Input:**
  | Trường | Kiểu | Bắt buộc | Mô tả |
  | :--- | :--- | :---: | :--- |
  | `name` | `string` | ✅ | Tên sản phẩm/dịch vụ |
  | `default_price` | `number` | ❌ | Giá mặc định (`null` nếu giá không cố định) |
  | `description` | `string` | ❌ | Mô tả chi tiết |
  | `group_id` | `integer` | ❌ | ID nhóm |
* **Output:** Object sản phẩm vừa tạo (`id`, `group_id`, `place_id`, `name`, `default_price`, `description`, `created_at`).

### 3.2. `product_list`
Lấy danh sách sản phẩm/dịch vụ trong nhóm, hỗ trợ tự nhận diện quán/địa điểm.
* **Input:**
  | Trường | Kiểu | Bắt buộc | Mô tả |
  | :--- | :--- | :---: | :--- |
  | `group_id` | `integer` | ❌ | ID nhóm chi tiêu |
  | `place` | `string` | ❌ | Tên hoặc địa chỉ quán để tự nhận diện |
  | `place_id` | `integer` | ❌ | ID quán nếu đã biết |
  | `place_name` | `string` | ❌ | Tên quán |
  | `place_address` | `string` | ❌ | Địa chỉ/khu vực quán |
  | `name` | `string` | ❌ | Lọc theo tên sản phẩm |
* **Output (JSON Object):**
  ```json
  {
    "place_identified": null,
    "filter_mode": "by_place | group_fallback",
    "message": "Danh sách sản phẩm trong nhóm.",
    "total": 5,
    "products": [
      {
        "id": 1,
        "group_id": 1,
        "place_id": 2,
        "name": "Trà",
        "default_price": "30000.00",
        "description": null,
        "created_at": "..."
      }
    ]
  }
  ```

### 3.3. `product_get`
* **Input:** `id` (`integer`, ✅).
* **Output:** Object sản phẩm tương ứng.

### 3.4. `product_update`
* **Input:** `id` (`integer`, ✅), `name` (`string`, ❌), `default_price` (`number`, ❌), `description` (`string`, ❌).
* **Output:** Object sản phẩm sau khi cập nhật.

### 3.5. `product_delete`
* **Input:** `id` (`integer`, ✅).
* **Output:** `{"success": true, "message": "Đã xóa sản phẩm #<id>."}`.

---

## 4. Giao dịch Chi tiêu (`Transactions`)

### 4.1. `transaction_create`
Tạo giao dịch mới, tự động chia đều từng món cho `member_ids` và cập nhật công nợ (nếu `status = "completed"`).
* **Input:**
  | Trường | Kiểu | Bắt buộc | Mô tả |
  | :--- | :--- | :---: | :--- |
  | `title` | `string` | ✅ | Tiêu đề giao dịch |
  | `payer_id` | `integer` | ✅ | ID thành viên trả tiền hóa đơn |
  | `items` | `array<object>` | ✅ | Danh sách món (mỗi món bắt buộc có `member_ids: integer[]`; kèm `product_id` hoặc `product_name`, `price`, `quantity`, `note`, `place_name`, `place_address`) |
  | `group_id` | `integer` | ❌ | ID nhóm chi tiêu |
  | `place_name` | `string` | ❌ | Tên quán/địa điểm chung |
  | `place_address` | `string` | ❌ | Địa chỉ quán chung |
  | `status` | `string` | ❌ | `"completed"` (mặc định) hoặc `"draft"` |
  | `spent_at` | `string` | ❌ | Ngày/giờ phát sinh (`YYYY-MM-DD` hoặc `YYYY-MM-DD HH:mm:ss`) |
  | `note` | `string` | ❌ | Ghi chú |
* **Output (JSON Object):**
  ```json
  {
    "success": true,
    "message": "Đã tạo giao dịch #21 thành công...",
    "summary_text": "📋 CHI TIẾT CHIA TIỀN: ...",
    "split_summary": {
      "total_amount": 70000,
      "payer_id": 1,
      "payer_name": "Nam",
      "spent_at": "2026-06-23 09:25:12",
      "member_shares": [],
      "items_breakdown": [],
      "summary_text": "..."
    },
    "transaction": { "id": 21, "group_id": 1, "items": [] },
    "group_id": 1,
    "debts_updated": true
  }
  ```

### 4.2. `transaction_update`
Cập nhật toàn phần hoặc một phần giao dịch và tự động tính lại công nợ nếu liên quan trạng thái `completed`.
* **Input:** `id` (`integer`, ✅), cùng các trường tùy chọn: `title`, `payer_id`, `group_id`, `place_name`, `place_address`, `spent_at`, `status` (`draft|completed|cancelled`), `note`, `items` (thay thế danh sách món).
* **Output:**
  ```json
  {
    "success": true,
    "message": "Đã cập nhật giao dịch #<id> thành công...",
    "summary_text": "...",
    "split_summary": {},
    "transaction": {},
    "group_id": 1,
    "debts_recalculated": true
  }
  ```

### 4.3. `transaction_item_update`
Sửa nhanh đơn giá (`price`) hoặc số lượng (`quantity`) của 1 món trong giao dịch và tính lại công nợ.
* **Input:**
  | Trường | Kiểu | Bắt buộc | Mô tả |
  | :--- | :--- | :---: | :--- |
  | `transaction_id` | `integer` | ✅ | ID giao dịch |
  | `price` | `number` | ✅ | Đơn giá mới |
  | `item_id` | `integer` | ❌ | ID dòng món (tùy chọn nếu truyền `product_name` hoặc `product_id`) |
  | `product_name` | `string` | ❌ | Tên món để tự tìm |
  | `product_id` | `integer` | ❌ | ID sản phẩm của món |
  | `quantity` | `integer` | ❌ | Số lượng mới |
  | `group_id` | `integer` | ❌ | ID nhóm |
* **Output:** Giống `transaction_update` (`success`, `message`, `summary_text`, `split_summary`, `transaction`, `group_id`, `debts_recalculated`).

### 4.4. `transaction_date_update` *(và alias `update_transaction_date`)*
Chỉ cập nhật ngày phát sinh thực tế (`spent_at`) của giao dịch, giữ nguyên món và công nợ.
* **Input:**
  | Trường | Kiểu | Bắt buộc | Mô tả |
  | :--- | :--- | :---: | :--- |
  | `id` / `transaction_id` | `integer` | ✅ | ID giao dịch |
  | `spent_at` / `date` | `string` | ✅ | Ngày mới (`YYYY-MM-DD` hoặc `YYYY-MM-DD HH:mm:ss`) |
  | `group_id` | `integer` | ❌ | ID nhóm |
* **Output:**
  ```json
  {
    "success": true,
    "message": "Đã cập nhật ngày phát sinh chi tiêu của giao dịch #21 thành ngày 28/09/2026.",
    "spent_at": "2026-09-28 00:00:00",
    "summary_text": "...",
    "split_summary": {},
    "transaction": {},
    "group_id": 1
  }
  ```

### 4.5. `transaction_delete`
Xóa giao dịch và tự tính lại công nợ nếu giao dịch đang ở trạng thái `completed`.
* **Input:** `id` (`integer`, ✅), `group_id` (`integer`, ❌).
* **Output:**
  ```json
  {
    "success": true,
    "group_id": 1,
    "debts_recalculated": true,
    "message": "Đã xóa giao dịch #21 và tự động điều chỉnh lại toàn bộ bảng công nợ."
  }
  ```

### 4.6. `transaction_list`
* **Input:** `group_id` (`integer`, ❌), `status` (`draft|completed|cancelled`, ❌), `limit` (`integer`, mặc định `50`), `offset` (`integer`, mặc định `0`).
* **Output:** Mảng các object giao dịch trong nhóm (sắp xếp theo ngày/ID).

### 4.7. `transaction_get`
* **Input:** `id` (`integer`, ✅).
* **Output:** Object chi tiết giao dịch kèm thêm `split_summary` và `summary_text`.

### 4.8. `transaction_complete`
Chuyển giao dịch `draft` sang `completed` và cộng vào công nợ nhóm.
* **Input:** `id` (`integer`, ✅).
* **Output:**
  ```json
  {
    "transaction": {},
    "message": "Đã hoàn thành giao dịch #<id> và cập nhật bảng công nợ tự động."
  }
  ```

---

## 5. Công nợ & Thanh toán VietQR (`Debts & Settlements`)

### 5.1. `debt_summary`
Xem bảng tổng kết công nợ ròng (`amount > 0`, đã tự cấn trừ 2 chiều) trong nhóm.
* **Input:** `group_id` (`integer`, ❌), `member_id` (`integer`, ❌ — lọc các khoản mà thành viên này là người nợ hoặc chủ nợ).
* **Output (JSON Array):**
  ```json
  [
    {
      "id": 32,
      "group_id": 1,
      "debtor_id": 2,
      "creditor_id": 1,
      "amount": "338500.00",
      "debt_token": "b0f89f549939e3b297db34ff4ab5c44c",
      "payment_notified_at": null,
      "updated_at": "2026-10-03 21:00:41",
      "debtor_name": "Trung",
      "debtor_phone": null,
      "creditor_name": "Nam",
      "creditor_phone": null,
      "bank_bin": "970407",
      "bank_name": "Techcombank",
      "bank_account_no": "4841471986",
      "bank_account_name": "TRAN HAI NAM",
      "pay_url": "https://financemcp.oa.io.vn/pay.php?token=b0f89f549939e3b297db34ff4ab5c44c",
      "qr_image_url": "https://img.vietqr.io/image/970407-4841471986-compact2.png?amount=338500&addInfo=Trung+tra+Nam&accountName=TRAN+HAI+NAM"
    }
  ]
  ```

### 5.2. `debt_settle`
Gạch nợ khi con nợ đã thanh toán cho chủ nợ.
* **Input:** `debtor_id` (`integer`, ✅), `creditor_id` (`integer`, ✅), `amount` (`number`, ✅), `group_id` (`integer`, ❌), `note` (`string`, ❌).
* **Output (JSON Object):**
  ```json
  {
    "settlement": {
      "id": 1,
      "group_id": 1,
      "debtor_id": 2,
      "creditor_id": 1,
      "amount": "150000.00",
      "note": "Chuyển khoản Techcombank",
      "settled_at": "2026-12-01 10:00:00"
    },
    "previous_debt": 338500,
    "amount_paid": 150000,
    "remaining_debt": 188500
  }
  ```

### 5.3. `settlement_history_list`
* **Input:** `group_id` (`integer`, ❌), `member_id` (`integer`, ❌), `limit` (`integer`, mặc định `50`), `offset` (`integer`, mặc định `0`).
* **Output:** Mảng các bản ghi lịch sử thanh toán (`id`, `group_id`, `debtor_id`, `creditor_id`, `amount`, `note`, `settled_at`, ...).

### 5.4. `debt_recalculate_all`
Tính lại toàn bộ công nợ từ đầu cho 1 nhóm dựa trên các giao dịch `completed` và lịch sử gạch nợ.
* **Input:** `group_id` (`integer`, ❌).
* **Output:**
  ```json
  {
    "message": "Đã tính toán lại toàn bộ công nợ cho nhóm #1 thành công.",
    "group_id": 1,
    "debts": []
  }
  ```

### 5.5. `payment_qr_get`
Tạo thông tin chuyển khoản VietQR và link thanh toán trực tuyến.
* **Input (tất cả tùy chọn tùy cách tra cứu):**
  | Trường | Kiểu | Mô tả |
  | :--- | :--- | :--- |
  | `debt_id` | `integer` | ID khoản nợ |
  | `debt_token` | `string` | Token công khai của khoản nợ |
  | `creditor_id` | `integer` | ID người nhận tiền |
  | `debtor_id` | `integer` | ID người chuyển tiền |
  | `amount` | `number` | Số tiền (mặc định lấy theo khoản nợ nếu có) |
  | `memo` | `string` | Nội dung chuyển khoản |
  | `bank_bin`, `bank_account_no`, `bank_account_name` | `string` | Ghi đè thông tin ngân hàng nhận nếu muốn chỉ định |
  | `group_id` | `integer` | ID nhóm (tùy chọn) |
* **Output (JSON Object):**
  ```json
  {
    "success": true,
    "qr_image_url": "https://img.vietqr.io/image/...",
    "pay_url": "https://financemcp.oa.io.vn/pay.php?token=...",
    "amount": 338500,
    "memo": "Trung tra Nam",
    "bank_info": {
      "bank_bin": "970407",
      "bank_name": "Techcombank (Ngân hàng TMCP Kỹ Thương Việt Nam)",
      "bank_account_no": "4841471986",
      "bank_account_name": "TRAN HAI NAM"
    },
    "debtor_name": "Trung",
    "creditor_name": "Nam",
    "summary_text": "💳 THÔNG TIN THANH TOÁN VIETQR\n..."
  }
  ```

---

## 6. Sự kiện Mua chung (`Group Buy Events`)

### 6.1. `group_buy_list`
* **Input:** `group_id` (`integer`, ❌).
* **Output:** Mảng các sự kiện mua chung trong nhóm (`id`, `group_id`, `creator_id`, `title`, `description`, `image_url`, `public_token`, `deadline`, `status`, ...).

### 6.2. `group_buy_create`
* **Input:**
  | Trường | Kiểu | Bắt buộc | Mô tả |
  | :--- | :--- | :---: | :--- |
  | `title` | `string` | ✅ | Tên sự kiện |
  | `items` | `array<object>` | ✅ | Mảng `[{name?, option_name, price}]` (`option_name` và `price` bắt buộc) |
  | `description` | `string` | ❌ | Mô tả |
  | `image_url` | `string` | ❌ | Link ảnh |
  | `deadline` | `string` | ❌ | Hạn chót `YYYY-MM-DD HH:MM:SS` |
  | `group_id` | `integer` | ❌ | ID nhóm |
* **Output:**
  ```json
  {
    "success": true,
    "message": "Đã tạo sự kiện mua chung '...' thành công!",
    "event": {},
    "public_token": "..."
  }
  ```

### 6.3. `group_buy_get`
* **Input:** `token` (`string`, ưu tiên) hoặc `event_id` (`integer`).
* **Output:** Object chi tiết sự kiện, kèm thêm 2 trường:
  * `registrations`: danh sách đơn đăng ký.
  * `breakdown`: thống kê số lượng & doanh thu từng món/size.

### 6.4. `group_buy_update`
* **Input:** `event_id` (`integer`, ✅), `title` (`string`, ❌), `description` (`string`, ❌), `image_url` (`string`, ❌), `deadline` (`string`, ❌).
* **Output:**
  ```json
  {
    "success": true,
    "message": "Đã cập nhật sự kiện #1 thành công!",
    "event": {}
  }
  ```

### 6.5. `group_buy_register`
Đăng ký tham gia sự kiện mua chung và nhận mã VietQR thanh toán tức thì.
* **Input:**
  | Trường | Kiểu | Bắt buộc | Mô tả |
  | :--- | :--- | :---: | :--- |
  | `token` | `string` | ✅ | Public token của sự kiện |
  | `participant_name` | `string` | ✅ | Họ tên người đặt |
  | `items` | `array<object>` | ✅ | Mảng `[{item_id: integer, quantity: integer}]` |
  | `participant_phone` | `string` | ❌ | SĐT hoặc Zalo |
  | `note` | `string` | ❌ | Ghi chú |
* **Output (JSON Object):** *(Lưu ý: `bank_info` không có `bank_name`, và link QR dùng key `qr_url`)*
  ```json
  {
    "success": true,
    "registration_id": 12,
    "reg_token": "abc123...",
    "participant_name": "Nguyễn Văn A",
    "participant_phone": "0912345678",
    "total_amount": 300000,
    "order_lines": [
      {
        "item_id": 1,
        "item_name": "Áo Polo",
        "option_name": "Size M",
        "price": 150000,
        "quantity": 2,
        "subtotal": 300000
      }
    ],
    "event_title": "Áo Phông Đồng Phục",
    "bank_info": {
      "bank_bin": "970407",
      "bank_account_no": "4841471986",
      "bank_account_name": "TRAN HAI NAM"
    },
    "qr_url": "https://img.vietqr.io/image/...",
    "qr_memo": "Nguyen Van A ..."
  }
  ```
