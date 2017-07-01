- 安装前准备  
```
apt-get update && apt-get upgrade
apt-get install vim unzip zip wget curl sudo git lsb-release
```

- 开始安装：  
```
git clone --recursive https://github.com/QuickBox/QuickBox /etc/QuickBox && bash /etc/QuickBox/setup/quickbox-setup
```

注意事项：  
QuickBox会将SSH默认端口改为4747

- 分配磁盘  

硬盘限制  
```
apt-get install quota -y
edquota 用户名
```
将 soft 和 hard 下面的数字改成自己想要的，102400000 是 100GB，自己类推。
Soft 是软限制，Hard 是强制限制。一般 Hard 大于 Soft，差额就是缓冲区  
检查  
```
edquota 用户名  
```
setdisk
```  
输入要分配磁盘的用户名，大小。  
