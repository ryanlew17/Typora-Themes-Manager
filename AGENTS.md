# AGENTS.md — Typora Themes Manager 工作区

## 项目用途

通用 Typora 主题安装器：管理任意 GitHub 主题仓库（注册表 `repos.json`），流水线「获取安装包 → 安全检查 → 基准清单比对 → 选择性安装 → 报告」。

- 安装包按 **release 压缩包 → release 附件散文件 → 源码树** 自动降级，全部失败时**手动匹配**本地文件建立结构（约束 12/13）。
- 本地网页控制台：标准库 `http.server` + 原生 JS。**刻意零依赖，勿引入 pip 包**。
- **双语 zh-CN / en-US**（约束 6）：默认 en-US，中文系统经检测自动切换。
- **运行数据不入库**：`repos/` 与 `repos.json` 被 .gitignore 排除；删除后由控制台启动重新生成，只读命令零写入。运行数据出问题直接删除；库内文件可 `git checkout -- <file>` 回滚。
- git 远程 `origin` = github.com/ryanlew17/Typora-Themes-Manager。

## 文件说明

- `theme_manager.py` — 唯一后端源码：引擎 + CLI + 网页服务器 + 双语消息字典 `MESSAGES`（键→带 `{占位符}` 模板，`t(key, **kw)` 取词，新增语言补一列）
- `ui.html` — 控制台前端（原生 JS，服务端只 serve 这一个文件）；内建 `I18N` + `t()`，静态文本用 `data-i18n` / `data-i18n-title` / `data-i18n-ph` 标注。间距只用 8 / 12 / 16（紧凑控件 / 段落 / 面板内外边距；相邻块级外边距折叠，不叠加。见 `<style>` 顶部注释）。
- `test_theme_manager.py` — unittest 单测，网络/主题目录/注册表全部 mock 到临时目录，可安全直跑：`python -m unittest test_theme_manager`
- `README.md` / `README.zh-CN.md` — 最终用户文档（英/中，内容对应，改动两边同步）
- `LICENSE` — MIT（发布打包必须随附）
- `tools/package_release.py` — Release 打包：白名单最小集生成两个 zip 到 `dist/`——`windows` 与 `unix`（macOS / Linux 通用，内容相同，不重复出包）；`.command` 内置 0755；AGENTS.md/repos/repos.json 等开发与运行数据不进包
- `tools/smoke_test_release.py` — 冒烟测试：沙盒解压模拟首次运行，断言结构/zip 元数据/CLI 冷启动/启动脚本语法与编码；**发版前必跑**
- `dist/` — 打包产物（gitignore 排除）
- `start-manager.bat` / `start-manager.command` — 双击启动脚本：探测 Python 3.8+（先 py 启动器后 python；商店占位与低版本视为未安装），无环境时英文报错并打开 python.org；**注释与输出全英文纯 ASCII**（见「已知坑」）
- `repos.json` — 仓库注册表（运行数据，不入库）：`settings`（`keep_zips` / `lang` / `scan_scope`：`themes`(默认) | `all`）+ `repos`（以 id 为键的有序字典，旧列表格式自动迁移）。每仓库配置 css_dir / theme_re / assets_dirs / bridge / min_themes / source（`release-archive` | `release-files` | `git-tree`）/ branch / manual_matched（约束 14）。`theme_re=null` 表示首次安装时自动推断并回写
- `repos/<id>/` — 每仓库运行数据（不入库）：
  - `zips/<tag>/` — 按版本归档，保留最新 N 个。release 压缩包原样存放，旁有 `<name>.meta.json` 侧车（下载时的大小/updated_at，缓存复用判据）；tar 资产/散文件/源码树组装为统一安装包 `package.zip`；源码树版本目录名 = 树 sha 前 7 位
  - `manifest.json` — 基准清单（仅路径）
  - `installed.json` — 安装记录（卸载/清空据此回滚），`mode` = `merge`/`clean`/`adopted`/`matched`，`version` 可为 null=未知；matched 额外有 `tracked` {逻辑路径→{hash,ts[,size]}} 与 `tracked_meta`{kind,asset/anchor[,branch],matched_at}。**一律 `write_json_atomic` 原子落盘**
  - `latest.json` — 检查缓存：release 完整投影 + etag + asset_pattern + loose_assets + source_kind；git-tree 存 anchor/branch；失败只更新 error 不覆盖旧缓存
  - `install-report.md` — 固定名报告，语言无关，每仓库一份

## 常用命令

```bash
python -m py_compile theme_manager.py          # 语法检查
python theme_manager.py                        # 启动网页控制台（默认 127.0.0.1:17888，自动开浏览器）
python theme_manager.py list                   # 查看仓库与安装状态（只读，安全）
python theme_manager.py --lang en-US list      # 以英文输出（也可用 TTM_LANG 环境变量）
python theme_manager.py check [ID ...]         # 检查最新版本（多仓库并行，只查询不安装）
python theme_manager.py install ID             # 安装/更新（会真实写入本机 Typora 主题目录！）
python theme_manager.py install ID --mode clean       # 清空重装（仅本仓库文件，先备份）
python theme_manager.py install ID --update-manifest  # 清单被拦截后，人工核对差异再重建
python theme_manager.py install ID --allow-remote-host HOST  # 同意指定 CSS/资源远程主机（可重复）
python theme_manager.py install ID --allow-unsafe     # 安全安装/升级：其他文件有联网等行为仍继续
python theme_manager.py install ID --scan-scope all   # 本次整包扫描（默认只扫安装集，见约束 1）
python theme_manager.py uninstall ID           # 卸载（先备份到 themes-backup-<id>-*-uninstall/）
python theme_manager.py add <URL>              # 添加新仓库（先检索本地遗留数据与主题目录，已装则直接恢复）
python theme_manager.py rescan [ID ...]        # 重新索引：刷新版本缓存+识别既有安装（只登记不写主题目录）
python theme_manager.py match ID FILE [FILE ...] # 手动匹配：本地文件按哈希与仓库内容对齐并登记
python theme_manager.py remove ID [--purge]    # 移除注册（--purge 同时删 repos/<id>/）
python theme_manager.py reset-config [--full]  # 恢复默认：先备份 repos.json，再重置 settings（--full 连仓库注册一起清）
python tools/package_release.py --version vX.Y.Z [--platform all|windows|unix]
python tools/smoke_test_release.py --version vX.Y.Z   # 发版前必跑
```

退出码：0 成功 / 1 下载或查询失败 / 2 安检不通过（压缩包损坏、路径穿越）/ 3 安装失败 / 4 清单不一致 / 5 暂停等待确认（远程主机 / 不安全行为；未做任何改动）。

`list`/`check` 只读安全；完整 `install` 会改写本机主题目录，非必要别跑（单测已全 mock）。

## 关键设计约束（改动前必读）

1. **安全扫描只读会落盘的文件**（`security_scan`，`scope` = 安装集逻辑路径集合）：
   - 默认范围 = 安装集（`scan_scope_for`）；范围外条目只按名字计数（`stats.skipped`），不读内容、不参与确认门。CRC 与 zip-slip 始终检查整包。
   - 范围两档：`settings.scan_scope` = `themes`（默认）| `all`（整包）；`run_install(scan_scope=)` 单次覆盖（CLI `--scan-scope`、UI 顶部按钮经 `POST /api/settings` 持久化）；非法值退回 `themes`，不阻断安装。**不设第三档**。
   - 参与检查的文件按扩展名分四类：
     - 白名单：`WHITELIST_EXTS`（脚本 / 可执行 / 文档元数据）+ `WHITELIST_NAMES`——只计数并在报告列出，不读、不扫、不装、不执行。
     - CSS / SVG：`.css` → `css_remote_hosts`，`.svg` → `markup_remote_hosts`——提取远程主机（含远程字体 CSS）→ 外联风险。
     - 资源：`ASSET_EXTS`（字体 / 图片 / 音视频）——只计数。
     - 其他文本：`UNSAFE_RULES`（联网 URL / curl-wget / 下载指令 / 裸 IP）——命中为 CONFIRM → 行为风险。二进制或超过 `UNSAFE_SCAN_MAX_BYTES` 的文件只计数；带 BOM 的 UTF-16/32 按 BOM 解码（`read_bytes_text` / `_looks_binary`），不算二进制；`UNSAFE_BENIGN_URI_RE` 先剔除 xmlns 类 URI，同一行只记一条。
   - **只有 `ASSET_INSTALL_EXTS`**（`ASSET_EXTS` ∪ {`.css`, `.svg`}）**可写入主题目录**：`install_set_from_zip` 按类型过滤 assets_dirs 的匹配结果，`write_install_set` 二次校验（越界报 `err_asset_type`）。
   - BLOCK 仅 CRC 损坏与 zip-slip（退出码 2），不能由确认跳过。
   - 报告与弹窗一律用逻辑路径。`top_name` 与 `scope` 由调用方显式传入：release 包传 `pkg["top_name"]`，loose/git-tree 与 matched 的 staging 包传 `None`（函数内不自动判定）。报告里的「本次将安装 N 个」取安装集大小（`install_count`），不用 `stats.scanned`（后者是读了内容的文件数）。
2. **清单比对是防投毒核心**：安装包逻辑清单（剥离顶层目录后）与 `manifest.json` 不一致 → 取消安装、报告差异、退出码 4，**绝不自动接受**；只有显式 `--update-manifest`（UI 清单差异弹窗的「接受新清单」）才重建。基准口径恒等于最终安装包 zip 的逻辑清单：压缩包=全部条目、散文件=全部附件名、源码树=安装集。
3. **选择性安装**：只写主题 CSS（→ 主题目录根）+ `assets_dirs` 资源（限 `ASSET_INSTALL_EXTS`）+ 显式配置的桥接（`cfg["bridge"]`）；README/脚本/演示页一律不写入（多仓库共存互不污染）。
   - `*.user.css` 是 Typora 内置主题的覆盖层，不是主题：不计数、不安装、不接管、不清理（`is_bridge_name`、`_safe_rels`），除非 `cfg["bridge"]["file"]` 显式指向它。
   - 同一条目同时命中 `css_dir` 与 `assets_dirs` 时只按主题 CSS 写一次。
   - `assets_dirs` 支持 fnmatch 通配（`*` 跨目录），但通配条目只用于从安装包挑选文件；接管/清理只按字面目录名（`_literal_assets`）与 installed.json 记录取范围。
4. **installed.json 驱动卸载/清空重装**：移除范围 = 记录文件 ∪ 根目录 theme_re 匹配 ∪ 字面 assets_dirs ∪ 本仓库桥接（归属按 import 文件名判定）；matched 仓库严格按记录（约束 14）。全部约束在主题目录内，先备份后移除，**绝不动**其他仓库/用户主题。`min_themes` 只认安装集：接管时取基准清单里的主题数（`manifest_theme_count`），清单缺失则留空、首次安装按安装集回填；安装后只校验安装集内就位的主题数；旧基线大于安装集时收敛并记日志。
5. **报告在所有失败路径也要写出**（含 UI 任务），固定名 `repos/<id>/install-report.md`（save 时清理历史命名变体）。
6. **消息层 i18n**：所有用户可见文本（CLI/日志/报告/HTTP 应答/result.message/前端）一律走字典——后端 `MESSAGES`+`t()`、前端 `I18N`+`t()`，**新增文案必须同时补 zh/en 两列，禁止硬编码**（连标点分隔符也走字典，如 `state_join`）。语言优先级：CLI `--lang`（预扫描，先于 `--help` 生效）/ `TTM_LANG` > `settings.lang` > 系统检测（Windows GetUserDefaultUILanguage：0x09=英/0x04=中；Unix LANG/LC_ALL）> 默认 en-US。UI 切换：localStorage + `POST /api/lang`（过 `_guard_mutation`）同步服务端 `CURRENT_LANG`。**运行时文件名与 JSON 存储值一律英文/语言无关**，只有内容随语言。代码注释保持中文。
7. **UI 安全**：只绑定 127.0.0.1；变更类请求必须带 `X-Local-Tool: 1` 头且 Host 匹配（防跨站驱动本地接口），改动鉴权需保持等强度。拒绝请求前必须排空请求体（`_drain_body`，见「已知坑」）。
8. **任务结果单次处理**：JobManager 单调递增 `seq`，前端 pollJob 按 seq 门控——日志只在有新增时写、结果每任务只处理一次。结果横幅存 `banners` 映射，`render()` 重建卡片后据此恢复。
9. **识别既有安装只登记不写入**（`present_footprint` → `try_adopt`；入口：`add` 本地检索、`rescan`）：仅扫描主题目录并（重）写 installed.json（+缺失时的基准），不改动主题目录、不做安检。结构推断优先本地线索（manifest → zips 最新归档 → 旧 installed.json），皆无才联网 `infer_structure_online`（与安装同序）。版本号只按路径齐整度推断，不吻合则 null。matched 仓库跳过重识别（约束 14）。
10. **repos.json 并发写保护与容错**：所有「load → 修改 → save」整体持 `CONFIG_LOCK`（`update_repo_cfg` / `update_settings` / `reset_config`），否则并行任务与 UI 增删互相丢更新。落盘走 `_write_config_atomic`；`ensure_default_config` 不取锁（冷启动）。`load_config` 对非对象根报错，对 `settings` 非对象 / 非法 `scan_scope` 就地规范化。`reset_config(mode)` 先备份为 `repos.json.bak-<时间戳>`；`settings` 模式在配置可解析时只重置 `settings`（保留仓库注册与 `settings.lang`），否则写整份默认；返回值的 `mode` 是实际生效的模式，UI/CLI 文案据此区分。
11. **统一安全确认门（`security_pause`，一次暂停 = 一个弹窗）**：`pending_risks()` 求出未同意主机与未确认行为项，任一非空即在**任何写入之前**暂停，退出码 **5**。
    - 外联：`css_remote_hosts`（字符串/注释感知，原文与反转义各扫一遍防 `\75rl` 混淆）/ `markup_remote_hosts`（先剔 xmlns）；主机经 `normalize_host` 归一化（小写/去尾点/IDNA）。
    - 行为：`UNSAFE_RULES` 命中项（默认范围下安装集不含此类文件，整包扫描才会读到）。
    - result 字段：`security_confirmation_required`、`confirmation_kind`（remote / unsafe / both）、`remote_hosts`（全部主机）、`remote_pending`（其中未同意的）、`remote_files`、`unsafe_files` / `unsafe_file_count` / `unsafe_hit_count` / `unsafe_details`（封顶 `UNSAFE_MODAL_MAX`=30）。前端按 `confirmation_kind` 切换文案与按钮；**不得用 `remote_hosts` 非空判类**（它含已同意的主机，会误判并多授予同意）。
    - 同意参数经 `result["install_options"]` 回传：主机 `--allow-remote-host`（仅覆盖 `remote_pending`，上游新增主机须重新确认）；行为 `--allow-unsafe`（一次性放行全部命中）。
    - 字段不做兼容别名：改名时前端/测试/文档一并改。常规与 matched 流程同门同语义。
12. **安装包来源链**（`acquire_package`；rescan 推断 `infer_structure_online` 同序）：① release 压缩包（zip 优先其次 tar 系，`ARCHIVE_EXTS`；7z/rar 及裸 .gz/.bz2/.xz 属 `UNSUPPORTED_ARCHIVE_EXTS`，提示后跳过、绝不当散文件；`unsupported_archive_assets` 先排除受支持扩展名，防 `.tar.gz` 被 `.gz` 误伤）→ ② release 附件散文件（`loose_release_assets`，扁平资产名即逻辑路径）→ ③ 源码树（`fetch_git_tree` + raw 逐文件下载，只取安装集）。②③ 与 tar 资产重组为本地 `package.zip`（`build_staging_zip`），此后与压缩包**完全同流水线**。多压缩包未配 asset_re 直接报错，不静默降级。git-tree 首装的结构推断在确认门前只做临时计算（`pkg["inferred"]`），过门后才随 source/branch 落盘；版本标识 = 树 sha 前 7 位，比较走 `_check_git_tree` 专用分支。
13. **手动匹配（`run_match`）**：CLI `match ID FILE...` / UI multipart 上传（`_read_multipart`，文件名只取 basename，总量上限 `MAX_UPLOAD_BYTES`=64MB）。上传文件算 sha256 + git blob sha；哈希口径：下载类=sha256、源码树=git blob sha，勿混用。候选覆盖全部 release（新→旧，`fetch_all_releases` 单页 100，每 release 内压缩包→散文件）与源码树（`iter_match_inventories` 惰性生成，命中即停）；枚举失败退回最新单个 release。首个「有匹配且含主题 CSS」的候选胜出；只登记不写主题目录，按需推断结构、补建基准，收尾 prune 历史归档。
    - 重复匹配防范围收缩：旧登记中未重新匹配、但与胜出候选同 kind 且仍在其清单里的路径原记录并入（结构按二者全集推断）；来源不同或上游已无的被替换并记日志。
    - check 校验 tracked：git-tree 比对树 blob sha；release 类先比资产元数据（大小/updated_at），有变才下载比对（仅 cur==tag 时）。**始终比记录 vs 仓库侧，绝不读本地主题文件**。matched 更新不自动纳入上游新增。
14. **matched 特化流程**（`manual_matched` 标记驱动，`run_install` 路由到 `run_matched_update`）：一切基于 tracked 记录——**不重新解析结构、不做清单比对、不按 theme_re/assets_dirs 模式重推占用范围**（推断模式可能极宽，按模式清会误伤他仓库主题）。三方比对「记录哈希 / 仓库侧当前哈希（`fetch_matched_state`，元数据未变免下载）/ 本地哈希（`_tracked_file_hash`，**仅用于写入前的自定义保护判断**）」：
    - merge：上游有变且本地未自定义→更新；已自定义→保留；本地缺失→恢复；上游移除→报告并保留本地。
    - clean：记录范围全部先备份移除，再一律按上游内容重写（**含上游未变化的文件**）；上游已无对应内容时移除后即结束；桥接同常规安装重新生成。
    - 待写文件组 staging 包走完整安检与统一确认门（`scope=None`，退出码语义同常规）。
    - 成功后刷新 tracked：写入项记新哈希；**本地已自定义的保留项完整维持原记录（hash/ts/size 都不动）**；上游移除项剔除；files = 旧记录减 clean 移除项再并本次写入（**先减后并**）。
    - `removal_set` 严格按记录 files 取范围；`try_adopt`/rescan 跳过重识别。
    - **终态清理**：卸载成功、或 clean 后上游全移除 → 清记录 + 清 manual_matched 标记。
    - **标记在而记录缺失/损坏：绝不静默回退常规流程**——报错 `err_matched_records_gone`（要求重新 match 或 remove --purge）。

## GitHub 网络层

- **本地凭据默认启用**：`GITHUB_TOKEN`（缺失/纯空白时回退 `GH_TOKEN`，去首尾空白、拒绝含换行或非 ASCII 的值）自动以 `Authorization: Bearer …` 附在 GitHub 主机（`api.github.com` / `github.com` / `raw.githubusercontent.com`）的请求上；匿名 60 次/小时 → 认证 5000 次/小时。非 GitHub 主机绝不附凭据；API 请求直接加头，下载/重定向/HEAD 走 `add_unredirected_header`，避免跳转时把 token 带给其它主机。
- API 带 **ETag 条件请求**（304 不消耗匿名配额、复用 latest.json 投影）+ gzip；超时常量集中在文件头部。ETag 复用条件：tag + 任一资产（压缩包或 loose_assets）。
- **无 release**：API/重定向 404 → `fetch_latest_release` 返回 `no_release=True`（不报错），check/install 降级源码树。
- **源码树**：`/repos/<slug>` 取默认分支（失败回退 main）→ `/git/trees/<branch>?recursive=1`（blob sha 即内容哈希；truncated 仅告警）；文件本体走 raw.githubusercontent.com（`download_bytes`，不走 API 配额）。
- **限流降级链**：API 403 → releases/latest 302 拿 tag → 常见命名 HEAD 探测资产名；`asset_pattern` 记住命中模式下次优先。
- **多仓库 check 并行**（ThreadPoolExecutor）：每仓库日志独立缓冲、按完成顺序整段输出；worker 内绝不直接 print（兼容 UI stdout 捕获）。

## 平台与路径

- Typora 主题目录：Windows `%APPDATA%\Typora\themes`；macOS `~/Library/Application Support/abnerworks.Typora/themes`；Linux `~/.config/Typora/themes`。
- 所有产物路径基于 `Path(__file__).parent`，与运行时 cwd 无关。
- 备份目录在主题目录同级：`themes-backup-<id>-<时间戳>[-uninstall]/`——**不要自动清理**。

## 已知坑

- GitHub 未配置 token 时匿名限流 60 次/小时，本机常 403——**被限流时条件请求同样 403**（304 只在配额窗口内生效），降级链接管，报告注明元数据来源。本地配置 `GITHUB_TOKEN`（或 `GH_TOKEN`）后默认走认证请求，不再匿名限流。
- 多压缩包未配 asset_re 时 pick_asset 直接报错（不猜）；只有「压缩包全部为不支持格式」才提示并继续降级。
- zip/tar 统一走 `ArchiveReader` 适配器（entries/read/test），新代码勿直接开 zipfile/tarfile；文本读取见 `read_bytes_text`（BOM → utf-8 → gbk）。
- 清单用「剥离单一顶层目录后的逻辑路径」；散文件/源码树组装的 package.zip 无顶层目录（top_name=None）。
- multipart 由 `_read_multipart` 手工解析（cgi 模块 3.13 已移除，勿引回）。**HTTP/1.1 keep-alive 下必须恰好读满 Content-Length**——被拒绝的请求（超限/缺 boundary/守门 403）也要先 `_drain_body` 排空，否则残留字节会被当作下一个请求，浏览器复用该连接的后续调用莫名失败（有回归测试）。
- `download_asset` 跳过下载的条件 = 同名同大小**且**侧车 meta.json 的 size/updated_at 未变；上游同字节数重传会强制重下。测试直接放缓存文件（无侧车）会被重下一次，属预期。
- UI 任务日志靠 `redirect_stdout` 捕获 print（JobManager._run），引擎必须用传入的 `log` 参数输出，勿自行 print 到别处。
- 控制台输出依赖 `sys.stdout.reconfigure(line_buffering=True, errors="replace")`，勿移除。
- `start-manager.bat` 必须**纯 ASCII + CRLF**（cmd 解析 UTF-8 批处理有字节偏移 bug）。smoke_test 已断言。
- `start-manager.command` 三坑：① 文件名纯 ASCII；② 需可执行位（本仓库 core.fileMode=false，改完 `git update-index --chmod=+x start-manager.command`）；③ LocalSend/AirDrop 接收的文件带 quarantine+provenance，Gatekeeper 拦截且 `xattr -c` 删不掉，需 `cat 文件 > 临时 && mv 回来` 重建 inode。验证双击路径用 `open start-manager.command`。
- UI 实测隔离真实主题目录：让服务进程 `APPDATA` 指向临时目录（进程内包装最可靠）；测试产生的运行数据直接删除即可（不入库）。
