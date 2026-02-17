# gcloud-deploy-app

FastAPI アプリケーションを Google Cloud Run にデプロイするプロジェクト

## 概要

- FastAPI + MongoDB を使用した REST API
- Docker コンテナ化
- Google Cloud Run でホスティング

## 必要な環境

- Docker Desktop
- Google Cloud SDK (gcloud CLI)
- Google Cloud プロジェクト（請求先アカウント有効化済み）

## セットアップ手順

### 1. Google Cloud SDK のインストール

```bash
# Homebrew を使用する場合
brew install --cask google-cloud-sdk

# または公式インストーラー（Apple Silicon）
curl -O https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-cli-darwin-arm.tar.gz
tar -xf google-cloud-cli-darwin-arm.tar.gz
./google-cloud-sdk/install.sh
```

### 2. gcloud の初期化

```bash
# 初期設定
gcloud init

# プロジェクトを設定
gcloud config set project YOUR_PROJECT_ID
```

### 3. 必要な API を有効化

```bash
# Artifact Registry API
gcloud services enable artifactregistry.googleapis.com

# Container Registry API
gcloud services enable containerregistry.googleapis.com

# Cloud Run API
gcloud services enable run.googleapis.com
```

### 4. Docker の認証設定

```bash
# GCR への認証を設定
gcloud auth configure-docker
```

## ビルドとデプロイ

### Docker イメージのビルド

```bash
# amd64 プラットフォーム用にビルド（Apple Silicon の場合必須）
docker build --platform linux/amd64 -t gcr.io/YOUR_PROJECT_ID/YOUR_IMAGE_NAME:latest .
```

### GCR への Push

```bash
docker push gcr.io/YOUR_PROJECT_ID/YOUR_IMAGE_NAME:latest
```

### Cloud Run へのデプロイ

```bash
gcloud run deploy YOUR_SERVICE_NAME \
  --image gcr.io/YOUR_PROJECT_ID/YOUR_IMAGE_NAME:latest \
  --region asia-northeast1 \
  --platform managed \
  --allow-unauthenticated
```

## API エンドポイント

- `GET /` - ヘルスチェック（Hello World）
- `POST /add` - MongoDB にアイテムを追加

## 環境変数

- `MONGO_URI` - MongoDB 接続文字列（.env ファイルに設定）
- `PORT` - アプリケーションのポート（デフォルト: 8080）

## ローカルでの実行

```bash
# Docker コンテナを起動
docker run -d -p 8080:8080 --name fastapi-app YOUR_IMAGE_NAME

# ログを確認
docker logs fastapi-app

# コンテナを停止
docker stop fastapi-app
docker rm fastapi-app
```

## GCR イメージの確認

```bash
# イメージ一覧
gcloud container images list --repository=gcr.io/YOUR_PROJECT_ID

# タグ一覧
gcloud container images list-tags gcr.io/YOUR_PROJECT_ID/YOUR_IMAGE_NAME
```

## Cloud Run サービスの確認

```bash
# サービス情報を表示
gcloud run services describe YOUR_SERVICE_NAME --region YOUR_REGION

# URL を取得
gcloud run services describe YOUR_SERVICE_NAME --region YOUR_REGION --format="value(status.url)"

# ログを確認
gcloud logging read "resource.type=cloud_run_revision AND resource.labels.service_name=YOUR_SERVICE_NAME" --limit 50
```

## トラブルシューティング

### 認証エラーが出る場合

```bash
# 認証情報を更新
gcloud auth login

# アプリケーションのデフォルト認証を設定
gcloud auth application-default login
```

### Docker push が失敗する場合

```bash
# Docker の認証を再設定
gcloud auth configure-docker
gcloud auth print-access-token | docker login -u oauth2accesstoken --password-stdin https://gcr.io
```

### Cloud Run デプロイが失敗する場合

- amd64 プラットフォームでビルドしているか確認
- requirements.txt に必要なパッケージが含まれているか確認
- Cloud Run のログを確認

## 技術スタック

- **言語**: Python 3.11.3
- **フレームワーク**: FastAPI 0.115.0
- **ASGI サーバー**: Uvicorn 0.32.0
- **データベース**: MongoDB (PyMongo 4.10.1)
- **インフラ**: Google Cloud Run
- **コンテナレジストリ**: Google Container Registry (GCR)
