---
tags:
  - BSS
  - Docker
  - NiFi
  - FastAPI
  - PostgreSQL
  - structureLab
  - インフラ
created: 2026-04-05
status: 構築中
---

# BSS Stack 構築ログ（さくらVPS）

## 概要

| 項目 | 内容 |
|---|---|
| サーバー | さくらVPS / Ubuntu 24.04 |
| 目的 | テレコムBSS構築 ＋ AIファイル整理（税務・事務） |
| 構成 | NiFi 2.0 / PostgreSQL 16 / FastAPI (Python 3.12) |
| 起動日 | 2026-04-05 |

---

## ディレクトリ構成

```
bss-stack/
├── docker-compose.yml
├── init-db/
│   └── 01_schema.sql
└── api/
    ├── Dockerfile
    ├── requirements.txt
    └── main.py
```

---

## docker-compose.yml

```yaml
version: "3.9"

networks:
  bss-net:
    driver: bridge

volumes:
  nifi-data:
  nifi-logs:
  nifi-conf:
  postgres-data:

services:

  # Apache NiFi 2.x  (ポート 8443)
  nifi:
    image: apache/nifi:2.0.0
    container_name: bss-nifi
    restart: unless-stopped
    ports:
      - "8443:8443"
    environment:
      NIFI_WEB_HTTPS_PORT: "8443"
      SINGLE_USER_CREDENTIALS_USERNAME: admin
      SINGLE_USER_CREDENTIALS_PASSWORD: "SakuraBss2026!"
    volumes:
      - nifi-data:/opt/nifi/nifi-current/data
      - nifi-logs:/opt/nifi/nifi-current/logs
      - nifi-conf:/opt/nifi/nifi-current/conf
    networks:
      - bss-net
    healthcheck:
      test: ["CMD", "curl", "-kfs", "https://localhost:8443/nifi/"]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 90s

  # PostgreSQL 16
  postgres:
    image: postgres:16-alpine
    container_name: bss-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: bss_user
      POSTGRES_PASSWORD: bss_pass_2026
      POSTGRES_DB: bss_db
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init-db:/docker-entrypoint-initdb.d
    networks:
      - bss-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U bss_user -d bss_db"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Python 3.12 / FastAPI  (ポート 8000)
  api:
    build:
      context: ./api
      dockerfile: Dockerfile
    container_name: bss-api
    restart: unless-stopped
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql+asyncpg://bss_user:bss_pass_2026@postgres:5432/bss_db
      NIFI_URL: https://nifi:8443
    volumes:
      - ./api:/app
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - bss-net
    command: uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

---

## api/Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
```

---

## api/requirements.txt

```
fastapi==0.115.0
uvicorn[standard]==0.30.6
asyncpg==0.29.0
sqlalchemy[asyncio]==2.0.35
httpx==0.27.2
pydantic==2.9.2
python-dotenv==1.0.1
```

---

## api/main.py

```python
"""
BSS API  - Telecom Business Support System
FastAPI + SQLAlchemy (async) + PostgreSQL
"""
from fastapi import FastAPI
from fastapi.responses import JSONResponse

app = FastAPI(
    title="Telecom BSS API",
    description="契約管理・ファイル解析・NiFiワークフロー連携",
    version="0.1.0",
)

@app.get("/health")
async def health():
    return JSONResponse({"status": "ok", "service": "bss-api"})

@app.get("/")
async def root():
    return {
        "message": "BSS API is running 🚀",
        "docs": "/docs",
    }

# 今後追加予定のルーター
# from routers import contracts, files, nifi_trigger
# app.include_router(contracts.router, prefix="/contracts")
# app.include_router(files.router,     prefix="/files")
# app.include_router(nifi_trigger.router, prefix="/nifi")
```

---

## init-db/01_schema.sql

```sql
-- BSS 初期スキーマ / PostgreSQL 16 / bss_db

-- 契約テーブル（テレコムBSS中核）
CREATE TABLE IF NOT EXISTS contracts (
    id          SERIAL PRIMARY KEY,
    contract_no VARCHAR(32) UNIQUE NOT NULL,
    customer_name TEXT NOT NULL,
    plan        VARCHAR(64),
    status      VARCHAR(16) DEFAULT 'active',
    created_at  TIMESTAMPTZ DEFAULT now(),
    updated_at  TIMESTAMPTZ DEFAULT now()
);

-- AI整理済みファイルのメタデータ
CREATE TABLE IF NOT EXISTS file_records (
    id          SERIAL PRIMARY KEY,
    original_name TEXT NOT NULL,
    category    VARCHAR(64),
    file_hash   VARCHAR(64),
    stored_path TEXT,
    processed_at TIMESTAMPTZ DEFAULT now()
);

-- NiFiジョブ実行ログ
CREATE TABLE IF NOT EXISTS nifi_job_logs (
    id          SERIAL PRIMARY KEY,
    job_name    VARCHAR(128),
    status      VARCHAR(16),
    message     TEXT,
    started_at  TIMESTAMPTZ DEFAULT now(),
    finished_at TIMESTAMPTZ
);

-- サンプルデータ
INSERT INTO contracts (contract_no, customer_name, plan, status)
VALUES
    ('C-2026-0001', 'テスト株式会社', 'ビジネスライト', 'active'),
    ('C-2026-0002', 'サクラ通信', 'エンタープライズ', 'active')
ON CONFLICT DO NOTHING;
```

---

## 起動コマンド

```bash
# 1. ディレクトリに移動
cd ~/bss-stack

# 2. 起動（初回は5〜10分かかる）
docker compose up -d

# 3. NiFi起動完了を待つ
docker compose logs -f nifi
# → 「NiFi has started」が出たら Ctrl+C

# 4. 全体確認
docker compose ps

# 5. DB確認
docker exec -it bss-postgres psql -U bss_user -d bss_db -c "SELECT * FROM contracts;"
```

---

## アクセスURL

| サービス | URL | 備考 |
|---|---|---|
| Apache NiFi | `https://YOUR_VPS_IP:8443/nifi/` | 証明書警告は「続行」で |
| FastAPI Swagger | `http://YOUR_VPS_IP:8000/docs` | |
| FastAPI Health | `http://YOUR_VPS_IP:8000/health` | |

**NiFiログイン**
- ユーザー名: `admin`
- パスワード: `SakuraBss2026!`

---

## さくらVPS パケットフィルター設定

コントロールパネル → VPS設定 → パケットフィルター

| ポート | プロトコル | サービス |
|---|---|---|
| 8443 | TCP | Apache NiFi |
| 8000 | TCP | FastAPI |

---

## 次のステップ

- [ ] NiFiでワークフロー作成（ファイル取り込み → DB保存）
- [ ] FastAPIに契約管理CRUD追加
- [ ] AIファイル分類ロジック実装（`file_records`テーブル活用）
- [ ] IT導入支援事業者登録に向けた機能整理

---

## 関連ノート

- [[structureLab 合同会社 設立ログ]]
- [[デジタル化・AI導入補助金2026]]
- [[SIer AI変革フレームワーク]]
