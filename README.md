# LuxPower Dongle ESP32-C3 — Phiên bản Nâng cao

Firmware độc lập chạy trực tiếp trên Dongle ESP32-C3 cho biến tần LuxPower (tách biệt hoàn toàn với repo cũ), tích hợp điều khiển sạc lưới thông minh, giới hạn an toàn phần cứng và tự động tối ưu điện 3 giá EVN không phụ thuộc Home Assistant.

---

## Các chức năng chính trong bản cập nhật

### 1. Tự động 3 giá EVN (Độc lập 100% trên Dongle)
- Công tắc **`Tự động 3 giá EVN`** (lưu trạng thái trong NVS):
  - **Khung Thấp điểm (`22:35 – 06:00`):** tự đặt `Sạc AC 3 = 22:35 ~ 06:00`, sạc tới **`SOC sạc thấp điểm`** (mặc định `50%`) và đặt `On-Grid Cut-Off SOC = 90%` để ưu tiên dùng lưới thấp điểm, chừa dung lượng đón nắng ngày hôm sau.
  - **Khung Đón nắng (`06:00` -> trước giờ sạc bù):** hạ `On-Grid Cut-Off SOC` về **`SOC giữ lại tối thiểu`** (mặc định `15%`) để xả bình thường và đón PV.
  - **Khung Sạc bù trước Cao điểm (mục tiêu `17:15`):** tự tính thời gian cần sạc dựa trên `Dung lượng Pin` (mặc định `16.0 kWh`), `Battery SOC` hiện tại và `AC Charge Power` (hiệu suất `92%`). Nếu trời mưa/thiếu nắng làm `SOC < 98%` khi đến mốc `17:15 - T_sạc`, dongle tự kích hoạt sạc bù để kịp `100%` trước giờ cao điểm chiều.
  - **Khung Cao điểm (`17:15 – 22:35`):** giữ `On-Grid Cut-Off SOC = 15%` để xả tối đa, tránh mua điện giá cao điểm.
  - Tự nhường quyền nếu người dùng đang bật **`Sạc Pin bằng Điện lưới`** thủ công.

### 2. Dự báo Pin & Lịch sạc bù (Chạy trên Dongle)
- **`Dự kiến Pin` (`ts_batt_eta`):** làm mượt `Battery Power` bằng EMA để dự báo giờ chạm mức giữ `15%` (khi đang xả) hoặc giờ đầy `100%` (khi đang sạc), ví dụ: `Hết 15% lúc 19:40 (3g15p)`.
- **`Lịch sạc bù 17:15` (`ts_evn_topup_eta`):** liên tục cập nhật mốc giờ cần bắt đầu sạc lưới để kịp `100%` trước `17:15`.

### 3. Nút `"Sạc Pin bằng Điện lưới"` (thay thế `Quick Charge 1hr`)
- **`Tắt`:** dừng sạc cưỡng bức và khôi phục nguyên trạng cấu hình trước đó (giữ nguyên `Sạc AC = ON` nếu trước đó đang bật để không ảnh hưởng Khung 1 & Khung 2).
- **`Sạc dự trữ`:** sạc tới `100%` và đặt `On-Grid Cut-Off SOC = 100%` để giữ nguyên không xả.
- **`Sạc xong xả`:** sạc tới đúng mức `SOC dừng sạc AC` đang cài (liên tục 30s), sau đó tự trả lại cấu hình cũ để xả dùng bình thường.
- Hỗ trợ chuyển thẳng giữa `Sạc dự trữ` <-> `Sạc xong xả` mà không mất snapshot gốc (`lux_gc_has_snap`), tự hủy nếu tắt tay `Sạc AC`, và lưu trạng thái qua reboot trong NVS.

### 4. Giới hạn an toàn trong Firmware
- **Giới hạn `AC Charge Power` theo số lượng pin (`u16(96)`):**
  - `<= 1` pin lưu trữ: khóa cứng tối đa **`6.0 kW`** (bảo vệ đường dây).
  - `>= 2` pin lưu trữ: mở mặc định theo biến tần (tối đa `20.0 kW`).
- **Giới hạn `Off-Grid Cut-Off SOC` (`reg 125`) & `On-Grid Cut-Off SOC` (`reg 105`):** khóa cứng tối thiểu **`10%`** để bảo vệ pin Lithium.

### 5. Khung giờ Sạc AC (`HH:MM` từng phút)
- Cả 6 entity `Sạc AC 1/2/3 - Bắt đầu / Kết thúc` dùng `text` (`HH:MM`) chính xác từng phút qua MQTT, đồng bộ 2 chiều với HA Time Picker và tự dọn sạch các topic `select`/`time` cũ.

---

## Thông số mặc định (có thể chỉnh trực tiếp trên HA)
| Thông số | Mặc định | Phạm vi |
|---|---:|---|
| `Dung lượng Pin` | `16.0 kWh` | `1.0 – 100.0 kWh` |
| `SOC giữ lại tối thiểu` | `15%` | `10 – 50%` |
| `SOC sạc thấp điểm` | `50%` | `20 – 100%` |
| `Off-Grid / On-Grid Cut-Off SOC` | `>= 10%` | `10 – 90% / 100%` |
| `AC Charge Power` (1 pin / >=2 pin) | `<= 6.0 kW` / theo biến tần | `0 – 20.0 kW` |
