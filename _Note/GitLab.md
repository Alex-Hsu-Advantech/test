
# 在root底下跑！
1. 產生自己電腦的SSH Key:```sudo ssh-keygen -b 4096 -f ~/.ssh/id_rsa -t rsa -N '' <<< y```
2. 顯示自己電腦的SSH Key:```cat ~/.ssh/id_rsa.pub```
git config --local user.name "Alex.Hsu"
git config --local user.email "alex.hsu@advantech.com.tw"

```
git remote set-url origin git@172.17.4.45:isystem-esg-linux-bsp/mic_732_64g_jetpack_6.2.1.git
git add .
git commit -m "Forked from Jetpack 6.2"
git push origin HEAD
```