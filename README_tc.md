<p align="center">
  <img src="./img/readme/autowifi.png" alt="autowifi" width="128" />
</p>

<h1 align="center">autowifi</h1>

<p align="center">
  自動幫你連接wifi
</p>

<p align="center">
  <a href="./README_en.md">English</a> | 簡體中文 | <a href="./README_tc.md">繁體中文</a>
</p>

## 背景

[《打造永不崩潰的Windows》](https://github.com/kinsight12/starter/blob/main/docs/unbreakable_windows_tc.md)文章中，提供了 `系統還原軟件+Starter軟件` 這種比較完美的方案，讓Windows系統永無故障，各種應用軟件在Starter的管理下都可以正常使用。

對於經常移動辦公的用戶，實施了 `系統還原軟件+Starter軟件` 方案後，每次重啟系統都恢復至初始鎖定的狀態，導致新的辦公地點的wifi網絡又需要重新手輸密碼才能連接進去，這樣非常麻煩。
尤其是經常出差、頻繁在多個地點切換的人員，這種情況發生的頻率很高。

autowifi就是針對這一場景研發的小工具，它能夠將你的wifi密碼保存在本地，下次重啟系統後，只需要運行它，它就可以自動幫你把wifi連接好，極大方便了移動辦公的用戶。


## 功能

| 特性 | 描述 |
| --- | --- |
| 極簡 | 單一可執行文件 |
| 輕量 | 只有0.1M |
| 便攜 | 配置信息保存在可執行文件所在的目錄中 |
| 多語言 | 支持英文、簡體中文、繁體中文三種界面語言，無需重啟即可切換 |
| 安全 | 密碼加密本地存儲 |


## 平臺

| 軟件包 | 說明 | 平臺 |
| --- | --- | --- |
| autowifi.zip | 32位程序 | WinXP - Win11 x86/x64 |


所有版本見 [gitHub releases](https://github.com/kinsight12/autowifi/releases)。



## 使用說明

解壓出 autowifi.exe, 運行，主界面如下：

![autowifi](./img/readme/autowif_1.jpg)

主界面中，會按信號強度從高到低的順序排列搜索到的Wifi網絡。之前通過autowifi成功連接過的網絡，autowifi會在啟動時自動將它連接上。

下面的"語言"選擇，可以選擇 `English`、`簡體中文`、`繁體中文` 三種。

如果要連接一個指定的wifi，先在列表中選中它，然後按下面的"連接"按鈕，會彈出密碼輸入對話框：

![autowifi](./img/readme/autowif_2.jpg)

輸入密碼後，按確定，關閉密碼輸入對話框，autowifi會嘗試連接。如果連接成功，則此Wifi的密碼會被保存到本地的配置文件中。

如果後續Wifi的密碼被修改，那麼可以再次選擇這個Wifi，按"連接"按鈕，在密碼輸入對話框中輸入新密碼即可。

按"刷新"按鈕，會重新掃描周圍的無線網絡。



## 源碼

暫不開源。


## License許可

autowifi V1.0，個人用戶免費使用，但禁止商用。


## 反饋

如遇到問題，或者有好的建議，請提Issue，謝謝！


## 合作與贊助

如果你希望與 autowifi 合作或贊助 autowifi，歡迎寫信至 [kongdesheng@111.com](mailto:kongdesheng@111.com)。


## 聯繫我

- 郵箱：[kongdesheng@111.com](mailto:kongdesheng@111.com)


