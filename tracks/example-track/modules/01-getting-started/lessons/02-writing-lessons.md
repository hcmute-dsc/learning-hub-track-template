---
uid: 00000000-0000-4000-8000-000000000102
slug: writing-lessons
title: "Viết một bài học"
estimatedMinutes: 15
objectives:
  - "Dùng được tiêu đề, khối code, bảng và ảnh trong bài học"
# Bài cần học trước, dạng <track>/<module>/<slug>
prerequisites:
  - example-track/getting-started/welcome
authors: [github:TienNHM]
---

# Viết một bài học

Bài học là file Markdown. Phần đầu (giữa hai dòng `---`) là thông tin của bài; phần sau là nội dung.

## Khối code

Luôn ghi ngôn ngữ để được tô màu:

```python
print("Xin chào HCMUTE DSC")
```

## Lệnh khác nhau theo hệ điều hành

Lệnh nào khác nhau giữa Windows và macOS/Linux thì viết các khối liền nhau, mỗi khối có `os=`. Hub hiện chúng thành tab, người học chọn tab đúng máy mình:

```powershell os=windows
curl.exe https://learn.hcmute-dsc.io.vn
```

```bash os=macos,linux
curl https://learn.hcmute-dsc.io.vn
```

`curl` trong PowerShell là một lệnh khác, nên Windows dùng `curl.exe`. Quy tắc đầy đủ ở [mục T5 của TEACHING.md](https://github.com/hcmute-dsc/learning-hub-track-template/blob/main/TEACHING.md#t5-cài-đặt).

## Bảng

| Lệnh | Ý nghĩa |
| --- | --- |
| `git add` | đưa thay đổi vào vùng chờ |
| `git commit` | tạo commit |

## Ảnh

Đặt ảnh trong `assets/` của track, dùng đường dẫn tương đối, mỗi ảnh tối đa 500 KB:

```markdown
![Sơ đồ](../../../assets/diagram.png)
```

## Link tới trang hoặc bài khác

Nhắc tới trang, mục, bài hay bài tập khác của track thì **gắn link**, đừng chỉ ghi tên để người học tự đi tìm. Dùng đường dẫn tương đối, tính từ file đang viết; nói tới một mục thì thêm `#anchor`. Hub tự đổi link thành trang tương ứng:

```markdown
Cài Git theo [mục 1 của Chuẩn bị máy](../../../docs/setup.md#1-chuẩn-bị-chung).
Xem lại [bài mẫu dạy theo chuẩn](03-teaching-standard.md).
Rồi làm [bài tập Chuẩn bị môi trường](../exercises/setup-check/statement.md).
```

Kết quả trong bài này: cài Git theo [mục 1 của Chuẩn bị máy](../../../docs/setup.md#1-chuẩn-bị-chung), xem lại [bài mẫu dạy theo chuẩn](03-teaching-standard.md), rồi làm [bài tập Chuẩn bị môi trường](../exercises/setup-check/statement.md).

| Nhắc tới | Link tới file |
| --- | --- |
| tab **Chuẩn bị máy** | `docs/setup.md` (không viết "tab Cài đặt": tab đã đổi tên) |
| tab **Tài liệu thêm** | `docs/resources.md` |
| tab **Từ vựng** | `glossary.yaml` |
| bài học | file `.md` của bài trong `lessons/` |
| bài tập | `statement.md` của bài tập |
| mục trong cùng trang | chỉ `#anchor`, ví dụ `[ở trên](#khối-code)` |

Anchor là tiêu đề viết thường, bỏ dấu câu, khoảng trắng thành `-`, giữ chữ tiếng Việt: "## 1. Chuẩn bị chung" → `#1-chuẩn-bị-chung`. Validator báo lỗi nếu file hoặc anchor không có thật. Chi tiết: [CONTENT-SPECIFICATION §3.1b](https://github.com/hcmute-dsc/learning-hub-docs/blob/main/docs/product/CONTENT-SPECIFICATION.md#31b-trang-cấp-track--docssetupmd-docsresourcesmd-learning-hub44), đoạn "Tham chiếu nội bộ phải là link".

## Lưu ý

- Không dùng `<script>`, `<iframe>` hay `onclick=` ngoài khối code.
- Mọi câu lệnh trong bài phải chạy được: thử lại trước khi mở PR.
- Nội dung lấy từ nguồn khác phải ghi nguồn và tác giả.
