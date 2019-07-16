# 批量替换 Tracker
## 什么时候需要使用？
- 当网站的 `tracker` 变更时；
- 当个人密钥需要变更时；
- 当 `tracker` 地址从 `ipv4` 变为 `ipv6` ；

## 如何使用『批量替换 Tracker』功能

- 场景一：
  - 地址从 `https://tracker.abc.com` 变更为 `https://tk.abc.com`；

- 找到需要变更的 `tracker` 完整地址，如：
  - `https://tracker.abc.com/announce.php?passkey=aaaaaa`
  - 如果不知道原来的 `tracker` 地址是什么，可按如下步骤查找：
    - 在 `TWC` 中找到一个该网站的种子；
    - 在列表中点击该种子；
    - 打开种子属性栏：
    - ![](images/chrome_2019-07-16_13-42-33.png)
    - 在 `服务器` 选项中即可查看当前种子的 `tracker` 完整地址
    - ![](images/chrome_2019-07-16_13-45-27.png)
  
- 在 `TWC` 中打开 `替换 Tracker` 功能：
  
  ![](images/20190716132419.png)

- 在替换窗口中分别输入 `原 Tracker` 和 `新 Tracker` ：
  
  ![](images/chrome_2019-07-16_13-37-37.png)

- 地址确认无误后，点击 `确定` ；
- 等待片刻即可完成替换操作；
- 替换完成后，可随机找一个该网站的种子，查看 `Tracker` 是否替换成功。