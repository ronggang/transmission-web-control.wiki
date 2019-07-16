# 中文说明
![Transmission Web Control](images/logo.png)
- [中文说明](#中文说明)
	- [序](#序)
	- [关于](#关于)
	- [支持的 Transmission 版本](#支持的-Transmission-版本)
	- [支持的浏览器](#支持的浏览器)
	- [功能列表](#功能列表)
	- [安装与更新](#安装与更新)
	- [如何使用](#如何使用)
	- [附加内容](#附加内容)
	- [帮助本项目](#帮助本项目)
	- [交流方式](#交流方式)

----------------------------

## 序
欢迎关注 `Transmission Web Control`（以下简称 `TWC` ），本项目由栽培者创建于 2012.12.18，如果你正在打算使用她，请花一点点时间了解一下以下内容。

## 关于
* `TWC` 是什么？
	* `TWC` 只是一套 `Transmission` 的 `WebUI`；

* 设计目的
	* 本项目主要目的是想加强 `Transmission` 在 `Web` 方面的操作能力，本项目原本在 [Google Code](https://code.google.com/p/transmission-control/) 托管，现迁移至 `GitHub` 。
	* 本项目设计之初仅针对PT站，可能有些功能对于普通BT种子而言有点水土不服，作者正在想办法加以改进。

* `TWC` 可以做什么？
	* 简单来讲，她只有一个功能，就是可以使用电脑、手机、平板在线管理 `Transmission` 上的种子；

* `TWC` 不能做什么？
	* 不能创建新的种子；
	* 没有 `RSS` 订阅功能；

* `TWC` 和 `Transmission` 是什么关系？
	* `Transmission` 是一个非常优秀的BT种子下载软件，他几乎可以运行于任何平台，安装及帮助请参考官网：https://www.transmissionbt.com/ ；
	* `TWC` 只是 `Transmission` 的一个 `Web` 控制器，用于方便管理 `Transmission` ，俗称 `WebUI` ；
	* 如果你的电脑上没有安装 `Transmission` ，那么 `TWC` 什么也做不了。

## 支持的 Transmission 版本
* Transmission 2.40 及以上版本（RPC版本：14及以上）
## 支持的浏览器
* 所有支持 `HTML5` 的浏览器 (Chrome 15.0.874，Firefox 8.0.1，IE 9.0.8112，Opera 11.52)

## 功能列表
* 基本功能：
	* 在线维护 `Transmission` 种子：增加、删除、改名等；
	* 在线修改 `Transmission` 参数；
	* 移动指定种子的数据存放目录；
	* 文件拖放添加种子；
	* 分页浏览方式加载种子；
	* 多语言环境支持，[查看已支持的语言](Supported-languages)；
	* 多主题支持；

* 特色功能：
	* [批量替换 Tracker](How-to-use-replace-tracker-CN)；
	* 按 Trackers 分组浏览；
	* 按数据目录对种子进行分类；
	* 支持群晖 `Download Station`；By - @hitechbeijing
	* 支持用户自定义标签；[如何使用？](How-to-use-the-user-labels-feature-CN)
## 安装与更新
* [Linux](Linux-Installation-CN)
* [Windows](Windows-Installation-CN)
* [在群晖中安装](Installation-For-DSM-CN)
* [如何降级](How-to-revert-to-a-lower-version-CN)
* [如何恢复成原版UI](How-to-revert-to-the-original-UI-CN)

## 如何使用
* [常见问题](QA-CN)

## 附加内容
* [关于 Synology Download Station](About-Synology-Download-Station)
* [什么是“自动匹配数据目录”](How-to-use-auto-match-data-folder)
* [Transmission Web Interface 工作目录](Transmission-Web-Interface-Folder)

## 帮助本项目
* 如果您会除了中文外的其他语言，欢迎参与语言包翻译并提交您的语言包，中文语言包内容可参考：[中文语言包](https://github.com/ronggang/transmission-web-control/blob/master/src/tr-web-control/i18n/zh_CN.json)；或者登录 https://www.transifex.com/ronggang/transmission-web-control 来参与翻译。
* 同时在 [Issues](https://github.com/ronggang/transmission-web-control/issues) 下有很多外国友人提的问题，因本人外语水平有限，如果您有时间及能力，请帮忙回复或翻译；
* 如果您有好的使用心得或教程，欢迎提交新的 Wiki 或 Issues。

## 交流方式
* QQ群号：723130968 <a target="_blank" href="https://shang.qq.com/wpa/qunwpa?idkey=353d3f247de2b78c071e28a31777022424660c97c9fdd6f25640a4a51c6b9d65" ><img border="0" src="https://pub.idqqimg.com/wpa/images/group.png" alt="Transmission Web Control" title="Transmission Web Control (723130968)"></a> ，验证信息：TWC
* BUG 反馈请直接提交 [Issues](https://github.com/ronggang/transmission-web-control/issues) 。

-------------
最后，感谢您使用 `Transmission Web Control` ，如果您觉得本项目对您有帮助，也可以[打赏](Donate)一下作者。

<div style='text-align:center;'><a target="_blank" href="Donate" ><img border="0" src="images/shang.png" title="点击打赏"></a></div>