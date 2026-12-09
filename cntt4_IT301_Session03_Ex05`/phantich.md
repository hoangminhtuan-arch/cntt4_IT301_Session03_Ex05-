# **Phân tích lỗi: số cách đi trò chơi "Lì xì"**

## **1\. Liệt kê tay; giá trị đúng của cơ sở**

| Số ô | Các cách đi | Số cách |
| ----- | ----- | ----- |
| **2** | **1-1; 2** | **2** |
| **3** | **1-1-1; 1-2; 2-1** | **3** |
| **4** | **1-1-1-1; 1-1-2; 1-2-1; 2-1-1; 2-2** | **5** |

**Cơ sở đúng:**

**`route_count(0) = 1`: Đã ở đích, có 1 cách không di chuyển.**

**`route_count(1) = 1`: Có 1 cách tiến 1 ô.**

**`route_count(cells) = 0` nếu `cells < 0`: Số ô âm không hợp lệ.**

**Trường hợp cơ sở cũ `return cells` sai vì khi `cells = 0` trả về 0 thay vì 1, khi `cells` âm lại trả về số âm.**

## **2\. Ba câu hỏi kiểm tra (mã hiện tại); cells âm**

**Câu 1: Trường hợp cơ sở trả đúng chưa?**

**Chưa đúng. `cells = 0` trả về 0, trong khi kết quả đúng là 1\. Số ô âm cũng trả về giá trị âm thay vì 0\.**

**Câu 2: Cách ghép kết quả bài toán nhỏ hơn có đúng không?**

**Đúng. Công thức `route_count(cells - 1) + route_count(cells - 2)` tính tổng số cách đi khi tiến 1 ô hoặc 2 ô.**

**Câu 3: Mỗi lần gọi có tiến về trường hợp cơ sở không?**

**Có. Mỗi lần gọi, `cells` giảm 1 hoặc 2 nên sẽ tiến về trường hợp cơ sở.**

**Với cells âm: Hàm dừng ngay nhưng trả về chính số âm, kết quả sai.**

## **3\. Cây lời gọi route\_count(5)**

```
route_count(5)
├── route_count(4)
│   ├── route_count(3)
│   │   ├── route_count(2)
│   │   │   ├── route_count(1)
│   │   │   └── route_count(0)
│   │   └── route_count(1)
│   └── route_count(2)
│       ├── route_count(1)
│       └── route_count(0)
└── route_count(3)
    ├── route_count(2)
    │   ├── route_count(1)
    │   └── route_count(0)
    └── route_count(1)
```

**`route_count(3)` xuất hiện 2 lần.**

**`route_count(2)` xuất hiện 3 lần.**

**Nhận xét: Các bài toán con bị tính toán lặp lại nhiều lần, gây lãng phí thời gian.**

## **4\. Số lời gọi đo được**

**Sử dụng biến đếm toàn cục `call_count` để đếm số lần gọi hàm. Đặt lại biến đếm về 0 trước mỗi lần kiểm tra.**

| n | Số lời gọi |
| ----- | ----- |
| **10** | **177** |
| **20** | **21.891** |
| **25** | **242.785** |

**Vì sao bản đồ 40 ô đứng yên:**

**Do hàm đệ quy gọi hai hàm con và tính toán lặp lại các bài toán giống nhau. Số lần gọi tăng theo hàm mũ O(2^n), khiến chương trình mất rất nhiều thời gian khi số ô lớn.**

## **5\. Cách cải thiện đã chọn; số lần tính với 80 ô; Big-O**

**Chọn phương pháp ghi nhớ kết quả bằng `@lru_cache(maxsize=None)` từ thư viện `functools`.**

**Phương pháp này lưu lại kết quả đã tính. Khi gặp lại cùng một giá trị `cells`, chương trình lấy kết quả đã lưu thay vì tính lại.**

**Với bản đồ 80 ô:**

**Có 81 giá trị khác nhau từ 0 đến 80 được tính.**

**Số lần tính thật sự: 81 lần.**

**Độ phức tạp thời gian: O(n).**

**Độ phức tạp bộ nhớ: O(n).**

## **6\. Bộ dữ liệu thử**

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
| ----- | ----- | ----- |
| **`route_count(0)`** | **1** | **1** |
| **`route_count(4)`** | **5** | **5** |
| **`route_count(-1)`** | **0** | **0** |

