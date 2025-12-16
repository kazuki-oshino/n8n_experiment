# n8n (Docker Compose) 簡易セットアップ

## 前提
- Docker / Docker Compose が利用できること

## 使い方

### 1) 環境変数ファイルを用意

```bash
cp .env.example .env
```

`.env.example` は **サンプル値**（例: `admin/admin`, `password`）なので、`.env` を作成したら **必ず自分用の値に変更**してください（Basic認証やDBパスワードなど）。

また、`.env` はローカル用の秘密情報なので **Gitにコミットしない**でください（`.gitignore` 済み）。

### 2) 起動

```bash
docker compose up -d
```

### 3) アクセス
- `http://localhost:5678/`
- Basic認証が有効な場合は、`.env` の `N8N_BASIC_AUTH_USER` / `N8N_BASIC_AUTH_PASSWORD` でログインします

## 停止

```bash
docker compose down
```

