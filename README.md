# MiroTalk C2C for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。

## 应用信息

- 上游项目：https://c2c.mirotalk.com
- Docker 镜像：`mirotalk/c2c`（按官方当前镜像 digest 固定）
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker compose up -d
```

本 Compose 按官方 `docker-compose.template.yml` 使用非 root 用户、8080 端口和只读环境配置；TOS 宿主端口 14566 映射到容器 8080。部署前必须替换 `API_KEY_SECRET`，并按需配置 TURN。该应用为无数据库的实时 WebRTC 服务，不需要持久化业务卷。

## 状态

- 本地说明材料已准备。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
