# Typora 主题管理器

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**[English](README.md) | [简体中文](README.zh-CN.md)**

本地运行、零依赖的 [Typora](https://typora.io/) 主题安装器，可管理任意 GitHub 主题仓库：**获取安装包 → 安全检查 → 基准清单比对 → 选择性安装 → 报告**，仅用 Python 标准库实现。

### 快速开始

需要 Python **3.8+**（Windows / macOS / Linux）。

- **Windows** — 双击 `start-manager.bat`
- **macOS** — 双击 `start-manager.command`（若被 Gatekeeper 拦截：右键 → 打开）
- **Linux** — 运行 `bash start-manager.command`

网页控制台启动于 `http://127.0.0.1:17888/` 并自动打开浏览器。粘贴一个主题仓库地址——例如 `https://github.com/sumruler/typora-theme-phycat`——点击**添加仓库**即可。控制台与命令行均为双语（English / 简体中文）。

### 主题从哪里来

安装包按以下顺序自动获取，没有压缩包 release 的仓库也能使用：

1. **release 压缩包** — 最新 release 的 zip / tar 系资产（7z/rar 无法解包，提示后跳过）。
2. **release 附件散文件** — 作者直接挂载在 release 上的 CSS / 字体文件。
3. **源码树** — 仓库默认分支，只下载与安装相关的文件。

三者都不可用时，可以**手动匹配**（`match` 命令或控制台的文件选择器）：按内容哈希把本地主题文件与任一 release 或源码树对齐。匹配只登记记录，绝不改动主题目录。匹配成功的仓库基于记录管理：更新不会覆盖你自定义过的文件，卸载与清空重装只动记录在案的文件；上游新增的文件重新匹配一次即可登记。

### 命令行

```bash
python theme_manager.py                 # 启动网页控制台（默认行为）
python theme_manager.py list            # 查看仓库与安装状态（只读）
python theme_manager.py check [ID ...]  # 检查最新版本（不安装）
python theme_manager.py install ID      # 安装 / 更新
python theme_manager.py uninstall ID    # 卸载（先备份）
python theme_manager.py add <URL>       # 添加仓库
python theme_manager.py match ID FILE... # 手动匹配本地文件（按哈希登记）
python theme_manager.py remove ID       # 移除仓库
python theme_manager.py reset-config    # 恢复默认设置（先备份 repos.json，仓库注册保留）
```

全部选项见 `--help`（`--mode clean`、`--update-manifest`、`--scan-scope`、`--lang` 等）。退出码：`0` 成功 · `1` 下载/查询失败 · `2` 安全检查不通过（压缩包损坏或路径穿越） · `3` 安装失败 · `4` 清单不一致 · `5` 暂停，等待你的确认。

### GitHub 限流

程序会自动使用本地环境变量 `GITHUB_TOKEN`（未设置或为空白时回退 `GH_TOKEN`）发起 GitHub 请求，无需修改配置。认证后 GitHub API 配额为每小时 5000 次（匿名仅 60 次），可避免常见的 `403 rate limit exceeded`。请把它配置在启动环境或 shell 配置中（例如 `~/.zshrc` 里的 `export GITHUB_TOKEN=...`）；token 只会发送给 GitHub 主机，不会发给主题的其它远程主机。未配置 token 时仍会走限流降级链，但部分 release 资产可能无法解析。

### 安全性

- 安装包内的脚本和可执行文件一律不运行、不安装。
- 写入任何内容之前，会有一次确认，列出主题将连接的远程主机与检出的不安全行为；取消则不做任何写入。默认只检查会安装的文件，需要检查全部内容时在控制台顶部切换为**全包扫描**。
- 安装包文件清单与本地基准比对，出现意外变化即取消安装，待你确认。
- 只写入主题 CSS 与资源文件；任何移除操作都先备份，且绝不波及其他仓库的主题。
- 压缩包损坏或含路径穿越条目时一律中止安装。

### 许可证

以 [MIT 许可证](LICENSE) 开源发布。
