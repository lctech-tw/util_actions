# Secrets 與 Variables 參考

## Secrets

在 GitHub 組織或 Repository 的 Settings → Secrets and variables → Actions 中設定。

| 名稱                       | 類型   | 使用工作流程                 | 說明                                                                         |
|----------------------------|--------|------------------------------|------------------------------------------------------------------------------|
| `GCP_SA_KEY_GITHUB_CI`     | Secret | 所有 GCP 相關工作流程        | GCP 服務帳戶 JSON 金鑰，需具備 Cloud Run、GKE、Artifact Registry、GCS 的操作權限 |
| `GH_APP_CREDENTIALS_TOKEN` | Secret | 所有需存取私有模組的工作流程 | GitHub App 憑證 Token，用於產生安裝 Token 以存取 lctech-tw 私有套件           |
| `FIREBASE_SERVICE_ACCOUNT` | Secret | `deploy.firebase.v1.yaml`    | Firebase 服務帳戶 JSON                                                       |

> `GCP_SA_KEY_GITHUB_CI_JSON` 為舊名稱，僅 `build.av.nuxt.v1.yaml` 相容，請統一遷移至 `GCP_SA_KEY_GITHUB_CI`。

---

## Variables（非 Secret）

在 GitHub 組織或 Repository 的 Settings → Secrets and variables → Actions → Variables 中設定。

Slack Webhook URL 以 **Variable**（非 Secret）儲存，因其不屬於認證憑證。`notify-slack` action 在執行時會以 `::add-mask::` 將其遮蔽。

| 名稱                       | 對應群組                   | 說明                        |
|----------------------------|----------------------------|-----------------------------|
| `NOTIFY_SLACK_URL_RDC02`   | `jkf` / `rdc02` / `avplus` | AVPLUS 團隊頻道 Webhook URL |
| `NOTIFY_SLACK_URL_RDC03`   | `jvid` / `rdc03`           | JVID 團隊頻道 Webhook URL   |
| `NOTIFY_SLACK_URL_RDC04`   | `jkface` / `rdc04`         | JKFace 團隊頻道 Webhook URL |
| `NOTIFY_SLACK_URL_ALOLA`   | `alola`                    | Alola 團隊頻道 Webhook URL  |
| `NOTIFY_SLACK_URL_DEFAULT` | 其他                       | 預設頻道 Webhook URL        |

---

## 各工作流程需要的 Secrets 對照表

| 工作流程                         | GH_APP_CREDENTIALS_TOKEN | GCP_SA_KEY_GITHUB_CI | FIREBASE_SERVICE_ACCOUNT |
|----------------------------------|:------------------------:|:--------------------:|:------------------------:|
| `build.golang.v1.yaml`           |            ✅             |          ✅           |                          |
| `build.node.v1.yaml`             |            ✅             |          ✅           |                          |
| `build.av.nuxt.v1.yaml`          |            ✅             |          ✅           |                          |
| `build.python.v1.yaml`           |            ✅             |          ✅           |                          |
| `deploy.cloudrun.http.v1.yaml`   |                          |          ✅           |                          |
| `deploy.cloudrun.grpc.v1.yaml`   |                          |          ✅           |                          |
| `deploy.cloudrun.job.v1.yaml`    |                          |          ✅           |                          |
| `deploy.cloudrun.canary.v1.yaml` |                          |          ✅           |                          |
| `deploy.firebase.v1.yaml`        |            ✅             |                      |            ✅             |
| `deploy.gcs.node.v1.yaml`        |            ✅             |          ✅           |                          |
| `deploy.golang.v1.yaml`          |                          |          ✅           |                          |
| `testing.golang.v1.yaml`         |            ✅             |                      |                          |
| `testing.node.v1.yaml`           |            ✅             |                      |                          |
| `security.scan.v1.yaml`          |          ❌ 選填          |        ❌ 選填        |                          |
| `release.version.v1.yaml`        |            ✅             |                      |                          |
| `notify.v1.yaml`                 |                          |                      |                          |
| `compile.v1.yaml`                |            ✅             |                      |                          |

---

## Secrets 傳遞方式

### 消費方專案（推薦）

```yaml
jobs:
  build:
    uses: lctech-tw/util_actions/.github/workflows/build.golang.v1.yaml@main
    secrets: inherit   # 傳遞所有同名 secrets，最省事
    with:
      APP_NAME: my-service
```

### 明確傳遞（高安全性要求時）

```yaml
jobs:
  build:
    uses: lctech-tw/util_actions/.github/workflows/build.golang.v1.yaml@main
    secrets:
      GH_APP_CREDENTIALS_TOKEN: ${{ secrets.GH_APP_CREDENTIALS_TOKEN }}
      GCP_SA_KEY_GITHUB_CI: ${{ secrets.GCP_SA_KEY_GITHUB_CI }}
    with:
      APP_NAME: my-service
```

---

## GCP 服務帳戶最小權限建議

| 角色                            | 用途                         |
|---------------------------------|------------------------------|
| `roles/run.admin`               | Cloud Run 部署               |
| `roles/container.developer`     | GKE 部署                     |
| `roles/storage.admin`           | GCS 上傳                     |
| `roles/artifactregistry.writer` | Artifact Registry 推送       |
| `roles/iam.serviceAccountUser`  | 允許以服務帳號執行 Cloud Run |
