# MỞ RỘNG: TRIỂN KHAI KẾT HỢP GRAVITYZONE VÀ SPLUNK

## 1. GIỚI THIỆU

Splunk là một giải pháp Quản lý Thông tin và Sự kiện Bảo mật (SIEM) mạnh mẽ, được thiết kế để cung cấp thông tin chi tiết theo thời gian thực về các mối đe dọa và sự cố bảo mật. [Xem thêm về Splunk](https://www.splunk.com/en_us/blog/learn/what-splunk-does.html).


Splunk này cho phép các tổ chức thu thập, phân tích và trực quan hóa dữ liệu do máy tạo ra từ GravityZone, từ đó giúp phát hiện và ứng phó với các mối đe dọa bảo mật một cách nhanh chóng.

## 2. TRIỂN KHAI

### 2.1. MÔ HÌNH MẠNG

Mô hình mạng cho phần mở rộng này gồm:

* 1 máy Windows Server 2022 làm DC, có kết nối ra Internet.
* 1 máy Windows 10 làm Endpoint, join domain tạo bởi DC, có DNS là IP của DC.

![](../gallery/Extend_diagram.drawio.svg)

Cả 2 máy để đã cài BEST và Splunk Universal Forwarder, kết nối thành công và xuất hiện trên Console của GravityZone và Splunk Cloud.

![alt text](../gallery/2026-12-27_15-05.png)

![alt text](../gallery/2026-12-27_14-54.png)

### 2.2. Cài đặt GravityZone Event Push Service đến Splunk HTTP Event Collector

* Trên Splunk, tải Bitdefender Gravityzone Add-on for Splunk. Sau đó tạo Token HTTP Event Collector, gắn `bitdefender:gz` để nhận event.

* Trên GravityZone, tạo 1 API key, chọn Event Push Service. Copy API key và API url.

Chạy script Powershell từ bất kỳ máy nào có kết nối Internet:

```powershell
$apiKey    = "..."
$stackName = "..."       # VD: prd-p-abc123
$hecToken  = "..."

$hecUrl = "https://$stackName.splunkcloud.com:8088/services/collector"

# ===== GỌI API BITDEFENDER GRAVITYZONE =====
$apiUrl = "https://cloudap.gravityzone.bitdefender.com/api/v1.0/jsonrpc/push"

$auth = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("${apiKey}:"))
$headers = @{
    "Authorization" = "Basic $auth"
    "Content-Type"  = "application/json"
}

$body = @{
    jsonrpc = "2.0"
    method  = "setPushEventSettings"
    params  = @{
        status      = 1
        serviceType = "splunk"
        serviceSettings = @{
            url                        = "https://$stackName.splunkcloud.com:8088/services/collector"
            splunkAuthorization        = "Splunk $hecToken"
            requireValidSslCertificate = $false
        }
        subscribeToEventTypes = @{
            "av"                    = $true
            "aph"                   = $true
            "fw"                    = $true
            "uc"                    = $true
            "dp"                    = $true
            "hd"                    = $true
            "antiexploit"           = $true
            "ransomware-mitigation" = $true
            "new-incident"          = $true
            "network-monitor"       = $true
        }
    }
    id = "1"
} | ConvertTo-Json -Depth 5

$response = Invoke-RestMethod -Uri $apiUrl -Method Post -Headers $headers -Body $body
$response | ConvertTo-Json -Depth 5
```

Đọc tài liệu hướng dẫn chính thức:

* [Splunk](https://www.bitdefender.com/business/support/en/77211-171475-splunk.html)
* [Integrate GravityZone Cloud with Splunk](https://www.bitdefender.com/business/support/en/77209-247057-integrate-gravityzone-cloud-platform-with-splunk.html)

### 2.3. Test với kịch bản đơn giản

Tạo cảnh báo giả với EICAR:

```powershell
Set-Content -Path "$env:USERPROFILE\Desktop\eicar.txt" -Value 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*'
```

GravityZone nhận ra và chặn ngay:

![alt text](../gallery/2026-12-27_14-55.png)

Trên Splunk: Query trong Search & Reporting:

```
index=main sourcetype="bitdefender:gz"
```

Kết quả:

![alt text](../gallery/2026-12-27_15-00.png)

=> GravityZone gửi sự kiện thành công. Splunk nhận được và làm giàu sự kiện.

## 3. HƯỚNG PHÁT TRIỂN

* Khi nâng lên các gói Enterprise với các tính năng về EDR, GravityZone có thể gửi các Telemetry thô mà chưa đủ để kích hoạt cảnh báo, sang cho Splunk liên kết với các event khác, giúp kiểm soát và phát hiện tốt hơn. [Xem thêm tại đây](https://www.bitdefender.com/business/support/en/77209-342928-security-telemetry.html).

* Các kịch bản nâng cao hơn có thể triển khai:
  * Di chuyển ngang (Lateral Movement) bằng công cụ hợp pháp từ Endpoint sang DC: Kẻ tấn công đã có quyền trên WIN10-EP01 và dùng công cụ có sẵn của Windows để đăng nhập và chạy lệnh trên DC01 mà không thả file virus.
  * Leo thang đặc quyền trên DC01: Sau khi phát sinh một sự kiện bất thường trên WIN10-EP01, kẻ tấn công đăng nhập vào DC01, âm thầm tạo một tài khoản mới (backdoor_user) rồi thêm nó vào nhóm Domain Admins.
  * ...