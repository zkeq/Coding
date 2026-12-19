---
title: 开源 Pilothouse｜一张架构图管十几个项目，手机上用 AI 排障，一键生成 Codex 工单
date: 2026-12-19 22:11:48
updated: 2026-12-19 22:11:48
tags: [Pilothouse, 开源, 自托管, 运维监控, AI, DeepSeek, Codex]
categories: [A置顶文章, 工具]
description: 为了少切几个后台，我做了开源运维面板 Pilothouse。一张架构图串起十几个项目的域名、CDN、服务器和容器。收到告警后，我在手机上让 DeepSeek 查日志、核对部署版本，再把排查结果一键整理成工单，交给本地 Codex 修复。
cover: /images/pilothouse.png
sticky: 8
---

用 AI 做了十几个项目后，我发现自己越来越擅长一件事——切后台。

前端在 EdgeOne，API 走多吉云 CDN，后端部署在几台不同的服务器上，还有 Docker、MySQL、Redis 和各种第三方服务。

项目越来越多，写代码越来越快，运维却越来越麻烦。

市面上的监控面板大多以服务器为中心，而我更希望拥有一个**以项目为中心、能够直接让 AI 参与运维的面板**。

于是我做了 Pilothouse，顺便花了不少时间打磨 UI，先上图。

**[在线体验，无需登录](https://server.dev-tool.cool/?demo=1)** · [GitHub 源码](https://github.com/zkeq/Pilothouse)

| [![首页 · 亮色](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/overview-809bfe6fb9.png)](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/overview-809bfe6fb9.png)<br>**首页 · 亮色** | [![首页 · 暗色](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/overview-dark-d4244384d4.png)](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/overview-dark-d4244384d4.png)<br>**首页 · 暗色** | [![项目架构](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/project-1c45ce578b.png)](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/project-1c45ce578b.png)<br>**项目架构** |
| :---: | :---: | :---: |
| [![前端资源详情](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/resource-eb304a0c05.png)](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/resource-eb304a0c05.png)<br>**前端资源详情** | [![CDN 用量详情](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/cdn-9b55ce6d23.png)](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/cdn-9b55ce6d23.png)<br>**CDN 用量详情** | [![服务器列表](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/servers-519c911512.png)](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/servers-519c911512.png)<br>**服务器列表** |
| [![服务器资源监控](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/host-889c74b870.png)](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/host-889c74b870.png)<br>**服务器资源监控** | [![运维分享看板](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/status-fc50bfba6f.png)](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/status-fc50bfba6f.png)<br>**运维分享看板** | [![故障工单](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/ticket-a76d2ff8af.png)](https://pps-cos.onmicrosoft.cn/pilothouse/screenshots/ticket-a76d2ff8af.png)<br>**故障工单** |

以上均为演示数据，点击任意截图可查看 2K 原图。

## 一个面板，管理所有项目

**📊 总控台与全局架构**

- 📊 **首页总控台**　项目健康度、任务成功率和告警一屏看完，异常项目优先显示。
- 📈 **流量趋势**　堆叠柱、折线和排行联动，支持累计和分时两种视图。
- 🌐 **系统健康总览**　所有项目、服务器和云资源画在一张图上，每 15 秒刷新。
- 🔗 **项目联动**　悬停一个域名，整个项目的依赖一起高亮，点击直达详情。

**🗺️ 项目、服务器与云资源**

- 🗺️ **项目架构图**　拖动缩放查资源，点节点看监控，点 Git 图标进仓库。
- 🖥️ **服务器看板**　查看每台机器上跑了哪些项目，实时追踪负载和资源占用。
- 🐳 **Docker 监控**　用 `api-*` 匹配容器，发版换了名字也能继续跟踪。
- ☁️ **CDN 用量**　按域名查看 EdgeOne、多吉云的流量、带宽和请求数。
- 📋 **业务任务与日志**　每个任务一张卡，进度、耗时、日志和报错一目了然。

**🧩 数据采集、自定义组件与分享**

- 📡 **数据采集**　支持 HTTP、SSH、Docker、命令脚本和业务主动上报。
- 🧩 **自定义组件**　用 React、SVG 或 Markdown 写卡片，手机和电脑分别排版。
- 📺 **分享看板**　跨项目挑选组件，生成免登录状态页，也能嵌进管理后台。
- 🔐 **分享范围**　IP 自动打码，业务日志按需公开，链接随时可更换或停用。

**🔔 告警、通知与运维保护**

- 🚨 **告警规则**　按项目设阈值，采集失败先重试，业务任务失败即时告警。
- 📲 **可编程通知**　支持飞书、企微、Telegram 等，也能写 JavaScript 接短信。
- 🛡️ **项目记忆与运维保护**　记住部署方式，还能设置任务没跑完就禁止重启。

**🤖 Agent、Git 与故障工单**

- 🤖 **内置 Agent**　用 DeepSeek 等模型排障，手机全屏看命令和输出。
- 🔌 **外置 Agent**　给 Codex 单独授权，分开管理看板编辑和服务器运维权限。
- 🌿 **Git 版本追踪**　自动跟踪分支提交，结合 CI 上报核对线上实际版本。
- 🎫 **故障工单**　把日志、代码差异和修复建议整理成工单，一键复制给 Codex。
- 📱 **多端使用**　支持 Web、Windows、macOS、Android、iPhone 和 iPad。

## 让 DeepSeek 负责排查，让 Codex 负责修复

这是我自己最喜欢的使用方式。

平时开发主力用 Codex，但偶尔会遇到掉线。人在外面，我更愿意让响应快的 DeepSeek 先查一轮。

**收到短信告警 → 手机打开对应项目 → Agent 查日志和部署版本 → 生成工单 → 复制给本地 Codex。**

这样既能在手机上弄清楚大概出了什么问题，也能把代码修改留在自己的开发环境里，避免下次发版把线上的临时改动覆盖掉。

## 甚至连面板本身，都可以让 AI 来开发

比如，我可以直接给 Agent 提这么一个需求。

> 帮我统计 GitHub 仓库每天新增的 Star 数量，画一张近 30 天的趋势图，放在首页第二行。电脑上占半行，手机上占一整行。

从接入数据、编写采集器，到画图和排版，都可以让 Agent 完成。以后想换一种展示方式，继续在对话里改就行。

## 一键部署

Go + React + TypeScript，服务端单个二进制文件自带 Web 界面，提供 15 种 Linux 构建。在使用 systemd 的服务器上运行下面这条命令。

```bash
curl -fsSL https://server.dev-tool.cool/install.sh | sudo bash
```

安装脚本自动识别架构，中国大陆优先走 CNB，其他地区优先走 GitHub，下载失败会回退到官网镜像。安装后打开终端输出的一次性链接即可进入面板。

公网请启用 HTTPS。内置的 oh-my-pi 默认自动执行命令，接入生产环境前可在「设置 → Agent 引擎 → 命令审批」改为逐条确认。

## 项目地址

- **开源仓库**　[GitHub](https://github.com/zkeq/Pilothouse) · [CNB](https://cnb.cool/onmicrosoft/Pilothouse)
- **在线体验**　[演示环境](https://server.dev-tool.cool/?demo=1) · [使用指南](https://github.com/zkeq/Pilothouse/blob/main/docs/guide.md) · [Agent 手册](https://github.com/zkeq/Pilothouse/blob/main/server/internal/app/external-guide.md)
- **客户端下载**　[Windows / macOS / Android](https://server.dev-tool.cool/clients/) · [iPhone / iPad TestFlight](https://testflight.apple.com/join/T81B5MzK)

项目采用 AGPL-3.0 协议开源。如果你也用 AI 攒了一堆项目，希望这个工具能帮你少开几个后台。

**觉得不错的话，欢迎来 [GitHub 点个 Star](https://github.com/zkeq/Pilothouse) ⭐**
