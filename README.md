# BUFF LOA XIAOMI

Mod tăng bass/loa cho **359 máy Xiaomi / Redmi / POCO**, không cần root.
Mod by **Hoàng Văn Phi** — contacts MOD: 0339434112
Facebook: fb.com/username.nothing · fb.com/username.nothing.ok

Bản gốc: XDP Bass Engine của 徐大炮 xdper

## Tải bản mới nhất

### [⬇️ TẢI BUFF LOA XIAOMI v6.5.4.PRE.VN (APK)](https://github.com/Phi574/BuffLoaXiaomi/releases/download/v6.5.4.PRE.VN/BuffLoaXiaomi_v6.5.4.PRE.VN.apk)

Bấm link trên để tải file APK trực tiếp.

Xem tất cả các bản: [Releases](https://github.com/Phi574/BuffLoaXiaomi/releases)

SHA-256 APK v6.5.4: `cf18fc7c85316421118cc23bec986da5380032d59a2da362d7c52887c631f16c`

## ⚠️ QUAN TRỌNG: v6.5.4 dùng KEY KÝ MỚI — phải gỡ bản cũ trước

Key ký cũ (CN=Phi Mod) đã mất khi reset, không khôi phục được. Từ **v6.5.4** app ký bằng key mới chính thức của Hoàng Văn Phi:

- Chữ ký: `CN=Hoàng Văn Phi, OU=MOD BY HOANG VAN PHI - contacts MOD 0339434112, O=BUFF LOA XIAOMI - PiperOS, L=Việt Nam, ST=Việt Nam, C=VN, SERIALNUMBER=0339434112, UID=Phi574`
- SHA-256 chứng chỉ: `AB:41:BC:C3:6A:EF:76:EE:76:1F:4B:E6:D3:69:86:7D:DB:05:98:DE:C4:68:6F:6A:FB:9D:65:7D:16:41:FF:B1`

Hệ quả:

1. **v6.5.4 KHÔNG cài đè được lên v6.5.2 trở xuống.** Phải **gỡ bản cũ trước**, rồi cài v6.5.4.
2. **Cài đặt cũ sẽ mất** khi gỡ. Bản 6.5.2 chưa có xuất cài đặt, nên hãy **chụp màn hình / ghi lại preset, mức chỉnh** trước khi gỡ.
3. Từ v6.5.4 trở đi dùng key mới này, các bản sau **cài đè bình thường** (nếu giữ nguyên key).
4. v6.5.4 đã có **Xuất / Nhập cài đặt** (trang Của tôi) để lần sau không mất nữa.
5. Nếu máy đang có app gốc XDP Bass Engine thì gỡ app gốc trước.

## v6.5.4 có gì mới

### Sửa lỗi mất tiếng khi chuyển bài (YouTube, ROM việt hoá)
- Nguyên nhân: effect luôn bị chèn vào chuỗi âm thanh kể cả khi tắt hết hiệu ứng, watchdog nạp lại gains mù mỗi 2 giây, đổi route là dựng lại effect cứng — gặp YouTube chuyển bài / Dolby / Immersive của ROM là tranh quyền và kẹt tiếng.
- Nay: **tắt hết hiệu ứng = bypass phẳng thật** (gỡ effect khỏi chuỗi, service vẫn chạy nền). Watchdog chỉ khôi phục khi thật sự mất quyền hoặc thông số đổi. Đổi thiết bị phát dùng khôi phục nhẹ có chống dồn. Limiter/MBC an toàn hơn.

### Sửa feedback người dùng (Quân Vân)
- **Bass sâu / preset XEQ không còn mất khi tràn RAM**: lưu trạng thái đồng bộ ngay khi chạm (SharedPreferences commit + file ghi nguyên tử), khôi phục đủ mọi trường.
- **Hệ số Q bass không còn reset về 1.4**: Q người dùng chỉnh được giữ nguyên, driver chỉ là mặc định lần đầu. Q bass và Tốc độ đập nay tác động thật vào đường cong bass / MBC (trước gần như chỉ là vỏ).
- **Popup lưu ý** có nút **Không nhắc lại** (cả popup XEQ).

### Tab mới: Tinh Chỉnh (tai nghe / loa ngoài)
- Tab **Tinh Chỉnh** nằm cạnh tab Chỉnh âm, **chỉ dùng khi kết nối tai nghe hoặc loa ngoài** (Bluetooth / dây / USB). Không dùng cho loa điện thoại.
- Chưa kết nối: hiện biểu tượng cấm ⊘ và dòng "Bạn cần kết nối tai nghe hoặc loa ngoài để sử dụng tính năng này", không chọn trước được.
- **36 hãng / mục**, mỗi hãng **driver file riêng hoàn toàn** (không dùng chung) và **4 mẫu âm**: Nguyên bản+, Bass sâu, Vocal rõ, Không gian. Riêng mục **Tổng hợp** (tai nghe/loa không chính thức, hàng 1:1) có **2 mẫu**: tai nghe và loa.
- Hãng gồm: Apple/AirPods, Beats, Samsung, Sony, Bose, JBL, Sennheiser, Audio-Technica, Marshall, Harman Kardon, Bang & Olufsen, Ultimate Ears, Sonos, Xiaomi/Redmi, Huawei, OPPO Enco, vivo, realme, OnePlus, Nothing, Anker Soundcore, Edifier, Baseus, Haylou, QCY, Moondrop, KZ/CCA, FiiO, Razer, HyperX, Skullcandy, Tronsmart, Tribit, LG, Acnos (loa kéo VN) và Tổng hợp.
- Tự gợi ý hãng theo tên Bluetooth, chọn dạng thiết bị (in-ear / chụp tai / loa).
- **Ngắt tai nghe/loa ngoài là lớp âm hãng gỡ ngay lập tức** — không lọt sang loa máy, không setup trước rồi ngắt để dùng cho loa máy được.
- Chất âm hãng là **mô phỏng / ước lượng** theo đặc tính hãng, không phải đo đạc từng mẫu; không vượt được giới hạn màng loa, codec Bluetooth hay ANC của thiết bị.

### Driver ẩn cho điện thoại không phải Xiaomi
- Máy vivo/iQOO, OPPO/OnePlus/realme, Nothing, Samsung, Google Pixel, HONOR, Huawei, ASUS ROG/Zenfone, Sony, Motorola, TECNO/Infinix/itel, Nokia/HMD, Sharp, Meizu, ZTE/nubia/RedMagic, Lenovo/Legion: app **tự nhận diện hãng** và nạp **driver chung riêng của hãng đó** (16 hãng, mỗi hãng một file). Không lọc từng máy, không có lựa chọn tay.
- Hãng chưa nhận diện: dùng driver chung an toàn trần thấp.
- Đây là **ước lượng theo hãng**, trần chỉnh lấy theo máy phổ thông/yếu trong hãng để an toàn, không phải đo từng máy.

### Nâng lõi chỉnh
- Preamp tự chừa headroom theo đỉnh gain, chống vỡ tiếng.
- Âm lượng loa máy trên 85% tự hạ trầm chống rè / mất tiếng.
- Xuất / Nhập cài đặt dạng mã sao chép được.
- Tắt `debuggable`, ký APK v1+v2+v3.

## Lưu ý khi dùng

1. Vào **Cài đặt âm thanh → Hiệu ứng âm thanh → Immersive sound → TẮT** để app buff được.
2. Chỉnh ở mức nhẹ/vừa để an toàn cho loa. Mức Cao chỉ thử ngắn, nên kết nối loa ngoài hoặc tai nghe.
3. Cấp quyền Auto start + Không giới hạn pin để app chạy nền ổn định.

## Tính năng

- Driver riêng cho từng máy trong 359 máy Xiaomi/Redmi/POCO, tự nhận diện thiết bị
- Driver ẩn 16 hãng điện thoại khác (tự nhận diện, không chọn tay)
- Tab Tinh Chỉnh: 36 hãng tai nghe/loa ngoài, driver riêng từng hãng, 4 mẫu âm/hãng
- EQ 10 dải + XEQ 21 dải tinh chỉnh sâu, nhiều preset
- Chế độ đặc quyền: BOSE 2.1 / Qualcomm / XEQ, 7 chế độ âm thanh hãng, Turbo Bass +
- Âm thanh vòm, phổ nhạc 30–164 FPS theo màn hình
- Chạy nền liên tục, tự khôi phục sau khi xoá đa nhiệm / khởi động lại
- Xuất / Nhập cài đặt

---
Mod by **Hoàng Văn Phi** — contacts MOD: 0339434112 · Facebook: fb.com/username.nothing · fb.com/username.nothing.ok
Bản gốc: XDP Bass Engine của 徐大炮 xdper. Chế độ âm thanh hãng là mô phỏng.
