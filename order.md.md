## linux指令
切換目錄
```
cd 
```
列表
```
ls 
```
打開腳本程式，並編輯其內容
```
gedit a.sh
```
篩選:
```
linux:grep
windows:findstr
```
關機的指令:
```
power off
halt -p(pause)
shutdown -h(halt)
```
重新啟動:
```
reboot
shutdown -r(reboot)
```
重啟伺服器
```
centos7 :
systemctl restart httpd 
```
```
ubuntu,service:
ssh restart sshd
```
串接或輸出檔案內容
```
cat
```
曾經做過的指令
```
cat .bash_history 
```
曾經做過的事情
```
history 
```
列出工作目錄
```
$PWD 
```
想要知道第一支執行的程式
```
pstree
```
查看環境變數
```
env
```
查看現在作業系統版本
```
uname -r
```
相要知道現在在哪裡
```
pwd
```
相要知道現在在哪裡
```
echo $PWD
```
創建一個空白檔案
```
touch a.txt
```
知道程式執行有沒有成功
```
echo $?
```
查看文件隱藏屬性
```
lsattr 
```
在b文件加入hi
```
echo "hi" > b: 
```
查看文件詳細訊息
```
stat 
```
往上兩層資料夾
```
cd ../..
```
列出所有檔案，包含隱藏檔
```
ls -a
```
清空這個檔案中的內容
```
> b
```
創建一個目錄
```
mkdir
```
回去自己的家目錄
```
cd ~
```
回到上一次所在的資料夾
```
cd -
```
顯示目前harddisk,CD...等系統資訊
```
lsblk
```
delete the r in a
```
chmod a-r a
```
查看每個分割區的使用情況
```
df
```
讓顯示單位以KB,MB,GB來表示
```
df -h
```
找出root空間的使用狀況
```
df -h | grep /dev/mapper/centos-root 
```
放到背景執行
```
ping 8.8.8.8 & 
```
放到前景執行
```
fg 1 
```
可以刪除前景執行
```
Ctrl+C 
```
可以查看背景執行的事物
```
bg 
```
延遲120秒
```
sleep 120
```
看到現在工作的程式
```
jobs
```
將編號三的行程放到前景執行
```
fg 3 
```
刪除行程
```
systemctl start httpd :開始httpd
ps -ef | grep httpd :看到所有httpd的行程
killall -9 httpd :刪除全部httpd
補充:加上-9強制刪除
```
指定優先權值
```
nice -n -3 sleep 100 &
ps -o comm,pid,ni
renice -10 5868
ps -o comm,pid,ni
```
設定路由器功能(類似手機熱點)
```
cat /proc/sys/net/ipv4/ip_forward :抓取現在的狀態(0代表關閉，1代表開啟)
echo 0 > /proc/sys/net/ipv4/ip_forward :代表關閉
echo 1 > /proc/sys/net/ipv4/ip_forward :代表開啟
```
看看現在防火牆狀況
```
firewall-cmd --zone=public --list-all 
```
打開httpd伺服器
```
systemctl start httpd 
```
確認是否打開
```
systemctl status httpd 
```