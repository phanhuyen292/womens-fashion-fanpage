# Visual workflow: bảo toàn mẫu trang phục thật

## Chọn cách làm

1. Xác định ảnh nguồn (`IMG-xx`/tên file), loại ảnh gốc (treo móc, trải sàn flat lay, ma-nơ-canh, hay mẫu thật mặc), mẫu/màu, mục tiêu và số bài. Mặc định mỗi bài/tuyến bài từ ảnh phải có ít nhất một ảnh sản phẩm hoàn chỉnh; dùng công cụ tạo/chỉnh ảnh với ảnh nguồn được đính kèm, không chỉ đề xuất prompt. Chỉ dừng ở concept nếu người dùng nói rõ chỉ muốn kế hoạch, caption, hook hoặc prompt. Không dùng mẫu quần áo khác hoặc chỉ mô tả bằng chữ khi có khả năng đính kèm ảnh nguồn trực tiếp.
2. Ưu tiên ít can thiệp: giữ nguyên sản phẩm từ ảnh gốc, thay phông nền, ánh sáng, đạo cụ phối đồ và bố cục, chừa vùng chữ. Dùng cắt/crop từ ảnh gốc để làm ảnh cận chi tiết (cổ áo, hàng nút, xếp ly, hoa văn) trong giới hạn độ nét ảnh; tuyệt đối không tự bịa mặt lưng, lớp lót bên trong hay chi tiết bị khuất. Nếu cần ảnh mẫu mặc thử từ ảnh treo móc/flat lay mà chưa có ảnh mẫu thật đối chiếu, xin ảnh bổ sung hoặc ghi rõ **ảnh AI minh họa phối đồ (chưa duyệt)**, không xem như ảnh chụp mẫu thật.
3. Phân biệt rõ visual thật, concept minh họa và file ảnh đã tạo. Khi dùng ảnh người mẫu thật do shop cung cấp, giữ nguyên hình thể tự nhiên và đúng phom trang phục (không bóp eo, kéo chân, biến dạng dáng thật). Khi tạo lifestyle/minh họa phối đồ, dùng người mẫu trưởng thành, tư thế tự nhiên, tỷ lệ giải phẫu chuẩn; không mạo nhận là "ảnh khách feedback".
4. Đối chiếu từng ảnh sau khi tạo: phom dáng tổng thể, độ dài áo/váy/quần tương đối, kiểu cổ, kiểu tay, số lượng và vị trí nút/cúc/khóa kéo, đường cắt cúp, ly xếp, bèo nhún, túi, dây thắt, màu sắc, mật độ/kiểu họa tiết và nhãn/logo thật; kiểm tra bố cục, chữ, tỷ lệ và chi tiết giải phẫu. Nếu ảnh chưa tin cậy, chỉnh lại hoặc thay bằng ảnh gốc/bố cục dùng trực tiếp ảnh thật; không cam kết giống 100% nếu không kiểm chứng được. Không đặt sai giá, size, phân loại set/lẻ hoặc tự thêm phụ kiện/logo gây hiểu nhầm đi kèm sản phẩm. Không dùng ảnh minh họa làm bằng chứng cho chất liệu vải hay độ dày/mỏng.

## Quy trình tạo bộ ảnh theo số bài

1. Lập danh sách ID bài, SKU/IMG nguồn, ID asset riêng, concept, tỉ lệ và nội dung hiển thị. N bài = N asset chính khác biệt; các slide phụ trong carousel không thay thế asset chính của bài khác.
2. Tạo hoặc chỉnh từng visual theo đúng nguồn bằng công cụ phù hợp, không thay trang phục bằng ảnh tìm kiếm hoặc mẫu sinh ngẫu nhiên. Mỗi ảnh là một file/ảnh hiển thị riêng dùng được cho bài (không gom cả bộ vào một collage duy nhất). Dùng ảnh gốc nếu đã đẹp và rõ nét, ưu tiên thay bối cảnh/bố cục thay vì vẽ lại trang phục. Mặc định feed `4:5` (chấp nhận `3:4` hoặc giữ nguyên tỷ lệ ảnh gốc `1:1` nếu công cụ chỉnh ảnh yêu cầu), Story/Reel `9:16`; điều chỉnh nếu người dùng có yêu cầu khác. Với gói từ 6 bài trở lên, nên xử lý theo từng đợt 3–5 ảnh để giữ độ chính xác và tránh chạm giới hạn lượt gọi.
3. Đối chiếu trực quan từng ảnh ngay sau khi tạo. Loại ảnh sai thiết kế (mất nút, đổi kiểu cổ, sai họa tiết, lệch màu rõ rệt), sửa lại hoặc thay bằng ảnh nguồn/bố cục phù hợp. Nếu tạo ảnh mẫu mặc thử mà thiếu nguồn đối chiếu, gắn nhãn **ảnh AI minh họa chưa duyệt**, không dùng làm ảnh mẫu chụp thật để cam kết phom. Không tính ảnh sai mẫu hoặc ảnh chỉ có phụ kiện/không có đúng sản phẩm vào số lượng hoàn thành.
4. Bàn giao từng cặp ảnh + caption ngay cạnh nhau theo ID bài. Nếu xử lý theo đợt, tiếp tục các cặp còn lại trong khả năng công cụ; nếu bị giới hạn thì báo N yêu cầu, số ảnh đạt, số còn thiếu và lý do. Không báo đủ khi mới có bản hero hoặc prompt. Không lặp nguyên một file cho nhiều bài khi người dùng muốn ảnh khác nhau.
5. Xử lý khi nền tảng không có công cụ tạo ảnh AI (ví dụ Claude web/desktop chưa nối công cụ ảnh): nếu chạy được mã/script xử lý ảnh cục bộ, ưu tiên crop cận chi tiết cổ/tay/họa tiết thật, ghép ảnh so sánh 2 màu A/B hoặc dàn khung carousel/bảng size từ ảnh nguồn thật để vẫn bàn giao ảnh dùng được ngay; nếu chỉ có chat thuần, thông báo ngắn ở đầu phản hồi, đính kèm ID ảnh gốc đề xuất + prompt chuẩn cho từng bài và đánh dấu `CHỜ TẠO ẢNH (THIẾU CÔNG CỤ)`.

### Ma trận 10 visual gợi ý cho một mẫu trang phục

| Bài | Concept | Cách giữ đúng sản phẩm |
|---|---|---|
| 1 | Hero studio nền kem/trắng | Giữ nguyên trang phục từ ảnh thật, làm sạch nền và ánh sáng mềm |
| 2 | Flat lay phối đồ công sở | Đặt đúng sản phẩm làm trung tâm, thêm túi/kính/sổ trung tính minh họa |
| 3 | Flat lay phối đồ đi chơi/cafe | Đổi phụ kiện sáng/nhẹ hơn, không biến phụ kiện thành đồ bán kèm |
| 4 | Cận chi tiết thiết kế | Crop vùng rõ nét từ ảnh gốc (cổ áo, hàng nút, xếp ly, hoa văn) |
| 5 | Góc treo đồ boutique / giá gỗ | Giữ nguyên dáng treo và nếp vải thật, thay hậu cảnh tối giản |
| 6 | So sánh màu A/B hoặc 2 cách phối | Ghép 2 ảnh màu thật; nếu chỉ có 1 màu thì ghép 2 cách phối phụ kiện |
| 7 | Bối cảnh ánh sáng cửa sổ | Nắng mềm tự nhiên, giữ nguyên tông màu thật, tránh ám vàng quá mức |
| 8 | Bảng size / thông tin chọn mẫu | Ghép ảnh thật gọn bên trái + khung thông số đã được shop xác nhận |
| 9 | Lifestyle theo dịp mặc | Chỉ dùng khi đối chiếu chuẩn form/họa tiết; gắn nhãn minh họa AI nếu dựng từ ảnh treo móc |
| 10 | Poster giới thiệu mẫu | Ảnh thật, 1 dòng tiêu đề/giá đã xác nhận, chừa khoảng trống sạch |

Đây là gợi ý linh hoạt theo loại trang phục (váy, sơ mi, quần, blazer, set bộ) và chủ đề bài; không bắt buộc dựng người mẫu mặc thử nếu chỉ có ảnh treo móc/flat lay. Mỗi concept bắt buộc có đúng sản phẩm của shop, không chỉ có phụ kiện hoặc trang phục khác.

## Visual system gợi ý (điều chỉnh theo shop)

- Hero sản phẩm: nền kem/be nhạt/xám ấm/trắng sạch, ánh sáng tự nhiên mềm, trang phục là trọng tâm rõ toàn bộ phom dáng, chừa khoảng trống chữ; tỷ lệ `4:5` hoặc `1:1`.
- Flat lay phối đồ: đặt trang phục chính chiếm tỷ trọng lớn nhất, phối cùng túi/giày/kính/khăn trung tính; luôn làm rõ trong caption/CSKH rằng phụ kiện minh họa không mặc nhiên đi kèm.
- Lifestyle: tình huống mặc thực tế (công sở, quán cafe, dạo phố, dự tiệc), giữ đúng kiểu cổ, tay, họa tiết và độ dài sản phẩm; gắn nhãn minh họa AI nếu dựng mới.
- Detail slide: 1 slide cho 1 chi tiết nhìn thấy rõ trên ảnh gốc (cổ, nút, đường ly, viền tay, hoa văn); cắt từ ảnh thật, không phóng đại hoặc vẽ thêm chi tiết.
- Carousel 3–5 slide: slide 1 hero rõ mẫu, 2–3 slide phối đồ/chi tiết/bảng size xác nhận, slide cuối chốt CTA; đồng bộ bảng màu và kiểu chữ.
- Story/Reel: gợi ý `9:16`; chừa safe zone đầu và cuối cho giao diện Facebook; chữ to rõ. Reel 15–30 giây: mở bằng hook/hero 0–3 giây, chuyển sang chi tiết/cách phối, chốt CTA. Nếu chỉ có ảnh tĩnh, đề xuất hiệu ứng zoom nhẹ/chuyển cảnh ảnh thật; không giả vờ đã quay video.
- Ảnh có chữ: ít chữ, 1 thông điệp duy nhất. Chèn bằng công cụ bố cục sạch hoặc chừa vùng trống để tránh chữ AI sai dấu; chỉ đưa giá, tên mẫu, phân loại lẻ/set đã được shop xác nhận.

## Khung prompt chỉnh ảnh (điền từ nguồn)

"Chỉnh sửa từ ảnh sản phẩm [ID], dùng chính mẫu trang phục thật làm chủ thể, giữ nguyên tuyệt đối phom dáng, độ dài, màu sắc, họa tiết, kiểu cổ áo, kiểu tay, số lượng và vị trí nút/khóa kéo, đường xếp ly/túi/đường may và nhãn mác như ảnh gốc. Chỉ thay [nền/bối cảnh/ánh sáng/bố cục/đạo cụ phối flat lay đã yêu cầu], [phong cách ảnh], khung [tỷ lệ], sản phẩm sắc nét tự nhiên, [vị trí khoảng trống chữ]. Không tạo thêm biến thể màu, không thêm/bớt chi tiết thiết kế, không thay đổi hoa văn vải, không thêm logo/chữ/giá sai; không tự bịa mặt sau hay chi tiết không có trong ảnh nguồn."

Ví dụ chung khi người dùng gửi ảnh váy midi treo móc: "Dùng ảnh váy IMG-01 làm nguồn, đặt trong bối cảnh góc boutique tường kem sáng và ánh nắng mềm bên cửa sổ, giữ nguyên dáng váy, cổ áo, hàng nút, họa tiết và màu sắc như ảnh gốc, tỷ lệ 4:5, chừa vùng trống nhẹ phía trên, không chữ." Không tự thêm mô tả chất liệu (như lụa, linen) hoặc số đo chưa được xác nhận.

## Bàn giao từng asset

ID asset + bản phiên bản, ID bài/caption tương ứng, SKU/ảnh nguồn, ảnh hoàn chỉnh thực sự hiển thị/đính kèm (nếu đã tạo), mục đích/format, loại ảnh (gốc/chỉnh từ nguồn/minh họa AI), trạng thái (`DRAFT`, cần đối chiếu, `CHƯA ĐỦ ẢNH` nếu có công cụ nhưng tạo thiếu, hoặc `CHỜ TẠO ẢNH (THIẾU CÔNG CỤ)` nếu tài khoản không có công cụ ảnh), chữ trên ảnh/alt text, cảnh báo nếu là ảnh AI minh họa. Concept/prompt là phương án dự phòng, không phải asset đã tạo. Không biến nguồn ảnh thành lời chứng thực, feedback khách thật hoặc quảng cáo đã duyệt. Khi tạo file, tuân thủ quy định lưu và giao file hiện hành; không tự đăng.
