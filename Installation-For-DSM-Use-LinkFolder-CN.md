# 通过“任务计划”挂载目录，实现手动更新
该方法适用于没有 `Linux` 基础的同学。

## 第一步 创建“共享文件夹”
* 打开 DSM 的 “控制面板”，新建一个共享文件夹，如 `mountDrive`；
* 在 `mountDrive` 文件夹下新建一个 `Transmission` 子文件夹，用于链接真实的 `Transmission`；

## 第二步 创建“任务计划”
* 依次打开 DSM 的 “控制面板” -> “任务计划”；
* 选择 “新增” -> “触发的任务” -> “用户定义的脚本” ；
* 任务名称用英文，如：`linkTrFolder`，事件选择“开机”；
* 在 “任务设置” 的 “运行命令” -> “用户定义的脚本” 中输入：
```
mount -B /volume1/@appstore/transmission/ /volume1/mountDrive/transmission
```
* 点击 “确定” 保存计划；
* 如果没有错误，应该会在任务列表中出现一条名称为 `linkTrFolder` 的任务；
* 选中该任务，点击 “运行”，系统将创建一个“软链接”；

## 第三步 在 File Station 中管理 Tr Web Contorl 内容
* 打开 `File Station`，找到 `mountDrive -> Transmission` 文件夹
* 将在这个目录下看到一些子文件夹，如下图：

	![](images/DSM-LinkTrFolder.png)

* `/mountDrive/transmission/share/transmission/web` 即为 webui 所在目录，只要将文件解压至该目录下即可