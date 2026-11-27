# [Tên Lớp]_IT103_Session01_Ex07

## Khung 1: Ghi chú (Phép tính chi tiết)

### Bước 1: Tính tiền đơn đặt lại (lúc 14:00)

1. **Tiền món thực tế sau khi loại 1 ly Trà đá hết hàng:**
   * 2 phần Cơm gà (giá mới): $2 \times 48.000\text{đ} = 96.000\text{đ}$
   * 1 ly Nước cam (giá không đổi): $1 \times 20.000\text{đ} = 20.000\text{đ}$
   * 1 ly Trà đá (tạm hết hàng): $0\text{đ}$
   * **Tổng tiền món:** $96.000\text{đ} + 20.000\text{đ} = 116.000\text{đ}$

2. **Điều kiện giảm phí giao hàng và phí giao hàng thực tế:**
   * Thời điểm đặt: **14:00** (giờ thường, không phụ phí cao điểm) $\rightarrow$ Phí giao hàng tiêu chuẩn là **$22.000\text{đ}$**.
   * Tiền món là **$116.000\text{đ} \ge 100.000\text{đ}$** $\rightarrow$ Đạt điều kiện **giảm $15.000\text{đ}$ phí giao hàng**.
   * Phí giao hàng sau ưu đãi: $22.000\text{đ} - 15.000\text{đ} = 7.000\text{đ}$.

3. **Tổng thanh toán cuối cùng:**
   $$\text{Tổng thanh toán} = 116.000\text{đ} + 22.000\text{đ} - 15.000\text{đ} = 123.000\text{đ}$$

---

## Khung 2: Bài làm (User Flow & Wireframe)

### Bước 2: User Flow ngắn (6 ô, 1 hình thoi)

* **Ô 1 [Oval - Bắt đầu]:** Tại *Lịch sử đơn hàng*, bấm nút **Đặt lại đơn**.
* **Ô 2 [Hình chữ nhật]:** Hệ thống kiểm tra tồn kho và cập nhật giá hiện tại.
* **Ô 3 [Hình thoi - Điều kiện]:** **Món còn hàng?**
  * **Nhánh `Hết` $\rightarrow$ Ô 4 [Hình chữ nhật]:** Loại *Trà đá* khỏi giỏ và tạo thông báo gỡ món.
  * **Nhánh `Còn` $\rightarrow$ Ô 5 [Hình chữ nhật]:** Giữ món trong giỏ và cập nhật giá mới (*Cơm gà*: 45.000đ $\rightarrow$ 48.000đ).
* **Ô 6 [Hình chữ nhật]:** Màn hình **Xem lại giỏ** (điểm hội tụ của cả hai nhánh).

```text
[Oval: Bấm "Đặt lại đơn" ở Lịch sử đơn hàng]
                     │
                     ▼
  [Hình chữ nhật: Hệ thống kiểm tra món & giá]
                     │
                     ▼
          <Hình thoi: Món còn hàng?>
            /                    \
      (Nhánh Hết)            (Nhánh Còn)
          /                        \
         ▼                          ▼
[HCN: Loại Trà đá &        [HCN: Giữ món & cập nhật
  tạo thông báo]             giá mới Cơm gà]
          \                        /
           \                      /
            ▼                    ▼
     [Hình chữ nhật: Màn hình Xem lại giỏ]
```

### Bước 3: Wireframe màn hình "Xem lại giỏ" (Đen - Trắng - Xám)

* **Áp dụng Heuristic #1 (Hiển thị trạng thái hệ thống):** Thông báo rõ món bị gỡ ngay đầu trang và đối chiếu giá cũ gạch ngang cạnh giá mới.
* **Áp dụng Heuristic #10 (Trợ giúp và tài liệu):** Nêu rõ điều kiện giảm phí giao hàng và bóc tách đầy đủ từng khoản trước khi thanh toán.

```text
+-------------------------------------------------------+
|  [<]  Xem lại giỏ hàng                                |
+-------------------------------------------------------+
|  [!] Trà đá đã hết hàng và được gỡ khỏi giỏ.          |
+-------------------------------------------------------+
|  DANH SÁCH MÓN ĐÃ CHỌN                                |
|                                                       |
|  [Ảnh]  Cơm gà (x2)                                   |
|         45.000đ (gạch ngang) -> 48.000đ / phần        |
|         Thành tiền: 96.000đ                           |
|  ---------------------------------------------------  |
|  [Ảnh]  Nước cam (x1)                                 |
|         20.000đ / ly                                  |
|         Thành tiền: 20.000đ                           |
+-------------------------------------------------------+
|  CHI TIẾT THANH TOÁN                                  |
|  Tiền món (3 món)                         116.000đ    |
|  Phí giao hàng (14:00 - Giờ thường)        22.000đ    |
|  Giảm phí giao hàng (Đơn từ 100.000đ)     -15.000đ    |
|  ---------------------------------------------------  |
|  TỔNG THANH TOÁN                          123.000đ    |
+-------------------------------------------------------+
|                                                       |
|  +-------------------------------------------------+  |
|  |            Đặt đơn • 123.000đ                   |  |
|  +-------------------------------------------------+  |
|      (Chiều cao nút >= 48dp, nền đen/xám đậm)         |
+-------------------------------------------------------+
```

---

## Thông tin nộp bài

* **Tên bài / khung FigJam:** `[Tên Lớp]_IT103_Session01_Ex07`
* **Link FigJam (quyền xem công khai):** `[Dán 01 link FigJam tại đây]`