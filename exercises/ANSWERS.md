# Bài làm Ngày 27 · FinOps

Họ tên: Đặng Đức Cường
Mã sinh viên: 2A202603680

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Per call, B (Haiku) rẻ hơn A (Sonnet) **20 lần** ($0.0005 so với $0.0100). Per resolved ticket, B lại đắt hơn khoảng **3.9 lần** ($0.6486 so với $0.1652). Term chiếm phần lớn cost của B là **escalation sang người**: 30 ticket × $1.50 = $45 trên tổng $45.40, tức khoảng 99%.
2. Gọi chi phí escalation là h. Tổng cost của A là 3.2 + 8h (92 ticket resolved), của B là 0.4 + 30h (70 ticket resolved). Giải (3.2 + 8h)/92 = (0.4 + 30h)/70 được **h ≈ $0.085/ticket**. Chỉ khi một lần escalate rẻ hơn mức này thì B mới có lợi hơn A.
3. "Requests served" và "per token" chỉ đo chi phí của hoạt động, không đo kết quả. Một request trả lời sai vẫn được tính là đã phục vụ, và model rẻ có thể cần nhiều call hơn (4 so với 3) mà vẫn giải quyết ít ticket hơn. Phần chi phí lớn nhất (người xử lý lại) không xuất hiện trong hai chỉ số đó, nên dashboard có thể đẹp lên trong khi tổng chi phí tăng.

## Bài 2 · Visibility & attribution

1. Theo report (chỉ prod), **acme** tốn nhất: $0.1320 (40.8%), tiếp theo là lawfirm $0.1160 (35.8%). Tuy nhiên `(untagged)` còn $0.0270 (8.3%), lớn hơn khoảng cách $0.0160 giữa acme và lawfirm. Nếu khoản đó thuộc về lawfirm thì lawfirm mới là tenant đứng đầu, nên câu trả lời hiện tại chưa chắc chắn. Ngoài ra, 5.8% spend prod thiếu tag bắt buộc (`user_id`, `feature`, `model`). Con số này khác 8.3% vì `tenant` không nằm trong 3 tag bắt buộc.
2. Cấp mỗi tenant/ứng dụng một API key riêng ở gateway, và gateway tự điền `tenant`, `feature` mặc định từ metadata của key. Job hệ thống dùng `user_id` là service account. Request vẫn thiếu tag sau khi điền mặc định thì chạy ở chế độ cảnh báo trong một thời gian để sửa client, sau đó mới từ chối. Cách này không chặn nhầm request hợp lệ và đưa `untagged_share` về 0. Nên thêm `tenant` vào danh sách bắt buộc để showback theo tenant cũng đủ.
3. Bắt đầu bằng **showback**, vì tag còn thiếu nên số liệu chưa đủ tin cậy để xuất hoá đơn. Rủi ro: tenant không phải trả tiền nên ít có động lực tối ưu, chi phí có thể tiếp tục tăng. Chỉ chuyển sang chargeback khi phần untagged gần bằng 0 và các tenant đã đối chiếu số liệu.

## Bài 3 · Routing & cascade theo Pareto

1. Với gate 90%, ngưỡng được chọn là **0.6**: resolution 90.5%, escalate 17.4%, $0.00199/resolved. So với gọi thẳng Sonnet ($0.00819, resolution 98.3%), tiết kiệm khoảng **75.6%**. Đổi lại, resolution thấp hơn 7.8 điểm phần trăm và chỉ cách gate 0.5 điểm.
2. Với `human_cost_usd=1.5`, ngưỡng tối ưu tăng từ 0.6 lên **1.0** (escalate 100%): $0.03454/resolved, trong khi ngưỡng 0.6 lên tới $0.15945. Lý do: mỗi ticket sai tốn $1.50, lớn hơn rất nhiều so với một lần gọi Sonnet (vài phần nghìn USD), nên resolution rate quyết định cost. Ngay cả ngưỡng 1.0 vẫn đắt hơn gọi thẳng Sonnet ($0.03413) khoảng 1.2%, vì trả thêm một lần Haiku không dùng đến. Với giả định này thì không nên cascade.
3. Với `human_cost_usd=0`, **ngưỡng 1.0** đắt hơn gọi thẳng Sonnet: $0.00860 so với $0.00819/resolved. Mỗi ticket bị escalate trả cả Haiku lẫn Sonnet. Haiku có giá bằng 1/20 Sonnet, nên cascade chỉ rẻ hơn về tổng cost khi tỉ lệ escalate dưới khoảng 95%. Ở ngưỡng 1.0 tỉ lệ này là 100%.
4. Trước khi đưa vào production cần kiểm: (a) tập eval lấy từ ticket thật, đủ lớn và gắn nhãn đúng; (b) confidence của Haiku có được hiệu chỉnh không, nhất là các câu sai mà tự tin cao; (c) chọn ngưỡng trên một tập và kiểm lại trên tập held-out, kèm khoảng tin cậy vì 90.5% sát gate 90%; (d) resolution theo từng loại ticket và tenant, không chỉ trung bình; (e) latency của ticket phải gọi hai lần; (f) chi phí thật khi trả lời sai; (g) theo dõi drift và chạy canary/A-B trước khi bật toàn bộ.

## Bài 4 · Prompt caching

1. Hit rate hoà vốn là **20.8%** với TTL 5 phút và **51.3%** với TTL 1 giờ (Sonnet 5.5). Trả thêm cho TTL 1 giờ khi khoảng cách giữa các request dùng chung prefix thường dài hơn 5 phút nhưng ngắn hơn 1 giờ (traffic thưa hoặc theo đợt), sao cho TTL 1 giờ nâng được hit rate đủ để bù giá ghi 2× thay vì 1.25×. Nếu request đến dày hơn 5 phút một lần thì TTL 5 phút là đủ.
2. Prefix cache khớp từ đầu prompt. Order ID khác nhau ở mỗi đơn, nên đặt nó lên đầu làm toàn bộ phần system, policy và tools phía sau không còn khớp. Mỗi đơn mới đều là miss và phải ghi cache với write premium, chỉ hit khi đúng order ID đó lặp lại. Mô phỏng 10 request cho 2 hit (20%, dưới mức hoà vốn 20.8%), so với 9 hit khi đặt prefix ổn định trước. Trong production, order ID hiếm khi lặp nên hit rate gần 0.
3. Sau khi cache (hit 80%), output tốn $0.0050 trên $0.01004, tức khoảng **50%** cost của request. Đòn bẩy tiếp theo là giảm output: yêu cầu trả lời ngắn gọn, đặt `max_tokens`, dùng output có cấu trúc, giảm reasoning khi không cần, và route câu đơn giản sang model rẻ hơn.
4. (tuỳ chọn) Đo bằng llama.cpp b13171 (bản CPU, Ryzen 5 5600H, 6 luồng), model SmolLM2-360M-Instruct Q4_K_M, prompt khoảng 6,057 token (system, policy, tools thu nhỏ cho vừa context 8,192), 10 mã đơn giống `caching.py`, chạy 2 lượt mỗi layout và đảo thứ tự giữa hai lượt. Số liệu dưới đây bỏ request đầu (cache trống):

   | Layout | Token đọc từ cache | Token phải xử lý (trung vị) | TTFT trung vị | TTFT trung bình |
   |---|---:|---:|---:|---:|
   | Prefix ổn định trước | 99.2% | 46 | 0.90 s | 0.91 s |
   | Order ID lên đầu | 22.3% | 6,049 | 26.8 s | 22.5 s |

   TTFT trung vị chênh khoảng **30 lần**. Ở layout order ID lên đầu, chỉ khi mã đơn lặp lại (A1, B2) mới hit (TTFT 0.11–0.17 s); các mã mới phải xử lý lại gần như toàn bộ prompt (24–34 s). Kết quả khớp với mô phỏng (9/10 so với 2/10 hit). Số giây tuyệt đối chỉ đúng cho máy và model này, và llama.cpp không tính tiền nên không đo được write premium.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng 0.85 có 8 hit, trong đó 7 false hit, **false-hit rate 88%** (7/8). Hậu quả: khách nhận trạng thái đơn hàng, số tiền hoàn hoặc mã giảm giá của trường hợp khác. Điều này gây sai thông tin, mất niềm tin, có thể lộ dữ liệu cá nhân của người khác (ví dụ tra theo số điện thoại) và phát sinh thêm ticket khiếu nại.
2. Ở 0.95 không còn false hit nhưng cũng **không còn hit nào**, tức cache vô dụng. Ở 0.90 vẫn còn 6 false trên 7 hit. Nguyên nhân là near-miss (chỉ khác vài chữ số, điểm 0.83–0.93, đa số từ 0.89 trở lên) có điểm cao hơn hầu hết paraphrase, nên không ngưỡng nào tách được hai nhóm.
3. Entity guard chỉ so các từ có chữ số, nên bỏ sót: phủ định ("có" và "không"), ngày hoặc số viết bằng chữ ("thứ hai" và "thứ ba"), tên sản phẩm, màu, size bằng chữ, tên địa điểm (nội thành và ngoại thành), và hành động khác nhau trên cùng một đơn (huỷ đơn và đổi địa chỉ). Guard cũng không xử lý dữ liệu thay đổi theo thời gian hay theo người hỏi. Ở 0.85, có guard thì còn 1 hit và 0 false: an toàn hơn nhưng hit rate rất thấp.
4. (tuỳ chọn) Đo bằng `gemini-embedding-001`: paraphrase tăng điểm (trung bình 0.963, thấp nhất 0.930), nhưng near-miss cũng rất cao (trung bình 0.908, từ 0.860 đến 0.950). Ở ngưỡng 0.85, bẫy **vẫn nặng**: cả 8/8 near-miss đều bị hit (so với 7 khi dùng trigram). False-hit rate giảm từ 88% xuống 50% chỉ vì cả 8 paraphrase cũng hit. Ở ngưỡng cao bẫy **nhẹ đi**: 0.95 cho 5 true hit và 0 false hit. Tuy vậy biên quá mỏng (near-miss cao nhất gần sát 0.95) và hai nhóm vẫn chồng lấn (0.930–0.950), nên không nên chỉ dựa vào ngưỡng. Thêm entity guard ở 0.85–0.90 giữ đủ 8/8 true hit và 0 false hit trên tập 16 cặp này.

## Bài 6 · Log sampling

1. Volume giảm **5.9 lần** (50,000 xuống 8,538 log), giữ đủ 98/98 log ERROR; cost log giảm từ $2.10 xuống $0.36 cho mỗi 1M log. Thấp hơn mức 10–100× vì 567 trong 5,000 trace (11.3%) bị giữ 100% do có ERROR/WARN, chạy chậm hoặc cost cao. Riêng phần này đã giới hạn mức giảm dưới khoảng 9 lần. Hệ thống ít lỗi và ít outlier hơn, hoặc tỉ lệ giữ INFO thấp hơn, thì giảm được nhiều hơn.
2. Dùng chung `bucket(trace_id)` thì một trace được giữ hoặc bỏ nhất quán theo từng level, và trace nằm trong 1% có đủ cả INFO lẫn DEBUG. Tung đồng xu cho từng log sẽ tạo ra các trace bị thủng bước, không dựng lại được agent loop.
3. Head sampling quyết định ngay khi trace bắt đầu, lúc chưa biết latency, cost hay lỗi. Nó sẽ bỏ phần lớn trace chậm hơn 10s, trace cost trên $1 (loop chạy quá đà) và trace lỗi ở bước cuối, đúng những trace cần điều tra nhất. Đổi lại, tail sampling phải buffer cả trace trước khi quyết định.
4. Giữ nguyên các luật 100%, thêm một mẫu nhỏ trace bình thường được giữ **trọn vẹn** (ví dụ 1%), phân tầng theo feature hoặc tenant. Có thể bật tăng tỉ lệ tạm thời khi đang debug rồi tự hết hạn. Bù ngân sách bằng cách giảm tỉ lệ INFO lẻ, đẩy log thô sang storage rẻ không index, và chỉ index phần cần tìm kiếm. Số liệu tổng hợp nên lấy từ metrics thay vì từ log.

## Bài 7 · Cut-validation gate

1. Rẻ nhất là **100% Haiku** (giảm 94%), nhưng bị loại vì eval score 0.818 thấp hơn mức tối thiểu 0.90 và giảm 0.102 so với baseline, vượt mức cho phép 0.02. Ứng viên duy nhất PASS là cascade ngưỡng 0.6 (giảm 76%, eval 0.905).
2. Giữ tối thiểu **một replica ấm** ban đêm (scale-to-one thay vì scale-to-zero), hoặc trong lúc cold start thì chuyển request sang API, kết hợp pre-warm theo lịch trước giờ cao điểm. Hiện p95 TTFT là 8900 ms so với SLO 800 ms. Để qua gate, số request dính cold start phải dưới khoảng 5%. Cách này giảm bớt khoản tiết kiệm 17%, nên phải đo lại và chạy gate lần nữa.
3. Mục đích của một lần cắt là giảm cost per resolved ticket. Ứng viên order ID lên đầu làm cost **tăng 11%** (trả write premium mà gần như không hit) dù eval và latency không đổi. Nếu gate chỉ kiểm chất lượng thì thay đổi này được ship và hoá đơn tăng mà không ai biết.
4. Gắn vào **CI**: chạy bắt buộc trên mọi PR đổi cấu hình router, model, prompt hoặc hạ tầng serving, và chạy lại trước bước rollout; exit code 1 thì chặn merge/deploy. Sau rollout vẫn chạy canary và có rollback. Override chỉ dành cho một số người được chỉ định (owner kỹ thuật cùng owner sản phẩm), phải ghi rõ lý do, có thời hạn và được lưu log. Người đề xuất thay đổi không tự override.
