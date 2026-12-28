# Tra loi

## 1. Quy tac flex-basis va ngan Styles

Truoc khi viet lai:

- 390 px: co 3 quy tac `flex-basis` phu hop trong CSS (23%, 48%, 100%; 100% la gia tri sau cung).
- 1280 px: co 1 quy tac `flex-basis` phu hop (23%).

Sau khi viet lai uu tien dien thoai truoc:

- 390 px: co 1 quy tac `flex-basis` phu hop (100% trong quy tac goc).
- 1280 px: co 3 quy tac `flex-basis` phu hop (100%, 48%, 23%; 23% la gia tri sau cung).

## 2. Kich thuoc phan dau va the cay

| Bề rộng | Chiều cao phần đầu trước | Chiều cao phần đầu sau | Bề rộng thẻ trước | Bề rộng thẻ sau |
|---|---:|---:|---:|---:|
| 390 px | 112 px | 112 px | 358 px | 358 px |
| 768 px | 70.4 px | 70.4 px | 353.3 px | 353.3 px |
| 1024 px | 70.4 px | 70.4 px | 228.2 px | 228.2 px |
| 1280 px | 70.4 px | 70.4 px | 287 px | 287 px |

Đã chuyển header và danh sách cây sang quy tắc gốc dành cho điện thoại, sau đó dùng duy nhất hai media query `min-width: 768px` và `min-width: 1024px`.
