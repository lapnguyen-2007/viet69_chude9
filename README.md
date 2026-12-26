# 📝 Chương Trình Hỏi Đáp Trắc Nghiệm Tiếng Anh (Python)

Chào mừng bạn đến với dự án **Chương Trình Hỏi Đáp Trắc Nghiệm Tiếng Anh**! Đây là một ứng dụng dòng lệnh (CLI) đơn giản, trực quan được xây dựng bằng ngôn ngữ Python, giúp người dùng ôn luyện từ vựng tiếng Anh cơ bản thông qua 10 câu hỏi trắc nghiệm nhanh.

---

## ✨ Tính năng nổi bật

* **Giao diện tương tác thân thiện:** Hướng dẫn rõ ràng từ bước bắt đầu, chọn đáp án cho đến khi kết thúc.
* **Kiểm tra dữ liệu đầu vào (Input Validation):** Tự động phát hiện và yêu cầu người dùng nhập lại nếu lựa chọn không hợp lệ (chỉ chấp nhận `1`, `2` khi xác nhận và `1`, `2`, `3` khi chọn đáp án), giúp hạn chế sai sót trong quá trình làm bài.
* **Ngân hàng 10 câu hỏi đa dạng:** Gồm 2 phần chính:
  * **Câu 1 – 5:** Dịch từ vựng tiếng Việt sang tiếng Anh (chủ đề đời sống: *Gia đình, Giáo dục, Sức khỏe, Thể thao, Âm nhạc*).
  * **Câu 6 – 10:** Dịch từ vựng tiếng Anh sang tiếng Việt (chủ đề cảm xúc: *Bored, Tired, Confused, Nervous, Happy*).
* **Chấm điểm & Xếp loại tự động:**
  * `>= 8 điểm`: Đạt điểm cao.
  * `5 – 7 điểm`: Đạt điểm trung bình.
  * `< 5 điểm`: Cần cố gắng hơn.
* **Thống kê lỗi sai chi tiết:** Sau khi hoàn thành, chương trình sẽ liệt kê lại toàn bộ các câu trả lời sai kèm theo lựa chọn của người dùng và đáp án đúng để dễ dàng rút kinh nghiệm.
* **Hỗ trợ làm lại (Reset):** Cho phép người dùng chọn làm lại bài kiểm tra ngay lập tức mà không cần khởi động lại chương trình.

---

## 🛠️ Yêu cầu hệ thống

* **Python 3.10 trở lên** (bắt buộc để sử dụng cấu trúc `match ... case` trong chương trình).

---

## 🚀 Hướng dẫn cài đặt và chạy chương trình

1. Tải file `bai_lam.py` về máy tính của bạn.
2. Mở Terminal (hoặc Command Prompt / PowerShell) tại thư mục chứa file.
3. Chạy lệnh sau:
   ```bash
   python bai_lam.py
