# Kiến trúc Voice Agent

## 1. Phạm vi

Trợ lý trả lời tiếng Việt về quy chế đào tạo đại học, dựa trên `knowledge/faq.md`. Bộ dữ liệu trong repo tóm tắt Thông tư 56/2026/TT-BGDĐT, không phải quy định riêng của một trường. Điều 27 có quy định chuyển tiếp; người học cần kiểm tra khóa tuyển sinh và quy chế cơ sở đào tạo. Những yêu cầu như 130 tín chỉ hoặc IELTS 5.5 xuất hiện trong video **chưa được xác minh** cho một trường/chương trình cụ thể và không được xem là quy định chung.

```text
Mic → SmallWebRTC → STT → VAD / user aggregator → LLM ↔ search_knowledge → TTS → loa
                                                              ↓
                                        knowledge/faq.md; logs/transcript-<session>.jsonl
```

Luồng là thiết kế trong `src/voice_agent/bot.py`; việc liên kết bản code này với phiên quay video chưa có bằng chứng.

## 2. Cấu hình mẫu của repo

| Thành phần | Giá trị trong `.env.example` | Mục đích / giới hạn |
| --- | --- | --- |
| STT | OpenAI `gpt-4o-transcribe` | Chuyển âm thanh thành văn bản; hỗ trợ cấu hình Deepgram. |
| LLM | OpenAI `gpt-4.1-mini`, temperature 0.3, max tokens 300 | Chọn dùng một provider và gọi tool tra cứu; đây là cấu hình mẫu, không chứng minh cấu hình trong video. |
| TTS | OpenAI `gpt-realtime-2.1-mini`, voice `marin`, speed 1.0 | Tạo giọng; hỗ trợ chọn Cartesia với voice ID và key riêng. |
| VAD / lượt | Silero, `VAD_STOP_SECS=0.2`, confidence 0.7, `ALLOW_INTERRUPTIONS=true` | Nhận diện lượt và cho phép ngắt lời; cần kiểm chứng trên phiên thực tế. |
| Knowledge | `knowledge/faq.md`, 18 mục, `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Tra cứu từ khóa, nguồn Bộ GD&ĐT ghi trong file; không bao gồm quy định riêng từng trường. |

## 3. Grounding và an toàn

`src/voice_agent/prompts.py` yêu cầu LLM gọi `search_knowledge` trước câu hỏi kiến thức, chỉ dùng nội dung tool, từ chối khi `found=false` và hỏi lại khi mơ hồ. `src/voice_agent/knowledge.py` chuẩn hóa chữ và tìm theo từ khóa; cách này vẫn có thể trả nhầm khi câu ngoài phạm vi có từ trùng. Đây là yêu cầu trong prompt, không đảm bảo tuyệt đối mô hình luôn tuân thủ; cần kiểm thử phiên thật và đối chiếu tài liệu. Transcript có thể chứa nội dung người dùng: không commit audio, key, hoặc thông tin cá nhân.

## 4. Thí nghiệm tuning

**CHƯA ĐO:** repo chưa có log thực nghiệm để so ≥ 3 cấu hình trên cùng ít nhất 5 câu. Bảng dưới là kế hoạch, không phải kết quả.

| Cấu hình dự kiến | VAD_STOP_SECS | Latency trung bình | Cắt lời | Đúng / tổng |
| --- | --- | --- | --- | --- |
| Baseline | 0.2 | Chưa đo | Chưa đo | Chưa đo |
| A | 0.6 | Chưa đo | Chưa đo | Chưa đo |
| B | 1.0 | Chưa đo | Chưa đo | Chưa đo |

Giữ các tham số khác cố định, hỏi cùng bộ câu và đo từ lúc người dùng ngừng nói đến âm thanh đầu tiên. Chưa đủ dữ liệu để kết luận cấu hình tối ưu.

## 5. Failure policy

| Tình huống | Hành vi dự kiến | Bằng chứng |
| --- | --- | --- |
| Ngoài tài liệu | Tool trả `found=false`; prompt yêu cầu từ chối | Đã kiểm thử retrieval offline; phiên voice với KB hiện tại chưa đo. |
| Câu mơ hồ / nghe không rõ | Hỏi lại ngắn gọn theo prompt | Chưa đo end-to-end. |
| Ngắt lời | Cho phép theo cấu hình và dừng lượt bot | Video có sự kiện `botInterrupted`; chưa chứng minh video dùng source hiện tại. |
| Provider lỗi | Không khẳng định hành vi khôi phục; kiểm tra log và cấu hình, không công bố key | Chưa đo 401/429/timeout. |
| Im lặng lâu | Không khẳng định timeout hoặc hành vi cụ thể | Chưa đo. |

## 6. Tái lập

Tạo Python 3.11–3.14 virtualenv, cài `python -m pip install -e ".[dev]"`, sao chép `.env.example` thành `.env` và tự cấu hình key. Chạy `voice-agent eval` để đánh giá retrieval offline; chạy `voice-agent run` và mở `http://localhost:7860/client` để thử giọng nói. Không commit `.env` hay file âm thanh. Không có số đo phần cứng/mạng của phiên video để kết luận latency.
