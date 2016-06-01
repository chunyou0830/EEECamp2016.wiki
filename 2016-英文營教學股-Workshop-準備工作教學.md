# 一、範例程式與 LinkIt 驅動程式安裝
1. 範例教學與驅動程式載點: [載點1](https://github.com/chunyou0830/EEECamp2016/blob/master/Workshop/EEEC2016_LinkIt_Workshop.zip?raw=true)
1. 請將下載的 `EEEC2016_LinkIt_Workshop.zip` 檔案解壓縮，裡面應該會有五個資料夾與一個 .inf 檔
1. 依照連結網頁的指示重新開機：
    * [Windows 8 或 8.1](http://win81stopsign.blogspot.tw/2014/04/win81.html)
    * [Windows 10](http://win10stopsignc.blogspot.tw/2015/09/1.html)
1. 重新開機後，在 `linkit_smart_7688.inf` 檔案上點選右鍵，選擇 `安裝(I)`
![](http://i.imgur.com/ulBQKWw.png)
1. 選擇 `仍然安裝此驅動程式軟體`
1. 完成！

# 二、Arduino IDE 安裝與設定
1. Arduino IDE 程式載點： [Windows Installer](https://downloads.arduino.cc/arduino-1.6.9-windows.exe)
1. 請執行安裝程式，依照步驟進行安裝
1. 安裝完畢後，請開啟 Arduino
1. 點選 `檔案` → `偏好設定` 或快捷鍵 `ctrl`+`,`
1. 將下列網址貼到 `Additional Boards Manager URLs` 格子內（圖片中的網址是錯的）
`http://download.labs.mediatek.com/package_mtk_linkit_smart_7688_index.json`
![](http://i.imgur.com/FAC5rXs.png)
1. 點選 `好` 以儲存設定
1. 點選 `工具` → `板子：XXX` → `Board Manager...`
1. 搜尋並點選 `LinkIt Smart 7688 Duo by Seeed Studio and MediaTek Labs`， 再點選 `Install`
1. 安裝完畢後即可關閉視窗。重新開啟 `工具` → `板子：XXX`，如果有在最下面看到 `LinkIt Smart 7688 Duo`，即表示完成。
![](http://i.imgur.com/K4nEdnm.png)

# 三、手機藍芽遙控 APP 安裝
**本 APP 僅限 Android 手機！請直接使用手機進行下列操作**

1. 請開啟手機的 `設定` → `安全性`，並將 `不明來源（允許安裝來源不明的應用程式）` 選項開啟或打勾
1. 點選本連結下載 .apk 檔案: [載點 Ver.1.1.2](https://raw.githubusercontent.com/chunyou0830/EEECamp2016/master/ArduinoDemo/Bluetooth/EEECamp_Car_1_1_2.apk)
1. 依照指示安裝 APP
1. 開啟名稱為 `EEECamp Car` 的 APP。如果可以看到如下畫面，即表示完成

![](http://i.imgur.com/UkPyfOg.png)