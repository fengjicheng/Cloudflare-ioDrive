# ioDrive

<p align="center">
  <img src="./docs/images/logo/logo.svg" width="110" alt="ioDrive Logo">
</p>

<p align="center">
  跑在 Cloudflare Workers 上的文件管理与分享系统：<b>D1 存元数据，R2 / S3 存文件，Turnstile 挡滥用</b>。<br>
  一个 Cloudflare 账号即可部署，无需服务器和运维。
</p>

<p align="center">
  <a href="https://demo.iodevo.com">演示站</a> ·
  <a href="./docs/DEPLOYMENT_GUIDE.md">部署指南</a> ·
  <a href="./docs/MAINTENANCE.md">维护指南</a> ·
  <a href="./docs/README_EN.md">English</a> ·
  <a href="./docs/README_JA.md">日本語</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-GPL--3.0-blue?style=flat-square" alt="License">
  <img src="https://img.shields.io/github/stars/devhunk/Cloudflare-ioDrive?style=flat-square" alt="Stars">
  <img src="https://img.shields.io/github/forks/devhunk/Cloudflare-ioDrive?style=flat-square" alt="Forks">
  <img src="https://img.shields.io/github/issues/devhunk/Cloudflare-ioDrive?style=flat-square" alt="Issues">
</p>

---

## 功能

| 模块 | 能力 |
|------|------|
| 文件管理 | 上传（≤20 MB 单次直传，更大自动分片，最多 6 并发）、新建文件夹、面包屑导航、当前目录搜索、移动、批量删除、批量分享 |
| 分享 | `/s/:token` 分享页，可设有效期与「无广告」模式，统计下载次数，生成 curl / Aria2 命令 |
| 公共上传 | `/upload` 免登录上传，Turnstile 验证，目标目录与大小上限由环境变量控制（默认 2 GiB） |
| 上传链接 | `/u/:keyId` 专属上传页，按小时设有效期、指定目标目录、统计使用次数 |
| 图库 | `/gallery` 浏览 `gallery/` 下的图片 |
| 图床 | `/imgbed` 免登录图床，Turnstile 验证，单图 ≤10 MB，落盘 `uploads/imgbed/` |
| PicGo | `POST /api/picgo`，用上传链接作为 Bearer Token，单文件 ≤20 MB |
| 公开图片流 | `GET /f/:key` 只放行图片类型，长缓存，供图库 / 图床 / PicGo 生成直链 |
| 随机图片 API | `GET /random` 按目录白名单随机取图，返回 302 / JSON / 纯文本，目录索引缓存 24h |
| WebDAV | `/dav` 支持 `OPTIONS/PROPFIND/GET/PUT/DELETE/MKCOL/MOVE/COPY/PROPPATCH`，HTTP Basic 鉴权 |
| 多存储后端 | 原生 R2 绑定 + 多套 S3 兼容后端（R2 / AWS / B2 / MinIO / 阿里云 OSS / 腾讯云 COS / Wasabi / DigitalOcean / 火山引擎 / 自定义），可设主存储与同步写入，控制台可增删改并测试连通性 |
| 日志 | 下载日志与上传日志记录 IP、国家/地区、浏览器 / 系统 / 设备、来源、分享来源、下载完成状态 |
| 内容审核 | 上传后异步审核（ModerateContent / 自建 NSFWJS），命中 adult 直接删除并留日志，默认关闭 |
| 演示模式 | `DEMO_MODE=true` 时全部写请求返回 403，GET 走内置 mock 数据，不注入任何生产密钥 |
| 运维 | D1 单表 `kv` + 版本化迁移；Cron 每 30 分钟清理过期分片会话与日志 |

## 截图

| 管理后台 | 上传 | 分享页 |
|---|---|---|
| <img src="./docs/images/screenshots/dashboard.jpg" width="360"> | <img src="./docs/images/screenshots/upload.png" width="360"> | <img src="./docs/images/screenshots/share.png" width="360"> |

更多截图见 `docs/images/screenshots/`。

## 部署

### 一键部署（GitHub Actions）

1. Fork 本仓库到自己的 GitHub 账号。
2. 在仓库 **Settings → Secrets and variables → Actions** 添加：

   | Secret | 说明 |
   |--------|------|
   | `CLOUDFLARE_API_TOKEN` | 用「编辑 Cloudflare Workers」模板创建的令牌，再补上账户级 D1 / R2 / Turnstile 权限 |
   | `CLOUDFLARE_ACCOUNT_ID` | Cloudflare 账户 ID |
   | `ADMIN_PASS` | 管理员密码，规则见下表 |

   `ADMIN_PASS` 的处理规则：

   | 情况 | 结果 |
   |------|------|
   | 已设置 Secret | 直接使用，日志不显示 |
   | 未设置 + 私有仓库 | 自动生成，部署日志中显示一次 |
   | 未设置 + 公开仓库 | 创建任何资源前中止，提示先设置 |

3. 打开 **Actions → 🚀 一键部署 ioDrive → Run workflow**，填写域名（如 `example.com`）、路由前缀（`drive` → `drive.example.com`）、Worker 名称（默认 `iodrive`）。
4. 等待约 2–3 分钟，完成后访问 `https://<路由前缀>.<域名>`。

一键部署会自动创建 R2 桶、D1 数据库、Turnstile 站点，开启 R2 公开访问（r2.dev，同时写入 `R2_PUBLIC_DOMAIN`），生成 `JWT_SECRET` 并写入 Worker Secret，上传与下载开箱可用。r2.dev 有频率限制，正式站点建议在 R2 绑定自定义域名，并在 Run workflow 时填入 `r2_public_domain`。多 S3 后端同步仍需完整部署或手动配置 `STORAGE_CONFIG`。

### 完整部署

手动创建资源、配置 10 个 Secrets，获得全部功能：见 [docs/DEPLOYMENT_GUIDE.md](./docs/DEPLOYMENT_GUIDE.md)。

### 本地开发

```bash
npm ci
cp wrangler.toml.example wrangler.toml   # 填 account_id、D1 数据库 ID、域名与 [vars]
cp .dev.vars.example .dev.vars           # 填 ADMIN_PASS、JWT_SECRET、Turnstile、存储密钥
npx wrangler d1 migrations apply META_DB --local
npm run dev
```

```bash
npm run check   # tsc --noEmit + wrangler dry-run 构建，非行为测试
```

要求 Node ≥ 22。

## 配置

### 变量（`wrangler.toml` 的 `[vars]`）

| 变量 | 必需 | 说明 |
|------|------|------|
| `SITE_ID` | 是 | 实例唯一标识，用于 KV 缓存与 JWT 隔离；修改后已有登录态全部失效 |
| `ADMIN_USER` | 是 | 管理员用户名，登录后可在控制台修改 |
| `TURNSTILE_SITE_KEY` | 是 | Turnstile 站点密钥（公开值） |
| `APP_DOMAIN` | WebDAV 需要 | Worker 对外域名，不带协议；WebDAV 内部回调依赖此值 |
| `PUBLIC_UPLOAD_PATH` | 否 | 公共上传默认目录，默认 `uploads/public/` |
| `PUBLIC_UPLOAD_MAX_BYTES` | 否 | 公共分片上传上限（字节），默认 `2147483648`（2 GiB） |
| `PUBLIC_DOMAIN` / `R2_PUBLIC_DOMAIN` | 否 | 对象存储直链域名，用于生成直链 URL |
| `STORAGE_CONFIG` | 否 | 多后端存储配置，JSON 数组：`[{"name":"main","provider":"aws","endpoint":"s3.amazonaws.com","bucket":"my-bucket","region":"us-east-1","primary":true,"sync":true}]` |
| `WEBDAV_ENABLED` | 否 | `true` 启用 WebDAV，默认关闭 |
| `WEBDAV_USER` | 否 | WebDAV Basic 用户名 |
| `RANDOM_ENABLED` | 否 | `true` 启用随机图片 API |
| `RANDOM_ALLOWED_DIRS` | 否 | 随机图片允许的目录，CSV；留空不限制 |
| `DEMO_MODE` | 否 | 只读演示开关，仅演示 Worker 设 `true` |

### 密钥（`wrangler secret put`）

| 密钥 | 说明 |
|------|------|
| `ADMIN_PASS` | 初始管理员密码 |
| `JWT_SECRET` | HS256 签名密钥；生成：`node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` |
| `TURNSTILE_SECRET` | Turnstile 服务端密钥 |
| `R2_ACCESS_KEY` / `R2_SECRET_KEY` | R2 预签名下载用的访问密钥 |
| `S3_CREDENTIALS` | 多后端凭据 JSON：`{"main":{"accessKey":"...","secretKey":"..."}}` |
| `S3_ACCESS_KEY` / `S3_SECRET_KEY` | 单 S3 后端旧变量，仍兼容 |
| `S3_ENDPOINT` / `S3_BUCKET` / `S3_REGION` | 单 S3 后端旧变量，仍兼容 |
| `WEBDAV_PASS` | WebDAV Basic 密码；WebDAV 凭证也建议用 Secret 注入 |

在控制台修改管理员账号后，新密码以随机盐 + PBKDF2-SHA256（21 万次迭代）哈希存入 D1；此后登录不再比对 `ADMIN_PASS`。

### 绑定与定时任务

```toml
[[d1_databases]]            # 必需
binding = "META_DB"
database_name = "iodrive-meta"
database_id = "<your-d1-uuid>"
migrations_dir = "database/migrations"

[[r2_buckets]]              # 可选，原生 R2
binding = "DRIVE"
bucket_name = "iodrive"

[[kv_namespaces]]           # 可选，文件索引缓存
binding = "CACHE_KV"
id = "<your-kv-id>"

[[ratelimits]]              # 可选，Workers 限流
name = "RATE_LIMITER"
namespace_id = "1001"
[ratelimits.simple]
limit = 100
period = 60

[triggers]                  # 清理过期分片会话与日志
crons = ["*/30 * * * *"]
```

部署前应用迁移；`CLOUDFLARE_D1_API_TOKEN` 具备 D1 Edit 权限时 CI 会自动执行：

```bash
npx wrangler d1 migrations apply META_DB --remote
```

## 项目结构

```
src/
├── index.ts              # 入口：页面路由、API 挂载、演示边界、SEO、scheduled 清理
├── auth.ts               # 登录、JWT 签发与校验、管理员账号配置
├── files.ts              # 文件列表、建目录、移动、批量删除
├── upload.ts             # 控制台单文件 / 分片上传
├── upload-public.ts      # 公共上传（Turnstile + 上传链接）
├── upload-keys.ts        # 上传链接管理
├── upload-logs.ts        # 上传日志
├── download.ts           # 预签名下载、下载令牌、beacon、下载日志
├── share.ts              # 分享记录管理
├── storage*.ts           # 存储引擎抽象、多后端配置、路径安全、S3 签名上传
├── metadata-store.ts     # D1 单表 kv 元数据层
├── moderation*.ts        # 内容审核与审核管理 API
├── gallery.ts imgbed.ts picgo.ts   # 图库、图床、PicGo 接口
├── random.ts             # 随机图片 API
├── webdav*.ts            # WebDAV 服务与 PROPFIND XML
├── cache.ts turnstile.ts rate-limit.ts ua-parser.ts maintenance.ts demo-mode.ts ...
└── html/                 # dashboard / login / share / public-upload / upload-key / gallery / imgbed / demo
database/migrations/      # D1 版本化迁移
.github/workflows/        # deploy.yml（生产 + 演示）、simple-deploy.yml（一键部署）、deploy-button.yml
scripts/                  # auto-provision.js（一键部署资源创建）、migrate-to-d1.ts
docs/                     # 部署指南、维护指南、英文 / 日文 README、截图
wrangler.toml.example     # 配置模板
```

## API

所有接口挂在 `/api` 下并开放 CORS。管理接口需 `Authorization: Bearer <JWT>`，JWT 通过登录获取：

```bash
curl -X POST https://drive.example.com/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"<ADMIN_PASS>","turnstile":"<token>"}'
```

| 分组 | 端点 | 鉴权 |
|------|------|------|
| 认证 | `POST /api/auth/login`；`GET/PUT /api/auth/admin-config` | 公开 / JWT |
| 文件 | `GET /api/files`、`GET /api/files/folders`、`GET /api/files/:key`、`POST /api/files/folder`、`POST /api/files/move`、`POST /api/files/batch-delete`、`DELETE /api/files/:key` | JWT |
| 控制台上传 | `POST /api/upload/{single,init,part,complete,abort}` | JWT |
| 公共上传 | `POST /api/upload-public/{single,init,part,complete,abort}` | Turnstile |
| 上传日志 | `GET /api/upload-logs/logs`、`DELETE /api/upload-logs/logs[/:logKey]` | JWT |
| 下载 | `POST /api/download/token`、`POST /api/download/beacon`；`GET /api/download/presign/:key` | Turnstile / JWT |
| 下载日志 | `GET /api/download/logs`、`DELETE /api/download/logs[/:logKey]` | JWT |
| 分享 | `GET /api/share/info/:token`；`GET/POST /api/share`、`POST /api/share/batch`、`DELETE /api/share/:token` | 公开 / JWT |
| 上传链接 | `GET /api/upload-keys/validate/:id`；`GET/POST /api/upload-keys`、`DELETE /api/upload-keys/:id` | 公开 / JWT |
| 存储 | `GET/POST/PUT/DELETE /api/storage/backends[/:name]`、`POST /api/storage/{status,test}`、`GET /api/storage/providers` | JWT |
| 审核 | `GET/PUT /api/moderation/config`、`POST /api/moderation/test`、`GET/DELETE /api/moderation/logs[/:id]` | JWT |
| 图库 / 图床 | `GET /api/gallery/list`；`POST /api/imgbed/upload`（Turnstile）、`GET /api/imgbed/list`、`DELETE /api/imgbed/:key`（JWT） | 公开 / JWT |
| PicGo | `POST /api/picgo` | Bearer 上传链接 |
| 随机图片 | `GET /random`；`POST /api/random/refresh` | 公开 / JWT |
| WebDAV | `/dav` 下全部方法 | HTTP Basic |

页面与公开资源：`/` `/dashboard` `/login` `/upload` `/gallery` `/imgbed` `/s/:token` `/u/:keyId` `/f/:key`。

## 文档与贡献

- 部署：[docs/DEPLOYMENT_GUIDE.md](./docs/DEPLOYMENT_GUIDE.md)
- 维护、迁移与发布约定：[docs/MAINTENANCE.md](./docs/MAINTENANCE.md)
- 安全报告：[SECURITY.md](./SECURITY.md)
- 提交前跑 `npm run check`；不要提交 `wrangler.toml`、`.dev.vars`、`dist/`
- 数据库变更新增编号迁移文件，不改已应用的迁移
- Issue 请附复现步骤与环境信息，先搜是否已有同类问题

## License

GPL-3.0 © 2026 [MareixHunk](https://github.com/Mareixcode)
