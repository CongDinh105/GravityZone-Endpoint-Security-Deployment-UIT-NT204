# THỰC HIỆN KỊCH BẢN 1: RANSOMWARE MITIGATION

Xem lại [Kịch bản 1](../README.md#1-kịch-bản-1-ransomware-mitigation ) nếu cần.

## Kiểm tra môi trường

* Máy Attacker sẵn sàng, có IP đúng:

![](../../gallery/2026-12-12_23-14.png)

* Máy Victim đã cài `BEST`:

![alt text](../../gallery/2026-12-12_23-15.png)

Firewall mặc định đã tắt. Firewall của `BEST` đã ở trạng thái `On`.

* Máy Victim đã xuất hiện trên GravityZone Console với IP đúng:

![alt text](../../gallery/2026-12-12_23-17.png)

* Policy:

![alt text](../../gallery/2026-12-10_21-23.png)

Bật Block port scan.

![alt text](../../gallery/2026-12-10_21-35.png)

Incomming ICMP chuyển thành Deny.

## Thực hiện: Chống ping

* Từ máy Attacker, thực hiện ping đến Victim:

![alt text](../../gallery/2026-12-12_23-29.png)

→ Không thể ping được → Firewall chặn thành công.

## Thực hiện: Chống dò quét cổng

* Trên máy Attacker, chạy:

```shell
sudo nmap -sS -T3 -p 1-1000 192.168.192.20
```

![alt text](../../gallery/2026-12-12_23-32.png)

* Kiểm tra Victim

![alt text](../../gallery/2026-12-12_23-33.png)

Trên app BEST, xuất hiện Event phát hiện và chặn dò quét cổng. Event xuất hiện ở thời điểm 10:55 PM đúng với giờ trên máy chứng minh phát hiện và chặn thành công.

* Kiểm tra trên GravityZone Console:

Tạo 1 report mới với Type `Firewall Activity`:

![alt text](../../gallery/2026-12-12_23-38.png)

Report có thông tin chặn dò quét cổng trên endpoint Victim, với IP đúng với IP của Attacker.

* Kiểm tra máy Attacker

![alt text](../../gallery/2026-12-12_23-44.png)

Dò quét cổng thất bại.

## Đánh giá kết quả

Nói chung là đạt. Chi tiết chưa biết viết gì.

Chi tiết hơn, xem [Video demo](Link đến Drive. Chưa gắn vì chưa giới hạn quyền truy cập).
