# PotPlayer AngelScript 开发参考

> 参考版本：**26.10.19(1.7.23156 )**
>
> 本次更新依据：该版本安装目录中的 `Extension/api.txt` 与 `Extension/Media/PlayParse/MediaPlayParse - YouTube.as`；声明代码块优先采用用户提供的 `Extension/as.predefined`。

本页区分三类依据：`api.txt` 明文约定、随附 YouTube 脚本示例、`as.predefined` 及原文中的静态分析或实测笔记。示例中的字段、去重规则及网页选择器属于该脚本实现，不能直接视为所有扩展的通用约定。两份来源没有说明的旧结论会单独标注，尚未在参考版本中重新验证。

本次核对的本地来源：

- `D:/Program Files/DAUM/PotPlayer/Extension/api.txt`
- `D:/Program Files/DAUM/PotPlayer/Extension/Media/PlayParse/MediaPlayParse - YouTube.as`
- `D:/Program Files/DAUM/PotPlayer/Extension/as.predefined`（声明底稿）

PotPlayer 的脚本引擎是 AngelScript。下文 AngelScript 宿主接口与网页 JavaScript 消息分别运行在播放器脚本环境和 WebView2 页面中。

# Media PlayParse

```text
{PotPlayer}\Extension\Media\PlayParse\MediaPlayParse - *.as
```

## 回调与入口

YouTube 脚本实际定义的入口包括：

```angelscript
string GetTitle()
string GetVersion()
string GetDesc()
string GetWebAccountUrl()
string GetWebAccountDomain()
string GetBroadcastListUrl()
string GetBroadcastListScript()
bool PlayitemCheck(const string &in path)
string PlayitemParse(const string &in path, dictionary &MetaData, array<dictionary> &QualityList)
bool PlaylistCheck(const string &in path)
array<dictionary> PlaylistParse(const string &in path)
```

`PlayitemCheck()` 判断是否处理该链接；示例的 `PlayitemParse()` 返回解析得到的播放 URL，无法解析时返回空字符串，同时通过两个引用参数提供元数据和可选流。示例会检查 `@MetaData !is null`、`@QualityList !is null`，编写同类解析器时应注意调用上下文。

脚本头部还列出了 `OnInitialize()`、`OnFinalize()`、登录相关入口、`ServerCheck()`、`ServerLogin()`、`ServerLogout()`、`PlayitemCancel()`、`PlaylistCancel()`、`GetStatus()` 等回调说明；这些仅见于注释，本文件未实现。头部的单参数 `PlayitemParse()` 注释不如实际定义及 `api.txt` 完整，应以上面的三参数形式为本页参考。

`GetVersion()` 在此示例中返回 `"1"`，是扩展版本，不能当作 PotPlayer 版本。宿主版本由 `HostGetVersion()` 取得，API 版本由 `HostGetAPIVersion()` 取得。

## PlayitemParse

### MetaData

以下字段及类型均由 `api.txt` 明文列出，全部可选。

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `vid` | `string` | 站点内唯一且稳定的视频 ID；多分 P 视频的每一 P 应有独立 ID |
| `webUrl` | `string` | 视频的规范网页 URL |
| `title` | `string` | 标题 |
| `author` | `string` | 作者 |
| `content` | `string` | 简介 |
| `date` | `string` | 日期；YouTube 示例取日期文本前 10 个字符 |
| `fileExt` | `string` | 文件扩展名；YouTube 示例的最终值可带前导点 |
| `thumbnail` | `string` | 缩略图 URL |
| `viewCount` | `string` | 播放次数 |
| `likeCount` | `string` | 点赞数 |
| `dislikeCount` | `string` | 点踩数 |
| `errorMessage` | `string` | 播放失败时显示的消息 |
| `duration` | `int` | 时长，单位为毫秒 |
| `seek` | `int` | 初始播放位置，单位为秒 |
| `type3D` | `int` | `1`：SBS half；`2`：SBS full；`3`：T&B half；`4`：T&B full |
| `is360` | `int` | `1` 表示 360 度视频 |
| `is180` | `int` | `1` 表示 180 度视频，同时需要设置 `is360` |
| `chatUrl` | `string` | 聊天窗口打开的页面 |
| `chatScript` | `string` | 注入 `chatUrl` 页面的 JavaScript，需要同时设置 `chatUrl` |
| `subtitle` | `array<dictionary>` | 字幕列表，见下表 |
| `chapter` | `array<dictionary>` | 章节列表，见下表 |

`vid` 与 `webUrl` 的站点域名（未提供 `webUrl` 时取打开链接的域名）一起构成“记忆播放位置”的键，例如 `bilibili.com|BV1xx`，也用于记忆音轨和字幕轨。网络 URL 只有设置 `vid` 才会被记忆，因为同一个视频可以带不同查询参数打开；不要使用随请求变化的流 URL 或临时参数作为视频 ID。

`seek` 仅在没有其他指定起点时生效：命令行起点、播放列表位置、YouTube `t=` 等起点优先于它；它又优先于已记忆的播放位置。注意它与 `duration` 的单位不同。

#### MetaData["subtitle"]

每项为一个 `dictionary`：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `name` | `string` | 显示名称 |
| `langTranslated` | `string` | 翻译后的语言名称 |
| `langOriginal` | `string` | 原始语言名称 |
| `langCode` | `string` | 语言代码 |
| `kind` | `string` | `"asr"` 表示自动字幕；普通字幕可不设置 |
| `url` | `string` | 字幕地址，与 `fileContent` 二选一 |
| `fileContent` | `string` | 字幕文本内容，与 `url` 二选一 |

YouTube 示例会构造 VTT 字幕 URL，并写入 `name`、`url`、`langCode` 以及来源中存在的 `kind`。

#### MetaData["chapter"]

每项为一个 `dictionary`：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `title` | `string` | 章节标题 |
| `time` | `string` | 章节起点，毫秒数的字符串 |
| `time_second` | `string` | 章节起点，秒数或 `hh:mm:ss` 字符串 |

起点使用 `time` 或 `time_second`。YouTube 示例写入 `title` 和 `time`，其中 `timeRangeStartMillis` 被转换为字符串。

### QualityList

`api.txt` 给出了参数类型 `array<dictionary>`，未列出其字段协议。下表按 YouTube 脚本 `QualityListItem` 的成员及 `toDictionary()` 整理，表示该示例实际写入的类型；其中部分字段也用于脚本内部选择和去重，不能仅凭写入就断定宿主一定读取。

| 字段 | 示例类型 | 含义或用途 |
| --- | --- | --- |
| `url` | `string` | 流 URL |
| `quality` | `string` | 画质或码率的显示文本 |
| `qualityDetail` | `string` | 详细显示文本 |
| `resolution` | `string` | 分辨率文本 |
| `bitrate` | `string` | 用于显示的码率文本，而非整数 |
| `format` | `string` | 格式或编码相关显示文本 |
| `itag` | `int` | YouTube 流配置标识 |
| `fps` | `double` | 帧率 |
| `type3D` | `int` | 示例中的流级 3D 标记；其类成员注释与 MetaData 的枚举说明不同，勿直接套用 |
| `is360` | `bool` | 流级 360 度标记 |
| `is180` | `bool` | 流级 180 度标记 |
| `isHDR` | `bool` | 流级 HDR 标记 |
| `audioName` | `string` | 音轨名称 |
| `audioCode` | `string` | 音轨代码，用于区分音轨 |
| `audioIsDefault` | `bool` | 默认音轨标记 |
| `bitrateVal` | `int` | 数值码率，用于示例内部比较 |

`AppendQualityList()` 按 `itag` **和** `audioCode` 合并同类条目，因此不能要求整个列表中的 `itag` 单独唯一。对于同一音轨代码、同类 MP4 音频或 WebM 音频，示例比较 `bitrateVal` 并保留较高者；它还会补全已有条目的文本和 URL。

原文关于“`itag` 参与宿主默认画质选择”“当前 URL 与列表项相同也未必选中”“首项不一定是默认项”的说明保留为历史实测笔记；这两份来源未给出宿主选择算法，本次未重新验证。

### 元数据写入示例

下面仅展示字段类型和单位，播放 URL 应由站点解析逻辑提供：

```angelscript
void FillExampleMetaData(dictionary &MetaData)
{
    MetaData["vid"] = "video-id-part-1";
    MetaData["webUrl"] = "https://example.com/watch/video-id";
    MetaData["title"] = "示例视频";
    MetaData["duration"] = 120000; // 毫秒
    MetaData["seek"] = 30;         // 秒
    MetaData["viewCount"] = "12345";

    array<dictionary> chapters;
    dictionary chapter;
    chapter["title"] = "第一章";
    chapter["time"] = "0";        // 毫秒数的字符串
    chapters.insertLast(chapter);
    MetaData["chapter"] = chapters;
}
```

## PlaylistParse

```angelscript
array<dictionary> PlaylistParse(const string &in path)
```

`api.txt` 未列出播放列表字段协议。YouTube 示例实际写入以下字段：

| 字段 | 示例类型 | 含义 |
| --- | --- | --- |
| `title` | `string` | 标题 |
| `url` | `string` | 视频网页 URL |
| `thumbnail` | `string` | 缩略图 URL，存在时写入 |
| `duration` | `string` | 示例不同分支使用时长显示文本或秒数字符串，不能统一解释为毫秒整数 |
| `current` | `string` | 当前项写入 `"1"`，其他项通常省略 |

示例通过 `IsArrayExist()` 按 URL 去重，并在网络获取和遍历过程中调用 `HostIncTimeOut(5000)` 延长当前函数超时。

以下补充字段沿用原文记录，未被本次两份来源确认，不作为参考版本的类型保证：

| 字段 | 历史记录类型 | 历史备注 |
| --- | --- | --- |
| `author` | `string` | 可选 |
| `date` | `string` | 可选 |
| `season` | `string` / `int` | 当前季 |
| `seasons` | `string` / `int` | 与 `date`、`author` 等竞争 UI 元信息显示位置 |
| `episode` | `string` / `int` | 可选 |
| `episodes` | `string` / `int` | 与 `date`、`author` 等竞争 UI 元信息显示位置 |
| `year` | `int` | 可选 |
| `rating` | `int` | 可选 |
| `season_count` | `int` | 可选 |

原文将 `title`、`url` 标为必须，将 `current` 记为 `bool` / `int`，将 `duration` 记为毫秒整数。前两项的必填性未见于本次 API 文档；后两项已按上表补充 YouTube 示例的实际类型，不能推断为只接受单一类型。

# 网页、账号与宿主消息

## 网页入口与脚本注入

YouTube 示例的返回值为：

| 入口 | 示例返回值或用途 |
| --- | --- |
| `GetWebAccountUrl()` | `https://accounts.google.com/ServiceLogin?service=youtube` |
| `GetWebAccountDomain()` | `www.google.com;www.youtube.com` |
| `GetBroadcastListUrl()` | `https://www.youtube.com/;https://m.youtube.com/` |
| `GetBroadcastListScript()` | 返回 JavaScript 字符串；脚本注释说明用于 WebView2 的 `AddScriptToExecuteOnDocumentCreated` |

注入脚本以 `window.__potPlayerClickBlocker` 防止重复安装，检查 `chrome.webview` 是否存在，并在捕获阶段注册 `click` 事件（`passive: false`）。它识别视频链接、卡片与部分播放器区域，跳过右键、进度控件和频道入口；命中时阻止默认行为及传播，再发送 `potPlayer.video-click`。同一 URL 在 500 毫秒内重复发送会被抑制。

该脚本包含供多种输入事件使用的辅助判断，但最终只注册了 `click` 监听器；不要将辅助函数里列出的事件误写成全部已注册。DOM 选择器和 URL 识别规则是 YouTube 示例实现，移植时需要按站点调整。

## Cookie

`api.txt` 明确提供：

```angelscript
string HostGetCookie()
```

- 返回当前脚本网页账号站点的 Cookie，格式为 `name1=value1; name2=value2`。
- 站点取 `GetWebAccountDomain()` 的第一个主机；未给域名时，取 `GetWebAccountUrl()` 的主机。YouTube 示例的第一个主机是 `www.google.com`，不能据此假定返回的是 YouTube 主机的 Cookie。
- Cookie 来源是网页账号登录窗口和广播列表浏览器保存的 Cookie。
- 未定义 `GetWebAccountUrl()`，或用户尚未登录时，返回空字符串。
- 返回值不含 HttpOnly Cookie，与该站点页面的 `document.cookie` 一样。`NoCookie` 为 `false` 时，`HostUrlGetString`、`HostOpenHTTP`、`HttpClient` 请求会自动发送 HttpOnly Cookie。

## WebView2 消息

根据 `api.txt`，广播列表、聊天窗口、网页对话框等 PotPlayer WebView2 页面均可通过 `chrome.webview.postMessage()` 发消息，任何页面都可发送，无需扩展注册。发送代码可由 `GetBroadcastListScript()` 注入，也可直接放在自己的页面中。

### 打开视频

```javascript
if (window.chrome && chrome.webview) {
  chrome.webview.postMessage({
    type: 'potPlayer.video-click',
    url: 'https://example.com/watch/video-id'
  });
}
```

作用等同于点击视频链接，由 PotPlayer 打开 `url`。YouTube 随附脚本使用了这条消息。

### 跳转当前视频

```javascript
if (window.chrome && chrome.webview) {
  chrome.webview.postMessage({ type: 'potPlayer.seek', seek: '1m30s' });
}
```

`seek` 表示当前视频的**绝对位置**，不是相对快进量；没有正在播放的视频，或无法解析该值时，消息会被忽略。

| `seek` 的形式 | 示例 |
| --- | --- |
| 数字，单位为秒 | `90`、`90.5` |
| 数字字符串，单位为秒 | `"90"`、`"90.5"` |
| YouTube `t=` 形式，各段可带小数 | `"1h2m3s"`、`"1m30s"`、`"45s"` |
| 时间字符串 | `"01:02:03"`、`"01:02:03.500"`、`"02:03"` |

这条消息由 `api.txt` 明文列出，YouTube 示例未发送它；不要与 AngelScript 的 `MetaData["seek"]`（整数秒、初始起点）混淆。

# 宿主 API 使用要点

完整声明见下方 `as.predefined`。以下行为按本次 `api.txt` 补充：

- **正则**：使用 `std::regex`。返回字符串的 `HostRegExpParse()` 只有在模式恰有一个捕获组且匹配成功时才返回该组，否则返回空字符串。数组重载的 `match[0]` 是完整匹配，`match[1..]` 是捕获组；每项的 `first` 是匹配文本，`second` 是原字符串在该匹配之后的剩余部分。`HostRegExpRemove()` 仅删除首次匹配，没有匹配则原样返回。
- **线程**：`HostCreateThread()` 返回线程 ID；回调签名为 `void Function(any@ param)`，可用 `param.retrieve()` 读取参数。跨线程共享资源使用 `Mutex` 保护。
- **等待与超时**：`HostWaitThread()` 在线程结束时返回 `true`，等待超时返回 `false`。长时间等待应分成短循环，并调用 `HostIncTimeOut(ms)` 延长当前函数超时；`HostSleep()` 也有相同的脚本超时注意事项。
- **消息框**：`HostMessageBox()` 的结果回调异步执行，签名为 `void Function(int result)`。图标 `0/1/2/3` 分别为 `!/?/i/x`；按钮 `0/1/2/3/4` 分别为 `OK/Close/Yes/OK-Cancel/Yes-No`。
- **文件与目录**：`HostFileCreate()`、`HostFileDelete()`、`HostFolderCreate()`、`HostFolderDelete()` 和 `IniFile.Save()` 限制在配置目录内，不接受绝对路径或 `..`；目录删除还要求目录为空。不要把这条限制直接套到文档未说明的其他读取接口。
- **本地调用**：DLL 调用的 `paramSig` 每个字符对应一个参数，`P/Q/W/B` 分别为指针、`int64/int16/int8`，其他字符为 `int32`；`HostCallProcAsync()` 异步调用。
- **路径**：`HostGetScriptFolder()` 取得当前脚本目录，`HostGetExtensionFolder()` 取得扩展根目录；`HostGetScriptFileName()` 取得当前脚本文件名。

---

# PlaybackStatistics

> 历史实测笔记：本节不在本次两份参考文件的说明范围内，以下回调签名与执行行为尚未在 26.10.19(1.7.23156 ) 中重新验证。

```text
{PotPlayer}\Extension\Playback\Statistics\
```

```text
PlaybackStatistics - *.as
```

默认没有脚本时不显示。

支持以下回调：

```angelscript
void PlaybackOpen(const string &in)

void PlaybackStart(
    const string &in,
    int
)

void PlaybackTime(
    const string &in,
    int,
    int
)

void PlaybackPause(const string &in)

void PlaybackResume(const string &in)

void PlaybackComplete(const string &in)

void PlaybackClose(const string &in)
```

## PlaybackStatistics 注意事项

* 所有 `Playback*()` 回调均为可选。
* 回调同步执行。
* PotPlayer 会等待当前 `Playback*()` 返回后，再继续处理当前 Statistics 事件。
* 不应在回调中直接执行长时间阻塞操作。
* `PlaybackOpen()`、`PlaybackStart()`、`PlaybackClose()` 收到的 URL 不保证属于同一层级。
* Quality 切换时可能出现：

  * `PlaybackClose()`：旧逻辑媒体 URL
  * `PlaybackOpen()` / `PlaybackStart()`：新播放流 URL
* PlaybackStatistics 与 MediaPlayParse 是独立扩展体系。

---

# MediaUrlList

> 历史参考：本节字段并非本次 api.txt 或 YouTube PlayParse 示例给出的协议，类型与 UI 行为尚未在参考版本中重新验证。不要与 PlaylistParse 或 MetaData 的字段类型混用。

```text
MediaUrlList - *.as
```

```angelscript
array<dictionary>
```

`dictionary` 

| 字段             | 类型                      |
| -------------- | ----------------------- |
| `title`        | `string`                |
| `url`          | `string`                |
| `author`       | `string`                |
| `desc`         | `string`                |
| `size`         | `int64`             |
| `thumbnail`    | `string`                |
| `thumbnail2`   | `string`                |
| `folder`       | `bool`              |
| `parent`       | `string`            |
| `PathToken`    | `string`                |
| `PageToken`    | `string`                |
| `extra`        | `string` / `dictionary` |
| `season`       | `string`            |
| `seasons`      | `string`            |
| `episode`      | `string`            |
| `episodes`     | `string`            |
| `year`         | `int`               |
| `date`         | `string`                |
| `rating`       | `float`             |
| `season_count` | `int`                   |
| `current`      | `bool`              |
| `duration`     | `int`               |

## MediaUrlList 特有重点字段

| 字段          | 类型            |
| ----------- | ------------- |
| `folder`    | `bool`    |
| `parent`    | `string`  |
| `PathToken` | `string`      |
| `PageToken` | `string`      |

---

# as.predefined

以下代码优先采用用户提供的 `D:/Program Files/DAUM/PotPlayer/Extension/as.predefined`，供 VS Code 的 AngelScript Language Server（publisher：`sashi0034`）补全使用。可保存为 `as.predefined`；它是编辑器声明参考，不是需要在 PotPlayer 中加载执行的脚本。

以下声明沿用附件内容，仅规范行尾空白。`api.txt` 虽将 `HostCreateThread()` 的参数写为 `const ?&in param = null`，但该默认值写法会导致语法错误，因此 `as.predefined` 保留附件中不带默认值的 `const ?&in param` 声明。

附件中标记为静态分析或“推测”的内容继续保留，例如 `HostGetApiKey()`、`HostGetITag()`、`XmlRpcClient(url)` 等未在本次 `api.txt` 中列出；未列出本身不表示冲突，也不等于已由本次 API 文档确认。`HostDecodeSigUrl()` 虽未列在 `api.txt` 中，但 YouTube 示例仍在调用；其精确声明沿用附件。

`intptr` / `uintptr` 在宿主中分别是有符号和无符号指针大小的整数。附件使用的 `int64` / `uint64` typedef 适用于 **64 位环境**补全；32 位环境应改成 `int` / `uint`，不能把编辑器 typedef 当作宿主固定宽度。

```c++
// 本是 AngelScript 官方 add_on，但是需要额外在 as.predefined 中声明的 ================================
string format(const string&in fmt, const ?&in ...);
string formatInt(int64 val, const string &in options = "", uint width = 0);
string formatUInt(uint64 val, const string &in options = "", uint width = 0);
string formatFloat(double val, const string &in options = "", uint width = 0, uint precision = 0);
int64 parseInt(const string &in, uint base = 10, uint &out byteCount = 0);
uint64 parseUInt(const string &in, uint base = 10, uint &out byteCount = 0);
double parseFloat(const string &in, uint &out byteCount = 0);
string join(const array<string> &in, const string &in);

// // 对 potplayer静态分析得到的 ================================
// 基本类型
typedef uint16 uint16_t;
typedef uint32 uint32_t;
typedef uint64 uint64_t;

typedef int8 int8_t;
typedef int16 int16_t;
typedef int32 int32_t;
typedef int64 int64_t;

class array<T> {
    array();
    array(uint length);
    array(uint length, const T &in value);

    void f(int&in, int&in) {repeat T};
    void f();

    T &opIndex(uint index);
    const T &opIndex(uint index) const;

    uint opForBegin() const;
    bool opForEnd(uint) const;
    uint opForNext(uint) const;
    const T &opForValue0(uint index) const;
    uint opForValue1(uint index) const;

    array<T> &opAssign(const array<T>&in);

    void insertAt(uint index, const T&in value);
    void insertAt(uint index, const array<T>& arr);
    void insertLast(const T&in value);

    void removeAt(uint index);
    void removeLast();
    void removeRange(uint start, uint count);

    uint length() const;
    void reserve(uint length);
    void resize(uint length);

    void sortAsc();
    void sortAsc(uint startAt, uint count);
    void sortDesc();
    void sortDesc(uint startAt, uint count);
    void reverse();

    int find(const T&in if_handle_then_const value) const;
    int find(uint startAt, const T&in if_handle_then_const value) const;
    int findByRef(const T&in if_handle_then_const value) const;
    int findByRef(uint startAt, const T&in if_handle_then_const value) const;

    bool opEquals(const array<T>&in) const;
    bool isEmpty() const;

    uint get_length() const;
    void set_length(uint);

    uint get_size() const;
    void set_size(uint);

    uint size() const;
    bool empty() const;

    void push_back(const T&in);
    void pop_back();

    void insert(uint index, const T&in value);
    void insert(uint index, const array<T>& arr);
    void erase(uint);

    funcdef bool less(const ?&in a, const ?&in b);
    void sort(const less &in, uint startAt = 0, uint count = uint(-1));
}

class dictionaryIter
{
    void f();
}

class any
{
    any();
    any(?&in) explicit;
    any(const int64&in) explicit;
    any(const double&in) explicit;

    any &opAssign(any&in);

    void store(?&in);
    void store(const int64&in);
    void store(const double&in);

    bool retrieve(?&out) const;
    bool retrieve(int64&out) const;
    bool retrieve(double&out) const;
}

class dictionaryValue {
    void f();
    void f(int&in);
    dictionaryValue &opAssign(const dictionaryValue &in);
    dictionaryValue &opHndlAssign(const ?&in);
    dictionaryValue &opHndlAssign(const dictionaryValue &in);
    dictionaryValue &opAssign(const ?&in);
    dictionaryValue &opAssign(double);
    dictionaryValue &opAssign(int64);
    void opCast(?&out);
    void opConv(?&out);
    int64 opConv();
    double opConv();
    string opConv();
    bool isInt() const;
    bool isBool() const;
    bool isDouble() const;
    bool isString() const;
    bool isArray() const;
    bool isDictionary() const;
}

class dictionary {
    dictionary@ f();
    dictionary @f(int &in) {repeat {string, ?}};
    dictionary &opAssign(const dictionary &in);
    void set(const string &in, const ?&in);
    bool get(const string &in, ?&out) const;
    void set(const string &in, const int64&in);
    bool get(const string &in, int64&out) const;
    void set(const string &in, const double&in);
    bool get(const string &in, double&out) const;
    bool exists(const string &in) const;
    bool isEmpty() const;
    uint getSize() const;
    bool delete(const string &in);
    void deleteAll();
    array<string> @getKeys() const;
    dictionaryValue &opIndex(const string &in);
    const dictionaryValue &opIndex(const string &in) const;
    // void f(int&in);
    dictionaryIter @opForBegin() const;
    bool opForEnd(dictionaryIter @+) const;
    dictionaryIter @+ opForNext(dictionaryIter @+) const;
    const dictionaryValue &opForValue0(dictionaryIter @+) const;
    const string &opForValue1(dictionaryIter @+) const;

    bool empty() const;
    uint size() const;
    void erase(const string &in);
    void clear();
}

class datetime {
    void f();
    void f(const datetime &in);
    void f(uint, uint, uint, uint = 0, uint = 0, uint = 0);
    datetime &opAssign(const datetime &in);
    uint get_year() const property;
    uint get_month() const property;
    uint get_day() const property;
    uint get_hour() const property;
    uint get_minute() const property;
    uint get_second() const property;
    uint get_weekDay() const property;
    bool setDate(uint year, uint month, uint day);
    bool setTime(uint hour, uint minute, uint second);
    int64 opSub(const datetime &in) const;
    datetime opAdd(int64 seconds) const;
    datetime opAdd_r(int64 seconds) const;
    datetime &opAddAssign(int64 seconds);
    datetime opSub(int64 seconds) const;
    datetime opSub_r(int64 seconds) const;
    datetime &opSubAssign(int64 seconds);
    bool opEquals(const datetime &in) const;
    int opCmp(const datetime &in) const;
    void addGMT();
    void subGMT();
}



// api.txt 未提及的函数
// 注：若播放流中同时存在视频和音频，audioBitrate 应为 0。
int HostGetITag(const int videoHeight, int audioBitrate, bool isMP4, bool isWebMOrHLS);
bool HostExistITag(const int &in tag);
bool HostSetITag(const int &in tag);
string HostUrlGetStringGoogle(const string &in, const string &in = "", const string &in = "", const string &in = "", bool = false);
string HostDecodeSigUrl(const string &in url, const string &in cipherText, const string &in JSData);

// 从 api.txt 转换而来的 ================================

// ------------------------PotPlayer's builtin type---------------------------------
typedef int64 intptr;
typedef uint64 uintptr;

// ------------------------PotPlayer's builtin API----------------------------------

// Get API version
int HostGetAPIVersion();

// Open debug console
void HostOpenConsole();

// Print UTF8 string
void HostPrintUTF8(const string &in log);

// Print UTF16 string
void HostPrintUTF16(const string &in log);

// Get PotPlayer's version
string HostGetVersion();

// Check PotPlayer's version
bool HostCheckVersion(int major, int minor, int build);

// Check PotPlayer is 64bit build or not
bool HostIsWin64();

// win32 API Sleep()
// If the waiting time is too long, a timeout may occur,
// so if you want to wait for a long time,
// set the millisecond value to a short value,
// and call HostIncTimeOut to increase the timeout time when looping.
void HostSleep(int ms);

// win32 API GetTickCount()
uint HostGetTickCount();

// Increase function timeout time.
void HostIncTimeOut(int ms);

// Check filename is Video or Audio or Playlist
bool HostCheckMediaFile(const string &in filename, bool Video, bool Audio, bool Playlist);

// Check file is exist
bool HostFileExist(const string &in fn);

// Check folder is exist
bool HostFolderExist(const string &in fn);

// Create folder in config folder
// Releative path(..) is not allow
// abs path is not allow
bool HostFolderCreate(const string &in fn);

// Delete empty folder in config folder
// Releative path(..) is not allow
// abs path is not allow
// Can delete only folder is empty
bool HostFolderDelete(const string &in fn);

// Get current script folder
string HostGetScriptFolder();

// Get script root folder
string HostGetExtensionFolder();

// Get temp folder
string HostGetTempFolder();

// Get config folder
string HostGetConfigFolder();

// Get PotPlayer's EXE folder
string HostGetExecuteFolder();

// Get file extension
string HostGetExtension(const string &in fn);

// Convert multibyte to UTF8
string HostMBCSToUTF8(const string &in str, int CodePage = 0);

// Convert multibyte to UTF16
string HostMBCSToUTF16(const string &in str, int CodePage = 0);

// Convert UTF8 to multibyte
string HostUTF8ToMBCS(const string &in str, int CodePage = 0);

// Convert UTF16 to multibyte
string HostUTF16ToMBCS(const string &in str, int CodePage = 0);

// Convert UTF8 to UTF16
string HostUTF8ToUTF16(const string &in str);

// Convert UTF16 to UTF8
string HostUTF16ToUTF8(const string &in str);

// 未知功能
string HostGetApiKey(const string &in);

// Get or Post HTTP(S) resource
string HostUrlGetString(const string &in url, const string &in UserAgent = "", const string &in Header = "", const string &in PostData = "", bool NoCookie = false);

// Get or Post HTTP(S) resource with API key
string HostUrlGetStringWithAPI(const string &in url, const string &in UserAgent = "", const string &in Header = "", const string &in PostData = "", bool NoCookie = false);

// Open Get or Post HTTP(S) resource
uintptr HostOpenHTTP(const string &in url, const string &in UserAgent = "", const string &in Header = "", const string &in PostData = "", bool NoCookie = false);

// Open Get or Post HTTP(S) resource with API key
uintptr HostOpenHTTPWithAPI(const string &in url, const string &in UserAgent = "", const string &in Header = "", const string &in PostData = "", bool NoCookie = false);

// Get Content data
string HostGetContentHTTP(uintptr http);

// Get Header data
string HostGetHeaderHTTP(uintptr http);

// Get HTTP status code
int HostGetStatusHTTP(uintptr http);

// Close http
void HostCloseHTTP(uintptr http);

// Open local file for read
uintptr HostFileOpen(const string &in filename);

// Create or Open local file for write in config folder
// Releative path(..) is not allow
// abs path is not allow
uintptr HostFileCreate(const string &in filename);

// Delete local file for write in config folder
// Releative path(..) is not allow
// abs path is not allow
bool HostFileDelete(const string &in fn);

// Close local file
void HostFileClose(uintptr fp);

// Seek file's position
int64 HostFileSeek(uintptr fp, int64 offset, int from = 0);

// Get file length
int64 HostFileLength(uintptr fp);

// Set file length and return new size
int64 HostFileSetLength(uintptr fp, int64 size);

// Read uint8
uint8 HostFileReadBYTE(uintptr fp);

// Read uint16
uint16 HostFileReadWORD(uintptr fp);

// Read uint32
uint32 HostFileReadDWORD(uintptr fp);

// Read uint64
uint64 HostFileReadQWORD(uintptr fp);

// Read string by len
string HostFileRead(uintptr fp, int len);

// Write uint8
int HostFileWriteBYTE(uintptr fp, uint8 data);

// Write uint16
int HostFileWriteWORD(uintptr fp, uint16 data);

// Write uint32
int HostFileWriteDWORD(uintptr fp, uint32 data);

// Write uint64
int HostFileWriteQWORD(uintptr fp, uint64 data);

// Write string
int HostFileWrite(uintptr fp, const string &in data);

// Encode Url escape
string HostUrlEncode(const string &in url);

// Decode Url escape
string HostUrlDecode(const string &in url);

// Encode BASE 64
string HostBase64Enc(const string &in data);

// Decode BASE 64
string HostBase64Dec(const string &in data);

// Decompress data(zip or etc...)
string HostDecompress(const string &in data);

// Compress Gzip
string HostGzipCompress(const string &in data);

// Compress Gzip Deflate
string HostGzipDeflate(const string &in data);

// Get MD5
string HostHashMD5(const string &in data);

// Get SHA
string HostHashSHA(const string &in data);

// Get SHA1
string HostHashSHA1(const string &in data);

// Get SHA 256
string HostHashSHA256(const string &in data);

// Get SHA 384
string HostHashSHA384(const string &in data);

// Get SHA 512
string HostHashSHA512(const string &in data);

// Compare filename1 with filename2
bool HostCompareMovieName(const string &in filename1, const string &in filename2);

// Save key, value string to temp storage
bool HostSaveString(const string &in key, const string &in val);

// Load temp key, value string from temp storage
string HostLoadString(const string &in key, const string &in def = "");

// Save key, value integer to temp storage
bool HostSaveInteger(const string &in key, int value);

// Load temp key, value integer from temp storage
int HostLoadInteger(const string &in key, int def = 0);

// Get current ISO639 Language name
string HostIso639LangName();

// Get current ISO 3166 country name
string HostIso3166CtryName();

// Return capture group 1 if the pattern has exactly one capture group and matches; otherwise "".
string HostRegExpParse(const string &in str, const string &in pattern);

// match[0] is the whole match; match[1..] are capture groups.
// Each dictionary has "first" (matched text) and "second" (remaining text after the match).
bool HostRegExpParse(const string &in str, const string &in pattern, array<dictionary> &match);

// Remove the first regex match; return str unchanged if there is no match.
string HostRegExpRemove(const string &in str, const string &in pattern);

// Fix file for create
string HostFixFileName(const string &in filename);

// win32 API LoadLibrary()
uintptr HostLoadLibrary(const string &in filename);

// win32 API GetProcAddress()
uintptr HostGetProcAddress(uintptr dll, const string &in symbol);

// win32 API FreeLibrary()
void HostFreeLibrary(uintptr dll);

// call dll's function
// paramSig -> P: Pointer, Q: int64, W: int16, B: int8, else int32 etc) "PQWI" -> Function(Pointer, int64, int16, int32);
void HostCallProcAsync(uintptr proc, const string &in paramSig, uint64 param1 = 0, uint64 param2 = 0, uint64 param3 = 0, uint64 param4 = 0, uint64 param5 = 0, uint64 param6 = 0);
int HostCallProcInt(uintptr proc, const string &in paramSig, uint64 param1 = 0, uint64 param2 = 0, uint64 param3 = 0, uint64 param4 = 0, uint64 param5 = 0, uint64 param6 = 0);
uintptr HostCallProcUIntPtr(uintptr proc, const string &in paramSig, uint64 param1 = 0, uint64 param2 = 0, uint64 param3 = 0, uint64 param4 = 0, uint64 param5 = 0, uint64 param6 = 0);
uint64 HostCallProcUInt64(uintptr proc, const string &in paramSig, uint64 param1 = 0, uint64 param2 = 0, uint64 param3 = 0, uint64 param4 = 0, uint64 param5 = 0, uint64 param6 = 0);

// Get var's pointer
uintptr HostInt2UIntPtr(const int &var);
uintptr HostUInt2UIntPtr(const uint &var);
uintptr HostString2UIntPtr(const string &in var);

// C string(char *) to script string
string HostUIntPtr2String(uintptr ptr);

// Execute file and return result
string HostExecuteProgram(const string &in ExeName, const string &in ExeParam);

// Make bitrate string
string HostFormatBitrate(int64 bitrate);

// Set useragent for HTTP url
void HostSetUrlUserAgentHTTP(const string &url, const string &userAgent);

// Set http header for HTTP url
void HostSetUrlHeaderHTTP(const string &url, const string &header);

// Set http referer for HTTP url
void HostSetUrlRefererHTTP(const string &url, const string &referer);

// Set http cookie for HTTP url
void HostSetUrlCookieHTTP(const string &url, const string &cookie);

// Get cookies for this script's web account site as "name1=value1; name2=value2".
// Site: first host of GetWebAccountDomain(), or GetWebAccountUrl() when no domain is given.
// Includes cookies saved by the web account login window and broadcast list browser.
// Returns "" when GetWebAccountUrl() is undefined or the user has not logged in.
// HttpOnly cookies are excluded; HTTP APIs send them automatically when NoCookie is false.
string HostGetCookie();

funcdef void __MessageBoxResult(int result);
// Show message box
// iconType : 0->!, 1->?, 2->i, 3->x
// btnType : 0->OK, 1->Close, 2->Yes, 3->Ok/Cancel, 4->Yes/No
// callback : called asynchronously; signature is 'void Function(int result)'.
void HostMessageBox(const string &content, const string &title = "", int iconType = 3, int btnType = 1, __MessageBoxResult@ callback = null);

// Get current playing file name
string HostGetPlayingFileName();

// Get current playing title
string HostGetPlayingTitle();


funcdef void __ThreadFunction(any@ param);
// Create a background thread and return its thread ID. Protect shared resources with Mutex.
// callback has signature 'void Function(any@ param)'; the payload is passed to it as any@.
int HostCreateThread(__ThreadFunction@ callback, const ?&in param);

// Wait thread in ms
// If the waiting time is too long, a timeout may occur,
// so if you want to wait for a long time,
// set the millisecond value to a short value,
// and call HostIncTimeOut to increase the timeout time when looping.
// return true is success
// return false is fail
bool HostWaitThread(int threadID, int ms = 10);

// Get current script file name
string HostGetScriptFileName();


// ============================================================
// PotPlayer Built-in Classes
// ============================================================

// -------- string --------
class string
{
    // 对 potplayer静态分析
    void f();
    void f(const string &in);
    string &opAssign(const string &in);
    string &opAddAssign(const string &in);
    bool opEquals(const string &in) const;
    int opCmp(const string &in) const;
    string opAdd(const string &in) const;
    uint length() const;
    void resize(uint);
    uint get_length() const;
    void set_length(uint);
    uint get_size() const;
    void set_size(uint);
    bool isEmpty() const;
    uint8 &opIndex(uint);
    const uint8 &opIndex(uint) const;
    string &opAssign(double);
    string &opAddAssign(double);
    string opAdd(double) const;
    string opAdd_r(double) const;
    string &opAssign(float);
    string &opAddAssign(float);
    string opAdd(float) const;
    string opAdd_r(float) const;
    string &opAssign(int64);
    string &opAddAssign(int64);
    string opAdd(int64) const;
    string opAdd_r(int64) const;
    string &opAssign(uint64);
    string &opAddAssign(uint64);
    string opAdd(uint64) const;
    string opAdd_r(uint64) const;
    string &opAssign(bool);
    string &opAddAssign(bool);
    string opAdd(bool) const;
    string opAdd_r(bool) const;
    string substr(uint start = 0, int count = -1) const;
    int findFirst(const string &in, uint start = 0) const;
    int findFirstOf(const string &in, uint start = 0) const;
    int findFirstNotOf(const string &in, uint start = 0) const;
    int findLast(const string &in, int start = -1) const;
    int findLastOf(const string &in, int start = -1) const;
    int findLastNotOf(const string &in, int start = -1) const;
    void insert(uint pos, const string &in other);
    void erase(uint pos, int count = -1);
    int regexFind(const string  &in regex, uint start = 0, uint &out lengthOfMatch = void) const;
    uint scan(const string&in str, ?&out ...);
    string format(const string&in fmt, const ?&in ...);
    string formatInt(int64 val, const string &in options = "", uint width = 0);
    string formatUInt(uint64 val, const string &in options = "", uint width = 0);
    string formatFloat(double val, const string &in options = "", uint width = 0, uint precision = 0);
    int64 parseInt(const string &in, uint base = 10, uint &out byteCount = 0);
    uint64 parseUInt(const string &in, uint base = 10, uint &out byteCount = 0);
    double parseFloat(const string &in, uint &out byteCount = 0);
    uint size() const;
    bool empty() const;
    int find(const string &in, uint start = 0) const;
    int rfind(const string &in, int start = -1) const;

    // 从 api.txt 转换
	int replace(const string &in from, const string &in to) const;
	string Right(int Count) const;
	string Left(int Count) const;
	string TrimRight(const string &in str = "") const;
	string TrimLeft(const string &in str = "") const;
	string Trim(const string &in str = "") const;
	string MakeLower() const;
	string MakeUpper() const;

    // 额外补充
    array<string>@ split(const string &in) const;

    string(int);
    string(uint);
    string(int64);
    string(uint64);
    string(float);
    string(double);
}

// -------- jsoncpp --------
// JsonValue
class JsonValue {
    bool isNull();
    bool isBool();
    bool isInt();
    bool isUInt();
    bool isInt64();
    bool isUInt64();
    bool isFloat();
    bool isDouble();
    bool isNumeric();
    bool isIntegral();
    bool isString();
    bool isArray();
    bool isObject();
    bool canString();
    int asInt();
    uint asUInt();
    int64 asInt64();
    uint64 asUInt64();
    float asFloat();
    double asDouble();
    bool asBool();
    string asString();
    int size();
    array<string> @getKeys() const;
    JsonValue &opIndex(int index);
    JsonValue &opIndex(const string &in key);
    JsonValue &opAssign(int index);
    JsonValue &opAssign(const string &in key);
};

// JsonReader
class JsonReader {
    bool parse(string &in json, JsonValue &out root);
};

// -------- tinyxml2 --------
// XMLAttribute
class XMLAttribute {
    bool isValid();
    bool isBool();
    bool isInt();
    bool isUInt();
    bool isInt64();
    bool isDouble();
    bool isFloat();
    int asInt(int defaultValue = 0);
    uint asUInt(uint defaultValue = 0);
    int64 asInt64(int64 defaultValue = 0);
    float asFloat(float defaultValue = 0);
    double asDouble(double defaultValue = 0);
    bool asBool(bool defaultValue = false);
    string asString();
    string Name();
    string Value();
    XMLAttribute Next();
};

// XMLElement
class XMLElement {
    bool isValid(const string &in name = "");
    bool isBool(const string &in name = "");
    bool isInt(const string &in name = "");
    bool isUInt(const string &in name = "");
    bool isInt64(const string &in name = "");
    bool isDouble(const string &in name = "");
    bool isFloat(const string &in name = "");
    int asInt(const string &in name = "", int defaultValue = 0);
    uint asUInt(const string &in name = "", uint defaultValue = 0);
    int64 asInt64(const string &in name = "", int64 defaultValue = 0);
    float asFloat(const string &in name = "", float defaultValue = 0);
    double asDouble(const string &in name = "", double defaultValue = 0);
    bool asBool(const string &in name = "", bool defaultValue = false);
    string asString(const string &in name = "");
    string Name();
    string Value();
    string Attribute(const string &in name, const string &in value = "");
    XMLAttribute FindAttribute(const string &in name);
    XMLAttribute FirstAttribute();
    XMLElement FirstChildElement(const string &in name = "");
    XMLElement NextSiblingElement(const string &in name = "");
};

// XMLDocument
class XMLDocument {
    bool Parse(string &in xml);
    XMLElement FirstChildElement(string &in name = "");
    XMLElement RootElement();
};

// -------- TimXmlRpc --------
// XmlRpcValue
class XmlRpcValue {
    bool isNull();
    bool isBool();
    bool isInt();
    bool isDouble();
    bool isString();
    bool isArray();
    bool isObject();
    bool canString();
    int asInt();
    double asDouble();
    bool asBool();
    string asString();
    int size();
    XmlRpcValue &opIndex(int index);
    XmlRpcValue &opIndex(const string &in key);
    XmlRpcValue &opAssign(int index);
    XmlRpcValue &opAssign(const string &in key);

};

// XmlRpcClient
class XmlRpcClient {
    bool execute(const string &in cmd, const XmlRpcValue &in param, XmlRpcValue &out result);
    // 推测
    XmlRpcClient(const string &in url);
};

// -------- IniFile --------
class IniFile {
    bool Open(const string &in filename);
    bool OpenString(const string &in str);
    // Save ini to config folder
    // Releative path(..) is not allow
    // abs path is not allow
    bool Save(const string &in filename);
    bool IsEmpty();
    void Clear();
    bool ClearSection(const string &in section);
    bool DeleteItem(const string &in section, const string &in item);
    int GetSectionCount();
    int GetSections(array<string> &out);
    int GetItemCount(const string &in section);
    int GetItems(const string &in section, array<string> &out);
    int GetProfileInt(const string &in section, const string &in item, int defaultValue, bool &out found);
    bool WriteProfileInt(const string &in section, const string &in item, int value);
    string GetProfileString(const string &in section, const string &in item, const string &in defaultValue, bool &out found);
    bool WriteProfileString(const string &in section, const string &in item, const string &in value);
};

// -------- FileVersion --------
class FileVersion {
    bool Open(const string &in filename);
    void Close();
    string GetFileDescription();
    string GetFileVersion();
    string GetInternalName();
    string GetCompanyName();
    string GetLegalCopyright();
    string GetOriginalFilename();
    string GetProductName();
    string GetProductVersion();
    string GetFixedVersion();
    string GetFixedProductVersion();
};

// -------- HttpClient --------
class HttpClient {
    bool Open(const string &in Url, const string &in UserAgent = "", const string &in Header = "", const string &in PostData = "", bool NoCookie = false);
    bool OpenWithAPI(const string &in Url, const string &in UserAgent = "", const string &in Header = "", const string &in PostData = "", bool NoCookie = false);
    string GetContent();
    string GetHeader();
    string GetHeaderValue(const string& name);
    int GetStatus();
};

// -------- FileIO --------
class FileIO {
    bool Open(const string &in filename, bool forWrite = false);
    void Close();
    int64 Seek(int64 offset, int from);
    int64 GetLength();
    int64 SetLength(int64 length);
    uint8 ReadBYTE();
    uint16 ReadWORD();
    uint32 ReadDWORD();
    uint64 ReadQWORD();
    string Read(int len);
    int WriteBYTE(uint8 data);
    int WriteWORD(uint16 data);
    int WriteDWORD(uint32 data);
    int WriteQWORD(uint64 data);
    int Write(const string &in data);
};

// -------- Mutex --------
class Mutex {
    void Lock();
    void Unlock();
    bool TryLock();
};

// -------- LockGuard --------
class LockGuard {
    LockGuard(Mutex mutex);
};

// -------- UniqueLock --------
class UniqueLock {
    void Lock();
    void Unlock();
    bool TryLock();
};

// -------- CondVar --------
class CondVar {
    bool WaitFor(UniqueLock &inout lock, int ms);
    void NotifyOne();
    void NotifyAll();
};

// -------- Event --------
class Event {
    Event(bool ManualReset);
    void Set();
    bool Wait(int ms);
    void Reset();
    bool Check();
};
```
