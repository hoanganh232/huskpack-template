<p align="center">
  <img src="docs/images/banner.jpg" alt="HuskPack — APK to Standalone iOS IPA (JIT-less)" width="100%" />
</p>

<h1 align="center">HuskPack — Chuyển đổi &amp; Tối ưu APK sang iOS IPA Không Cần JIT</h1>

<p align="center">
  <a href="https://github.com/Leviidev/Husk">
    <img src="https://img.shields.io/badge/Powered%20by-Leviidev%2FHusk-6366F1?style=flat&logo=github" alt="Powered by Leviidev/Husk" />
  </a>
  <a href="https://github.com/hoanganh232/huskpack-template/actions/workflows/build-template.yml">
    <img src="https://github.com/hoanganh232/huskpack-template/actions/workflows/build-template.yml/badge.svg" alt="Build HuskPack Template IPA" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%20%E2%86%92%20iOS%2026%2B-0EA5E9?style=flat" alt="Platform Windows to iOS" />
  <img src="https://img.shields.io/badge/JIT-Not%20Required%20(AOT%20v11)-10B981?style=flat" alt="JIT-less AOT" />
  <img src="https://img.shields.io/badge/iPhone%20SE%202-3%20GB%20RAM%20Optimized-8B5CF6?style=flat" alt="iPhone SE 2 Optimized" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-GPL--2.0--or--later-F59E0B?style=flat" alt="License GPL-2.0-or-later" />
  </a>
</p>

> [!NOTE]
> **Dự án gốc:** Nhánh **HuskPack** được phát triển dựa trên nền tảng đột phá của **[Leviidev/Husk](https://github.com/Leviidev/Husk)** — lõi chạy ứng dụng Android không cần JIT trên iOS.

**HuskPack** là bộ công cụ chạy trên **Windows** giúp phân tích, tối ưu bộ nhớ và chuyển đổi game Android (`.apk`, `.xapk`, `.apks`, `.apkm`) thành **một file `.ipa` iOS độc lập hoàn chỉnh**. Chỉ cần cài thẳng lên iPhone qua **Sideloadly / SideStore / AltStore** bằng Apple ID miễn phí rồi chạm biểu tượng game ngoài màn hình chính là chơi — **không cần bật JIT**, **không cần nhập chứng chỉ `.p12`**, và **không cần mua máy Mac**.

Repository **`huskpack-template`** này chứa [workflow GitHub Actions tự động](.github/workflows/build-template.yml) dùng để biên dịch miễn phí lõi **`HuskPack-Template-SingleGame.ipa`** trên máy chủ macOS của GitHub (~10 phút), tích hợp sẵn chế độ tự khởi chạy 1 chạm và toàn bộ các bản vá tương thích Android → iOS độc quyền của HuskPack.

> [!TIP]
> HuskPack được tinh chỉnh đặc biệt cho các dòng iPhone bộ nhớ giới hạn như **iPhone SE 2 (chip A13 Bionic, 3 GB RAM, 750p, iOS 26.5.2)** nhằm duy trì 60 FPS ổn định và ngăn iOS Jetsam tự động đóng game do tràn RAM.

---

## 1. Quy trình chuyển đổi 4 bước (A → Z)

<p align="center">
  <img src="docs/images/pipeline.jpg" alt="Quy trình chuyển đổi 4 bước của HuskPack" width="100%" />
</p>

```mermaid
flowchart LR
    A["File APK / XAPK Android"] --> B["1. Inspector & Optimizer (Python)"]
    B --> C["2. AOT Compiler (husk-elf2macho.exe)"]
    C --> D["3. Standalone IPA Packager"]
    D --> E["4. Auto Verifier (LIEF)"]
    E --> F["File .IPA 1 chạm cho iPhone"]
    G["Template.ipa (GitHub Actions macOS)"] --> D
```

1. **Phân tích & Tối ưu (`Inspector & Optimizer`):**
   - Nhận diện tự động Engine (**Unity IL2CPP / Mono, Cocos2d-x, Unreal Engine, Godot, libGDX**), kiểm tra ABI, Anti-cheat, LuaJIT/uLua và dự báo nguy cơ văng RAM (Jetsam).
   - Gộp Split APK (`.xapk`, `.apks`, `.apkm`), trích xuất OBB, cắt bỏ toàn bộ thư viện 32-bit/x86 thừa (`armeabi-v7a`, `x86`, `x86_64`).
   - Tự động hạ độ phân giải Texture 3D quá khổ (`UnityPy`) theo cấu hình từng đời máy (`<= 1024px` cho iPhone 3–4 GB RAM; tự động giữ nguyên 100% ảnh sprite 2D/atlas của Cocos2d-x) và tiêm cấu hình tiết kiệm VRAM vào `boot.config` / `DeviceProfiles.ini`.
   - Lưu thư viện `.so` và `resources.arsc` không nén (`ZIP_STORED`) để iOS ánh xạ `mmap` trực tiếp từ bộ nhớ lưu trữ, giảm mạnh RAM chiếm dụng.
2. **Biên dịch AOT Native ngay trên Windows (`husk-elf2macho.exe`):**
   - Biên dịch tĩnh bằng MinGW-w64 từ lõi AOT của [Leviidev/Husk](https://github.com/Leviidev/Husk) v3.5.1, chạy đa luồng kèm bộ nhớ đệm (`cache/aot_v11`).
   - Chuyển toàn bộ thư viện ARM64 ELF `.so` thành Mach-O `.dylib` chuẩn iOS (`HUSKAOT1 v11`, căn trang 4 KiB → 16 KiB) vượt qua kiểm duyệt chữ ký `AMFI` / `dyld` trên iOS 26+.
3. **Đóng gói `.ipa` độc lập 1 chạm (`Standalone Packager`):**
   - Kết hợp lõi `Template.ipa` (đã lược bỏ extension thừa `HuskJITHelper` & `HuskDownloadsWidget` để **tiết kiệm 2 App ID** cho tài khoản Apple ID miễn phí).
   - Gắn tên game, bộ biểu tượng iOS (`AppIcon`), hỗ trợ xoay ngang/dọc (`Info.plist`), bật `UIFileSharingEnabled` và cấu hình **tự động khởi chạy game ngay khi mở app** (`SingleGameLauncher.swift`).
4. **Kiểm tra tự động hậu đóng gói (`Auto Verifier`):**
   - Quét bằng `LIEF` xác thực header Mach-O, độ khớp hàm băm FNV-1a, cấu trúc `Info.plist` và toàn bộ `Frameworks/aot-v11-*.dylib` trước khi bàn giao file `.ipa`.

---

## 2. Kiến trúc thực thi & Tối ưu trên iPhone

<p align="center">
  <img src="docs/images/architecture.jpg" alt="Kiến trúc thực thi 4 lớp và tối ưu iPhone 3 GB RAM" width="100%" />
</p>

| Lớp kiến trúc | Vai trò chính | Lợi ích trên iPhone |
| :--- | :--- | :--- |
| **Android Game Engine** | Chạy trực tiếp logic game (Unity, Cocos2d-x, Unreal, Java/DEX) | Không cần viết lại mã nguồn game |
| **Android Bionic / JNI Layer** | Mô phỏng lời gọi hệ thống Android, quản lý tệp, HTTP, âm thanh & cảm ứng | Tương thích sâu với game & SDK thực tế |
| **16 KiB ARM64 AOT Native** | Mã máy ARM64 chuyển đổi trước thành `.dylib` ký sẵn lúc sideload | **Chạy tốc độ gốc, không cần bật JIT** |
| **Apple Metal + ANGLE GPU** | Chuyển lệnh OpenGL ES 2.0 / 3.0 của game sang **Apple Metal** | Hình ảnh mượt 60 FPS trên chip Apple Silicon |

---

## 3. Các bản vá lõi độc quyền tích hợp vĩnh viễn

Qua kiểm thử thực chiến trên **iPhone SE 2 (iOS 26.5.2)** với nhiều engine thực tế (Unity IL2CPP và Cocos2d-x 3.6), HuskPack đã vá vĩnh viễn 9 điểm nghẽn quan trọng trên nền Husk 3.5.1:

| # | Hạng mục | Vấn đề gốc trên iOS | Giải pháp trong HuskPack |
| :-: | :--- | :--- | :--- |
| 1 | **AOT `.rodata` Jump Table** | Văng `CODESIGNING: Invalid Page` khi bảng nhảy `switch` nằm trên trang trộn | Giữ nguyên trang `.rodata` chỉ đọc thay vì chuyển hướng nhầm sang `__DATA_2` |
| 2 | **AOT `br x18` Zero-Clobber** | Văng `SIGBUS` / `PC = 0x0` do nhân iOS xóa `x18` khi page-fault | Phân tích thanh ghi rỗi trên bản gốc `orig_w` (`pick_br_x18_reg`) để nhảy an toàn |
| 3 | **Chuẩn hóa FNV-1a Seed** | Lỗi đỏ `could not start` do lệch tên `aot-v11-<hash>` | Khớp tuyệt đối hạt giống 19 chữ số `1469598103934665603` với runtime iOS |
| 4 | **Unity 2017/2018 HTTP** | Lỗi `Malformed URL` với `UnityWebRequest.<init>` bản 5 tham số | Bổ sung hàm cầu nối `UWR_init5` trong `husk-tl-jni-http.c` |
| 5 | **Chống văng JNI SDK** | `NullReferenceException` khi gọi hàm SDK bên thứ 3 trả về `String` | Tự động trả về chuỗi rỗng an toàn `""` trong `husk-tl-jni.c` |
| 6 | **Bionic `NULL`-Safe `DIR*`** | Văng `SIGSEGV` tại `0x140` khi game gọi `readdir(NULL)` / `closedir(NULL)` | Chặn `NULL` chuẩn Android Bionic cho cả 7 hàm (`opendir`, `closedir`, `dirfd`, `rewinddir`, `readdir`, `readdir_r`, `scandir`) |
| 7 | **Sửa màn hình đen Cocos2d-x** | Gọi `onSurfaceCreated` trước layout → `nativeInit(0, 0)` tạo ma trận `NaN` | Đợi `GLSurfaceView` có kích thước thực (`onSizeChanged` + `surfaceChanged`) trước khi khởi tạo GL context |
| 8 | **Tối ưu Free Apple ID** | Tài khoản Apple ID miễn phí chỉ cho tối đa 3 App ID hoạt động | Gỡ bỏ `HuskJITHelper` & `HuskDownloadsWidget` + nhúng `.dylib` trần → **mỗi game chỉ tốn 1 App ID** |
| 9 | **Build macOS siêu tốc** | Cần máy Mac hoặc chờ >1 giờ biên dịch QEMU/ANGLE + nghẽn Homebrew | Dùng `macos-15-intel` + `XcodeGen` biên dịch sẵn + tự tải `MetalToolchain` (~10 phút miễn phí) |

---

## 4. Cấu hình tối ưu theo từng đời iPhone

| Cấu hình | Thiết bị phù hợp | Giới hạn Texture | Chiến lược RAM |
| :--- | :--- | :---: | :--- |
| **`iphone-se2`** *(Mặc định)* | iPhone SE 2 / XR / X / 8 Plus (3 GB RAM) | `1024 px` | Cân bằng nét 750p & chống Jetsam OOM |
| **`iphone-4gb`** | iPhone SE 3 / XS / 11 / 12 / 13 (4 GB RAM) | `1024 px` | Tiêu chuẩn mượt mà, hạ nhẹ tài nguyên thừa |
| **`iphone-6gb`** | iPhone 12 Pro / 13 Pro / 14 / 15 (6 GB RAM) | `2048 px` | Giữ chất lượng đồ họa cao |
| **`iphone-8gb`** | iPhone 15 Pro / 16 / 16 Pro (8 GB RAM+) | `4096 px` | Toàn bộ hiệu năng & chất lượng gốc |

---

## 5. Cách tự build `Template.ipa` miễn phí trên GitHub Actions

Bạn không cần mua máy Mac hay cài Xcode:

1. Mở tab **[Actions](../../actions/workflows/build-template.yml)** trong repository này.
2. Chọn workflow **Build HuskPack Single-Game Template IPA** → bấm **Run workflow** (nhánh `main`).
3. Chờ khoảng **10 phút** để GitHub tự tải lõi Husk 3.5.1, áp dụng toàn bộ 8 nhóm bản vá và biên dịch trên `macos-15-intel`.
4. Tải Artifact **`HuskPack-Template-SingleGame`** về máy Windows, giải nén và đặt tại:
   ```text
   D:\HuskPack\cache\Template.ipa
   ```
5. Mở **`Start-HuskPack-GUI.bat`** trên Windows, chọn file `.apk` / `.xapk` bất kỳ và bấm **Tạo file .IPA** (hoặc chạy CLI):
   ```powershell
   .\huskpack.bat pack "D:\Games\MyGame.apk" -o "output" --profile iphone-se2 --mode standalone
   ```
6. Kéo file `.ipa` vừa tạo vào **Sideloadly** để cài thẳng lên iPhone — chạm biểu tượng game và chơi mà **không cần bật JIT**!

---

## 6. Kết quả thử nghiệm thực tế trên iPhone SE 2 (iOS 26.5.2)

- **Chuyển đổi & nạp AOT không cần JIT:** Các thư viện ARM64 lớn (`libil2cpp.so` 51 MB, `libunity.so` 26 MB, `libcocos2dcpp.so` 42 MB) tải trực tiếp từ `Frameworks/aot-v11-*.dylib` với **0 lỗi chữ ký iOS**.
- **Hiệu năng & bộ nhớ:** Duy trì **60 FPS** ổn định liên tục, giữ dư **1.650 – 1.950 MiB RAM** trước ngưỡng Jetsam trên iPhone SE 2 (3 GB RAM).

---

## Giấy phép & Ghi nhận

Dự án được phát hành theo giấy phép **GNU General Public License v2.0 or later ([LICENSE](LICENSE))**, phát triển và mở rộng dựa trên lõi chuyển đổi AOT và lớp tương thích Android → iOS của dự án mã nguồn mở [Leviidev/Husk](https://github.com/Leviidev/Husk).
