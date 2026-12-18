# 煤球桌宠 · Meiqiu

一只穿红毛衣的约克夏，坐在键盘前陪你工作。你移动光标，煤球会转头、挪动眼睛里的小白点，伸爪握住鼠标。你开始打字，它会帮你按下对应的键。轻点一下，还会歪头冒爱心。

**[下载 Windows 免安装版 v1.1（1.2 MB）](https://github.com/zhubozhenxiu/Meiqiu/releases/download/v1.1/Meiqiu-1.1-Windows.zip)**　·　[查看发布页](https://github.com/zhubozhenxiu/Meiqiu/releases/tag/v1.1)　·　[智能体部署信息](./meiqiu.json)

适用于 Windows 10 / 11，需要 .NET Framework 4.8 或更高的 4.x 版本。解压后双击 **煤球桌宠_1.1_全身版.exe** 即可，无需管理员权限。

<img src="https://github.com/zhubozhenxiu/Meiqiu/releases/download/v1.1/Meiqiu-preview.gif" width="380" alt="煤球坐在键盘前，先跟随鼠标左右看，再伸爪打字，最后歪头冒爱心">

## 交给豆包或其他智能体

将这段话发给能下载文件、操作 Windows 电脑的智能体即可。

> 请帮我在这台 Windows 电脑上部署煤球桌宠 v1.1。读取 https://raw.githubusercontent.com/zhubozhenxiu/Meiqiu/v1.1/meiqiu.json ，从其中的 download_url 下载免安装 ZIP，核对压缩包 SHA-256，解压到当前用户可写的独立文件夹，再核对 EXE 的 SHA-256。校验通过后，以普通用户身份启动一次并检查托盘图标。保留旧版和已有设置，遇到校验失败或系统安全拦截请停止并告诉我。不要修改安全设置，也不要自动开启开机自启动。

如果智能体只能聊天，可以自己点击上方下载链接。请下载 **Meiqiu-1.1-Windows.zip**，GitHub 自动生成的 Source code 压缩包里没有桌宠程序。

## 使用方法

| 想做什么 | 操作 |
| --- | --- |
| 调整位置或大小 | 左键拖动。右键打开「桌宠大小」选择尺寸 |
| 看动作演示 | 右键选择「演示动作」，播放 8 秒后恢复 |
| 开机自启动 | 先将程序放到固定位置，再右键勾选「开机自启动」。下次登录当前 Windows 账号时自动运行，再点一次关闭 |
| 暂时不显示键名 | 右键勾选「隐私模式」或选择「暂停键鼠同步」 |
| 恢复鼠标穿透后的操作 | 双击系统托盘里的小狗图标，煤球会回到主屏右下角 |
| 移动或删除程序 | 先取消自启动，再退出煤球，移动或删除解压文件夹即可 |

开机自启动默认关闭。开启后，程序在当前用户的启动文件夹创建 `Meiqiu-Yorkie.lnk`。偏好设置保存在程序旁的 `Meiqiu11.ini`。

## 隐私与校验

桌宠在本机通过 Windows 原始输入响应键鼠动作，其他窗口在前台时也能同步。程序不联网，不保存按键历史。**默认会短暂显示键名，输入密码、共享屏幕或录屏前请切换隐私模式或暂停同步。**

此版本未做商业代码签名。请确认文件来源，遇到系统拦截时保留系统安全设置。

| 文件 | SHA-256 |
| --- | --- |
| Meiqiu-1.1-Windows.zip | `9E2A23FC4AC90C33595F74E8244A77FBF474D290A9C1D70C394B02DA1354A160` |
| 煤球桌宠_1.1_全身版.exe | `A31D8457890ABF813E94C0C55B59C3CBD3D534A5F4EE0E7005FBEA463297BE96` |

交互灵感来自 [Chingyim/Clack-Clack](https://github.com/Chingyim/Clack-Clack)。煤球桌宠独立开发，本仓库用于发布 Windows 免安装版。
