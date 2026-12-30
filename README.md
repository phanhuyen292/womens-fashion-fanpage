# Women's Fashion Fanpage

Skill hỗ trợ chủ shop thời trang nữ (váy đầm, áo kiểu, sơ mi, chân váy, quần, blazer, set bộ, đồ mặc nhà...) xây dựng và vận hành nội dung Fanpage Facebook từ ảnh sản phẩm thật.

## Các chức năng chính

- Phân loại ảnh theo mẫu, SKU, màu sắc và phân biệt rõ bán lẻ hay bán nguyên set; tách bạch dữ kiện chủ shop xác nhận với đặc điểm quan sát từ ảnh.
- Lên chiến lược, trụ cột nội dung và lịch đăng 7, 14 hoặc 30 ngày.
- Soạn hook, caption sạch, CTA, kịch bản Reel và Story theo đúng giọng thương hiệu, không phóng đại công dụng hay body shaming.
- Tạo/chỉnh visual dựa trên ảnh trang phục thật, giữ nguyên phom dáng, màu sắc, cổ áo, tay áo, họa tiết và chi tiết thiết kế.
- Xây dựng FAQ (giá lẻ/set, tư vấn size theo chiều cao – cân nặng – số đo, chất vải/lớp lót, ship/đổi size), mẫu phản hồi bình luận và luồng tư vấn Messenger.
- Chuẩn bị quy trình kiểm duyệt, lịch vận hành theo ca trực và khung đo lường KPI.

## Cấu trúc skill

| Tệp | Nội dung |
| --- | --- |
| `SKILL.md` | Hướng dẫn chính và nguyên tắc vận hành |
| `references/content-playbook.md` | Chiến lược nội dung, ma trận funnel, hook, lịch bài và mẫu output |
| `references/visual-workflow.md` | Quy trình tạo/chỉnh hình ảnh bảo toàn mẫu trang phục thật |
| `references/operations-playbook.md` | Lịch vận hành chi tiết, FAQ, mẫu trả lời bình luận và luồng Messenger |
| `agents/openai.yaml` | Cấu hình hiển thị skill |
| `assets/icon.svg` | Biểu tượng skill |

## Cách sử dụng theo từng nền tảng AI

- **MausBot / OpenMausBot / Codex / Claude Code / Manus:** Nạp nguyên thư mục skill hoặc nhập trực tiếp từ đường dẫn kho GitHub (tự động nhận đủ `SKILL.md` và thư mục `references/`).
- **Claude.ai (Projects) / ChatGPT (Custom GPT):** Tải lên `SKILL.md` cùng 3 tệp trong `references/` để đủ toàn bộ bảng mẫu. Lưu ý: nếu tài khoản chưa có công cụ tạo ảnh (như Claude web bản thường), skill sẽ tự chuyển sang chế độ trả **ảnh gốc đề xuất + prompt ảnh chuẩn** ở trạng thái `CHỜ TẠO ẢNH (THIẾU CÔNG CỤ)`.
- **Mẹo chạy mượt lần đầu:** Bắt đầu với 1–3 mẫu trang phục thật và gói **7 ngày (5 bài chính + 2 ngày Story/đo lường)** trước khi mở rộng sang 14 hoặc 30 ngày.

### Quy trình 4 bước

1. Nạp skill vào nền tảng AI đang dùng.
2. Tải ảnh trang phục thật và thông tin shop đã xác nhận (tên mẫu, bán lẻ/nguyên set, giá, bảng size/thông số, chất liệu, chính sách nếu có).
3. Mô tả mục tiêu, số ngày và loại nội dung cần tạo.
4. Kiểm duyệt nội dung và đối chiếu từng ảnh với sản phẩm gốc trước khi đăng.

Ví dụ yêu cầu:

> Dựa trên ảnh trang phục mình tải lên, tạo tuyến nội dung Fanpage 7 ngày (5 bài chính + 2 ngày Story/đo lường) cho shop thời trang nữ gồm lịch đăng, caption sạch, CTA, 1 ảnh hoàn chỉnh riêng cho từng bài giữ đúng mẫu thật và bộ mẫu trả lời khách hàng.

## Lưu ý

Skill này mặc định soạn bản nháp. Việc đăng Facebook, gửi Messenger, đặt lịch hoặc bật phản hồi tự động cần kết nối nền tảng có quyền phù hợp và sự phê duyệt của chủ shop. Repository không chứa ảnh sản phẩm cá nhân, thông tin đăng nhập, token hoặc dữ liệu khách hàng.

Không tự suy diễn giá, size, thông số vừa vặn, chất liệu, độ co giãn, lớp lót, tồn kho hoặc chính sách bán hàng từ hình ảnh.
