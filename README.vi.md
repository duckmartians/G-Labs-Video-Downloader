<h1 align="center">G-Labs Video Downloader</h1>

<p align="center"><b>Ứng dụng desktop miễn phí tải video, nhạc MP3, bài đăng ảnh, thumbnail và phụ đề từ YouTube, TikTok, Facebook, Instagram, X và hơn 1.800 trang khác - không cần cài thêm gì.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Tiếng Việt</b>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/G-Labs-Video-Downloader/releases/latest/download/G-Labs-Video-Downloader-setup.exe"><img alt="Tải về cho Windows" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white"></a>&nbsp;
  <a href="https://github.com/duckmartians/G-Labs-Video-Downloader/releases/latest/download/G-Labs-Video-Downloader-mac-arm64.dmg"><img alt="Tải về cho macOS (Apple Silicon)" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-macOS%20Apple%20Silicon-000000?style=for-the-badge&logo=apple&logoColor=white"></a>&nbsp;
  <a href="https://github.com/duckmartians/G-Labs-Video-Downloader/releases/latest/download/G-Labs-Video-Downloader-mac-intel.dmg"><img alt="Tải về cho macOS (Intel)" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-macOS%20Intel-555555?style=for-the-badge&logo=apple&logoColor=white"></a>
</p>

---

## Cài đặt

### Bước 1 - Chọn đúng bản cho máy của bạn

Tải bản mới nhất từ **[Releases](https://github.com/duckmartians/G-Labs-Video-Downloader/releases/latest)**, rồi chọn tệp theo đúng máy:

| Máy của bạn | Tải tệp | Ghi chú |
|---|---|---|
| 🪟 **Windows 64-bit (x64)** | [`G-Labs-Video-Downloader-setup.exe`](https://github.com/duckmartians/G-Labs-Video-Downloader/releases/latest/download/G-Labs-Video-Downloader-setup.exe) | Bộ cài đặt |
| 🍎 **Mac chip Apple (M1/M2/M3/M4)** | [`G-Labs-Video-Downloader-mac-arm64.dmg`](https://github.com/duckmartians/G-Labs-Video-Downloader/releases/latest/download/G-Labs-Video-Downloader-mac-arm64.dmg) | Mac từ khoảng cuối 2020 về sau |
| 🍎 **Mac chip Intel** | [`G-Labs-Video-Downloader-mac-intel.dmg`](https://github.com/duckmartians/G-Labs-Video-Downloader/releases/latest/download/G-Labs-Video-Downloader-mac-intel.dmg) | Mac đời cũ (trước 2020), có từ bản 1.0.2 |

**Không chắc Mac của bạn chip gì?** Bấm biểu tượng  ở góc trên bên trái → **About This Mac**:
- Có dòng **Chip** ghi "Apple M1 / M2 / M3…" → tải bản **arm64**.
- Có dòng **Processor** ghi "Intel…" → tải bản **intel**.

> Tải nhầm bản **Intel** cho máy Apple thì vẫn chạy được nhưng chậm hơn; còn tải nhầm bản **arm64** cho máy Intel sẽ **không mở được**. Nên chọn đúng.

### Bước 2 - Cài đặt

<details open>
<summary><b>🪟 Trên Windows</b></summary>

1. Mở tệp **`G-Labs-Video-Downloader-setup.exe`** vừa tải.
2. Bộ cài đã ký số, nhà phát hành **DUCKMARTIANS**. Nếu bản mới vẫn hiện bảng **"Windows protected your PC"** (SmartScreen), kiểm tra nhà phát hành là DUCKMARTIANS rồi bấm **More info** → **Run anyway**.
3. Làm theo trình cài đặt (có thể đổi thư mục cài) tới khi xong.
4. Mở app từ **Start Menu** hoặc lối tắt trên **Desktop**.

</details>

<details open>
<summary><b>🍎 Trên macOS</b></summary>

1. Mở tệp **`.dmg`** vừa tải, rồi **kéo biểu tượng G-Labs Video Downloader thả vào thư mục Applications**.
2. Vào **Applications**, **bấm chuột phải** (hoặc giữ Control rồi bấm) lên **G-Labs Video Downloader** → chọn **Open** → bấm **Open** lần nữa ở hộp xác nhận. *(App chưa được Apple ký nên phải mở kiểu này ở **lần đầu**; những lần sau mở bình thường như mọi app.)*
3. Nếu macOS báo **"bị hỏng / không thể mở"** hoặc không thấy nút Open, mở **Terminal** và dán lệnh sau rồi Enter:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/G-Labs Video Downloader.app"
   ```
   Sau đó mở lại app.

</details>

### Bước 3 - Miễn phí, không cần tài khoản

App **miễn phí**: không tài khoản, không mã bản quyền, không khoá tính năng. Engine tải (yt-dlp) và FFmpeg đã đóng gói sẵn - không cần cài Python, yt-dlp hay FFmpeg.

App **kiểm tra bản mới trên GitHub Releases** mỗi lần mở (huy hiệu phiên bản trên thanh tiêu đề). Bấm **Cập nhật ngay**: trên Windows app tải và chạy bộ cài mới rồi khởi động lại; trên macOS app đóng lại và mở tệp `.dmg` mới - kéo app vào Applications để thay bản cũ.

---

## Lần chạy đầu tiên

1. **Dán một hoặc nhiều link** vào ô **Link cần tải** - video lẻ, playlist, cả kênh hay YouTube Shorts; mỗi dòng một link.
2. **Chọn định dạng** ở mục **Định dạng & chất lượng** - MP4, MP3, ảnh, thumbnail, phụ đề, kết hợp tuỳ ý.
3. **Thêm vào hàng đợi.** Với playlist hoặc kênh, dùng **Xem trước & chọn** để tick đúng video muốn tải.
4. **Bấm Bắt đầu tải.** File mặc định về `Documents/G-Labs Video Downloader` (đổi ở **Cài đặt → Thư mục lưu**).

---

## Tính năng

![G-Labs Video Downloader](docs/screenshots/vi/01-main.png)

- **Dán gì cũng được** - video lẻ, playlist, cả kênh, YouTube Shorts; dán nhiều link, mỗi dòng một link. Nút **?** mở hướng dẫn mọi nền tảng và kiểu link hỗ trợ.
- **Chọn nhiều định dạng cùng lúc** - MP4 (tốt nhất / 1080p / 720p / 480p, là **mức trần** độ phân giải) · MP3 (320 / 256 / 192 / 128 kbps) · **Ảnh** (toàn bộ ảnh của bài đăng ảnh: slideshow TikTok, tweet ảnh trên X, ảnh và album Instagram, ảnh và album Facebook) · thumbnail JPG · phụ đề SRT · **chỉ lấy kèm** (thumbnail/phụ đề mà không tải video).
- **Thêm trước, tải khi sẵn sàng** - link vào bảng trước; **Bắt đầu / Tạm dừng / Dừng** là các nút riêng.
- **Hàng đợi song song** - 1-10 luồng (mặc định 3), hiển thị %, tốc độ, thời gian còn lại; **lọc theo trạng thái** (đang xử lý / hoàn thành / lỗi / huỷ) và tick chọn hàng để chỉ chạy mục đã chọn.
- **Xem trước playlist / kênh** - lấy danh sách trước rồi tick video muốn tải (kênh YouTube có tab Video/Shorts); danh sách chảy về theo thời gian thực.
- **Chống tải trùng** - lịch sử tải bền vững, tự bỏ qua video đã tải (theo định dạng); bấm một nút nếu muốn tải lại.
- **Thử lại** - từng mục, hoặc tất cả mục lỗi (engine cũng tự thử lại với backoff).
- **Xuất CSV / lấy link** - xuất hàng đợi và lỗi (Excel đọc đẹp, UTF-8 BOM), hoặc lấy link tải trực tiếp mà không cần tải; nhật ký hoạt động có nút copy/xuất.
- **Cookie lưu theo nền tảng** - `cookies.txt` Netscape, JSON từ extension hoặc chuỗi header thô `a=1; b=2`, cho video giới hạn tuổi / cần đăng nhập và **playlist riêng tư**.
- **Proxy pool** - proxy định dạng nào cũng được, lưu thành danh sách, xoay vòng, kiểm tra lại và xoá proxy lỗi bằng một cú bấm.
- **Engine tự cập nhật** - engine tải kiểm tra bản mới mỗi 24 giờ (kèm nút **Cập nhật engine** thủ công) nên trang đổi gì cũng không sợ hỏng.
- **6 ngôn ngữ** - English, Tiếng Việt, 简体中文, Español, العربية (RTL), Русский.

---

## Các phần

### ⬇️ Link, định dạng &amp; hàng đợi

![Cửa sổ chính](docs/screenshots/vi/01-main.png)

Cột trái gồm **Link cần tải**, **Định dạng & chất lượng**, **Cài đặt** (số luồng tải song song, thư mục lưu), **Cookie** và **Proxy**; cột phải là **Hàng đợi tải** với Bắt đầu / Tạm dừng / Dừng, bộ lọc trạng thái, **Thử lại lỗi**, **Xuất CSV**, nút lấy link tải trực tiếp, cùng phiên bản engine và nút **Cập nhật engine**. Đặt số luồng cao dễ bị YouTube chặn tạm (HTTP 429) - mặc định 3 là an toàn.

### 🖼️ Ảnh từ bài đăng ảnh

![Ảnh từ bài đăng ảnh](docs/screenshots/vi/02-images.png)

Tick **Ảnh** ở mục **Định dạng & chất lượng** để lưu toàn bộ ảnh của một bài: slideshow TikTok (kể cả link rút gọn `vt.tiktok.com`), tweet ảnh trên X ở cỡ gốc, ảnh và album Instagram, ảnh và album Facebook. Mỗi ảnh là một file đánh số (`…_01.jpg`, `…_02.jpg`), tải qua proxy như video. Tick cả **Video** lẫn **Ảnh** khi tải một kênh hay danh sách lẫn lộn: bài ảnh lấy ảnh, bài video lấy video, dòng không hợp với bài ghi **Bỏ qua** thay vì báo lỗi.

### 📋 Xem trước playlist / kênh

![Xem trước playlist / kênh](docs/screenshots/vi/03-preview.png)

**Xem trước & chọn** lấy danh sách video của playlist hoặc kênh trước; danh sách chảy về theo thời gian thực nên có thể bắt đầu trước khi tải xong. Tick đúng video muốn tải (hoặc kéo chuột để quét chọn nhanh); kênh YouTube chọn được tab Video hoặc Shorts. Nếu link video dán vào nằm trong một playlist, app hỏi bạn chỉ tải video đó hay xem cả playlist.

### ❓ Hướng dẫn link hỗ trợ

![Hướng dẫn link hỗ trợ](docs/screenshots/vi/04-help.png)

Nút **?** mở hướng dẫn chi tiết mọi nền tảng được hỗ trợ và các kiểu link mỗi nền tảng nhận.

### 🍪 Cookie

![Cookie](docs/screenshots/vi/05-cookies.png)

Cho video giới hạn tuổi / cần đăng nhập và playlist riêng tư. Dán hoặc nhập cookie định dạng NÀO cũng được - `cookies.txt` Netscape, JSON export từ extension, hoặc chuỗi header thô `a=1; b=2` (chuỗi thô cần chọn một nền tảng cụ thể để biết domain). Cookie được lưu theo từng nền tảng, và mỗi cookie đã lưu hiện rõ có **đăng nhập** hay không.

#### Để cookie YouTube dùng được lâu

YouTube **xoay vòng cookie đăng nhập vài giờ một lần**, nên cookie export từ trình duyệt thường sẽ hỏng nhanh - vừa nhập thì tải được, sang phiên sau lại hết hạn dù file vẫn còn nguyên. Để cookie bền:

1. Mở **cửa sổ ẩn danh (Incognito)** và đăng nhập YouTube.
2. **Export cookie ngay** (vd extension Cookie-Exporter).
3. **Đóng luôn cửa sổ ẩn danh** - đừng mở tab YouTube nào khác.

Phiên ẩn danh bị "đóng băng", không có trình duyệt nào tiếp tục xoay token, nên cookie export ra giữ giá trị lâu hơn nhiều. Chuỗi header `document.cookie` sao chép tay sẽ **không dùng được** - cookie đăng nhập là HttpOnly, JS không đọc thấy.

### 🌐 Proxy pool

![Proxy pool](docs/screenshots/vi/06-proxy.png)

Dán proxy định dạng nào cũng được (`host:port:user:pass`, `user:pass@host:port`, URL `socks5://`, IPv6) và **thêm vào danh sách đã lưu**; mỗi video tải xoay vòng qua danh sách. Dòng không ghi scheme dùng loại mặc định; dòng bắt đầu bằng `#` bị bỏ qua. **Kiểm tra lại** test proxy (tối đa 20 proxy mỗi lượt), tự nhận diện HTTP / SOCKS4 / SOCKS5 và đánh dấu proxy hỏng - rồi **Xoá các proxy lỗi** bằng một cú bấm.

### 🕘 Lịch sử

![Lịch sử tải](docs/screenshots/vi/07-history.png)

Lịch sử tải được lưu lại. Video đã tải theo một định dạng sẽ tự được bỏ qua; muốn tải lại chỉ cần một nút.

### 🌍 Ngôn ngữ &amp; giao diện phải-sang-trái

![RTL (العربية)](docs/screenshots/08-rtl-arabic.png)

Chuyển giữa English, Tiếng Việt, 简体中文, Español, Русский và العربية - tiếng Ả Rập dùng giao diện phải-sang-trái hoàn chỉnh.

---

## Nơi lưu dữ liệu

| Gì | Windows | macOS |
|---|---|---|
| Video tải về (mặc định) | `%USERPROFILE%\Documents\G-Labs Video Downloader` | `~/Documents/G-Labs Video Downloader` |
| Cài đặt (gồm danh sách proxy), lịch sử | `%APPDATA%\G-Labs Video Downloader` (`settings.json`, `history.json`) | `~/Library/Application Support/G-Labs Video Downloader` |
| Cookie đã lưu (mỗi nền tảng một tệp `.txt`) | `%APPDATA%\G-Labs Video Downloader\ytdlp-cookies` | `~/Library/Application Support/G-Labs Video Downloader/ytdlp-cookies` |
| Engine tải (bản tự cập nhật) | `%APPDATA%\G-Labs Video Downloader\engine` | `~/Library/Application Support/G-Labs Video Downloader/engine` |

Mọi thứ nằm trên máy bạn. Gỡ cài đặt trên Windows vẫn giữ lại thư mục dữ liệu này.

---

## Khắc phục sự cố

**Video giới hạn tuổi, cần đăng nhập hoặc playlist riêng tư bị lỗi** - thêm cookie của nền tảng đó ở mục **Cookie** và kiểm tra cookie đã lưu hiện là đã đăng nhập. Với YouTube, export từ cửa sổ ẩn danh như hướng dẫn ở [Để cookie YouTube dùng được lâu](#để-cookie-youtube-dùng-được-lâu).

**Cookie YouTube hôm qua dùng được, hôm nay hỏng** - YouTube đã xoay vòng cookie. Export lại từ một phiên ẩn danh mới và đóng cửa sổ ngay.

**Tải bị lỗi HTTP 429 / bị chặn tạm** - giảm **Tải song song** (mặc định 3 là an toàn), hoặc bật proxy pool.

**Một trang đang tải được bỗng hỏng** - bấm **Cập nhật engine** trên thanh công cụ hàng đợi (chờ các video đang tải xong trước); engine cũng tự kiểm tra bản mới mỗi ngày.

**"Không lấy được link nào" khi lấy link tải trực tiếp** - kiểm tra lại cookie và proxy.

**Windows hiện bảng "Windows protected your PC"** - bộ cài đã ký số DUCKMARTIANS, nhưng SmartScreen vẫn có thể cảnh báo với bản vừa phát hành. Kiểm tra nhà phát hành là DUCKMARTIANS rồi bấm **More info → Run anyway**.

**macOS báo ứng dụng bị hỏng / không mở được** - app chưa được Apple ký. Chuột phải → **Open** ở lần đầu, hoặc chạy `xattr -dr com.apple.quarantine "/Applications/G-Labs Video Downloader.app"`.

**Bản cập nhật không cài được** - tải bản mới nhất thủ công từ [Releases](https://github.com/duckmartians/G-Labs-Video-Downloader/releases/latest).

---

Chỉ tải nội dung bạn sở hữu, có quyền hoặc được phép tải, và tuân thủ điều khoản của từng nền tảng. App dùng yt-dlp (mã nguồn mở) và không liên kết hay được các nền tảng này bảo trợ.
