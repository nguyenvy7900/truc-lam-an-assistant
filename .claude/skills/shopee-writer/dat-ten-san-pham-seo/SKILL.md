---
name: dat-ten-san-pham-seo
description: Đặt tên sản phẩm Shopee chuẩn SEO cho shop phong thủy Trúc Lâm An. SỬ DỤNG bộ từ khóa từ skill nghien-cuu-tu-khoa-seo. Tên gồm Loại + Chất liệu + Đặc điểm + Công dụng/Đối tượng, dài 60-100 ký tự.
---

# Skill: Đặt tên sản phẩm Shopee SEO

## Tiền điều kiện
**Trước khi gọi skill này, phải đã chạy skill `nghien-cuu-tu-khoa-seo` để có bộ từ khóa.**
Lấy "Từ khóa chính" và "Từ khóa phụ" từ output đó để ghép vào tên.

## Công thức
```
[Loại SP] [Chất liệu chính] [Đặc điểm/Charm] - [Công dụng hoặc Đối tượng]
```

## Quy tắc
- **Độ dài**: 60-100 ký tự (giới hạn Shopee 120, vùng tốt nhất 60-100)
- **BẮT BUỘC chứa** ít nhất 2 "từ khóa chính" từ bộ nghiên cứu
- **NÊN chứa** 1-2 "từ khóa phụ" nếu còn chỗ
- **Đầu tên**: phải là loại SP — "Vòng tay" / "Charm" / "Vòng chỉ"
- **Không dùng**: ký tự đặc biệt loạn (✨📌), tiếng Anh khó hiểu, viết tắt

## Ví dụ tốt
- `Vòng tay Đá Chu Sa charm Phật Bản Mệnh - Hộ thân chiêu tài, đã trì chú tại chùa` (74 ký tự)
- `Vòng tay 108 hạt Đàn Hương Hoa Sen - Tịnh tâm an thần, hành trì niệm Phật` (72 ký tự)

## Quy trình
1. Đọc output của `nghien-cuu-tu-khoa-seo` → lấy bộ từ khóa
2. Xác định: Loại / Chất liệu / Đặc điểm / Công dụng chính
3. Ghép theo công thức, ưu tiên chèn từ khóa chính trước
4. Đếm ký tự — chưa đủ 60 thì thêm đối tượng/từ khóa phụ; quá 100 thì cắt bớt
5. Đề xuất **3 phương án tên** để chị chọn

## Output format
```
**Phương án 1 (đề xuất):** <tên> (<số ký tự>)
**Phương án 2:** <tên> (<số ký tự>)
**Phương án 3:** <tên> (<số ký tự>)

**Từ khóa đã dùng:** [liệt kê các từ khóa đã chèn vào tên]
```
