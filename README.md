<p align="center">
  <img src="docs/images/banner.jpg" alt="HuskPack — APK to Standalone iOS IPA (JIT-less)" width="100%" />
</p>

<h1 align="center">HuskPack — Chuyển đổi APK sang iOS IPA Không Cần JIT</h1>

<p align="center">
  <a href="https://github.com/Leviidev/Husk">
    <img src="https://img.shields.io/badge/Powered%20by-Leviidev%2FHusk-6366F1?style=flat&logo=github" alt="Powered by Leviidev/Husk" />
  </a>
  <a href="https://github.com/hoanganh232/huskpack-template/actions/workflows/build-template.yml">
    <img src="https://github.com/hoanganh232/huskpack-template/actions/workflows/build-template.yml/badge.svg" alt="Build HuskPack IPA" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%20%E2%86%92%20iOS-0EA5E9?style=flat" alt="Platform Windows to iOS" />
  <img src="https://img.shields.io/badge/JIT-Not%20Required%20(AOT%20v11)-10B981?style=flat" alt="JIT-less AOT" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-GPL--2.0--or--later-F59E0B?style=flat" alt="License GPL-2.0-or-later" />
  </a>
</p>

> [!NOTE]
> **Dự án gốc:** Nhánh **HuskPack** được phát triển dựa trên nền tảng đột phá của **[Leviidev/Husk](https://github.com/Leviidev/Husk)** — lõi chạy ứng dụng Android không cần JIT trên iOS.

**HuskPack** là công cụ trên **Windows** giúp chuyển đổi game Android (`.apk`, `.xapk`, `.apks`, `.apkm`) thành **một file `.ipa` iOS độc lập hoàn chỉnh** (ẩn hoàn toàn giao diện trung gian, tự lưu tiến trình chơi và giữ trọn kết nối mạng). Chỉ cần cài lên iPhone qua **Sideloadly / SideStore / AltStore** rồi chạm biểu tượng game là chơi ngay — **không cần bật JIT** và **không cần chứng chỉ `.p12`**.

---

## 1. Quy trình chuyển đổi 4 bước

<p align="center">
  <img src="docs/images/pipeline.jpg" alt="Quy trình chuyển đổi 4 bước của HuskPack" width="100%" />
</p>

```mermaid
flowchart LR
    A["File APK / XAPK"] --> B["1. Inspector & Optimizer"]
    B --> C["2. Windows ARM64 AOT"]
    C --> D["3. Standalone IPA Packager"]
    D --> E["4. Auto Verifier (LIEF)"]
    E --> F["Game iOS .IPA Độc lập"]
    G["Nhân Husk.ipa"] --> D
```

1. **Phân tích & Tối ưu (`Inspector & Optimizer`):** Nhận diện Engine (**Unity, Cocos2d-x, Unreal, Godot, libGDX**), gộp Split APK/OBB, cắt ABI 32-bit/x86 thừa, bảo toàn 100% tọa độ ảnh 2D/sprite atlas và lưu `.so`/`.arsc` không nén (`mmap`) để tiết kiệm RAM.
2. **Biên dịch AOT Native trên Windows (`husk-elf2macho.exe`):** Chuyển đổi trước toàn bộ thư viện ARM64 ELF `.so` sang Mach-O `.dylib` chuẩn iOS (`HUSKAOT1 v11`, căn trang 16 KiB).
3. **Đóng gói Game iOS Độc lập (`Standalone Packager`):** Dùng chung nhân **`Husk.ipa`**, gắn biểu tượng/tên riêng của game, mở thẳng vào màn hình game (ẩn 100% thanh công cụ & menu Husk) và chỉ tiêu tốn **1 App ID** trên Apple ID miễn phí.
4. **Kiểm định tự động (`Auto Verifier`):** Xác thực toàn bộ cấu trúc Mach-O, mã băm FNV-1a và `Info.plist` bằng `LIEF` trước khi xuất file `.ipa`.

---

## 2. Kiến trúc thực thi trên iOS

<p align="center">
  <img src="docs/images/architecture.jpg" alt="Kiến trúc thực thi 4 lớp trên iPhone" width="100%" />
</p>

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
| **Tiêu chuẩn** *(Mặc định)* | Retina 2x (`high`) | Cân bằng tốc độ 60 FPS, độ nét và ổn định RAM (giữ nguyên 100% ảnh 2D/atlas, tối ưu nhẹ texture 3D quá khổ) |
| **Toàn bộ hiệu năng và chất lượng gốc** | Gốc tối đa (`native`) | Giữ nguyên 100% chất lượng đồ họa & tài nguyên gốc, không thu gọn bất kỳ texture nào |

---

## Giấy phép & Ghi nhận

Phát hành theo giấy phép **GNU General Public License v2.0 or later ([LICENSE](LICENSE))**, phát triển và mở rộng dựa trên dự án mã nguồn mở **[Leviidev/Husk](https://github.com/Leviidev/Husk)**.
