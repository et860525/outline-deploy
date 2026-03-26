# Outline 知識庫部署專案

本專案使用 Docker Compose 來快速建置與部署 [Outline Wiki](https://www.getoutline.com/) 及其依賴的所有基礎服務。

## 架構說明

透過 `docker-compose.yaml`，我們定義了以下四個核心服務：

1. **Outline (`outline`)**
   - **映像檔**: `outlinewiki/outline:latest`
   - **連接埠**: `3000:3000` (對外提供網頁存取)
   - **環境變數**: 依賴 `.env` 檔案進行環境配置。
   - **依賴服務**: PostgreSQL、Redis 以及 MinIO。

2. **PostgreSQL (`postgres`)**
   - **映像檔**: `postgres:18`
   - 作為 Outline 的關聯式資料庫。
   - 預設建立了 `outline` 資料庫，使用者為 `root`，密碼為 `PASSWORD`。
   - **資料持久化**: 將資料掛載至本地端 `./data/postgres` 目錄，確保資料庫重啟後不遺失。

3. **Redis (`redis`)**
   - **映像檔**: `redis:7-alpine`
   - 用於快取、Session 管理及非同步任務處理。

4. **MinIO (`minio`)**
   - **映像檔**: `minio/minio`
   - 作為與 S3 相容的物件儲存服務，用於儲存 Outline 上的圖片與上傳檔案。
   - **API 連接埠**: `9000`
   - **管理介面連接埠**: `9001` (預設帳密皆為 `minioadmin`，建議使用者可於 `docker-compose.yaml` 與 `.env` 中自行更改 `MINIO_ROOT_USER` 與 `MINIO_ROOT_PASSWORD`)
   - **資料持久化**: 掛載至本地端 `./data/minio` 目錄。

## 快速開始

1. **環境變數設定**
   在啟動服務之前，請確保在與 `docker-compose.yaml` 相同目錄下建立一個 `.env` 檔案 (參考 `.env.example`)，並填入 Outline 運作必要的環境變數配置（例如 `SECRET_KEY`、`UTILS_SECRET`、PostgreSQL 及 MinIO 的連線字串等）。

2. **啟動服務**
   執行以下指令，即可在背景啟動所有服務：
   ```bash
   docker compose up -d
   ```

3. **存取服務**
   - **Outline 知識庫**：http://localhost:3000
   - **MinIO 管理介面**：http://localhost:9001 (預設帳號/密碼: `minioadmin`，若有更改請輸入自訂的帳密)