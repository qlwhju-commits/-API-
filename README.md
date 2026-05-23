# OneAPI → New API 迁移记录

**日期：** 2026-05-23
**服务器：** 阿里云 ECS 香港区（8.218.11.20）
**版本：** New API v1.0.0-rc.8

---

## 背景

原部署 OneAPI（`justsong/one-api`），单一 Docker 容器运行，SQLite 数据库，单用户自用。因功能需求（更广模型支持、格式互转、计费系统、现代 UI）迁移到 QuantumNous 版 New API。

## 原始环境

```bash
# OneAPI 部署方式（单条 docker run）
docker run --name one-api -d --restart always -p 3000:3000 \
  -e TZ=Asia/Shanghai \
  -v /home/one-api/data:/data \
  justsong/one-api
```

- 端口：3000
- 数据库：SQLite，`/home/one-api/data/one-api.db`（148K）
- 无 Nginx，无域名，直连 IP

## 迁移步骤

### 1. 备份
```bash
cp /home/one-api/data/one-api.db /home/one-api/data/one-api-backup-20260523.db
```

### 2. 停旧
```bash
docker stop one-api && docker rm one-api
```

### 3. 部署 New API
```bash
docker pull calciumion/new-api:latest
docker run --name new-api -d --restart always -p 3000:3000 \
  -e TZ=Asia/Shanghai \
  -v /home/one-api/data:/data \
  calciumion/new-api:latest
```

容器启动日志：`New API v1.0.0-rc.8 ready in 1229 ms`，数据库自动迁移成功。

### 4. 品牌定制

通过后台系统设置完成：
- **名称：** `New API` → `qwq api`
- **Logo：** 自定义图片转 data URL 填入

> Logo 技术细节：New API 前端资源嵌入 Go 二进制，无法直接挂载文件替换。96x750 原图通过 Pillow 缩至 128x128（25KB），转 base64 data URL（~34KB），填入后台 Logo 字段。

### 5. 功能测试

API 调用、渠道、令牌、日志均正常。

## 当前架构

```
客户端 → 香港 ECS (New API :3000) → 上游 API（OpenAI/Claude/Gemini 等）
```

## 后续规划

- 接入支付（EPay/Stripe）
- 开放用户注册
- 配置 Nginx + 域名
- 可搭配 LobeChat / OpenWebUI 前端

## 关键文件

- 设计文档：`docs/superpowers/specs/2026-05-23-oneapi-to-newapi-migration-design.md`
- 实施计划：`docs/superpowers/plans/2026-05-23-oneapi-to-newapi-migration.md`
- New API 源码：`D:\new-api\`（本地克隆，用于查找配置项）
- 备份文件：服务器 `/home/one-api/data/one-api-backup-20260523.db`
