# AGENTS.md — Typora Themes Manager 工作区

## 项目用途

通用 Typora 主题安装器：管理任意 GitHub 主题仓库（注册表 `repos.json`），流水线
「获取安装包 → 安全检查 → 基准清单比对 → 选择性安装 → 报告」。安装包按
**release 压缩包 → release 附件散文件 → 源码树** 自动降级，全部失败时可
**手动匹配**本地文件建立结构（约束 12/13）。

- 本地网页控制台：标准库 `http.server` + 原生 JS。**刻意零依赖，勿引入 pip 包**。
- **双语 zh-CN / en-US**（规范见约束 6）；公开仓库默认 **en-US**，中文系统经检测
  自动获得中文界面。
- git 用于版本管理与发布：远程 `origin` = github.com/ryanlew17/Typora-Themes-Manager。
- **运行数据不入库**：`repos/` 与 `repos.json` 均被 .gitignore 排除（各机注册表不同；
  删除后由控制台启动重新生成默认空注册表，只读命令零写入）。运行数据出问题直接
  删除即可；库内文件可 `git checkout -- <file>` 回滚。

## 文件说明

- `theme_manager.py` — 唯一后端源码：引擎 + CLI + 网页服务器 + 双语消息字典
  `MESSAGES`（键→带 `{占位符}` 模板，`t(key, **kw)` 取词，新增语言补一列）
- `ui.html` — 控制台前端（原生 JS，服务端只 serve 这一个文件）；内建 `I18N` + `t()`，
  静态文本用 `data-i18n` / `data-i18n-title` / `data-i18n-ph` 标注，页头按钮切换语言。
  **间距只用 8 / 12 / 16**（紧凑控件间距 / 段落间距 / 面板内边距与面板间距，见 `<style>`
  顶部注释）：面板（scanbar / security-warning / card / console）内边距统一 16，面板之间
  16；卡片内 head→chips→banner→actions 恒为 12（相邻块级外边距折叠，不要叠加）。
- `test_theme_manager.py` — unittest 单测，网络/主题目录/注册表全部 mock 到临时目录，
  可安全直跑：`python -m unittest test_theme_manager`
- `README.md` / `README.zh-CN.md` — 最终用户文档（英/中，内容对应，改动两边同步）
- `LICENSE` — MIT（发布打包必须随附）
- `tools/package_release.py` — Release 打包：白名单最小集生成三平台 zip 到 `dist/`；
  `.command` 内置 0755；AGENTS.md/repos/repos.json 等开发与运行数据不进包
- `tools/smoke_test_release.py` — 冒烟测试：沙盒解压模拟首次运行，断言结构/zip 元数据/
  CLI 冷启动（隔离 APPDATA/HOME）/启动脚本语法与编码；**发版前必跑**
- `dist/` — 打包产物（gitignore 排除）
- `start-manager.bat` / `start-manager.command` — 双击启动脚本：探测 Python 3.8+
  （先 py 启动器后 python，商店占位与低版本视为未安装），无环境时英文报错并打开
  python.org；**注释与输出全英文纯 ASCII**（编码坑见「已知坑」）
- `repos.json` — 仓库注册表（运行数据，不入库）：`settings.keep_zips` / `settings.lang` /
  `settings.scan_scope`（安全检查范围，`themes`(默认) | `all`）
  + `repos`（以 id 为键的有序字典，旧列表格式自动迁移）。每仓库配置 css_dir /
  theme_re / assets_dirs / bridge / min_themes / source（`release-archive` |
  `release-files` | `git-tree`）/ branch / manual_matched（特化流程标记，见约束 14）。
  `theme_re=null` 表示首次安装时自动推断并回写
- `repos/<id>/` — 每仓库运行数据（不入库）：
  - `zips/<tag>/` — 按版本归档，保留最新 N 个。release 压缩包原样存放，旁有
    `<name>.meta.json` 侧车（下载时的大小/updated_at，缓存复用判据）；tar 资产/
    散文件/源码树组装为统一安装包 `package.zip`；源码树版本目录名 = 树 sha 前 7 位
  - `manifest.json` — 基准清单（仅路径）
  - `installed.json` — 安装记录（卸载/清空据此回滚），`mode` = `merge`/`clean`/
    `adopted`/`matched`，`version` 可为 null=未知；matched 额外有 `tracked`
    {逻辑路径→{hash,ts[,size]}} 与 `tracked_meta`{kind,asset/anchor[,branch],matched_at}。
    **一律 `write_json_atomic` 原子落盘**
  - `latest.json` — 检查缓存：release 完整投影 + etag + asset_pattern + loose_assets
    + source_kind；git-tree 存 anchor/branch；失败只更新 error 不覆盖旧缓存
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
python tools/package_release.py --version vX.Y.Z [--platform all|windows|macos|linux]
python tools/smoke_test_release.py --version vX.Y.Z   # 发版前必跑
```

退出码：0 成功 / 1 下载或查询失败 / 2 安全检查不通过 / 3 安装失败 / 4 清单不一致 /
5 暂停等待确认（CSS 远程主机 / 其他文件不安全行为；未做任何改动）。

`list`/`check` 只读安全；完整 `install` 会改写本机主题目录，非必要别跑（单测已全 mock）。

## 关键设计约束（改动前必读）

1. **安全扫描口径：只读会落盘的文件**：
   - 扫描范围 = 安装集（`scan_scope_for` → `install_set_from_zip`）：只有这些条目会读内容、
     进入确认门。未安装条目只按名字计数（`stats.skipped`），**不读内容、不参与弹窗**——不替
     永不写入的资源向用户要同意。手动匹配的 staging 包本身就是待写文件组，`scope=None` 全扫。
     CRC 与 zip-slip 仍检查整包（结构问题，与装不装无关）。
   - 范围由 `settings.scan_scope` 决定（`themes` 默认 / `all` 整包），`run_install(scan_scope=)`
     可单次覆盖：CLI `--scan-scope`、UI 顶部两个按钮（`POST /api/settings` 持久化）。
     这两档就是全部选择——**不要再引入第三档**（远程字体与普通外联走同一个确认门）。
     非法值一律退回 `themes`，不阻断安装。
   - 报告里的「本次将安装 N 个」由安装集大小决定（调用方传入 `install_count`），
     **不能拿 `stats.scanned` 顶替**：后者是「读了内容的文件数」，全包扫描时包含根本
     不安装的文档/演示页，写在一起会把安装范围说错。
   - `WHITELIST_EXTS` = 脚本（`.sh`/`.command`/`.ps1`/`.bat`/`.cmd`/`.vbs`/`.py`/`.js` 等常见
     后缀）+ 可执行文件 + 文档/元数据（另 `WHITELIST_NAMES` 覆盖 `LICENSE` 等无扩展名文件）。
     **只按名字统计、在报告里列出提醒，不读内容、不扫描**——本工具从不解压、不安装、不执行
     它们，脚本内容再危险也影响不到本机。
   - 安装集里的 `.css` 与 `.svg`（文本型资源）走「外联」检测：`css_remote_hosts` /
     `markup_remote_hosts` 提取会被 Typora 请求的主机，写入 `stats.remote_hosts`，涉及文件记
     `stats.remote_files`。**远程字体（`@font-face` 指向远端）同属这类外联**，只要字体 CSS
     在安装集内就必须过确认门。
   - 安装集里的 `ASSET_EXTS` = 字体/图片/音视频资源，只计数（`.svg` 例外，见上，它计入资源
     同时查外链）。
     **真正可写入主题目录的只有 `ASSET_INSTALL_EXTS` = `ASSET_EXTS` ∪ {`.css`, `.svg`}**：
     `install_set_from_zip` 里 assets_dirs 的 fnmatch 会跨目录覆盖到脚本/文档，必须按类型
     再过滤（白名单类型躺在资源目录里也绝不落盘）；`write_install_set` 有同口径的第二道
     防线（越界直接报 `err_asset_type`）。
   - 安装集里的其余文本（当前安装集只收 CSS/资源，实际不会出现）按 `UNSAFE_RULES`
     （联网 / curl-wget / 下载指令 / 裸 IP）判定，命中为 **CONFIRM** 级。
     `UNSAFE_BENIGN_URI_RE` 先剔除 `xmlns` 命名空间类 URI（否则每个 SVG 都会误报），
     同一行只记一条；二进制与超过 `UNSAFE_SCAN_MAX_BYTES` 的文件只计数不读内容
     （带 BOM 的 UTF-16/32 文本不算二进制：`_looks_binary` 先认 BOM 再判 NUL，
     `read_bytes_text` 按 BOM 解码——否则整包扫描时这类演示页/脚本会绕过行为检查）。
   - **两类风险共用同一个确认门**（约束 11）：外联 → `--allow-remote-host`，
     行为 → `--allow-unsafe`，同时存在也只暂停一次、只弹一个窗。
   - 报告与弹窗里的文件一律是**逻辑路径**（剥离单一顶层目录，与基准清单/安装记录同
     口径）。`security_scan(top_name=...)` 由调用方显式传入：release 包传
     `pkg["top_name"]`，loose/git-tree 与 matched 的 staging 包（已按逻辑路径组装）
     传 `None`。函数内部不做自动判定——对子集包（例如 staging 里恰好只有 `docs/*`）
     自动判定会把真实子目录当成顶层目录剥掉。`scope` 同理显式传入：常规安装传
     `scan_scope_for(cfg, pkg["files"])`（结构未推断时用临时配置推断，失败退回整包扫描），
     matched 的 staging 包传 `None`（包内就是待写文件）。
   - 只有 CRC 损坏与 zip-slip 路径穿越是 BLOCK（退出码 2），**不能靠任何确认跳过**。
2. **清单比对是防投毒核心**：安装包逻辑清单（剥离顶层目录后）与 `manifest.json`
   不一致 → 取消安装、报告差异、退出码 4，**绝不自动接受**；只有显式
   `--update-manifest`（UI 清单差异弹窗的「接受新清单」）才重建。基准口径恒等于
   最终安装包 zip 的逻辑清单：压缩包=全部条目、散文件=全部附件名、源码树=安装集。
3. **选择性安装**：只写主题 CSS（→ 主题目录根）+ assets_dirs 资源（限 `ASSET_INSTALL_EXTS`）
   + 可选桥接（仅 `cfg["bridge"]` 显式配置的那种）；README/脚本/演示页等一律不写入
   （多仓库共存互不污染）。
   **其余 `*.user.css` 不写入**：它们覆盖 Typora 内置主题，写进去却不在清理范围里
   （`_safe_rels` 同口径排除）就会留下残留，让「卸载后恢复默认外观」不成立。同一条目
   同时命中 `css_dir` 与 `assets_dirs` 时只按主题 CSS 写一次，否则主题目录里会出现
   `x.css` 与 `sub/x.css` 两份副本、卸载只清得掉登记的那份。
   `assets_dirs` 支持 fnmatch 通配（`*fonts*` 同时覆盖 `custom-fonts/` 与 `visonic-fonts/`，
   `*` 跨目录），但**通配条目不参与目录扫描**（`_literal_assets`）：接管/清理只按字面目录名
   与 installed.json 记录取范围，否则宽模式会把别的仓库/用户的字体目录算成本仓库占用。
4. **installed.json 驱动卸载/清空重装**：常规仓库移除范围 = 记录文件 ∪ 根目录
   theme_re 匹配 ∪ assets_dirs ∪ 本仓库桥接（归属按 import 文件名判定）；matched
   仓库严格按记录（约束 14）。全部约束在主题目录内，先备份后移除，**绝不动**
   其他仓库/用户主题。
   **`*.user.css` 不是主题**（`is_bridge_name`）：`github.user.css` 这类文件是 Typora
   内置主题的覆盖层，不进主题菜单，属仓库私有安装约定——不计数、不安装、不接管、
   不写记录、不清理，除非 `cfg["bridge"]["file"]` 显式指向它（那种桥接由本工具生成与管理）。
   **主题数基线（`min_themes`）只认安装集**：接管时取基准清单里的主题数，清单缺失就留空
   等首次安装按安装集回填；安装后校验「本次安装集里就位的主题数」，目录里的其他 `*.css`
   一概不算。旧基线若大于安装集（历史版本把桥接算进去了），安装时收敛并记日志。
5. **报告在所有失败路径也要写出**（含 UI 任务），固定名 `repos/<id>/install-report.md`
   （save 时清理历史命名变体）。
6. **消息层 i18n**：所有用户可见文本（CLI/日志/报告/HTTP 应答/result.message/前端）
   一律走字典——后端 `MESSAGES`+`t()`、前端 `I18N`+`t()`，**新增文案必须同时补
   zh/en 两列，禁止硬编码**（连标点分隔符也走字典，如 `state_join`）。语言优先级：
   CLI `--lang`（预扫描，先于 `--help` 生效）/ `TTM_LANG` > `settings.lang` >
   系统检测（Windows GetUserDefaultUILanguage：0x09=英/0x04=中；Unix LANG/LC_ALL）
   > 默认 en-US。UI 切换：localStorage + `POST /api/lang`（过 `_guard_mutation`）
   同步服务端 `CURRENT_LANG`。**运行时文件名与 JSON 存储值一律英文/语言无关**，
   只有内容随语言。代码注释保持中文。
7. **UI 安全**：只绑定 127.0.0.1；变更类请求必须带 `X-Local-Tool: 1` 头且 Host 匹配
   （防跨站驱动本地接口），改动鉴权需保持等强度。拒绝请求前必须排空请求体
   （`_drain_body`，见「已知坑」）。
8. **任务结果单次处理**：JobManager 单调递增 `seq`，前端 pollJob 按 seq 门控——
   日志只在有新增时写、结果每任务只处理一次；破坏该语义会导致结果被反复提示。
   结果横幅存 `banners` 映射，`render()` 重建卡片后据此恢复。
9. **识别既有安装只登记不写入**（`present_footprint` → `try_adopt`；入口：`add`
   本地检索、`rescan`）：仅扫描主题目录并（重）写 installed.json（+缺失时的基准），
   不改动主题目录、不做安检。结构推断优先本地线索（manifest → zips 最新归档 →
   旧 installed.json），皆无才联网 `infer_structure_online`（与安装同序）。版本号
   只按路径齐整度推断，不吻合则 null。matched 仓库跳过重识别（约束 14）。
10. **repos.json 并发写保护**：所有「load → 修改 → save」整体持 `CONFIG_LOCK`
    （单仓库回写用 `update_repo_cfg`，全局设置用 `update_settings`，恢复默认
    `reset_config` 全程持锁），否则并行任务与 UI 增删互相丢更新。落盘走
    `_write_config_atomic`；`ensure_default_config` 刻意不取锁（冷启动无并发写者）。
    **读要容错、坏能恢复**：`load_config` 对非对象根报错，对 `settings` 非对象 /
    `scan_scope` 非法值做规范化（不因手改错一个字段就罢工）；`reset_config(mode)` 先把
    现有文件（损坏也照样）备份成 `repos.json.bak-<时间戳>`，`mode=settings` 在配置可解析
    时只重置 `settings` 并保留仓库注册（`settings.lang` 也保留——界面偏好不属于重置范围，
    丢了会让用户觉得语言设置莫名复原），否则退化为整份默认——返回值里的 `mode` 是**实际
    生效**的那种，UI/CLI 文案据此区分「注册保留」与「需重新添加」。
11. **统一安全确认门（`security_pause`，一次暂停=一个弹窗）**：只处理**参与检查的文件**
    的两类风险（默认安装集；`scan_scope=all` 时含未安装文件，见约束 1）——
    - **外联**：`css_remote_hosts` 词法扫描 CSS（字符串/注释感知，原文与反转义各一遍防
      `\75rl` 混淆；字符串内同形文本不算引用），`markup_remote_hosts` 扫 `.svg` 里的
      绝对 / 协议相对 URL（先剔除 xmlns），主机经 `normalize_host` 归一化（小写/去尾点/IDNA）。
      远程字体 CSS 也在其中：它在安装集里就会列主机、走同一个门。
    - **行为**：其他文本命中 `UNSAFE_RULES` 的 CONFIRM 项（默认范围下安装集不含这类
      文件，实践中不出现；整包扫描会读到演示页/脚本，命中即 kind=unsafe）。
    `pending_risks()` 只把「未同意的主机 / 未确认的行为项」算作待确认风险；任一非空即
    **任何写入之前暂停**，退出码 **5**（区别于安检不通过的 2）。`security_pause` 写
    `confirmation_kind`（`remote` / `unsafe` / `both`）+ `remote_hosts`（全部主机，供核对）
    + `remote_pending`（其中未同意的，**前端据此判定类型与授予范围**）+ `remote_files`
    + `unsafe_files`/`unsafe_file_count`/`unsafe_hit_count`/`unsafe_details`（明细封顶
    `UNSAFE_MODAL_MAX`=30 条，超出由前端提示看报告）。前端按 kind 切换标题、说明与两个
    按钮的文案（「同意这些外联并继续安装/升级」「安全安装/升级」「同意外联并安全安装/
    升级」+ 统一的「取消安装/升级」）。
    **前端不得用 `remote_hosts` 非空来判断类别**：它包含此前已同意的主机，会把
    「仅剩行为风险」误判成外联确认，并顺带授予用户没看到的同意。
    同意参数经 `result["install_options"]` 带回前端：主机走 `--allow-remote-host`（同意
    仅覆盖 `remote_pending`，上游新增主机必须重新确认），行为走 `--allow-unsafe`
    （一次性：包内命中快照，与主机逐次确认的口径不同，属有意不对称）。
    **字段不做兼容别名**：确认门只有 `security_confirmation_required` +
    `confirmation_kind` 一套字段，重命名时前端/测试/文档一并改。后端、前端与测试
    同仓维护、可同步修改，在引入外部调用方之前不保留过渡层；一旦出现仓库外的
    消费方（脚本、插件等），再按需补兼容策略。
    **两类风险必须一次呈现**：拆成两道门会产生连续弹窗，破坏「一次暂停=一个弹窗」；
    常规与 matched 特化流程同门同语义。
12. **安装包来源链**（`acquire_package`；rescan 推断 `infer_structure_online` 同序）：
    ① release 压缩包（zip 优先其次 tar 系，`ARCHIVE_EXTS`；7z/rar 及**裸 .gz/.bz2/.xz
    单文件压缩件**在 `UNSUPPORTED_ARCHIVE_EXTS`，提示后跳过、绝不当散文件安装；
    `unsupported_archive_assets` 先排除受支持扩展名，防 `.tar.gz` 被 `.gz` 误伤）
    → ② release 附件散文件（`loose_release_assets`，扁平资产名即逻辑路径，非安装集
    文件由选择性安装自然排除）→ ③ 源码树（`fetch_git_tree` + raw 逐文件下载，只取
    安装集）。②③与 tar 资产均重组为本地 `package.zip`（`build_staging_zip`），此后
    与压缩包**完全同流水线**。**多压缩包需 asset_re 的错误原样抛出不静默降级**。
    git-tree 首装结构推断在确认门前只做临时计算（`pkg["inferred"]`），门后才随
    source/branch 落盘；版本标识 = 树 sha 前 7 位，比较走 `_check_git_tree` 专用
    分支（`version_key` 对非语义化字符串返回 (0,)，不经 tag 比较）。
13. **手动匹配（`run_match`）**：CLI `match ID FILE...` / UI multipart 上传
    （`_read_multipart`，文件名只取 basename，CLI 与 UI 同受 `MAX_UPLOAD_BYTES`=64MB
    总量上限，CLI 读文件失败友好报错）。上传文件算 sha256 + git blob sha，候选
    **覆盖全部 release（新→旧，`fetch_all_releases` 单页 100；每 release 内压缩包→
    散文件）与源码树**（`iter_match_inventories` 惰性生成，命中即停、未消费候选零
    下载；枚举失败退回单最新+重定向降级）。与安装优先级**刻意不同**：匹配是兜底
    恢复，本地文件可能来自任一历史版本。首个「有匹配且能建立结构（含 CSS）」的
    候选胜出；只登记不写主题目录，按需推断结构、补建基准（口径与安装一致），收尾
    prune 历史归档。哈希口径：下载类=sha256、源码树=git blob sha，**勿混用**。
    **重复匹配防范围收缩**：旧登记中未重新匹配、但与胜出候选同 kind 且仍在其清单
    里的路径**原记录原样并入**（结构按「匹配+并入」全集推断）；来源不同或上游已无
    的旧记录被替换并日志明示（`match_carry_log`/`match_replace_log`）。
    **check 校验 tracked**：git-tree 逐文件比对树 blob sha；release 类先比资产元数据
    （大小/updated_at），有变才下载做哈希比对（仅 cur==tag 时执行，历史命中由 tag
    比对直接报新版本）——**始终比记录 vs 仓库侧，绝不读本地主题文件**（用户可能
    自定义过，明确设计决定）。**matched 更新不自动纳入上游新增**，需要时重新 match。
14. **matched 特化流程**（`manual_matched` 标记驱动，`run_install` 路由到
    `run_matched_update`）：一切基于 tracked 记录——**不重新解析结构、不做清单比对、
    不按 theme_re/assets_dirs 模式重推占用范围**（推断模式可能极宽，如单 CSS 无
    连字符时 `^[^/]+\.css$`，按模式清会误伤他仓库主题）。三方可比「记录哈希 /
    仓库侧当前哈希（`fetch_matched_state`，元数据未变免下载）/ 本地哈希
    （`_tracked_file_hash`，**仅用于写入前的自定义保护判断**，run_check 绝不用）」：
    - merge：上游有变且本地未自定义→更新；已自定义→保留不动；本地缺失→恢复；
      上游移除→报告并保留本地。
    - clean：记录范围全部先备份移除，再一律按上游内容重写（**含上游未变化的文件，
      不能只清不装**）；上游已无对应内容时移除后即结束；桥接同常规安装重新生成。
    - 待写文件组 staging 包走完整安检与统一确认门（一次暂停覆盖外联 + 行为，
      退出码语义同常规）。
    - 成功后刷新 tracked：写入项记新哈希；**本地已自定义的保留项完整维持原记录
      （hash/ts/size 都不动）**——只刷元数据会让 check 免下载快路径误判一致；上游
      移除项剔除；files = 旧记录减 clean 移除项再并本次写入（**先减后并**）。
    - `removal_set` 严格按记录 files 取范围；`try_adopt`/rescan 跳过重识别（防按
      模式重写抹掉 tracked；记录文件缺本地时提示可安装恢复）。
    - **终态清理**：卸载成功、或 clean 后上游全移除 → 清记录 + 清 manual_matched
      标记，仓库回到常规流程。
    - **标记在而记录缺失/损坏：绝不静默回退常规流程**——run_install/removal_set
      报错 `err_matched_records_gone`（要求重新 match 或 remove --purge），防宽
      模式清空波及他仓库主题。installed.json 一律 `write_json_atomic`（半截 JSON
      会让 matched 记录静默失效）。

## GitHub 网络层

- API 带 **ETag 条件请求**（304 不消耗匿名配额、复用 latest.json 投影）+ gzip；
  超时常量集中在文件头部。ETag 复用条件：tag + 任一资产（压缩包或 loose_assets）。
- **无 release**：API/重定向 404 → `fetch_latest_release` 返回 `no_release=True`
  （不报错），check/install 降级源码树。
- **源码树**：`/repos/<slug>` 取默认分支（失败回退 main）→ `/git/trees/<branch>?recursive=1`
  （blob sha 即内容哈希；truncated 仅告警）；文件本体走 raw.githubusercontent.com
  （`download_bytes`，不走 API 配额）。
- **限流降级链**：API 403 → releases/latest 302 拿 tag → 常见命名 HEAD 探测资产名；
  `asset_pattern` 记住命中模式下次优先。
- **多仓库 check 并行**（ThreadPoolExecutor）：每仓库日志独立缓冲、按完成顺序整段
  输出；worker 内绝不直接 print（兼容 UI stdout 捕获）。

## 平台与路径

- Typora 主题目录：Windows `%APPDATA%\Typora\themes`；macOS
  `~/Library/Application Support/abnerworks.Typora/themes`；Linux `~/.config/Typora/themes`。
- 所有产物路径基于 `Path(__file__).parent`，与运行时 cwd 无关。
- 备份目录在主题目录同级：`themes-backup-<id>-<时间戳>[-uninstall]/`——**不要自动清理**。

## 已知坑

- GitHub 匿名限流 60 次/小时，本机常 403——**被限流时条件请求同样 403**（304 只在
  配额窗口内生效），降级链接管，报告注明元数据来源。
- 多压缩包未配 asset_re 时 pick_asset 直接报错（不猜）；只有「压缩包全部为不支持
  格式」才提示并继续降级。
- zip/tar 统一走 `ArchiveReader` 适配器（entries/read/test），新代码勿直接开
  zipfile/tarfile；文本读取 utf-8→gbk 回退链（`read_text`）。
- 清单用「剥离单一顶层目录后的逻辑路径」；散文件/源码树组装的 package.zip 无顶层
  目录（top_name=None）。
- multipart 由 `_read_multipart` 手工解析（cgi 模块 3.13 已移除，勿引回）。
  **HTTP/1.1 keep-alive 下必须恰好读满 Content-Length**——被拒绝的请求（超限/缺
  boundary/守门 403）也要先 `_drain_body` 排空，否则残留字节被当作下一个请求解析，
  浏览器复用该连接的后续调用莫名失败（有真实回环连接的回归测试）。
- `download_asset` 跳过下载的条件 = 同名同大小**且**侧车 meta.json 的 size/updated_at
  未变；上游同字节数重传会强制重下。测试直接放缓存文件（无侧车）会被重下一次，属预期。
- UI 任务日志靠 `redirect_stdout` 捕获 print（JobManager._run），引擎必须用传入的
  `log` 参数输出，勿自行 print 到别处。
- 控制台输出依赖 `sys.stdout.reconfigure(line_buffering=True, errors="replace")`，勿移除。
- `start-manager.bat` 必须**纯 ASCII + CRLF**（cmd 解析 UTF-8 批处理有字节偏移 bug，
  中文行会被拆碎当命令执行；全英文后任意代码页等价安全）。smoke_test 已断言。
- `start-manager.command` 三坑：① 文件名纯 ASCII（Finder→Terminal 非 ASCII 转码
  错误报「文件不存在」）；② 需可执行位（本仓库 core.fileMode=false，改完
  `git update-index --chmod=+x start-manager.command` 记录 100755）；③ LocalSend/AirDrop
  接收的文件带 quarantine+provenance，Gatekeeper 拦截且 `xattr -c` 删不掉 provenance，
  需 `cat 文件 > 临时 && mv 回来` 重建 inode。脚本内已 export PYTHONIOENCODING 兜底；
  验证双击路径用 `open start-manager.command`。
- UI 实测隔离真实主题目录：让服务进程 `APPDATA` 指向临时目录（进程内包装最可靠，
  环境变量可能被后台运行器剥离）；测试产生的运行数据直接删除即可（不入库）。
