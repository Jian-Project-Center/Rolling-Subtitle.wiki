# 地震情报实况栏 · 使用说明书

> [!NOTE]
> **当前版本：2.8.6**。主数据源支持 Fan Studio / WeJet / Jian Project 三选一（默认 Jian Project）；辅助源可并行启用；支持安装包与便携版下载。

> [!WARNING]
> 软件目前仍处于测试阶段，无法保证软件稳定性。

> [!NOTE]
> **安全提示**：本软件会连接外部数据源以获取地震、海啸、火山、气象等实时信息，请从可信渠道下载使用。若被杀毒软件或安全软件拦截（如误报联网行为），可将本程序添加至信任名单；如有疑虑或问题，请联系我们（QQ群：947523679 / 邮箱：jian0786@foxmail.com）。

## 简介

地震情报实况栏（Rolling Subtitle）是一款 Windows 桌面端滚动字幕工具：通过 WebSocket / HTTP 聚合多个数据源，在屏幕上实时展示地震预警、速报、海啸、火山及气象等信息，并可选音效 / TTS / 系统通知反馈。程序基于 **PyQt5**。

**主要用途：**

- 实时接收地震预警信息
- 轮播展示各地震速报
- 展示气象预警、海啸预报、火山情报等（部分可带图片）
- 可选：非预警时滚动显示自定义文本
- 打包版支持自动检查与安装更新

## 下载

| 类型 | 地址 |
|------|------|
| 介绍页 | [sismotide.top/rolling-subtitle](https://sismotide.top/rolling-subtitle) |
| 安装包 | [Setup_Rolling_Subtitle.exe](https://sismotide.top/rolling-update/Setup_Rolling_Subtitle.exe) |
| 便携版 | [Rolling_Subtitle_Portable_v2.8.6.zip](https://sismotide.top/rolling-update/Rolling_Subtitle_Portable_v2.8.6.zip) |
| GitHub Release | [v2.8.6](https://github.com/Jian11323/Rolling-Subtitle/releases/tag/v2.8.6) |
| Gitee Release | [v2.8.6](https://gitee.com/jian0786/Rolling-Subtitle/releases/tag/v2.8.6) |

安装后程序名为 **地震情报实况栏**；英文安装目录仍为 `Rolling Subtitle`。

## 文档导航

| 章节 | 说明 |
|------|------|
| [主界面与基本操作](主界面与基本操作) | 窗口操作、右键菜单、托盘 |
| [显示内容说明](显示内容说明) | 信息类型与显示优先级 |
| [设置 · 外观与显示](设置-外观与显示) | 字体、窗口、颜色、性能四档、过滤、自动更新 |
| [设置 · 音频与语音播报](设置-音频与语音播报) | 预设提示音、TTS、NHK/JMA 独立音效 |
| [设置 · 数据源](设置-数据源) | Fan Studio / WeJet / Jian Project 三选一 + 辅助源 |
| [设置 · 高级](设置-高级) | 地名处理、预警闪烁、日志、自定义数据源 |
| [常见问题](常见问题) | FAQ |

## 设置窗口概览

右键菜单 → **设置**，打开设置窗口。标签页顺序为：

1. **外观与显示** — 界面样式、颜色、性能模式、消息过滤、非预警模式、自动更新
2. **音频** — 预设提示音、TTS 语音播报、NHK/JMA 独立音效
3. **数据源** — 主数据源提供者与各机构子源、辅助数据源
4. **数据源状态** — 查看各源连接与解析状态
5. **高级** — 地名处理、预警闪烁、日志、自定义数据源
6. **关于** — 版本信息与开源声明

修改后点击对应页面的 **保存**（也可用 **保存全部**）。多数选项保存后立即热重载；切换「非预警时显示」模式等少数项需重启，详见各章节。

## 2.8.6 要点

- 修复 Jian Project API 鉴权，适配新增部分数据源（邮件 `lk_` 换票 → 本地 `rt_` / 访问 `at_`）
- 台风实况改走 Jian Project GET `/get/typhoon.php`（原 Fan Studio 台风接口已停运）
- WeJet：CEA / CEA-PR 等随 `/ws/all` 推送，**无需二次 App 鉴权**；并适配新增部分数据
- 辅助源 **OpenQuakeAPI** 更名为 **PancakesAPI**（`/api/v1/alert/ws/all`）
- 修复字幕黑屏；修复不同性能模式下数据缺失与顺序错乱

## 相关链接

| 平台 | 地址 |
|------|------|
| GitHub | [Jian11323/Rolling-Subtitle](https://github.com/Jian11323/Rolling-Subtitle) |
| Gitee | [jian0786/Rolling-Subtitle](https://gitee.com/jian0786/Rolling-Subtitle) |
| 许可证 | [GNU GPLv3](https://github.com/Jian11323/Rolling-Subtitle/blob/main/LICENSE) |
