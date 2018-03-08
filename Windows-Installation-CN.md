# 在 Windows 下安装与更新
## 在 Windows 下分两种情况：
1. 在 Windows 中为 Linux 下的 `Transmission` 安装 Transmission Web Control；
2. 为 Windows 下的 `Transmission` 安装 Transmission Web Control。

## 安装之前
* 请确认系统已安装 Transmission；
* 下载最新的源码包：[下载](https://github.com/ronggang/transmission-web-control/archive/master.zip)；并解压至指定目录，如：D:\tmp
* 确认 Transmission Web 所在的路径，如：
	* `/usr/local/transmission/share/transmission/web`
	* `C:\Program Files\Transmission\web`

## 情况一：在 Windows 中为 Linux 下的 `Transmission` 安装 Transmission Web Control
* 确认 Linux 服务器已开启 `SSH` 服务；
* 下载并安装 [WinSCP](https://winscp.net) ；如果不清楚它的作用，请以默认方式安装；
* 运行 `WinSCP` ，新建一个 `SCP` 连接；

	![winscp](images/winscp-connect.png)

* 输入**管理员**（root）的用户名和密码，点击“登录”；
* 登录成功后，右边显示为 Linux 服务器的内容；

	![winscp](images/winscp-interface.png)

* 双击右边的目录显示条：

	![winscp](images/winscp-step-1.png)

* 在 `打开目录` 位置中输入 Transmission Web 所在的路径，如：/usr/local/transmission/web ，点击确定；
* 同样的方法将左边目录切换到之前解压好代码的 `src` 目录下，如 D:\tmp\src ：

	![winscp](images/winscp-step-2.png)

* 将右边的 `index.html` 改名为 `index.original.html`；
* 选中左边所有文件，拖到右边目录，等待完成复制；
* 完成后用浏览器访问你的 `Transmission` 服务器，如 http://198.168.1.1:9091 ；如果可以看到新界面，表示安装成功；
* 如果无法看到新界面，请尝试以下方法：
	* 按 `Ctrl + F5` 强制刷新页面或 [清除浏览器缓存](https://jingyan.baidu.com/article/8065f87fc59f1723312498f1.html)；
	* 如果提示没有权限，请将 Transmission Web 目录的权限设置为 `755`，确保除管理员外其他用户可执行；

		![winscp](images/winscp-step-3.png)
		![winscp](images/winscp-step-4.png)

* 以上方法尝试完成后，请再次访问你的 `Transmission` 服务器应该可以正常显示新的界面；

## 情况二：为 Windows 下的 `Transmission` 安装 Transmission Web Control
* 这种方式比较简单，只需要知道 Transmission Web 所在的路径，如：`C:\Program Files\Transmission\web`；
* 将原来的 `index.html` 改名为 `index.original.html`； 
* 将 `D:\tmp\src` 目录中的所有文件复制到 `C:\Program Files\Transmission\web` 目录下；
* 访问 用浏览器访问你的 `Transmission` 服务器，如 http://198.168.1.1:9091 即可看到新界面。