# Đánh giá Voice Agent

## 1. Retrieval offline

Chạy `voice-agent eval` với `knowledge/faq.md`, `eval/questions.json` và `KB_MIN_SCORE=0.2`: **22/22 (100%)** trên bộ câu hỏi hiện tại, gồm 18 câu trong phạm vi và 4 câu ngoài phạm vi. Đây là bộ kiểm tra do người phát triển tạo cùng knowledge base, không phải bộ độc lập và không đo STT, LLM hay TTS. Kết quả sẽ cần chạy lại nếu sửa tài liệu hoặc ngưỡng.

## 2. Video được cung cấp

Video dài khoảng 87,7 giây, có track âm thanh. Phân tích hình ảnh ghi nhận các tình huống sau; chưa kiểm chứng audio, tài liệu dùng ở phiên quay hoặc sự tương ứng của video với code hiện tại.

| Thời điểm gần đúng | Quan sát trên màn hình | Giới hạn |
| --- | --- | --- |
| 20–30 giây | Hỏi điều kiện tốt nghiệp; bot trả lời có 130 tín chỉ và IELTS 5.5. | Chưa có tài liệu trường/chương trình để xác nhận hai con số; không coi là quy định chung. |
| 40–50 giây | Hỏi giá vàng và bot từ chối vì ngoài phạm vi học vụ. | Là quan sát một tình huống trong video, chưa phải đánh giá đủ bộ câu hỏi. |
| Khoảng 60 giây | Giao diện sự kiện hiển thị `botInterrupted` sau khi người dùng bắt đầu nói. | Chưa kiểm tra hành vi ngắt lời của source trong repo hiện tại. |

## 3. Đánh giá end-to-end và tuning

**CHƯA ĐO với phiên bản repo hiện tại:** chưa có transcript giọng nói của 22 câu trong `logs/` và chưa có log latency cho ba cấu hình. Vì vậy chưa thể báo số câu đúng, số lần từ chối đúng, tỷ lệ bịa, lỗi STT hay latency trung bình. Video riêng lẻ không thay thế kiểm thử đầy đủ.

Để hoàn thành: cấu hình provider trong `.env`, chạy voice agent, hỏi toàn bộ tập câu bằng giọng nói và lưu transcript trên máy; đối chiếu từng câu với FAQ. Với tuning, chạy ít nhất ba cấu hình trên cùng ≥ 5 câu, đo từ lúc ngừng nói đến âm thanh đầu tiên và ghi kết quả vào `ARCHITECTURE.md`. Ẩn thông tin cá nhân trước khi đưa trích đoạn transcript vào báo cáo; không commit audio hoặc key.

## 4. Rủi ro và bước tiếp theo

1. **Lệch dữ liệu demo:** video có số tín chỉ và chuẩn ngoại ngữ cụ thể; FAQ trong repo chỉ nêu điều kiện chung từ văn bản Bộ. Cần nguồn chính thức của trường và xác nhận source đã dùng để quay.
2. **Nhầm truy xuất:** tìm kiếm từ khóa có thể trùng từ với câu ngoài phạm vi; bổ sung câu khó, thử ngưỡng và kiểm tra trường hợp từ chối sai trên bộ test độc lập.
3. **Nhận dạng / ngắt lời:** chưa có số đo tiếng Việt, môi trường ồn hay 401/429/timeout; cần thử bằng micro thật và ghi bằng chứng thay vì suy đoán.
