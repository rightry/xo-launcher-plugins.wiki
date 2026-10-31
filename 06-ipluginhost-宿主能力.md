# 06 IPluginHost 宿主能力

`IPluginHost` 是插件接触启动器的**唯一入口**（`XO_Launcher.PluginApi/PluginContracts.cs:32-138`，实现 `XO_Launcher/Services/PluginHost`，源码在 `Services/PluginService.cs:1064` 往后）。

---

## 1. 只读属性

| 成员 | 线程 | 实际行为 |
| --- | --- | --- |
| `PluginInfo Info` | — | `Id/Name/Version/Author/Description`，构造 `PluginHost` 时从清单快照（`PluginHost` 构造函数），之后不随清单热变 |
| `string LauncherVersion` | — | `LauncherLogService.LauncherVersion`，当前恒为 `"1.0.0"` |
| `string PluginDirectory` | — | 插件自己的目录。**重装/升级会被整体替换**，别往这儿写东西；插件自带的 `agent.jar` 之类放这里读 |
| `string DataDirectory` | — | `%LOCALAPPDATA%\XO_Launcher\plugin-data\<id>`，可读写，重装不删。**配置、缓存、下载物全放这里** |
| `string GameDirectory` | — | 实时读 `LauncherSettings.Instance.GameDirectory`，用户改了立刻是新的 |
| `string SelectedVersionId` | — | 实时读 `LauncherSettings.Instance.SelectedVersion` |
| `bool IsGameRunning` | 任意 | `MainWindow.RunningGame` 存在且未退出；内部 `try/catch`，**不会抛**，异常时返回 `false` |

`GameDirectory` / `SelectedVersionId` 是「设置里的当前值」，不是「本次启动用的值」。在 `OnBeforeGameLaunch` 里要用 `GameLaunchContext` 里的字段，见 [10 游戏启动钩子](10-游戏启动钩子)。

## 2. 方法与工具

| 成员 | 线程 | 说明 |
| --- | --- | --- |
| `void Log(string message)` | 任意 | `LauncherLogService.Info("Plugin:" + id, message)`。`null` 会被转成空串。写进 `logs\xo-launcher.log` |
| `void ShowNotification(string title, string message)` | 任意 | 走 `NotificationService.PluginMessage`：受**通知总开关**限制；`title` 为空时默认「插件消息」；**点通知会跳「插件」页** |
| `void InvokeOnUiThread(Action action)` | 任意 | `UiDispatch.Run`：**已在 UI 线程时直接同步执行**，否则 `TryEnqueue`。宿主未绑定队列时退回当前线程的 `DispatcherQueue`（`Services/UiDispatch.cs:17-27`） |
| `string? FindJavaExecutable(int majorVersion)` | 任意 | 转 `JavaRuntimeService.MatchFor`：启动器已装的官方运行时优先，其次按设置里的自动匹配规则找系统 JDK。**不替你下载运行时**；任何异常吞掉、记一条 WARN、返回 `null` |

`InvokeOnUiThread` 的那个「已在 UI 线程就直接执行」很重要：在 `Initialize`（UI 线程）里你以为是异步排队的代码，其实是同步跑完的。别依赖它做「延后一拍」。

## 3. 注册类方法

| 成员 | 忽略条件 | 细节 |
| --- | --- | --- |
| `void RegisterPage(PluginPage page)` | `Title` 空白 | [08 页面 UI 写法](08-页面-ui-写法) |
| `void RegisterAction(PluginAction action)` | `Label` 空白 | [09 快捷动作与 AI 工具](09-快捷动作与-ai-工具) |
| `void RegisterAiTool(PluginAiTool tool)` | `Name` 空白 | [09](09-快捷动作与-ai-工具) |
| `void RegisterUiSlot(PluginUiSlot slot)` | `Title` 空白 / 未知插槽键 / 未授予 `uiSlot` | [11 界面插槽与页面接管](11-界面插槽与页面接管) |
| `void RegisterPageOverride(PluginPageOverride o)` | `Title` 空白 / 不可接管的页 / 未授予 `replacePage` | [11](11-界面插槽与页面接管) |
| `void OnBeforeGameLaunch(Action<GameLaunchContext>)` | — | [10 游戏启动钩子](10-游戏启动钩子) |
| `void OnGameLaunched(Action<int>)` | — | 参数是游戏进程 ID |
| `void OnGameExited(Action<int>)` | — | 参数是退出码 |

**注册只在 `Initialize` 期间有意义。** 宿主在扫描结束时才汇总各插件的列表并重建顶栏 / 去重 AI 工具；之后再注册不报错，但可能已经错过汇总。后台任务想动态加页面是做不到的——要动态变化就改页面内容，不要改注册表。

`RegisterUiSlot` / `RegisterPageOverride` 不满足条件时**不会抛，只记 WARN 并静默忽略**（`Services/PluginService.cs:1270-1300`）。写完自检一下：

```csharp
if (!host.HasPermission(PluginPermissions.UiSlot))
    host.Log("没拿到 uiSlot 权限，首页卡片没注册。请在插件卡片点「重新授权」。");
```

## 4. 受控能力（要权限，多数还要逐次确认）

| 方法 | 需要 | 未授予 | 每次弹确认 | 关键行为 |
| --- | --- | --- | --- | --- |
| `Task<string> HttpGetTextAsync(url, ct)` | `Network` | 抛 `PluginPermissionException` | ❌ 不弹 | 只允许 http/https（`Uri` 校验，其它 scheme 抛 `InvalidOperationException`）；`EnsureSuccessStatusCode()`，非 2xx 抛 `HttpRequestException`；响应按 UTF-8 读成字符串；共享 `HttpClient` |
| `Task<PluginDownloadResult> DownloadToDataDirAsync(url, relativePath, progress?, ct)` | `Download` | 抛 | ✅ 弹（来源 URL + 目标路径） | 目标由 `ResolveUnder` 限制在**数据目录内**，越界抛 `InvalidOperationException("只能下载到插件自己的数据目录内")`；先写 `<目标>.download` 再改名；`progress` 报 0~1（长度未知时不报，最后一定报 `1`）；已存在的目标会被覆盖 |
| `Task<PluginProcessResult> RunProcessAsync(fileName, arguments, workingDirectory?, captureOutput, ct)` | `Process` | 抛 | ✅ 弹（完整命令行） | `UseShellExecute=false`、`CreateNoWindow=true`；`workingDirectory` 空时用**数据目录**；`captureOutput=true` 时 stdout/stderr 全收进字符串；**等待退出**；取消时 `Kill(entireProcessTree: true)` 后重抛 `OperationCanceledException` |
| `Task WriteGameFileAsync(relativePath, content, ct)` | `GameWrite` | 抛 | ✅ 弹（目标路径 + 字节数） | 根是**设置里的游戏目录**；越界抛 `InvalidOperationException("只能写在游戏目录内")`；自动建父目录；写完记一条 INFO |
| `void RegisterUiSlot(PluginUiSlot)` | `UiSlot` | 静默忽略 + WARN | ❌ | [11](11-界面插槽与页面接管) |
| `void RegisterPageOverride(PluginPageOverride)` | `ReplacePage` | 静默忽略 + WARN | ❌ | 声明≠生效，[11](11-界面插槽与页面接管) |

配套成员：

```csharp
PluginPermissions GrantedPermissions { get; }      // 用户实际授予的位集合
bool HasPermission(PluginPermissions permission);  // 单项判断
```

**注意异常类型分两路**（写 catch 时会踩）：

- 权限没授予 → `PluginPermissionException`（消息会提示「到插件卡片点重新授权」，带 `Permission` 与 `DeniedByUser`）；
- 用户在本次确认框点「取消」→ 也是 `PluginPermissionException`，且 `DeniedByUser = true`；
- 路径越界 → 普通 `InvalidOperationException`，**不是**权限异常。

```csharp
try
{
    var r = await _host.RunProcessAsync("java", "-version");
    if (r.ExitCode != 0) _host.Log("java -version 退出码 " + r.ExitCode);
}
catch (PluginPermissionException ex) when (ex.DeniedByUser) { /* 用户点了取消，别当错误报 */ }
catch (PluginPermissionException ex) { /* 没授权：ex.Permission 告诉你是哪一项 */ }
catch (InvalidOperationException ex) { /* 参数/路径问题 */ }
```

## 5. 线程模型总表

| 回调 | 线程 | 备注 |
| --- | --- | --- |
| `IXoPlugin.Initialize` | **UI 线程** | 可直接建控件；但会跑两次（[05](05-入口与生命周期) 第 3 节） |
| `IXoPlugin.Shutdown` | **UI 线程** | 别在这里长阻塞，会卡关窗/卡重扫描 |
| `PluginPage.CreateContent` | **UI 线程** | 每次打开页面调一次 |
| `PluginAction.Invoke` | **UI 线程** | `await` 之后仍回 UI 线程；重活自己 `Task.Run` |
| `PluginAiTool.Invoke` | **线程池** | 宿主用 `Task.Run` 包了一层，动界面必须 `InvokeOnUiThread` |
| `OnBeforeGameLaunch` / `OnGameLaunched` | **UI 线程** | 同步执行，别 `Wait()` 死等 |
| `OnGameExited` | **后台线程** | 在 `MonitorGameAsync` 里触发，碰 UI 必须切线程 |
| `PluginUiSlot.CreateContent` / `PluginPageOverride.CreateContent` | **UI 线程** | 宿主页面重建时调用 |
| 你起的后台任务 | 线程池 | 更新 UI 一律 `InvokeOnUiThread` |

## 6. 常用片段

```csharp
// 主窗口句柄（文件/文件夹选择器要用）。插件引用了 WinUI，可以直接摸 Application.Current
var hwnd = WinRT.Interop.WindowNative.GetWindowHandle(Microsoft.UI.Xaml.Application.Current.MainWindow);

var picker = new Windows.Storage.Pickers.FolderPicker
{
    SuggestedStartLocation = Windows.Storage.Pickers.PickerLocationId.ComputerFolder
};
picker.FileTypeFilter.Add("*");
WinRT.Interop.InitializeWithWindow.Initialize(picker, hwnd);
var folder = await picker.PickSingleFolderAsync();

// 剪贴板（非打包应用不加 Flush 可能写不进去）
var package = new Windows.ApplicationModel.DataTransfer.DataPackage();
package.SetText("1.2.3.4:25565");
Windows.ApplicationModel.DataTransfer.Clipboard.SetContent(package);
Windows.ApplicationModel.DataTransfer.Clipboard.Flush();

// 打开一个目录（走系统 shell，不占插件的 process 权限门禁，但也就没有确认框）
System.Diagnostics.Process.Start(new System.Diagnostics.ProcessStartInfo(
    "explorer.exe", $"\"{dir}\"") { UseShellExecute = true });
```

---

相关：[05 入口与生命周期](05-入口与生命周期) · [07 权限与确认弹窗](07-权限与确认弹窗) · [15 API 速查](15-api-速查)
