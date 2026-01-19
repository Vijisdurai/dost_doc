# AATRAL Deployment Guide

**Last Updated:** January 19, 2026  
**Version:** 1.0  
**Owner:** Vijis

---

## Deployment Overview

### Current Deployment Model
- **Type:** Single-server development deployment
- **Environment:** Local development only
- **Services:** All services on single machine
- **Database:** Local PostgreSQL + Dockerized Qdrant

### Service Architecture
```
┌─────────────────────────────────────────────────────────────────┐
│                    DEPLOYMENT ARCHITECTURE                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │  Frontend   │  │   Backend   │  │     Infrastructure      │ │
│  │   :5173     │  │    :8000    │  │                         │ │
│  │             │  │             │  │ • PostgreSQL :5432      │ │
│  │ • Vite Dev  │  │ • FastAPI   │  │ • Qdrant :6333         │ │
│  │ • React     │  │ • Uvicorn   │  │ • Ollama :11434        │ │
│  │ • Hot Reload│  │ • Auto Reload│ │                         │ │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘ │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Build Process

### Frontend Build (`apps/web/`)

**Development Build:**
```bash
cd apps/web
npm install
npm run dev
```

**Production Build:**
```bash
cd apps/web
npm install
npm run build
npm run preview  # Test production build locally
```

**Build Artifacts:**
- Output: `apps/web/dist/`
- Static files: HTML, CSS, JS bundles
- Assets: Images, fonts, icons
- Size: ~2-5MB (typical)

**Build Configuration:**
```typescript
// vite.config.ts
export default defineConfig({
  plugins: [react()],
  build: {
    outDir: 'dist',
    sourcemap: true,
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          router: ['react-router-dom'],
        }
      }
    }
  }
});
```

### Backend Build (`apps/api-python/`)

**No Build Step Required:**
- Python source code runs directly
- Dependencies managed via `requirements.txt`
- Virtual environment isolation

**Dependency Installation:**

**Option 1: Using uv (Recommended)**
```bash
cd apps/api-python

# Install uv if not already installed
# Windows (PowerShell):
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
# Linux/Mac:
curl -LsSf https://astral.sh/uv/install.sh | sh

# Create virtual environment and install dependencies
uv sync
source .venv/bin/activate  # Linux/Mac
# OR
.venv\Scripts\activate     # Windows
```

**Option 2: Using pip (Traditional)**
```bash
cd apps/api-python
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# OR
.venv\Scripts\activate     # Windows
pip install -r requirements.txt
```

## Deployment Steps

### 1. Prerequisites Setup

**System Requirements:**
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y python3.11 python3.11-venv nodejs npm postgresql docker.io

# CentOS/RHEL
sudo yum install -y python3.11 nodejs npm postgresql docker

# Windows
# Install via official installers:
# - Python 3.11+
# - Node.js 18+
# - PostgreSQL 14+
# - Docker Desktop
```

**Service Installation:**
```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh
ollama serve &
ollama pull gemma3:4b

# Verify installations
python3 --version    # Should be 3.11+
node --version       # Should be 18+
psql --version       # Should be 14+
docker --version     # Should be latest
```

### 2. Database Setup

**PostgreSQL Configuration:**
```bash
# Create database and user
sudo -u postgres psql
CREATE DATABASE dostrnd;
CREATE USER dostrnd_user WITH PASSWORD 'secure_password';
GRANT ALL PRIVILEGES ON DATABASE dostrnd TO dostrnd_user;
\q
```

**Environment Configuration:**
```bash
# apps/api-python/.env
DATABASE_URL=postgresql://dostrnd_user:secure_password@localhost:5432/dostrnd
DB_HOST=localhost
DB_PORT=5432
DB_NAME=dostrnd
DB_USER=dostrnd_user
DB_PASSWORD=secure_password

APP_NAME=DOST API
DEBUG=false
SECRET_KEY=your-secret-key-here

# RAG Configuration
QDRANT_HOST=localhost
QDRANT_PORT=6333
OLLAMA_URL=http://localhost:11434
OLLAMA_MODEL=gemma3:4b
EMBEDDING_MODEL=all-mpnet-base-v2
```

### 3. Infrastructure Services

**Start Qdrant Vector Database:**
```bash
cd tools/docker
docker-compose -f docker-compose.rag.yml up -d

# Verify Qdrant is running
curl http://localhost:6333/health
```

**Start Ollama LLM Service:**
```bash
# Start Ollama server (background)
ollama serve &

# Pull required model
ollama pull gemma3:4b

# Verify Ollama
curl http://localhost:11434/api/tags
```

### 4. Backend Deployment

**Manual Deployment:**

**Option 1: Using uv (Recommended)**
```bash
cd apps/api-python

# Create virtual environment and install dependencies
uv sync
source .venv/bin/activate

# Initialize database
python manage_db.py

# Start server
python main.py
```

**Option 2: Using pip (Traditional)**
```bash
cd apps/api-python

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Initialize database
python manage_db.py

# Start server
python main.py
```

**Production Deployment (Recommended):**

**Option 1: Using uv**
```bash
# Install production dependencies
uv sync --no-dev
gunicorn main:app -w 4 -k uvicorn.workers.UvicornWorker -b 127.0.0.1:8000

# Or using Uvicorn directly
uvicorn main:app --host 127.0.0.1 --port 8000 --workers 4
```

**Option 2: Using pip**
```bash
# Install Gunicorn for production
pip install gunicorn
gunicorn main:app -w 4 -k uvicorn.workers.UvicornWorker -b 127.0.0.1:8000

# Or using Uvicorn directly
uvicorn main:app --host 127.0.0.1 --port 8000 --workers 4
```

### 5. Frontend Deployment

**Development Deployment:**
```bash
cd apps/web
npm install
npm run dev
```

**Production Deployment:**
```bash
cd apps/web
npm install
npm run build

# Serve static files (choose one):

# Option 1: Using serve
npm install -g serve
serve -s dist -l 5173

# Option 2: Using nginx
sudo cp -r dist/* /var/www/html/
sudo systemctl restart nginx

# Option 3: Using Python
cd dist
python3 -m http.server 5173
```

## Server Configuration

### Nginx Configuration (Production)
```nginx
# /etc/nginx/sites-available/aatral
server {
    listen 80;
    server_name your-domain.com;
    
    # Frontend static files
    location / {
        root /var/www/html/aatral;
        try_files $uri $uri/ /index.html;
    }
    
    # Backend API proxy
    location /api/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    # WebSocket support (if needed)
    location /ws/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

### Systemd Service Files

**Backend Service:**
```ini
# /etc/systemd/system/aatral-backend.service
[Unit]
Description=AATRAL Backend API
After=network.target postgresql.service

[Service]
Type=exec
User=aatral
Group=aatral
WorkingDirectory=/opt/aatral/apps/api-python
Environment=PATH=/opt/aatral/apps/api-python/.venv/bin
ExecStart=/opt/aatral/apps/api-python/.venv/bin/uvicorn main:app --host 127.0.0.1 --port 8000
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**Ollama Service:**
```ini
# /etc/systemd/system/ollama.service
[Unit]
Description=Ollama LLM Service
After=network.target

[Service]
Type=exec
User=ollama
Group=ollama
ExecStart=/usr/local/bin/ollama serve
Environment=OLLAMA_HOST=127.0.0.1:11434
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**Enable Services:**
```bash
sudo systemctl enable aatral-backend
sudo systemctl enable ollama
sudo systemctl start aatral-backend
sudo systemctl start ollama
```

## Environment-Specific Configurations

### Development Environment
```bash
# Frontend
VITE_API_BASE_URL=http://localhost:8000
VITE_ENV=development

# Backend
DEBUG=true
LOG_LEVEL=DEBUG
CORS_ORIGINS=["http://localhost:5173"]
```

### Staging Environment
```bash
# Frontend
VITE_API_BASE_URL=https://staging-api.aatral.com
VITE_ENV=staging

# Backend
DEBUG=false
LOG_LEVEL=INFO
CORS_ORIGINS=["https://staging.aatral.com"]
DATABASE_URL=postgresql://user:pass@staging-db:5432/aatral_staging
```

### Production Environment
```bash
# Frontend
VITE_API_BASE_URL=https://api.aatral.com
VITE_ENV=production

# Backend
DEBUG=false
LOG_LEVEL=WARNING
CORS_ORIGINS=["https://aatral.com"]
DATABASE_URL=postgresql://user:pass@prod-db:5432/aatral_prod
SECRET_KEY=production-secret-key
```

## Docker Deployment (Alternative)

### Docker Compose Configuration
```yaml
# docker-compose.yml
version: '3.8'

services:
  frontend:
    build:
      context: ./apps/web
      dockerfile: Dockerfile
    ports:
      - "5173:80"
    depends_on:
      - backend

  backend:
    build:
      context: ./apps/api-python
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/aatral
      - QDRANT_HOST=qdrant
      - OLLAMA_URL=http://ollama:11434
    depends_on:
      - db
      - qdrant
      - ollama

  db:
    image: postgres:14
    environment:
      POSTGRES_DB: aatral
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
    volumes:
      - qdrant_data:/qdrant/storage

  ollama:
    image: ollama/ollama:latest
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama

volumes:
  postgres_data:
  qdrant_data:
  ollama_data:
```

### Frontend Dockerfile
```dockerfile
# apps/web/Dockerfile
FROM node:18-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Backend Dockerfile
```dockerfile
# apps/api-python/Dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Create uploads directory
RUN mkdir -p uploads

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Rollback Procedures

### Frontend Rollback
```bash
# Keep previous build
mv dist dist.backup
mv dist.previous dist

# Or redeploy previous version
git checkout previous-tag
npm run build
```

### Backend Rollback
```bash
# Stop current service
sudo systemctl stop aatral-backend

# Restore previous code
git checkout previous-tag
source .venv/bin/activate
pip install -r requirements.txt

# Restart service
sudo systemctl start aatral-backend
```

### Database Rollback
```bash
# Restore from backup
pg_restore -d aatral backup_20260119.sql

# Or run rollback migration
psql -d aatral -f rollback_migration.sql
```

## Monitoring & Health Checks

### Health Check Endpoints
```bash
# Backend health
curl http://localhost:8000/health

# RAG system health
curl http://localhost:8000/api/rag/health

# Qdrant health
curl http://localhost:6333/health

# Ollama health
curl http://localhost:11434/api/tags
```

### Log Locations
```bash
# Backend logs
tail -f /var/log/aatral/backend.log

# Nginx logs
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log

# System logs
journalctl -u aatral-backend -f
journalctl -u ollama -f
```

### Performance Monitoring
```bash
# System resources
htop
df -h
free -h

# Database performance
psql -d aatral -c "SELECT * FROM pg_stat_activity;"

# Service status
systemctl status aatral-backend
systemctl status ollama
systemctl status postgresql
```

## Backup & Recovery

### Automated Backup Script
```bash
#!/bin/bash
# backup.sh

DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/opt/backups"

# Database backup
pg_dump aatral > "$BACKUP_DIR/db_backup_$DATE.sql"

# File uploads backup
tar -czf "$BACKUP_DIR/uploads_backup_$DATE.tar.gz" /opt/aatral/apps/api-python/uploads/

# Qdrant data backup
docker exec dost-qdrant tar -czf - /qdrant/storage > "$BACKUP_DIR/qdrant_backup_$DATE.tar.gz"

# Cleanup old backups (keep 7 days)
find "$BACKUP_DIR" -name "*backup*" -mtime +7 -delete

echo "Backup completed: $DATE"
```

### Recovery Procedures
```bash
# Database recovery
psql -d aatral < /opt/backups/db_backup_20260119_120000.sql

# File uploads recovery
tar -xzf /opt/backups/uploads_backup_20260119_120000.tar.gz -C /

# Qdrant recovery
docker stop dost-qdrant
docker run --rm -v qdrant_data:/qdrant/storage -v /opt/backups:/backup alpine tar -xzf /backup/qdrant_backup_20260119_120000.tar.gz -C /
docker start dost-qdrant
```

## Troubleshooting

### Common Issues

**Service Won't Start:**
```bash
# Check logs
journalctl -u aatral-backend -n 50

# Check port conflicts
netstat -tlnp | grep :8000

# Check permissions
ls -la /opt/aatral/
```

**Database Connection Issues:**
```bash
# Test connection
psql -h localhost -U aatral_user -d aatral

# Check PostgreSQL status
systemctl status postgresql

# Check firewall
sudo ufw status
```

**Qdrant Connection Issues:**
```bash
# Check container status
docker ps | grep qdrant

# Check logs
docker logs dost-qdrant

# Restart container
docker restart dost-qdrant
```

**Ollama Model Issues:**
```bash
# List models
ollama list

# Pull model again
ollama pull gemma3:4b

# Check Ollama logs
journalctl -u ollama -n 50
```

---

**Next Steps:**
1. Implement CI/CD pipeline
2. Set up monitoring and alerting
3. Configure SSL/TLS certificates
4. Implement load balancing
5. Set up automated backups
6. Add security hardening