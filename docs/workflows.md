# Reusable Workflows (L2)

引用方式：
```yaml
uses: lctech-tw/util_actions/.github/workflows/<name>.yaml@main
secrets: inherit   # 或明確列出 secrets:
with:
  PARAM: value
```

---

## 建置工作流程

### build.golang.v1.yaml

建置 Go 二進位並推送多平台 Docker image。

**Secrets：** `GH_APP_CREDENTIALS_TOKEN` ✅、`GCP_SA_KEY_GITHUB_CI` ✅

| 參數                      | 必填 | 預設值                      | 說明                      |
|---------------------------|------|-----------------------------|---------------------------|
| `APP_NAME`                | ✅    | —                           | 應用程式名稱              |
| `APP_DOCKER_REPOSITORIES` | ✅    | —                           | Docker registry URL       |
| `GCP_PROJECT`             | ✅    | —                           | GCP 專案 ID               |
| `ZMODE`                   | ❌    | `dev`                       | 環境模式                  |
| `GO_VERSION`              | ❌    | `1.23`                      | Go 版本                   |
| `GO_BUILD_PATH`           | ❌    | `./cmd/server`              | main package 路徑         |
| `SERVER_NAME`             | ❌    | `server`                    | Dockerfile 中的二進位名稱 |
| `DOCKERFILE_PATH`         | ❌    | `.github/docker/Dockerfile` | Dockerfile 路徑           |

---

### build.node.v1.yaml

建置 Node.js 應用並推送 Docker image（使用 pnpm）。

**Secrets：** `GH_APP_CREDENTIALS_TOKEN` ✅、`GCP_SA_KEY_GITHUB_CI` ✅

| 參數                      | 必填 | 預設值                      | 說明                |
|---------------------------|------|-----------------------------|---------------------|
| `APP_NAME`                | ✅    | —                           | 應用程式名稱        |
| `APP_DOCKER_REPOSITORIES` | ✅    | —                           | Docker registry URL |
| `GCP_PROJECT`             | ✅    | —                           | GCP 專案 ID         |
| `ZMODE`                   | ❌    | `dev`                       | 環境模式            |
| `NODE_RUN_SCRIPT`         | ❌    | `build`                     | pnpm 建置腳本名稱   |
| `DOCKERFILE_PATH`         | ❌    | `.github/docker/Dockerfile` | Dockerfile 路徑     |

---

### build.av.nuxt.v1.yaml

同 `build.node.v1.yaml`，額外支援 `lctech-lucy` 私有 npm 套件。

**Secrets：** `GH_APP_CREDENTIALS_TOKEN` ✅、`GCP_SA_KEY_GITHUB_CI` ✅

> `GCP_SA_KEY_GITHUB_CI_JSON` 已棄用，請統一使用 `GCP_SA_KEY_GITHUB_CI`。

參數同 `build.node.v1.yaml`。

---

### build.python.v1.yaml

執行 flake8/pytest 後推送多平台 Docker image。

**Secrets：** `GH_APP_CREDENTIALS_TOKEN` ✅、`GCP_SA_KEY_GITHUB_CI` ✅

| 參數                      | 必填 | 預設值                      | 說明                |
|---------------------------|------|-----------------------------|---------------------|
| `APP_NAME`                | ✅    | —                           | 應用程式名稱        |
| `APP_DOCKER_REPOSITORIES` | ✅    | —                           | Docker registry URL |
| `GCP_PROJECT`             | ✅    | —                           | GCP 專案 ID         |
| `ZMODE`                   | ❌    | `dev`                       | 環境模式            |
| `PYTHON_VERSION`          | ❌    | `3.11`                      | Python 版本         |
| `REQUIREMENTS_FILE`       | ❌    | `requirements.txt`          | 依賴檔路徑          |
| `DOCKERFILE_PATH`         | ❌    | `.github/docker/Dockerfile` | Dockerfile 路徑     |

---

## 部署工作流程

### deploy.cloudrun.http.v1.yaml

部署 HTTP 服務至 Cloud Run（服務名稱後綴 `-http`）。

**Secrets：** `GCP_SA_KEY_GITHUB_CI` ✅

| 參數                             | 必填 | 預設值                              | 說明                                               |
|----------------------------------|------|-------------------------------------|----------------------------------------------------|
| `APP_NAME`                       | ✅    | —                                   | —                                                  |
| `APP_DOCKER_REPOSITORIES`        | ✅    | —                                   | —                                                  |
| `GCP_PROJECT`                    | ✅    | —                                   | —                                                  |
| `GCP_CLOUD_RUN_NAME`             | ✅    | —                                   | Cloud Run 服務名稱（不含 `-http` 後綴）              |
| `GCP_CLOUD_RUN_REGION`           | ✅    | —                                   | —                                                  |
| `ZMODE`                          | ❌    | `dev`                               | —                                                  |
| `GCP_CLOUD_RUN_PORT`             | ❌    | `8080`                              | —                                                  |
| `GCP_CLOUD_RUN_CPU`              | ❌    | `1`                                 | —                                                  |
| `GCP_CLOUD_RUN_MEM`              | ❌    | `1Gi`                               | —                                                  |
| `GCP_CLOUD_RUN_SIZE_MIN`         | ❌    | `0`                                 | 最小實例數                                         |
| `GCP_CLOUD_RUN_SIZE_MAX`         | ❌    | `3`                                 | 最大實例數                                         |
| `GCP_CLOUD_RUN_VPC`              | ❌    | —                                   | VPC connector 名稱                                 |
| `GCP_CLOUD_RUN_CONFIG_FILE_PATH` | ❌    | —                                   | 環境變數 YAML 目錄路徑（載入 `{path}/{ZMODE}.yaml`） |
| `GCP_CLOUD_RUN_INGRESS_TYPE`     | ❌    | `internal-and-cloud-load-balancing` | —                                                  |

---

### deploy.cloudrun.grpc.v1.yaml

部署 gRPC（及可選的 gRPC-Web）服務。

**Secrets：** `GCP_SA_KEY_GITHUB_CI` ✅

| 參數                            | 必填 | 預設值 | 說明                           |
|---------------------------------|------|--------|--------------------------------|
| `APP_NAME`                      | ✅    | —      | —                              |
| `APP_DOCKER_REPOSITORIES`       | ✅    | —      | —                              |
| `GCP_PROJECT`                   | ✅    | —      | —                              |
| `GCP_CLOUD_RUN_NAME`            | ✅    | —      | —                              |
| `GCP_CLOUD_RUN_REGION`          | ✅    | —      | —                              |
| `GCP_CLOUD_RUN_PORT_GRPC`       | ✅    | —      | gRPC 埠號                      |
| `GCP_CLOUD_RUN_DEPLOY_GRPC_WEB` | ✅    | —      | 是否同時部署 gRPC-Web（boolean） |
| `ZMODE`                         | ❌    | `dev`  | —                              |
| `GCP_CLOUD_RUN_PORT_GRPC_WEB`   | ❌    | —      | gRPC-Web 埠號                  |
| `GCP_CLOUD_RUN_VPC`             | ❌    | —      | —                              |
| `GCP_CLOUD_RUN_CPU`             | ❌    | `1`    | —                              |
| `GCP_CLOUD_RUN_MEM`             | ❌    | `1Gi`  | —                              |

---

### deploy.cloudrun.job.v1.yaml

部署 Cloud Run Job（批次任務，服務名稱後綴 `-job`）。

**Secrets：** `GCP_SA_KEY_GITHUB_CI` ✅

| 參數                              | 必填 | 預設值 | 說明                 |
|-----------------------------------|------|--------|----------------------|
| `APP_NAME`                        | ✅    | —      | —                    |
| `APP_DOCKER_REPOSITORIES`         | ✅    | —      | —                    |
| `GCP_PROJECT`                     | ✅    | —      | —                    |
| `GCP_CLOUD_RUN_NAME`              | ✅    | —      | —                    |
| `GCP_CLOUD_RUN_REGION`            | ✅    | —      | —                    |
| `ZMODE`                           | ❌    | `dev`  | —                    |
| `GCP_CLOUD_RUN_CPU`               | ❌    | `1`    | —                    |
| `GCP_CLOUD_RUN_MEM`               | ❌    | `1Gi`  | —                    |
| `GCP_CLOUD_RUN_VPC`               | ❌    | —      | —                    |
| `GCP_CLOUD_RUN_SA`                | ❌    | —      | 服務帳號 email       |
| `GCP_CLOUD_RUN_TASKS_NUM`         | ❌    | `1`    | 任務數               |
| `GCP_CLOUD_RUN_TASK_TIMEOUT`      | ❌    | `10s`  | 超時（例如 `5m`、`1h`） |
| `GCP_CLOUD_RUN_TASK_RETRIES`      | ❌    | `0`    | 重試次數             |
| `GCP_CLOUD_RUN_TASKS_PARALLELISM` | ❌    | `1`    | 並行任務數           |
| `GCP_CLOUD_COMMAND`               | ❌    | —      | 覆寫容器 command     |

---

### deploy.cloudrun.canary.v1.yaml

金絲雀部署：先部署新版本（流量 0%），再手動提升至 100%。

**Secrets：** `GCP_SA_KEY_GITHUB_CI` ✅

| 參數                             | 必填 | 預設值 | 說明                    |
|----------------------------------|------|--------|-------------------------|
| `APP_NAME`                       | ✅    | —      | —                       |
| `APP_DOCKER_REPOSITORIES`        | ✅    | —      | —                       |
| `GCP_PROJECT`                    | ✅    | —      | —                       |
| `GCP_CLOUD_RUN_NAME`             | ✅    | —      | —                       |
| `GCP_CLOUD_RUN_REGION`           | ✅    | —      | —                       |
| `ZMODE`                          | ❌    | `prod` | —                       |
| `GCP_CLOUD_RUN_PORT`             | ❌    | `8080` | —                       |
| `GCP_CLOUD_RUN_CPU`              | ❌    | `1`    | —                       |
| `GCP_CLOUD_RUN_MEM`              | ❌    | `1Gi`  | —                       |
| `GCP_CLOUD_RUN_VPC`              | ❌    | —      | —                       |
| `GCP_CLOUD_RUN_CONFIG_FILE_PATH` | ❌    | —      | 環境變數 YAML 目錄路徑  |
| `CANARY_TRAFFIC_PERCENT`         | ❌    | `10`   | 金絲雀流量百分比（0–100） |

流程：
1. `deploy-canary` — 部署新 revision，標記 `canary`，流量設為指定百分比
2. `promote-canary` — 僅在 `workflow_dispatch` 時觸發，將 `LATEST` 切換為 100% 流量

---

### deploy.firebase.v1.yaml

建置並部署至 Firebase Hosting。

**Secrets：** `GH_APP_CREDENTIALS_TOKEN` ✅、`FIREBASE_SERVICE_ACCOUNT` ✅

| 參數                       | 必填 | 預設值  | 說明                              |
|----------------------------|------|---------|-----------------------------------|
| `FIREBASE_PROJECT`         | ✅    | —       | Firebase 專案 ID                  |
| `ZMODE`                    | ❌    | `dev`   | 環境模式（用於載入 `.env.{ZMODE}`） |
| `FIREBASE_HOSTING_CHANNEL` | ❌    | `live`  | Hosting 頻道（`live` / `preview`）  |
| `BUILD_SCRIPT`             | ❌    | `build` | npm/pnpm 建置腳本名稱             |
| `BUILD_OUTPUT_DIR`         | ❌    | `dist`  | 建置輸出目錄                      |
| `USE_PNPM`                 | ❌    | `true`  | 使用 pnpm（boolean）                |

---

### deploy.gcs.node.v1.yaml

Node.js 建置後將產物上傳至 GCS bucket。

**Secrets：** `GH_APP_CREDENTIALS_TOKEN` ✅、`GCP_SA_KEY_GITHUB_CI` ✅

| 參數                 | 必填 | 預設值  | 說明              |
|----------------------|------|---------|-------------------|
| `APP_NAME`           | ✅    | —       | 應用程式名稱      |
| `GCS_BUCKET`         | ✅    | —       | GCS bucket 名稱   |
| `GCP_PROJECT`        | ✅    | —       | GCP 專案 ID       |
| `ZMODE`              | ❌    | `dev`   | 環境模式          |
| `NODE_ENV_FILE_PATH` | ❌    | `.env`  | 環境變數檔路徑    |
| `NODE_RUN_SCRIPT`    | ❌    | `build` | pnpm 建置腳本名稱 |

---

### deploy.golang.v1.yaml

使用 kustomize + yq 更新 image tag 並 apply 至 GKE。

**Secrets：** `GCP_SA_KEY_GITHUB_CI` ✅

| 參數           | 必填 | 預設值        | 說明               |
|----------------|------|---------------|--------------------|
| `GCP_PROJECT`  | ✅    | —             | GCP 專案 ID        |
| `GCP_GKE_NAME` | ✅    | —             | GKE 叢集名稱       |
| `GCP_GKE_ZONE` | ✅    | —             | GKE 區域           |
| `K8S_PATH`     | ❌    | `.github/k8s` | kustomize 設定目錄 |
| `ZMODE`        | ❌    | `dev`         | 環境模式           |

---

## 測試工作流程

### testing.golang.v1.yaml

gosec 安全掃描 + 整合測試（PostgreSQL / Redis）+ 覆蓋率門檻。

**Secrets：** `GH_APP_CREDENTIALS_TOKEN` ✅

| 參數                      | 必填 | 預設值                                               | 說明                     |
|---------------------------|------|------------------------------------------------------|--------------------------|
| `DB_TABLE_NAME`           | ✅    | —                                                    | 測試用資料庫名稱         |
| `TEST_COVERAGE_PATH`      | ✅    | `./transport/...,./internal/service,./internal/repo` | 覆蓋率計算路徑（逗號分隔） |
| `TEST_MAIN_PATH`          | ✅    | `./test/integration`                                 | go test 主路徑           |
| `GO_BUILD_PATH`           | ❌    | `./cmd/server/`                                      | main package 路徑        |
| `PRE_TEST_SCRIPT_PATH`    | ❌    | `./.github/testing`                                  | DB 初始化腳本目錄        |
| `PRE_TEST_SCRIPT_FILE`    | ❌    | `psql-init.sh`                                       | DB 初始化腳本檔名        |
| `TEST_COVERAGE_THRESHOLD` | ❌    | `70`                                                 | 覆蓋率最低門檻（%）        |
| `IS_NEED_SCAN_FLOW`       | ❌    | `true`                                               | 是否執行 gosec 掃描      |

---

### testing.node.v1.yaml

ESLint lint + Jest 測試 + 覆蓋率門檻（兩個 jobs 並行）。

**Secrets：** `GH_APP_CREDENTIALS_TOKEN` ✅

| 參數                 | 必填 | 預設值 | 說明                            |
|----------------------|------|--------|---------------------------------|
| `NODE_VERSION`       | ❌    | —      | 明確指定版本（空值則讀 `.nvmrc`） |
| `TEST_SCRIPT`        | ❌    | `test` | 測試腳本名稱                    |
| `LINT_SCRIPT`        | ❌    | `lint` | Lint 腳本名稱                   |
| `COVERAGE_THRESHOLD` | ❌    | `80`   | 覆蓋率最低門檻（%）               |
| `USE_PNPM`           | ❌    | `true` | 使用 pnpm（boolean）              |

---

## 其他工作流程

### security.scan.v1.yaml

多語言安全掃描，結果上傳至 GitHub Security tab（SARIF）。

**Secrets：** `GH_APP_CREDENTIALS_TOKEN` ❌（Go/Node 掃描用）、`GCP_SA_KEY_GITHUB_CI` ❌（Docker 掃描用）

| 參數               | 必填 | 預設值 | 說明                                        |
|--------------------|------|--------|---------------------------------------------|
| `SCAN_TYPE`        | ❌    | `all`  | `go` / `node` / `python` / `docker` / `all` |
| `FAIL_ON_SEVERITY` | ❌    | `HIGH` | `CRITICAL` / `HIGH` / `MEDIUM` / `LOW`      |
| `DOCKER_IMAGE`     | ❌    | —      | 要掃描的 Docker image（docker 掃描需要）      |

掃描項目：Trivy（檔案系統）、gosec（Go）、npm audit（Node）、Trivy（Docker image）、Gitleaks（secrets）

---

### release.version.v1.yaml

自動化版本升級、CHANGELOG 生成、git tag 建立與 GitHub Release。

**Secrets：** `GH_APP_CREDENTIALS_TOKEN` ✅

| 參數               | 必填 | 預設值  | 說明                                 |
|--------------------|------|---------|--------------------------------------|
| `VERSION_TYPE`     | ❌    | `patch` | `major` / `minor` / `patch` / `date` |
| `CREATE_RELEASE`   | ❌    | `true`  | 是否建立 GitHub Release（boolean）     |
| `UPDATE_CHANGELOG` | ❌    | `true`  | 是否更新 CHANGELOG.md（boolean）       |
| `RELEASE_BRANCH`   | ❌    | `main`  | 發佈分支                             |

---

### notify.v1.yaml

Slack 通知（不需要 GCP 或任何 secret）。

| 參數        | 必填 | 預設值 | 說明                                                                     |
|-------------|------|--------|--------------------------------------------------------------------------|
| `CI_STATUS` | ✅    | —      | `success` / `failure` / `skipped` / `cancelled`                          |
| `GROUP`     | ❌    | `jkf`  | 群組名稱（詳見 [composite-actions.md](composite-actions.md#notify-slack)） |
| `TAG_USER`  | ❌    | —      | 強制指定 tag 的 Slack user ID                                            |

**注意：** 需在 GitHub 組織變數中設定對應的 `NOTIFY_SLACK_URL_*`，詳見 [secrets.md](secrets.md)。

---

### compile.v1.yaml

Protocol Buffer 編譯並發布至 GitHub npm registry。

**Secrets：** `GH_APP_CREDENTIALS_TOKEN` ✅

| 參數           | 必填 | 預設值  | 說明                                            |
|----------------|------|---------|-------------------------------------------------|
| `stable-mode`  | ❌    | `true`  | Markdown 格式輸出                               |
| `compile-mode` | ❌    | `neo`   | 編譯模式（`neo` / `Multi` / `v3` / `v4` / `old`） |
| `buf-build`    | ❌    | `false` | 執行 buf build                                  |
| `buf-format`   | ❌    | `false` | 執行 buf format                                 |
| `buf-lint`     | ❌    | `false` | 執行 buf lint                                   |
| `buf-breaking` | ❌    | `false` | 執行 buf breaking check                         |
