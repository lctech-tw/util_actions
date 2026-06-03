# Composite Actions (L1)

路徑：`.github/actions/<name>/action.yml`

引用方式（在同一 repo 的 workflow 內）：
```yaml
uses: lctech-tw/util_actions/.github/actions/<name>@main
```

---

## auth-github-app

取得 GitHub App 安裝 Token 並設定 git URL 重寫。

**Inputs**

| 名稱                       | 必填 | 預設值      | 說明                              |
|----------------------------|------|-------------|-----------------------------------|
| `gh_app_credentials_token` | ✅    | —           | `GH_APP_CREDENTIALS_TOKEN` secret |
| `org`                      | ❌    | `lctech-tw` | 要設定 git URL 重寫的主要組織     |
| `extra_org`                | ❌    | —           | 額外組織（例如 `lctech-lucy`）      |

**Outputs**

| 名稱    | 說明                              |
|---------|-----------------------------------|
| `token` | GitHub App 安裝存取 Token（已遮蔽） |

**範例**

```yaml
- uses: lctech-tw/util_actions/.github/actions/auth-github-app@main
  id: app_auth
  with:
    gh_app_credentials_token: ${{ secrets.GH_APP_CREDENTIALS_TOKEN }}
    extra_org: lctech-lucy   # 選填，需存取 lctech-lucy 私有套件時使用

# 取得 token
${{ steps.app_auth.outputs.token }}
```

---

## auth-npm

設定 `.npmrc` 以存取 GitHub Package Registry。

**Inputs**

| 名稱        | 必填 | 預設值 | 說明                                 |
|-------------|------|--------|--------------------------------------|
| `token`     | ✅    | —      | npm 認證 Token                       |
| `extra_org` | ❌    | —      | 額外要註冊的組織（例如 `lctech-lucy`） |

**範例**

```yaml
- uses: lctech-tw/util_actions/.github/actions/auth-npm@main
  with:
    token: ${{ steps.app_auth.outputs.token }}
    extra_org: lctech-lucy   # 選填
```

---

## auth-gcp

GCP 服務帳戶認證，並設定 Docker registry。

**Inputs**

| 名稱                   | 必填 | 預設值 | 說明                                                                     |
|------------------------|------|--------|--------------------------------------------------------------------------|
| `gcp_sa_key`           | ✅    | —      | `GCP_SA_KEY_GITHUB_CI` secret（JSON 金鑰）                                 |
| `docker_registry_host` | ❌    | —      | Docker registry host（例如 `asia-docker.pkg.dev`）；未設定時套用預設 gcr.io |

**範例**

```yaml
- uses: lctech-tw/util_actions/.github/actions/auth-gcp@main
  with:
    gcp_sa_key: ${{ secrets.GCP_SA_KEY_GITHUB_CI }}
    docker_registry_host: ${{ inputs.APP_DOCKER_REPOSITORIES }}
```

---

## setup-node

安裝 pnpm 並設定 Node.js 環境（支援 `.nvmrc`）。

**Inputs**

| 名稱           | 必填 | 預設值   | 說明                                    |
|----------------|------|----------|-----------------------------------------|
| `use_pnpm`     | ❌    | `true`   | 是否安裝 pnpm                           |
| `pnpm_version` | ❌    | `latest` | pnpm 版本                               |
| `node_version` | ❌    | —        | 明確指定 Node 版本（設定後覆蓋 `.nvmrc`） |

**範例**

```yaml
- uses: lctech-tw/util_actions/.github/actions/setup-node@main
  # 預設使用 .nvmrc + pnpm latest

- uses: lctech-tw/util_actions/.github/actions/setup-node@main
  with:
    use_pnpm: "false"
    node_version: "20"
```

---

## build-docker

QEMU + Buildx 多平台建置與推送，含標準標籤生成。

**Inputs**

| 名稱                      | 必填 | 預設值                      | 說明                       |
|---------------------------|------|-----------------------------|----------------------------|
| `app_name`                | ✅    | —                           | 應用程式名稱               |
| `app_docker_repositories` | ✅    | —                           | Docker repository 基礎 URL |
| `zmode`                   | ❌    | `dev`                       | 部署模式（dev/staging/prod） |
| `dockerfile_path`         | ❌    | `.github/docker/Dockerfile` | Dockerfile 路徑            |
| `build_args`              | ❌    | —                           | 換行分隔的 build 參數      |
| `platforms`               | ❌    | `linux/amd64,linux/arm64`   | 目標平台                   |

自動生成的標籤：`latest`、`{sha}`、`{zmode}-latest`、`{zmode}-{run_number}`、`{branch}`、`{pr}`

**範例**

```yaml
- uses: lctech-tw/util_actions/.github/actions/build-docker@main
  with:
    app_name: ${{ inputs.APP_NAME }}
    app_docker_repositories: ${{ inputs.APP_DOCKER_REPOSITORIES }}
    zmode: ${{ inputs.ZMODE }}
    build_args: |
      SERVER_NAME=${{ inputs.SERVER_NAME }}
```

---

## notify-slack

發送 Slack CI 通知，含 GitHub→Slack 使用者自動映射。

**Inputs**

| 名稱             | 必填 | 預設值              | 說明                                               |
|------------------|------|---------------------|----------------------------------------------------|
| `ci_status`      | ✅    | —                   | `success` \| `failure` \| `cancelled` \| `skipped` |
| `slack_url`      | ✅    | —                   | Slack Webhook URL（內部遮蔽）                        |
| `group`          | ❌    | `jkf`               | 群組名（決定 icon 與 error_user）                    |
| `tag_user`       | ❌    | —                   | 強制指定 tag 的 Slack user ID                      |
| `actor`          | ❌    | `github.actor`      | GitHub 使用者名稱                                  |
| `repository`     | ❌    | `github.repository` | —                                                  |
| `workflow`       | ❌    | `github.workflow`   | —                                                  |
| `run_number`     | ❌    | `github.run_number` | —                                                  |
| `event_name`     | ❌    | `github.event_name` | —                                                  |
| `branch_name`    | ❌    | —                   | 分支名稱                                           |
| `commit_message` | ❌    | —                   | commit 訊息                                        |

**群組對照**

| `group` 值                 | 頻道                     | error_user  |
|----------------------------|--------------------------|-------------|
| `jkf` / `rdc02` / `avplus` | NOTIFY_SLACK_URL_RDC02   | freddie9527 |
| `jvid` / `rdc03`           | NOTIFY_SLACK_URL_RDC03   | —           |
| `jkface` / `rdc04`         | NOTIFY_SLACK_URL_RDC04   | ray         |
| `alola`                    | NOTIFY_SLACK_URL_ALOLA   | —           |
| 其他                       | NOTIFY_SLACK_URL_DEFAULT | zeki        |

---

## bump-version

升級 `package.json` 版本號，並從 git remote 更新套件名稱。

**Inputs**

| 名稱           | 必填 | 預設值  | 說明                                    |
|----------------|------|---------|-----------------------------------------|
| `version_type` | ❌    | `patch` | `patch` \| `minor` \| `major` \| `date` |

**Outputs**

| 名稱          | 說明                            |
|---------------|---------------------------------|
| `new_version` | 升級後的版本字串（不含 `v` 前綴） |

**範例**

```yaml
- uses: lctech-tw/util_actions/.github/actions/bump-version@main
  id: version
  with:
    version_type: patch

- run: echo "New version is v${{ steps.version.outputs.new_version }}"
```

---

## gen-changelog

從 git log 生成 `CHANGELOG.md`，依 `feat` / `fix` / `refact` / `other` 分類。

**Inputs**

| 名稱           | 必填 | 預設值 | 說明                             |
|----------------|------|--------|----------------------------------|
| `version`      | ✅    | —      | 要加在 CHANGELOG 開頭的版本號    |
| `package_name` | ❌    | —      | 套件名稱（預設從 git remote 取得） |

**範例**

```yaml
- uses: lctech-tw/util_actions/.github/actions/gen-changelog@main
  with:
    version: ${{ steps.version.outputs.new_version }}
```
