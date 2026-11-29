# iptv

自动探测更新的直播源（每 3 天刷新，剔除死链）。共 500+ 频道：央视 / 卫视 / 港澳台 / 地方 / 国际。

## 直接引用

```
https://cdn.jsdelivr.net/gh/xfhgzxf/79884@main/live.m3u
```

备用（可能被墙）：

```
https://raw.githubusercontent.com/xfhgzxf/79884/main/live.m3u
```

## 说明

- 格式：m3u（`#EXTM3U`），带 `group-title` 分组与 `tvg-name`
- EPG：`http://epg.51zmt.top:8000/api/diyp/`
- 在影视仓 / TVBox 系软件的「直播源」或「接口」里直接填上面的地址即可
- 源地址来自公开网络，随时可能失效，本仓库只做可用性探测与去重
