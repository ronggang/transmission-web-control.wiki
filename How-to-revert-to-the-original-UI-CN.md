# 如何恢复成原版UI
## 方法一
* 重新安装 Transmission 即可；

## 方法二
* 如果是通过脚本安装：
	* 删除 `transmission/web` 目录下的以下目录及文件：
		* `tr-web-control` 目录；
		* `favicon.ico` 文件；
		* `index.html` 文件；
		* `index.moblie.html` 文件；
	* 将 `index.original.html` 改名为 `index.html` ；

* 如果是通过手工下载安装包并解压的方式，使用 `方法一` 即可；