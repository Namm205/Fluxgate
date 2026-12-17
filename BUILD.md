# Biên dịch FluxGate

Dự án dùng JDK 25, Gradle 9.2.1, NeoForge 26.3.0.103 và ModDevGradle 2.0.148. Cài Gradle hoặc dùng bản có sẵn với cùng phiên bản. Lần biên dịch đầu cần truy cập kho phụ thuộc nếu máy chưa có bộ nhớ đệm.

- Chạy `gradle clean build` từ thư mục chứa build.gradle. Lấy mod trong `build/libs`.
- Chạy `gradle runClient` để mở Minecraft với FluxGate.
- Có thể tạo lại các model 3D, bản đồ UV và ảnh động bằng `java design/Textures.java` trước khi biên dịch. Các tệp PNG, JSON và mcmeta đã có sẵn trong thư mục tài nguyên.

## Kiểm thử trong môi trường phát triển

Mã kiểm thử nằm trong `probe` và chỉ được biên dịch nếu truyền thuộc tính `-Pprobe`. Tác vụ tạo JAR bị vô hiệu hóa khi bật thuộc tính này. Dùng một thư mục chạy trống dành riêng cho kiểm thử, đặt máy chủ thử nghiệm ở 127.0.0.1 và cổng 0. Có thể thêm DinoGenesis 0.4.0 vào thư mục mods của môi trường chạy thử để kiểm tra Raptor.

- `gradle clean runServer -Pprobe` khởi chạy kiểm thử trên máy chủ. Chỉ dùng thế giới thử trống, vì bài kiểm thử thay đổi dữ liệu, đặt khối và dừng máy chủ. Tìm dòng `FG ALL SERVER TESTS PASSED`.
- `gradle clean runClient -Pprobe` tạo thế giới thử, đặt hai bệ bằng vật phẩm, nhập tên qua bàn phím, bấm nút bằng chuột, xác nhận bằng Enter, kiểm tra vị trí đáp bằng cả bệ và remote rồi gọi thú. Tìm dòng `FG ALL INPUT TESTS PASSED`. Trò chơi tự đóng sau khi hoàn tất.

Luôn chạy lại `gradle clean build` trước khi phát hành. Tệp phát hành không chứa các lớp kiểm thử, dữ liệu thế giới, Minecraft hay DinoGenesis.
