## EC２起動方法
1.対象のインスタンスを選び、接続をクリック

<img width="499" height="49" alt="スクリーンショット 2025-09-10 11 21 07" src="https://github.com/user-attachments/assets/11da9fe4-cbea-4d94-b16b-711c0d780fd9" />

2.SSHクライアントのタブを選択
<img width="870" height="120" alt="スクリーンショット 2025-09-10 11 25 18" src="https://github.com/user-attachments/assets/ccbf6c51-327a-4b89-a9e5-d161e961d6ef" />

3.ssh接続をする
```
ssh -i "SSHキー.pem" ec2-user@PublicIP
```
※SSHキーがあるディレクトリで作業する必要があります
下記のように接続ができます
<img width="562" height="144" alt="スクリーンショット 2025-09-10 11 28 43" src="https://github.com/user-attachments/assets/a72fc98c-8c36-4d71-8cbe-06914c4ee436" />

ビルドされたファイルを手動実行
```
sudo systemctl restart kenkyu-slackers
```

## systemd
```
[Unit]
Description=Kenkyu Slackers Go Application
After=network.target
## Systemdの設定
[Service]
Type=simple
User=ec2-user
WorkingDirectory=/home/ec2-user
ExecStart=/home/ec2-user/kenkyu-slackers
Restart=always
RestartSec=5
EnvironmentFile=-/home/ec2-user/.env
Environment=PORT=8080

[Install]
WantedBy=multi-user.target
```

ローカルで値をとれていることは確認

<img width="304" height="61" alt="スクリーンショット 2025-09-10 11 05 45" src="https://github.com/user-attachments/assets/73a64e6d-3b59-4a44-95f9-9a528d6ff51d" />



