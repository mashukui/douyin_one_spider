<div align="center">

# 抖音聚合采集软件 · douyin_one_spider

[![Release](https://img.shields.io/github/v/release/mashukui/douyin_one_spider?style=flat)](https://github.com/mashukui/douyin_one_spider/releases) [![下载量](https://img.shields.io/github/downloads/mashukui/douyin_one_spider/total?style=flat&label=Downloads)](https://github.com/mashukui/douyin_one_spider/releases) [![最近更新](https://img.shields.io/github/release-date/mashukui/douyin_one_spider?style=flat)](https://github.com/mashukui/douyin_one_spider/releases) ![平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20%7C%20macOS-blue?style=flat)

[下载最新版](https://github.com/mashukui/douyin_one_spider/releases/) · [使用演示](https://www.bilibili.com/video/BV1tkiZBiEyn/) · [产品主页](https://mashukui.github.io/douyin_one_spider/) · [开通使用](https://mgnb.pro/product/douyin)

</div>

<p align="center">
  <a href="README.md">简体中文</a> | <a href="README.en.md">English</a>
</p>

## 目录

- [功能概览](#功能概览)
- [快速开始](#快速开始)
- [功能展示](#功能展示)
- [输出字段](#输出字段)
- [价格与授权](#价格与授权)
- [更新日志](#更新日志)
- [常见问题](#常见问题)
- [合规声明](#%EF%B8%8F-%E5%90%88%E8%A7%84%E5%A3%B0%E6%98%8E)
- [获取软件](#获取软件)

## 软件简介

`douyin_one_spider` 是一款面向抖音数据采集场景的桌面 GUI 工具，整合了评论采集、主页作品采集、链接转换等常用能力。用户无需配置 Python 环境，下载客户端后登录即可使用。

它适合以下场景：

| 场景 | 说明 |
| --- | --- |
| 获客线索 | 从行业、品牌、竞品相关作品评论区采集潜在用户线索 |
| 舆情分析 | 采集关键词相关作品与评论，用于热点事件、传播趋势分析 |
| 内容创作 | 分析优质博主作品、互动数据和选题方向 |
| 抖音运营 | 进行主页链接、抖音号、uid、作品链接等格式转换 |

## 功能概览

| 功能 | 说明 | 输出 |
| --- | --- | --- |
| 关键词作品采集 | 按关键词搜索抖音作品，采集作品基础数据 | CSV |
| 评论采集 | 根据关键词搜索结果或指定作品链接采集评论，支持按评论日期筛选 | CSV |
| 验证码提示音 | 出现验证码时播放提示音 | - |
| 主页作品采集 | 根据达人主页链接采集主页作品列表，支持置顶作品筛选 | CSV、视频文件 |
| 链接与uid 转换 | 支持主页链接、抖音号、uid、作品链接之间的转换 | 界面结果 |
| 视频下载 | 支持批量高清无水印视频的下载 | mp4文件 |
| 自动保存 | 每采集一页立即写入CSV，降低中断丢数风险 | CSV |

### 技术说明

软件采用 Python 开发，核心模块包括：

| 模块 | 用途 |
| --- | --- |
| tkinter | GUI 软件界面 |
| 浏览器自动化 | 系统浏览器自动读取 |
| json | 响应数据解析 |
| pandas | CSV 数据保存 |
| logging | 运行日志记录 |

软件通过系统浏览器自动读取数据（v1.8a2 起免去手动配置 cookie 环节）。采集过程中默认按页保存结果，每页请求间隔约 1-2 秒，便于控制采集节奏并降低异常中断造成的数据损失。

## 快速开始

1. 打开 [Releases](https://github.com/mashukui/douyin_one_spider/releases/) 下载最新版软件。
2. 解压后运行对应系统的客户端。
3. 使用软件内置的 cookie 小工具完成 cookie 配置。
4. 登录软件账号（还没账号？[日卡 29 元起，支付秒开通](#价格与授权)）。
5. 选择采集模块，填写关键词、作品链接或主页链接。
6. 点击「开始执行」，等待采集完成。
7. 在软件所在目录查看 CSV、视频文件和日志文件。

### 支持系统

| 系统 | 支持情况 |
| --- | --- |
| Windows | 支持，下载 Windows 客户端即可运行 |
| macOS | 支持，下载 macOS 客户端即可运行 |
| Python 环境 | 不需要用户自行安装或配置 |

## 功能展示

### 关键词作品与评论采集

采集评论界面：

![功能1：采集评论](docs/images/readme/dy_01.jpg)

搜索作品结果：

![搜索作品.csv](docs/images/readme/dy_02.png)

评论采集结果：

![评论.csv](docs/images/readme/dy_03.png)

### 主页作品采集

主页作品采集界面：

![功能2：采集主页作品](docs/images/readme/dy_04.jpg)

主页作品结果：

![主页作品数据.csv](docs/images/readme/dy_05.png)

自动下载的视频文件：

![自动下载的视频文件](docs/images/readme/dy_06.png)

### 链接与 uid 转换

主页链接转抖音号：

![转换功能1：主页链接转抖音号](docs/images/readme/dy_07.jpg)

抖音号转主页链接：

![转换功能2：抖音号转主页链接（uid）](docs/images/readme/dy_08.jpg)

App 端作品链接转 PC 端作品链接：

![转换功能3：app端作品链接转pc端作品链接](docs/images/readme/dy_09.jpg)

## 输出字段

软件会根据不同采集模块生成对应的 CSV 文件。字段较多，下面先按数据类型展示主要字段范围；需要完整字段时，可展开查看。

### 搜索作品数据

- 采集信息：关键词、页码
- 作品信息：视频标题、视频链接、发布时间
- 作者信息：作者昵称、作者 uid、作者主页链接、作者粉丝数
- 互动数据：点赞数、评论数、收藏数、转发数

<details>
<summary>查看搜索作品完整字段</summary>

关键词、页码、视频标题、视频链接、作者昵称、作者 uid、作者链接、作者粉丝数、发布时间、点赞数、评论数、收藏数、转发数

</details>

### 评论数据

- 采集信息：目标链接、页码
- 评论者信息：评论者昵称、评论者 id、评论者 uid、评论者主页链接
- 评论信息：评论时间、评论 IP 属地、评论点赞数、评论级别、评论内容

<details>
<summary>查看评论完整字段</summary>

目标链接、页码、评论者昵称、评论者 id、评论者 uid、评论者主页链接、评论时间、评论 IP 属地、评论点赞数、评论级别、评论内容

</details>

### 主页作品数据

- 采集信息：页码
- 作者信息：作者昵称、uid、sec_uid、作者主页链接、作者粉丝数
- 作品信息：视频标题、视频标签、视频链接、发布时间、视频时长、是否置顶
- 互动数据：点赞数、评论数、收藏数、推荐数、转发数

<details>
<summary>查看主页作品完整字段</summary>

页码、作者昵称、uid、sec_uid、作者链接、作者粉丝数、视频标题、视频标签、视频链接、发布时间、视频时长、是否置顶、点赞数、评论数、收藏数、推荐数、转发数

</details>

## 价格与授权

| 类型 | 使用期限 | 价格 | 适用场景 |
| --- | --- | --- | --- |
| 日卡 | 1 天 | 29 元 | 临时试用、小批量任务 |
| 月卡 | 1 个月 | 149 元 | 短期采集需求 |
| 季卡 | 3 个月 | 349 元 | 中期采集需求 |
| 年卡 | 1 年 | 799 元 | 长期稳定使用 |

开通入口：[https://mgnb.pro/product/douyin](https://mgnb.pro/product/douyin)

### 授权规则

- 软件采用账号密码登录（购买后获得手机号和密码），一机一码，一个账号仅支持一台电脑使用。
- 一台电脑仅允许运行一个软件实例，不支持多开。
- 软件由作者长期维护，后续版本通过 GitHub Releases 发布。

## 更新日志

| 版本 | 发布日期 | 更新内容 |
|---|---|---|
| v1.9.2 | 2026-12-29 | 新增评论日期筛选控件；新增置顶作品筛选项；新增验证码提示音；修复搜索作品遮罩、主页作品采集等问题 |
| v1.9 | 2026-10-07 | 修复主页作品采集 Argus 问题；优化 macOS 端启动方式 |
| v1.8a5 | 2026-09-06 | 主页作品采集增加重试机制，提升稳定性；修复抖音号转主页链接的黑屏问题；优化提示内容 |
| v1.8a2 | 2026-08-31 | 去掉 cookie 配置环节，改为系统浏览器自动读取；搜索与验证改为浏览器自动弹窗；缩减客户端体积 |
| v1.7 | 2026-07-31 | 完善搜索验证码处理；新增图文作品图片下载；新增日志去重；链接转换新增结果字段 |
| v1.6 | 2026-04-19 | 修复视频下载失败问题；优化请求机制 |
| v1.5 | 2026-04-07 | 新增详情采集（含无水印视频下载，支持批量）；改为 session 请求 |

> 完整更新历史见 [Releases](https://github.com/mashukui/douyin_one_spider/releases)

## 常见问题

<details>
<summary>换电脑或重装系统后还能用吗？</summary>

可以。授权采用一机一码，一个账号绑定一台电脑；如需更换设备，请联系[公众号「老男孩的平凡之路」](https://github.com/mashukui/mashukui/blob/main/wechat2.png)后台申请解绑，处理后即可在新电脑登录使用。

</details>

<details>
<summary>软件更新需要重新购买吗？</summary>

不需要。授权有效期内，后续版本均通过 [GitHub Releases](https://github.com/mashukui/douyin_one_spider/releases) 免费更新，下载最新版覆盖安装即可。

</details>

<details>
<summary>是否需要安装 Python？</summary>

不需要。软件已打包为桌面客户端，下载对应系统版本后即可运行。

</details>

<details>
<summary>cookie 是做什么用的？</summary>

cookie 用于让软件以当前账号状态访问平台数据。请使用自己的账号 cookie，并妥善保管相关文件。

</details>

<details>
<summary>采集中断后数据会丢失吗？</summary>

软件按页保存 CSV，不是等全部采集结束后才保存。即使中途中断，已完成页的数据通常仍会保留在结果文件中。

</details>

<details>
<summary>结果文件保存在哪里？</summary>

默认保存在软件所在文件夹。日志文件保存在 `logs` 目录下。

</details>

<details>
<summary>支持采集多少数据？</summary>

实际可采集数量会受到关键词、账号状态、平台接口返回、网络环境和采集频率等因素影响。建议合理设置采集范围和请求间隔。

</details>

<details>
<summary>软件报错怎么办？</summary>

请优先查看 `logs` 目录下的日志文件，并在反馈时提供以下信息：

- 软件版本
- 操作系统
- 使用的功能模块
- 输入的关键词、主页链接或作品链接
- 报错截图
- 对应时间段的日志内容

</details>

## ⚠️ 合规声明

本软件仅供合法合规的数据分析、学习研究和自有业务场景使用。使用者应自行遵守目标平台服务协议、隐私政策以及所在地法律法规。

请勿将本软件用于以下用途：

- 高频、恶意或破坏性请求
- 未经授权采集、传播或售卖个人敏感信息
- 侵犯平台、作者或用户合法权益的行为
- 违反法律法规或平台规则的其他行为

因使用者不当使用造成的风险和责任，由使用者自行承担。

## 获取软件

- GitHub Releases：[https://github.com/mashukui/douyin_one_spider/releases/](https://github.com/mashukui/douyin_one_spider/releases/)
- 公众号 `老男孩的平凡之路` 后台回复：`抖音`

<img width="573" height="196" alt="二维码-公众号放底部v4" src="docs/images/wechatv4.png" />

---

更多采集工具（抖音 / 小红书 / 微博 / 快手 / 油管）：<a href="https://mgnb.pro">马哥数据采集工坊</a>
