# Auto Video Downloader 🚀

**Auto Video Downloader** là một phần mềm tải video mạnh mẽ với giao diện đồ họa (GUI) trực quan, được xây dựng bằng Python (PyQt6) và thư viện lõi `yt-dlp`. 
Ứng dụng hỗ trợ bạn tải xuống video, âm thanh từ hàng trăm nền tảng phổ biến như YouTube, TikTok, Facebook, Vimeo, Douyin... với tốc độ cực nhanh thông qua cơ chế chia nhỏ luồng tải và quản lý hàng đợi thông minh.

## 🌟 Tính năng nổi bật

- 🌍 **Đa nền tảng:** Hỗ trợ hầu hết các trang web video hiện nay (YouTube, TikTok, Douyin, Facebook, Vimeo, Dailymotion... và cả link m3u8).
- 🧠 **Smart Info:** Phân tích trước video/playlist, cung cấp bản xem trước (Tên, Ảnh bìa, Thời lượng) và cho phép bạn tùy chọn độ phân giải (Bests, 1080p, 720p...) hoặc tách riêng âm thanh (MP3) cho từng video.
- 📺 **Bóc tách Playlist / Kênh:** Bạn chỉ cần dán 1 link Playlist, phần mềm sẽ tự động lấy toàn bộ link video bên trong để đưa vào hàng đợi tải xuống.
- 🔔 **Theo dõi Kênh (Auto-Subscribe):** Hỗ trợ thêm các Kênh bạn yêu thích vào danh sách "Quét ngầm". Phần mềm sẽ theo dõi định kỳ và tự động bế các video mới nhất về máy bạn.
- ⚡ **Tăng Tốc Tải Xuống:** Hỗ trợ tải song song (Multiple concurrent tasks) và chia nhiều luồng tải cho mỗi video (Fragment connections).
- 📋 **Giám sát Clipboard (Tự động bắt link):** Thu nhỏ phần mềm xuống Khay hệ thống (Tray), cứ mỗi khi bạn "Copy" một đường link hợp lệ, phần mềm sẽ lập tức nạp vào danh sách chờ.
- ⏰ **Tính năng Lập Lịch & Tự động tắt máy:** Hoàn hảo cho việc cắm máy tải qua đêm. Đặt giờ tải và chọn "Tự động tắt PC" để tiết kiệm điện.
- 🛡️ **Bảo vệ chống tải trùng (Archive):** Không lo tải lại video đã có trên máy.
- 🌗 **Giao diện Dark Theme hiện đại:** Được tinh chỉnh bóng bẩy, hỗ trợ kéo thả (Drag & Drop) link hoặc file `.txt` trực tiếp vào ứng dụng.

## 📸 Giao diện ứng dụng
![alt text](image.png)

## 📦 Tải bản cài đặt (Releases)

Vui lòng truy cập trang **[Releases]** của repository này:

## 🛠️ Yêu cầu hệ thống

*(Tiện ích FFmpeg là cần thiết để ghép luồng hình ảnh & âm thanh hoặc xuất MP3. Hãy đảm bảo FFmpeg đã được cài và cấu hình trong biến môi trường hệ thống).*


## 📝 Cách sử dụng cơ bản

1. **Thêm link tải:** Dán trực tiếp vào khung text hoặc kéo thả hàng loạt link từ file `.txt` vào.
2. **Chọn chất lượng hoặc Định dạng:** Mặc định video sẽ được tải ở độ phân giải tốt nhất "Tốt nhất". Nếu chỉ cần nghe nhạc, hãy tick chọn `Chỉ tải Âm thanh (MP3)`. 
3. **Bắt đầu:** Nhấn nút **BẮT ĐẦU TẢI (▶)** để máy hoạt động.
4. **Sử dụng Smart Info:** Nếu không muốn cài đặt chung chung, hãy nhập 1 link rồi nhấn "💡 Smart Info" để cá nhân hóa chuẩn tải cho riêng video đó.

## 📄 Giấy phép (License)
Dự án được viết và chia sẻ miễn phí với mục đích học tập. 
Mã nguồn sử dụng framework **PyQt6** và **yt-dlp**.

Happy downloading! 🎉
