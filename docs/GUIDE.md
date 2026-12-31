# ZONTES 368G · App + Theme Maker SDK 使用手册

<p align="center">
  <img src="images/app-icon.png" width="116" alt="ZONTES OTA Gauge-Z icon">
</p>

本文覆盖四类交付物的使用：

- **App**：`ZontesOta-v1.4.1.apk`
- **主题制作 SDK**：`zontes-theme-maker` v1.3.2（普通包 / portable 包）
- **ZERO2 / READY2**：可直接导入 App 的动态主题包

> 适用基线：**升仕 JC_368G · 固件 `JC_368G_V2.26.11.30` · 仪表风格 THEME1 · 1280×720 · 公制**。  
> 本库不包含 release keystore、密码或源码工程。

## 先弄清：THEME1 是原厂界面风格，不是主题包

**THEME1 是 368G 仪表“界面风格”菜单中的原厂显示模式**，也就是本手册所说的“原版 THEME1”。它不是 `ZERO2` / `READY2`，不是 SDK 的 starter，也不是可下载的主题包。仪表原厂界面风格还包括 SPORT、WILD、COZY、EC 等；THEME1 只是主题引擎使用的那个原厂槽位。

App 通过 `UItheme1::paint` 只接管 **THEME1 的绘制**。因此刷入 ZERO2 / READY2 或使用 Theme Hub 前，必须先把仪表界面风格切到 **THEME1**，显示单位设为**公制**。刷入成功后你会看到 ZERO2 / READY2 的主题画面，但仪表底层仍是 THEME1 槽位被主题接管；切换到其它原厂界面风格时，主题不会显示。

![原厂 THEME1 参考画面](images/THEME1-stock.png)

*原厂 THEME1 参考画面（1280×720）。这张图用来确认仪表菜单里的原厂界面，不是 ZERO2 / READY2 预览，也不是刷机后的主题效果；实际显示以原厂固件为准。*

## 1. 安全边界

升级前请阅读 App 冷启动的“刷机风险提示”，并确认：

1. 车型、固件与仪表当前的 THEME1 风格匹配；
2. 手机连接的是**仪表热点**而不是普通互联网 Wi‑Fi；
3. 手机与仪表电量足够，升级期间不要断电、锁屏、切换网络或退出 App；
4. 你理解单主题刷入会覆盖 Theme Hub，以及刷错车型/固件的风险。

本库中的 App 与主题包针对 368G `V2.26.11.30` THEME1 制作；**不要把它们用于 26 款或其它车型**。  
自动化结构检查只能证明 tar 与二进制格式符合约定；它不能检查 `updateFile.sh` 的实际行为，不构成安全认证或签名验证，也不能替代真机验证。只应导入自己制作或可信来源的主题包。

## 免责声明

本项目及其随附的 App、主题制作 SDK、主题包和文档为非官方第三方工具，与升仕（ZONTES）及其关联公司不存在隶属、授权或背书关系；文中出现的车型、固件、商标和名称归各自权利人所有。

上述文件按“现状”提供，不附带任何明示或暗示的担保，包括但不限于适销性、特定用途适用性、准确性、稳定性、兼容性、不中断运行或无错误。作者及贡献者不保证这些文件适用于你的设备、固件或使用场景。

刷机、安装主题或使用 SDK 可能导致仪表异常、显示错误、功能失效、数据丢失、设备损坏或保修失效。你应确保自己有权操作相关设备，并在使用前核对车型、固件与界面风格，自行备份、保持供电稳定并具备恢复能力。你需自行判断并承担使用本项目的全部风险。

下载、安装、刷入或使用任一文件，即表示你已阅读、理解并同意本声明；如不同意，请立即停止使用并删除相关文件。本声明不排除或限制依据适用法律不能排除或限制的责任。

## 2. 版本与交付物

| 组件 | 版本 | 下载路径 | 用途 |
|---|---|---|---|
| Android App | 1.4.1 / 123 | [`app/ZontesOta-v1.4.1.apk`](../app/ZontesOta-v1.4.1.apk) | 连接仪表、导入主题、刷入、恢复原版 |
| SDK 普通包 | 1.3.2 | [`sdk/zontes-theme-maker-v1.3.2.zip`](../sdk/zontes-theme-maker-v1.3.2.zip) | 有项目 runtime 时使用 |
| SDK portable 包 | 1.3.2 | [`sdk/zontes-theme-maker-v1.3.2-portable.zip`](../sdk/zontes-theme-maker-v1.3.2-portable.zip) | 没有项目仓库时使用；内含最少运行环境 |
| ZERO2 | 动态主题 | [`themes/JC_368G_V2.26.11.30_ZERO2.tar`](../themes/JC_368G_V2.26.11.30_ZERO2.tar) | 直接导入 App 的动态主题 |
| READY2 | 动态主题 | [`themes/JC_368G_V2.26.11.30_READY2.tar`](../themes/JC_368G_V2.26.11.30_READY2.tar) | 直接导入 App 的动态主题 |

完整校验值见 [`SHA256SUMS.txt`](../SHA256SUMS.txt)，打包好的下载文件也可从 [GitHub Releases](https://github.com/1Linsx/zontes-368g-app-theme-kit/releases) 获取。可以用以下命令核对：

```powershell
Get-FileHash .\app\ZontesOta-v1.4.1.apk -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

如果通过 `git clone` 获取，建议先安装 Git LFS，否则 `*.apk`、`*.zip`、`*.tar` 可能只得到指针文件：

```powershell
git lfs install
git clone https://github.com/1Linsx/zontes-368g-app-theme-kit.git
```

## 3. ZERO2 / READY2 效果

以下图片由主题自带渲染脚本生成，是 1280×720 的静态预览，不是实机照片。

| ZERO2 | READY2 |
|---|---|
| ![ZERO2](../themes/previews/ZERO2.png) | ![READY2](../themes/previews/READY2.png) |

- **ZERO2**：赛道化暗底；琥珀色转速区/红色红区；七段切条风格的巨型车速；下方面板显示 ODO、FUEL、TEMP、RIDE MODE、胎压/电压/小计里程等信息。
- **READY2**：KISKA/KTM 风格；深色底、KTM 橙色转速带、READY TO RACE；左侧 RIDE MODE 大卡，底部 RANGE/COOLANT/TRIP 与车辆信息。

这两个包是**已经制作完成的动态主题包**，不需要用 SDK 重新构建。它们不是主题源码工程。

## 4. App 使用步骤

### 4.1 安装

1. 把 [`ZontesOta-v1.4.1.apk`](../app/ZontesOta-v1.4.1.apk) 复制到 Android 7.0+ 手机。
2. 允许浏览器/文件管理器“安装未知来源应用”。
3. 安装并打开 **ZONTES OTA**。首次冷启动会显示刷机风险提示，点“我已了解，继续”后才能进入首页。
4. 不要卸载旧版 App；同一签名的 v1.3.x / v1.4.x 可覆盖升级，主题库会保留在 App 私有目录中。

### 4.2 连接仪表

1. 仪表停留在能显示二维码的页面，并设置为 **THEME1 / 公制**。THEME1 是原厂界面风格，画面见本手册开头的配图。
2. 手机可选两种方式连接仪表热点：
   - 点 App 底部 **`连接`**，扫码二维码，由 App 解析 SSID / 密码并请求连接；
   - 或先在手机系统 Wi‑Fi 中手动连接仪表热点。
3. 关闭移动数据或“WLAN 助理/智能切换”以免手机走蜂窝网络。
4. 回到 App，在首页连接卡点 **`重新探测`**，完成 `192.168.3.1:8081` 握手。
5. 关注 App 的兼容性提示。若诊断未通过/机型未登记，App 会要求额外确认；请先阅读提示，不要盲目强制发送。

> Theme Hub 热切换使用独立的 `8082` 端口；需要仪表端已经安装通用 Hub。日常单主题刷入只需要 `8081`。

### 4.3 导入 ZERO2 / READY2

1. 把 `JC_368G_V2.26.11.30_ZERO2.tar` / `..._READY2.tar` 放到手机可访问的位置。
2. 点首页 **`＋ 导入主题包（可多选）`**，选择这两个 tar。
3. App 会识别并保存到私有主题库，重启/覆盖安装 App 后仍保留；卸载 App 或清除数据会删除。
4. 主题卡会自动出现；ZERO2 / READY2 的名称和预览由 App 内置识别与海报提供。

> 不要随意改 tar 文件名。App 按 tar 内容和文件名判断内置主题；改成任意名字时可能被归为自定义主题，卡片名称和预览也会不同。

### 4.4 刷入一个主题（最简单）

1. 在主题区点击选中 **ZERO** 或 **READY** 卡片。
2. 点 **`刷入单主题包 →`**；出现深色确认框后，阅读内容并点“继续”。
3. App 会读取 tar 并做单主题结构检查，显示实际大小、SHA-256 和将发送的 32 字节文件名；随后弹出“发送准备完成”。点 **`开始升级`**。
4. 等待 `8081` 发送完成。App 返回完成且仪表断开后，仪表会执行 `updateFile.sh` 并重启/刷新界面。
5. 发送期间保持屏幕点亮和 App 在前台。若进入 MCU 升级画面，不要断电。

当前 App v1.4.1 中，发送前会重新核对升级包大小和 SHA-256；握手必须为 71 字节，完成响应必须是 `00 01 04 4A 43`，等待完成确认的 Socket 超时为 60 秒。上行首握手等待 12 秒；若返回 0 字节或不足 71 字节，会关闭该连接、等待 2 秒后自动重连重试一次，日志会显示每次实际等待的毫秒数。上传由进程级会话管理：旋转后新界面会重新附着进度，上传期间阻止返回，不能并行开启第二条 8081 上传。探测、选包或上传进行中时，底部“连接”不会重新启动扫码；到达的旧扫码结果会被忽略，避免替换正在使用的 Wi-Fi 请求。

单主题刷入会替换仪表上的 `/usr/lib/eva/libeva_theme.so`，并覆盖已有的 Theme Hub 热切换状态。它适合先验证主题、或不需要多主题热切换的场景。

### 4.5 自定义 Hub（可选，多主题热切换）

1. 同时导入 ZERO2、READY2，以及你需要的其它单主题包。
2. 在首页的自定义 Hub 区勾选 **1–3 个**主题，点 **`生成并刷入自定义 Hub`**。
3. 阅读确认框后点“生成并选择”；App 会生成 Hub tar 并做结构检查，然后仍需要点 **`开始升级`** 才真正刷入。
4. 刷入成功后，重新连接/探测，App 会通过 `8082` 读取 Hub 已安装主题列表。
5. 在卡片上发起热切换；仪表车速必须为 **0**，仪表返回 `OK` 后生效。

Hub 兼容性检查在后台执行。升级后首次打开时，已勾选主题会保留；每项显示“正在检查兼容性…”期间不能生成 Hub，检查完成后再决定可加入或移除。之前版本的勾选记录不会因检查尚未完成而被清空。

限制：自定义 Hub 最多 3 个主题；单主题刷入会覆盖 Hub。具体协议与字段可在 App 日志中查看。

### 4.6 恢复原版 THEME1

在 App 的主题区点 **`原版 THEME1`**，按同样的“选择 → 开始升级”流程发送内置的恢复包。恢复包不是主题，不会被主题预检拦截。恢复后仪表回到本手册开头配图所示的原厂 THEME1 界面。

### 4.7 诊断入口（按诊断包显示）

从 App v1.3.8 起，以下两个入口**默认不显示**：

- `诊断下载：8083（App 内，保持前台）`
- `检查已下载 Launcher（24款结构指纹）`

只有主题库里导入了诊断/恢复类包（如 `DIAG26`、`RESTORE`、26 款的 `DIAG`/`OFF`）后才会出现；删除最后一个诊断包后自动隐藏。本库不包含诊断包，正常使用 ZERO2/READY2 不需要它们。

`兼容性诊断（判断是否支持刷入）` 是另一项独立功能，始终可用。

### 4.8 App 使用流程

```mermaid
flowchart TD
    A["安装 App v1.4.1"] --> B["连接仪表热点：底部「连接」扫码或系统 Wi‑Fi"]
    B --> C["首页连接卡「重新探测」完成 8081 握手"]
    C --> D["＋ 导入主题包（可多选）"]
    D --> E["导入 ZERO2 / READY2 tar"]
    E --> F["选择主题卡：刷入单主题包"]
    F --> G["确认后点「开始升级」"]
    G --> H["等待发送完成，仪表重启"]
    H --> I["查看主题效果"]
    E --> J["可选：勾选 1–3 个主题，生成并刷入自定义 Hub"]
    J --> K["后续在卡片上热切换（车速必须为 0）"]
```

## 5. Theme Maker SDK 使用

### 5.1 两个包的区别

| 包 | 是否包含运行环境 | 适用场景 |
|---|---|---|
| `zontes-theme-maker-v1.3.2.zip` | 否 | 工作区已有 `eva_theme/dist/*_EVA1/2.tar`、`toolchain/zig`、`toolchain/qt_headers` |
| `zontes-theme-maker-v1.3.2-portable.zip` | 是 | 没有原项目仓库；释放后即可独立生成、编译、打包主题 |

portable 包约 115 MB，里面是 **EVA1/EVA2 包装壳、Zig、Qt 头文件和当前 skill**，不是旧主题视觉素材。SDK 运行时仍需要外部 Python 3.10+；资产与 Pillow 预览需要 Pillow。

### 5.2 给 Agent 使用

SDK zip 就是一个 `zontes-theme-maker` skill 目录：

- 普通包解压后包含 `SKILL.md`、`scripts/`、`starter_theme/`、`references/` 等。
- 可把它放进 Agent 的 skills 目录（例如 `%USERPROFILE%\.dsh\skills\`），然后让 Agent 读取 `SKILL.md`。
- 没有项目仓库时，让 Agent 用 portable 包，先执行 `scripts/bootstrap_workspace.py`。
- 工具本身只提供通道：数据/hook/资产格式/编译/tar/校验；设计方向由使用者或设计输入提供。旧主题只在 `references/optional/` 作为可选工程参考。

### 5.3 手动新建主题

以下命令假设从本仓库根目录开始，且已解压 portable 包：

```powershell
Expand-Archive -LiteralPath .\sdk\zontes-theme-maker-v1.3.2-portable.zip `
  -DestinationPath .\sdk-unpacked

python .\sdk-unpacked\zontes-theme-maker\scripts\bootstrap_workspace.py `
  --dest .\zontes-work

Set-Location .\zontes-work

python .\skills\zontes-theme-maker\scripts\new_theme.py `
  --slug mytheme --display-name MYTHEME
```

`new_theme.py` 会生成可编译的中性 starter：占位画面、4 组字形、18 个状态图标、生成脚本、Pillow 预览脚本与自检。

```powershell
# 第一次生成资产与预览
python .\mytheme_theme\make_mytheme_assets.py
python .\mytheme_theme\mytheme_render.py
```

此时 `mytheme_theme\preview\` 会出现预览图，并生成 480×270 的 `theme_preview.webp`。它只是占位，不代表最终设计。

### 5.4 替换成自己的设计

需要改的主要是：

- `src\<slug>_renderer.inc`：QPainter 绘制逻辑；
- `make_<slug>_assets.py`：背景、HUD、字形图集、图标生成；
- 如确需新增字段派生值，改 `src\<slug>_theme.cpp`，但保留 hook、数据读取、回退与 heartbeat；
- 预览脚本/README。

约束：

- 数据只从 `fill_values()` 来；368G 没有档位、氮气、H 档等字段，不要造信号。
- 运行时只读取 `assets/` 的 raw `.rgb/.rgba`；不依赖系统字体或 PNG。
- 静态包带 `payload/static_mode`，动态包不带；tar 内库名固定为 `payload/lib/libeva_theme.so`。
- 所有 raw 资产文件名都带 `<slug>_` 前缀，逻辑 group/icon 名可保持 `b_speed`、`tire` 等。SDK v1.3.2 的 starter 已自动处理，避免多个新主题在自定义 Hub 中同名冲突。
- 设计完成后重新生成资产、预览、编译、打包。缺少步骤时改用完整 `make_theme_package.py` 流程。

### 5.5 编译、打包、技术校验

```powershell
# 一条命令：AArch64 编译 → 静态/动态 tar → 校验
python .\skills\zontes-theme-maker\scripts\make_theme_package.py `
  --theme-dir .\mytheme_theme --slug mytheme --display-name MYTHEME

# 主题自己的自检
python .\mytheme_theme\selftest.py
```

产物：

```text
mytheme_theme\dist\JC_368G_V2.26.11.30_MYTHEME1.tar   # 静态验证包
mytheme_theme\dist\JC_368G_V2.26.11.30_MYTHEME2.tar   # 动态正式包
mytheme_theme\libmytheme_theme.so
```

把动态包 `...MYTHEME2.tar` 导入 App 即可。`...1.tar` 只用于静态排障/验证。

从 v1.3.1 起，`preview/theme_preview.webp` 存在时会自动作为 `payload/theme_preview.webp` 嵌入两个 tar；App v1.3.4+ 对第三方主题优先读取这张海报，避免仅靠 raw `bg + hud` 时缩略图发黑。

### 5.6 SDK 流程图

```mermaid
flowchart LR
    A["portable SDK zip"] --> B["bootstrap_workspace.py"]
    B --> C["new_theme.py"]
    C --> D["替换美术 / 渲染器"]
    D --> E["生成资产 + 480×270 海报"]
    E --> F["make_theme_package.py"]
    F --> G["静态/动态 tar + VALIDATION OK"]
    G --> H["App 导入动态 tar"]
    H --> I["刷入仪表或加入自定义 Hub"]
```

## 6. 常见问题

### App 不能导入 tar？

- 确认选择的是本库或 SDK 生成的主题 tar，不是 ZIP/APK。
- App v1.3.5+ 会做 AArch64、唯一 `paint_hook`、EVA 包装成员、背景/HUD 尺寸等结构检查；v1.4.0 起 Hub 也必须包含 AArch64 Hub 渲染器、主题模块和唯一钩子，并拒绝链接/特殊条目、重复条目或路径穿越。失败时看日志中的“主题包结构检查失败”或“Hub 结构检查失败”原因。
- v1.3.7 起，`DIAG26/RESTORE/OFF` 等诊断/恢复包会被识别为诊断工具包并允许导入；请不要用它替代主题包刷主题。

### 开始升级提示“握手数据不完整（实际 0 字节）”？

- 该失败发生在发送文件头和任何升级数据之前，仪表里的固件、Launcher 和已有主题不会被写入；可以先重试。
- 先看日志里的“握手返回 0 字节（等待 … ms）”。如果等待接近 12000 ms，就是仪表在该连接上没有及时返回 71 字节；如果只有几百毫秒，是对端立即关闭了连接。
- App v1.4.0 把上行首握手等待从旧版的有效约 8 秒缩到 6 秒，可能导致 8081 探测成功、但紧接着升级握手返回 0 字节。v1.4.1 已恢复为 12 秒并自动重连重试一次。
- 若 v1.4.1 两次都失败，请保存日志和扫码/探测结果，不要连续快速点击“开始升级”；先重新探测或在手机系统 Wi‑Fi 中重连热点后再试。

### 看不到“诊断下载 / 检查 Launcher”？

这是正常的。App v1.3.8+ 只有导入诊断/恢复包后才显示这两个按钮。先导入诊断包（本库未包含）。

### 主题卡预览发黑？

- App v1.3.4+ 读取 tar 内 `payload/theme_preview.webp`（或 `.png`）。
- ZERO/READY/EVA 等内置主题由 App 自带官方海报。
- 旧第三方主题没有海报时仍回退到 `bg + HUD`，暗色主题可能仍偏暗；用 SDK v1.3.2 重新生成并重新打包，或由主题作者提供 480×270 海报。

### 多个新主题加入 Custom Hub 报“主题资源文件名冲突”？

使用 SDK v1.3.2 生成主题；新 starter 的所有 raw 资产文件名带 slug 前缀。旧主题不会自动改名，需要重建/重命名资产文件。

### 新主题在 Hub 里无法热切换？

- 必须先生成并刷入包含它的自定义 Hub；单主题刷入不提供多主题热切换。
- 热切换要求仪表车速为 0。
- 自定义 Hub 最多 3 个主题。

### ZERO2 / READY2 的预览图和仪表不一样？

预览图是主题渲染脚本的静态样例，车机实时数据、状态灯、模式等会随车辆变化。实际显示以仪表为准。

### Git clone 后 APK/ZIP/TAR 很小，打不开？

安装 Git LFS 后执行 `git lfs pull`，或直接从 GitHub 文件页下载对应文件。

### App 右上角版本号？

App v1.3.6+ 从已安装 APK 的 `versionName` 读取，因此本库 APK 应显示 **V1.4.1**。如果仍显示旧版本，说明安装的是旧 APK。

## 7. 校验与源码边界

本库仅包含：

- App 可安装 APK；
- SDK 普通包与 portable 包（各自内含文档、脚本、starter，portable 另含最少 runtime）；
- ZERO2、READY2 动态 tar；
- 说明文档与预览图。

不包含：release 签名密钥、密码、完整 App/SDK 源码工程、历史失败包、诊断包或其它未列出的主题。

ZERO2 / READY2 源码与其它主题的完整定义请以其原项目为准；本库按交付物发布，不承诺公开源码。  
关于固件匹配、实机表现和风险，请以你的实际设备与刷机前提示为准。
