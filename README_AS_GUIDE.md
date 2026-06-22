# HƯỚNG DẪN CÀI ĐẶT & CẤU HÌNH TRÊN ANDROID STUDIO
## Ứng dụng: Network Test Tool

Ứng dụng **Network Test Tool** là công cụ giúp các nhà phát triển mô phỏng điều kiện mạng kém (thêm độ trễ 200-500ms và rơi mất gói 30-50%) dành riêng cho một ứng dụng được chọn qua giao thức cục bộ `VpnService` bảo mật, giúp kiểm thử khả năng chịu tải và khả năng hồi phục của ứng dụng đó.

Sau đây là hướng dẫn chi tiết để mở, cấu hình, build APK và gỡ lỗi dự án này trên **Android Studio**.

---

### Phase 1: Chuẩn bị & Mở Dự án trong Android Studio

1. **Tải mã nguồn dại diện hoặc xuất dự án từ AI Studio:**
   - Trong giao diện AI Studio, chọn biểu tượng Settings (ở góc trên) -> chọn **Export Project as ZIP** hoặc đẩy lên **GitHub**.
   - Giải nén tệp ZIP vào một thư mục làm việc trên máy tính của bạn.

2. **Mở dự án trong Android Studio:**
   - Khởi động **Android Studio** (Khuyến nghị phiên bản Koala / Ladybug hoặc mới hơn).
   - Chọn **File** -> **Open...** -> Tìm đến thư mục chứa mã nguồn dự án vừa giải nén (có chứa tệp `build.gradle.kts` ở thư mục gốc).
   - Nhấn **OK** để mở.

3. **Chờ quá trình Đồng bộ Gradle (Gradle Sync):**
   - Android Studio sẽ tự động tải các dependencies cần thiết từ Maven Central và Google Maven. Quá trình này cần kết nối Internet và diễn ra trong từ 1-3 phút.
   - Khi thanh trạng thái hiển thị "Sync finished successfully", bạn đã sẵn sàng tiếp tục.

---

### Phase 2: Cấu hình Dự án (Nếu cần thay đổi)

#### 1. Định cấu hình SDK tối thiểu và mục tiêu
Các cấu hình này nằm tại `/app/build.gradle.kts`:
- **`compileSdk` & `targetSdk`**: Đặt là `36`.
- **`minSdk`**: Đặt là `24` (tương thích thiết bị từ Android 7.0 trở lên).

#### 2. Kích hoạt môi trường kiểm thử Emulator hoặc Thiết bị Thật
Vì `VpnService` cần can thiệp hệ thống và hiển thị Menu Nổi, bạn hãy chuẩn bị thiết bị kiểm thử:
- **Thiết bị thật (Khuyến nghị):** Bật **Developer Options** (Tùy chọn nhà phát triển) -> Bật **USB Debugging** (Gỡ lỗi USB) -> Kết nối máy tính qua cáp.
- **Emulator (Máy ảo):** Khởi tạo một thiết bị ảo từ **Device Manager** trong Android Studio (khuyến nghị Android API 30 đến 35).

---

### Phase 3: Cách Build xuất file APK

Để xuất tệp APK cài đặt độc lập phát cho các máy khác cài nghiệm, làm như sau:

#### Cách 1: Build APK Gỡ lỗi nhanh (Debug APK) - Phổ biến nhất khi Dev
1. Trong Android Studio, mở thanh công cụ phía trên.
2. Chọn **Build** -> **Build Bundle(s) / APK(s)** -> **Build APK(s)**.
3. Android Studio sẽ tiến hành biên dịch ứng dụng. Khi hoàn tất, một thông báo nổi (Pop-up) xuất hiện ở góc dưới bên phải với liên kết **"locate"**.
4. Bấm **locate** để mở thư mục chứa tệp `app-debug.apk` đã hoàn thiện.
   - *Đường dẫn mặc định:* `[Thư_mục_gốc]/app/build/outputs/apk/debug/app-debug.apk`

#### Cách 2: Run trực tiếp lên điện thoại/máy ảo
1. Chọn thiết bị của bạn ở ô chọn Thiết bị trên thanh công cụ.
2. Nhấn nút hình tam giác màu xanh lá **Run 'app'** (hoặc nhấn tổ hợp phím `Shift + F10`).
3. Ứng dụng sẽ được build và tự động kích hoạt khởi chạy trên màn hình thiết bị của bạn.

---

### Phase 4: Hướng dẫn Sử dụng Thao tác trên ứng dụng

Khi ứng dụng khởi chạy lần đầu:
1. **Cấp quyền Menu nổi (Vẽ trên ứng dụng khác):**
   - Bấm nút **HIỆN MENU NỔI** trên màn hình. Giao diện Cài đặt hệ thống của Android sẽ hiện ra.
   - Tìm ứng dụng **Network Test Tool** và gạt bật cho phép **"Hiển thị trên ứng dụng khác"** (Display over other apps).
   - Nhấn quay lại ứng dụng. Bạn sẽ thấy một vòng tròn mờ có viền xanh neon nổi lên cực đẹp. Bạn có thể tự do dùng ngón tay kéo thả di chuyển nó đến bất kỳ góc nào trên mép màn hình.
2. **Chọn Ứng dụng cần Test mạng kém:**
   - Trong danh sách ứng dụng ở dưới cùng, gõ tìm tên ứng dụng cần kiểm thử (ví dụ: trình duyệt Chrome, YouTube, hoặc dự án của bạn).
   - Chạm vào app đó để chọn ứng dụng mục tiêu.
3. **Cấu hình tham số độ trễ và mất gói:**
   - Kéo thanh trượt **Phạm vi độ trễ tối thiểu/tối đa** (mặc định 200 - 500ms).
   - Kéo thanh trượt **Tỷ lệ rơi mất gói tin** (mặc định 35%).
4. **Bật Bật/Tắt VPN Mô phỏng:**
   - Bấm nút **KÍCH HOẠT** từ màn hình chính, hoặc di chuyển sang ứng dụng mục tiêu của bạn, sau đó chỉ cần chạm nhẹ vào **Menu Nổi (gạt sang ON)**.
   - Thiết bị sẽ yêu cầu cấp quyền kết nối VPN. Bấm **Đồng ý/OK**.
   - Lúc này, toàn bộ lưu lượng mạng của ứng dụng mục tiêu bạn đã chọn sẽ lập tức chịu ảnh hưởng bởi thuật toán làm trễ và làm mất gói tự động của VPN. Các app khác vẫn dùng mạng ổn định bình thường.
   - Bấm vào biểu tượng mờ nổi tròn gạt sang **OFF** để tắt can thiệp mạng ngay lập tức, đưa mạng trở về trạng thái bình thường.

---
*Chúc bạn kiểm thử ứng dụng thuận lợi và tối ưu hóa tốt khả năng chịu tải của các sản phẩm!*
