# n8n (Docker Compose) 簡易セットアップ

## 前提
- Docker / Docker Compose が利用できること

## 使い方

### 1) 環境変数ファイルを用意

```bash
cp .env.example .env
```

必要に応じて `.env` を編集してください（Basic認証やDBパスワードなど）。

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

