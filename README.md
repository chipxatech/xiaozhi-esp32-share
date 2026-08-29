# XiaoZhi AI ESP32 - Trợ Lý AI Giọng Nói Thông Minh
### Dự Án Nguồn Mở Chia Sẻ & Việt Hóa Toàn Diện Bởi CÔNG TY TNHH CÔNG NGHỆ CHIPXA

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Chipxa Store](https://img.shields.io/badge/Gian%20H%C3%A0ng-chipxa.com%2Fsan--pham-007EC6.svg)](https://chipxa.com/san-pham)
[![Facebook Group](https://img.shields.io/badge/Facebook%20Group-C%E1%BB%99ng%20%C4%90%E1%BB%93ng%20Ph%E1%BA%A7n%20C%E1%BB%A9ng%20M%C3%A3%20Ngu%E1%BB%93n%20M%E1%BB%9F%20VN-1877F2.svg)](https://www.facebook.com/groups/1050735621215972)
[![Support Email](https://img.shields.io/badge/Email-opensource%40chipxa.vn-green.svg)](mailto:opensource@chipxa.vn)
[![Hotline](https://img.shields.io/badge/Hotline-0929.000.082-red.svg)](tel:0929000082)

<p align="center">
  <a href="https://github.com/chipxatech/xiaozhi-esp32-share/archive/refs/heads/main.zip">
    <img src="https://img.shields.io/badge/⚡_TẢI_VỀ_DỰ_ÁN_NHANH_(ZIP)-DOWNLOAD_NOW-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="Tải Về Dự Án Nhanh (ZIP)" height="42">
  </a>
  &nbsp;&nbsp;
  <a href="https://chipxa.com/san-pham">
    <img src="https://img.shields.io/badge/🛒_GIAN_HÀNG_LINH_KIỆN_VẬT_TƯ-CHIPXA.COM-007EC6?style=for-the-badge&logo=shopping-cart&logoColor=white" alt="Gian Hàng Linh Kiện & Vật Tư Chipxa.com" height="42">
  </a>
  &nbsp;&nbsp;
  <a href="https://www.facebook.com/groups/1050735621215972">
    <img src="https://img.shields.io/badge/👥_NHÓM_FACEBOOK-HỖ_TRỢ_KỸ_THUẬT-1877F2?style=for-the-badge&logo=facebook&logoColor=white" alt="Nhóm Facebook Hỗ Trợ Kỹ Thuật" height="42">
  </a>
</p>

---

## 📖 Giới thiệu Dự án

Nhằm thúc đẩy cộng đồng Maker, kỹ sư IoT và lập trình viên AI tại Việt Nam tiếp cận dễ dàng hơn với các công nghệ phần cứng trí tuệ nhân tạo tiên tiến, **CÔNG TY TNHH CÔNG NGHỆ CHIPXA** trân trọng chia sẻ và phát triển bản tài liệu hướng dẫn Việt hóa toàn diện cho dự án **XiaoZhi AI ESP32** (Tiểu Trí AI).

**XiaoZhi AI** là một dự án phần cứng AI mã nguồn mở cho phép biến vi điều khiển ESP32 thành một trợ lý ảo giọng nói hai chiều thông minh:
- Tương tác giọng nói thời gian thực với các mô hình ngôn ngữ lớn (LLM) hàng đầu thế giới như **DeepSeek**, **Qwen**, **ChatGPT (OpenAI)**, **Claude**, v.v.
- Tích hợp giao thức **MCP (Model Context Protocol)** cho phép AI không chỉ trò chuyện mà còn trực tiếp điều khiển các thiết bị ngoại vi, thiết bị nhà thông minh (Smart Home), robot, máy tính và tự động hóa tác vụ phần cứng.

<p align="center">
  <img src="docs/mcp-based-graph.jpg" alt="Hệ sinh thái điều khiển qua MCP" width="500">
</p>

---

## 🌟 Tính Năng Nổi Bật

- 🎙️ **Tương tác Giọng nói Thời gian thực (Real-time Full-duplex Audio)**: Độ trễ phản hồi cực thấp nhờ kiến trúc luồng kết hợp Streaming ASR (Nhận diện giọng nói) + LLM (Xử lý ngôn ngữ lớn) + TTS (Chuyển văn bản thành giọng nói) cùng chuẩn nén âm thanh OPUS chất lượng cao.
- ⚡ **Đánh thức Giọng nói Ngoại tuyến (Offline Wake Word)**: Tích hợp thư viện [ESP-SR](https://github.com/espressif/esp-sr), nhận diện từ khóa đánh thức ngay trên chip mà không cần kết nối mạng.
- 👤 **Nhận diện Người nói (Speaker Recognition)**: Tự động phân biệt và nhận diện giọng nói của từng thành viên trong gia đình qua [3D-Speaker](https://github.com/modelscope/3D-Speaker).
- 🌐 **Kết nối Mạng Đa dạng**: Hỗ trợ kết nối qua **Wi-Fi** (2.4GHz) hoặc Module **4G LTE Cat.1** (ML307) giúp thiết bị hoạt động linh hoạt ngoài trời hoặc khi mất điện.
- 📡 **Hai Giao thức Truyền thông Hiện đại**: Tùy chọn chạy qua [WebSocket](docs/websocket.md) chuẩn hóa hoặc [MQTT + UDP](docs/mqtt-udp.md) tối ưu hóa độ trễ âm thanh.
- 🤖 **Điều khiển Phần cứng qua MCP (Model Context Protocol)**:
  - **MCP Phía Thiết bị**: AI có thể tự động bật/tắt đèn, xoay góc servo robot, chỉnh âm lượng loa, đổi độ sáng màn hình, đọc cảm biến GPIO.
  - **MCP Phía Đám mây**: Tra cứu dữ liệu thời tiết, tìm kiếm tri thức chuyên sâu, gửi nhận email, tương tác phần mềm máy tính.
- 🖥️ **Màn hình Hiển thị Sinh động**: Hỗ trợ nhiều loại màn hình LCD/OLED (ST7789, ILI9341, v.v.), hiển thị bộ biểu cảm cảm xúc (Emojis), phụ đề tiếng Việt và hình nền tùy biến.
- 🔋 **Quản lý Nguồn điện Thông minh**: Hiển thị dung lượng pin, tự động chuyển sang chế độ ngủ tiết kiệm điện (Light Sleep/Deep Sleep).
- 🚀 **Hỗ trợ Đa Nền tảng Chip**: Tối ưu hóa cho ESP32-S3, ESP32-C3, ESP32-C6 và dòng chip hiệu năng cao ESP32-P4.

---

## 📸 Bộ Sưu Tập Phần Cứng Hỗ Trợ (Hardware Gallery)

XiaoZhi AI hỗ trợ hơn 70+ thiết kế phần cứng từ các mẫu tự làm (DIY trên Breadboard) đến các bo mạch thương mại và robot hoàn thiện:

### 🌟 1. Các Mẫu Phần Cứng Thế Hệ V1 (Hardware Version 1)

<div align="center">
  <img src="docs/v1/wiring2.jpg" alt="Mô hình Breadboard V1" width="700" />
  <p><em>Sơ đồ nối dây tự làm trợ lý XiaoZhi AI trên Breadboard (Thế hệ V1)</em></p>
</div>

| Bo Mạch LiChuang S3 | Espressif ESP32-S3-BOX3 | M5Stack CoreS3 | M5Stack AtomS3R |
|:---:|:---:|:---:|:---:|
| <img src="docs/v1/lichuang-s3.jpg" width="180" /> | <img src="docs/v1/espbox3.jpg" width="180" /> | <img src="docs/v1/m5cores3.jpg" width="180" /> | <img src="docs/v1/atoms3r.jpg" width="180" /> |
| **MagiClick 2.4** | **Waveshare Touch AMOLED** | **LILYGO T-Circle-S3** | **XiaGe Mini C3** |
| <img src="docs/v1/magiclick.jpg" width="180" /> | <img src="docs/v1/waveshare.jpg" width="180" /> | <img src="docs/v1/lilygo-t-circle-s3.jpg" width="180" /> | <img src="docs/v1/xmini-c3.jpg" width="180" /> |
| **Dây Chuyền AI CuiCan** | **Movecall Moji S3** | **WMnologo XingZhi 1.54** | **WMnologo XingZhi 0.96** |
| <img src="docs/v1/movecall-cuican-esp32s3.jpg" width="180" /> | <img src="docs/v1/movecall-moji-esp32s3.jpg" width="180" /> | <img src="docs/v1/wmnologo_xingzhi_1.54.jpg" width="180" /> | <img src="docs/v1/wmnologo_xingzhi_0.96.jpg" width="180" /> |
| **SenseCAP Watcher** | **Chó Robot ESP-HI** | **Robot ESP SparkBot** | **Robot Otto & ElectronBot** |
| <img src="docs/v1/sensecap_watcher.jpg" width="180" /> | <img src="docs/v1/esp-hi.jpg" width="180" /> | <img src="docs/v1/esp-sparkbot.jpg" width="180" /> | <img src="docs/v1/electron-bot.png" width="180" /> |

---

### 🏛️ 2. Các Mẫu Phần Cứng Thế Hệ V0 (Hardware Version 0)

<div align="center">
  <img src="docs/v0/wiring.jpg" alt="Mô hình nối dây Breadboard V0" width="700" />
  <p><em>Sơ đồ nối dây thử nghiệm nguyên bản (Thế hệ V0)</em></p>
</div>

| ESP32 Breadboard V0 | LiChuang ESP32-S3 V0 | ESP32-S3-BOX3 V0 |
|:---:|:---:|:---:|
| <img src="docs/v0/ESP32-BreadBoard.jpg" width="230" /> | <img src="docs/v0/lichuang-s3.jpg" width="230" /> | <img src="docs/v0/esp32s3-box3.jpg" width="230" /> |
| **M5Stack CoreS3 V0** | **AtomS3R + Echo Base** | **AtomMatrix + Echo Base** |
| <img src="docs/v0/m5stack-cores3.jpg" width="230" /> | <img src="docs/v0/atoms3r-echo-base.jpg" width="230" /> | <img src="docs/v0/AtomMatrix-echo-base.jpg" width="230" /> |
| **MagiClick 2.4 V0** | **Waveshare Touch AMOLED 1.8** | **Sơ Đồ Đấu Nối DIY** |
| <img src="docs/v0/magiclick-2p4.jpg" width="230" /> | <img src="docs/v0/waveshare-esp32-s3-touch-amoled-1.8.jpg" width="230" /> | <img src="docs/v0/wiring.jpg" width="230" /> |

---

## 📁 Cấu Trúc Thư Mục Dự Án (Project Structure)

Dự án được tổ chức theo cấu trúc module rõ ràng, tối ưu cho việc mở rộng và bảo trì:

```
xiaozhi-esp32/
├── docs/                        # 📚 Toàn bộ tài liệu kỹ thuật chuyên sâu bằng Tiếng Việt
│   ├── v0/                      # Hình ảnh tư liệu phần cứng thế hệ V0
│   ├── v1/                      # Hình ảnh tư liệu phần cứng thế hệ V1
│   ├── blufi.md                 # Hướng dẫn cấu hình WiFi qua Bluetooth (BluFi)
│   ├── code_style.md            # Quy chuẩn viết mã nguồn Clang-format
│   ├── custom-board.md          # Hướng dẫn tạo bo mạch phần cứng tùy chỉnh
│   ├── mcp-protocol.md          # Đặc tả chi tiết luồng giao thức MCP (JSON-RPC 2.0)
│   ├── mcp-usage.md             # Hướng dẫn lập trình điều khiển IoT qua MCP
│   ├── mqtt-udp.md              # Giao thức truyền thông kết hợp MQTT + UDP
│   └── websocket.md             # Giao thức truyền thông WebSocket chi tiết
│
├── main/                        # 💻 Toàn bộ mã nguồn C++ chính của firmware ESP32
│   ├── main.cc                  # Điểm khởi chạy chương trình (hàm app_main)
│   ├── application.cc / .h      # Quản lý vòng đời ứng dụng, kết nối và luồng âm thanh
│   ├── device_state.h           # Định nghĩa các trạng thái hoạt động của thiết bị
│   ├── mcp_server.cc / .h       # Máy chủ MCP trên thiết bị, đăng ký & thực thi công cụ IoT
│   ├── ota.cc / .h              # Trình quản lý nâng cấp firmware từ xa (OTA)
│   ├── settings.cc / .h         # Đọc/ghi cấu hình lưu trữ trong bộ nhớ NVS Flash
│   ├── system_info.cc / .h      # Đọc thông số pin, điện áp, xung nhịp, dung lượng RAM
│   │
│   ├── boards/                  # 🔌 Driver và cấu hình cho hơn 70+ loại bo mạch phần cứng
│   │   ├── common/              # Các component dùng chung (nút bấm, núm xoay, quản lý pin)
│   │   ├── bread-compact-wifi/  # Cấu hình bo mạch mẫu cắm breadboard tự làm (DIY)
│   │   ├── esp-box-3/           # Bo mạch Espressif ESP32-S3-BOX-3
│   │   ├── m5stack-cores3/      # Bo mạch M5Stack CoreS3
│   │   ├── waveshare/           # Các dòng bo mạch của Waveshare
│   │   └── ...                  # Rất nhiều cấu hình bo mạch thương mại khác
│   │
│   ├── codecs/                  # 🔊 Driver điều khiển các chip âm thanh (Audio Codec)
│   │   ├── es8311_audio_codec.h # Codec ES8311 (phổ biến nhất)
│   │   ├── es8388_audio_codec.h # Codec ES8388 (2 kênh Audio DAC/ADC)
│   │   ├── no_audio_codec.h     # Giao tiếp I2S trực tiếp (MAX98357A + INMP441)
│   │   └── box_audio_codec.h    # Cụm mic array ES7210 trên bo ESP-Box
│   │
│   ├── display/                 # 🖥️ Hệ thống điều khiển màn hình và giao diện
│   │   ├── lcd_display.cc / .h  # Driver màn hình LCD SPI (ST7789, ILI9341...)
│   │   ├── oled_display.cc / .h # Driver màn hình OLED I2C (SSD1306)
│   │   ├── emote_display.cc     # Xử lý hiển thị biểu cảm cảm xúc (Emotes)
│   │   └── lvgl_display/        # Thư viện đồ họa LVGL & xử lý giải mã ảnh GIF/Emoji
│   │
│   ├── led/                     # 💡 Điều khiển đèn LED trạng thái & LED RGB WS2812
│   └── protocols/               # 📡 Hiện thực giao thức mạng WebSocket / MQTT
│
├── partitions/                  # 🗂️ Bảng phân vùng bộ nhớ Flash (Partition Tables)
│   └── v2/                      # Bảng phân vùng thế hệ 2 (4MB, 8MB, 16MB, 32MB có phân vùng Assets)
│
├── scripts/                     # 🛠️ Bộ công cụ Python hỗ trợ phát triển & đóng gói
│   ├── release.py               # Script tự động biên dịch và đóng gói firmware theo từng bo mạch
│   ├── spiffs_assets/           # Công cụ đóng gói phân vùng tài nguyên assets.bin (font, emoji)
│   ├── p3_tools/                # Công cụ chuyển đổi & phát âm thanh định dạng P3 (Opus)
│   ├── ogg_converter/           # Chuyển đổi hàng loạt âm thanh OGG
│   ├── Image_Converter/         # Chuyển đổi hình ảnh giao diện sang mã C cho LVGL
│   └── acoustic_check/          # Công cụ GUI phân tích sóng âm thu từ mic qua UDP
│
├── sdkconfig.defaults*          # ⚙️ File cấu hình SDK mặc định cho các dòng chip ESP32/S3/C3/P4
├── CMakeLists.txt               # Cấu hình biên dịch CMake của toàn dự án
└── README.md                    # Tài liệu hướng dẫn sử dụng tiếng Việt
```

---

## 💡 Giải Thích Chi Tiết Cách Dùng & Tùy Biến

### 1. Cách Chọn và Sử Dụng Bo Mạch Có Sẵn
Nếu bạn đang sử dụng một trong 70+ bo mạch phần cứng có sẵn (ví dụ bo mạch cắm Breadboard DIY hoặc ESP32-S3 Box):
1. Chạy lệnh: `idf.py menuconfig`
2. Tìm đến mục: `Xiaozhi Assistant -> Board Type`
3. Chọn mẫu bo mạch tương ứng với phần cứng của bạn (ví dụ: `Bread Compact WiFi` hoặc `Espressif ESP32-S3-BOX3`).
4. Lưu cấu hình (`S`) và thoát (`Q`), sau đó gõ `idf.py build flash monitor` để nạp.

---

### 2. Cách Tạo Bo Mạch Tùy Chỉnh (Custom Board)
Khi bạn tự thiết kế mạch PCB riêng có sơ đồ chân khác:
1. Tạo thư mục mới tại `main/boards/my-board/`.
2. Tạo 3 tệp cơ bản:
   - `config.h`: Khai báo chân GPIO cho I2S âm thanh, chân SPI màn hình, chân nút bấm, v.v.
   - `my_board.cc`: Kế thừa lớp `WifiBoard`, khởi tạo codec âm thanh và màn hình qua `DECLARE_BOARD(MyBoard)`.
   - `config.json`: Khai báo loại chip mục tiêu (`esp32s3`), kích thước Flash và bảng phân vùng.
3. Đăng ký bo mạch vào `main/Kconfig.projbuild` và `main/CMakeLists.txt`.  
👉 *Xem hướng dẫn chi tiết từng bước tại [docs/custom-board.md](docs/custom-board.md).*

---

### 3. Cách Thêm Lệnh Điều Khiển Ngoại Vi IoT Qua MCP
Bạn muốn AI ra lệnh bật/tắt rơ le, điều khiển đèn LED RGB, xoay góc Servo hoặc đọc cảm biến:
Mở file mã nguồn của bo mạch (ví dụ `my_board.cc`), trong hàm `InitializeTools()` thêm đoạn mã:

```cpp
void InitializeTools() {
    auto& mcp = McpServer::GetInstance();

    // Đăng ký lệnh bật/tắt thiết bị để AI tự động gọi khi người dùng yêu cầu:
    mcp.AddTool("self.relay.set_power",
        "Bật hoặc tắt nguồn thiết bị rơ-le",
        PropertyList({
            Property("power", kPropertyTypeBoolean, "Trạng thái bật (true) hoặc tắt (false)")
        }),
        [this](const PropertyList& params) -> ReturnValue {
            bool power = params["power"].value<bool>();
            gpio_set_level(RELAY_GPIO_PIN, power ? 1 : 0);
            return true; // Trả về kết quả thành công cho AI
        });
}
```
👉 *Xem hướng dẫn chi tiết về MCP tại [docs/mcp-usage.md](docs/mcp-usage.md).*

---

### 4. Cách Tùy Chỉnh Phông Chữ Tiếng Việt, Biểu Cảm (Emoji) & Âm Thanh
- **Phông chữ hiển thị**: Dự án hỗ trợ phông chữ nén hiển thị tiếng Việt mượt mà trên LVGL.
- **Tạo phân vùng Assets mới**: Sử dụng script Python trong thư mục `scripts/spiffs_assets/`:
  ```bash
  cd scripts/spiffs_assets
  python build.py --text_font ../../components/xiaozhi-fonts/build/font_puhui_common_20_4.bin --emoji_collection ../../components/xiaozhi-fonts/build/emojis_64/
  ```
  Lệnh trên sẽ xuất ra tệp `assets.bin` để nạp vào địa chỉ `0x800000` của bộ nhớ Flash.

---

### 5. Cách Biên Dịch & Đóng Gói Tự Động Bằng `release.py`
Dự án tích hợp sẵn script Python đóng gói firmware tự động chuyên nghiệp:
```bash
# Đóng gói firmware tự động cho một bo mạch cụ thể:
python scripts/release.py bread-compact-wifi
```
Script sẽ tự động đọc cấu hình trong `config.json`, biên dịch mã nguồn và đóng gói trọn bộ file `.bin` hoàn chỉnh vào thư mục `dist/` sẵn sàng để phân phối.

---

## 🛠️ Danh Sách Linh Kiện, Dụng Cụ & Mua Hàng Tại CHIPXA STORE

Để tự tay lắp ráp hoặc phát triển một trợ lý XiaoZhi AI, bạn cần chuẩn bị các thành phần phần cứng cơ bản sau:

| STT | Thành Phần Linh Kiện / Vật Tư | Gợi Ý Sản Phẩm Phổ Biến | Chức Năng & Ứng Dụng |
|:---:|:---|:---|:---|
| 1 | **Bo mạch Vi điều khiển** | ESP32-S3 N16R8 / ESP32-WROOM-32E | Bộ xử lý trung tâm, xử lý âm thanh AI & kết nối WiFi |
| 2 | **Mạch Giải mã Âm thanh (Audio Codec)** | ES8311, MAX98357A (DAC) + INMP441 (Mic I2S) | Thu âm mic và phát âm thanh chất lượng cao |
| 3 | **Microphone** | INMP441 / ICS-43434 / Mic màng tích hợp | Thu giọng nói người dùng độ nhạy cao |
| 4 | **Loa (Speaker)** | Loa 4Ω 3W hoặc 8Ω 2W (khoang âm thanh kín) | Phát giọng nói của trợ lý ảo AI |
| 5 | **Màn hình hiển thị (Display)** | LCD ST7789 (1.54 inch / 2.0 inch / 2.4 inch SPI) | Hiển thị biểu cảm cảm xúc và phụ đề trò chuyện |
| 6 | **Nguồn & Pin** | Pin Li-ion 3.7V 18650/Lipo + Mạch sạc TP4056 / AXP2101 | Cấp nguồn cho thiết bị hoạt động di động |
| 7 | **Vật Tư Tiêu Hao & Hàn Mạch** | Thiếc hàn không chì 0.8mm, Kem thiếc SMT, Nhựa thông Flux | Gia công, hàn nối linh kiện chắc chắn, chống nhiễu |
| 8 | **Thiết Bị & Module Mở Rộng** | Chipxa AI Module Pro, Smart Cam, Smart Node | Mở rộng thị giác máy tính AI và điều khiển IoT |

> [!TIP]
> 🛒 **Đặt mua linh kiện, Module, Dụng cụ thiết bị và Vật tư tiêu hao chính hãng tại Gian Hàng CHIPXA:**  
> Quý khách hàng và các bạn lập trình viên có thể truy cập gian hàng trực tuyến **[https://chipxa.com/san-pham](https://chipxa.com/san-pham)** hoặc liên hệ Hotline kỹ thuật **0929.000.082** để được tư vấn chọn linh kiện chuẩn, tương thích 100% và nhận tài liệu hướng dẫn đấu nối chi tiết.

---

## 🚀 Hướng Dẫn Tải Về, Nạp Firmware & Cài Đặt (A - Z)

### 📥 1. Tải Nhanh Mã Nguồn Dự Án (Quick Download)

Bạn có thể tải toàn bộ mã nguồn, cấu hình và tài liệu của dự án về máy tính chỉ với 1 cú nhấp chuột:

<div align="center">
  <a href="https://github.com/chipxatech/xiaozhi-esp32-share/archive/refs/heads/main.zip">
    <img src="https://img.shields.io/badge/👉_BẤM_VÀO_ĐÂY_ĐỂ_TẢI_DỰ_ÁN_(.ZIP)-CLICK_TO_DOWNLOAD-2ea44f?style=for-the-badge&logo=icloud&logoColor=white" alt="Download Project ZIP" height="45" />
  </a>
  <p><em>(Tải file ZIP trực tiếp về máy tính - Không cần cài đặt Git)</em></p>
</div>

Hoặc tải qua Git Command Line:
```bash
git clone https://github.com/chipxatech/xiaozhi-esp32-share.git
cd xiaozhi-esp32-share
```

---

### Cách 1: Nạp Firmware Trực Tiếp (Dành Cho Người Mới - Không Cần Cài Môi Trường Code)

Dành cho các bạn muốn trải nghiệm nhanh thiết bị mà không cần cài đặt môi trường lập trình phức tạp:

1. **Chuẩn bị file Firmware**: Tải các file `.bin` đã được biên dịch sẵn phù hợp với loại bo mạch của bạn.
2. **Cài đặt Driver nạp**: Đảm bảo máy tính đã cài đặt driver cổng COM (CH340, CP2102 hoặc ESP USB JTAG).
3. **Sử dụng công cụ nạp**:
   - Sử dụng phần mềm **Espressif Flash Download Tool** (trên Windows).
   - Chọn chip tương ứng (ví dụ: `ESP32-S3`), chế độ `develop`.
4. **Điền địa chỉ nạp Flash (Dành cho bảng phân vùng v2)**:
   - `bootloader.bin` -> Địa chỉ `0x0`
   - `partition-table.bin` -> Địa chỉ `0x8000`
   - `ota_data_initial.bin` -> Địa chỉ `0xd000`
   - `xiaozhi.bin` (Firmware chính) -> Địa chỉ `0x20000`
   - `assets.bin` (Tài nguyên phông chữ, emoji) -> Địa chỉ `0x800000` (đối với Flash 16MB)
5. **Tiến hành Nạp**: Nhấn nút **START**, giữ nút **BOOT** trên mạch rồi bấm nhả nút **RST** để ESP32 vào chế độ nạp (Bootloader mode).

---

### Cách 2: Tự Biên Dịch Từ Mã Nguồn (Dành Cho Lập Trình Viên)

#### 1. Chuẩn bị Môi trường Phát triển
- Cài đặt **Visual Studio Code** hoặc **Cursor**.
- Cài đặt extension **ESP-IDF** (phiên bản SDK khuyến nghị: **ESP-IDF v5.4** trở lên).
- Đảm bảo máy tính đã cài **Git** và **Python 3.10+**.
- Cài đặt công cụ định dạng mã nguồn `clang-format` theo hướng dẫn tại [docs/code_style.md](docs/code_style.md).

#### 2. Tải Mã Nguồn & Submodules
```bash
git clone https://github.com/chipxatech/xiaozhi-esp32-share.git
cd xiaozhi-esp32-share
```

#### 3. Thiết lập Chip Mục tiêu
```bash
# Đối với dòng chip ESP32-S3:
idf.py set-target esp32s3

# Hoặc đối với ESP32-C3:
idf.py set-target esp32c3
```

#### 4. Chọn Bo Mạch & Cấu Hình
```bash
idf.py menuconfig
```
- Điều hướng tới `Xiaozhi Assistant -> Board Type` và chọn mẫu bo mạch bạn đang sử dụng.
- Cấu hình phương thức mạng (WiFi / 4G) và ngôn ngữ hiển thị.
- Để tự tạo cấu hình cho bo mạch riêng của bạn, vui lòng tham khảo chi tiết tại [Hướng dẫn Custom Board](docs/custom-board.md).

#### 5. Biên dịch & Nạp Firmware
```bash
# Biên dịch mã nguồn, nạp vào ESP32 và mở màn hình theo dõi log Serial
idf.py build flash monitor
```

---

## 📶 Cấu Hình Mạng & Kết Nối Máy Chủ AI

Sau khi nạp firmware thành công, thiết bị cần được cấu hình WiFi để kết nối tới máy chủ AI:

1. **Cấu hình qua Điểm phát sóng (AP Hotspot)**:
   - Khi khởi động lần đầu, thiết bị sẽ phát ra một mạng WiFi có tên dạng `Xiaozhi-XXXX`.
   - Kết nối điện thoại/máy tính vào mạng WiFi này, trình duyệt sẽ tự động mở trang cấu hình (hoặc truy cập `192.168.4.1`).
   - Chọn mạng WiFi gia đình của bạn, nhập mật khẩu và nhấn **Lưu / Connect**.
2. **Cấu hình qua Bluetooth BLE (BluFi)**:
   - Mở ứng dụng EspBlufi trên điện thoại để quét và gửi cấu hình mạng cho thiết bị (xem chi tiết tại [docs/blufi.md](docs/blufi.md)).
3. **Kích hoạt & Đăng nhập Máy chủ AI**:
   - Màn hình thiết bị sẽ hiển thị mã PIN kích hoạt gồm 6 chữ số.
   - Truy cập vào bảng điều khiển máy chủ [xiaozhi.me](https://xiaozhi.me) (hoặc máy chủ riêng của bạn), nhập mã PIN để liên kết thiết bị vào tài khoản và bắt đầu trò chuyện!

---

## 🔧 Hướng Dẫn Khắc Phục Toàn Diện Các Lỗi Thường Gặp (Troubleshooting)

Nhằm giúp các bạn xử lý nhanh các trục trặc trong quá trình thực hành, đội ngũ kỹ thuật **CHIPXA** đã tổng hợp chi tiết các lỗi thực tế phổ biến nhất theo từng nhóm vấn đề:

---

### ⚡ Nhóm 1: Lỗi Biên Dịch & Môi Trường (Build & Compilation Errors)

#### 🔥 1.1 Lỗi Crash trình biên dịch khi Build trên máy tính cấu hình cao (CPU Intel Core Gen 13/14: i9-14900K, i7-14700K...)
> [!WARNING]
> **Hiện tượng**: Khi chạy `idf.py build`, quá trình biên dịch C++ đang chạy đa luồng nặng (Ninja/GCC) thì bất ngờ bị văng (Crash), báo lỗi `ninja: build stopped: subcommand failed`, lỗi `Internal compiler error: Segmentation fault`, hoặc máy tính bị màn hình xanh (BSOD).

- **Cấu hình máy thực tế kiểm nghiệm gặp lỗi**:
  - **Processor**: Intel(R) Core(TM) i9-14900K (3.20 GHz)
  - **Installed RAM**: 64.0 GB
  - **Graphics card**: NVIDIA GeForce RTX 4060 (8 GB) / Intel(R) UHD Graphics 770
  - **Storage**: 3.18 TB SSD NVMe (Hệ điều hành Windows 11 64-bit)
- **Nguyên nhân**: Lỗi này **HOÀN TOÀN KHÔNG PHẢI DO DỰ ÁN QUÁ NẶNG HAY DO LỖI CODE**, mà là do **phiên bản BIOS của bo mạch chủ (Mainboard) từ nhà sản xuất quá cũ**. Các dòng vi xử lý Intel Core thế hệ 13 và 14 (đặc biệt là dòng K như i9-14900K) gặp hiện tượng mất ổn định điện áp/xung nhịp khi gánh tải biên dịch mã nguồn C++ đa luồng nặng với phiên bản BIOS cũ.
- **Giải pháp xử lý triệt để**:
  1. Truy cập vào trang chủ của hãng sản xuất bo mạch chủ máy tính của bạn (ASUS, MSI, Gigabyte, ASRock...).
  2. Tải về **bản cập nhật BIOS mới nhất** (chứa bản vá Intel Microcode 0x129 hoặc mới hơn).
  3. Tiến hành **Update BIOS** theo hướng dẫn của nhà sản xuất.
  4. Khởi động lại máy và chạy lại lệnh `idf.py build`. Sau khi update BIOS, việc biên dịch dự án sẽ chạy siêu nhanh, ổn định 100% và không còn bất kỳ lỗi văng nào!

#### 1.2 Lỗi Giới hạn Độ dài Đường dẫn trên Windows (Long Path Limitation)
- **Hiện tượng**: Báo lỗi `File name too long` hoặc không tìm thấy các file trong thư mục `managed_components`.
- **Cách khắc phục**: Mở PowerShell dưới quyền Admin và chạy lệnh bật hỗ trợ đường dẫn dài:
  ```powershell
  New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force
  git config --system core.longpaths true
  ```

#### 1.3 Lỗi Thiếu Component Quản lý / Lỗi Git Submodules
- **Hiện tượng**: Báo lỗi thiếu thư viện `esp-sr`, `xiaozhi-fonts` hoặc `lvgl`.
- **Cách khắc phục**:
  - Chạy lệnh cập nhật toàn bộ submodule: `git submodule update --init --recursive`
  - Nếu vẫn lỗi, xóa thư mục `managed_components` và `build`, sau đó chạy: `idf.py reconfigure` để tải lại các component tự động.

---

### 🔌 Nhóm 2: Lỗi Nạp Firmware & Kết Nối Cổng COM (Flashing & Serial Errors)

#### 2.1 Lỗi `Failed to connect to ESP32 / Timed out waiting for packet header`
- **Nguyên nhân**: ESP32 chưa vào chế độ nạp Bootloader hoặc cáp USB chỉ là cáp sạc.
- **Cách khắc phục**:
  - Đổi cáp USB truyền dữ liệu tốt.
  - Thao tác nút cứng: **Nhấn giữ nút BOOT -> Bấm nhả nút RST/EN -> Thả nút BOOT**, sau đó bấm nạp lại code trên máy tính.

#### 2.2 Lỗi Cổng COM Bị Chiếm Dụng (`Port busy / Permission denied / SerialException`)
- **Nguyên nhân**: Cổng COM đang bị một phần mềm khác mở (như Serial Monitor của Arduino IDE, Putty, Cura hoặc một cửa sổ VSCode khác).
- **Cách khắc phục**: Tắt các phần mềm theo dõi Serial khác; rút cáp cắm lại. Trên hệ điều hành Linux/Ubuntu, chạy lệnh cấp quyền: `sudo usermod -a -G dialout $USER`.

#### 2.3 Lỗi Quá trình Nạp Bị Treo Hoặc Báo `MD5 of file does not match`
- **Nguyên nhân**: Tốc độ nạp (Baudrate) quá cao qua cáp USB dài hoặc chế độ Flash SPI Mode chưa tương thích.
- **Cách khắc phục**: Hạ tốc độ nạp xuống mức ổn định `460800` hoặc `115200`: `idf.py -b 460800 flash`. Chọn Flash Mode là `DIO` ở tần số `80MHz`.

---

### 🔋 Nhóm 3: Lỗi Phần Cứng, Nguồn & Ngoại Vi (Hardware & Peripherals)

#### 3.1 Lỗi Khởi Động Lại Liên Tục: `Brownout detector was triggered`
- **Nguyên nhân**: Nguồn cấp bị sụt áp đột ngột dưới mức 2.8V khi ESP32 bật Wi-Fi công suất cao hoặc loa bắt đầu phát âm thanh lớn.
- **Cách khắc phục**:
  - Sử dụng củ sạc nguồn đạt chuẩn **5V 2A**.
  - Hàn thêm **1 tụ điện hóa 470µF - 1000µF (10V/16V)** mắc song song cùng **1 tụ gốm 100nF (0.1µF)** ngay sát chân nguồn `5V/VIN` và `GND` của module ESP32 để gánh dòng tức thời.

#### 3.2 Lỗi ESP32 Không Khởi Động Được Do Trùng Chân Strapping Pins
- **Nguyên nhân**: Một số chân như `GPIO0`, `GPIO45`, `GPIO46` (trên ESP32-S3) hoặc `GPIO12`, `GPIO15` quy định mức logic khi khởi động. Nếu đấu nút bấm, màn hình hoặc mic kéo mức điện áp sai lúc bật nguồn, chip sẽ bị kẹt trong ROM bootloader.
- **Cách khắc phục**: Tránh sử dụng các chân Strapping Pin cho các ngoại vi kéo mức điện áp khi khởi động. Tham khảo sơ đồ chân chuẩn trong file `config.h` của từng bo mạch.

#### 3.3 Lỗi Tràn Bộ Nhớ Heap / Văng Ứng Dụng: `Out of Memory / Heap Corruption`
- **Nguyên nhân**: Giải mã âm thanh OPUS + Buffer màn hình LCD tiêu tốn nhiều RAM, vượt quá bộ nhớ Internal SRAM nếu chưa kích hoạt PSRAM ngoài.
- **Cách khắc phục**:
  - Vào `idf.py menuconfig -> Component config -> ESP PSRAM` -> Chọn `Support for external, SPI-connected RAM`.
  - Chọn đúng chế độ PSRAM: `Octal Mode PSRAM` (với chip N16R8) hoặc `Quad Mode PSRAM`, tốc độ 80MHz.
  - Bật tùy chọn cấp phát bộ nhớ lớn ưu tiên lên PSRAM (`SPIRAM_USE_MALLOC`).

#### 3.4 Lỗi Loa Bị Rè, Méo Tiếng, Tiếng Kêu Lách Tách Hoặc Mất Âm Thanh
- **Nguyên nhân**: Dây nối tín hiệu I2S quá dài bị nhiễu xung nhịp cao tần hoặc chân PA Pin chưa được kích hoạt mức logic đúng.
- **Cách khắc phục**:
  - Dây nối I2S (BCLK, WS, DOUT, DIN) phải ngắn (< 10cm) và tiếp xúc tốt.
  - Kiểm tra chân điều khiển công suất loa (`AUDIO_CODEC_PA_PIN`) trong file `config.h`.

#### 3.5 Lỗi Micro Không Thu Được Giọng Nói / AI Không Phản Hồi Khi Nói
- **Nguyên nhân**: Chân chọn kênh L/R của module Micro chưa được nối đúng mức điện áp.
- **Cách khắc phục**: Với module **INMP441**, chân **L/R** phải nối xuống **GND** (kênh Trái - Left) hoặc nối lên **3.3V** (kênh Phải - Right) khớp với cấu hình trong mã nguồn. Dùng công cụ [scripts/acoustic_check/](scripts/acoustic_check/readme.md) để kiểm tra tín hiệu sóng âm trực tiếp.

#### 3.6 Lỗi Màn Hình Đen, Hiển Thị Sọc Nhiễu Hoặc Bị Ngược Màu Sắc
- **Nguyên nhân**: Sai chân SPI, chân Backlight chưa bật hoặc ngược định dạng màu RGB/BGR.
- **Cách khắc phục**:
  - Kiểm tra chân cấp nguồn màn hình (VCC 3.3V, GND, chân LED/BLK nối GPIO điều khiển độ sáng).
  - Bật cờ đảo màu `esp_lcd_panel_invert_color(panel, true);` nếu màu đỏ bị đổi thành màu xanh dương.
  - Kiểm tra thông số `DISPLAY_OFFSET_X / Y` trong file `config.h` để căn chỉnh lề màn hình.

---

### 🌐 Nhóm 4: Lỗi Mạng & Kết Nối Máy Chủ AI (Network & Server Errors)

#### 4.1 Lỗi Không Tìm Thấy Hoặc Không Kết Nối Được Mạng WiFi
- **Nguyên nhân**: ESP32 chỉ hỗ trợ băng tần **2.4GHz**, không hỗ trợ băng tần 5GHz.
- **Cách khắc phục**: Tách riêng tên mạng WiFi 2.4GHz và 5GHz trên Router gia đình (tắt tính năng tự động gộp băng tần Band Steering/Smart Connect).

#### 4.2 Lỗi Mất Kết Nối Máy Chủ WebSocket / Âm Thanh Bị Trễ Tiếng Lớn
- **Nguyên nhân**: Tín hiệu WiFi yếu, khoảng cách Router quá xa hoặc tường lửa chặn gói tin WebSocket/UDP.
- **Cách khắc phục**: Đặt thiết bị gần Router WiFi hơn, kiểm tra mạng hoặc chuyển sang giao thức [MQTT + UDP](docs/mqtt-udp.md) để tối ưu hóa độ trễ âm thanh hai chiều.

---

## 📞 Thông Tin Liên Hệ & Hỗ Trợ Kỹ Thuật

**CÔNG TY TNHH CÔNG NGHỆ CHIPXA** cam kết luôn đồng hành, giải đáp thắc mắc kỹ thuật và cung cấp đầy đủ linh kiện, kit phát triển chuẩn cho cộng đồng Maker và kỹ sư tại Việt Nam.

- 🏢 **Đơn vị phát triển & chia sẻ**: **CÔNG TY TNHH CÔNG NGHỆ CHIPXA**
- ☎️ **Hotline / Zalo Hỗ trợ Kỹ thuật**: **0929 000 082**
- ✉️ **Email Hỗ trợ Mã Nguồn Mở**: [opensource@chipxa.vn](mailto:opensource@chipxa.vn)
- 🛒 **Gian Hàng Trực Tuyến Linh Kiện & Vật Tư Dự Án**: [https://chipxa.com/san-pham](https://chipxa.com/san-pham)
- 🌐 **Website Công Ty**: [https://chipxa.com](https://chipxa.com) / [https://chipxa.vn](https://chipxa.vn)
- 👥 **Nhóm Facebook Cộng Đồng Phần Cứng Mã Nguồn Mở Việt Nam**:  
  👉 [https://www.facebook.com/groups/1050735621215972](https://www.facebook.com/groups/1050735621215972)  
  *(Tham gia nhóm để cùng giao lưu, chia sẻ kinh nghiệm, nhận hỗ trợ kỹ thuật trực tiếp từ đội ngũ CHIPXA và các thành viên cộng đồng!)*
- 💬 **Kênh Discord Dự Án Quốc Tế**: [Discord XiaoZhi](https://discord.gg/C759fGMBcZ)

---

## 📄 Bản Quyền & Giấy Phép (License)

Dự án này được chia sẻ và phát triển dựa trên nền tảng dự án nguồn mở XiaoZhi AI ban đầu của tác giả XiaGe (虾哥) và cộng đồng mã nguồn mở quốc tế, phát hành dưới giấy phép mã nguồn mở **MIT License**.

Mọi cá nhân, tổ chức đều có quyền tự do sử dụng, nghiên cứu, phát triển tùy biến và ứng dụng vào các sản phẩm thương mại. Chúng tôi khuyến khích các bạn tiếp tục đóng góp cải tiến mã nguồn để cùng xây dựng cộng đồng AI IoT Việt Nam ngày càng lớn mạnh!