# 04 plugin.json 清单参考

清单文件名固定 `plugin.json`，必须直接放在 `plugins\` 的**一级子目录**里（`Services/PluginService.cs:103-108`，缺文件的目录只记一条 WARN 后跳过，不会变成卡片）。

解析选项（`Services/PluginService.cs:34-40`）：`PropertyNameCaseInsensitive = true`、`ReadCommentHandling = Skip`（**可以写 `//` 注释**）、`AllowTrailingCommas = true`。未知字段被忽略，不会报错。

模型定义：`XO_Launcher/Services/PluginManifest.cs:9-30`。**只有下面这些字段会被读**，写别的没意义。

---

## 1. 顶层字段

| 字段 | 类型 | 缺省 | 说明 |
| --- | --- | --- | --- |
| `id` | string | 目录名（`:184-191`） | 插件唯一标识，也决定数据目录名与权限记录键。规则 `^[A-Za-z0-9._-]{1,64}$`，**只在 zip 导入时强制**（`:593`）；手拷进目录的清单不校验，但不合法的 `id` 会让数据目录名退化成转义名（`:681`） |
| `name` | string | = `id` | 卡片标题；确认框里也是它（`插件「name」要…`） |
| `version` | string | 空 | 仅展示，卡片显示 `v1.0.0`；市场比对用它 |
| `author` | string | 空 | 仅展示，显示 `by xxx` |
| `description` | string | 空 | 一句话说明，显示在卡片上 |
| `entry` | string | 空 | **DLL 插件的入口程序集**，相对插件目录（如 `"MyPlugin.dll"`）。留空 = 脚本插件 |
| `minLauncherVersion` | string | 空 | 需要的最低启动器版本。空 → 放行；**`Version.TryParse` 解析失败 → 也放行**（`:194-199`，别指望它当语义化版本守卫用）；能解析才比较，当前版本 `1.0.0` |
| `permissions` | array | 空 | 权限令牌小写字符串，见下表 |
| `actions` | array | 空 | 快捷动作 → [第 2 节](#2-actions快捷动作) |
| `pages` | array | 空 | 插件页面 → [第 3 节](#3-pages插件页面) |
| `aiTools` | array | 空 | 脚本插件的 AI 工具 → [第 4 节](#4-aitools把动作挂给-ai) |
| `hooks` | object | 空 | 游戏生命周期 → [第 5 节](#5-hooks游戏生命周期) |

`entry` 有路径校验：解析后必须仍落在插件目录内且文件存在（`:294-300`），写绝对路径或 `..\` 越界会报「entry 必须指向插件目录内的 DLL 文件」。

**`id` 重复**：同 `id`（大小写不敏感）的第二个目录会抛「插件 ID「x」重复，已跳过」，变成红色错误卡片（`:128-129`、`:158-167`）。

### `permissions` 令牌

| 令牌 | 枚举 | 中文标题 |
| --- | --- | --- |
| `network` | `Network` | 联网读取 |
| `download` | `Download` | 下载文件 |
| `process` | `Process` | 运行程序 / 系统命令 |
| `gameWrite` | `GameWrite` | 修改游戏文件 |
| `launchArgs` | `LaunchArgs` | 改动游戏启动 |
| `uiSlot` | `UiSlot` | 在启动器界面里加内容 |
| `replacePage` | `ReplacePage` | 接管启动器页面 |

令牌解析会 `Trim` + 转小写，**未知令牌不会让清单失败**，只在日志里 WARN 列出来（`Services/PluginSecurity.cs:45`、`Services/PluginService.cs:120-122`）。所以 `gameWrite` 写成 `gamewrite` 也一样能过，写错成 `game-write` 就是静默无效。行为细节见 [07 权限与确认弹窗](07-权限与确认弹窗)。

---

## 2. `actions[]`：快捷动作

同一个对象结构有三处用途：顶层 `actions`（渲染成插件卡片上的按钮）、`pages[].items`（页面里的卡片）、`hooks.*`（钩子动作）。

| 字段 | 类型 | 缺省 | 说明 |
| --- | --- | --- | --- |
| `id` | string | 自动 | 供 `pages[].items`、`aiTools[].action` 引用；同插件内需唯一 |
| `label` | string | 空（显示时回落成 `id`） | 按钮文字 |
| `glyph` | string | `E768` | Segoe Fluent Icons 码点（单字符），如 `"\uE768"` |
| `type` | string | `process` | `process` / `url` / `page`；**写错或未知值一律按 `process` 执行**（`:769-801`） |
| `target` | string | 空 | 含义随 `type` 变 |
| `arguments` | string | 空 | 仅 `process` |
| `workingDirectory` | string | **插件目录** | 仅 `process`。⚠️ 与 DLL 的 `host.RunProcessAsync` 不一样 —— 后者空时用**数据目录** |
| `confirm` | bool | **`true`** | 点按钮前是否弹确认框 |

### 三种 `type` 的真实行为（`Services/PluginService.cs:769-819`）

| `type` | `target` | 执行 | 确认 |
| --- | --- | --- | --- |
| `process` | 可执行文件 | `Process.Start`，`UseShellExecute=false`，**发出去就不管**：不读输出、不等退出、失败只记日志 | **每次必弹，`confirm:false` 对它无效**，且要求 `process` 权限，未授予直接抛 |
| `url` | 链接 | `Process.Start` + `UseShellExecute=true`，交给系统默认程序 | `confirm:false` 可免弹；**宿主不校验 scheme**，`file:` / 自定义协议也会照发，请自律 |
| `page` | 启动器页面键 | 切 UI 线程调 `MainWindow.OpenPageByName` | `confirm:false` 可免弹 |

`page` 认识的键（`XO_Launcher/MainWindow.xaml.cs:375-386`，大小写不敏感）：

```
download | downloads
library  | libraries | versions
online   | multiplayer
ai       | assistant
skin     | skins
settings | setting | config
messages | message | tasks
plugins  | plugin  | extensions
其余一切（包括 packstudio、debug、home）→ 首页
```

> ⚠️ **`packstudio` 不被 `type:"page"` 认**，写它会跳到首页。这一点和仓库里 `插件开发指南.md` 的旧列表不一致，以本表为准。

`id` 为 `__missing`（引用了不存在的动作时宿主塞的占位）的动作是空操作，页面上显示一张禁用灰卡片「缺少动作：xxx」。

### 占位符（`:821-832`）

大小写不敏感，**只作用于 `target` / `arguments` / `workingDirectory` 三个字段**：

| 占位符 | 展开为 | 来源 |
| --- | --- | --- |
| `{pluginDir}` | 插件自己的目录 | 安装位置 |
| `{dataDir}` | 插件数据目录（可写） | `%LOCALAPPDATA%\XO_Launcher\plugin-data\<id>` |
| `{gameDir}` | 游戏目录 | 设置里的值（实时） |
| `{version}` | 当前选中的版本 ID | 设置里的值 |
| `{player}` | 玩家名 | 设置里的值 |
| `{aiArgs}` | AI 调用时传入的整段参数 JSON | 仅脚本 `aiTools` 链路会填，其它场景是空串 |

---

## 3. `pages[]`：插件页面

| 字段 | 类型 | 缺省 | 说明 |
| --- | --- | --- | --- |
| `id` | string | `main` | 页面标识，导航键是 `<插件id>/<页面id>` |
| `title` | string | = 插件名 | 卡片按钮文字是「打开 · 标题」，页面标题「插件 · 标题」 |
| `glyph` | string | `E74C` | 钉到顶栏时用的码点 |
| `showInNav` | bool | `false` | 是否额外钉到顶部导航栏，见 [11](11-界面插槽与页面接管) |
| `items` | array | 空 | 页面上的动作卡片，元素就是第 2 节的对象 |

`items` 两种写法：

```jsonc
// ① 引用顶层动作（推荐：一个动作既能进页面也能出现在卡片上）
{ "action": "open-logs" }

// ② 内联定义（只在这个页面出现）
{ "id": "show-version", "label": "把当前版本写进日志", "type": "process",
  "target": "cmd.exe", "arguments": "/c echo 版本={version}>>\"{dataDir}\\echo.log\"", "confirm": false }
```

`items` 为空的页面显示「这个页面还没有配置动作…」。脚本插件的页面版式由宿主固定（`Views/ScriptPluginPageBuilder.cs:16-49`），**不能自定义布局**；要自定义就写 DLL 插件。

---

## 4. `aiTools[]`：把动作挂给 AI

| 字段 | 类型 | 缺省 | 说明 |
| --- | --- | --- | --- |
| `name` | string | — | 工具名，建议 `^[a-zA-Z0-9_]{1,64}$ |
| `description` | string | 空 | 给模型看的说明，决定它会不会调 |
| `parameters` | object | `{"type":"object","properties":{}}` | JSON Schema，原样透传给模型 |
| `action` | string | — | **要执行的顶层动作 `id`**；找不到就 WARN + 跳过 |

链路：模型给参数 JSON → 按 AI 权限档位决定是否弹确认 → 执行该动作、原文经 `{aiArgs}` 注入 → 返回固定一句「插件动作已执行：xxx」/「插件动作执行失败：…」。

也就是说脚本插件的 AI 工具**没有真正的返回值**，也拿不到结构化参数（只能整段 `{aiArgs}` 塞进命令行）。要做智能工具请写 DLL 插件（[09](09-快捷动作与-ai-工具)）。

---

## 5. `hooks{}`：游戏生命周期

```jsonc
"hooks": {
  "beforeLaunch": [ { "type": "process", "target": "my-prep.exe", "arguments": "--dir \"{gameDir}\"" } ],
  "afterLaunch":  [ { "type": "process", "target": "notify.exe", "arguments": "started" } ],
  "gameExit":     [ { "type": "process", "target": "cmd.exe", "arguments": "/c echo bye>>\"{dataDir}\\exit.log\"" } ]
}
```

三个键的元素都是第 2 节的动作对象。要点：

- 触发即忘：宿主 `_ = RunHookActionAsync(...)`，异常只记日志（`:213`、`:258-268`、`:710-725`）。
- **`type:"process"` 的钩子动作照样每次弹确认框**，`url` / `page` 在缺省状态下也弹（`confirm` 缺省就是 `true`）；`Services/PluginManifest.cs:61-62` 那句「钩子里的动作不受此限制，不会弹框」的注释是错的，钩子和页面动作走的是同一个执行函数（`Services/PluginService.cs:710-716` → `:769`）。
- 想让钩子安静：`url` / `page` 写 `"confirm": false`（`process` 做不到，它永远弹），或者改用 DLL 插件的 `OnBeforeGameLaunch`。
- `beforeLaunch` 额外要求 `launchArgs` 权限；没授予整个钩子跳过并记日志。`afterLaunch` / `gameExit` 没有权限门禁（除了 `process` 动作本身要 `process` 权限）。
- 脚本插件的 `beforeLaunch` **改不了启动参数**，只能顺便做点事；改参数请写 DLL 插件（[10](10-游戏启动钩子)）。

---

## 完整骨架

```jsonc
{
  "id": "com.example.myplugin",
  "name": "我的插件",
  "version": "1.0.0",
  "author": "你的名字",
  "description": "一句话说明",
  "entry": "MyPlugin.dll",                      // 去掉这行就是脚本插件
  "minLauncherVersion": "1.0.0",
  "permissions": ["network", "process"],        // 只声明真要用的

  "actions": [ { "id": "", "label": "", "glyph": "\uE768", "type": "process|url|page",
                 "target": "", "arguments": "", "workingDirectory": "", "confirm": true } ],
  "pages":   [ { "id": "main", "title": "", "glyph": "\uE74C", "showInNav": false,
                 "items": [ /* 动作对象，或 { "action": "id" } */ ] } ],
  "aiTools": [ { "name": "", "description": "", "parameters": { }, "action": "动作id" } ],
  "hooks":   { "beforeLaunch": [ ], "afterLaunch": [ ], "gameExit": [ ] }
}
```

> DLL 插件通常**什么都不写**（`server-tunnel/plugin.json` 只有 `entry` + `permissions`），全在 `Initialize` 里注册，更直观也更好维护。清单式注册和代码式注册可以混用。

---

相关：[02 插件形态与选型](02-插件形态与选型) · [07 权限与确认弹窗](07-权限与确认弹窗) · [15 API 速查](15-api-速查)
