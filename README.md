# Số Hóa Sách Cổ Việt Nam

Dự án số hóa các tác phẩm văn học Việt Nam đầu thế kỷ 20 từ bản scan PDF sang định dạng Markdown.

## Nam Phong Tạp Chí (1917-1934)

Nam Phong Tạp Chí là tạp chí văn học, khoa học xuất bản tại Hà Nội từ 1917 đến 1934, do Phạm Quỳnh làm chủ bút phần quốc ngữ và Nguyễn Bá Trác làm chủ bút phần chữ Nho.

### Quyển I (Số 1-6, Tháng 7-12, 1917)

- [Q01_QN_001-006_T001_fixed.md](Nam%20Phong%20Tạp%20Chí/Q01_QN_001-006_T001_fixed.md) - Toàn bộ quyển I đã số hóa

### Nội dung chính

- Mấy nhời nói đầu (Phạm Quỳnh)
- Bàn về văn-minh học-thuật nước Pháp
- Triết-học là gì? / Tổ triết-học nước Pháp: ông DESCARTES
- Văn-học Hi-lạp
- Tàu ngầm tàu lặn
- Truyện cái đèn đỏ (tiểu thuyết)
- Thời-đàm (tin tức Thế chiến I)

## Quy trình số hóa

1. **OCR Pass 1**: Sử dụng GPT-4o vision để OCR từ ảnh scan
2. **OCR Pass 2**: Sử dụng GPT-4.1 để sửa lỗi OCR, so sánh với ảnh gốc

### Nguyên tắc

- Giữ nguyên chính tả tiếng Việt cổ (nhời, giời, nhẽ...)
- Giữ nguyên tiếng Pháp và chữ Hán/Nôm
- Loại bỏ header/footer/số trang
- Gộp layout 2 cột thành văn bản liên tục

## License

Public Domain - Các tác phẩm đã hết hạn bản quyền.
