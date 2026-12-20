# N3 – Giải thích bộ chọn CSS

| Bộ chọn | Số phần tử khớp | Vì sao giới hạn phạm vi |
| --- | ---: | --- |
| `h1, h2` | 4 (1 `h1`, 3 `h2`) | Bộ chọn rộng hơn như `body` sẽ làm các đoạn văn và nội dung danh sách kế thừa phông và màu dành riêng cho tiêu đề. |
| `.schedule > li` | 4 | Bộ chọn `.schedule li` cũng khớp với bốn mục cấp hai nên sẽ áp dụng kiểu của mốc giờ cho cả các trận. |
| `.schedule > li > ul > li` | 4 | Bộ chọn `.schedule li` cũng khớp với các mốc giờ nên sẽ áp dụng kiểu chữ thường của các trận cho cả mục cấp một. |
