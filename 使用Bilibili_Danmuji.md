# 使用Bilibili_Danmuji

项目地址：https://github.com/BanqiJane/Bilibili_Danmuji

## 1. 部署

### 1.1 下载
从 https://github.com/BanqiJane/Bilibili_Danmuji/releases 下载压缩包。

推荐下载 danmuji-green，自带 java 运行环境，当然，自己本地如果有 java 环境，可以下载常规版本，本人已做测试，java 25-LTS 运行正常。

### 1.2 启动
找个目录解压，然后运行 run.bat 即可，将会启动服务。

### 1.3 测试
启动后 浏览器打开 http://localhost:23333 ，进入页面

<img width="800" alt="bilibili_danmuji_web_login" src="https://github.com/user-attachments/assets/e39409ae-0d1e-4cc4-8c2d-174d68bac140" />

先在左面 登录账号或者自定义cookie，二选一。

<img width="800" alt="bilibili_danmuji_roomid" src="https://github.com/user-attachments/assets/368bec53-e6a3-48db-ac59-33414541fd0b" />

然后右方点击`房间连接`，输入房间号 ，然后点击连接。
房间号(room_id)就是你进入一个直播间，一般是地址栏里 https://live.bilibili.com/ 后面的一串数字。（如果是4位数可能不是room_id，尽量找个长点儿的，_脚本会自动处理短数字不用担心_）。

<img width="800" alt="bilibili_danmuji_web_enter" src="https://github.com/user-attachments/assets/f9cc2079-58be-4f3d-b0b9-546099c857a7" />

然后点击 `网页实时弹幕显示`，再点击连接

进入后页面：

<img width="800" alt="bilibili_danmuji_web" src="https://github.com/user-attachments/assets/24487516-2ff5-466b-8740-f90ed3e375c1" />

到这里就测试成功了

## 2. 接入 BilibiliPotplayer

### 2.1 修改配置文件

    1. 如果你是本机部署，将 http://localhost:23333 填入到 Bilibili_Config.json 中的 bilibiliDanmujiServer 中。

    2. 把 压缩包内 Playback\Statistics\PlaybackStatistics - Bilibili.as 复制到{Potplayer}\Extension\Playback\Statistics\目录下。

### 2.2 设置 Potplayer

首次设置尽量直观，所以 potplayer 设置几个选项。

1. 设置 -> 基本 -> 确认勾选 `不聊天时使用各种浏览器功能`。

<img width="800" alt="potplater_setting_1" src="https://github.com/user-attachments/assets/30e3270c-443d-4013-8430-880bc991c63f" />

2. 设置 -> 默认皮肤 -> 取消勾选 `视频下自动覆盖` 。

<img width="800" alt="potplater_setting_2" src="https://github.com/user-attachments/assets/25cacae3-8059-41c9-ad9b-e800c33d4245" />

3. 设置 -> 扩展功能 下会出现 `播放统计` 选项，进入`播放统计`，将 `BiliBili` 勾选，然后点击确定。

<img width="800" alt="PlaybackStatistics" src="https://github.com/user-attachments/assets/c7cd4e29-d069-4cd2-a7bb-cc2fd9c45248" />

4. 主界面，按F6，确认打开右边播放列表。

<img width="800" alt="potplater_setting_3" src="https://github.com/user-attachments/assets/5d7b6e98-1632-4b8e-89a2-5c06b4772cd9" />

5. 使用 potplayer 打开直播。

<img width="800" alt="bilibili_danmuji" src="https://github.com/user-attachments/assets/062c3ec7-dfef-4ecb-b93b-ff1040b1573b" />
