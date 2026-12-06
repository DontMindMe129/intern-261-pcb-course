# ESP32-P4 DevKit

Board phát triển dùng **ESP32-P4 rev 1.3** làm bộ xử lý chính và **ESP32-C6** cho Wi-Fi 6 và Bluetooth LE. PCB 4 lớp, 100 × 70 mm, dày 1,6 mm, thiết kế bằng KiCad 10.

![ESP32-P4 DevKit, mặt trên](docs/images/pcb-iso.png)

| Mặt trên | Mặt dưới |
|---|---|
| ![Mặt trên](docs/images/pcb-top.png) | ![Mặt dưới](docs/images/pcb-bottom.png) |

Xem đường đi dây từng lớp trong [bản artwork 4 lớp đồng](docs/pcb-layers.pdf) (PDF, tỷ lệ 1,8:1; mọi lớp đều nhìn từ mặt trên) và toàn bộ [schematic](docs/schematic.pdf).

## Thông số chính

| Hạng mục | Cấu hình |
|---|---|
| Bộ xử lý | ESP32-P4NRW32 (rev 1.3), PSRAM 32 MB tích hợp |
| Không dây | ESP32-C6-MINI-1-N4, nối P4 qua SDIO 4-bit |
| Flash | W25Q128JVSIQ, 16 MB Quad SPI |
| Nguồn vào | 5 V qua USB-C J3 (adapter, ưu tiên) hoặc J5 (USB), chọn tự động bằng TPS2121 |
| Nguồn trên board | 3V3 từ buck AP63300 (mục tiêu 3 A); nguồn lõi VDD_HP từ buck TLV62569 |
| Đo nguồn | INA226 đo dòng và áp 5V_SYS qua shunt 10 mΩ |
| Nạp/debug | USB Serial/JTAG tích hợp trong P4, không cần chip USB–UART |
| Ethernet | 10/100 qua PHY IP101GRI, RJ45 có biến áp |
| Đa phương tiện | Camera MIPI CSI-2, màn hình MIPI DSI, codec ES8311 + micro + ampli loa NS4150B |
| Khác | microSD 4-bit, cảm biến ánh sáng VEML7700, 6 nút nhấn, header GPIO 2×12 |

## Sơ đồ khối

![Sơ đồ khối ESP32-P4 DevKit](docs/images/block-diagram.png)

Nguồn: **J3 / J5 → TPS2121 → shunt R24 → 5V_SYS → AP63300 → 3V3 → TLV62569 → VDD_HP**.

## Cổng kết nối

| Cổng | Chức năng |
|---|---|
| J3 · USB-C | Nhận nguồn 5 V từ adapter |
| J5 · USB-C | Nạp và debug P4 qua USB Serial/JTAG; VBUS cũng là một đầu vào nguồn |
| J11 · USB-C | USB 2.0 High-Speed cho dữ liệu |
| J1 · Header UART | Nạp và debug ESP32-C6 |
| J4 · FFC 15 chân | Camera qua MIPI CSI-2 |
| J6 · FFC 15 chân | Màn hình qua MIPI DSI |
| J2 · microSD | Thẻ nhớ qua SDMMC 4-bit |
| J9 · RJ45 | Ethernet 10/100 |
| J10 · Header loa | Loa ngoài |
| J7 · Header 2×12 | 13 GPIO, I²C, 3V3, 5V_SYS và GND |
| J8 · Jumper | Bật/tắt LED báo nguồn D1 |

J4 và J6 được thiết kế để nối qua adapter trung gian tới module camera/màn hình. Yêu cầu với adapter xem [tài liệu thiết kế, mục 4.10–4.11](docs/hardware-design.md#410-camera).

## Cấu trúc repo

```
hardware/esp32_p4_devkit/   Project KiCad 10 (schematic, PCB, thư viện DevKit và RF_Module)
docs/hardware-design.md     Tài liệu thiết kế: kiến trúc, nguồn, giao tiếp, bố trí PCB
docs/schematic.pdf          Schematic xuất PDF
docs/pcb-layers.pdf         Artwork từng lớp đồng: F.Cu, In1.Cu (GND), In2.Cu (nguồn), B.Cu
docs/images/                Render 3D, sơ đồ khối, cây nguồn
block_diagram/              Sơ đồ khối Draw.io (mở trang "Bản hiện hành")
BOM.xlsx                    BOM: 239 linh kiện lắp, 5 vị trí DNP
```

## Mở project KiCad

1. Dùng **KiCad 10** và cài gói **Espressif Library** qua **Plugin and Content Manager** ([hướng dẫn của Espressif](https://github.com/espressif/kicad-libraries#installation-with-kicad-pcm)).
2. Mở [esp32_p4_devkit.kicad_pro](hardware/esp32_p4_devkit/esp32_p4_devkit.kicad_pro). Giữ nguyên cấu trúc thư mục; `sym-lib-table` và `fp-lib-table` trỏ tới thư viện trong `libraries/`.
3. *(Tùy chọn)* Mô hình 3D của ESP32-C6-MINI-1 và VEML7700 không nằm trong repo do bản quyền của nhà sản xuất. Để xem 3D đầy đủ, tải về và đặt vào:
   - `hardware/esp32_p4_devkit/libraries/3dmodels/ESP32-C6-MINI-1.step`, từ [thư viện KiCad của Espressif](https://github.com/espressif/kicad-libraries/tree/main/3dmodels/espressif.3dshapes)
   - `hardware/esp32_p4_devkit/libraries/3dmodels/VEML7700/84592VEML7700.stp`, từ [mục Design Tools của Vishay](https://www.vishay.com/en/product/84286/tab/designtools-ppg/)
4. Một số linh kiện không có mô hình 3D chính thức (ESP32-P4, TPS2121 VQFN-HR, micro CMA-4544PF-W, jack RJ45 HR913550A). Các linh kiện này dùng mô hình khối đơn giản trong `hardware/esp32_p4_devkit/libraries/3dmodels-generated/`, tạo bằng `gen_models.py`, chỉ để xem hình dáng gần đúng. USB-C, cuộn cảm L2/L3 và đầu FFC dùng mô hình của linh kiện tương đương trong thư viện KiCad.

## Trạng thái

Dự án học tập, **chưa chế tạo**. Schematic và layout đã hoàn tất: ERC 0 lỗi, DRC 0 lỗi, schematic và PCB khớp nhau; các cảnh báo còn lại được giải thích ở [mục 6.3](docs/hardware-design.md#63-kiểm-tra). Chưa xuất bộ file gia công và chưa có kết quả đo trên board thật.

Thiết kế theo **ESP32-P4NRW32, chip revision 1.3**. Espressif đã chuyển mã này sang trạng thái ngừng sản xuất (EOL) và thay bằng ESP32-P4NRW32X. Nếu chế tạo với mã mới, cần đối chiếu lại datasheet và hướng dẫn thiết kế của revision mới. Các giới hạn sử dụng của board xem [mục 2.4](docs/hardware-design.md#24-giới-hạn-sử-dụng).

## Tác giả và giấy phép

Thiết kế bởi **MINH**, ML IoT Lab.

<img src="docs/images/ml-iot-lab-logo.png" alt="ML IoT Lab" width="96">

Thiết kế phần cứng phát hành theo giấy phép [CERN-OHL-P v2](LICENSE). Logo ML IoT Lab thuộc về lab và không nằm trong phạm vi giấy phép này.
