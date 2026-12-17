# FluxGate 1.2.0

**Minecraft Java 26.3 · NeoForge 26.3.0.103 · Java 25**

FluxGate là bản mod độc lập lấy cảm hứng từ cơ chế dịch chuyển của Awesome Teleporters trong ARK. Bạn có thể chơi riêng hoặc dùng cùng DinoGenesis. Các nút và thông báo trong trò chơi dùng tiếng Việt. Tên vật phẩm hỗ trợ tiếng Việt và tiếng Anh.

## Những thay đổi trong bản 1.2.0

- **Bảng điều khiển** có thanh bên để chuyển giữa Điểm đến và Thú nuôi. Mỗi dòng hiển thị tên, thế giới và tọa độ. Bấm vào tên hoặc mũi tên để đi. Muốn đổi tên từ xa, hãy bấm nút có hình bút chì ở bên phải. Trên màn hình nhỏ, nút này chỉ hiện biểu tượng.
- **Hiệu ứng dịch chuyển** dùng hai vòng sáng xanh ngọc và tím, các dải sáng xoắn và một vòng quét đi lên. Thanh trên màn hình hiển thị tên điểm đến và thời gian còn lại. Khi gọi thú, vòng sáng chuyển sang màu hổ phách. Khi bật đi theo nhóm, vòng ngoài đánh dấu bán kính 4 khối.
- **Ba model 3D** gồm bệ có lõi xoay, remote có màn hình radar động và thẻ định vị thú màu hổ phách với hình dấu chân. Tất cả đều có sẵn trong mod.

## Cài đặt và nâng cấp

1. Thoát Minecraft. Nếu bạn định chơi trong thế giới cũ, hãy sao lưu thế giới trước.
2. Mở thư mục **mods** của đúng hồ sơ NeoForge 26.3 bạn đang chơi. Chuyển bản FluxGate cũ, chẳng hạn **FluxGate-1.1.0.jar**, ra ngoài, sau đó chép **FluxGate-1.2.0.jar** vào. Giữ nguyên DinoGenesis nếu đang dùng.
3. Khởi động lại và kiểm tra mục Mods hiển thị FluxGate 1.2.0. Nếu chơi trên máy chủ, hãy cập nhật cả máy chủ và từng máy người chơi. Bản 1.2.0 thay đổi giao thức mạng để gửi hiệu ứng. Hãy dùng cùng phiên bản ở hai phía. Mã khối, mã vật phẩm và định dạng dữ liệu của bản 1.1.0 được giữ nguyên.

## Đổi tên và dịch chuyển

1. Nhấp phải vào bệ của bạn bằng tay không. Bấm chuột trái vào **Đổi tên bệ**. Tên cũ được chọn sẵn, hãy gõ tên mới như “Nhà” rồi nhấn **Enter** hoặc bấm **Lưu**. Khi thấy **Đã lưu**, bạn có thể chọn điểm đến ngay.
2. Để đi giữa hai bệ, đặt bệ thứ hai ở khu khác. Nhấp phải vào bệ thứ hai rồi bấm chuột trái vào dòng **Nhà**, ở phần **Đến ›**. Đứng yên 2 giây. Bệ đang dùng không xuất hiện trong danh sách điểm đến.
3. Nếu chỉ có một bệ, vẫn có thể đi về bệ đó bằng remote. Cầm remote, nhấp phải vào không khí. Bấm **Đổi tên** bên cạnh bệ của bạn để sửa tên từ xa, hoặc nhấp vào phần **Đến ›** để đi. Tìm kiếm hỗ trợ gõ không dấu. Khi chỉ có một kết quả, bạn có thể nhấn Enter trong ô tìm kiếm để đi.
4. Di chuyển xa hơn 3 khối hoặc dùng lại thiết bị khi đang đếm ngược để hủy. Sau chuyến đi, chờ khoảng 2,5 giây trước khi kích hoạt lại.

Nếu không thấy nút **Đổi tên**, hãy kiểm tra bạn có phải người đặt bệ không. Chữ **Công khai** hoặc dấu **+** đánh dấu bệ mà mọi người đều có thể đến. Khách có thể đến bệ công khai nhưng chỉ chủ bệ được đổi tên hoặc sửa quyền truy cập. Khi đang sửa, nhấn Esc để hủy.

## Chế tạo

Đặt nguyên liệu vào bàn chế tạo theo thứ tự bất kỳ. Lấy bụi đá đỏ để mở công thức trong sách.

| Thành phẩm | Nguyên liệu |
| --- | --- |
| 2 bệ dịch chuyển | 4 phôi sắt, 2 ngọc Ender, 1 bụi đá đỏ, 1 mảnh thạch anh tím |
| 1 remote | 1 phôi sắt, 1 phôi đồng, 1 ngọc Ender, 1 bụi đá đỏ |
| 2 thẻ định vị thú | 1 hạt sắt, 1 mảnh thạch anh tím, 1 bụi đá đỏ |

Nếu đã bật lệnh, bạn có thể lấy bộ dụng cụ thử nhanh.

```mcfunction
/give @s fluxgate:pad 2
/give @s fluxgate:remote
/give @s fluxgate:tracker 2
```

## Di chuyển cùng thú

- Nhấp phải bằng thẻ lên **thú đã thuần của bạn**. Thao tác này tốn một thẻ trong chế độ Sinh tồn. Đổi tên thú bằng thẻ tên Minecraft nếu bạn có nhiều con cùng loài.
- Giữ **Shift** rồi nhấp phải vào không khí bằng remote để mở thẳng **Thú nuôi**. Chọn **Gọi** để đưa thú tới gần bạn. Bạn cũng có thể mở mục này từ bệ. Dấu × bên cạnh thú cho phép bỏ theo dõi sau khi xác nhận.
- Mặc định chỉ bạn và thú bạn đang cưỡi đi cùng. Bấm công tắc dưới danh sách điểm đến để bật **Kèm thú trong 4 khối**. Tối đa 12 thú thuộc sở hữu của bạn trong bán kính này có thể đi theo, kể cả khi chưa gắn thẻ. Thú được lệnh ngồi, đang có người cưỡi hoặc đang ngồi trên thực thể khác được bỏ qua. Hành vi tự đi theo chủ sẵn có của từng loài vẫn có thể hoạt động.
- Để gọi riêng, thú phải còn sống, thuộc sở hữu của bạn và không có người cưỡi. Mod thử tải khu vực ghi nhận gần nhất. Nếu không thấy thú ở đó, hãy đến gần vị trí hiển thị và thử lại. Mỗi người có thể gắn tối đa 128 thẻ.
- Tương thích với thú dùng cơ chế chủ sở hữu của Minecraft, gồm thú thuần của DinoGenesis. Không phải mọi loài ở mọi mod khác đều hỗ trợ cơ chế này.

## Điểm đến và quyền riêng tư

- **Điểm vừa rời** đưa bạn về gần vị trí xuất phát của chuyến trước. **Nơi chết gần nhất** xuất hiện khi Minecraft có lưu điểm chết. Bạn cần tự nhặt lại đồ nếu đồ còn ở đó.
- Bệ mới mặc định **Riêng tư**. Chủ có thể chuyển sang **Công khai** để người khác thấy bệ và dịch chuyển tới. Chỉ chủ bệ sửa được tên và quyền sử dụng. Phá bệ để xóa điểm đến. Đặt lại bệ sẽ tạo điểm mới.
- Mod tìm chỗ đáp có sàn và đủ khoảng trống trong phạm vi ngang 4 khối, cao hoặc thấp hơn tối đa 3 khối. Mod tránh các vật cản, dung nham, lửa và một số khối nguy hiểm. Hãy xây nền rộng và chừa trần cao khi đi cùng thú lớn. Quái vật và bẫy vẫn có thể gây nguy hiểm tại điểm đến.
- Nếu quanh bệ thiếu chỗ, một số thú có thể ở lại. Hãy kiểm tra số thú đã đi cùng. Bạn có thể dùng thẻ đã gắn để gọi những con còn thiếu.
- Dịch chuyển giữa các chiều phụ thuộc vào quyền đi qua chiều đó của máy chủ và thực thể. Bệ không giữ khu vực được tải vĩnh viễn.
