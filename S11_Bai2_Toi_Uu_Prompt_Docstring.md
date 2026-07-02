# Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic (Session 11)

## Phần 1: Phân tích lỗ hổng của prompt thô sơ

Prompt cũ — "Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]" — có các lỗ hổng:

- **Thiếu Vai trò:** Không định vị AI là chuyên gia (Senior Dev/BA), nên giải thích ở mức phổ thông, không sát nghiệp vụ.
- **Thiếu Ngữ cảnh nghiệp vụ:** Không cho biết b=1 là Silver, b=2 là Gold, c là voucher freeship → AI không thể map biến vô nghĩa sang ý nghĩa thật, chỉ mô tả chung chung "biến b được kiểm tra...".
- **Thiếu Ràng buộc:** Không yêu cầu chuẩn Javadoc, không yêu cầu comment inline cho dòng phức tạp → kết quả tùy hứng.
- **Thiếu Định dạng:** Không nói rõ đầu ra là code có Javadoc + comment → AI dễ trả về văn xuôi lẫn lộn.
- **Hệ quả:** Kết quả chung chung, không dùng được cho bảo trì, không giảm được rủi ro regression.

## Phần 2: Prompt tối ưu (đủ 5 thành phần)

```text
# VAI TRÒ:
Bạn là Senior Java Developer chuyên bảo trì hệ thống legacy, giỏi dịch ngược (reverse-engineer) code cũ thành tài liệu rõ ràng.

# MỤC TIÊU:
Giải thích chính xác nghiệp vụ của hàm cD (tính chiết khấu), sau đó sinh lại code có Javadoc chuẩn và comment inline để đội ngũ hiện tại tự tin chỉnh sửa mà không gây regression.

# NGỮ CẢNH:
Hàm được viết bởi một dev đã nghỉ việc, biến đặt tên vô nghĩa. Ánh xạ nghiệp vụ đã biết:
- b = 1 → khách hàng hạng Silver.
- b = 2 → khách hàng hạng Gold.
- c → có áp dụng voucher freeship hay không.
- a → giá trị đơn hàng gốc (order amount).
Dự án là hệ thống e-commerce TechShop.

# RÀNG BUỘC:
- Bắt buộc map các biến vô nghĩa (a, b, c) sang tên/ý nghĩa nghiệp vụ ở trên trong phần giải thích.
- Sinh Javadoc chuẩn cho hàm (mô tả, @param cho từng tham số, @return).
- Thêm comment inline cho các dòng logic phức tạp (điều kiện phân hạng, tính chiết khấu, áp voucher).
- Không đổi logic gốc, chỉ thêm tài liệu/chú thích; giữ nguyên hành vi.

# ĐỊNH DẠNG:
Trả về một code block Java duy nhất chứa hàm đã có Javadoc + comment inline. Phía trên code, ghi ngắn gọn phần giải thích nghiệp vụ bằng bullet.
```

## Phần 3: Kết quả AI sinh ra (code có Javadoc & comment)

```java
/**
 * Tính số tiền chiết khấu cho đơn hàng dựa trên hạng thành viên và voucher freeship.
 *
 * Ánh xạ nghiệp vụ (từ code legacy):
 *  - a: giá trị đơn hàng gốc (order amount).
 *  - b: hạng thành viên (1 = Silver, 2 = Gold).
 *  - c: cờ áp dụng voucher freeship (true = có freeship).
 *
 * @param a Giá trị đơn hàng gốc (VND).
 * @param b Hạng thành viên: 1 = Silver, 2 = Gold.
 * @param c true nếu đơn được áp voucher freeship.
 * @return Số tiền khách phải trả sau chiết khấu.
 */
public double cD(double a, int b, boolean c) {
    double discount = 0.0;

    // Phân hạng thành viên để xác định tỷ lệ chiết khấu
    if (b == 1) {
        // Silver: giảm 5%
        discount = a * 0.05;
    } else if (b == 2) {
        // Gold: giảm 10%
        discount = a * 0.10;
    }

    // Giá sau khi trừ chiết khấu theo hạng
    double finalPrice = a - discount;

    // Nếu có voucher freeship, trừ thêm phí ship cố định 30.000 VND
    if (c) {
        finalPrice = finalPrice - 30000;
    }

    // Không cho tổng tiền âm
    return Math.max(finalPrice, 0);
}
```

> Lưu ý: Đề yêu cầu chạy thử prompt với AI thật rồi dán kết quả. Vì đề không cho code gốc cụ thể của hàm cD, phần code trên là bản tái dựng hợp lý theo mô tả nghiệp vụ — nên chạy lại với đoạn code thật để kết quả khớp chính xác.
