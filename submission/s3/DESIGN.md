# SnapTag: thiết kế triển khai

Tải, thông lượng và cold start dưới đây là **giả định, chưa benchmark**.

## 1. Ứng dụng và tải

SnapTag giúp người bán hàng online tự động gắn danh mục cho ảnh sản phẩm khi đăng bài.

- **Luồng:** client → gateway (xác thực) → tiền xử lý (CPU) → queue → suy luận (GPU) → lưu và trả kết quả (IO).
- **Tải:** 10.000 DAU × 20 request/ngày = 200.000 request/ngày, trung bình 2,31 rps.
- **Đỉnh:** 2,31 × 4 = 9,26 rps, vào 20–22h. Mức 100× là 926 rps.
- **SLO:** p95 ≤ 3.000 ms. Chậm hơn thì người bán bỏ chờ và chọn danh mục bằng tay.
- **Độ tin cậy:** cần kiểm bằng log hoặc load test. Tải gấp 3 (27,8 rps) cần 20 GPU và 5 replica tiền xử lý.

## 2. Nút thắt nằm ở đâu, và bạn biết bằng cách nào

| Bước | Loại |
|---|---|
| Gateway | IO |
| Tiền xử lý | CPU |
| Suy luận | GPU |
| Lưu và trả kết quả | IO |

Dự đoán GPU vỡ trước do thông lượng mỗi replica thấp và cold start dài.

- **S1 (fixture, không phải số đo trên hệ thống của tôi):** X_gpu = 2.500 img/s ở batch 256, p95 110 ms, T_cold 20 s. Quyết định: không dùng các số này để sizing hoặc để khẳng định X của SnapTag; sizing dùng giả định 2 rps mỗi GPU, W = 1,5 s và cold start 120 s, cần load test để xác nhận.
- **S2:** p95 13 s khi scale theo queue so với 208 s khi scale theo CPU; chi phí 3.931 so với 48.251 (đơn vị theo S2). Quyết định: scale tầng GPU theo queue.
- **S2, đường scaling W1:** 1/2/4/8 process mất 3,79 / 2,54 / 1,65 / 1,72 s; Amdahl s ≈ 0,32, tức speedup tối đa khoảng 3,1 lần. Quyết định: không giả định tiền xử lý nhanh tuyến tính khi thêm process trong một replica. W1 không phải tiền xử lý của SnapTag và s đo theo số process (không phải số replica), nên cần đo trên chính ứng dụng trước khi chọn số process.

## 3. Sizing

`replicas = ceil(λ × load_share / (per_replica_rps × ρ))`. Không dùng cache.

| Trường | Tiền xử lý | Suy luận |
|---|---|---|
| kind | Deployment CPU | Deployment GPU |
| load_share | 1,0 | 1,0 |
| per_replica_rps (giả định) | 10 | 2 |
| target_util | 0,6 | 0,7 |
| replicas_peak / min | 2 / 2 | 7 / 2 |
| latency_s (W) | 0,1 | 1,5 |
| in_flight (λW) | 0,93 | 13,9 |
| cold_start_s | 10 | 120 |
| request đến trong cold start (λT) | 93 | 1.111 |

- ρ nhỏ hơn 1 để chừa biên, vì thời gian chờ tăng nhanh khi ρ gần 1.
- Đạt 2 rps với W = 1,5 s cần mỗi GPU xử lý đồng thời ít nhất 3 request.
- Nếu đang có 2 GPU (4 rps) khi tải lên đỉnh, backlog sau 120 s là (9,26 − 4) × 120 ≈ 631 request. Bù bằng cách scale trước từ 18h và cache image, weights trên node.

## 4. Kiến trúc (vẽ đi)

```mermaid
flowchart LR
  C[Client] --> G[Gateway] --> P[Tiền xử lý - CPU] --> Q[Queue] --> W[GPU worker - 2 đến 20 replica] --> R[Kho kết quả]
  R -- trả kết quả --> C
  Q -- backlog --> A[Autoscaler KEDA]
  A -- scale --> W
```

| Tầng | Tín hiệu scale |
|---|---|
| Gateway | RPS |
| Tiền xử lý | CPU |
| Suy luận | Backlog của queue, kèm lịch giờ đỉnh |

CPU không phản ánh lượng việc đang chờ GPU. Số S2 ở mục 2 ủng hộ scale theo queue. p95 13 s vẫn vượt SLO 3 s giả định, nên nếu S2 cùng loại tải thì cần thêm năng lực dự phòng hoặc đặt lại SLO.

**Phương án khác:** gọi đồng bộ, không queue. Tốt hơn khi tải đều, dư năng lực và cần độ trễ rất thấp.

## 5. GPU: loại nào, bao nhiêu, chia sẻ thế nào

- NVIDIA T4 16 GB (g4dn.xlarge), 1 GPU/replica, tối thiểu 2, đỉnh 7, trần 20.
- Dùng riêng để độ trễ ổn định, tránh tranh chấp VRAM. T4 không hỗ trợ MIG.
- Hiện một team nên chưa dùng Kueue. Nếu nhiều team dùng chung: mỗi team một ClusterQueue có nominalQuota, cùng cohort, có giới hạn mượn và preemption.
- Không dùng LLM nên không tính KV cache.

## 6. Manifest (đặt trong manifests/)

Tầng quan trọng nhất là suy luận.

- [manifests/deployment.yaml](manifests/deployment.yaml): image tag 1.0.0 (giữ chỗ), 2 replica, 3 CPU, 12 Gi, 1 GPU. `/readyz` chỉ trả 200 sau khi load weights và suy luận thử thành công (ứng dụng phải cài đặt).
- [manifests/service.yaml](manifests/service.yaml): ClusterIP.
- [manifests/autoscaler.yaml](manifests/autoscaler.yaml): KEDA, 2 đến 20 replica, mục tiêu 2 request chờ/replica, giữ 7 replica từ 18h đến 22h.

## 7. Khi nó hỏng

| what | detect | respond | Phát hiện sớm, giảm tác động |
|---|---|---|---|
| Queue dồn lúc đỉnh | Tuổi message cũ nhất > 1 s trong 1 phút | Scale up, từ chối bớt việc ưu tiên thấp | Scale trước giờ đỉnh |
| Ảnh quá lớn gây OOM GPU | Bất kỳ lỗi CUDA OOM hoặc OOMKilled | Giảm batch, đưa ảnh vào dead-letter queue | Giới hạn kích thước ảnh |
| Model mới gán sai danh mục | Tỉ lệ sửa nhãn > 15% trong 1 giờ | Rollback | Canary 5% |

## 8. Chi phí và một phương án rẻ hơn

Giá g4dn.xlarge us-east-1, tra ngày 02/12/2026: on-demand 0,526 USD/giờ, spot 0,3036 USD/giờ. Nguồn: https://www.doit.com/compute/spot/us-east-1/g4dn.xlarge

| Kịch bản | GPU-giờ/ngày | USD/ngày | USD/1.000 request |
|---|---:|---:|---:|
| Tối thiểu cả ngày (không đủ cho đỉnh) | 48 | 25,25 | không áp dụng |
| Đỉnh cả ngày | 168 | 88,37 | 0,442 |
| Autoscale on-demand | 68 | 35,77 | 0,179 |
| 48 giờ on-demand + 20 giờ spot | 68 | 31,32 | 0,157 |

- USD/1.000 request = USD/ngày ÷ 200. Chỉ tính máy GPU.
- 68 GPU-giờ = 7 × 4 + 2 × 20, chưa tính scale thêm ngoài lịch.
- Phương án spot tiết kiệm 4,45 USD/ngày (12,4%), đổi lại có thể bị thu hồi. Manifest hiện chưa cấu hình spot.
- Hòa vốn: spot còn rẻ hơn nếu số giờ chạy thêm do gián đoạn dưới khoảng 73%, chưa tính thiệt hại vi phạm SLO.
