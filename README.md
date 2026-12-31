# ZONTES 368G · App + Theme Maker SDK

<p align="center">
  <img src="docs/images/app-icon.png" width="140" alt="ZONTES OTA Gauge-Z icon">
</p>

> 升仕 JC_368G · 固件 `JC_368G_V2.26.11.30` · 仪表风格 `THEME1` · 分辨率 1280×720  
> 使用前请阅读免责声明与刷机风险提示，并确认车型、固件与 THEME1 设置。

本库包含四个正式交付物：

1. ZontesOta Android App **v1.4.1**
2. `zontes-theme-maker` 主题制作 SDK **v1.3.2**（普通包与 portable 包）
3. `ZERO2` 动态主题包
4. `READY2` 动态主题包

> App 是发送端，不是主题包本身。`ZERO2` / `READY2` 需要先导入 App，再由 App 刷入仪表；不需要修改 APK。

## 先弄清：THEME1 是原厂界面风格，不是主题包

**THEME1 是 368G 仪表“界面风格”菜单中的原厂显示模式**，也就是本库所说的“原版 THEME1”。它不是 `ZERO2` / `READY2`，也不是 SDK 生成或可下载的主题包。仪表原厂界面风格还包括 SPORT、WILD、COZY、EC 等。

App 的主题引擎通过 `UItheme1::paint` 接管 **THEME1 的绘制槽位**。所以刷入 ZERO2 / READY2 或使用 Theme Hub 前，必须先把仪表界面风格选为 **THEME1**，并把显示单位设为**公制**。刷入后仪表显示的是 ZERO2 / READY2 主题画面，但底层仍然由 THEME1 槽位被接管；把界面切换回 SPORT / WILD / COZY / EC 等其它原厂风格，主题覆盖不会生效。

![原厂 THEME1 参考画面](docs/images/THEME1-stock.png)

*原厂 THEME1 参考画面（1280×720）。这是原厂界面，不是 ZERO2 / READY2 的预览，也不是刷入主题后的画面。*

## 下载清单

| 组件 | 版本 | 文件 | 大小 |
|---|---|---|---:|
| Android App | 1.4.1 / versionCode 123 | [`app/ZontesOta-v1.4.1.apk`](app/ZontesOta-v1.4.1.apk) | 5,646,585 字节 |
| 主题制作 SDK（普通包） | 1.3.2 | [`sdk/zontes-theme-maker-v1.3.2.zip`](sdk/zontes-theme-maker-v1.3.2.zip) | 1,083,501 字节 |
| 主题制作 SDK（portable 离线包） | 1.3.2 | [`sdk/zontes-theme-maker-v1.3.2-portable.zip`](sdk/zontes-theme-maker-v1.3.2-portable.zip) | 115,489,153 字节 |
| ZERO 动态主题 | ZERO2 | [`themes/JC_368G_V2.26.11.30_ZERO2.tar`](themes/JC_368G_V2.26.11.30_ZERO2.tar) | 12,912,640 字节 |
| READY 动态主题 | READY2 | [`themes/JC_368G_V2.26.11.30_READY2.tar`](themes/JC_368G_V2.26.11.30_READY2.tar) | 14,305,280 字节 |

完整 SHA-256 见 [`SHA256SUMS.txt`](SHA256SUMS.txt)。仓库中的 APK、ZIP、TAR 使用 Git LFS 存储。打包好的下载文件也发布在 [GitHub Releases](https://github.com/1Linsx/zontes-368g-app-theme-kit/releases)。

## 效果预览

下列是主题自带渲染脚本生成的 1280×720 预览，不是实机照片；实际画面以仪表和主题包版本为准。

| ZERO2（预览） | READY2（预览） |
|---|---|
| ![ZERO2 preview](themes/previews/ZERO2.png) | ![READY2 preview](themes/previews/READY2.png) |
| 赛道化暗底、琥珀转速区、大号速度数字 | KISKA/KTM 风格、橙色转速带、READY TO RACE |

## 最快上手：用 App 刷入 ZERO2 / READY2

1. 在 Android 7.0+ 手机上安装 [`ZontesOta-v1.4.1.apk`](app/ZontesOta-v1.4.1.apk)。首次启动会显示刷机风险提示。
2. 仪表界面风格选择 **THEME1**（原厂模式，见上文配图），显示单位设为**公制**；手机连接到仪表热点（也可在 App 内扫码连接/探测）。
3. 打开 App，在首页连接卡完成 `8081` 握手；有“兼容性诊断”提示时先确认通过或自行评估风险。
4. 点 **`＋ 导入主题包（可多选）`**，选择 `ZERO2.tar` 与/或 `READY2.tar`。**建议保持原文件名**，App 才能识别为内置主题并给出正确卡片预览。
5. 在主题卡中选中 ZERO 或 READY，点 **`刷入单主题包 →`**；确认后点 **`开始升级`**。单主题刷入会覆盖已有的 Theme Hub 热切换。
   - 如果只想做一次性试用，先用这一条即可。
6. 等待发送完成与仪表重启。升级过程中不要断开 Wi-Fi、锁屏或退出 App，并保持供电。

### 想做多主题热切换

同时导入 ZERO2 和 READY2 后，可在首页自定义 Hub 区勾选已导入主题（最多 3 个）→ `生成并刷入自定义 Hub` → `开始升级`。之后可在主题卡上热切换；仪表车速必须为 0，且需要仪表端已安装通用 Hub。细节与排障见[使用手册](docs/GUIDE.md)。

```mermaid
flowchart LR
    A["安装 App v1.4.1"] --> B["连接仪表热点 / 扫码"]
    B --> C["探测仪表 8081"]
    C --> D["导入 ZERO2 / READY2 tar"]
    D --> E["选中主题卡"]
    E --> F["刷入单主题包 → 开始升级"]
    F --> G["仪表重启并生效"]
```

## 最快上手：SDK 制作新主题

- **没有项目仓库时使用 portable 包**：`zontes-theme-maker-v1.3.2-portable.zip` 内含 EVA1/EVA2 包装壳与 Zig/Qt 工具链。
- **已有项目运行时时使用普通包**：普通包只含文档、脚本和中性 starter，需要工作区已有 `eva_theme/dist/` 与 `toolchain/`。
- 需要 Python 3.10+；资产生成与预览需要 Pillow。portable 包不内嵌 Python/Pillow。

```powershell
# 1. 解压便携包
Expand-Archive -LiteralPath .\sdk\zontes-theme-maker-v1.3.2-portable.zip `
  -DestinationPath .\sdk-unpacked

# 2. 释放最小运行环境
python .\sdk-unpacked\zontes-theme-maker\scripts\bootstrap_workspace.py `
  --dest .\zontes-work

# 3. 生成中性 starter（不是最终设计）
Set-Location .\zontes-work
python .\skills\zontes-theme-maker\scripts\new_theme.py `
  --slug mytheme --display-name MYTHEME

# 4. 按自己的设计替换资产/渲染器后，重生资产与预览
python .\mytheme_theme\make_mytheme_assets.py
python .\mytheme_theme\mytheme_render.py

# 5. 编译、打静态/动态 tar、做技术校验
python .\skills\zontes-theme-maker\scripts\make_theme_package.py `
  --theme-dir .\mytheme_theme --slug mytheme --display-name MYTHEME
```

最终交付包在 `mytheme_theme\dist\`；将动态包 `...MYTHEME2.tar` 导入 App 即可。完整参数、资产接口和常见问题见[详细使用手册](docs/GUIDE.md)。

```mermaid
flowchart TD
    A["SDK zip"] --> B{"是否有原项目 runtime?"}
    B -- "否（portable）" --> C["bootstrap_workspace.py"]
    B -- "是" --> D["直接在工作区使用"]
    C --> E["new_theme.py"]
    D --> E
    E --> F["替换 Art / Renderer"]
    F --> G["生成资产 + 预览"]
    G --> H["make_theme_package.py"]
    H --> I["静态 + 动态 tar + 技术校验"]
    I --> J["App 导入 tar"]
```

## 版本要点

- **App v1.4.1**：修复 v1.4.0 把上行握手 Socket 等待从约 8 秒缩短到 6 秒的回归。现在首握手等待 12 秒，返回 0/不足 71 字节时关闭连接、等待 2 秒后自动重试一次，并在日志显示等待耗时；完成确认仍为 60 秒。同时修复后台 Hub 检查未完成时误清空已勾选主题、非主动退出时过早释放 Wi-Fi 请求、操作中仍可重新扫码替换网络请求的问题，并重新校验了现有主题/Hub/诊断样本。其它 v1.4.0 修复保留。
- **App v1.4.0**：上传会话提升为进程级，旋转/返回不再能启动第二条并行上传；发送前重新核对大小与 SHA-256，握手/完成响应严格校验，完成确认等待修复为 60 秒；统一生成不超过 32 字节的发送文件名；Android 12/13 权限修正；Hub 导入增加专用结构检查；二维码密码不再写日志；Hub 扫描、命令互斥、诊断下载上限和网络回调生命周期均已加固。结构检查仍不能验证或担保 `updateFile.sh` 的实际行为。
- **App v1.3.9**：统一深色弹窗风格；版本角标动态读取已安装 APK；内置主题卡显示官方预览，支持第三方主题随包海报；诊断/恢复包可正常导入，诊断下载与 Launcher 检查按钮只在导入诊断包后显示。
- **SDK v1.3.2**：中性 starter 不绑定任何设计方法/旧主题视觉；raw 资产文件名按 slug 前缀化，多个新主题可安全合并进 App 自定义 Hub；支持在 tar 内嵌 480×270 卡片海报。
- **ZERO2 / READY2**：可直接导入 App 的动态主题包，适用于 `JC_368G_V2.26.11.30 / THEME1 / 1280×720`。不要破坏原文件名，否则 App 可能把它当作自定义主题。

## 文档与校验

- [详细使用手册 docs/GUIDE.md](docs/GUIDE.md)：从安装、连接、导入、刷入，到 SDK 建主题、打包、排障的完整说明。
- [SHA256SUMS.txt](SHA256SUMS.txt)：本次发布文件的 SHA-256。
- [themes/previews/](themes/previews/)：ZERO2 / READY2 效果预览图。

```powershell
# 校验某个下载文件
Get-FileHash .\app\ZontesOta-v1.4.1.apk -Algorithm SHA256
```

## 范围与风险

- 仅面向 **升仕 JC_368G、Launcher/Firmware `V2.26.11.30`、THEME1、1280×720**。其它车型/固件（包括 26 款）不要套用本库的固定地址或主题包。
- **刷机有风险**：App 的风险提示不能免除供电、连接、误刷或数据损失责任。首次使用前请阅读 App 风险提示，确认车型/固件/主题设置，保持供电稳定。
- 单主题刷入会替换 `/usr/lib/eva/libeva_theme.so` 并覆盖 Theme Hub；原版 THEME1 可随时通过 App 恢复。
- 本库未包含 release 签名密钥、密码或 App/SDK 的源码工程；只发布可安装/可运行产物与说明。
- App 的结构检查只验证 tar 和 AArch64/hook 等结构约束，不检查 `updateFile.sh` 的实际行为，不构成签名验证或安全认证。只应导入自己制作或可信来源的主题包。
- `ZERO2`、`READY2` 的预览图是主题自带渲染脚本的预览；App 和主题包的最终显示效果仍建议在设备上确认。

## 免责声明

本项目及其随附的 App、主题制作 SDK、主题包和文档为非官方第三方工具，与升仕（ZONTES）及其关联公司不存在隶属、授权或背书关系；文中出现的车型、固件、商标和名称归各自权利人所有。

上述文件按“现状”提供，不附带任何明示或暗示的担保，包括但不限于适销性、特定用途适用性、准确性、稳定性、兼容性、不中断运行或无错误。作者及贡献者不保证这些文件适用于你的设备、固件或使用场景。

刷机、安装主题或使用 SDK 可能导致仪表异常、显示错误、功能失效、数据丢失、设备损坏或保修失效。你应确保自己有权操作相关设备，并在使用前核对车型、固件与界面风格，自行备份、保持供电稳定并具备恢复能力。你需自行判断并承担使用本项目的全部风险。

下载、安装、刷入或使用任一文件，即表示你已阅读、理解并同意本声明；如不同意，请立即停止使用并删除相关文件。本声明不排除或限制依据适用法律不能排除或限制的责任。

## 仓库结构

```text
zontes-368g-app-theme-kit/
├─ README.md
├─ SHA256SUMS.txt
├─ app/
│  └─ ZontesOta-v1.4.1.apk
├─ sdk/
│  ├─ zontes-theme-maker-v1.3.2.zip
│  └─ zontes-theme-maker-v1.3.2-portable.zip
├─ themes/
│  ├─ JC_368G_V2.26.11.30_ZERO2.tar
│  ├─ JC_368G_V2.26.11.30_READY2.tar
│  └─ previews/
│     ├─ ZERO2.png
│     └─ READY2.png
└─ docs/
   ├─ GUIDE.md
   └─ images/
      ├─ app-icon.png
      └─ THEME1-stock.png
```
