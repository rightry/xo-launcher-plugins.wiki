# 15 API 速查

一页看完全部契约类型。来源：`XO_Launcher.PluginApi/PluginContracts.cs` + `XO_Launcher.PluginApi/PluginPermissions.cs`（1.0.0，按 2026-10-31 工作区代码）。

```csharp
namespace XO_Launcher.PluginApi;

// ---------- 入口 ----------
public interface IXoPlugin
{
    void Initialize(IPluginHost host);   // UI 线程；注册一切。授权通过后会再执行一次
    void Shutdown();                     // UI 线程；清理一切（事件/Timer/Task/子进程/静态字段）
}

public sealed class PluginInfo
{
    public string Id { get; init; }          public string Name { get; init; }
    public string Version { get; init; }     public string Author { get; init; }
    public string Description { get; init; }
}

// ---------- 宿主 ----------
public interface IPluginHost
{
    PluginInfo Info { get; }
    string LauncherVersion { get; }        // 当前恒为 "1.0.0"
    string PluginDirectory { get; }        // 重装会被替换，只读用途
    string DataDirectory { get; }          // 可写，重装不删
    string GameDirectory { get; }          // 实时读设置
    string SelectedVersionId { get; }      // 实时读设置
    bool IsGameRunning { get; }            // 不抛

    string? FindJavaExecutable(int majorVersion);   // 不替你下载运行时；失败返回 null

    void Log(string message);                          // tag = Plugin:<id>，INFO
    void ShowNotification(string title, string message);  // 受通知总开关；点击跳「插件」页
    void InvokeOnUiThread(Action action);              // 已在 UI 线程则同步直接执行

    void RegisterPage(PluginPage page);                // Title 空白 → 忽略
    void RegisterAction(PluginAction action);          // Label 空白 → 忽略
    void RegisterAiTool(PluginAiTool tool);            // Name 空白 → 忽略
    void RegisterUiSlot(PluginUiSlot slot);            // 需 uiSlot；未授予 → 静默忽略 + WARN
    void RegisterPageOverride(PluginPageOverride pageOverride);  // 需 replacePage；声明 ≠ 生效

    void OnBeforeGameLaunch(Action<GameLaunchContext> handler);  // 需 launchArgs；UI 线程同步
    void OnGameLaunched(Action<int> handler);                    // UI 线程；基岩客户端不触发
    void OnGameExited(Action<int> handler);                      // 后台线程；早于崩溃分析

    PluginPermissions GrantedPermissions { get; }
    bool HasPermission(PluginPermissions permission);

    Task<string> HttpGetTextAsync(string url, CancellationToken ct = default);
        // 需 Network；不弹确认；仅 http/https；非 2xx 抛 HttpRequestException；UTF-8 文本

    Task<PluginDownloadResult> DownloadToDataDirAsync(string url, string relativePath,
        IProgress<double>? progress = null, CancellationToken ct = default);
        // 需 Download；每次弹确认（来源 + 目标）；限数据目录内；progress 0~1

    Task<PluginProcessResult> RunProcessAsync(string fileName, string arguments = "",
        string? workingDirectory = null, bool captureOutput = true, CancellationToken ct = default);
        // 需 Process；每次弹确认（完整命令行）；等退出；取消时 Kill 整棵进程树
        // workingDirectory 缺省 = 插件数据目录

    Task WriteGameFileAsync(string relativePath, byte[] content, CancellationToken ct = default);
        // 需 GameWrite；每次弹确认（路径 + 字节数）；限游戏目录内；自动建父目录
}

// ---------- 权限 ----------
[Flags]
public enum PluginPermissions
{
    None = 0,
    Network     = 1 << 0,   // "network"
    Download    = 1 << 1,   // "download"
    Process     = 1 << 2,   // "process"
    GameWrite   = 1 << 3,   // "gameWrite"
    LaunchArgs  = 1 << 4,   // "launchArgs"
    UiSlot      = 1 << 5,   // "uiSlot"
    ReplacePage = 1 << 6    // "replacePage"
}

public sealed class PluginPermissionException : Exception
{
    public PluginPermissions Permission { get; }
    public bool DeniedByUser { get; init; }    // true = 权限有，但这次点了「取消」
}

public sealed record PluginDownloadResult(string FilePath, long BytesWritten);
public sealed record PluginProcessResult(int ExitCode, string StandardOutput, string StandardError);

// ---------- UI 注册项 ----------
public sealed class PluginPage
{
    public PluginPage(string id, string title, Func<FrameworkElement> createContent,
                      string glyph = "\uE8A5");
    public string Id { get; }
    public string Title { get; }
    public string Glyph { get; }
    public bool ShowInNav { get; set; }                     // 额外钉到顶部导航栏
    public Func<FrameworkElement> CreateContent { get; }    // UI 线程，每次打开调一次
}

public sealed class PluginAction
{
    public PluginAction(string label, Func<CancellationToken, Task> invoke,
                        string glyph = "\uE768", bool needsConfirmation = true, string? id = null);
    public string Id { get; }              // 不传 = 每次加载新的随机 Guid，要引用就显式给
    public string Label { get; }
    public string Glyph { get; }
    public bool NeedsConfirmation { get; }
    public Func<CancellationToken, Task> Invoke { get; }    // UI 线程
}

public sealed class PluginAiTool
{
    public PluginAiTool(string name, string description, string parametersJson,
                        Func<string, CancellationToken, Task<string>> invoke);
    public string Name { get; }                 // 建议 ^[a-zA-Z0-9_]{1,64}$，小写 + 插件前缀
    public string Description { get; }          // 给模型看的说明书
    public string ParametersJson { get; }       // JSON Schema 字符串；无参也要给 {"type":"object","properties":{}}
    public Func<string, CancellationToken, Task<string>> Invoke { get; }  // 线程池
}

public sealed class PluginUiSlot
{
    public PluginUiSlot(string slot, string title, Func<FrameworkElement> createContent, int order = 100);
    public string Slot { get; }         // 取 PluginSlotKeys 常量
    public string Title { get; }        // 空白 → 整条注册被忽略
    public int Order { get; }           // 同插槽内升序
    public Func<FrameworkElement> CreateContent { get; }   // UI 线程
}

public static class PluginSlotKeys
{
    public const string HomeCard       = "home.card";        // 首页启动区下方，最大宽 620
    public const string HomeFooter     = "home.footer";       // 首页右下角，最大宽 420
    public const string SettingsFooter = "settings.footer";   // 设置页末尾
    public const string InstanceFooter = "instance.footer";   // ⚠️ 合法但当前没有宿主渲染
    public const string PluginsBanner  = "plugins.banner";    // 「插件」页顶部
    public static readonly string[] All;
}

public sealed class PluginPageOverride
{
    public PluginPageOverride(string pageKey, string title,
                              Func<FrameworkElement> createContent, string glyph = "\uE74C");
    public string PageKey { get; }        // 取 PluginPageKeys 常量
    public string Title { get; }          // 接管后显示在页面顶部
    public string Glyph { get; }
    public Func<FrameworkElement> CreateContent { get; }
}

public static class PluginPageKeys
{
    public const string Download = "download";   public const string Library = "library";
    public const string PackStudio = "packstudio"; public const string Online = "online";
    public const string Skin = "skin";           public const string Messages = "messages";
    public static readonly string[] All;
    public static bool IsOverridable(string? pageKey);   // 大小写不敏感
    // 首页 / AI / 设置 / 插件页 / 调试页 不在列表里，不可被接管
}

// ---------- 启动钩子 ----------
public sealed class GameLaunchContext
{
    public string VersionId { get; init; }
    public string PlayerName { get; init; }
    public string GameDirectory { get; init; }        // 设置里的游戏目录（不是实例目录）
    public IList<string> JvmArguments { get; }        // 主类之前；不含 -Xms/-Xmx
    public IList<string> GameArguments { get; }       // 主类之后
    public IDictionary<string, string> EnvironmentVariables { get; }   // 大小写不敏感
    public bool Cancel { get; set; }
    public string? CancelReason { get; set; }         // 会以「启动失败：插件取消启动：…」显示
}
```

---

## plugin.json 速查

```jsonc
{
  "id": "", "name": "", "version": "", "author": "", "description": "",
  "entry": "",                    // 空 = 脚本插件；非空 = 相对路径的入口 DLL
  "minLauncherVersion": "",       // 解析不成版本号时＝不校验
  "permissions": ["network","download","process","gameWrite","launchArgs","uiSlot","replacePage"],

  "actions": [ { "id": "", "label": "", "glyph": "\uE768", "type": "process|url|page",
                 "target": "", "arguments": "", "workingDirectory": "", "confirm": true } ],

  "pages":   [ { "id": "main", "title": "", "glyph": "\uE74C", "showInNav": false,
                 "items": [ /* 动作对象，或 { "action": "id" } */ ] } ],

  "aiTools": [ { "name": "", "description": "", "parameters": { /* JSON Schema */ },
                 "action": "动作id" } ],

  "hooks":   { "beforeLaunch": [ /* 动作对象 */ ], "afterLaunch": [ ... ], "gameExit": [ ... ] }
}
```

占位符（只作用于 `target` / `arguments` / `workingDirectory`）：
`{pluginDir}` `{dataDir}` `{gameDir}` `{version}` `{player}` `{aiArgs}`

`type:"page"` 认的键：`download` `library` `online` `ai` `skin` `settings` `messages` `plugins`（含各自别名）；**其它一律落到首页**。

## 磁盘布局速查

```
%LOCALAPPDATA%\XO_Launcher\
├─ plugins\<目录>\plugin.json [+ 你的 DLL]     插件安装位置
├─ plugin-data\<id>\                          插件数据（可写，重装不删）
├─ plugins-state.json                         {"disabled":[],"granted":{id:[]},"overrides":["id/page"]}
├─ plugin-market-cache.json                   市场索引缓存，6 小时
└─ logs\xo-launcher.log                       日志，tag = Plugin / Plugin:<id>
```

## 一句话记住的十条

1. 别把 `XO_Launcher.PluginApi.dll` 带进插件目录。
2. csproj 固定 `PlatformTarget=AnyCPU` + `OutputPath=bin\$(Configuration)\`。
3. `Initialize` 会跑两次（授权后重载），别放只能做一次的事。
4. `Shutdown()` 清不干净 = 文件被占用 = 插件删不掉。
5. UI 只能用代码画；取资源只能「索引 + try/catch」。
6. 输入框 `Height = double.NaN`，文字色显式赋 `TextPrimaryBrush`。
7. `process` 类操作每次弹确认，`confirm:false` 对它无效。
8. `uiSlot` / `replacePage` / `launchArgs` 不满足时是**静默跳过**，要自检。
9. AI 工具名带插件前缀、全小写下划线，否则撞名静默失效。
10. 状态挂插件实例，页面每次重建；订阅先 `-=` 再 `+=`，`Unloaded` 里 `-=`。

---

相关：[06 IPluginHost 宿主能力](06-ipluginhost-宿主能力) · [07 权限与确认弹窗](07-权限与确认弹窗) · [04 plugin.json 清单参考](04-plugin-json-清单参考)
