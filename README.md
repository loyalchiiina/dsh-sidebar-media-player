# 侧边栏多媒体播放器（dsh-sidebar-media-player）

侧边栏统一音视频播放器，作为 `dsh-better-sidebar` 的配套插件：一个 viewer 同时接管视频与音频预览，并提供独立的**播放器面板**（QQ 音乐在线曲库 + 本地音乐库）、一条可三态摆放的**胶囊播放条**，以及实时频谱 / 音准 / 歌词 / 字幕等播放态增强。1.6.42 起支持**重载 / 重启续播**：歌单、当前歌曲、播放进度、MV 进度、音量与倍速都会恢复，回来后保持暂停、点播放才发声。

**适配 DSH 内核 0.3.0-rc.4（本机官方桌面版实测）· 最低要求 0.2.2-rc.1；当前版本 1.6.50。**

> 0.2.6 起，此前记录的已知缺陷（进度条拖不动、切歌/收藏/倍速失效、歌词动效不生效、胶囊位置切换后消失等）已逐项修复；发布前对默认值、源码改动与打包清单做过机器断言核验（校验脚本随源码改动在开发环境执行，未纳入发布包）。仍建议先小范围试用再依赖。

- 版本：1.6.50
- 依赖：`dsh-better-sidebar`（提供 `ctx.betterSidebar` 文件查看器注册服务；缺失时插件自动降级，不影响 DSH 启动）

## 免责申明（请先读）

本插件是**第三方爱好者工具，不是 QQ 音乐官方产品，与腾讯 / QQ 音乐没有任何隶属或合作关系**。

- **目的**：只为了让 QQ 音乐的忠实用户，能在自己的 DSH 侧边栏里更方便地播放**自己账号的 QQ 音乐歌单**。
- **范围**：仅支持「播放 QQ 音乐列表」这一件事；**不支持、也不参与任何官方活动**——不做签到、不做任务、不领券、不刷播放量、不破解会员权益、不下载版权内容。
- **内容归属**：所有音乐、账号与版权均归腾讯 / QQ 音乐所有。本插件不存储、不分发任何音频文件，播放走的是用户自己已登录的账号。
- **请移步官方**：需要完整功能、会员权益或官方活动，请使用 QQ 音乐官方客户端 / 官网（y.qq.com）。
- **侵权即删**：若权利方认为本项目构成侵权，请告知，**收到通知后立即删除仓库（连同 npm 包与 Release）**，不做申辩或拖延。

## 来源与致谢（参考版本与原创范围）

为避免误会，这里写清楚参考了哪个上游版本、哪些是初版借鉴、哪些由本项目原创或后续重做：

**上游参考基线：`dsh-music-player v1.0.4`（MIT，作者 kendu76，tag 提交 `89b4e2b`，2026-11-09）**

- **胶囊播放条的初版参考**：本项目初版借鉴了 `dsh-music-player v1.0.4`（MIT，作者 kendu76，tag 提交 `89b4e2b`）的胶囊条挂载落位（输入框上方 / 页面底部）、两层容器结构、部分外壳尺寸与样式数值、悬停收起机制；相关源段保留了原作者版权与 MIT 许可声明。**当前界面与交互已由本项目大幅重做**：统一 28px 控件与两套按钮皮肤（柔和填充 / 品牌绿）、品牌绿 #2f9e6e 与固定中性灰配色、同风格控件行按钮及菜单、胶囊三态位置与精简条、MV 在播时整条切换、画质 / 音量 / 倍速 / 循环等控件、歌词 / 频谱 / 音准 / 字幕区与列表网格都经过了持续改版。当前 1.6.x 的 UI 与上游 v1.0.4 已有大量差异，不再是上游界面的原貌，具体以当前源码与截图为准。
- **QQ 音乐接口层**：`lib/qq.js` 的接口签名、请求与响应解析，以及 `lib/qrc.js` 的扫码登录渲染，沿用了上游 v1.0.4 的 MIT 实现，版权归原作者 kendu76；本项目仅做必要适配与维护。

**本项目原创与后续实现**

- 把播放器**整个搬进侧边栏**：`ctx.betterSidebar` viewer 注册、侧边栏播放器面板、页签行（QQ音乐 / 本地音乐 / 隐藏列表 / ⟲ / ⟳）。
- **胶囊上的按钮**：收藏、上一首、播放暂停、下一首、停止、音量、播放列表，以及与侧边栏按钮一一对应的同一控制源。
- **界面改造**：同风格控件行按钮（按钮数量随当前显示模式变化，以界面实际为准）、胶囊三态位置（上 / 下 / 隐藏）、精简播放条、歌词区与频谱 / 音准区、列表 6–10 列、唱片占位图、翻页与「播放全部」同行。
- **主要功能**：本地音乐库与整文件 Blob seek、收藏与 QQ 音乐「我喜欢」同源、循环三态对手动切歌生效、歌词 5 档动效、字幕、默认值与一次性迁移；1.6.42 起重载 / 重启续播（歌单、进度、音量、倍速、MV 独立进度），1.6.44 修复 MV 进度恢复、1.6.45 修复 MV 暂停失效与歌曲恢复无声、1.6.46 画质菜单改为按钮下方展开。

## 功能

### 1. 侧边栏统一音视频播放器

- **视频**：mp4 / webm / mov / m4v / ogv；**音频**：mp3 / wav / flac / ogg / opus / m4a / aac。
- **点文件即弹出播放（1.1.0）**：在产物联动（路径芯片）或侧边栏文件树里点音视频文件 → 注册到官方 `documentPreviews`，侧边栏「播放器」页签自动弹出并播放，进度条可拖动（整文件 Blob，`seekable` 完整）。1.6.50 起工作区外的产物同样可播（单文件放行，目录浏览仍受围栏保护）。
- **拖动进度条**：自建 Range(206) 流式路由；桌面端 `content-length` 被剥离时用整文件 Blob 兜底，保证时长与 seek 可用（本地音视频与 QQ 音乐 MV 都走这套）。
- **重载 / 重启续播（1.6.42 起）**：歌单、当前曲目、播放位置、音量 / 静音 / 倍速会存一份轻量快照（`smp.playback`，覆盖同一键，不随播放时长累积）；客户端重载或重启后回到上次位置并保持暂停，切歌、暂停 / 继续、MV 播放 / 退出 MV 都会同步更新。恢复不会自动出声，点播放才继续；MV 进度单独存在 `mv` 段，不会回落到切入 MV 前那首歌。
- **字幕**：自动加载同目录同名 `.srt / .vtt / .ass`（宿主统一转 VTT），自绘字幕层，支持开关 / 字号 4 档 / 位置 3 档，设置本地记忆。
- **不支持的编码**（wma / ape / ncm / qmc 等）给出中文提示，而不是静默无声。

### 2. QQ 音乐「看 MV」全链路（1.2.0 起持续增强，1.6.x 成型）

- **单曲看 MV（1.2.0）**：当前曲是在线 QQ 音乐且有官方 MV 时，主控行出现**胶片图标**按钮；点击把封面区换成 MV 视频播放（宿主 `/qq/mv/<vid>` 同源流代理透传 Range/206），再点回到音频，不打断正常音频点播。宿主通过公开接口 `fcg_play_single_song` 取 `vid`，不需要登录。
- **MV 可拖进度（1.4.0）**：MV 拉成整文件 Blob 播放，`seekable` 完整，进度条能随意拖动快进。
- **播放 MV 时的界面协同（1.4.0 / 1.4.1 / 1.5.1）**：自动隐藏下方的 MP3 进度条、时间行、按钮行与频谱，只留 MV 自己的控制条；MV 在播时胶囊条不再显示歌词——避免两套进度条/两套歌词打架。
- **上一个 / 下一个 MV（1.4.0 → 1.6.6）**：MV 卡片头部有上一首/下一首按钮。歌单与「只看 MV」模式下用「独立导航游标 + 三级定位」在**全量播放列表**里逐首找最近一首有 MV 的歌（不是只看前 200 首），找到即切歌并播它的 MV；探测带 3.5s 超时与分批并发，一圈没有 MV 时保持当前 MV 在播并提示「往上/往下没有带 MV 的歌了」。
- **MV 频道页签（1.6.0）**：QQ 音乐面板新增与网页版 MV 板块对齐的 MV 频道——封面网格 + 搜索 + 翻页，点封面直接播；频道内上一个/下一个直接在内存列表里 ±1，**零网络请求**，不会出现「切几次就切不动」。
- **MV 频道分区筛选（1.6.1）**：区域（全部/内地/港台/欧美/韩国/日本）、版本（全部/MV/现场/翻唱/舞蹈）、排序（最新/最热）chip 行。
- **MV 画质选择（1.6.4）**：MV 头部画质按钮显示当前档位，点开可选 标清 360P / 高清 480P / 超清 720P / 全高清 1080P（按上游 `filetype` 精确命名，会员档无权限时不出现在列表），**默认 720P**，原地切换并保留播放位置。宿主保留 `GetMvUrls` 返回的全部档位，MV 流代理支持 `?q=<档位>`。
- **MV 列表跟随列数（1.6.5）**：MV 网格与歌曲网格共用主控行「卡片列数」6~10 列口径，卡片字号等比缩放，每页条数 = 列数 × 3 行。
- **MV 分页与歌曲列表统一（1.6.7 / 1.6.8）**：分页条改为与歌单同一套紧凑样式（`上一页 | 1/20 · 355 个MV | 下一页` 一行靠左），并移到列表上方、与「播放全部」同一行位置。
- **「只看 MV」筛选（1.3.0 / 1.4.7）**：主控行里的**漏斗图标开关**（与心形/循环/歌词同款同位置，开启时高亮、状态记忆）。打开后搜索/歌单/排行榜/新歌/我的歌单等所有歌曲列表只保留有官方 MV 的歌（每首向 `/qq/mv-vid` 探测一次并缓存），没有 MV 的自动隐藏。
- **胶囊条切到 MV（1.5.0 / 1.5.1 / 1.6.3）**：MV 在播时整条胶囊切到 MV 模式——曲名显示「MV · 歌名」，进度/时长跟随 MV 的 `<video>` 实时同步，播放/暂停直接控制视频（暂停键只暂停，不再关闭 MV），上一个/下一个按「带 MV 的歌」跳，停止键 = 退出 MV 回到音乐并清理频道状态。MV 关掉后胶囊立即恢复普通音频行为，音频播放逻辑零改动。
- **起播不抢声（1.6.1）**：MV 起播前先暂停音频，不再出现视频与歌曲同时出声。

### 3. 主题与视觉统一（1.6.9 ~ 1.6.43）

- **全面板只剩两种按钮皮肤**：淡底未选中 / 品牌绿底白字选中；分类 chip 与 ghost 按钮统一淡底、无白框（1.6.14 ~ 1.6.16）。
- **品牌色写死为 `#2f9e6e`**：不再绑定宿主 `--dsw-alias-brand-primary`（该令牌深色近白、浅色近黑，会让浅色主题下的按钮变黑，1.6.20 修复）。
- **浅色主题可读性（1.6.17 ~ 1.6.21）**：所有按钮、搜索输入框、页签改用**固定中性灰** `rgba(128,128,128,·)` 做底与描边——深浅主题自适应，且不随令牌漂移；聚焦时描边转品牌绿。
- **尺寸统一**：按钮 `padding 5px 12px` / `border-radius 8px` / `font-size 13px` / `line-height 1.2`（高 28px）；页签行图标按钮用 `.smp-pp-tab.icon` 变体，与文字页签同高（1.6.24）。
- **胶囊条内只用中性灰阶（1.6.22 / 1.6.23）**：右侧图标按钮、收藏心、音符、音量喇叭、播放列表按钮、底部进度条填充全部由彩色改中性，靠亮度/实心区分状态；品牌绿只留在面板内。
- **布局细节**：页签与隐藏列表/刷新/检查更新并入控制行右对齐省一整行（1.6.12）；MV 频道内容容器独立内边距、搜索框与「搜 MV」按钮不再被裁（1.6.25）；MV 频道各区块统一 10px 行距（1.6.35）；「使用声明」块加宽到 `min(720px,100%)` 并改用主题文字色（1.6.26）。
- **MV 画质选择器与跨会话保活（1.6.35）**：画质按钮挪到 MV 播放卡头部最右，文字显示为「画质 720P」，点击展开 360P / 480P / 720P / 1080P 档位菜单（默认 720P，原地换档并保持播放位置）；MV 播放状态提升为模块级单例，切换对话不再关闭 MV 卡，回来后从上次进度继续（不自动播放）。
- **双实例仲裁（1.6.2）**：⚡热重载后宿主仍缓存旧 bundle 时，新旧两份客户端会同时挂载抢注册；低版本实例自动退场，胶囊条不再整条消失。

### 4. 侧边栏播放器面板（两个页签：QQ音乐 / 本地音乐）

- **顶部播放器区**：唱盘 + 歌名、歌词区（两句 / 歌词板）、实时频谱（完整柱状）、音准读数（Hz + 音名 + 音分刻度尺）、进度条、控件行。
- **页签行**：`QQ音乐` / `本地音乐` 两个页签（点页签自动展开列表）+ `隐藏列表`（只留上方播放器）+ `⟲` 刷新 QQ 数据（不重载页面、不中断播放）+ `⟳` 检查更新。
- **控件行（候选按钮同一套外观，按钮数量随当前模式与可用功能变化——字幕钮只在视频且检测到字幕文件时出现、歌词开关与歌词模式钮只在音频出现；按钮行可换行，窄宽也不裁切）**：收藏（已收藏为红色心）、上一首、播放/暂停、下一首、停止、音量、倍速 0.5–2、循环（顺序 → 单曲 → 随机）、频谱开关、胶囊频谱（全柱 / 最初少柱两种画法）、字幕、歌词开关、歌词模式（两句/歌词板）、歌词动效（无/上滑/模糊/卡拉OK/炫彩 5 档）、胶囊位置（上/下/隐藏）、列表列数（6–10）、精简播放条。0.2.23 起移除「下载原文件」按钮（面板「⋯ 更多设置」里也不再提供）。
- **播放时间**：进度条下方一行、两端贴齐（左当前时间 / 右总时长）；封面卡的副行同时给「当前 / 总时长」，两处同源。
- 原「系统配置」独立页已并入控件行，不再有单独的设置页。

### 5. 本地音乐库

- 递归扫描音乐库目录（扫描深度固定 8 层，当前无 UI 可调），支持「重新扫描」「选目录」、点行播放；列表最多显示前 2 万条。
- 音频项走**整文件 Blob** 读取 → 时长与 seek 完整可靠（这是本地曲能拖动快进的关键）；**视频**与 >250MB 大文件仍走 `/media` 直链，避免占内存。
- 无封面的歌单/条目统一用**唱片图标**占位；列表行内也带一枚小唱片标记。

### 6. QQ 音乐在线曲库

- 搜索、榜单、歌单（含「我喜欢」）、新歌速递；卡片封面 1:1 `contain` 自适应、VIP 左上角标、播放键右下小圆。
- **收藏与 QQ 音乐「我喜欢」同源**：胶囊 ♥、面板 ♥、卡片 ♥ 三处读写同一个集合（宿主 `GET /qq/liked` 读、`POST /qq/fav` 写），不是插件自建的本地标记。已收藏的 ♥ 显示为**红色**（`--dsw-alias-state-error-primary`，深浅主题由宿主给值）；写入失败时条上给红字提示并回滚图标，判定为登录过期时会同时把面板切回「未登录」并露出扫码入口（0.2.41 起）。
- **空列表点播放自动进「我喜欢」**：「我喜欢」按 `dirId=201` 定位，没有播放列表时点胶囊上的播放 → 打开面板并从我喜欢的第 1 首开始播（0.2.22 起）。
- 歌词（含逐字歌词回落）、MV 同源反代（透传 Range/206）。
- 卡片列数 6–10 可调；「翻页」与「播放全部」同一行，列表区不被页脚占用。
- **VIP / 绿钻 双开关（1.0.6 起，VIP 默认开）**：账号不是 VIP 时，点 VIP 曲会让后端取链 404、播放条报「无法获取播放地址」，整排 VIP 的歌单等于听不了。所以播放器主控行末尾有两枚黑白「净音」开关，**默认已开启 VIP 跳过**：
  - **「VIP」开关**（默认开）：点歌、「播放全部」、上一首/下一首、播完自动连播（顺序与随机两种模式）**全部跳过 VIP 曲**，直接落到下一位可播的；整套队列都是 VIP 时给一句明确提示而不是静默卡住。状态存 `prefs.skipVip`。
  - **「绿钻」开关**（默认关）：勾上「只听完全免费的」时连绿钻曲一起整首跳过，**并自动把「VIP」一起勾上**（取消绿钻只关它自己）。状态存 `prefs.greenOnly`。
  - 两枚按钮都在**播放器主控行**（音量、倍速、循环那一排）后半段图标组末尾，绿钻在前、VIP 在后；开启态实心、关闭态降透明度，只走主题语义色，深色/浅色主题都不会花。
  - 卡片角标同步反映状态：VIP 曲开启跳过时角标由 `VIP` 变红字 `VIP✕`；绿钻曲标「试听」并提示「可完整播放（仅下载与无损音质需绿钻）」——**实测绿钻曲在线可整首播放**（`paydownload` 只锁下载）。
  - 早期 1.0.2 版曾有胶囊条与 QQ 面板工具条两个文字入口，**均已移除**，现在只有主控行这一处。

### 7. 胶囊播放条

- **三种位置**：输入框上方（默认）/ 页面底部 / 隐藏。选「隐藏」则完全不渲染胶囊条（侧边栏面板顶部的播放器不受影响）。
- **精简播放条**：可切换成只留音符 + 歌名的一行（与「隐藏」是两件事）。
- 条上按钮与面板控件**一一对应、同一控制源**（`SMP_STORE`）：收藏、上一首、播放/暂停、下一首、停止、音量、播放列表。
- 音量竖条可上下拖动；歌词单行显示并**在剩余空白区居中**（放不下时回退左对齐、只从右端裁切），跟随 5 档动效；点歌名可展开/收起。
- **按钮弹出时署名退场、歌词不被挤压（1.0.7）**：鼠标移到条右端或打开音量面板，按钮组展开；此时作词作曲署名淡出并把占位一起收走（`max-width` 收到 0），内容整体左移，腾出的宽度全给歌词，长句也能完整显示；按钮收起时署名自动滑回原位。
- **条宽实时跟随输入框卡片宽度**：读 `[data-composer-card]` 的 rect 写入 `--smp-card-x` / `--smp-card-w`（每 500ms + ResizeObserver 同步），拖宽输入框条就变宽，不写死像素值。
- **胶囊频谱两档**：全柱（完整柱形，与侧边栏面板同一套渐变）／最初少柱（按画布宽自适应 8~18 根色带柱，dpr=1 时约 16 根；0.2.37 起照 GitHub v0.2.21 的原实现），由控件行的「胶囊频谱」按钮切换；侧边栏面板频谱始终完整柱形。

## 默认值（0.2.6 起定稿）

| 项 | 默认值 |
|---|---|
| 胶囊位置 | 输入框上方（dock） |
| QQ 卡片列数 | 10 列 |
| 歌词动效 | 炫彩（rainbow） |
| 循环模式 | 顺序播放 |
| 频谱 | 打开，柱状 |
| 胶囊频谱 | 全柱（与面板一致） |
| 歌词模式 | 两句（duo） |

升级到 0.2.6 时会做一次**一次性迁移**（localStorage 标记 `smp.appearanceRev2`），把上述外观项拉到默认值；之后手动改过的设置完全保留，不再被覆盖。

## 安装

**官方安装方式**：DSH 设置页的「插件市场」直接安装，或由宿主通过 `plugin_manager` 的 `install_bundle` 安装（target 填本插件目录，或填 npm 包名 `dsh-sidebar-media-player`）。安装与 bundle 选择一律走这条官方通道，不要用 shell / CLI 复刻安装步骤。

> **桌面端绕行说明（宿主限制下的 workaround）**：桌面端 `desktop` profile 由 Electron 独占管理，CLI 通道对 `desktop` profile 不可用（`dsh plugin --profile desktop add` 会被 CLI 直接拒绝）。因此在桌面端需要「真实副本 + 只加 bundles」的手动挂载：
>
> 1. 备份 `~/.dsh/profiles/desktop/package.json` 与 `cordis.patch.yml`；
> 2. 把插件真实副本放到 `local-plugins/` 下并加入 profile 的 `dependencies` 与 `dsh.profile.bundles`；
> 3. **彻底退出 DSH 客户端再启动**（宿主是 Node 进程，没有热重载）。

## 生效方式

| 改了什么 | 怎么生效 |
|---|---|
| `lib/client.js`（客户端 bundle） | **彻底退出 DSH 客户端再启动**。本插件以 Junction 挂载为 private 包、未接入 `dsh-client-hmr`，桌面端菜单「重新加载界面」与 Ctrl+R / Ctrl+Shift+R 都不会重新读盘 |
| `lib/index.js`（宿主端）/ `package.json` / `cordis.patch.yml` | 彻底退出 DSH 客户端再启动 |
| 面板底部构建戳（`构建 YYYY-MM-DD HH:mm`） | 用来判断是否加载到新 bundle |

## 截图

![播放器功能演示（GIF，约 4 分 36 秒）：侧边栏播放器面板、QQ 音乐歌单与 MV、重载 / 重启续播](https://raw.githubusercontent.com/loyalchiiina/dsh-sidebar-media-player/main/media/music-player-demo.gif)

[▶ 观看带声音的完整演示视频（MP4，27.5 MB）](https://raw.githubusercontent.com/loyalchiiina/dsh-sidebar-media-player/main/media/music-player-demo.mp4)

![侧边栏播放器面板（浅色主题）：唱盘 + 歌名 + 逐字歌词 + 音准读数（C#2 / 69.9 Hz / +16¢）+ 完整柱状频谱 + 主控行同风格按钮 + 「我喜欢」歌单（播放全部 / 上一页 / 1/24 · 422 首 / 下一页 同行）+ 卡片网格（VIP✕ 与试听角标）](docs/screenshots/01-panel-playlist-light.png)

![QQ 音乐 MV 频道（浅色主题）：顶部播放器区 + 工具条（播放列表 / 6 列 / 同步数据 / 退出登录）+ 歌单分类行（我的歌单 / 推荐歌单 / 分类歌单 / 排行榜 / 新歌 / 搜索 / **MV**）+ MV 搜索框与「搜 MV」按钮 + 区域 / 版本 / 排序 chip 行 + 紧凑分页（1/20 · 355 个MV）+ 6 列 MV 封面网格](docs/screenshots/02-panel-mv-channel-light.png)

![胶囊播放条：条宽跟随输入框、歌词居中、右侧频谱，最右是主控行（含「绿钻」「VIP」跳过开关）；播放 MV 时整条切到 MV 进度与控制（深色主题）](docs/screenshots/03-capsule-bar-dark.png)

![胶囊播放条紧凑态：一层高度，曲名/歌手 + 频谱 + 歌词（深色主题）](docs/screenshots/04-capsule-bar-mini-dark.png)

![侧边栏播放器面板（深色主题）：同一面板在深色下的观感，卡片角标显示 VIP✕ 与试听](docs/screenshots/05-panel-playlist-dark.png)

## 已知限制

- **QQ 登录态的存放位置**：当前版本仍把 QQ 音乐登录 Cookie 写在本机 `~/.dsh/sidebar-media-player-qq-cookie.json`（明文、仅本机可见），尚未迁到 DSH 官方的凭据服务（`ctx.credentials`）。后续版本会迁移；迁移前请自行注意该文件的存在与清理。

- QQ 音乐的付费 / VIP 曲目受登录账号权限限制；无版权或下架曲目无法播放。
- 浏览器原生不支持的编码（wma / ape / ncm / qmc）只能提示，不能解码。
- 无歌词 / 无时间轴的曲目显示「无歌词」；逐字歌词缺失时回落到整行歌词。
- 本地音乐的 seek 依赖整文件 Blob，超大文件（>250MB）走直链时依赖浏览器 Range 缓冲进度。

## 文件结构

```
dsh-sidebar-media-player/
├── package.json        # name/version/type/main/exports/dsh.bundle/dsh.client
├── cordis.patch.yml    # insert 1 条 entry（id=name=dsh-sidebar-media-player）
├── lib/index.js        # host：Range(206) 媒体路由 / 曲库扫描 / 歌词字幕 / QQ 音乐代理
├── lib/client.js       # client：__ModuleLoader__ bundle（viewer + 面板 + 胶囊条）
├── lib/qq.js           # QQ 音乐接口签名与解析
├── lib/qrc.js          # 二维码渲染（QQ 登录扫码）
├── docs/screenshots/   # 真实界面截图
├── screenshots.json    # 插件市场配图清单（纯数组、相对路径）
├── locale/{zh,en}.json # 市场标题与描述
├── icon.svg
├── CHANGELOG.md
├── README.md
└── LICENSE
```

## 更新日志

见 [CHANGELOG.md](CHANGELOG.md)。

---

# dsh-sidebar-media-player (Sidebar Media Player)

A unified audio + video player for `dsh-better-sidebar`. One viewer takes over audio/video preview, and the plugin adds its own **player panel** (QQ Music online library + local library) and a **capsule bar** that can sit in three places, plus live spectrum, pitch readout, lyrics and subtitles. From 1.6.42 onward it also supports **resume after reload / restart**: the queue, current track, playback position, MV position, volume and speed are restored, coming back paused until you press play.

**Adapts the DSH kernel 0.3.0-rc.4 (verified locally on the official desktop build), minimum 0.2.2-rc.1; current version 1.6.50.**

> Since 0.2.6, the previously documented defects (undroppable scrubber, dead next/favourite/rate controls, lyrics effects not applying, capsule disappearing after changing position) have been fixed one by one. Defaults, source changes and the packed file list were checked with machine assertions during development; those check scripts live in the development environment and are not shipped in this package. Trying it on a small scale first is still recommended.

- Version: 1.6.50
- Requires: `dsh-better-sidebar` (provides the `ctx.betterSidebar` viewer registration service; when absent the plugin degrades gracefully and never blocks DSH startup)

## Disclaimer (please read first)

This plugin is a **third-party hobby tool. It is not an official QQ Music product and has no affiliation or partnership with Tencent / QQ Music.**

- **Purpose**: only to make it easier for loyal QQ Music users to play **their own QQ Music playlists** inside their own DSH sidebar.
- **Scope**: playing QQ Music playlists and nothing else. It does **not** support or take part in any official campaign — no check-ins, no quests, no coupons, no play-count inflation, no membership bypass, no downloading of copyrighted content.
- **Ownership**: all music, accounts and copyrights belong to Tencent / QQ Music. This plugin stores and distributes no audio; playback uses the account the user has already signed in with.
- **Use the official app**: for full features, membership benefits or official campaigns, please use the official QQ Music client or site (y.qq.com).
- **Takedown on request**: if a rights holder considers this project infringing, tell us and the **repository will be deleted immediately, together with the npm package and any Release**.

## Credits & provenance (reference version and original scope)

**Upstream reference baseline: `dsh-music-player v1.0.4` (MIT, by kendu76; tag commit `89b4e2b`, 2026-11-09)**

- **The capsule bar — initial reference and later rework**: the first version drew on the capsule placement at the dock above the input box and at the bottom of the window, the two-layer container structure, part of the shell sizing and styling values, and the hover-collapse mechanism of `dsh-music-player v1.0.4` (MIT, by kendu76; tag commit `89b4e2b`). The upstream copyright and MIT permission notice are retained in the relevant source section. **The current interface and interactions have since been substantially reworked in this project**: unified 28px controls with two button skins (soft fill / brand green), hard-coded brand green #2f9e6e and fixed neutral greys, single-style control-row buttons and menus, the three-position capsule and compact bar, whole-capsule takeover while an MV plays, quality / volume / speed / loop controls, lyric / spectrum / pitch / subtitle areas and the list grid have all gone through continued redesign. The current 1.6.x UI differs substantially from upstream v1.0.4 and is no longer the upstream interface; the current source and screenshots are authoritative.
- **The QQ Music API layer**: request signing, calls and response parsing in `lib/qq.js`, plus the QR login renderer in `lib/qrc.js`, retain the upstream v1.0.4 MIT implementation; copyright remains with the original author, kendu76. This project only adapts and maintains it.

**Original work and independent implementation in this project**

- Moving the whole player **into the sidebar**: the `ctx.betterSidebar` viewer registration, the player panel, and the tab row (QQ音乐 / 本地音乐 / hide list / ⟲ / ⟳).
- **The capsule buttons**: favourite, previous, play/pause, next, stop, volume and playlist, all driven by the same store as the sidebar buttons.
- **Independent UI work and rework**: single-style control-row buttons (the number shown varies with the display mode), the three-state capsule position (top / bottom / hidden), the compact bar, the lyric + spectrum + pitch area, 6–10 grid columns, vinyl artwork fallback, and pager next to "play all".
- **The main features**: local library with whole-file Blob seeking, favourites shared with QQ Music's "I like", loop modes that also apply to manual next, five lyric effects, subtitles, defaults plus the one-time migration.
- **The official documentPreviews channel (1.1.0)**: registering a renderer with the host `documentPreviews` service so audio/video opened from artifact links or the sidebar file tree pops up and plays in the sidebar automatically — whole-file `blob:` source, so the scrubber can be dragged. Since 1.6.50 files outside the workspace open too (single-file allowance; directory browsing stays fenced).
- **QQ Music "watch MV" (1.2.0)**: when the current track is an online QQ Music song with an official MV, a film-icon button appears in the control row; clicking swaps the cover area for the MV video (host `/qq/mv/<vid>` same-origin streaming proxy with Range/206 passthrough, seekable), click again to return to audio — without interrupting normal audio playback.
- **"MV only" filter (1.3.0)**: an "MV only" button at the end of the browse-button row; when on, all song lists (search / playlists / charts / new songs) keep only tracks that have an official MV (each probed once via `/qq/mv-vid` and cached), hiding the rest so you can pick MV-capable songs at a glance.
- **MV playback polish (1.4.0)**: the MV is fetched as a Blob so it is **seekable**; while an MV plays, the underlying MP3 scrubber / time row / control buttons are hidden (the MV uses its own controls) so two progress bars never fight; the MV header gains **previous/next MV** buttons that walk the play list track by track to the nearest MV-capable song (switching playback to it); the "MV only" button moves into the browse-button row and uses theme tokens throughout (legible in both light and dark themes).
- **Details (1.6.8)**: the MV channel pager moved to **above** the grid, sharing the song list's playall row container and position.
- **Details (1.6.9)**: the QQ Music toolbar buttons use a soft fill with a green hover border; the tab area gets 8px side padding so rounded corners no longer touch the panel edge.
- **Details (1.6.10)**: toolbar buttons switch to a transparent fill with green outline and green label (no grey block in light theme); "Log out" uses a red outline.
- **Details (1.6.12)**: the QQ Music / Local Music tabs plus hide-list, refresh and check-update buttons move into the player control row and right-align, saving one row; colours use fixed rgba so an unsupported `color-mix()` cannot void the declaration.
- **Details (1.6.13)**: toolbar buttons are borderless with a transparent fill and primary label colour (green/red outlines removed); the header uses the panel base colour so it no longer shows as a grey band.
- **Details (1.6.14)**: the top toolbar row and the tab row now share one pill style (same fill token, font size and radius).
- **Details (1.6.15)**: every button shares one fill token; the selected state is always brand green with a white label.
- **Details (1.6.16)**: category chips and ghost buttons drop the outline box and use the soft fill; only two skins remain (soft fill / green selected).
- **Details (1.6.7)**: the MV channel pager now uses the same compact style as the song list (`smp-qq-pager` + small ghost buttons on one line, `1/25 · 600 MVs`), with page size unified to columns × 3 rows.
- **Details (1.6.6)**: MV prev/next inside a playlist (or the MV-only filtered view) now uses an independent navigation cursor with three-level index resolution instead of the `store.idx` that playlist rebuilds kept rolling back — this fixes "one switch works, then it sticks" and the wrong ordering.
- **Details (1.6.5)**: the MV channel grid now shares the exact same column setting as the song grid (the 6–10 column button drives both, with proportional card font scaling), and its page size follows 列数 × 3 rows.
- **Details (1.6.4)**: MV playback gains **quality selection** — a quality button in the MV card header (showing the current tier, e.g. `720P`) opens 标清360P / 高清480P / 超清720P / 全高清1080P, switching in place while keeping the playback position. The host now keeps every tier returned by `GetMvUrls` (the old code only took the last, highest tier) and the MV stream proxy accepts `?q=<tier>`. This release touches the host half, so a full client exit and restart is required.
- **Details (1.6.3)**: the capsule's fourth button in MV mode is again **exit MV mode** (back to music) instead of pause, and `mvCtl.stop` clears the channel state so the next entry cannot mix up.
- **Details (1.6.2)**: fixes the capsule bar disappearing after a ⚡hot reload — the host caches the old client bundle, so two instances registered the same slots; a newest-wins mount arbitration now makes the stale instance stand down.
- **Details (1.6.1)**: the MV channel gains **filters** (region / version / newest·hottest) and fixes two measured bugs: starting an MV no longer plays on top of the song audio, and the capsule no longer mixes in the current song's artist and credits while an MV is playing. Client-only release, ⚡hot reload is enough.
- **Details (1.6.0)**: the QQ Music panel gains an **MV channel tab** mirroring the web MV section — cover grid, search, paging, click a cover to play. Inside the channel, prev/next MV move ±1 through an in-memory list with **zero network round-trips**, which finally kills the "switching a few times then nothing happens" bug. This release also adds a host route `/qq/mv-search`, so the host half needs a **full client exit and restart** to take effect.
- **Details (1.5.1)**: in MV mode the capsule's pause button now only pauses the video (it no longer closes the MV); prev/next MV locate their target in the full playlist and actually switch the current track, so long playlists no longer get stuck on the same song; the capsule hides lyrics while an MV is playing.
- **Details (1.5.0)**: while an MV plays the **floating capsule switches to the MV as a whole** — the title reads "MV · song", progress/duration follow the MV `<video>` in real time, play/pause drives the MV, and prev/next jump between songs that actually have an MV (the capsule's stop button closes the MV). Closing the MV instantly restores normal audio behaviour; audio playback logic is untouched.
- **Details (1.4.1–1.4.7)**: the spectrum bar is hidden as well while an MV plays; "MV only" is now a **funnel-icon toggle in the main control row** (same style and place as the heart/loop/lyrics buttons, accent-highlighted when on, state remembered), no longer sitting in the browse-button row.

## Features

### 1. Unified sidebar audio/video viewer

- **Video**: mp4 / webm / mov / m4v / ogv. **Audio**: mp3 / wav / flac / ogg / opus / m4a / aac.
- **Click a file and it plays (1.1.0)**: clicking an audio/video file from an artifact link (path chip) or the sidebar file tree registers into the official `documentPreviews`, so a "Player" tab pops up in the sidebar and starts playing — with a fully draggable scrubber (whole-file Blob, complete `seekable`). Since 1.6.50 files outside the workspace open too (single-file allowance; directory browsing stays fenced).
- **Draggable scrubber**: self-hosted Range(206) streaming route; when the desktop shell strips `content-length`, a whole-file Blob rescue keeps duration and seeking working (used by both local media and QQ Music MVs).
- **Resume after reload / restart (1.6.42 onward)**: the playlist, current track, playback position, volume, mute and playback rate are kept in a small snapshot (`smp.playback`, overwriting the same key and never growing with playback time). After a client reload or restart the last position is restored paused; track changes, pause/resume, and MV playback/exit stay in sync. Restored audio never autoplays — press play to continue. MV position is stored separately in the `mv` block, so it never falls back to the song that was playing before the MV.
- **Subtitles**: same-name `.srt / .vtt / .ass` auto-loaded (converted to VTT host-side), custom subtitle layer with on/off, 4 font sizes and 3 positions, remembered locally.
- **Unsupported codecs** (wma / ape / ncm / qmc …) produce an explicit message instead of silence.

### 2. QQ Music "watch MV" — the full chain (since 1.2.0, matured across 1.6.x)

- **Watch the MV of one track (1.2.0)**: when the current track is an online QQ Music song with an official MV, a **film-icon** button appears in the main control row; clicking swaps the cover area for the MV video (host `/qq/mv/<vid>` same-origin streaming proxy with Range/206 passthrough), clicking again returns to audio without interrupting normal audio playback. The host resolves the `vid` through the public `fcg_play_single_song` API, so no login is required.
- **Seekable MV (1.4.0)**: the MV is fetched as a whole-file Blob, so `seekable` is complete and the scrubber can be dragged anywhere.
- **UI cooperation while an MV plays (1.4.0 / 1.4.1 / 1.5.1)**: the MP3 scrubber, time row, button row and spectrum are hidden automatically, leaving only the MV's own controls; the capsule stops showing lyrics — no two progress bars or two lyric layers fighting.
- **Previous / next MV (1.4.0 → 1.6.6)**: the MV card header carries prev/next buttons. In playlists and in the "MV only" view they use an **independent navigation cursor with three-level index resolution** over the **full play list** (not just the first 200 entries), walking track by track to the nearest MV-capable song and switching playback to it; probes carry a 3.5 s timeout and run in concurrent batches, and when a whole lap finds nothing the current MV keeps playing with the hint "no more MVs upwards/downwards".
- **MV channel tab (1.6.0)**: the QQ Music panel gains an MV channel mirroring the web MV section — cover grid, search, paging, click a cover to play. Inside the channel prev/next move ±1 through an in-memory list with **zero network round-trips**, so "switching a few times then nothing happens" cannot occur.
- **MV channel filters (1.6.1)**: region (all / mainland / HK-TW / western / Korea / Japan), version (all / MV / live / cover / dance) and sort (newest / hottest) chip rows.
- **MV quality selection (1.6.4)**: the MV header quality button shows the current tier and opens 标清 360P / 高清 480P / 超清 720P / 全高清 1080P (named exactly from the upstream `filetype`; tiers the account cannot access are not listed), **720P by default**, switching in place while keeping the playback position. The host keeps every tier returned by `GetMvUrls` and the MV stream proxy accepts `?q=<tier>`.
- **MV grid follows the column setting (1.6.5)**: the MV grid shares the main control row's 6–10 column setting with the song grid, with proportional card font scaling and page size = columns × 3 rows.
- **MV paging unified with the song list (1.6.7 / 1.6.8)**: the pager uses the same compact style (`prev | 1/20 · 355 MVs | next` on one left-aligned line) and sits above the grid, on the same row position as "Play all".
- **"MV only" filter (1.3.0 / 1.4.7)**: a **funnel-icon toggle in the main control row** (same style and place as the heart/loop/lyrics buttons, highlighted when on, state remembered). When on, every song list (search / playlists / charts / new songs / my playlists) keeps only tracks that have an official MV — each probed once via `/qq/mv-vid` and cached — hiding the rest.
- **The capsule switches to MV (1.5.0 / 1.5.1 / 1.6.3)**: while an MV plays the whole capsule enters MV mode — the title reads "MV · song", progress/duration follow the MV `<video>` in real time, play/pause drives the video (pause only pauses, it no longer closes the MV), prev/next jump between MV-capable songs, and the stop button exits MV mode back to music while clearing the channel state. Closing the MV instantly restores normal audio behaviour; audio playback logic is untouched.
- **No double audio on start (1.6.1)**: starting an MV pauses the audio first, so video and song never sound at once.

### 3. Theme and visual consistency (1.6.9 – 1.6.35)

- **Only two button skins in the whole panel**: soft fill for unselected, brand green with a white label for selected; category chips and ghost buttons use the same soft fill with no white outline (1.6.14 – 1.6.16).
- **The brand colour is hard-coded to `#2f9e6e`**: no longer bound to the host's `--dsw-alias-brand-primary`, which is near-white in dark theme and near-black in light theme and turned buttons black in light mode (fixed in 1.6.20).
- **Light-theme legibility (1.6.17 – 1.6.21)**: every button, search input and tab now uses a **fixed neutral grey** `rgba(128,128,128,·)` for fill and border — it adapts to both themes and never drifts with a token; focus turns the border brand green.
- **Unified sizing**: buttons use `padding 5px 12px` / `border-radius 8px` / `font-size 13px` / `line-height 1.2` (28 px tall); the tab-row icon buttons use the `.smp-pp-tab.icon` variant so they match text tabs in height (1.6.24).
- **The capsule uses neutral greys only (1.6.22 / 1.6.23)**: the right-hand icon buttons, favourite heart, note glyph, volume speaker, playlist button and progress fill all moved from colour to neutral grey, signalling state by brightness and fill; brand green stays inside the panel.
- **Layout details**: the tabs plus hide-list / refresh / check-update merge into the control row and right-align, saving a whole row (1.6.12); the MV channel gets its own content padding so the search box and its button are no longer clipped (1.6.25); MV channel blocks share a 10 px vertical rhythm (1.6.35); the disclaimer block widens to `min(720px,100%)` and uses theme label colours (1.6.26).
- **MV quality picker and cross-session keep-alive (1.6.35)**: the quality button now sits at the far right of the MV card header, labelled "画质 720P"; clicking it opens a 360P / 480P / 720P / 1080P menu (720P by default, switched in place and keeping the playback position). The MV playback state is lifted to a module-level singleton, so switching conversations no longer closes the MV card - it resumes from the last position, without auto-playing.
- **Dual-instance arbitration (1.6.2)**: after a ⚡hot reload the host still caches the old bundle, so two client instances mounted and raced for the same slots; the older instance now stands down and the capsule no longer disappears.

### 4. Player panel (two tabs: QQ音乐 / 本地音乐)

- **Top player area**: turntable + title, lyrics (two-line or lyric board), live spectrum (full bars), pitch readout (Hz + note name + cents ruler), scrubber, control row.
- **Tab row**: `QQ音乐` / `本地音乐` tabs (clicking a tab auto-expands the list) + `Hide list` (keeps only the top player) + `⟲` refresh QQ data (no page reload, no playback interruption) + `⟳` check for updates.
- **Control row (candidate buttons share one visual style; how many appear depends on the current mode and available features — the subtitle button only appears for video with a subtitle file detected, the lyrics on/off and lyric-mode buttons only for audio; the row wraps on narrow widths without clipping)**: favourite, previous, play/pause, next, stop, volume, playback rate 0.5–2, loop (order → single → shuffle), spectrum on/off, capsule spectrum (full / thin bars), subtitles, lyrics on/off, lyric mode (two-line/board), lyric effect (none/slide/blur/karaoke/rainbow), capsule position (top/bottom/hidden), grid columns (6–10), compact bar. The "download original file" button was removed in 0.2.23 (and is absent from the "⋯ more settings" menu too).
- The former standalone "settings" tab has been folded into this control row.

### 5. Local music library

- Recursively scans the music directory (depth fixed at 8 levels, not configurable in the UI), with rescan, pick-directory and per-row play; the list shows at most 20,000 entries.
- Audio items are read as a **whole-file Blob** so duration and seeking are complete and reliable; **video** and files over 250MB still stream from `/media` to keep memory flat.
- Playlists/items without artwork fall back to a **vinyl record icon** (also shown inline in each list row).

### 6. QQ Music online library

- Search, charts, playlists (including "I like"), new songs; 1:1 `contain` artwork, VIP corner badge, small play button.
- **Favourites are shared with QQ Music's own "I like"**: capsule heart, panel heart and card heart all read and write the same remote collection (host `GET /qq/liked` / `POST /qq/fav`), not a local flag. A liked heart turns **red** (`--dsw-alias-state-error-primary`); a failed write shows a red hint on the bar and rolls the icon back, and an expired login also flips the panel to "not signed in" with the QR entry (0.2.41).
- **An empty queue plays "I like" first**: with no playlist loaded, pressing play on the capsule opens the panel and starts the first track of "I like" (`dirId=201`, 0.2.22).
- Lyrics (with word-by-word fallback), MV proxied same-origin with Range/206 passthrough.
- Grid columns adjustable 6–10; pager sits on the same line as "Play all" so the list never loses a row to the footer.
- **VIP / green-diamond switches (new in 1.0.6, VIP skip on by default)**: on a non-VIP account, tapping a VIP track makes the host return 404 and the bar reports "cannot get playback URL", so a playlist full of VIP tracks is effectively unplayable. Two monochrome switches therefore sit at the end of the player's main control row, and **VIP skip starts enabled**:
  - **"VIP" switch** (on by default): track clicks, "Play all", previous/next and end-of-track auto-advance (both sequential and shuffle) **all skip VIP tracks** and land on the next playable one; when the whole queue is VIP you get an explicit message instead of a silent stall. State lives in `prefs.skipVip`.
  - **"绿钻" switch** (off by default): turn it on to skip green-diamond tracks entirely as well ("only completely free tracks"), and it **automatically turns the "VIP" switch on too** (turning green-diamond off only disables itself). State lives in `prefs.greenOnly`.
  - Both live in the **player main control row** (the volume / speed / loop row), at the tail of the icon group, green-diamond first then VIP; the enabled state is filled, the disabled state is dimmed, and only theme semantic colors are used, so dark and light themes both look clean.
  - Card badges follow the state: a VIP card shows a red `VIP✕` instead of `VIP` while skipping is on, and green-diamond cards are labeled 「试听」 with the tooltip "plays in full (only downloads and lossless quality need green diamond)" — **measured: green-diamond tracks play in full online**; `paydownload` only locks downloads.
  - Versions up to 1.0.2 had two text entry points (capsule bar and QQ panel toolbar); **both were removed**, the main control row is the only entry now.

### 7. Capsule bar

- **Three positions**: above the input box (default) / bottom of the window / hidden. Choosing "hidden" stops rendering the capsule entirely (the panel's top player is unaffected).
- **Compact mode** shrinks it to one line with just a note glyph and the title.
- Every capsule button **maps one-to-one onto a panel control** through the same store (`SMP_STORE`): favourite, previous, play/pause, next, stop, volume, playlist.
- Vertical volume slider is draggable; the single-line lyric follows the same 5 lyric effects.
- **Credits step aside when the buttons open (1.0.7)**: hovering the right end of the bar or opening the volume popover expands the button cluster; the songwriter credits then fade out **and give up their layout space** (`max-width` collapses to 0), everything shifts left and the reclaimed width goes to the lyric, so even a long line shows in full. When the buttons retract the credits slide back.

## Defaults (as of 0.2.6)

| Item | Default |
|---|---|
| Capsule position | Above the input box (dock) |
| QQ grid columns | 10 |
| Lyric effect | Rainbow |
| Loop mode | Sequential |
| Spectrum | On, bars |
| Lyric mode | Two lines (duo) |

Upgrading to 0.2.6 runs a **one-time migration** (localStorage marker `smp.appearanceRev2`) that pulls these appearance settings back to defaults; anything you change afterwards is preserved.

## Install

**Official way**: install it from the plugin market in the DSH settings page, or have the host install it through `plugin_manager`'s `install_bundle` (target = this plugin directory, or the npm package name `dsh-sidebar-media-player`). Package installation and bundle selection always go through this official channel — do not reproduce those steps with shell commands.

> **Desktop workaround (Electron-managed desktop profile)**: on desktop the `desktop` profile is managed exclusively by Electron and the CLI channel is not available for it (`dsh plugin --profile desktop add` is rejected by the CLI). So on desktop, mount it manually with a real copy plus bundles only: back up `~/.dsh/profiles/desktop/package.json` and `cordis.patch.yml`, place a real copy under `local-plugins/`, wire it into `dependencies` and `dsh.profile.bundles`, then **fully quit and relaunch DSH** (the host is a Node process with no hot reload).

## How changes take effect

| What changed | How to apply |
|---|---|
| `lib/client.js` (client bundle) | **Fully quit and relaunch DSH.** The plugin is mounted as a private package through a Junction and does not use `dsh-client-hmr`, so neither the desktop "Reload interface" menu nor Ctrl+R / Ctrl+Shift+R re-reads the bundle from disk |
| `lib/index.js` (host) / `package.json` / `cordis.patch.yml` | Fully quit and relaunch DSH |
| Build stamp at the panel bottom (`构建 YYYY-MM-DD HH:mm`) | Tells you whether the new bundle is loaded |

## Screenshots

![Feature demo (GIF, about 4 min 36 s): sidebar player panel, QQ Music playlists and MV, and resume after reload / restart](https://raw.githubusercontent.com/loyalchiiina/dsh-sidebar-media-player/main/media/music-player-demo.gif)

[▶ Watch the full demo with sound (MP4, 27.5 MB)](https://raw.githubusercontent.com/loyalchiiina/dsh-sidebar-media-player/main/media/music-player-demo.mp4)

![The sidebar player panel (light theme): turntable, title, word-by-word lyrics, pitch readout (C#2 / 69.9 Hz / +16¢), full-bar spectrum, the control row of same-style buttons, and the "I like" playlist (play all / prev / 1/24 · 422 tracks / next on one row) with VIP✕ and 试听 badges on the cards](docs/screenshots/01-panel-playlist-light.png)

![The QQ Music MV channel (light theme): player area, toolbar (playlist / 6 cols / sync data / sign out), the playlist-category row (my playlists / recommended / categories / charts / new songs / search / **MV**), the MV search box with its 搜 MV button, the region / version / sort chip row, a compact pager (1/20 · 355 MVs) and a 6-column MV cover grid](docs/screenshots/02-panel-mv-channel-light.png)

![The capsule bar: width tracks the composer, lyric centered, spectrum on the right, control row with the 「绿钻」/「VIP」skip switches; while an MV plays the whole bar switches to MV progress and controls (dark theme)](docs/screenshots/03-capsule-bar-dark.png)

![Compact capsule bar: one row, title/artist + spectrum + lyric (dark theme)](docs/screenshots/04-capsule-bar-mini-dark.png)

![The same player panel in dark theme, cards carrying VIP✕ and 试听 badges](docs/screenshots/05-panel-playlist-dark.png)

## Known limitations

- **Where the QQ login state lives**: this version still writes the QQ Music login cookie to a plaintext file at `~/.dsh/sidebar-media-player-qq-cookie.json` (local machine only) instead of the official DSH credential service (`ctx.credentials`). A later version will migrate it; until then be aware of that file and clean it up yourself.

- Paid/VIP QQ Music tracks depend on the signed-in account; unavailable or delisted tracks cannot be played.
- Codecs the browser cannot decode (wma / ape / ncm / qmc) can only be reported.
- Tracks without lyrics or timestamps show "no lyrics"; word-by-word lyrics fall back to line lyrics.
- Local seeking relies on a whole-file Blob; for files over 250MB streamed directly, the browser's Range buffering applies.

## Layout

```
dsh-sidebar-media-player/
├── package.json        # name/version/type/main/exports/dsh.bundle/dsh.client
├── cordis.patch.yml    # one insert entry (id=name=dsh-sidebar-media-player)
├── lib/index.js        # host: Range(206) media route / library scan / lyric+subtitle / QQ proxy
├── lib/client.js       # client: __ModuleLoader__ bundle (viewer + panel + capsule bar)
├── lib/qq.js           # QQ Music signing and parsing
├── lib/qrc.js          # QR code rendering (QQ login scan)
├── docs/screenshots/   # real UI screenshots
├── screenshots.json    # marketplace screenshot list (plain array, relative paths)
├── locale/{zh,en}.json # marketplace title and description
├── icon.svg
├── CHANGELOG.md
├── README.md
└── LICENSE
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md).
