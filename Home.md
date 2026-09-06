Welcome to the AI-auto-generate-video wiki!

Chia sẻ với mọi người Github repo tạo short videos tin tức cực kì đẹp dựa trên hyperframes của mình. Hiện đã có hơn 300 sao, link mình để phần comment 
AI CODING TEMPLATE VIDEO — GÕ 1 LỆNH, RA VIDEO 9:16 TỪ BÀI VIẾT, KHÔNG CẦN DỰNG TAY
Nếu bạn làm content trên TikTok/Shorts/Reels mà cứ mất cả tiếng đồng hồ để dựng video từ một bài báo — cắt ghép, đọc giọng, canh phụ đề — repo này của AI Coding đáng thử. Chỉ cần đưa một URL hoặc file .txt, Claude Code sẽ tự lấy nội dung, viết kịch bản, và cả pipeline tự render ra video hoàn chỉnh.
Tính năng nổi bật:
• Tách bạch rõ ràng: AI chỉ lo nội dung (viết script + chọn template), phần dựng hình do code xử lý tất định — cùng một script.json luôn ra đúng một video, không đoán mò
• Pipeline 8 bước tự động: validate script, tạo phụ đề, TTS từng cảnh bằng OmniVoice, mix hiệu ứng âm thanh, render từng template qua HyperFrames, rồi ghép và mux thành video cuối
• Xuất sẵn 3 file dùng ngay: video.mp4 (1080×1920 có giọng + SFX), voice.mp3 để kéo vào CapCut, script.txt để auto-caption
• Thư viện 11 template HTML có sẵn: hook mở đầu, list, so sánh, thống kê, outro thương hiệu — chỉ cần đổi nội dung chữ, template lo hết phần thiết kế
• Idempotent: xoá đúng file TTS hoặc clip của 1 cảnh là re-run chỉ render lại đúng cảnh đó, không phải làm lại từ đầu
Phù hợp cho:
🎬 Người làm content ngắn (TikTok/Shorts/Reels) muốn tự động hoá từ bài viết ra video, không cần dựng tay
👨‍💻 Dev dùng Claude Code muốn thấy ví dụ thực tế về tách AI content khỏi code production tất định
📰 Kênh tin tức/công nghệ cần ra video đều đặn mỗi ngày từ nguồn bài viết có sẵn