# THỰC HIỆN KỊCH BẢN 6: NETWORK ATTACK DEFENSE

Xem lại [Kịch bản 6](../README.md#6-kịch-bản-6-network-attack-defense) nếu cần.

## Kiểm tra môi trường

* Máy Attacker sẵn sàng, có IP đúng:

![alt text](../../gallery/2026-12-16_23-46.png)

* Máy Victim sẵn sàng, có IP đúng:

![alt text](../../gallery/2026-12-16_23-48.png)

* Máy Victim đã cài `BEST`:

Best hoạt động trên Server:

![alt text](../../gallery/2026-12-16_23-50.png)

Xuất hiện trên Console:

![alt text](../../gallery/2026-12-16_23-49.png)

`ufw` của Server đang ở trạng thái tắt.

* Policy:

![alt text](../../gallery/2026-12-10_00-10.png)

![alt text](../../gallery/2026-12-10_00-11.png)

## Thực hiện: Chống Bruteforce SSH

* Trên máy Server, dùng lệnh 

```shell
sudo tail -f /var/log/auth.log
```

để theo dõi log.

![alt text](../../gallery/2026-12-17_10-58.png)

* Trên máy Attacker, thực hiện Bruteforce:

```shell
hydra -l labuser -P rockyou_small.txt -t 1 -V ssh://192.168.194.10
```

![alt text](../../gallery/2026-12-17_11-01.png)

Quá trình Bruteforce đã bắt đầu.

* Theo dõi trên máy nạn nhân và Console:

Theo dõi log trên Server: Thử mật khẩu thất bại liên tục.

![alt text](../../gallery/2026-12-17_11-02.png)

Trên Console: Xuất hiện Incident có nhẫn Bruteforce SSH:

![alt text](../../gallery/2026-12-17_11-05.png)

Đã block thành công.

Xem Report trên Console, ta thấy chi tiết hơn với cả IP của máy tấn công:

![alt text](../../gallery/2026-12-17_11-07.png)

* Kiểm tra trên máy Attacker

![alt text](../../gallery/2026-12-17_11-09.png)

Tấn công thất bại.

## Đánh giá kết quả

Hoàn thành những kết quả mong đợi của Kịch bản 6.

Chi tiết quá trình thực hiện xem tại [Video demo](https://www.youtube.com/watch?v=dQw4w9WgXcQ).