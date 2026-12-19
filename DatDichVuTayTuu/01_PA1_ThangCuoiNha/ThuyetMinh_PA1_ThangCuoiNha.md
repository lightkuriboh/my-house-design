# PA1 · Lõi Thang Cuối Nhà — Đất Dịch Vụ Tây Tựu (5×16m)

> **Trạng thái:** Hồ sơ thiết kế sơ bộ đầy đủ (đã tách 4 bộ CAD + PDF A3 + mô hình 3D FPS tương tác).  
> **Mô hình 3D FPS (tối đa ánh sáng, có hàng xóm 7 tầng & đường đôi):** [House_3D_PA1_Walkthrough.html](./House_3D_PA1_Walkthrough.html)  
> **Mặt bằng 2D tương tác (offline):** [MatBang_PA1_ThangCuoiNha.html](./MatBang_PA1_ThangCuoiNha.html)

## 1. Cấu trúc bộ hồ sơ PA1 (tách 4 bộ môn CAD độc lập)
Mỗi bộ gồm **1 file `.dxf` chuẩn AC1009/R12 (đơn vị mm, 50 layer phân màu, mở trực tiếp trên CADCraft / AutoCAD / LibreCAD)** và **1 file `.pdf` vector khổ A3 ngang**:
1. **[01_KienTruc_KetCau](./01_KienTruc_KetCau)** *(6 bản vẽ: `KC-01..02`, `KT-01..04`)* — Móng cọc BTCT, dầm giằng, kết cấu cột-dầm-sàn, mặt bằng T1–Mái, mặt cắt dọc A-A, mặt đứng Đông Bắc & Tây Nam.
   - [BanVe_01_KienTruc_KetCau_PA1_CAD.dxf](./01_KienTruc_KetCau/BanVe_01_KienTruc_KetCau_PA1_CAD.dxf) · [HoSo_01_KienTruc_KetCau_PA1.pdf](./01_KienTruc_KetCau/HoSo_01_KienTruc_KetCau_PA1.pdf)
2. **[02_VatLieu_HoanThien_Kinh](./02_VatLieu_HoanThien_Kinh)** *(3 bản vẽ: `VL-01..03`)* — Hoàn thiện sàn/tường/trần, bảng thống kê cửa/vách kính, chi tiết mái kính giếng trời `MK-01`.
   - [BanVe_02_VatLieu_HoanThien_Kinh_PA1_CAD.dxf](./02_VatLieu_HoanThien_Kinh/BanVe_02_VatLieu_HoanThien_Kinh_PA1_CAD.dxf) · [HoSo_02_VatLieu_HoanThien_Kinh_PA1.pdf](./02_VatLieu_HoanThien_Kinh/HoSo_02_VatLieu_HoanThien_Kinh_PA1.pdf)
3. **[03_DienNuoc_MEP](./03_DienNuoc_MEP)** *(3 bản vẽ: `ME-01..02`, `CN-01`)* — Điện chiếu sáng, ổ cắm, LAN Cat6A, điều hòa, sạc EV 7 kW, báo cháy PCCC, Solar PV Hybrid 5,5 kWp, cấp thoát nước & sơ đồ đứng 2 hộp kỹ thuật `HKT-1 / HKT-2`.
   - [BanVe_03_DienNuoc_MEP_PA1_CAD.dxf](./03_DienNuoc_MEP/BanVe_03_DienNuoc_MEP_PA1_CAD.dxf) · [HoSo_03_DienNuoc_MEP_PA1.pdf](./03_DienNuoc_MEP/HoSo_03_DienNuoc_MEP_PA1.pdf)
4. **[04_NoiThat_GiaDung](./04_NoiThat_GiaDung)** *(3 bản vẽ: `NT-01..03` + thuyết minh)* — Bố trí nội thất & thiết bị gia dụng thiết yếu T1–Tum.
   - [BanVe_04_NoiThat_GiaDung_PA1_CAD.dxf](./04_NoiThat_GiaDung/BanVe_04_NoiThat_GiaDung_PA1_CAD.dxf) · [HoSo_04_NoiThat_GiaDung_PA1.pdf](./04_NoiThat_GiaDung/HoSo_04_NoiThat_GiaDung_PA1.pdf) · [ThietKe_04_NoiThat_GiaDung_PA1.md](./04_NoiThat_GiaDung/ThietKe_04_NoiThat_GiaDung_PA1.md)

## 2. Thông số lô đất & quyết định thiết kế đã chốt
- **Lô đất:** `5,0 × 16,0 m = 80,0 m²` (xây hết đất, tường bao `220 mm` → lọt lòng `4,56 × 15,56 m`).
- **Mặt trước (Đông Bắc):** Vỉa hè `2 m` + đường `4 m` + đường `4 m` ngược chiều + vỉa hè `2 m` (lộ giới `12 m`). Ban công hở T2–T6 đua **`1,0 m`** *(tạm tính, kiểm tra lại GPXD 1/500 ô DV cụ thể)*.
- **Mặt sau (Tây Nam):** Ngõ cứu hỏa tiêu chuẩn (`~3,5 m`, không đua ban công). Áp dụng **PA B — tường gạch đặc `220 mm` sơn chống thấm đàn hồi + cửa sổ mở** (thay cho vách kính kịch trần & lam ngoài để chống nắng chiều Tây Nam, tăng an ninh/PCCC và tiết kiệm `~110–158 triệu`, hoặc `~100–150 triệu` nếu nâng cấp kính hộp Low-E).
- **Quy mô & chiều cao:** `6 tầng + 1 tầng lửng + 1 tum` — cao mái Tum **`24,00 m`** (chóp kính giếng trời **`+24,55 m`**).
  - `T1 ±0,00 (3,3m)` · `Lửng +3,30 (2,6m)` · `T2 +5,90 (3,1m)` · `T3 +9,00 (3,1m)` · `T4 +12,10 (3,1m)` · `T5 +15,20 (3,1m)` · `T6 +18,30 (3,2m)` · `Tum +21,50 (2,5m)`.
- **Hệ số sử dụng đất (FAR):** `538,2 / 80 =` **`6,73 lần`** *(≤ 7,0 theo QCVN 01:2021/BXD)*. Lửng `~50 m²` (`62,5% ≤ 65%`), mái cứng Tum `~23,8 m²` (`29,8% ≤ 30%`).
- **Giải pháp tối đa ánh sáng tự nhiên:**
  - **Giếng trời nới rộng `2,80 × 1,40 m = 3,92 m²`** (+26% so với `2,6×1,2m`), bắt đầu từ sàn `T3` thẳng lên mái Tum, tường sơn trắng phản xạ `>90%`, mái kính dán cường lực `13,52 mm` nâng cao `+550 mm` có chớp gió 4 phía.
  - **Mặt tiền Đông Bắc:** Kính hộp **Low-E 24 mm** (`6+12Ar+6`, trung tính ấm, `VLT ≥ 68%`) kịch trần, thông tầng `5,9 m` tại T1+Lửng, lan can ban công **kính cường lực 12 mm không khung**.
  - **Mặt sau Tây Nam & lõi thang (PA B):** **Thang máy MRL 450 kg** (mặt hướng hành lang giữ **kính dán an toàn `10,38 mm`** lấy sáng; vách sau giáp WC/Kho/Kỹ thuật tại trục `X = 2,02 m` xây **tường gạch đặc `110 mm`** chống thấm, cách âm và kín đáo 100% — giữ nguyên lọt lòng giếng `1,60 × 1,65 m`, WC/Kho còn `~2,8 m²` và tiết kiệm `~30–45 triệu`); mặt sau tường gạch `220 mm` (T1 dưới chiếu nghỉ xây đặc chống trộm, bệ cửa đặc `+1,05 m`) mở **7 cửa sổ chiếu nghỉ thang bộ `1,40 × 1,20 m`** (`1,68 m² ≥ 1,2 m²/tầng` theo Mục 3.4.8 `QCVN 06:2022/BXD`), **1 cửa sổ đỉnh thang `1,40 × 0,90 m`**, **7 cửa sổ hành lang sau `0,85 × 1,10 m`** (`Lửng–Tum`, thoát hiểm/thông gió) và **8 cửa sổ WC kính mờ `1,00 × 1,00 m`** (bệ `+1,35 m`, Tum cao `0,90 m`); khung nhôm Xingfa 55 + kính dán an toàn `8,38 mm` *(khuyến nghị nâng cấp kính hộp Low-E)*. Bên trong có **vách kính cường lực khung đồng kịch trần** ngăn buồng thang với hành lang sau (gờ chân `15 cm`), **20 lam dọc gỗ óc chó** (khe hở `~7,8 cm` an toàn trẻ em) và tay vịn đồng liên tục 2 bên.
  - **Vách kính nội bộ:** Cửa kính kịch trần rộng `1,40 m` từ phòng Mẹ (T3), phòng Làm việc (T3), Master Bath & Master (T4), Con 2 & WC1 (T5) mở thẳng vào giếng trời; ô kính trên cao dọc hành lang T3/T5.

## 3. Lưới trục kết cấu (dùng chung cho cả 4 file DXF)
- **Trục dọc (theo chiều sâu `X`, mm):** `1 (110)` · `2 (3720)` · `3 (8720)` · `4 (11620)` · `5 (15890)` — nhịp lớn nhất `5,00 m`, không có cột giữa phòng.
- **Trục ngang (theo bề rộng `Y`, mm):** `A (110)` · `B (4890)` — 10 cột `220×400` (T1–T3) / `220×350` (T4–T6) nằm âm hoàn toàn trong tường biên `220 mm`.
- **Móng:** 26 tim cọc BTCT `250×250` (4 đài biên 2 cọc, 6 đài giữa 3 cọc), dầm giằng `300×600`, hố PIT thang máy `-1,40 m`, bể nước ngầm Inox `4 m³`, bể phốt `3,5 m³`. *(Cần kiểm toán lại theo hồ sơ khảo sát địa chất thực tế.)*

## 4. Phân tầng công năng (chế độ mặc định: thuê `T1 + Lửng + T2`)
| Tầng | Cao độ | Công năng chính | Diện tích lọt lòng chính |
|---|---|---|---|
| **Tum** | `+21,5 m` | Phòng thờ (quay ĐB) + Giặt phơi (mái kính) + Sân thượng ĐB | Thờ `11,3` · Giặt `7,3` · Sân `~25,1 m²` |
| **T6** | `+18,3 m` | Khách/SHC (ĐB) + Khu ăn + Bếp & đảo + WC | Khách `19,4` · Ăn `8,9` · Bếp `17,3 m²` |
| **T5** | `+15,2 m` | 2 PN Con (ngay dưới Khách T6) + 2 WC khép kín | Con 1 `16,0` + WC `3,4` · Con 2 `13,5` + WC `3,9 m²` |
| **T4** | `+12,1 m` | Master Suite (kẹp giữa LV T3 & Con T5) | PN `19,4` · WIC `8,9` · Tắm bồn `12,4 m²` |
| **T3** | `+9,0 m` | Phòng Làm Việc chính (ĐB) + PN Mẹ + Tắm bồn + WC | LV `19,4` · Mẹ `13,5` · Tắm Mẹ `6,1` · WC `3,0 m²` |
| **T2** | `+5,9 m` | Văn phòng thông sàn (10–14 chỗ) + WC + BC `1,0 m` | `49,5 m²` thông sàn *(sàn `140 mm` cách âm)* |
| **Lửng** | `+3,3 m` | Cho thuê kèm T1 (shophouse duplex) + WC | Sàn `22,1` · Thông tầng `27,4 m²` *(~50 m² phủ bì)* |
| **T1** | `±0,0 m` | Shop + Hành lang riêng `1,15 m` (EI60) *(hoặc tháo vách → Gara)* | Shop `37,0` · HL `12,5` · WC `3,0 m²` |

*(Dự phòng linh hoạt: `HKT-2` chờ sẵn đầu bịt cấp/thoát nước tại T2 để dễ chuyển T2 thành tầng của Mẹ nếu sau này chỉ cho thuê `T1 + Lửng`.)*
