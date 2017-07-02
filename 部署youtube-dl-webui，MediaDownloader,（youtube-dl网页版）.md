部署youtube-dl-webui，MediaDownloader,（youtube-dl网页版）

##### 项目地址
> youtube-dl-webui项目地址：https://github.com/avignat/Youtube-dl-WebUI(已停止维护）  
MediaDownloader项目地址: https://github.com/Kallys/MediaDownloader

##### 安装前准备  
```
apt-get install apche2 unzip vim
```
 
##### 安装youtube-dl:  
```
apt-get install python-pip -y  
pip install --upgrade youtube_dl
```

##### 安装FFmpeg
```
sudo apt-get install python-software-properties  
sudo apt-add-repository ppa:mc3man/trusty-media  
sudo apt-get update  
sudo apt-get install ffmpeg gstreamer0.10-ffmpeg  
```

##### 安装avconv
```
sudo add-apt-repository ppa:heyarje/libav-11 && sudo apt-get update  
sudo apt-get install libav-tools  
avconv 2>&1| grep version | awk '{print $3}'  
```

##### 安装MediaDownloader
```
cd /var/www/html/  
wget https://github.com/Kallys/MediaDownloader/archive/master.zip  
unzip master  
```

##### 密码配置  
```
vim MediaDownloader-master/config/config.php
```  
关闭密码：
修改'security' => true为'security' => false,
  