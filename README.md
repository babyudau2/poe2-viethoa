# PoE2 Việt Hóa

Lớp phủ dịch Path of Exile 2 sang tiếng Việt. Miễn phí, không cần cài đặt, không cần mã kích hoạt, không cần mạng khi chạy.

### [Tải PoE2-VietHoa-2.0.zip](https://github.com/babyudau2/poe2-viethoa/releases/download/v2.0.6/PoE2-VietHoa-2.0.zip) (bản 2.0.6)

## Yêu cầu

- Windows 10 hoặc 11, bản 64-bit.
- Windows có gói nhận dạng chữ (OCR) tiếng Anh. Nếu thiếu, xem phần [Lỗi thường gặp](#lỗi-thường-gặp).

## Bắt đầu

1. Giải nén toàn bộ file zip vào một thư mục.
2. Trong game, chọn ngôn ngữ tiếng Anh và chế độ Windowed hoặc Windowed Fullscreen.
3. Mở `PoE2-VietHoa.exe`, bấm **Khởi động** rồi quay lại game. Biểu tượng của ứng dụng nằm ở khay hệ thống cạnh đồng hồ.

## Cách dùng

- Vật phẩm, kỹ năng, nội tại: dừng chuột lên trên, bản dịch tự hiện.
- Vật phẩm đọc chưa đúng: trỏ vào vật phẩm rồi nhấn Ctrl + C.
- Lời thoại NPC: bản dịch hiện ngay trên hộp thoại.
- Thoại nhanh, phụ đề, sổ tay, bia đá: bản dịch hiện ở khung bên trái và được giữ lại để kịp đọc. Nhấn F8 để xem lại các câu gần đây.
- Chữ khác trên màn hình: đưa chuột tới gần chữ rồi nhấn F10.

| Phím | Tác dụng |
|---|---|
| F8 | Xem lại lời thoại vừa trôi qua, nhấn lại để đóng |
| F9 | Bật hoặc tắt Việt hóa |
| F10 | Dịch màn hình đang xem, nhấn lại để đóng |
| F11 | Hiện hoặc ẩn mẹo cho người mới |
| Ctrl + C | Khi trỏ vào vật phẩm, lấy thông số từ văn bản của game |
| Alt + F10 | Bật hoặc tắt tự dịch |
| Alt + F11 | Bật hoặc tắt dịch cây nội tại |
| Ctrl + Shift + F12 | Thoát |

Ứng dụng không tự cập nhật. Khi có bản mới, thoát bản đang chạy, tải file zip mới rồi giải nén và mở.

## Lỗi thường gặp

### "Windows protected your PC"

File EXE chưa có chữ ký số nên một số máy hiện cảnh báo này. Nếu bạn tải từ trang này và tin tưởng, bấm **More info** rồi **Run anyway**.

### Smart App Control chặn ứng dụng

Smart App Control không cho bỏ qua riêng từng ứng dụng, nên muốn chạy thì phải tắt nó.

> **Đọc trước khi tắt:** tắt Smart App Control làm giảm bảo vệ cho cả máy, không chỉ với ứng dụng này. Trên nhiều bản Windows 11, đã tắt thì không bật lại được nếu không cài lại Windows. Nếu bạn không chắc, đừng tắt.

1. Nhấn phím Windows, gõ Windows Security rồi mở ứng dụng (hoặc vào Settings > Privacy & security > Windows Security > Open Windows Security).
2. Chọn **App & browser control**.
3. Nhấn vào dòng **Smart App Control settings**.
4. Chuyển sang **Off**, rồi nhấn **Yes** nếu hộp thoại User Account Control hiện ra.

### Báo "Thiếu OCR"

Vào Settings > Time & language > Language & region, thêm English (United States), rồi mở lại ứng dụng.

### Không thấy bản dịch

Kiểm tra game đang để tiếng Anh và không ở chế độ Fullscreen, rồi nhấn F9. Nếu vẫn không có, nhấn Alt + F10 để bật lại tự dịch.

### Game bị giật

Nhấn Alt + F10 để tắt tự dịch, khi cần thì nhấn F10.

## Giới hạn

- Tên kỹ năng, trang bị, nội tại và khu vực được giữ tiếng Anh để dễ tìm kiếm và giao dịch.
- Phần lớn lời thoại do máy dịch nên có câu còn ngô nghê.
- Câu thoại rất ngắn không vào khung bên trái. Video không có phụ đề thì không dịch được.

## Hỗ trợ

Discord: https://discord.gg/GhmdVR8wd5. Khi báo lỗi, gửi kèm ảnh chụp màn hình có chữ tiếng Anh gốc.

## Giấy phép và ghi công

Copyright (c) 2026 babyudau2. Ứng dụng được phát hành miễn phí nhưng không phải mã nguồn mở.

- Path of Exile 2 cùng tên gọi và văn bản trong game thuộc về Grinding Gear Games. Đây là công cụ do người chơi làm, không phải của Grinding Gear Games.
- Mô hình dịch: [OPUS-MT Anh-Việt](https://huggingface.co/Helsinki-NLP/opus-mt-en-vi) của Helsinki-NLP, giấy phép Apache 2.0, đã chuyển sang int8.
- Dữ liệu tham khảo: [PoE2DB](https://poe2db.tw/us/) (nội dung wiki theo CC BY-NC-SA 3.0) và RePoE (MIT).
- Các thư viện Rust dùng giấy phép MIT hoặc tương thích.

Toàn văn các giấy phép có trong [GIAY-PHEP.txt](GIAY-PHEP.txt), kèm sẵn trong file zip.
