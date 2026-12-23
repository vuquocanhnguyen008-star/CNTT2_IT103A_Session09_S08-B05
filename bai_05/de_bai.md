# S08-B05 [Khá] Nhãn SALE 30% ở góc thẻ sản phẩm của Đèn Đom Đóm

- Mức độ: Khá (FAIR) · Thời gian dự kiến: 20 phút · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi)
- Kiến thức: `position: relative`, `absolute`, tọa độ `top`, `right`, điểm tựa (Session 07 Lesson 03)

Tệp phát: `S08_B05.zip`, giải nén rồi mở thư mục `S08_B05/bai_05` (link tải gắn trên LMS)

## 1. Bối cảnh

Tiệm Đèn Đom Đóm giảm 30% hai mẫu đèn K1 và G2. Tiệm muốn hai thẻ này có nhãn "SALE 30%" ở góc trên bên phải của chính thẻ, cách bên trong viền 12 px, không đẩy nội dung thẻ xuống. Đèn S3 không giảm giá nên không có nhãn. Tiệm, sản phẩm, câu chữ đều là hư cấu.

## 2. Bạn nhận được

- `starter/`: dự án đã có `index.html` với ba thẻ `article class="product-card"` (K1, G2 có dòng giá gốc `price-old`; S3 chỉ có giá), `images/`, và `css/style.css` đã có quy tắc `*`, chữ, màu, khoảng cách và quy tắc thẻ sản phẩm (rộng 21rem, viền, bóng). Chưa có nhãn.
- `ban_giao_thiet_ke/thiet_ke.md`: bản thiết kế (dòng Badge ở mục 4 và ghi chú về nhãn).
- `kiem_tra.py`: script tự kiểm.

## 3. Việc cần làm

1. Trong `index.html`, thêm `<p class="badge">SALE 30%</p>` ngay sau thẻ mở `article` của **hai đèn có giá gốc** (K1, G2). Kiểm lại: giá giảm bằng 70% giá gốc.
2. Thêm `position: relative;` vào đầu quy tắc `.product-card` (thẻ làm **điểm tựa**; không ghi tọa độ nên thẻ đứng yên).
3. Viết quy tắc `.badge` theo dòng Badge của `thiet_ke.md`: `position: absolute;`, `top`, `right`, `margin: 0;`, đệm, bo góc, chữ, màu.
4. Tạm tắt `position: relative` của thẻ trong ngăn Styles, xem nhãn chạy tới đâu; bật lại.

Vì sao vẫn ghi `margin: 0` dù quy tắc `*` đã đưa lề về 0: quy tắc `.badge` nên tự đủ; chép nhãn sang trang không có quy tắc `*` thì lề mặc định của đoạn văn cộng vào `top`.

Lưu ý: không Flexbox, Grid, `float`, `display`, `!important`, bộ chọn theo `id`; không dùng tọa độ âm.

## 4. Kết quả mong đợi

Mỗi nhãn cách bên trong viền trên và viền phải của thẻ 12 px, ở cả 390 px và 1280 px; tên và ảnh của thẻ không dịch. Khi tạm tắt `relative`: cả hai nhãn chạy lên góc trên bên phải của trang, đè lên phần đầu trang. Tương phản chữ nhãn khoảng 6,57 : 1. Script báo mọi mục đạt. Trang sau khi xong trông như ảnh:

![Kết quả mong đợi, 390 px](mau/mau_390.png)

## 5. Tự kiểm trước khi nộp

Cách chạy script: (1) VS Code, File > Open Folder, chọn thư mục `bai_05`; (2) Terminal > New Terminal; (3) gõ lệnh dưới rồi Enter. Windows báo không có `python` thì thử `py`, macOS thử `python3`.

```text
python kiem_tra.py 5
```

- Script báo mọi mục đạt (script tìm điểm tựa của từng nhãn và kiểm nhãn chỉ nằm ở thẻ có giá gốc).
- Rê chuột lên nhãn trong thẻ Elements để trình duyệt tô vùng; đo khoảng cách tới góc thẻ.

Lỗi thường gặp:

- Quên `position: relative` ở thẻ: nhãn chạy lên góc trang.
- Gắn nhãn cho cả đèn S3: nhãn nói giảm giá nhưng thẻ không có giá gốc.
- `top: -0.75rem`: nhãn nhô qua viền trên, lệch bản thiết kế.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S08_B05` (ví dụ `CNTT1_IT104_S08_B05`). Gốc kho là các tệp trong `starter`: `index.html`, `css/style.css`, `images/`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.
