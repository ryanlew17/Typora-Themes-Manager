# Typora 主题管理器

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**[English](README.md) | [简体中文](README.zh-CN.md)**

本地运行、零依赖的 [Typora](https://typora.io/) 主题安装器，可管理任意 GitHub 主题仓库：**获取安装包 → 安全检查 → 基准清单比对 → 选择性安装 → 报告**，仅用 Python 标准库实现。

安装包按以下顺序自动降级获取，没有压缩包 release 的仓库也能使用：

1. **release 压缩包** — 最新 release 的 zip / tar 系资产（7z/rar 标准库无法解包，提示后跳过）。
2. **release 附件散文件** — 作者直接挂载在 release 上的 CSS / 字体文件。
3. **源码树** — 仓库默认分支，适用于没有可用 release 资产的仓库，只下载与安装相关的文件。

三者都不可用时，可以**手动匹配**本地主题文件（控制台文件选择器或 `match` 命令）：按内容哈希与全部 release（新→旧）及源码树对齐，来自任一历史版本的文件都能命中。

手动匹配成功的仓库基于本地记录的结构管理：更新只覆盖你未自定义的文件，缺失文件自动恢复，卸载与清空重装严格只动记录在案的文件；检查更新只比对记录的哈希与仓库侧内容，不校验本地文件，你的自定义不会被误报为待更新。上游新增的文件不会自动纳入，需要时重新执行一次手动匹配即可登记。

### 快速开始

需要 Python **3.8+**（Windows / macOS / Linux）。

- **Windows** — 双击 `start-manager.bat`
- **macOS** — 双击 `start-manager.command`（若被 Gatekeeper 拦截：右键 → 打开）
- **Linux** — 运行 `bash start-manager.command`

网页控制台启动于 `http://127.0.0.1:17888/` 并自动打开浏览器。粘贴一个主题仓库地址——例如 `https://github.com/sumruler/typora-theme-phycat`——点击**添加仓库**即可。控制台与命令行均为双语（English / 简体中文）。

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

其余选项（`--mode clean`、`--update-manifest`、`--allow-remote-host`、`--allow-unsafe`、`--scan-scope all`、`reset-config --full`、`--lang` 等）见 `--help`。退出码：`0` 成功 · `1` 下载/查询失败 · `2` 安全检查不通过 · `3` 安装失败 · `4` 清单不一致 · `5` 暂停：等待确认（远程主机 / 不安全行为；未做任何改动）。

### 安全性

- 脚本文件（`.sh`、`.command`、`.ps1`、`.bat`、`.cmd` 等）在白名单内：只统计数量并列入报告，绝不解压、安装、执行，也不扫描内容——即使它们躺在资源目录里也一样（资源位只接受字体/图片/音视频/CSS/SVG）。
- 只检查真正会安装的文件；安装包里其余内容（文档、脚本、未启用的资源目录）只计数、不读内容，因此不会被未安装的演示页或字体包触发确认。
- 扫描范围可在控制台顶部切换：**仅扫描主题文件**（默认，弹窗最少）或**全包扫描**（连未安装的演示页、脚本、文档一起读）。选择持久化在 `repos.json` 的 `settings.scan_scope`，命令行对应 `--scan-scope`。
- 会安装的 CSS 与 SVG 会扫描将被 Typora 请求的远程主机（这类主题会暴露你的 IP 与使用时间）。远程字体包同样计入：只要它在安装集内，其主机会出现在同一个弹窗里。
- 两类风险都在**同一个确认弹窗**里核对，只有两个按钮，文案随情形变化（仅外联 / 仅不安全行为 / 两者同时）。选择继续即把检测结果计入报告；选择取消则完全不做任何写入。
- 压缩包损坏或路径穿越一律中止安装，无法用确认放行。
- 安装包文件清单与本地基准比对，结构意外变化即取消安装，需人工确认后才会接受。
- 只写入主题 CSS 与资源文件；任何移除操作都先备份，且绝不波及其他仓库的主题。
- `github.user.css` 这类桥接文件是 Typora 内置主题的覆盖层，本身不是主题：不计数、不安装、不接管、也不清理。
- 手动匹配只在本仓库数据目录内登记（结构、哈希、时间戳），绝不改动主题目录。
- `repos.json` 被改坏也能恢复：控制台顶部**恢复默认设置**（或 `reset-config`）先备份原文件再重置 `settings`，仓库注册与语言选择保留；配置完全无法解析时写入整份默认配置。

### 许可证

以 [MIT 许可证](LICENSE) 开源发布。
