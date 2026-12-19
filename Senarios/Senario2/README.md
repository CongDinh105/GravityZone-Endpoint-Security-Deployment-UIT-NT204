# THỰC HIỆN KỊCH BẢN 2: WEB PROTECTION & CONTENT CONTROL

Xem lại [Kịch bản 2](../README.md#2-kịch-bản-2-bảo-vệ-web-anti-phishing-web-threat-protection-web-access-control) nếu cần.

## Kiểm tra môi trường

* Máy Victim (`DESKTOP-HNF9EC5`, IP `192.168.192.20`, tài khoản `victim`) đã cài `BEST` và kết nối về GravityZone Console.

* Gán chính sách `Win10-Nguyen` cho duy nhất endpoint `DESKTOP-HNF9EC5`:

![Assign policy](../../gallery/kb2_01_assign_policy.png)

* Policy `Win10-Nguyen` (`Network Protection` -> `Content Control`): Bật `Web Access Control` và thêm danh sách chặn `facebook.com`, `shopee.vn` với quyền `Block` (kèm bật `Antiphishing`, `Web Traffic Scan` và `Scan HTTPS`).

![Policy Content Control](../../gallery/kb2_02_policy_content.png)

## Thực hiện: Kiểm soát truy cập Web (Web Access Control)

* Trên máy Victim, mở trình duyệt Microsoft Edge và truy cập `https://shopee.vn`:

![Block Shopee](../../gallery/kb2_03_block_shopee.png)

-> Kết nối bị chặn ngay lập tức với `Detecting module: Web Access Control` và `Reason: Blocked URL`.

## Thực hiện: Chặn mã độc trên đường truyền Web (Web Traffic Scan / Network Attack Defense)

* Mở tab mới và truy cập tệp kiểm thử mã độc chuẩn `https://secure.eicar.org/eicar.com.txt`:

![Block EICAR](../../gallery/kb2_04_block_eicar.png)

-> Trình duyệt bị ngắt tải xuống với `Detecting module: Network Attack Defense` và `Reason: Malicious attack attempt (EICAR-Test-File (not a virus))`.

## Thực hiện: Chống trang web lừa đảo (Antiphishing)

* Truy cập bộ công cụ kiểm thử AMTSO (`https://www.amtso.org/security-features-check/`), chọn mục `Detects phishing pages` (`https://www.amtso.org/feature-settings-check-phishing-page/`):

![Block Phishing](../../gallery/kb2_05_block_phishing.png)

-> Trang kiểm thử lừa đảo bị chặn ngay khi mở với `Detecting module: Antiphishing` và `Reason: Phishing`.

## Kiểm tra Log và Báo cáo

* Kiểm tra trên Victim (`BEST` -> `Events`):

![BEST Events KB2](../../gallery/kb2_06_best_events.png)

Trên app `BEST`, xuất hiện đầy đủ 3 nhóm sự kiện chặn thuộc `Network Protection` (`Antiphishing`, `Web Access Control`, `Network Attack Defense`) khớp đúng thời điểm kiểm thử.

* Kiểm tra trên GravityZone Console:

Tạo 1 report mới với Type `Detected Websites`:

![Report Detected Websites](../../gallery/kb2_07_report_overview.png)

Bấm vào chi tiết endpoint `DESKTOP-HNF9EC5`:

![Report Detail](../../gallery/kb2_08_report_detail.png)

Report ghi nhận chính xác máy `DESKTOP-HNF9EC5` (user `victim`) với các URL bị chặn (`shopee.vn` - `Blacklisted`, `secure.eicar.org` - `EICAR-Test-File`) đều có trạng thái `Blocked`.

## Đánh giá kết quả

Đạt yêu cầu: cả 3 lớp bảo vệ web (`Web Access Control`, `Network Attack Defense`, `Antiphishing`) hoạt động chính xác trên giao thức HTTPS, chặn kịp thời tại trình duyệt và đồng bộ log đầy đủ về GravityZone Console.

Chi tiết hơn, xem [Video demo](Link đến Drive - sẽ cập nhật sau khi quay).

