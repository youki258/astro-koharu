---
title: 买了宣传 Wi-Fi 6E 的 R9000P，开热点却不如室友的 Y7000P？
link: 'r9000p-rz616-windows-hotspot'
description: 记录拯救者 R9000P 的 Windows 移动热点从无法分配 IP 到协商速率 2401 Mbps 的排查过程。
date: 2026-12-04T20:21:47+08:00
tags: [Windows, 移动热点, Wi-Fi, RZ616, Clash]
categories: [[笔记, 网络与架构]]
colophon: [ai-cowrite]
---

当年买拯救者 R9000P 2023 的时候，配置单上印着 Wi-Fi 6E，用的是联发科 MT7922。平时连路由器用着没什么感觉，直到前阵子需要开电脑热点，无意间看了一眼室友的 Y7000P，热点一开就是 1201 Mbps；轮到我这台，先是手机连上去死活拿不到 IP，好不容易修通了，详情页里居然写着 Wi-Fi 5，866 Mbps。

那一刻还是有点微妙的。花更多钱买了一块宣传规格更高的网卡，结果开个热点连室友的默认速度都打不过。我也懒得自己一行行翻系统日志，干脆把这事丢给 AI Agent 去查，前后折腾了两个多小时才算把这块网卡摸透。

## 网卡其实能跑 2401M，只是出厂被按住了

866 Mbps 刚好是 Wi-Fi 5（802.11ac）80MHz 频宽的满速，说明热点压根没跑在 Wi-Fi 6 上。有意思的是，Agent 一开始把注册表和驱动配置文件（INF）逐项对了一遍，很笃定地告诉我：全都是出厂默认，没人动过，这块卡就只有这些档位。

但我总觉得不对劲，硬件明明支持 160MHz，怎么可能连 1201M 都上不去。让它别去搜网上的帖子，直接拆驱动文件 `mtkwl6ex.sys` 来看，结果真从配置表里翻出一个设备管理器里完全看不见的隐藏键：`WfdPhyMode`。

Windows 10/11 的移动热点底层走的是 Wi-Fi Direct，这个键就是管热点协议和频宽的。`1` 对应 Wi-Fi 5 80MHz（866M），`2` 对应 Wi-Fi 6 80MHz（1201M），`3` 则是 Wi-Fi 6 160MHz（2401M）。驱动代码自己内置的默认值其实是 `2`，上限是 `3`，但联想的官方驱动安装包在 INF 里直接把它写死成了 `"1"`，而且在设备管理器高级属性里藏得严严实实。相比之下，室友的 Y7000P 大概率是 Intel 网卡，默认就给了 Wi-Fi 6 80MHz，所以开箱就是 1201M。

大概率还是 OEM 厂商求稳，Wi-Fi 5 80MHz 兼容性最省心，发热低，少出售后工单。我后来顺手试了微软 Update Catalog 里的通用新版驱动和联想最新的 `26.40.2.589`，无一例外，全都在 INF 里继续把 `WfdPhyMode` 写死成 `1`。也就是说，以后每次更新无线网卡驱动，它都会老老实实变回 866M。

中间还有个挺麻的插曲。傻福 dsh 写脚本把 `0 / 1 / 2 / 3` 四个值轮流测了一遍，看系统事件日志里每次都报 `802.11ax`，差点以为这个键根本没用。结果后来才发现，没有手机连上来的时候，日志报的只是网卡自身的最高能力，不是协商结果；偏偏脚本跑完最后一轮把注册表改回 `1` 后忘了重启网卡，内存里跑的还是上一轮的 `3`，我手机一连上去直接显示 Wi-Fi 6、2401 Mbps，歪打正着给验证出来了。

把 `WfdPhyMode` 正式设成 `3` 并重启网卡后，我又顺手让 Agent 起了个本地测速脚本，纯测电脑到手机和平板的内网下行（因为 Windows 默认把热点归类为公用网络，还顺手给防火墙放行了端口）。手机四流复测平均跑到 1190 Mbps、峰值 1690 Mbps，平板平均 1271 Mbps、峰值 1845 Mbps。Wi-Fi 实际有效吞吐一般也就是协商速率的五到七成，这个数基本能确认 160MHz 没虚标。

顺便一提，网上不少帖子说改 `P2P_GO_Band=3` 能开 160MHz，但拆完驱动发现 RZ616 这个键的上限就是 `2`（80MHz），写 `3` 会直接被忽略，真正起作用的还是 `WfdPhyMode`。另外 `FixAPBW20` 千万别改成 `1`（会把热点锁死在 20MHz），国内 6GHz 没开放，6GHz 相关的开关也不用浪费时间折腾。

## 热点和 Clash 的 TUN 模式，天生有点八字不合

比 866M 更让人头疼的，其实是移动热点和本地代理软件的冲突。哪怕现在热点已经修好、速率也拉到了 2401M，只要电脑开着 Clash 的 TUN 虚拟网卡模式，再去开移动热点，连上来的设备大概率还是上不了网。

普通系统代理模式其实还好，它只改系统里的代理设置，认代理的软件才走，不会动网卡和路由表；但 TUN 模式会建一块虚拟网卡接管全局路由，把所有流量往里拽。Windows 移动热点底层依赖的是 ICS（互联网连接共享），它需要老老实实把「公网上游网卡」和「热点私有网卡」配成一对。一旦电脑里挂着 TUN，或者同时开着 Tailscale、Hyper-V、VMware 这一堆虚拟网卡，ICS 就很容易选错上游或者路由打架——我排查中途热点明明开起来了，虚拟网卡却死活建不出来，就是因为系统把上游选成了 Tailscale 而不是有线以太网。现在我的习惯干脆就是分时用，开热点的时候就关掉 TUN。

更隐蔽的坑在于残留。最开始我手机连上热点一直「无 IP 分配」，十几秒就断开，重启电脑、把整个 Windows 网络栈重置一遍都没用。最后 Agent 翻到一个几年前的 GitHub Issue 才找到元凶：以前用过的 FlClash 这类代理软件，开过局域网共享之后会在 Windows 底层的 WMI（`root\Microsoft\HomeNet` 里的 `HNet_ConnectionProperties`）写下共享标记，卸载或换版本时没清干净。系统里就这么永久挂着两块早已不存在的虚拟网卡——一块是旧的 FlClash 虚拟网卡，一块是旧的热点网卡。每次系统想开热点，ICS 去配对时找不到这两块「幽灵网卡」，直接抛 `0x80040201` 报错，负责发 IP 的 DHCP 服务压根不会绑定到 `192.168.137.1:67`。

清理完这两条幽灵标记、重启共享服务之后，热点才终于肯给手机发 IP。不过当时 Agent 为了清内存状态，直接强杀了 `SharedAccess` 所在的 `svchost`，结果把同一个进程里的 `WlanSvc` 也一并带走了，吓得我眼睁睁看着 Windows 设置里的 Wi-Fi 和移动热点入口一起消失，最后拉回十几个服务才算恢复。

## 留给以后 AI Agent 的一张纸条

网上教改注册表的文章其实挺多的，但我写这篇倒不是为了教谁怎么操作，更多是想把这次踩过的坑记下来。以后要是再换电脑、重装系统或者更新驱动把热点搞挂了，直接把这篇丢给 Agent 看，它就能少走两个小时的弯路。

下次如果再让 Agent 排查这台机器的热点，这几条可以直接省掉大量试错：

- 看到 `netsh wlan show drivers` 里写着 `Hosted network supported: No`，直接无视，Win10/11 热点走的是 Wi-Fi Direct GO，这条字段早就没有参考价值了。
- 手机连上无 IP 时，先跑 `netstat -ano | findstr ":67"` 看 `192.168.137.1:67` 在不在。如果只看到 `172.17.80.1:67`，那是 Hyper-V 的 `hns`，和热点无关；看到 `0x80040201` 也别急着重置网络栈或者怀疑系统 Bug，先去 WMI 查有没有代理软件留下的幽灵共享标记。
- 清理 `HNet_ConnectionProperties` 时，CIM 的 `Set-CimInstance` 会因为关联类解析失败报错，直接用 WMI 原生的 `PutOptions('UpdateOnly')`；如果要强杀 `SharedAccess` 的 `svchost`，记得先看同进程里有没有 `WlanSvc`，杀完要一起拉起来。
- 多网卡环境下开热点，尽量关掉 TUN，或者用 WinRT 的 `NetworkOperatorTetheringManager` 指定真正带 `InternetAccess` 的物理网卡当上游。
- 改完 `WfdPhyMode` 必须禁用再启用无线网卡，否则驱动不重读；验证速率也一定要连上真实客户端再看，别在 `clients=0` 时盯着事件日志里的 8001 瞎猜。

最后顺手把真正起效的两段 PowerShell 留在文末备查（管理员权限运行，其中 `0008` 按本机网卡索引替换）：

解锁 RZ616 热点 2401M（每次更新驱动后重跑一次）：

```
$k = 'HKLM:\SYSTEM\CurrentControlSet\Control\Class\{4d36e972-e325-11ce-bfc1-08002be10318}\0008'
Set-ItemProperty $k -Name WfdPhyMode -Value 3 -Type DWord
Disable-NetAdapter -Name WLAN -Confirm:$false
Enable-NetAdapter  -Name WLAN -Confirm:$false
```

清理 Clash 等软件残留导致的 ICS 幽灵共享标记（清完重启 `SharedAccess` 和 `ICSSVC`）：

```
$opts = New-Object System.Management.PutOptions
$opts.Type = 'UpdateOnly'
Get-WmiObject -Namespace root\Microsoft\HomeNet -Class HNet_ConnectionProperties |
  Where-Object { $_.IsIcsPublic -or $_.IsIcsPrivate } |
  ForEach-Object {
      $_.IsIcsPublic = $false
      $_.IsIcsPrivate = $false
      $_.Put($opts)
  }
```