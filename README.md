<div align="center">
  <a href="https://suiji.kaituolab.cn/">
    <img src="https://suiji.kaituolab.cn/assets/apple-touch-icon-ip.png" alt="随记极简桌面待办（SuiJi）应用图标" width="88" height="88">
  </a>
  <h1>随记极简桌面待办（SuiJi）</h1>
  <p><strong>本地优先 · 无广告免登录 · Windows 原生桌面悬浮便签与跨端待办工具</strong></p>
  <p>
    <a href="https://suiji.kaituolab.cn/">官网首页</a> ·
    <a href="https://suiji.kaituolab.cn/download/">下载 Windows 正式版</a> ·
    <a href="https://suiji.kaituolab.cn/download/versions/">更新日志</a> ·
    <a href="https://suiji.kaituolab.cn/help/">帮助中心</a> ·
    <a href="https://kaituolab.cn/">开发团队（凯拓商业）</a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-0078D4?style=flat-square&logo=windows" alt="Windows 10/11 64-bit">
    <img src="https://img.shields.io/badge/Version-v14.16.25-0EA5E9?style=flat-square" alt="Version v14.16.25">
    <img src="https://img.shields.io/badge/Local--First-免登录离线可用-10B981?style=flat-square" alt="Local-First">
    <img src="https://img.shields.io/badge/Ads-零广告%20·%20无自动续费-6366F1?style=flat-square" alt="No Ads">
  </p>
</div>

> 本仓库为 **随记极简桌面待办（SuiJi）** 官方公开文档、版本更新记录与用户问题反馈仓库（核心商业客户端代码闭源托管）。  
> 官方唯一正版下载与官网地址：**[https://suiji.kaituolab.cn/](https://suiji.kaituolab.cn/)**

<p align="center">
  <a href="https://suiji.kaituolab.cn/">
    <img src="https://suiji.kaituolab.cn/assets/app-main.png" alt="随记极简桌面待办（SuiJi）Windows 桌面端界面预览" width="680">
  </a>
</p>

---

## 为什么选择「随记极简桌面待办」？

很多桌面待办要么被广告和弹窗塞满，要么必须先注册登录才能记一条备忘。**随记极简桌面待办（SuiJi）** 回归「想到就记、做完就消」的本质，专为高频办公与个人轻管理打造：

| 核心能力 | 实际体验亮点 |
| --- | --- |
| **一秒全局闪记** | 任意软件界面按下 `Alt + Q` 唤起输入条，回车记下后**自动归还上一个窗口焦点**，不打断思路 |
| **原生毛玻璃悬浮胶囊** | 常驻桌面边缘的半透明微缩胶囊，随时一览今日剩余任务；需要时一点即展开 |
| **项目独立悬浮便签** | 将任意项目拖出主窗口，瞬间变成**桌面置顶便签**；勾选完成触发细腻的**星尘粒子消散动效** |
| **不打扰的智能提醒** | 支持倒计时、指定多日期与每日循环提醒；检测到全屏演示、会议投屏或勿扰模式时**自动切换静默轻提示** |
| **每周回顾与本地导出** | 自动汇总每日/每周完成统计，内置 **30 天回收站**防误删，随时一键导出 **Excel / JSON** 本地备份 |
| **本地优先，云同步自主开关** | 无需账号即可直接使用，数据保存在本机 `%APPDATA%\SuiJi`；需要多设备协同时可按需开启云同步 |

---

## 官方下载与校验（Windows 正式版）

- **官方网站**：[https://suiji.kaituolab.cn/](https://suiji.kaituolab.cn/)
- **下载中心**：[https://suiji.kaituolab.cn/download/](https://suiji.kaituolab.cn/download/)
- **当前稳定版**：`v14.16.25`（发布日期：`2026-11-22`，适用于 Windows 10 / 11 64 位）
- **直接安装包**：[`suiji-setup-v14.16.25.exe`](https://suiji.kaituolab.cn/downloads/suiji-setup-v14.16.25.exe)（45.2 MB，无需管理员权限，覆盖升级自动保留原数据与授权）
- **安装包 SHA-256 校验值**：
  ```text
  7a890539c51c5ee07f9becd157e932e673d07b6c07374980de2c1f6e33da1868
  ```

> **Windows SmartScreen 提示说明**：安装程序采用当前用户目录安装（`%LOCALAPPDATA%\Programs\SuiJi`），若系统首次提示“未知发布者”，可先核对上方 SHA-256，确认一致后点击「更多信息 → 仍要运行」即可。

---

## 透明授权与全平台路线图

- **免费体验**：下载即享 **7 天完整免费试用**，参与官网好友分享任务最高可免费体验 **18 天**。
- **会员方案（无广告、无自动续费）**：月卡 ¥6.6 · 季卡 ¥16.6 · 年卡 ¥39.9 · 终身买断 ¥129.9。详见 [会员方案页](https://suiji.kaituolab.cn/purchase/)。
- **买一次全平台互通**：同一账号最多支持 **5 台活跃设备**（Windows / macOS / Android / iOS 任意组合），会员权益与云同步开关完全解耦。

| 平台 | 当前状态 | 说明 |
| --- | --- | --- |
| **Windows (x64)** | 已正式开放 | Windows 10 / 11 64 位稳定版 [立即下载](https://suiji.kaituolab.cn/download/) |
| **macOS (Apple Silicon / Intel)** | 公证准备中 | macOS 14.4+，核心功能已完成阶段验收 |
| **Android** | 应用商店上架准备中 | 已完成正式签名定版，即将登陆应用商店 |
| **iOS** | 规划中 | 规划通过 App Store 发布 |

---

## 反馈、帮助与社区

- **帮助中心与常见问题**：[https://suiji.kaituolab.cn/help/](https://suiji.kaituolab.cn/help/)
- **问题反馈 / 功能建议**：欢迎直接在本仓库提交 [GitHub Issue](../../issues)
- **官方反馈交流 QQ 群**：`1108131261`
- **完整版本更新历史**：查看 [`CHANGELOG.md`](./CHANGELOG.md) 或 [官网更新日志](https://suiji.kaituolab.cn/download/versions/)
- **安全与隐私说明**：查看 [`SECURITY.md`](./SECURITY.md) 与 [官方隐私政策](https://suiji.kaituolab.cn/legal/privacy/)

---

## About SuiJi (English Summary)

**SuiJi (随记极简桌面待办)** is a **local-first, ad-free, login-optional** minimalist desktop to-do list and floating sticky notes app for **Windows 10/11 (64-bit)**, built by [Guangzhou Kaituo Commercial Co., Ltd. (KaituoLab)](https://kaituolab.cn/).

- **Instant Global Quick Capture (`Alt + Q`)**: Capture tasks from any app and automatically return focus to your previous window.
- **Translucent Floating Capsule & Tear-Off Sticky Notes**: Keep today's focus pinned cleanly on your desktop with subtle completion animations.
- **Presentation-Safe Reminders**: Countdown, multi-date, and daily recurring reminders that stay quiet during full-screen presentations or meetings.
- **Local-First Ownership**: Data lives locally with a 30-day recycle bin, weekly review stats, and one-click **Excel / JSON** export. Optional cloud sync across up to 5 devices.
- **Official Website & Download**: [https://suiji.kaituolab.cn/](https://suiji.kaituolab.cn/) · [Download Page](https://suiji.kaituolab.cn/download/)