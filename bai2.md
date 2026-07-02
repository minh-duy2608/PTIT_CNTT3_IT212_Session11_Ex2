# Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

## 1. Phân tích lỗ hổng của Prompt cũ

Prompt cũ:
> "Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"

### Lỗ hổng
- **Không xác định vai trò (Role):** AI không biết cần trả lời dưới góc nhìn của Senior Java Developer, Business Analyst hay Technical Writer.
- **Mục tiêu chưa rõ ràng (Task):** Chỉ yêu cầu giải thích và thêm comment, không yêu cầu sinh Javadoc, ánh xạ biến hay giải thích nghiệp vụ.
- **Thiếu ngữ cảnh (Context):** Không nói đây là code của hệ thống E-commerce tính chiết khấu nên AI khó dùng đúng thuật ngữ nghiệp vụ.
- **Thiếu ràng buộc (Constraints):**
  - Không yêu cầu giữ nguyên logic.
  - Không yêu cầu ánh xạ biến:
    - b = 1 → Silver
    - b = 2 → Gold
    - c → Voucher Freeship
  - Không yêu cầu chuẩn Javadoc.
  - Không yêu cầu comment các đoạn logic phức tạp.
- **Không quy định định dạng đầu ra (Output Format):** AI có thể trả lời dài dòng, xen lẫn giải thích và code, gây khó sử dụng.

---

## 2. Prompt tối ưu

```text
Đóng vai Senior Java Developer kiêm Technical Lead có nhiều kinh nghiệm bảo trì hệ thống Java Enterprise.

Mục tiêu:
Phân tích đoạn mã Java dưới đây, giải thích chính xác logic nghiệp vụ và bổ sung đầy đủ tài liệu để phục vụ bảo trì hệ thống.

Ngữ cảnh:
Đây là hàm cD() của module tính chiết khấu trong hệ thống E-commerce. Mã nguồn được viết bởi developer cũ đã nghỉ việc. Các biến được đặt tên không có ý nghĩa nên cần ánh xạ sang nghiệp vụ của dự án.

Quy ước nghiệp vụ:
- b = 1 nghĩa là khách hàng Silver.
- b = 2 nghĩa là khách hàng Gold.
- c là voucher miễn phí vận chuyển (Voucher Freeship).

Ràng buộc:
- Không thay đổi logic xử lý.
- Giữ nguyên tên biến hiện có.
- Thêm Javadoc chuẩn cho class và method.
- Thêm comment inline cho các đoạn tính toán hoặc điều kiện phức tạp.
- Giải thích ngắn gọn ý nghĩa của từng biến.
- Nếu phát hiện logic chưa rõ thì ghi chú bằng TODO thay vì tự suy diễn.
- Không tự ý bổ sung chức năng mới.

Định dạng đầu ra:
1. Giải thích mục đích của hàm.
2. Bảng ánh xạ các biến sang nghiệp vụ.
3. Mã nguồn Java đã bổ sung đầy đủ Javadoc và comment.
4. Không giải thích thêm ngoài 3 phần trên.

Đây là đoạn code:

[ĐOẠN CODE]
```

---

## 3. Kết quả AI sinh ra (Ví dụ)

```java
/**
 * Tính toán giá trị đơn hàng sau khi áp dụng chính sách chiết khấu.
 *
 * <p>Quy tắc nghiệp vụ:
 * <ul>
 *     <li>b = 1: Khách hàng Silver.</li>
 *     <li>b = 2: Khách hàng Gold.</li>
 *     <li>c: Có sử dụng Voucher Freeship.</li>
 * </ul>
 *
 * @param a Tổng giá trị đơn hàng
 * @param b Loại khách hàng
 * @param c Có sử dụng voucher miễn phí vận chuyển
 * @return Giá trị cuối cùng sau khi áp dụng chiết khấu
 */
public static double cD(double a, int b, boolean c) {

    // Khởi tạo giá trị kết quả bằng tổng tiền ban đầu
    double r = a;

    // Khách hàng Silver được giảm 5%
    if (b == 1) {
        r = r * 0.95;
    }

    // Khách hàng Gold được giảm 10%
    else if (b == 2) {
        r = r * 0.90;
    }

    // Nếu có Voucher Freeship thì giảm thêm 30000 VNĐ
    if (c) {
        r -= 30000;
    }

    // TODO: Xác minh lại với BA nếu đơn hàng không được phép âm
    return r;
}
```

### Bảng ánh xạ biến

| Biến | Ý nghĩa nghiệp vụ |
|------|-------------------|
| a | Tổng giá trị đơn hàng |
| b | Loại khách hàng |
| b = 1 | Silver |
| b = 2 | Gold |
| c | Voucher Freeship |
| r | Giá trị đơn hàng sau khi áp dụng ưu đãi |

---

## 4. Kết luận

- Prompt mới đáp ứng đầy đủ **5 thành phần của Prompt**:
  - **Vai trò (Role):** Senior Java Developer kiêm Technical Lead.
  - **Mục tiêu (Task):** Phân tích logic, sinh Javadoc và comment.
  - **Ngữ cảnh (Context):** Module tính chiết khấu của hệ thống E-commerce.
  - **Ràng buộc (Constraints):** Giữ nguyên logic, ánh xạ biến, sinh Javadoc chuẩn, comment inline và dùng TODO khi chưa chắc chắn.
  - **Định dạng (Output Format):** Trả về theo đúng 3 phần yêu cầu, dễ đọc và phục vụ bảo trì.
- So với prompt cũ, prompt mới giúp AI hiểu đúng nghiệp vụ, giảm hallucination và tạo tài liệu mã nguồn chất lượng hơn.
