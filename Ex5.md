# Exercise 5 for Session 05

BÀI 5: Thiết kế Quy trình & Prompt cho Bộ Giới hạn Tần suất (Rate Limiter)

1. Ý đồ thiết kế quy trình 3 bước

Bài toán SafePay yêu cầu giới hạn mỗi API Key chỉ được gửi tối đa 100 request/phút. Quy trình tương tác với AI được chia thành 3 bước:

* Bước 1: Tìm hiểu và so sánh nhiều thuật toán Rate Limiting để lựa chọn giải pháp phù hợp.
* Bước 2: Phân tích bài toán trong môi trường Distributed System và đưa ra giải pháp Redis làm nơi lưu trữ tập trung.
* Bước 3: Sinh mã nguồn hoàn chỉnh bằng Java Spring Boot + Spring Data Redis, bổ sung xử lý ngoại lệ và cơ chế Fallback khi Redis gặp sự cố.

⸻

BƯỚC 1: Tư vấn và lựa chọn thuật toán

Prompt 1

```text
Bạn đóng vai trò System Architect.

Bài toán:
- API Gateway SafePay.
- Mỗi API Key chỉ được gửi tối đa 100 request trong vòng 1 phút.
- Nếu vượt quá giới hạn trả về HTTP 429.

Hãy:

1. Đưa ra ít nhất 2 thuật toán Rate Limiter phổ biến:
- Fixed Window
- Token Bucket

2. So sánh:
- Nguyên lý hoạt động
- Độ phức tạp
- Ưu điểm
- Nhược điểm
- Khả năng triển khai bằng Java

3. Kết luận thuật toán nào phù hợp nhất cho API Gateway của SafePay.

Trình bày dưới dạng bảng.
```
Log chat thực tế

User
```text
Bạn đóng vai trò System Architect...
```


AI
```text
| Thuật toán | Nguyên lý | Ưu điểm | Nhược điểm |
|------------|-----------|---------|------------|
| Fixed Window | Đếm request trong từng khoảng thời gian cố định | Dễ triển khai | Có hiện tượng burst tại ranh giới thời gian |
| Token Bucket | Cấp token theo tốc độ cố định | Cho phép burst nhỏ, mượt hơn | Cài đặt phức tạp hơn |

Triển khai Java:
- Fixed Window: ConcurrentHashMap + Counter
- Token Bucket: Bucket4j hoặc Redis

Kết luận:
Token Bucket phù hợp hơn với API Gateway vì kiểm soát lưu lượng tốt hơn và tránh burst traffic.
```

BƯỚC 2: Phân tích Distributed System

Prompt 2    

```text
Giả sử hệ thống SafePay chạy trên 3 server.

Nếu biến đếm request được lưu trong local memory thì sẽ xảy ra sai lệch giữa các node.

Hãy:

1. Phân tích vấn đề.
2. Đề xuất giải pháp dùng Redis làm bộ nhớ tập trung.
3. Mô tả kiến trúc.
4. Giải thích tính Atomic của Redis.
5. Đề xuất cách đặt TTL cho key.
6. Minh họa luồng xử lý.
```

Log chat thực tế

User: Giả sử hệ thống SafePay chạy trên 3 server...
    
AI
```text
Vấn đề:

Node1: 50 request
Node2: 40 request
Node3: 30 request

Tổng = 120 request

Nhưng mỗi node chỉ thấy giá trị cục bộ nên đều cho phép truy cập.

Giải pháp:

Server1
Server2
Server3
      |
      v
    Redis

Redis lưu:

rate_limit:apikey123

Giá trị:
95

TTL:
60 giây

Mỗi request:

INCR key

Nếu key mới:
EXPIRE 60

Nếu count > 100
=> trả HTTP 429

Redis đảm bảo thao tác INCR là Atomic.
```

BƯỚC 3: Sinh mã nguồn bằng CoT

Prompt 3

```text
Bạn là Senior Java Developer.

Hãy suy nghĩ từng bước (Chain of Thought nội bộ) nhưng chỉ xuất ra kết quả cuối cùng.

Viết mã nguồn Java Spring Boot sử dụng Spring Data Redis để xây dựng Distributed Rate Limiter.

Yêu cầu:

- Giới hạn 100 request / phút / API Key.
- Redis là kho lưu trữ tập trung.
- Ghi log bằng @Slf4j.
- Nếu vượt quá giới hạn trả về HTTP 429.
- Bắt ngoại lệ RedisConnectionFailureException.
- Nếu Redis bị sập, phải có Fallback bằng ConcurrentHashMap trong bộ nhớ cục bộ.
- Code sạch, tối ưu.
```

Log chat thực tế

User:Bạn là Senior Java Developer...

Ai

RateLimiterService.java
```java
@Service
@Slf4j
public class RateLimiterService {

    private static final int LIMIT = 100;

    private final StringRedisTemplate redisTemplate;

    private final Map<String, AtomicInteger> localCache =
            new ConcurrentHashMap<>();

    public RateLimiterService(StringRedisTemplate redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    public boolean allowRequest(String apiKey) {

        try {

            String key = "rate_limit:" + apiKey;

            Long count = redisTemplate.opsForValue().increment(key);

            if (count != null && count == 1) {
                redisTemplate.expire(key, Duration.ofMinutes(1));
            }

            log.info("API key = {}, count = {}", apiKey, count);

            return count != null && count <= LIMIT;

        } catch (RedisConnectionFailureException e) {

            log.error("Redis unavailable, switch to local fallback", e);

            AtomicInteger counter =
                    localCache.computeIfAbsent(apiKey,
                            k -> new AtomicInteger(0));

            int value = counter.incrementAndGet();

            return value <= LIMIT;
        }
    }
}
```


Filter
```java
@Component
@RequiredArgsConstructor
public class RateLimitFilter extends OncePerRequestFilter {

    private final RateLimiterService service;

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain)
            throws ServletException, IOException {

        String apiKey = request.getHeader("X-API-KEY");

        if (!service.allowRequest(apiKey)) {

            response.setStatus(429);

            response.getWriter()
                    .write("Too Many Requests");

            return;
        }

        filterChain.doFilter(request, response);
    }
}
```

Kết luận

Quy trình 3 bước giúp:

1. So sánh nhiều thuật toán trước khi lựa chọn.
2. Mở rộng từ môi trường đơn máy sang Distributed System.
3. Sinh mã nguồn hoàn chỉnh có khả năng hoạt động thực tế.

Giải pháp cuối cùng:

* Redis làm kho lưu trữ tập trung.
* Atomic Increment bằng Redis.
* Hỗ trợ nhiều node.
* Có Fallback khi Redis gặp sự cố.
* Trả về HTTP 429 khi vượt quá 100 request/phút.
* Ghi log bằng @Slf4j.
* Phù hợp triển khai cho API Gateway của SafePay.





