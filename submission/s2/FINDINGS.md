# S2 · Findings

Nguồn số: [matrix.json](../../results/s2/matrix.json) · [scale_w1_processes.json](../../results/s2/scale_w1_processes.json) · [autoscale_cpu_sim.json](../../results/s2/autoscale_cpu_sim.json) · [autoscale_queue_sim.json](../../results/s2/autoscale_queue_sim.json)

## 1. Dự đoán so với số đo (8 worker, speed-up so với tuần tự)

| Việc | Cách chạy | Dự đoán | Đo được |
|---|---|---:|---:|
| w1 | threads | 3 | 0.83 |
| w1 | processes | 3 | 1.67 |
| w1 | async | 2 | 0.63 |
| w2 | threads | 2 | 4.67 |
| w2 | processes | 6 | 1.91 |
| w2 | async | 3 | 1.00 |
| w3 | threads | 2 | 7.96 |
| w3 | processes | 3 | 3.31 |
| w3 | async | 1 | 7.30 |

### Giải thích các ô đoán sai

**w1:**

*Python thuần (Multithreading).* Threads chỉ đạt speedup 0.83 vì CPython sử dụng GIL (Global Interpreter Lock), cơ chế chỉ cho phép một thread thực thi Python bytecode tại một thời điểm trong cùng một process. Do đó, mặc dù có 8 thread nhưng chúng không thể thực hiện tính toán CPU-bound song song thực sự mà phải luân phiên sử dụng GIL. Việc chuyển đổi giữa các thread, tranh chấp GIL và quản lý luồng tạo thêm overhead khiến chương trình thậm chí chậm hơn chạy tuần tự. Đối với coroutine, nếu hàm tính toán không có await thực sự thì event loop không thể chuyển sang coroutine khác trong lúc hàm đang chạy, vì vậy tại một thời điểm chỉ có một coroutine thực hiện công việc trên event loop đó.

*Multiprocessing – 8 workers.* Processes đạt speedup 1.67 vì mỗi process có GIL riêng, cho phép thực hiện tính toán song song trên nhiều CPU core. Tuy nhiên, tốc độ không đạt 8 lần vì sử dụng phương thức spawn phải khởi tạo Python Interpreter mới cho từng process, nạp thư viện, tạo không gian bộ nhớ riêng và thiết lập giao tiếp giữa các process. Ngoài ra, 16 tác vụ phải được phân chia cho 8 worker, mỗi worker xử lý khoảng 2 tác vụ, đồng thời phát sinh chi phí truyền dữ liệu, serialization (pickle), IPC và thu thập kết quả. Nếu thời gian tính toán của mỗi tác vụ không đủ lớn để bù lại các chi phí này thì hiệu quả song song sẽ giảm đáng kể. Vì vậy, Multiprocessing nhanh hơn Threading nhưng chỉ đạt speedup 1.67 thay vì 8 lần như kỳ vọng lý tưởng.

**w2:**

*Threads – speedup 4.67.* Threads đạt speedup 4.67 cho thấy thư viện C sử dụng để tính SHA256 có khả năng giải phóng GIL trong quá trình tính toán với dữ liệu đủ lớn. Khi GIL được giải phóng, các thread khác có thể tiếp tục thực thi đồng thời, tận dụng nhiều CPU core để tính toán song song. Điều này chứng minh GIL không phải lúc nào cũng ngăn cản Multithreading, đặc biệt khi chương trình sử dụng các thư viện C có cơ chế nhả GIL.

*Processes – speedup 1.91.* Multiprocessing phải chịu thêm chi phí khởi tạo process mới, tạo không gian bộ nhớ riêng, khởi tạo Python Interpreter, serialization (pickle), truyền dữ liệu qua IPC và thu thập kết quả. Trong khi đó, Threads chạy chung một process, chia sẻ không gian bộ nhớ nên không cần khởi tạo Python Interpreter riêng và chi phí trao đổi dữ liệu thấp hơn. Vì vậy, với tác vụ SHA256 mà thư viện C đã giải phóng GIL, Threads có thể đạt hiệu suất cao hơn Processes do tránh được nhiều chi phí quản lý và giao tiếp giữa các process.

*Async – speedup 1.00.* Lời gọi `hashlib.sha256()` là một hàm đồng bộ (synchronous), không phải coroutine bất đồng bộ nên không tự động nhường quyền thực thi cho event loop. Mặc dù thư viện C có thể giải phóng GIL trong quá trình tính toán, nhưng điều đó không đồng nghĩa với việc event loop được nhường lượt. Coroutine vẫn phải chờ hàm SHA256 thực hiện xong mới tiếp tục chạy. Vì vậy, Asyncio không tạo ra lợi thế song song cho tác vụ này và speedup vẫn bằng 1.00.

**w3:**

*Threads – speedup 7.96.* Threads đạt speedup 7.96, gần bằng mức tối đa 8 lần, vì đây là tác vụ I/O-bound. Khi một thread gửi request đến server và phải chờ phản hồi khoảng 60 ms, thread đó không chiếm CPU liên tục mà chuyển sang trạng thái chờ. Trong thời gian đó, CPU có thể thực hiện công việc của các thread khác. Nhờ vậy, 8 thread có thể đồng thời chờ 8 request phản hồi từ server, giúp tận dụng thời gian chờ và tăng hiệu suất gần 8 lần so với chạy tuần tự.

*Async – speedup 7.30.* Ban đầu dự đoán Async chỉ đạt speedup 1 là do hiểu nhầm rằng Async chỉ thực hiện được một công việc tại một thời điểm. Thực tế, Asyncio sử dụng event loop để quản lý nhiều coroutine. Khi một coroutine gửi request và gặp await để chờ phản hồi mạng, event loop có thể chuyển sang thực hiện coroutine khác thay vì phải chờ request trước hoàn thành. Vì vậy, nhiều request có thể được chờ đồng thời mà không cần tạo nhiều thread. Số lượng request đồng thời phụ thuộc vào cách triển khai chương trình, chẳng hạn số lượng task được tạo và giới hạn Semaphore hoặc connection pool. Speedup 7.30 cho thấy Async tận dụng thời gian chờ mạng rất hiệu quả, gần bằng Threads.

*Processes – speedup 3.31.* Mặc dù Processes cũng có thể tận dụng thời gian chờ mạng, nhưng việc tạo và quản lý nhiều process phát sinh chi phí lớn hơn Threads và Asyncio. Mỗi process có không gian bộ nhớ riêng, Python Interpreter riêng và cần thêm chi phí khởi tạo, giao tiếp giữa các process, phân phối tác vụ và thu thập kết quả. Trong khi đó, Threads chia sẻ bộ nhớ trong cùng process nên chi phí quản lý thấp hơn, còn Asyncio sử dụng một event loop để quản lý nhiều tác vụ mà không cần tạo process hoặc thread riêng cho từng request. Vì đây là tác vụ chủ yếu chờ server phản hồi, lợi thế xử lý song song bằng nhiều process không đủ bù đắp chi phí phát sinh, dẫn đến speedup chỉ đạt 3.31.

## 2. Amdahl · w1 chạy bằng processes

Công thức: `S(n) = 1 / (s + (1−s)/n)`, suy ra `s = (n/S − 1) / (n − 1)`.

| n | Thời gian (s) | S(n) | Hiệu suất | s |
|---:|---:|---:|---:|---:|
| 1 | 3.79 | 1.00 | 100% | — |
| 2 | 2.54 | 1.49 | 75% | 0.342 |
| 4 | 1.65 | 2.29 | 57% | 0.249 |
| 8 | 1.72 | 2.20 | 27% | 0.377 |

**Nhận xét (s bạn chọn, vì sao n = 8 không hơn n = 4):**
Từ ba kết quả thực nghiệm, tôi chọn hệ số tuần tự trung bình s = (0.3423 + 0.2489 + 0.3766)/3 ≈ 0.3226. Khi đó, giới hạn speedup tối đa theo định luật Amdahl là 1/s ≈ 3.10 lần. Việc tăng từ 4 lên 8 worker không giúp tốc độ cải thiện vì chi phí điều phối, đồng bộ và tranh chấp tài nguyên tăng lên, khiến overhead lớn hơn lợi ích của việc bổ sung worker.

## 3. Autoscale: policy cpu so với policy queue

Seed 1167, `cold_s = 20` s. Đây là giá trị chưa lấy từ số đo S1 trên GPU.

| Policy | p95 chờ (s) | Worker-giây | Chi phí |
|---|---:|---:|---:|
| cpu | 208 | 294 | 48251 |
| queue | 13 | 930 | 3931 |

**Vì sao policy cpu không phản ứng kịp:**

Policy CPU dựa vào mức sử dụng CPU để quyết định tăng hoặc giảm số lượng worker. Mặc dù worker đang bận 100% thời gian, CPU chỉ sử dụng 15%, thấp hơn mục tiêu 60%. Vì vậy, policy CPU có thể đánh giá hệ thống chưa cần mở rộng thêm worker hoặc thậm chí giảm worker nếu mức CPU thấp kéo dài. Điều này cho thấy CPU không phải lúc nào cũng phản ánh chính xác mức độ bận của hệ thống, đặc biệt với các tác vụ I/O-bound thường xuyên phải chờ mạng.

**Đánh đổi của policy queue:**

Policy Queue dựa vào số lượng công việc đang chờ trong hàng đợi để quyết định tăng hoặc giảm worker. Ưu điểm là có thể phát hiện tình trạng backlog tăng và tự động mở rộng worker để xử lý công việc nhanh hơn, từ đó cải thiện thời gian phản hồi p95. Tuy nhiên, việc tăng số lượng worker làm tăng chi phí tài nguyên và tổng worker-seconds (thời gian sử dụng worker). Nếu mở rộng quá mức, chi phí vận hành sẽ tăng dù hiệu quả xử lý không cải thiện tương ứng.

Policy Queue có khả năng phản ứng với lượng công việc tồn đọng tốt hơn policy CPU đối với workload I/O-bound. Khi queue tăng, hệ thống tự động tăng worker để giảm thời gian chờ và cải thiện p95 latency, nhưng phải đánh đổi bằng số worker-seconds cao hơn, đồng nghĩa với chi phí tài nguyên tăng.
