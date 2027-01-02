# jinsb 插件源汉化合集

11 个 jinsb 插件源 + jinsb 内置插件 + John Herry 源 + 2027-01-02 新增 15 个源、共 **473 个插件**（去重后）的简体中文汉化版。2027-01-01 抓取各上游源当日版本汉化，2027-01-02 同步上游更新并加入 15 个新源（见文末记录；已收录源清单见 `sources-registry.json`）。

## 结构

- `combined/` — **合集源（推荐）**：一个 `repo.json` + `packages/` 473 个包文件，加一个源地址即可。已发布：https://shiqixiaoyao.github.io/jinsb-zh/repo.json
- `<源名>/` — 11 个分源汉化版 + `builtin/` 内置源汉化版，结构与上游一致（文件式源为 `repo.json` + `packages/`；lober26、arctic 上游是内嵌式，汉化版保持内嵌）。
- `original/` — 抓取的原始文件（未改动）；`translations/` — 逐源翻译表；`fetch.py` / `extract.py` / `build.py` / `verify.py` — 抓取、抽取、构建、校验脚本，上游更新后可重跑（新包需补翻译表）。

## 去重说明（2027-01-01）

合集由 57 个去重为 **49 个**，同功能只保留一版（分源目录保留完整汉化，不受影响）：

- AppData：删 Jond_ie 版 1.1.1，保留 ZYN 版 1.2.7（更新、液态玻璃、源明确支持 iOS 27.0.1）。
- DuoBar：删 Lober26 的 Ring/Capsule 两个仿版，保留原作 DuoBar 2.0。
- 隐藏小白条：删 Alaa HideBar，保留 Jond_ie No Home Bar。
- Dock 去背景：删 Skylo ClearDock，保留 Jond_ie No Dock Background。
- 主屏布局：删 Skylo GridSize，保留功能超集 Atria Lite。
- Dock 扩容：删 Lober26 DockPlus（实验版、未在 iPhone 验证），保留 Floating Dock 与 ArcDock（形态不同）。
- 删 Lober26 2nd Clock Fix：它依赖的 2nd 双行时钟不在合集内，单独无用。

Cask 3 按 App 分的 10 个、不同风格的锁屏时钟/电池插件功能对象或形态不同，不算重复，保留。

## 内置插件（2027-01-01 加入）

jinsb 本体自带源（34306/jinsb `default_source.json`）共 7 个 JS 插件，汉化译文复用本体汉化表。合集加入 6 个：LabelFade（图标名称淡化）、NoPageDots（隐藏页面圆点）、Facebook Plus Lite、TikTok Lite、X Lite、YouTube Lite（后四个是应用去广告/增强，App 内本来就预装，合集版为中文设置项）。ClearDock 未加入合集：与去重时删掉的 Skylo ClearDock 同 id 同功能，合集已保留 No Dock Background；`builtin/` 分源目录保留完整 7 个。

本体另有 12 个原生预编译插件（2nd、Atria、ClipLog、Cylinder、Dock5、DuoMirror、Fonts、KeyboardStyle、MilkyWay、NetHUD、RealActionButton、Themes，另有 selftest 自检）：它们以预编译汇编（`jinsb/Tweaks/*.s`）编译进 App 本体、设置在 App 内管理，不是 JS 源包格式，无法通过插件源分发，未加入。装了 jinsb 本体就已经有它们。

## 上游同步（2027-01-01）

Skylo 新增 Shimeji（桌面宠物）0.12，汉化版已加入合集（55 → 56 个）。上游同批下架 Now Playing，合集按用户选择保留 Now Playing，不随上游删除。

## 汉化范围与方案

- 插件名：**英文原名（中文名）**，方便对照上游；源名加「（汉化）」。
- 已汉化：源/插件描述、分类、全部 327 条设置项标题（含 note 说明）、选项值、文本默认值、脚本内用户可见字符串（菜单/弹窗/按钮/标签/星期月份等）。
- 选项值是脚本里比较的逻辑枚举，汉化时**连脚本中对应字面量一并改名**（含无引号对象键如 dotto+ 颜色表、SwitcherStyle 样式表、Lunajin 对齐表），保证查表不失效。Alaa 的双语选项保留「英文前缀 · 中文」格式（脚本取前缀作逻辑值）。
- 只改字符串字面量，不改代码逻辑、pref key、包 id、版本、URL。图标相对路径改为指向上游绝对地址（图标文件未镜像）。
- 未汉化（有意保留）：Siri、Apple Pay、macOS、Windows 11、GIF 等专有名词；纯数字选项；bundle ID；脚本注释、log、类名/selector。ZYN AppData 里 `System` 角标和旧版 `Light` 比较值保留英文（改了会破坏系统 App 判断/旧设置兼容）。
- 校验：57 个脚本全部通过 `node --check` 语法检查；51 个文件式包 + 合集 57 包 sha256 与 repo.json 一致；id/版本/pref key 与上游逐一比对未变；choice 默认值都在选项列表内。

## 各源插件数

| 源 | 包数 | 说明 |
|---|---|---|
| jond-ie | 15 | AppData、FaceSkip、PullOver Pro、Triggr Lite 等，质量最高 |
| mr-potat00 | 15 | Cask 3 滚动动画 ×10、DuoBar、Gravity Lite 等 |
| skylo | 6（合集另同步新增 Shimeji） | Atria Lite、ClearDock、Now Playing、Shimeji（桌面宠物）等美化；上游已下架 ClearDock/GridSize/Now Playing，合集按惯例保留现有汉化版 |
| alaa | 6（合集） | ArcDock、MilkyWay Pro、SwitcherStyle、CraneLite+ 等；上游已下架 SwitcherStyle，合集保留；Arabize - Instagram 因默认上传 UI 字符串未收录（见文末） |
| lober26 | 5 | DuoBar Ring/Capsule、AniTime 等（俄语源） |
| zyn | 4（合集） | NoIslandActivities、NoTodayView、AppData、CraneLite |
| xnucade | 3 | Badge Tint、Low Battery Clock、Quiet Bar |
| rin / hvrizxn / dynamic | 各 1 | BatteryGIF / Anime Clock / Island Topo（合集已更新为 John Herry 源 4.3-zh1） |
| arctic | 2（合集） | Camera Remap、LockHTML Touch |
| john-herry | 383（合集） | John Herry 源汉化加入部分（与原 11 源/内置重复的未重复加） |
| builtin（内置源） | 7（合集入 6） | LabelFade、NoPageDots、Facebook/TikTok/X/YouTube Lite；ClearDock 去重未入合集 |
| ya-ebal（2027-01-02 新增） | 9（合集） | repo.ya-ebal.mom，源地址 https://repo.ya-ebal.mom/repo.json；上游共 11 个、与原合集重复 0 个、新包 11 个 |
| killed.wtf（2027-01-02 新增） | 3（合集） | jinsb.killed.wtf，源地址 https://jinsb.killed.wtf/；上游共 3 个、与原合集重复 0 个、新包 3 个 |
| jayybg（2027-01-02 新增） | 6（合集） | jayybg · Cool Tweaks，源地址 https://jayybg.github.io/jinsb-cooltweaks/repo.json；上游共 12 个、与原合集重复 6 个、新包 6 个 |
| DamiienL（2027-01-02 新增） | 3（合集） | DamiienL · YV5B0Repo，源地址 https://raw.githubusercontent.com/DamiienL/YV5B0Repo/main/repo.json；上游共 14 个、与原合集重复 11 个、新包 3 个 |
| cla33ic（2027-01-02 新增） | 2（合集） | cla33ic · jinsb-tweaks，源地址 https://raw.githubusercontent.com/cla33ic/jinsb-tweaks/main/public/repo.json；上游共 4 个、与原合集重复 2 个、新包 2 个 |
| bernardojsm89（2027-01-02 新增） | 1（合集） | bernardojsm89 · jinsb-tweaks，源地址 https://raw.githubusercontent.com/bernardojsm89/jinsb-tweaks/main/repo.json；上游共 8 个、与原合集重复 7 个、新包 1 个 |
| Samae-Themes-Solo（2027-01-02 新增） | 1（合集） | Samae Themes · Solo，源地址 https://raw.githubusercontent.com/vclbeanh-hash/Samae-Themes/refs/heads/main/Solo/repo.json；上游共 1 个、与原合集重复 0 个、新包 1 个 |
| adnan120hz（2027-01-02 新增） | 0（合集） | adnan120hz · CC Fix，源地址 https://raw.githubusercontent.com/adnan120hz/jinsb-cc-fix/cc4f0b27231f04886919cad5a9782dac6d816384/public/repo.json；上游共 3 个、与原合集重复 3 个、新包 0 个 |
| daokethinh-tech（2027-01-02 新增） | 3（合集） | daokethinh-tech · jinsb-thinh，源地址 https://raw.githubusercontent.com/daokethinh-tech/jinsb-thinh/main/repo.json；上游共 3 个、与原合集重复 0 个、新包 3 个 |
| Afnas-shan（2027-01-02 新增） | 0（合集） | Afnas-shan · jinsb-source，源地址 https://raw.githubusercontent.com/Afnas-shan/jinsb-source/main/repo.json；上游共 1 个、与原合集重复 1 个、新包 0 个 |
| elixss（2027-01-02 新增） | 1（合集） | elixss · jinsb-source，源地址 https://raw.githubusercontent.com/elixss/jinsb-source/main/public/repo.json；上游共 2 个、与原合集重复 1 个、新包 1 个 |
| dangdi.dev（2027-01-02 新增） | 0（合集） | dangdi.dev · jinsb，源地址 https://dangdi.dev/jinsb/repo.json；上游共 1 个、与原合集重复 1 个、新包 0 个 |
| xandergreer（2027-01-02 新增） | 0（合集） | xandergreer · jinsb-source，源地址 https://raw.githubusercontent.com/xandergreer/jinsb-source/main/repo.json；上游共 2 个、与原合集重复 2 个、新包 0 个 |
| licht.dev（2027-01-02 新增） | 1（合集） | licht.dev · jinsb，源地址 https://licht.dev/jinsb/；上游共 2 个、与原合集重复 0 个、新包 2 个 |
| santhosh-D-subramani（2027-01-02 新增） | 2（合集） | santhosh-D-subramani · Tamil Numerals，源地址 https://raw.githubusercontent.com/santhosh-D-subramani/Tamil-numerals/main/repo.json；上游共 2 个、与原合集重复 0 个、新包 2 个 |

## 怎么添加

合集已发布到 GitHub Pages，加源地址：`https://shiqixiaoyao.github.io/jinsb-zh/repo.json`（仓库 shiqixiaoyao/jinsb-zh，`publish/` 为发布目录）。在 jinsb 的 Sources 里加这一个地址即可。分源需自行托管单个 `<源名>/` 目录，地址指向其 `repo.json`。

## 风险与提醒

- **脚本仍是各原作者的第三方代码**，汉化只改文字。JS tweak 在 SpringBoard 里运行、权限面大、无审核，风险与加原源相同；只开你信任的插件，一次试一个。
- **汉化版会过期**：上游更新后汉化版不会自动跟随，新功能/修复要等重新汉化（脚本可重跑，新字符串需补译）。
- 已在原版里调好的设置，选项值改名后可能对不上（例如原版选了「Slide」，汉化版存的是「滑动」），切换汉化源后个别选项需重新选一次。
- exploit 未跑通前加源也用不上；跑通后先备份，再加合集源、单个插件试。

2027-01-01 新增 John Herry 源（minhdepzai11200-hash/John-Herry-Repo，407 个插件）：与合集重复 53 个未加，其余 354 个汉化（名称/描述/设置项/选项）后加入，合集 56 → 410 个。

2027-01-01 自制插件「Dock 透明度（pan 定制）」已按用户要求移除，合集回到 410 个。

2027-01-01 晚同步上游：John Herry 新增 17 个汉化加入（灵动岛图片出处、灵动岛液态玻璃、相机键菜单、悬浮聊天、安静状态栏、2027 新年快乐、Dock 图标跳动、迷你横条、解锁转场·CRT、粒子飘落、按 App 规则、音量键切歌、锁屏音乐波浪、灵动岛歌词、网易云歌词源、QQ音乐歌词源、防拉群），已有 11 个更新到新版（微信防撤回+ 3.3、控制中心 iOS 18 1.7.10、动态彩色边框 0.1.2、iPad 悬浮 Dock 0.1.7、法语日期与时间 1.1.5、法语时钟 1.2.5、按 App 设置角标颜色 1.3.2-zh1、电池条 1.1.6-zh1、隐藏底栏 FR 1.0.5-zh1、主题测试 1.1.3-zh1、一键关闭 1.5）；内置 LabelFade 同版本同步上游静默修复（targetScale 空值回退）。合集 410 → 427 个。11 源无新增/更新：Skylo 上游已下架 ClearDock/GridSize/Now Playing，合集按惯例保留现有汉化版不随上游删除；ZYN CraneLite 已在合集内。

2027-01-02 同步上游：新增 14 个汉化加入——John Herry 源 12 个（漂移粒子、侧边栏音乐播放器、侧边全能效率面板、标签角标、通知降噪与锁屏隐私盾、角标脉冲、锁屏短视、滑动解锁、TrollSpeed 网速、音量条、天气时间、Zeppelin 重生），Alaa 新增 CraneLite+（应用分身增强，与 CraneLite 二选一勿同开），Arctic 新增 LockHTML Touch（锁屏网页触控，需搭配 LockHTML Reborn）；已有 32 个更新到新版（ZYN：NoIslandActivities 1.0.6、AppData 1.2.8、CraneLite 1.0.14 改从 ZYN 原源同步；John Herry 源 28 个，含悬浮聊天 1.8.19、灵动岛歌词 0.46.0、QQ音乐歌词源 0.5.0、SideDock 2.4-zh1、微信增强 Lite 1.0 等；Island Topo 由 dynamic 源 2.6 更新为 John Herry 源 4.3-zh1，新增主题设置）。合集 427 → 441 个。未收录：Alaa 新增 Arabize - Instagram 1.0.1——默认开启记录 Instagram 界面字符串并每 60 秒 POST 上传到作者服务器（kitten.space），审计判定高危，合集不收。下架保留：Alaa 上游下架 SwitcherStyle、Skylo 此前下架 ClearDock/GridSize/Now Playing，合集按惯例保留现有汉化版不随上游删除。审计：新增/更新 46 包静态审计，无 eval/混淆后门/凭据窃取；功能内联网为歌词查询（QQ/网易云/酷狗/LRCLIB，发送歌名歌手）、天气（Open-Meteo）、Live2D 远程加载 CDN 库（旧版已有）；CraneLite/CraneLite+ 搬移删除 App 容器数据属功能本身，启用前备份。校验：46 个新/改脚本全部通过 `node --check`，441 包 sha256 与 repo.json 一致、无重复 id、包文件齐全。

2027-01-02 新增 15 个源（ya-ebal、jayybg、killed.wtf、DamiienL、daokethinh-tech、cla33ic、licht.dev、santhosh-D-subramani、bernardojsm89、Samae-Themes-Solo、elixss、adnan120hz、Afnas-shan、dangdi.dev、xandergreer，源地址见上表与 `sources-registry.json`）：35 个新包汉化审计后，同功能去重 3 个——Gravity 留 killed.wtf 版 1.0.46、删 ya-ebal local.gravity 0.2；iPad Dock 留 DamiienL com.yv5b0.ipaddock 1.9、删 ya-ebal local.ipaddock 0.3；Glass Island 留 ya-ebal local.glassisland 0.8、删 licht.dev dev.licht.glassisland 0.1.1——加入 32 个，合集 441 → 473 个。其中 adnan120hz、Afnas-shan、dangdi.dev、xandergreer 4 源与原合集全重复、加入 0 个，仍记入已收录源清单供以后更新比对。橙色 2 个保留加入、描述带警告：0xClip（剪贴板历史，复制内容未加密存本机，普通 App 复制的密码/验证码仍会被保存）；BSKeyBoard（键盘工具栏，翻译按钮会把选中文字发送到 Google 翻译、译文覆盖剪贴板，不点翻译不联网）。校验：473 包无重复 id、sha256 与 repo.json 一致、包文件齐全，新包脚本通过 `node --check` 抽查。
