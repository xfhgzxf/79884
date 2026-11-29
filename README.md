# 79884

个人自用的直播源列表，每次自动重新探测可用线路并剔除死链（约每 3 天一次）。

当前内容：444 个频道，仅含**央视频道（39）/ 卫视频道（52）/ 地方频道（353）**，不含港澳台与境外频道。

## 直接引用

主地址（反代 raw，更新即时）：

```
https://gh-proxy.com/https://raw.githubusercontent.com/xfhgzxf/79884/main/live.m3u     # 直播源
https://gh-proxy.com/https://raw.githubusercontent.com/xfhgzxf/79884/main/epg.xml      # 节目单
```

备用（GitHub 官方 raw，国内可能被墙）：

```
https://raw.githubusercontent.com/xfhgzxf/79884/main/live.m3u
https://raw.githubusercontent.com/xfhgzxf/79884/main/epg.xml
```

jsDelivr（速度好，但分支缓存滞后，更新后可能数小时到数天仍返回旧版）：

```
https://cdn.jsdelivr.net/gh/xfhgzxf/79884@main/live.m3u
https://cdn.jsdelivr.net/gh/xfhgzxf/79884@main/epg.xml
```

## 用法

- 播放器「直播源 / 列表订阅」里填上面 live.m3u 的地址；EPG 订阅选 XML 格式填 epg.xml。
- 列表更新后 jsDelivr 分支地址可能仍是旧版；要求即时生效就用上面 gh-proxy 主地址。
- 格式：m3u（首行 `#EXTM3U`，带 `group-title` 分组与 `tvg-name`）。
- 节目单只包含列表里实际存在的频道，由公开 XMLTV 数据裁剪生成。

## 说明与声明

- **来源**：本列表中的播放地址均抓取自互联网上他人公开发布的 IPTV 汇总项目（如 best-fan/iptv-sources、Supprise0901/TVBox_live、vbskycn/iptv、hujingguang/ChinaIPTV、iptv-org 等）。本仓库只做可用性探测、去重与格式整理，**不存储、不转码、不代理任何音视频内容**，也不提供任何频道源的搭建服务。
- **用途**：仅供个人学习与技术研究（m3u 解析、批量可用性探测）使用，请勿用于商业用途或二次分发。
- **版权**：所有频道内容及其标识的版权归原权利方所有。本项目与任何电视台、运营商均无关联，也不代表其授权。是否可观看取决于你自己的网络环境与当地法律，请自行判断是否使用。
- **下架**：如权利人认为本仓库内容侵犯其权益，请在本仓库提交 Issue 说明，我会在收到通知后 48 小时内删除相关条目或整个仓库。
- **不含**：港澳台及境外频道、付费频道、任何账号 / 密钥 / 个人信息。
- **稳定性**：公开源随时可能失效，仓库只保证「探测当时可用」。列表按需更新，不承诺持续可用。

## 结构

| 文件 | 说明 |
| --- | --- |
| `live.m3u` | 直播源列表（444 频道） |
| `epg.xml` | 裁剪后的节目单（XMLTV） |
| `live.json` | JSON 形式的直播配置（含 EPG 接口，部分 TVBox 系软件用） |
