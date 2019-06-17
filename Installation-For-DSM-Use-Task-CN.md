# 通过群晖的“任务计划”自动安装及定期自动更新
该方法可以实现全程自动安装及更新，而无需使用其他工具；

## 第一步 下载最新的安装脚本
* 从以下地址下载最新的安装脚本；
	* https://github.com/ronggang/transmission-web-control/raw/master/release/install-tr-control-cn.sh
	* 注：安装脚本的版本需要 1.2.0 及以上；

* 通过 `File Station` 将安装脚本上传到群晖NAS一个 **已存在的** 目录中，如 `/volume1/MyFolder/install-tr-control-cn.sh`；
* **注意：请将 `/volume1/MyFolder/` 改为你自己NAS上的实际目录！！！**
* **注意：请将 `/volume1/MyFolder/` 改为你自己NAS上的实际目录！！！**
* **注意：请将 `/volume1/MyFolder/` 改为你自己NAS上的实际目录！！！**

## 第二步 设置脚本文件的执行权限
* 默认下载的脚本没有执行权限，通过任务计划无法执行，所以需要设置权限；
* 通过 `File Station` 将安装脚本 `install-tr-control-cn.sh` 设置为可 `运行` ，请确认设置后的结果为：

	![](images/DSM-AutoUpdate-step-0.png)

* 如果以后重新下载了安装脚本，需要重新设置权限；

## 第三步 创建任务计划
* 依次打开 `DSM` 的 `“控制面板”` -> `“任务计划”`；
* 选择 `“新增”` -> `“计划的任务”` -> `“用户定义的脚本”` ；
* 任务名称用英文，如：`AutoUpdateTrWebControl`，用户帐号选择 `root` 并选中 `已启动`；

	![](images/DSM-AutoUpdate-step-1.png)

* 计划时间可根据自己需要来设置，如想保持最新的版本，可以设置定期执行；
* 在 `“任务设置”` 的 `“运行命令”` -> `“用户定义的脚本”` 中输入：
	```
	/volume1/MyFolder/install-tr-control-cn.sh auto
	```
* 如图：

	![](images/DSM-AutoUpdate-step-2.png)

* 脚本最后一定要加入 `auto` ，要不然脚本不会自动下载；
* 注：`auto` 前有一个空格；
* 如果需要查看是否执行成功，可以再记录一个日志文件，将上面的脚本改为：
	```
	/volume1/MyFolder/install-tr-control-cn.sh auto >> /volume1/MyFolder/install-tr-control-cn-log.txt 2>&1
	```
* 其中 `install-tr-control-cn-log.txt` 为日志文件，每次执行的步骤和结果均会记录

## 第四步 执行任务
* 任务创建好后就可以执行了，可以手工运行，选中该任务，点击 “运行”；
* 脚本将会自动下载最新的发行版本，执行过程根据网络情况而定；
* 如果不发生错误，过几分钟后就可以访问 http://IP:9091 查看结果；