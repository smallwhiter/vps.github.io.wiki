1. 安装Aria2 等软件

        apt-get update && apt-get install aria2 curl unzip vim -y

- 查看版本

        aria2c -v

2. 配置 Aria2(后端/服务端)

    创建Aria2配置文件夹  

        mkdir /root/.aria2 && cd /root/.aria2  

    下载Aria2配置文件、DHT文件(BT有没有速度就靠这个)  

        wget --no-check-certificate https://softs.pw/Other/Aria2/aria2.conf
        wget --no-check-certificate https://softs.pw/Other/Aria2/dht.dat

    创建一个空的 Aria2 下载任务保存文件  
        
        echo '' > /root/.aria2/aria2.session

3. 修改配置

        vim /root/.aria2/aria2.conf   
    下载目录：dir=/usr/local/caddy/www/aria2/Download

    RPC监听端口：rpc-listen-port=6800 (默认#注释)

    RPC令牌：rpc-secret=doub.io (如果不需要，则修改配置文件在参数前面加上 # 注释即可)

4. 使用方法：  

- 启动  

        nohup aria2c -c > /root/.aria2/aria2.log 2>&1 &

- screen启动方式

        apt-get install screen -y  
        screen -dmS aria2 aria2c -c  
        screen -r aria2  


停止 Aria2

        kill -9 $(ps -ef|grep "aria2c"|grep -v "grep"|awk '{print $2}')

查看 Aria2输出的日志  
```
tail -f /root/.aria2/aria2.log
```

5. 安装 AriaNg  

新建Aria2下载文件夹 并进入文件夹  
```
mkdir /usr/local/caddy/www/aria2/Download && cd /usr/local/caddy/www/aria2
```
下载并解压 AriaNg 文件，这段代码会自动检测并下载最新版本  
```
Ver=$(curl -m 10 -s "https://github.com/mayswind/AriaNg/releases/latest"|sed -r 's/.*tag\/(.+)\">redirected.*/\1/')
```
#### 如果上面自动检测最新版本的代码返回空白或者错误，那么请访问 https://github.com/mayswind/AriaNg/releases/latest 来查看最新版本号。
#### 例如手动获取的版本号是 0.1.0，那么手动执行命令： Ver="0.1.0" ，然后继续下面步骤即可。
```
wget -N --no-check-certificate "https://github.com/mayswind/AriaNg/releases/download/${Ver}/aria-ng-${Ver}.zip" && unzip aria-ng-${Ver}.zip && rm -rf aria-ng-${Ver}.zip
```
赋予虚拟主机文件夹权限  
```
chmod -R 755 /usr/local/caddy/www/aria2
```

> 参考:https://doub.io/wlzy-30/Aria2在线管理面板 —— AriaNg