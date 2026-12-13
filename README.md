# Trợ lý Trang AI — Quyền riêng tư

Cập nhật ngày 13/12/2026

Tải bản cài mới nhất ở mục **Releases** của trang này (file `tro-ly-trang-ai.apk`). Trong app, trang này nằm ở Cài đặt › Quyền riêng tư.

## App là gì

Trợ lý Trang AI là trợ lý ảo điều khiển điện thoại bằng giọng nói, dùng AI Gemini của Google. App được phát hành dưới dạng file cài APK, không qua CH Play.

## Dữ liệu chỉ nằm trong máy bạn

Khoá AI của bạn, lịch sử trò chuyện, trí nhớ AI (những điều bạn dặn), thói quen app tự học, cài đặt, và tiếng đọc đã lưu để phát lại nhanh. Khoá AI được mã hoá bằng chìa riêng nằm trong phần cứng bảo mật của máy, nên dù ai chép được dữ liệu app ra ngoài cũng không đọc được khoá. App đã tắt sao lưu lên mây, nên những thứ này không tự rời khỏi máy. Gỡ app hoặc xoá dữ liệu app là xoá hết.

## Dữ liệu gửi đi khi bạn dùng

Khi bạn hỏi, app gửi tới máy chủ của app: câu hỏi (giọng nói đã đổi thành chữ), khoảng 8 câu trò chuyện gần nhất, phần trí nhớ AI, kiểu tính cách bạn chọn, tên các app trong máy (để mở đúng app khi bạn bảo), tệp bạn đính kèm, và khoá AI của bạn. Máy chủ chuyển tiếp tới Google để lấy câu trả lời và tiếng đọc.

Khi app đọc to tin nhắn đến, tên người gửi và nội dung tin được gửi đi để viết lại cho dễ nghe. Ảnh màn hình chỉ được gửi khi bạn yêu cầu, ví dụ khoanh tìm, đọc hoặc dịch màn hình. Chat camera gửi hình và tiếng thẳng tới Google trong lúc bạn đang trò chuyện.

Nếu bạn tự thêm khoá của nhà AI khác (Groq, OpenRouter, ...), câu hỏi có thể được gửi tới nhà đó khi khoá Gemini bận.

## Máy chủ của app lưu gì

Máy chủ không lưu câu hỏi, câu trả lời hay khoá của bạn, và không ghi nội dung vào nhật ký. Máy chủ chỉ giữ: bộ đếm số lượt dùng theo một mã máy ẩn danh (để chống lạm dụng, tự xoá sau tối đa một ngày), dấu đánh dấu khoá nào đang tạm bị Google chặn (lưu dạng mã băm, không suy ngược ra khoá được), và báo lỗi khi app văng (xem mục Báo lỗi tự động).

## Google xử lý dữ liệu của bạn

Câu trả lời do Gemini của Google tạo, theo điều khoản Gemini API của Google. Với khoá miễn phí, Google có thể dùng nội dung gửi lên để cải thiện sản phẩm, và người của Google có thể đọc. Vì vậy đừng gửi mật khẩu, số tài khoản ngân hàng hay thông tin nhạy cảm khác. Nếu bạn bật trả phí cho khoá, Google không dùng nội dung để cải thiện sản phẩm.

## Quyền app xin và để làm gì

- Micro: nghe lệnh khi bạn gọi trợ lý; không nghe liên tục.
- Camera: chat camera, đọc chữ trước mặt.
- Đọc thông báo: đọc to tin nhắn đến, chế độ lái xe.
- Danh bạ, gửi SMS: gọi và nhắn theo tên khi bạn ra lệnh.
- Vị trí: báo thời tiết đúng chỗ.
- Lịch: báo lịch hẹn. Tệp: tìm file theo lệnh.
- Hiển thị trên ứng dụng khác: popup trợ lý, thanh gọi nhanh, chữ dịch đè lên màn hình.
- Quyền truy cập sử dụng: biết app nào đang mở, để tự tắt Kết nối ngầm khi bạn mở app ngân hàng.
- Kết nối ngầm (gỡ lỗi không dây): bấm, cuộn, gõ thay bạn. App tự tắt kết nối này khi bạn mở app ngân hàng, để ngân hàng không báo máy không an toàn.
- Bluetooth: biết khi bạn nối xe để bật chế độ lái xe.
- Cài ứng dụng: tải và cài bản cập nhật mới của chính app, máy luôn hỏi bạn trước khi cài.

## Thời tiết trên widget

Để báo thời tiết, toạ độ vị trí được gửi tới dịch vụ thời tiết Open-Meteo, và tới BigDataCloud hoặc OpenStreetMap để biết tên nơi bạn đang ở. Sau đó tên tỉnh hoặc thành phố được dùng để tìm thời tiết trên Google. Toạ độ không được gửi lên máy chủ của app.

## Bàn phím

Bàn phím học các từ bạn hay gõ để gợi ý, chỉ lưu trong máy. Ở ô mật khẩu, bàn phím không gợi ý, không học và không đọc. Bàn phím không đọc màn hình app ngân hàng. Chữ bạn gõ chỉ được gửi đi khi bạn bấm nút AI hoặc nút dịch trên bàn phím.

## Báo lỗi tự động

Khi app bị văng, lần mở sau app gửi về máy chủ một dòng ngắn: loại lỗi, chỗ lỗi trong mã của app, đời máy, phiên bản Android và phiên bản app. Không gửi nội dung trò chuyện, không gửi khoá. Máy chủ giữ tối đa 200 báo lỗi gần nhất.

## Cập nhật app

App kiểm tra bản mới trên GitHub vài giờ một lần. Việc kiểm tra chỉ hỏi số phiên bản mới nhất, không gửi dữ liệu của bạn.

## Độ tuổi

Theo điều khoản của Google, người dùng Gemini API phải từ 18 tuổi trở lên.

## Xoá dữ liệu

Xoá khoá: Cài đặt › Kết nối AI › Khoá AI riêng, bấm hình thùng rác. Xoá ghi nhớ: mục Trí nhớ AI. Xoá tất cả: gỡ app, hoặc vào Cài đặt máy › Ứng dụng › Trợ lý Trang AI › Bộ nhớ › Xoá dữ liệu.

## Liên hệ

Có thắc mắc về quyền riêng tư, bạn liên hệ người đã gửi app cho bạn.
