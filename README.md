# Madrid2flip（小米 18 背屏移植模块）

面向 **Xiaomi MIX Flip 2 (`bixi`, HyperOS 4 / Android 17)** 的独立 Xposed 模块，将小米 18 (`madrid`) 背屏中心（`com.xiaomi.subscreencenter`）完整移植到 MIX Flip 2 外屏运行。

> **前置依赖（配套系统资源模块）**
> 仅安装 LSPosed 模块无法点亮小米 18 背屏，请先在 KernelSU / Magisk 中刷入配套的小米 18 背屏系统资源模块（`madrid_subscreen_port_v1.0.1.zip`，用于挂载 `/product/app/subscreencenter`、`/product/media/rearscreen`、`/product/etc/precust_theme/theme/.data`），并授予本应用 Root 权限。安装包与配套资源模块均可在 [Releases 页面](https://github.com/Aragamiz/Madrid2flip/releases) 直接下载；本仓库源码仅包含 Xposed 适配模块本身。
>
> **挂载环境提示**：KernelSU 环境下必须先安装并启用 **Magic Mount RS**（或 `meta-overlayfs`）元模块与 **Zygisk Next**，再刷入 `madrid_subscreen_port_v1.0.1.zip`；`v1.0.1` 刷入脚本已内置元模块检测与用户版残留自动清理。

## 核心特性（v2.0.4）

- **多场景自由唤起与退出**
  - **指纹键轻拍两下**：支持展开态、半展开态以及合盖解锁进外屏桌面后轻拍两下侧边指纹键快速开关小米 18 背屏（支持系统快捷手势原生菜单注入与开机防重置持久化）；
  - **展开 / 半折桌钟 / 弯折支架模式**：支持展开自动开启、半折（`~90°`）自动开启、控制中心「小米18背屏」快捷磁贴；新增 **弯折支架模式**（半展开时自动熄灭内屏、只亮背屏当桌面支架展示壁纸，展开/合盖/关闭开关立即恢复内屏）；
  - **多种退出与双击隔离保护**：合盖背屏支持「直接息屏直达 AOD（默认，零闪屏）」「回原厂锁屏」「回外屏桌面」三档退出；新增 **「双击背屏关闭/息屏」开关** 与 **原生 `goToSleep` 隔离**（展开态双击仅关闭背屏、不再连带锁死内屏，也可彻底关闭双击息屏防误触）。
- **显示、视口与动效适配**
  - **双摄对齐半屏 ↔ 原厂全屏视口无缝切换**：默认按 MIX Flip 2 双摄挖孔精准对齐 `1208×738` 背屏视口，下半屏可选纯黑 OLED 熄灭或实时 `PixelCopy` 采样毛玻璃延展背板（支持首帧磁盘缓存与 `TransitionDrawable` 交叉淡化）；开启「背屏全屏模式（原厂视口）」可满铺 `1208×1392` 展示自定义照片/视频壁纸，切换自动重载并带平滑淡入淡出动画；新增 **「唤起背屏时隐藏状态栏」** 开关，可自由选择沉浸隐藏或保留顶部系统状态栏；
  - **翻转 / 弯折双摄避让三档可选**：支持重力 `0°/180°` 倒置旋转与半折自动固定摄像头朝下、内容朝上，提供「贴左避让」「居中满幅」「关闭翻转」三档避让方式；
  - **防误触与屏幕保护**：内置 **背屏触摸锁定**（展开态拦截外屏触摸且在 WMS 层阻止抢占焦点，打字时不收起内屏输入法，弯折支架模式下自动放行触摸）、三档防烧屏位移（原厂 AOD / 平衡 / 积极大幅）、无操作超时自动息屏、后置接近传感器原始流（`33171124`）平放桌面自动息屏。
- **官方背屏个性化增强（主题商店）**
  - **半屏 / 全屏双分区与真实比例预览**：官方「相册轮播」「壁纸与签名」拆分为 **半屏**（`1208×738` 预览裁切）与 **全屏**（`1208×1392` 预览裁切）两组独立模块，选图调图所见即所得；
  - **解锁视频与 Live 实况图 + 四档播放模式**：解锁官方相册选择器直接选择图片、视频与 Live 动图，模块内提供「循环」「点击重播」「亮屏一次」「仅播一次」四档播放模式；
  - **原厂体验修复**：独立后置光感自动亮度（5 档精细倍率 + 亮度上限保护）、解锁 AI 应用卡社区广场与 Lumi 语音对话、自动隐藏 Flip 2 硬件不支持的「背屏息屏显示」与「背屏截屏」入口、官方新手引导左滑相机步骤支持轻点直接跳过。
- **环境自检与一键诊断**
  - **全链路开机/启动自检**：自动检测 **Zygisk Next**、KernelSU 元模块（`Magic Mount RS` / `meta-overlayfs`）、用户版 `com.xiaomi.subscreencenter` 残留（支持一键卸载清理）、`/product/media/rearscreen` 资源挂载及 Root 授权状态并弹窗引导修复；
  - **一键导出调试日志**：控制面板底部提供「一键导出调试日志」与「实时环境诊断」，可将系统信息、KSU 模块、`madrid_*` 配置、LSPosed 与 `logcat` 触摸调度日志导出到 `/sdcard/Download/`。

## 安装与使用步骤

1. 先在 **KernelSU / Magisk** 中安装并启用 **Magic Mount RS**（或 `meta-overlayfs`）与 **Zygisk Next**，确认生效后再刷入 **`madrid_subscreen_port_v1.0.1.zip`** 并重启手机；
2. 安装本模块 APK（`io.github.aragamiz.madrid2flip_v2.0.4.apk`），在 **LSPosed** 中启用并**务必勾选下方全部 7 个推荐作用域（尤其是 `com.xiaomi.subscreencenter`）**；
3. 在 **KernelSU** 超级用户列表中授予「Madrid(小米18)背屏移植flip2」Root 权限，重启一次手机使 `system_server` Hook 生效；
4. 打开模块 App，顶部状态横幅实时同步引擎/背屏状态、半屏/全屏视口、背面触摸状态及背面光感与接近传感器状态（缺少依赖或权限时会自动弹窗引导），通过「背屏引擎开关」「背屏显示开关」即可随时启停；在「系统设置 → 个性背屏」即可自定义半屏/全屏相册轮播、签名、萌宠与 AI 应用卡。

## 常见问题排查（必看）

- **提示未检测到 KSU 背屏模块 / 系统里找不到 `com.xiaomi.subscreencenter`**：
  - 必须**先安装并启用 Magic Mount RS（或 `meta-overlayfs`）与 Zygisk Next**，再刷入 `madrid_subscreen_port_v1.0.1.zip` 并重启；
  - 如果此前手动安装过用户版 `com.xiaomi.subscreencenter` APK（位于 `/data/app/`），会遮蔽系统挂载版导致白屏无权限；`madrid_subscreen_port_v1.0.1.zip` 与模块自检均已支持自动清理用户版残留，清理后重启即可。
- **已挂载背屏模块，但开启背屏瞬间闪退 / 白屏 / 触摸锁定无效**：
  - 首先请检查 **LSPosed 作用域是否已勾选背屏（`com.xiaomi.subscreencenter`）**（如列表隐藏了系统应用请先开启“显示系统应用”，清理或重装模块后也请重新检查勾选）并重启；
  - **如勾选后仍有白屏问题**：请在 **KernelSU → 超级用户 → 背屏（`com.xiaomi.subscreencenter`）→ App Profile 选择「自定义」→ 关闭「卸载模块」**（避免 KernelSU / Zygisk Next 卸载已挂载的资源，同时也能帮助导出完整日志 debug）；若安装了月虹隐藏（`YH_YC`）、悲伤压缩包（`bszip`）等环境隐藏模块，也请将 `com.xiaomi.subscreencenter` 放行。
- **如无法跳过新手引导 / 反复弹出教程**：
  - 请尝试**卸载并重装模块**（确认 LSPosed 作用域勾选完整并重启后），进入背屏后**一次性完整走完新手引导流程**（引导期间不要中途息屏或平放桌面触发贴桌防误触退出，确保 `guide_completed` 标记正常写入）。
- **开启后半边黑屏/被侧边栏遮挡、或「背屏触摸锁定」仍能点到右侧按钮**：
  - 请检查是否同时启用了其他外屏悬浮侧栏/小部件模块（如 `FlipDuo` 等在 `SystemUI` 叠加顶层悬浮窗的模块），这类顶层悬浮层会遮挡背屏视口并绕过背屏中心的触摸锁定，建议停用冲突模块后重启。
- **已知硬件与系统限制说明（已弃用相关实验开关）**：
  - **半折状态旋转**：MIX Flip 2 在半折状态下重力传感器方向读数无法可靠触发自动翻转，半折/弯折支架模式固定采用 `180°` 摄像头朝下方向（可在「翻转 / 弯折时双摄避让方式」选择贴左避让 / 居中满幅 / 关闭翻转）。
  - **内外屏均熄屏时的外屏唤醒**：当展开/半折状态下内外屏均进入系统休眠熄屏时，外屏触控与侧边指纹双击手势会被系统电源管理一起关闭，无法在息屏态直接通过轻点外屏或双击指纹键单独重新唤醒背屏；因此已移除相关实验性开关，需先通过电源键或开合盖唤醒设备。

## 推荐作用域（LSPosed）

- `系统框架 (android)`
- `com.xiaomi.subscreencenter`
- `com.android.settings`
- `com.android.thememanager`
- `com.miui.securitycore`
- `com.miui.fliphome`
- `com.android.systemui`

## 构建说明

1. 复制 `keystore.properties.example` 为 `keystore.properties` 并填入你的签名配置（或通过 `FLIPCLOCK_KS` / `FLIPCLOCK_KS_PASS` / `FLIPCLOCK_KEY_ALIAS` / `FLIPCLOCK_KEY_PASS` 环境变量传入）。
2. 运行 `powershell -ExecutionPolicy Bypass -File build.ps1` 即可在 `release/<versionCode>-<versionName>/` 下生成带签名的 Release APK。

## 致谢

- 感谢 [@yutouyes](https://github.com/yutouyes) 贡献的背屏防误触锁定、视频壁纸循环、全屏原厂视口、弯折支架模式与后置接近原始流传感器（`33171124`）适配思路与代码。
