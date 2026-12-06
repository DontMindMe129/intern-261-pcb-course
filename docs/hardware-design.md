# ESP32-P4 DevKit — Tài liệu thiết kế phần cứng

Board revision 1.0 · 12/2026

ESP32-P4 DevKit dùng **U4 ESP32-P4 rev 1.3** làm bộ xử lý chính và **U1 ESP32-C6-MINI-1-N4** cho Wi-Fi và Bluetooth LE. Board tích hợp Ethernet 10/100, microSD, audio và cảm biến ánh sáng. Camera và màn hình cắm qua hai cổng MIPI riêng.

Ba cổng USB-C có vai trò riêng. **J3** nhận nguồn 5 V. **J5** nạp/debug P4 và đưa nguồn vào bộ chọn. **J11** truyền dữ liệu USB 2.0 High-Speed.

Các mức điện áp và dòng nêu trong tài liệu là giá trị thiết kế. Board là dự án học tập, chưa được chế tạo hay đo kiểm.

## Nội dung

1. [Kiến trúc hệ thống](#1-kiến-trúc-hệ-thống)
2. [Thông số thiết kế](#2-thông-số-thiết-kế)
3. [Đầu nối và tín hiệu](#3-đầu-nối-và-tín-hiệu)
4. [Mô tả chức năng phần cứng](#4-mô-tả-chức-năng-phần-cứng)
5. [Cơ sở thiết kế và lựa chọn linh kiện](#5-cơ-sở-thiết-kế-và-lựa-chọn-linh-kiện)
6. [Bố trí PCB](#6-bố-trí-pcb)
7. [Tài liệu tham khảo](#7-tài-liệu-tham-khảo)

## 1. Kiến trúc hệ thống

### 1.1. Sơ đồ khối

![Sơ đồ khối ESP32-P4 DevKit](images/block-diagram.svg)

*Hình 1-1. Kiến trúc phần cứng.*

[Bản Draw.io](../block_diagram/esp32-p4_tong-hop.drawio) mở ở trang **Bản hiện hành**.

### 1.2. Cấu trúc nguồn

**J3 và J5 → U7 TPS2121 → 5V_MUX → R24 → 5V_SYS → U11 AP63300 → 3V3.** U7 ưu tiên adapter theo cấu hình PR1/CP2. R24 là shunt 10 mΩ. U8 INA226 đo sụt áp hai đầu shunt và điện áp bus phía tải.

| Rail | Nguồn tạo | Tải chính |
|---|---|---|
| `5V_SYS` | Đầu ra bộ chọn U7 qua R24 | Buck U11, ampli U12 và chân 5 V trên J7 |
| `3V3` | Buck U11 AP63300 và L3 | Các miền 3,3 V của P4, C6 và các khối ngoại vi |
| `VDD_HP` | Buck U5 TLV62569 và L2 | Ba chân nguồn lõi U4 |
| `VDDO_FLASH`, `VDDO_PSRAM`, `VDDO_3` | LDO trong P4 | Flash, PSRAM và MIPI PHY theo từng rail |

VBUS của J11 chỉ đi tới mạch nhận biết VBUS. Nguồn hệ thống được chọn giữa hai đầu vào J3 và J5.

![Phân phối nguồn 3V3 và các nhánh nguồn P4](images/p4-power-tree.svg)

*Hình 1-2. Phân phối 3V3 và các miền nguồn P4.*

### 1.3. Tổ chức sơ đồ nguyên lý

| Sheet | File | Nội dung |
|---|---|---|
| Root | `esp32_p4_devkit.kicad_sch` | Liên kết các sheet |
| Design_Block | `Design_Block.kicad_sch` | Tổng quan kiến trúc |
| Power_USB | `Power.kicad_sch` | Ba cổng USB-C, bảo vệ, chọn nguồn, đo dòng/áp và buck 3V3 |
| ESP32_P4 | `ESP32_P4.kicad_sch` | P4, nguồn lõi, bộ nhớ, clock, RESET/BOOT |
| Connectivity | `Wireless.kicad_sch` | ESP32-C6, UART nạp C6 và Ethernet |
| Multimedia | `Camera.kicad_sch` | Camera, màn hình, audio và microSD |
| User_IO | `GPIO.kicad_sch` | Header GPIO và cảm biến ánh sáng |

Bản PDF của toàn bộ schematic: [schematic.pdf](schematic.pdf).

## 2. Thông số thiết kế

### 2.1. Cấu hình nền tảng

| Hạng mục | Cấu hình |
|---|---|
| Bộ xử lý | ESP32-P4, thiết kế theo revision 1.3 |
| Mã P4 theo BOM | ESP32-P4NRW32 |
| Clock ngoài | Thạch anh thụ động 40 MHz |
| Flash ngoài | W25Q128JVSIQ, Quad SPI, 128 Mbit (16 MB) |
| Giao diện nạp/debug | USB Serial/JTAG |
| Nguồn chính | 3,3 V từ buck AP63300 |
| Nguồn lõi | Buck TLV62569 phối hợp với P4 |
| PCB | 4 lớp, 100 × 70 mm, dày 1,6 mm |

### 2.2. Điều kiện vận hành dự kiến

| Thông số | Giá trị thiết kế | Ghi chú |
|---|---|---|
| Nguồn adapter tại J3 | 5 V, ≥ 3 A | Adapter ổn áp |
| Nguồn USB tại J5 | 5 V | Theo khả năng của cổng USB được dùng |
| Nguồn chính 3V3 | 3,3 V, mục tiêu 3 A | Khả năng cấp của buck, không phải dòng tiêu thụ đo được |

Dòng định mức của một IC hoặc ngưỡng bảo vệ không thay cho định mức của toàn hệ thống. Tải 3V3 phải quy về công suất đầu vào qua hiệu suất buck rồi cộng tải 5 V trực tiếp; không cộng khả năng cấp dòng của hai cổng USB.

### 2.3. Cấu hình điều khiển nguồn

| Chức năng | Cấu hình | Ý nghĩa |
|---|---|---|
| Ưu tiên adapter, chuyển nhanh | R31/R32 = 100 kΩ/100 kΩ cho PR1 (0,5 × V_ADAPTER); R115/R116 = 100 kΩ/75 kΩ cho CP2 (0,43 × V_USB) | CP2 ≈ 2,1 V > V_REF nên U7 so PR1 với CP2 (fast switchover, t_FSW ≈ 5 µs). Adapter được ưu tiên đến khi tụt dưới khoảng 0,86 × V_USB (≈ 4,3 V khi USB 5 V) |
| Giám sát quá áp tùy chỉnh | OV1/OV2 nối GND | Không thiết lập ngưỡng OVLO bên ngoài |
| Giới hạn dòng chung TPS2121 | R33 = 29,8 kΩ | Khoảng 3/3,5/4 A min/typ/max theo datasheet, chưa cộng sai số điện trở |
| Soft-start | C46 = 100 nF | Với đầu ra 5 V, thời gian tăng áp khoảng 6,4 ms điển hình |

Giới hạn dòng của IC không phải dòng được phép lấy từ nguồn USB. Khi cả hai nguồn hợp lệ, việc chọn nguồn theo logic PR1/CP2 của TPS2121 (REF-05).

### 2.4. Giới hạn sử dụng

| Hạng mục | Giới hạn | Lý do |
|---|---|---|
| Chip P4 | Thiết kế theo ESP32-P4NRW32 rev 1.3, mã đã EOL, thay bằng ESP32-P4NRW32X | Dùng mã mới phải đối chiếu lại datasheet và hướng dẫn thiết kế của revision mới (REF-01) |
| Quá áp đầu vào | Không có bảo vệ quá áp kéo dài | OV1/OV2 của U7 nối GND; TVS D2/D3/D5 chỉ xử lý xung ngắn. Chỉ dùng nguồn 5 V ổn áp |
| Cấp nguồn qua USB J5 | Tải toàn kit có thể vượt khả năng của cổng USB | U7 không giới hạn dòng theo cổng; với tải lớn nên cắm adapter vào J3 |
| Chân 5 V trên J7 | Là đầu ra 5V_SYS, không dùng để cấp nguồn vào | Cấp 5 V từ ngoài vào J7 sẽ đi vòng qua U7 và shunt R24: không có giới hạn dòng, soft-start hay TVS của tầng đầu vào, và INA226 không đo được dòng đó |
| Debug P4 | Chỉ qua USB Serial/JTAG ở J5 | UART0 (GPIO37/38) không đưa ra ngoài; vẫn vào được chế độ download bằng nút BOOT (REF-01, bảng Boot Mode Control) |
| Nhận biết VBUS của J11 | Khi board tắt mà J11 vẫn cắm, cầu chia R113/R114 cấp ngược khoảng 0,4 mA vào GPIO21 | Dòng nhỏ, đi qua diode bảo vệ của chân; không cắm J11 lâu khi board không có nguồn |
| J4/J6 | Không cắm trực tiếp mọi module 15 chân | Cần adapter trung gian theo yêu cầu ở mục 4.10 và 4.11 |

## 3. Đầu nối và tín hiệu

### 3.1. J3 - USB-C nhận nguồn adapter

J3 dùng symbol USB_C_Receptacle_USB2.0_16P. VBUS tạo VBUS_ADAPTER_5V; GND và shield nối GND chung. CC1/CC2 có R27/R28 = 5,1 kΩ riêng xuống GND. D+/D− và SBU không sử dụng. C48 = 1 µF và TVS D2 (SMAJ6.0A) mắc từ VBUS xuống GND hỗ trợ xử lý xung cắm/rút; đây không phải tầng bảo vệ nguồn sai điện áp kéo dài.

### 3.2. J5 - USB-C nạp/debug

| Nhóm tiếp điểm | Kết nối |
|---|---|
| VBUS | VBUS_USB_5V tới VIN2 của U7 |
| GND | GND chung |
| CC1, CC2 | Mỗi chân qua một điện trở 5,1 kΩ riêng xuống GND |
| D−: A7/B7 | USB_JTAG_CONN_N |
| D+: A6/B6 | USB_JTAG_CONN_P |
| SBU1, SBU2 | Không sử dụng |
| Shield | GND |

| Tín hiệu | Đường nối | Chân P4 |
|---|---|---|
| USB D− | USB_DM_CONN → R10 | GPIO24, chân 52 |
| USB D+ | USB_DP_CONN → R11 | GPIO25, chân 53 |

U3 TPD2E2U06DCK là mạch bảo vệ ESD mắc nhánh trên cặp dữ liệu. R10/R11 là điện trở nối tiếp 0 Ω. Bộ USB Serial/JTAG tích hợp trong P4 đảm nhiệm nạp, console và debug; không dùng IC USB–UART rời. Thiết kế không có bộ điều khiển USB Power Delivery; hai điện trở Rd chỉ biểu thị phía nhận nguồn (REF-06 đến REF-08).

### 3.3. J11 - USB-C High-Speed

J11 nối hai đường dữ liệu USB High-Speed về P4 qua R111/R112. U13 bảo vệ ESD. Cầu chia R113/R114 đưa tín hiệu nhận biết VBUS về một GPIO.

### 3.4. Điều khiển khởi động

| Tín hiệu | Chân P4 | Chức năng |
|---|---|---|
| CHIP_PU | 103 | Cho phép hoạt động/reset chip |
| GPIO35 | 66 | Chọn chế độ boot, điều khiển bằng SW2 |
| GPIO36 | 68 | Kéo lên trong cấu hình download |

### 3.5. Các đầu nối khác

| Cổng | Chức năng |
|---|---|
| J1 · Header UART | Nạp và debug ESP32-C6 |
| J2 · microSD | SDMMC 4-bit |
| J4 · FFC 15 chân | Camera qua MIPI CSI-2 |
| J6 · FFC 15 chân | Màn hình qua MIPI DSI |
| J7 · Header 2×12 | 13 GPIO, I²C, 3V3, 5V_SYS và GND |
| J8 · Jumper | Bật/tắt LED báo nguồn D1 |
| J9 · RJ45 | Ethernet 10/100 |
| J10 · Header loa | Đầu ra ampli NS4150B |

## 4. Mô tả chức năng phần cứng

### 4.1. Nhận nguồn và xử lý xung cắm/rút

Kit nhận nguồn adapter ổn áp 5 V, có khả năng cấp ít nhất 3 A. Nguồn không hợp lệ nằm ngoài phạm vi bảo đảm hoạt động.

J3 có C48 = 1 µF và D2. J5 có C49 = 1 µF và D3. D2/D3/D5 là TVS SMAJ6.0A, cathode về VBUS, anode về GND. TVS không kẹp cứng ở điện áp ghi trong tên; phải xét điện áp đánh thủng, điện áp kẹp tại dòng xung, nguồn xung và điện áp chịu đựng của tải.

### 4.2. Chọn nguồn hệ thống

U7 TPS2121 nhận VBUS_ADAPTER_5V ở VIN1 chân 7, VBUS_USB_5V ở VIN2 chân 2. OUT chân 1 và 8 cùng nối 5V_MUX. C50 = 10 µF lọc 5V_MUX. Sau R24, C53 = 10 µF lọc 5V_SYS. R31/R32 = 100 kΩ/100 kΩ chia áp adapter cho PR1; R115/R116 = 100 kΩ/75 kΩ chia áp USB cho CP2; OV1 và OV2 nối GND. Vì CP2 cao hơn V_REF, U7 so sánh trực tiếp hai đầu vào và chuyển sang USB trong khoảng 5 µs khi adapter tụt dưới khoảng 0,86 × V_USB. Adapter 5 V được ưu tiên; khi adapter không còn hợp lệ, IC chuyển sang nguồn USB. Không bảo đảm toàn kit chạy ổn định khi chuyển sang một cổng USB thiếu công suất.

R33 = 29,8 kΩ đặt giới hạn dòng chung, C46 = 100 nF đặt soft-start. ST chân 9 nối GND khi không dùng, theo bảng chức năng chân của REF-05. U7 tự chọn nguồn bằng phần cứng; mạch không ghép dòng hai đầu vào.

### 4.3. Nguồn 3,3 V

U11 AP63300WU là buck điều chỉnh bằng cầu chia hồi tiếp. VIN và EN nhận 5V_SYS. SW chân 5 đi qua L3 tới 3V3. C6 = 100 nF nối BST chân 6 với SW. FB chân 1 nhận điện áp tại điểm giữa R25 và R2.

| Reference | Giá trị | Chức năng |
|---|---|---|
| U11 | AP63300WU | Buck đồng bộ, mục tiêu đầu ra 3 A |
| L3 | 4,7 µH | Cuộn cảm đầu ra |
| C53 | 10 µF | Tụ đầu vào |
| C6 | 100 nF | Bootstrap BST–SW |
| C3/C4 | 22 µF mỗi tụ | Tụ đầu ra |
| R25/R2 | 93,1 kΩ / 30,1 kΩ | Chia áp từ 3V3 tới FB rồi GND |
| C5 | 56 pF | Song song R25 |

Với tham chiếu điển hình 0,8 V, VOUT = 0,8 × (1 + 93,1/30,1) ≈ 3,274 V, thuộc cấu hình 3,3 V tham khảo REF-03.

### 4.4. Nguồn lõi ESP32-P4

U5 TLV62569DBV nhận nguồn 3V3. SW đi qua L2 tới VDD_HP, cấp cho ba chân P4 số 26, 76 và 91. P4 điều khiển EN qua EN_DCDC và nối tới FB của U5 qua FB_DCDC.

| Reference/nhóm | Giá trị | Chức năng |
|---|---|---|
| L2 | 2,2 µH | Cuộn cảm đầu ra |
| C35 | 4,7 µF | Tụ đầu vào |
| C36 | 22 µF | Tụ đầu ra |
| R5/R6 | 499 kΩ mỗi điện trở | DNP |
| C37 | 22 pF | DNP |
| C38, C39, C41 | 100 nF mỗi tụ | Decoupling trên rail VDD_HP |
| C40 | 10 µF | Tụ cục bộ tại chân VDD_HP 76 |

Nguồn công suất đi từ 3V3 qua U5/L2 tới VDD_HP; EN_DCDC/FB_DCDC là tín hiệu phối hợp với P4, không phải đầu ra công suất. Datasheet P4 quy định VDD_HP có dải khuyến nghị 0,99–1,3 V và được điều chỉnh theo tình trạng hoạt động (REF-01, REF-02, REF-04).

**Các đầu vào P4 nối trực tiếp 3V3**

| Nhóm chân | Chân số | Vai trò |
|---|---|---|
| VDD_LP | 9 | Nhóm nguồn/I/O LP |
| VDD_IO_0/4/5/6 | 21, 62, 85, 96 | Các nhóm I/O HP |
| VDD_ANA | 101 | Nguồn analog |
| VDD_BAT | 102 | Nguồn analog/backup; không dùng pin riêng |
| VDD_LDO | 75 | Nguồn vào các LDO nội bộ |
| VDD_DCDCC | 77 | Nguồn khối điều khiển DC–DC |
| VDD_USBPHY | 51 | Nguồn PHY USB High-Speed, qua R72 (0 Ω) |

**Đầu ra LDO và các miền được cấp**

| Đầu ra P4 | Mức điện áp/cấu hình | Kết nối |
|---|---|---|
| VDDO_FLASH, chân 71 | Mặc định 3,3 V | VCC U6 chân 8 và VDD_FLASH_IO P4 chân 30 |
| VDDO_PSRAM, chân 72 | Khoảng 1,9 V; cần cấu hình phần mềm | VDD_PSRAM_0/1, chân 59/67 |
| VDDO_3, chân 73 | Dự kiến 2,5 V | VDD_MIPI_DPHY, chân 41 |
| VDDO_4, chân 74 | Không dùng | Không nối |

VDDO_PSRAM và VDDO_3 mặc định tắt theo hướng dẫn hãng; firmware phải cấu hình mức điện áp. Các đầu vào VDD_HP, PSRAM và MIPI không nối trực tiếp 3V3.

### 4.5. RESET và BOOT

CHIP_PU được kéo lên 3V3 qua R7 = 10 kΩ; C42 = 1 µF nối xuống GND. SW1 kéo CHIP_PU xuống thấp khi nhấn.

GPIO35 được kéo lên qua R8. SW2 kéo chân này xuống GND qua R75 khi nhấn. GPIO35 dùng chung với ETH_TXD1. GPIO36 được kéo lên qua R9. R8/R9 đều 10 kΩ.

| Chế độ | GPIO35 | GPIO36 |
|---|---|---|
| SPI boot | HIGH | Không quyết định |
| Joint download | LOW | HIGH |

Vào chế độ download bằng tay: giữ BOOT, nhấn rồi nhả RESET, tiếp tục giữ BOOT qua khoảng đọc strapping rồi nhả (REF-01).

### 4.6. Thạch anh 40 MHz

Y1 nối giữa XTAL_P và XTAL_N qua R12/R13 0 Ω; hai pad vỏ nối GND. C43/C44 = 16 pF nằm ở phía thạch anh của các điện trở nối tiếp, chọn theo CL = 10 pF và điện dung ký sinh tổng giả định 2 pF.

### 4.7. Flash ngoài

U6 W25Q128JVSIQ lưu firmware và dữ liệu, dung lượng 128 Mbit = 16 MB. U6 dùng nguồn VDDO_FLASH với tụ cục bộ C45 = 100 nF; cùng rail cấp VDD_FLASH_IO phía P4. Sáu đường Flash nối tới U6 qua R14–R19 0 Ω. R20 = 10 kΩ kéo CS# lên VDDO_FLASH.

| P4 | Chân P4 | Điện trở | Flash U6 | Chân U6 |
|---|---:|---|---|---:|
| FLASH_CS | 27 | R14 | CS# | 1 |
| FLASH_CK | 32 | R15 | CLK | 6 |
| FLASH_D | 33 | R16 | DI/IO0 | 5 |
| FLASH_Q | 28 | R17 | DO/IO1 | 2 |
| FLASH_WP | 29 | R18 | WP#/IO2 | 3 |
| FLASH_HOLD | 31 | R19 | HOLD#/RESET#/IO3 | 7 |

Khối Flash, BOOT và RESET được đối chiếu với các board tham khảo của Espressif (ESP32-P4 Function EV Board và ESP32-P4-EYE): cùng kiến trúc nguồn Flash, kéo lên CS# 10 kΩ, tụ 100 nF sát Flash, kéo lên GPIO35/GPIO36 10 kΩ và RESET 10 kΩ/1 µF. Các tụ tại BOOT trên board hãng đánh dấu không lắp nên không được bố trí.

### 4.8. GPIO và giao tiếp ngoại vi

**J7** là header 2×12 với 13 GPIO, I²C, 3V3, 5V_SYS và GND. Hai nút người dùng SW5/SW6 đưa tín hiệu về P4. Bus I²C dùng chung cho INA226, codec, cảm biến ánh sáng và các cổng J4/J6/J7.

### 4.9. Kết nối không dây

**U1 ESP32-C6-MINI-1-N4** kết nối P4 qua SDIO 4-bit và tín hiệu C6_EN. J1 đưa ra UART nạp/debug C6. SW3 và SW4 là RESET và BOOT riêng của C6.

### 4.10. Camera

**J4** là đầu FFC 15 chân, bước 1 mm. Dữ liệu ảnh vào P4 qua MIPI CSI-2 với hai lane dữ liệu và một cặp clock. P4 cấu hình cảm biến qua I²C và điều khiển CAM_RESET qua Q1.

Camera không cắm trực tiếp vào J4 mà qua một **adapter trung gian**, theo cách chia module/adapter của bộ camera tham khảo Espressif. Board chính chỉ đưa ra nguồn 3V3 và giao tiếp; adapter lo phần riêng của từng module (các rail nguồn, clock, mức logic). Yêu cầu với adapter:

| Chân J4 | Tín hiệu | Phía board | Adapter phải đáp ứng |
|---|---|---|---|
| 2–3, 5–6, 8–9 | CSI DATA0, DATA1, CLK | Cặp vi sai 100 Ω, điện trở 0 Ω nối tiếp phía board | Giữ trở kháng 100 Ω, đi dây ngắn, P/N cân bằng |
| 11 | CAM_RESET | Cực máng hở của Q1 2N7002, **không có điện trở kéo lên** | Kéo lên mức IO của camera (thường 1,8 V hoặc 3,3 V). Nếu module dùng chân này làm power enable mức cao, adapter tự chuyển đổi |
| 12 | Không nối | — | Tự cấp nếu module cần LED hoặc clock ở chân này |
| 13, 14 | I2C_SCL, I2C_SDA | Kéo lên 3V3 bằng R22/R23 4,7 kΩ | Chuyển mức nếu camera dùng IO 1,8 V |
| 15 | 3V3 | Rail 3V3 của board | Tạo các rail camera cần (ví dụ 1,8 V, 2,8 V); dòng tiêu thụ tính vào tải 3V3 |

Logic reset bị đảo qua Q1: GPIO26 = 1 thì Q1 dẫn, chân 11 xuống thấp, camera bị reset. GPIO26 = 0, hoặc lúc khởi động khi GPIO chưa được cấu hình (R63 100 kΩ giữ gate Q1 ở mức thấp), chân 11 được pull-up trên adapter kéo lên và camera chạy.

### 4.11. Màn hình

**J6** là đầu FFC 15 chân, bước 1 mm. P4 xuất hình qua MIPI DSI với hai lane dữ liệu và một cặp clock. Đầu nối có 3V3 và bus I²C.

Thứ tự chân J6 theo kiểu đầu DSI 15 chân phổ biến: chân 2–3 DATA1, 5–6 CLK, 8–9 DATA0, 11–12 I²C, 14–15 3V3, các chân còn lại GND. J6 **chỉ cấp 3V3**, không có 5 V. Màn hình hoặc đèn nền cần 5 V phải được cấp nguồn riêng, hoặc nối qua adapter trung gian. Trước khi cắm phải đối chiếu pinout và chiều mặt tiếp xúc của cáp ở cả hai đầu.

### 4.12. microSD và đo dòng/áp

Khe **J2 DM3AT-SF-PEJM5** dùng SDMMC 4-bit và tín hiệu SD_DET. **U8 INA226** đọc dòng qua shunt **R24 10 mΩ** và áp trên 5V_SYS; P4 đọc kết quả qua I²C ở địa chỉ 0x40 (A0/A1 nối GND) (REF-10).

### 4.13. Ethernet và USB High-Speed

P4 nối **U2 IP101GRI** bằng RMII và MDC/MDIO. **Y2** cấp dao động 25 MHz cho PHY, U2 tạo clock RMII 50 MHz. Hai cặp MDI nối U2 với **J9 HR913550A**, cổng RJ45 có biến áp tích hợp (REF-12).

### 4.14. Audio và cảm biến ánh sáng

Micro electret **MK1** đưa tín hiệu analog vào codec **U10 ES8311**. Codec trao đổi mẫu âm thanh qua I²S và được cấu hình qua I²C ở địa chỉ 0x18 (CE nối GND) (REF-11). Tín hiệu phát đi qua ampli **U12 NS4150B** đến đầu nối loa **J10**. **U9 VEML7700-TT** đo ánh sáng môi trường qua I²C ở địa chỉ 0x10 (REF-13). Ba IC trên bus I²C chung không trùng địa chỉ.

## 5. Cơ sở thiết kế và lựa chọn linh kiện

### 5.1. Phương pháp xác lập thông số

Thông số linh kiện được chọn từ yêu cầu hệ thống, giới hạn datasheet và mạch tham khảo của hãng. Với các ngưỡng chia áp cần xét sai số điện trở, sai số ngưỡng IC và dòng rò chân. Với đường công suất cần xét sụt áp, tổn hao và điều kiện chuyển nguồn.

### 5.2. Tụ nguồn và mạng phân phối nguồn

Tụ cục bộ hỗ trợ dòng quá độ và giảm trở kháng mạng cấp nguồn. Việc chọn tụ phải xét điện dung hiệu dụng dưới điện áp DC, sai số/nhiệt độ, ESR/ESL và đường nối. Tụ đầu vào/đầu ra bộ ổn áp còn ảnh hưởng đáp ứng và ổn định vòng điều khiển.

### 5.3. BOM

[BOM.xlsx](../BOM.xlsx) gồm 239 linh kiện lắp và 5 vị trí DNP (R5, R6, C37, C54, C55), chia sheet theo nhóm linh kiện, kèm footprint và nguồn mua.

### 5.4. Mạng LC của U11

Trong mô hình buck lý tưởng dòng liên tục, `V_L = L × di/dt` và `VOUT ≈ D × VIN`. Điểm 5 V → 3,3 V tương ứng D ≈ 66%.

Với cùng điện áp trên L, tăng điện cảm làm dòng biến đổi chậm hơn và giảm độ gợn; giảm điện cảm làm dòng đỉnh tăng. L3 = 4,7 µH, tụ đầu vào 10 µF, tụ đầu ra 2 × 22 µF và bootstrap 100 nF theo cấu hình khuyến nghị AP63300 (REF-03).

## 6. Bố trí PCB

### 6.1. Stack-up

| Lớp | Vai trò |
|---|---|
| F.Cu | Linh kiện và tín hiệu |
| In1.Cu | Mặt GND liền |
| In2.Cu | Mặt nguồn: 3V3, 5V_SYS, đảo VDD_HP dưới U4, và một số tín hiệu |
| B.Cu | Tín hiệu và linh kiện phụ |

Board 100 × 70 mm, dày 1,6 mm, bốn lỗ bắt vít ở góc.

### 6.2. Quy tắc chính

- **Nguồn:** vòng dòng đóng cắt của U11 và U5 giữ ngắn, tụ đầu vào sát chân IC. Đảo VDD_HP trên In2 nằm dưới U4 để cấp ba chân nguồn lõi.
- **Đo dòng:** đường sense của INA226 nối Kelvin vào hai đầu shunt R24, tách khỏi đường công suất.
- **Clock:** thạch anh 40 MHz có netclass riêng, cấm via trên đường XTAL.
- **Giao tiếp tốc độ cao:** các cặp USB, MIPI và Ethernet có netclass và quy tắc riêng trong project KiCad. Tín hiệu trên lớp ngoài có mặt tham chiếu liền ở lớp trong kế bên.
- **Silkscreen:** nhãn chức năng cho các đầu nối và nút nhấn, tên board và revision.

### 6.3. Kiểm tra

Kết quả trên bản hiện tại, chạy bằng KiCad 10:

| Kiểm tra | Kết quả | Các mục còn lại và lý do giữ |
|---|---|---|
| ERC | **0 lỗi**, 7 cảnh báo, 1 ngoại lệ | 7 cảnh báo `multiple_net_names`: một số rail có thêm nhãn theo tên chân P4 (ví dụ `3V3` và `VDD_LDO`, `VDDO_3` và `VDD_MIPI_DPHY`) để schematic dễ đối chiếu với datasheet; netlist dùng tên đầu. Ngoại lệ `pin_to_pin` ở chân ST của U7: ST là đầu ra cực máng hở, nối GND theo datasheet TPS2121 khi không dùng (REF-05), nằm chung net GND với PWR_FLAG; lý do được ghi trong project. Các chân dự phòng của U1 được đánh dấu không nối |
| DRC | **0 lỗi**, 0 kết nối thiếu, 14 cảnh báo | 14 cảnh báo `lib_footprint_mismatch`: footprint trên board khác bản thư viện hiện tại (thư viện KiCad đã cập nhật, hoặc footprint đã chỉnh trong project). Giữ bản trên board vì layout đã đi dây theo pad hiện có |
| Schematic ↔ PCB | Khớp | Không có lệch giữa linh kiện, giá trị, footprint và net |

## 7. Tài liệu tham khảo

| ID | Tài liệu | Phạm vi áp dụng |
|---|---|---|
| REF-01 | [ESP32-P4 rev 1.3 Datasheet](https://documentation.espressif.com/esp32-p4-chip-revision-v1.3_datasheet_en.html) | Pinout, nguồn, strapping và bộ nhớ |
| REF-02 | [ESP32-P4 Hardware Design Guidelines](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32p4/schematic-checklist-esp32p4.html) | Hướng dẫn thiết kế họ ESP32-P4 |
| REF-03 | [AP63300](https://www.diodes.com/datasheet/download/AP63300_AP63301.pdf) | Buck 3,3 V |
| REF-04 | [TLV62569](https://www.ti.com/lit/ds/symlink/tlv62569.pdf) | Buck nguồn lõi |
| REF-05 | [TPS2121](https://www.ti.com/lit/ds/symlink/tps2121.pdf) | Chọn nguồn, PR1/CP2, ILIM, SS và ST |
| REF-06 | [USB Serial/JTAG trên ESP32-P4](https://docs.espressif.com/projects/esp-idf/en/stable/esp32p4/api-guides/usb-serial-jtag-console.html) | Nạp, console và debug |
| REF-07 | [TPD2E2U06](https://www.ti.com/lit/ds/symlink/tpd2e2u06.pdf) | Bảo vệ ESD dữ liệu |
| REF-08 | [Richtek USB Type-C Power Delivery Solutions](https://www.richtek.com/Design%20Support/Technical%20Document/AN056) | CC/Rd và nhận diện phía nhận nguồn |
| REF-09 | [Winbond W25Q-JV](https://www.winbond.com/hq/product/code-storage-flash/qspi-nor/w25q-jv/?__locale=en) | Flash |
| REF-10 | [INA226](https://www.ti.com/lit/ds/symlink/ina226.pdf) | Đo dòng/áp, hiệu chuẩn và địa chỉ I²C |
| REF-11 | [ES8311](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1157/ES8311.pdf) | Codec audio |
| REF-12 | [IP101GRI](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1217/IP101GRI_Datasheet.pdf) | PHY Ethernet, strapping và RMII |
| REF-13 | [VEML7700](https://www.vishay.com/docs/84286/veml7700.pdf) | Cảm biến ánh sáng |
