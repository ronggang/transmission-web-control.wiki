# 如何在群晖中安装 Transmission Web Control
很多同学搞不清楚在群晖中到底如何安装 `Transmission Web Control`，如果你有这方面的困惑，请继续往下看。

## `Transmission` 与 `Download Station` 是什么关系？
* `Transmission` 在群晖系统中默认是没有安装的，也不属于群晖官方出品的软件，它由第三方社群维护；
* `Download Station` 是群晖自带的下载软件，它可以下载除了BT以外的其他内容，如：http, ftp 等；只是它的BT功能是由封装到内部的 `Transmission` 来实现；
* 他们是两个不同的软件，如下图所示：

	![Download Station VS Transmission](images/DS-TR.png)

* 所以他们不是一个东西！
* 所以他们不是一个东西！
* 所以他们不是一个东西！

## 我应该如何安装 `Transmission Web Control` ？
* 如果你通过第三方途径安装了 `Transmission` ，想要使用新的界面，那么请参考以下安装方式：
	* 最简单方式：[通过群晖的“任务计划”自动安装及定期自动更新](Installation-For-DSM-Use-Task-CN)
	* 通过SSH终端安装
		* 确认系统的SSH功能已开启：

			![SSH](images/DSM-SSH.png)

		* [通过SSH安装](Linux-Installation-CN)

	* [通过Windows图形界面安装](Windows-Installation-CN)
	* [通过群晖的“任务计划”挂载目录，实现手动更新](Installation-For-DSM-Use-LinkFolder-CN)

* 如果你觉得 `Download Station` 本身界面不能满足需求，需要 `Transmission Web Control` 来管理BT种子，那么请参考：
	* [关于 Synology Download Station](About-Synology-Download-Station)