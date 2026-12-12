# Hướng dẫn: saas-animation

Skill cho Claude làm video quảng cáo / giới thiệu app, phần mềm, sản phẩm dài khoảng 8–20 giây. Claude viết hình động bằng code rồi xuất ra video 4K, không cần công cụ tạo video AI.

## 1. Cài phần mềm (một lần)

Cần có Claude Code, hoặc Claude desktop có tab Code. Trên Windows, mở PowerShell và chạy lần lượt:

```powershell
winget install OpenJS.NodeJS.LTS
```
```powershell
winget install Python.Python.3.12
```
```powershell
winget install Gyan.FFmpeg
```
```powershell
winget install Google.Chrome
```

Đóng PowerShell, mở lại, rồi chạy:

```powershell
python -m pip install pillow numpy scipy opencv-python
```

Blender (blender.org, miễn phí) chỉ cần khi muốn cảnh sản phẩm 3D trông như thật.

Mac: cài Node, Python, ffmpeg, Chrome theo cách bạn quen; khi chạy lệnh thì dùng `python3` thay cho `python`.

## 2. Cài skill

1. Chép cả folder `saas-animation` vào:
   - Windows: `C:\Users\<tên máy bạn>\.claude\skills\`
   - Mac: `~/.claude/skills/`
   - Chưa có folder `skills` thì tạo mới.
2. Kiểm tra đúng chỗ: phải có file `.claude\skills\saas-animation\SKILL.md`. Nếu bị lồng hai lớp folder thì skill không chạy.
3. Mở phiên Claude mới, gõ `/saas-animation`.

## 3. Cách dùng

Tạo một folder cho video, bỏ vào đó logo, font, mã màu, ảnh chụp màn hình app. Mở Claude trong folder đó rồi gõ, ví dụ:

```
/saas-animation làm video 15 giây giới thiệu app quản lý chi tiêu của mình, 16:9, logo và ảnh app nằm trong folder này
```

Claude sẽ làm theo thứ tự:

1. Hỏi về sản phẩm, người xem, độ dài, nơi đăng.
2. Vẽ **storyboard đánh số** rồi dừng lại chờ bạn duyệt. Sửa ở bước này là nhanh và rẻ nhất.
3. Dựng hình, cho bạn xem ảnh từng khung.
4. Xuất video.
5. Thêm âm thanh sau khi bạn đã chốt hình.

Góp ý thì nói theo số cảnh hoặc giây: "cảnh 3 chậm lại", "giây 8 chữ nhỏ quá".

## 4. Lưu ý

- Ảnh và logo càng nét thì video càng đẹp.
- ElevenLabs, Suno là dịch vụ ngoài, có thể tốn credit. Nhắc Claude hỏi bạn trước khi dùng.
- Claude đo được âm lượng nhưng không nghe được. Bạn nên tự nghe lại bản cuối.
- Chỉ dùng logo, nhạc, hình bạn có quyền dùng.

## 5. Lỗi hay gặp

| Lỗi | Cách xử lý |
|---|---|
| Gõ `/saas-animation` không thấy | Xem lại vị trí folder ở mục 2, rồi mở phiên mới |
| `Chrome not found` | Cài Google Chrome, hoặc nhờ Claude đặt biến `CHROME` trỏ tới file chrome.exe |
| `ffmpeg` / `node` / `python` not found | Cài lại theo mục 1, đóng mở lại Claude |
| Máy đơ khi xuất 4K | Xuất từng video một, hoặc bảo Claude xuất 1080p trước |
