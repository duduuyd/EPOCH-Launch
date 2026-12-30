<div align="center">

<img src="docs/logo.png" width="116" alt="EPOCH Launch">

# EPOCH Launch

**《我的世界》Java 版 · 安卓启动器**<br>
在手机上把 JVM 真正拉起来，跑 26.2 的 `client.jar`

<img src="https://img.shields.io/github/v/release/duduuyd/EPOCH-Launch?color=8C4A30&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&style=flat-square" alt="release">
<img src="https://img.shields.io/github/downloads/duduuyd/EPOCH-Launch/total?color=8C4A30&label=%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD&style=flat-square" alt="downloads">
<img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Android-8C4A30?style=flat-square" alt="android">
<img src="https://img.shields.io/badge/%E4%BB%B7%E6%A0%BC-%E5%85%8D%E8%B4%B9%20%C2%B7%20%E6%97%A0%E5%B9%BF%E5%91%8A-8C4A30?style=flat-square" alt="free">

</div>

> ### 进度公告 · 12/25
> 今天中午到下午之间，可能会放一版，也可能不放。手头这点东西还没收尾，我不太想赶着把半成品甩出来。
>
> 反正隔几天就有，别等通知，隔三差五来仓库和 Releases 瞅一眼最快。


> 本仓库**只发布安装包，不包含源代码**。源码不公开，请勿在别处寻找所谓的「EPOCH 源码」。

## 下载

到 [Releases](../../releases) 页面下载最新的 `EPOCH-Launch-x.xx.apk`，用手机直接安装即可。

## 功能

- 拉取 Mojang 官方清单，935 个版本全部列出，分**正式版 / 快照版 / 远古版 / 愚人节版**四类
- 安装版本、下载库与资源，按 SHA1 逐个校验，残片和缺文件不放过，失败自动切换镜像
- 离线账号直接进入游戏
- Mali-G615 上用 Zink 渲染跑 26.2，帧率稳定在 40 上下
- 游戏内屏边侧滑不再误退出：最小化回主页并自动暂停，主页有「返回游戏」按钮
- 纯 Java 手写 UI：没有 XML 布局，没有 androidx，没有 Gradle
- 免费，无广告，不收集任何数据

## 当前版本

**v1.69** —— 目前唯一能把 26.2 正常玩起来的版本。

### 更新日志

**v1.69**

- 修 26.x 启动即崩：`assets/jna/` 的目录名是 jar 版本、JNA 校验的是原生库版本，两边编号不同（5.13.0 那份报 6.1.6、5.17.0 那份报 7.0.4）。旧逻辑固定回落 5.13.0，等于专挑不兼容的那份，报 `Expected: 7.0.4 / Found: 6.1.6`
- 修顶栏 ESC / T / E 点不了：运行日志那行以前整屏宽、贴顶、带长按监听挂在上层，把顶部按键的触摸全吃了；现在改居中窄条且不消费触摸
- 修正常退出被报崩溃：JVM 退出会跑 `__cxa_finalize`，窗口运行时的 exit hook 摸空指针；现在按「无新崩溃报告 + 死亡帧 nominal_exit」判为正常退出
- 新增按键自定义：拖动摆放、添加按键（ESC/E/T/Q/F/F5/Tab/Shift/Ctrl/Enter 等）、重置布局
- `java.io.tmpdir` 从 `/storage` 移到应用内部，避免在 FUSE 上解压后无法 `dlopen`

**v1.65**

- 跨年主题：12 月 31 日至 1 月 2 日自动切节庆红 + 浅金配色，欢迎页显示 `HAPPY NEW YEAR 2027`，启动按钮带一层轻量呼吸微光
- 主题靠日期判断自动生效，包可以在跨年之前装好；过了这几天自动恢复原配色
- 侧栏「GitHub · 最新版与更新日志」入口延续，打不开时会给出完整地址与群号

**v1.64**

- 主页侧栏顶部新增玩家卡：史蒂夫头像 + 玩家名 + 「换皮肤」「改昵称」两个独立按钮
- 头像取官方原版史蒂夫皮肤纹理的 8×8 脸区，最近邻放大显示，跟着你换的皮肤一起变
- 点头像或「换皮肤」可从相册导入皮肤图（64×64 或旧版 64×32），取脸上那 8×8 当头像
- 改名走独立对话框，即时保存，离线 UUID 跟着重算，下次启动生效
- 支持一键恢复默认史蒂夫；皮肤固定存 skins/current.png，改名不会丢
- 侧栏底部新增 GitHub 入口：一键打开 Releases 页看最新版与更新日志；设备上没有浏览器、或链接被拦下时，自动给出「复制链接」「复制群号」两条备选路线



**v1.62**

- 本地版本列表新增「删除」按钮：确认后删掉该版本的客户端、原生库；共用的库、资源和存档保留，不影响其他版本
- 删除当前选中版本后自动清空选中状态


**v1.61**

- 新增首次启动欢迎页：产品介绍、用户协议与隐私政策、勾选同意后进入主界面
- 同意状态本机保存，之后启动不再重复弹出

**v1.60**

- 修复远古版（alpha/beta 及 1.21.4 以下、旧快照）帧数不到 5 的卡顿问题：老版本改走 NG-GL4ES（GLES3）渲染后端，Holy-GL4ES 留作手动兜底
- 修复旧快照/愚人节版被误判到 Zink 后端导致卡顿的问题
- NG 后端环境变量对齐 FCL 配置（spirv-cross 加载、系统 EGL、NOERROR）

**v1.59**

- 修复游戏内屏边侧滑误触返回导致游戏直接退出
- 返回游戏改为最小化到后台并自动暂停，主页新增「返回游戏」按钮
- 通过系统手势排除区修复 E、T、快捷栏等贴边按键点不到、没反应的问题

## 官方群

QQ 群：**1034126083**（Epoch;Spring Edition）

这是唯一的官方群。其他地方出现的「EPOCH 官方群」「内测群」「内测资格」都不是本项目的。

## 支持开发

启动器永久免费。如果愿意支持开发，可通过爱发电打赏（仅支持支付宝、微信），全凭自愿，不打赏不影响任何功能。

## 免责声明

本项目为非官方的第三方启动器，与 Mojang Studios、Microsoft 无关。《Minecraft》是其各自权利人的商标，游戏本体需自行通过官方渠道获取。