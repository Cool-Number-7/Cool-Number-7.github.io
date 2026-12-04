---
layout: post
title: "使用钟馗之眼进行网络资产搜索与子域名收集"
date: 2026-12-04
permalink: /zoomeye-asset-search/
---

## 一、实验目的与工具

本次实验使用钟馗之眼（ZoomEye）查询 `example.com` 相关的网站资产，观察域名、端口、协议和 HTTP 响应头，并从查询结果中提取子域名。

与 ZoomEye 功能相近的网络空间搜索工具还有以下几种。本次实验的实际查询均在 ZoomEye 上完成。

| 工具 | 主要用途 |
| --- | --- |
| [FOFA](https://fofa.info/) | 查询按域名、端口、协议等条件匹配的网络资产 |
| [Shodan](https://www.shodan.io/) | 检索互联网主机及其对外提供的服务 |
| [Censys](https://censys.com/) | 检索主机、网站及 TLS 证书等信息 |

## 二、ZoomEye 查询过程

打开[钟馗之眼](https://www.zoomeye.org/)，在搜索框中输入以下语句，然后点击搜索：

```text
domain="example.com"
```

本次查询页面显示 4 条网站记录，其中最近一年的数据有 3 条。右侧端口统计显示，80 和 443 端口各有 2 条记录。

![ZoomEye 查询语句、结果数量和 HTTPS 记录]({{ '/assets/images/zoomeye-results-1.png' | relative_url }})

*图 1　域名查询语句、结果数量和 HTTPS 记录*

![ZoomEye 搜索结果中的两条 HTTP 记录]({{ '/assets/images/zoomeye-results-2.png' | relative_url }})

*图 2　搜索结果中的两条 HTTP 记录*

根据两张截图，将查询结果整理如下。

| 域名 | 端口 | 协议 | 页面标题 |
| --- | ---: | --- | --- |
| `www.example.com` | 443 | HTTPS | Example Domain |
| `example.com` | 443 | HTTPS | Example Domain |
| `example.com` | 80 | HTTP | Example Domain |
| `www.example.com` | 80 | HTTP | Example Domain |

在结果卡片的 `Header` 标签下，可以查看平台收录的 HTTP 响应头。例如，`example.com:443` 的记录中显示了响应状态 `HTTP/1.1 200 OK`、内容类型 `text/html` 和 `Server: cloudflare`。这些字段反映该条记录采集时的响应情况。

## 三、子域名收集与去重

我先以 `example.com` 为查询范围，再从四条网站记录中提取域名部分，去掉端口号并合并重复项。整理后得到 `example.com` 和 `www.example.com` 两个域名。

其中，`example.com` 是本次查询的根域名，`www.example.com` 是本次从结果中收集到的子域名。

| 收集到的子域名 | 发现来源 | 对应记录 |
| --- | --- | --- |
| `www.example.com` | ZoomEye 域名查询结果 | `www.example.com:80`、`www.example.com:443` |

同一个域名可以对应多个端口和服务。`www.example.com:80` 与 `www.example.com:443` 分别对应 HTTP 和 HTTPS，但在按域名去重时，只需保留一次 `www.example.com`。因此，本次查询的 4 条网站记录经整理得到 2 个不同的域名，其中有 1 个子域名。

## 四、实验总结

通过这次实验，我掌握了使用 ZoomEye 按域名查询网站资产的方法，也学会了从结果中读取端口、协议和 HTTP 响应头，并按域名去重整理子域名。查询结果中包含不同年份的记录，分析时应结合记录时间理解平台的收录情况。
