# GitHub Actions ワークフロー設定ドキュメント

このドキュメントでは、`.github/workflows/` 以下に定義されている GitHub Actions ワークフローの設定内容を説明します。

---

## 1. Claude Code (`claude.yml`)

### 概要

Issue やプルリクエストのコメント内で `@claude` をメンションすると、Claude AI が自動的に応答・作業を実行するワークフローです。

### トリガー条件

以下のイベントが発生したときに起動します。

| イベント | 条件 |
|---|---|
| `issue_comment` | コメントが作成されたとき |
| `pull_request_review_comment` | PRレビューコメントが作成されたとき |
| `issues` | Issueが新規作成またはアサインされたとき |
| `pull_request_review` | PRレビューが投稿されたとき |

ただし、コメント本文や Issue 本文に `@claude` が含まれている場合のみ実行されます。

### 必要な権限

```yaml
permissions:
  contents: read
  pull-requests: read
  issues: read
  id-token: write
  actions: read
```

### 必要なシークレット

| シークレット名 | 説明 |
|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | Claude Code の OAuth トークン。リポジトリの Settings > Secrets で設定します。 |

### カスタマイズ可能な設定

- **`prompt`**: Claude に渡すカスタムプロンプト。指定しない場合は `@claude` を含むコメントの内容が指示として使われます。
- **`claude_args`**: Claude Code CLI の追加引数（許可ツールの指定など）。
- **`additional_permissions`**: CI 結果の読み取りなど、追加権限の付与に使用します。

### 動作フロー

```
@claude メンション
  └─> ワークフロー起動
        └─> リポジトリをチェックアウト
              └─> anthropics/claude-code-action@v1 を実行
                    └─> Claude が指示を解釈・実行
                          └─> GitHub コメントに結果を投稿
```

---

## 2. Claude Code Review (`claude-code-review.yml`)

### 概要

プルリクエストが作成・更新されると、Claude AI が自動でコードレビューを実施するワークフローです。

### トリガー条件

以下の PR イベントが発生したときに起動します。

| イベントタイプ | 説明 |
|---|---|
| `opened` | PRが新規作成されたとき |
| `synchronize` | PRにコミットが追加されたとき |
| `ready_for_review` | ドラフトPRがレビュー可能になったとき |
| `reopened` | クローズされたPRが再オープンされたとき |

### 必要な権限

```yaml
permissions:
  contents: read
  pull-requests: read
  issues: read
  id-token: write
```

### 必要なシークレット

| シークレット名 | 説明 |
|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | Claude Code の OAuth トークン。リポジトリの Settings > Secrets で設定します。 |

### カスタマイズ可能な設定

- **特定ファイルのみを対象にする**: `paths` フィルターを使って、特定のファイルパスへの変更がある場合のみ実行できます（デフォルトでコメントアウト済み）。

  ```yaml
  paths:
    - "src/**/*.ts"
    - "src/**/*.tsx"
  ```

- **特定の PR 作成者のみを対象にする**: `if` 条件で PR 作成者を絞り込めます（デフォルトでコメントアウト済み）。

  ```yaml
  if: |
    github.event.pull_request.user.login == 'external-contributor' ||
    github.event.pull_request.author_association == 'FIRST_TIME_CONTRIBUTOR'
  ```

### 動作フロー

```
PRの作成・更新
  └─> ワークフロー起動
        └─> リポジトリをチェックアウト
              └─> anthropics/claude-code-action@v1 を実行
                    └─> /code-review プラグインで PR を分析
                          └─> レビュー結果をPRコメントに投稿
```

---

## セットアップ手順

1. [Claude Code](https://claude.ai/code) にアクセスし、OAuth トークンを取得する。
2. GitHub リポジトリの **Settings > Secrets and variables > Actions** を開く。
3. `CLAUDE_CODE_OAUTH_TOKEN` という名前でシークレットを追加する。
4. `.github/workflows/claude.yml` および `.github/workflows/claude-code-review.yml` をリポジトリに配置する。

---

## 参考リンク

- [claude-code-action リポジトリ](https://github.com/anthropics/claude-code-action)
- [使用方法ドキュメント](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md)
- [FAQ](https://github.com/anthropics/claude-code-action/blob/main/docs/faq.md)
- [Claude Code CLI リファレンス](https://code.claude.com/docs/en/cli-reference)
