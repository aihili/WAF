Dưới đây là bảng hướng dẫn chi tiết cách chuyển đổi các tính năng của **BunkerWeb** sang **Apache APISIX** kết hợp với **Coraza WAF**.

Apache APISIX đóng vai trò là Gateway quản lý lưu lượng, định tuyến và xác thực, trong khi Coraza (thay thế ModSecurity) đóng vai trò là lớp tường lửa ứng dụng web (WAF) để xử lý các mối đe dọa bảo mật sâu.

### 1. Nhóm Tính Năng Bảo Mật & WAF (Coraza + APISIX Security)

Đây là nhóm tính năng mà **Coraza** sẽ đảm nhận vai trò chính, thay thế cho ModSecurity của BunkerWeb.

| Tính năng BunkerWeb | Giải pháp trên APISIX + Coraza | Cấu hình chi tiết |
| :--- | :--- | :--- |
| **Antibot** | **Coraza (OWASP CRS)** & **APISIX `ua-restriction`** | - **Coraza:** Kích hoạt bộ luật OWASP CRS (đặc biệt là nhóm luật `REQUEST-913-SCANNER-DETECTION` và `REQUEST-944-APPLICATION-ATTACK-JAVA`).<br>- **APISIX:** Dùng plugin `ua-restriction` để chặn các User-Agent rỗng hoặc đáng ngờ. |
| **Bad Behavior** | **Coraza WAF** | Coraza phân tích payload HTTP để chặn các hành vi bất thường (SQL Injection, XSS, RCE) dựa trên bộ luật Secrec hoặc OWASP CRS. |
| **ModSecurity** | **Coraza WAF** | Coraza là một sự thay thế hiện đại cho ModSecurity, hỗ trợ cùng định dạng luật (SecRule). Bạn load file cấu hình CRS vào Coraza plugin. |
| **Reverse scan** | **Coraza WAF** | Các luật WAF sẽ phát hiện hành vi quét lỗ hổng (scanning) từ phía client và chặn lại. |
| **CrowdSec** | **APISIX `crowdsec` Plugin** | APISIX có plugin chính thức hỗ trợ CrowdSec. Nó sẽ gọi đến CrowdSec bouncer để kiểm tra IP.<br>`"plugins": { "crowdsec": { "bouncer_key": "...", "url": "..." } }` |
| **DNSBL** | **Lua Script / Custom Plugin** | APISIX không có plugin DNSBL có sẵn. Bạn có thể viết một đoạn Lua script nhỏ trong plugin `serverless-pre-function` để query DNSBL server hoặc dùng Coraza để tích hợp danh sách đen IP. |

### 2. Nhóm Kiểm Soát Truy Cập (Access Control)

Sử dụng các plugin có sẵn của APISIX để quản lý ai được phép truy cập.

| Tính năng BunkerWeb | Giải pháp trên APISIX | Cấu hình chi tiết |
| :--- | :--- | :--- |
| **Auth basic** | **Plugin `basic-auth`** | Cấu hình username/password cho Route.<br>`"plugins": { "basic-auth": { "username": "admin", "password": "..." } }` |
| **Blacklist** | **Plugin `ip-restriction`** | Cấu hình danh sách chặn IP (Blocklist).<br>`"plugins": { "ip-restriction": { "blacklist": ["1.2.3.4", "10.0.0.0/24"] } }` |
| **Whitelist** | **Plugin `ip-restriction`** | Cấu hình danh sách cho phép (Allowlist). Chỉ các IP này mới được truy cập.<br>`"plugins": { "ip-restriction": { "whitelist": ["192.168.1.1"] } }` |
| **Country** | **Plugin `geoip`** | Sử dụng database MaxMind GeoIP để chặn hoặc cho phép theo mã quốc gia.<br>Cần cấu hình đường dẫn database trong `config.yaml` của APISIX. |
| **BunkerNet** | **Automation + `ip-restriction`** | BunkerNet là danh sách IP cộng đồng. Bạn cần viết script tự động fetch danh sách này định kỳ và cập nhật vào danh sách `blacklist` của plugin `ip-restriction` qua Admin API của APISIX. |
| **Limit** | **Plugin `limit-req` / `limit-conn`** | - `limit-req`: Giới hạn số request/giây (Rate limiting).<br>- `limit-conn`: Giới hạn số kết nối đồng thời từ một IP. |
| **Greylist** | **Lua Script** | APISIX không có khái niệm "Greylist" (delay request) mặc định. Có thể giả lập bằng cách dùng `limit-req` với chế độ `nodelay: false` (làm chậm request) hoặc viết script Lua tùy chỉnh. |

### 3. Nhóm Tối Ưu Hóa & Hiệu Suất (Performance)

| Tính năng BunkerWeb | Giải pháp trên APISIX | Cấu hình chi tiết |
| :--- | :--- | :--- |
| **Gzip** | **Plugin `gzip`** | Kích hoạt nén Gzip cho response.<br>`"plugins": { "gzip": { "min_length": 1024 } }` |
| **Brotli** | **Plugin `brotli`** | APISIX hỗ trợ Brotli (nếu bản build APISIX có module này hoặc thông qua cấu hình Nginx cơ bản bên dưới APISIX). Gzip phổ biến hơn. |
| **Client cache** | **Plugin `proxy-cache`** | Cấu hình caching ngay tại Gateway (lưu response vào disk hoặc memory) để giảm tải cho backend. |
| **Redis** | **Cấu hình APISIX Core** | APISIX sử dụng Redis chủ yếu cho các plugin giới hạn tốc độ phân tán (`limit-count-redis`). Cấu hình trong `config.yaml`. |
| **Reverse Proxy** | **Upstream & Route** | Đây là tính năng cốt lõi. Bạn tạo `Route` trỏ đến `Upstream` (backend server). |

### 4. Nhóm Quản Lý SSL & Tên Miền

| Tính năng BunkerWeb | Giải pháp trên APISIX | Cấu hình chi tiết |
| :--- | :--- | :--- |
| **Custom SSL certificate** | **Admin API (SSL Object)** | Upload file `.crt` và `.key` lên APISIX thông qua Admin API `/apisix/admin/ssl`. APISIX hỗ trợ SNI để chọn chứng chỉ đúng. |
| **Let's Encrypt** | **Plugin `apisix-acme`** | Plugin này tự động xin chứng chỉ từ Let's Encrypt hoặc ZeroSSL và gia hạn tự động. |
| **Self-signed certificate** | **OpenSSL + Admin API** | Bạn tự tạo chứng chỉ bằng lệnh `openssl` bên ngoài, sau đó upload lên APISIX như Custom SSL. |
| **SSL** | **Config `ssl`** | Quản lý phiên bản TLS (1.2, 1.3) và Ciphers trong file `config.yaml` của APISIX. |

### 5. Nhóm HTTP & Header Manipulation

| Tính năng BunkerWeb | Giải pháp trên APISIX | Cấu hình chi tiết |
| :--- | :--- | :--- |
| **Headers** | **Plugin `proxy-rewrite`** | Thêm, sửa, xóa header request/response.<br>`"plugins": { "proxy-rewrite": { "headers": { "X-Frame-Options": "DENY" } } }` |
| **CORS** | **Plugin `cors`** | Quản lý Cross-Origin Resource Sharing.<br>`"plugins": { "cors": { "allow_origins": "*", "allow_methods": "GET,POST" } }` |
| **Redirect** | **Plugin `redirect`** | Chuyển hướng URL (301, 302). Ví dụ chuyển HTTP sang HTTPS.<br>`"plugins": { "redirect": { "http_to_https": true } }` |
| **HTML injection** | **Plugin `response-rewrite`** | Dùng filter để thay thế nội dung trong body HTML. Hoặc dùng `serverless-post-function` để inject script. |
| **Real IP** | **Plugin `real-ip`** | Đảm bảo APISIX lấy đúng IP thực từ header `X-Forwarded-For` hoặc `CF-Connecting-IP` (nếu dùng Cloudflare). |
| **Errors** | **Config `error_log` / Plugin** | APISIX cho phép tùy chỉnh trang lỗi (404, 500) thông qua cấu hình Nginx template hoặc plugin `response-rewrite`. |
| **Security.txt** | **Route (Static Response)** | Tạo một Route với URI `/.well-known/security.txt` và dùng plugin `serverless` hoặc cấu hình trả về text tĩnh trực tiếp. |

### 6. Nhóm Quản Trị & Khác

| Tính năng BunkerWeb | Giải pháp trên APISIX | Cấu hình chi tiết |
| :--- | :--- | :--- |
| **Backup** | **Etcd Snapshot** | APISIX lưu cấu hình trong **Etcd**. Backup bằng lệnh `etcdctl snapshot save`. |
| **Metrics** | **Plugin `prometheus`** | Xuất các chỉ số (request count, latency) ra định dạng Prometheus để Grafana hiển thị. |
| **Web UI** | **APISIX Dashboard** | Sử dụng APISIX Dashboard (một project riêng biệt) để quản lý cấu hình qua giao diện web trực quan. |
| **PHP / Database** | **Upstream (Backend)** | APISIX không chạy PHP hay Database. Nó đóng vai trò Proxy. Bạn cấu hình Route trỏ về server chạy PHP-FPM hoặc Database REST API. |
| **Sessions** | **Application Logic** | APISIX là Stateless. Việc quản lý session (Cookie/Redis) thường nằm ở ứng dụng Backend. Tuy nhiên, APISIX hỗ trợ Sticky Session (load balancing) hoặc `jwt-auth` để xác thực token. |

### Tóm tắt kiến trúc triển khai

Để thay thế hoàn toàn BunkerWeb, bạn sẽ triển khai mô hình sau:

1.  **Internet** --> **APISIX Gateway** (Ports 80/443).
2.  **APISIX Plugins chạy trước:**
    *   `ip-restriction` / `crowdsec` (Lọc IP).
    *   `cors`, `real-ip`.
3.  **Coraza Plugin chạy tiếp theo:**
    *   Kiểm tra payload, chặn Bot, chặn tấn công (SQLi, XSS).
4.  **APISIX Plugins chạy cuối:**
    *   `proxy-rewrite` (Sửa header).
    *   `proxy-cache` (Cache).
5.  **Upstream:** Chuyển request sạch về Backend (PHP, Node.js, v.v.).

Cách tiếp cận này mạnh mẽ hơn BunkerWeb về khả năng chịu tải (Performance) và khả năng mở rộng (Scalability), nhưng yêu cầu cấu hình thủ công nhiều hơn một chút so với giải pháp "cài là chạy" của BunkerWeb.
Dưới đây là phương án triển khai nhóm tính năng **External** (Tích hợp bên thứ 3 và Xử lý nâng cao) của BunkerWeb sang **Apache APISIX**.

Vì APISIX là một High-Performance Gateway, nó không tích hợp sẵn antivirus (nặng nề) hay logic gửi thông báo chat phức tạp trong core. Thay vào đó, chúng ta sử dụng cơ chế **Plugin**, **Serverless (Lua)** hoặc **Wasm (WebAssembly)** để đạt được tính năng tương đương.

### 1. Coraza WAF (Thay thế ModSecurity)

Đây là trái tim bảo mật của hệ thống mới. APISIX hiện đã hỗ trợ chạy Coraza thông qua WebAssembly (Wasm), cho hiệu năng cao hơn ModSecurity truyền thống.

| Tính năng BunkerWeb | Giải pháp trên APISIX | Cách thực hiện |
| :--- | :--- | :--- |
| **Coraza** | **Plugin `coraza-proxy-wasm`** | APISIX chạy Coraza dưới dạng một plugin Wasm. Bạn cần load bộ luật OWASP CRS vào cấu hình plugin. |

**Cấu hình mẫu (config.yaml):**
Bạn cần bật `wasm` trong APISIX config:
```yaml
wasm:
  plugins:
    - name: coraza-proxy-wasm
      priority: 7999
      file: /opt/apisix/wasm/coraza-proxy-wasm.wasm
```

**Kích hoạt trên Route:**
```json
{
  "plugins": {
    "coraza-proxy-wasm": {
      "conf_bot": {
        "directives_map": {
          "default": [
            "Include @crs-setup-demo-conf",
            "Include @owasp_crs/*.conf",
            "SecRuleEngine On"
          ]
        }
      }
    }
  }
}
```

---

### 2. Nhóm Quét Virus (Antivirus & Malware)

APISIX không nên trực tiếp xử lý file (sẽ làm chậm Gateway). Giải pháp chuẩn là dùng plugin để gửi request sang một service quét virus riêng hoặc dùng Lua script gọi API.

| Tính năng BunkerWeb | Giải pháp trên APISIX | Cách thực hiện |
| :--- | :--- | :--- |
| **ClamAV** | **Custom Plugin / Sidecar Service** | **Phương án tối ưu:** Dựng một container ClamAV có API (ví dụ: `clamav-rest`).<br>**APISIX:** Viết một đoạn script Lua (plugin `serverless`) chặn request upload, gửi file sang ClamAV API để check. Nếu sạch -> cho qua, nếu có virus -> trả về 403. |
| **VirusTotal** | **Plugin `serverless-pre-function`** | Tương tự ClamAV, dùng Lua script tính mã hash (MD5/SHA256) của file upload, gọi API VirusTotal kiểm tra. Nếu hash nằm trong blacklist -> Chặn. |

**Ví dụ Logic Lua cho ClamAV/VirusTotal (Plugin Serverless):**
*Lưu ý: Việc này làm tăng độ trễ (latency) khi upload file.*

```lua
-- Ví dụ concept trong serverless-pre-function
function(conf, ctx)
    local core = require("apisix.core")
    -- 1. Lấy body (file upload)
    local body = core.request.get_body()
    if not body then return end

    -- 2. Gửi sang ClamAV Service (http://clamav-service:3310/scan)
    local http = require("resty.http")
    local httpc = http.new()
    local res, err = httpc:request_uri("http://clamav-service:3310/scan", {
        method = "POST",
        body = body
    })

    -- 3. Nếu phát hiện virus (ClamAV trả về false) -> Chặn
    if res and res.body and string.find(res.body, "FOUND") then
        core.log.warn("Virus detected via ClamAV!")
        return 403, { message = "Malware Detected" }
    end
end
```

---

### 3. Nhóm Cảnh Báo (Alerting: Discord, Slack, Webhook)

BunkerWeb tự động gửi tin nhắn khi có tấn công. Trên APISIX, chúng ta có 2 cách: dùng **Logger** (ghi log rồi đẩy đi) hoặc **Serverless** (bắn notif trực tiếp khi gặp lỗi).

| Tính năng BunkerWeb | Giải pháp trên APISIX | Cách thực hiện |
| :--- | :--- | :--- |
| **Webhook** | **Plugin `http-logger`** | Cấu hình APISIX gửi toàn bộ log truy cập (hoặc chỉ log lỗi) đến một HTTP Endpoint của bạn (ELK, Splunk, hoặc custom backend xử lý alert). |
| **Discord** | **Plugin `serverless-post-function`** | Viết script Lua: Kiểm tra nếu `status == 403` (bị WAF chặn) thì gửi một POST request chứa thông tin IP, URL đến Webhook URL của Discord. |
| **Slack** | **Plugin `serverless-post-function`** | Tương tự Discord, chỉ khác định dạng JSON body gửi đi. |

**Cấu hình mẫu: Gửi cảnh báo Discord khi bị WAF chặn (Status 403)**

Sử dụng plugin `serverless-post-function` để chạy sau khi xử lý request:

```json
"plugins": {
  "serverless-post-function": {
    "phase": "log",
    "functions": [
      "return function(conf, ctx)
         local core = require('apisix.core')
         -- Chỉ gửi cảnh báo nếu status là 403 (Forbidden)
         if ctx.response.status == 403 then
            local http = require('resty.http')
            local httpc = http.new()
            
            -- Lấy thông tin kẻ tấn công
            local client_ip = core.request.header(ctx, 'X-Forwarded-For') or ctx.var.remote_addr
            local uri = ctx.var.uri
            
            -- Payload cho Discord
            local payload = {
                content = '🚨 **SECURITY ALERT** 🚨\\n**IP:** ' .. client_ip .. '\\n**URI:** ' .. uri .. '\\n**Action:** BLOCKED (403)'
            }
            
            local cjson = require('cjson')
            -- Thay URL bên dưới bằng Webhook Discord của bạn
            httpc:request_uri('https://discord.com/api/webhooks/YOUR_ID/YOUR_TOKEN', {
                method = 'POST',
                body = cjson.encode(payload),
                headers = {
                    ['Content-Type'] = 'application/json'
                }
            })
         end
      end"
    ]
  }
}
```

### Tổng kết kiến trúc thay thế

Để thay thế trọn vẹn các tính năng "External" này của BunkerWeb, bạn cần xây dựng hệ sinh thái quanh APISIX như sau:

1.  **APISIX + Coraza Wasm:** Xử lý chặn tấn công (WAF).
2.  **Alerting Script (Lua):** Nhúng vào APISIX để bắn thông báo về Discord/Slack khi Coraza trả về 403.
3.  **Security Sidecar (ClamAV Container):** Chạy một container ClamAV riêng biệt trong cùng mạng Docker/K8s.
4.  **Upload Scanner Script (Lua):** Nhúng vào APISIX (chỉ áp dụng cho các URL upload file) để gọi sang ClamAV Sidecar hoặc VirusTotal API trước khi cho phép request đi tiếp vào backend.
Dưới đây là bảng giải pháp thay thế các tính năng **BunkerWeb PRO (Trả phí)** bằng **Apache APISIX + Coraza (Mã nguồn mở/Miễn phí)**.

Các tính năng PRO này tập trung vào Vận hành (Ops), Giám sát (Monitoring) và Quản lý nâng cao. Với APISIX, bạn có thể tự xây dựng chúng bằng các plugin có sẵn hoặc kết hợp với các công cụ DevOps phổ biến.

### 1. Nhóm Bảo Vệ & Chống Tấn Công (Anti-DDoS)

BunkerWeb PRO cung cấp module chống DDoS nâng cao. Trong APISIX, bạn kết hợp nhiều plugin để tạo thành lớp khiên nhiều tầng.

| Tính năng PRO | Giải pháp trên APISIX | Chi tiết thực hiện |
| :--- | :--- | :--- |
| **Anti-DDoS** | **Plugin `limit-conn`, `limit-req`, `limit-count`** | **Layer 7 DDoS Protection:**<br>1. **`limit-conn`**: Giới hạn số kết nối đồng thời từ 1 IP (VD: tối đa 10 conn/IP).<br>2. **`limit-req`**: Giới hạn tốc độ request (VD: 20 req/giây) dùng thuật toán Leaky Bucket.<br>3. **`limit-count`**: Giới hạn cứng trong một khoảng thời gian (VD: tối đa 1000 req/giờ).<br><br>**Lưu ý:** APISIX xử lý ở tầng Ứng dụng. Để chống DDoS tầng mạng (Layer 3/4 - SYN Flood), bạn cần cấu hình thêm ở firewall hệ điều hành (iptables/nftables) hoặc Cloud Firewall (AWS Shield/Cloudflare). |

### 2. Nhóm Sao Lưu & Di Chuyển (Backup & Migration)

BunkerWeb lưu cấu hình trong Database/File. APISIX lưu cấu hình trong **Etcd**. Do đó, chiến lược sao lưu sẽ xoay quanh Etcd.

| Tính năng PRO | Giải pháp trên APISIX | Chi tiết thực hiện |
| :--- | :--- | :--- |
| **Backup S3** | **Shell Script + Etcd Snapshot** | APISIX không có plugin backup S3 nội tại (vì nó là Gateway, không phải tool backup).<br>**Cách làm:**<br>1. Viết script `cronjob` chạy hàng ngày.<br>2. Lệnh 1: `etcdctl snapshot save backup.db` (Dump cấu hình APISIX).<br>3. Lệnh 2: Dùng `aws s3 cp` hoặc `minio-client` để đẩy file `backup.db` lên S3.<br>Đây là giải pháp chuẩn DevOps, miễn phí và linh hoạt hơn. |
| **Migration** | **Export/Import Etcd hoặc Declarative Config** | **Cách 1 (Thủ công):** Copy file snapshot `backup.db` từ server cũ sang server mới và restore vào Etcd.<br>**Cách 2 (GitOps - Khuyên dùng):** Sử dụng chế độ **Standalone Mode** của APISIX. Cấu hình nằm trong file `apisix.yaml`. Khi muốn migrate, chỉ cần copy file này sang server mới là xong ngay lập tức. |

### 3. Nhóm Giám Sát & Báo Cáo (Monitoring & Reporting)

Đây là điểm mạnh của APISIX khi kết hợp với hệ sinh thái Cloud-Native (Prometheus/Grafana).

| Tính năng PRO | Giải pháp trên APISIX | Chi tiết thực hiện |
| :--- | :--- | :--- |
| **Monitoring** | **APISIX Dashboard + Health Checks** | **APISIX Dashboard:** Giao diện web (miễn phí) hiển thị trạng thái các Route/Upstream.<br>**Health Checks:** Cấu hình trong Upstream để APISIX tự động kiểm tra backend (Active check). Nếu backend chết, APISIX sẽ tự ngắt traffic và báo lỗi. |
| **Prometheus Exporter** | **Plugin `prometheus`** | Đây là tính năng có sẵn miễn phí trong APISIX (trong khi BunkerWeb tính phí).<br>**Cấu hình:** Bật plugin `prometheus` trong `config.yaml`.<br>**Kết quả:** APISIX mở port (thường là 9091) `/apisix/prometheus/metrics`. Bạn trỏ Prometheus server vào đây để lấy dữ liệu. |
| **Reporting** | **Grafana / ELK Stack** | APISIX không tự tạo file PDF báo cáo.<br>**Giải pháp:**<br>1. Dùng plugin `prometheus` đẩy metrics sang Grafana.<br>2. Dùng plugin `http-logger` hoặc `kafka-logger` đẩy log sang ELK (Elasticsearch/Kibana).<br>3. Cấu hình **Grafana Reporting** (hoặc Kibana Reporting) để tự động gửi email báo cáo PDF hàng tuần từ các dashboard này. |

### 4. Nhóm Quản Lý Người Dùng (User Manager)

BunkerWeb có module quản lý user nội bộ. APISIX tiếp cận theo hướng hiện đại hơn: Tích hợp với các Identity Provider (IdP) bên ngoài hoặc quản lý Consumer.

| Tính năng PRO | Giải pháp trên APISIX | Chi tiết thực hiện |
| :--- | :--- | :--- |
| **User Manager** | **Plugin `openid-connect` (OIDC) hoặc `jwt-auth`** | **Phương án chuyên nghiệp (Nên dùng):**<br>Dựng **Keycloak** (Open Source Identity Server).<br>- Keycloak quản lý user, password, phân quyền, nhóm, 2FA.<br>- APISIX dùng plugin `openid-connect` để xác thực với Keycloak. Đây là mô hình chuẩn doanh nghiệp thay vì quản lý user thủ công trên Gateway.<br><br>**Phương án đơn giản:**<br>Dùng plugin `basic-auth` hoặc `key-auth`. Tạo các object `Consumer` trong APISIX tương ứng với từng user. |

### Tổng hợp cấu hình mẫu cho các tính năng "PRO"

**1. Chống DDoS (Rate Limiting) cho một Route:**
```json
{
  "plugins": {
    "limit-req": {
      "rate": 10,
      "burst": 5,
      "rejected_code": 503,
      "key": "remote_addr"
    },
    "limit-conn": {
      "conn": 10,
      "burst": 5,
      "default_conn_delay": 0.1,
      "key": "remote_addr"
    }
  }
}
```

**2. Monitoring (Prometheus):**
Trong `config.yaml`:
```yaml
plugin_attr:
  prometheus:
    export_addr:
      ip: "0.0.0.0"
      port: 9091
```

**3. User Manager (Kết nối Keycloak miễn phí):**
```json
{
  "plugins": {
    "openid-connect": {
      "client_id": "apisix-client",
      "client_secret": "your-secret",
      "discovery": "https://your-keycloak-server/realms/master/.well-known/openid-configuration",
      "scope": "openid profile",
      "bearer_only": false,
      "redirect_uri": "https://your-domain.com/callback"
    }
  }
}
```

### Kết luận

Để đạt được các tính năng **PRO** của BunkerWeb mà không mất phí với **APISIX**, bạn cần:

1.  **Ops:** Viết script backup Etcd đẩy lên S3.
2.  **Monitoring:** Dựng thêm **Prometheus + Grafana** (Stack giám sát tiêu chuẩn).
3.  **Auth:** Dựng thêm **Keycloak** (nếu cần quản lý user phức tạp) hoặc dùng `Consumer` của APISIX.
4.  **Security:** Cấu hình kỹ plugin `limit-*` và Coraza WAF.

Giải pháp này tuy cần công sức thiết lập ban đầu nhiều hơn ("Setup") nhưng lại hoàn toàn miễn phí ("Free") về mặt bản quyền phần mềm và mạnh mẽ hơn về khả năng mở rộng.
Dưới đây là hướng dẫn **cực kỳ chi tiết** về cách triển khai hai tính năng **Backup S3** và **Migration** cho Apache APISIX. Đây là cách làm chuẩn trong môi trường Production (DevOps), giúp bạn tiết kiệm chi phí mua bản quyền nhưng vẫn đảm bảo an toàn dữ liệu tuyệt đối.

---

# PHẦN 1: BACKUP S3 TỰ ĐỘNG (Shell Script + Cronjob)

Vì APISIX lưu trữ toàn bộ cấu hình (Routes, Upstreams, Plugins, Certs) trong **Etcd**, nên việc backup APISIX chính là backup Etcd.

### Chuẩn bị môi trường
1.  **Etcdctl:** Công cụ dòng lệnh để tương tác với Etcd (thường đã cài sẵn khi cài Etcd, hoặc cài thêm bằng `apt install etcd-client`).
2.  **AWS CLI:** Công cụ để upload file lên S3 (hoặc MinIO, DigitalOcean Spaces, Wasabi...).

### Bước 1: Cài đặt và cấu hình AWS CLI
```bash
# Cài đặt AWS CLI (Ubuntu/Debian)
sudo apt-get update
sudo apt-get install awscli -y

# Cấu hình thông tin S3 (Access Key, Secret Key)
aws configure
# Nhập Access Key ID: [Paste key của bạn]
# Nhập Secret Access Key: [Paste secret của bạn]
# Nhập Region: us-east-1 (hoặc region của bucket)
# Nhập Output format: json
```

### Bước 2: Viết Script Backup tự động
Tạo một file script, ví dụ: `/opt/apisix-backup.sh`.

```bash
#!/bin/bash

# --- CẤU HÌNH ---
BACKUP_DIR="/var/backups/apisix"
S3_BUCKET="s3://ten-bucket-cua-ban/apisix-backups"
TIMESTAMP=$(date +"%Y-%m-%d_%H-%M-%S")
FILENAME="etcd-snapshot-$TIMESTAMP.db"
# Nếu dùng S3 Compatible (MinIO, Wasabi), bỏ comment dòng dưới và sửa URL
# ENDPOINT_URL="--endpoint-url=https://s3.wasabisys.com" 

# 1. Tạo thư mục backup nếu chưa có
mkdir -p $BACKUP_DIR

# 2. Thực hiện Snapshot Etcd
# Lưu ý: Nếu Etcd có bật TLS, cần thêm cert/key vào lệnh bên dưới
export ETCDCTL_API=3
echo "⏳ Đang tạo snapshot Etcd..."
etcdctl snapshot save $BACKUP_DIR/$FILENAME

# 3. Nén file (Tiết kiệm dung lượng & băng thông)
gzip $BACKUP_DIR/$FILENAME
COMPRESSED_FILE="$FILENAME.gz"

# 4. Upload lên S3
echo "☁️ Đang upload lên S3..."
aws s3 cp $BACKUP_DIR/$COMPRESSED_FILE $S3_BUCKET/$COMPRESSED_FILE $ENDPOINT_URL

# 5. Kiểm tra kết quả
if [ $? -eq 0 ]; then
    echo "✅ Backup thành công: $COMPRESSED_FILE"
    # (Tùy chọn) Xóa file local sau khi upload xong để tiết kiệm ổ cứng
    rm $BACKUP_DIR/$COMPRESSED_FILE
    
    # (Tùy chọn) Gửi thông báo về Discord/Slack tại đây (dùng curl)
else
    echo "❌ Backup thất bại!"
fi
```

**Cấp quyền thực thi cho script:**
```bash
chmod +x /opt/apisix-backup.sh
```

### Bước 3: Hẹn giờ chạy hàng ngày (Cronjob)
Mở trình chỉnh sửa cron:
```bash
crontab -e
```
Thêm dòng sau để chạy backup vào **02:00 sáng hàng ngày**:
```bash
0 2 * * * /bin/bash /opt/apisix-backup.sh >> /var/log/apisix-backup.log 2>&1
```

---

# PHẦN 2: MIGRATION (Di chuyển Server)

Khi bạn muốn chuyển hệ thống sang server mới, hoặc phục hồi sau thảm họa, bạn có 2 cách tiếp cận.

## CÁCH 1: Stateful Migration (Dùng file Backup Etcd)
*Dành cho trường hợp bạn muốn phục hồi chính xác trạng thái từ file backup ở Phần 1.*

**Quy trình:**
1.  Tải file backup từ S3 về Server mới: `backup.db.gz`.
2.  Giải nén: `gunzip backup.db.gz`.
3.  Dừng dịch vụ Etcd và APISIX trên server mới.
4.  Chạy lệnh Restore:

```bash
# Xóa dữ liệu etcd cũ (nếu có)
rm -rf /var/lib/etcd/default.etcd

# Restore từ file snapshot
export ETCDCTL_API=3
etcdctl snapshot restore backup.db \
  --data-dir=/var/lib/etcd/default.etcd

# Phân quyền lại cho user etcd (quan trọng)
chown -R etcd:etcd /var/lib/etcd
```
5.  Khởi động lại Etcd và APISIX. Toàn bộ cấu hình cũ sẽ hiện lại.

---

## CÁCH 2: GitOps / Standalone Mode (Khuyên dùng - Chuẩn DevOps)
*Đây là cách "PRO" thực sự. Thay vì phụ thuộc vào Database (Etcd), bạn lưu cấu hình trong file YAML (như BunkerWeb). Cách này giúp việc di chuyển server chỉ đơn giản là Copy & Paste file.*

### Cơ chế hoạt động:
APISIX sẽ đọc file `apisix.yaml` thay vì kết nối tới Etcd.

### Bước 1: Cấu hình APISIX sang chế độ Standalone
Mở file `conf/config.yaml` của APISIX và sửa:

```yaml
deployment:
  role: data_plane
  role_data_plane:
    config_provider: yaml  # Đổi từ etcd sang yaml
```

### Bước 2: Tạo file cấu hình định danh (`conf/apisix.yaml`)
Bạn khai báo Routes, Upstreams, Plugins trực tiếp vào file này.

**Ví dụ nội dung file `apisix.yaml`:**
```yaml
routes:
  -
    id: 1
    uri: /hello
    upstream:
      nodes:
        "127.0.0.1:1980": 1
      type: roundrobin
    plugins:
      limit-count:
        count: 2
        time_window: 60
        rejected_code: 503
#END
```

### Bước 3: Quy trình Migration (Di chuyển)
Khi bạn muốn chuyển sang server mới, quy trình cực kỳ đơn giản:

1.  **Tại Server Cũ:** Bạn đã có file `apisix.yaml`.
2.  **Tại Server Mới:** Cài đặt APISIX mới tinh.
3.  **Hành động:** Copy file `apisix.yaml` từ cũ sang mới (vào thư mục `conf/`).
4.  **Khởi động:** Restart APISIX.
    *   Lệnh: `apisix reload`
5.  **Xong!** Server mới đã có cấu hình y hệt server cũ.

### Ưu điểm của Cách 2 (GitOps):
*   **Version Control:** Bạn có thể lưu file `apisix.yaml` lên GitHub/GitLab. Ai sửa gì đều lưu lại lịch sử.
*   **Không sợ chết DB:** Không cần lo backup Etcd, vì file cấu hình nằm ngay trong code.
*   **Đồng bộ:** Dễ dàng triển khai 10 server APISIX giống hệt nhau bằng cách copy file này (dùng Ansible/Docker).

### Tóm tắt lựa chọn
*   Dùng **Cách 1 (Backup S3 + Etcd Restore)** nếu bạn hay dùng Dashboard để chỉnh sửa cấu hình bằng tay (Click chuột).
*   Dùng **Cách 2 (Standalone YAML)** nếu bạn muốn quản lý cấu hình bằng Code, không muốn phụ thuộc database, và muốn di chuyển server nhanh nhất.
