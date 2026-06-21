# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp và tối ưu - Iterative Prompting)

## Đáp án: **Phương án C**

## Phân tích — Phương án C đúng tư duy Iterative Prompting

Phương án C thực hiện chính xác quy trình 3 bước của Iterative Prompting (Lesson 4):

1. **Đánh giá (Analyze Output):** Đọc code AI trả về, nhận ra vòng lặp chạy từ 2 đến n-1 quá chậm với số lớn — đây là bước phân tích kết quả.
2. **Nhận diện lỗi:** Xác định cụ thể điểm chưa tối ưu — thuật toán có độ phức tạp O(n) trong khi có thể giảm xuống O(√n).
3. **Tinh chỉnh (Refine & Prompt Again):** Phản hồi trực tiếp trong cùng phiên chat, chỉ rõ yêu cầu: sửa vòng lặp chỉ chạy đến `Math.sqrt(n)`.

Việc giữ nguyên phiên chat cũ là yếu tố then chốt — AI giữ được ngữ cảnh (Context) từ lượt trước, hiểu đoạn code nào đang được nói đến, từ đó sửa chính xác mà không phải sinh lại từ đầu.

## Nhược điểm Phương án A

Phương án A bỏ cuộc và tự viết lại bằng tay — hoàn toàn đi ngược tư duy Iterative Prompting. Kỹ thuật Prompt lặp thừa nhận rằng sự hoàn hảo ngay lần đầu rất hiếm. Thay vì bỏ cuộc, kỹ sư cần phản hồi để AI sửa. Tự viết tay cũng lãng phí thời gian khi chỉ cần 1 câu phản hồi ngắn là AI có thể tối ưu ngay.

## Nhược điểm Phương án B

Phương án B mở phiên chat mới và dán lại prompt cũ — sai lầm nghiêm trọng nhất. Khi mở chat mới, AI mất toàn bộ ngữ cảnh của cuộc hội thoại trước (đoạn code đã sinh, lỗi đã được chỉ ra). Việc chỉ đổi chữ hoa/thường không thay đổi nội dung yêu cầu, nên AI sẽ trả về kết quả gần như y hệt lần đầu. Đây là hành vi "hy vọng máy tự hiểu" mà Lesson 4 đã cảnh báo là không hiệu quả.
