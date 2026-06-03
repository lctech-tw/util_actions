# util_actions

`lctech-tw` 組織共用的 GitHub Actions 模組庫，提供標準化的 CI/CD 建置、測試、部署與通知流程。

## 架構分層

```
L4  業務專案 (Business Repo)
    └── 只填 inputs/secrets，直接引用 L2/L3

L3  管道工作流程 (Pipeline) — .github/pipelines/
    └── 組合多個 L2 形成完整管道

L2  可重複使用工作流程 (Reusable Workflow) — .github/workflows/
    └── workflow_call 觸發，封裝完整 CI/CD 流程

L1  複合動作 (Composite Action) — .github/actions/
    └── 單一職責的可重複使用步驟
```

## 快速開始

```yaml
# 業務專案的 .github/workflows/ci.yaml
jobs:
  build:
    uses: lctech-tw/util_actions/.github/workflows/build.golang.v1.yaml@main
    secrets: inherit
    with:
      APP_NAME: my-service
      APP_DOCKER_REPOSITORIES: asia-docker.pkg.dev/my-project/repo
      GCP_PROJECT: my-gcp-project

  notify:
    needs: build
    if: always()
    uses: lctech-tw/util_actions/.github/workflows/notify.v1.yaml@main
    with:
      CI_STATUS: ${{ needs.build.result }}
      GROUP: rdc02
```

## Pipelines (L3)

> 詳細說明與更多範本：[docs/pipelines.md](docs/pipelines.md)

| Pipeline               | 觸發條件     | 流程                              |
|------------------------|--------------|-----------------------------------|
| `auto.gke.golang.yaml` | push tag `*` | build → deploy（GKE）→ notify Slack |

## Reusable Workflows (L2)

> 詳細說明（含參數表）：[docs/workflows.md](docs/workflows.md)

### 建置

| 工作流程                | 語言／框架             | 說明                               |
|-------------------------|-----------------------|------------------------------------|
| `build.golang.v1.yaml`  | Go                    | 建置二進位 + 多平台 Docker image   |
| `build.node.v1.yaml`    | Node.js / pnpm        | 建置 + Docker image                |
| `build.av.nuxt.v1.yaml` | Nuxt（lctech-lucy org） | 同上，額外支援 lctech-lucy 私有套件 |
| `build.python.v1.yaml`  | Python                | flake8/pytest + Docker image       |

### 部署

| 工作流程                         | 目標平台         | 說明                          |
|----------------------------------|------------------|-------------------------------|
| `deploy.cloudrun.http.v1.yaml`   | Cloud Run        | HTTP 服務（後綴 `-http`）       |
| `deploy.cloudrun.grpc.v1.yaml`   | Cloud Run        | gRPC + gRPC-Web 服務          |
| `deploy.cloudrun.job.v1.yaml`    | Cloud Run Jobs   | 批次任務（後綴 `-job`）         |
| `deploy.cloudrun.canary.v1.yaml` | Cloud Run        | 金絲雀部署（0% → 手動提升）     |
| `deploy.firebase.v1.yaml`        | Firebase Hosting | live / preview channel        |
| `deploy.gcs.node.v1.yaml`        | GCS              | Node.js 建置產物上傳          |
| `deploy.golang.v1.yaml`          | GKE              | kustomize + yq 更新 image tag |

### 測試

| 工作流程                 | 說明                                  |
|--------------------------|---------------------------------------|
| `testing.golang.v1.yaml` | gosec + PostgreSQL/Redis + 覆蓋率門檻 |
| `testing.node.v1.yaml`   | ESLint + Jest + 覆蓋率門檻            |

### 其他

| 工作流程                  | 說明                                            |
|---------------------------|-------------------------------------------------|
| `security.scan.v1.yaml`   | Trivy / gosec / npm audit / Gitleaks → SARIF    |
| `release.version.v1.yaml` | 版本升級 + CHANGELOG + git tag + GitHub Release |
| `notify.v1.yaml`          | Slack 通知（無需 GCP secret）                     |
| `compile.v1.yaml`         | Protobuf 編譯 + 發布至 GitHub npm registry      |

## Composite Actions (L1)

> 詳細說明：[docs/composite-actions.md](docs/composite-actions.md)

| Action            | 路徑                              | 用途                                     |
|-------------------|-----------------------------------|------------------------------------------|
| `auth-github-app` | `.github/actions/auth-github-app` | 取得 GitHub App Token，設定 git URL 重寫  |
| `auth-npm`        | `.github/actions/auth-npm`        | 設定 `.npmrc`（GitHub Package Registry）   |
| `auth-gcp`        | `.github/actions/auth-gcp`        | GCP 服務帳戶認證 + Docker registry 設定  |
| `setup-node`      | `.github/actions/setup-node`      | 安裝 pnpm + Node.js（支援 `.nvmrc`）       |
| `build-docker`    | `.github/actions/build-docker`    | 多平台 Docker 建置與推送（含標準標籤）     |
| `notify-slack`    | `.github/actions/notify-slack`    | 發送 Slack CI 通知（含 GitHub→Slack 映射） |
| `bump-version`    | `.github/actions/bump-version`    | 升級 `package.json` 版本號               |
| `gen-changelog`   | `.github/actions/gen-changelog`   | 從 git log 生成 `CHANGELOG.md`           |


## 必要 Secrets / Variables

> 完整說明：[docs/secrets.md](docs/secrets.md)

| 名稱                       | 類型     | 使用範圍                       |
|----------------------------|----------|--------------------------------|
| `GCP_SA_KEY_GITHUB_CI`     | Secret   | 所有 GCP 相關工作流程          |
| `GH_APP_CREDENTIALS_TOKEN` | Secret   | 所有需要存取私有模組的工作流程 |
| `FIREBASE_SERVICE_ACCOUNT` | Secret   | `deploy.firebase.v1.yaml`      |
| `NOTIFY_SLACK_URL_*`       | Variable | `notify.v1.yaml`               |

## Docker 標籤策略

所有 build 工作流程產生以下標籤：

```
latest
{ZMODE}-latest
{ZMODE}-{RUN_NUMBER}
{GIT_SHA}
{BRANCH}-{RUN_NUMBER}
```
