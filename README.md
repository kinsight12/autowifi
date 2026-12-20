<p align="center">
  <img src="./img/readme/autowifi.png" alt="autowifi" width="128" />
</p>

<h1 align="center">autowifi</h1>

<p align="center">
  自己连接你的wifi
</p>

<p align="center">
  <a href="./README_en.md">English</a> | 简体中文 | <a href="./README_tc.md">繁体中文</a>
</p>

## 背景

[《打造永不崩溃的Windows》](https://github.com/kinsight12/starter/blob/main/docs/unbreakable_windows.md)文章中，提供了 `系统还原软件+Starter软件` 这种比较完美的方案，让Windows系统永无故障，各种应用软件在Starter的管理下都可以正常使用。

对于经常移动办公的用户，实施了 `系统还原软件+Starter软件` 方案后，每次重启系统都恢复至初始锁定的状态，导致新的办公地点的wifi网络又需要重新手输密码才能连接进去，这样非常麻烦。
尤其是经常出差、频繁在多个地点切换的人员，这种情况发生的频率很高。

autowifi就是针对这一场景研发的小工具，它能够将你的wifi密码保存在本地，下次重启系统后，只需要运行它，它就可以自动帮你把wifi连接好，极大方便了移动办公的用户。


## 功能

| 特性 | 描述 |
| --- | --- |
| 极简 | 单一可执行文件 |
| 轻量 | 只有0.1M |
| 便携 | 配置信息保存在可执行文件所在的目录中 |
| 多语言 | 支持英文、简体中文、繁体中文三种界面语言，无需重启即可切换 |
| 安全 | 密码加密本地存储 |


## 平台

| 软件包 | 说明 | 平台 |
| --- | --- | --- |
| autowifi.zip | 32位程序 | WinXP - Win11 x86/x64 |


所有版本见 [GitHub Releases](https://github.com/kinsight12/autowifi/releases)。



## 使用说明

解压出 autowifi.exe, 运行，主界面如下：

![autowifi](./img/readme/autowif_1.jpg)

主界面中，会按信号强度从高到低的顺序排列搜索到的Wifi网络。之前通过autowifi成功连接过的网络，autowifi会在启动时自动将它连接上。

下面的"语言"选择，可以选择 `English`、`简体中文`、`繁体中文` 三种。

如果要连接一个指定的wifi，先在列表中选中它，然后按下面的"连接"按钮，会弹出密码输入对话框：

![autowifi](./img/readme/autowif_2.jpg)

输入密码后，按确定，关闭密码输入对话框，autowifi会尝试连接。如果连接成功，则此Wifi的密码会被保存到本地的配置文件中。

如果后续Wifi的密码被修改，那么可以再次选择这个Wifi，按"连接"按钮，在密码输入对话框中输入新密码即可。

按"刷新"按钮，会重新扫描周围的无线网络。



## 源码

暂不开源。


## License许可

autowifi V1.0，个人用户免费使用，但禁止商用。


## 反馈

如遇到问题，或者有好的建议，请提Issue，谢谢！


## 合作与赞助

如果你希望与 autowifi 合作或赞助 autowifi，欢迎写信至 [kongdesheng@111.com](mailto:kongdesheng@111.com)。


## 联系我

- 邮箱：[kongdesheng@111.com](mailto:kongdesheng@111.com)


