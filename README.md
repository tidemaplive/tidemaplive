# Trang mời hợp tác Tidemap

Trang giới thiệu và mời hợp tác theo **mô hình ba nhà** (Nhà nước – Nhà trường – Doanh nghiệp) cho nền tảng **Tidemap by OLYM3** – *bản đồ sống của mọi phường, xã, đặc khu Việt Nam*.

Trang hướng tới ba nhóm đối tác:

- **Phường, xã và đặc khu** – chính quyền cơ sở muốn có trang sống riêng cho địa phương.
- **Nhà trường** – đại học, cao đẳng, viện nghiên cứu muốn có bài toán thực tế, chỗ thực tập cho sinh viên.
- **Doanh nghiệp** – khu công nghiệp, doanh nghiệp dịch vụ, nhà tài trợ.

Người xem để lại thông tin trong form, câu trả lời được ghi vào **Google Form** (và Google Sheet liên kết) của OLYM3.

## Tệp trong thư mục

| Tệp | Nội dung |
|---|---|
| `hop-tac-tidemap.html` | Trang hoàn chỉnh, một tệp duy nhất (HTML + CSS + JavaScript), không cần cài đặt hay build |
| `README.md` | Tài liệu này |

## Bố cục trang

| # | Phần | Nội dung |
|---|---|---|
| 1 | Header | Logo Tidemap by OLYM3, menu điều hướng, nút "Đăng ký hợp tác"; dính trên đầu khi cuộn, thu thành nút ☰ trên điện thoại |
| 2 | Mở đầu | Tiêu đề, giới thiệu, nút kêu gọi; thẻ minh họa "Hôm nay quanh bạn" tự chuyển giữa phường đô thị, xã nông thôn, đặc khu biển đảo |
| 3 | Bối cảnh | 102,3 triệu dân · 34 tỉnh, thành · 3.321 phường, xã, đặc khu · 61% dân số ở nông thôn |
| 4 | Tám lĩnh vực | Hành chính, kinh tế – việc làm, đô thị – hạ tầng, văn hóa – du lịch, giáo dục, y tế – an sinh, môi trường – thiên tai, an toàn – cộng đồng |
| 5 | Mô hình ba nhà | Sơ đồ và vai trò của từng bên |
| 6 | Đối tác nhận được gì khi tham gia | Ba nhóm đối tác, mỗi nhóm có quyền lợi và việc cùng làm (phần được làm nổi bật) |
| 7 | Một ngày với Tidemap | Bốn tình huống ở bốn kiểu địa bàn |
| 8 | Lộ trình | 2027 thí điểm → 2028 phủ 34 tỉnh, thành → 2029 chỉ số sống tốt cấp xã |
| 9 | Đăng ký hợp tác | Giới thiệu Công ty TNHH OLYM3, thông tin liên hệ, form đăng ký |
| 10 | Hỏi đáp | Sáu câu hỏi thường gặp |
| 11 | Footer | Sản phẩm, liên kết hợp tác, thông tin công ty, bản quyền |
| – | Nút lên đầu trang | Góc dưới bên phải, hiện khi cuộn xuống quá 600px |

## Xem thử

Mở `hop-tac-tidemap.html` bằng trình duyệt (Chrome, Edge, Firefox). Cần có mạng để tải font Be Vietnam Pro; không có mạng thì trang tự dùng font hệ thống.

## Đưa lên trang chủ tidemap.live

**Cách 1 – Trang riêng:** tải nguyên tệp lên máy chủ, ví dụ `https://tidemap.live/hop-tac/`.

**Cách 2 – Nhúng thành một phần của trang chủ:**

1. Chép 4 dòng `<link … be-vietnam-pro …>` và khối `<style>` trong `<head>` vào `<head>` của trang chủ.
2. Chép toàn bộ phần nằm giữa hai chú thích:
   ```html
   <!-- ===================== BẮT ĐẦU KHỐI NHÚNG: chép từ đây ===================== -->
   …
   <!-- ===================== KẾT THÚC KHỐI NHÚNG ===================== -->
   ```
3. Nếu trang chủ đã có header, footer riêng, xóa hai khối có chú thích `HEADER (bỏ khối này nếu…)` và `FOOTER (bỏ khối này nếu…)`.

Mọi CSS đều bọc trong `#tm-partner`, nên không ảnh hưởng giao diện sẵn có của trang chủ. Các id dùng tiền tố `tm-` để tránh trùng.

## Form đăng ký và Google Form

Form đã được nối với Google Form "Đăng ký hợp tác TideMap". Cấu hình nằm ở đầu đoạn `<script>`:

```js
var GOOGLE_FORM_PREFILL_URL = "https://docs.google.com/forms/d/e/…/viewform?usp=pp_url&entry.…=LOAI&…";
var EMAIL = "contact@olym3.com";
```

- Trang đọc **link điền sẵn** để tìm mã của 9 câu hỏi, rồi gửi câu trả lời tới địa chỉ `formResponse` của form.
- Nếu `GOOGLE_FORM_PREFILL_URL` để trống, nút "Gửi đăng ký" sẽ mở ứng dụng email, soạn sẵn thư gửi tới `EMAIL`.

**Ánh xạ câu hỏi:**

| Câu hỏi trên Google Form | Từ khóa trong link điền sẵn | Ô trên trang |
|---|---|---|
| Loại đối tác | `LOAI` | Bạn đại diện cho |
| Tên đơn vị | `DONVI` | Tên đơn vị |
| Tỉnh, thành phố | `TINH` | Tỉnh, thành phố |
| Người liên hệ | `TEN` | Người liên hệ |
| Chức vụ | `CHUCVU` | Chức vụ |
| Email | `EMAIL` | Email |
| Điện thoại | `SDT` | Điện thoại |
| Quan tâm đến | `QUANTAM` | Quan tâm đến (các lựa chọn nối bằng dấu `;`) |
| Lời nhắn | `LOINHAN` | Lời nhắn |

**Khi đổi sang Google Form khác:**

1. Tạo 9 câu hỏi dạng "Câu trả lời ngắn" theo đúng tên trên (Lời nhắn có thể dạng "Đoạn"). Không bật "Bắt buộc", không thêm điều kiện kiểm tra câu trả lời.
2. Vào **Cài đặt → Câu trả lời**: chọn *Không thu thập* địa chỉ email, tắt *Giới hạn 1 câu trả lời*.
3. Bấm **⋮ → Nhận đường liên kết điền sẵn**, gõ đúng 9 từ khóa vào 9 câu, bấm **Lấy đường liên kết → Sao chép đường liên kết**.
4. Dán link vào `GOOGLE_FORM_PREFILL_URL`.

**Kiểm tra:** mở trang, bấm F12 → Console, phải thấy dòng `[Tidemap] Google Form: 9/9 câu hỏi đã nhận diện`. Gửi thử một đăng ký rồi xem tab Câu trả lời của form hoặc Google Sheet liên kết.

> Google không trả kết quả về cho trang, nên trang luôn báo "Đã gửi đăng ký" sau khi gửi. Hãy gửi thử mỗi khi thay đổi form.

Nên bật **⋮ → Nhận thông báo qua email cho các câu trả lời mới** trong tab Câu trả lời để nhận thư mỗi khi có đối tác đăng ký. Link Google Sheet **không** được đưa lên trang.

## Tùy chỉnh nhanh

| Muốn đổi | Sửa ở đâu |
|---|---|
| Màu | Biến CSS đầu khối `<style>`: `--sea` (#073B4C), `--tide` (#118AB2), `--foam` (#06D6A0), `--salt` (#F4F8F9) – theo bộ nhận diện Tidemap |
| Email nhận thư dự phòng | Biến `EMAIL` trong `<script>` |
| Thẻ minh họa ở phần mở đầu | Mảng `profiles` trong `<script>` (ba loại địa bàn, mỗi loại 5 dòng và điểm sống tốt) |
| Lựa chọn "Quan tâm đến" | Đối tượng `interests` trong `<script>`, theo từng nhóm đối tác |
| Danh sách tỉnh, thành phố | Mảng `provinces` trong `<script>` (34 đơn vị) |
| Quyền lợi của từng nhóm | Các khối `<div class="panel" id="tm-p-ward|school|biz">` |
| Câu hỏi thường gặp | Các thẻ `<details>` trong phần `#tm-faq` |
| Thông tin công ty | Khối `.about`, danh sách `.kv` trong phần đăng ký và khối `<footer>` |

## Nội dung cần lưu ý

- **Số liệu bối cảnh:** dân số theo Cục Thống kê (năm 2025); số đơn vị hành chính theo Ủy ban Thường vụ Quốc hội (sắp xếp năm 2025). Cập nhật khi có số liệu mới.
- **Thẻ minh họa và chỉ số sống tốt** là số liệu minh họa, đã ghi "Minh họa giao diện" trên trang.
- **Triển khai thí điểm:** trang ghi "Đang mở thí điểm cho phường, xã và đặc khu", không nêu tên địa phương cụ thể. Chỉ nêu tên khi địa phương đồng ý bằng văn bản.
- **Lộ trình 2027–2029** là mục tiêu dự kiến, điều chỉnh theo số địa phương và đối tác tham gia.

## Chất lượng

- Hiển thị tốt trên máy tính, máy tính bảng, điện thoại (đã kiểm tra ở bề rộng 1280px và 390px, không tràn ngang).
- Điều hướng được bằng bàn phím, có viền nổi bật khi chọn; tôn trọng chế độ giảm chuyển động của hệ điều hành.
- Đã chạy thử: menu điện thoại, chuyển nhóm đối tác, thẻ minh họa, nút lên đầu trang, gửi form tới Google Form (đủ 9 câu, đúng mã câu hỏi).

## Liên hệ

**Công ty TNHH OLYM3** – Mã số thuế 0318561374
L18-11-13, Tầng 18, Tòa nhà Vincom Center Đồng Khởi, 72 Lê Thánh Tôn, Phường Sài Gòn, TP. Hồ Chí Minh
[contact@olym3.com](mailto:contact@olym3.com) · [olym3.com](https://www.olym3.com) · [tidemap.live](https://tidemap.live)

© 2026 Công ty TNHH OLYM3. Tidemap là thương hiệu của OLYM3.
