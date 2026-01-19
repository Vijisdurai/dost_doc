# AATRAL API Overview

**Last Updated:** January 19, 2026  
**Version:** 1.0  
**Owner:** Vijis

---

## API Architecture

### Base Configuration
- **Base URL:** `http://localhost:8000`
- **API Prefix:** `/api`
- **Documentation:** `http://localhost:8000/docs` (Swagger UI)
- **OpenAPI Spec:** `http://localhost:8000/openapi.json`
- **Framework:** FastAPI with automatic OpenAPI generation

### Authentication
- **Type:** JWT Bearer Token
- **Header:** `Authorization: Bearer <token>`
- **Token Expiration:** 24 hours (configurable)
- **Refresh:** Manual re-authentication required

## API Endpoints Overview

### Core Endpoints
```
GET  /                    # Root endpoint with API info
GET  /health             # Health check endpoint
GET  /docs               # Swagger UI documentation
GET  /openapi.json       # OpenAPI specification
```

### Authentication Endpoints (`/api/auth/`)
```
POST /api/auth/register  # User registration
POST /api/auth/login     # User login
POST /api/auth/logout    # User logout
GET  /api/auth/me        # Get current user info
```

### User Management (`/api/user/`)
```
GET  /api/user/profile   # Get user profile
PUT  /api/user/profile   # Update user profile
```

### RAG System (`/api/rag/`)
```
POST /api/rag/query      # Query the RAG system
POST /api/rag/index      # Index a document
DELETE /api/rag/document/{id}  # Delete document from index
GET  /api/rag/health     # RAG system health check
GET  /api/rag/status     # Quick dependency status
```

### Chat Management (`/api/chat/`)
```
GET  /api/chat/sessions  # List user's chat sessions
POST /api/chat/sessions  # Create new chat session
GET  /api/chat/sessions/{id}  # Get specific session
DELETE /api/chat/sessions/{id}  # Delete session
POST /api/chat/query     # Send message to chat session
```

### Document Management (`/api/documents/`)
```
GET  /api/documents/     # List user's documents
POST /api/documents/upload  # Upload new document
GET  /api/documents/{id} # Get document details
DELETE /api/documents/{id}  # Delete document
PUT  /api/documents/{id} # Update document metadata
```

### Annotations (`/api/annotations/`)
```
GET  /api/annotations/   # List annotations (filtered by document)
POST /api/annotations/   # Create new annotation
GET  /api/annotations/{id}  # Get specific annotation
PUT  /api/annotations/{id}  # Update annotation
DELETE /api/annotations/{id}  # Delete annotation
```

### Folders (`/api/folders/`)
```
GET  /api/folders/       # List user's folders
POST /api/folders/       # Create new folder
GET  /api/folders/{id}   # Get folder details
PUT  /api/folders/{id}   # Update folder
DELETE /api/folders/{id} # Delete folder
```

### Defect Management (`/api/defects/`)
```
GET  /api/defects/       # List defects with filtering
POST /api/defects/       # Create new defect
GET  /api/defects/{id}   # Get specific defect
PUT  /api/defects/{id}   # Update defect
DELETE /api/defects/{id} # Delete defect
POST /api/defects/{id}/images  # Upload defect images
DELETE /api/defects/{id}/images/{image_id}  # Delete image
```

### History (`/api/history/`)
```
GET  /api/history/queries  # Get user's query history
DELETE /api/history/queries  # Clear query history
```

### Ingestion Status (`/api/ingest/`)
```
GET  /api/ingest/status/{job_id}  # Get document ingestion status
```

## Detailed API Documentation

### Authentication Endpoints

#### POST /api/auth/register
**Purpose:** Register a new user account

**Request Body:**
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "secure_password",
  "full_name": "John Doe"
}
```

**Response (201):**
```json
{
  "id": 1,
  "username": "john_doe",
  "email": "john@example.com",
  "full_name": "John Doe",
  "is_active": true,
  "created_at": "2026-01-19T10:00:00Z"
}
```

#### POST /api/auth/login
**Purpose:** Authenticate user and receive JWT token

**Request Body:**
```json
{
  "username": "john_doe",
  "password": "secure_password"
}
```

**Response (200):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com",
    "full_name": "John Doe"
  }
}
```

### RAG System Endpoints

#### POST /api/rag/query
**Purpose:** Query the RAG system with a question

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "question": "What are the main principles of antenna design?",
  "document_ids": ["doc-123", "doc-456"],  // Optional filter
  "top_k": 5,                              // Optional, default: 5
  "generate_answer": true                  // Optional, default: true
}
```

**Response (200):**
```json
{
  "answer": "Antenna design follows several key principles including...",
  "sources": [
    {
      "document_id": "doc-123",
      "page_number": 45,
      "chunk_index": 12,
      "score": 0.89,
      "text_preview": "The fundamental principles include..."
    }
  ],
  "query": "What are the main principles of antenna design?",
  "total_chunks_searched": 50
}
```

**Response (503) - Service Unavailable:**
```json
{
  "detail": "RAG services unavailable: Qdrant not reachable"
}
```

#### GET /api/rag/health
**Purpose:** Check RAG system health and component status

**Response (200):**
```json
{
  "status": "healthy",
  "vectorstore": {
    "status": "connected",
    "collections": 1,
    "total_points": 1250
  },
  "llm": {
    "status": "connected",
    "model": "gemma3:4b",
    "available": true
  },
  "embedding_model": "all-mpnet-base-v2",
  "collection": "documents"
}
```

### Document Management Endpoints

#### POST /api/documents/upload
**Purpose:** Upload a new document for processing

**Headers:**
```
Authorization: Bearer <token>
Content-Type: multipart/form-data
```

**Request Body (Form Data):**
```
file: <PDF file>
title: "Antenna Theory Handbook"     // Optional
folder_id: 123                       // Optional
```

**Response (201):**
```json
{
  "id": 456,
  "title": "Antenna Theory Handbook",
  "file_path": "/uploads/antenna-theory-456.pdf",
  "file_size": 2048576,
  "file_type": "application/pdf",
  "upload_date": "2026-01-19T10:00:00Z",
  "user_id": 1,
  "folder_id": 123,
  "is_indexed": false,
  "index_status": "pending",
  "total_pages": 250
}
```

#### GET /api/documents/
**Purpose:** List user's documents with optional filtering

**Query Parameters:**
```
folder_id: 123          // Optional: filter by folder
index_status: completed // Optional: filter by indexing status
limit: 20               // Optional: limit results (default: 50)
offset: 0               // Optional: pagination offset
```

**Response (200):**
```json
{
  "documents": [
    {
      "id": 456,
      "title": "Antenna Theory Handbook",
      "file_size": 2048576,
      "upload_date": "2026-01-19T10:00:00Z",
      "is_indexed": true,
      "index_status": "completed",
      "total_pages": 250,
      "folder": {
        "id": 123,
        "name": "Technical References"
      }
    }
  ],
  "total": 1,
  "limit": 20,
  "offset": 0
}
```

### Chat Management Endpoints

#### POST /api/chat/query
**Purpose:** Send a message to a chat session

**Request Body:**
```json
{
  "session_id": 789,      // Optional: creates new session if not provided
  "message": "Explain antenna gain calculations",
  "context": {            // Optional: additional context
    "document_ids": ["doc-123"]
  }
}
```

**Response (200):**
```json
{
  "session_id": 789,
  "message_id": "msg-001",
  "response": "Antenna gain is calculated using...",
  "sources": [
    {
      "document_id": "doc-123",
      "page_number": 67,
      "score": 0.92,
      "text_preview": "Gain calculations involve..."
    }
  ],
  "timestamp": "2026-01-19T10:05:00Z"
}
```

### Defect Management Endpoints

#### GET /api/defects/
**Purpose:** List defects with filtering and pagination

**Query Parameters:**
```
severity: high          // Optional: low, medium, high, critical
status: open           // Optional: open, in_progress, resolved, closed
category: electrical   // Optional: filter by category
date_from: 2026-01-01  // Optional: filter by date range
date_to: 2026-01-31    // Optional: filter by date range
limit: 20              // Optional: limit results
offset: 0              // Optional: pagination offset
```

**Response (200):**
```json
{
  "defects": [
    {
      "id": 101,
      "title": "Antenna connector loose",
      "description": "Main antenna connector shows signs of wear...",
      "severity": "high",
      "status": "open",
      "date_reported": "2026-01-19",
      "reported_by": "John Doe",
      "category": "electrical",
      "location": "Bridge - Navigation Console",
      "images": [
        {
          "id": "img-001",
          "filename": "connector_damage.jpg",
          "size": 245760
        }
      ],
      "created_at": "2026-01-19T09:30:00Z"
    }
  ],
  "total": 1,
  "limit": 20,
  "offset": 0
}
```

#### POST /api/defects/
**Purpose:** Create a new defect entry

**Request Body:**
```json
{
  "title": "Antenna connector loose",
  "description": "Main antenna connector shows signs of wear and needs replacement",
  "severity": "high",
  "status": "open",
  "reported_by": "John Doe",
  "category": "electrical",
  "location": "Bridge - Navigation Console",
  "date_reported": "2026-01-19"
}
```

**Response (201):**
```json
{
  "id": 101,
  "title": "Antenna connector loose",
  "description": "Main antenna connector shows signs of wear and needs replacement",
  "severity": "high",
  "status": "open",
  "date_reported": "2026-01-19",
  "reported_by": "John Doe",
  "category": "electrical",
  "location": "Bridge - Navigation Console",
  "images": [],
  "attachments": [],
  "created_at": "2026-01-19T10:00:00Z",
  "updated_at": "2026-01-19T10:00:00Z"
}
```

## Error Handling

### Standard Error Response Format
```json
{
  "detail": "Error description",
  "error_code": "SPECIFIC_ERROR_CODE",  // Optional
  "field_errors": {                     // Optional for validation errors
    "field_name": ["Error message"]
  }
}
```

### Common HTTP Status Codes

| Code | Meaning | Usage |
|------|---------|-------|
| 200 | OK | Successful GET, PUT requests |
| 201 | Created | Successful POST requests |
| 204 | No Content | Successful DELETE requests |
| 400 | Bad Request | Invalid request data |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Resource already exists |
| 422 | Unprocessable Entity | Validation errors |
| 500 | Internal Server Error | Server-side errors |
| 503 | Service Unavailable | External service failures |

### Error Examples

**Validation Error (422):**
```json
{
  "detail": "Validation error",
  "field_errors": {
    "email": ["Invalid email format"],
    "password": ["Password must be at least 8 characters"]
  }
}
```

**Authentication Error (401):**
```json
{
  "detail": "Could not validate credentials"
}
```

**Service Unavailable (503):**
```json
{
  "detail": "RAG services unavailable: Ollama not reachable"
}
```

## Rate Limiting

### Current Status
- **Implementation:** Not implemented
- **Recommendation:** Implement rate limiting for production

### Proposed Limits
```
Authentication endpoints: 5 requests/minute
RAG queries: 10 requests/minute
File uploads: 3 requests/minute
Other endpoints: 60 requests/minute
```

## API Versioning

### Current Status
- **Version:** v1 (implicit)
- **Strategy:** No versioning implemented
- **Recommendation:** Implement API versioning for future changes

### Proposed Versioning Strategy
```
/api/v1/auth/login
/api/v1/rag/query
/api/v2/rag/query  // Future version
```

## Request/Response Examples

### Complete RAG Query Flow
```bash
# 1. Login
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "john_doe", "password": "password"}'

# Response: {"access_token": "eyJ...", "token_type": "bearer"}

# 2. Query RAG system
curl -X POST http://localhost:8000/api/rag/query \
  -H "Authorization: Bearer eyJ..." \
  -H "Content-Type: application/json" \
  -d '{
    "question": "What is antenna gain?",
    "top_k": 3,
    "generate_answer": true
  }'

# Response: Full RAG response with answer and sources
```

### Document Upload Flow
```bash
# Upload document
curl -X POST http://localhost:8000/api/documents/upload \
  -H "Authorization: Bearer eyJ..." \
  -F "file=@antenna_theory.pdf" \
  -F "title=Antenna Theory Guide"

# Response: Document metadata with job_id for tracking

# Check ingestion status
curl -X GET http://localhost:8000/api/ingest/status/job-123 \
  -H "Authorization: Bearer eyJ..."

# Response: Ingestion progress and status
```

## WebSocket Support

### Current Status
- **Implementation:** Not implemented
- **Use Cases:** Real-time chat updates, ingestion progress
- **Recommendation:** Implement for enhanced user experience

### Proposed WebSocket Endpoints
```
/ws/chat/{session_id}     # Real-time chat messages
/ws/ingest/{job_id}       # Document processing updates
/ws/notifications         # System notifications
```

## API Testing

### Testing Tools
- **Swagger UI:** `http://localhost:8000/docs`
- **Postman Collection:** Not available (recommended)
- **curl Examples:** Provided in documentation

### Test Data
```bash
# Create test user
curl -X POST http://localhost:8000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "test_user",
    "email": "test@example.com",
    "password": "test_password",
    "full_name": "Test User"
  }'
```

---

**Next Steps:**
1. Implement API versioning
2. Add rate limiting
3. Create Postman collection
4. Implement WebSocket support
5. Add comprehensive API testing
6. Implement request/response logging