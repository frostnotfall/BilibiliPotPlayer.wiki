
# Media PlayParse
```text
MediaPlayParse - *.as
```

## PlayitemParse

### MetaData

| 字段             | 类型               |
| -------------- | ------------------- |
| `vid`          | `string`            |
| `webUrl`       | `string`            |
| `author`       | `string`            |
| `content`      | `string`            |
| `date`         | `string`            |
| `fileExt`      | `string`            |
| `thumbnail`    | `string`            |
| `viewCount`    | `int64`             |
| `dislikeCount` | `int64`             |
| `chatUrl`      | `string`            |
| `errorMessage` | `string`            |
| `type3D`       | `int`               |
| `is360`        | `bool`              |
| `subtitle`     | `array<dictionary>` |
| `chapter`      | `array<dictionary>` |

#### MetaData["subtitle"]

```angelscript
array<dictionary>
```

 `dictionary`：

| 字段               | 类型         |
| ---------------- | ------------- |
| `langTranslated` | `string`      |
| `langOriginal`   | `string`      |
| `langCode`       | `string`      |
| `kind`           | `string` "asr" or empty     |
| `fileContent`    | `string`      |
| `url`            | `string`      |
| `asr`            | `bool`        |

#### MetaData["chapter"]

```angelscript
array<dictionary>
```

`dictionary`：

| 字段            | 类型            |
| ------------- | ------------- |
| `time`        | `string`  |
| `time_second` | `int`     |

---

### QualityList

```angelscript
array<dictionary>
```

`dictionary`：

| 字段             | 类型           |
| ---------------- | ------------- |
| `url`            | `string`      |
| `quality`        | `string`      |
| `qualityDetail`  | `string`      |
| `resolution`     | `string`      |
| `bitrate`        | `int`         |
| `format`         | `string`      |
| `audioName`      | `string`      |
| `audioCode`      | `string`      |
| `audioIsDefault` | `bool`        |
| `itag`           | `int`         |
| `type3D`         | `int`         |
| `is360`          | `bool`        |
| `isHDR`          | `bool`        |

#### QualityList 注意事项

* 同一 `QualityList` 中 `itag` 应保持唯一。
* `itag` 参与 PotPlayer 默认画质选择。
* 当前播放 URL 与某个 `QualityList[i]["url"]` 相同，不代表 PotPlayer 一定选中该项。
* `QualityList[0]` 不等于默认播放项。
* `isHDR`、`is360`、`type3D` 属于单个 Quality 项属性。

---

## PlaylistParse

```angelscript
array<dictionary> PlaylistParse(const string &in Url)
```
`dictionary`

| 字段             | 类型            | 备注                                         |
| -------------- | ------------- | ----------------------------------------------- |
| `title`        | `string`      | 必须                                            |
| `url`          | `string`      | 必须                                            |
| `author`       | `string`      | 可选                                            |
| `date`         | `string`      | 可选                                            |
| `thumbnail`    | `string`      | 可选                                            |
| `season`       | `string` / int | 当前                                           |
| `seasons`      | `string` / int | 当前 会与 `date`、`author` 等竞争 UI 元信息显示位置|
| `episode`      | `string` / int | 可选                                           |
| `episodes`     | `string` / int | 当前 会与 `date`、`author` 等竞争 UI 元信息显示位置|
| `year`         | int            | 可选                                            |
| `rating`       | int            | 可选                                            |
| `season_count` | int            | 可选                                            |
| `current`      | `bool` / int   | 可选                                            |
| `duration`     | ms int         | 可选                                            |

---

# PlaybackStatistics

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

PotPlayer AngelScript 属于受限环境，且官方 api.txt 也未提供全面文档。

以下是自己生成的 as.predefined 文件，搭配 VScode 插件 [AngelScript Language Server(publisher:"sashi0034")](https://marketplace.visualstudio.com/items?itemName=sashi0034.angel-lsp) 。

其来源包括从 api.txt 转换和对 potplayer.dll 静态分析得到的。可保存为 as.predefined 文件，搭配 VScode 插件使用。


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
string HostRegExpRemove(const string &in, const string &in);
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
bool HostFileDelete(const string& fn);

// Close local file
void HostFileClose(uintptr fp);

// Seek file's position
int64 HostFileSeek(uintptr fp, int64 offset, int from = 0);

// Get file length
int64 HostFileLength(uintptr fp);

// Set file length and return new size
int64_t HostFileSetLength(uintptr fp, int64 size);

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
int HostFileWriteWORD(uintptr fp, uint16_t data);

// Write uint32
int HostFileWriteDWORD(uintptr fp, uint32_t data);

// Write uint64
int HostFileWriteQWORD(uintptr fp, uint64_t data);

// Write string
int HostFileWrite(uintptr fp, string data);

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

// Parse with regex, return first match
string HostRegExpParse(const string &in str, const string &in pattern);

// Parse with regex, return array of dictionaries
bool HostRegExpParse(const string &in str, const string &in pattern, array<dictionary> &dic);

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
uintptr HostUInt2UIntPtr(const int &var);
uintptr HostString2UIntPtr(const string &in var);

// C string(char *) to script string
string HostUIntPtr2String(uintptr ptr);

// Execute file and return result
string HostExecuteProgram(const string &in ExeName, const string &in ExeParam);

// Make bitrate string
string HostFormatBitrate(int64 offset);

// Set useragent for HTTP url
void HostSetUrlUserAgentHTTP(const string &url, const string &userAgent);

// Set http header for HTTP url
void HostSetUrlHeaderHTTP(const string &url, const string &header);

// Set http referer for HTTP url
void HostSetUrlRefererHTTP(const string &url, const string &referer);

// Set http cookie for HTTP url
void HostSetUrlCookieHTTP(const string &url, const string &cookie);

funcdef void MessageBoxResult(int param);
// Show message box
// iconType : 0->!, 1->?, 2->i, 3->x
// btnType : 0->OK, 1->Close, 2->Yes, 3->Ok/Cancel, 4->Yes/No
// returnFunction : async message box result function ... signature is 'void MessageBoxResult(int result)'
void HostMessageBox(const string& content, const string& title = "", int iconType = 3, int btnType = 1, MessageBoxResult@ callback = null);

// Get current playing file name
string HostGetPlayingFileName();

// Get current playing title
string HostGetPlayingTitle();


funcdef void ThreadFunction(any@ param);
// Create thread for background working~~
// You must protect same access resource using Mutex
// ThreadFunction : signature is 'void ThreadFunction(any@ param) = null'
int HostCreateThread(ThreadFunction@ callback, const ?&in param);

// Wait thread in ms
// If the waiting time is too long, a timeout may occur,
// so if you want to wait for a long time,
// set the millisecond value to a short value,
// and call HostIncTimeOut to increase the timeout time when looping.
// return true is success
// return false is fail
bool HostWaitThread(int threadID, int ms = 10);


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
    bool isNull() const;
    bool isBool() const;
    bool isInt() const;
    bool isUInt() const;
    bool isInt64() const;
    bool isUInt64() const;
    bool isFloat() const;
    bool isDouble() const;
    bool isNumeric() const;
    bool isString() const;
    bool isArray() const;
    bool isObject() const;
    bool canString() const;
    int asInt() const;
    uint asUInt() const;
    int64 asInt64() const;
    uint64 asUInt64() const;
    float asFloat() const;
    double asDouble() const;
    bool asBool() const;
    string asString() const;
    int size() const;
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
    bool isValid() const;
    bool isBool() const;
    bool isInt() const;
    bool isUInt() const;
    bool isInt64() const;
    bool isDouble() const;
    bool isFloat() const;
    int asInt(int defaultValue = 0) const;
    uint asUInt(uint defaultValue = 0) const;
    int64 asInt64(int64 defaultValue = 0) const;
    float asFloat(float defaultValue = 0) const;
    double asDouble(double defaultValue = 0) const;
    bool asBool(bool defaultValue = false) const;
    string asString() const;
    string Name() const;
    string Value() const;
    XMLAttribute Next() const;
};

// XMLElement
class XMLElement {
    bool isValid(const string &in name = "") const;
    bool isBool(const string &in name = "") const;
    bool isInt(const string &in name = "") const;
    bool isUInt(const string &in name = "") const;
    bool isInt64(const string &in name = "") const;
    bool isDouble(const string &in name = "") const;
    bool isFloat(const string &in name = "") const;
    int asInt(const string &in name = "", int defaultValue = 0) const;
    uint asUInt(const string &in name = "", uint defaultValue = 0) const;
    int64 asInt64(const string &in name = "", int64 defaultValue = 0) const;
    float asFloat(const string &in name = "", float defaultValue = 0) const;
    double asDouble(const string &in name = "", double defaultValue = 0) const;
    bool asBool(const string &in name = "", bool defaultValue = false) const;
    string asString(const string &in name = "") const;
    string Name() const;
    string Value() const;
    string Attribute(const string &in name, const string &in value = "") const;
    XMLAttribute FindAttribute(const string &in name) const;
    XMLAttribute FirstAttribute() const;
    XMLElement FirstChildElement(const string &in name = "") const;
    XMLElement NextSiblingElement() const;
};

// XMLDocument
class XMLDocument {
    bool Parse(string &in xml);
    XMLElement FirstChildElement(string &in name = "") const;
    XMLElement RootElement() const;
};

// -------- TimXmlRpc --------
// XmlRpcValue
class XmlRpcValue {
    bool isNull() const;
    bool isBool() const;
    bool isInt() const;
    bool isDouble() const;
    bool isString() const;
    bool isArray() const;
    bool isObject() const;
    bool canString() const;
    int asInt() const;
    double asDouble() const;
    bool asBool() const;
    string asString() const;
    int size() const;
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
    bool IsEmpty() const;
    void Clear();
    bool ClearSection(const string &in section);
    bool DeleteItem(const string &in section, const string &in item);
    int GetSectionCount() const;
    int GetSections(array<string> &out) const;
    int GetItemCount(const string &in section) const;
    int GetItems(const string &in section, array<string> &out) const;
    int GetProfileInt(const string &in section, const string &in item, int defaultValue, bool &out found) const;
    bool WriteProfileInt(const string &in section, const string &in item, int value);
    string GetProfileString(const string &in section, const string &in item, const string &in defaultValue, bool &out found) const;
    bool WriteProfileString(const string &in section, const string &in item, const string &in value);
};

// -------- FileVersion --------
class FileVersion {
    bool Open(const string &in filename);
    void Close();
    string GetFileDescription() const;
    string GetFileVersion() const;
    string GetInternalName() const;
    string GetCompanyName() const;
    string GetLegalCopyright() const;
    string GetOriginalFilename() const;
    string GetProductName() const;
    string GetProductVersion() const;
    string GetFixedVersion() const;
    string GetFixedProductVersion() const;
};

// -------- HttpClient --------
class HttpClient {
    bool Open(const string &in Url, const string &in UserAgent = "", const string &in Header = "", const string &in PostData = "", bool NoCookie = false);
    bool OpenWithAPI(const string &in Url, const string &in UserAgent = "", const string &in Header = "", const string &in PostData = "", bool NoCookie = false);
    string GetContent() const;
    string GetHeader() const;
    string GetHeaderValue(const string& name) const;
    int GetStatus() const;
};

// -------- FileIO --------
class FileIO {
    bool Open(const string &in filename, bool forWrite = false);
    void Close();
    int64 Seek(int64 offset, int from);
    int64 GetLength() const;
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
    LockGuard(Mutex &in mutex);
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