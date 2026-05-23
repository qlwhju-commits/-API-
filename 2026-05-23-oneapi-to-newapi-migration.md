# OneAPI → New API 迁移实施计划

> **给执行者：** 这是一份服务器迁移操作指南，不需要写代码。每条命令复制到服务器上即可执行。用 `[ ]` 标记完成进度。

**目标：** 将 CentOS 服务器上的 OneAPI 替换为 New API（QuantumNous 版），保留全部数据，改名 "qwq api"，换掉 logo。

**环境：** CentOS + Docker（yum 安装），SQLite 数据库在 `/home/one-api/data`，端口 3000，单用户。

**预计耗时：** 10-15 分钟

---

### Task 1: 备份数据库

**服务器路径：** `/home/one-api/data/`

- [ ] **Step 1: 确认数据库文件存在**

```bash
ls -lh /home/one-api/data/one-api.db
```

期望输出：能看到文件大小（如 `42M` 之类的），不是 "No such file"。

- [ ] **Step 2: 创建备份**

```bash
cp /home/one-api/data/one-api.db /home/one-api/data/one-api-backup-$(date +%Y%m%d).db
```

- [ ] **Step 3: 验证备份**

```bash
ls -lh /home/one-api/data/one-api-backup-*.db
```

期望：看到两个文件，大小一样。

---

### Task 2: 停止旧 OneAPI 容器

- [ ] **Step 1: 查看运行中的容器**

```bash
docker ps --filter "name=one-api"
```

期望：看到 `justsong/one-api` 在运行。

- [ ] **Step 2: 停止并删除容器（不删数据卷）**

```bash
docker stop one-api && docker rm one-api
```

期望输出：
```
one-api
one-api
```

- [ ] **Step 3: 确认容器已删除**

```bash
docker ps -a --filter "name=one-api"
```

期望：没有输出（容器不存在了）。

---

### Task 3: 部署 New API

- [ ] **Step 1: 拉取 New API 镜像**

```bash
docker pull calciumion/new-api:latest
```

- [ ] **Step 2: 启动 New API 容器**

```bash
docker run --name new-api -d \
  --restart always \
  -p 3000:3000 \
  -e TZ=Asia/Shanghai \
  -v /home/one-api/data:/data \
  calciumion/new-api:latest
```

> **说明：** 数据目录复用原来的 `/home/one-api/data`，容器启动时会自动检测 `one-api.db` 并执行数据库迁移。

- [ ] **Step 3: 查看启动日志（等待 migrate 完成）**

```bash
docker logs -f new-api
```

等待看到类似下面这行后按 `Ctrl+C` 退出：

```
New API vX.X.X  ready in XXX ms
```

如果看到 `migrate success` 或数据库相关日志，说明数据迁移成功。

---

### Task 4: 验证数据迁移

- [ ] **Step 1: 访问 New API**

浏览器打开：`http://你的服务器IP:3000`

- [ ] **Step 2: 用原来的账号密码登录**

- [ ] **Step 3: 检查以下数据是否完整**

| 检查项 | 路径 |
|--------|------|
| API Key | 后台 → API Keys |
| 渠道 | 后台 → Channels |
| 额度余额 | 后台 → 首页查看 |
| 用户信息 | 后台 → Users |

---

### Task 5: 修改品牌名称和 Logo

- [ ] **Step 1: 进入系统设置**

后台 → Settings → System Settings（系统设置）

- [ ] **Step 2: 修改系统名称**

找到 **System Name** 字段，将 `New API` 改为 `qwq api`，保存。

- [ ] **Step 3: 修改 Logo**

找到 **Logo** 字段，填入自定义 logo 图片的 URL。

> **注意：** New API 前端资源是嵌入到 Go 二进制里的（Docker 容器内没有独立文件），无法通过挂载文件替换。只能通过后台设置 Logo URL 来更换。

准备 Logo 图片：
1. 把 logo 图片上传到任意图床（如路过图床、GitHub Issues、你自己的服务器）
2. 得到一个图片直链 URL，例如 `https://example.com/logo.png`
3. 把这个 URL 填入后台 Logo 字段，保存

> 如果不想用外部图床，可以在服务器上用 Python 快速搭一个静态文件服务：
> ```bash
> cd /home/one-api && nohup python3 -m http.server 8080 &
> ```
> 然后把图片放 `/home/one-api/logo.png`，Logo 字段填：`http://你的IP:8080/logo.png`

- [ ] **Step 4: 刷新页面验证**

退出重新登录，确认左上角显示的是 `qwq api` 和新 logo。

---

### Task 6: 功能测试

- [ ] **Step 1: 测试 API 调用**

用任意客户端（ChatBox、LobeChat 等）发一个测试请求，确认能正常返回。

- [ ] **Step 2: 检查旧功能**

确认渠道设置、额度扣减、日志记录都正常。

---

### Task 7: 回滚方案（如有问题）

```bash
docker stop new-api && docker rm new-api

docker run --name one-api -d \
  --restart always \
  -p 3000:3000 \
  -e TZ=Asia/Shanghai \
  -v /home/one-api/data:/data \
  justsong/one-api
```

数据没变，回滚后一切恢复原样。

---

## 完成检查清单

- [ ] 旧 OneAPI 已停
- [ ] New API 容器正常运行
- [ ] 数据库迁移成功
- [ ] 用户/渠道/API Key/额度完整
- [ ] 左上角显示 "qwq api"
- [ ] 左上角显示自定义 logo
- [ ] API 调用正常
- [ ] 备份文件保留
