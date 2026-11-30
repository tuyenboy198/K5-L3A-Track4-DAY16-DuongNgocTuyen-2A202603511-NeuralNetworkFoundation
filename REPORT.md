# Báo cáo Day 16 · Buổi 1 Track 4 (1 trang)

**Họ tên:** Dương Ngọc Tuyên   **Mã số:** 2A202603511   **Seed (in từ set_student):** 576121844 (phiên 351b05ab)

## 0. Kết quả
Accuracy val của bản nộp **92,43%** (lượt `final`, cấu hình J3, `seed_offset = 0`) · Số lần chạy trong `runs.csv`: **58**

## 1. Vì sao bản khởi điểm (thí nghiệm A) học kém?
A đạt **train 53,7% / val 45,1%** (chênh 8,6 điểm): cả hai đều thấp và loss vẫn đang giảm ở epoch 10 (val loss thấp nhất ở epoch cuối), nên A **underfit**. Gradient ổn định (tỉ số lớp đầu/lớp cuối 0,85), không nổ hay biến mất.

| Bằng chứng | Kết quả | Kết luận và điều được loại trừ |
|---|---|---|
| Loss bước 0 (`check_step0`) | 3,75, gần ln 43 = 3,76 | Mô hình bắt đầu từ trạng thái chưa học, loss phù hợp với đoán ngẫu nhiên 43 lớp → **loại trừ** bất thường ở khởi tạo đầu ra hoặc nhãn dữ liệu. |
| Học thuộc 16 ảnh trong 200 bước | A: 3,79 → 2,07, không học thuộc · có chuẩn hoá: 3,90 → 0,018 | Code huấn luyện vẫn hoạt động (học thuộc được khi chuẩn hoá) → **loại trừ** lỗi code; thang đo đầu vào ảnh hưởng rất lớn đến hiệu quả tối ưu của SGD. |
| Thống kê đầu vào (`feature_stats`) | HOG: mean 0,019–0,318, std 0,047–0,205 · màu: mean 0,267–0,390, std 0,186–0,275 | Các feature có độ phân tán khác nhau (nhóm màu có std lớn hơn HOG), nên feature có scale lớn ảnh hưởng nhiều hơn đến gradient → đề xuất chuẩn hoá từng feature bằng mean/std tính trên train. |
| B so với A (chỉ bật `normalize`) | val 45,12% → **88,48%** (+43,4 điểm), train 53,7% → 97,9% | Xác nhận nguyên nhân chính là thang đo đầu vào, không phải code. |

Mean/std chỉ tính trên train vì mô hình chỉ được dùng thông tin của train; tính trên val/test sẽ gây data leakage, khiến kết quả val/test không còn phản ánh khách quan khả năng tổng quát hoá. Ta tính trên train rồi dùng chính các giá trị đó cho train, val và test.

## 2. Bảng thí nghiệm (mỗi lần chỉ đổi một thứ)
| Mã | Lượt tham chiếu | Tham số thay đổi | Dự đoán val (%) | Kết quả val (%) | Hiện tượng (`diagnose` · gap = train − val) | Vì sao |
|---|---|---|---|---|---|---|
| A | Khởi điểm | — | 88 (lần đầu) | 45,12 | underfit · gap 8,6 | Đầu vào chưa chuẩn hoá làm SGD (lr 0,01, không momentum) tối ưu rất chậm (mục 1) |
| B | A | normalize False → True | 65 | 88,48 | ổn · gap 9,4 | Như dự đoán: SGD tối ưu tốt hơn trên input đã chuẩn hoá |
| C | B | momentum 0 → 0,9 | 90 | 91,24 | ổn · gap 8,8 | Như dự đoán: momentum tích lũy hướng gradient, hội tụ hiệu quả hơn |
| C2 | B | momentum 0 → 0,5 | 90 | 90,78 | ổn · gap 8,6 | Như dự đoán: momentum giúp hội tụ hiệu quả hơn, nhưng cải thiện ít hơn 0,9 |
| C4 | B | momentum 0 → 0,99 | 88 | 85,22 | overfit · gap 12,9 | Như dự đoán: momentum quá cao khiến tối ưu dao động |
| D1 | C | lr 0,01 → 1e-4 | 60 / 55 | 51,60 | underfit · gap 8,5 | Như dự đoán: bước cập nhật quá nhỏ nên học chậm |
| D2 | C | lr 0,01 → 1e-3 | 85 / 85 | 88,40 | ổn · gap 9,3 | Như dự đoán: tốt hơn D1 vì lr lớn hơn, vẫn thấp hơn lr 0,01 |
| D4 | C | lr 0,01 → 0,1 | 80 / 85 | 87,11 | overfit · gap 9,7 | Như dự đoán: bước cập nhật lớn làm tối ưu kém ổn định |
| D5 | C | lr 0,01 → 0,5 | 30 / 30 | 32,25 | phân kỳ · gap −0,2 · gradient nổ (lớn nhất 3,8·10¹⁸) | Như dự đoán: bước cập nhật quá lớn nên không hội tụ, loss tăng |
| E2 | C | optimizer sgd → adam (giữ lr 0,01) | 90 / 90 | 89,04 | overfit · gap 10,1 | Như dự đoán: lr 0,01 chưa phù hợp với Adam |
| E3 | C | optimizer sgd → adamw (giữ lr 0,01) | 90 / 90 | 89,04 | overfit · gap 10,1 | Xem giải thích (1) bên dưới |
| E4 | C | optimizer sgd → rmsprop (giữ lr 0,01) | 85 | 85,48 | overfit · gap 13,8 · gradient nổ (lớn nhất 156) | Như dự đoán: RMSprop điều chỉnh bước theo trung bình bình phương gradient nên cho kết quả khác (kém hơn ở lr 0,01) |
| F1 | C | batch_size 128 → 16 | 88 | 91,11 | ổn · gap 8,9 | Như dự đoán: cập nhật thường xuyên hơn nhưng gradient dao động nhiều hơn; val gần như không đổi |
| F3 | C | batch_size 128 → 1024 | 85 | 89,04 | ổn · gap 9,3 | Như dự đoán: ít lần cập nhật mỗi epoch hơn nên hội tụ chậm hơn |
| F-lr1 | F2 (= C, batch 128) | lr 0,01 → 0,005 | 90 | 90,96 | ổn · gap 9,0 | Như dự đoán: vẫn ổn định nhưng hội tụ chậm hơn |
| F-lr3 | F2 (= C, batch 128) | lr 0,01 → 0,02 | 90 | 91,52 | ổn · gap 8,5 | Như dự đoán: hội tụ nhanh hơn, gradient vẫn ổn định |
| G1 | C | hidden (128,) → (64,) | 85 | 90,98 | ổn · gap 9,0 | Xem giải thích (2) bên dưới |
| G2 | C | hidden (128,) → (512, 256) | 92 | 91,40 | ổn · gap 8,6 | Năng lực biểu diễn lớn hơn nhưng chỉ tăng 0,16 điểm |
| G3 | C | hidden (128,) → (1024, 512, 256) | 92 | 90,21 | ổn · gap 9,8 | Như dự đoán: mạng lớn hơn làm tăng nguy cơ overfitting |
| H1 | G2 | epochs 10 → 5 | 88 | 90,85 | ổn · gap 9,1 | Như dự đoán: chưa đủ thời gian huấn luyện |
| H3 | G2 | epochs 10 → 20 | 92 | 91,21 | ổn · gap 8,8 | Xem giải thích (3) bên dưới |
| M_relu | C | hidden (128,) → (256,)×6 | 90 | 80,54 | overfit · gap 17,8 | Xem giải thích (4) bên dưới |
| M_sigmoid | M_relu | activation relu → sigmoid | 30 | 4,65 | không học được · gap 1,0 · gradient biến mất (tỉ số 6,1·10⁻⁵) | Đạo hàm sigmoid ≤ 0,25 nhân qua 6 lớp nên gradient lớp đầu suy giảm theo cấp số nhân, gần như không học (Trả lời M) |
| M_tanh | M_relu | activation relu → tanh | 80 | 85,68 | overfit · gap 14,3 | Như dự đoán: tanh giữ gradient tốt hơn sigmoid nhờ đạo hàm lớn quanh 0 |
| M_sigmoid_1 | M_sigmoid | hidden (256,)×6 → (256,) | 88 | 91,03 | ổn · gap 8,3 | Mạng nông: gradient chỉ qua ít lớp nên không bị suy giảm tích lũy (Trả lời M) |
| I1 | F-lr3 | dropout 0 → 0,2 | 92 | 92,04 | ổn · gap 8,0 | Như dự đoán: dropout giảm overfitting |
| I2 | F-lr3 | dropout 0 → 0,4 | 90 | 92,33 | ổn · gap 7,7 | Như dự đoán: regularization mạnh hơn giảm overfitting; không bị học chưa đủ |
| I3 | F-lr3 | dropout 0 → 0,5 | 88 | 92,09 | ổn · gap 7,9 | Không underfit như lo ngại (train vẫn 100%) |
| J1 | I2 | weight_decay 0 → 1e-4 | 93 | 92,12 | ổn · gap 7,9 | Thay đổi nằm trong mức nhiễu seed (−0,21) |
| J2 | I2 | weight_decay 0 → 5e-4 | 92 | 92,33 | ổn · gap 7,7 | Không đổi so với I2 |
| J3 | I2 | weight_decay 0 → 1e-3 | 91 | 92,43 | ổn · gap 7,6 | Như dự đoán: regularization mạnh hơn thu hẹp khoảng cách train–val |
| K1 | J3 | scheduler None → cosine | 93 | 92,25 | ổn · gap 7,8 | Xem giải thích (5) bên dưới |
| K2 | J3 | scheduler None → onecycle | 93 | 92,02 | ổn · gap 8,0 | Xem giải thích (5) bên dưới |
| L1 | J3 | input_noise 0 → 0,01 | 93 | 91,78 | ổn · gap 8,2 | Xem giải thích (6) bên dưới |
| L2 | J3 | input_noise 0 → 0,05 | 92 | 91,71 | ổn · gap 8,3 | Xem giải thích (6) bên dưới |
| L3 | J3 | input_noise 0 → 0,1 | 91 | 91,50 | ổn · gap 8,5 | Như dự đoán: nhiễu quá mạnh khiến khó học các đặc trưng quan trọng |
| X1 | J3 | label_smoothing 0 → 0,05 | 93 | 91,60 | ổn · gap 8,4 | Xem giải thích (7) bên dưới |
| final | J3 | chạy lại J3, seed_offset = 0 | 92,43 | 92,43 | ổn · gap 7,6 | Seed cố định, cùng cấu hình nên trùng J3 (tái lập) |

*Ghi chú quy trình.* `runs.csv` có 58 dòng. Một số dòng là chạy lại cấu hình làm mốc trong từng nhóm (C1 = B; C3, D3, E1, F2, F-lr2 = C; H2 = G2), và bộ D1–D5, E1–E3 được chạy hai lần; kết quả luôn trùng vì seed cố định, nên bảng chỉ giữ một dòng (cột dự đoán ghi cả hai lần đoán). A có 6 dòng cùng cấu hình (đều 45,12%); dự đoán đầu tiên, trước khi biết kết quả, là 88%. Theo ô 🔮: sai lệch trung bình −1,1 điểm (tôi thường đoán cao hơn thực tế), bất ngờ nhất là A (đoán 88%, ra 45,1%).

**Giải thích các kết quả cần bàn thêm:**
1. **E3 (AdamW so với Adam):** cấu hình C có `weight_decay = 0`, nên AdamW không thực hiện thêm tác động giảm trọng số; với cùng learning rate và các tham số khác, kết quả trùng Adam (89,04%, gap 10,1).
2. **G1 (giảm còn 64 nơ-ron):** mạng 64 nơ-ron vẫn đủ năng lực biểu diễn các đặc trưng của bài toán, nên val chỉ giảm 0,26 điểm so với mạng 128 nơ-ron; mô hình nhỏ hơn nhưng chưa làm giảm đáng kể khả năng tổng quát hoá.
3. **H3 (tăng lên 20 epoch):** train đã đạt 100% từ epoch 5, nên huấn luyện thêm không giúp mô hình học tốt hơn trên dữ liệu mới mà có thể làm tăng overfitting; val giảm nhẹ từ 91,40% xuống 91,21%.
4. **M_relu (ReLU 6 lớp):** gradient không biến mất (tỉ số 1,44), nhưng mạng sâu khó tối ưu hơn: epoch 1 train chỉ 5,9% (gần mức đoán bừa), trong khi C đạt 96,7% ngay epoch 1; train còn dao động (epoch 7 tụt từ 94,1% xuống 92,9%) và sau 10 epoch mới đạt 98,4%. Mạng cũng tổng quát hoá kém hơn: ở cùng mức train khoảng 99%, val của M_relu chỉ 81,4% so với 89,4% của C, với 804 139 tham số (gấp khoảng 3,4 lần C) mà không có dropout hay weight decay. Vì vậy vấn đề là khó tối ưu và tổng quát hoá kém, không phải gradient biến mất.
5. **K1, K2 (scheduler):** cosine và onecycle đều cho val thấp hơn J3; chênh lệch chỉ 0,18–0,41 điểm, cùng bậc với mức dao động 0,26 điểm giữa các seed, nên chưa có bằng chứng rằng hai scheduler cải thiện hiệu suất trong cấu hình và số epoch này.
6. **L1, L2 (input noise):** nhiễu được cộng sau khi chuẩn hoá (mỗi đặc trưng có std xấp xỉ 1), nên σ = 0,01 chỉ bằng khoảng 1% thang đo và khó làm sai lệch đáng kể đặc trưng. Mức giảm 0,65–0,72 điểm cùng cỡ với dao động val giữa các epoch của chính J3 (91,9–92,4%) và chênh lệch giữa ba seed (0,26 điểm); ngoài ra, nhiễu dùng chung nguồn ngẫu nhiên với dropout nên mặt nạ dropout cũng thay đổi, khiến một phần chênh lệch có thể chỉ là biến động ngẫu nhiên giữa các lần chạy. Điều chắc chắn hơn: cả ba mức nhiễu đều không vượt J3 và gap tăng (7,6 → 8,2–8,5), nên khi đã có dropout 0,4 và weight decay, nhiễu đầu vào chưa cho thấy lợi ích trong cấu hình này.
7. **X1 (label smoothing):** label smoothing làm phân phối nhãn mục tiêu bớt tuyệt đối, giúp giảm tự tin quá mức nhưng cũng làm tín hiệu phân biệt giữa các lớp yếu đi; với cấu hình đã có dropout và weight decay, mức 0,05 không cải thiện tổng quát hoá và làm val giảm 0,83 điểm.

### 2b. Ba hình đã chọn để trình chiếu
1. **Underfit: A** (`L.viz.report(rA)`). Train 53,7% / val 45,1%, cả hai thấp, loss vẫn giảm ở epoch 10. Vì đầu vào chưa chuẩn hoá nên SGD tối ưu rất chậm. Sửa: chuẩn hoá đầu vào (B: 88,48%).
2. **Phân kỳ, gradient nổ: D5, lr 0,5** (`L.viz.diagnose(rD5)`). Val 32,25%, gradient lớn nhất 3,8·10¹⁸. Vì bước cập nhật quá lớn nên loss không hội tụ. Sửa: giảm lr (0,1 → 87,11%; 0,02 → 91,52%).
3. **Gradient biến mất: M_sigmoid** (`L.viz.gradients(rM_sigmoid)`). Tỉ số gradient lớp đầu/lớp cuối 6,12·10⁻⁵, val 4,65%, gần mức "luôn đoán lớp đông nhất" 5,4%. Vì đạo hàm sigmoid tối đa 0,25 nên nhân qua 6 lớp, gradient lớp đầu gần như bằng 0. Sửa: ReLU, khởi tạo Xavier, BatchNorm, residual connection, hoặc mạng nông (sigmoid 1 lớp: 91,03%).

## 3. Cấu hình cuối
**J3 (= `final`):** MLP 1 lớp ẩn 128 nơ-ron, ReLU · SGD, lr 0,02, momentum 0,9 · batch 128 · 10 epoch · dropout 0,4 · weight_decay 1e-3 · chuẩn hoá đầu vào · 237 611 tham số. Lý do chọn: val cao nhất trong 58 lượt chạy.

| Thành phần | Bằng chứng (val %) |
|---|---|
| Chuẩn hoá | A 45,12 → B 88,48 |
| Momentum 0,9 | B 88,48 → C 91,24 (0,5: 90,78 · 0,99: 85,22) |
| lr 0,02 | C 91,24 → F-lr3 91,52 (1e-4: 51,60 · 1e-3: 88,40 · 0,1: 87,11 · 0,5: phân kỳ) |
| Dropout 0,4 | F-lr3 91,52 → I2 92,33 (0,2: 92,04 · 0,5: 92,09); gap 8,5 → 7,7 |
| Weight decay 1e-3 | I2 92,33 → J3 92,43 (1e-4: 92,12 · 5e-4: 92,33); gap 7,7 → 7,6 |
| Giữ SGD, batch 128, 1 lớp 128 | Adam/AdamW 89,04 · RMSProp 85,48 (lr 0,01) · batch 16: 91,11 · 1024: 89,04 · (512, 256): 91,40 · (1024, 512, 256): 90,21 |
| Không thêm K, L | cosine 92,25 · onecycle 92,02 · input_noise 0,01–0,1: 91,78–91,50 · label_smoothing 0,05: 91,60 |

**3 lần tốt nhất:** J3 92,43 · I2 92,33 · J2 92,33. **3 lần tệ nhất:** M_sigmoid 4,65 (gradient biến mất) · D5 32,25 (phân kỳ) · A 45,12 (underfit).

**Theo lớp** (macro-F1 89,98% so với accuracy 92,43%): lớp yếu nhất là Roundabout mandatory (40), recall 0,10, F1 0,18 (đúng 3/30 ảnh val). Lỗi rải sang nhiều lớp (15 ảnh thành biển tròn viền đỏ: No passing >3.5t, Speed limit 30/120; 6 ảnh thành Go straight or right), nên không phải trường hợp hai biển giống nhau. Nguyên nhân (giả thuyết): train chỉ có 210 ảnh, khoảng 7 biển thật, nên ít đa dạng; biển trong val có một mảng đỏ ở mép trên, có thể khiến các ô hàng trên của lưới màu 4×4 ghi nhận màu đỏ và làm mô hình thiên về biển viền đỏ. Ảnh val khá rõ nên lỗi không chủ yếu do ảnh xấu. Biển STOP: precision 0,98, recall 1,00.

## 4. Điều tôi KHÔNG chắc
- **Nhiễu theo seed:** chạy J3 với 3 seed (`seed_offset` 0, 1, 2) cho val 92,17–92,43%, chênh 0,26 điểm; seed của bài nộp (offset 0) là lần cao nhất trong ba. Các lượt dẫn đầu (J3, I2, J2, K1) cách nhau tối đa 0,18 điểm, nhỏ hơn mức dao động này, nên chưa chắc J3 thật sự tốt hơn các lượt kia.
- **Giới hạn của val:** val lớp 40 chỉ có 1 biển thật được chụp thành 30 ảnh, nên recall 0,10 phản ánh khả năng nhận diện biển cụ thể đó, chưa đại diện cho mọi biển Roundabout mandatory; trên test có nhiều biển vòng xuyến khác, kết quả có thể khác. Giả thuyết "mảng đỏ" mới là quan sát, chưa được kiểm chứng.
- **Điều chưa thử:** chưa dò lr riêng cho Adam/AdamW/RMSProp (E chỉ so ở lr 0,01); chưa kết hợp mạng rộng hơn với dropout và weight decay.

## 5. Nếu có thêm 30 phút, tôi sẽ thử gì và dự đoán kết quả
Tôi sẽ thử mạng rộng hơn `(512, 256)`, giữ nguyên dropout 0,4 và weight decay 1e-3 của J3 (chỉ đổi kiến trúc so với J3). Lý do: G2 cho thấy mạng `(512, 256)` đạt 91,40% khi chưa kết hợp regularization, còn J3 đạt 92,43% với mạng `(128,)` có dropout và weight decay; tôi muốn kiểm tra liệu dropout và weight decay có giúp mạng lớn tận dụng năng lực biểu diễn bổ sung và tổng quát hoá tốt hơn hay không. Dự đoán val khoảng **92,5%** (dự đoán trước thực nghiệm, chưa chạy).
