# Âm Lịch – app xem lịch âm + widget (Android)

**Tính năng**
- Lịch tháng, mỗi ô hiện ngày dương và ngày âm (mùng 1 hiện dạng `1/10`, tháng nhuận có chữ `n`).
- Chạm vào ngày để xem chi tiết: thứ, ngày âm, can chi ngày / tháng / năm, ngày lễ.
- Vuốt trái/phải để đổi tháng, nút "Hôm nay" để quay về.
- Widget 4x2 (co giãn được) cho màn hình chính: ngày dương, ngày âm, can chi, ngày lễ. Tự cập nhật sau 0h.
- Không cần mạng, không xin quyền gì. Android 7.0 trở lên.

## Lấy file APK

### Cách 1: GitHub Actions (không cần cài gì)
1. Tạo repo mới trên GitHub, tải toàn bộ nội dung thư mục này lên (nhớ cả thư mục `.github`).
   Nếu `.github` không lên, tạo file thủ công tại đường dẫn `.github/workflows/build-apk.yml` rồi dán nội dung file cùng tên.
2. Vào tab **Actions** → **Build APK** → **Run workflow** (hoặc cứ push là tự chạy).
3. Chạy xong, mở lượt chạy đó, tải **AmLich-apk** ở mục Artifacts, giải nén ra `app-debug.apk`.

### Cách 2: Android Studio
Mở thư mục này → chờ Gradle sync → **Build > Build APK(s)**.
File nằm ở `app/build/outputs/apk/debug/app-debug.apk`.

### Cách 3: Dòng lệnh
Cần JDK 17 và Android SDK: `./gradlew assembleDebug`

## Cài đặt
Chép `app-debug.apk` vào điện thoại, mở lên, cho phép "cài từ nguồn không xác định" nếu máy hỏi.
Thêm widget: bấm nút trong app, hoặc nhấn giữ màn hình chính → Widget → **Âm Lịch**.

Ghi chú: đây là bản debug (đã ký bằng khóa debug, cài được ngay). Muốn đăng lên Google Play cần ký bản release.
