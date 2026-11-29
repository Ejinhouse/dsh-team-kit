# DSH 团队大礼包 V1.5.3 · README

> 这是一份「拿到就能干活」的说明：装什么、怎么装、装完怎么用、坏了怎么退。
> 适用对象：公司内部同事（Windows + DSH 桌面版）。

---

## 0 这是什么

一份给 DSH（DeepSeek Harness）的**离线装机包**：

- **16 个自研插件**：文档转换、代码导航、搜索、记忆、皮肤、演示引擎等
- **11 个技能**：Word/PPT/卡片/流程图/知识库/会议纪要等具体干活的流程
- **1 套工作区骨架**：`AGENTS.md` + 目录结构 + 两个小脚本（建会话、收工体检）
- **19 个市场插件清单**：钉死版本，按需从 npm 装（不随包转发）；第 10 节给了 8 个推荐 + 一条命令

装完之后，DSH 才从「一个能聊天的壳」变成「能干公司活的工具」。

### 它不是什么

- 不是 DSH 安装包 —— 先装 DSH 桌面版，这个包只装插件/技能
- 不是对外发布版 —— 内部使用，公司品牌保留、个人资料已脱敏
- 不是市场插件合集 —— 市场插件只给清单和版本号，从 npm 装，避免二次转发带来的许可证与更新问题

---

## 1 包含什么

| 类别 | 数量 | 说明 |
|---|---|---|
| 自研插件 | 16 | 见第 8 节，全部 `.tgz`，离线可装 |
| 技能 | 11 | 见第 9 节，打包在 `skills.zip`，解压到 `~\.dsh\skills\` |
| 工作区骨架 | 1 套 | 见第 5 节 |
| 市场插件清单 | 19 | `catalog.json` 里按 `包名@版本` 钉死，默认不装 |
| 安装器 | 1 个 | `setup.mjs`，读清单、装依赖、解压技能、逐项校验 |

包体约 **3.4 MB**（压缩后），解压后约 6 MB。

---

## 2 装前准备（2 件事）

1. **装好 DSH 桌面版并启动过一次**
   启动一次是为了生成 profile（`%USERPROFILE%\.dsh\profiles\desktop\`）。没有 profile，安装器会直接报「profile 不存在」。
2. **能上网**
   装插件要拉 npm 依赖。公司网络如果不能直连 npm，先配好镜像再装。

> 不需要预装 Node.js：安装器会用 DSH 自带的 node 与 pnpm。
> 不需要自己创建工作区：安装器固定生成在 `D:\DSH-workspace`（要求本机有 D: 盘且可写）。

---

## 3 安装（唯一方式：一条消息）

把下面这段**整段粘给你的 DSH**，它会自己下载、安装、校验，并报结果：

```text
帮我装 DSH 团队包。请运行下面这条命令，把完整输出发我：

irm https://github.com/Ejinhouse/dsh-team-kit/releases/latest/download/install.ps1 | iex

如果报「无法加载文件……未数字签名」，先执行：
Set-ExecutionPolicy -Scope Process Bypass -Force
再重试上面那条。

装完把「完成：16/16 通过」那几行发我；有失败项就把失败项和报错原文发我。
```

它会自动完成：找 DSH 自带 node → 下载清单与安装器 → 装 16 个插件 → 解压 11 个技能 → 在 **`D:\DSH-workspace`** 生成工作区 → 逐项校验。

要点：

- 工作区路径**固定**为 `D:\DSH-workspace`，不占 C 盘、不跟用户目录走；安装器不再提供改路径的参数。
- 写 `~\.dsh` 属于工作区外，DSH 会弹**一次**提权确认，点允许即可。
- 装完看到 `[ok] install finished.`（安装器外壳是英文，明细与校验行是中文），**完全退出 DSH 再启动**（托盘右键 → 退出，不是关窗口），插件才会加载。
- 网络瞬断不影响：每个下载（安装器本体、清单、安装引擎、每个插件包、技能包、工作区包）都带 **3 次重试**，退避 2–6 秒。若最终还是失败，**重跑同一条命令即可**——安装是幂等的，重跑只覆盖安装，不会产生重复条目。公网真机实测：一次成功安装约 **2.5 分钟**（156 秒）。

### 装的时候发生了什么

1. 读 `catalog.json`，把 16 个插件的下载地址（HTTPS）写进目标 profile 的 `package.json`
2. 备份原清单为 `package.json.bak-kit-<时间>`
3. `pnpm install` 安装依赖
4. 下载 `skills.zip`，解压到 `~\.dsh\skills\`
5. 下载 `workspace.zip`，在 `D:\DSH-workspace` 生成工作区骨架
6. 逐项校验每个插件的入口、patch、客户端文件，打印 `✓/✗`

退出码 0 = 全通过；1 = 有失败项，按第 6 节处理。

> 只想装市场插件（第 10 节 8 个推荐）时，把上面的命令换成 `install.ps1 -Market` 的写法即可，见第 10 节。

---

## 4 装完验证（4 步）

| # | 检查 | 期望 |
|---|---|---|
| 1 | 安装器输出 | `完成：16/16 通过` |
| 2 | 完全退出 DSH 再启动 | 左侧栏/设置里能看到新面板（如「快捷入口」「记忆账本」「工作站」） |
| 3 | 技能面板 | 能看到 11 个技能（Word 生成、演示、知识卡片等） |
| 4 | 随便试一个 | 让 DSH「用 ejin-word-generator 生成一份测试 docx」，能出文件即通 |

任何一步不对，截图 + 报错原文发群里。

---

## 5 工作区骨架怎么用

安装器固定生成在 **`D:\DSH-workspace`**（不含同步盘、不含多机配置）：

```
D:\DSH-workspace\
  AGENTS.md          DSH 每次请求自动注入的约定（根目录纪律、会话目录、收工动作）
  10-sessions\       每次会话一个目录：out\（交付）、work\（过程）、NOTES.md
  20-plugins\        自研插件源码（可选，暂时留空）
  30-archive\        归档：历史包、一次性产物
  40-tools\
    new-session.cmd  .\40-tools\new-session.cmd "主题" → 自动建会话目录
    dir-guard.cmd    收工体检：单目录 ≥1000 文件会报警
  50-knowledge\      MEMORY.md（团队约定）/ OPEN-ITEMS.md（待办台账）/ KB\（知识库）
```

三个日常动作：

1. **开工**：在 `D:\DSH-workspace` 里跑 `.\40-tools\new-session.cmd "本周报价核对"` → 得到带 `out\`/`work\`/`NOTES.md` 的会话目录
2. **干活**：交付物放 `out\`，脚本和中间稿放 `work\`
3. **收工**：更新 `NOTES.md`，跑 `.\40-tools\dir-guard.cmd`，把跨会话待办记进 `50-knowledge\OPEN-ITEMS.md`

> 装完记得把 DSH 的**工作目录**指向 `D:\DSH-workspace`（打开 DSH 时选这个目录）。
> 为什么必须带骨架：11 个技能里有 10 个默认这套目录结构，不带的话技能会往不存在的位置写文件。

---

## 6 常见问题

**Q1 提示「profile 不存在」**
先启动一次 DSH 再装。或显式指定：`--profile "C:\Users\<你>\.dsh\profiles\desktop"`。

**Q2 装完菜单里没有新插件**
99% 是没完全退出。托盘图标右键 → 退出，再启动。只关窗口不算。

**Q3 安装器报 pnpm install 失败**
先看是不是网络：把 npm 镜像配到公司源，或重跑一次。仍失败把完整报错发群里。

**Q4 中文用户名/路径带空格**
安装器全程用引号包裹路径，正常支持；如果自定义命令，记得给路径加引号。

**Q5 要装市场插件**
见第 10 节：`-Market` 一次装 8 个推荐，`-WithMarket -Only <包名>` 装单个。版本在 `catalog.json` 里钉死，升级要改清单重跑，不会自动漂。

**Q6 技能装完不生效**
技能目录是 `~\.dsh\skills\<name>\SKILL.md`。确认解压后顶层就是技能名（不是多一层文件夹），然后重启 DSH。

**Q7 装坏了想退**
见第 7 节。

**Q8 能不能只装一部分**
日常不需要：团队统一全装，环境才一致。确有需要由维护者执行 `setup.mjs --only <id>`（内部用法，不在群里发）。

**Q9 卡在下载 / 报「无法连接到远程服务器」**
国内到 GitHub 会瞬断（实测出现过连续失败 5 次、十几分钟后自行恢复），这是网络现象不是安装器坏了。安装器已内置 3 次重试；仍失败就**重跑同一条命令**——安装是幂等的，重跑只覆盖、不重复，也不会破坏已装好的部分。

---

## 7 升级 / 回滚 / 卸载

**升级**：拿到新包后重跑同一句安装命令即可。安装器会覆盖清单并重新安装，旧清单自动备份。

**回滚**：

```powershell
$P = "$env:USERPROFILE\.dsh\profiles\desktop"
Copy-Item "$P\package.json.bak-kit-<时间>" "$P\package.json" -Force
Remove-Item "$P\node_modules\@local" -Recurse -Force
# 完全退出 DSH 再启动
```

**卸载单个插件**：从 `package.json` 的 `dependencies` 和 `dsh.profile.bundles` 里删掉它，重跑 `pnpm install`，重启。

**卸载技能**：删 `~\.dsh\skills\<name>\` 目录，重启。

---

## 8 16 个插件是干什么的

| 插件 | 一句话 |
|---|---|
| doc2md | Office/PDF/HTML 本地转 Markdown，中文标题层级、表格、图片都处理 |
| md-export | Markdown 导出 Word / PDF / HTML / 长图 |
| code-nav | 代码结构索引与跳转（符号、引用、调用） |
| graph-studio | 架构图/关系图编辑与导出 |
| memory-ledger | 长期记忆账本：状态机 + 冲突裁定 + 分层注入 |
| super-search | 多源搜索（网页 / 学术 / 代码 / 资讯）聚合 |
| local-files | 本地文件浏览、预览、批量处理 |
| station | 工作站面板：改动留痕、时间线、体检 |
| skill-manager | 技能安装/启停/体检 |
| quick-access | 常用入口聚合（项目、目录、网址） |
| skin-shenlan | 深蓝主题皮肤 |
| plugin-hub | 插件清单与跨机基线核对 |
| desktop-apps | 桌面应用壳与安装包管理 |
| lark | 飞书只读工具（文档、日历、会议纪要） |
| brand-mark | 品牌标识/水印组件 |
| ejin-cdw | 演示与讲稿引擎（16:9 deck + 语音合成） |

---

## 9 11 个技能是干什么的

| 技能 | 一句话 |
|---|---|
| ejin-word-generator | 套公司 Word 模版出正式文档（含公式、图表、版式自检） |
| ejin-deck | 生成 16:9 HTML 交互演示（课件、汇报、路演） |
| knowledge-card | 知识卡片/长图（公众号插图、封面、信息图） |
| flowchart | 中文流程图/泳道图/状态机（Excalidraw 可编辑） |
| data-clean | 表格清洗核对：去重、补缺、异常值、多表比对 |
| kb-ingest | 资料按规则入库知识库（PDF/Office/网页/扫描件） |
| meeting-to-action | 会议纪要/妙记 → 决议、行动项、风险、待确认 |
| session-handoff | 跨设备搬 DSH 工作会话（换机继续干） |
| dsh-plugin-dev | 写/改 DSH 插件（宿主、客户端、热重载、自测） |
| ejin-plugin-standard | 插件七维标准 × 三档验收（T0/T1/T2） |
| ejin-prompt-forge | 提示词诊断、改写、自检 |

---

## 10 建议安装的市场插件（选装）

市场插件 = 别人发布在 npm 上、经 DSH 插件市场收录的插件。本包**不转发**它们（许可证、更新、安全责任都在上游），只给「包名 + 版本 + 一条命令」，让你从 npm 直接装。

下面 8 个是装上就有明显感知的；后 11 个按需。

### 10.1 八个推荐（一次装齐）

```powershell
& ([scriptblock]::Create((irm https://github.com/Ejinhouse/dsh-team-kit/releases/latest/download/install.ps1))) -Market
```

`-Market` 只装这 8 个市场插件，**不动**自研插件、技能和工作区；装完同样要完全退出 DSH 再启动。

| 包名 | 干什么 | 为什么推荐 |
|---|---|---|
| `@liustack/modlens` | 看图：让纯文本模型读图片、截图、图表 | 有截图/扫描件/PPT 截图的活，没它只能干瞪眼 |
| `billion-context` | 上下文压缩：100K 上下文够用，token 省约 5 倍，月级长会话 | 长任务不炸上下文，省钱也省重开 |
| `@zcong/dsh-excalidraw-plugin` | Excalidraw 画布：自然语言出图、侧栏编辑、PNG/SVG 导出 | 流程图技能（`flowchart`）依赖它 |
| `dsh-univer-office` | Office 全家桶：docx/xlsx/pptx 内联预览、编辑、会话末审阅 | 不装 Office 也能看/改表格文档 |
| `dsh-better-sidebar` | 增强侧栏：文件树/编辑器/改动/任务/侧聊合一 | 用久了回不去的基础设施 |
| `@anysearch/anysearch-dsh` | 搜索增强：网页搜索与抓取 provider + 垂直检索 | 查资料、查标准、查竞品都靠它 |
| `dsh-ego-browser` | 浏览器自动化：34 个 `ego_*` 工具，右侧栏实时观察窗 | 登录态网页操作（报表、后台）必需 |
| `@nanmicoder/dsh-agent-teams` | 多智能体团队：captain/成员/任务依赖/消息 | 大活拆给多个 Agent 并行干 |

版本以 `catalog.json` 为准（当前钉的是 2026-11 的版本）；想升级就改清单里的版本号重跑。

### 10.2 只装其中某一个

```powershell
# 例：只装看图插件（其余不动）
& ([scriptblock]::Create((irm https://github.com/Ejinhouse/dsh-team-kit/releases/latest/download/install.ps1))) -WithMarket -Only "@liustack/modlens" -SkipSkills -NoWorkspace

# 装多个用逗号分隔
& ([scriptblock]::Create((irm https://github.com/Ejinhouse/dsh-team-kit/releases/latest/download/install.ps1))) -WithMarket -Only "@liustack/modlens,billion-context" -SkipSkills -NoWorkspace
```

`-Only` 的值就是上表的「包名」，多个用英文逗号分隔。

### 10.3 已解压本地包时（不联网跑安装器）

```powershell
$NODE = Join-Path $env:USERPROFILE '.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe'
& $NODE .\setup.mjs --catalog .\catalog.json --base . --with-market --only "@liustack/modlens" --skip-skills
```

### 10.4 其余 11 个（按需）

| 包名 | 干什么 |
|---|---|
| `dsh-remotion` | React 视频工作台：Studio 预览、本地 MP4 导出 |
| `dsh-context` | 上下文洞察：看上下文由什么组成、怎么变化 |
| `dsh-anatomy` | DSH 分层架构与实时调用流视图 |
| `@tt-a1i/archify-dsh` | Archify 架构图/流程图技能包（skill-only） |
| `ds-harness-remote` | P2P 加密远程接入：网页/手机连本机 DSH |
| `dsh-brief-sidebar` | 会话简报：待办、产物清单、引用面板（依赖 better-sidebar） |
| `@huanlin/dsh-plugin-better-sidebar-plugin-office` | 给 better-sidebar 加 Office 预览（依赖 better-sidebar） |
| `@wxg-prc-cpg/browser-skill-dsh-plugin` | BrowserSkill：`bsk_*` 浏览器自动化工具 |
| `@xmanrui/dsh-im` | IM 接入：微信/飞书/企微/钉钉/Telegram/Slack 等 |
| `agentero-dsh` | 论文库：连接 Agentero，检索与导入论文 |
| `dsh-connect-workbuddy` | 把本机 WorkBuddy 模型接进 DSH（积分倍率/多账号/签到） |

装法同上，把 `-Only` 换成对应包名即可；想全部装齐用 `-WithMarket`（不带 `-Only`）。

> 注意：`-Only` 会**只装指定项**，所以装市场插件时要配 `-SkipSkills -NoWorkspace`，否则它也会尝试装技能包（技能包是另一个 id）。

---

## 11 维护者：怎么重新打包 / 发布

```powershell
# 1) 打包（在包目录内，node 用 DSH 自带的）
$NODE = "$env:USERPROFILE\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe"

# 2) 发布到 GitHub Release（仓库已确认为 Ejinhouse/dsh-team-kit）
gh release create v1.5.3 --repo Ejinhouse/dsh-team-kit --title "DSH 团队大礼包 V1.5.3" `
  --notes "16 插件 + 11 技能 + 工作区（固定 D:\DSH-workspace）+ 8 个推荐市场插件" catalog.json setup.mjs install.ps1 skills.zip *.tgz workspace.zip

# 3) 确认 catalog.json 的 base 指向
#    https://github.com/Ejinhouse/dsh-team-kit/releases/latest/download/
```

包内结构（维护者视角）：

```
team-kit/
  README.md        本文件
  catalog.json     清单：items[].id/pkg/version/file/kind/bundle
  setup.mjs        安装器（--profile/--skills-dir/--base/--only/--workspace/--with-market/--skip-skills/--dry-run）
  install.ps1      一句话安装器（下载 setup+catalog+workspace 后执行；支持 -Market/-Only/-SkipSkills/-NoWorkspace）
                   注意：保持纯 ASCII（Windows PowerShell 5.1 会把无 BOM 的 .ps1 按 ANSI 读，写中文会解析失败；
                   而加 BOM 又会让 `irm | iex` 的首字符变成 U+FEFF 而报错）。中文提示全部由 setup.mjs 输出。
  *.tgz            16 个插件包
  skills.zip       11 个技能
  workspace/       工作区骨架（源目录）
  workspace.zip    工作区骨架（Release 用，含空目录）
```

---

## 附录 A 脱敏规则

| 原值 | 替换为 |
|---|---|
| 个人姓名 / 账号 / 机器用户名 | `user` |
| GitHub 个人账号 | `example-org` |
| 本机绝对路径 | `<workspace>` / `<home>` |
| 内部项目号 | `DEMO-0000` |
| 客户名 | 示例客户 |
| 机器名 | `HOST-A` |

公司品牌（公司名、brand-mark 组件）**保留**：内部使用，不对外发布。

## 附录 B 已知限制

- 只验证过 Windows 10/11 + DSH 桌面版；macOS/Linux 未测。
- 公网真机端到端只验过「Windows 11 + DSH 桌面版 + 公司网络」一条链路（2026-11-30，exit 0 / 16-16 通过 / 156 秒）；「装完重启后面板是否真的出现」需装的人自己看一眼（见第 4 节第 2 步）。
- **工作区固定 `D:\DSH-workspace`**：本机没有 D: 盘时安装器直接报错退出（当前策略：强制统一路径，方便全员手册一致）。
- 技能装完是否必须重启才被识别：机制上需要（DSH 启动时扫描技能目录），本包未做破坏性验证。
- 19 个市场插件只钉版本、不打包；升级需改清单重跑。
- `--base` 指向本地目录时，插件依赖会写成 `file:` 路径，**包目录不能移动**；移动后重跑一次即可。
- 内部使用，请勿外传；如需对外发布，先过第 2 轮脱敏（客户资料、内部制度、项目号）。

---

## 修订记录

| 版本 | 时间 | 变更 |
|---|---|---|
| V1.0 | 2026-11-30 | 16 插件 + 11 技能 + 19 市场件清单；HTTP 端到端 16/16 通过 |
| V1.1 | 2026-11-30 | 增加工作区骨架；`setup.mjs` 加 `--workspace` |
| V1.2 | 2026-11-30 | README 重写为团队使用手册（准备/安装/验证/FAQ/排障/维护者）；仓库名定为 `Ejinhouse/dsh-team-kit` |
| V1.3 | 2026-11-30 | 增加一句话安装器 `install.ps1` 与 `workspace.zip`；`setup.mjs` 支持 `--workspace-src`、pnpm 失败重试一次、`--no-frozen-lockfile`；本地模拟 Release 端到端实测 16/16 通过 |
| V1.4 | 2026-11-30 | 新增第 10 节「建议安装的市场插件」：8 个推荐 + 11 个选装（列表/介绍/命令）；`install.ps1` 增加 `-Market/-Only/-SkipSkills/-NoWorkspace`；`catalog.json` 市场件换成真实介绍并标记 `recommended` |
| V1.5 | 2026-11-30 | 安装方式只保留「一条消息」；工作区路径强制 `D:\DSH-workspace`（安装器删除 `-Workspace` 参数，无 D 盘直接报错）；README 第 2/3/5 节与 FAQ、附录同步 |
| V1.5.1 | 2026-11-30 | 修 `install.ps1` 编码缺陷：V1.5 的安装器是 UTF-8 无 BOM，PowerShell 5.1 按 ANSI 读会报 11 个语法错误（下载到本地直接运行必失败，`irm \| iex` 才正常）→ 改为**纯 ASCII**，三条路（`iex`、`[scriptblock]::Create`、本地文件）全部可用；横幅文案改英文，中文明细仍由 `setup.mjs` 输出；临时目录清理改 `rmdir`（不再用 `Remove-Item -Recurse`） |
| V1.5.2 | 2026-11-30 | 修真机上跑出来的两个真问题：① `install.ps1` 里 `$ErrorActionPreference="Stop"` 会把 node/pnpm 写到 stderr 的任意一行警告（如 tar 的目录条目警告）升级成终止错误，安装到一半直接中断 → 调用 node 期间临时改 `Continue`，改用退出码判断；② GitHub 在公司/国内网络会瞬断（实测连续 3 次「无法连接到远程服务器」后第 4 次成功），而下载**没有重试** → `install.ps1` 与 `setup.mjs` 全部改为 3 次重试 + 退避（2s/6s、2s/5s），并加 TLS1.2；③ `tar` 解压的 stderr 不再直接漏到屏幕（改为失败时才提示并回落 `Expand-Archive`）；④ 本地 HTTP 端到端复测 16/16 通过、11 技能、工作区 9 文件 |
| V1.5.3 | 2026-11-30 | 文档口径同步：§3 增「下载 3 次重试 / 重跑幂等 / 实测 156 秒」；FAQ 新增 **Q9 卡在下载怎么办**（重跑幂等，别删 profile）；附录 B 补公网实测范围；群消息按实际行为改写（默认只装 16 插件 + 11 技能，**市场插件是选装**，旧群消息错写成默认含 8 个）。程序与附件无变化 |
