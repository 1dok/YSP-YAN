# YSP-Yang

央视频直播代理（Rust 版，`iptv-rust`），多阶段构建打出极小 `scratch` 运行时镜像。

## 接口

| 说明 |路由 |
|---|---|
| 订阅清单 |`/list.m3u` |
| 频道播放列表 |`/live/<ch>.m3u8` |
| 切片 | `/segment/<ch>/<id>.ts` |
| 频道表（JSON） | `/channels` 
| 健康检查 | `/health` 

## Docker

镜像由 GitHub Actions 自动构建并发布到 GHCR（`linux/amd64` + `linux/arm64`），main 分支每次推送自动重建：

```bash
docker pull ghcr.io/judy-gotv/ysp-yang:latest
docker run -d --name ysp-yang -p 19980:8787 \
  -v /opt/ysp:/app/channels.yaml \
  ghcr.io/judy-gotv/ysp-yang:latest

```

跑起来后订阅地址：`http://<host>:19980/list.m3u`

自定义端口 / 频道表：

```bash
docker pull ghcr.io/judy-gotv/ysp-yang:latest
docker run -d --name ysp-yang -p 19980:8787 \
  -v /opt/ysp:/app/channels.yaml \
  ghcr.io/judy-gotv/ysp-yang:latest

```

## 本地构建

```bash
docker build -f Dockerfile.rust -t ysp-yang .
```
