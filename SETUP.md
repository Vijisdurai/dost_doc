# AATRAL DostRnD - Project Setup & Running Guide

**Last Updated:** January 19, 2026  
**Version:** 2.0

---

## Package Manager Support

This project supports both **uv** (recommended) and **pip** package managers:

- **uv**: Modern, fast Python package manager (primary)
- **pip**: Traditional Python package manager (fallback)

Dependencies are managed in:
- `pyproject.toml` - Primary dependency specification (uv)
- `requirements.txt` - Pip compatibility (auto-synced from pyproject.toml)

---

## Prerequisites

### Required Software

| Software | Version | Purpose | Installation Priority |
|----------|---------|---------|---------------------|
| Python | **3.10+** | Backend runtime | **Required First** |
| Node.js | **18+** | Frontend runtime | **Required First** |
| PostgreSQL | **14+** | Main database | **Required First** |
| Docker | Latest | Qdrant vector database | **Required First** |
| Ollama | Latest | Local LLM inference | **Required First** |
| uv | Latest | Python package manager (recommended) | Optional |

### Installation Links & Commands

**Python 3.10+ Installation:**
```bash
# Windows: Download from https://www.python.org/
# Linux (Ubuntu/Debian):
sudo apt update && sudo apt install python3.10 python3.10-venv python3.10-dev
# macOS:
brew install python@3.10
```

**Node.js 18+ Installation:**
```bash
# Windows/macOS: Download from https://nodejs.org/
# Linux (Ubuntu/Debian):
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
# Verify installation:
node --version  # Should be 18.x or higher
npm --version
```

**PostgreSQL 14+ Installation:**
```bash
# Windows: Download from https://www.postgresql.org/download/windows/
# Linux (Ubuntu/Debian):
sudo apt update && sudo apt install postgresql postgresql-contrib
# macOS:
brew install postgresql@14
# Start PostgreSQL service:
sudo systemctl start postgresql  # Linux
brew services start postgresql@14  # macOS
```

**Docker Installation:**
```bash
# Windows: Download Docker Desktop from https://www.docker.com/
# Linux (Ubuntu/Debian):
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER  # Add user to docker group
# Verify installation:
docker --version
docker-compose --version
```

**Ollama Installation:**
```bash
# Windows: Download from https://ollama.com/
# Linux/macOS:
curl -fsSL https://ollama.com/install.sh | sh
# Verify installation:
ollama --version
```

**uv Installation (Optional but Recommended):**
```bash
# Windows (PowerShell):
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
# Linux/macOS:
curl -LsSf https://astral.sh/uv/install.sh | sh
# Verify installation:
uv --version
```

---

## Project Structure

```
DostRnD/
├── apps/
│   ├── api-python/     # FastAPI backend
│   └── web/            # React frontend
├── core/
│   └── rag/            # RAG pipeline (embeddings, retrieval, LLM)
├── modules/            # Business logic modules
├── shared/             # Shared schemas and types
├── tools/
│   └── docker/         # Docker compose files
└── docs/               # Documentation
```

---

## Quick Start

### 1. Clone and Navigate

```bash
git clone <repository-url>
cd DostRnD
```

### 2. Database Setup (PostgreSQL)

**Create Database and User:**
```bash
# Connect to PostgreSQL as superuser
sudo -u postgres psql

# Create database and user
CREATE DATABASE dost_db;
CREATE USER dost_user WITH PASSWORD 'secure_password';
GRANT ALL PRIVILEGES ON DATABASE dost_db TO dost_user;
\q
```

**Verify Database Connection:**
```bash
# Test connection
psql -h localhost -U dost_user -d dost_db
# Enter password when prompted
# Type \q to exit
```

### 3. Start Infrastructure Services

**Start Qdrant Vector Database:**
```bash
# Navigate to docker directory
cd tools/docker

# Start Qdrant container
docker-compose -f docker-compose.rag.yml up -d

# Verify Qdrant is running
curl http://localhost:6333/health
# Expected response: {"status":"ok"}

# Check container status
docker ps | grep qdrant
```

**Start Ollama LLM Service:**
```bash
# Start Ollama server (in a separate terminal)
ollama serve

# In another terminal, pull the required model
ollama pull gemma3:4b

# Verify Ollama is running and model is available
curl http://localhost:11434/api/tags
# Should show gemma3:4b in the models list
```

### 4. Setup Backend

**Option 1: Using uv (Recommended - Faster)**
```bash
cd apps/api-python

# Verify uv is installed
uv --version

# Create virtual environment and install dependencies
uv sync

# Activate virtual environment
# Windows:
.venv\Scripts\activate
# Linux/Mac:
source .venv/bin/activate

# Verify Python version and dependencies
python --version  # Should be 3.10+
python -c "import fastapi; print('FastAPI installed successfully')"

# Setup environment configuration
cp .env.example .env

# Edit .env file with your database credentials
# Update DATABASE_URL with your PostgreSQL credentials:
# DATABASE_URL=postgresql://dost_user:secure_password@localhost:5432/dost_db
```

**For Windows users, edit .env:**
```bash
notepad .env
```

**For Linux/Mac users, edit .env:**
```bash
nano .env
# or
vim .env
```

**Required .env Configuration:**
```env
# PostgreSQL Database Configuration
DATABASE_URL=postgresql://dost_user:secure_password@localhost:5432/dost_db

# Optional: Individual database settings (alternative to DATABASE_URL)
# DB_USER=dost_user
# DB_PASSWORD=secure_password
# DB_HOST=localhost
# DB_PORT=5432
# DB_NAME=dost_db

# Server Configuration (optional)
# HOST=0.0.0.0
# PORT=8000
```

**Initialize Database and Start Server:**
```bash
# Run database migrations (if manage_db.py exists)
python manage_db.py

# Start the development server
python main.py
```

**Option 2: Using pip (Traditional)**
```bash
cd apps/api-python

# Verify Python version
python --version  # Should be 3.10+

# Create virtual environment
python -m venv .venv

# Activate virtual environment
# Windows:
.venv\Scripts\activate
# Linux/Mac:
source .venv/bin/activate

# Upgrade pip to latest version
python -m pip install --upgrade pip

# Install dependencies
pip install -r requirements.txt

# Verify installation
python -c "import fastapi; print('FastAPI installed successfully')"

# Setup environment configuration
cp .env.example .env

# Edit .env with your database credentials (same as above)

# Initialize database and start server
python manage_db.py  # If exists
python main.py
```

**Verify Backend is Running:**
```bash
# Check if server is responding
curl http://localhost:8000/health
# Expected response: {"status":"healthy","service":"document-annotation-api"}

# Check API documentation
# Open browser: http://localhost:8000/docs
```

Backend will be available at: http://localhost:8000

### 5. Setup Frontend

```bash
# Navigate to frontend directory
cd apps/web

# Verify Node.js version
node --version  # Should be 18.x or higher
npm --version

# Install dependencies
npm install

# Verify React installation
npm list react react-dom
# Should show React 18.x versions

# Start development server
npm run dev
```

**Verify Frontend is Running:**
```bash
# Frontend should be available at: http://localhost:5173
# Check if Vite dev server is responding
curl http://localhost:5173
```

**Frontend Build Verification (Optional):**
```bash
# Test production build
npm run build

# Preview production build
npm run preview
# Available at: http://localhost:4173
```

---

## Service Endpoints & Verification

| Service | URL | Purpose | Health Check |
|---------|-----|---------|--------------|
| Frontend | http://localhost:5173 | React web application | Open in browser |
| Backend API | http://localhost:8000 | FastAPI REST API | `curl http://localhost:8000/health` |
| API Docs | http://localhost:8000/docs | Swagger documentation | Open in browser |
| Qdrant | http://localhost:6333 | Vector database | `curl http://localhost:6333/health` |
| Qdrant Dashboard | http://localhost:6333/dashboard | Qdrant web UI | Open in browser |
| Ollama | http://localhost:11434 | LLM inference | `curl http://localhost:11434/api/tags` |

### Complete System Health Check

Run this script to verify all services are working:

```bash
#!/bin/bash
echo "=== AATRAL System Health Check ==="

echo "1. Checking Backend API..."
curl -s http://localhost:8000/health || echo "❌ Backend not responding"

echo -e "\n2. Checking Qdrant..."
curl -s http://localhost:6333/health || echo "❌ Qdrant not responding"

echo -e "\n3. Checking Ollama..."
curl -s http://localhost:11434/api/tags || echo "❌ Ollama not responding"

echo -e "\n4. Checking Frontend..."
curl -s http://localhost:5173 > /dev/null && echo "✅ Frontend responding" || echo "❌ Frontend not responding"

echo -e "\n5. Checking RAG System..."
curl -s http://localhost:8000/api/rag/status || echo "❌ RAG system not responding"

echo -e "\n=== Health Check Complete ==="
```

---

## RAG System Setup

The RAG (Retrieval-Augmented Generation) system requires additional setup:

### 1. Verify Dependencies

```bash
# Check RAG service status
curl http://localhost:8000/api/rag/status
```

Expected response:
```json
{
  "healthy": true,
  "issues": []
}
```

### 2. Index Documents

Documents must be indexed before querying:

```bash
# Index a PDF document
curl -X POST http://localhost:8000/api/rag/index \
  -H "Content-Type: application/json" \
  -d '{
    "document_id": "doc-001",
    "file_path": "/path/to/document.pdf",
    "doc_type": "pdf"
  }'
```

### 3. Query the RAG System

```bash
curl -X POST http://localhost:8000/api/rag/query \
  -H "Content-Type: application/json" \
  -d '{
    "question": "What is the main topic of the document?"
  }'
```

---

## Environment Variables

### Backend (.env)

**Required Configuration:**
```env
# PostgreSQL Database Configuration
DATABASE_URL=postgresql://dost_user:secure_password@localhost:5432/dost_db

# Alternative individual database settings (use either DATABASE_URL or these)
DB_HOST=localhost
DB_PORT=5432
DB_NAME=dost_db
DB_USER=dost_user
DB_PASSWORD=secure_password

# Application Configuration
APP_NAME=DOST API
DEBUG=true

# RAG Configuration (optional overrides)
QDRANT_HOST=localhost
QDRANT_PORT=6333
OLLAMA_URL=http://localhost:11434
OLLAMA_MODEL=gemma3:4b
EMBEDDING_MODEL=all-mpnet-base-v2

# Server Configuration (optional)
HOST=0.0.0.0
PORT=8000
```

### Frontend Environment (Optional)

Create `apps/web/.env.local` for frontend-specific variables:
```env
# API Base URL (optional, defaults to http://localhost:8000)
VITE_API_BASE_URL=http://localhost:8000

# Environment
VITE_ENV=development
```

---

## Common Commands

### Backend

**Using uv:**
```bash
# Start server
python main.py

# Add new dependency
uv add package-name

# Update dependencies
uv sync

# Run with auto-reload
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

**Using pip:**
```bash
# Start server
python main.py

# Install new dependency
pip install package-name
pip freeze > requirements.txt

# Update dependencies
pip install -r requirements.txt --upgrade

# Run with auto-reload
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

### Frontend

```bash
# Development
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Type checking
npm run typecheck
```

### Docker

```bash
# Start Qdrant
docker-compose -f tools/docker/docker-compose.rag.yml up -d

# Stop Qdrant
docker-compose -f tools/docker/docker-compose.rag.yml down

# View logs
docker logs dost-qdrant

# Remove volumes (reset data)
docker-compose -f tools/docker/docker-compose.rag.yml down -v
```

---

## Troubleshooting

### Package Manager Issues

**uv not found:**
```bash
# Install uv
# Windows (PowerShell):
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
# Linux/Mac:
curl -LsSf https://astral.sh/uv/install.sh | sh

# Restart terminal and verify
uv --version
```

**uv sync fails:**
```bash
# Clear cache and retry
uv cache clean
uv sync

# If still failing, check Python version
python --version  # Must be 3.10+

# Fallback to pip
pip install -r requirements.txt
```

**pip installation issues:**
```bash
# Upgrade pip
python -m pip install --upgrade pip

# Clear pip cache
pip cache purge

# Install with verbose output
pip install -r requirements.txt -v
```

### Database Issues

**PostgreSQL connection failed:**
```bash
# Check if PostgreSQL is running
sudo systemctl status postgresql  # Linux
brew services list | grep postgresql  # macOS

# Start PostgreSQL if not running
sudo systemctl start postgresql  # Linux
brew services start postgresql@14  # macOS

# Test connection manually
psql -h localhost -U dost_user -d dost_db
```

**Database does not exist:**
```bash
# Connect as postgres user and create database
sudo -u postgres psql
CREATE DATABASE dost_db;
CREATE USER dost_user WITH PASSWORD 'secure_password';
GRANT ALL PRIVILEGES ON DATABASE dost_db TO dost_user;
\q
```

### Infrastructure Service Issues

**Qdrant Connection Failed:**
```bash
# Check if Docker is running
docker --version
docker ps

# Check if container is running
docker ps | grep qdrant

# Start if not running
cd tools/docker
docker-compose -f docker-compose.rag.yml up -d

# Check logs if failing
docker logs dost-qdrant

# Restart container
docker restart dost-qdrant
```

**Ollama Model Not Found:**
```bash
# Check if Ollama is running
curl http://localhost:11434/api/tags

# Start Ollama if not running
ollama serve

# Pull the model again
ollama pull gemma3:4b

# List available models
ollama list
```

**Ollama Connection Refused:**
```bash
# Check if Ollama process is running
ps aux | grep ollama

# Start Ollama server
ollama serve

# Verify it's listening on correct port
netstat -tlnp | grep 11434
```

### Backend Issues

**Import Errors:**
```bash
# Ensure you're in the correct directory
cd apps/api-python

# Check if virtual environment is activated
which python  # Should point to .venv/bin/python

# Verify Python path includes project directories
python -c "import sys; print('\n'.join(sys.path))"

# Reinstall dependencies
# With uv:
uv sync
# With pip:
pip install -r requirements.txt --force-reinstall
```

**FastAPI server won't start:**
```bash
# Check if port 8000 is already in use
netstat -tlnp | grep 8000

# Kill process using port 8000 (if needed)
sudo kill -9 $(lsof -ti:8000)

# Start with different port
uvicorn main:app --host 127.0.0.1 --port 8001
```

**RAG module not available:**
```bash
# Check if core directory is accessible
ls -la ../../../core/rag/

# Verify Python path includes core
cd apps/api-python
python -c "import sys; sys.path.insert(0, '../../core'); import rag; print('RAG module loaded')"
```

### Frontend Issues

**Node.js version issues:**
```bash
# Check Node.js version
node --version  # Must be 18+

# Install Node Version Manager (nvm) if needed
# Linux/Mac:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 18
nvm use 18

# Windows: Download from nodejs.org or use nvm-windows
```

**npm install fails:**
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall
npm install

# If still failing, try with legacy peer deps
npm install --legacy-peer-deps
```

**Vite dev server issues:**
```bash
# Check if port 5173 is in use
netstat -tlnp | grep 5173

# Start on different port
npm run dev -- --port 5174

# Clear Vite cache
rm -rf node_modules/.vite
npm run dev
```

### Version Compatibility Issues

**Python version mismatch:**
```bash
# Check Python version
python --version

# If using wrong version, specify Python 3.10+
python3.10 -m venv .venv
# or
python3.11 -m venv .venv
```

**Node.js version mismatch:**
```bash
# Check Node.js version
node --version

# If version is < 18, upgrade Node.js
# Download from https://nodejs.org/ or use version manager
```

---

## Development Workflow

1. **Start infrastructure:** Qdrant + Ollama
2. **Start backend:** `python main.py` (after uv sync or pip install)
3. **Start frontend:** `npm run dev`
4. **Make changes:** Code is hot-reloaded
5. **Test:** Use the frontend or API docs

---

## Health Checks

### Quick System Check

```bash
# All-in-one health check
curl http://localhost:8000/health          # Backend
curl http://localhost:8000/api/rag/status  # RAG dependencies
curl http://localhost:6333/health          # Qdrant
curl http://localhost:11434/api/tags       # Ollama
```

### Full RAG Health

```bash
curl http://localhost:8000/api/rag/health
```

---

## Package Management Best Practices

### For uv Users
- Use `uv add package-name` to add dependencies
- Run `uv sync` after pulling changes
- Dependencies are automatically managed in `pyproject.toml`
- Lock file (`uv.lock`) ensures reproducible builds

### For pip Users
- Use `pip install package-name` and update `requirements.txt`
- Run `pip install -r requirements.txt` after pulling changes
- Keep `requirements.txt` in sync with `pyproject.toml`

### Switching Between Package Managers
```bash
# From pip to uv
uv sync  # Reads from pyproject.toml

# From uv to pip
pip install -r requirements.txt
```

---

## Next Steps

- Read [Architecture Overview](./ARCHITECTURE.md) for system design
- Check [API Overview](./API_OVERVIEW.md) for endpoint documentation
- See [Deployment Guide](./DEPLOYMENT_GUIDE.md) for production setup
- Review [Testing Guide](./TESTING_GUIDE.md) for testing procedures

---

**Maintained by:** AATRAL Development Team