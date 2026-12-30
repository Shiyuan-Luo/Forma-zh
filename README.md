# Forma · 简体中文汉化版（非官方）

基于 **[Coasted-create/Forma](https://github.com/Coasted-create/Forma)**（Apache-2.0，作者 Coasted-create 及 contributors）的简体中文语言包改版。
**原作者是 Coasted-create 及 contributors**，本仓库只增加了简体中文翻译，并调整了插件身份/命令以避免与官方版冲突。

## 修改内容（相对于上游 3.7.1.1）

- `Lang/zh.json`：1540 条 UI 文案的简体中文翻译（key 为英文原文）；按 FFXIV 国服惯用译名与 Customize+ CN 术语统一校对，骨骼名使用 Customize+ CN 的 273 项中文对照，`Smart Sculpting` 等硬编码文案也已纳入本地化
- 修正相机与身体工作室视角按钮 `Back` 的中文译文：“返回” → “后面”
- `src/Loc.cs`：`Languages` 增加 `("zh", "简体中文")`，设置里可选「简体中文」；`auto`（跟随 Dalamud）在中文客户端自动变为中文
- 插件身份：`InternalName` 改为 `FormaZh`，名称改为 `Forma（简体中文）`，版本号 3.7.2.7；可以和官方 Forma 同时显示在插件列表里
- zip 内文件按 Dalamud 要求随身份命名为 `FormaZh.dll`、`FormaZh.json`、`FormaZh.deps.json`（上游为 `Forma.*`）
- `src/Theme.cs`：标题/小节使用默认字体作为中文回退（游戏 TrumpGothic 标题字体没有中文字形，会显示为 `?`）
- `src/Integration/LiveEditorEnvironment.cs`：同时接受上游新版和 DalamudCN 15.0.4.3（FFXIVClientStructs 7.58.1.9794）的兼容性校验值，仍保留 `ffxivgame.ver` 校验；解决 CN 客户端红字提示、开始按钮无法点击
- `src/Integration/ProfileObserver.cs`：同时接受官方 Customize+ 2.2.1.3 与 CN 中文版 2.2.1.3-cn（MeowZWR/CustomizePlus-CN）的程序集校验值；已核对 Forma 反射依赖的字段/方法一致
- `src/Plugin.cs`：GPose 时优先走原本的严格校验；若严格校验失败，回退为对象表 201 的 `IPlayerCharacter` 并写入诊断日志；GPose 中不再被过场状态标志拦截（用于 Brio/Ktisis/CN 客户端环境下 GPose 副本无法识别的情况）
- `src/Integration/TemporaryProfileManager.cs` / `src/Core/EditorSession.cs`：Customize+ 预览检查失败时记录并输出底层异常，方便诊断 GPose 下的 Customize+ 检查问题
- `src/Sculpt/CustomizePlusIpc.cs` / `src/Core/EditorSession.cs`：GPose 下允许将临时预览写入 GPose 副本（对象索引 201），并在预览检查失败时把底层异常写入日志（修复 GPose 下出现“无法检查 Customize+，实时编辑已暂停”）
- `src/Integration/DeepSeekHarnessSetup.cs` / `AssistantWorkspace.cs` / `AssistantLaunch.cs` / `src/UI/DeepSeekHarnessSettings.cs` / `AssistantSetup.cs`：AI 助手设置新增 **DeepSeek Harness** 选项，检测本机 DSH 安装与 profile 中的 `@local/forma-mcp` 连接；未安装连接时可生成可直接添加到 DSH 的配置型 MCP bundle（PowerShell 7 + `FormaMcp.ps1`），安装后 DSH 可通过 `mcp__forma__*` 工具操作 Forma
- 修复单独热重载 Customize+ 后，Forma 因进程里残留旧 CustomizePlus 程序集而报“无法安全检查此 Customize+ 构建，预览已禁用”：`ProfileObserver.ResolveManager` 现在改为从受支持的 CustomizePlus 程序集中选择仍持有有效 `ECommonsLiteMain.Instance` 的当前构建；如果重载时 Forma 正开着实时编辑，重载完成后需要重新点一次“开始实时编辑”
- 放宽面骨移动限制：面骨与身体的 `moveMm` 每轴上限统一为 20 mm，单骨合成移动上限统一为 30 mm（原面骨为每轴 5 mm、合成 7 mm）。`boneLimits` 现在显示 `m20r15p20c25s1.6`，可写入 C+ 中 12 mm 级的唇部上移；旋转和缩放限制不变。`tools/FormaMcp.ps1` 的工具说明已同步更新
- 移除启动前的游戏版本 / FFXIVClientStructs MVID 硬白名单校验：不再仅因 Dalamud/CN 更新了结构程序集就显示“游戏或客户端结构已变化”并禁用全部功能；直接允许开始实时编辑，实际读取骨架或 Customize+ 配置失败时仍会被捕获、写入日志并在界面报错。已针对 DalamudCN 15.0.5.0 / FFXIVClientStructs 7.58.1.9870 重新编译通过
- 命令：`/forma` → `/formazh`；界面里的命令提示同步改为 `/formazh reset` / `/formazh stop`
- `FormaZh.json` / `repo.json`：注明原作者、Apache-2.0 与汉化修改，链接指向本仓库
- `src/UI/InspectorPanel.cs`：`Smart Sculpting` 改为走 `Loc.T`，不再硬编码英文
- 除上述改动外其余代码未改动

## 安装

1. Dalamud：`/xlsettings` → Experimental → **Custom Plugin Repositories**
2. 添加：`https://raw.githubusercontent.com/Shiyuan-Luo/Forma-zh/main/repo-v2.json`（旧的 `repo.json` 地址同样可用；若列表刷新不到新版本，可换用这个地址绕开 15 分钟缓存）
3. `/xlplugins` 搜 Forma：会同时看到官方 **Forma** 和 **Forma（简体中文）**，安装后者
4. 游戏内输入 `/formazh`；设置里语言选「简体中文」或「跟随 Dalamud」

⚠️ 汉化版与官方版的命令、插件身份已分开，但内部 IPC 名仍为 `Forma.*`，两个同时启用可能冲突；建议只启用汉化版，或先把官方 Forma 禁用。
⚠️ 需要 Customize+ 2.2.1.3（上游要求），并需要足够新的 Dalamud API 15；使用 AI 助手（包括 DeepSeek Harness）还需要 64 位 PowerShell 7。


## AI 助手与 DeepSeek Harness

Forma 的 AI 助手通过本地 MCP 对外提供工具；Codex、Claude Code、Claude Desktop 和 DeepSeek Harness 都只是不同的 MCP 客户端。

- 在 `/formazh` → 设置 → AI 助手设置中使用 **DeepSeek Harness** 选项。
- 插件会检测 DSH 是否安装，以及 DSH profile 中是否已安装 `@local/forma-mcp` 连接。
- 未安装连接时，点击「准备 DeepSeek Harness 连接」会生成 DSH bundle 文件夹；在 DeepSeek Harness 的“插件（Plugins）”→“添加插件（Add plugin）”选择该文件夹，或把文件夹路径复制给 DSH 智能体安装。
- 安装后保持 Forma 实时编辑；在 DSH 中直接提出角色修改请求。需要截图时，在 Forma 中勾选「根据要求分享脸部」等权限。
- 使用外部 AI 助手和此功能都需要 64 位 PowerShell 7。Forma 不保存 DeepSeek API Key。

## 许可与署名

- 本仓库沿用上游的 **Apache License 2.0**（见 LICENSE）；保留原 NOTICE
- 修改声明：简体中文本地化、插件身份/命令重命名、中文字体回退与 CN 客户端兼容性调整（Lang/zh.json、Loc.cs、Plugin.cs、Theme.cs、LiveEditorEnvironment.cs、FormaZh.json、Forma.csproj，以及 DeepSeek Harness 的检测与 MCP bundle 生成）
- 上游仓库：https://github.com/Coasted-create/Forma
