<img width="499" height="264" alt="image" src="https://github.com/user-attachments/assets/9b750ab5-b699-4d21-b01c-8b4db21bee9a" /><img width="1280" height="707" alt="image" src="https://github.com/user-attachments/assets/eacbe375-245f-4c33-bc7f-ec366c7da549" /># THỰC HIỆN KỊCH BẢN 1: RANSOMWARE MITIGATION

Xem lại [Kịch bản 1](../README.md#1-kịch-bản-1-ransomware-mitigation ) nếu cần.

## Kiểm tra môi trường

* Máy thử nghiệm đã cài `BEST`:

![alt text](../../gallery/R1.png)

Firewall mặc định đã tắt. Firewall của `BEST` đã ở trạng thái `On`.

* Máy thử nghiệm đã xuất hiện trên GravityZone Console với IP đúng:

![alt text](../../gallery/R2.png)

* Policy:

![alt text](../../gallery/R3.png)

## Các phần cần chuẩn bị

* Một file malware(vì lý do an toàn đã chọn file từ malwarebazaar):

![alt text](../../gallery/R4.png)

* Các file mẫu:

![alt text](../../gallery/R5.png)

* mã hash của các file mẫu trước khi thực hiện:

![alt text](../../gallery/R6.png)

## Thực thi file malware, quan sát phản ứng trên agent và GravityZone Console

* Chạy file malware bằng cách nhấn đúp:

![alt text](../../gallery/R7.png)

* Kiểm tra agent:

Trên app BEST, xuất hiện Event phát hiện và chặn.

![alt text](../../gallery/R8.png)

* Kiểm tra trên GravityZone Console - Phần 1 - 5:

Phần này trên video demo bị sai vì đáng lẽ phải kiểm tra trên all incidents chứ không phải assigned to you

![alt text](../../gallery/R9.png)

* Kiểm tra khả năng khôi phục bằng mã hash:

![alt text](../../gallery/R10.png)

![alt text](../../gallery/R11.png)

## Đánh giá kết quả

* Phát hiện hành vi mã hóa

* Process bị terminate

* Files không bị mã hóa

* Có Incident xuất hiện

Chi tiết hơn, xem [Video demo](Link đến Drive. Chưa gắn vì chưa giới hạn quyền truy cập).
