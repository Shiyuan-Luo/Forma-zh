# Forma · 简体中文汉化版（非官方）

基于 **[Coasted-create/Forma](https://github.com/Coasted-create/Forma)**（Apache-2.0，作者 Coasted-create 及 contributors）的简体中文语言包改版。
**原作者是 Coasted-create 及 contributors**，本仓库只增加了简体中文翻译并调整了版本号。

## 修改内容（相对于上游 3.7.1.1）

- 新增 `Lang/zh.json`：1522 条 UI 文案的简体中文翻译（key 为英文原文）
- `src/Loc.cs`：`Languages` 增加 `("zh", "简体中文")`，设置里可选「简体中文」；`auto`（跟随 Dalamud）在中文客户端自动变为中文
- `Forma.csproj` / `Forma.json`：版本号 3.7.1.2；作者/描述处注明原作者与汉化
- 其余代码未改动

## 安装

1. Dalamud：`/xlsettings` → Experimental → **Custom Plugin Repositories**
2. 添加：`https://raw.githubusercontent.com/Shiyuan-Luo/Forma-zh/main/repo.json`
3. `/xlplugins` 搜 Forma 安装（需已安装 Customize+ 2.2.1.3）
4. 游戏内 `/forma`；设置里语言选「简体中文」或「跟随 Dalamud」

⚠️ 和官方 Forma 的 InternalName 都是 `Forma`，**只能装一个**：先移除官方的 FormaPlugins 仓库或禁用官方版。

## 许可与署名

- 本仓库沿用上游的 **Apache License 2.0**（见 LICENSE）；保留原 NOTICE
- 修改声明：简体中文本地化（Lang/zh.json、Loc.cs 语言列表、版本号）
- 上游仓库：https://github.com/Coasted-create/Forma

