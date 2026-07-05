# Fourier Transform (phép biến đổi Fourier) — 3Blue1Brown

Nguồn: [sources/article-link.md](sources/article-link.md) — https://www.3blue1brown.com/lessons/fourier-transforms

## 1. Trực giác

Ý tưởng cốt lõi của 3Blue1Brown: lấy một tín hiệu miền thời gian (time domain)
`g(t)` và "quấn" nó quanh một vòng tròn với một tốc độ quay nhất định (gọi là
winding frequency — tần số quấn).

Tưởng tượng đồ thị của tín hiệu theo thời gian được vẽ ra trên một dải giấy dài,
sau đó ta cuộn dải giấy đó quanh một cái trụ tròn. Tùy vào tốc độ cuộn (số vòng
quay mỗi giây), hình dạng cuộn lại trông sẽ khác nhau: phần lớn các tốc độ cuộn
cho ra một mớ hình vẽ lộn xộn, đối xứng quanh tâm — nhưng **khi tốc độ cuộn
trùng với tần số thật sự có trong tín hiệu**, hình vẽ bị lệch hẳn về một phía.

3Blue1Brown dùng khái niệm **trọng tâm (center of mass)** của hình cuộn đó làm
"máy dò" tần số:

- Nếu tốc độ cuộn không khớp tần số tín hiệu → hình cuộn đối xứng quanh gốc tọa
  độ → trọng tâm gần bằng 0.
- Nếu tốc độ cuộn khớp đúng tần số tín hiệu → hình cuộn bị "dồn" về một hướng →
  trọng tâm lệch xa khỏi gốc tọa độ, tạo ra một đỉnh (peak) có thể phát hiện được.

Nói cách khác: Fourier transform chính là phép "quét" qua mọi tốc độ cuộn có thể
và ghi lại trọng tâm tương ứng — tốc độ nào cho trọng tâm lệch xa nhất chính là
tần số nổi bật trong tín hiệu gốc.

## 2. Công thức toán

$$\hat{g}(f) = \int_{-\infty}^{\infty} g(t)\, e^{-2\pi i f t}\, dt$$

Đọc từng phần:

- $e^{-2\pi i f t}$: một điểm có độ dài 1, quay quanh vòng tròn đơn vị với tốc độ
  sao cho nó quay được đúng $f$ vòng mỗi đơn vị thời gian (dấu trừ quy ước cho
  chiều quay là chiều kim đồng hồ — clockwise).
- Nhân với $g(t)$: chính là bước "quấn" đồ thị $g(t)$ quanh vòng tròn, với biên
  độ tín hiệu tại mỗi thời điểm quyết định điểm đó xa tâm bao nhiêu.
- Lấy tích phân (integral): tương đương tính trọng tâm (center of mass) của toàn
  bộ hình cuộn, được scale theo độ dài khoảng thời gian quan sát.

Kết quả $\hat{g}(f)$ là một **số phức** (complex number) — vừa có phần thực vừa
có phần ảo — biểu diễn "độ mạnh" của tần số $f$ trong tín hiệu gốc.

**Tính chất tuyến tính (linearity)**: Fourier transform của tổng hai tín hiệu
bằng tổng Fourier transform của từng tín hiệu:

$$\widehat{(g_1 + g_2)}(f) = \hat{g_1}(f) + \hat{g_2}(f)$$

Nhờ tính chất này, một tín hiệu hỗn hợp (nhiều tần số trộn lẫn) có thể được
"tách" ra thành các thành phần tần số riêng lẻ — giống như tách các màu sơn đã
bị trộn chung vào một xô.

## 3. Liên hệ biên độ miền tần số và biên độ miền thời gian

Đây là điểm dễ nhầm lẫn nên cần làm rõ:

- **Biên độ (amplitude)** của tín hiệu gốc $g(t)$ tại một thời điểm $t$ quyết
  định điểm đó bị "quấn" xa tâm vòng tròn bao nhiêu — biên độ càng lớn, điểm
  càng lệch xa gốc tọa độ khi quấn.
- **Độ lớn (magnitude)** của $\hat{g}(f) $ tại một tần số $f$ — tức
  $|\hat{g}(f)|$ — không chỉ phụ thuộc biên độ tức thời, mà phụ thuộc vào
  **mức độ nhất quán (consistency)** của tần số đó xuyên suốt tín hiệu.

Nguyên tắc chính mà 3Blue1Brown nhấn mạnh:

> Tần số thuần (pure frequency) tồn tại càng lâu trong tín hiệu, giá trị Fourier
> transform tại tần số đó càng lớn.

Nói cách khác, $|\hat{g}(f)|$ phản ánh **năng lượng tích lũy** của tần số $f$
theo thời gian, chứ không phải biên độ tại một khoảnh khắc đơn lẻ:

- Một tín hiệu có biên độ nhỏ nhưng dao động đúng tần số $f$ liên tục trong thời
  gian dài → trọng tâm hình cuộn vẫn lệch đáng kể → $|\hat{g}(f)|$ lớn.
- Một tín hiệu có biên độ lớn nhưng chỉ xuất hiện tức thời (xung ngắn) ở tần số
  $f$ → hình cuộn gần như đối xứng quanh tâm trong phần lớn thời gian còn lại →
  $|\hat{g}(f)|$ nhỏ hơn nhiều so với kỳ vọng nếu chỉ nhìn biên độ tức thời.

Vì tích phân trải dài trên toàn miền thời gian, nên **thời lượng** một tần số
tồn tại quan trọng không kém **biên độ** của nó — đây chính là gốc rễ của
trade-off nổi tiếng trong DSP: muốn phân giải tần số (frequency resolution) tốt
thì cần quan sát tín hiệu đủ lâu (time-frequency trade-off, liên quan
Uncertainty Principle).

## 4. Ứng dụng thực tế

### Trong bài học (lọc nhiễu âm thanh)

Ví dụ 3Blue1Brown đưa ra: một bản ghi âm giọng nói bị lẫn tiếng "ù/rung" khó
chịu (ringing noise) ở một tần số cao cố định.

1. Lấy Fourier transform của tín hiệu ghi âm → phổ tần số (frequency spectrum)
   hiện ra một đỉnh nhọn (spike) ở phía tần số cao — chính là tiếng ù đó.
2. Loại bỏ (xóa) đỉnh nhọn này trong miền tần số.
3. Áp dụng phép biến đổi Fourier ngược (inverse Fourier transform) để quay lại
   miền thời gian → thu được giọng nói sạch, không còn tiếng ù, mà vẫn giữ được
   chất lượng bản ghi gốc.

Đây chính là ý tưởng nền tảng của các bộ lọc số (digital filter) như low-pass,
high-pass, band-stop...

### Liên hệ DSP / Embedded

- **ADC sampling**: khi lấy mẫu tín hiệu tương tự (analog) bằng ADC trên ESP32,
  tín hiệu số thu được là chuỗi rời rạc $g[n]$ — Fourier transform ở dạng rời
  rạc (DFT/FFT) giúp biết tín hiệu cảm biến có đang chứa nhiễu tần số nào (ví
  dụ nhiễu 50/60Hz từ lưới điện) để thiết kế bộ lọc loại bỏ.
- **Notch filter / band-stop filter**: áp dụng đúng ý tưởng "tìm đỉnh nhọn rồi
  xóa" ở trên — dùng để loại nhiễu tần số cố định trong tín hiệu cảm biến
  (ví dụ nhiễu điện lưới lẫn vào tín hiệu đo dòng/áp).
- **Nén và truyền dữ liệu (MQTT/IoT)**: thay vì gửi toàn bộ dữ liệu thời gian
  thực lên ThingsBoard, có thể gửi các hệ số tần số nổi bật (dominant
  frequencies) — giảm băng thông truyền tải đáng kể với tín hiệu tuần hoàn.
- **Phát hiện lỗi rung động (vibration monitoring)**: một động cơ/quạt bị lỗi cơ
  khí thường phát sinh tần số rung bất thường — Fourier transform giúp phát hiện
  đỉnh tần số lạ này sớm, trước khi hỏng hóc rõ rệt.

## 5. Câu hỏi mở

- [ ] Discrete Fourier Transform (DFT) và FFT (Fast Fourier Transform) khác gì
      về mặt công thức so với Fourier transform liên tục ở trên? (dự kiến note
      ở bài sau khi học tới FFT)
- [ ] Uncertainty Principle (nguyên lý bất định) trong Fourier — vì sao không
      thể vừa có độ phân giải thời gian tốt vừa có độ phân giải tần số tốt cùng
      lúc? Cần đào sâu thêm bằng ví dụ số cụ thể.
- [ ] Cách áp dụng windowing (Hann, Hamming...) trước khi FFT để giảm leakage —
      chưa được đề cập trong bài 3Blue1Brown, cần tìm nguồn khác.
