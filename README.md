# LuxPower Dongle ESP32-C3 — Phiên bản Nâng cao

> Repo này được phát triển độc lập dựa trên nền tảng bản gốc `luxpower-dongle-c3` (LuxPower Dongle Core + RS485 + LuxCloud + MQTT TLS + Bộ tính tiền điện 3 giá EVN), bổ sung các tính năng **tự động thông minh & bảo vệ pin chạy độc lập 100% ngay trên Dongle ESP32-C3** (không phụ thuộc Home Assistant hay Internet).

---

## So sánh nhanh: Bản gốc vs. Bản Nâng cao

| Tính năng | Bản gốc (`luxpower-dongle-c3`) | Bản Nâng cao (`luxpower-dongle-c3-nang-cao`) |
|---|---|---|
| **Hẹn giờ sạc nhanh** | `Quick Charge 1hr` (chạy 60 phút rồi tắt, dễ bị đè `T3`) | Thay bằng nút **`Sạc Pin bằng Điện lưới`** (`Tắt` / `Sạc dự trữ` / `Sạc xong xả`), tự lưu & trả lại cấu hình cũ nguyên vẹn |
| **3 khung giờ Sạc AC** | Chỉ có ở bản sửa rời hoặc bước 5 phút | Đủ cả **6 ô nhập `HH:MM` từng phút** (`Sạc AC 1/2/3`), đồng bộ 2 chiều với HA Time Picker |
| **Tự động điện 3 giá EVN** | Chưa có (phải chỉnh tay hoặc dùng HA Automation) | **Có sẵn trên Dongle (`Sạc tự động né cao điểm`):** tự sạc thấp điểm `22:35–06:00`, tự tính giờ sạc bù trước `17:15`, tự xả né cao điểm `17:15–22:35` |
| **Dự báo hết/đầy pin** | Chưa có | **2 cảm biến trực tiếp trên Dongle:** `Dự kiến Pin` (giờ hết/đầy) & `Lịch sạc bù 17:15` |
| **Bảo vệ công suất sạc AC** | Khóa cứng `6 kW` hoặc theo biến tần | **Tự nhận diện số pin:** `<= 1` pin khóa tối đa `6.0 kW` bảo vệ dây dẫn; `>= 2` pin mở mặc định theo biến tần |
| **Bảo vệ cạn pin Lithium** | Cho phép nhập `0%` | Khóa cứng **`Off-Grid` & `On-Grid Cut-Off SOC >= 10%`** ngay trong firmware |

---

## Giải thích chi tiết & dễ hiểu từng nâng cấp

### 1. `Sạc tự động né cao điểm` (Đọc thẳng từ Inverter, không cần cài thêm trên HA)
Giải quyết bài toán thực tế khi dùng điện 3 giá: *sáng cần chừa trống pin để đón nắng PV miễn phí, nhưng chiều tối `17:00–17:30` bước vào giờ Cao điểm (điện đắt nhất) mà trời mưa/hết nắng sớm thì lại thiếu pin.*

Khi bật công tắc **`Sạc tự động né cao điểm`** (chạy độc lập 100% trên chip ESP32-C3, **tự đọc dung lượng pin BMS `u16(97) × 51.2V` và mức `On-Grid`/`Off-Grid Cut-Off SOC` trực tiếp từ inverter**, không tạo thêm thanh cấu hình thừa trên HA):
- **Đêm Thấp điểm (`22:35 – 06:00`, điện rẻ nhất):**
  - Dongle tự bật sạc lưới qua `T3` tới **`50%`** (vừa đủ dùng buổi sáng mà vẫn **chừa trống `50%` để đón nắng trưa**).
  - Đặt `On-Grid Cut-Off SOC = 90%` để ban đêm ưu tiên dùng điện lưới giá rẻ, không xả pin.
- **Ban ngày Đón nắng (`06:00` -> trước giờ sạc bù):**
  - Dongle trả `On-Grid Cut-Off SOC` về đúng mức bạn đang cài trên inverter (ví dụ `15%`) để pin xả/nạp theo nắng PV bình thường.
- **Tự canh Sạc bù trước giờ Cao điểm (`17:15`):**
  - Dựa vào **dung lượng pin đọc từ BMS**, `% Pin` hiện tại và `AC Charge Power` (hiệu suất `92%`), dongle liên tục tính ra **giờ phải bắt đầu sạc bù** để đúng **`17:15`** pin chạm **`100%`**.
  - Nếu trời nắng tốt -> PV tự đẩy pin lên -> giờ sạc bù tự lùi lại (hoặc không cần sạc lưới).
  - Nếu trời mưa/thiếu nắng -> đúng giờ tính toán mà `SOC < 98%`, dongle tự bật sạc lưới ở giá Bình thường để **kịp đầy `100%` trước `17:15`**.
- **Chiều tối Cao điểm (`17:15 – 22:35`, điện đắt nhất):**
  - Dongle tắt sạc bù, giữ `On-Grid Cut-Off SOC` theo cài đặt inverter (ví dụ `15%`) để pin xả hết lực gánh tải nhà, **né mua điện giá cao điểm**.
- *(Nếu bạn bật tay **`Sạc Pin bằng Điện lưới`** thì chế độ tự động tự nhường quyền, không ghi đè lệnh tay.)*

### 2. Dự báo Pin & Lịch sạc bù (Chạy trực tiếp trên Dongle)
- **`Dự kiến Pin`:** tự động lấy `On-Grid Cut-Off SOC` (khi có điện lưới, ví dụ `15%`) hoặc `Off-Grid Cut-Off SOC` (khi mất điện, ví dụ `10%`) và làm mượt công suất sạc/xả bằng trung bình trượt (EMA):
  - Đang xả: báo rõ **`Hết 15% lúc HH:MM (Xg Yp)`** (hoặc `Hết 10% lúc ...` khi mất lưới).
  - Đang sạc: báo rõ **`Đầy 100% lúc HH:MM (Xg Yp)`**.
- **`Lịch sạc bù 17:15`:** báo rõ **`Sạc bù lúc HH:MM (cần Xg Yp)`** hoặc **`Đã đủ 100% trước 17:15`**.

### 3. Nút `"Sạc Pin bằng Điện lưới"` (thay cho `Quick Charge 1hr`)
Gồm 3 chế độ gọn gàng, lưu trạng thái trong bộ nhớ Flash (NVS) nên mất điện/reboot dongle vẫn nhớ:
1. **`Tắt`:** dừng sạc lưới cưỡng bức và khôi phục toàn bộ thông số cũ (`T3`, `SOC dừng sạc AC`, `On-Grid Cut-Off SOC`). *Lưu ý: nếu trước đó `Sạc AC` đang bật để chạy Khung 1 & Khung 2 thì dongle **giữ nguyên `Sạc AC = ON`**, không làm gián đoạn lịch cũ.*
2. **`Sạc dự trữ`:** sạc đầy `100%` và đẩy `On-Grid Cut-Off SOC = 100%` để giữ nguyên pin đầy, **không xả** (rất hữu ích trước khi mất điện / bão).
3. **`Sạc xong xả`:** sạc tới đúng mức **`SOC dừng sạc AC`** bạn đang cài (giữ ổn định 30 giây), rồi tự động trả lại `T3` & cấu hình cũ để pin tự xả dùng bình thường.
- Hỗ trợ chuyển thẳng giữa **`Sạc dự trữ`** <-> **`Sạc xong xả`** mà không mất snapshot gốc, và tự hủy nếu bạn gạt tắt tay công tắc `Sạc AC`.

### 4. Giới hạn an toàn phần cứng ngay trong Firmware
- **Bảo vệ đường dây theo số lượng pin (`u16(96)`):**
  - Khi phát hiện chỉ có **`<= 1` pin lưu trữ**: `AC Charge Power` bị khóa cứng tối đa **`6.0 kW`** (cả khi chỉnh trên HA lẫn khi đọc từ inverter).
  - Khi phát hiện **`>= 2` pin lưu trữ**: mở mặc định theo công suất biến tần (tối đa `20.0 kW`).
- **Bảo vệ pin Lithium:** khóa cứng **`Off-Grid Cut-Off SOC` (`reg 125`)** và **`On-Grid Cut-Off SOC` (`reg 105`) >= `10%`**, không cho phép xả cạn kiệt dưới `10%`.

---

## Thông số đọc tự động từ Inverter (không cần cấu hình thêm)
| Thông số | Nguồn đọc trên Inverter | Ý nghĩa |
|---|---|---|
| Dung lượng Pin (kWh) | `u16(97) × 51.2V` (mặc định `16.0 kWh` nếu BMS = `0`) | Dùng để tính giờ hết pin & giờ sạc bù `17:15` |
| SOC giữ lại khi có/mất lưới | `On-Grid Cut-Off` (`reg 105`) / `Off-Grid Cut-Off` (`reg 125`) | Tự đổi theo trạng thái điện lưới (`>= 10%`) |
| `Off-Grid / On-Grid Cut-Off SOC` | `>= 10%` (`10 – 90% / 100%`) | Khóa an toàn chống kiệt pin Lithium |
| `AC Charge Power` | `<= 6.0 kW` (`<= 1` pin) / theo biến tần (`>= 2` pin) | Tự động giới hạn theo số lượng pin phát hiện |

---

## Cập nhật OTA
- Link firmware OTA mặc định của repo này:
  - `https://raw.githubusercontent.com/bixpii/luxpower-dongle-c3-nang-cao/main/ota-update/firmware.ota.bin`
  - `https://raw.githubusercontent.com/bixpii/luxpower-dongle-c3-nang-cao/main/ota-update/firmware.ota.bin.md5`
