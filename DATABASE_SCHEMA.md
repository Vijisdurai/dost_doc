# AATRAL Database Schema Documentation

**Last Updated:** January 19, 2026  
**Version:** 1.0  
**Owner:** Vijis

---

## Database Overview

### Database Type
- **Primary Database:** PostgreSQL 14+
- **Vector Database:** Qdrant (separate service)
- **Connection:** SQLAlchemy ORM with async support

### Database Configuration
```python
# shared/config/database.py
DATABASE_URL = "postgresql://user:password@localhost:5432/dostrnd"
```

## Schema Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        DATABASE SCHEMA                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐ │
│  │    Users    │    │  Documents  │    │    Annotations     │ │
│  │             │    │             │    │                     │ │
│  │ • id        │◄──►│ • id        │◄──►│ • id                │ │
│  │ • username  │    │ • title     │    │ • document_id       │ │
│  │ • email     │    │ • file_path │    │ • user_id           │ │
│  │ • password  │    │ • user_id   │    │ • content           │ │
│  └─────────────┘    └─────────────┘    └─────────────────────┘ │
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐ │
│  │ Chat Sessions│   │   Defects   │    │    Folders         │ │
│  │             │    │             │    │                     │ │
│  │ • id        │    │ • id        │    │ • id                │ │
│  │ • user_id   │    │ • title     │    │ • name              │ │
│  │ • title     │    │ • severity  │    │ • user_id           │ │
│  │ • messages  │    │ • status    │    │ • parent_id         │ │
│  └─────────────┘    └─────────────┘    └─────────────────────┘ │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Detailed Table Schemas

### 1. Users Table
**Location:** `modules/auth/model.py`

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(100),
    is_active BOOLEAN DEFAULT TRUE,
    is_superuser BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**SQLAlchemy Model:**
```python
class User(Base):
    __tablename__ = "users"
    
    id = Column(Integer, primary_key=True, index=True)
    username = Column(String(50), unique=True, index=True, nullable=False)
    email = Column(String(100), unique=True, index=True, nullable=False)
    password_hash = Column(String(255), nullable=False)
    full_name = Column(String(100))
    is_active = Column(Boolean, default=True)
    is_superuser = Column(Boolean, default=False)
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    documents = relationship("Document", back_populates="owner")
    annotations = relationship("Annotation", back_populates="user")
    chat_sessions = relationship("ChatSession", back_populates="user")
    folders = relationship("Folder", back_populates="user")
```

**Indexes:**
- `ix_users_username` (unique)
- `ix_users_email` (unique)
- `ix_users_id` (primary key)

### 2. Documents Table
**Location:** `modules/document-annotation/model.py`

```sql
CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    file_path VARCHAR(500) NOT NULL,
    file_size INTEGER,
    file_type VARCHAR(50),
    upload_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    folder_id INTEGER REFERENCES folders(id) ON DELETE SET NULL,
    is_indexed BOOLEAN DEFAULT FALSE,
    index_status VARCHAR(50) DEFAULT 'pending',
    total_pages INTEGER,
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**SQLAlchemy Model:**
```python
class Document(Base):
    __tablename__ = "documents"
    
    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(255), nullable=False)
    file_path = Column(String(500), nullable=False)
    file_size = Column(Integer)
    file_type = Column(String(50))
    upload_date = Column(DateTime, default=datetime.utcnow)
    user_id = Column(Integer, ForeignKey("users.id", ondelete="CASCADE"))
    folder_id = Column(Integer, ForeignKey("folders.id", ondelete="SET NULL"))
    is_indexed = Column(Boolean, default=False)
    index_status = Column(String(50), default="pending")
    total_pages = Column(Integer)
    metadata = Column(JSON)
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    owner = relationship("User", back_populates="documents")
    folder = relationship("Folder", back_populates="documents")
    annotations = relationship("Annotation", back_populates="document", cascade="all, delete-orphan")
```

**Indexes:**
- `ix_documents_user_id`
- `ix_documents_folder_id`
- `ix_documents_index_status`

### 3. Annotations Table
**Location:** `modules/document-annotation/model.py`

```sql
CREATE TABLE annotations (
    id SERIAL PRIMARY KEY,
    document_id INTEGER REFERENCES documents(id) ON DELETE CASCADE,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    page_number INTEGER NOT NULL,
    x_coordinate FLOAT,
    y_coordinate FLOAT,
    width FLOAT,
    height FLOAT,
    selected_text TEXT,
    annotation_text TEXT,
    annotation_type VARCHAR(50) DEFAULT 'highlight',
    color VARCHAR(7) DEFAULT '#FFFF00',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**SQLAlchemy Model:**
```python
class Annotation(Base):
    __tablename__ = "annotations"
    
    id = Column(Integer, primary_key=True, index=True)
    document_id = Column(Integer, ForeignKey("documents.id", ondelete="CASCADE"))
    user_id = Column(Integer, ForeignKey("users.id", ondelete="CASCADE"))
    page_number = Column(Integer, nullable=False)
    x_coordinate = Column(Float)
    y_coordinate = Column(Float)
    width = Column(Float)
    height = Column(Float)
    selected_text = Column(Text)
    annotation_text = Column(Text)
    annotation_type = Column(String(50), default="highlight")
    color = Column(String(7), default="#FFFF00")
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    document = relationship("Document", back_populates="annotations")
    user = relationship("User", back_populates="annotations")
```

**Indexes:**
- `ix_annotations_document_id`
- `ix_annotations_user_id`
- `ix_annotations_page_number`

### 4. Chat Sessions Table
**Location:** `modules/chat/model.py`

```sql
CREATE TABLE chat_sessions (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);
```

**SQLAlchemy Model:**
```python
class ChatSession(Base):
    __tablename__ = "chat_sessions"
    
    id = Column(Integer, primary_key=True, index=True)
    user_id = Column(Integer, ForeignKey("users.id", ondelete="CASCADE"))
    title = Column(String(255))
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    is_active = Column(Boolean, default=True)
    
    # Relationships
    user = relationship("User", back_populates="chat_sessions")
    messages = relationship("ChatMessage", back_populates="session", cascade="all, delete-orphan")
```

### 5. Chat Messages Table
**Location:** `modules/chat/model.py`

```sql
CREATE TABLE chat_messages (
    id SERIAL PRIMARY KEY,
    session_id INTEGER REFERENCES chat_sessions(id) ON DELETE CASCADE,
    sender VARCHAR(20) NOT NULL, -- 'user' or 'assistant'
    content TEXT NOT NULL,
    metadata JSONB,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**SQLAlchemy Model:**
```python
class ChatMessage(Base):
    __tablename__ = "chat_messages"
    
    id = Column(Integer, primary_key=True, index=True)
    session_id = Column(Integer, ForeignKey("chat_sessions.id", ondelete="CASCADE"))
    sender = Column(String(20), nullable=False)  # 'user' or 'assistant'
    content = Column(Text, nullable=False)
    metadata = Column(JSON)  # For sources, timestamps, etc.
    timestamp = Column(DateTime, default=datetime.utcnow)
    
    # Relationships
    session = relationship("ChatSession", back_populates="messages")
```

**Indexes:**
- `ix_chat_messages_session_id`
- `ix_chat_messages_timestamp`

### 6. Defects Table
**Location:** `modules/defect/model.py`

```sql
CREATE TABLE defects (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    severity VARCHAR(20) DEFAULT 'medium',
    status VARCHAR(20) DEFAULT 'open',
    date_reported DATE DEFAULT CURRENT_DATE,
    date_resolved DATE,
    reported_by VARCHAR(100),
    assigned_to VARCHAR(100),
    category VARCHAR(100),
    location VARCHAR(255),
    images JSONB, -- Array of image metadata
    attachments JSONB, -- Array of file metadata
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**SQLAlchemy Model:**
```python
class Defect(Base):
    __tablename__ = "defects"
    
    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(255), nullable=False)
    description = Column(Text)
    severity = Column(String(20), default="medium")  # low, medium, high, critical
    status = Column(String(20), default="open")      # open, in_progress, resolved, closed
    date_reported = Column(Date, default=date.today)
    date_resolved = Column(Date)
    reported_by = Column(String(100))
    assigned_to = Column(String(100))
    category = Column(String(100))
    location = Column(String(255))
    images = Column(JSON)      # [{"filename": "...", "path": "...", "size": ...}]
    attachments = Column(JSON) # [{"filename": "...", "path": "...", "type": "..."}]
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
```

**Indexes:**
- `ix_defects_severity`
- `ix_defects_status`
- `ix_defects_date_reported`
- `ix_defects_category`

### 7. Folders Table
**Location:** `modules/document-annotation/model.py`

```sql
CREATE TABLE folders (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    parent_id INTEGER REFERENCES folders(id) ON DELETE CASCADE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**SQLAlchemy Model:**
```python
class Folder(Base):
    __tablename__ = "folders"
    
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(255), nullable=False)
    user_id = Column(Integer, ForeignKey("users.id", ondelete="CASCADE"))
    parent_id = Column(Integer, ForeignKey("folders.id", ondelete="CASCADE"))
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    user = relationship("User", back_populates="folders")
    parent = relationship("Folder", remote_side=[id], back_populates="children")
    children = relationship("Folder", back_populates="parent", cascade="all, delete-orphan")
    documents = relationship("Document", back_populates="folder")
```

**Indexes:**
- `ix_folders_user_id`
- `ix_folders_parent_id`

### 8. Ingestion Jobs Table
**Location:** `modules/ingest/model.py`

```sql
CREATE TABLE ingestion_jobs (
    id SERIAL PRIMARY KEY,
    job_id VARCHAR(100) UNIQUE NOT NULL,
    document_id VARCHAR(100),
    status VARCHAR(20) DEFAULT 'pending',
    chunks_indexed INTEGER DEFAULT 0,
    error_message TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**SQLAlchemy Model:**
```python
class IngestionJob(Base):
    __tablename__ = "ingestion_jobs"
    
    id = Column(Integer, primary_key=True, index=True)
    job_id = Column(String(100), unique=True, nullable=False)
    document_id = Column(String(100))
    status = Column(String(20), default="pending")  # pending, processing, completed, failed
    chunks_indexed = Column(Integer, default=0)
    error_message = Column(Text)
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
```

**Indexes:**
- `ix_ingestion_jobs_job_id` (unique)
- `ix_ingestion_jobs_document_id`
- `ix_ingestion_jobs_status`

## Relationships & Foreign Keys

### Primary Relationships
```
Users (1) ←→ (N) Documents
Users (1) ←→ (N) Annotations  
Users (1) ←→ (N) ChatSessions
Users (1) ←→ (N) Folders

Documents (1) ←→ (N) Annotations
Folders (1) ←→ (N) Documents
Folders (1) ←→ (N) Folders (self-referential)

ChatSessions (1) ←→ (N) ChatMessages
```

### Cascade Rules
- **User deletion:** Cascades to all owned entities
- **Document deletion:** Cascades to annotations
- **Folder deletion:** Sets documents.folder_id to NULL
- **Chat session deletion:** Cascades to messages

## Vector Database Schema (Qdrant)

### Collection Structure
```json
{
  "collection_name": "documents",
  "vector_size": 768,
  "distance": "Cosine",
  "payload_schema": {
    "document_id": "string",
    "chunk_index": "integer",
    "page_number": "integer",
    "text": "string",
    "metadata": "object"
  }
}
```

### Vector Points
```json
{
  "id": "doc-123-chunk-45",
  "vector": [0.1, 0.2, ...], // 768 dimensions
  "payload": {
    "document_id": "doc-123",
    "chunk_index": 45,
    "page_number": 12,
    "text": "Antenna design principles include...",
    "metadata": {
      "file_path": "/uploads/antenna-theory.pdf",
      "chunk_size": 300,
      "overlap": 30
    }
  }
}
```

## Database Migrations

### Current Migration Status
- **Status:** Manual migrations only
- **Location:** No formal migration system
- **Process:** Direct SQL execution

### Migration Scripts (Needed)
```sql
-- Initial schema creation
-- 001_create_users_table.sql
-- 002_create_documents_table.sql
-- 003_create_annotations_table.sql
-- 004_create_chat_tables.sql
-- 005_create_defects_table.sql
-- 006_create_folders_table.sql
-- 007_create_ingestion_jobs_table.sql
```

## Database Performance Considerations

### Current Indexes
- Primary keys (automatic)
- Foreign key indexes
- Unique constraints (username, email)
- Query-specific indexes (status, dates)

### Missing Indexes (Recommendations)
```sql
-- Full-text search on documents
CREATE INDEX idx_documents_title_fulltext ON documents USING gin(to_tsvector('english', title));

-- Composite indexes for common queries
CREATE INDEX idx_documents_user_status ON documents(user_id, index_status);
CREATE INDEX idx_annotations_doc_page ON annotations(document_id, page_number);
CREATE INDEX idx_chat_messages_session_time ON chat_messages(session_id, timestamp);

-- Partial indexes for active records
CREATE INDEX idx_active_chat_sessions ON chat_sessions(user_id) WHERE is_active = true;
```

### Query Optimization
- Use EXPLAIN ANALYZE for slow queries
- Consider connection pooling
- Implement query result caching
- Monitor slow query log

## Backup & Recovery

### Current State
- **Backup Strategy:** None implemented
- **Recovery Plan:** None documented
- **Data Retention:** Indefinite

### Recommended Strategy
```bash
# Daily automated backups
pg_dump dostrnd > backup_$(date +%Y%m%d).sql

# Point-in-time recovery setup
# WAL archiving configuration
# Automated backup verification
```

## Data Integrity & Constraints

### Implemented Constraints
- Primary key constraints
- Foreign key constraints with CASCADE/SET NULL
- NOT NULL constraints on required fields
- Unique constraints (username, email)
- Default values for timestamps

### Missing Constraints (Recommendations)
```sql
-- Check constraints for enums
ALTER TABLE defects ADD CONSTRAINT chk_severity 
  CHECK (severity IN ('low', 'medium', 'high', 'critical'));

ALTER TABLE defects ADD CONSTRAINT chk_status 
  CHECK (status IN ('open', 'in_progress', 'resolved', 'closed'));

-- Date validation
ALTER TABLE defects ADD CONSTRAINT chk_dates 
  CHECK (date_resolved IS NULL OR date_resolved >= date_reported);
```

---

**Next Steps:**
1. Implement formal migration system
2. Add missing indexes for performance
3. Set up automated backup strategy
4. Add data validation constraints
5. Implement connection pooling
6. Set up monitoring and alerting