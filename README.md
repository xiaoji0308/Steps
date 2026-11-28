# 拟步［HyperOS］

<p align="center">
  <strong>为小米 / 红米 / POCO（HyperOS）打造的步数管理模块</strong><br>
  基于系统计步库，总步数 = 真实步数 + 模块写入；通过 KernelSU / Magisk 与 WebUI 管理运行状态与全部配置。
</p>

<p align="center">
  <a href="https://github.com/xiaoji0308/Steps/releases"><img alt="下载 Releases" src="https://img.shields.io/badge/下载-Releases-5865F2?style=for-the-badge&logo=github&logoColor=white"></a>
  <a href="https://t.me/Stepsxxx"><img alt="Telegram 群组" src="https://img.shields.io/badge/Telegram-交流群-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"></a>
  <a href="https://www.coolapk.com/u/1547334"><img alt="酷安主页" src="https://img.shields.io/badge/酷安-个人主页-19B75A?style=for-the-badge"></a>
</p>

<p align="center">
  <a href="https://github.com/xiaoji0308/Steps/issues">反馈问题</a> ·
  <a href="https://github.com/xiaoji0308/Steps/releases">版本下载</a> ·
  <a href="https://t.me/Stepsxxx">加入交流群</a>
</p>

---

## 📖 项目简介

**拟步［HyperOS］**（模块 ID：`A-STEPS`）是面向小米 / 红米 / POCO（HyperOS）的 KernelSU / Magisk 模块。它在系统计步库上模拟步数，让第三方应用读取到自然、可追溯的步数数据：**总步数 = 真实步数 + 模块写入**，每一条写入都记进账本，随时可查、可撤销。

模块提供手机端 WebUI，可管理计步任务、调整 42 项参数、查看账本与运行日志。退出 WebUI 后计步照常运行。项目持续迭代中，实际功能以安装包中的 WebUI 与模块行为为准。

## ✨ 功能特色

| 功能 | 说明 |
| --- | --- |
| 🎛️ **运行控制** | 开始运行、停止计步、系统级重启全部进程、一键增加 / 撤销补写（危险操作弹窗二次确认） |
| ⚙️ **智能配速** | 手动（随机 / 固定步数）、自动、倍数跟随三种模式；均匀 / 上班 / 夜跑活动曲线 |
| 🎯 **目标与计划** | 每日目标、随机目标、达标自动停止、24 点后自动重新运行、指定星期独立计划、午休暂停 |
| 🔋 **省电与写入** | 秒级写入间隔与每条间隔、合并写入、息屏停写 / 亮屏一次性补写、低电量暂停 |
| 📒 **账本与日志** | 补写账本（写入明细唯一来源）、运行日志、查看全部、七日步数曲线、今日轨迹、自检诊断与一键导出报告 |
| 🎨 **界面风格** | 6 套风格（清新 / 经典 / 尺规 / 云母 / 便当格 / 新粗野）自由切换，支持明暗模式；另有「星轨」独立界面，配置与数据完全同步 |
| 🔔 **更新与交流** | 更新检测 4 条线路自动优选，「更新与交流」卡片直达发布页与 Telegram 群组 |
| 🧩 **模块化管理** | 通过 KernelSU / Magisk 安装、启用和管理模块 |

> **说明：** 更新检查只提示版本信息，不等于自动下载或自动安装。发现新版本后，请按发布说明下载 ZIP 并通过 KernelSU / Magisk 安装。

## 📦 下载与安装

1. 打开 **[GitHub Releases 下载页](https://github.com/xiaoji0308/Steps/releases)**。
2. 下载对应版本的模块 ZIP 安装包。
3. 打开设备上的 KernelSU 或 Magisk 管理器，选择从本地安装 ZIP。
4. 按安装器提示完成操作，**安装或更新后请重启手机一次**。
5. 安装完成后打开模块 WebUI，确认运行状态正常，再按需调整配置。

**仅支持小米全系设备**（小米 / 红米 / POCO，HyperOS）。请勿冻结电量与性能，保持设备时间与网络时间同步。

升级会保留运行日志与账本，**配置不迁移，需通过 WebUI 重新设置**。请勿将源码压缩包误当作模块安装包；应下载 Release 附件中的可安装 ZIP。

## 🕹️ WebUI 使用说明

- **首页：** 查看今日步数与完成度、步数构成（真实 / 写入）、活跃时段、运行情况与七日步数曲线。
- **记录：** 按日期查看补写账本明细与运行日志，支持查看全部、复制记录、自检诊断与导出报告（`Download/拟步`）。
- **配置：** 运行控制、目标策略、时间与独立计划、智能配速、收尾与作息、省电与写入、账本与估算、界面风格共 9 组设置，保存即生效，无关设置按条件自动隐藏。
- **界面风格：** 6 套风格与明暗模式随时切换；「星轨」为独立界面，右上角可返回经典界面，数据与配置完全同步。

页面选项可能随版本调整，请以当前安装版本显示的内容为准。

## 🔄 版本更新说明

- **最新版本与安装包：** [Releases](https://github.com/xiaoji0308/Steps/releases)
- **最新 Release 信息：** [GitHub API](https://api.github.com/repos/xiaoji0308/Steps/releases/latest)

如果 WebUI 提示发现新版本，手机上已安装的模块不会因此自动改变；需要下载新 ZIP 并通过 KernelSU / Magisk 安装，才能完成更新。

## ❓ 常见问题

### 更新检查失败

1. 检查设备网络是否能够访问 GitHub。
2. 确认仓库已经发布 Release，而不只是提交了代码或上传了普通文件。
3. 确认 Release 附件中有可安装的模块 ZIP。
4. 如果暂时无法检查更新，可先从 [Releases 页面](https://github.com/xiaoji0308/Steps/releases) 手动下载并安装。

### 安装后页面仍显示旧内容

- 确认安装的是最新下载的 ZIP，而不是之前保存的旧包。
- 在 KernelSU / Magisk 中确认模块已启用，并重启设备一次。
- 关闭 WebUI 后重新打开；必要时在「配置 → 运行控制」点「重启全部进程」。
- 如果问题仍然存在，反馈时请附上模块版本、系统版本、Root 方案和错误截图。

## 💬 交流与反馈

欢迎加入交流群、关注酷安主页，或通过 GitHub 提交问题与建议。

- ✈️ **Telegram 交流群：** [https://t.me/Stepsxxx](https://t.me/Stepsxxx)
- 📱 **酷安个人主页：** [https://www.coolapk.com/u/1547334](https://www.coolapk.com/u/1547334)
- 🐛 **GitHub Issues：** [提交问题 / 建议](https://github.com/xiaoji0308/Steps/issues)
- 📥 **GitHub Releases：** [下载模块 / 查看更新](https://github.com/xiaoji0308/Steps/releases)

提交反馈时，建议描述设备型号、HyperOS 版本、KernelSU / Magisk 版本、模块版本和复现步骤。请勿公开账号密码或其他敏感信息。

## ⚠️ 免责声明

本项目按现状提供，仅供个人学习交流使用，请勿用于商用。不同设备、系统版本、Root 方案及第三方应用环境可能影响模块行为；使用本模块造成的账号异常等后果由使用者自行承担。请自行评估使用风险，并在更新前做好必要备份。

---

<p align="center">
  如果这个项目对你有帮助，欢迎点亮 ⭐、提交反馈，或加入 Telegram 交流群。<br>
  版权所有 © 酷安浠浠浠 · 保留所有权利
</p>
