# Pipelines (L3)

Pipeline 是組合多個 L2 Reusable Workflow 的編排層，放在 `.github/pipelines/`。

**架構設計：**
- Pipeline 本身使用 `workflow_call` 觸發，只定義流程邏輯
- 業務專案（L4）建立自己的 workflow 檔案，定義觸發條件後呼叫 Pipeline
- 這樣做讓觸發條件（push/PR/schedule）由業務專案控制，Pipeline 專注在流程

---

## auto.gke.golang.yaml

**流程：** `build`（Go + Docker）→ `deploy`（GKE）→ `notify`（Slack）

**Inputs**

| 名稱                      | 必填 | 預設值 | 說明                |
|---------------------------|------|--------|---------------------|
| `APP_NAME`                | ✅    | —      | 應用程式名稱        |
| `APP_DOCKER_REPOSITORIES` | ✅    | —      | Docker registry URL |
| `GCP_PROJECT`             | ✅    | —      | GCP 專案 ID         |
| `GCP_GKE_NAME`            | ✅    | —      | GKE 叢集名稱        |
| `GCP_GKE_ZONE`            | ✅    | —      | GKE 區域            |
| `ZMODE`                   | ❌    | `prod` | 環境模式            |
| `GO_VERSION`              | ❌    | `1.23` | Go 版本             |
| `NOTIFY_GROUP`            | ❌    | `jkf`  | Slack 通知群組      |

**Secrets：** `GH_APP_CREDENTIALS_TOKEN` ✅、`GCP_SA_KEY_GITHUB_CI` ✅

### L4 業務專案使用方式

在業務專案的 `.github/workflows/` 建立觸發檔案，只填入專案特定的值：

```yaml
# 業務專案：.github/workflows/pipeline.yaml
name: pipeline
on:
  push:
    tags: ['*']
jobs:
  pipeline:
    uses: lctech-tw/util_actions/.github/pipelines/auto.gke.golang.yaml@main
    secrets: inherit
    with:
      APP_NAME: jkf-board
      APP_DOCKER_REPOSITORIES: asia-east1-docker.pkg.dev/jkface/docker
      GCP_PROJECT: jkface
      GCP_GKE_NAME: jkface-clu-prod
      GCP_GKE_ZONE: asia-east1
      NOTIFY_GROUP: jkface
```
