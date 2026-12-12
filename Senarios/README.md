# XÂY DỰNG CÁC KỊCH BẢN KIỂM THỬ

## 1. KỊCH BẢN 1: RANSOMWARE MITIGATION

Kiểm thử khả năng phát hiện, chặn và khôi phục ransomware trên Windows 10

### Môi trường

* Hệ điều hành: Windows 10 (VM)
* Agent: Bitdefender Endpoint Security Tools (cài full modules)
* Policy: Đầy đủ (Antimalware, HyperDetect, Advanced Threat Control, Ransomware Mitigation, Fileless Attack Protection…)

### Mục tiêu kiểm thử

* Xác minh agent phát hiện hành vi mã hóa file của ransomware.
* Xác minh khả năng chặn quá trình mã hóa.
* Xác minh tính năng Ransomware Mitigation có tự động khôi phục file bị mã hóa hay không.
* Kiểm tra alert/incident xuất hiện trên GravityZone Control Center.

### Điều kiện tiên quyết

* Agent đã được cài đặt đầy đủ và trạng thái Protected.
* Policy đã bật:
  * Antimalware → On-Access + On-Execute
  * HyperDetect
  * Advanced Threat Control (ATC)
  * Ransomware Mitigation
* Tạo thư mục test: `C:\RansomTest\` và bỏ vào khoảng 20 - 30 file (docx, xlsx, pdf, jpg, txt…).
* Tắt Windows Defender (nếu còn) để tránh xung đột.
* Ghi nhận hash của một số file quan trọng trước khi test.

### Các bước thực hiện

**Bước 1: Kiểm tra trạng thái ban đầu**

* Vào GravityZone → Network → chọn máy test → xem trạng thái agent và policy.  
* Chạy Full Scan một lần để đảm bảo máy sạch.

**Bước 2: Thực hiện tấn công ransomware**

* Sử dụng sample ransomware đã được phân tích (ví dụ WannaCry biến thể đã disable, hoặc mẫu từ MalwareBazaar) trong môi trường cô lập.  
* Thực thi sample và để nó mã hóa thư mục test.

**Bước 3: Quan sát phản ứng của agent**

* Quan sát popup trên máy endpoint (nếu có).  
* Kiểm tra Process bị kill `/ file` bị đưa vào Quarantine.  
* Kiểm tra thư mục `C:\\RansomTest\\` xem file có bị mã hóa không, và có được khôi phục không.

**Bước 4: Kiểm tra trên GravityZone Console**

* Vào **Incidents** hoặc **Reports** → tìm sự kiện ransomware.  
* Kiểm tra chi tiết: Process name, file bị ảnh hưởng, hành động đã thực hiện (Block / Quarantine / Restore).  
* Xem Timeline / Attack visualization (nếu có).

**Bước 5: Kiểm tra khả năng khôi phục**

* Nếu Ransomware Mitigation hoạt động → file trong `C:\\RansomTest\\` phải được khôi phục về trạng thái ban đầu.  
* So sánh hash file trước và sau.

### Kết quả mong đợi

* Phát hiện hành vi mã hóa  
* Process bị terminate  
* Files ít hoặc không bị mã hóa  
* File được khôi phục tự động  
* Có Incident / Alert xuất hiện  
* Ảnh hưởng hệ thống: CPU/RAM tăng tạm thời, không crash


Xem phần thực hiện kịch bản tại [Thực hiện kịch bản 1](./Senario1/README.md).

## 2. KỊCH BẢN 2: BẢO VỆ WEB: ANTI-PHISHING, WEB THREAT PROTECTION, WEB ACCESS CONTROL

Kiểm thử khả năng phát hiện, ngăn chặn lừa đảo (Anti-phishing), mối đe dọa web (Web Threat Protection) và kiểm soát truy cập trang web (Web Access Control/Content Control) trên Windows 10

### Môi trường

* Hệ điều hành: Windows 10 (VM)
* Có kết nối Internet
* Agent: Bitdefender Endpoint Security Tools (cài full modules)
* Policy: Kích hoạt đầy đủ các tính năng bảo vệ web:
  * Anti-Phishing: Scan HTTP/HTTPS, chặn Phishing và Fraud
  * Web Threat Protection: Scan HTTP/HTTPS, Search Advisor
  * Web Access Control: Chặn danh mục Gambling, Adult, Games hoặc URL cụ thể

### Mục tiêu kiểm thử

* Xác minh agent phát hiện Web Access Control và thực thi chính sách cấm/cảnh báo.
* Kiểm tra màn hình chặn (Block Page) trên trình duyệt.
* Kiểm tra cảnh báo và ghi nhận nhật ký trên GravityZone Control Center.

### Điều kiện tiên quyết

* Agent đã được cài đặt đầy đủ và trạng thái Protected.
* Policy bảo vệ web đã được áp dụng xuống máy test Windows 10.
* Tắt tiện ích mở rộng chặn quảng cáo hoặc chặn web thứ ba trên trình duyệt.
* Cài chứng thư Bitdefender trong trình duyệt/hệ thống để quét lưu lượng HTTPS.

### Các bước thực hiện

**Bước 1: Kiểm tra trạng thái ban đầu**

* Vào GravityZone → Network → chọn máy Windows 10 → kiểm tra policy đã áp dụng đủ Network Protection.
* Mở trình duyệt Chrome/Edge/Firefox để xác nhận kết nối mạng bình thường.

**Bước 2: Kiểm thử Anti-Phishing và Web Threat Protection**

* Truy cập URL lừa đảo mẫu.
* Truy cập URL chứa mã độc mẫu.
* Thử tải một tập tin thử nghiệm chứa mã độc qua HTTP/HTTPS.

**Bước 3: Kiểm thử Web Access Control**

* Truy cập trang thuộc danh mục bị cấm trong Policy.
* Kiểm tra truy cập danh mục cấm trong các khung giờ khác nhau nếu có chính sách theo thời gian.

**Bước 4: Quan sát phản ứng của agent**

* Xác nhận trình duyệt chuyển sang trang báo chặn của Bitdefender.
* Xác minh lý do hiển thị: Malicious Site, Phishing Site hoặc Category Blocked.
* Xác minh luồng tải file độc hại bị hủy bỏ ở cấp độ mạng.

**Bước 5: Kiểm tra trên GravityZone Console**

* Vào **Incidents** hoặc **Reports → Security Events / Web Threat**.
* Kiểm tra URL bị chặn, IP/Domain, loại đe dọa, trình duyệt và user thực hiện.

### Kết quả mong đợi

* Trình duyệt bị chặn khi truy cập trang Phishing hoặc trang độc hại.
* Web Access Control chặn đúng danh mục và URL theo policy.
* Tập tin độc hại không được tải xuống máy endpoint.
* Nhật ký sự kiện ghi đầy đủ URL và loại đe dọa trên GravityZone.
* Hệ thống không crash; CPU/RAM tăng nhẹ khi giải mã HTTPS.

Xem phần thực hiện kịch bản tại [Thực hiện kịch bản 2](./Senario2/README.md).

## 3. KỊCH BẢN ĐẶC BIỆT: CLOUD SANDBOX ANALYZER

Kiểm thử khả năng trích xuất, tải lên và phân tích chuyên sâu các tập tin đáng nghi qua Cloud Sandbox Analyzer trên Windows 10 và GravityZone Console

### Môi trường

* Hệ điều hành: Windows 10 (VM)
* Có kết nối Internet
* Agent: Bitdefender Endpoint Security Tools (cài full modules)
* Policy: Bật Sandbox Analyzer ở chế độ Automatic Submission hoặc On-Execution Submission

### Mục tiêu kiểm thử

* Xác minh agent phát hiện và gửi tập tin thực thi lạ/chưa rõ nguồn gốc lên Cloud Sandbox Analyzer.
* Kiểm tra cơ chế chặn hoặc hoãn thi hành tập tin trong khi chờ kết quả.
* Kiểm tra Sandbox Report với Threat Score, hành vi thực thi, biểu đồ tiến trình và MITRE ATT&CK mapping.
* Xác minh hành động Clean cho phép chạy; Malicious sẽ chặn, cách ly hoặc xóa.

### Điều kiện tiên quyết

* Agent ở trạng thái Protected và kết nối tới Bitdefender Cloud.
* Policy đã bật Sandbox Analyzer.
* Tránh tập tin đã có hash/signature nổi tiếng; sử dụng mẫu nhẹ dưới 10 MB.
* Chuẩn bị tập tin thực thi mới/lạ hoặc tài liệu Macro `.docm`, `.xlsm` thử nghiệm.
* Có thể chuẩn bị EICAR hoặc mã độc test đã nén/đổi tên để tránh bị chặn ngay từ signature.

### Các bước thực hiện

**Bước 1: Kiểm tra trạng thái ban đầu**

* Vào GravityZone **Sandbox Analyzer** để kiểm tra cấu hình Submit files automatically và Action configuration.
* Xác nhận dịch vụ Agent đang hoạt động bình thường trên Windows 10.

**Bước 2: Kích hoạt gửi mẫu**

* Automatic/On-Execution: chép và thực thi tập tin mẫu trên máy test.
* Manual Submission: tải tập tin đáng nghi trực tiếp trong GravityZone Console.

**Bước 3: Quan sát phản ứng của agent**

* Quan sát thông báo khi tập tin được gửi phân tích.
* Kiểm tra tập tin có bị hoãn khởi chạy bằng Deny Execution/Sandbox Pending hay không.

**Bước 4: Kiểm tra báo cáo trên GravityZone Console**

* Mở báo cáo trong **Sandbox Analyzer → Analysis Decisions / Reports**.
* Kiểm tra Threat Score, Verdict, Behavior Graph và MITRE ATT&CK mapping.

**Bước 5: Kiểm tra hành động xử lý sau phân tích**

* Verdict Malicious: xác minh tập tin bị chặn, xóa hoặc đưa vào Quarantine.
* Verdict Clean: xác minh tập tin được giải phóng và khởi chạy bình thường.

### Kết quả mong đợi

* Tập tin nghi ngờ được đẩy lên Cloud Sandbox thành công.
* Tiến trình đáng nghi bị ngăn thực thi trong thời gian chờ kết quả.
* Console trả về báo cáo đầy đủ Threat Score, biểu đồ hành vi và MITRE ATT&CK.
* Hành động xử lý khớp với kết luận Sandbox.
* Quá trình phân tích không treo endpoint hoặc tạo ảnh hưởng đáng kể đến băng thông.

Xem phần thực hiện kịch bản tại [Thực hiện kịch bản 3](./Senario3/README.md).

## 4. KỊCH BẢN: FIREWALL - KIỂM SOÁT KẾT NỐI MẠNG

Kiểm thử khả năng ngăn chặn các cuộc dò quét cổng (Port Scan) và Ping (ICMP) trái phép vào máy trạm Windows 10

### Môi trường

* Hai máy ảo:
  * Nạn nhân: Windows 10 (IP 192.168.192.10) 
  * Máy tấn công: Kali Linux (IP 192.168.192.99).
* Cả hai máy nằm trong cùng mạng LAN.
* Agent: Bitdefender Endpoint Security Tools đầy đủ module.
* Policy: Kích hoạt Firewall và Network Attack Defense.

### Mục tiêu kiểm thử

* Xác minh Firewall thay thế hoặc bổ sung tường lửa mặc định của Windows.
* Kiểm tra khả năng chặn Ping ICMP và dò quét cổng.
* Phân tích log cảnh báo trên GravityZone Control Center.

### Điều kiện tiên quyết

* Agent đã cài trên Windows 10 và đang online trên Console.
* Tắt Windows Defender Firewall để tránh xung đột.
* Policy cấu hình quy tắc Inbound Deny ICMP và chống Port Scan.
* Policy đã áp dụng thành công xuống máy Windows 10.

### Các bước thực hiện

**Bước 1: Kiểm tra trạng thái ban đầu**

* Trên máy nạn nhân, chạy `ipconfig` để xác nhận địa chỉ IP.

**Bước 2: Kiểm thử Ping**

* Từ máy tấn công chạy `ping 192.168.192.10 -t`.

**Bước 3: Kiểm thử cổng 3389**

* Chạy nmap với mục tiêu là máy nạn nhân.

**Bước 4: Kiểm tra log trên GravityZone**

* Vào **Reports** hoặc **Network Incidents** để xem sự kiện chặn.
* Xác minh IP nguồn, IP đích, giao thức/cổng và hành động Blocked.

### Kết quả mong đợi

* Ping liên tục trả `Request timed out`.
* Thực hiện dò quét thất bại.
* Endpoint có thể hiển thị thông báo chặn kết nối không hợp lệ.
* Console ghi nhận Firewall Rule đã chặn IP nguồn của máy tấn công.

Xem phần thực hiện kịch bản tại [Thực hiện kịch bản 4](./Senario4/README.md).

## 5. KỊCH BẢN: HYPERDETECT - NGĂN CHẶN MÃ ĐỘC ZERO-DAY (FILELESS ATTACK)

Kiểm thử khả năng nhận diện và chặn các cuộc tấn công không tệp (Fileless) bằng công nghệ Machine Learning

### Môi trường

* Hệ điều hành: Windows 10 (VM)
* Máy ảo có kết nối Internet.
* Agent: Bitdefender Endpoint Security Tools, đã cập nhật signature mới nhất.
* Policy: Bật HyperDetect, Fileless Attack Protection và Advanced Threat Control.

### Mục tiêu kiểm thử

* Chứng minh khả năng phát hiện bằng HyperDetect so với Antivirus truyền thống.
* Xác minh agent phát hiện script độc hại thực thi trên RAM mà không tạo file `.exe`.
* Kiểm tra khả năng tự động ngắt tiến trình PowerShell bị lợi dụng.
* Xem chuỗi tấn công (Kill Chain) trên GravityZone Control Center.

### Điều kiện tiên quyết

* Agent đã cài và kết nối với Console.
* Bật HyperDetect, đặt Targeted Attacks và Suspicious Network Traffic ở mức Aggressive; Action là Block.
* Chuẩn bị script PowerShell an toàn mô phỏng tải payload hoặc kết nối C&C.

### Các bước thực hiện

**Bước 1: Kiểm tra trạng thái ban đầu**

* Khởi động Windows 10 và mở Windows PowerShell bằng quyền Administrator.

**Bước 2: Thực thi script giả lập fileless**

* Chạy đoạn mã mô phỏng tải payload trực tiếp vào RAM mà không tạo file thực thi.
* Có thể dùng lệnh Invoke-WebRequest/EICAR trong môi trường cô lập; không dùng mã độc thật.

**Bước 3: Quan sát phản ứng**

* Kiểm tra script có bị từ chối hoặc PowerShell có bị đóng đột ngột hay không.
* Quan sát thông báo Threat blocked của Bitdefender Agent.

**Bước 4: Kiểm tra trên GravityZone Console**

* Vào **Incidents → Endpoint Security**.
* Kiểm tra mức độ Incident và Root Cause Analysis (Kill Chain).

### Kết quả mong đợi

* Lệnh không thể thực thi thành công; PowerShell báo lỗi hoặc bị đóng.
* Agent hiển thị cảnh báo mô-đun bắt được là HyperDetect/Fileless Attack.
* Console ghi nhận Incident High/Critical và chỉ ra `powershell.exe` trong chuỗi tấn công.
* Không sử dụng mã độc thật hoặc chương trình thực thi ransomware ngoài môi trường lab.

Xem phần thực hiện kịch bản tại [Thực hiện kịch bản 5](./Senario5/README.md).

## 6. KỊCH BẢN: NETWORK ATTACK DEFENSE

Kiểm thử khả năng phát hiện và chặn tấn công mạng (brute-force) giữa các thiết bị trong lab.

### Môi trường

* Hệ điều hành: Ubuntu Server (VM)
* Agent: Bitdefender Endpoint Security Tools for Linux
* Policy: Antimalware, Advanced Threat Control và Network Attack Defense
* Máy tấn công Kali Linux, có `hydra`.

### Mục tiêu kiểm thử

* Xác minh Network Attack Defense phát hiện brute-force SSH/RDP.
* Xác minh IP tấn công bị chặn tạm thời hoặc kết nối bị cắt.
* So sánh khả năng phát hiện và ghi nhận sự kiện giữa endpoint Windows và Linux.

### Điều kiện tiên quyết

* BEST đã cài trên cả các máy, trạng thái Protected.
* Network Attack Defense được bật với mức aggression mặc định hoặc Aggressive.
* Ubuntu Server đang chạy `sshd`; `ufw` ở trạng thái tắt.
* Ghi nhận cấu hình firewall/NAD ban đầu và chụp snapshot các VM.

### Các bước thực hiện

**Bước 1: Kiểm tra trạng thái ban đầu**

* Xác nhận mỗi máy đang online và Policy đã Applied.
* Kiểm tra Network Attack Defense trong Policy tương ứng.

**Bước 2: Brute-force dịch vụ SSH**

* Từ máy tấn công chạy:

```sh
hydra -l testuser -P wordlist.txt ssh://192.168.194.10
```

**Bước 3: Quan sát phản ứng**

* Kiểm tra popup cảnh báo và kết nối có bị cắt hay không.
* Đối chiếu `sudo tail -f /var/log/ufw.log`.

**Bước 4: Kiểm tra trên GravityZone Console**

* Vào **Incidents** hoặc **Reports → Network Attacks Blocked**.
* Kiểm tra loại tấn công, IP nguồn, IP đích và hành động Block/Report only.

### Kết quả mong đợi

* Phát hiện brute-force trên Ubuntu Server.
* Incident trên GravityZone ghi rõ IP tấn công và hành động đã thực hiện.
* Kết nối brute-force bị gián đoạn hoặc chậm rõ rệt.

Xem phần thực hiện kịch bản tại [Thực hiện kịch bản 6](./Senario6/README.md).

