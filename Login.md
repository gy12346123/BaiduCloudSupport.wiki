##账号登录说明

![账号登录略缩图](https://raw.githubusercontent.com/gy12346123/BaiduCloudSupport/master/PreviewShot/Login.png)

程序主窗口上半部截图，绿色框中的按钮用于登录PCS授权（PCS），获取access_token及简单的账户信息。<br>

蓝色框中的按钮用于登录百度云网页版（BDC），获取Cookie存储于本地。<br>

紫色框用于展示用户信息，在获取PCS权限后即可展示。<br>

完成PCS授权后可以使用本程序的部分功能，完成PCS及BDC的授权后即可使用全部功能。<br>

##授权信息保存

PCS的授权信息保存于程序根目录下 BaiduCloudSupport.exe.config 文件中。<br>

BDC的Cookie保存于 程序根目录\Cookie\BaiduCloud.txt 文件中。<br>

程序获取的任何授权信息均保存于本地。

##清除授权信息

在程序设置->清理痕迹 中将逐步支持清理授权信息。