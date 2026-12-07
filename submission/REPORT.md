# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Phi Hoàng · MSSV: 2A202603952 · Mã học viên (`--team`): hv2A202603952

Máy đo dùng Intel Core i7-12700H, 14 lõi vật lý và 20 luồng, RAM 39,7 GiB, Windows 11 Pro. Docker Desktop dùng compose.yaml với 20 CPU khả dụng. Các số đo chính lấy từ lượt chạy client Python 3.12.3 trên Ubuntu WSL2.

Các số đo lấy từ results/ và được dẫn bằng thời điểm hoặc tham số. Lượt ramp trên Windows có lỗi khởi động worker. Phần A dùng lượt WSL đầy đủ từ 17:13:39 đến 17:14:59.

## Phần A: ngân sách SLO

**A1.** Phân bổ ngân sách thiết kế 100 ms. Các mốc dưới đây là ước lượng để đặt mục tiêu đo.

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Tiếp nhận, mạng và xác thực | 10 | Dành thời gian cho đường truyền và kiểm tra yêu cầu. |
| Đọc thông tin và dựng đặc trưng | 15 | Chuẩn bị đầu vào từ các nguồn phục vụ online. |
| Tra vector | 25 | Giới hạn p99 của bước tìm giao dịch tương tự. |
| Chấm điểm và áp dụng luật | 20 | Tổng hợp tín hiệu để ra quyết định. |
| Ghi quyết định và trả phản hồi | 15 | Bảo đảm có dấu vết và trả kết quả xin duyệt. |
| Dự phòng | 15 | Hấp thụ dao động trong giờ cao điểm. |

p99 phản ánh đuôi độ trễ khi có hàng đợi hoặc tải tăng. Trung bình có thể thấp trong khi một nhóm giao dịch phải chờ quá lâu. Cần đo p99 toàn luồng vì cộng ngân sách từng bước chưa xác nhận được phân vị của tổng thời gian.

**A2.** Exact search trên PaySim đạt p50 **9.369 ms** và p99 **11.128 ms** ở một client, còn lượt Windows trước đó có p99 **234.607 ms**. Với lượt WSL chính, exact đáp ứng ngân sách ở quy mô thử nghiệm. Nếu chi phí tăng tuyến tính theo số dòng, từ khoảng 70 nghìn dòng của lab thì mốc dự kiến chạm 25 ms là khoảng 157 nghìn dòng. Đây là ngoại suy để xác định mốc đo tiếp. Song song hoá, lọc hẹp hoặc thay đổi bộ nhớ đều có thể dịch chuyển mốc. [Dòng `index=none` lúc 17:12:30 và 16:10:50](../results/fraud.csv)

**A3.** Đầu gối vào khoảng 8 client. Tăng từ 8 lên 16 client làm p99 tăng từ 5.68 lên 14.78 ms trong khi QPS giảm nhẹ. Ở 8 client, `3140.9 × 2.55 / 1000 ≈ 8.01`, sát số client thực tế. Nếu mỗi giao dịch phát một lượt tra và tải giống ramp, tối thiểu theo công suất đo là `ceil(2000 / 3140.9) = 1` replica. Mức dự phòng khi một replica hỏng và ảnh hưởng của tải ghi, xoá cần được kiểm riêng. [Ramp CSV](../results/ramp.csv) · [Biểu đồ ramp](../results/ramp.png)

Số đo ramp với pg-hnsw, ef_search=40, trích từ results/ramp.csv.

| Client | QPS | p99 (ms) | L = X × R |
|---:|---:|---:|---:|
| 4 | 2713.3 | 3.1 | 3.99 |
| 8 | 3140.9 | 5.68 | 8.01 |
| 16 | 3041.7 | 14.78 | 16.0 |
| 32 | 2964.7 | 29.99 | 32.02 |

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | mặc định | 53.8 | 371.1 | 891.8 | ef_search=20 | 0.9066 | 4326.0 |
| pg-vchordrq | mặc định | 9.4 | 394.4 | 893.2 | probes=10 | 0.9113 | 2716.6 |
| qd-int8 | mặc định | 6.0 | 402.0 | 596.6 | ef=32 | 0.903 | 4340.1 |

Nguồn đo ở 8 client, chọn theo núm tìm kiếm nhỏ nhất đạt recall 0,90 trong results/sweep.csv. Cột dung lượng dùng size_mb do lab xuất, RAM dùng mem_mb. [Biểu đồ Pareto](../results/pareto.png)

VectorChord build nhanh hơn khoảng **5.7 lần** (`53.8/9.4`). Ở các điểm đầu tiên đạt ngưỡng recall, VectorChord có QPS thấp hơn và `size_mb` lớn hơn HNSW trong lượt đo này. `halfvec` chưa được benchmark. Về biểu diễn, float16 dùng 2 byte thay cho 4 byte mỗi phần tử, giảm một nửa phần vector thô. QPS có thể tăng do giảm I/O và áp lực cache. Kích thước index thực tế còn phụ thuộc metadata. [Sweep CSV](../results/sweep.csv)

**B2.** Ba lượt lặp `qd-int8`, build mặc định, `ef=64`, 8 client đạt **3999.4, 3696.0 và 4023.8 QPS**. Recall giữ ở **0.9474**. Khoảng dao động **327.8 QPS** là mốc tham chiếu tại điểm này. Chênh **14.1 QPS** giữa HNSW và Qdrant trong B1 nhỏ hơn nhiều, nên cần đo lặp cả hai ở đúng cấu hình B1 trước khi kết luận về thứ tự tốc độ. [Ba dòng cuối `ef=64` và các dòng B1](../results/sweep.csv)

**B3.** Bảng PaySim (`results/fraud.csv`):

| Index / build | Tham số | Giờ đo | Recall@k | Fill | Catch@1% | AUC | p99 (ms) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| none | exact | 17:12:30 | 1.0 | 1.0 | 0.8915 | 0.9796 | 11.128 |
| hnsw · m=16,ef_construction=64 | hnsw.ef_search=5 | 17:20:27 | 0.4728 | 0.5006 | 0.8661 | 0.9668 | 0.431 |
| hnsw · m=4,ef_construction=16 | hnsw.ef_search=5 | 17:20:55 | 0.4472 | 0.5002 | 0.8617 | 0.965 | 0.437 |
| hnsw · m=4,ef_construction=16 | hnsw.ef_search=40 | 17:21:04 | 0.8711 | 1.0 | 0.8875 | 0.9783 | 0.598 |
| hnsw · m=16,ef_construction=64 | hnsw.ef_search=5 | 17:21:25 | 0.4838 | 0.5005 | 0.8743 | 0.9665 | 0.484 |
| hnsw · m=4,ef_construction=16 | hnsw.ef_search=5 | 17:21:53 | 0.4378 | 0.5001 | 0.8548 | 0.9584 | 0.473 |
| hnsw · m=4,ef_construction=16 | hnsw.ef_search=40 | 17:22:03 | 0.833 | 1.0 | 0.8816 | 0.9769 | 0.623 |
| ivfflat · lists=265 | ivfflat.probes=1 | 17:22:14 | 0.8833 | 0.9991 | 0.8891 | 0.9769 | 0.524 |
| ivfflat · lists=265 | ivfflat.probes=4 | 17:22:24 | 0.9987 | 1.0 | 0.8915 | 0.9796 | 1.017 |
| ivfflat · lists=265 | ivfflat.probes=32 | 17:22:53 | 1.0 | 1.0 | 0.8915 | 0.9796 | 4.386 |

Bảng rút gọn từ results/fraud.csv. Giờ đo phân biệt hai lượt build HNSW trên cùng môi trường WSL.

- **B3a.** HNSW với `ef_search=5` trả trung bình khoảng nửa `k=10` do ngân sách ứng viên thấp. IVFFlat với `probes=1` cũng có fill dưới 1 vì chỉ quét một cụm. Truy vấn vẫn trả kết quả, nên cần theo dõi phân bố `returned_k / requested_k` và tỷ lệ truy vấn thiếu hàng xóm. [Các dòng `ef_search=5` và `probes=1`](../results/fraud.csv)
- **B3b.** Với `m=16, ef_search=5`, recall giảm **51.62–52.72 điểm phần trăm** so với exact, còn catch giảm **1.72–2.54 điểm**. Giữ `ef_search=40` và so hai build `m=4` với `m=16`, recall giảm **9.22–14.19 điểm** nhưng catch thay đổi từ **−0.40 đến +0.19 điểm**. Catch phụ thuộc nhãn và khoảng cách của các hàng xóm có ảnh hưởng đến điểm rủi ro, nên việc đổi danh sách hàng xóm không tạo ra mức giảm tương ứng. [Exact và các dòng HNSW WSL](../results/fraud.csv)
- **B3c.** Trên PaySim, exact p99 **11.128 ms** và catch **0.8915**. IVFFlat `probes=4` đạt p99 **1.017 ms** và catch **0.8915**. ANN tạo dư địa về độ trễ và mở rộng quy mô. Với 100 triệu dòng, phép quét exact tuyến tính theo A2 xấp xỉ 16 giây nếu cấu hình và chi phí mỗi dòng giữ nguyên. Cần đo ở quy mô và phân bố dữ liệu thực để chọn cách lập chỉ mục. [Exact 17:12:30 và IVFFlat `probes=4`](../results/fraud.csv)
- **B3d.** Tỷ lệ gian lận trong nhóm giao dịch PaySim dùng để lấy mẫu tăng từ khoảng **0.149% ở tuần 1** lên **2.815% ở tuần 4** theo `fraud_rate_by_week` trong `data/paysim/paysim-stats.json`. Bộ nhớ phải cập nhật để theo kịp tín hiệu mới. Thời gian giao dịch được xác nhận gian lận và p99 độ trễ insert sau xác nhận cần được theo dõi cùng catch theo cửa sổ thời gian. [Bối cảnh đánh giá độ trôi](../docs/LAB.md)

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9.78%) | post-filter | 0.392 | 0.3693 | 0.821 | 0 | HNSW index scan |
| 1 (9.78%) | iterative-strict | 1.0 | 0.9143 | 6.486 | 0 | HNSW index scan |
| 1 (9.78%) | iterative-relaxed | 1.0 | 0.9243 | 2.015 | 0 | HNSW index scan |
| 1 (9.78%) | exact-btree | 1.0 | 1.0 | 10.067 | 0 | btree bitmap + sort |
| 1 (9.78%) | rls | 0.392 | 0.3693 | 3.131 | 0 | HNSW index scan |
| 1 (9.78%) | rls-iterative | 1.0 | 0.9143 | 5.0 | 0 | HNSW index scan |
| 1 (9.78%) | qdrant | 1.0 | 1.0 | 5.027 | 0 | qdrant filtered HNSW |
| 18 (1.04%) | post-filter | 0.047 | 0.0453 | 2.86 | 0 | HNSW index scan |
| 18 (1.04%) | iterative-strict | 1.0 | 0.891 | 15.112 | 0 | HNSW index scan |
| 18 (1.04%) | iterative-relaxed | 1.0 | 0.935 | 5.824 | 0 | HNSW index scan |
| 18 (1.04%) | exact-btree | 1.0 | 1.0 | 3.317 | 0 | btree bitmap + sort |
| 18 (1.04%) | rls | 0.047 | 0.0453 | 2.72 | 0 | HNSW index scan |
| 18 (1.04%) | rls-iterative | 1.0 | 0.891 | 17.407 | 0 | HNSW index scan |
| 18 (1.04%) | qdrant | 1.0 | 1.0 | 4.073 | 0 | qdrant payload-index scan (exact) |
| 95 (0.20%) | post-filter | 1.0 | 1.0 | 1.794 | 0 | btree bitmap + sort |
| 95 (0.20%) | iterative-strict | 1.0 | 1.0 | 1.869 | 0 | btree bitmap + sort |
| 95 (0.20%) | iterative-relaxed | 1.0 | 1.0 | 1.312 | 0 | btree bitmap + sort |
| 95 (0.20%) | exact-btree | 1.0 | 1.0 | 1.583 | 0 | btree bitmap + sort |
| 95 (0.20%) | rls | 1.0 | 1.0 | 3.068 | 0 | btree bitmap + sort |
| 95 (0.20%) | rls-iterative | 1.0 | 1.0 | 3.428 | 0 | btree bitmap + sort |
| 95 (0.20%) | qdrant | 1.0 | 1.0 | 3.268 | 0 | qdrant payload-index scan (exact) |

Xem plan đầy đủ theo branch và mode trong results/branch.csv. Mỗi dòng đo dùng k=10 và ef=40.

- **C1.** Với post-filter và giả định ứng viên phân bố đều, `min(1, 40 × share / 10)` cho fill dự kiến **0.391** ở chi nhánh 1 và **0.042** ở chi nhánh 18, gần số đo **0.392** và **0.047**. Tại chi nhánh 95, planner chọn B-tree nên giả định lấy 40 ứng viên HNSW không áp dụng. Cần kiểm đồng thời `foreign_rows`, fill và recall. Ở chi nhánh 18, post-filter có 0 dòng ngoài chi nhánh nhưng trả trung bình chưa đến một hàng xóm. [Các dòng `post-filter`](../results/branch.csv)
- **C2.** Ở chi nhánh 95, planner dùng bitmap scan theo B-tree và sắp xếp chính xác, đạt recall **1.0**. Cùng chế độ ở chi nhánh 1 có p99 **10.067 ms**, so với **1.583 ms** ở chi nhánh 95. Có thể ưu tiên exact khi tập sau lọc nhỏ và so với iterative ANN ở chi nhánh lớn hơn. Ngưỡng chuyển phải dựa trên tải và phân bố thật. [Các dòng `exact-btree`](../results/branch.csv)
- **C3.** Tại chi nhánh 18, strict đạt recall **0.891** và p99 **15.112 ms**, relaxed đạt **0.935** và **5.824 ms** trong lượt đo. Strict bảo toàn thứ tự khoảng cách khi quét. Relaxed nới điều kiện thứ tự, nên cần `ORDER BY` ở truy vấn ngoài để xếp lại ứng viên theo khoảng cách trước khi dùng thứ hạng. [Các dòng `iterative-strict` và `iterative-relaxed`](../results/branch.csv)
- **C4.** Kiểm thử phân quyền.

  **Đối chiếu phòng thủ.** Kiểm tra catalog PostgreSQL ở chế độ chỉ đọc xác nhận bảng bật và ép RLS, policy `branch_isolation` áp dụng cho `SELECT`, còn role `analyst` không có quyền bỏ qua RLS. Khi thiếu ngữ cảnh chi nhánh, role `analyst` nhận tập kết quả rỗng. Khi gắn ngữ cảnh hợp lệ trong transaction, truy vấn chỉ thấy dòng của chi nhánh đó. Transaction tiếp theo trên cùng kết nối lại nhận tập rỗng nếu thiếu ngữ cảnh. Kết quả benchmark với các ngữ cảnh hợp lệ nằm trong [branch.csv](../results/branch.csv), các dòng `rls` và `rls-iterative`.

  **Đề xuất kiểm thử CI.** Mỗi kiểm thử dưới đây mô tả điều kiện cần giữ trong môi trường triển khai. [Hướng dẫn RLS của lab](../docs/GUIDE.md#24-rls-cách-cô-lập-chi-nhánh-và-các-đường-lách)

  | Phạm vi | Kiểm soát đề xuất | Điều kiện CI |
  |---|---|---|
  | Connection pool | Gắn ngữ cảnh chi nhánh trong phạm vi transaction. | Trên cùng kết nối, kiểm tra mỗi request hợp lệ chỉ thấy dữ liệu được cấp quyền. Request thiếu ngữ cảnh phải trả tập rỗng, kể cả sau khi transaction trước commit hoặc rollback. |
  | View | Dùng `security_invoker` cho view trên dữ liệu theo chi nhánh mà ứng dụng được đọc. | Đối chiếu catalog và ACL để xác nhận mọi view ứng dụng được cấp quyền đọc trên bảng được bảo vệ đều có `security_invoker=true`. |
  | Hàm SQL | Dùng `SECURITY INVOKER` cho hàm tra cứu của ứng dụng và giới hạn quyền `EXECUTE` theo role. | Đối chiếu catalog và ACL để xác nhận role ứng dụng chỉ được gọi nhóm hàm tra cứu đã duyệt và các hàm đó chạy bằng quyền người gọi. |
  | Role | Tách role ứng dụng khỏi role quản trị và ETL. | Kiểm tra trực tiếp và gián tiếp qua cây thành viên để xác nhận role ứng dụng không thể kế thừa hoặc chuyển sang role `SUPERUSER` hay `BYPASSRLS`. Đối chiếu danh sách ngoại lệ với danh sách được duyệt. |

  | Bước kiểm tra phòng thủ | Số dòng thấy | Dòng chi nhánh khác | Ý nghĩa |
  |---|---:|---:|---|
  | `analyst` thiếu ngữ cảnh chi nhánh | 0 | 0 | Policy đóng quyền truy cập theo mặc định. |
  | `analyst` có ngữ cảnh hợp lệ cho chi nhánh 18 | 1.864 | 0 | Chỉ thấy các dòng của chi nhánh được cấp quyền. |
  | Transaction mới, cùng kết nối, thiếu ngữ cảnh | 0 | 0 | Ngữ cảnh theo transaction đã được dọn. |

  Bảng ghi kết quả kiểm tra chỉ đọc ở trên. Bộ tám phép thử chính thức nằm trong [leak-20261207-182940.json](../results/leak-20261207-182940.json), mọi probe `đúng kỳ vọng`; bốn probe chủ đích rò rỉ (pool session, view mặc định, hàm `SECURITY DEFINER`, role `BYPASSRLS`) có `foreign_rows > 0` như dự kiến. [Yêu cầu C4](../docs/LAB.md#7-phần-c-lọc-theo-chi-nhánh-và-rls)
- **C5.** Dịch vụ tra cứu xác định chi nhánh từ danh tính đã xác thực rồi luôn gắn điều kiện `branch_id` vào truy vấn Qdrant. Dịch vụ từ chối yêu cầu thiếu ngữ cảnh và là đường truy cập duy nhất của ứng dụng đến Qdrant. Cách này thêm chi phí vận hành lớp trung gian và cần kiểm thử mọi đường đọc. Trong lab, Qdrant đạt fill **1.0** ở chi nhánh 18 với payload index. Kết quả đo giả định điều kiện lọc đã được gắn. [Dòng `qdrant`, chi nhánh 18](../results/branch.csv)

## Phần D: cuộc đua giờ cao điểm

Lượt chính thức lúc 2026-12-07 17:28:45 dùng qd-int8, build mặc định, ef=64 và mã hv2A202603952. Kết quả đạt cả sáu SLO với **3979.8 QPS**, p99 **8.91 ms**, recall **0.9511** và **0 ghost hit**. [Leaderboard](../results/leaderboard.csv) · [Chi tiết lượt race](../results/race-hv2A202603952-qd-int8-20261207-172845.json)

p99 độ trễ insert **0.095 s**, p99 độ trễ xoá **0.079 s**, write ratio **0.996**. Nguồn gồm đúng dòng leaderboard và JSON ở trên.

1. Ramp HNSW cho thấy ở 16 client đã qua vùng đầu gối, với p99 tăng từ **5.68 ms** ở 8 client lên **14.78 ms**, nên cần lượt đo hỗn hợp riêng ở 16 client trước khi chọn cấu hình. [Ramp CSV](../results/ramp.csv)
2. Ở sweep 8 client, `qd-int8 ef=32` đạt recall **0.903**, còn `ef=64` đạt **0.9474**, tạo dư địa ở ngưỡng **0.90** với chi phí QPS. [Sweep CSV](../results/sweep.csv)
3. Ba lượt lặp `ef=64` giữ recall **0.9474** và dao động **327.8 QPS**, nên tính ổn định recall có giá trị hơn chênh QPS nhỏ giữa hai cấu hình đo một lần. [Sweep CSV](../results/sweep.csv)
4. B3 cho thấy IVFFlat `probes=4` đạt catch **0.8915** giống exact dù recall là **0.9987**. Khi chuyển cấu hình, cần đo catch trên tập giao dịch tương ứng cùng với recall. [Fraud CSV](../results/fraud.csv)
5. Tại chi nhánh 18, Qdrant đạt fill **1.0** so với **0.047** của post-filter. Nếu đưa Qdrant vào luồng xử lý, phép đo tải phải đi kèm kiểm tra filter bắt buộc theo C5. [Branch CSV](../results/branch.csv)

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Đề xuất để review.** Thử nghiệm Qdrant tách riêng làm lớp tra cứu có thể tắt, giữ PostgreSQL làm nguồn dữ liệu chuẩn. Chỉ mở dần lưu lượng sau khi đo catch và hoàn thành kiểm thử phân quyền.

1. **Số đo.** Race `qd-int8 ef=64` đạt **3979.8 QPS**, p99 **8.91 ms**, recall **0.9511**. Qdrant có fill **1.0** ở chi nhánh khoảng 1%. Catch@1% của baseline exact PaySim là **0.8915**. Lab chưa đo catch trực tiếp cho cấu hình Qdrant này. [Race](../results/leaderboard.csv) · [Chi nhánh](../results/branch.csv) · [PaySim](../results/fraud.csv)
2. **Cô lập.** Dịch vụ tra cứu xác thực chi nhánh và bắt buộc filter theo C5. Phép đo `branch` không thấy dòng ngoài chi nhánh trong các truy vấn đã lọc. Cần kiểm tra mọi đường gọi và đường truy cập trực tiếp trước khi mở lưu lượng. [Branch CSV](../results/branch.csv)
3. **Quyền xoá và lưu giữ.** Theo ghi chú lab, căn cứ gồm Luật 91 Điều 4 khoản 1 điểm d, Điều 14 và NĐ 356 Điều 4 khoản 1 điểm k, Điều 5 khoản 4. Dùng lineage theo `customer_id` để tìm và xoá khỏi lớp phục vụ. Lượt race đo p99 **0.079 s** cho độ trễ xử lý xoá kỹ thuật. Để đối chiếu mốc **20 ngày** còn phải tính xác minh yêu cầu, đối soát bản sao và quy trình phê duyệt. VACUUM và optimizer thu hồi không gian theo cơ chế riêng, nên cần kiểm cả backup và khả năng khôi phục trái phép. Nếu bộ phận có thẩm quyền xác nhận có căn cứ giữ hồ sơ, đề xuất cách ly hồ sơ khỏi index phục vụ và kiểm soát việc dựng lại vector. [Căn cứ và phạm vi](../docs/LEGAL_NOTES.md) · [Race](../results/leaderboard.csv)
4. **Vận hành.** Cần xác nhận loại thông tin, cấp độ và hiệu lực văn bản theo Điều 4, 5 và 8 của TT 09/2020 trong ghi chú lab. Đề xuất mã hoá khi lưu, phân quyền tối thiểu và gán người chịu trách nhiệm cho từng tài khoản dịch vụ. Qdrant bổ sung trách nhiệm kiểm khôi phục backup, ghi log tập trung, giám sát và phê duyệt thay đổi. Xem Điều 22, 26, 28, 37 và 41. [Ghi chú pháp lý của lab](../docs/LEGAL_NOTES.md)
5. **Rollback.** Tắt định tuyến qua Qdrant để quay về luồng duyệt hiện có và tạm dừng mở rộng. Đo thời gian từ phát hiện lỗi đến khi luồng cũ ổn định trong buổi diễn tập trước khi công bố mục tiêu rollback.
6. **Giới hạn.** PaySim là dữ liệu mô phỏng, Cohere chỉ đo độ khó tìm kiếm, còn closed loop giảm nhịp gửi khi máy chủ chậm nên có thể đánh giá thấp độ trễ đuôi của lưu lượng đến độc lập. Cần đo thêm ở tải và quy mô triển khai. [Phạm vi lab](../docs/GUIDE.md)

## Ghi chú dùng AI

Đã dùng ChatGPT/Codex để hỗ trợ chuẩn bị môi trường, xử lý lỗi khởi động worker, chạy benchmark, đối chiếu CSV và JSON.

Người nộp đã review và đối chiếu các số chính với kết quả đo: race 3979.8 QPS, p99 8.91 ms, recall 0.9511, 0 ghost hit, insert p99 0.095 s, xoá p99 0.079 s khớp [leaderboard.csv](../results/leaderboard.csv) và [race JSON](../results/race-hv2A202603952-qd-int8-20261207-172845.json); 8/8 probe RLS pass trong [leak JSON](../results/leak-20261207-182940.json); exact p99 11.128 ms khớp [fraud.csv](../results/fraud.csv); ba lượt `ef=64` (3999.4, 3696.0, 4023.8 QPS) khớp [sweep.csv](../results/sweep.csv).
