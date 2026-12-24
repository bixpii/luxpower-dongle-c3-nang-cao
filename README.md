# LuxPower Dongle ESP32-C3 — Phiên bản Nâng cao

> Repo này được phát triển độc lập dựa trên nền tảng bản gốc `luxpower-dongle-c3` (LuxPower Dongle Core + RS485 + LuxCloud + MQTT TLS + Bộ tính tiền điện 3 giá EVN), tập trung vào các nâng cấp **gọn nhẹ, ổn định, bảo vệ phần cứng & điều khiển sạc lưới thông minh ngay trên Dongle ESP32-C3** (tách riêng phần tự động né cao điểm nâng cao sang Home Assistant Add-on sau này).

---

## So sánh nhanh: Bản gốc vs. Bản Nâng cao

| Tính năng | Bản gốc (`luxpower-dongle-c3`) | Bản Nâng cao (`luxpower-dongle-c3-nang-cao`) |
|---|---|---|
| **Hẹn giờ sạc nhanh** | `Quick Charge 1hr` (chạy 60 phút rồi tắt, dễ bị đè `T3`) | Thay bằng nút **`Sạc Pin bằng Điện lưới`** (`Tắt` / `Sạc dự trữ` / `Sạc xong xả`), tự lưu & trả lại cấu hình cũ nguyên vẹn |
| **3 khung giờ Sạc AC** | Chỉ có ở bản sửa rời hoặc bước 5 phút | Đủ cả **6 ô nhập `HH:MM` từng phút** (`Sạc AC 1/2/3`), đồng bộ 2 chiều với HA Time Picker |
| **Bảo vệ công suất sạc AC** | Khóa cứng `6 kW` hoặc theo biến tần | **Tự nhận diện số pin:** `<= 1` pin khóa tối đa `6.0 kW` bảo vệ dây dẫn; `>= 2` pin mở mặc định theo biến tần |
| **Bảo vệ cạn pin Lithium** | Cho phép nhập `0%` | Khóa cứng **`Off-Grid` & `On-Grid Cut-Off SOC >= 10%`** ngay trong firmware |

---

## Giải thích chi tiết từng nâng cấp

### 1. Nút `"Sạc Pin bằng Điện lưới"` (thay cho `Quick Charge 1hr`)
Gồm 3 chế độ gọn gàng, lưu trạng thái trong bộ nhớ Flash (NVS) nên mất điện/reboot dongle vẫn nhớ:
1. **`Tắt`:** dừng sạc lưới cưỡng bức và khôi phục toàn bộ thông số cũ (`T3`, `SOC dừng sạc AC`, `On-Grid Cut-Off SOC`). *Lưu ý: nếu trước đó `Sạc AC` đang bật để chạy Khung 1 & Khung 2 thì dongle **giữ nguyên `Sạc AC = ON`**, không làm gián đoạn lịch cũ.*
2. **`Sạc dự trữ`:** sạc đầy `100%` và đẩy `On-Grid Cut-Off SOC = 100%` để giữ nguyên pin đầy, **không xả** (rất hữu ích trước khi mất điện / bão).
3. **`Sạc xong xả`:** sạc tới đúng mức **`SOC dừng sạc AC`** bạn đang cài (giữ ổn định 30 giây), rồi tự động trả lại `T3` & cấu hình cũ để pin tự xả dùng bình thường.
- Hỗ trợ chuyển thẳng giữa **`Sạc dự trữ`** <-> **`Sạc xong xả`** mà không mất snapshot gốc, và tự hủy nếu bạn gạt tắt tay công tắc `Sạc AC`.

### 2. Giới hạn an toàn phần cứng ngay trong Firmware
- **Bảo vệ đường dây theo số lượng pin (`u16(96)`):**
  - Khi phát hiện chỉ có **`<= 1` pin lưu trữ**: `AC Charge Power` bị khóa cứng tối đa **`6.0 kW`** (cả khi chỉnh trên HA lẫn khi đọc từ inverter).
  - Khi phát hiện **`>= 2` pin lưu trữ**: mở mặc định theo công suất biến tần (tối đa `20.0 kW`).
- **Bảo vệ pin Lithium:** khóa cứng **`Off-Grid Cut-Off SOC` (`reg 125`)** và **`On-Grid Cut-Off SOC` (`reg 105`) >= `10%`**, không cho phép xả cạn kiệt dưới `10%`.

### 3. Khung giờ Sạc AC (`HH:MM` từng phút)
- Cả 6 entity `Sạc AC 1/2/3 - Bắt đầu / Kết thúc` dùng `text` (`HH:MM`) chính xác từng phút qua MQTT, đồng bộ 2 chiều với HA Time Picker và tự dọn sạch các topic `select`/`time` cũ.

---

## Cập nhật OTA
- Link firmware OTA mặc định của repo này:
  - `https://raw.githubusercontent.com/bixpii/luxpower-dongle-c3-nang-cao/main/ota-update/firmware.ota.bin`
  - `https://raw.githubusercontent.com/bixpii/luxpower-dongle-c3-nang-cao/main/ota-update/firmware.ota.bin.md5`
