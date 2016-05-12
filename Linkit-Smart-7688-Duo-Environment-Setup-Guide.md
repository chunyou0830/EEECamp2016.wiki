This guide will teach you:
* How to install the Linkit Smart 7688 Duo driver in Windows
* How to install the additional board in Arduino IDE.

We will finish the rest of the process next week and test it.

***This guide is only for NTHUEE 2016 English Camp Teaching Team. Some steps were ignored for complete installation.
If you are searching for a complete setup guide, you can reference to the [official document of MediaTek Labs](http://labs.mediatek.com/site/global/developer_tools/mediatek_linkit_smart_7688/get_started/7688_duo/get_hardware_and_software/index.gsp).***

# Part 1. Install the COM port driver
1. Download the installer to your computer and extract to anywhere you want:
[http://download.labs.mediatek.com/mediatek_linkit_smart_7688_duo-windows-com-port-driver.zip](http://download.labs.mediatek.com/mediatek_linkit_smart_7688_duo-windows-com-port-driver.zip)
1. Restart your computer by these steps:
    * [Windows 8.1](http://win81stopsign.blogspot.tw/2014/04/win81.html)
    * [Windows 10](http://win10stopsignc.blogspot.tw/2015/09/1.html)
1. Right click on the extracted installer and select 「安裝」
![](http://i.imgur.com/ulBQKWw.png)
1. Select 「仍然安裝此驅動程式軟體」
1. Finish.

# Part 2. Install the Arduino IDE Additional Board Manager
1. Open your Arduino IDE.
1. Click 「檔案」→「偏好設定」 or by hot-key: ctrl+comma
1. Paste the following URL to the "**Additional Boards Manager URLs**" text box. (The URL in the picture is wrong)
`http://download.labs.mediatek.com/package_mtk_linkit_smart_7688_index.json`
![](http://i.imgur.com/FAC5rXs.png)
1. Click 「好」 to save the settings. Click 「工具」→「板子：XXX」→「Board Manager」:
![](http://i.imgur.com/i8RDLOY.png)
1. Find and select the board "**LinkIt Smart 7688 Duo** by **Seeed Studio and MediaTek Labs**", then click "Install".
1. After the installation is finished, you can close the manager.
1. You should see the **LinkIt Smart 7688 Duo** option in your 「板子」 if you installed it correctly.
![](http://i.imgur.com/K4nEdnm.png)