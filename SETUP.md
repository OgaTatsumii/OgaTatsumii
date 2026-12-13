# Cách dựng GitHub Profile README

## 1. Tạo repo đặc biệt
Trên GitHub tạo repo **public** tên **đúng bằng username**: `OgaTatsumii`
(địa chỉ sẽ là `https://github.com/OgaTatsumii/OgaTatsumii`). Tick "Add a README".

GitHub sẽ tự lấy `README.md` của repo này hiện lên trang profile của bạn.

## 2. Đẩy 2 file này lên
Copy vào repo:
- `README.md`
- `.github/workflows/snake.yml`

Bằng dòng lệnh (sau khi tạo repo rỗng trên GitHub):
```bash
cd "D:/OneYearToJuniors/github-profile"
git init
git add README.md .github/workflows/snake.yml
git commit -m "feat: profile README"
git branch -M main
git remote add origin https://github.com/OgaTatsumii/OgaTatsumii.git
git push -u origin main
```

## 3. Bật contribution snake
- Vào repo → tab **Actions** → nếu hỏi thì bấm **I understand... enable workflows**.
- Mở workflow **Generate Contribution Snake** → **Run workflow** (chạy tay lần đầu).
- Nó tạo nhánh `output` chứa file SVG. README đã trỏ sẵn tới đó nên con rắn sẽ hiện sau ~1 phút.
- Nếu Action báo lỗi quyền push: vào **Settings → Actions → General → Workflow permissions** → chọn **Read and write permissions**.

## 4. Thay các chỗ TODO trong README
- Link **LinkedIn / Facebook / TryHackMe**: thay `#` bằng link thật (hoặc xoá badge không dùng).
- Bảng **Featured Projects**: sửa link cho đúng tên repo thật của từng dự án
  (ParamStorm, Bypass WAF, DOJO Writeups, CVE Analysis, Binary Exploit Notes).

## 5. (Tuỳ chọn) Pin repo
Trên trang profile → "Customize your pins" → chọn các repo muốn ghim (ParamStorm, Bypass WAF, Writeups...).

## Ghi chú
- Các thẻ stats/streak/snake đều **tự host sẵn trên dịch vụ công cộng** (vercel/heroku), không cần cài gì.
- Theme đang dùng: `tokyonight` (xanh/tím tối). Đổi được bằng cách thay `theme=tokyonight`
  thành `radical`, `dark`, `gruvbox`, `dracula`... trong các URL.
