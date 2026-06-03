# CLAUDE.md

此文件為 Claude Code (claude.ai/code) 在此專案中工作時提供指引。

## 專案概述

本專案收錄可重複使用的 GitHub Actions 工作流程，供 `lctech-tw` 組織內各專案的 CI/CD 流程使用。
工作流程以 `uses: lctech-tw/util_actions/.github/workflows/<name>@main` 方式引用。

## 可重複使用的 GitHub Actions 工作流程

所有工作流程位於 `.github/workflows/`，均使用 `workflow_call`。完整的輸入參數說明請參閱 [`.github/workflows/README.md`](.github/workflows/README.md)。

**命名規則：** `<category>.<name>.v<version>.yaml`

### 建置
- `build.golang.v1.yaml` — Go 二進位檔 + 多平台 Docker image（linux/amd64、linux/arm64）
- `build.node.v1.yaml` / `build.av.nuxt.v1.yaml` — Node.js/Nuxt，使用 pnpm
- `build.python.v1.yaml` — Python，含 flake8/pytest + Docker image

### 部署
- `deploy.cloudrun.http.v1.yaml` — HTTP Cloud Run 服務（服務名稱後綴：`-http`）
- `deploy.cloudrun.grpc.v1.yaml` — gRPC Cloud Run 服務
- `deploy.cloudrun.job.v1.yaml` — Cloud Run Job（服務名稱後綴：`-job`）
- `deploy.cloudrun.canary.v1.yaml` — 金絲雀部署：先以 0% 流量部署 → 手動提升至 100%
- `deploy.golang.v1.yaml` — 透過 kustomize + yq 更新 image tag 部署至 GKE
- `deploy.gcs.node.v1.yaml` — Node.js 建置產物上傳至 GCS
- `deploy.firebase.v1.yaml` — 部署至 Firebase Hosting（支援 live 與 preview 頻道）

### 測試
- `testing.golang.v1.yaml` — gosec + PostgreSQL/Redis 容器 + 覆蓋率門檻（預設 70%）
- `testing.node.v1.yaml` — ESLint + Jest 覆蓋率門檻（預設 80%）

### 其他
- `security.scan.v1.yaml` — Trivy、gosec、npm audit、Gitleaks；上傳 SARIF 至 GitHub Security
- `release.version.v1.yaml` — 版本升級、產生 changelog、建立 git tag + GitHub Release
- `compile.v1.yaml` — Proto 編譯 + 發布至 GitHub npm registry
- `notify.v1.yaml` — Slack 通知；從 GitHub 變數 `NOTIFY_SLACK_URL_*` 讀取 webhook URL

## 常見模式

### 引用工作流程
```yaml
jobs:
  build:
    uses: lctech-tw/util_actions/.github/workflows/build.golang.v1.yaml@main
    secrets: inherit
    with:
      APP_NAME: my-app
      APP_DOCKER_REPOSITORIES: asia.gcr.io/my-project
      GCP_PROJECT: my-gcp-project
      ZMODE: dev
```

### Docker image 標籤策略
所有建置工作流程的標籤：`latest`、`$ZMODE-latest`、`$ZMODE-$RUN_NUMBER`、`$SHA`、`$BRANCH-$RUN_NUMBER`

### GitHub App 認證（所有工作流程）
```bash
TOKEN=$(npx obtain-github-app-installation-access-token ci ${{secrets.GH_APP_CREDENTIALS_TOKEN}})
git config --global url."https://oauth2:$TOKEN@github.com/lctech-tw".insteadOf "https://github.com/lctech-tw"
```

### GCP 認證（所有工作流程）
```yaml
uses: google-github-actions/auth@v2
with:
  credentials_json: ${{secrets.GCP_SA_KEY_GITHUB_CI}}
```

### Cloud Run 環境變數設定檔
在消費方專案的 `.github/config/$ZMODE.yaml` 放置 YAML 設定檔。設定 `GCP_CLOUD_RUN_CONFIG_FILE_PATH` 後，部署工作流程會自動讀取。

## 必要的 Secrets / Variables

| 名稱 | 類型 | 使用工作流程 |
|------|------|-------------|
| `GCP_SA_KEY_GITHUB_CI` | secret | 所有 GCP 工作流程 |
| `GH_APP_CREDENTIALS_TOKEN` | secret | 所有建置工作流程（私有模組認證） |
| `FIREBASE_SERVICE_ACCOUNT` | secret | deploy.firebase.v1.yaml |
| `NOTIFY_SLACK_URL_*` | variable | notify.v1.yaml |

## `ZMODE` 的值
`dev`、`prod`、`staging` — 控制 Docker 標籤、Cloud Run 服務設定與 `.env.$ZMODE` 的載入。

## 新增工作流程的規範

- 命名遵循 `<category>.<name>.v<version>.yaml` 格式
- 觸發器使用 `workflow_call`
- 所有輸入參數新增項目須設有預設值（optional），確保向下相容
- 破壞性變更需遞增版本號（如 v1 → v2）
