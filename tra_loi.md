**Màn hình 390 px**

| Thẻ | Bề rộng | Chiều cao |
| --- | --- | --- |
| Thẻ 1 (`<p class="stat-number">126</p>`) | 171 px | 108 px |
| Thẻ 2 (`<p class="stat-number">2</p>`) | 171 px | 108 px |
| Thẻ 3 (`<p class="stat-number">1</p>`) | 357 px | 86 px |

**Màn hình 1280 px**

| Thẻ | Bề rộng | Chiều cao |
| --- | --- | --- |
| Thẻ 1 (`<p class="stat-number">126</p>`) | 405 px | 86 px |
| Thẻ 2 (`<p class="stat-number">2</p>`) | 405 px | 86 px |
| Thẻ 3 (`<p class="stat-number">1</p>`) | 405 px | 86 px |


**Vì sao hai thẻ cùng hàng cao bằng nhau mà không phải đặt `height`?**

Các thẻ cùng hàng cao bằng nhau vì Flexbox mặc định dùng `align-items: stretch`, khiến các thẻ được kéo giãn theo chiều cao của thẻ cao nhất trong hàng.
