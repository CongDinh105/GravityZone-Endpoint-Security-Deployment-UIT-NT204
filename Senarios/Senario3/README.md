# THỰC HIỆN KỊCH BẢN 3: CLOUD SANDBOX ANALYZER

Xem lại [Kịch bản 3](../README.md#3-kịch-bản-3-cloud-sandbox-analyzer) nếu cần.

## Kiểm tra môi trường

* Máy thử nghiệm đã cài `BEST`:

![alt text](../../gallery/R1.png)

Firewall mặc định đã tắt. Firewall của `BEST` đã ở trạng thái `On`.

* Máy thử nghiệm đã xuất hiện trên GravityZone Console với IP đúng:

![alt text](../../gallery/R2.png)

* Policy:

![alt text](../../gallery/S1.png)

![alt text](../../gallery/S2.png)

## Phần cần chuẩn bị

* Một file thực thi mới/lạ hoặc tài liệu Macro .docm, .xlsm thử nghiệm

Cá nhân tôi tạo file .docm có Module của file TestSandbox.docm:
Sub AutoOpen()
    Dim shellObj As Object
    Set shellObj = CreateObject("WScript.Shell")
    ' Goi PowerShell an de sinh chuoi EICAR va can thiep Registry (Hanh vi nguy co cao)
    Dim cmd As String
    cmd = "powershell.exe -ExecutionPolicy Bypass -WindowStyle Hidden -Command """ & _
          "$e = 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*'; " & _
          "[System.IO.File]::WriteAllText('C:\Windows\Temp\eicar_payload.txt', $e); " & _
          "reg add HKCU\Software\MalwareTest /v Status /t REG_SZ /d Infected /f"""
    shellObj.Run cmd, 0, False
End Sub

## Sử dụng file và quan sát phản ứng trên GravityZone Console

Vì lý do an toàn của máy và tài chính, file sẽ dùng cách 2 để thực hiện

* Chạy file malware bằng cách nhấn đúp:

![alt text](../../gallery/S4.png)

Sandbox analyzer

![alt text](../../gallery/S3.png)

![alt text](../../gallery/S4.png)

![alt text](../../gallery/S5.png)

## Đánh giá kết quả

* Console trả về báo cáo đầy đủ Threat Score, biểu đồ hành vi và MITRE ATT&CK

Chi tiết hơn, xem [Video demo](Link đến Drive. Chưa gắn vì chưa giới hạn quyền truy cập).
