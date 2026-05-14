# Trúc Lâm An Assistant

Workspace Claude Code cho shop phong thủy **Trúc Lâm An** — tự động tạo nội dung Shopee + Social media (bài bán hàng + bài chia sẻ kiến thức).

## Cấu trúc

```
truc-lam-an-assistant/
├── .claude/
│   ├── agents/
│   │   ├── shopee-writer.md       # Nội dung Shopee
│   │   └── social-media.md        # Nội dung FB/IG (bán hàng + kiến thức)
│   └── skills/
│       ├── shopee-writer/
│       │   ├── nghien-cuu-tu-khoa-seo/   # Skill 1
│       │   ├── dat-ten-san-pham-seo/     # Skill 2
│       │   └── viet-mo-ta-6-phan/        # Skill 3
│       └── social-media/
│           ├── viet-caption-fb-tam-su/         # Skill 1
│           ├── viet-caption-ig-ngan/           # Skill 2
│           ├── viet-caption-quang-cao/         # Skill 3
│           └── viet-bai-chia-se-kien-thuc/     # Skill 4
├── inputs/
│   ├── san-pham/    # File thông tin sản phẩm (4 SP mẫu)
│   └── chu-de/      # File chủ đề chia sẻ kiến thức (3 chủ đề mẫu)
├── outputs/         # Claude ghi kết quả vào đây
└── chat-history.txt # Export hội thoại (sẽ tạo bằng /export)
```

## 2 Agents — 7 Skills

| Agent | Skills | Mục đích |
|---|---|---|
| **shopee-writer** | 3 skill (nghiên cứu từ khóa → đặt tên → viết mô tả) | Nội dung Shopee chuẩn SEO |
| **social-media** | 4 skill (3 caption SP + 1 bài chia sẻ kiến thức) | Nội dung FB/IG đa dạng |

## Cách dùng

### Bước 1: Mở Claude Code
```powershell
cd C:\Users\Admin\claude\truc-lam-an-assistant
claude
```

### Bước 2: Giao nhiệm vụ lớn
Copy đoạn dưới vào Claude Code:

> Đọc tất cả file trong `inputs/san-pham/` và `inputs/chu-de/`. Với mỗi file, hãy giao việc cho sub-agent phù hợp:
>
> - File trong `san-pham/` → giao **shopee-writer** (tạo bộ Shopee đầy đủ) + **social-media** nhánh A (3 caption FB/IG/Ads)
> - File trong `chu-de/` → giao **social-media** nhánh B (bài chia sẻ kiến thức ~300 chữ)
>
> Lưu tất cả kết quả vào `outputs/`.

### Bước 3: Export hội thoại
```
/export chat-history.txt
```

### Bước 4: Push GitHub
```powershell
git init
git add .
git commit -m "BTVN buổi 4 - Trúc Lâm An assistant"
git remote add origin <link-repo>.git
git branch -M main
git push -u origin main
```
