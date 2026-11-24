# AGENTS.md — kubectl（Job 内 kubectl 客户端）

> 本文件是本仓库的 AI 入口与硬约束；详细说明在 Develop 书 `repo-kubectl`、Compile 书 `build-misc`。

## 1. 定位与分支

- 从 `k8s.io/kubectl` fork 出来的 kubectl 客户端，供 Devtron 的迁移/清理 Job 使用。
- 定制只落 **`rexyn-dev`**；基线 `42c02a9e`（2026-11-18，上游 `master`）。
- `origin` = `github.com/chinamcafee/kubectl`；`upstream` 只读。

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
