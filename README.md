# NamFurniture

Nội thất lớp học 3D cho Minecraft Java 26.3 và Bedrock qua Geyser. Bộ model gồm bàn học sinh, ghế học sinh có chỗ ngồi và bàn giáo viên.

## Cài trên Paper hoặc Purpur 26.3

1. Dùng Java 25 và sao lưu thư mục thế giới. Dừng server trong lúc cài.
2. Giải nén `HNMODEL.zip`. Chép `NamFurniture.jar` vào `plugins/`.
3. Cấu hình resource pack Java. Cài thành phần Geyser bên dưới nếu server có người chơi PE.
4. Khởi động server. Dùng `nf admin` trong console để xem số nội thất và trạng thái kết nối extension.

Bản tham chiếu là Paper 26.3 build 273, Purpur 26.3 build 2661, Geyser-Spigot 2.12.1 build 1321 và Floodgate-Spigot 2.2.5 build 141. Xem `TESTING.md` để biết phạm vi xác minh của bản bàn giao.

## Resource pack Java PC

Để server gửi pack cho người chơi, đặt `Java-ResourcePack.zip` ở một URL HTTPS tải trực tiếp rồi cấu hình `server.properties` như sau. Thay URL mẫu và giá trị SHA-1 trước khi khởi động.

```properties
resource-pack=https://example.org/packs/Java-ResourcePack.zip
resource-pack-sha1=SHA1_CUA_FILE_ZIP
require-resource-pack=true
```

Lấy SHA-1 bằng PowerShell với `(Get-FileHash -Algorithm SHA1 .\Java-ResourcePack.zip).Hash.ToLower()`. Nếu đang gửi một pack hiện có, ghép thư mục `assets/namfurniture/` vào pack đó và dùng metadata tương thích với Java 26.3. Khi cài thủ công cho một client, chép ZIP vào `.minecraft/resourcepacks/` rồi kích hoạt trong Minecraft.

## Geyser và Floodgate cho Bedrock PE

1. Tải [Geyser-Spigot](https://geysermc.org/download?project=geyser) và [Floodgate-Spigot](https://geysermc.org/download?project=floodgate). Chép hai JAR vào `plugins/`. Khởi động một lần để sinh cấu hình rồi dừng server.
2. Chép các file theo bảng. Phần tên thư mục `Geyser-Spigot` phải khớp thư mục plugin đã tạo.

   | File trong bộ bàn giao | Đích trên server |
   | --- | --- |
   | `Geyser-Integration/extensions/NamFurniture-Geyser.jar` | `plugins/Geyser-Spigot/extensions/` |
   | `Geyser-Integration/mappings/namfurniture.json` | `plugins/Geyser-Spigot/custom_mappings/` |
   | `Bedrock-ResourcePack.mcpack` | `plugins/Geyser-Spigot/packs/` |

3. Trong cấu hình Geyser đã sinh, đặt `java.auth-type: floodgate`, giữ `enable-custom-content: true` và `force-resource-packs: true`. Dùng `bedrock.transport: nethernet` và `bedrock.port: 19132` hoặc cổng riêng của hosting. Với signaling tích hợp và `webrtc-port: 0`, mở cổng Geyser trên **cả TCP lẫn UDP**. Giữ `online-mode=true` trong Paper.
4. Khởi động lại. Console phải hiện thông báo `Connected NamFurniture Paper bridge` và `nf admin` phải báo Geyser đã kết nối. Mở Minecraft Bedrock, thêm server bằng địa chỉ và cổng Geyser, rồi đồng ý tải pack. Tài khoản PE có thể xuất hiện với tiền tố của Floodgate. Dùng đúng tên hiện trong danh sách người chơi khi chạy `nf give`.

Extension chạy cùng tiến trình Paper/Purpur với Geyser-Spigot. Cấu hình Geyser đặt ở proxy hoặc máy riêng cần một cơ chế kết nối khác. Hướng dẫn chính thức về cài đặt nằm tại [Geyser](https://geysermc.org/wiki/geyser/setup/), [Floodgate](https://geysermc.org/wiki/floodgate/setup/) và [resource pack](https://geysermc.org/wiki/geyser/packs/).

## Sử dụng

| Lệnh / thao tác | Chức năng |
| --- | --- |
| `/nf`, `/nf menu` | Mở danh mục. Có quyền `namfurniture.menu.claim` thì bấm để lấy một món. |
| `/nf give <player> <item> [amount]` | Cấp từ 1 đến 64 món cho người chơi online. Mặc định là 1. |
| Dùng vật phẩm vào mặt trên của nền | Đặt nội thất quay về phía người đặt. Bàn giáo viên cần nền cho cả phần nhô ra. |
| Chuột phải hoặc chạm nút tương tác vào ghế trống | Ngồi. Nhấn nhảy hoặc cúi để đứng dậy. |
| `/nf rotate` | Nhìn thẳng món đồ để xoay 90° theo chiều kim đồng hồ. |
| `/nf remove` | Nhìn thẳng món đồ để thu hồi. Vật phẩm sẽ rơi cạnh bạn nếu túi đồ đã đầy. |
| `/nf reload` | Tải lại cấu hình và kiểm tra các món trong chunk đang tải. |
| `/nf admin` | Xem số món đã lưu, số đang hiện và trạng thái Geyser. |

Mã vật phẩm gồm `school_desk`, `school_chair`, `teacher_desk`.

Người chơi mặc định có quyền `namfurniture.menu`, `namfurniture.place`, `namfurniture.sit`, `namfurniture.rotate` và `namfurniture.remove`. Hai lệnh cuối chỉ áp dụng với nội thất họ sở hữu. OP mặc định nhận `namfurniture.admin`, `namfurniture.give`, `namfurniture.reload` và `namfurniture.menu.claim`. File `plugins/NamFurniture/furniture.tsv` lưu nội thất theo UUID người đặt, UUID thế giới, tọa độ và hướng. Đưa file này vào bản sao lưu của server.

## Chỉnh model bằng Blockbench

1. Giải nén `Models-Source.zip`. Mở từng `.bbmodel` trong Blockbench. Texture được nhúng trong từng project và đi kèm dưới dạng PNG. Mỗi ô vật liệu dùng texture pixel-art 16×16 trong atlas riêng của model.
2. Dùng chế độ per-face UV. Tâm sàn của model nằm tại `[8, 0, 8]` trong source. Mặt trước theo hướng Z giảm. Giữ mỗi nhóm có tên riêng và dùng khối hộp. Khi sửa texture, dùng chức năng nhúng texture vào project trước khi lưu.
3. Trong mã nguồn, đặt file đã sửa vào `models/source/`, chạy `python tools/models.py` rồi `python tools/release.py --verify-only`. Script cập nhật Java JSON và Bedrock GEO cùng hai cây resource pack.
4. Nếu thay đổi kích thước ngoài hoặc cao độ mặt ghế, đồng bộ thông số trong `Furniture.java` và `BedrockFurniture.java`. Khi đổi pack đang phát cho người chơi, cập nhật SHA-1 của Java, tăng version trong Bedrock manifest và khởi động lại Geyser.

## Build và đóng gói

Yêu cầu JDK 25 và Python 3. Trên Windows dùng `gradlew.bat`. Trên Linux hoặc macOS dùng `./gradlew`.

```text
python tools/models.py
gradlew.bat clean build :geyser:build
python tools/release.py
```

`dist/` chứa các file bàn giao riêng lẻ. Script đóng gói tạo `HNMODEL.zip` ở thư mục chứa `NamFurniture/`.
