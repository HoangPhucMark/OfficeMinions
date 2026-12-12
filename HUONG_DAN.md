# Office Minion: hướng dẫn sử dụng

[English](GUIDE.md) · **Tiếng Việt**

Office Minion là ứng dụng nhỏ giúp công việc văn phòng. Công cụ đầu tiên là **Mail**: tìm, mở, chép và đặt lại tên các mail đã lưu
để nhìn tên file là biết ngày nào, mail nhận hay gửi, và tiêu đề gì.

Ứng dụng chạy hoàn toàn trên máy của bạn và **không kết nối internet**.

---

## 1. Cài đặt hoặc cập nhật

1. Tải **`OfficeMinion-Setup.exe`** bằng nút **Download** ở [trang chính](README.md), hoặc dùng file IT gửi cho bạn.
2. Bấm đúp vào file.
   - Nếu Windows hoặc phần mềm diệt virus hiện cảnh báo (ví dụ **"Windows protected your PC"**): **không chạy file**, hãy liên hệ IT.
3. Bấm nút màu xanh:
   - Máy chưa có app: nút ghi **Install**.
   - Máy đang có bản cũ: nút ghi **Update to …**. Các cài đặt của bạn được giữ nguyên.
4. Chờ vài giây đến khi hiện dòng chữ xanh **"Office Minion … is installed"**. Bấm **Open Office Minion** để mở app luôn.


- Không cần quyền admin, không cần internet.
- Nếu hiện thông báo **"Office Minion is open"**: đóng Office Minion rồi bấm **Retry**.
- Từ lần sau, mở app bằng **Start Menu → Office Minion**, hoặc biểu tượng **Office Minion** trên Desktop.

## 2. Lưu mail từ Outlook ra thư mục

1. Tạo một thư mục để chứa mail, ví dụ `Documents\Mail da luu`.
2. Trong Outlook, chọn một hoặc nhiều mail. Giữ **Ctrl** để chọn nhiều mail, hoặc **Ctrl + A** để chọn tất cả.
3. **Kéo** các mail đó thả vào thư mục vừa tạo.


## 3. Đổi tên mail

1. Mở **Office Minion**. Ở thanh bên trái, chọn **Mail**.
2. Bấm **Choose folder...** và chọn thư mục chứa mail.
3. Xem bảng:
   - **Date**, **From** (email người gửi), **To** (email người nhận; `+2` nghĩa là còn 2 người nữa), **File name** (tên file hiện tại).
   - Bấm vào một dòng để xem tên mới và người gửi/nhận ở bên dưới bảng.
   - **Type**: **↓ IN** (mail nhận) hoặc **↑ OUT** (mail mình gửi). Nếu app đoán sai, **bấm vào ô đó** để đổi.
   - Ô **☑**: các mail được chọn (để đổi tên hoặc chép). Bấm vào ô để bỏ chọn.
   - Bảng sắp theo ngày, mail mới nhất ở trên cùng. Bấm tên cột (Date, Type, From, To, File name) để sắp xếp kiểu khác.
4. Bấm nút xanh **Rename … emails**.
5. Lỡ tay? Bấm **Undo** ngay trên dòng thông báo màu xanh để trả lại tên cũ.

> Chỉ những mail **đang hiện trong bảng** (sau khi tìm/lọc) mới được đổi tên.

### Chép mail sang thư mục khác

1. Tìm/lọc và tick các mail cần chép (ví dụ lọc **From** theo một khách hàng).
2. Bấm **Copy … emails to...** (góc phải, phía trên bảng) và chọn thư mục đích.
3. Xong, bấm **Open that folder** để xem.

- App **chép**, không di chuyển: mail gốc vẫn nằm nguyên chỗ cũ.
- Thư mục đích đã có file trùng tên thì bản chép được thêm `(2)`, `(3)`… Không file nào bị ghi đè.


Tên file mới có dạng:

```
2026-12-05_IN_Bao gia thang 12.msg
2026-12-05_OUT_ten.ban@congty.com_Bao gia thang 12.msg
```

- **Ngày**: ngày gửi mail.
- **IN**: mail bạn nhận. **OUT**: mail bạn gửi (kể cả bản bạn tự CC cho mình), kèm địa chỉ email người gửi.
- Nội dung mail **không bị thay đổi**, chỉ tên file thay đổi.
- Hai mail trùng tên thì mail sau được thêm `(2)`, `(3)`… App không bao giờ ghi đè file.

### Chọn cách đặt tên

Bấm nút **⚙ Name format...** ở góc dưới, cạnh nút Rename:
- Tick các phần muốn có trong tên: **Date**, **Received / Sent (IN, OUT)**, **From**, **To**, **Name**.
- Bấm **▲ ▼** để đổi thứ tự các phần.
- Chọn kiểu ngày (`2026-12-05`, `20261205`, `05-12-2026`, có giờ), From/To hiện ở mail gửi, mail nhận hay tất cả,
  ký tự nối giữa các phần, hiện người bằng email hay bằng tên.
- **Name** mặc định lấy từ tên file hiện tại: tên bạn đã tự đặt được giữ nguyên, app chỉ thêm các phần khác vào. Có thể chọn lấy từ tiêu đề mail thay vào đó.
- Tick **Remove "RE:" and "FW:"** để tên gọn hơn.
- Xem dòng **Example** để biết tên sẽ ra sao, rồi bấm **Save**. **Reset to default** để quay về kiểu mặc định.

App không bao giờ lặp một phần hai lần (ví dụ không có `2026-12-05_2026-12-05_...`), kể cả khi tiêu đề đã có sẵn ngày.

Muốn đặt tên riêng cho một mail: chọn mail đó → **Edit name...** (hoặc phím F2) → gõ tên → **Save**.

### Tìm mail

Ngay trên bảng có ô tìm kiếm và các ô lọc. Bảng lọc ngay khi bạn gõ.

App tìm theo **thông tin bên trong mail** (tiêu đề, người gửi, người nhận, ngày), không chỉ theo tên file. Vì vậy:
- Mail **chưa đổi tên** vẫn tìm được.
- Bạn chọn kiểu tên ngắn (ví dụ chỉ có ngày + tiêu đề) thì vẫn tìm được theo người nhận, người gửi… mà **không cần đổi tên lại**.

- **Ô tìm kiếm** 🔍: gõ chữ có trong tiêu đề, tên người, email, ngày hoặc tên file. Không cần gõ dấu: `bao gia` tìm được "Báo giá".
- **Date**: có 3 ô `yyyy / mm / dd`. Gõ số, đủ số thì tự nhảy sang ô sau.
  - Chỉ gõ năm (`2026`) → xem cả năm. Gõ năm + tháng (`2026 / 12`) → xem cả tháng. Gõ đủ → xem một ngày.
  - Gõ sai (chữ, tháng 13, ngày 31/02…) → ô viền đỏ và có dòng chữ đỏ giải thích.
  - Bấm **✕** trong ô để xóa ngày.
  - Muốn xem một khoảng ngày: gõ vào ô tìm kiếm `date:2026/12/01..2026/12/31`.
- **From** / **To**: tìm theo **địa chỉ email**. Gõ từ 3 chữ trở lên, app hiện các email khớp để bấm chọn. Ô To tính cả người được Cc.
- **Type**: chọn **IN** (mail nhận) hoặc **OUT** (mail gửi).
- **Status**: chọn **Not renamed yet** để xem các mail chưa đổi tên, **Already named** để xem mail đã đổi tên, **Skipped** để xem file bị bỏ qua.
- Bấm **Clear filters** để xóa hết bộ lọc.
- **Mở mail**: bấm đúp vào mail, hoặc chọn rồi bấm **Open mail**.

Người dùng quen tay có thể gõ thẳng vào ô tìm kiếm: `from:lan to:minh date:12/2026 type:out`.

### Mail mới, chưa đổi tên

Kéo thêm mail từ Outlook vào thư mục rồi quay lại cửa sổ Office Minion: app tự thấy mail mới (không cần bấm Refresh)
và báo **"… new emails … not renamed yet"**. Bấm **Show them** để chỉ xem các mail đó, rồi bấm **Rename**.

Muốn đổi tên **cả thư mục**: bấm **Clear filters** (nếu đang lọc) rồi bấm **Rename … emails**. Mail đã đúng tên được bỏ qua.

Mẹo:
- Bấm **Open folder** để mở thư mục trong File Explorer.

## 4. Gỡ cài đặt

Chọn một trong hai cách:
- **Settings → Apps → Installed apps** → tìm **Office Minion** → **⋯ → Uninstall**.
- Hoặc mở lại file `OfficeMinion-Setup.exe` → bấm **Uninstall**.

Gỡ cài đặt **không xóa** các mail bạn đã lưu.

## 5. Khi gặp lỗi

| Thông báo | Cách xử lý |
|---|---|
| Skipped: not an email | File là lịch họp, công việc… không phải mail. App để nguyên file đó. |
| Skipped: can't be read | File bị hỏng hoặc không phải mail Outlook. App để nguyên file đó. |
| No emails match the search | Gõ ít chữ hơn, kiểm tra ô Date/From/To/Type, hoặc bấm **Clear filters**. |
| Chữ đỏ dưới ô Date | Đọc câu giải thích: thường là năm chưa đủ 4 số, tháng ngoài 01–12, hoặc ngày không có trong tháng đó. |
| Windows has no program to open this kind of file | Máy chưa có chương trình mở file mail. Báo IT. |
| Folder path is too long | Chuyển mail sang một thư mục có đường dẫn ngắn hơn, ví dụ `D:\Mail`. |
| … it is open in another program | Đóng mail đó trong Outlook rồi bấm **Rename** lại. |
| Something went wrong… error code … | Gửi mã lỗi cho IT. |
