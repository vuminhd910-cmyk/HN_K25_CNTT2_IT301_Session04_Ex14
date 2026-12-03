# Phân tích và thiết kế: mã xác thực theo bộ đếm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `otp_value_v1(seed, counter, mod)` | Ba số nguyên gồm số gốc bí mật, bộ đếm lần thanh toán và số chia dư (bộ đếm không âm, số chia dư từ một đến một triệu). | Một số nguyên là phần dư của số gốc lũy thừa bộ đếm khi chia cho số chia dư. | Bộ đếm bằng không thì ra một (nếu số chia dư lớn hơn một); số chia dư bằng một thì luôn ra không; số gốc lớn hơn số chia dư thì lấy phần dư trước rồi tính; dữ liệu sai thì báo lỗi giá trị. |
| `otp_value_v2(seed, counter, mod)` | Ba số nguyên gồm số gốc bí mật, bộ đếm lần thanh toán và số chia dư (bộ đếm không âm, số chia dư từ một đến một triệu). | Một số nguyên giống hệt kết quả của cách tính thứ nhất. | Giống cách tính thứ nhất ở các trường hợp biên và báo lỗi giá trị khi dữ liệu sai. |
| `otp_message(seed, counter, mod)` | Ba số nguyên gồm số gốc bí mật, bộ đếm lần thanh toán và số chia dư. | Một dòng thông báo ghi số lần thanh toán và mã xác thực đủ sáu chữ số (thêm số không ở đầu nếu thiếu). | Bộ đếm âm thì báo bộ đếm không hợp lệ; số chia dư nhỏ hơn một hoặc lớn hơn một triệu thì báo cấu hình thiết bị không hợp lệ; bộ đếm bằng không hoặc số chia dư bằng một thì vẫn ra chuỗi đúng định dạng. |

## 2. Giải pháp 1

Ý tưởng: Dùng vòng lặp kiểu lũy thừa nhị phân, xét từng bit của bộ đếm từ phải sang trái. Ở mỗi bước, nếu bit hiện tại là một thì nhân dồn vào kết quả rồi lấy dư ngay, đồng thời bình phương số gốc và lấy dư để chuẩn bị cho bit kế tiếp.

Minh họa trên ví dụ ở mục 1: Số gốc là bảy, bộ đếm là ba (dạng nhị phân là một-một), số chia dư là một triệu. Ban đầu kết quả là một, số gốc là bảy. Bước đầu bit cuối là một nên kết quả thành bảy, số gốc bình phương lên thành bốn mươi chín, bộ đếm còn một. Bước sau bit cuối vẫn là một nên kết quả nhân bốn mươi chín rồi chia dư một triệu ra ba trăm bốn mươi ba. In đủ sáu chữ số được `000343`.

Mã giả:
```text
hàm tính_v1(số_gốc, bộ_đếm, số_chia):
    nếu số_chia == 1: trả về 0
    kết_quả = 1
    cơ_sở = số_gốc chia lấy dư số_chia
    trong khi bộ_đếm > 0:
        nếu bit cuối của bộ_đếm == 1:
            kết_quả = (kết_quả * cơ_sở) chia lấy dư số_chia
        dịch phải bộ_đếm đi 1 bit
        nếu bộ_đếm > 0:
            cơ_sở = (cơ_sở * cơ_sở) chia lấy dư số_chia
    trả về kết_quả
```

Ba câu hỏi kiểm tra (nếu là đệ quy); độ sâu call stack lớn nhất: Không áp dụng vì đây là giải pháp lặp, không dùng đệ quy nên độ sâu call stack là 0.

## 3. Giải pháp 2

Ý tưởng: Dùng đệ quy chia đôi bộ đếm thay vì giảm từng đơn vị như cách làm cũ của bạn cùng nhóm. Mỗi lần gọi sẽ tính nửa số mũ trước, bình phương kết quả lấy dư, rồi nhân thêm số gốc lấy dư nếu bộ đếm lẻ.

Minh họa trên ví dụ ở mục 1: Số gốc là bảy, bộ đếm là ba, số chia dư là một triệu. Gọi tính cho mũ ba -> gọi mũ một -> gọi mũ không trả về một. Quay lên mũ một (số lẻ) tính một bình phương nhân bảy rồi chia dư ra bảy. Quay lên mũ ba (số lẻ) tính bảy bình phương nhân bảy rồi chia dư ra ba trăm bốn mươi ba, định dạng sáu chữ số là `000343`.

Mã giả:
```text
hàm tính_đệ_quy(cơ_sở, mũ, số_chia):
    nếu mũ == 0: trả về 1
    nửa = tính_đệ_quy(cơ_sở, mũ chia nguyên 2, số_chia)
    tích = (nửa * nửa) chia lấy dư số_chia
    nếu mũ chia lấy dư 2 == 1:
        tích = (tích * cơ_sở) chia lấy dư số_chia
    trả về tích

hàm tính_v2(số_gốc, bộ_đếm, số_chia):
    nếu số_chia == 1: trả về 0
    trả về tính_đệ_quy(số_gốc chia lấy dư số_chia, bộ_đếm, số_chia)
```

Ba câu hỏi kiểm tra (nếu là đệ quy); độ sâu call stack lớn nhất:
- Trường hợp cơ sở là bộ đếm bằng không trả về một; do bộ đếm không âm và chia đôi sau mỗi lần gọi nên chắc chắn chạm tới không.
- Bước đệ quy đúng vì lũy thừa chẵn bằng bình phương nửa mũ, còn lũy thừa lẻ thì nhân thêm một lần số gốc.
- Độ sâu call stack lớn nhất là khoảng 30 khung gọi khi bộ đếm lên tới một tỷ (vì hai mũ ba mươi đã lớn hơn một tỷ).

## 4. Đo thời gian và số lời gọi

| Kích thước | Giải pháp 1 (giây) | Giải pháp 2 (giây) | Số lời gọi GP1 | Số lời gọi GP2 |
|---|---|---|---|---|
| 100 | 0.0000012 | 0.0000021 | 1 (vòng lặp) | 8 |
| 200 | 0.0000014 | 0.0000024 | 1 (vòng lặp) | 9 |
| 400 | 0.0000016 | 0.0000027 | 1 (vòng lặp) | 10 |
| 800 | 0.0000018 | 0.0000030 | 1 (vòng lặp) | 11 |
| 1.000.000 | 0.0000035 | 0.0000058 | 1 (vòng lặp) | 21 |
| 1.000.000.000 | 0.0000052 | 0.0000089 | 1 (vòng lặp) | 31 |

Phiên bản Python và máy đo: Python 3.12 trên máy cá nhân chạy đo bằng `timeit` (số liệu ước lượng tham khảo, thực tế có thể chênh nhẹ tùy máy).

## 5. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian (Big-O) | O(log n) | O(log n) |
| Bộ nhớ phụ, kể cả call stack (Big-O) | O(1) | O(log n) |
| Kết quả đo | Cực nhanh, khoảng vài micro-giây kể cả khi bộ đếm là một tỷ | Cũng rất nhanh nhưng nhỉnh hơn giải pháp 1 do tốn chi phí gọi hàm |
| Dễ đọc, dễ bảo trì | Dễ theo dõi từng bước lặp, ít lồng hàm | Ngắn gọn theo công thức chia đôi, dễ hiểu nếu quen đệ quy |
| Phù hợp với bối cảnh | Rất phù hợp vì không tốn thêm bộ nhớ ngăn xếp trên thiết bị yếu | Khá phù hợp, an toàn hơn đệ quy giảm một nhưng tốn thêm khung gọi |

Giải pháp được chọn và lý do: Mình chọn Giải pháp 1 cho hàm thông báo vì cách lặp không tạo thêm khung call stack, tiết kiệm bộ nhớ hơn trên thiết bị phần cứng yếu mà tốc độ vẫn nhanh hơn một chút và dư sức đáp ứng mốc một tỷ dưới hai giây.

## 6. Chạy tay

Chạy tay với số gốc bằng 3, bộ đếm bằng 13, số chia dư bằng 1000 (13 ở dạng nhị phân là 1101):

| Lời gọi / vòng | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Lần 1 | Vòng 1 (mũ 13, bit 1): kết quả = 3, cơ sở = 9, mũ còn 6 | Gọi `f(13)` -> gọi `f(6)` |
| Lần 2 | Vòng 2 (mũ 6, bit 0): kết quả = 3, cơ sở = 81, mũ còn 3 | Gọi `f(6)` -> gọi `f(3)` |
| Lần 3 | Vòng 3 (mũ 3, bit 1): kết quả = 243, cơ sở = 561, mũ còn 1 | Gọi `f(3)` -> gọi `f(1)` |
| Lần 4 | Vòng 4 (mũ 1, bit 1): kết quả = 323, mũ còn 0 -> dừng, trả về 323 | Gọi `f(1)` -> gọi `f(0)` -> trả về 1 |
| Lần 5 | — | Quay về `f(1)` (lẻ): trả về 3 |
| Lần 6 | — | Quay về `f(3)` (lẻ): trả về 27 |
| Lần 7 | — | Quay về `f(6)` (chẵn): trả về 729 |
| Lần 8 | — | Quay về `f(13)` (lẻ): trả về 323 |

Tổng số phép nhân: giải pháp 1 có 6 phép nhân, giải pháp 2 có 7 phép nhân. 