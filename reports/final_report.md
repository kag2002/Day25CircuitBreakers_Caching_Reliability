# Day 10 Reliability Final Report (Redis Backend)

Báo cáo phân tích hiệu năng và độ tin cậy của hệ thống LLM Gateway thông qua cơ chế Cache, Circuit Breaker và Fallback Chain sử dụng **Redis làm Shared Cache**.

---

## 1. Architecture Summary

Hệ thống LLM Gateway được xây dựng theo kiến trúc xếp chồng nhiều lớp bảo vệ để tối đa hóa tính sẵn sàng (Availability) và tối thiểu hóa chi phí (Cost):

```text
               Yêu cầu từ User (User Prompt)
                            |
                            v
               +--------------------------+
               |  ReliabilityGateway      |
               +--------------------------+
                            |
             (1) Kiểm tra   |
                 Cache?     v
                +------------------------+
                | SharedRedisCache (Scan)| -- HIT --> Trả về kết quả ngay (Cost = 0, Latency = 0)
                +------------------------+
                            |
                            | MISS
                            v
               +--------------------------+
               | Duyệt danh sách Provider |
               +--------------------------+
                            |
             (2) Đi qua     |
                 Breaker?   v
              +----------------------------+
              | Circuit Breaker (3-states) | -- OPEN --> Bỏ qua, tiếp tục Fallback Provider
              +----------------------------+
                            |
                            | CLOSED / HALF-OPEN
                            v
               +--------------------------+
               | Gọi LLM Provider thực tế | -- LỖI ---> Ghi nhận lỗi vào Circuit Breaker
               +--------------------------+
                            |
                            | THÀNH CÔNG
                            v
                 Lưu Cache & Trả về kết quả
                            |
              (3) Nếu tất cả Provider đều lỗi
                            v
               +--------------------------+
               | Static Degraded Fallback | --> Trả về thông báo hệ thống đang bảo trì
               +--------------------------+
```

---

## 2. Configuration

| Setting | Value | Reason / Justification |
|---|---:|---|
| `failure_threshold` | 3 | Tránh ngắt mạch quá nhanh khi chỉ gặp sự cố gián đoạn mạng tạm thời trong 1-2 giây, nhưng vẫn ngắt mạch đủ nhanh để bảo vệ hệ thống khi lỗi kéo dài. |
| `reset_timeout_seconds` | 2 | Cho phép nhà cung cấp LLM bị lỗi có thời gian nghỉ 2 giây để khôi phục trước khi chuyển sang `HALF_OPEN` để thử gửi một request kiểm tra. |
| `success_threshold` | 1 | Chỉ cần 1 request thử nghiệm (probe request) thành công ở trạng thái `HALF_OPEN` để xác nhận hệ thống của nhà cung cấp đã ổn định trở lại. |
| `cache TTL` | 300 | Lưu trữ kết quả trong 5 phút để tận dụng tối đa cache cho các truy vấn lặp lại, đồng thời tránh trả về thông tin quá cũ. |
| `similarity_threshold` | 0.92 | Ngưỡng tương đồng ngữ nghĩa cao để đảm bảo kết quả trả về từ cache hoàn toàn chính xác, tránh hiện tượng nhận diện nhầm (false-hit). |
| `load_test requests` | 100 | Số lượng yêu cầu đủ lớn để kích hoạt trạng thái đóng/mở mạch nhiều lần, giúp thu thập các số liệu thống kê tin cậy. |

---

## 3. SLO Definitions

Bảng đánh giá mức độ đáp ứng các chỉ tiêu cam kết chất lượng dịch vụ (SLO):

| SLI | SLO Target | Actual Value | Met? |
|---|---|---:|---|
| **Availability** | >= 99% | **99.33%** | **Yes** (Đáp ứng hoàn toàn mục tiêu ổn định) |
| **Latency P95** | < 2500 ms | **314.38 ms** | **Yes** (Độ trễ thấp hơn nhiều so với ngưỡng tối đa của hệ thống) |
| **Fallback Success Rate** | >= 95% | **96.61%** | **Yes** (Độ tin cậy của nhà cung cấp phụ rất tốt) |
| **Cache Hit Rate** | >= 10% | **74.00%** | **Yes** (Tỉ lệ trúng cache cực cao nhờ Shared Redis Cache) |
| **Recovery Time** | < 5000 ms | **2282.10 ms** | **Yes** (Khôi phục mạch nhanh chóng ngay sau khi reset timeout) |

---

## 4. Metrics

Chi tiết các chỉ số đo lường thu được từ file `reports/metrics.json` sau đợt giả lập:

| Metric | Value |
|---|---:|
| `total_requests` | 300 |
| `availability` | 0.9933 |
| `error_rate` | 0.0067 |
| `latency_p50_ms` | 274.71 |
| `latency_p95_ms` | 314.38 |
| `latency_p99_ms` | 318.57 |
| `fallback_success_rate` | 0.9661 |
| `cache_hit_rate` | 0.74 |
| `circuit_open_count` | 7 |
| `recovery_time_ms` | 2282.10 |
| `estimated_cost` | $0.028076 |
| `estimated_cost_saved` | $0.222000 |

---

## 5. Cache Comparison

So sánh hiệu năng hệ thống khi bật (With Redis cache) và tắt (Without cache) tính năng bộ nhớ đệm:

| Metric | Without Cache | With Redis Cache | Delta |
|---|---:|---:|---|
| **latency_p50_ms** | 273.31 | 274.71 | +1.40 ms (Sự chênh lệch siêu nhỏ từ mạng lưới Redis) |
| **latency_p95_ms** | 315.38 | 314.38 | -1.00 ms |
| **estimated_cost** | $0.121822 | $0.028076 | **-$0.093746 (-77.0%)** |
| **circuit_open_count**| 23 | 7 | **-16 (Giảm tải ngắt mạch 69.6%)** |
| **cache_hit_rate** | 0.0 | 0.74 | +74.00% |

**Nhận xét**: 
Bật cache không chỉ giúp giảm chi phí trực tiếp xuống gần **77%** mà quan trọng hơn là giúp giảm tải số lần Circuit Breaker bị kích hoạt ngắt mạch từ **23 lần xuống 7 lần** (giảm 69.6%). Điều này giúp bảo vệ các nhà cung cấp hạ nguồn khỏi hiện tượng nghẽn mạng do bão request (retry storms).

---

## 6. Redis Shared Cache

### Tại sao Cache cục bộ (In-memory) là không đủ?
Trong môi trường microservices chạy trên Production, ứng dụng LLM Gateway thường được scale ra nhiều container instance chạy song song phía sau một Load Balancer.
*   **Hạn chế của In-memory Cache**: Trạng thái bộ đệm được lưu riêng lẻ ở RAM của từng instance. Một query được cache ở Instance A sẽ bị cache miss khi gửi tới Instance B, dẫn đến việc gọi thừa thãi tới nhà cung cấp LLM, làm tăng chi phí và không tối ưu được độ trễ.
*   **Giải pháp từ `SharedRedisCache`**: Tất cả các instance cùng kết nối tới một cụm Redis tập trung. Bất kỳ instance nào ghi nhận kết quả thành công đều lưu vào Redis với TTL tự động, giúp toàn bộ hệ thống chia sẻ bộ đệm chung tức thì.

### Minh chứng về việc chia sẻ trạng thái giữa các Instance (Evidence of Shared State)
Trong bộ kiểm thử `tests/test_redis_cache.py`, hành vi chia sẻ này được kiểm chứng thông qua việc ghi dữ liệu từ instance `c1` và đọc thành công từ instance `c2`:
```python
c1 = SharedRedisCache(redis_url="redis://localhost:6379/0", ttl_seconds=60, similarity_threshold=0.5, prefix="rl:test:shared:")
c2 = SharedRedisCache(redis_url="redis://localhost:6379/0", ttl_seconds=60, similarity_threshold=0.5, prefix="rl:test:shared:")

c1.flush()
c1.set("shared query", "shared response")

# Đọc từ instance thứ hai
cached, _ = c2.get("shared query")
assert cached == "shared response" # Kiểm thử ĐÃ ĐẠT (PASS)
```

### Redis CLI output ví dụ
```bash
# docker compose exec redis redis-cli KEYS "rl:cache:*"
1) "rl:cache:6814fa8b29fa"
2) "rl:cache:728ab16c89ca"
```

---

## 7. Chaos Scenarios

| Scenario | Expected Behavior | Observed Behavior | Pass/Fail |
|---|---|---|---|
| `primary_timeout_100` | Nhà cung cấp chính lỗi 100%, mạch chính ngắt, tất cả định tuyến qua nhà cung cấp dự phòng. | Mạch chính chuyển sang OPEN sau 3 lỗi liên tiếp, các request sau đi thẳng qua dự phòng. | **Pass** |
| `primary_flaky_50` | Nhà cung cấp chính chập chờn 50%, mạch dao động liên tục đóng/mở. | Mạch liên tục chuyển đổi trạng thái, điều phối tải nhịp nhàng. | **Pass** |
| `all_healthy` | Cả hai nhà cung cấp đều hoạt động tốt, không có mạch nào bị ngắt. | Mạch giữ nguyên trạng thái CLOSED, tất cả yêu cầu đi qua nhà cung cấp chính. | **Pass** |

---

## 8. Failure Analysis

*   **Điểm yếu còn tồn tại**: Trạng thái của các Circuit Breaker (CLOSED/OPEN/HALF_OPEN, success/failure counters) hiện đang được lưu trữ cục bộ trong RAM của từng instance. 
    *   *Hậu quả*: Nếu Instance A phát hiện Provider lỗi 100% và ngắt mạch, Instance B vẫn tiếp tục gửi request tới Provider đó cho đến khi chính nó cũng tự ngắt mạch. Điều này tạo ra "bão lỗi" lên Provider bị quá tải trước đó.
*   **Giải pháp khắc phục**: Đưa trạng thái của các Circuit Breaker lên Redis (sử dụng Redis String/Hash kết hợp các lệnh nguyên tử `INCR` và `EXPIRE` để tự động reset trạng thái). Tất cả các Gateway instance sẽ dùng chung trạng thái mạch này.

---

## 9. Next Steps

1.  **Distributed Circuit Breaker**: Lưu trữ trạng thái Circuit Breaker tập trung trên Redis để các instance chia sẻ thông tin ngắt mạch tức thì.
2.  **Graceful Redis Degradation**: Bọc các tác vụ gọi Redis trong khối try/except, tự động hạ cấp xuống sử dụng In-memory Cache nếu Redis gặp sự cố (tránh làm gián đoạn toàn bộ hệ thống).
3.  **Cost-Aware Routing**: Theo dõi tổng chi phí lũy kế theo thời gian thực (real-time billing tracker). Khi chi phí vượt quá 80% hạn mức, tự động ưu tiên các fallback provider rẻ hơn hoặc tăng cường độ nhạy của Cache.