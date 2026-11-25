# AGENTS.md — kubectl（Job 内 kubectl 客户端）

> 本文件是本仓库的 AI 入口与硬约束；详细说明在 Develop 书 `repo-kubectl`、Compile 书 `build-misc`。

## 1. 定位与分支

- 从 `k8s.io/kubectl` fork 出来的 kubectl 客户端，供 Devtron 的迁移/清理 Job 使用。
- 定制只落 **`rexyn-dev`**；基线 `42c02a9e`（2026-11-18，上游 `master`）。
- `origin` = `github.com/chinamcafee/kubectl`；`upstream` 只读。

## 与 RexynOpsProjects 的关系

本项目不是独立的 Devtron 发行版，而是 **RexynOps 的执行层**。`DevtronProjects` 下所有仓库 fork 自上游 Devtron 并做深度二次开发，目的只有一个：把 Devtron 的应用交付与 K8s 集群资源能力，接进 `RexynOpsProjects` 这个"AI 全自主的公有云运维 Agent"。

```text
RexynDesktop（运维工作台 / HITL）
RexynControlPlane（编排 / 策略 / 审批 / 跨云 Provider）
        │  REST API / Webhook / GitOps
Devtron fork（k3s/k8s 应用交付控制平面）   ← 本项目
        │  Argo CD / Helm / K8s API
目标 k3s / k8s 集群
```

- **上游**：保持与 Devtron 官方仓库可同步；定制只落 `rexyn-dev`，不向上游提 PR。
- **下游**：RexynOps 通过 Devtron API（`/orchestrator/...`）、Webhook 与 GitOps 仓库获取事实、触发部署/回滚；RexynDesktop 可将 Devtron Dashboard 作为受管 Web 控制台打开（内置浏览器 / Browser Use），RexynControlPlane 则直接调用 API。
- **分工**：AI 推理、策略与审批、跨云采购、证据与审计在 RexynOps 侧；本项目只做**确定性执行与事实回传**，不内置 RexynOps 的模型与策略，也不替代 Argo CD。
- **契约**：跨边界以 Devtron HTTP API 与 `contracts/error-codes.yaml`（`businessCode`/`params`）为准；RexynOps 不直连 Devtron 数据库。
- **文档**：本仓库的定制与部署细节写在 `RexynDevtron-Develop-Book`；RexynOps 侧的系统设计写在 `RexynOpsProjects/docs/RexynOps-DevDocs`。

**本仓库的角色**：Job 内 kubectl 客户端，属于执行层工具镜像，不暴露 API。

## 2. 构建（没有现成 Dockerfile）

本仓库是 Go module，没有可直接构建的镜像定义，需要在临时上下文里包一层：

```text
/tmp/kubectl-fork-build/
├── go.mod      # require k8s.io/kubectl v0.0.0 + replace 到本仓库
├── main.go     # 调用 cmd.NewDefaultKubectlCommand()
├── Dockerfile  # golang:1.27-alpine 多阶段构建
└── kubectl-src/# 本仓库源码
```

```bash
docker build --platform linux/arm64 -t rexyn-devtron/kubectl:local /tmp/kubectl-fork-build
```

- 镜像前缀 `rexyn-devtron/`，tag `local`。
- 若只是想跳过自建，可在 `local-values.yaml` 把 `components.migrator.kubectlImage` 指回上游镜像，但要在文档里注明这是例外。

## 3. 硬规则

1. 不改 kubectl 的命令行行为（Job 脚本依赖 `apply/delete/patch` 的输出与退出码）。
2. 升级跟随 `k8s.io/kubectl` 版本时，必须与集群 K8s 版本（当前 1.37）做一次兼容验证。
3. 不在本仓库塞 Devtron 业务逻辑。

## 4. 验证

```bash
docker run --rm rexyn-devtron/kubectl:local version --client
kubectl -n devtroncd get jobs | grep -E 'migrate|chart'
```

## 5. 文档映射

| 主题 | 章节 |
| --- | --- |
| 为什么自建 kubectl | `repo-kubectl` |
| Job 行为 | Compile 书 `build-misc` |
