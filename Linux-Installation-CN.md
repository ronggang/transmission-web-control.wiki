# 安装与更新
## Linux
`Transmission` 在 `Linux` 下使用比较多，在安装 Transmission Web Control 之前，你可能需要一些 Linux 基本操作。

### 如何安装（SSH方式）
* 安装之前
	* 请确认系统已安装 Transmission；
	* 请确认你是否有 root 用户权限；

* 命令行方式安装
	* 使用终端以 `root` 用户登录到你系统；（方法自行搜索）
	* 记住当前路径（如 /volume1/ ），以后用到，因为 wget 下载的文件会保存到当前目录；
	* 获取最新的安装脚本：
	```
	wget https://github.com/ronggang/transmission-web-control/raw/master/release/install-tr-control.sh
	```
	* 如果指示 `https` 获取失败，请使用以下命令获取安装脚本：
	```
	wget https://github.com/ronggang/transmission-web-control/raw/master/release/install-tr-control.sh --no-check-certificate
	```
	* 执行安装脚本：
	```
	sudo bash install-tr-control.sh	
	```
	* 等待安装完成，如果网络给力，应该几秒钟即可；
	* 安装完成后，用浏览器访问 Transmission Web （如：http://192.168.1.1:9091/ ）即可看到新的界面。

### 如何更新
* 以下几种情况，需要更新 Transmission Web Control：
	* Transmission 重新安装或升级之后；
	* Transmission Web Control 版本更新时；

* 如何更新：
	* 如果之前已经下载过安装脚本，只需要在安装脚本所在目录执行一次脚本即可：
	```
	sudo bash install-tr-control.sh	
	```
	* 如果没有下载或安装脚本，或脚本有更新时，请参考安装方式。

## Windows
 - 可通过以下地址获取最新版的程序：
~~~
  https://github.com/ronggang/transmission-web-control/raw/master/release/src.tar.gz
~~~
 - 或下载安装脚本，此脚本只需要下载一次，以后更新只需要执行即可:
~~~

~~~
 - 如果需要http而不是https，请使用以下命令:
~~~
  
  sudo bash install-tr-control.sh
~~~
 - 如果需要安装到群晖 `Download Station`，请下载下列安装脚本并运行：
~~~
  wget https://github.com/ronggang/transmission-web-control/raw/master/release/ds-control-easy-install.sh
  sudo bash ds-control-easy-install-en-http.sh
~~~
 - 群晖 `Download Station` 安装注意事项，请参考这个 [Wiki](https://github.com/ronggang/transmission-web-control/wiki/%E5%85%B3%E4%BA%8E-Synology-Download-Station) 。