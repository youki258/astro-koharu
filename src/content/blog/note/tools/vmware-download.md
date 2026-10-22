---
title: VMware Workstation 下载指南
link: 'vmware-download'
description: VMware Workstation Pro 下载与安装指南：现已对个人、教育、商业全面免费，25H2 起改用年份版本号并移除简体中文界面
date: 2026-04-08T00:00:00.000Z
updated: 2026-10-20T00:00:00.000Z
tags: [VMware, 虚拟机]
categories: [[笔记, 工具]]
---

## 背景

VMware 2023 年 11 月被 Broadcom 收购。2024 年 5 月 Workstation Pro 先对个人免费，到 2024 年 11 月 11 日放开到个人、教育、商业全部免费，装完不用输 License Key 就是完整 Pro。原来的 Workstation Player 不再单独更新，功能都并进 Pro 了。

2025 年 10 月的 `25H2` 起，版本号也不再是 `17.x`，改成按年分半的命名：`25H2`、`26H1`……

## 下载步骤

1. 去 [Broadcom 支持门户](https://support.broadcom.com) 注册并登录
2. 登进去之后直接用这个链接：[VMware Workstation Pro 下载页](https://support.broadcom.com/group/ecx/productdownloads?subfamily=VMware%20Workstation%20Pro&freeDownloads=true)。带上 `freeDownloads=true` 能跳过后台一层层翻找，直接到版本列表
3. 选系统和版本。目前最新是 `26H1u1`（2026-09-03，Build 25688693）
4. 勾同意条款，下载

> 参考：[Broadcom 官方下载说明](https://knowledge.broadcom.com/external/article/368734)

## 安装

跑安装程序，一路下一步就行。路径用默认的，安装时把「增强型键盘驱动」勾上，输入体验会好一些。装完直接就是完整 Pro，不用输密钥。

## 关于中文界面

- **`25H2` 及以后（含 `26H1`）**：`25H2` 起 Broadcom 把桌面端的语言支持和 VCF/vSphere 对齐了，简中语言包直接没了。现在只有英语、法语、日语、西班牙语四种，设置里也找不到中文。
- **`17.6.x` 及更早**：还带官方简中。非要原生中文界面的，可以在下载页选 `17.6.x`（最新 `17.6.4`），装完后菜单栏 **Edit** → **Preferences** → **Language** 选**简体中文**，重启就生效。

> 已经在 `25H2` / `26H1` 又不想回退的，社区有个非官方办法：从 17.5.6 官方包里提取 `zh_CN` 丢进 `messages` 目录，启动加 `--locale zh_CN`。做法见 [VMware Workstation 25H2 中文显示方法](https://blog.timxs.com/archives/ebcamx05)。不是官方支持的，升级后可能失效。

## 注意事项

- 从 [Broadcom 官网](https://support.broadcom.com) 下载，第三方来源容易夹带东西，来路不明的汉化补丁也一样
- 个人、教学、商业都能免费合规用，不用买许可
- `17.x` 在 2025 年 11 月 17 日结束生命周期了，不再有安全更新。为了中文界面留在 `17.6.x` 的话，这一点得想清楚
