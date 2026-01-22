# TikZify

![License](https://img.shields.io/badge/license-Unlicense-lightgrey)
![Python](https://img.shields.io/badge/python-3.11%2B-blue)
![Node](https://img.shields.io/badge/node-18%2B-brightgreen)
![Docker](https://img.shields.io/badge/docker-compose-2496ED)

将「草图 + 文字描述」转换为可编译的 TikZ，并生成预览（PDF/SVG/PNG）。

本仓库包含：
- 后端：FastAPI + SQLAlchemy（异步）
- 前端：Vue 3（Vue CLI）
- 异步任务：Celery + Redis
- 编译工具链：TeX Live / MiKTeX + Poppler（pdftocairo）/ pdf2svg

快速入口：
- Docker 部署：见 [README_DOCKER.md](README_DOCKER.md)
- 后端架构说明：见 [src/README.md](src/README.md)
- 前端运行说明：见 [frontend/README_FRONTEND.md](frontend/README_FRONTEND.md)

## 功能特性

- 用户注册/登录/JWT 鉴权
- 上传草图、创建生成任务、查询状态与结果
- 支持多种模型提供方（在线模型密钥按用户在 UI 中配置）
- TikZ 编译与预览文件生成
- Celery 后台任务队列（避免请求阻塞）

## 快速开始（推荐：Docker）

如果你只想最快跑起来，直接按 [README_DOCKER.md](README_DOCKER.md) 的“快速开始”操作即可。

### 3 行命令跑起来（超简版）

Linux/macOS（Bash）：
```bash
echo "SECRET_KEY=$(python -c 'import secrets; print(secrets.token_urlsafe(48))')" > src/.env
docker compose up -d --build
curl http://localhost:8000/api/v1/health
```

Windows（PowerShell）：
```powershell
python -c "import secrets; print('SECRET_KEY=' + secrets.token_urlsafe(48))" | Set-Content -Encoding utf8 src/.env
docker compose up -d --build
Invoke-WebRequest http://localhost:8000/api/v1/health | Select-Object -ExpandProperty Content
```

## 本地开发（Windows / macOS / Linux）

### 0) 前置依赖

- Python 3.11+
- Node.js 18+
- TeX 引擎：确保 `pdflatex` 可用（TeX Live / MiKTeX）
- 预览工具：`pdftocairo`（Poppler，推荐）或 `pdf2svg`
- Redis（用于 Celery 任务队列；需要生成任务时必需）

### 1) 配置后端环境变量（src/.env）

后端固定读取 `src/.env`（不读取根目录 `.env`）。至少建议设置 `SECRET_KEY`：

```env
# src/.env
SECRET_KEY=please-change-me-to-a-long-random-string

# 本地开发默认使用 SQLite（可选）
# DATABASE_URL=sqlite+aiosqlite:///./tikzify.db
```

重要说明：在线模型 API Key 不通过 `.env` 提供；需要登录后在前端页面 `/api-keys` 按账号配置。

### 2) 启动 Redis

最省事的方式：

```powershell
docker run -d --name tikzify-redis -p 6379:6379 redis:7-alpine
docker exec -it tikzify-redis redis-cli ping
```

### 3) 启动后端（FastAPI）

```powershell
cd src

python -m venv .venv
.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
pip install -r requirements.txt

uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

后端接口文档：
- http://localhost:8000/docs

### 4) 启动 Celery Worker

打开一个新终端：

```powershell
cd src
.venv\Scripts\Activate.ps1

# Windows 建议使用 solo
celery -A app.celery_app worker --loglevel=info --pool=solo
```

### 5) 启动前端（Vue 3）

```powershell
cd frontend
npm install
npm run dev
```

前端默认地址：
- http://localhost:3000

如需修改后端 API 地址，在 `frontend/.env` 配置：

```env
VUE_APP_API_BASE_URL=http://localhost:8000/api/v1
```

## 常见问题

- `pdflatex` 未找到：安装 TeX Live 或 MiKTeX，并将其 `bin` 加入 PATH
- 无 SVG/PNG 预览：安装 Poppler（提供 `pdftocairo`），或安装 `pdf2svg`
- 在线模型调用失败：登录后到 `/api-keys` 为当前账号配置密钥

## 许可证

本项目自身许可证见 [LICENSE](LICENSE)（Unlicense）。

本项目使用了第三方开源组件（例如 Excalidraw）；其许可证与声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 目录结构

- `src/`：后端（FastAPI）
- `frontend/`：前端（Vue 3）
- `docker-compose.yml` / `Dockerfile`：容器化与部署