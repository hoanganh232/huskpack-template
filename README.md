![HuskPack — Chuyển đổi APK sang IPA độc lập không cần JIT cho iPhone](docs/images/banner.jpg)

# HuskPack — Chuyển đổi APK sang iOS IPA Không Cần JIT

> [!NOTE]
> **Dự án gốc:** Nhánh **HuskPack** được phát triển dựa trên nền tảng đột phá của **[Leviidev/Husk](https://github.com/Leviidev/Husk)** — lõi chạy ứng dụng Android không cần JIT trên iOS.

**HuskPack** chia thành **2 thành phần gọn nhẹ** trên Windows:
1. **`Husk.ipa`**: Bản Husk cài trực tiếp trên iPhone để chạy các game APK (tích hợp toàn bộ các bản vá tương thích mới nhất).
2. **`Chuyen-APK-sang-iOS.bat`**: Công cụ lấy chính `Husk.ipa` làm nhân để chuyển đổi bất kỳ file `.apk` / `.xapk` nào thành **1 file `.ipa` game iOS độc lập** (ẩn hoàn toàn giao diện Husk, tự lưu tiến trình chơi và giữ nguyên kết nối mạng).

---

## 1. Quy trình chuyển đổi 4 bước

![Quy trình chuyển đổi 4 bước của HuskPack](docs/images/pipeline.jpg)

```mermaid
flowchart LR
    A["File APK / XAPK"] --> B["1. Inspector & Optimizer"]
    B --> C["2. Windows ARM64 AOT"]
    C --> D["3. Standalone IPA Packager"]
    D --> E["4. Auto Verifier (LIEF)"]
    E --> F["Game iOS .IPA Độc lập"]
    G["Nhân Husk.ipa"] --> D
```

1. **Phân tích & Tối ưu:** Nhận diện Engine (**Unity, Cocos2d-x, Unreal, Godot, libGDX**), gộp Split APK/OBB, cắt ABI 32-bit/x86 thừa, bảo toàn 100% tọa độ ảnh 2D/sprite atlas và lưu `.so`/`.arsc` không nén (`mmap`).
2. **Biên dịch AOT Native trên Windows (`bin/husk-elf2macho.exe`):** Chuyển đổi toàn bộ thư viện ARM64 ELF `.so` sang Mach-O `.dylib` chuẩn iOS (`HUSKAOT1 v11`, căn trang 16 KiB).
3. **Đóng gói Game iOS Độc lập:** Gắn biểu tượng/tên riêng của game, mở thẳng vào màn hình game (ẩn 100% thanh công cụ & menu Husk) và chỉ tốn **1 App ID** trên Apple ID miễn phí.
4. **Kiểm định tự động:** Xác thực cấu trúc Mach-O, mã băm FNV-1a và `Info.plist` bằng `LIEF`.

---

## 2. Kiến trúc thực thi trên iOS

![Kiến trúc thực thi 4 lớp trên iPhone](docs/images/architecture.jpg)

| Lớp kiến trúc | Vai trò chính | Lợi ích trên iPhone |
| :--- | :--- | :--- |
| **Android Game Engine** | Chạy trực tiếp logic game (Unity, Cocos2d-x, Unreal, Java/DEX) | Không cần viết lại mã nguồn game |
| **Android Bionic / JNI Layer** | Mô phỏng hệ thống tệp (lưu save bền vững), mạng HTTP/Socket, âm thanh & cảm ứng | Tương thích sâu với game thực tế |
| **16 KiB ARM64 AOT Native** | Mã máy ARM64 chuyển đổi trước thành `.dylib` ký sẵn khi cài đặt | **Chạy tốc độ gốc, không cần bật JIT** |
| **Apple Metal + ANGLE GPU** | Chuyển lệnh OpenGL ES 2.0 / 3.0 sang **Apple Metal** | Hiển thị sắc nét 60 FPS trên GPU Apple |

---

## 3. Các nâng cấp kỹ thuật trọng tâm

| Hạng mục | Cải tiến trong HuskPack |
| :--- | :--- |
| **AOT ARM64 Chuẩn xác** | Sửa lỗi bảng nhảy chỉ đọc `.rodata` (`Invalid Page`), xử lý nhảy thanh ghi `br x18` không ghi đè dữ liệu sống và chuẩn hóa hạt giống băm FNV-1a |
| **Tương thích Bionic & JNI** | Chặn an toàn con trỏ `NULL` cho toàn bộ 7 hàm thư mục Bionic (`readdir`, `closedir`...), hỗ trợ `UnityWebRequest` 5 tham số (Unity 2017/2018) và chuỗi rỗng an toàn cho SDK phụ |
| **Đồ họa & Khởi chạy Game** | Đợi `GLSurfaceView` hoàn tất kích thước trước khi gọi `onSurfaceCreated` (tránh màn hình đen Cocos2d-x), vào thẳng game ở tầng gốc không qua `TabView` và chặn cử chỉ vuốt mép trái gây thoát nhầm |
| **Giao diện Game Thuần khiết** | Ẩn 100% thanh điều khiển, thông báo 3 ngón tay và giao diện Husk ở chế độ `.ipa` độc lập; tự động cập nhật dữ liệu game mới mà vẫn giữ nguyên file save cũ |

---

## 4. Hai chế độ cấu hình game APK

| Cấu hình | Độ phân giải | Mô tả |
| :--- | :---: | :--- |
| **Tiêu chuẩn** *(Mặc định)* | Độ phân giải gốc (`native`) | Độ phân giải gốc Native siêu nét ở 60 FPS, giữ nguyên 100% ảnh 2D/atlas, tối ưu nhẹ texture 3D quá khổ |
| **Toàn bộ hiệu năng và chất lượng gốc** | Gốc tối đa (`native`) | Giữ nguyên 100% chất lượng đồ họa & tài nguyên gốc, không thu gọn bất kỳ texture nào |

---

## Giấy phép & Ghi nhận

Phát hành theo giấy phép **GNU General Public License v2.0 or later ([LICENSE](LICENSE))**, phát triển và mở rộng dựa trên dự án mã nguồn mở **[Leviidev/Husk](https://github.com/Leviidev/Husk)**.
