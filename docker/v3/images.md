# 用 Docker Hub 镜像部署 AA v3（fork 专用）

> **2026-12 上游变动**：上游在 12-02 `#885` 重写了 v3，并在 12-15 `#1127` 把 v2 也归档进 `_deprecated/`；
> 随后新的 v3 自托管栈重新落在主树：`server-v3/` + `docker/v3/`（单主域名 `/api/control`、`/mesh`、
> MCP 等）。本 fork 于 2026-12-16 按新结构恢复了 `docker-images-v3.yml`。
>
> 历史镜像仍可拉取：旧 v3 栈冻结在 `sha-2211bc1e4ac2`（2026-12-01），v2 冻结在 `sha-65aa2214d340`
> （2026-11-27）；两者都在这三个仓库里，不要和新 v3 混用。`docker-images-v2.yml` 已在 12-16 删除。

## 镜像

| 镜像 | 构建上下文 | Dockerfile | 说明 |
| --- | --- | --- | --- |
| `hraulein/agents-anywhere-control` | `server-v3/` | `server-v3/Dockerfile` | 控制面 `aa_control`（FastAPI）；`control`、`migrate` 共用 |
| `hraulein/agents-anywhere-web` | 仓库根目录 | `docker/v3/web.Dockerfile` | web-v3（Next.js standalone，需 `vendor/aap`、`web-v3/`、`changelog/`） |
| `hraulein/agents-anywhere-router` | `docker/v3/` | `docker/v3/router.Dockerfile` | MeshCall Router（v0.5.1，取自 npm `meshcall-router-linux-{x64,arm64}`） |

平台：`linux/amd64`、`linux/arm64`。Router 没有 `arm/v7` 二进制，不支持 32 位 ARM。

## 标签

| Tag | 含义 |
| --- | --- |
| `latest` | 上游 `main` 的最新一次成功构建（会移动） |
| `sha-<12 位>` | 构建所用的上游 commit，唯一确定一次构建 |
| `date-YYYYMMDD` | 构建日期（UTC），仅供人看 |

**要可复现就固定 `sha-` 标签**。仓库没有提交 lockfile，每次重建可能解析到不同的依赖。
工作流会自动清理旧 tag：每个仓库保留最新 20 个 `sha-*` 和 30 个 `date-*`（`latest` 不删）。

## 触发

- **定时**：每天 03:17（Asia/Shanghai）检查上游 `main`；`sha-<12>` 已存在时跳过。
- **手动**：Actions → `Docker Images v3` → `Run workflow`；`ref` 可填 tag/branch/sha，`force` 勾上则强制重建。

## 部署

新 v3 是**单主域名**栈：Caddy 负责 `/api/control/*` → control、`/mesh` → router、`/mcp`、`.well-known`、
`/d/*`、`/aa-drive/*` 和其余到 web 的路由。

```bash
cd docker/v3
cp .env.example .env      # 填 POSTGRES_PASSWORD / AA_CONTROL_SECRET / AA_ROUTER_PASSWORD / MESHCALL_ROUTER_AUTH / AA_DOMAIN

docker compose -f compose.yml -f compose.images.yml pull
docker compose -f compose.yml -f compose.images.yml up -d --no-build
```

`compose.images.yml` 用 `!reset` 清掉 `router`/`migrate`/`control`/`web` 的 `build:`，换成已发布镜像；
其余服务（PostgreSQL、Redis、Caddy、可选 RustFS/frps）仍走上游定义。`!reset` 需要 Compose **v2.24.4+**。

- 若前面已有自己的 nginx 终止 TLS，可不启 `caddy`，但需要把 `Caddyfile` 里的路由规则（尤其
  `handle_path /api/control/*` 去前缀、`/mesh` 与 `/mesh/*`、`.well-known` 重写、`/mcp`、`/healthz`、`/readyz`、
  `/aa-drive/*` 的 CORS）照搬到 nginx。
- `AA_IMAGE_TAG=sha-xxxx` 可固定版本；`AA_IMAGE_NAMESPACE` 可换命名空间。
- 首次管理员：`AA_CONTROL_SETUP_TOKEN`（`docker/v3/.env`）用于 `/auth/register`。

## 限制

- 镜像在 CI 里构建，不改变上游发布节奏；`latest` 跟随上游 `main`，可能包含未发布的改动。
- 上游版本 tag（`v2.x.x`）描述产品版本，v3 组件仍是 `3.0.0-alpha.x`，因此不生成 semver 标签。
- 镜像里不含 Caddy 配置和 `.env`；HTTPS、域名、密钥由 `docker/v3/` 的 `Caddyfile` 与 `.env` 决定。
