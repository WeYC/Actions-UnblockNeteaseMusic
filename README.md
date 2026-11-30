# UnblockNeteaseMusic
解锁网易云音乐客户端变灰歌曲

- 上游官方仓库：https://github.com/UnblockNeteaseMusic/server
- 构建基准：上游发版 tag [`v0.29.0`](https://github.com/UnblockNeteaseMusic/server/releases/tag/v0.29.0)（commit `de00782`）

## 特性

- 首次运行自动生成 `config.ini` 并自动读取

## v0.29.0 主要变化

- 支持 `xeapi` 加密，兼容更新的网易云客户端
- 可执行文件改为内嵌 Node.js 26（`@yao-pkg/pkg --sea`）
- 修复 Bilibili API 错误、酷我音轨 API
- 替换 JOOX API，更新默认签名证书
- 显示本地 VIP 图标

完整说明见上游 [release 页面](https://github.com/UnblockNeteaseMusic/server/releases/tag/v0.29.0)。

## config.ini

```ini
[source]
order = kugou bodian kuwo bilibili bilivideo

[cookie]
qq =
migu =
joox =

[env]
ENABLE_FLAC =
ENABLE_LOCAL_VIP =
MIN_BR =
LOG_LEVEL =
;其余见自动生成的 config.ini
```

- 默认只启用免 cookie 的音源
- 命令行 `-o` 优先于文件；`[env]` 对应上游环境变量表，真实环境变量优先于文件

## 下载

到 [Releases](https://github.com/WeYC/Actions-UnblockNeteaseMusic/releases) 下载 `unblockneteasemusic-win-x64.exe`，双击运行：

- 同目录会自动生成 `config.ini`，用记事本直接改，改完重启生效
- 默认监听 `8080`（HTTP）/ `8081`（HTTPS），把网易云客户端代理指向该端口即可

## Docker

```sh
docker pull ghcr.io/weyc/unblockneteasemusic:0.29.0
docker pull weycovo/unblockneteasemusic:0.29.0
docker run -d -p 8080:8080 -p 8081:8081 weycovo/unblockneteasemusic:0.29.0
```

镜像基于上游 `v0.29.0` 的 `Dockerfile`，多架构：`linux/amd64`、`linux/arm64`、`linux/arm/v6`、`linux/arm/v7`。

## 说明

- **自用** 不保证稳定性
