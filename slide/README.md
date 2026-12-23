# Bài tập lớn Phân tích số liệu — Discrimination and Classification

Slide Beamer dùng theme **HUST** (bản Đỏ, 16:9), biên dịch bằng **LuaLaTeX** trong VS Code.

## Cấu trúc thư mục

```
PTSL_Discrimination/
├── main.tex                 # chỉ cấu hình theme + \input các chương
├── chuong1/chuong1.tex      # Công việc 1  (để trống)
├── chuong2/chuong2.tex      # Công việc 2  (để trống)
├── ...
├── chuong7/chuong7.tex      # Công việc 7: Hồi quy Logistic (đã viết)
├── chuong8/chuong8.tex      # Công việc 8  (để trống)
├── chuong9/chuong9.tex      # Công việc 9  (để trống)
├── beamertheme*.sty, hust-core.sty, hust-setup.tex, assets/   # theme HUST
└── .vscode/settings.json    # recipe LuaLaTeX cho LaTeX Workshop
```

## Biên dịch trong VS Code

1. Cài TeX Live (hoặc MiKTeX) bản mới và extension **LaTeX Workshop**.
2. Mở **cả thư mục** `PTSL_Discrimination` trong VS Code (File → Open Folder).
3. Mở `main.tex`, nhấn `Ctrl+Alt+B` (hoặc lưu file). Recipe mặc định
   **LuaLaTeX x3** chạy LuaLaTeX 3 lần để mục lục, số trang `n/N` và thanh tiêu đề hiển thị đúng.

Lệnh tương đương ở terminal:

```
lualatex -shell-escape main.tex   (chạy 3 lần)
```

`-shell-escape` cần vì `hust-setup.tex` nạp gói `minted` (bản minted v3, có trong
TeX Live 2024 trở lên). Nếu TeX Live cũ báo lỗi `highlightmode undefined`, hãy cập nhật
TeX Live/MiKTeX; các chương hiện tại không dùng `minted` (đoạn mã dùng `listings`).

## Quy ước cho các thành viên

- Mỗi chương bắt đầu bằng **đúng một** `\section{...}` (slide "Nội dung chính" sẽ tự chèn
  ở đầu mỗi phần), các mục con dùng `\subsection{...}`.
- Tiêu đề slide ghi số thứ tự giống file mẫu, ví dụ `\begin{frame}{2.1. Tên slide}`.
- Hình ảnh của chương nào đặt trong thư mục chương đó: `\includegraphics{chuong2/hinh.png}`.
- Sửa tên nhóm/ngày ở phần "Thông tin trang bìa" trong `main.tex`.
