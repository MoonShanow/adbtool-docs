```markdown
---
layout: default
title: ADBTool 2.0 User Guide
nav_order: 1
---

# ADBTool 2.0 User Guide

**最后更新**: 2026-04-15

---

## 📑 目录

- [设计初衷 / Design Intent](#设计初衷--design-intent)
- [主界面 (Main Panel)](#主界面-main-panel)
  - [主界面显示 (UI)](#主界面显示-ui)
  - [主界面按钮 (Buttons)](#主界面按钮-buttons)
- [功能区面板 (Feature Panel)](#功能区面板-feature-panel)
  - [设备功能 (Devices Features)](#设备功能-devices-features)
  - [应用功能 (Application Features)](#应用功能-application-features)
  - [遥控器功能 (Remote Features)](#遥控器功能-remote-features)
- [日志输出面板 (Log Output Panel)](#日志输出面板-log-output-panel)
- [弹窗面板功能 (Popup Panel Features)](#弹窗面板功能-popup-panel-features)
- [设置面板 (Settings Panel)](#设置面板-settings-panel)
- [其他工具 (Other Tools)](#其他工具-other-tools)
  - [网页书签 (Website Bookmarks)](#网页书签-website-bookmarks)
  - [下载版本包 (Download Package)](#下载版本包-download-package)
  - [压缩视频 (Compress Video)](#压缩视频-compress-video)
- [版本发布 (Released Versions)](#版本发布-released-versions)

---

## 设计初衷 / Design Intent

设计初衷：在我们日常工作中，经常会碰到需要使用 adb 命令的情况，大部分同事会将常用的命令集中在备忘录或其他文档中，供需要的时候使用。若需要使用多条 ADB 命令时，需要重复打开文档→复制命令→打开终端→执行命令这些过程。基于简化操作和便于使用的原则，重构了此工具的界面并新增了很多新功能。ADB 工具 2.0 具体细节介绍请见详解。

**Design Intent**: In our daily work, we frequently encounter situations requiring the use of ADB commands. Most colleagues compile commonly used commands into memos or other documents for reference when needed. When multiple ADB commands are required, the process involves repeatedly opening documents → copying commands → launching the terminal → executing commands. Guided by principles of streamlined operation and friendliness, we have redesigned this tool's interface and introduced numerous new features. For detailed specifications of ADB Tool 2.0, please refer to the comprehensive overview.

---

## 主界面 (Main Panel)

### 主界面显示 (UI)

![主界面](images/image-2025-12-18_17-25-42.png)

在初次打开此工具时，UI 界面显示如上图所示。较之于 1.0 版本在界面上进行了更新和美化，能够更直观的去使用它。

### 主界面按钮 (Buttons)

![主界面按钮](images/image-2025-12-18_17-45-17.png)

#### 按钮说明

**1. 连接设备按钮**（点击可连接设备）

![连接按钮](images/image-2026-1-9_16-0-43.png)

当连接设备后，会显示两个功能按钮，包括显示设备和断开连接。

**2. 连接类型下拉选择框**

包含 USB 方式连接（默认连接方式）和 IP 地址连接，IP 地址默认为 192.168.1.101（方便使用 dongle 进行连接的设备）。若使用局域网方式进行连接，可修改 IP 地址后尝试连接。

![连接类型](images/image-2025-12-18_17-46-57.png)

**3. 设置/浮窗/缩小/关闭按钮组**

- **齿轮按钮**：打开设置界面
- **浮窗按钮**：点击后将置于顶层显示应用的图标
- **缩小按钮**：点击后将程序收置于系统托盘中
- **关闭按钮**：初次点击后会弹出如下窗口

![关闭选项](images/image-2025-12-18_17-54-57.png)

勾选 "Exit to tray" 并点击 "Yes" 保存后，之后每次点击关闭按钮都会将程序退出至托盘。勾选 "Cancel" 并点击 "Yes" 保存后，之后每次点击关闭按钮，程序将直接关闭。

**4. 移动工具位置**

鼠标移动至此区域并长按鼠标左键，可移动工具位置。

**5. 程序图标**

点击后可将程序界面恢复至初始显示状态。

**6. 具体功能按钮组**

连接设备后才可使用。

**7. 弹窗按钮/文件夹/网页相关操作按钮组**

- **弹窗按钮**
- **文件夹**：点击后会打开程序的默认文件夹（在设置界面可修改默认路径）
- **网页相关**：包含书签功能和下载应用包

---

## 功能区面板 (Feature Panel)

### 设备功能 (Devices Features)

#### 功能区界面

![功能区界面](images/image-2026-1-9_13-56-6.png)

"Device" 功能区，包含 "Info" / "Option" / "Tools" / "Root(Only)" 单选按钮，点击单选按钮会显示具体的功能功能区功能，具体功能执行后，有输出的信息会显示在信息显示区域。

#### Info 按钮组

![Info按钮组](images/image-2026-1-9_14-7-39.png)

**功能说明：**

- **DSN**: 设备序列号
- **Version**: 设备版本
- **Build**: 当前版本在 Kbits 上对应的序列值

![Build信息](images/image-2026-1-9_14-11-36.png)

- **Details**: 显示设备的所有参数信息，包含版本号、locale、设备时间、是否支持 Dolby Vision 等等
- **Wifi Info**: 将显示已连接的 Wifi 的相关信息

![Wifi信息](images/image-2026-1-9_14-15-29.png)

#### Option 按钮组

![Option按钮组1](images/image-2026-1-9_14-27-13.png)
![Option按钮组2](images/image-2026-1-9_14-27-35.png)

**功能说明：**

**Connect wifi**（需选中设备上待连接的任意 wifi）

点击后会在主界面左下角显示输入密码的功能区。点击发送按钮 (3) 即可将密码输入到设备中。

1. Wifi SSID 列表下拉选择框
2. SSID 对应的密码
3. 发送按钮

![连接Wifi](images/image-2026-1-9_14-32-12.png)

**其他功能：**

- **Reboot**: 重启设备
- **Factory Reset**: 强制恢复出厂
- **Clear Cache**: 清除设备缓存

点击后会主界面左下角显示清除缓存的功能区，点击 "clear" 按钮将清除对应的缓存。

1. 可供清理的类型下拉框（包含 ADB 日志缓存、系统缓存、Ambient 应用缓存）
2. 执行清理按钮

![清除缓存](images/image-2026-1-9_14-36-5.png)

- **Fastboot/Exit Fastboot**: 进入/退出 fastboot 模式
- **Settings**: 点击后设备将跳转到 settings 界面
- **Wifi Off/Wifi On**: 关闭/打开 wifi

#### Tools 按钮组

![Tools按钮组](images/image-2026-1-9_14-45-57.png)

**功能说明：**

**ADB Push**: 根据界面提示操作，即可将本地文件传输进设备

![ADB Push](images/image-2026-1-9_14-48-5.png)

**ADB Pull**: 需在输入框中输入完整的设备路径及文件名称，即可将设备中的文件导出到本地

![ADB Pull](images/image-2026-1-9_14-51-15.png)

**其他功能：**

- **ScreenShot**: 对设备当前界面进行截图（会自动导出到工具文件夹中）
  - ⚠️ **Tips**: 由于各大厂商基于安全限制，所有视频流无法截图，若截图为黑屏属正常现象
- **X-Ray**: 打开设备自带的 X-Ray 工具面板
- **Frame Drop**: 显示当前播放视频的帧频、音频信息
- **Remount**: 打开设备某些文件夹的读写权限（多用于 DEM 测试，不常用）

#### Root(Only) 按钮组

![Root按钮组1](images/image-2026-1-9_15-14-23.png)
![Root按钮组2](images/image-2026-1-9_15-14-45.png)

**仅适用于已经 root 的设备**

**功能说明：**

- **IDME**: 显示设备 IDME 信息
- **Change PFM**: 修改设备 pfm
- **OTA Clear**: 终止并清除正在下载的 OTA 进程及文件
- **Wifi Signal**: 显示已连接的 wifi 信号强弱信息
- **OTA File(F)/OTA File(D)**: 查看 Full/Diff OTA 文件是否已存在
- **Bluetooth Off/On**: 关闭/打开 Bluetooth
- **Voice View**: 打开 Voice View
- **Screen Magnifier**: 屏幕放大器
- **Skip Remote**: 跳过遥控器配对（仅在 OOBE 设备刚启动时有效）

---

### 应用功能 (Application Features)

#### Application 相关功能区

![Application功能区](images/image-2026-1-9_15-20-36.png)

包含对 app 相关的操作，选择下拉列表框的对应选项可切换到不同的功能面板。例如：install apk 文件到设备，查看设备已装 app 的信息等。

#### Install APK

**Install Apk**: 拖动或手动选择 apk 文件，点击安装按钮即可进行安装

![Install APK](images/image-2026-1-9_15-49-42.png)

#### App Details Page

设备上显示对应 app 的 detail 界面。

在下拉选择框中选中任意 app 名称，将显示 "Detail Page" 按钮，点击 "Detail Page" 按钮即可显示 app detail 界面。

![App列表](images/image-2026-1-9_15-26-1.png)

**功能说明：**

1. 应用下拉选择框
2. "Search" 按钮 - 点击后会显示输入框，可搜索对应的 app 名称

![搜索功能](images/image-2026-1-9_15-31-45.png)

3. "Detail Page" 按钮

![Detail Page按钮](images/image-2026-1-9_15-27-0.png)

#### Check Apps

显示 app 包名以及版本信息

![Check Apps](images/image-2026-1-9_15-38-26.png)

**功能说明：**

1. 勾选 "Only 3P APP" 复选框后，点击 "Show Packages" 按钮，仅显示 3P app 的所有应用包；不勾选会显示所有应用包

2. 包名显示区域：鼠标右键任意包名，将显示 "version" / "clear data" / "uninstall" 列表功能项

![右键菜单](images/image-2026-1-9_15-40-48.png)

- **version**: 点击此按钮会在 (3) 中显示当前所选包的相关信息
- **clear data**: 清除应用包数据和缓存
- **uninstall**: 卸载应用包（⚠️ **仅对 3P app 生效**）

3. 具体包的信息显示区域：包含当前包的版本、签名等

#### Quick Search

在 "Check Apps" 界面中通过键盘快捷键（**Ctrl+F**）可打开搜索面板，在此面板中输入对应包名即可筛选出对应的包名。

![搜索面板](images/image-2026-1-9_15-53-32.png)

**示例：ambient**

![搜索示例](images/image-2026-1-9_15-47-30.png)

---

### 遥控器功能 (Remote Features)

#### Remote 相关功能区

**鼠标点击 (Mouse Click)**

![鼠标控制](images/image-2026-1-9_15-56-38.png)

**键盘按键 (Keyboard Keys)**

![键盘控制](images/image-2026-1-9_15-56-51.png)

提供鼠标点击和键盘操控两种方式来控制设备（仅包含遥控器对应的功能实现，语音功能除外）。

---

## 日志输出面板 (Log Output Panel)

### 信息显示区域

![日志输出](images/image-2026-1-9_15-58-27.png)

### 功能说明

此界面仅对有输出的命令生效，其输出内容会显示在此处。

1. **内容显示区**
2. **搜索功能按钮**

功能按钮组：可在弹出的搜索框中输入带搜索的文本内容，方便快速定位所需信息。

![搜索框](images/image-2026-1-9_16-4-16.png)

**示例：**

![搜索示例](images/image-2026-1-9_16-7-42.png)

当输入 build 点击搜索（放大镜），即可标记出包含 build 的文本，可通过左箭头/右箭头按钮导航至上一个或下一个搜索结果。

---

## 弹窗面板功能 (Popup Panel Features)

### 弹窗功能面板

![弹窗面板](images/image-2026-1-9_16-10-42.png)

### 功能说明

**1. 返回按钮**

点击可退出到主功能区界面。

**2. 快速访问功能区**

此功能区包含一些主界面中常用到的功能，还包含其他功能。

- **ADB Logs**: 导出 adb 缓存日志并打开程序文件夹定位至导出的文件
- **Dump Logs**: 另一种 adb 日志（不常用）
- **Silent OTA**: 立即触发并执行 Silent OTA 操作

**3. 文本输入区域**

![文本输入](images/image-2026-1-9_16-16-48.png)

- **full content**: 可输入整个 adb command
- **adb shell**: 输入所需的 shell 命令即可
- **text(only)**: 将文本输入到设备中（常用于搜索应用或影片名称）

点击 "发送按钮图标" 或 "键盘回车键" 即可执行输入框中的内容。

**4. 信息显示区域**

功能同主界面 "信息显示区域"。

---

## 设置面板 (Settings Panel)

### Settings 界面

![Settings界面](images/image-2026-1-9_16-23-28.png)

### 设置项说明

包含程序的一些设置项：

#### 1. Close Panel

- **"Exits to tray"**: 程序退出至系统托盘
- **"Exit program"**: 结束程序运行

#### 2. Reset

点击齿轮按钮，可完成对程序初始化操作。

#### 3. Wifi Password

此列表中的 wifi 信息与主面板功能的连接 wifi 功能数据共享。

![Wifi密码管理](images/image-2026-1-9_16-27-45.png)

**Change Password**:

选中任意 SSID，点击 lock 按钮，当密码发生变动后，即可修改当前 SSID 的密码。

![修改密码1](images/image-2026-1-9_16-35-33.png)
![修改密码2](images/image-2026-1-9_16-36-52.png)

**Add New**:

输入对应的 SSID 和 Password，点击 "Add" 按钮可完成新 wifi 密码的添加。

![添加新Wifi](images/image-2026-1-9_16-37-31.png)

**Delete One**:

在 SSID 下拉列表中选中对应的 SSID 名称，点击 "Delete" 按钮可删除 wifi 密码。

![删除Wifi](images/image-2026-1-9_16-40-35.png)

#### 4. Default Export Folder

![文件夹设置](images/image-2026-1-9_16-42-28.png)

点击对应的 "Change" 按钮，可修改导出的日志或文件路径。

---

## 其他工具 (Other Tools)

### Website 相关功能

![Website功能1](images/image-2026-2-2_17-40-22.png)
![Website功能2](images/image-2026-2-2_17-40-40.png)
![Website功能3](images/image-2026-2-2_17-41-16.png)

鼠标移动到文件夹旁边的应用按钮图标上，将显示 "书签" / "下载版本包" / "压缩视频" 功能面板。

### 网页书签 (Website Bookmarks)

#### 书签功能

![书签功能](images/image-2026-1-9_16-47-15.png)

**功能说明：**

1. **书签类别下拉列表框**（仅分 Kbitis 和 Other 两种），点击不同的类别将显示不同的书签列表
2. **书签列表项**：显示所有当前类别的网页书签
3. **网页链接**：选中具体的网页书签后，此处将显示对应的网页链接
4. **添加/修改/打开**

**添加**：若未选择任何网页书签，此功能按钮可打开新增链接界面，输入对应的信息点击保存，即可添加到书签列表中。

![添加书签](images/image-2026-1-9_16-51-34.png)

**打开**：若选中任意书签后，此功能将调用默认浏览器打开网页。

![打开书签](images/image-2026-1-9_16-53-34.png)

**修改**：鼠标右键任意书签，可选择删除此书签或修改当前书签的网页链接。

![修改书签1](images/image-2026-1-9_16-54-58.png)

当点击 "Edit" 按钮后，网页链接区域变为可编辑状态，此时填入新的 link 即可完成当前书签的变更。

![修改书签2](images/image-2026-1-9_16-56-48.png)

---

### 下载版本包 (Download Package)

![下载版本包](images/image-2026-1-9_17-5-2.png)

初次使用需填入 bot 相关的账号信息（⚠️ **若无对应账号，此功能无法使用，基于账号安全考虑，此处不分享**）

**使用步骤：**

1. 点击 "Get Build" 将显示 Checking，若 bot 账号信息更新，将弹出之前的 Tips 窗口供修改密码。

![检查中](images/image-2026-1-9_17-6-31.png)

等待执行完后，即可得到相应的 Project、Branch 信息。

![获取信息](images/image-2026-1-9_17-6-42.png)

选中所需下载的具体 project、branch 后，输入所需显示的版本条目，点击 "Show Build list" 将显示当前所选分支的项目包列表。

![显示列表](images/image-2026-1-9_17-12-17.png)

列表中将显示当前分支下对应的版本信息：包含版本状态、版本时间、STU 状态和 GM 或 Beta 版本标识等。

![版本列表1](images/image-2026-1-9_17-15-53.png)
![版本列表2](images/image-2026-1-9_17-16-20.png)

2. 鼠标点击任意版本序列号，点击 "Download" 按钮，即可开始下载版本包。

下载完成后会通知栏会进行提示且会弹窗询问是否解压文件。若选择解压，将自动解压文本并在解压完毕后打开相应目录。

![下载过程1](images/image-2026-1-9_17-24-28.png)
![下载过程2](images/image-2026-1-9_17-26-15.png)
![下载过程3](images/image-2026-1-9_17-27-54.png)
![下载完成](images/image-2026-1-9_17-29-7.png)

---

### 压缩视频 (Compress Video)

![压缩视频](images/image-2026-2-2_17-43-45.png)

点击 "Open" 按钮选择视频，或直接将视频拖动到此界面中，设定需要压缩的码率（0.1Mbps-5Mbps）之间，设定完成后，点击 Compress 将启动压缩视频的进程，进度条将进行工作状态切换。

![压缩中](images/image-2026-2-2_17-48-41.png)

在视频压缩结束后，当前窗口将显示视频压缩完毕的提示信息，并自动打开文件夹且选中已压缩完成的视频。

![压缩完成](images/image-2026-2-2_17-49-27.png)

**文件已存在提示：**

若出现视频文件已存在的提示：

![文件存在](images/image-2026-2-2_17-50-42.png)

此时点击左箭头按钮，在弹窗的命令输入窗口中，输入 "y" 并点击右侧的发送按钮，或在命令输入行内按回车键即可。

![输入y](images/image-2026-2-2_17-51-26.png)
![确认覆盖](images/image-2026-2-2_17-52-15.png)

---

## 版本发布 (Released Versions)

**可用版本：**

- [release-2.1](https://drive.corp.amazon.com/documents/shiwenz@/tools/ADBTools.zip)
- [release-2.2](https://drive.corp.amazon.com/documents/shiwenz@/tools/ADBTools%202.2.zip)
- [release-2.3](https://drive.corp.amazon.com/documents/shiwenz@/tools/ADBTools%202.3.zip)
- [release-2.4](https://drive.corp.amazon.com/documents/shiwenz@/tools/ADBTools%202.4.zip)
- [release-2.5](https://drive.corp.amazon.com/documents/shiwenz@/tools/ADBTools%202.5.zip)

---

## 💬 反馈与建议

**Tips**: 此工具可能在使用过程中存在少许 bug，若朋友们发现了可在此 Wiki 中留言，我将尽快对其进行修复。若有其他功能需要使用，也可在 wiki 中留言，我将尽我所能去完善此工具，以简化大家执行 adb 命令的操作。谢谢大家~

**Tips**: This tool may contain minor bugs during use. If you encounter any issues, please leave a comment on this Wiki, and I will address them promptly. Should you require additional features, feel free to suggest them here as well. I will do my best to enhance this tool and simplify your ADB command operations. Thank you all!

---

**文档生成时间**: 2026-04-15

```