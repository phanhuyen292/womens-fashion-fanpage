# Vận hành Fanpage thời trang nữ: lịch đăng, bình luận, Messenger

Dùng cùng thông tin sản phẩm và ID bài trong `SKILL.md`. Các câu bên dưới là mẫu nháp để điền từ hồ sơ shop, không phải dữ liệu có thật. Không đưa biến chưa có giá trị vào tin nhắn được gửi; dùng câu fallback hoặc chuyển nhân viên.

## 1. Lịch đăng chi tiết

- Xác nhận hoặc mặc định rõ ràng số bài/ngày, ngày bắt đầu, múi giờ (giờ Việt Nam nếu phù hợp), nhịp đăng, mục tiêu, năng lực trực Page và giờ phục vụ. Chỉ giả định khung giờ thử nghiệm nếu chưa có Insights; không gọi đó là giờ vàng.
- Lập từng dòng lịch: ngày cụ thể (hoặc Ngày 1… nếu chưa biết) + khung giờ địa phương + ID bài/v + SKU/IMG + ID asset chính + trụ cột/mục tiêu + format + hook/CTA + ID mẫu reply công khai/tin riêng + thời hạn chuẩn bị/duyệt + ca trực phản hồi + KPI + trạng thái. Liên kết đến caption và ảnh đã tạo đúng phiên bản, không lặp toàn caption trong bảng nếu đã bàn giao cạnh ảnh.
- Bàn giao thêm lịch vận hành theo mốc tương đối so với giờ đăng; điều chỉnh theo giờ trực được shop xác nhận. Ví dụ bài đăng 19:30: 18:30 kiểm tra caption, giá lẻ/set, tồn size, link, ảnh, alt text; 19:00 duyệt; 19:30 đăng đề xuất; 19:30–21:00 theo dõi bình luận/tin nhắn trong ca trực; sáng hôm sau xử lý câu hỏi tồn; sau 72 giờ chốt KPI. Đây là mốc đề xuất, không hứa trực 24/7 hoặc đã tạo lịch thật.
- Ngày nghỉ: ghi rõ không đăng, có thể bố trí chuẩn bị/đo lường hoặc Story nhẹ; không tự sinh bài chính ngoài số yêu cầu. Với gói 10/14/30 bài, bảo đảm đủ hàng lịch và ánh xạ 1 bài → 1 ảnh chính + caption + mẫu reply.
- Đo KPI theo mục tiêu và cùng cửa sổ 72h hoặc kỳ do shop nêu: reach, lượt lưu bài (saves — rất quan trọng với bài phối đồ), tương tác, bình luận hỏi giá/size, số hội thoại đủ điều kiện, tỷ lệ phản hồi, thời gian phản hồi, đơn có nguồn xác định. Không giả định số đơn, doanh số hay tỷ lệ chuyển đổi. Có thể đề xuất thử 1 biến mỗi đợt.
- Trạng thái lịch: `DRAFT` (nháp); `READY_FOR_REVIEW` (đủ dữ liệu chờ duyệt); `SCHEDULED` (tích hợp xác nhận lên lịch); `PUBLISHED` (tích hợp xác nhận đã xuất bản); `FAILED`/`UNKNOWN` (lỗi/chưa rõ). Mỗi phiên bản sửa cần duyệt lại, đối chiếu ID bài và thời điểm trước khi thực hiện để tránh trùng.

Mẫu một hàng: Ngày 1 | 19:30 giờ Việt Nam | FA-…-001 v1 | SP-01 / IMG-01 / AS-01 | Hero | Khám phá mẫu | CTA hỏi size/màu | RE-01 + DM-01 | Duyệt 19:00 | Theo dõi trong ca trực | Reach + lưu bài + câu hỏi size | DRAFT.

## 2. Bộ mẫu trả lời bình luận và tiếp nối tin riêng

Mỗi bài có một cặp riêng phù hợp nội dung, không dùng cùng một câu bán hàng dưới mọi bình luận. Bảng dùng chung để cá nhân hóa. Trả lời câu hỏi công khai nếu dữ kiện xác nhận và phù hợp; chỉ mời chuyển Messenger cho chi tiết cần riêng tư (số đo cá nhân, thông tin đặt hàng) hoặc khi khách muốn tư vấn sâu. Không yêu cầu khách để số điện thoại/địa chỉ ở comment.

| Ý định thực của khách | Reply công khai đề xuất | Tin riêng nếu khách yêu cầu/đủ điều kiện |
|---|---|---|
| Giá bao nhiêu? Bán nguyên set hay tách lẻ? | Nếu giá xác nhận: “Dạ mẫu {tên} hiện giá {giá} ({nguyên set / bán lẻ món…}) ạ. Bạn muốn shop tư vấn size không?” Nếu chưa có: “Shop kiểm tra lại giá hiện tại của mẫu này cho bạn nhé.” | “Chào bạn, bạn đang quan tâm mẫu {tên/SKU} đúng không ạ? Shop gửi bạn giá xác nhận ({giá}, {chi tiết món đi kèm}) và hỗ trợ chọn size nếu bạn cần nhé.” |
| Cao X m, nặng Y kg mặc size gì? / Size M còn không? | Nếu có bảng size/tồn xác nhận: “Dạ shop có bảng size theo số đo để chọn chuẩn hơn, bạn cho shop xin thêm vòng eo/ngực hoặc nhắn tin riêng shop đối chiếu giúp nhé.” Nếu chưa kiểm tồn: “Shop kiểm tra tồn size cho mẫu này rồi báo bạn ngay nhé.” | “Bạn đang quan tâm size cho mẫu {tên/SKU} ạ. Để đối chiếu sát bảng size của shop, bạn cho mình xin chiều cao, cân nặng (thêm số đo ngực/eo nếu tiện) và bạn thích mặc ôm vừa hay rộng thoải mái nhé?” |
| Chất vải gì? Có co giãn / có lớp lót / có mỏng không? | “Dạ mẫu này chất liệu {chất liệu xác nhận}, {thông tin co giãn/lớp lót đã xác nhận} ạ.” (Nếu chưa xác nhận: “Shop kiểm tra lại thông tin chất vải và lớp lót trên mẫu thật rồi phản hồi bạn chính xác nhé.”) | “Shop gửi thông tin mẫu {tên/SKU} đã xác nhận: chất liệu {chất liệu}, {lớp lót/co giãn}. Bạn hay mặc cho dịp nào để mình tư vấn thêm ạ?” |
| Dài bao nhiêu cm? Màu thật có giống ảnh không? | “Dạ màu ảnh có thể chênh nhẹ tùy ánh sáng màn hình ạ; {thông tin chiều dài đã xác nhận nếu có, nếu chưa thì báo shop đo kiểm tra}.” | “Mình gửi bạn thông tin màu sắc và ảnh thật có sẵn của mẫu {tên/SKU} nhé; bạn đang thích tông màu nào ạ?” Chỉ đính kèm ảnh thật có sẵn, không hứa ảnh không tồn tại. |
| Có kèm thắt lưng / áo trong / phụ kiện như ảnh không? | “Dạ sản phẩm gồm {thành phần xác nhận} ạ; phụ kiện phối ảnh không đi kèm trừ khi ghi rõ.” | “Shop xác nhận mẫu {tên/SKU} bao gồm {thành phần xác nhận}; các phụ kiện như túi/giày/thắt lưng trong ảnh chỉ dùng để gợi ý phối đồ bạn nhé.” |
| Ship, COD, được kiểm hàng / đổi size không? | “Shop áp dụng chính sách giao hàng và hỗ trợ đổi size theo quy định hiện hành; bạn cho biết khu vực để shop báo phí dự kiến nhé.” | “Bạn cho shop biết tỉnh/thành để kiểm tra phí và thời gian giao dự kiến nhé.” Chỉ báo phí ship, COD, kiểm hàng và điều kiện đổi size từ chính sách đã xác nhận. |
| Comment từ khóa đã mời nhận tư vấn / yêu cầu inbox | “Dạ shop sẽ gửi thông tin chi tiết mẫu bạn hỏi qua tin nhắn nếu bạn đồng ý nhận nhé.” Sau khi tích hợp xác nhận gửi: “Shop vừa gửi bạn thông tin rồi ạ.” | “Chào bạn! Cảm ơn bạn đã quan tâm bài {mẫu}. Bạn muốn xem giá chi tiết hay nhờ shop tư vấn size trước ạ?” |
| Chỉ khen, thả tim, emoji, tag bạn bè | “Cảm ơn bạn nhiều nha 💗” | Không tự nhắn riêng. |
| Khiếu nại (lỗi đường may, giao nhầm size/màu, đơn hàng) | “Shop xin lỗi vì trải nghiệm chưa tốt. Mình sẽ chuyển nhân viên hỗ trợ kiểm tra trường hợp của bạn ngay nhé.” | “Bạn có thể gửi mã đơn và ảnh tình trạng sản phẩm qua tin riêng để nhân viên shop kiểm tra hỗ trợ không ạ?” Chuyển nhân viên; không tự hứa hoàn tiền/đổi trả ngoài chính sách. |

### Luồng tin nhắn riêng tư vấn chọn mẫu & size (bản nháp)

1. Mở đầu đúng mẫu khách hỏi, nói rõ shop đang hỗ trợ, không tự nhận là người thật nếu đó là bot. Trả thẳng câu hỏi trước (giá lẻ/set, màu còn hay thông tin xác nhận); nếu thiếu dữ kiện thì báo cần kiểm tra.
2. Hỏi tối đa 1–2 thông tin phù hợp: mẫu/màu đang thích, chiều cao – cân nặng (hoặc vòng ngực/eo/mông khi có bảng số đo) và kiểu mặc ưa thích (ôm vừa hay thoải mái). Không tự đoán size khi thiếu bảng size hoặc ép khách mua.
3. Tóm tắt lựa chọn (mẫu, màu, phân loại lẻ/set, size dự kiến), chỉ báo giá/tồn/phí ship/chính sách đổi size đã xác minh và còn hiệu lực. Nếu khách muốn đặt, chuyển tới quy trình đặt hàng chính thức của shop; yêu cầu thông tin giao hàng tối thiểu trong kênh riêng phù hợp, không thu thập thông tin thanh toán nhạy cảm.
4. Khi khách chưa quyết định, kết thúc lịch sự: “Bạn cứ tham khảo thêm nhé, khi cần đối chiếu size hay phối đồ cứ nhắn shop ạ.” Không gửi lặp hoặc follow-up quảng cáo nếu chưa có đồng ý và quy định cho phép. Khi khách yêu cầu dừng, ghi nhận và dừng tin tiếp thị.

Chỉ nhắn người đã yêu cầu/đồng ý rõ hoặc thuộc tương tác có quyền phản hồi riêng theo quy định nền tảng hiện hành; bình luận công khai bất kỳ không đồng nghĩa đồng ý nhận DM. Với CTA từ khóa, nói rõ trong caption rằng bình luận từ khóa dùng để yêu cầu nhận thông tin qua tin riêng. Kiểm tra đúng bài, người nhận và lịch sử đã gửi trước khi gửi; tối đa một phản hồi khởi đầu cho một yêu cầu đủ điều kiện, không chuyển sang remarketing tự động ngoài phạm vi. Khi không thể nhắn riêng, hướng khách chủ động mở Messenger, không nói đã gửi.

## 3. Thiết kế bộ tự động trả lời Messenger

Dùng bảng quy tắc phiên bản hóa: ID | trigger | điều kiện/nguồn dữ kiện | câu trả lời | biến hợp lệ | chuyển hướng | giới hạn | trạng thái. Mặc định `DRAFT`; mẫu chào tự động có nhận diện rõ.

| ID | Trigger (ví dụ) | Phản hồi/nhánh đề xuất |
|---|---|---|
| AR-01 | Tin nhắn mới/chào | “Chào bạn! Đây là trợ lý tự động của shop. Mình có thể hỗ trợ bạn xem giá, tư vấn size, kiểm tra màu hoặc chuyển nhân viên. Bạn đang quan tâm mẫu trang phục nào ạ?” |
| AR-02 | giá / bao nhiêu / nguyên set / bán lẻ | Xác định SKU nếu chưa rõ. Nếu giá & phân loại lẻ/set được xác nhận và còn hiệu lực: “Mẫu {tên} hiện giá {giá} ({lẻ/set}).” Nếu không: “Shop cần kiểm tra giá hiện tại, mình chuyển nhân viên tư vấn bạn nhé.” |
| AR-03 | size / cỡ / S / M / L / XL / freesize / kg / cao / số đo | Nếu có bảng size/tồn hợp lệ, đưa đúng dải size và hỏi chiều cao, cân nặng, số đo eo/ngực và sở thích mặc ôm/thoải mái để đối chiếu hoặc chuyển nhân viên; không tự khẳng định size còn hàng hay mặc chắc chắn vừa nếu chưa kiểm. |
| AR-04 | chất vải / vải gì / co giãn / có lót / màu / còn hàng | Trả lời đúng dữ kiện SKU hiện hành (chất liệu, lớp lót, độ co giãn, màu còn); thiếu dữ kiện → hỏi rõ mẫu hoặc chuyển nhân viên, không tự suy đoán. |
| AR-05 | ship / COD / kiểm hàng / đổi size / đổi trả | Dùng chính sách đã duyệt, hỏi tỉnh/thành nếu cần; không bịa phí ship, thời gian giao, quyền thử hàng hay điều kiện đổi trả. |
| AR-06 | mua / đặt hàng / chốt đơn | “Bạn cho mình biết mẫu, màu và size muốn chọn nhé. Nhân viên sẽ kiểm tra tồn thực tế, xác nhận giá và hướng dẫn đặt hàng cho bạn.” Không tự xác nhận đơn, thanh toán hay giao hàng khi không có quyền/dữ kiện. |
| AR-07 | ngoài giờ phục vụ | “Shop đã nhận được tin nhắn của bạn. Nhân viên sẽ kiểm tra và phản hồi khi vào ca làm việc.” Chỉ thêm khung giờ cụ thể nếu shop xác nhận; không hứa thời gian trả lời không thể thực hiện. |
| AR-08 | không hiểu / nhiều ý định / khiếu nại / yêu cầu gặp người | “Mình chưa đủ thông tin để trả lời chính xác, xin phép chuyển nhân viên hỗ trợ bạn trực tiếp nhé.” Dừng bot cho hội thoại đến khi nhân viên trả quyền điều khiển. |
| AR-09 | dừng / không nhắn nữa / hủy nhận tin | Ghi nhận từ chối và dừng gửi tin tiếp thị/luồng tự động không cần thiết; tôn trọng yêu cầu chặn. |
| AR-10 | comment có yêu cầu nhận tin | Chỉ chạy khi Page, bài, người tương tác, trigger và điều kiện quyền phản hồi riêng đã được duyệt và công cụ chính thức hỗ trợ. Gửi đúng một tin mở đầu, không lặp khi đã phản hồi hoặc khách từ chối. Nếu không đủ điều kiện, chỉ soạn reply công khai hoặc mời khách chủ động nhắn. |

### Điều kiện trước khi bật

- Xác nhận mục đích, Page/tài khoản, nguồn thông tin sản phẩm hiện hành (giá lẻ/set, bảng size, tồn kho, chất liệu), các trigger được phép, phạm vi đối tượng, giờ phục vụ, giới hạn số lượt, điều kiện dừng, người phụ trách handoff, thời điểm kích hoạt và cách tắt. Ưu tiên quy tắc keyword/intention rõ và fallback an toàn, không tự trả lời câu hỏi chưa xác minh bằng suy đoán.
- Dùng công cụ Page được cấp quyền hoặc phương thức chính thức của Meta; kiểm tra tài liệu nền tảng hiện hành khi thực sự thiết lập (quyền, điều kiện nhắn, cửa sổ tương tác, tính năng và giới hạn có thể thay đổi). Không hỏi mật khẩu/token, không dùng trình duyệt giả lập/automation để lách quyền hoặc gửi hàng loạt.
- Dry-run với dữ liệu giả định không gửi thật: hỏi giá khi thiếu dữ kiện lẻ/set, hỏi size theo chiều cao-cân nặng khi chưa có bảng size, hỏi đúng SKU, hỏi chất vải/lớp lót chưa xác nhận, comment khen không được DM, hai comment trùng chỉ một tin, yêu cầu dừng, khiếu nại lỗi đường may, nhiều ý định, inbox đã có nhân viên xử lý, ngoài giờ. Duyệt câu trả lời và nhánh dừng/handoff trước khi bật.
- Thực hiện REVIEW theo `SKILL.md`: hiển thị toàn bộ cấu hình, Page, trigger, mẫu nội dung, đối tượng và thời điểm; chỉ bật sau xác nhận rõ ràng. Nếu không có công cụ tích hợp hợp lệ, chỉ cung cấp hướng dẫn tự cấu hình trong công cụ chính thức và bộ câu copy, trạng thái `NOT_ACTIVE`/`DRAFT`; không nói đã bật. Không tạo bot auto-bán-hàng vô hạn.
- Khi chạy trong phạm vi đã duyệt, ghi nhật ký tối thiểu ID hội thoại/event, ID rule/version, thời điểm, kết quả và handoff; tránh lưu nội dung cá nhân không cần thiết (số đo/điện thoại/địa chỉ). Chống lặp bằng ID event và trạng thái hội thoại, dừng khi người dùng từ chối, nhân viên tiếp quản hoặc lỗi không rõ kết quả. Chỉ ghi `SENT`/`REPLIED`/`ACTIVE` nếu tích hợp xác nhận. Dùng sự kiện tổng hợp để đo số chat đủ điều kiện, tốc độ phản hồi và tỷ lệ chuyển nhân viên.
