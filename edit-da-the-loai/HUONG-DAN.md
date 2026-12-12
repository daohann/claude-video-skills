# Hướng dẫn: Edit đa thể loại

Gõ một câu, Claude dựng video hoạt hình bằng code theo 1 trong 15 phong cách, có giọng đọc, phụ đề và âm thanh.

Tên gốc của skill là **Boris 3D**, tác giả **Boris**. Bản này chỉ đổi tên và có một chỗ sửa nhỏ (xem mục 6).

## 1. Cài phần mềm (một lần)

Cần có Claude Code, hoặc Claude desktop có tab Code. Trên Windows, mở PowerShell và chạy lần lượt:

```powershell
winget install OpenJS.NodeJS.LTS
```
```powershell
winget install Gyan.FFmpeg
```

Một số phong cách và phần khớp phụ đề cần thêm Python:

```powershell
winget install Python.Python.3.12
```

Blender là tuỳ chọn. Không có Blender thì gần như mọi phong cách vẫn chạy.

## 2. Cài skill

1. Chép cả folder `edit-da-the-loai` vào:
   - Windows: `C:\Users\<tên máy bạn>\.claude\skills\`
   - Mac: `~/.claude/skills/`
   - Chưa có folder `skills` thì tạo mới.
2. Kiểm tra đúng chỗ: phải có file `.claude\skills\edit-da-the-loai\README.md`. Chép **nguyên folder**, đừng chỉ lấy folder `skills` bên trong, vì các engine nằm ở folder `pack`.
3. Mở phiên Claude mới, gõ `/edit-da-the-loai`.

Lần đầu chạy, skill tự tải thêm thư viện và một trình duyệt nhỏ (khoảng 200 MB), nên cần có mạng.

## 3. Cách dùng

```
/edit-da-the-loai làm short 45 giây kiểu low poly về lý do casino không có đồng hồ
```
```
/edit-da-the-loai video giải thích kiểu flat, 60 giây, 16:9, về cách hải đăng hoạt động, dùng giọng đọc trong file narration.wav
```

Câu lệnh nên có: **chủ đề + phong cách + độ dài + khung hình (9:16 hoặc 16:9)**. Thiếu gì thì Claude tự chọn.

Claude sẽ viết kịch bản, làm giọng đọc, dựng hình, đưa bạn xem một khung thử rồi mới xuất video. Muốn duyệt kịch bản trước thì ghi thêm: "cho mình duyệt kịch bản trước khi dựng".

## 4. Các phong cách

| Nói với Claude | Trông như thế nào |
|---|---|
| pixel art | Game cổ điển, hợp video giải thích 16:9 |
| newspaper collage | Cắt dán báo cũ, tít báo |
| flat explainer | Hình phẳng màu tươi, giải thích khoa học |
| MS Paint stick figures | Người que vẽ nguệch ngoạc |
| 3D reconstruction | Dựng lại sự kiện có thật, bản đồ, hiện trường |
| low poly shorts | 3D ít khối như game, kể chuyện nhanh |
| 3D cartoon (three.js) | Nhân vật hoạt hình đầu to |
| 3D cartoon (Blender) | Như trên, ánh sáng đẹp hơn; cần Blender và gói riêng không có ở đây |
| stick stories | Người que bóng đen, kiểu "nếu bạn..." |
| editorial paper collage | Bảng giấy, ảnh ghim, kiểu phim tài liệu |
| PS1 low-poly film | Phim ngang kiểu máy PS1 |
| PS1 shorts | Kiểu PS1, video dọc cắt nhanh |
| hand-drawn ink and watercolour | Nét mực và màu nước tự vẽ ra |
| editorial mind reel | Chữ lớn đen trắng chuyển động, hợp câu trích dẫn |
| Roblox-style story | Nhân vật khối vuông kể chuyện |

Có thêm hai bộ edit video quay sẵn: **talking-head recut** (cắt gọn video nói trước máy) và **intro edit** (làm đẹp 10–30 giây đầu).

Kho câu lệnh mẫu nằm ở `skills/edit-da-the-loai/prompts/library.md`. Dùng bằng cách gõ, ví dụ: `/edit-da-the-loai use P23 about volcanoes`.

## 5. Lưu ý

- Muốn giọng Việt hay thì nên tự thu hoặc làm file giọng riêng rồi đưa vào. Phụ đề tiếng Việt chưa được thử, nhớ xem kỹ dấu và thời điểm chữ hiện.
- Bản này đã chạy thử các phong cách flat, low poly, 3D cartoon (three.js) và PS1 film. Các phong cách khác chưa thử.
- Giữ lại hai file `THIRD-PARTY-NOTICES.txt`: đó là giấy phép của font, model 3D, âm thanh đi kèm.

## 6. Chỗ khác với bản gốc

- Đổi tên lệnh từ `/boris-3d` thành `/edit-da-the-loai`. Vài tên bên trong như `~/.boris-3d`, `BORIS_CHROME` được giữ nguyên để skill chạy đúng.
- Phong cách PS1 film: trang xem trước chỉ mở trong máy bạn, không mở ra mạng chung như bản gốc.

## 7. Lỗi hay gặp

| Lỗi | Cách xử lý |
|---|---|
| Gõ `/edit-da-the-loai` không thấy | Xem lại vị trí folder ở mục 2, rồi mở phiên mới |
| `the engines pack was not found` | Bạn chép thiếu folder `pack`, chép lại nguyên folder |
| `Browser did not start` | Nhờ Claude chạy `npx puppeteer browsers install chrome-headless-shell` trong folder `~/.boris-3d` |
| `ffmpeg` / `node` not found | Cài lại theo mục 1, đóng mở lại Claude |
