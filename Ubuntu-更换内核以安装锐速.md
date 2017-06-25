1. 查看当前系统内核  

         uname -r

2. 安装新内核(此处内核版本是3.13.0-24-generic，可选择其他）
- ubuntu14.04
```        
sudo apt-get install linux-image-extra-3.13.0-24-generic
```  
- ubuntu16.04
```
sudo apt-get install linux-image-extra-4.4.0-47-generic
```
3. 查看其他内核

         dpkg -l|grep linux-image 

4. 卸载其他内核（其它内核版本直接替换）  

        sudo apt-get purge linux-image-3.16.0-36-generic linux-image-extra-3.16.0-36-generic

5. 更新 grub 系统引导文件并重启

        sudo update-grub
        sudo reboot


