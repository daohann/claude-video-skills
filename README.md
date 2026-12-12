# 2 skill làm video bằng Claude

| Skill | Lệnh | Dùng để | Hướng dẫn |
|---|---|---|---|
| SaaS animation | `/saas-animation` | Video quảng cáo / giới thiệu app, sản phẩm 8–20 giây | [HUONG-DAN.md](saas-animation/HUONG-DAN.md) |
| Edit đa thể loại | `/edit-da-the-loai` | Video hoạt hình 15 phong cách (bản gốc: Boris 3D, tác giả Boris) | [HUONG-DAN.md](edit-da-the-loai/HUONG-DAN.md) |

Cần có Claude Code, hoặc Claude desktop có tab Code.

## Cài đặt

1. Bấm nút xanh **Code → Download ZIP** ở trang này, rồi giải nén.
2. Mở File Explorer, dán `%USERPROFILE%\.claude` vào thanh địa chỉ. Chưa có folder `skills` thì tạo mới. (Mac: `~/.claude/skills/`)
3. Chép 2 folder `saas-animation` và `edit-da-the-loai` vào `skills`. Mở từng folder ra phải thấy ngay file `HUONG-DAN.md`.
4. Đọc `HUONG-DAN.md` trong từng folder để cài Node, ffmpeg, Python.
5. Mở phiên Claude mới và gõ lệnh.

Không rành máy tính: mở Claude Code trong folder vừa giải nén và gõ "Đọc HUONG-DAN.md rồi cài 2 skill này giúp mình".

Edit đa thể loại là bản đổi tên của Boris 3D, bản quyền thuộc tác giả gốc. Giấy phép của font, model và âm thanh đi kèm nằm trong `edit-da-the-loai/THIRD-PARTY-NOTICES.txt`.
