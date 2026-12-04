---
layout: post
title: "使用 ZoomEye 进行网络资产搜索与子域名收集"
date: 2026-12-04
categories: [网络安全, 实验记录]
---

## 一、实验目的与工具

本次作业了解与 ZoomEye 功能相近的网络空间搜索工具，并使用 ZoomEye 查询公开的网络资产信息，学习如何从结果中识别子域名。实际操作平台为 [ZoomEye](https://www.zoomeye.ai/)。

| 工具 | 网址 | 简介 |
| --- | --- | --- |
| ZoomEye（钟馗之眼） | [zoomeye.ai](https://www.zoomeye.ai/) | 检索互联网设备与网站的公开收录信息 |
| FOFA | [fofa.info](https://fofa.info/) | 网络空间资产搜索 |
| Shodan | [shodan.io](https://www.shodan.io/) | 检索主机、端口和服务信息 |
| Censys | [censys.com](https://censys.com/) | 查询主机、网站和证书数据 |

以上列举的其他工具仅作介绍，未作为本次实验的数据来源。

## 二、ZoomEye 查询过程

我在 ZoomEye 搜索框输入：

```text
hostname="www.example.com"
```

截图所示查询页面显示约 **1,787 条结果**，其中“最近一年数据”为 **226 条**。右侧分类显示设备约 **1,785** 条、网站 **2** 条。这些是平台对查询条件的匹配记录，**不是 1,787 个子域名**；数据也可能包含不同时期的历史记录。

在可见结果中，一条记录显示 `89.44.197.240:22`，主机名为 `www.example.com`，端口为 22，协议为 SSH，系统字段显示 Ubuntu，Banner 显示 `SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.5`。另一条可见记录显示 `89.43.111.39:22`，同样是 SSH 相关结果。这里只描述截图中能看到的字段，不据此推断服务器当前仍在线或存在安全漏洞。

> **实验截图：** 原始 ZoomEye 查询截图已在作业对话中提供。博客仓库暂未取得该图片的可公开访问文件，待上传到仓库 `assets/images/` 后在此嵌入。

## 三、子域名收集方法与当前结果

子域名是根域名前面增加名称的域名，例如 `www.example.com`。而 `example.com/login` 是网页路径，不属于子域名。

本次截图中的查询条件已限定为 `www.example.com`，所以可确认页面展示了这个主机名，但无法从这张截图归纳 `example.com` 下的其他子域名。收集时应改用 ZoomEye 的域名条件：

```text
domain="example.com"
```

查看结果的“主机名”或“域名”字段，逐条记录属于 `example.com` 的具体名称并去重，再对每个候选名称使用 `hostname="具体子域名"` 核对。通配符名称 `*.example.com` 不能直接作为具体主机计数。

| 子域名 | 来源 | 当前证据 |
| --- | --- | --- |
| `www.example.com` | ZoomEye 主机名查询截图 | 截图中可见 |
| 其他名称 | 尚无根域名查询截图 | 暂不填写，避免编造结果 |

ZoomEye 的查询结果是平台收录的数据。某个名称没有搜索结果，只能说明本次查询未返回收录记录，不能证明该子域名不存在。

## 四、实验小结

通过本次查询，我了解了 ZoomEye 的主机名检索方式，并学会从资产结果中辨认主机名、IP、端口、服务 Banner 与数据时间。子域名收集必须以根域名范围内出现的不同主机名为依据，不能把同一主机名对应的多条服务记录当成多个子域名。后续需要补充 `domain="example.com"` 的搜索结果截图，才能形成完整的子域名清单。

**参考资料：** [ZoomEye 帮助中心](https://www.zoomeye.ai/help)、[Shodan 查询语法](https://book.shodan.io/getting-started/query-syntax/)、[Censys 查询语言](https://docs.censys.com/docs/censys-query-language)。
