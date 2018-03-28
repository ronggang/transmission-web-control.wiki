# 在 Linux 下安装与更新
`Transmission` 在 `Linux` 下使用比较多，在安装 Transmission Web Control 之前，你可能需要一些 Linux 基本操作。

## 如何安装（SSH方式）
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
	* 如果提示 `https` 获取失败，请使用以下命令获取安装脚本：
	```
	wget https://github.com/ronggang/transmission-web-control/raw/master/release/install-tr-control.sh --no-check-certificate
	```
	* 如果提示文件已存在，可以通过 `rm install-tr-control.sh` 进行删除后再执行下载；或者在 `wget` 后面添加 `-N` 参数，如：
	```
	wget -N https://github.com/ronggang/transmission-web-control/raw/master/release/install-tr-control.sh --no-check-certificate
	```
	* 执行安装脚本：（如果已经是 `root` 用户，可以省略 `sudo` ）
	```
	sudo bash install-tr-control.sh
	```
	* 等待安装完成，如果网络给力，应该几秒钟即可；
	* 安装完成后，用浏览器访问 Transmission Web Interface（如：http://192.168.1.1:9091/ ）即可看到新的界面；如果无法看到新界面，可能是浏览器缓存了，请按 `Ctrl + F5` 强制刷新页面或 [清空缓存](https://jingyan.baidu.com/article/8065f87fc59f1723312498f1.html) 后再重新打开；
	* 如果在知道自己的 Transmission Web 所在目录，也可以在安装脚本后面直接加路径，以避免搜索，如：
	```
	sudo bash install-tr-control.sh /usr/local/transmission/share/transmission
	```
	* 注意，路径最后 **`不要`** 加 `web` ；

## 如何更新
* 以下几种情况，需要更新 Transmission Web Control：
	* Transmission 重新安装或升级之后；
	* Transmission Web Control 版本更新时；

* 如何更新：
	* 如果之前已经下载过安装脚本，只需要在安装脚本所在目录执行一次脚本即可：
	```
	sudo bash install-tr-control.sh	
	```
	* 如果没有下载过安装脚本，或脚本有更新时，请参考安装方式重新下载安装脚本执行安装即可。
