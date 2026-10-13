# 直播/VOD 窗口

- 目前已对 bilibili 页面添加窄布局效果，推荐使用。
- Potplayer 原生功能，无需任何第三方程序。
- 通过子项目 [BilibiliBroadcastListScript](https://github.com/frostnotfall/BilibiliBroadcastListScript) 生成 BroadcastListScript.js（BilibiliPotplayer项目内 Bilibili - BroadcastListScript.js）。
- BilibiliPotplayer 每次更新都会附带最新版 [BilibiliBroadcastListScript releases](https://github.com/frostnotfall/BilibiliBroadcastListScript/releases)，但不会因 [BilibiliBroadcastListScript](https://github.com/frostnotfall/BilibiliBroadcastListScript) 更新而发布新版，避免打乱发布节奏。可以关注 [BilibiliBroadcastListScript releases](https://github.com/frostnotfall/BilibiliBroadcastListScript/releases) 更新。
- 欢迎对 [BilibiliBroadcastListScript](https://github.com/frostnotfall/BilibiliBroadcastListScript) 提交PR，以支持更多页面。

## 启用
1. F5进入设置 - 扩展功能 - 工具栏 - 直播列表 - 直播列表中显示的地址，选择或者填入"https://www.bilibili.com/" 。
2. 如果是新测试版 Potplayer，存在"直播列表中的脚本"，设为自动选择。
3. 点击确定。

> 注意：不要在`直播/VOD`中登录账号！！！从这里登录 Potplayer 获取不到Cookie！！！

<img width="600" alt="image" src="https://github.com/user-attachments/assets/57379bca-a32d-4d8d-a434-bf55c6bccd78" />

这时会出现 `直播/VOD` WebView2 窗口。可能在播放列表侧，也可能是独立窗口。

<img width="600" alt="image" src="https://github.com/user-attachments/assets/e09d0994-d186-47ee-99b5-5f3559e1210f" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/7f5c3b4d-9115-40e9-b8ab-2ec08ab3c78c" />

注：首次打开 `直播/VOD` 窗口会有缩放效果，点击进入其他页面再点击回到首页就好了。（最新测试版存在此问题，原因未知）

## 使用

- 点击直播与点播内容使用Potplayer打开
- 支持浏览常用页面
    - 动态页面
    - 主站首页及各分区页面
    - 直播首页(新版/旧版) 及直播各分区页面
    - 热门、排行榜页面
    - 用户空间页面
    - 搜索页面
    - 我关注的直播页面

> 所有支持的页面：https://github.com/frostnotfall/BilibiliBroadcastListScript/blob/main/src/page-scopes.json

## 简单示例

**_注：未展示全部支持的页面及Potplayer打开效果，原因为 Github 限制上传文件大小。_**

<img width="960" height="486" alt="BroadcastList" src="https://github.com/user-attachments/assets/14832b20-dcb6-4f28-8a41-6b4d0c612872" />

提示：如果不想通过Potplayer 打开，使用鼠标中间即可通过浏览器打开。

# ------------------

# 聊天窗口

使用聊天窗口有两种方法：
* 基于官方页面（本页方法）
* [使用Bilibili_Danmuji](使用Bilibili_Danmuji)

注意：聊天窗口本质是打开一个web页面，无法控制 Potplayer。

---

该方法同时支持直播与点播。

该方法是 Potplayer 发布新版（支持 MetaData["chatScript"]）之前的一种操作，新版发布支持后就不再需要这种方法了。

原理是通过 WebView2 debug 接口注入`js`实现聊天窗口的显示。

此种方式可以：
- 避免使用 Bilibili_Danmuji 增加的新设备登录。
- 不再受 Bilibili_Danmuji 只支持单个直播间的约束。

## 1. 配置文件设置
* 点播："enableVodChatUrl": true
* 直播：`live` - `liveChatUrl` - "useWebPage": true, "useBilibiliDanmuji": false

## 2. 设置 WebView2 调试模式
### 2.1 注册
* powershell 执行。
* 仅对 Potplayer 生效，不会对其它软件产生干扰。

```powershell
$path = "HKCU:\Software\Policies\Microsoft\Edge\WebView2\AdditionalBrowserArguments"
New-Item -Path $path -Force | Out-Null
New-ItemProperty -Path $path -Name "PotPlayer64.exe" -Value "--remote-debugging-port=9222 --remote-allow-origins=http://localhost:9222" -PropertyType String -Force | Out-Null
New-ItemProperty -Path $path -Name "PotPlayerMini64.exe" -Value "--remote-debugging-port=9222 --remote-allow-origins=http://localhost:9222" -PropertyType String -Force | Out-Null
```
### 2.2 检查
```powershell
Get-ItemPropertyValue -Path "HKCU:\Software\Policies\Microsoft\Edge\WebView2\AdditionalBrowserArguments" -Name "PotPlayer64.exe"
Get-ItemPropertyValue -Path "HKCU:\Software\Policies\Microsoft\Edge\WebView2\AdditionalBrowserArguments" -Name "PotPlayerMini64.exe"
```

返回以下结果代表成功:
```text
--remote-debugging-port=9222 --remote-allow-origins=http://localhost:9222
```

### 2.3 反注册
```powershell
$path = "HKCU:\Software\Policies\Microsoft\Edge\WebView2\AdditionalBrowserArguments"
Remove-ItemProperty -Path $path -Name "PotPlayer64.exe" -ErrorAction SilentlyContinue
Remove-ItemProperty -Path $path -Name "PotPlayerMini64.exe" -ErrorAction SilentlyContinue
```

## 3. 运行脚本
路径：{PotPlayer}\Extension\Media\PlayParse。

### 3.1 安装 Python 环境
安装 Python 并安装 websocket-client。
```python
pip install websocket-client
```

### 3.2 运行（在 Poyplayer 启动前）：
```python
# 带窗口启动
python .\injector.py
# 无窗口启动
pythonw .\injector.py
```

### 3.3 设为开机启动项（可选）

powershell 执行：

```powershell
# 根据环境修改以下三项路径
$Python = "D:\Program Files\Python\Python314\pythonw.exe"
$Script = "D:\Program Files\DAUM\PotPlayer\Extension\Media\PlayParse\injector.py"
$WorkDir = "D:\Program Files\DAUM\PotPlayer\Extension\Media\PlayParse"

$Name = "PotplayerChatScriptInjector"
$Startup = "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup"
$Shortcut = Join-Path $Startup "$Name.lnk"

$WshShell = New-Object -ComObject WScript.Shell
$Link = $WshShell.CreateShortcut($Shortcut)
$Link.TargetPath = $Python
$Link.Arguments = "`"$Script`""
$Link.WorkingDirectory = $WorkDir
$Link.Save()
```

## 4. 效果

### 4.1 直播

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/6ab22454-55c4-4f1b-8274-79951fcee5fb" />

### 4.2 点播

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/960944d1-2633-4b36-87af-475e77283753" />

## 5. 点播聊天窗口使用技巧

### 5.1 深色模式。

"直播/VOD" 页面窗口 或 登录页面窗口 点击头像可设置深色模式。

### 5.2 直接通过 Potplayer 打开
点击红框内元素可直接通过 Potplayer 打开（需要：1. 测试版 26.10.2 及更新版本；2. 仓库最新 Bilibili - ChatScriptVod.js）

<img width="400" alt="image" src="https://github.com/user-attachments/assets/cddd85bb-b8a6-4424-b460-21e74d0ae3dc" />

### 5.3 音乐详情面板
音乐详情面板内视频通过 Potplayer 打开（需要：1. 测试版 26.10.2 及更新版本；2. 仓库最新 Bilibili - ChatScriptVod.js）

<img width="400" alt="image" src="https://github.com/user-attachments/assets/230d3885-9ade-4a2e-ab9d-709617e8c2fd" />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/7ba48961-7390-4abb-8ebc-9710a0c2c09f" />

### 5.4 使用笔记
<img width="400" alt="image" src="https://github.com/user-attachments/assets/121c724e-084d-4ef4-86d0-4bde3b0afd51" />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/447e14a5-25c8-4fed-a9d0-29cb411d48fe" />

### 5.5 弹幕屏蔽列表

**注意：**
- 发送弹幕 及 弹幕效果设置 不会对 Potplayer 产生任何影响。弹幕效果请从配置文件中设置。
- 可以在弹幕`屏蔽列表`中设置屏蔽规则，Potplayer 会在下次打开视频时生效（前提：需设置配置项 "enableCloudBlockList": true）。

<img width="400" alt="image" src="https://github.com/user-attachments/assets/bc171f60-216b-4b39-8b57-b98d45625120" />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/8c678c1c-290d-4254-9750-0ec33c58074b" />

### 5.6 弹幕列表

**注意：** 不支持弹幕时间跳转。

<img width="400" alt="image" src="https://github.com/user-attachments/assets/e1ab1589-1a6f-4769-89ef-12bf75f9d901" />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/63d48d05-4244-4125-98ad-d5e1d6697324" />

## 6. 请关注和参与 [chatScript分享](https://github.com/frostnotfall/BilibiliPotPlayer/discussions/21)
