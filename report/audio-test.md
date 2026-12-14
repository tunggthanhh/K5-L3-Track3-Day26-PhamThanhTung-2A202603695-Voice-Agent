# Kiểm thử audio STT

- Nguồn: video demo của người nộp trong thư mục Downloads (file không được commit).
- Đoạn kiểm thử: khoảng 00:20–00:32.
- Model: `gpt-4o-transcribe`, ngôn ngữ `vi`.
- Kết quả: request STT thành công.

Transcript nhận được:

> Để tốt nghiệp đại học, bạn cần tích lũy đủ 130 tín chỉ và đạt chứng chỉ ngoại ngữ IELTS từ 5.5 trở lên, bạn có cần hỗ trợ thêm thông tin.

Đây là kiểm thử STT offline trên audio trích từ video, không phải transcript của một phiên WebRTC mới. Các con số trong transcript cần được đối chiếu với quy định chính thức của trường trước khi dùng làm câu trả lời của agent. Audio, API key và log runtime vẫn bị loại khỏi Git.
