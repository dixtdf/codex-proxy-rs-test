# codex-proxy-rs 账号诊断增强镜像

基于 [zyycn/codex-proxy-rs](https://github.com/zyycn/codex-proxy-rs) 的最新正式 Release，仅维护「账号级自定义诊断」补丁。

本仓库**不包含上游源码**。每次构建由 GitHub Actions 拉取官方 Release 源码、应用 `patches/` 下的补丁、验证后打包镜像。沿用官方前端、运行方式、数据库迁移和配置。许可证见 [LICENSE](LICENSE)（Apache-2.0，版权归上游作者），补丁说明见 [NOTICE.md](NOTICE.md)。

## 镜像

`ghcr.io/dixtdf/codex-proxy-rs-test`，标签：

| 标签 | 含义 |
|---|---|
| `<上游版本>`，例如 `3.69.0` | 跟随的官方正式版本 |
| `latest` | 最近一次成功构建的正式版本 |
| `sha-<上游 commit 前 12 位>-p<补丁摘要前 12 位>` | 不可变标签，可用于回滚和审计 |

生产环境建议固定版本或 digest。数据目录、PostgreSQL、Redis 和 `deploy/config.yaml` 与官方完全一致，升级只替换应用镜像。

## 增强内容

在官方管理端鉴权下新增 `POST /api/admin/accounts/diagnostics`（SSE）：

```json
{
  "accountId": "acct_1",
  "modelId": "gpt-5.4",
  "testType": "traceone",
  "prompt": "...",
  "reasoningEffort": "high",
  "force": false
}
```

- 请求固定绑定 `accountId`（`AccountProbeTarget::ConnectionTest`），不经过普通账号池，失败不会切换账号。
- `testType` 仅接受 `dubias`、`traceone`、`pelican`；`prompt` 非空且不超过 64 KiB；`reasoningEffort` 仅接受 `none`、`low`、`medium`、`high`、`xhigh`。
- 默认拒绝已禁用或凭据不可用的账号；`force=true` 仅用于管理员排查此类账号，并写入警告日志。诊断会消耗真实上游额度。
- OpenAI 请求保持 `stream=true` 和 `store=false`，响应沿用官方连接测试的 SSE 事件格式。

官方已有的 `GET /api/admin/accounts/connection-test` 行为不变。

## 部署

沿用官方 Compose，只覆盖应用镜像：

```yaml
services:
  codex-proxy-rs:
    image: ghcr.io/dixtdf/codex-proxy-rs-test:3.69.0
```

或在 `.env` 中设置 `CPR_IMAGE=ghcr.io/dixtdf/codex-proxy-rs-test:3.69.0`。升级前备份 `.runtime/data`、PostgreSQL 和 `deploy/config.yaml`，升级后验证 `/healthz`、账号列表和一次账号诊断。

容器内的「系统更新」默认查询上游 Release，安装后会把二进制替换为官方版本并丢失本补丁。部署时建议把 `CPR_UPDATE_REPOSITORY` 指向本仓库（本仓库不发布 Release，因此不会产生更新），统一通过替换镜像升级。

## 构建和跟版

仅使用 GitHub Actions，不做本地或服务器构建。

- 每小时检查官方最新非预发布 Release；发现新版本且对应镜像尚未发布时自动构建。
- `main` 的补丁或工作流变更、以及手动运行（可指定上游 tag）都会触发构建。
- 构建前先在官方 `rust-toolchain.toml` 指定的工具链中执行 `cargo fmt --check` 和两个定向测试；补丁冲突或验证失败会停止发布，不产生镜像。
- 镜像标签同时记录上游 commit 和补丁摘要，便于确认某个镜像对应的上游版本与补丁内容。
- 定时构建失败时会自动创建或追加一个 Issue，避免跟版中断后无人察觉。

官方发布预发布版本时不会自动构建；需要时用手动运行指定该 tag。

### 定时触发兜底

2026-12-25 观察到 `schedule` 事件在 11:39–13:27 UTC 之间没有产生任何运行（小时、3 分钟和 5 分钟间隔均未触发，`push` 触发正常）。工作流保留每小时 `23` 分的 `schedule`，同时在 codex-proxy-rs 主机上加装 systemd 定时器 `codex-proxy-follow.timer`（每小时 `17` 分）调用 `workflow_dispatch`：

- 脚本 `/usr/local/bin/codex-proxy-follow.sh`，单元 `/etc/systemd/system/codex-proxy-follow.service` 与 `/etc/systemd/system/codex-proxy-follow.timer`。
- 令牌放在 `/etc/codex-proxy-follow/token`（权限 600）。需要 fine-grained PAT，只授予本仓库的 `Actions: Read and write`。
- 未配置令牌时只写一条 journal 日志，不发任何请求；触发成功返回 HTTP 204。

## 本地验证补丁

```sh
git clone --depth 1 --branch v3.69.0 https://github.com/zyycn/codex-proxy-rs upstream
cd upstream
git apply --3way --check ../patches/account-diagnostics.patch
git apply --3way ../patches/account-diagnostics.patch
```
