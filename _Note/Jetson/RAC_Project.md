1. Devices shall authenticate with the tracking system using secure credentials
2. Communication between devices and the backend must be encrypted (e.g., TLS, AES) through MQTT
### MQTT
```bash
sudo apt-get install mosquitto mosquitto-clients        # 安裝 mosquitto
systemctl status mosquitto                              # 查詢 mosquitto 服務狀態
sudo systemctl start mosquitto                          # 啟動 mosquitto 服務
sudo systemctl stop mosquitto                           # 停止 mosquitto 服務
sudo systemctl restart mosquitto                        # 重新啟動 mosquitto 服務
sudo journalctl -xeu mosquitto.service                  # 監測 mosquitto 服務
sudo vim /var/log/mosquitto/mosquitto.log               # Log 位置
```
```bash
mosquitto_sub -t joy/test                               # 接收端 法1
mosquitto_sub -t joy/+                                  # 接收端 法2
mosquitto_sub -t joy/#                                  # 接收端 法3

mosquitto_pub -t joy/test -m "hello! this is a test."   # 發送端
```
```bash
mosquitto_passwd -c /etc/mosquitto/passwd mic-732       # 建立帳號密碼
```
- 編輯 /etc/mosquitto/mosquitto.conf，加入以下兩行
```conf
password_file /etc/mosquitto/passwd                     # 讀取帳號密碼檔案
allow_anonymous false                                   # 禁止匿名登入
```
```systemctl restart mosquitto```
```bash
sudo mosquitto_sub -t mic-732/test -u mic-732 -P mic-732     # 
sudo mosquitto_pub -t mic-732/test -u mic-732 -P mic-732 -m "Hello, world!"
```
```bash
cd /etc/mosquitto
mkdir ca
cd ca
openssl req -new -x509 -days 365 -extensions v3_ca -keyout ca.key -out ca.crt
# Common Name (e.g. server FQDN or YOUR name) []:mqttSrv, 其他隨意

openssl genrsa -out server.key 2048
openssl req -out server.csr -key server.key -new
# Common Name (e.g. server FQDN or YOUR name) []:主機的ip
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -days 365

openssl genrsa -out client.key 2048
openssl req -out client.csr -key client.key –new
# Common Name (e.g. server FQDN or YOUR name) []:主機的ip
openssl x509 -req -in client.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out client.crt -days 365
```
- 編輯 /etc/mosquitto/mosquitto.conf，加入以下兩行
```conf
cafile /etc/mosquitto/ca/ca.crt
keyfile /etc/mosquitto/ca/server.key
certfile  /etc/mosquitto/ca/server.crt
require_certificate true
use_identity_as_username false
```
```systemctl restart mosquitto```

```bash
mosquitto_sub -h 172.17.5.44 -p 1883 -t "ssl/topic/#" --cafile /etc/mosquitto/ca/ca.crt --cert /etc/mosquitto/ca/client.crt --key /etc/mosquitto/ca/client.key -u mic-732 -P mic-732

mosquitto_pub -h 172.17.5.44 -p 1883 -t "ssl/topic/128" --cafile /etc/mosquitto/ca/ca.crt --cert /etc/mosquitto/ca/client.crt --key /etc/mosquitto/ca/client.key -m "Hello world, I am a TLS client, and publishing msg to mqttSrv at port 1883" -u mic-732 -P mic-732
```

sudo chmod a+r mqtt-server.key

- Reference: https://blog.gtwang.org/iot/raspberry-pi/raspberry-pi-mosquitto-mqtt-broker-iot-integration/
https://hackmd.io/@1KJngEhaRtGo-19TQntkpA/B1LJNnTqt
https://mosquitto.org/man/mosquitto-tls-7.html

3. Unauthorized access attempts shall trigger alerts and logging

### auditd
- SW17: All device interactions, errors, and updates shall be logged for auditing
- How to use: https://blog.csdn.net/Dontla/article/details/135076915
- Installation & Start
    ```bash
    sudo apt-get install auditd audispd-plugins
    service auditd start
    ```
- Settings & Logs
    ```bash
    /etc/audit/auditd.conf      # 設定 Auditd
    /var/log/audit/audit.log    # 儲存 Log
    sudo auditctl -e 0          # 暫停 Auditd
    sudo auditctl -e 1          # 啟動 Auditd
    ```
    - Log包含： SSH登入紀錄, sudo權限, nvmemwarning, apt-daily-upgrade
        ```log
        type=USER_END msg=audit(1754890979.446:260): pid=2023 uid=0 auid=1000 ses=3 subj=kernel msg='op=PAM:session_close grantors=pam_selinux,pam_loginuid,pam_keyinit,pam_permit,pam_umask,pam_unix,pam_systemd,pam_mail,pam_limits,pam_env,pam_env,pam_selinux acct="mic-732" exe="/usr/sbin/sshd" hostname=172.17.4.18 addr=172.17.4.18 terminal=ssh res=success' UID="root" AUID="mic-732"
        ```
- Gernal
    - aureport
        ```log
        Summary Report
        ======================
        Range of time in logs: 08/08/2025 05:26:06.054 - 08/08/2025 05:29:38.751
        Selected time for report: 08/08/2025 05:26:06 - 08/08/2025 05:29:38.751
        Number of changes in configuration: 3
        Number of changes to accounts, groups, or roles: 0
        Number of logins: 0
        Number of failed logins: 0
        Number of authentications: 0
        Number of failed authentications: 0
        Number of users: 2
        Number of terminals: 3
        Number of host names: 1
        Number of executables: 4
        Number of commands: 2
        Number of files: 0
        Number of AVC's: 0
        Number of MAC events: 0
        Number of failed syscalls: 0
        Number of anomaly events: 0
        Number of responses to anomaly events: 0
        Number of crypto events: 0
        Number of integrity events: 0
        Number of virt events: 0
        Number of keys: 0
        Number of process IDs: 5
        Number of events: 9
        ```
- Monitor Specific File
    ```bash
    sudo auditctl -l                                            # 列出Audit當下所設定的規則
    sudo auditctl -D                                            # 刪除Audit當下所設定的所有規則
    sudo auditctl -a always,exit -S all -F exe=/usr/bin/mkdir   # 監控mkdir的使用情況
    ```
    ```log
    type=SYSCALL msg=audit(1754894840.673:550): arch=c00000b7 syscall=94 ...
    ```
- Search and Display Log
    ```bash
    sudo ausearch -i > audit.log # unit time時間型式轉換成一般日期，並且格式化輸出
    ```
    ```log
    type=PROCTITLE msg=audit(08/11/2025 07:17:01.345:650) : proctitle=/usr/sbin/CRON -f -P
    type=SYSCALL msg=audit(08/11/2025 07:17:01.345:650) : arch=aarch64 syscall=write success=yes ...
    ----
    type=USER_END msg=audit(08/11/2025 07:17:01.357:653) : pid=8984 uid=root ...
    ----
    type=USER_START msg=audit(08/11/2025 07:18:56.850:657) : pid=9022 uid=mic-732 ...
    ```
- 優點：可以快速地記錄大部分的sys log，不足的部分也可以用auditctl補足，包含device interactions, errors, updates, ssh log
- 缺點：無法與其他套件連動，Auditd所提供的rules侷限性高

18. The system shall support historical performance analysis to identify trends in failures or signal degradation
- jetson-stats
    - display general hw usage
        ```python
        from jtop import jtop

        with jtop() as jetson:
            # jetson.ok() will provide the proper update frequency
            while jetson.ok():
                # Read tegra stats
                print(jetson.stats)
                print('\n')
        ```
    - display cpu usage
        ```python
        from jtop import jtop

        if __name__ == "__main__":

            print("Simple jtop cpu reader")

            with jtop() as jetson:
                # jetson.ok() will provide the proper update frequency
                if jetson.ok():
                    # Print all cpu
                    for idx, cpu in enumerate(jetson.cpu['cpu']):
                        print(f"------ CPU{idx} ------")
                        for key, value in cpu.items():
                            print(f"{key}: {value}")
                    # read aggregate CPU status
                    total = jetson.cpu['total']
                    print("------ TOTAL ------")
                    for key, value in total.items():
                        print(f"{key}: {value}")
        ```
    [jetson_stats](https://github.com/rbonghi/jetson_stats/tree/master/examples)
- tegrastats
    ```bash
    tegrastats --interval 1 --logfile test.log
    ```