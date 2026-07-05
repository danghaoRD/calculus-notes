# Quy tắc chung khi ghi note Giải tích / Toán nền tảng cho DSP & Embedded

## Bối cảnh
Tôi đang học lại Giải tích (và các chủ đề toán liên quan như Fourier, Laplace,
Z-transform...) để hiểu sâu bản chất toán học đằng sau xử lý tín hiệu số (DSP)
dùng trong các dự án embedded của tôi (ESP32, MQTT, IoT, ThingsBoard...).

Tôi học theo phương pháp: xem bài giảng trực quan (kiểu 3Blue1Brown) → ghi câu
hỏi/ý chính → hỏi Claude Code để đào sâu → chốt lại thành note hoàn chỉnh.

Ưu tiên trực giác và hình ảnh trước, công thức sau. Luôn liên hệ ứng dụng thực
tế trong DSP/embedded khi có thể.

## Cấu trúc mỗi thư mục bài học

```
NN-ten-bai-hoc/
├── sources/          # transcript video, note dẫn nguồn tài liệu gốc
├── questions.md      # câu hỏi đang thắc mắc, nguồn liên quan
└── notes.md          # nội dung đã chốt, note hoàn chỉnh
```

- `sources/*.md`: nếu là bài viết/web, chỉ cần ghi URL (Claude Code tự fetch được).
  Nếu là video YouTube, dán transcript vào đây (Claude Code không xem được video).
- `questions.md`: nơi tôi ghi câu hỏi nháp ngay sau khi xem bài giảng, kèm link
  tới file trong `sources/` liên quan.
- `notes.md`: nơi Claude Code viết note hoàn chỉnh sau khi tôi hỏi xong.

## Định dạng nội dung trong notes.md

Mỗi khái niệm nên trình bày theo thứ tự:

1. **Trực giác** — giải thích bằng hình ảnh/ví dụ đời thường trước, chưa vội vào công thức
2. **Công thức toán** — dùng LaTeX: `$...$` cho công thức trong dòng, `$$...$$` cho khối
3. **Liên hệ ứng dụng DSP/embedded** — nếu có, ví dụ liên hệ ADC, sampling, filter...
4. **Ví dụ minh họa bằng code** — ưu tiên Python (vẽ đồ thị bằng matplotlib) để trực quan;
   dùng C nếu liên quan trực tiếp tới firmware ESP32
5. **Câu hỏi mở / điều còn chưa rõ** — để cuối file, tôi sẽ hỏi tiếp buổi sau

## Nguyên tắc khi trả lời

- Luôn giải thích "tại sao" trước "làm như thế nào"
- Không đưa công thức suông mà không có ý nghĩa trực giác đi kèm
- Nếu một khái niệm đã note ở bài khác, hãy liên kết tới file đó (dùng đường dẫn
  tương đối, ví dụ `../02-integrals/notes.md#ten-muc`) thay vì lặp lại toàn bộ
- Ưu tiên ví dụ số cụ thể, dùng số thật để tính toán, thay vì chỉ nói chung chung
- Nếu có sự khác biệt giữa cách 3Blue1Brown giải thích và cách sách giáo khoa
  trình bày, nêu rõ cả hai góc nhìn
- Giữ note bằng tiếng Việt; thuật ngữ toán/kỹ thuật giữ nguyên tiếng Anh kèm
  chú thích tiếng Việt trong ngoặc lần đầu xuất hiện (ví dụ: "phép biến đổi
  Fourier (Fourier transform)")
- Giữ nguyên các thuật ngữ tiếng anh.

## Khi tôi yêu cầu đọc nguồn

- Nếu `questions.md` hoặc `sources/` có URL → tự fetch nội dung trang đó
- Nếu có file transcript trong `sources/` → đọc file đó, không suy đoán nội dung video
- Nếu nguồn không đủ để trả lời chắc chắn, nói rõ là đang suy luận thêm ngoài
  nguồn, đừng trình bày như thể lấy thẳng từ nguồn

## Danh sách bài học (cập nhật index này khi thêm bài mới)

- `01-Fourier_Transform/` - Biến đổi Fourier
