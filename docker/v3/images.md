# 用 Docker Hub 镜像部署 AA v3（fork 专用）

> **2026-12 上游变动**：`anywhere-labs/Agents-Anywhere` 已把两代旧代码都归档进 `_deprecated/`。
> - 12-02 `#885` 把旧 v3 的 `server-v3/`、`docker/v3/` 移走；
> - 12-15 `#1127`（archive v2）把 v2 的 `server/`、`web-next/`、`docker/Dockerfile` 也归档了。
>
> 本 fork 的两个构建工作流随之失效并已删除：v3 工作流在 `0c960728` 删除，v2 工作流在 2026-12-16 删除。
> 已发布镜像**全部冻结**，仍可照常拉取使用：
> - v3：`sha-2211bc1e4ac2`（2026-12-01 最后一次成功构建，`latest` 与它同 digest）
> - v2：`sha-65aa2214d340`（2026-11-27；上游 v2 自 11-23 起没有功能改动，`latest` 与它同 digest）
>
> 上游在 12-15/16 已经带回重写后的新 v3 结构（`server-v3/`、`docker/v3/`），本 fork 尚未为它添加新的构建工作流。

上游的 `docker/v3/compose.yml` 全部在服务器本地构建。这个 fork 额外提供：

| 文件 | 作用 |
| --- | --- |
| `docker/v3/compose.images.yml` | compose override，把 `build:` 换成已发布的 `image:`，服务器上不再需要构建 |
| `docker/v3/images.md` | 本文件 |

## v3 镜像

| 镜像 | 来源 | 说明 |
| --- | --- | --- |
| `hraulein/agents-anywhere-control` | `server-v3/Dockerfile` | 控制面 `aa_control`，`control`、`migrate`、`s3-bucket` 三个服务共用 |
| `hraulein/agents-anywhere-web` | `docker/v3/web.Dockerfile` | web-v3（Next.js standalone），`/api/control/*` 转发目标在构建时固定为 `http://control:8080` |
| `hraulein/agents-anywhere-router` | `docker/v3/router.Dockerfile` | MeshCall Router，从 `meshcall-router-linux-{x64,arm64}@0.4.0` 取二进制 |

## v2 镜像

| 镜像 | 来源 | 说明 |
| --- | --- | --- |
| `hraulein/agents-anywhere` | `docker/Dockerfile` | v2 一体化镜像：`server/`（FastAPI）+ 构建后的 `web-next/` 静态站，监听 8000，数据卷 `/data`；compose 模板见 [`docker/v2/compose.yml`](../v2/compose.yml) |

v2 与 v3 用**不同仓库**区分，tag 规则完全一致（见下文），不用前缀也能分清。DSH 插件目前仍只支持 v2。
v2 工作流已移除（上游归档了 v2），现有 v2 镜像即最后版本 `sha-65aa2214d340`。

早期版本发布过 `hraulein/agents-anywhere-server`，它和这里的 `-control` 内容相同（都来自 `server-v3/Dockerfile`）；改名后旧仓库不再更新，可以在 Docker Hub 上删掉。

平台：`linux/amd64`、`linux/arm64`。Router 没有 `arm/v7` 二进制，所以不支持 32 位 ARM。

## 标签

四个仓库使用同一套 tag：

| Tag | 含义 |
| --- | --- |
| `sha-<12 位>` | 构建所用的上游 commit，唯一确定一次构建 |
| `date-YYYYMMDD` | 构建日期（UTC），同一天多次构建会互相覆盖，仅供人看 |
| `latest` | 该仓库最后一次成功构建（已冻结，不再移动） |

仓库没有提交 lockfile，`yarn install` / `uv sync` 每次都会重新解析依赖，所以同一个 commit 隔一段时间重建，
内容可能不同。**要可复现就固定 `sha-` 标签**，不要用 `latest`。

两个工作流都曾自动清理旧 tag（每个仓库保留最新 20 个 `sha-*` 和 30 个 `date-*`）；现在两个工作流都已删除，
不会再清理，也不会再推送新 tag。

## 一次性准备：仓库 secrets

在 fork 仓库 `hraulein/Agents-Anywhere` → `Settings → Secrets and variables → Actions → New repository secret`：

| Secret | 值 |
| --- | --- |
| `DOCKERHUB_USERNAME` | Docker Hub 用户名（不是邮箱） |
| `DOCKERHUB_TOKEN` | Docker Hub → Account settings → Personal access tokens，权限 **Read & Write** |
| `GOTIFY_SERVER`（可选） | Gotify 服务地址，例如 `https://gotify.example.com` |
| `GOTIFY_TOKEN`（可选） | Gotify 应用 token |

没有 Gotify 的两个 secret 时，构建照常进行，只是不发通知。首次推送镜像会自动在 Docker Hub 建**公开**仓库。

## 触发

两个工作流（`docker-images-v2.yml`、`docker-images-v3.yml`）都已删除，不会再有定时构建，也不会再推送新 tag。
如果需要重建某一代旧镜像，从 git 历史取回对应 workflow，并把 `ref` 固定到仍然包含相应源码的 commit
（v3 用 `2211bc1e4ac2`，v2 用 `65aa2214d340` 或更早）；直接对上游 `main` 运行会因路径缺失而失败。

## 部署

服务器上按上游文档初始化，然后改用 override 拉取镜像：

```bash
cd docker/v3
./init.sh aa.example.com --drive          # 与上游文档相同，生成 .env

docker compose -f compose.yml -f compose.images.yml pull
docker compose -f compose.yml -f compose.images.yml up -d --no-build
```

`compose.images.yml` 用 `!reset` 清掉了所有 `build:`，所以不会退回本地构建。`!reset` 需要 Compose **v2.24.4 及以上**；版本太低时 `config` 会报错，升级 Docker Compose 即可。

不启用云盘时去掉 `--drive` 和 `--profile drive`；外部 S3（R2/OSS/S3）的配置方法与上游文档一致。

### 固定版本

```bash
AA_IMAGE_TAG=sha-1a2b3c4d5e6f docker compose -f compose.yml -f compose.images.yml pull
AA_IMAGE_TAG=sha-1a2b3c4d5e6f docker compose -f compose.yml -f compose.images.yml up -d --no-build
```

`AA_IMAGE_NAMESPACE` 可以换命名空间（例如把镜像镜像到别的账号或内网 registry）。**升级**就是把 `AA_IMAGE_TAG` 换成新的 sha 再执行 `pull` + `up -d --no-build`；`migrate` 会自动跑新迁移。**回滚**就是换回旧 sha；数据库迁移不会自动回退，跨迁移回滚前先备份 postgres 卷。

## 限制

- 镜像只是在 CI 里构建，不改变上游的发布节奏；`latest` 跟随上游 `main`，可能包含未发布的改动。
- 上游的版本 tag（`v2.2.0` 等）描述产品版本，`server-v3`/`web-v3` 仍是 `3.0.0-alpha.1`，所以这里不生成 semver 标签，避免误导。
- 镜像里没有 Caddy 配置和 `.env`，HTTPS、域名、密钥仍由 `docker/v3/` 的 `init.sh` 与 `Caddyfile` 决定。
- GitHub 定时任务在仓库 60 天无活动后会停用；上游有提交时构建任务会推送镜像但不会改本仓库，所以若长期没上游更新，去 Actions 页面点一次 `Run workflow` 即可续期。
